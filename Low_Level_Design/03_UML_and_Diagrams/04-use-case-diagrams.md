# 3.4 — Use Case Diagrams in ASCII

> A use case diagram is the simplest UML diagram and the most often skipped — but it serves a critical purpose: it gives you a *checklist* of features by actor. Every use case must have a corresponding sequence or activity diagram, and every class in the class diagram must serve at least one use case. The diagram is essentially a contract for what the system does.

## What a use case diagram shows

A use case diagram has three building blocks:

- **Actors** — roles outside the system that interact with it. Drawn as stick figures (UML) or labelled boxes (ASCII).
- **Use cases** — labelled ellipses inside a system boundary, each representing a goal-directed interaction.
- **Relationships** — lines connecting actors to use cases they perform; sometimes `«include»` or `«extend»` arrows between use cases.

It does **not** show flow, decisions, or class structure. It's a **catalogue**.

## ASCII rendering

```
                System: Hotel Management
   ┌─────────────────────────────────────────────────────┐
   │                                                     │
   │   (search rooms)                                    │
   │   (book room)                                       │
   │   (cancel booking)                                  │
   │   (check-in)                                        │
   │   (check-out)                                       │
   │   (add room)                                        │
   │   (modify room)                                     │
   │   (hire employee)                                   │
   │   (send notification)                               │
   │                                                     │
   └─────────────────────────────────────────────────────┘

   Actors and their use cases:

   Guest        ──► search rooms, book room, cancel booking
   Receptionist ──► check-in, check-out, add/modify room
   Manager      ──► hire employee, add/modify room
   System       ──► send notification
```

The boundary is the system; everything inside is *its* job. Actors are outside.

A more visual ASCII variant:

```
                ┌────────── Hotel System ──────────┐
                │                                  │
   Guest ──────►│  ( search rooms )                │
        ──────►│  ( book room )                   │
        ──────►│  ( cancel booking )              │
                │                                  │
   Recept ─────►│  ( check-in )                    │
        ──────►│  ( check-out )                   │
        ──────►│  ( add/modify room )             │
                │                                  │
   Manager ────►│  ( hire/dismiss employee )       │
        ──────►│  ( add/modify room )             │
                │                                  │
   System ─────►│  ( send notification )           │
                └──────────────────────────────────┘
```

## Identifying actors

Actors are anyone (or any system) that *initiates* an interaction. Pitfalls:

- **The "user" actor isn't enough.** Refine: Guest, Member, Admin, Moderator — they have different use cases.
- **Don't forget the System.** Time-triggered jobs, retry handlers, cron events. In our case studies, "System" appears as the actor for sending notifications and running periodic tasks.
- **External services can be actors.** A payment processor that sends a callback is, from the system's perspective, an external actor. So is an email gateway that returns delivery receipts.

A surprisingly clean test: ask **"could this interaction happen without a human?"** If yes, the System or an external service is the actor.

## Identifying use cases

Use cases are goal-directed actions an actor performs:

- "Search for a book."
- "Place an order."
- "Cancel a reservation."

They're at the level of *user-visible goals*, not implementation steps. "Validate session token" is not a use case; "Log in" is.

A useful heuristic: scan the requirements R1..Rn. Most produce one use case per requirement that involves an action; some bundle into one.

## Relationships between use cases

UML defines two relationships between use cases:

**`«include»`** — one use case always invokes another.

```
( Book Room ) ┄┄«include»┄┄► ( Verify Identity )
```

A booking always verifies identity; you can't book without it.

**`«extend»`** — one use case *optionally* invokes another.

```
( Book Room ) ┄┄«extend»┄┄► ( Apply Discount )
```

If the user has a coupon, the discount extension fires; otherwise it doesn't.

These are useful but optional in interviews. They're more often elided in favour of expanding the sub-actions in the activity diagram.

## A worked example — Parking Lot

Actors:

- **Customer** — the driver parking a vehicle.
- **Parking Attendant** — the human operator who can help customers.
- **Admin** — administrator of the system.
- **System** — automated processes.

Use case diagram:

```
                ┌────────────── Parking Lot ───────────────┐
                │                                          │
   Customer ───►│ ( take ticket )                          │
        ───────►│ ( scan ticket )                         │
        ───────►│ ( pay by credit )                       │
        ───────►│ ( pay by cash )                         │
                │                                          │
   Attendant ──►│ ( take ticket )                          │
        ───────►│ ( scan ticket )                         │
        ───────►│ ( pay by credit )  (on customer behalf)  │
        ───────►│ ( pay by cash )                         │
                │                                          │
   Admin   ───►│ ( add/remove parking floor )             │
        ───────►│ ( add/remove parking spot )             │
        ───────►│ ( add/remove attendant )                │
        ───────►│ ( add/modify parking rate )             │
                │                                          │
   System ─────►│ ( display free spots )                   │
        ───────►│ ( block entry when full )               │
                └──────────────────────────────────────────┘
```

Reading the diagram:

- The Customer's primary loop is take → scan → pay.
- The Attendant can do everything a Customer does, plus they're an actor on the same use cases (acting on a customer's behalf).
- Admin's job is configuration / setup, not parking-day operations.
- System owns the always-on background tasks: displaying availability, blocking entry.

This single diagram replaces a thousand words. From it, the interviewer can ask:

- "Show me the sequence diagram for take ticket → pay → exit."
- "What if Customer and Attendant disagree on the fee? Where would arbitration live?"
- "Add a new actor: Security. What use cases?"

Each question is grounded in the catalogue.

## Use cases as a checklist for the rest of the design

The use case diagram is your **completeness check**. After designing classes and key sequences, ask:

- **For each use case, which class(es) carry the relevant method?**
- **For each class, which use case(s) justify its existence?**

If a use case has no class to host it, you've missed a class. If a class has no use case it serves, you've over-designed.

This auditing is the underappreciated value of a use case diagram. It catches missing methods and unjustified classes.

## When to elaborate, when to keep brief

Use case diagrams vary in detail. Some shops draw full UML with include/extend arrows, others scribble actor-and-bullets. For an interview:

- **Brief is fine.** A list of "Actor → use cases" replaces a fancy diagram.
- **Make it clear who does what.** That's the contribution. Visual flourish is optional.
- **Don't skip the System actor.** Many candidates do; it's a tell.

## What use case diagrams don't show

- **Order of execution.** Use cases can happen in any order (within the actor's rights).
- **Internal details.** What happens *inside* "Book room" is for the activity/sequence diagram.
- **Permissions.** The diagram shows *who can do what*; it doesn't enforce them. That's runtime business logic.
- **Time.** Use case diagrams are timeless; the catalogue exists at all times.

## Common pitfalls

- **Use cases too fine-grained.** "Validate password" is a step, not a use case. Aggregate into "Log in".
- **Use cases too coarse.** "Use the system" — that's the whole system. Decompose.
- **Forgetting the System actor.** Notifications, scheduled jobs, retries — these *have* an actor: the System.
- **Conflating roles.** "User" should be split if different sub-roles do different things. Member and Moderator on Stack Overflow are different actors.
- **Drawing one giant blob.** Use case diagrams should be readable in one glance. If you have thirty, split by sub-domain.

## Summary

| Element | ASCII |
|---|---|
| Actor | labelled name on the left/right edge |
| Use case | `(name)` parenthesised label |
| System boundary | rectangle around use cases |
| Actor → use case | arrow line `──►` |
| `«include»` | dashed `┄┄►` between use cases |
| `«extend»` | dashed `┄┄►` (opposite direction) |

The use case diagram is the *brief* of the system. Quick to draw, easy to evolve, and an essential completeness check for class + sequence diagrams.

Next: [Case Studies — Domain Modeling](../04_Case_Studies_Domain_Modeling/01-library-management.md).
