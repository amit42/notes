# 1.1 — SOLID: Five Principles That Shape Every OO Design

> The SOLID acronym, coined by Robert C. Martin, captures five principles that distinguish OO code that survives change from OO code that rots. Internalising them is the prerequisite for everything else in this tome — every class diagram you draw and every pattern you pick is, at root, an application of one or more SOLID principles.

## Why SOLID matters

When code violates these principles, three pathologies show up:

- **Rigidity.** A small change in one place cascades into edits across many files.
- **Fragility.** Edits break things that look unrelated — the classic "you fixed a bug and now login is broken."
- **Immobility.** You can't reuse a useful module elsewhere because it's tangled with too much context.

A surprising amount of software-engineering folklore — "favour composition", "program to interfaces", "small modules", "loose coupling" — collapses into one or more SOLID principles. Knowing them by name means you can explain *why* a design is good (or call out *why* it isn't) in technical reviews.

## S — Single Responsibility Principle (SRP)

> A class should have one, and only one, reason to change.

The "reason to change" framing is more useful than "does only one thing". A `User` class that holds profile data, hashes passwords, *and* serialises itself to JSON has three reasons to change: the data model, the security policy, and the wire format. Three things, three teams, three release cadences — collapsed into one class.

Apply SRP by asking: *which stakeholder owns this concern?* If two methods serve different stakeholders, they probably belong in different classes.

```java
// Violates SRP — two responsibilities welded together
class Invoice {
    void calculateTotal();   // billing concern
    void printToPdf();       // formatting concern
    void emailToCustomer();  // notification concern
}

// Better — each class is owned by one concern
class Invoice           { double total(); }
class InvoicePdfWriter  { void write(Invoice i, OutputStream out); }
class InvoiceMailer     { void send(Invoice i, String to); }
```

In our [Library Management case study](../05_Case_Studies_Domain_Modeling/01-library-management.md) we split `BookLending` (manages checkouts) from `BookReservation` (manages waitlist holds) from `Fine` (computes overdue penalties) for exactly this reason — each one changes for its own reason.

## O — Open/Closed Principle (OCP)

> Software entities should be **open for extension, closed for modification**.

The intent is that adding new behaviour shouldn't require editing already-working classes. You add a subclass, a strategy, a plugin — but you don't reach into proven code to bolt on a new branch.

The canonical violation is the **type-switch antipattern**:

```java
// Violates OCP — every new vehicle type forces edits here
double feeFor(Vehicle v) {
    if (v.type == CAR) return 4.0;
    if (v.type == TRUCK) return 6.0;
    if (v.type == MOTORBIKE) return 2.0;
    // adding ELECTRIC means editing this method
}
```

The OCP-respecting version moves the variation into the type:

```java
abstract class Vehicle { abstract double fee(); }
class Car        extends Vehicle { double fee() { return 4.0; } }
class Truck      extends Vehicle { double fee() { return 6.0; } }
class Motorbike  extends Vehicle { double fee() { return 2.0; } }
// Adding Electric: write a new class. Don't touch Car/Truck/Motorbike.
```

In the [parking lot](../05_Case_Studies_Domain_Modeling/02-parking-lot.md) we exploit OCP for both `Vehicle` and `ParkingSpot` hierarchies — and the moment the requirement says "now support electric charging", we add `ElectricSpot` without touching anything else.

A nuance: OCP is *not* dogma. If you have one place that switches on type and you're sure no more variants will appear, a switch is fine. OCP earns its keep where variation is genuinely open-ended.

## L — Liskov Substitution Principle (LSP)

> Subtypes must be substitutable for their base types.

Stated more practically: if `Bird` has `fly()`, don't subclass `Penguin extends Bird` if penguins can't fly. The classic example — `Square extends Rectangle` — fails because setting width on a Square also changes height, breaking the Rectangle contract.

LSP violations are insidious because the compiler is happy. Test code may pass too. The pain shows up at runtime, often as `UnsupportedOperationException` or as silent wrong behaviour deep in a pipeline.

The signs your hierarchy violates LSP:

- A subclass throws `UnsupportedOperationException` from an inherited method.
- A subclass overrides a method to do nothing.
- A subclass returns weaker results (e.g., the parent says "returns non-null", the child returns null).
- A subclass tightens a precondition (e.g., parent accepts any int, child requires positive).
- A subclass weakens a postcondition.

When LSP would be violated, the fix is usually to **drop the inheritance**:

```java
// Before — violates LSP
class Bird { void fly(); }
class Penguin extends Bird { void fly() { throw ...; } }

// After — split by capability
interface Bird { ... }
interface FlyingBird extends Bird { void fly(); }
class Sparrow  implements FlyingBird { ... }
class Penguin  implements Bird { ... }
```

In the [Chess case study](../07_Case_Studies_Games/01-chess.md) every `Piece` subclass — `King`, `Queen`, `Knight` — honours the contract `canMove(board, start, end)`. None secretly throws or refuses to answer. Compare to a sloppier design where `Piece.canMove` was promised but `Pawn` quietly disabled it — that fails LSP and breaks the game engine that polymorphically dispatches over `Piece`.

## I — Interface Segregation Principle (ISP)

> Clients should not be forced to depend on methods they don't use.

ISP says: prefer **many small, focused interfaces** over one fat one. A class that implements `MegaInterface` with thirty methods is forced to provide thirty methods, most of which it will throw or no-op.

```java
// Violates ISP
interface MultiFunctionPrinter {
    void print(Doc d);
    void scan(Doc d);
    void fax(Doc d);
    void staple(Doc d);
}
class BasicPrinter implements MultiFunctionPrinter {
    void print(Doc d) { /* real */ }
    void scan(Doc d)  { throw new UnsupportedOperationException(); } // smell
    void fax(Doc d)   { throw new UnsupportedOperationException(); }
    void staple(Doc d){ throw new UnsupportedOperationException(); }
}

// Better — segregate
interface Printer { void print(Doc d); }
interface Scanner { void scan(Doc d); }
interface Fax     { void fax(Doc d); }
class BasicPrinter implements Printer { ... }
class OfficeBeast  implements Printer, Scanner, Fax { ... }
```

ISP is closely related to SRP — both push toward smaller, more focused units. ISP is specifically about *consumer contracts*, where a fat interface forces all consumers to recompile and all implementers to provide stubs for unused methods.

## D — Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

In plain English: don't have your `OrderService` directly `new` up a `MySqlOrderRepository`. Have `OrderService` depend on an `OrderRepository` *interface*, and inject the concrete implementation.

```java
// Violates DIP — high-level service hardcodes low-level detail
class OrderService {
    MySqlOrderRepository repo = new MySqlOrderRepository(); // concrete
}

// Honours DIP — service depends on abstraction
interface OrderRepository { Order find(String id); void save(Order o); }
class MySqlOrderRepository implements OrderRepository { ... }
class OrderService {
    private final OrderRepository repo;
    OrderService(OrderRepository repo) { this.repo = repo; }
}
```

DIP enables:

- **Testability.** `OrderService` can be unit-tested with an in-memory fake.
- **Substitution.** Swap MySQL for PostgreSQL or DynamoDB without touching `OrderService`.
- **Layering.** Business logic doesn't import infrastructure concerns.

DIP is the principle that makes dependency-injection containers (Spring, Dagger, Guice) make sense. They wire abstractions to concrete implementations at startup so the business code stays clean.

In the [Stock Brokerage case study](../07_Case_Studies_Games/03-online-stock-brokerage.md) the `StockExchange` interaction is wrapped in a `StockExchange` class so the business logic never reaches into the broker's REST API directly. Mocking `StockExchange` in tests is then trivial.

## How the five interact

SOLID principles aren't independent — they're a system:

- **SRP** decides where to draw class boundaries.
- **OCP** decides how to make those boundaries extensible.
- **LSP** ensures inheritance hierarchies actually let you swap subtypes.
- **ISP** keeps interfaces from bloating.
- **DIP** keeps dependencies pointing toward abstractions.

You can think of them as concentric: SRP and ISP shape modules; OCP and LSP shape inheritance; DIP shapes how modules are wired together.

## Common pitfalls

- **Cargo-culting SRP.** Splitting every class into ten micro-classes makes code harder to read, not easier. SRP is about reasons-to-change, not method counts.
- **OCP-ism.** Don't pre-emptively introduce abstract base classes "just in case". Wait for the second concrete need; *then* extract.
- **LSP via runtime checks.** Adding `if (this instanceof Penguin)` to handle a violation is the antipattern — fix the hierarchy.
- **ISP by accident.** Java interfaces with default methods can hide a fat interface; check what implementers must actually override.
- **DIP without DI.** DIP doesn't require a framework. Constructor injection — passing collaborators as constructor arguments — is enough.

## Summary

| Principle | Plain English | Test |
|---|---|---|
| S — Single Responsibility | One reason to change per class | Two stakeholders edit the same file → SRP smell |
| O — Open/Closed | Add behaviour without editing | Adding a feature requires editing existing branches → OCP smell |
| L — Liskov Substitution | Subtypes honour parent contracts | Subclass throws or no-ops → LSP smell |
| I — Interface Segregation | Small, role-focused interfaces | Implementer throws on most methods → ISP smell |
| D — Dependency Inversion | Depend on abstractions, not concretes | High-level module imports a database driver → DIP smell |

Cross-reference: principles 1, 2, 4 of the [Software Design Patterns intro](../02_Design_Patterns/01-introduction-and-principles.md) — separate what varies, program to an interface, encapsulate behaviour — are restatements of OCP and DIP. The patterns book covers how to *implement* these principles via specific named structures.

Next: [DRY, KISS, YAGNI](./02-dry-kiss-yagni.md) — three principles that constrain the *amount* of design rather than its shape.
