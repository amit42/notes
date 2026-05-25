# 3.4 — Inheritance and Virtual Functions

> Inheritance models "is-a" relationships. C++ supports single, multiple, and virtual inheritance. The mechanism is **virtual functions**, dispatched at runtime via a per-class vtable. Most production C++ uses inheritance for **interface implementation** and **shared base behavior**; deep hierarchies are rare and usually a smell.

## Basics

```cpp
class Animal {
public:
    virtual ~Animal() = default;
    virtual std::string sound() const = 0;     // pure virtual
};

class Dog : public Animal {
public:
    std::string sound() const override { return "woof"; }
};

class Cat : public Animal {
public:
    std::string sound() const override { return "meow"; }
};

std::vector<std::unique_ptr<Animal>> animals;
animals.push_back(std::make_unique<Dog>());
animals.push_back(std::make_unique<Cat>());

for (const auto& a : animals) {
    std::cout << a->sound() << "\n";    // dynamic dispatch
}
```

The polymorphic call `a->sound()` runs `Dog::sound` or `Cat::sound` depending on the actual type.

## `public` / `protected` / `private` inheritance

```cpp
class Derived1 : public Base { };       // is-a — most common
class Derived2 : protected Base { };    // implementation inheritance
class Derived3 : private Base { };      // implementation inheritance
```

| Mode | Public members of Base become | Use |
|---|---|---|
| `public` | public | Polymorphic substitution (`Dog` is-an `Animal`) |
| `protected` | protected | Only derived sees; rare |
| `private` | private | "Implemented in terms of" — composition would be cleaner |

In practice: 95% of inheritance is **public**. The other two suggest you might want composition or template-based code reuse.

## `virtual` functions and overriding

```cpp
class Base {
public:
    virtual void f();             // can be overridden
    virtual void g() = 0;         // pure — must be overridden
    void h();                     // NOT virtual — not overridable
};

class Derived : public Base {
public:
    void f() override;            // overrides
    void g() override;            // must, since pure
    void h();                     // hides Base::h, not override
};

Base* b = new Derived();
b->f();      // calls Derived::f — virtual dispatch
b->h();      // calls Base::h — static dispatch via the Base*
```

### `override`

Always mark `override` (C++11):

```cpp
class Derived : public Base {
    void f() override;        // explicit; compiler checks it matches
};
```

The compiler will fail if you typo'd the function name or got the signature wrong. Without `override`, your "override" is silently a new function — a classic bug.

**Always use `override`. No exceptions.**

### `final`

Prevent further overriding / inheritance:

```cpp
class Base {
public:
    virtual void f();
};

class Middle : public Base {
public:
    void f() override final;    // can't be overridden in further derived
};

class Leaf final : public Middle {     // can't be inherited from
    // ...
};
```

Useful for performance (allows devirtualization) and for documenting intent.

### Pure virtual

```cpp
virtual T method() = 0;
```

Makes the class **abstract** — can't be instantiated. Derived classes must implement.

Pure virtual destructors are unusual but legal — must still have a definition:

```cpp
class Abstract {
public:
    virtual ~Abstract() = 0;
};
Abstract::~Abstract() = default;     // must define
```

## How virtual dispatch works (vtables)

Each class with virtual functions has a **vtable** — a static array of function pointers. Each instance has a hidden **vptr** pointing to its class's vtable.

```
   Dog instance        Dog vtable
  ┌──────────┐        ┌──────────────────┐
  │ vptr ────┼──────▶ │ ~Dog             │
  │ ...      │        │ Dog::sound       │
  └──────────┘        └──────────────────┘
```

Calling `a->sound()`:
1. Follow `a->vptr` to the vtable.
2. Look up the entry for `sound`.
3. Call it.

Adds:
- One extra pointer per object (the vptr).
- One indirection per virtual call.
- One vtable per class (small static memory).

This is **fast** but not free. Hot loops should avoid virtuals when possible.

## Virtual destructors

**Critical rule**: if a class is meant to be inherited from (and used polymorphically), its destructor must be `virtual`:

```cpp
class Base {
public:
    virtual ~Base() = default;     // ← essential
};

class Derived : public Base {
    std::vector<int> data_;
    // when destroyed, data_ must be cleaned up
};

Base* b = new Derived();
delete b;     // calls ~Derived() then ~Base() — only because of virtual dtor
```

Without `virtual`, `delete b` only calls `~Base`, leaving `data_` leaked. **UB officially.**

If you have `virtual` somewhere in the class, the destructor should be `virtual` too. The compiler should warn (some do).

## Construction and destruction order

```cpp
class Base { Base() { /* 1 */ } ~Base() { /* 4 */ } };
class Member { Member() { /* 2 */ } ~Member() { /* 3 */ } };
class Derived : public Base {
    Member m_;
public:
    Derived() { /* 3 */ } ~Derived() { /* 2 */ }
};
```

Constructor order:
1. Base.
2. Members (in declaration order).
3. Derived body.

Destructor order: **reverse**.

During base construction, the dynamic type is `Base`. Virtual calls dispatch to `Base`'s versions — not `Derived`'s:

```cpp
class Base {
public:
    Base() { init(); }            // ← calls Base::init, not Derived::init
    virtual void init() { }
};
class Derived : public Base {
    int x_;
    void init() override { x_ = 5; }    // ← never runs during construction
};
```

This is a common confusion. **Don't call virtuals from constructors / destructors.**

## Multiple inheritance

```cpp
class Drawable {
public:
    virtual void draw() = 0;
};
class Serializable {
public:
    virtual std::string serialize() = 0;
};

class Widget : public Drawable, public Serializable {
public:
    void draw() override { /* ... */ }
    std::string serialize() override { /* ... */ }
};
```

This works fine when each base is an **interface** (only pure virtuals). When bases have **state**, things get complicated:

### The diamond problem

```cpp
class A { int x_; };
class B : public A { };
class C : public A { };
class D : public B, public C { };     // D has TWO copies of A!

D d;
// d.x_ — ambiguous! which A::x_?
```

Two copies of `A` in `D` because both `B` and `C` inherit non-virtually. To get one copy: **virtual inheritance**.

### Virtual inheritance

```cpp
class A { int x_; };
class B : public virtual A { };
class C : public virtual A { };
class D : public B, public C { };     // one A
```

Now `D` has one `A`. But virtual inheritance has runtime cost and complex initialization rules — `D`'s constructor must explicitly call `A`'s ctor (B and C don't).

**In practice**: use multiple inheritance for **pure-virtual interface mixing** only. Avoid stateful multiple inheritance. Java's "interface" is the right mental model.

## Slicing

A classic C++ trap:

```cpp
class Base { public: virtual void f(); };
class Derived : public Base { void f() override; int x_; };

Derived d;
Base b = d;       // ← slicing! only Base parts are copied.
b.f();            // calls Base::f, not Derived::f
```

When you copy a polymorphic object **by value**, only the base parts survive. The derived data is lost.

**Always handle polymorphic objects by reference, pointer, or smart pointer**:

```cpp
const Base& b = d;       // OK — no slicing
Base* p = &d;            // OK
```

This is the single biggest reason `std::vector<Animal>` is wrong (it slices) and `std::vector<std::unique_ptr<Animal>>` is right.

## Hiding base members

```cpp
class Base {
public:
    void f(int);
    void f(double);
};

class Derived : public Base {
public:
    void f(const std::string&);   // hides BOTH base f's!
};

Derived d;
d.f("hi");       // OK
d.f(5);          // compile error — Base::f hidden
```

Fix: `using Base::f;` to unhide:

```cpp
class Derived : public Base {
public:
    using Base::f;                 // unhide
    void f(const std::string&);
};
```

## `protected`

`protected` members are accessible to derived classes. Use sparingly — they break encapsulation almost as much as `public`:

```cpp
class Base {
protected:
    int state_;        // derived classes can poke at this
};
```

Prefer `private` with a `protected` getter/setter if derived classes really need access:

```cpp
class Base {
    int state_;
protected:
    int get_state() const { return state_; }
    void set_state(int v) { state_ = v; }
};
```

## Composition over inheritance

A common refrain:

```cpp
// Inheritance — "Car IS-A Vehicle"
class Vehicle { /* ... */ };
class Car : public Vehicle { /* ... */ };

// Composition — "Car HAS-A Engine"
class Engine { /* ... */ };
class Car { Engine engine_; };
```

When in doubt, **prefer composition**. Inheritance is rigid: a `Car` that's-a `Vehicle` is permanently a `Vehicle`. A `Car` that has-an `Engine` can swap engines.

Inheritance is correct when:
- There's a genuine "is-a" relationship.
- You want polymorphic substitutability.
- You need interface implementation.

Composition is correct when:
- You're just reusing implementation.
- The relationship is "has-a" or "uses-a."
- You want flexibility to swap implementations.

## Type erasure as an alternative

For polymorphism without inheritance, **type erasure** uses templates to provide virtual-like dispatch without a shared base:

```cpp
// Type erasure — owns any "drawable" type
class AnyDrawable {
    struct Concept { virtual void draw() const = 0; virtual ~Concept() = default; };
    template <typename T>
    struct Model : Concept { T t; Model(T x) : t(std::move(x)) {} void draw() const override { t.draw(); } };
    std::unique_ptr<Concept> impl_;
public:
    template <typename T>
    AnyDrawable(T x) : impl_(std::make_unique<Model<T>>(std::move(x))) {}
    void draw() const { impl_->draw(); }
};
```

`std::function`, `std::any`, and the proposed `std::polymorphic` are type-erased. Useful when you want to mix types that aren't otherwise related.

## Pitfalls

### 1. Non-virtual destructor in polymorphic base

```cpp
class Base { };           // ← no virtual dtor
class Derived : public Base { std::string data_; };
Base* b = new Derived();
delete b;                 // UB — only ~Base runs
```

Always virtual destructor in polymorphic bases.

### 2. Calling virtuals from constructor

Doesn't dispatch to derived. Use init in derived's body if you need post-construction setup.

### 3. Slicing

```cpp
void process(Base b);    // by value — slices any Derived passed
void process(Base& b);   // good
void process(Base* b);   // good
```

### 4. Forgetting `override`

```cpp
class Derived : public Base {
    void f() { }         // ← was meant to override; silently isn't
};
```

Always use `override`.

### 5. Multiple inheritance with state

Lead to diamond. Stick to interface-style MI.

## Summary

| Concept | Practice |
|---|---|
| Polymorphism | `virtual` methods + `unique_ptr<Base>` ownership |
| `override` | Always use it |
| `final` | Use for performance or to forbid extension |
| `virtual` destructor | Mandatory for polymorphic bases |
| Multiple inheritance | Interface-style only |
| Virtual inheritance | Rare; for diamonds |
| Slicing | Never copy polymorphic types by value |
| Hiding | Use `using Base::name` to unhide overloads |
| Default | Composition over inheritance |

Next: polymorphism patterns and type erasure.
