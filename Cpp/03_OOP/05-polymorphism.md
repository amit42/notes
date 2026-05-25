# 3.5 — Polymorphism and Type Erasure

> "Polymorphism" in C++ is overloaded — it means several different things. This chapter distinguishes them and shows when each fits: ad-hoc, parametric (templates), subtype (inheritance), and type-erased.

## The four kinds of polymorphism

| Kind | Mechanism | When resolved |
|---|---|---|
| **Ad-hoc** | Function overloading, operator overloading | Compile-time |
| **Parametric** | Templates, generics | Compile-time (instantiation) |
| **Subtype** | Inheritance + `virtual` | Run-time |
| **Type erasure** | Templates + heap-allocated `Concept`/`Model` pattern | Run-time, but no shared base |

Each has a use case.

## Ad-hoc polymorphism

Same function name, different argument types:

```cpp
void print(int);
void print(double);
void print(const std::string&);
```

The compiler picks at compile time based on argument types. **No runtime cost.**

Best when:
- A small set of known types.
- Each impl is conceptually distinct.

## Parametric polymorphism (templates)

A single source, instantiated per type:

```cpp
template <typename T>
T max(T a, T b) { return (a > b) ? a : b; }

max(1, 2);          // int version
max(1.0, 2.0);      // double version
max("a"s, "b"s);    // string version
```

The compiler generates code for each used type. **Zero runtime cost.**

Best when:
- Generic algorithms (sorting, searching).
- Container types.
- "I want this code to work for any type that supports operations X, Y, Z."

Templates use **duck typing** at compile time — no shared base needed, just "supports the operations." Concepts (C++20) make the contract explicit.

## Subtype polymorphism (inheritance)

```cpp
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape { double r_; public: double area() const override; };
class Square : public Shape { double s_; public: double area() const override; };

std::vector<std::unique_ptr<Shape>> shapes;
for (auto& s : shapes) std::cout << s->area();
```

The dispatch is **runtime**: each call looks up the vtable.

Best when:
- A **fixed interface** with many implementations.
- Types known at runtime (loaded from config, plugin system).
- Heterogeneous collections (`vector<unique_ptr<Shape>>`).

## Type erasure

Polymorphism without inheritance. The types being mixed don't share a base; the type erasure wrapper acts like a `virtual` interface internally.

Standard examples:
- `std::function` — any callable matching a signature.
- `std::any` — any value.
- `std::variant` — any of a fixed set of types (technically not type erasure, but related).
- `std::shared_ptr` — type-erased deleter.

### Writing your own

```cpp
class AnyShape {
    struct Concept {
        virtual ~Concept() = default;
        virtual double area() const = 0;
        virtual std::unique_ptr<Concept> clone() const = 0;
    };
    
    template <typename T>
    struct Model : Concept {
        T t;
        Model(T x) : t(std::move(x)) {}
        double area() const override { return t.area(); }
        std::unique_ptr<Concept> clone() const override {
            return std::make_unique<Model>(*this);
        }
    };
    
    std::unique_ptr<Concept> impl_;
    
public:
    template <typename T>
    AnyShape(T x) : impl_(std::make_unique<Model<T>>(std::move(x))) {}
    
    AnyShape(const AnyShape& other) : impl_(other.impl_->clone()) {}
    AnyShape(AnyShape&&) noexcept = default;
    
    double area() const { return impl_->area(); }
};

struct Circle { double r; double area() const { return 3.14 * r * r; } };
struct Square { double s; double area() const { return s * s; } };

std::vector<AnyShape> shapes;
shapes.emplace_back(Circle{1.0});
shapes.emplace_back(Square{2.0});

for (const auto& s : shapes) std::cout << s.area();
```

Note: `Circle` and `Square` are **unrelated** — no shared base. Yet they're mixed in `vector<AnyShape>`. The type erasure wraps each in a `Model<T>` that derives from a private `Concept`.

### When type erasure wins

- The "implementations" are external types you can't modify (third-party).
- You want value semantics (copyable, movable) for polymorphic objects.
- You don't want users of your API to think about inheritance.

Trade-off: each value has a heap allocation (for `unique_ptr<Concept>`) and a virtual call.

## When to use which

| Scenario | Use |
|---|---|
| Small known set of types, all in your codebase | Inheritance + virtual |
| Algorithm that works for "any type with operations X" | Template |
| Mixing third-party types in a container | Type erasure |
| Variant of a known small set of types | `std::variant` + `std::visit` |
| Compile-time selection of a small set | Overloading or `if constexpr` |
| Plug-in system, runtime loading | Inheritance + virtual + factory |

## `std::variant` and visit pattern (C++17)

A type-safe union:

```cpp
#include <variant>
using Shape = std::variant<Circle, Square, Triangle>;

Shape s = Circle{1.0};
double a = std::visit([](const auto& x) { return x.area(); }, s);
```

Pros:
- Closed set of types — compiler enforces exhaustiveness.
- No heap allocation.
- Each operation can use `std::visit` with overloaded lambdas.

Cons:
- All variants known at compile time.
- Each type pays "max size of all variants" in memory.

Prefer `variant` over inheritance for closed sets; prefer inheritance/type-erasure for open sets.

### Visitor with overloaded lambda

```cpp
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template<class... Ts> overloaded(Ts...) -> overloaded<Ts...>;   // C++17 CTAD

std::visit(overloaded{
    [](const Circle& c) { /* circle case */ },
    [](const Square& s) { /* square case */ },
    [](const Triangle& t) { /* triangle case */ },
}, shape);
```

A common idiom for variant dispatch.

## CRTP — Curiously Recurring Template Pattern

Static polymorphism via templates:

```cpp
template <typename Derived>
class Shape {
public:
    double area() const { return static_cast<const Derived*>(this)->area_impl(); }
};

class Circle : public Shape<Circle> {
    double r_;
public:
    Circle(double r) : r_(r) {}
    double area_impl() const { return 3.14 * r_ * r_; }
};

Circle c{1.0};
c.area();    // No virtual call — compiled directly
```

Used for:
- Static polymorphism with zero overhead (no vtable).
- Mixins.
- Compile-time interface enforcement.

Trade-off: each derived type is a different `Shape<>` instantiation — you can't store them in a homogeneous container. Useful only when you don't need a runtime base.

## Concepts vs inheritance for "interface"

C++20:

```cpp
template <typename T>
concept Shape = requires(const T& t) {
    { t.area() } -> std::convertible_to<double>;
};

template <Shape S>
void print(const S& s) { std::cout << s.area(); }
```

No need for an inheritance hierarchy. Any type with `.area() -> double` qualifies. Compile-time interface.

Use concepts when:
- The relationship is structural (just "has this method").
- You want generic code without runtime cost.

Use inheritance when:
- You need runtime polymorphism (collections of mixed types).

## A few more idioms

### Virtual + templates → "Curiously Recurring Inheritance"

Combine: a base class declares a template for derived-specific work, derived inherits and supplies the type.

### Visitor pattern (classical)

Two-level virtual dispatch — element accepts visitor; visitor.visit(element):

```cpp
class Visitor;
class Element { public: virtual void accept(Visitor& v) = 0; };
class ConcreteA : public Element {
public:
    void accept(Visitor& v) override { v.visit(*this); }
};
class Visitor {
public:
    virtual void visit(ConcreteA&) = 0;
    virtual void visit(ConcreteB&) = 0;
};
```

C++17 `std::variant` + `std::visit` is the cleaner modern replacement. Use the classical Visitor only when the type set is open (you can't enumerate at compile time).

## Pitfalls

### 1. Performance assumption: virtual ≠ slow

A modern CPU's branch predictor handles a stable virtual call site well. Devirtualization (when the compiler can determine the exact type) eliminates the overhead. Don't preemptively avoid virtuals; profile first.

### 2. Templates → exponential code growth

`std::vector<int>`, `std::vector<double>`, `std::vector<string>` are three separate types with three sets of code. Templates can balloon binary size and compile time. Sometimes type erasure (one implementation) is better.

### 3. Type erasure → heap allocation per object

`std::function<...>` may or may not allocate (SBO — small buffer optimization). For hot paths, prefer templated callable parameters.

### 4. CRTP misuse

If you need a homogeneous container, CRTP doesn't help — each `Shape<Circle>` and `Shape<Square>` are different types. Use virtual + base for that case.

### 5. Variant with too many alternatives

`std::variant<A, B, C, D, E, F, G, H, I, J>` — each value is sized for the largest variant. If most are small, this wastes memory.

## Summary

| Scenario | Polymorphism kind |
|---|---|
| One algorithm, many types | Template |
| Open set of types | Inheritance + `virtual`, or type erasure |
| Closed set of types | `std::variant` + visit |
| Static polymorphism, no shared base needed | CRTP or concepts |
| Don't want inheritance | Type erasure |
| Smallest binary, most flexibility | Concepts (C++20) + templates |

End of Chapter 3. Next: Templates.
