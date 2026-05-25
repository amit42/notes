# 3 — Structural Patterns

> Structural patterns are concerned with **how classes and objects compose** to form larger structures. They let you assemble objects into flexible, extensible architectures without making them tightly coupled.

The seven structural patterns:

1. **Adapter** — wrap an incompatible interface
2. **Bridge** — decouple abstraction from implementation
3. **Composite** — treat individual and composite objects uniformly
4. **Decorator** — add responsibilities dynamically
5. **Facade** — simplify access to a complex subsystem
6. **Flyweight** — share many fine-grained objects efficiently
7. **Proxy** — control access to another object

---

## 3.1 Adapter

**Intent**: Convert the interface of a class into another interface that clients expect. Adapter lets classes work together that otherwise couldn't because of incompatible interfaces.

### The problem

You have a class `LegacyEnglishSpeaker` that only understands English. You need to use it in a system designed for `FrenchSpeaker`.

```java
interface FrenchSpeaker {
    void parlerFrancais();
}

class LegacyEnglishSpeaker {
    void speakEnglish() { System.out.println("Hello"); }
}
```

You can't change `LegacyEnglishSpeaker` (third-party, legacy). But the system expects `FrenchSpeaker`.

### The solution

Wrap it with an adapter:

```java
class EnglishToFrenchAdapter implements FrenchSpeaker {
    private LegacyEnglishSpeaker english;
    
    public EnglishToFrenchAdapter(LegacyEnglishSpeaker e) {
        this.english = e;
    }
    
    @Override
    public void parlerFrancais() {
        english.speakEnglish();   // delegate; possibly translate
    }
}
```

The adapter is a thin layer that translates between the two interfaces.

### Two flavors

| Flavor | How |
|---|---|
| **Object adapter** | Wraps the adaptee, holds a reference (composition). Most common. |
| **Class adapter** | Inherits from both target and adaptee (requires multiple inheritance — only some languages support it). |

Object adapter is the standard.

### When to use

- Integrating a third-party library with your codebase.
- Wrapping legacy code with a modern interface.
- Making two parallel class hierarchies work together.

### Real-world examples

- `java.io.InputStreamReader` adapts an `InputStream` (byte-oriented) to a `Reader` (character-oriented).
- `Arrays.asList(arr)` adapts a Java array to a `List`.
- The Adapter is **the** pattern for "wrapping a vendor SDK we don't control."

---

## 3.2 Bridge

**Intent**: Decouple an abstraction from its implementation so the two can vary independently.

### The problem

You have a hierarchy that's growing in two directions. Example: **shapes** (Circle, Square, Triangle) that can be **rendered** (vector, raster, ASCII).

Naive: subclass for each combination.

```
Shape
├── VectorCircle
├── VectorSquare
├── VectorTriangle
├── RasterCircle
├── RasterSquare
├── RasterTriangle
├── ASCIICircle
├── ASCIISquare
└── ASCIITriangle
```

3 shapes × 3 renderers = 9 classes. Add one shape or one renderer → 3 more classes. Combinatorial explosion.

### The solution

Split into two hierarchies, connect via composition:

```java
// Implementation hierarchy
interface Renderer {
    void renderCircle(double radius);
    void renderSquare(double side);
}

class VectorRenderer implements Renderer { ... }
class RasterRenderer implements Renderer { ... }
class ASCIIRenderer  implements Renderer { ... }

// Abstraction hierarchy
abstract class Shape {
    protected Renderer renderer;
    Shape(Renderer r) { this.renderer = r; }
    abstract void draw();
}

class Circle extends Shape {
    private double radius;
    Circle(Renderer r, double radius) { super(r); this.radius = radius; }
    void draw() { renderer.renderCircle(radius); }
}

class Square extends Shape { ... }
class Triangle extends Shape { ... }
```

Now: 3 shapes + 3 renderers = 6 classes. Add a shape or renderer → 1 class. Linear, not combinatorial.

### When to use

- Two dimensions of variation that you want to vary independently.
- You'd otherwise see a subclass explosion.
- Implementations need to be swappable at runtime.

### When NOT to use

- One of the dimensions has a fixed, small number of variants.
- The two dimensions are tightly coupled (changes in one always require changes in the other).

### Real-world example

- `java.awt.Toolkit` / `java.awt.peer` — graphical components and their platform-specific implementations.
- JDBC: `Connection` interface vs the implementation per database (MySQL, Postgres, Oracle drivers).

---

## 3.3 Composite

**Intent**: Compose objects into tree structures, then treat individual objects and compositions of objects uniformly.

### The problem

You have a tree-like structure: a directory contains files and other directories. You want to treat them the same way: ask any node for its size, render it, etc.

### The solution

A common interface for leaves (files) and composites (directories):

```java
interface FileSystemEntry {
    long getSize();
    String getName();
}

class File implements FileSystemEntry {
    private String name;
    private long size;
    
    public long getSize() { return size; }
    public String getName() { return name; }
}

class Directory implements FileSystemEntry {
    private String name;
    private List<FileSystemEntry> children = new ArrayList<>();
    
    public long getSize() {
        return children.stream().mapToLong(FileSystemEntry::getSize).sum();
    }
    public String getName() { return name; }
    public void add(FileSystemEntry e) { children.add(e); }
}

// Both treated the same
long totalSize = root.getSize();   // works whether root is File or Directory
```

The recursive call inside `Directory.getSize()` automatically handles arbitrarily nested structures.

### When to use

- Tree structures (file systems, GUI widgets, organizational charts, math expressions).
- You want clients to ignore the difference between leaves and branches.

### Real-world examples

- GUI frameworks: a Panel contains Buttons and other Panels.
- DOM: `Element` and `Document` both implement `Node`.
- Composite pattern is one of the most genuinely useful — recurring in many domains.

---

## 3.4 Decorator

**Intent**: Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

### The problem

You want to add behavior to specific objects (not the whole class) at runtime. Subclassing locks in the behavior at compile time.

Example: a coffee order. You can add milk, sugar, foam, syrup — in any combination. Subclassing every combination explodes.

### The solution

Wrap the object in a series of decorators, each adding behavior:

```java
interface Coffee {
    double cost();
    String description();
}

class SimpleCoffee implements Coffee {
    public double cost() { return 2.00; }
    public String description() { return "coffee"; }
}

abstract class CoffeeDecorator implements Coffee {
    protected Coffee wrapped;
    CoffeeDecorator(Coffee c) { this.wrapped = c; }
}

class WithMilk extends CoffeeDecorator {
    WithMilk(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 0.50; }
    public String description() { return wrapped.description() + ", milk"; }
}

class WithSugar extends CoffeeDecorator {
    WithSugar(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 0.20; }
    public String description() { return wrapped.description() + ", sugar"; }
}

// Usage
Coffee order = new WithSugar(new WithMilk(new SimpleCoffee()));
// "coffee, milk, sugar"   cost = 2.70
```

Each decorator is a new layer. Arbitrarily combinable.

### When to use

- Adding responsibilities at runtime.
- Avoiding subclass explosion from combinations.
- Adding cross-cutting concerns (logging, caching) to specific instances.

### When NOT to use

- The set of combinations is small and stable — subclassing might be simpler.
- The decorators don't interact cleanly (one decorator depends on knowing about another).

### Real-world examples

- `java.io.BufferedReader(new FileReader(...))` — wraps a Reader to add buffering.
- `java.io.DataInputStream(new BufferedInputStream(new FileInputStream(...)))` — multiple decorators.
- Servlet filters in Java EE.
- Middleware in Express.js / Django / Rails.

---

## 3.5 Facade

**Intent**: Provide a unified, simplified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

### The problem

A complex subsystem with many classes and methods. Clients need only common operations but have to navigate the complexity.

### The solution

A single class that orchestrates the subsystem, exposing one simple interface:

```java
// Complex subsystem
class Compiler {
    void parse(File source) { ... }
    void analyze(Tree tree) { ... }
    void optimize(Tree tree) { ... }
    void generateBytecode(Tree tree) { ... }
    void linkLibraries(Bytecode b) { ... }
    void writeOutput(Bytecode b, File output) { ... }
}

// Facade
class CompilerFacade {
    private Compiler compiler = new Compiler();
    
    public void compile(File source, File output) {
        Tree t = compiler.parse(source);
        compiler.analyze(t);
        compiler.optimize(t);
        Bytecode b = compiler.generateBytecode(t);
        compiler.linkLibraries(b);
        compiler.writeOutput(b, output);
    }
}

// Caller — just one method
new CompilerFacade().compile(source, output);
```

The Facade doesn't hide the subsystem (you can still access `Compiler` directly if needed); it just makes the common path simple.

### When to use

- A complex subsystem you want to make easy to use.
- You want to decouple clients from subsystem internals.
- You want to layer your code — facades become the layer boundary.

### Difference from Adapter

| Adapter | Facade |
|---|---|
| Wraps **one** class with an incompatible interface | Wraps **many** classes with a simpler interface |
| Goal: compatibility | Goal: simplicity |

### Real-world examples

- Most "client libraries" for cloud services are facades over many lower-level API calls.
- Spring's `JdbcTemplate` is a facade over JDBC's verbose API.
- jQuery (historically) was a facade over messy browser DOM APIs.

---

## 3.6 Flyweight

**Intent**: Use sharing to support large numbers of fine-grained objects efficiently.

### The problem

You need many small objects, but they're chewing up memory because each carries duplicated state.

Example: a word processor with 100,000 characters. Each character has a font, size, color, etc. If you give each character its own object holding all this state, you allocate huge memory for redundant data.

### The solution

Separate the state into **intrinsic** (shared) and **extrinsic** (per-instance):

- **Intrinsic state**: shared across many instances (the font face, the character glyph).
- **Extrinsic state**: unique per usage (the position in the document).

Cache the intrinsic-state objects (Flyweights) and reuse them.

```java
// Flyweight — shared
class CharacterGlyph {
    private char ch;
    private Font font;
    // ... heavy data shared across many uses
}

// Flyweight factory — cache
class GlyphFactory {
    private Map<String, CharacterGlyph> cache = new HashMap<>();
    
    public CharacterGlyph get(char c, Font f) {
        String key = c + "_" + f.getName();
        return cache.computeIfAbsent(key, k -> new CharacterGlyph(c, f));
    }
}

// Usage — many character positions share few CharacterGlyph instances
for (int i = 0; i < 100000; i++) {
    CharacterGlyph glyph = factory.get(text.charAt(i), currentFont);
    glyph.render(positionX[i], positionY[i]);   // position is extrinsic
}
```

### When to use

- You're creating many objects that consume lots of memory.
- Much of their state can be made intrinsic / shared.
- Object identity isn't important (clients can't tell two shared instances apart).

### Real-world examples

- `Integer.valueOf(n)` caches small Integer values (-128 to 127). `Integer.valueOf(100) == Integer.valueOf(100)` is true (same object).
- `String.intern()` is a flyweight for string instances.
- Text rendering in word processors / browsers.

---

## 3.7 Proxy

**Intent**: Provide a surrogate or placeholder for another object to control access to it.

### Four common kinds of proxies

| Kind | Purpose |
|---|---|
| **Virtual proxy** | Lazy-load expensive objects on first access |
| **Remote proxy** | Local stand-in for an object that lives across a network |
| **Protection proxy** | Access control / authorization checks |
| **Smart proxy** | Add behavior to method calls (logging, caching, ref counting) |

### Implementation

```java
interface Image {
    void display();
}

class RealImage implements Image {
    private String filename;
    
    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();   // expensive!
    }
    
    private void loadFromDisk() { ... }
    
    public void display() { ... }
}

class ProxyImage implements Image {
    private String filename;
    private RealImage realImage;   // lazily created
    
    public ProxyImage(String filename) {
        this.filename = filename;
    }
    
    public void display() {
        if (realImage == null) {
            realImage = new RealImage(filename);   // load only when needed
        }
        realImage.display();
    }
}

// Usage
Image img = new ProxyImage("huge.jpg");   // cheap; nothing loaded yet
// ... later
img.display();   // triggers load on first display
img.display();   // already loaded; instant
```

### Proxy vs Decorator

Both wrap an object and add behavior. Difference: **intent**.

- **Decorator**: add functionality.
- **Proxy**: control access (delay, restrict, remote).

You'd never call a Decorator a Proxy or vice versa, even if the code looks similar.

### When to use

- Lazy loading of expensive resources (DB, network, memory-heavy assets).
- Caching the result of expensive method calls.
- Access control to restricted operations.
- Logging or metrics around method calls.
- Local references to remote objects (RPC stubs).

### Real-world examples

- Hibernate / JPA: lazy-loaded entities are proxies.
- gRPC client stubs: each method call becomes a remote RPC.
- AOP (Aspect-Oriented Programming) in Spring: cross-cutting concerns added via dynamic proxies.
- Java RMI: remote objects are accessed via local proxies (stubs).

---

## Wrap-up

The seven structural patterns each solve a different composition problem:

| Pattern | Problem |
|---|---|
| Adapter | Two incompatible interfaces |
| Bridge | Two dimensions of variation, avoid subclass explosion |
| Composite | Trees of leaves and branches treated uniformly |
| Decorator | Add behavior dynamically, no subclass explosion |
| Facade | Simplify access to a complex subsystem |
| Flyweight | Many objects with shared state, save memory |
| Proxy | Control access to another object |

Pick by what you're trying to compose. Don't pick a Proxy when you mean a Decorator; the difference matters when other engineers read your code.

Next: behavioral patterns.
