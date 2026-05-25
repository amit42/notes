# 3.2 — Sequence Diagrams in ASCII

> A class diagram shows what exists; a sequence diagram shows what *happens*. It's the diagram you reach for to walk through a single interaction step by step, validating that the classes you've drawn can collaborate to achieve a use case.

## What a sequence diagram shows

A sequence diagram captures **time on the vertical axis** and **participants on the horizontal axis**. For one use case, it shows:

- Which objects participate (lifelines).
- What messages they send each other and in what order.
- Where new objects are created or destroyed.
- Where conditionals or loops alter the flow.

It does **not** show:

- The static structure (that's the class diagram).
- All edge cases simultaneously (one diagram = one happy or sad path).

A typical LLD interview shows one or two sequence diagrams: the most important use case (e.g., "place an order") and one notable edge case (e.g., "payment fails").

## The basic ASCII layout

```
   Member           Catalog          Book              BookItem        BookLending
   ┌─────┐          ┌──────┐         ┌────┐            ┌─────────┐     ┌──────────┐
   └──┬──┘          └───┬──┘         └─┬──┘            └────┬────┘     └────┬─────┘
      │  searchByTitle  │              │                    │               │
      │────────────────►│              │                    │               │
      │                 │  findBooks() │                    │               │
      │                 │─────────────►│                    │               │
      │                 │              │                    │               │
      │                 │◄─────────────│ List<Book>         │               │
      │◄────────────────│ List<Book>   │                    │               │
      │                                                     │               │
      │ checkout(item)                                      │               │
      │────────────────────────────────────────────────────►│               │
      │                                                     │ markLoaned()  │
      │                                                     │──────────────►│
      │                                                     │               │
      │                                                     │ create()      │
      │                                                     │──────────────►│
      │◄────────────────────────────────────────────────────│ confirmation  │
```

Reading it top-down:

1. `Member` asks the `Catalog` to search by title.
2. `Catalog` queries `Book` and returns the list.
3. `Member` issues `checkout(item)` on the `BookItem`.
4. `BookItem` updates its own status and creates a `BookLending` record.
5. Confirmation returns to `Member`.

## Anatomy

### Lifelines

Each participant is a *lifeline* — a vertical dashed (or solid) line running down the page from its header box. Use the box for the participant name:

```
   Customer
   ┌────────┐
   └────┬───┘
        │
        │   ← lifeline (vertical bar)
        │
        ▼
```

In ASCII the lifeline can be a `│` character; the column position represents this object across time.

### Activation bars

A wider strip on a lifeline shows when the object is *active* — executing a method. In ASCII we can approximate:

```
   Service
   ┌────────┐
   └────┬───┘
        │
       ╔╧╗
       ║ ║   ← active
       ║ ║
       ╚╤╝
        │
```

For interview pacing, you can omit activation bars unless they convey something specific.

### Messages

The horizontal arrows are messages. Four kinds matter:

| Notation | Meaning |
|---|---|
| `────►` solid arrow | Synchronous call (caller waits) |
| `┄┄┄►` dashed arrow | Asynchronous call (caller doesn't wait) |
| `◄────` solid back | Return value |
| `◄┄┄┄` dashed back | Return after async (rare in OOD) |

For a synchronous OO interaction, the basic pattern is *call → return*:

```
   A                B
   │  doThing()     │
   │───────────────►│
   │                │
   │◄───────────────│  result
```

### Self-calls

Sometimes an object calls itself (recursion or internal helper):

```
   ParkingLot
   │
   │──┐
   │  │ updateDisplay()
   │◄─┘
   │
```

### Creation and destruction

If an object is created during the interaction, place its lifeline below the create message:

```
   Customer       BookingSystem        Booking
   │              │
   │ book()       │
   │─────────────►│
   │              │  create()           ┌────────┐
   │              │────────────────────►│ Booking│
   │              │                     └───┬────┘
   │              │                         │
```

### Conditionals and loops — alt and loop fragments

UML defines **combined fragments** for if/else and loops. In ASCII we draw them as boxes around the affected messages:

```
   ┌── alt [hasFunds] ──────────────────────────────────┐
   │   Customer        Account            Transaction  │
   │   │ withdraw()    │                    │          │
   │   │──────────────►│                    │          │
   │   │               │ debit()            │          │
   │   │               │───────────────────►│          │
   │   │               │◄───── ok ──────────│          │
   │   │◄──────── success ─────             │          │
   ├── else ────────────────────────────────────────────┤
   │   │ withdraw()    │                               │
   │   │──────────────►│                               │
   │   │◄── insufficientFunds ─                        │
   └────────────────────────────────────────────────────┘
```

For loops:

```
   ┌── loop [for each item in cart] ───────────────────┐
   │   Cart           Inventory                       │
   │   │ reserve(item)│                               │
   │   │─────────────►│                               │
   │   │◄────── ok ───│                               │
   └────────────────────────────────────────────────────┘
```

In an interview these fragments are optional — verbal explanation often suffices. Use them when the branching is essential to the design.

## A worked example — ATM withdrawal

The sequence for "withdraw cash" in our [ATM case study](../05_Case_Studies_Concurrent_Systems/01-atm.md):

```
   Customer    CardReader   ATM        Bank        Account     CashDispenser
   │           │            │           │           │           │
   │ insertCard│            │           │           │           │
   │──────────►│            │           │           │           │
   │           │ readCard() │           │           │           │
   │           │───────────►│           │           │           │
   │           │            │ authenticate(card, pin)           │
   │           │            │──────────►│           │           │
   │           │            │           │ verify()  │           │
   │           │            │           │──────────►│           │
   │           │            │           │◄──── ok ──│           │
   │           │            │◄── ok ────│           │           │
   │           │            │           │           │           │
   │ enterAmount│           │           │           │           │
   │──────────────────────►│            │           │           │
   │           │           │ withdraw(amount)       │           │
   │           │           │───────────►│           │           │
   │           │           │            │ debit(amount)         │
   │           │           │            │──────────►│           │
   │           │           │            │◄── ok ────│           │
   │           │           │            │           │           │
   │           │           │ dispense(amount)                   │
   │           │           │───────────────────────────────────►│
   │           │           │◄────── cash ──────────────────────│
   │           │           │                                    │
   │◄──────────────────────│ receipt + cash                     │
```

The flow makes explicit:

- The `CardReader` mediates physical card input.
- The `Bank` (external) is the source of truth for authentication and account balance.
- The `CashDispenser` is the device that physically dispenses cash.
- The `ATM` orchestrates — it's the conductor, not the owner of state.

A reader looking at this can immediately ask, "what happens if `debit` fails?" — which is the question you want the interview to surface. Then you sketch the alt-fragment.

## A worked example — book checkout (library)

The simpler case from earlier, now with realistic detail:

```
   Member       Librarian       BookItem        BookLending     Notifier
   │ requestCheckout(item)
   │────────────►│              │              │              │
   │             │ validateLimit(member)       │              │
   │             │─────────────────────────┐   │              │
   │             │◄────────────────────────┘   │              │
   │             │ status?                     │              │
   │             │────────────►│               │              │
   │             │◄─── AVAILABLE               │              │
   │             │              │              │              │
   │             │ create(member, item, today, dueDate)        │
   │             │─────────────────────────────►│             │
   │             │◄────── lending ──────────────│              │
   │             │              │              │              │
   │             │ markLoaned() │              │              │
   │             │─────────────►│              │              │
   │             │              │              │              │
   │             │ scheduleReminder(lending)                  │
   │             │───────────────────────────────────────────►│
   │             │◄────────── ok ─────────────────────────────│
   │             │              │              │              │
   │◄────────────│ lending      │              │              │
```

Reading it surfaces a design question: should `validateLimit` be on the `Member`, `BookLending`, or `Librarian`? Putting it on the `Librarian` (the orchestrator) is one choice; putting it on `Member` makes the member responsible for its own invariant. Each has merits — the sequence diagram lets you decide visually.

## Sequence vs. activity diagrams

Two related but different diagrams (next chapter covers activity):

- **Sequence** — focuses on *who talks to whom*. Best for designs where the object collaboration is the interesting structure.
- **Activity** — focuses on *what happens next*. Best for control flow with many decisions and branches.

For "place an order through 4 services": sequence diagram.
For "approval workflow with conditional escalation": activity diagram.

## Practical drawing tips

1. **Limit participants to 5-7.** Beyond that, the diagram becomes unreadable. Hide internals behind one object.

2. **Keep messages short.** "`checkout(item)`" not "`checkout(BookItem item, Date today, int memberLimit)`" — full signatures clutter.

3. **Use one diagram per use case.** Don't try to show booking and cancelling in the same diagram. Different stories, different drawings.

4. **Annotate return types.** "`◄── lending`" is clearer than just "`◄────`".

5. **Mark async calls.** If a notification is fire-and-forget, use a dashed arrow.

6. **Time-box.** In an interview, sequence diagrams should take 3-5 minutes. Don't draw every method call — show the spine of the flow.

## Common pitfalls

- **Wrong direction of return arrows.** Returns should go right-to-left (or left-to-right) consistently from callee back to caller.
- **Tangled lifelines.** If your message arrows cross over each other repeatedly, your participant ordering is wrong. Re-order so left-to-right roughly matches the flow of control.
- **Mixing sync and async without distinction.** Use dashed for async; otherwise readers will assume blocking.
- **Showing every internal call.** A sequence diagram is a *summary*, not a trace. Show only the architecturally interesting calls.
- **Forgetting the actor.** The actor (Customer, Admin) is usually the leftmost lifeline. Don't skip it.

## Summary

| Element | ASCII |
|---|---|
| Lifeline | `│` (vertical bar under a box header) |
| Sync call | `────►` |
| Async call | `┄┄┄►` |
| Return | `◄────` (right-to-left) |
| Self-call | small loop on a lifeline |
| Alt fragment | labelled box around messages |
| Loop fragment | labelled box around messages |

Sequence diagrams complement class diagrams. The class diagram shows the toolbox; the sequence diagram shows the tool in use.

Next: [Activity and State Diagrams](./03-activity-and-state-diagrams.md) — control flow and object-state machines.
