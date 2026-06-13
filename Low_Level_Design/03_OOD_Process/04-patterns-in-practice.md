# 2.4 — Patterns in Practice

> Named design patterns are the *vocabulary* of OOD. Saying "this is a Strategy" tells a reviewer the structure, the trade-offs, and the conventional naming in one word. This chapter is a practical guide to which patterns recur most often in LLD interviews, how to spot the right one, and — crucially — when *not* to use them.

This chapter assumes you've at least skimmed the [Software Design Patterns book](../02_Design_Patterns/00_Index.md) in this collection. We don't re-derive each pattern; we focus on **selection**.

## The top eight in LLD interviews

Across the case studies in this tome, eight patterns dominate. Memorise these.

### 1. Strategy

**When:** multiple interchangeable algorithms, chosen at runtime.

```java
interface PricingStrategy { double price(int hours); }
class TieredHourly implements PricingStrategy { ... }
class FlatRate     implements PricingStrategy { ... }
class WeekendRate  implements PricingStrategy { ... }

class ParkingLot {
    private PricingStrategy pricing;
    void setPricing(PricingStrategy s) { this.pricing = s; }
}
```

LLD usages:
- Parking lot pricing rules.
- Movie booking payment methods (`PayWithCard`, `PayWithCash`, `PayWithCoupon`).
- Stack Overflow notification channels.

**Don't use it when:** the variation is data, not algorithm. Two pricing tiers that differ only in constants don't need two strategy classes — they need one parameterised class.

### 2. Factory (Method or Simple)

**When:** the type of object to create depends on input or context, and you want to hide the choice from callers.

```java
class VehicleFactory {
    static Vehicle from(String licensePlate) {
        // Look up DB, decide whether Car / Truck / Motorcycle
    }
}
```

LLD usages:
- Creating the right `ParkingSpot` for a vehicle type.
- Creating the right `Order` subclass (`MarketOrder`, `LimitOrder`).
- Building `Notification` objects of the right channel.

**Don't use it when:** there's only one type. Plain construction is fine.

### 3. Singleton

**When:** exactly one canonical instance must exist (a global resource, a registry, a connection pool).

```java
class StockExchange {
    private static StockExchange instance;
    private StockExchange() { }
    public static synchronized StockExchange get() {
        if (instance == null) instance = new StockExchange();
        return instance;
    }
}
```

LLD usages:
- `StockExchange` in the brokerage system.
- `Catalog` in the library (one library, one catalogue).
- `Configuration`, `Logger`.

**Don't use it when:** you can pass the object via constructor injection instead. Singletons are *globally* accessible, and that's a coupling antipattern. Use sparingly; some shops ban them.

### 4. Observer

**When:** many objects should react to a state change in one.

```java
interface Listener { void onUpdate(Event e); }
class Subject {
    private final List<Listener> listeners = new ArrayList<>();
    void subscribe(Listener l) { listeners.add(l); }
    protected void notify(Event e) { listeners.forEach(l -> l.onUpdate(e)); }
}
```

LLD usages:
- Watchlists in the [stock brokerage](../07_Case_Studies_Games/03-online-stock-brokerage.md) — many users watching one stock.
- Reservation completion in the [library](../05_Case_Studies_Domain_Modeling/01-library-management.md) — notify the next member when a book returns.
- Badge awards in [Stack Overflow](../06_Case_Studies_Concurrent_Systems/02-stack-overflow.md).

**Don't use it when:** there's exactly one consumer. Direct call is simpler.

### 5. State

**When:** an object's behaviour changes substantially based on its internal state, and the transitions are non-trivial.

```java
interface BookingState {
    void confirm(Booking b);
    void cancel(Booking b);
}
class PendingState  implements BookingState { ... }
class ConfirmedState implements BookingState { ... }
class CancelledState implements BookingState { ... }
```

LLD usages:
- `Booking` in hotel / movie booking — states like REQUESTED, PENDING, CONFIRMED, CHECKED_IN, CANCELED.
- `Game` in chess — states like ACTIVE, BLACK_WIN, WHITE_WIN, FORFEIT.
- `Order` in brokerage — OPEN, PARTIALLY_FILLED, FILLED, CANCELLED.

**Don't use it when:** the states are just enum values with no per-state behaviour. A `BookingStatus` enum + a few if/switches is simpler than the full pattern.

### 6. Command

**When:** you want to encapsulate a request as an object — for queueing, logging, undo, or transactional dispatch.

```java
interface Transaction { void execute(); }
class Withdraw  implements Transaction { ... }
class Deposit   implements Transaction { ... }
class Transfer  implements Transaction { ... }
```

LLD usages:
- ATM transactions — `Withdraw`, `Deposit`, `BalanceInquiry`, `Transfer` as Command objects, executed and logged.
- Chess `Move` — each move is a command, retained in a log.
- Restaurant order modifications.

**Don't use it when:** you have a function that's called once and forgotten. Commands earn their keep when *you store, queue, or replay them*.

### 7. Composite

**When:** you have a tree of similar objects and want to treat individual nodes and groups uniformly.

```java
interface MenuComponent { String name(); double price(); void display(); }
class MenuItem    implements MenuComponent { ... }       // leaf
class MenuSection implements MenuComponent {              // composite
    List<MenuComponent> children;
    public void display() { children.forEach(c -> c.display()); }
}
```

LLD usages:
- Restaurant `Menu` → `MenuSection` → `MenuItem`.
- File systems (folders / files).
- UI component trees.

**Don't use it when:** the structure is flat. A list of items isn't a composite.

### 8. Builder

**When:** constructing a complex object with many optional parameters.

```
Movie m = new MovieBuilder()
    .title("Inception")
    .language("English")
    .genre(SCIFI)
    .durationMinutes(148)
    .build();
```

LLD usages:
- Movie / cinema-hall configuration objects with many fields.
- Test fixture construction.
- Configuration loading.

**Don't use it when:** you have two or three constructor parameters. Plain construction is fine.

## Less-frequent but worth knowing

| Pattern | When to use |
|---|---|
| **Adapter** | Wrap a legacy or third-party API to fit your interface |
| **Decorator** | Add responsibility dynamically (e.g., add SMS notification on top of email) |
| **Proxy** | Lazy load, access control, remote call wrapping |
| **Facade** | Hide a complex subsystem behind a simpler entry point |
| **Iterator** | Traverse a collection without exposing its internals |
| **Mediator** | Centralise complex N-to-N communication (e.g., a chat-room hub) |
| **Memento** | Capture and restore object state (undo, snapshots) |
| **Template Method** | Skeleton in base, fill steps in subclass |
| **Chain of Responsibility** | Multiple handlers tried in order (request approval workflows) |

## How to *say* you're using a pattern

Interviewers value the *naming* — but the wrong invocation hurts more than no invocation. Three guidelines.

**1. Name it once, briefly.** "I'll use Strategy for pricing so we can swap algorithms." Don't lecture.

**2. Show its use in the class diagram.** Annotate "«strategy»" or just point to the abstract type + concrete implementations.

**3. Don't bolt a pattern on if it doesn't fit.** "Let me apply the Visitor pattern here" — only if you have a closed structure and an open set of operations. Otherwise it's overhead.

## The mapping from problem shapes to patterns

A loose taxonomy for spotting the right pattern from the problem:

```
"swappable algorithm"           → Strategy
"choose subclass at runtime"    → Factory
"only one of these"             → Singleton
"many reactors to one change"   → Observer
"behaviour depends on state"    → State
"request as a thing"            → Command
"tree, treat node + group same" → Composite
"too many constructor params"   → Builder
"wrap an incompatible interface"→ Adapter
"add behaviour at runtime"      → Decorator
"control access to an object"   → Proxy
"simplify a complex subsystem"  → Facade
"walk a collection"             → Iterator
"central hub of communication"  → Mediator
"undo / snapshot"               → Memento
"pipeline of handlers"          → Chain of Responsibility
"shared skeleton, custom steps" → Template Method
"open operations on closed types"→ Visitor
```

## Anti-patterns and pattern abuse

Pattern abuse is a real failure mode. Three to watch.

**1. Singleton-ising stateful services.** It tightly couples consumers to a global; testing is harder; concurrency bugs lurk. Prefer dependency injection.

**2. Strategy for everything.** A `LoggerStrategy`, `FormatterStrategy`, `EmitterStrategy` — when really you just need one `Logger` class. If there's no second concrete algorithm in sight, you don't need Strategy.

**3. Builder for two-field objects.** Don't write `new PointBuilder().x(3).y(5).build()`. Use `new Point(3, 5)`.

The general antidote: **before naming a pattern, ask: would a junior engineer reading this code agree it's clearer with the pattern than without?** If no, drop it.

## A note on language idioms

Modern languages reduce the need for some patterns:

- **First-class functions and lambdas** in Java, Kotlin, Python, JavaScript reduce the need for Strategy and Command as full classes. A `Function<Vehicle, Double>` can replace a `PricingStrategy` interface.
- **Closures** simplify Observer — a callback is enough; no need for a full `Listener` interface.
- **Pattern matching** (Java 21+, Scala, Rust) reduces the need for some uses of Visitor.
- **Dependency-injection containers** (Spring, Dagger) reduce ceremony for DIP.

In an LLD interview, you can mention these idiomatic shortcuts and explain that you'd lean on the language's native features in code, while still naming the underlying pattern when explaining the design.

## Common pitfalls

- **Pattern theatre.** Listing every pattern you can think of, regardless of fit.
- **Hidden patterns.** Using a pattern without naming it — costs you interview credit even if the design is right.
- **Wrong pattern for the symptom.** Don't reach for Singleton when you need DI. Don't reach for State when you need a simple enum.
- **Patterns as architecture.** GoF patterns are class-level structures; they're not "how to build a microservice" or "how to lay out a code base".

## Summary

| Pattern | One-line trigger |
|---|---|
| Strategy | Swappable algorithm |
| Factory | Pick subclass at runtime |
| Singleton | One canonical instance |
| Observer | Many reactors |
| State | Behaviour depends on state |
| Command | Request as object |
| Composite | Tree with uniform handling |
| Builder | Many optional parameters |

Eight patterns cover most of LLD. Master them deeply; reach for the others only when the shape genuinely fits.

Next: [03_UML_and_Diagrams](../04_UML_and_Diagrams/01-class-diagrams.md) — how to render the design in ASCII.
