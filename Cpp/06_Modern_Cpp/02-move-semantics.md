# 6.2 — Move Semantics and Rvalue References

> Move semantics (C++11) is the biggest performance win in modern C++. Instead of copying expensive objects, you can **transfer ownership** of internals. The mechanism: rvalue references (`T&&`) and `std::move`. With them, returning `std::vector<int>` from a function is free. Without them, it's expensive.

## Lvalue vs rvalue — the brief version

```cpp
int x = 5;           // x is an lvalue
5;                   // 5 is an rvalue
x + 1;               // x+1 is an rvalue (a temporary value)
foo();               // return value is an rvalue (a temporary)

int& lref = x;       // lvalue reference to x
int&& rref = 5;      // rvalue reference to a temporary
int& bad = 5;        // ← compile error: can't bind non-const lvalue ref to rvalue
const int& cref = 5; // ← OK — const lvalue ref binds to rvalue (extends lifetime)
```

Lvalue = "has an identity, you could take its address."
Rvalue = "no persistent identity; a temporary."

The terminology gets more complex (xvalues, prvalues, glvalues) — for daily use, the lvalue/rvalue distinction is enough.

## Why move semantics

```cpp
std::vector<int> make_vec() {
    std::vector<int> v(1'000'000, 42);
    return v;
}

auto x = make_vec();
```

Pre-C++11, the return would **copy** the million-element vector. With move semantics (and RVO), it's free — just a pointer transfer.

## Rvalue references

```cpp
int x = 5;
int&& r = 5;            // r is an rvalue reference, binds to the temporary 5
int&& r2 = x;           // compile error — x is an lvalue
int&& r3 = std::move(x); // OK — std::move makes x rvalue-castable
```

Rvalue references look like a special kind of reference; they're used in **overload resolution** to distinguish "I got a temporary" from "I got an existing object."

## Move constructor and move assignment

```cpp
class Buffer {
    int* data_;
    size_t size_;
public:
    // Copy constructor — duplicates
    Buffer(const Buffer& other)
        : data_(new int[other.size_]), size_(other.size_) {
        std::copy(other.data_, other.data_ + size_, data_);
    }

    // Move constructor — steals
    Buffer(Buffer&& other) noexcept
        : data_(other.data_), size_(other.size_) {
        other.data_ = nullptr;
        other.size_ = 0;
    }

    // Move assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            data_ = other.data_;
            size_ = other.size_;
            other.data_ = nullptr;
            other.size_ = 0;
        }
        return *this;
    }
};
```

After move:
- The moved-into object has the stolen state.
- The moved-from object is in a **valid but unspecified** state (typically empty/zeroed for STL types).

### `noexcept` on move

```cpp
Buffer(Buffer&& other) noexcept : data_(other.data_), size_(other.size_) {
    other.data_ = nullptr; other.size_ = 0;
}
```

The `noexcept` is **essential** for `std::vector` reallocation to use move instead of copy. Without it, the standard requires copy to maintain strong exception safety.

**Always make move ops `noexcept`.**

## `std::move` — the cast

`std::move(x)` is just a **static_cast** to `T&&`. It doesn't actually move anything; it tells overload resolution to **prefer** the move overload:

```cpp
std::string a = "hello";
std::string b = std::move(a);    // move-construct b from a
// a is now empty (unspecified, but typically empty)
```

Without `std::move`, you'd copy. With it, you move.

```cpp
template <typename T>
constexpr std::remove_reference_t<T>&& move(T&& t) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(t);
}
```

That's the whole implementation. Just a cast.

## When does the compiler implicitly move?

- **Returning a local variable by value** (NRVO + move).
- **Throwing a local variable**.
- **Returning from a function via the return statement** (with various rules).

```cpp
std::vector<int> make() {
    std::vector<int> v;
    return v;        // implicitly moves (or RVO elides entirely)
}
```

Don't write `return std::move(v);` — it can **prevent** RVO (defeats copy elision). Just `return v;`.

## RVO / NRVO

**RVO** (Return Value Optimization): the compiler builds the returned object **directly in the caller's space**, eliminating copy/move:

```cpp
Widget make() {
    return Widget{};      // RVO — caller's storage used directly
}

Widget w = make();        // no copy or move
```

**NRVO** (Named RVO): same for named locals. Required when possible.

In C++17, copy elision for prvalues is **mandatory**:

```cpp
auto w = Widget{};       // even theoretically, no copy/move
```

## Forwarding references (template `T&&`)

In a template, `T&&` has special meaning — **forwarding reference**:

```cpp
template <typename T>
void wrapper(T&& arg) {        // forwarding reference
    callee(std::forward<T>(arg));
}
```

- If you pass an lvalue: `T = X&`, then `T&& = X& &&` collapses to `X&`. `forward` returns lvalue ref.
- If you pass an rvalue: `T = X`, then `T&& = X&&`. `forward` returns rvalue ref.

This lets the wrapper **forward** the value category to the callee unchanged.

```cpp
std::string s = "hi";
wrapper(s);          // calls callee(s) — as lvalue
wrapper("hi");       // calls callee("hi") — as rvalue
wrapper(std::move(s)); // calls callee(s) — as rvalue
```

### `std::forward` vs `std::move`

```cpp
std::move(x);           // unconditionally rvalue
std::forward<T>(x);     // rvalue or lvalue, depending on T
```

In a forwarding-reference template, **always use `std::forward`** to preserve value category.

```cpp
template <typename T>
void wrapper(T&& arg) {
    std::move(arg);        // always rvalue — even if caller passed lvalue (probably wrong)
    std::forward<T>(arg);  // preserves the caller's value category (correct)
}
```

Pattern: `T&&` parameter → `std::forward<T>(...)`.

## Forwarding reference vs rvalue reference

```cpp
template <typename T> void f(T&& x);     // forwarding reference (T is deduced)
void g(Widget&& x);                       // rvalue reference (no deduction)
```

The `T&&` is "forwarding" only when `T` is a template parameter being deduced. A concrete `Widget&&` is just an rvalue reference.

## `decltype(auto)` for forwarding return

```cpp
template <typename F, typename... Args>
decltype(auto) invoke(F&& f, Args&&... args) {
    return std::forward<F>(f)(std::forward<Args>(args)...);
}
```

`decltype(auto)` preserves the return value category. Without it, `auto` would strip references.

## Perfect forwarding in containers — `emplace_back`

```cpp
std::vector<Widget> v;
v.emplace_back(arg1, arg2, arg3);

// Internally:
template <typename... Args>
void emplace_back(Args&&... args) {
    new (slot) Widget(std::forward<Args>(args)...);
}
```

Constructs the `Widget` in place from the forwarded args. No temporary `Widget` is created and moved.

`emplace_back(x, y)` vs `push_back(Widget{x, y})`: the former skips one move.

## Moved-from state

After moving from an object:
- It's in a **valid** state (can be destroyed, can be reassigned).
- Its **value is unspecified**.

```cpp
std::string s = "hello";
auto t = std::move(s);
s.size();        // unspecified — usually 0 for STL but not guaranteed
s.clear();       // OK — operations are valid
s = "new";       // OK — reassignable
```

Practical rule: don't use a moved-from object except to destroy or reassign it.

## Move-only types

Some types have **no** copy operations:

```cpp
std::unique_ptr<T>      // move-only
std::thread             // move-only
std::lock_guard         // non-copyable, non-movable
```

Move-only is the right choice for **exclusive-ownership resources**.

To make your own type move-only:

```cpp
class MyResource {
public:
    MyResource(const MyResource&) = delete;
    MyResource& operator=(const MyResource&) = delete;
    MyResource(MyResource&&) noexcept = default;
    MyResource& operator=(MyResource&&) noexcept = default;
};
```

## Performance — what's "free" and what isn't

| Operation | Cost |
|---|---|
| `int x = std::move(other_int);` | Same as copy (trivial type) |
| `std::string s = std::move(other);` | Pointer swap — very cheap |
| `std::vector<T> v = std::move(other);` | Pointer swap — very cheap |
| `Widget w = std::move(other);` | Depends on Widget's move ctor |
| Return-by-value of local | Usually free (RVO) |

For primitive types, move is no faster than copy. For types managing heap resources, move is enormously faster.

## Pitfalls

### 1. Moving the same variable twice

```cpp
auto a = std::move(b);
auto c = std::move(b);    // ← b was already moved — UB on use
```

After move, treat the source as "consumed."

### 2. `std::move` on a `const` object

```cpp
const std::string s = "hello";
auto t = std::move(s);     // ← compiles, but no move happened — s is const, so the copy ctor is used
```

Move requires a non-const source. `const` blocks moves silently.

### 3. `return std::move(local)` preventing RVO

```cpp
std::vector<int> make() {
    std::vector<int> v;
    return std::move(v);     // ← prevents RVO; forces a move (still cheap, but worse than no move)
}
```

Just `return v;`. The compiler will move or elide as appropriate.

### 4. Move from a member without nulling it

```cpp
Widget(Widget&& o) noexcept : data_(o.data_) {}   // ← didn't null o.data_
~Widget() { delete data_; }                       // both objects delete the same pointer
```

Always reset the moved-from member.

### 5. Forgetting `std::forward` in templates

```cpp
template <typename T>
void wrap(T&& x) {
    callee(x);                  // ← always passes as lvalue, even if x is an rvalue
}

// Correct:
template <typename T>
void wrap(T&& x) {
    callee(std::forward<T>(x));
}
```

## Quick reference

| Construct | Meaning |
|---|---|
| `T&&` (non-template) | Rvalue reference |
| `T&&` (template, deduced) | Forwarding reference |
| `std::move(x)` | Cast to rvalue ref — enables move |
| `std::forward<T>(x)` | Preserve value category in templates |
| `noexcept` on move | Required for STL move-on-realloc |
| `auto x = std::move(other);` | Standard move-init |
| `T&&` overload | "I got a temporary; can steal" |
| Move-only type | Delete copies; default moves |

Next: smart pointers.
