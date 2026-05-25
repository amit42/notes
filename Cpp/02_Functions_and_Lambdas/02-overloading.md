# 2.2 — Overloading and Default Arguments

> Overloading lets multiple functions share a name. Default arguments make many overloads unnecessary. Used well, both produce clean APIs. Used poorly, they generate ambiguity errors and surprising conversions.

## Overload resolution — what happens

When you call `f(args...)`, the compiler:

1. **Lookup**: gathers all candidates named `f` in scope (including ADL — argument-dependent lookup for user-defined types).
2. **Viability**: filters to overloads whose parameters can accept the arguments (with conversions).
3. **Best match**: ranks viable candidates and picks the best.
4. **Diagnostic**: errors if tied or no match.

Ranking, simplified (best to worst):
1. Exact match (no conversion needed).
2. Trivial conversion (e.g., array-to-pointer decay, lvalue-to-rvalue).
3. Promotion (`int` → `long`, `float` → `double`).
4. Standard conversion (`int` → `double`).
5. User-defined conversion (`MyType` constructor, conversion operator).
6. Variadic (`...`).

**Implication**: a small change in arguments can completely swap which overload runs. Be careful.

## Common overload sets

### By reference type

```cpp
void process(int& x);          // lvalue
void process(const int& x);    // anything (lvalue or rvalue) — fallback
void process(int&& x);         // rvalue
```

If all three exist, lvalue args go to `int&`, rvalue args to `int&&`. `const int&` only chosen when neither matches.

### By const-ness of method

```cpp
class C {
    int x_;
public:
    int& get()             { return x_; }
    const int& get() const { return x_; }
};
```

`const` overload called on `const C`; non-const on non-const `C`. The pattern for STL-style getters.

### By type

```cpp
void print(int);
void print(double);
void print(const std::string&);
```

The compiler picks based on argument type. Beware promotions — `print(1.0f)` might call `print(double)` via promotion.

## Argument-dependent lookup (ADL / Koenig lookup)

For unqualified function calls, the compiler also looks in **namespaces of the argument types**:

```cpp
namespace shop {
    struct Order { /* ... */ };
    void process(Order o);
}

int main() {
    shop::Order o;
    process(o);   // ← ADL finds shop::process automatically
}
```

This is how operator overloads work for user types and namespaces. Useful but occasionally surprising — sometimes a call resolves to a different function than you expected because ADL pulled in something unexpected.

## Hiding rules (the surprise)

If a class defines a function with the same name as a base class function, the **base versions are hidden** — not overloaded:

```cpp
class Base {
public:
    void f(int);
    void f(double);
};

class Derived : public Base {
public:
    void f(const std::string&);   // hides Base::f(int) and Base::f(double)!
};

Derived d;
d.f("hello");    // OK
d.f(5);          // compile error — Base::f hidden
```

Fix: `using` brings the base versions back into scope:

```cpp
class Derived : public Base {
public:
    using Base::f;                 // unhide
    void f(const std::string&);
};

Derived d;
d.f(5);          // OK now
```

## Default arguments

```cpp
void connect(const std::string& host, int port = 80, bool tls = false);

connect("example.com");
connect("example.com", 443);
connect("example.com", 443, true);
```

Notes:
- Defaults must be a contiguous trailing run of parameters.
- Defaults are part of the **declaration**, typically in headers.
- Each default expression is **evaluated at the call site**.
- Defaults cannot depend on other parameters (but can use globals and constants).

```cpp
void use_now(int x, int default_x = 0);  // OK
void bad(int x, int y = x);              // compile error — can't reference x
```

### Default arguments vs overloading

Two ways to provide variants:

```cpp
// Approach 1: default args
void log(const std::string& msg, int level = 1);

// Approach 2: overloading
void log(const std::string& msg);
void log(const std::string& msg, int level);
```

**Pick defaults** when:
- The variants only differ in trailing arguments.
- The defaulted value is a stable sentinel.
- You want one signature for documentation and reflection.

**Pick overloading** when:
- The variants have meaningfully different behavior (different code paths).
- Different parameter types are needed.
- You want to take advantage of `=delete` for forbidden combinations.

### Default arguments and virtual functions — DON'T

```cpp
class Base {
public:
    virtual void f(int x = 5);
};

class Derived : public Base {
public:
    void f(int x = 10) override;
};

Base* b = new Derived();
b->f();      // calls Derived::f(5) — uses Base's default!
```

Default arguments are resolved **statically** (based on the declared type), but virtuals dispatch **dynamically**. The mismatch causes confusion. **Don't put defaults on virtuals.**

## Function templates vs overloading

C++ has both. They interact subtly:

```cpp
template <typename T>
void f(T x);                  // generic

void f(int x);                // specific

f(5);          // calls f(int) — non-template wins over template on equal match
f(5.0);        // calls template (no non-template matches double)
```

A non-template overload is preferred over a template instantiation if both are equally good. Useful for "general behavior + specialized case for one type."

## Tag dispatch

A pattern for selecting behavior at compile time without explicit specialization:

```cpp
struct ListTag {};
struct ArrayTag {};

template <typename Container>
void sort_impl(Container& c, ListTag) {
    // list-specific algorithm
}

template <typename Container>
void sort_impl(Container& c, ArrayTag) {
    // array-specific algorithm
}

template <typename Container>
void sort(Container& c) {
    sort_impl(c, typename Container::category{});
}
```

Modern alternative: `if constexpr` and concepts (C++17/20).

## `=delete` for banning calls

```cpp
class NoCopy {
public:
    NoCopy() = default;
    NoCopy(const NoCopy&) = delete;            // ban copy
    NoCopy& operator=(const NoCopy&) = delete; // ban copy-assign
};

NoCopy a;
NoCopy b = a;     // compile error
```

Also: `=delete` a specific overload to ban a particular conversion:

```cpp
void f(int);
void f(double) = delete;     // refuses double, even if int would promote

f(3.14);   // compile error — explicitly deleted
f(5);      // OK
```

This catches subtle bugs at compile time.

## Function-call operator `operator()`

A class becomes a "function object" by overloading `operator()`:

```cpp
class Adder {
    int base_;
public:
    Adder(int b) : base_(b) {}
    int operator()(int x) const { return base_ + x; }
};

Adder add5{5};
int result = add5(10);   // 15
```

Used heavily in STL algorithms (comparators, predicates). Lambdas are the modern shortcut (next section).

## Conversion operators

```cpp
class Distance {
    double m_;
public:
    Distance(double meters) : m_(meters) {}
    operator double() const { return m_; }    // implicit conversion to double
    explicit operator bool() const { return m_ != 0; }  // explicit
};

Distance d{5.0};
double x = d;            // implicit conversion — works
if (d) { /* ... */ }     // explicit conversion required for bool ctx
double y = d * 2.0;      // d converted to double, then multiplied
```

**Rule**: prefer `explicit` conversion operators. Implicit conversions are subtle and easy to get wrong.

## `explicit` for constructors

```cpp
class Time {
public:
    explicit Time(int seconds);
};

Time t1{60};          // OK — direct init
Time t2 = 60;         // compile error — copy init with implicit conversion
void f(Time t);
f(60);                // compile error — implicit conversion blocked

// Without explicit:
Time t2 = 60;         // OK — implicit
f(60);                // OK — implicit
```

**Rule**: mark single-argument constructors `explicit` by default. The "this constructor doubles as an implicit conversion" feature usually surprises more than it helps.

## Common pitfalls

### 1. Default argument expressions evaluated at call site

```cpp
int counter = 0;
void log(const std::string& msg, int id = counter++);   // ← bad
```

Each call increments `counter`. Use a normal overload instead.

### 2. Hiding overloads from base

Discussed above — `using Base::name` brings them in.

### 3. Defaults on virtuals

Don't.

### 4. Implicit conversions in constructors

```cpp
class Buffer {
public:
    Buffer(int size);       // ← not explicit
};

void process(const Buffer&);
process(42);                // ← passes an int that becomes a 42-byte Buffer
```

Probably not what the caller meant. `explicit Buffer(int)` fixes it.

### 5. `=delete` and conversions

```cpp
void f(int);
void f(double) = delete;

f(static_cast<int>(3.14));  // OK — explicit cast, no auto-conversion
```

Explicit casts override the deletion.

## Summary

| Tool | Use for |
|---|---|
| Overloading | Different parameter types or different code paths |
| Default arguments | Trailing optional parameters with stable defaults |
| `=delete` | Ban specific overloads or copies |
| `explicit` | Always on single-arg constructors and conversion operators (default) |
| `using Base::name` | Unhide base overloads in derived |
| Tag dispatch | Compile-time dispatch (or use `if constexpr` in C++17) |
| Function objects | Old way; use lambdas |

Next: lambdas.
