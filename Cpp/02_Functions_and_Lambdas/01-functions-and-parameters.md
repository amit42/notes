# 2.1 — Functions, Parameters, and Return

> Functions in C++ are powerful and subtle. Parameters can be passed by value, by reference, by pointer, or by rvalue reference. Returns can be by value (with move semantics often making this fast) or by reference. Overloading and default arguments add expressive power. This chapter covers the day-to-day API surface.

## Function basics

```cpp
return_type function_name(parameter_list) {
    // body
}

int square(int x) {
    return x * x;
}
```

Declaration vs definition:

```cpp
int square(int x);              // declaration
int square(int x) { return x * x; }   // definition
```

Declarations go in headers; definitions in source files (unless `inline`/`template`/`constexpr`).

## Parameter passing — the choice matrix

The most important API decision: how do you take a parameter?

| Mode | When to use |
|---|---|
| `void f(T x)` (by value) | Small types: `int`, `double`, `T*`, `std::string_view`. Or when you'll modify the local copy. Or "sink" parameters you'll move from. |
| `void f(const T& x)` (const ref) | Default for large read-only types: `std::string`, `std::vector`, classes. |
| `void f(T& x)` (mutable ref) | When the function modifies the caller's object. |
| `void f(T* x)` (pointer) | C interop, optional argument (can be null), legacy. |
| `void f(T&& x)` (rvalue ref) | Sink parameter — you'll move from it. Templates: see "forwarding reference" in ch 6.2. |
| `void f(std::string_view x)` | Read-only string params — no construction overhead from `const char*`. |
| `void f(std::span<int> x)` | Read or write to a contiguous range — no allocation. |

### Default: `const T&` for non-trivial types

```cpp
void process(const std::string& name);     // good — no copy
void process(std::string name);            // copies; bad unless you're going to modify locally
```

For built-in types and tiny structs (≤ register-size), pass-by-value is fine and sometimes faster (no indirection).

### Sink parameters

If a function is going to **take ownership** of an argument (typically moving it into a member or container), the modern idiom is:

```cpp
class Manager {
    std::vector<Widget> widgets_;
public:
    void add(Widget w) {              // ← by value
        widgets_.push_back(std::move(w));
    }
};

// Caller
Widget w = make_widget();
manager.add(std::move(w));            // move
manager.add(make_widget());           // move from rvalue
```

`Widget w` (by value) is the **one signature** that works for both lvalues (movable from) and rvalues. The caller decides whether to move or copy.

Alternative: two overloads, `add(const Widget&)` and `add(Widget&&)`. More code; slightly faster for the copy case. Pass-by-value is the simpler idiom.

## Default arguments

```cpp
void log(const std::string& msg, int level = 1);

log("starting up");        // level defaults to 1
log("error!", 3);
```

Rules:
- Defaults are part of the **declaration**, usually in headers.
- Once a parameter has a default, all subsequent parameters must too.
- Defaults can be expressions, including function calls — evaluated at each call.

**Pitfall**: default argument expressions are scoped at the **declaration site**, not the call site:

```cpp
int counter = 0;
void f(int x = counter);   // counter is read at the call site, not here
```

Don't put non-trivial expressions in defaults — confusing.

## Overloading

Multiple functions with the same name, different parameter lists:

```cpp
int max(int a, int b)             { return (a > b) ? a : b; }
double max(double a, double b)    { return (a > b) ? a : b; }
const std::string& max(const std::string& a, const std::string& b)
                                  { return (a > b) ? a : b; }
```

The compiler picks the best match at the call site. Overload resolution is well-defined but complex; the gist:

1. Find candidates with matching names in scope.
2. Filter to those that can accept the arguments (with conversions).
3. Pick the **best match** by a precedence order.
4. If tied → ambiguity error.

### `=delete` to remove overloads

```cpp
void process(int x);
void process(double) = delete;      // ban implicit conversion from double

process(5);          // OK
process(3.14);       // compile error — selected overload is deleted
```

Useful for catching subtle bugs where unwanted conversions would otherwise compile.

### Overloading and references

```cpp
void process(int& x);                // takes lvalue
void process(int&& x);               // takes rvalue
void process(const int& x);          // takes anything (last-resort fallback)

int n = 5;
process(n);          // calls int&
process(10);         // calls int&&
process(std::move(n)); // calls int&&
```

This pattern (separate overloads for lvalue/rvalue) is used in containers' `push_back` etc., to avoid unnecessary copies of rvalues.

## Return values

```cpp
int compute() {
    return 42;
}
```

### Return-by-value with modern C++

Used to be expensive. Now: **return-by-value is the default** thanks to:
- **RVO** (Return Value Optimization) — the compiler builds the return value directly in the caller's space, no copy.
- **NRVO** (Named RVO) — same for named locals.
- **Move semantics** — fallback when copy elision doesn't apply.

```cpp
std::vector<int> make_vec() {
    std::vector<int> v;
    for (int i = 0; i < 1000; ++i) v.push_back(i);
    return v;             // no copy! RVO/NRVO
}

auto v = make_vec();      // v constructed in place
```

In C++17, copy elision is **mandatory** for prvalues — no copy/move even theoretically. For named returns (NRVO), elision is allowed but not required.

### Return-by-reference

```cpp
class Container {
    std::vector<int> data_;
public:
    int& operator[](size_t i)             { return data_[i]; }
    const int& operator[](size_t i) const { return data_[i]; }
};
```

Use return-by-reference when:
- You're a getter for a class member.
- You want chainable methods (`builder.set_x(1).set_y(2)`).
- The lifetime of the returned object outlives the call.

**Dangling reference traps**:

```cpp
int& bad() {
    int x = 5;
    return x;          // ← x dies; UB
}

const std::string& bad2() {
    return "hello";    // ← temporary; reference dangles
}
```

Don't return references to locals or temporaries. The compiler often warns; trust it.

### Trailing return type

```cpp
auto compute(int x, int y) -> int {
    return x + y;
}
```

Useful when the return type depends on arguments:

```cpp
template <typename A, typename B>
auto add(A a, B b) -> decltype(a + b) {
    return a + b;
}
```

C++14 lets you just say `auto add(A a, B b) { return a + b; }`. Trailing-return is mostly historical now.

## `auto` return type (C++14)

```cpp
auto compute(int x) {
    return x * 2;       // return type deduced as int
}
```

The compiler infers the return type from `return` statements. Useful for templates, lambdas, and short helpers.

**Pitfall**: deduced return type strips refs and cv-qualifiers:

```cpp
class Cache {
    std::string data_;
public:
    auto get() { return data_; }       // returns std::string (a COPY!)
    auto& get() { return data_; }      // returns std::string&
};
```

When in doubt, be explicit about reference returns.

## `noexcept`

Mark a function that won't throw:

```cpp
void may_throw();
void wont_throw() noexcept;
```

Benefits:
- The compiler can optimize: no need to emit unwind tables.
- Some STL operations (`std::vector` reallocation) prefer move over copy if the move is `noexcept` — material performance difference.
- Self-documenting.

If a `noexcept` function does throw, `std::terminate()` is called. So mark only what you're confident won't throw.

Common pattern:

```cpp
class Buffer {
    void* data_ = nullptr;
public:
    Buffer(Buffer&& other) noexcept : data_(other.data_) {
        other.data_ = nullptr;
    }
    // move-assignment ditto: noexcept
};
```

Move operations should usually be `noexcept` so the STL can take advantage.

## Function pointers

```cpp
int square(int x) { return x * x; }

int (*f)(int) = &square;        // function pointer
int (*f2)(int) = square;        // & is optional
int result = f(5);              // 25
```

In modern C++, prefer `std::function` or templates over raw function pointers, unless interfacing with C.

```cpp
#include <functional>

std::function<int(int)> f = square;
f = [](int x) { return x * 2; };    // can hold lambda too
```

## Variadic functions

Two flavors:

### C-style variadic (avoid)

```cpp
#include <cstdarg>
int sum(int count, ...) {
    va_list args;
    va_start(args, count);
    int total = 0;
    for (int i = 0; i < count; ++i) total += va_arg(args, int);
    va_end(args);
    return total;
}
sum(3, 1, 2, 3);
```

Type-unsafe, error-prone. Don't use unless interfacing with `printf`-style APIs.

### Variadic templates (C++11) — preferred

```cpp
template <typename... Args>
int sum(Args... args) {
    return (... + args);   // C++17 fold expression
}
sum(1, 2, 3);        // returns 6
```

Type-safe, expanded at compile time. Detailed in chapter 4.4.

## Inline functions

```cpp
inline int square(int x) { return x * x; }
```

As noted in 1.5, `inline` today is about **linker dedup**, not actual inlining (the compiler decides that). Used to:
- Define functions in headers (one definition across TUs).
- Document that a function may be defined in multiple TUs.

## `[[nodiscard]]` (C++17)

Mark a function whose return value should not be ignored:

```cpp
[[nodiscard]] int process();

process();           // warning — return value discarded
```

Use for:
- Functions returning errors/status (`Status`, `Result`, `expected`).
- Functions where ignoring the return is almost always a bug (`std::async`'s return).
- Constructors of resource handles.

C++20 extended this with explanation strings: `[[nodiscard("must check status")]]`.

## `[[noreturn]]`

Mark a function that never returns (terminates, throws, or loops forever):

```cpp
[[noreturn]] void die(const std::string& msg);
```

Helps the compiler reason about control flow (e.g., no need to emit a `return` after a call to `die`).

## Common pitfalls

### 1. Slicing on pass-by-value of polymorphic types

```cpp
class Base { public: virtual void f(); };
class Derived : public Base { void f() override; };

void use(Base b);       // ← takes Base BY VALUE — slices!
Derived d;
use(d);                  // d's Derived-ness is lost
```

Fix: take by reference or pointer.

```cpp
void use(const Base& b);   // OK
void use(Base* b);          // OK
```

### 2. Returning `&` to a temporary

```cpp
const int& bad() {
    return 5;            // 5 is a prvalue; reference dangles
}
```

UB. Most compilers warn.

### 3. Reusing names across overloads with refs

```cpp
void f(int& x);
void f(const int& x);
// Calling f(5) → 5 is prvalue, can only bind to const int&; OK
// Calling f(n) (lvalue) → calls int& version
```

Ensure your overloads resolve unambiguously. The compiler often does, but be deliberate.

### 4. Default args at the wrong place

```cpp
// foo.h
int f(int x, int y = 5);

// foo.cpp
int f(int x, int y = 5) { ... }   // ← duplicate default; some compilers error
```

Defaults usually go on the **declaration** (header), not the definition.

## Summary

| Decision | Default rule |
|---|---|
| Read-only parameter (big type) | `const T&` |
| Read-only parameter (small type) | `T` by value |
| Modifiable output param | `T&` |
| Sink (you'll keep/store the arg) | `T` by value or `T&&` |
| Optional / nullable | `T*` or `std::optional<T>` |
| String parameter | `std::string_view` |
| Range parameter | `std::span<T>` |
| Return non-trivial | by value (RVO + move) |
| Return for chaining / getter | reference |
| Don't ignore return | `[[nodiscard]]` |
| Won't throw | `noexcept` |

Next: overloading and default arguments in depth.
