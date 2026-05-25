# 1.1 — Types, Variables, and Initialization

> Modern C++ has more ways to make a variable than any other mainstream language. Get the basics right early — `auto`, uniform initialization, `const`/`constexpr` — and the rest of the language is much friendlier. Get them wrong (e.g., the "most vexing parse," uninitialized variables, implicit narrowing) and you'll lose hours to bugs that the compiler should have caught.

## Fundamental types

C++ inherits C's fundamental types and adds a few of its own.

| Category | Types |
|---|---|
| Integer | `int`, `short`, `long`, `long long` — with `signed`/`unsigned` variants |
| Fixed-width | `int8_t`, `int16_t`, `int32_t`, `int64_t` (and unsigned variants), from `<cstdint>` |
| Boolean | `bool` |
| Character | `char`, `wchar_t`, `char16_t`, `char32_t`, `char8_t` (C++20) |
| Floating | `float`, `double`, `long double` |
| Void | `void` |
| Auto-deduced | `auto`, `decltype(expr)` |

Sizes vary by platform — `int` is *at least* 16 bits but typically 32; `long` is *at least* 32 bits, 32 on Windows and 64 on most Linux/macOS. **Don't write code that depends on a specific size of `int` or `long`.** Use `<cstdint>` types when you need exact widths.

### Why fixed-width matters

```cpp
int packet_size;              // 16-bit on some embedded, 32-bit on PC
uint32_t packet_size;         // guaranteed 32-bit unsigned everywhere
```

For protocols, file formats, or any cross-platform data, fixed-width is non-negotiable.

### Signed vs unsigned — a few rules

- For arithmetic, prefer **signed** integers. Unsigned wraparound is well-defined but surprising; signed overflow is UB (the optimizer assumes it can't happen).
- For sizes/indices, the STL uses `size_t` (unsigned). Match that for STL-adjacent code.
- Never mix signed and unsigned in comparisons — `-1 < 0u` is **false** (because `-1` gets converted to a huge `unsigned`).

## Variable declaration

```cpp
int x;            // declares (and default-initializes) x — for built-ins, NOT zero!
int y = 42;       // copy-initialization
int z(42);        // direct-initialization
int w{42};        // direct-list-initialization (uniform init, C++11)
```

### The four kinds of initialization (briefly)

| Form | Behavior |
|---|---|
| `T x;` | Default-init: for built-ins → **uninitialized garbage**; for classes → calls default ctor |
| `T x = expr;` | Copy-init: constructs via implicit conversion + copy |
| `T x(expr);` | Direct-init: constructs by calling ctor directly |
| `T x{expr};` | Direct-list-init (C++11): uniform, **disallows narrowing** |

**Critical fact**: `int x;` does *not* zero-initialize for built-in types in function scope. The value is whatever happened to be in that stack location. **Always initialize.**

```cpp
int counter = 0;     // safe
int counter;         // ← UB if you read it before writing
```

Tools like `-Wuninitialized` catch some cases. Don't rely on them.

## Uniform initialization (C++11) — `{}`

The single biggest fix C++11 made to the language. One syntax that works for everything:

```cpp
int x{42};
std::vector<int> v{1, 2, 3};
std::map<std::string, int> m{{"a", 1}, {"b", 2}};

struct Point { int x, y; };
Point p{3, 4};
```

**Reasons to prefer `{}` over `()`:**

1. **No narrowing**:
   ```cpp
   int a(3.14);   // OK, silently truncates to 3
   int b{3.14};   // ← compile error, narrowing not allowed
   ```

2. **No most-vexing-parse**:
   ```cpp
   Widget w();    // ← declares a function returning Widget, not a Widget!
   Widget w{};    // ← unambiguously default-constructs
   ```

3. **Works for aggregates and PODs without ctors.**

**The one gotcha**: containers with `std::initializer_list` constructors:
```cpp
std::vector<int> a(10, 5);   // 10 elements, all 5
std::vector<int> b{10, 5};   // 2 elements: 10 and 5  ← !!
```

The `{}` form prefers an `initializer_list` ctor when one exists. For vector and friends, use `()` when you want size/value semantics.

## `auto` type deduction (C++11)

Let the compiler infer the type:

```cpp
auto x = 42;             // int
auto y = 3.14;           // double
auto s = "hello";        // const char*  (not std::string!)
auto v = std::vector{1, 2, 3};  // std::vector<int>
```

**When to use `auto`:**

- The type is obvious from context (`auto it = container.begin()`).
- The type is verbose or implementation-defined (`auto lambda = [](int x) { return x + 1; }`).
- You want to avoid implicit conversions (`auto`'s deduced type is exact).

**When NOT to use `auto`:**

- The reader can't easily tell what type it is.
- You need to ensure a specific type (e.g., a public API expecting `int64_t`, not `int`).
- For numeric literals where type matters: `auto x = 0;` gives `int`, not `int64_t`.

### `auto` and references

```cpp
auto x = expr;        // by value — strips refs, cv-qualifiers
auto& x = expr;       // by reference
const auto& x = expr; // by const reference (safe default for read-only access)
auto&& x = expr;      // forwarding reference (advanced — see chapter 6.2)
```

The most common idiom for range-for:

```cpp
for (const auto& item : container) { /* read-only */ }
for (auto& item : container) { /* modify */ }
```

## `decltype` — the other type-inference tool

`decltype(expr)` gives you the type of an expression *without evaluating it*:

```cpp
int x = 5;
decltype(x) y;        // y is int

const int& r = x;
decltype(r) z = x;    // z is const int&  (preserves ref/const)
```

Use cases:
- Template metaprogramming where you need the exact type.
- Return-type deduction in templated functions:
  ```cpp
  template <typename A, typename B>
  auto add(A a, B b) -> decltype(a + b) {  // C++11 trailing return
      return a + b;
  }
  ```
  C++14 simplifies this to just `auto add(A a, B b) { return a + b; }`.

## Built-in literals

```cpp
auto a = 42;        // int
auto b = 42L;       // long
auto c = 42LL;      // long long
auto d = 42U;       // unsigned
auto e = 42ULL;     // unsigned long long
auto f = 3.14;      // double
auto g = 3.14f;     // float
auto h = 3.14L;     // long double
auto i = "hello";   // const char[6]   (an array, decaying to const char*)
auto j = L"wide";   // const wchar_t*
auto k = u8"utf8";  // const char* (C++20: const char8_t*)
```

### C++14 built-in literals

```cpp
auto bin = 0b1010;        // binary, 10
auto hex = 0xFF;          // hex
auto pretty = 1'000'000;  // digit separator

using namespace std::chrono_literals;
auto d = 24h;             // chrono::hours
auto t = 100ms;           // chrono::milliseconds

using namespace std::string_literals;
auto s = "hello"s;        // std::string  (vs "hello" → const char*)

using namespace std::complex_literals;
auto z = 2.0 + 3.0i;      // std::complex<double>
```

The `s` literal in particular is a quality-of-life upgrade: prefer it to writing `std::string("hello")`.

### User-defined literals

You can define your own:

```cpp
constexpr long double operator"" _km(long double v) { return v * 1000.0; }
constexpr long double operator"" _mi(long double v) { return v * 1609.344; }

auto distance = 5.0_km + 3.0_mi;  // type-safe unit conversion
```

Use sparingly — overuse makes code hard to read. Best for units, hex strings, time durations.

## Narrowing conversions

C-style and C++ implicit conversions allow narrowing (loss of precision/range):

```cpp
double d = 3.14;
int n = d;        // OK in C++, silently truncates to 3
```

This is a footgun. `{}`-init disallows it:

```cpp
int n{d};         // compile error
```

Same for:
```cpp
long big = 1'000'000'000'000;
int n{big};       // compile error
```

Use `{}` everywhere. Force narrowing only when you mean to: `int n = static_cast<int>(d);`.

## `static_cast` and friends — the typed casts

C-style casts (`(int)d`) are powerful and unsafe: they're whatever cast happens to work. Prefer the typed casts:

| Cast | Purpose |
|---|---|
| `static_cast<T>(x)` | Type-checked numeric / inheritance / well-defined conversions |
| `const_cast<T>(x)` | Add or remove `const`/`volatile` |
| `reinterpret_cast<T>(x)` | Bit-pattern reinterpret (e.g., `char*` ↔ `int*`) — dangerous |
| `dynamic_cast<T>(x)` | Polymorphic downcast with RTTI; returns `nullptr` on failure |
| `std::bit_cast<T>(x)` | C++20, type-punning safely (replaces `memcpy` and `reinterpret_cast`) |

```cpp
double d = 3.14;
int i = static_cast<int>(d);     // truncates

void* p = std::malloc(100);
int* arr = static_cast<int*>(p); // OK between void* and T*

Base* b = new Derived();
Derived* d = dynamic_cast<Derived*>(b);  // checked downcast
```

**Reach for `reinterpret_cast` only when you understand the platform**. It's a low-level operation; no semantic checking.

## Type aliases

Two ways:

```cpp
// C-style typedef (still works)
typedef std::vector<std::string> StringList;

// C++11 using (better — supports templates)
using StringList = std::vector<std::string>;

template <typename T>
using Vec = std::vector<T>;   // alias template

Vec<int> v;                   // std::vector<int>
```

Always use `using` in new code — `typedef` doesn't support template aliases.

## Default initialization gotcha — class members

For class members, the rules differ from local variables:

```cpp
struct S {
    int x;     // garbage if not initialized
    int y = 0; // C++11 member initializer — always 0
};

S s;           // s.x is garbage, s.y is 0
```

**Always default-initialize member variables** in the class definition. C++11 made this easy. It eliminates an entire class of bugs.

```cpp
struct Config {
    int max_retries = 3;
    bool verbose = false;
    std::string log_path = "/var/log/app.log";
};
```

## Putting it together — modern style

```cpp
#include <cstdint>
#include <string>
#include <vector>

namespace shop {

constexpr int kMaxItems = 100;             // compile-time constant
using ItemId = int64_t;                    // domain-specific alias

struct Item {
    ItemId id = 0;                          // always init members
    std::string name = "";
    double price = 0.0;
};

void process(const std::vector<Item>& items) {
    for (const auto& item : items) {        // const& for read-only
        // ...
    }
}

}  // namespace shop
```

Compared to:

```cpp
// pre-C++11 style — common in legacy code
#define MAX_ITEMS 100

struct Item {
    long id;
    char name[256];
    double price;
};

void process(Item* items, int count) {
    for (int i = 0; i < count; i++) {
        // ...
    }
}
```

The modern version: type-safe, can't overflow `name`, no manual size tracking, no magic preprocessor constants.

## Quick reference

| Rule | What |
|---|---|
| Always initialize | `int x = 0;`, not `int x;` |
| Prefer `{}` initialization | Catches narrowing, no most-vexing-parse |
| Prefer `auto` for obvious types | But not for cross-API type contracts |
| `const auto&` in range-for | Default for read-only iteration |
| Fixed-width types for protocols | `int32_t`, not `int` |
| Avoid C-style casts | Use `static_cast` and friends |
| Default-initialize members | `int x = 0;` inside the struct |
| Never compare signed/unsigned | The implicit conversion bites |
| `using` over `typedef` | Template-friendly |

Next: references, pointers, and memory.
