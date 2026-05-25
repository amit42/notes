# 3.1 — Classes, Members, and Access Control

> A C++ class is a user-defined type with state (members), behavior (methods), and access control (public / protected / private). The defaults differ from `struct`, but the underlying mechanism is identical. This chapter covers the day-to-day vocabulary of class design.

## class vs struct

```cpp
class Person {
    std::string name_;       // private by default in `class`
public:
    Person(std::string n) : name_(std::move(n)) {}
    const std::string& name() const { return name_; }
};

struct Point {
    int x, y;                // public by default in `struct`
};
```

The **only** language-level difference between `class` and `struct`:

- `class` → members default to **private**.
- `struct` → members default to **public**.

**Convention** (not enforced):
- `struct` for **data aggregates** — public, no invariants, simple types.
- `class` for **abstractions** with invariants, encapsulation, behavior.

```cpp
struct Point { int x, y; };                 // aggregate
struct Result { bool ok; std::string msg; }; // aggregate
class BankAccount { /* invariant: balance >= 0 */ }; // abstraction
```

## Access specifiers

| Specifier | Visibility |
|---|---|
| `public` | Anyone |
| `protected` | This class and derived classes |
| `private` | Only this class (and friends) |

```cpp
class Widget {
public:
    void api_function();        // anyone

protected:
    void hook();                // derived classes only

private:
    int internal_state_;        // this class only
};
```

**Idiom**: order sections `public` → `protected` → `private`. Putting public first means readers see the API surface first.

## Member functions

```cpp
class Counter {
    int count_ = 0;
public:
    void increment() { ++count_; }
    void decrement() { --count_; }
    int value() const { return count_; }
};
```

Inside a member, the implicit `this` pointer refers to the current object. You can use it explicitly:

```cpp
void Counter::set_value(int v) {
    this->count_ = v;
}
```

Most code omits the `this->` unless disambiguating shadowed names.

### Method definition: inside vs outside the class

```cpp
class Widget {
public:
    void f() { /* defined inline */ }    // inline (implicitly)
    void g();
};

void Widget::g() {                       // defined out-of-class
    // ...
}
```

Methods defined inside the class are **implicitly inline**. Define short ones inline; put longer ones in a `.cpp`.

### `const` members

A `const` member function promises not to modify `*this`:

```cpp
class Widget {
    int x_;
public:
    int x() const { return x_; }       // doesn't modify
    void set_x(int v) { x_ = v; }      // does modify
};

const Widget w;
w.x();       // OK
w.set_x(5);  // compile error
```

**Always mark non-mutating methods `const`.** This is the single most impactful discipline for class design.

## Member initialization

Two ways to initialize members in a constructor:

```cpp
class Widget {
    int x_;
    std::string name_;
public:
    // 1. Member initializer list (preferred)
    Widget(int x, std::string n) : x_(x), name_(std::move(n)) {}

    // 2. In-body assignment (avoid)
    Widget(int x, std::string n) {
        x_ = x;            // default-init then assigned — wasteful for complex types
        name_ = n;
    }
};
```

**Member initializer list is preferred** because:
- For non-trivial types, it directly constructs (no default-then-assign).
- For `const` and reference members, it's the **only** option.
- For base classes, it's how you choose the constructor.

### Default member initializers (C++11)

```cpp
class Widget {
    int x_ = 0;                  // default
    std::string name_ = "anon";  // default
public:
    Widget() = default;          // uses defaults
    Widget(int x) : x_(x) {}     // overrides x_; name_ uses default
};
```

Use these to ensure no garbage state, and reduce ctor boilerplate.

### Initialization order

Members are initialized in **declaration order**, not the order in the initializer list:

```cpp
class Bad {
    int a_;
    int b_;
public:
    Bad() : b_(5), a_(b_) {}     // a_ is initialized FIRST (declaration order)
                                  // a_ = b_ at this point is garbage; b_ not yet inited
};
```

Always order the initializer list the same as declaration order to avoid confusion. Compilers warn on mismatches.

## Constructors

### Default constructor

Takes no arguments:

```cpp
class Widget {
public:
    Widget() = default;          // explicitly defaulted (uses synthesized version)
    // OR
    Widget();                    // declared; define separately
    // OR — implicit
};
```

If you don't declare any constructor, the compiler synthesizes a default one. If you declare any constructor (even one that takes args), the implicit default is **suppressed**:

```cpp
class Widget {
public:
    Widget(int x);
    // no default ctor now
};

Widget w;        // compile error
Widget w{};      // compile error
Widget w2{5};    // OK
```

Add `Widget() = default;` to bring back the default ctor.

### Parametrized constructors

```cpp
class Date {
    int year_, month_, day_;
public:
    Date(int y, int m, int d) : year_(y), month_(m), day_(d) {}
};

Date d{2026, 5, 25};
```

### Delegating constructors (C++11)

A constructor can call another:

```cpp
class Widget {
    int x_, y_;
    std::string name_;
public:
    Widget(int x, int y, std::string n)
        : x_(x), y_(y), name_(std::move(n)) {}

    Widget() : Widget(0, 0, "anon") {}              // delegates to the 3-arg ctor
    Widget(const std::string& n) : Widget(0, 0, n) {}
};
```

Reduces duplication when ctors share logic.

### `explicit` constructors

Block implicit conversions:

```cpp
class Buffer {
public:
    explicit Buffer(int size);     // explicit
};

Buffer b{100};     // OK
Buffer b = 100;    // compile error — copy-init blocked
void f(Buffer);
f(100);            // compile error — implicit conversion blocked
```

**Rule**: mark single-argument constructors `explicit` by default. The implicit-conversion-via-ctor is rarely what you want.

C++20: `explicit(bool)` for conditional explicitness in templates.

## Destructors

Called when the object is destroyed (scope exit, container removal, `delete`, etc.):

```cpp
class File {
    FILE* fp_;
public:
    File(const char* path) : fp_(std::fopen(path, "r")) {}
    ~File() {
        if (fp_) std::fclose(fp_);
    }
};
```

- Each class has **one** destructor.
- The destructor takes no args, returns nothing.
- For polymorphic base classes, the destructor must be **virtual** (chapter 3.4).
- Destructors run in **reverse order of construction**: members destroyed in reverse declaration order; bases destroyed after derived parts.

Modern practice: most classes don't need an explicit destructor because they use RAII (chapter 3.2) and standard containers. The compiler-generated destructor is fine.

## Friends

A `friend` declaration grants access to private/protected members of the declaring class:

```cpp
class BankAccount {
    int balance_;
    friend class Auditor;                    // entire class
    friend bool operator==(const BankAccount&, const BankAccount&);  // function
};

class Auditor {
    void check(const BankAccount& a) {
        std::cout << a.balance_;             // access private member
    }
};
```

Uses:
- Operator overloads that need to access private data (e.g., `operator==`, `operator<<`).
- Tightly-coupled helper classes.
- Test fixtures (often via macros).

**Use sparingly.** Friends break encapsulation; overuse signals poor design.

## Static members

A static member belongs to the **class**, not any instance:

```cpp
class Logger {
    static int instance_count_;       // declaration
public:
    static void increment() { ++instance_count_; }
    static int count() { return instance_count_; }
};

int Logger::instance_count_ = 0;     // definition (one)

Logger::count();                     // call without an instance
```

C++17: `inline static` for in-class definition:

```cpp
class Logger {
public:
    inline static int instance_count_ = 0;   // in-class def works
};
```

### Static local variables — thread-safe init (C++11)

```cpp
class Singleton {
public:
    static Singleton& instance() {
        static Singleton s;       // initialized once, thread-safe
        return s;
    }
};
```

The Meyers singleton. C++11 guarantees thread-safe initialization for function-local statics.

## Nested types

```cpp
class List {
public:
    struct Iterator { /* ... */ };
    struct Node { /* ... */ };
};

List::Iterator it;
```

Useful for types that are conceptually part of the enclosing class's contract.

## Aggregate initialization

A "simple" struct can be init'd with `{}`:

```cpp
struct Point {
    int x, y;
};

Point p{3, 4};
Point p2 = {3, 4};
Point p3{};        // x = y = 0 (value-init)
```

Aggregate rules (C++17):
- No user-declared constructors.
- No private/protected non-static data members.
- No virtual functions.
- No virtual / private / protected bases.

If any of these are violated, you need explicit constructors.

### Designated initializers (C++20)

```cpp
struct Config {
    int max_retries;
    bool verbose;
    std::string path;
};

Config c{.max_retries = 3, .verbose = true, .path = "/etc"};
```

Like C, but stricter: must be in declaration order. Useful when there are many fields.

## PIMPL — pointer-to-implementation idiom

Hide implementation details from the header to reduce compile dependencies:

```cpp
// widget.h
class Widget {
public:
    Widget();
    ~Widget();
    void use();
private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};

// widget.cpp
class Widget::Impl {
    /* lots of internal state */
};
Widget::Widget() : impl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
void Widget::use() { impl_->whatever(); }
```

Benefits:
- Changes to `Impl` don't recompile users of `Widget`.
- ABI stability: the size of `Widget` is just a `unique_ptr`.

Trade-off: an extra indirection on every access.

## Common pitfalls

### 1. Constructor calling virtual functions

```cpp
class Base {
public:
    Base() { init(); }                  // calls virtual
    virtual void init() { /* base */ }
};

class Derived : public Base {
    void init() override { /* derived */ }
};

Derived d;       // Base::init runs, NOT Derived::init
```

During base construction, the dynamic type is `Base`, not `Derived`. Don't call virtuals from constructors/destructors.

### 2. Forgetting member initializer list

```cpp
class Widget {
    const int kMax = 100;
    int& ref_;       // reference must be initialized
public:
    Widget(int x) { ref_ = x; }    // ← compile error; reference can't be assigned
};
```

`const` and reference members must be initialized in the initializer list.

### 3. Most-vexing parse

```cpp
class Widget { /* ... */ };
Widget w();                       // ← declares a function w() returning Widget!
Widget w{};                       // ← actually constructs a Widget
```

Always use `{}` for default construction.

### 4. Slicing on copy

```cpp
class Base { public: virtual void f(); };
class Derived : public Base { void f() override; };

Derived d;
Base b = d;                       // SLICING — b is now just a Base
b.f();                            // calls Base::f, not Derived::f
```

Don't copy polymorphic types by value. Use pointers/references.

### 5. Returning private references

```cpp
class C {
    int x_;
public:
    int& x() { return x_; }       // breaks encapsulation — caller can modify x_
};
```

Be deliberate about returning mutable refs. Often you want `const int& x() const`.

## Summary

| Concept | Default rule |
|---|---|
| `class` vs `struct` | `class` for abstractions; `struct` for aggregates |
| Access | Members private by default in `class` |
| Methods | Define short ones in the class; long ones in `.cpp` |
| Const-correctness | Mark non-mutating methods `const` |
| Member init | Always via initializer list; default with `= value` for safety |
| Constructors | One per logical role; delegate to reduce dup |
| `explicit` | Default on single-arg ctors |
| Destructors | Virtual for polymorphic bases; otherwise compiler-default |
| Friends | Sparingly |
| Static locals | Used for thread-safe lazy singletons |
| PIMPL | When ABI stability or compile-firewall matters |

Next: RAII — the most important pattern in C++.
