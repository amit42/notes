# 5.5 — Utility Types: `optional`, `variant`, `any`, `tuple`, `pair`, `span`

> C++17 added a suite of utility types that close common API gaps. `optional<T>` for nullable returns, `variant<T...>` for tagged unions, `any` for type-erased single values, `tuple` for fixed-size heterogeneous bundles, `span` for views over contiguous ranges. Knowing them sharply improves API design.

## `std::optional<T>` — "T or nothing"

```cpp
#include <optional>

std::optional<int> find_age(const std::string& name) {
    if (name == "Alice") return 30;
    return std::nullopt;
}

auto age = find_age("Alice");
if (age) {                       // has value
    std::cout << *age;
}
if (age.has_value()) {           // synonym
    std::cout << age.value();
}

int n = age.value_or(0);          // 30, or 0 if absent
```

**When to use**:
- Function returns "maybe-a-value" (lookup, parse, optional config).
- Replaces sentinel values (e.g., -1, "" to mean "not found").
- Replaces nullable pointers when ownership isn't needed.

**`optional<T&>` doesn't exist** (debated; C++26 may add). Workarounds:
- `T*` (nullable pointer).
- `std::optional<std::reference_wrapper<T>>`.

### Operations

```cpp
auto o = std::optional<int>{5};
o.reset();                       // now empty
o = 42;                          // assign value
o = std::nullopt;                // assign empty
*o;                              // dereference (UB if empty)
o->member;                       // access member
o.value_or(default_val);          // value or default
```

### Chaining (C++23 monadic ops)

```cpp
auto result = find_age("Alice")
    .and_then([](int age) { return std::optional{age * 2}; })
    .or_else([] { return std::optional{0}; });
```

Pre-23, you nest manually.

## `std::variant<T...>` — "one of these types"

A type-safe tagged union:

```cpp
#include <variant>

std::variant<int, double, std::string> v = 5;
v = 3.14;
v = "hello";

// Visit — handle each type
std::visit([](const auto& x) {
    std::cout << x;
}, v);
```

### Querying

```cpp
v.index();                  // current alternative index (0, 1, 2)
std::holds_alternative<int>(v);
std::get<int>(v);           // throws std::bad_variant_access if wrong
std::get<0>(v);             // by index
std::get_if<int>(&v);       // pointer or nullptr — non-throwing
```

### Visit with overloaded lambdas

```cpp
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template<class... Ts> overloaded(Ts...) -> overloaded<Ts...>;

std::visit(overloaded{
    [](int n)               { std::cout << "int: " << n; },
    [](double d)            { std::cout << "double: " << d; },
    [](const std::string& s){ std::cout << "string: " << s; },
}, v);
```

The pattern for type-specific behavior on each variant.

### When to use `variant`

- Closed set of types (known at compile time).
- Replaces inheritance hierarchies for closed sets.
- More efficient than inheritance + virtual (no heap; no vtable).

**Cost**: each value takes `max(sizeof(Ts)...)` bytes. Plus a discriminant.

### `std::monostate` for "empty" variant

```cpp
std::variant<std::monostate, int, std::string> v;  // default-constructible (no value)
v.index();    // 0 (monostate)
```

## `std::any` — "any type at all"

Type-erased storage for a single value of unknown type:

```cpp
#include <any>

std::any a = 5;
a = std::string{"hello"};
a = 3.14;

int n = std::any_cast<int>(a);      // throws if wrong
```

**Rarely used** in well-designed code. If you find yourself reaching for `any`, ask if `variant` or templates would work.

Use cases:
- Heterogeneous configuration / dictionary.
- Plugin systems where types are unknown.
- Implementing reflection-like systems.

## `std::tuple<T...>` — fixed-size heterogeneous

```cpp
#include <tuple>

std::tuple<int, std::string, double> t{1, "hello", 3.14};
int n = std::get<0>(t);
auto& s = std::get<1>(t);
double d = std::get<double>(t);     // by type

// Structured binding (C++17)
auto [a, b, c] = t;
```

### `std::make_tuple`

```cpp
auto t = std::make_tuple(1, "hello", 3.14);
// std::tuple<int, const char*, double>
```

### Returning multiple values

```cpp
std::tuple<int, std::string> compute() {
    return {42, "done"};
}

auto [n, s] = compute();      // structured binding
```

Most modern C++ uses **structured-binding-friendly returns** for multi-value returns. `std::tuple` is fine; a small struct is often clearer (named fields beat indices).

### `std::tie`

For lexicographic compare:

```cpp
struct Person { std::string name; int age; };
bool operator<(const Person& a, const Person& b) {
    return std::tie(a.name, a.age) < std::tie(b.name, b.age);
}
```

C++20: just default `<=>` for free.

### `std::pair`

`std::tuple` of two elements. Often returned by associative containers' `insert`, `find`, etc.

```cpp
std::pair<bool, int> result{true, 5};
auto& [success, value] = result;
```

## `std::span<T>` (C++20)

A non-owning view of a contiguous range:

```cpp
#include <span>

void process(std::span<int> s) {
    for (int& x : s) x *= 2;
}

int arr[10] = {0};
std::vector<int> v(20);
std::array<int, 5> a;

process(arr);    // works
process(v);      // works
process(a);      // works
process({v.begin(), 5});   // view first 5
```

**The right parameter type for "any contiguous range of int"**, generalizing over array, vector, span itself.

### Dynamic vs static extent

```cpp
std::span<int>          dynamic;       // size known at runtime
std::span<int, 5>       static_size;   // size = 5 in the type
```

Static spans are useful when the size is fixed (e.g., fixed-format network packets).

### `std::span` vs `std::string_view`

`span` is the general version (any T); `string_view` is the char-specific version with string ops.

## `std::reference_wrapper`

A copyable reference:

```cpp
int x = 5;
std::reference_wrapper<int> r = std::ref(x);
r.get() = 10;
// x is 10
```

Use cases:
- Put references in containers (`std::vector<std::reference_wrapper<T>>`).
- Pass references through functions that take by value (`std::thread`, `std::bind`).

## `std::expected` (C++23) — value or error

```cpp
std::expected<int, std::string> parse(std::string_view s) {
    int n;
    auto [ptr, ec] = std::from_chars(s.data(), s.data()+s.size(), n);
    if (ec != std::errc{}) return std::unexpected("parse error");
    return n;
}

auto r = parse("42");
if (r) {
    std::cout << *r;
} else {
    std::cout << "error: " << r.error();
}
```

Like Rust's `Result`. Cleaner than throwing exceptions for expected error cases. Use when:
- The error is a normal flow (parsing, lookup).
- You want to make error-handling explicit.

If you don't have C++23, use `std::variant<T, ErrorType>` or `outcome` library.

## `std::initializer_list<T>`

For `{}` literals:

```cpp
std::vector<int> v = {1, 2, 3};
std::vector<int> v2{1, 2, 3};

// Take initializer_list as parameter
void f(std::initializer_list<int> il) {
    for (int x : il) std::cout << x;
}
f({1, 2, 3});
```

Used internally by containers. You can use it in your own APIs for `{}`-literal acceptance.

## Pitfalls

### 1. `optional<bool>` — three states

```cpp
std::optional<bool> b = false;
if (b) { /* ← runs! b has value, even though value is false */ }

if (b && *b) { /* runs only when b == true */ }
```

`if (b)` checks "has value," not the value's truthiness. Always destructure.

### 2. `variant` default state

```cpp
std::variant<int, std::string> v;        // default-constructs the first alt (int = 0)
```

If you want "no alternative," use `std::variant<std::monostate, int, std::string>`.

### 3. `tuple` indexing by integer

```cpp
auto& x = std::get<0>(t);     // by index
auto& y = std::get<int>(t);   // by type (only if int appears exactly once)
```

Confusing when types repeat. Prefer named structs for clarity.

### 4. `span` lifetime

Like `string_view`: doesn't own. Don't outlive the underlying container.

### 5. `any_cast` exception

```cpp
std::any a = 5;
double d = std::any_cast<double>(a);     // throws std::bad_any_cast
```

Use `std::any_cast<T>(&a)` (pointer overload) for non-throwing check.

## Quick reference

| Type | Use for |
|---|---|
| `std::optional<T>` | "Maybe a T" |
| `std::variant<Ts...>` | "One of these types" — closed set |
| `std::any` | "Any type" — usually a smell |
| `std::tuple<Ts...>` | Heterogeneous fixed-size bundle |
| `std::pair<T, U>` | Two-elem tuple — often comes from STL |
| `std::span<T>` | View of contiguous range |
| `std::string_view` | View of string |
| `std::reference_wrapper<T>` | Copyable reference |
| `std::expected<T, E>` (C++23) | Value or error |
| `std::initializer_list<T>` | `{}` literal parameter |

Next: IO and filesystem.
