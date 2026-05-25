# 2 — Creational Patterns

> Creational patterns deal with **how objects are constructed**. They isolate the object-creation logic from the rest of the system, making it easier to swap concrete implementations, manage complex construction, or enforce constraints (like "only one instance").

The five creational patterns:

1. **Builder** — construct complex objects step-by-step
2. **Singleton** — enforce a single instance of a class
3. **Prototype** — create new objects by copying existing ones
4. **Factory Method** — defer instantiation to subclasses
5. **Abstract Factory** — create families of related products

---

## 2.1 Builder

**Intent**: Construct a complex object step by step, separating the construction process from the final representation.

### The problem

The telescoping-constructor antipattern. A class with many optional parameters:

```java
new Aircraft(type, color, engineCount, seats, wingspan, isPassenger);
```

Reads terribly. Callers can't tell what each `null` or `0` means.

### The solution

Move construction to a **Builder** class with one method per attribute. End with `build()`.

```java
public class AircraftBuilder {
    private String type, color;
    private int engineCount, seats;
    
    public AircraftBuilder type(String t)         { type = t; return this; }
    public AircraftBuilder color(String c)        { color = c; return this; }
    public AircraftBuilder engineCount(int n)     { engineCount = n; return this; }
    public AircraftBuilder seats(int n)           { seats = n; return this; }
    
    public Aircraft build() {
        return new Aircraft(type, color, engineCount, seats);
    }
}

// Caller
Aircraft a = new AircraftBuilder()
    .type("Boeing 747")
    .color("white")
    .engineCount(4)
    .seats(416)
    .build();
```

Each method returns `this` for fluent chaining. The `build()` method validates and returns the final object.

### Variants

**With Director**: a separate `Director` class orchestrates the construction sequence. Used when the construction order is itself a domain concept.

```java
class Director {
    private AircraftBuilder builder;
    public Director(AircraftBuilder b) { this.builder = b; }
    
    public void construct(boolean isPassenger) {
        builder.buildCockpit();
        builder.buildEngine();
        builder.buildWings();
        if (isPassenger) builder.buildBathrooms();
    }
}
```

**Without Director**: most modern usage. Builder + fluent chain in the caller.

### When to use

- Object has many optional parameters.
- Construction is complex (multi-step, validation between steps).
- Same construction process should produce different representations.

### When NOT to use

- The object has few parameters; constructor or factory method is simpler.
- Construction is trivial.

### Real-world examples

- `java.lang.StringBuilder`, `StringBuffer`.
- `Stream.Builder` in Java 8+.
- HTTP request builders (`HttpRequest.newBuilder().uri(...).GET().build()` in Java 11+).
- Test data builders.

### Builder vs Abstract Factory

| Builder | Abstract Factory |
|---|---|
| Builds one product step-by-step | Builds families of products |
| Returns the product at the end | Returns each product immediately |
| Cares about construction process | Cares about which family of products |

---

## 2.2 Singleton

**Intent**: Ensure a class has only one instance, and provide a global point of access to it.

### The classic implementation

```java
public class AirforceOne {
    private static AirforceOne instance;
    
    private AirforceOne() {}  // private constructor — no external new
    
    public static AirforceOne getInstance() {
        if (instance == null) {
            instance = new AirforceOne();
        }
        return instance;
    }
}
```

The private constructor prevents external code from calling `new AirforceOne()`. The only way to get an instance is `AirforceOne.getInstance()`.

### Thread-safety problem

The classic implementation is **not thread-safe**:

1. Thread A enters `getInstance()`, sees `instance == null`, starts constructing.
2. Thread A gets context-switched out before assigning.
3. Thread B enters, sees `instance == null`, constructs another.
4. Two singletons exist. Disaster.

### Fix 1 — synchronize the whole method

```java
public static synchronized AirforceOne getInstance() { ... }
```

Safe but slow — every call acquires the lock, even after construction.

### Fix 2 — eager initialization

```java
private static final AirforceOne instance = new AirforceOne();
public static AirforceOne getInstance() { return instance; }
```

Thread-safe by language guarantee (static init runs once). Cost: the singleton exists whether you use it or not.

### Fix 3 — Double-Checked Locking (DCL)

```java
private static volatile AirforceOne instance;

public static AirforceOne getInstance() {
    if (instance == null) {                            // first check (fast)
        synchronized (AirforceOne.class) {
            if (instance == null) {                    // second check
                instance = new AirforceOne();
            }
        }
    }
    return instance;
}
```

Marks `instance` `volatile` so writes are visible across threads. Synchronises only when needed (first call). Used to be the recommended approach.

> **Note**: DCL is considered an antipattern now — JVM startup is fast enough that eager init is usually fine. The `volatile` keyword for DCL requires Java 5+.

### Modern Java — enum-based singleton

```java
public enum AirforceOne {
    INSTANCE;
    
    public void fly() { ... }
}

// Usage
AirforceOne.INSTANCE.fly();
```

JVM guarantees enum values are instantiated exactly once, thread-safely. The simplest, safest singleton.

### When to use

Genuinely:
- Caches with shared state.
- Configuration / registry objects.
- Connection pools.
- Logging.

### When NOT to use (usually)

Singleton is **overused**. Many "singleton" use cases are better as dependency injection:

```java
// Bad — hard to test, tightly coupled
class OrderService {
    void process() { Database.getInstance().query(...); }
}

// Good — DI'd
class OrderService {
    private final Database db;
    OrderService(Database db) { this.db = db; }
    void process() { db.query(...); }
}
```

DI gives you a single instance (the framework wires it) without the global-state problems of singleton:
- Easier to test (inject a mock).
- Easier to evolve (multiple instances if needed later).
- No hidden coupling via global lookup.

For most "singleton" intuitions in modern code: use DI with a singleton-scoped bean.

### Real-world examples in the JDK

- `java.lang.Runtime`
- `java.awt.Desktop`

---

## 2.3 Prototype

**Intent**: Create new objects by **copying** an existing object (the prototype) rather than instantiating from scratch.

### When this is useful

- **Object construction is expensive** (DB queries, network calls). Copying is cheaper.
- **The class isn't known at compile time** (loaded dynamically). You hold a prototype instance and clone it.
- **Reducing subclass explosion**: instead of having `F16VariantA`, `F16VariantB`, ..., have a prototype `F16` and clone-then-configure for each variant.

### Implementation

```java
interface AircraftPrototype {
    AircraftPrototype clone();
    void setEngine(Engine e);
}

class F16 implements AircraftPrototype {
    private Engine engine = new DefaultF16Engine();
    
    @Override
    public AircraftPrototype clone() {
        F16 copy = new F16();
        copy.engine = this.engine;     // shallow copy
        return copy;
    }
    
    @Override
    public void setEngine(Engine e) { this.engine = e; }
}

// Usage
F16 prototype = new F16();
AircraftPrototype f16A = prototype.clone();
f16A.setEngine(new F16AEngine());

AircraftPrototype f16B = prototype.clone();
f16B.setEngine(new F16BEngine());
```

The client gets back the prototype interface; doesn't know it's an F16 specifically. Other classes (Boeing747) could implement the same interface and slot in.

### Shallow vs deep copy

- **Shallow**: the clone shares references to the same nested objects as the prototype. Cheaper but they're linked.
- **Deep**: the clone has its own copies of all nested objects. Safer but slower.

Pick based on whether the nested objects are shared mutable state.

```java
@Override
public AircraftPrototype clone() {
    F16 copy = new F16();
    copy.engine = this.engine.clone();  // deep copy of engine
    return copy;
}
```

### Java's Cloneable

The standard Java mechanism:

```java
public class F16 implements Cloneable {
    @Override
    public F16 clone() throws CloneNotSupportedException {
        return (F16) super.clone();   // shallow copy via Object.clone()
    }
}
```

Caveats:
- `Cloneable` is famously badly designed (Effective Java covers it). The `clone()` method has weird semantics.
- For non-trivial objects, prefer **copy constructors** or **factory methods** that explicitly perform the copy.

### When to use

- Dynamic class loading where you have an instance but not a class reference.
- Highly configurable objects where most "variants" share base state.
- Performance: when copying genuinely beats constructing fresh.

### When NOT to use

- Simple objects — just use a constructor.
- Objects with complex nested references — deep copy gets hard.

---

## 2.4 Factory Method

**Intent**: Define an interface for creating an object, but let subclasses decide which class to instantiate.

### The problem

```java
SomeClass obj = new SomeClass();   // tightly coupled to concrete SomeClass
```

If you ever want to swap `SomeClass` for `OtherClass`, you have to find and change every `new` call. The code is coupled to a specific implementation.

### The solution

A method that returns instances, where subclasses override to choose what to return.

```java
abstract class AircraftFactory {
    abstract Aircraft createAircraft();   // factory method
    
    public Aircraft buildAndConfigure() {
        Aircraft a = createAircraft();
        a.runTests();
        a.fuel();
        return a;
    }
}

class F16Factory extends AircraftFactory {
    @Override
    Aircraft createAircraft() {
        return new F16();
    }
}

class Boeing747Factory extends AircraftFactory {
    @Override
    Aircraft createAircraft() {
        return new Boeing747();
    }
}

// Usage
AircraftFactory factory = pickFactory();
Aircraft a = factory.buildAndConfigure();   // doesn't care which type
```

The base class defines the structure; subclasses fill in *which* concrete object.

### When to use

- A class can't anticipate what type of objects it needs to create.
- The class delegates object creation to subclasses.
- You want to localize the knowledge of which subclass is being used.

### When NOT to use

- A simple constructor is enough.
- You don't need polymorphic creation.

### Real-world examples

- `Calendar.getInstance()` — returns a different `Calendar` subclass per locale.
- `Iterator iterator()` on collections — different implementations per collection type.

---

## 2.5 Abstract Factory

**Intent**: Provide an interface for creating **families** of related or dependent objects without specifying their concrete classes.

### The difference from Factory Method

| Factory Method | Abstract Factory |
|---|---|
| One method, creates one product | Many methods, creates a family of products |
| Subclasses choose what to create | The whole factory class chooses the family |
| Abstracts the creation of a single product | Abstracts the creation of a coordinated set |

### When to use

When you have **groups** of related products that must be used together. Classic example: GUI toolkits — Windows widgets together, macOS widgets together. You don't want to mix.

### Implementation

```java
interface AircraftFactory {
    Engine createEngine();
    Wings createWings();
    Cockpit createCockpit();
}

class F16Factory implements AircraftFactory {
    @Override public Engine createEngine()   { return new F16Engine(); }
    @Override public Wings createWings()     { return new F16Wings(); }
    @Override public Cockpit createCockpit() { return new F16Cockpit(); }
}

class Boeing747Factory implements AircraftFactory {
    @Override public Engine createEngine()   { return new B747Engine(); }
    @Override public Wings createWings()     { return new B747Wings(); }
    @Override public Cockpit createCockpit() { return new B747Cockpit(); }
}

// Caller picks one factory; all created components are consistent.
AircraftFactory factory = new F16Factory();
Engine e = factory.createEngine();
Wings w = factory.createWings();
// e, w are guaranteed compatible F-16 parts
```

The factory guarantees you don't mix an F-16 engine with Boeing-747 wings — a class of bugs avoided entirely.

### When NOT to use

- Just one product, not a family.
- The family is unlikely to expand.

Abstract Factory is overkill for single-product creation. Factory Method or a simple factory function suffices.

### Real-world examples

- `javax.xml.parsers.DocumentBuilderFactory`, which produces `DocumentBuilder` + `DocumentBuilderConfiguration`.
- GUI frameworks: Swing's L&F factories produce coordinated widget sets.

---

## Wrap-up

The five creational patterns each solve a specific construction problem:

| Pattern | Problem |
|---|---|
| Builder | Too many optional parameters; complex multi-step construction |
| Singleton | Enforce one instance |
| Prototype | Cheap copies of existing objects; dynamic loading |
| Factory Method | Decouple from concrete class; let subclass decide |
| Abstract Factory | Coordinated families of related products |

Pick by **the specific problem**. Don't apply a Builder to a 2-param class; don't apply a Singleton to something that doesn't need one global; don't apply Abstract Factory unless you genuinely have families.

Next: structural patterns.
