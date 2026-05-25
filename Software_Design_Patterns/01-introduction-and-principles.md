# 1 — Introduction and OO Design Principles

> Design patterns are reusable solutions to recurring problems. They embody well-tested principles for object-oriented design: program to interfaces, favour composition, encapsulate what varies, keep things loosely coupled. Patterns and principles together are the discipline of writing code that survives change.

## Why patterns

Software problems recur. Once you've solved a "I have many constructors with too many arguments" problem with a Builder, you'll recognise it everywhere. Once you've solved "this object has many subclasses that differ only in one method" with a Strategy, that pattern is in your toolkit forever.

Patterns aren't:
- **Code you copy/paste**. They're conceptual structures.
- **Mandatory**. Use them when they fit; skip them when they don't.
- **A silver bullet**. They have costs (complexity, indirection); use deliberately.

Patterns are:
- **Communication**. Saying "this is a Visitor" tells a peer the design in two words.
- **Tested**. People have used them; the trade-offs are known.
- **Compositional**. Many patterns combine — Factory + Strategy, Observer + Mediator, etc.

## A worked motivation — the Telescoping Constructor antipattern

Consider an `Aircraft` class with one constructor:

```java
public class Aircraft {
  String type;
  Aircraft(String type) { this.type = type; }
}
```

Later, you want to add `color`. You overload:

```java
Aircraft(String type) { ... }
Aircraft(String type, String color) { ... }
```

A month later, add `engineCount`. Then `firstClassSeats`. Then `wingspan`. You end up with:

```java
Aircraft(String type)
Aircraft(String type, String color)
Aircraft(String type, String color, int engineCount)
Aircraft(String type, String color, int engineCount, int seats)
Aircraft(String type, String color, int engineCount, int seats, int wingspan)
```

This is the **Telescoping Constructor antipattern**. Each constructor calls the previous; callers can't tell which parameter is which (`new Aircraft("F-16", null, 1, 0, 47)` — what does `0` mean?). Worse, adding a new parameter requires touching every callsite.

The fix is the **Builder pattern** — covered in the next chapter. The point here: a recurring problem (lots of optional parameters) has a recurring solution (Builder).

## The seven OO design principles

Patterns embody principles. Internalising the principles helps you recognise when a pattern fits.

### 1. Separate what varies from what stays the same

If parts of your code change frequently while other parts are stable, **isolate the volatile parts**. They can change without breaking the stable parts.

Example: payment processing. The "checkout flow" is stable; "which payment provider" changes (Stripe, PayPal, crypto). Wrap each provider behind an interface; isolate the volatile choice.

### 2. Program to an interface, not an implementation

```java
// Bad — couples to concrete class
ArrayList<String> users = new ArrayList<>();

// Good — uses interface
List<String> users = new ArrayList<>();
```

Now you can swap `ArrayList` for `LinkedList` without touching the variable's usage.

This is the principle that makes most patterns work — they all introduce interfaces between caller and callee.

### 3. Encapsulate behaviors

Keep state and the operations on that state together. Don't expose internals and let callers manipulate them directly — that couples callers to your internals.

```java
// Bad
class Order { public List<Item> items = new ArrayList<>(); }
order.items.add(new Item(...));  // caller knows it's a List

// Good
class Order { 
  private List<Item> items = new ArrayList<>();
  public void addItem(Item i) { ... }  // we can change internals freely
}
```

### 4. Favor composition over inheritance

Inheritance is powerful but brittle:

- A change in the parent class affects all children.
- Inheritance creates deep hierarchies that are hard to refactor.
- A subclass inherits everything from its parent, including parts that don't apply.

Composition is more flexible — hold a reference to another object, delegate to it.

```java
// Inheritance-based — fragile
class FlyingFish extends Fish { void fly() { ... } }
class JumpingFish extends Fish { void jump() { ... } }
class FlyingJumpingFish extends ??? { ??? }   // explosion of subclasses

// Composition-based — flexible
class Fish {
  FlyBehavior fly;
  JumpBehavior jump;
  Fish(FlyBehavior f, JumpBehavior j) { ... }
}
```

Several patterns (Strategy, Decorator, Bridge) are direct applications of this principle.

### 5. Loose coupling

Components should know as little about each other as possible. When you change one, the others should be unaffected.

The Observer pattern, for example, lets producers fire events without knowing who's listening — extreme loose coupling.

### 6. Open/Closed Principle

> Classes should be open for extension, closed for modification.

When requirements change, you should be able to add new behavior without modifying existing code. Strategy and Decorator both enable this.

### 7. Shared pattern vocabulary

When you and your team know the patterns by name, you can communicate designs quickly:

> "I'd use a Visitor here for the cross-cutting reporting logic, with a Composite for the structure traversal."

That's two sentences; the team understands the entire design.

## The cost of patterns

A genuine caution: **patterns add indirection**. Indirection adds complexity. Used appropriately, that complexity buys flexibility and maintainability. Used inappropriately, it just adds confusion.

Signs a pattern is being misused:

- **Premature abstraction**: applying a pattern to a problem that doesn't yet exist.
- **Trivial application**: using Strategy for a function that has one implementation.
- **Pattern-by-name**: forcing a pattern because you read about it, not because the design calls for it.

The discipline: **start simple; refactor to a pattern when concrete pain appears**. The pain tells you which pattern fits.

## Patterns are not just for OO languages

The GoF patterns are described in OO terms (Java, C++), but most translate to functional or hybrid languages:

| Pattern | Functional equivalent |
|---|---|
| Strategy | Higher-order function |
| Observer | Reactive streams (RxJS, Reactive Streams) |
| Command | First-class function / closure |
| Iterator | Generators, lazy sequences |
| Visitor | Pattern matching |
| Template Method | Function composition |

A senior engineer recognises the *intent* of a pattern across paradigms.

## SOLID — the modern restatement

The SOLID principles are a popular modern packaging of OO design wisdom:

| Letter | Principle | Means |
|---|---|---|
| **S** | Single Responsibility | Each class does one thing |
| **O** | Open/Closed | Open for extension, closed for modification |
| **L** | Liskov Substitution | Subclasses must be usable as their parent type |
| **I** | Interface Segregation | Many small interfaces > one fat interface |
| **D** | Dependency Inversion | Depend on abstractions, not concretions |

Most patterns satisfy SOLID. Following SOLID often produces pattern-like designs naturally.

## Next

The next three chapters walk through the 23 GoF patterns, grouped by category. Each pattern includes intent, structure, code sketch, when to use, alternatives, and real-world examples.

Read them in order or jump as needed.

→ [Creational Patterns](./02-creational-patterns.md)
→ [Structural Patterns](./03-structural-patterns.md)
→ [Behavioral Patterns](./04-behavioral-patterns.md)
