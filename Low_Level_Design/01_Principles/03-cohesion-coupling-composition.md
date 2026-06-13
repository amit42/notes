# 1.3 — Cohesion, Coupling, and Composition

> SOLID gives you principles for individual classes. This chapter steps back to the **shape of the module graph** — how tightly related are the things *inside* a class (cohesion), how entangled are *different* classes (coupling), and when should you reach for **composition** instead of inheritance. These are the vocabulary you use to defend or critique a design at the whiteboard.

## Cohesion — what belongs together

Cohesion measures *how closely the responsibilities of a single module are related to each other*. High cohesion is good; low cohesion is a smell.

### A spectrum from worst to best

Computer-science textbooks rank cohesion on roughly seven levels. The ones you'll encounter in practice:

- **Coincidental** (worst). Members live together for no reason. The classic `Utils` class.
- **Logical.** Members are loosely grouped by category — "all I/O helpers" — but don't share data or invariants.
- **Temporal.** Things that happen at the same time, like "startup initialisers", lumped into one module.
- **Procedural.** Methods called in sequence to perform a task — but the module doesn't own any state.
- **Sequential.** Output of one method feeds the next; the module is a pipeline.
- **Functional** (best). Every member exists to fulfil one well-defined purpose, and they share state and invariants.

In real OOD work you're aiming for **functional cohesion**: each class owns one *concept* and the data plus operations on that concept.

### A cohesion-violation example

```java
// Low cohesion — what is this class about?
class CustomerHelper {
    static String formatName(Customer c);
    static double calculateLoyaltyScore(Customer c);
    static void emailWelcome(Customer c);
    static boolean validateEmail(String email);
    static List<Customer> loadFromDatabase();
}
```

This is "coincidental cohesion" — anything that mentions `Customer` ended up here. The fix is to redistribute:

```java
class Customer        { String displayName(); double loyaltyScore(); }
class CustomerMailer  { void sendWelcome(Customer c); }
class EmailValidator  { boolean validate(String email); }
class CustomerRepository { List<Customer> findAll(); }
```

Now each class has one job. When the loyalty algorithm changes, you edit one place. When you switch email validators, one place.

### Cohesion in case studies

In the [Library Management System](../05_Case_Studies_Domain_Modeling/01-library-management.md), notice the deliberate split between `Book`, `BookItem`, `BookLending`, and `BookReservation`. They all touch the same domain, but each owns a single concept:

- `Book` — abstract title (ISBN, author, subject).
- `BookItem` — a specific physical copy (barcode, rack location).
- `BookLending` — the act of a member holding a copy.
- `BookReservation` — the act of a member waiting for a copy.

Each is functionally cohesive. Each changes for its own reasons. Compare with a (bad) `Book` class that contains lending status, reservation queue, and the physical rack — change anything, edit everything.

## Coupling — what depends on what

Coupling measures *how much one module depends on another*. Low coupling is good; high coupling is a smell. The principles below are mostly about **localising** changes — when you edit one thing, how many other things must you touch?

### A spectrum from worst to best

- **Content coupling** (worst). One module reaches into another's private state. Almost impossible in modern OO; mostly seen with reflection abuse or `friend` declarations.
- **Common coupling.** Modules share global state. The classic global config, global mutable singleton, etc.
- **External coupling.** Modules depend on the same external data format or protocol.
- **Control coupling.** One module passes a flag that controls another's behaviour. `compute(true, false, true)` calls.
- **Stamp coupling.** Methods pass big composite types when they only need a couple of fields.
- **Data coupling** (best). Modules communicate by passing primitive parameters or small typed values.

### Reducing coupling

Three classic moves:

**1. Dependency injection.** Don't `new` collaborators inside a class; receive them as constructor arguments.

```java
// Tight coupling — Service hardcodes Notifier
class OrderService {
    EmailNotifier notifier = new EmailNotifier();
}

// Loose coupling — Service depends on an abstraction, injected
class OrderService {
    private final Notifier notifier;
    OrderService(Notifier notifier) { this.notifier = notifier; }
}
```

**2. Events / observer.** Instead of A calling B directly, A emits an event; B subscribes. This is the [Observer pattern](../02_Design_Patterns/04-behavioral-patterns.md). Used in our [Stack Overflow design](../06_Case_Studies_Concurrent_Systems/02-stack-overflow.md) for badge awards — `Question` doesn't know about `Badge`; both observe `Reputation`.

**3. Smaller interfaces.** A consumer that needs only `Repository.findById(...)` shouldn't depend on a `Repository` interface with twenty other methods. Apply ISP.

### Coupling visualised

```
       High coupling (bad)              Loose coupling (good)
       ─────────────────────            ───────────────────────────
       ┌────┐    ┌────┐                 ┌────┐  ──►  ┌──────────┐
       │ A  │◄──►│ B  │                 │ A  │       │ INotifier│◄──┐
       └─┬──┘    └─┬──┘                 └────┘       └──────────┘   │
         ▼         ▼                                                ▼
       ┌────┐    ┌────┐                                    ┌────────────┐
       │ C  │◄──►│ D  │                                    │ EmailNotif │
       └────┘    └────┘                                    └────────────┘
```

Direct concrete references everywhere on the left; the right has consumers depending on a contract, with concrete wiring at edges.

## Composition over inheritance

This is the single biggest design rule that distinguishes "modern OOP" from the 1990s style of building deep class hierarchies. It comes from the GoF book and is reinforced by SOLID and every patterns book since.

### Why inheritance is dangerous

- **It's a strong contract.** A subclass inherits *every* method of its parent, including ones that don't apply.
- **It locks structure at compile time.** You can't change an object's "subclass" at runtime.
- **It cascades changes.** A change in the parent reverberates through every descendant.
- **It tempts hierarchies.** A two-level hierarchy easily grows to three or four levels, and the deeper you go, the harder it is to reason about.
- **It blurs LSP.** Subclasses that don't truly substitute for their parents create the bugs we covered in [SOLID](./01-solid.md).

### Composition fixes most of these

Composition is "has-a" instead of "is-a". Hold a reference to another object; delegate.

```java
// Inheritance — Logger is-an Output
class Logger extends ConsoleOutput {
    void log(String msg) { write("[INFO] " + msg); }
}

// Composition — Logger has-an Output
class Logger {
    private final Output out;
    Logger(Output out) { this.out = out; }
    void log(String msg) { out.write("[INFO] " + msg); }
}
```

The composed version lets you swap `Output` at construction (console, file, network), without inheriting any of `ConsoleOutput`'s other methods.

### A worked composition example — Chess `Piece`

In the [Chess case study](../07_Case_Studies_Games/01-chess.md), `Piece` is an abstract class with subclasses `King`, `Queen`, `Knight`, etc. — that's inheritance, and it's appropriate because:

- All pieces share genuine common behaviour (`isWhite()`, `isKilled()`, `canMove(...)`).
- The set of piece types is closed (six types — chess rules don't change).
- Every subclass honours the `Piece` contract (LSP).

Compare with `Account` in many systems, which "should be subclassed" into `Member`, `Admin`, `Guest`. In modern code we frequently prefer composition:

```java
class Account {
    private final Role role;        // composed
    private final Set<Permission> perms;
}
```

Why? Because roles change, permissions overlap, and "Admin promoted to SuperAdmin" should not require recreating the account object. Composition handles this; inheritance does not.

### When inheritance still wins

- The IS-A relationship is genuine and stable. `Square is a Shape`, `King is a Piece`, `IOException is an Exception`.
- The base class's contract fits *all* subclasses with no awkwardness (LSP-safe).
- You want polymorphism — calling `piece.canMove(...)` and letting the dispatch resolve. Strategy via composition is the alternative, but it's heavier syntax.

The heuristic: **prefer composition; reach for inheritance only when you're modelling a stable taxonomy.**

## Aggregation, composition, and association

These are UML terms — and they correspond to slightly different intents in your code:

- **Association** (uses-a). One class holds a reference to another, but the two have independent lifetimes. A `Driver` may use a `Car`; both exist independently. Drawn as a plain line in UML.
- **Aggregation** (has-a, shared). One class holds another, but the held object may also belong to others. A `Team` has `Players`; players exist before/after the team. Drawn as a hollow diamond.
- **Composition** (owns, exclusive). One class strictly owns another; the part dies when the whole dies. A `House` has `Rooms` that don't exist without the house. Drawn as a filled diamond.

You'll use all three in case studies. In [Library Management](../05_Case_Studies_Domain_Modeling/01-library-management.md), `Library` *composes* `Racks` (racks belong to the library); `Library` *aggregates* `Members` (members exist independently); `BookLending` is *associated* with `Member` (member uses the loan record).

## Common pitfalls

- **God objects.** A class that knows too much, especially central facades like `OrderManager` or `SystemController`. Low cohesion + high coupling. The cure is to extract collaborators.
- **Anaemic domain model.** Classes that hold only data, with all behaviour in separate "services". This often increases coupling because every operation must reach back into the data through a service. Some domains warrant it (CRUD-heavy systems); most don't.
- **Inheritance chains for "code reuse".** Subclassing `BaseEntity` just to get `getId()` is misuse of inheritance for what should be a trait/mixin or a single repository.
- **Composition without delegation.** Holding a reference is half the work; the *delegation* methods that expose meaningful behaviour are the rest. A `Logger` that exposes `getOut()` and leaves callers to use it has accidentally re-coupled them.

## Summary

| Concept | Goal | How |
|---|---|---|
| **High cohesion** | Each class owns one well-defined concept | SRP, redistribute helpers |
| **Low coupling** | Modules can change independently | DI, events, smaller interfaces |
| **Composition over inheritance** | Flexible structure, swappable behaviour | Hold collaborators; delegate; reserve inheritance for true taxonomies |

Together, these three rule the *shape* of a design. SOLID gives you the local rules; cohesion/coupling/composition give you the global rules. Most OOD interview feedback boils down to *"could you make the cohesion higher and the coupling lower?"*

Next: [The OOD Design Loop](../03_OOD_Process/01-the-design-loop.md) — how to apply these principles step by step.
