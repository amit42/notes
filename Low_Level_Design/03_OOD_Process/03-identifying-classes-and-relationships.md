# 2.3 — Identifying Classes and Relationships

> Going from a list of requirements to a class diagram is the highest-information step in OOD. This chapter teaches the heuristics: how to extract classes from a problem statement, how to choose the right level of abstraction, and how to wire classes together with the right kind of relationship.

## The noun-verb technique

The simplest starting heuristic: **circle the nouns, underline the verbs** in your requirement list.

- Nouns are candidate **classes** (and sometimes attributes).
- Verbs are candidate **methods**.
- Adjectives often hint at **enum values** or **attributes**.

Example from a Hotel Management requirement:

> *"A receptionist can check-in a guest for a confirmed booking."*

Nouns: **receptionist**, **guest**, **booking**.
Verbs: **check-in**.
Adjectives: **confirmed** (suggests a `BookingStatus` enum with `CONFIRMED` as one value).

So we get candidate classes `Receptionist`, `Guest`, `Booking`; a method `checkIn(...)`; and an enum value `BookingStatus.CONFIRMED`.

### Refining the candidates

Not every noun should become a class. Filter with these tests:

- **Is it inside the system's boundary?** If "the bank" is just an external service the ATM calls, model it as an interface stub, not a full class.
- **Does it have state and behaviour, or is it a value?** "Address" is a value-type; "Customer" is an entity-type.
- **Is it a synonym?** Often "user", "client", and "person" in different requirements refer to the same class. Consolidate.
- **Is it a category, not a thing?** "Books" (plural concept) doesn't become a class; `Book` does, and the catalogue holds many of them.

Practical move: write your candidate list, then ruthlessly cut. You'll be left with the genuine domain entities.

## Choosing abstractions

For each surviving candidate, decide:

### Concrete class, abstract class, or interface?

The three are not interchangeable.

- **Concrete class** — fully implements behaviour; instances are usable directly.
- **Abstract class** — partial implementation; common code lives here, subclasses fill in specifics. Good for taxonomies with shared state. Example: `Piece` in chess.
- **Interface** — pure contract; no fields, no implementation. Good when many unrelated classes share a capability. Example: `Notifier` implemented by `EmailNotifier`, `SmsNotifier`.

Rule of thumb: **default to concrete**, promote to abstract when you have a second subclass with shared state, promote to interface when callers care only about behaviour.

### Should I model this as a hierarchy?

Subclasses are appropriate when:

- The "is-a" relationship is genuine and stable.
- Each subclass honours LSP — substitution works without surprise.
- The variations differ in *behaviour*, not just *data*.

Counter-example: `Member`, `Admin`, `Moderator`, `Guest` — these are often modelled as subclasses of `Account`, but in modern systems they're better modelled with composition (a `Role` enum or a `Set<Permission>` field). Why? Because permissions overlap and change at runtime. A `Member` who's promoted to `Moderator` shouldn't require a new object. Many of the case-study course materials use inheritance here for clarity, but production code increasingly prefers composition.

### Should I split or merge?

Two classes that look related — should they be one or two?

- **Merge** if they share state, change together, and one is never instantiated alone.
- **Split** if they have different responsibilities, change for different reasons, or have independent lifecycles.

The library example again: `Book` and `BookItem` could be one class (with a `copyCount` field), but splitting is better because a `BookItem` has its own barcode, rack, status, and loan history. They're two concepts.

## Identifying relationships

For each pair of classes, ask: *does A reference B?* If yes, what kind?

### The UML relationship vocabulary

| Relationship | UML notation | Plain meaning | Example |
|---|---|---|---|
| **Association** | `A ─── B` | A uses B | `Driver` uses a `Car` |
| **Aggregation** | `A ◇─── B` | A has B, shared | `Team` has `Players` |
| **Composition** | `A ◆─── B` | A owns B, exclusive | `Order` owns `OrderItem` |
| **Inheritance** | `A ──▷ B` | A is a B | `SavingsAccount` is an `Account` |
| **Realization** | `A ┄┄▷ B` | A implements interface B | `EmailNotifier` implements `Notifier` |
| **Dependency** | `A ┄┄▶ B` | A transiently uses B | `OrderService` depends on `OrderRepository` |

In ASCII we'll use a simpler convention throughout the case studies:

```
A ─── B    association
A ◇── B    aggregation (shared has-a)
A ◆── B    composition (exclusive owns)
A ──▷ B    inheritance
A ┄┄▷ B    realization (implements)
```

### Multiplicities

A relationship has a *cardinality* at each end:

```
Order  1 ◆──── *  OrderItem
       one Order owns zero-or-more OrderItems
```

Common multiplicities: `1` (exactly one), `*` (any number), `0..1` (zero or one), `1..*` (one or more), `n` (fixed count, e.g., a Board has exactly 64 Boxes).

Mark multiplicities on the diagram — they capture business rules. "A member can hold up to 5 books at a time" → `Member 1 ── 0..5 BookLending`.

## A worked extraction — Library Management

Requirements (abbreviated):

> R1. Members can borrow books.
> R2. Each book has an ISBN, title, author, subject.
> R3. There can be multiple copies of a book.
> R4. Each copy has a unique barcode.
> R5. Members can reserve unavailable books.
> R6. Maximum 5 books per member at a time.
> R7. Maximum 10-day borrow period.
> R8. Fines are levied for overdue books.
> R9. Members search by title, author, subject, publication date.

Nouns (circled): member, book, ISBN, title, author, subject, copy, barcode, reservation, borrow-record, fine, search-query.

Verbs: borrow, reserve, search, return, fine.

Filter to candidate classes:

- `Member` — entity, has state (loans, fines).
- `Book` — entity, the abstract title.
- `BookItem` — entity, a specific copy with barcode and rack.
- `BookLending` — entity, the act of a loan; contains issue date, due date, fine.
- `BookReservation` — entity, the act of a waitlist hold.
- `Fine` — could be a class or an attribute of `BookLending`. We'll make it a class because it has its own lifecycle.
- `Catalog` — entity, the index over books.
- `Author` — value-object, encapsulates a person who wrote a book.
- `Rack` — entity, a physical location.
- `Address` — value-object, plain data.
- `Person` — abstract base, shared by `Member` and `Librarian`.
- `Notification` — entity, a sent message.

Relationships:

```
Library  ◆──── *  Rack            (library owns racks)
Library  ◆──── *  Catalog         (library owns its catalogue)
Library  ◇──── *  Member          (library has members; members exist beyond)
Book     1 ──── *  BookItem        (a book has many copies)
BookItem 1 ──── 0..1 BookLending   (a copy is loaned at most once at a time)
BookItem 1 ──── 0..1 BookReservation
Member   1 ──── 0..5 BookLending   (max 5 borrowed)
Member   ──▷  Person
Librarian ──▷ Person
Notifier ┄┄▷  EmailNotifier        (interface)
```

Already the design is taking shape. Each requirement is traceable to one or more boxes and edges.

## Choosing attributes and methods

Once you have classes, fill in their attributes and methods.

**Attributes:**

- One per fact about the entity.
- Use types, not raw strings, where possible. `LocalDate dueDate`, not `String due`.
- Mark visibility — most attributes are private; expose via methods.

**Methods:**

- One per use case the class participates in.
- Names should be domain verbs: `borrow()`, `renew()`, `cancel()`.
- Return concrete types or status enums; avoid booleans for outcomes ("did it work?") when an enum says more (`ReturnStatus.SUCCESS / INSUFFICIENT_FUNDS / NO_AVAILABILITY`).

Don't list every getter/setter in your class diagram — only the **meaningful** methods. The interview won't care that you remembered `getName()`.

## Identifying enums and value types

Two often-overlooked design choices.

### Enums

Any closed set of states or kinds is an enum candidate.

```
enum BookStatus  { AVAILABLE, RESERVED, LOANED, LOST }
enum AccountStatus { ACTIVE, CLOSED, BLACKLISTED, BLOCKED }
enum PaymentStatus { UNPAID, PENDING, COMPLETED, REFUNDED }
```

Mention these explicitly in your class diagram or as a "constants and enums" callout box. They are part of the design, not an afterthought.

### Value types

Anything that has no identity and is distinguishable purely by content is a value type:

- `Address` — street, city, state, ZIP.
- `Money` — amount + currency.
- `DateRange` — start + end.
- `Quantity` — number + unit.

Value types should be **immutable**. They simplify reasoning, are safe to share, and reduce bugs around accidental mutation.

## The smell list — when your class model is wrong

- **A class with no methods.** Probably a data bag — see if it should be a value object or merged with the class that operates on it.
- **A class with only static methods.** Probably a utility — fine if genuinely stateless, but check whether the operations belong on a domain object.
- **An "And" class.** `UserAndPreferences` is two classes pretending to be one.
- **A "Manager" or "Service" class with vague responsibility.** Often a god-object; redistribute.
- **Two classes that always change together.** Probably one concept split prematurely.
- **A subclass that no one uses polymorphically.** The hierarchy isn't earning its keep — flatten.

## Common pitfalls

- **Too many classes too early.** Start with five to ten; add as use cases demand. A first-pass diagram with thirty boxes is unreadable.
- **Forgetting the user roles.** `Customer`, `Admin`, `Operator` — easy to skip if the system feels "automated".
- **Mixing entity and process.** An `Order` is an entity; "order placement" is a process. The process is an operation on the entity, not a separate class.
- **Modelling external systems as full classes.** "PaymentGateway" is an interface to an external service — model it as a small adapter, not a deep hierarchy.

## Summary

| Step | Output |
|---|---|
| Circle nouns in requirements | Candidate class list |
| Filter for entity vs. value vs. external | Reduced list |
| Pick abstraction (concrete / abstract / interface) | Type kind per class |
| Identify relationships and multiplicities | UML edges |
| Define attributes and key methods | Class bodies |
| Pull enums and value types | Constants + value objects |
| Smell-check | Iterate |

The class diagram is your design's centre of gravity. Spend the time to get it right.

Next: [Patterns in Practice](./04-patterns-in-practice.md) — how to apply named design patterns once you have a class diagram.
