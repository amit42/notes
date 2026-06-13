# 2.1 — The OOD Design Loop

> Object-oriented design isn't a one-pass activity — it's a loop: clarify, model, verify, refactor. This chapter lays out the loop as a step-by-step process you can apply to any LLD problem, in an interview or in real work. Subsequent chapters in this section go deeper into each phase.

## The loop, end-to-end

```
        ┌──────────────────────────────────────────────────────┐
        │                                                      │
        ▼                                                      │
  ┌───────────┐      ┌────────────┐      ┌──────────────┐     │
  │  Gather   │ ───► │  Identify  │ ───► │  Define      │     │
  │  Reqts    │      │  Actors &  │      │  Classes &   │     │
  │           │      │  Use Cases │      │  Relations   │     │
  └───────────┘      └────────────┘      └──────────────┘     │
                                                │              │
                                                ▼              │
                          ┌──────────────────────┐             │
                          │  Walk Through         │             │
                          │  Interactions          │             │
                          │  (Seq / Activity)     │             │
                          └──────────────────────┘             │
                                                │              │
                                                ▼              │
                          ┌──────────────────────┐             │
                          │  Apply Patterns       │             │
                          │  & Refactor           │ ────────────┘
                          └──────────────────────┘
                                                │
                                                ▼
                          ┌──────────────────────┐
                          │  Code Skeleton        │
                          │  (optional)           │
                          └──────────────────────┘
```

Each arrow is, in real work, a chance to loop back. You'll discover during sequence-diagramming that a class is missing a method, or while picking a pattern that the abstraction boundaries should move. Treat the loop as a process, not a waterfall.

## Step 1 — Gather requirements

The first 5-10 minutes of an interview, or the first day of a real design task, is **requirements gathering**. The problem statement is intentionally under-specified ("design a parking lot"); your job is to ask questions until the scope is crisp enough to design.

Goals:

- Establish the *user-visible features* in scope.
- Clarify what is *out of scope* — explicit non-goals reduce design surface.
- Identify *operational constraints* — concurrency, scale, multi-tenancy.
- Confirm *quality attributes* — what must be fast, what must be auditable.

Common categories of questions for any system:

- **Actors.** Who uses the system? End users, admins, integrations?
- **Multiplicity.** One of X, or many? (One parking lot? Many cinemas in a city?)
- **Lifecycle.** Are entities created, updated, archived, deleted?
- **Concurrency.** Two users at the same record — what happens?
- **External integrations.** Payment processors, email, SMS, third-party APIs.
- **Failure modes.** What if the database is unreachable? What if payment fails?
- **Compliance / regulation.** GDPR, PCI, SOX — does this system touch any?

Output: a numbered list of **requirements** (R1, R2, ...). The convention used throughout this tome and both source courses is to label each requirement so later you can point at "R5 says we need notifications" without ambiguity.

We dedicate the next chapter to [gathering requirements](./02-gathering-requirements.md) in detail.

## Step 2 — Identify actors and use cases

Once you have requirements, the next move is to extract two things:

- **Actors** — roles that interact with the system from outside (Customer, Admin, etc.). Note that a single human may play multiple actor roles, and that the *system itself* often counts as an actor (e.g., for time-triggered jobs).
- **Use cases** — the goal-directed interactions an actor performs (Book a Room, Cancel a Reservation, Renew a Book).

Each use case maps to one or more high-level methods in the eventual class model. Use cases are typically labelled as verbs ("Book a Room"), where actors are nouns ("Receptionist").

The artefact for this step is a **use-case diagram** — actors on the perimeter, use cases as ellipses inside the system boundary, lines connecting who does what. We cover the [diagramming](../04_UML_and_Diagrams/04-use-case-diagrams.md) in Chapter 4.

Example (Hotel Management):

```
                ┌──────────────────────────────────┐
   Guest   ────►│  Search rooms                    │
   Guest   ────►│  Book room                       │
   Guest   ────►│  Cancel booking                  │
                │                                  │
   Recept. ────►│  Check-in / check-out customer   │
   Recept. ────►│  Add/edit room                   │
                │                                  │
   Mgr.    ────►│  Hire/dismiss employee           │
                │                                  │
   System  ────►│  Send notifications              │
                └──────────────────────────────────┘
```

Use-case diagrams aren't the final design — they're a checklist. Each use case should later have at least one sequence-diagram or activity-diagram trace, and the classes involved should be visible in the class diagram.

## Step 3 — Define classes and relationships

This is the **highlight of an OOD interview** and the highest-information step of the design process. Here you go from requirements and use cases to a class model.

### The noun/verb heuristic

A practical technique: scan your requirements and circle nouns. Most domain nouns become classes. Verbs become methods on those classes. Adjectives often suggest attributes or enum values.

Library Management example:

> *"A member can borrow a book item for up to 15 days."*

Nouns: member, book item, days. Verbs: borrow. Adjectives: 15-day-bounded.

That sentence alone tells you:

- A `Member` class exists.
- A `BookItem` class exists (distinct from `Book`).
- There's a borrowing action — possibly `member.borrow(item)` or, more likely, a `BookLending` value that records the act.
- The 15-day limit is a constraint to encode.

### Choosing abstractions

For each noun, ask:

- Is this an **entity** (has identity, mutable state) or a **value** (immutable, distinguishable by content)? `Member` is an entity; `Address` is a value.
- Is this *one class* or a hierarchy? Apply LSP: only inherit if substitution is genuine.
- Does this need an **interface**? If callers care about behaviour and don't need to know the type, prefer interface.

A small interview heuristic: when in doubt, **start as a concrete class**. Promote to abstract base or interface only when you have a second implementer in sight.

### Decide the relationships

For each pair of classes, ask: is there a relationship, and if so, what kind?

- **Association** ("uses-a") — `Driver` uses a `Car`.
- **Aggregation** ("has-a, shared") — `Team` has `Players`.
- **Composition** ("owns, exclusive") — `Order` owns `OrderItem`s.
- **Inheritance** ("is-a") — `SavingsAccount` is an `Account`.
- **Realisation** ("implements") — `EmailNotifier` implements `Notifier`.

We dedicate the [identifying classes](./03-identifying-classes-and-relationships.md) chapter to this step.

### The artefact: class diagram

The class diagram is the design's centre of gravity. Every box is a class with its key attributes and methods; lines describe relationships and multiplicities. ASCII rendering is covered in Chapter 4.1.

## Step 4 — Walk through interactions

A class diagram says what *exists*. A sequence or activity diagram says what *happens*. Walking through one or two key interactions is how you validate your class model.

For each top use case (booking a room, checking out a book, placing a stock order):

- Trace, step by step, which objects send which messages to which other objects.
- Discover missing methods. ("Hmm, `Booking.confirm()` would need to call `Room.markBooked()` — does `Room` have that method?")
- Discover missing classes. ("Wait, who computes the price? I need a `PricingStrategy`.")
- Note where retries, errors, or side-effects happen.

The two complementary diagrams:

- **Sequence diagram** — lifelines + horizontal messages. Best for object-to-object interactions.
- **Activity diagram** — decision/action flow. Best for control-flow with branches and joins.

These are covered in [03_UML_and_Diagrams](../04_UML_and_Diagrams/02-sequence-diagrams.md).

## Step 5 — Apply design patterns

Patterns are the *named structures* you'll already have informally introduced — now name them explicitly and check they're applied properly. Interviewers love named patterns because they signal you can communicate intent precisely.

Pattern checklist (the highest-frequency ones in LLD interviews — covered in detail in the [patterns book](../02_Design_Patterns/00_Index.md)):

| Pattern | When it fits | Often seen in |
|---|---|---|
| **Strategy** | Multiple interchangeable algorithms | Pricing, payment, notification |
| **Factory** | Choose subclass at runtime | `Vehicle`, `ParkingSpot`, `Order` |
| **Singleton** | One canonical instance, with caveats | `StockExchange`, `Configuration` |
| **Observer** | Many reactors to a state change | Notifications, badges, watchlists |
| **State** | Object behaviour varies by state | `Booking`, `Order`, `Game` |
| **Command** | Encapsulate a request | `Transaction` in ATM, `Move` in chess |
| **Composite** | Tree-shaped data, uniform handling | `MenuSection`/`MenuItem`, `Folder`/`File` |
| **Builder** | Many optional parameters | Configurable objects with telescoping ctors |

**Don't force patterns.** A common interview failure is to insist on a Visitor for a problem that needs a foreach loop. The grade is "did you pick the right ones" not "did you list many".

We discuss [pattern selection in practice](./04-patterns-in-practice.md) in this section.

## Step 6 — Refactor and verify

Before declaring done:

- **Re-read the class diagram against the requirements.** Each requirement should be visibly satisfied by named classes and methods.
- **Walk through one extension scenario.** "How would we add electric-vehicle charging?" "How would we add a new question-closing reason?" Your design should accommodate it with new classes, not edits to existing ones.
- **Check SOLID violations.** Any class doing too much? Any subclass that violates LSP? Any code that hard-codes a concrete dependency?
- **Check cohesion and coupling.** Could two classes be merged with no loss? Could one be split for clearer responsibility?

## Step 7 — Code skeleton (optional)

In a 45-minute interview, you may be asked to sketch code for one or two classes. The expectation is *structure*, not working code:

- Attributes with types.
- Method signatures with comments where bodies would be.
- Enums and constants pulled out.

Skip getters/setters in interview pseudocode; everyone assumes them.

## Top-down vs. bottom-up

Both source courses describe two complementary approaches:

- **Top-down.** Start from `ParkingLot` and decompose: it has floors → floors have spots → spots have vehicles. Good for closed, hierarchical systems with a clear root.
- **Bottom-up.** Identify atomic entities first (`Vehicle`, `ParkingSpot`) and compose them upward. Good when the leaf concepts are concrete and the composition is more fluid.

Most OOD interviews benefit from a **bottom-up** approach. You first show you can model the small things correctly; then composing them upward is mechanical. The big-picture object emerges last and largely as a coordinator.

## Common pitfalls

- **Designing before clarifying.** Jumping into classes before the requirements settle leads to thrash. Resist the urge.
- **Naming nouns from the problem statement verbatim.** "Make a `ParkingLotSystem` class" — too vague. Look for the actual entities. "Parking lot" is one object; "the system" is everything else.
- **Diagram theatre.** Drawing every kind of diagram exhaustively. In a 45-minute interview, prioritise class diagram + one sequence/activity + one or two enums. Skip the rest unless asked.
- **Forgetting actor `System`.** Many requirements are time-triggered or system-initiated (notifications, retries, expiry checks). Don't omit the `System` actor.

## Summary

| Step | Output | Time in 45-min interview |
|---|---|---|
| 1. Gather requirements | Numbered R1..Rn | 5-8 min |
| 2. Identify actors + use cases | Use-case diagram or list | 3-5 min |
| 3. Define classes + relationships | Class diagram | 15-20 min |
| 4. Walk through interactions | Sequence/activity diagram | 5-10 min |
| 5. Apply patterns | Named annotations on diagram | 2-3 min |
| 6. Refactor and verify | Re-read + extension scenario | 2-3 min |
| 7. Code skeleton (if asked) | Java/Python pseudo-code | 5-10 min |

Next: [Gathering Requirements](./02-gathering-requirements.md) — turning "design X" into a list of concrete features.
