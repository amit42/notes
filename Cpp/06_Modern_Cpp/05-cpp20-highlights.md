# 6.5 — C++20 Highlights

> C++20 was a revolution release: **concepts**, **ranges**, **coroutines**, **modules**. Plus smaller delights like `std::format`, three-way comparison (`<=>`), designated initializers, and span. Some features (modules) are still maturing in compilers and build systems; others (concepts, ranges, format) are already broadly usable. This chapter is the top-down tour.

## Concepts

Constraints on template parameters with readable syntax (covered in depth in chapter 4.5):

```cpp
template <std::integral T>
T half(T x) { return x / 2; }

template <typename T>
concept Container = requires(T t) {
    typename T::value_type;
    { t.size() } -> std::convertible_to<size_t>;
    { t.begin() };
};
```

The single biggest readability improvement for generic code. **Use concepts in new code.**

## Ranges

A new abstraction on iteration. The `<ranges>` header gives you:

### Range-form algorithms

```cpp
#include <ranges>

std::vector<int> v{1, 2, 3, 4, 5};
std::ranges::sort(v);
std::ranges::find(v, 3);
std::ranges::any_of(v, [](int x) { return x > 2; });
```

No more `v.begin(), v.end()`.

### Views — lazy transformations

```cpp
auto evens_doubled = v
    | std::views::filter([](int x) { return x % 2 == 0; })
    | std::views::transform([](int x) { return x * 2; });

for (int x : evens_doubled) {
    std::cout << x;     // 4, 8
}
```

Views are **lazy** — no computation until iterated. They can be chained with `|`.

Standard views (`std::views::`):

| View | What |
|---|---|
| `filter(pred)` | Keep elements satisfying pred |
| `transform(fn)` | Apply fn to each |
| `take(n)` | First n elements |
| `drop(n)` | Skip first n |
| `take_while(pred)` / `drop_while(pred)` | Conditional |
| `reverse` | Reverse iteration |
| `iota(start)` / `iota(start, end)` | Range of integers |
| `single(x)` | Range of one element |
| `empty<T>` | Empty range |
| `split(delim)` | Split into subranges |
| `join` | Flatten ranges-of-ranges |
| `keys` / `values` | First/second of pair ranges (maps) |
| `enumerate` (C++23) | (index, value) pairs |
| `zip` (C++23) | Combine multiple ranges |

```cpp
for (int n : std::views::iota(0, 10)) { /* 0..9 */ }
for (const auto& [k, v] : m | std::views::keys) { /* iterate keys */ }
```

### Projections

Many range algorithms take a **projection** — extract a key for the operation:

```cpp
struct Person { std::string name; int age; };
std::vector<Person> people;

std::ranges::sort(people, std::less<>{}, &Person::age);
// Sort by age — projection is the &Person::age member pointer

std::ranges::find(people, "Alice", &Person::name);
```

Replaces awkward "comparator on derived key" code.

## `std::format` (and `std::print` in C++23)

```cpp
#include <format>

auto s = std::format("Hello {}, you are {} years old", name, age);
auto s2 = std::format("{:.2f}%", percentage);
auto s3 = std::format("{:>10}", "right");
```

Type-safe `printf`. Covered in chapter 5.4.

## Three-way comparison (`<=>`)

A single operator generates all six comparisons:

```cpp
struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;
};

Point a, b;
a < b;    // works
a == b;   // works
a >= b;   // works
```

The compiler synthesizes all six (`<`, `<=`, `==`, `!=`, `>`, `>=`) from the spaceship operator.

Returns one of:
- `std::strong_ordering` — total order (numerics, pointer compares).
- `std::weak_ordering` — equivalence (case-insensitive strings).
- `std::partial_ordering` — partial (floats with NaN).

```cpp
auto cmp = a <=> b;
if (cmp < 0)  { /* a < b */ }
if (cmp == 0) { /* a == b */ }
if (cmp > 0)  { /* a > b */ }
```

## Designated initializers

```cpp
struct Config {
    int max_retries;
    bool verbose;
    std::string path;
};

Config c{.max_retries = 3, .verbose = true, .path = "/etc"};
```

Like C. Must be in declaration order. Helpful for many-field structs.

## Modules (preview-quality)

```cpp
// my_module.cppm  (module interface unit)
export module my_module;
export int square(int x) { return x * x; }
export class Widget { /* ... */ };

// consumer.cpp
import my_module;
int main() { return square(5); }
```

Benefits over headers:
- No textual inclusion.
- Pre-parsed; faster compilation.
- No macro pollution.
- Explicit exports.

**Reality (as of 2026)**: build system support is uneven. CMake supports modules in recent versions; clang/MSVC/GCC support varies. Stick to headers for portable code, adopt modules incrementally if your toolchain supports them.

## Coroutines

A way to write asynchronous / suspendable code linearly.

```cpp
#include <coroutine>

generator<int> count_up_to(int n) {
    for (int i = 0; i < n; ++i) {
        co_yield i;
    }
}

for (int x : count_up_to(5)) {
    std::cout << x;     // 0 1 2 3 4
}
```

Three new keywords:
- `co_yield expr` — produce a value.
- `co_await expr` — wait for an async value.
- `co_return [expr]` — finish.

**Reality**: C++20 only provided the language-level mechanism. The standard library has no coroutine types — you need a library (cppcoro, libunifex, your own). C++23 added `std::generator` as the first standard coroutine type.

Async I/O frameworks (asio, libunifex) use coroutines heavily. For new code with a chosen framework, coroutines simplify async significantly.

Detailed in chapter 7.5.

## `std::span`

Non-owning view over contiguous range:

```cpp
void process(std::span<int> s) {
    for (int& x : s) x *= 2;
}

int arr[10] = {};
std::vector<int> v;
std::array<int, 5> a;

process(arr);     // OK
process(v);       // OK
process(a);       // OK
```

Covered in 5.5.

## `<bit>` — bit manipulation

```cpp
#include <bit>

std::has_single_bit(8);       // true (power of 2)
std::bit_ceil(13);            // 16 (next power of 2)
std::bit_floor(13);           // 8
std::bit_width(13);           // 4
std::countl_zero(8u);         // count leading zeros
std::countr_zero(8u);         // count trailing zeros
std::popcount(13);            // population count: # of 1 bits
std::rotl(x, n);              // rotate left
std::rotr(x, n);
std::byteswap(x);             // C++23
std::bit_cast<int>(0.5f);     // safe type-punning (no UB)
```

Replaces compiler intrinsics for portable bit twiddling.

## `consteval` and `constinit`

```cpp
consteval int square(int x) { return x * x; }   // MUST be compile-time
constexpr int x = square(5);                     // OK
int y = square(runtime);                         // compile error

constinit int counter = 0;                       // initialized at compile time; mutable
```

`consteval` is strict-compile-time. `constinit` initializes at compile time but doesn't make the variable `const`. Useful for avoiding static-init-order-fiasco.

## `std::source_location`

Replaces `__FILE__` / `__LINE__` macros:

```cpp
void log(const std::string& msg, 
         std::source_location loc = std::source_location::current()) {
    std::cout << loc.file_name() << ":" << loc.line() << " - " << msg;
}

log("hello");    // logs filename:line
```

## `std::chrono` enhancements

```cpp
using namespace std::chrono;

auto now = system_clock::now();
auto today = std::chrono::year_month_day{std::chrono::floor<days>(now)};
std::cout << today.year() << "-" << today.month() << "-" << today.day();

// Calendar arithmetic
auto event = 2026y / std::chrono::May / 25;
auto next_year = event + std::chrono::years{1};

// Time zones (require IANA db support)
auto tokyo = zoned_time{"Asia/Tokyo", now};
```

Big upgrade for calendar / time-zone code.

## `std::jthread` — joinable thread

`std::thread` is dangerous: you must `join` or `detach` before destruction.

`std::jthread`:
- Joins automatically on destruction.
- Supports cancellation via `std::stop_token`.

```cpp
std::jthread t([](std::stop_token st) {
    while (!st.stop_requested()) {
        do_work();
    }
});
// t joins automatically at scope exit
// or t.request_stop() to signal cancellation
```

Use `jthread` over `thread` in new code.

## Lambdas in unevaluated contexts and as template params

```cpp
// Lambda as default template arg (C++20)
template <auto F = []{ return 42; }>
auto get() { return F(); }

// Lambda in evaluated/SFINAE-style contexts
using T = decltype([](int x) { return x + 1; });
```

Niche. Useful in some metaprogramming.

## Pack expansion in lambda captures

```cpp
template <typename... Args>
auto make_callback(Args... args) {
    return [...args = std::move(args)]() {     // C++20 — packs in capture
        return process(args...);
    };
}
```

Pre-20, this was awkward; now it's clean.

## What didn't make it / partially landed

- **Modules**: in spec but compiler/build-system support is uneven.
- **Coroutines**: language but no stdlib types until C++23 added `std::generator`.
- **Networking TS**: still not in C++23. Use asio.

## Pitfalls

### 1. Ranges + lifetime

```cpp
auto view = make_vector() | std::views::filter(/* ... */);
for (int x : view) { /* ... */ }   // ← C++20: dangling — vector destroyed before iteration. C++23 fixes.
```

Be careful with views over temporaries. C++23's "borrowed range" rules helped.

### 2. `<=>` and `==`

When you default `<=>`, equality is generated **only if** the types support it. Sometimes you need to default both:

```cpp
struct Foo {
    auto operator<=>(const Foo&) const = default;
    bool operator==(const Foo&) const = default;       // sometimes needed
};
```

### 3. Coroutine framework wars

There's no standard coroutine library yet (C++23 has `std::generator`; richer types are still external). Picking a framework (asio, cppcoro, libunifex, stdexec) is a non-trivial decision.

### 4. Modules build complexity

Don't adopt modules until your build system supports them well. Diagnostics are still rough.

### 5. Concepts replace SFINAE — except when they don't

Some niche metaprogramming still needs SFINAE / type traits. Concepts are *almost* a full replacement.

## Migration tips

1. Replace `template <typename T>` + `enable_if` with concepts.
2. Use `std::ranges::algorithm(container, ...)` instead of `algorithm(c.begin(), c.end(), ...)`.
3. Use `std::format` instead of `<<`-chains.
4. Replace `__FILE__`/`__LINE__` with `std::source_location`.
5. Use `std::jthread` instead of `std::thread` where you don't need detach.
6. Use `<bit>` instead of compiler intrinsics for bit ops.
7. Default `<=>` for value types.
8. Use designated initializers for many-field configs.

## Quick reference

| Feature | Use |
|---|---|
| Concepts | Constrained generics; clearer errors |
| Ranges | Pipeline-style iteration with `\|` |
| Coroutines | Async / generator code (with framework) |
| Modules | Faster compile, cleaner exports (when toolchain supports) |
| `std::format` | Modern formatted output |
| `<=>` | One-line comparison |
| `std::span` | View of contiguous range |
| `std::jthread` | Joinable, cancellable threads |
| `<bit>` | Portable bit operations |
| `std::source_location` | Replace `__FILE__`/`__LINE__` |
| `consteval` / `constinit` | Compile-time discipline |

End of Chapter 6. Next: Concurrency.
