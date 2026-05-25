# 4 — Behavioral Patterns

> Behavioral patterns deal with **how objects interact and distribute responsibility**. They describe communication patterns and algorithms — who knows whom, who decides what, who reacts to what.

The eleven behavioral patterns:

1. **Chain of Responsibility** — pass a request along a chain
2. **Command** — encapsulate a request as an object
3. **Interpreter** — define a grammar and interpret expressions
4. **Iterator** — sequential access without exposing internals
5. **Mediator** — centralize complex many-to-many interactions
6. **Memento** — capture/restore state without breaking encapsulation
7. **Observer** — notify many objects of state changes in one
8. **State** — change behavior based on internal state
9. **Strategy** — many interchangeable algorithms
10. **Template Method** — algorithm skeleton, subclass fills in steps
11. **Visitor** — operation across a heterogeneous structure

---

## 4.1 Chain of Responsibility

**Intent**: Pass a request along a chain of handlers; each handler decides either to process it or to pass it to the next handler.

### The problem

Multiple objects might handle a request, but you don't know which one in advance. You don't want the sender to know about every possible handler.

### The solution

A linked list of handlers. Each one tries; if it can't, passes to the next.

```java
abstract class ApprovalHandler {
    protected ApprovalHandler next;
    
    public void setNext(ApprovalHandler h) { this.next = h; }
    
    public abstract void approve(int amount);
}

class Supervisor extends ApprovalHandler {
    public void approve(int amount) {
        if (amount <= 1000) System.out.println("Supervisor approved");
        else if (next != null) next.approve(amount);
    }
}

class Manager extends ApprovalHandler {
    public void approve(int amount) {
        if (amount <= 10000) System.out.println("Manager approved");
        else if (next != null) next.approve(amount);
    }
}

class Director extends ApprovalHandler {
    public void approve(int amount) {
        System.out.println("Director approved");
    }
}

// Chain
Supervisor s = new Supervisor();
Manager m = new Manager();
Director d = new Director();
s.setNext(m);
m.setNext(d);

s.approve(50000);   // Supervisor can't; Manager can't; Director does
```

### When to use

- Multiple handlers, decide at runtime which one handles.
- Want to add/remove handlers dynamically.
- Approval workflows, event handling, middleware pipelines.

### Real-world examples

- **Servlet filter chains** in Java EE: each filter handles or passes the request.
- **Middleware** in Express.js, ASP.NET, Rack: same pattern.
- **Logging** with hierarchical loggers (each level handles its appropriate messages).
- **Exception handling**: catch hierarchy.

---

## 4.2 Command

**Intent**: Encapsulate a request as an object, allowing parameterizing clients with different requests, queueing or logging requests, and supporting undoable operations.

### The problem

You want to "schedule a request for later," "log all requests," or "undo the last operation." A function call can't be saved, sent over a network, or queued. An object can.

### The solution

Wrap each operation as a Command object with a uniform interface:

```java
interface Command {
    void execute();
    void undo();
}

class TurnOnLightCommand implements Command {
    private Light light;
    public TurnOnLightCommand(Light l) { this.light = l; }
    public void execute() { light.on(); }
    public void undo()    { light.off(); }
}

class TurnOffLightCommand implements Command {
    private Light light;
    public TurnOffLightCommand(Light l) { this.light = l; }
    public void execute() { light.off(); }
    public void undo()    { light.on(); }
}

// Invoker
class RemoteControl {
    private Command lastCommand;
    public void press(Command c) {
        c.execute();
        lastCommand = c;
    }
    public void undo() {
        if (lastCommand != null) lastCommand.undo();
    }
}

// Usage
Light kitchenLight = new Light();
RemoteControl remote = new RemoteControl();
remote.press(new TurnOnLightCommand(kitchenLight));
remote.undo();
```

### When to use

- Queueing operations.
- Undo/redo functionality.
- Logging changes for replay.
- Macro / scripted operations.
- Parameterizing UI elements (buttons that do different things).

### Real-world examples

- **Undo/redo** in editors.
- **Task queues** (Celery, Sidekiq) — each task is a Command.
- **Database transactions** — each operation is a command that can be rolled back.
- **GUI** — button click = invoke a command object.

---

## 4.3 Interpreter

**Intent**: Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language.

### The problem

You need to evaluate expressions in a small custom language (a DSL).

### The solution

Each grammar rule becomes a class. An expression is a tree of these classes. Evaluation is a recursive traversal.

```java
interface Expression {
    int interpret();
}

class NumberExpression implements Expression {
    private int value;
    public NumberExpression(int v) { value = v; }
    public int interpret() { return value; }
}

class AddExpression implements Expression {
    private Expression left, right;
    public AddExpression(Expression l, Expression r) { left = l; right = r; }
    public int interpret() { return left.interpret() + right.interpret(); }
}

class MultiplyExpression implements Expression {
    private Expression left, right;
    public MultiplyExpression(Expression l, Expression r) { left = l; right = r; }
    public int interpret() { return left.interpret() * right.interpret(); }
}

// Build the expression tree: (2 + 3) * 4
Expression e = new MultiplyExpression(
    new AddExpression(new NumberExpression(2), new NumberExpression(3)),
    new NumberExpression(4)
);
System.out.println(e.interpret());   // 20
```

### When to use

- Simple grammars.
- Custom DSLs (e.g., search filter expressions, business-rule expressions).

### When NOT to use

- Complex grammars — use a parser generator (ANTLR, yacc) instead.
- Performance-critical interpretation — use bytecode compilation.

### Real-world examples

- Regex engines (the regex string is parsed into an expression tree).
- SQL query parsers.
- Java's `Pattern` for regex compilation.

Less commonly used in modern code than most other patterns.

---

## 4.4 Iterator

**Intent**: Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

### The problem

Different collections (array, list, tree, hash table) have different internal structures. You want a uniform way to iterate over any of them.

### The solution

An Iterator object that knows how to traverse a specific collection:

```java
interface Iterator<T> {
    boolean hasNext();
    T next();
}

class ArrayIterator<T> implements Iterator<T> {
    private T[] array;
    private int index = 0;
    
    public ArrayIterator(T[] array) { this.array = array; }
    public boolean hasNext() { return index < array.length; }
    public T next() { return array[index++]; }
}

class LinkedListIterator<T> implements Iterator<T> {
    private Node<T> current;
    
    public LinkedListIterator(Node<T> head) { this.current = head; }
    public boolean hasNext() { return current != null; }
    public T next() {
        T val = current.value;
        current = current.next;
        return val;
    }
}

// Client doesn't care which collection it's iterating
Iterator<String> it = collection.iterator();
while (it.hasNext()) {
    System.out.println(it.next());
}
```

### Two flavors

- **External iterator**: client drives — calls `next()` until done. Java's `Iterator`.
- **Internal iterator**: collection drives — pass a function, it's called for each element. Java's `forEach`, functional `.map()`.

### When to use

- Any collection. Most modern languages have this built in.
- Hiding implementation details of the iteration.

### Real-world examples

- `java.util.Iterator` — the canonical example.
- Python generators with `yield`.
- C# `IEnumerable<T>`.
- JavaScript iterators (`Symbol.iterator`).

Iterator is the most universally-used behavioral pattern.

---

## 4.5 Mediator

**Intent**: Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly.

### The problem

Many objects communicate with each other in a tangled web. Every object knows about every other object. Changes ripple unpredictably.

### The solution

Add a Mediator that all objects talk to instead of each other.

Before:
```
A ↔ B ↔ C ↔ D ↔ A ↔ ...   (mess)
```

After:
```
A ↔ Mediator ↔ B
A ↔ Mediator ↔ C
A ↔ Mediator ↔ D
```

Each object knows only the Mediator. The Mediator routes messages.

### Example

```java
interface ChatRoom {
    void send(String from, String to, String message);
}

class ChatRoomImpl implements ChatRoom {
    private Map<String, User> users = new HashMap<>();
    
    public void register(User u) { users.put(u.getName(), u); }
    
    public void send(String from, String to, String message) {
        users.get(to).receive(from, message);
    }
}

class User {
    private String name;
    private ChatRoom room;
    
    public User(String name, ChatRoom room) {
        this.name = name;
        this.room = room;
    }
    
    public void send(String to, String message) {
        room.send(name, to, message);   // doesn't know about User objects
    }
    
    public void receive(String from, String message) {
        System.out.println(from + " -> " + name + ": " + message);
    }
    
    public String getName() { return name; }
}
```

Users don't reference each other. They reference the ChatRoom.

### When to use

- UI: many widgets that interact (a form where changing one field affects others).
- Chat / messaging systems.
- Event aggregation in complex apps.

### When NOT to use

- Simple two-way interactions — direct reference is fine.

### Real-world examples

- **Air traffic control** (the classic analogy).
- **Message brokers** (in some sense — Kafka mediates between producers and consumers).
- **Event buses** in modern frontends.

---

## 4.6 Memento

**Intent**: Without violating encapsulation, capture and externalize an object's internal state so the object can be restored to this state later.

### The problem

You need to save and restore an object's state — for undo, snapshots, or "what was it 5 minutes ago?" But you don't want to expose its internals to do so.

### The solution

Three roles:

- **Originator**: the object whose state needs saving.
- **Memento**: an opaque snapshot — only the Originator can read its contents.
- **Caretaker**: holds the Memento; doesn't peek inside.

```java
class Editor {
    private String content;
    
    public void type(String text) { content += text; }
    
    public Snapshot snapshot() { return new Snapshot(content); }
    
    public void restore(Snapshot s) { content = s.content; }
    
    public static class Snapshot {
        private final String content;
        private Snapshot(String c) { this.content = c; }
    }
}

class History {
    private List<Editor.Snapshot> snapshots = new ArrayList<>();
    public void push(Editor.Snapshot s) { snapshots.add(s); }
    public Editor.Snapshot pop() { return snapshots.remove(snapshots.size() - 1); }
}

// Usage
Editor e = new Editor();
History h = new History();

e.type("Hello ");
h.push(e.snapshot());
e.type("World");
h.push(e.snapshot());
e.type("!");

e.restore(h.pop());   // back to "Hello World"
e.restore(h.pop());   // back to "Hello "
```

`Snapshot` is opaque — the History can hold it but can't read it.

### When to use

- Undo / redo.
- State snapshots (game saves, document versions).
- Time-travel debugging.

### Real-world examples

- Text editors' undo history.
- Database transactions (savepoints).
- Video game save points.

---

## 4.7 Observer

**Intent**: Define a one-to-many dependency between objects so that when one object changes state, all dependents are notified and updated automatically.

### The problem

Many objects need to react to changes in one object. Hardcoding all the dependent calls couples the source to every consumer.

### The solution

The source maintains a list of observers; observers register themselves; the source notifies all of them on change.

```java
interface Observer {
    void update(String event);
}

class EventSource {
    private List<Observer> observers = new ArrayList<>();
    
    public void subscribe(Observer o) { observers.add(o); }
    public void unsubscribe(Observer o) { observers.remove(o); }
    
    public void notify(String event) {
        for (Observer o : observers) o.update(event);
    }
}

class EmailNotifier implements Observer {
    public void update(String event) { System.out.println("Email: " + event); }
}

class SmsNotifier implements Observer {
    public void update(String event) { System.out.println("SMS: " + event); }
}

// Usage
EventSource source = new EventSource();
source.subscribe(new EmailNotifier());
source.subscribe(new SmsNotifier());
source.notify("Order placed");
```

The source doesn't know who's subscribed; just that someone is.

### When to use

- Any time you have "publish-subscribe" semantics in-process.
- Reactive UIs (DOM events, frontend state libraries).
- Model-view separation.

### Real-world examples

- **Event listeners** in browsers (`addEventListener`).
- **java.util.Observer** (deprecated; replaced by listener interfaces).
- **Reactive frameworks**: RxJava, RxJS, Reactor.
- **Pub/sub in distributed systems** (Kafka, Redis pub/sub) — same pattern at a larger scale.

This is one of the most important patterns. Master it.

### Push vs Pull

When an observer is notified:

- **Push**: the source sends all relevant data with the notification.
- **Pull**: the source notifies; observers ask back for what they need.

Push is more efficient when all observers need the same data. Pull is more flexible when they need different things.

---

## 4.8 State

**Intent**: Allow an object to alter its behavior when its internal state changes. The object will appear to change its class.

### The problem

An object's behavior varies dramatically with its state, and you have many conditionals:

```java
class TrafficLight {
    private String state;
    
    public void next() {
        if (state.equals("red")) state = "green";
        else if (state.equals("green")) state = "yellow";
        else if (state.equals("yellow")) state = "red";
    }
    
    public void canCross() {
        if (state.equals("green")) return true;
        else return false;
    }
}
```

Adding a new state requires touching every method.

### The solution

Each state is its own class. The context holds a reference to the current state object; behavior is delegated.

```java
interface LightState {
    LightState next();
    boolean canCross();
}

class Red implements LightState {
    public LightState next()      { return new Green(); }
    public boolean canCross()     { return false; }
}

class Green implements LightState {
    public LightState next()      { return new Yellow(); }
    public boolean canCross()     { return true; }
}

class Yellow implements LightState {
    public LightState next()      { return new Red(); }
    public boolean canCross()     { return false; }
}

class TrafficLight {
    private LightState state = new Red();
    
    public void next() { state = state.next(); }
    public boolean canCross() { return state.canCross(); }
}
```

Adding a new state = new class. No conditionals to update.

### When to use

- Object behavior depends on its state, with many distinct states.
- State transitions are explicit.
- State-dependent code is large and scattered.

### Real-world examples

- TCP connection (CLOSED → LISTEN → ESTABLISHED → CLOSING → CLOSED).
- Order lifecycle (NEW → PAID → SHIPPED → DELIVERED → CLOSED).
- Game state (MENU → PLAYING → PAUSED → GAME_OVER).

### State vs Strategy

Look alike but differ in **intent**:

| State | Strategy |
|---|---|
| State changes over time | Strategy is selected once |
| Transitions defined within | Selection external |

---

## 4.9 Strategy

**Intent**: Define a family of algorithms, encapsulate each, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

### The problem

You have multiple ways to do the same thing (sort, compress, format, validate). Hardcoding `if/else` chains for which to use is rigid.

### The solution

Each algorithm becomes a Strategy object. The context holds the current strategy and delegates.

```java
interface CompressionStrategy {
    byte[] compress(byte[] data);
}

class ZipCompression implements CompressionStrategy {
    public byte[] compress(byte[] data) { ... }
}

class GzipCompression implements CompressionStrategy {
    public byte[] compress(byte[] data) { ... }
}

class FileCompressor {
    private CompressionStrategy strategy;
    
    public void setStrategy(CompressionStrategy s) { this.strategy = s; }
    public byte[] compress(byte[] data) { return strategy.compress(data); }
}

// Usage
FileCompressor c = new FileCompressor();
c.setStrategy(new ZipCompression());
c.compress(data);
```

### When to use

- Multiple interchangeable algorithms.
- Algorithm selected at runtime.
- Algorithms can be swapped without changing client code.

### In modern languages

In languages with first-class functions, Strategy often collapses to passing a function:

```java
// Java
Collections.sort(list, (a, b) -> a.value - b.value);

// Python
sorted(items, key=lambda x: x.value)
```

The lambda *is* the strategy. No interface, no class hierarchy. Sometimes still useful when the strategy has state or multiple methods.

### Real-world examples

- `Comparator` in Java (sort strategy).
- Compression / encryption libraries letting you pick algorithm.
- Routing strategies in load balancers.

---

## 4.10 Template Method

**Intent**: Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Template Method lets subclasses redefine certain steps without changing the algorithm's structure.

### The problem

Several classes share an algorithm structure but differ in specific steps.

### The solution

Define the algorithm in a base class as a series of method calls. Each step is a separate method; subclasses override the ones that differ.

```java
abstract class DataExporter {
    // The template method
    public final void export() {
        connect();
        fetchData();
        format();
        writeOutput();
        cleanup();
    }
    
    protected void connect()    { /* default behavior */ }
    protected abstract void fetchData();    // must override
    protected abstract void format();       // must override
    protected void writeOutput() { /* default */ }
    protected void cleanup()    { /* default */ }
}

class CsvExporter extends DataExporter {
    protected void fetchData() { ... }
    protected void format()    { ... CSV ... }
}

class JsonExporter extends DataExporter {
    protected void fetchData() { ... }
    protected void format()    { ... JSON ... }
}
```

The base class controls the order; subclasses fill in the variable parts.

### Hollywood Principle

> "Don't call us, we'll call you."

Subclasses don't call the template method; the framework (base class) calls the subclass's overridden methods. Inversion of control.

### When to use

- Common algorithm shared across classes, with specific steps varying.
- Want to prevent subclasses from changing the algorithm's structure (mark the template method `final`).

### Real-world examples

- Java's `AbstractList.subList`, `AbstractMap.entrySet`, etc.
- Servlet's `service()` method (template) and `doGet()`/`doPost()` (subclass hooks).
- Frameworks: many "extend our base class and override these methods" patterns.

### Template Method vs Strategy

| Template Method | Strategy |
|---|---|
| Inheritance-based | Composition-based |
| Steps in fixed order | Whole algorithm is one strategy |
| Subclasses override hooks | Client picks strategy at runtime |

---

## 4.11 Visitor

**Intent**: Represent an operation to be performed on the elements of an object structure. Visitor lets you define a new operation without changing the classes of the elements on which it operates.

### The problem

You have a heterogeneous structure of classes (a syntax tree, a file system). You want to add many operations (typecheck, generate code, optimize, render) without modifying the classes themselves.

If you put every operation as a method on every class:
- Hundreds of classes × many operations = exponential code.
- Adding an operation = modifying every class.

### The solution

Encapsulate each operation as a Visitor. Add one `accept(Visitor)` method to each class.

```java
interface Node {
    void accept(Visitor v);
}

class NumberNode implements Node {
    int value;
    public void accept(Visitor v) { v.visit(this); }
}

class PlusNode implements Node {
    Node left, right;
    public void accept(Visitor v) { v.visit(this); }
}

interface Visitor {
    void visit(NumberNode n);
    void visit(PlusNode n);
}

class PrintVisitor implements Visitor {
    public void visit(NumberNode n) { System.out.print(n.value); }
    public void visit(PlusNode n) {
        n.left.accept(this);
        System.out.print(" + ");
        n.right.accept(this);
    }
}

class EvaluateVisitor implements Visitor {
    public int result;
    private int leftRes;
    public void visit(NumberNode n) { result = n.value; }
    public void visit(PlusNode n) {
        n.left.accept(this);  int l = result;
        n.right.accept(this); int r = result;
        result = l + r;
    }
}

// Usage
Node tree = new PlusNode(new NumberNode(2), new NumberNode(3));
tree.accept(new PrintVisitor());        // prints "2 + 3"
EvaluateVisitor ev = new EvaluateVisitor();
tree.accept(ev);                          // ev.result == 5
```

To add a new operation: just write a new Visitor. The Node classes don't change.

### Trade-offs

- **Easy to add operations**: write a new Visitor.
- **Hard to add new Node types**: must add a method to every Visitor.

This is a deliberate trade. Choose Visitor when **operations change often** but the **structure rarely**.

### When to use

- Compilers (AST traversal): typecheck, optimize, codegen.
- Document processing (render to HTML, render to PDF, count words).
- Complex object structures with many operations.

### When NOT to use

- The set of classes changes frequently (every new class breaks every Visitor).
- The structure is simple — just methods on the classes.

### Real-world examples

- Java's `JavaFileObject` / `Element` visitor pattern (in annotation processors).
- Bytecode analysis tools (ASM library).
- AST passes in compilers (TypeScript, GCC, etc.).

---

## The behavioral patterns at a glance

| Pattern | Problem |
|---|---|
| Chain of Responsibility | One of many can handle; let them try in sequence |
| Command | Encapsulate a request as object; queue, undo, log it |
| Interpreter | Define grammar; interpret expressions |
| Iterator | Traverse a collection without exposing internals |
| Mediator | Centralize complex many-to-many interactions |
| Memento | Save/restore state without breaking encapsulation |
| Observer | One-to-many notification of state changes |
| State | Behavior changes per internal state |
| Strategy | Interchangeable algorithms |
| Template Method | Algorithm skeleton; subclasses fill in steps |
| Visitor | Operations across heterogeneous structure |

## End of the book

You've covered all 23 GoF patterns plus the principles that underpin them. The patterns aren't a checklist — they're a vocabulary. The discipline is:

1. **Recognise problems.** "This is a recurring issue with object construction" → maybe Builder or Factory.
2. **Know the patterns.** Have them in your head as options.
3. **Match deliberately.** Pick the one whose intent fits your problem.
4. **Implement minimally.** Pattern doesn't mean "all the boilerplate" — adapt to your language and context.

The seasoned engineer's superpower isn't *applying* patterns; it's **knowing when not to**.

