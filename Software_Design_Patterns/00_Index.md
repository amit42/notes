# Software Design Patterns — A Refined Reference

> A practical reference to the 23 classic **Gang of Four (GoF)** design patterns plus design principles. Each pattern: what it is, when to use it, what it costs, with a minimal code sketch. Use as a study guide *and* as a desk reference.

## What design patterns are

Design patterns are **reusable solutions** to recurring design problems. The same problems show up across domains; the same solutions work. Recognise the pattern, apply the solution.

You're already using patterns when you reach for a `Builder` to avoid a telescoping constructor, or a `Singleton` to enforce a single global instance, or an `Observer` to decouple producers from consumers. Knowing the names lets you communicate with other developers efficiently — "I'll use the Decorator pattern here" tells a peer everything they need to know.

## The three categories

GoF organises 23 patterns into three buckets:

| Category | What they're about | Patterns |
|---|---|---|
| **Creational** | How objects are constructed | Builder, Singleton, Prototype, Factory Method, Abstract Factory |
| **Structural** | How classes and objects compose | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | How objects interact and delegate | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

## Reading paths

### Cover-to-cover

1. [Introduction and Object-Oriented Principles](./01-introduction-and-principles.md)
2. [Creational Patterns](./02-creational-patterns.md) — Builder, Singleton, Prototype, Factory Method, Abstract Factory
3. [Structural Patterns](./03-structural-patterns.md) — Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
4. [Behavioral Patterns](./04-behavioral-patterns.md) — Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor

### For interview prep (the most-asked patterns)

Per the source author's recommendation:

- **All creational patterns** (Builder, Singleton, Prototype, Factory Method, Abstract Factory)
- **Decorator** and **Proxy** (Structural)
- **Iterator**, **Observer**, **Strategy**, **Visitor** (Behavioral)

These come up in nearly every system-design and OOD interview.

### As a desk reference

Each pattern's section is self-contained. Jump to the one you need.

## Quick reference — when to use each

### Creational

| Pattern | Use when… |
|---|---|
| **Builder** | Constructing complex objects step-by-step; avoiding telescoping constructors |
| **Singleton** | One and only one instance of a class should exist (caches, registries, thread pools) |
| **Prototype** | Creating new objects by cloning existing ones; copies are cheaper than fresh construction |
| **Factory Method** | Subclasses decide which class to instantiate; defer instantiation to subclasses |
| **Abstract Factory** | Creating families of related products without specifying concrete classes |

### Structural

| Pattern | Use when… |
|---|---|
| **Adapter** | Making two incompatible interfaces work together |
| **Bridge** | Decoupling abstraction from implementation so both can vary independently |
| **Composite** | Treating individual objects and compositions of objects uniformly (tree structures) |
| **Decorator** | Adding responsibilities dynamically without subclassing |
| **Facade** | Providing a simplified interface to a complex subsystem |
| **Flyweight** | Sharing many fine-grained objects efficiently |
| **Proxy** | Controlling access to another object (lazy loading, access control, remote, virtual) |

### Behavioral

| Pattern | Use when… |
|---|---|
| **Chain of Responsibility** | Multiple objects can handle a request; let them try in sequence |
| **Command** | Encapsulating a request as an object (queueable, undoable, parametrizable) |
| **Interpreter** | Defining a grammar and interpreting expressions in that grammar |
| **Iterator** | Sequentially accessing elements of a collection without exposing internals |
| **Mediator** | Centralising complex many-to-many communications between objects |
| **Memento** | Capturing and restoring an object's state without violating encapsulation |
| **Observer** | Many objects should react to state changes in one |
| **State** | Object behavior changes based on internal state; behavior split per state |
| **Strategy** | Many interchangeable algorithms; pick at runtime |
| **Template Method** | Defining a skeleton of an algorithm; let subclasses fill in steps |
| **Visitor** | Performing operations across a heterogeneous structure of objects |

## Object-oriented design principles (the foundation)

Patterns embody principles. Patterns work because principles work. Key ones:

1. **Separate what varies** from what stays the same.
2. **Program to an interface**, not an implementation.
3. **Encapsulate behaviors**.
4. **Favor composition over inheritance**.
5. **Loose coupling** between interacting components.
6. **Open/closed** — open for extension, closed for modification.

The five SOLID principles (Single-responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion) are codifications of these ideas. Modern code reviews lean heavily on them.

## Cautions

A few honest notes:

- **Patterns aren't goals**. The goal is solving problems. If a pattern fits, use it. If it doesn't, don't force it.
- **Overusing patterns** is a real failure mode. Junior engineers sometimes pattern-stuff their code to look sophisticated; it ends up over-engineered.
- **Some patterns are antipatterns now**. Singleton is widely considered overused. Double-checked locking is largely obsolete.
- **Modern languages reduce the need for some patterns**. First-class functions reduce the need for Strategy / Command in many cases. Closures simplify Observer.

This book teaches each pattern's intent so you can recognise when it fits — and when it doesn't.

## A note on examples

The source course uses an aviation theme — F-16s, Boeing-747s — as running examples. I've kept that flavour for continuity. The patterns themselves are language- and domain-agnostic.

## What this book is and isn't

It is:
- A focused study guide for the 23 GoF patterns.
- Practical, with worked code sketches.
- Opinionated about which patterns are still useful in 2026.

It isn't:
- An exhaustive treatise. Read the GoF book itself or *Head First Design Patterns* for depth.
- About architectural patterns (MVC, microservices, event-sourcing). Those are in the Backend book.
- A list of every pattern that's ever been named. There are more than 23; we cover the canon.

