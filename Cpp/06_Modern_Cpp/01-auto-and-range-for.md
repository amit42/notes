# 6.1 — `auto`, `decltype`, and Range-for

> Three C++11 features that fundamentally changed daily C++ syntax. Together they made code dramatically less verbose and safer. Master them; they're in every modern codebase.

## `auto` for variable types

```cpp
auto x = 5;                            // int
auto y = 3.14;                         // double
auto v = std::vector{1, 2, 3};         // std::vector<int> (C++17 CTAD)
auto it = v.begin();                   // std::vector<int>::iterator
auto p = std::make_unique<Widget>();   // std::unique_ptr<Widget>
auto lambda = [](int x) { return x; }; // <some unspeakable type>
```

The compiler deduces the type from the initializer.

### Reference / const

```cpp
const std::string s = "hello";

auto a = s;                // std::string (copy! strips const)
auto& b = s;               // const std::string&
const auto& c = s;         // const std::string&
auto&& d = s;              // const std::string& (forwarding ref + lvalue → lvalue ref)
```

`auto` strips:
- References.
- Top-level cv-qualifiers.

Add `&` or `const auto&` to preserve them.

### When to use `auto`

**Yes**:
- Obvious from RHS: `auto v = std::vector<int>{...}`.
- Iterator types: `auto it = m.begin()`.
- Lambda types: `auto f = [](int x) { return x; }`.
- Avoiding implicit conversions: `auto n = some_function();`.

**No**:
- When type matters for documentation/contract: API boundaries, public methods.
- When deduction picks the wrong type: `auto n = 0;` (int, not int64_t).
- When the type is non-obvious to a reader.

### `auto*` and `auto&`

Be explicit when you want a pointer or reference:

```cpp
auto* p = &x;           // T*
auto& r = x;            // T&
const auto& r = x;      // const T&
```

`auto p = &x;` would also be `T*` — the `*` is redundant but documents intent.

### `auto` for function return types (C++14)

```cpp
auto compute() {
    return 5;        // returns int
}

auto identity(auto x) {
    return x;        // C++20 abbreviated function template
}
```

In templates, `auto` lets you return any deduced type. C++14 lifted this; C++20 made `auto` parameters generic.

**Pitfall**: deduced return strips refs and cv:

```cpp
class Cache {
    std::string data_;
public:
    auto get() { return data_; }       // returns by COPY
    auto& get() { return data_; }      // returns by REFERENCE
};
```

When in doubt, write the return type.

## `decltype`

`decltype(expr)` gives the type of `expr` **without evaluating it**:

```cpp
int x = 5;
decltype(x) y;            // int

const int& r = x;
decltype(r) z = x;        // const int&  — preserves refs and cv
```

`decltype` rules differ from `auto`:
- `decltype(name)` — the declared type.
- `decltype((name))` (double parens) — adds reference if not present.
- `decltype(expr)` — varies by value category.

```cpp
int x = 5;
decltype(x) a;            // int
decltype((x)) b = x;      // int& — parens make it an lvalue expression
```

The parens-rule is a famous gotcha. Avoid `decltype` of parenthesized expressions unless deliberate.

### `decltype(auto)` (C++14)

`auto` strips refs. `decltype(auto)` preserves them:

```cpp
class Cache {
    std::string data_;
public:
    auto& get() { return data_; }              // explicit reference
    decltype(auto) get() { return data_; }     // preserves reference
};
```

Useful for **perfect-forwarding** return types in templates:

```cpp
template <typename Container, typename Index>
decltype(auto) at(Container&& c, Index i) {
    return std::forward<Container>(c)[i];
}
```

Without `decltype(auto)`, the `[i]` would return a reference, but `auto` would strip it — you'd return by value.

## Range-for (C++11)

```cpp
for (auto x : v)              { /* copy */ }
for (auto& x : v)             { /* by reference */ }
for (const auto& x : v)       { /* read-only by ref — default */ }
```

Expansion:

```cpp
for (auto __it = std::begin(v), __end = std::end(v); __it != __end; ++__it) {
    auto& x = *__it;     // or auto, const auto&, etc.
    /* ... */
}
```

Works on:
- STL containers.
- C-style arrays (with size in type).
- Anything with `begin()` and `end()`.
- C++20 ranges and views.

### `const auto&` is the default

```cpp
for (const auto& x : v) { /* ... */ }
```

- `auto&` if modifying.
- `auto` (copy) only when you need to keep a separate value.

```cpp
// Bad
for (auto s : strings) { /* ... */ }    // copies each std::string

// Good
for (const auto& s : strings) { /* ... */ }
```

### Init statement (C++20)

```cpp
for (auto v = make_vector(); auto x : v) { /* ... */ }
```

Scopes the temporary to the loop. Helps avoid lifetime issues.

### Range-for with structured bindings

```cpp
std::map<std::string, int> m = /* ... */;
for (const auto& [key, value] : m) {
    std::cout << key << " → " << value;
}
```

Standard idiom for map iteration.

## Putting `auto`, `decltype`, range-for together

A typical modern C++ snippet:

```cpp
auto process(const std::vector<Order>& orders) {
    auto total = 0.0;
    for (const auto& order : orders) {
        total += order.amount;
    }
    return total;
}
```

vs the old way:

```cpp
double process(const std::vector<Order>& orders) {
    double total = 0.0;
    for (std::vector<Order>::const_iterator it = orders.begin();
         it != orders.end(); ++it) {
        total += it->amount;
    }
    return total;
}
```

Half the characters; same meaning; easier to read.

## CTAD and `auto` (C++17)

```cpp
auto v = std::vector{1, 2, 3};         // std::vector<int>
auto p = std::pair{1, "hello"};        // std::pair<int, const char*>
auto m = std::map{
    std::pair{std::string{"a"}, 1},
    std::pair{std::string{"b"}, 2},
};
```

CTAD makes `auto` even more useful: you don't have to write template arguments at all.

## Pitfalls

### 1. `auto` and `{}` initialization

```cpp
auto x = 5;             // int
auto y{5};              // int (C++17; was std::initializer_list<int> pre-17)
auto z = {5};           // std::initializer_list<int>
auto w{1, 2, 3};        // compile error (C++17+)
auto v = {1, 2, 3};     // std::initializer_list<int>
```

Use `=` for plain init; `{}` for direct (one-element-only with `auto`).

### 2. `auto` and proxy types

```cpp
std::vector<bool> v;
auto x = v[0];   // x is a proxy reference, NOT bool!
```

`std::vector<bool>::operator[]` returns a proxy. `auto` deduces the proxy type, which has surprising behavior. Either specify the type or call `.flip()` properly.

### 3. Range-for on temporaries

```cpp
for (auto& x : get_vector()) { /* ... */ }   // lifetime OK (C++11+ extends temporary)
for (auto& x : get_vector().something()) { /* ... */ }  // ← pre-C++23 UB; C++23 fixed
```

C++23 P2718 extends temporaries' lifetime for the full range-for expression. Pre-C++23, beware nested temporaries.

### 4. `auto` deducing `int` when you wanted `size_t`

```cpp
for (auto i = 0; i < v.size(); ++i) { /* ... */ }
// i is int; v.size() is size_t (unsigned). Comparison warning.
```

Use `size_t i = 0` or range-for.

### 5. `decltype` evaluating

```cpp
int x = 5;
decltype(x++) y;        // doesn't increment x; y is int
```

`decltype` doesn't evaluate — even side-effect expressions. Compiler computes only the type.

## Quick reference

| Tool | Use |
|---|---|
| `auto x = expr;` | Deduce type, by value (strips refs/cv) |
| `auto& x = expr;` | Deduce as reference |
| `const auto& x = expr;` | Default for read-only reference |
| `auto&& x = expr;` | Forwarding reference (templates) |
| `auto f(...)` | Return type deduced |
| `auto&` return | Returns reference |
| `decltype(auto) f(...)` | Preserves cv/ref of return expression |
| `decltype(expr)` | Type of expression without eval |
| `for (auto& x : range)` | Range-for; modifying |
| `for (const auto& x : range)` | Range-for; read-only |
| `for (auto [k, v] : map)` | Range-for + structured binding |

Next: move semantics.
