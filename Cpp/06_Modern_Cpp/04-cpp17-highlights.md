# 6.4 — C++17 Highlights

> C++17 was a refinement release rather than a revolution. The highlights here are features you should reach for daily: **structured bindings**, **`if constexpr`**, **fold expressions**, **inline variables**, **CTAD**, **mandatory copy elision**, and a flock of new utility types covered in chapter 5.5.

## Structured bindings

Decompose a tuple, pair, struct, or array:

```cpp
auto [x, y, z] = std::tuple{1, 2.0, "three"};

std::map<std::string, int> m = /* ... */;
for (const auto& [key, value] : m) { /* ... */ }

struct Point { int x, y; };
Point p{3, 4};
auto [px, py] = p;
```

The single biggest readability improvement of C++17. Use everywhere you'd otherwise call `std::get<0>` or `.first`/`.second`.

### Reference bindings

```cpp
auto& [k, v] = m_entry;    // modify in place
const auto& [k, v] = m_entry;  // read-only ref
```

## `if constexpr`

Compile-time `if` inside templates:

```cpp
template <typename T>
auto stringify(T x) {
    if constexpr (std::is_integral_v<T>) {
        return std::to_string(x);
    } else if constexpr (std::is_floating_point_v<T>) {
        return std::format("{:f}", x);
    } else {
        return std::string{x};
    }
}
```

Branches not taken **don't need to compile** for the given `T`. Replaces tons of SFINAE.

## Fold expressions

Apply an operator over a parameter pack (chapter 4.4):

```cpp
template <typename... Args>
auto sum(Args... args) { return (args + ...); }

template <typename... Args>
void print(Args... args) {
    ((std::cout << args << " "), ...);
}
```

Replaces recursive variadic templates for many cases.

## Class template argument deduction (CTAD)

Skip template args when deducible:

```cpp
std::pair p{1, "hello"};         // std::pair<int, const char*>
std::vector v{1, 2, 3};          // std::vector<int>
std::lock_guard lock{mtx};       // std::lock_guard<std::mutex>
```

For custom types, add deduction guides if needed:

```cpp
template <typename T>
struct Wrapper {
    Wrapper(T) {}
};
template <typename T> Wrapper(T) -> Wrapper<T>;     // deduction guide

Wrapper w{5};                     // Wrapper<int>
```

## Mandatory copy elision

```cpp
auto w = Widget{};                // C++17: definitely no copy/move, even theoretically
auto w = make_widget();           // same — RVO
```

C++17 made copy elision **required** for prvalues (i.e., temporaries). Pre-17, it was an allowed optimization; now compilers must elide. This means you can return non-movable, non-copyable types from functions:

```cpp
struct NoCopy {
    NoCopy() = default;
    NoCopy(const NoCopy&) = delete;
    NoCopy(NoCopy&&) = delete;
};

NoCopy make() { return NoCopy{}; }    // OK in C++17
auto x = make();                       // OK — no copy/move needed
```

## `inline` variables

Define variables in headers without ODR violations:

```cpp
// foo.h
inline constexpr int kMax = 100;        // OK — one definition across TUs
inline int counter = 0;
```

Pre-17, you had to declare in header and define in one TU. Now both work in the header.

## `[[nodiscard]]`, `[[maybe_unused]]`, `[[fallthrough]]`

Standardized attributes:

```cpp
[[nodiscard]] int compute();       // warn if return value ignored
int x [[maybe_unused]] = 5;        // suppress unused-variable warning

switch (n) {
    case 1: do_a(); [[fallthrough]];
    case 2: do_b(); break;
}
```

C++20 added `[[nodiscard("explanation")]]`.

## `init`-form `if` and `switch`

```cpp
if (auto it = m.find(key); it != m.end()) {
    use(it->second);
}

switch (auto status = compute(); status) {
    case 0: handle_ok(); break;
    case 1: handle_error(); break;
}
```

Scopes the temporary tightly. Cleaner than declaring above.

## `std::optional`, `std::variant`, `std::any`

Already covered in chapter 5.5. The three new utility types of C++17.

## `std::string_view`

Already covered in 5.4. Non-owning string view.

## `std::filesystem`

Already covered in 5.6.

## Parallel algorithms

Algorithms with execution policy:

```cpp
#include <execution>
std::sort(std::execution::par, v.begin(), v.end());
```

Already covered in 5.3.

## `<charconv>`

```cpp
#include <charconv>

int n;
auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), n);

char buf[16];
auto [ptr, ec] = std::to_chars(buf, buf + sizeof(buf), 42);
```

Fast, locale-independent number ⇄ string conversion. Much faster than `std::stoi` / `std::to_string`. Use in hot paths.

## `constexpr` improvements

C++17 expanded what `constexpr` can do — `if constexpr`, lambdas can be `constexpr`, etc.

```cpp
auto sq = [](int x) constexpr { return x * x; };
constexpr int n = sq(5);
```

## `std::byte`

A distinct type for raw bytes:

```cpp
std::byte b{0xFF};
b = std::byte{0x01};
auto v = std::to_integer<int>(b);     // 1
```

Use instead of `unsigned char` for byte buffers — more type-safe.

## Class template arg deduction in member functions

```cpp
template <typename T>
class Box {
public:
    auto inner() { return InnerBox{value_}; }    // CTAD on InnerBox<T>?
};
```

Works in many cases.

## Hexadecimal floating-point literals

```cpp
auto x = 0x1.8p3;     // 1.5 * 2^3 = 12
```

Specifies the exact binary representation. Rarely needed but exact.

## `std::launder`

Niche — for objects placed via `placement new` where their lifetime begins anew. Most code never sees this.

## What didn't make it

Several proposals slipped:
- Modules — finally in C++20.
- Coroutines — finally in C++20.
- Concepts — finally in C++20.

C++17 was thus a "polishing" release ahead of C++20's bigger features.

## Migration tips

If moving an older codebase to C++17:
1. Replace `std::get<0>` / `.first` / `.second` patterns with structured bindings.
2. Use CTAD to remove redundant template args.
3. Add `[[nodiscard]]` to APIs returning errors/handles.
4. Replace `std::stoi` (in perf paths) with `std::from_chars`.
5. Use `if constexpr` to flatten SFINAE-heavy template code.
6. Adopt `std::optional` for nullable returns.
7. Use `std::string_view` for read-only string parameters.

## Pitfalls

### 1. Structured binding with copy vs reference

```cpp
auto [k, v] = pair;            // copies — k and v are independent locals
auto& [k, v] = pair;           // references — modifying k or v modifies pair
```

For containers, `const auto& [k, v]` is the usual.

### 2. `if constexpr` not pure compile-time

```cpp
if constexpr (cond) { /* ... */ }
// `cond` must be a compile-time constant expression — not just a runtime bool
```

If `cond` isn't `constexpr`, it's a normal `if`.

### 3. CTAD limitations

```cpp
std::vector v{1, 2, 3};    // vector<int>
std::vector v({1, 2, 3});  // also vector<int>
std::vector v(3, 5);       // vector<int>(3, 5) — 3 elements of value 5
std::vector v{3, 5};       // vector<int>{3, 5} — 2 elements: 3 and 5  ← !!
```

The `{}` vs `()` distinction still applies. CTAD doesn't fix it.

### 4. Parallel algorithm caveats

- Each operation must be thread-safe.
- For small inputs, parallel is slower (thread overhead).
- Profile before adopting `par` by default.

### 5. `string_view` lifetime

Documented in 5.4. Always be conscious of the underlying lifetime.

## Quick reference

| Feature | Use |
|---|---|
| Structured bindings | Destructuring tuples, pairs, structs, arrays |
| `if constexpr` | Compile-time branch in templates |
| Fold expressions | Variadic templates simplified |
| CTAD | Skip template args |
| Mandatory copy elision | Return non-movable types |
| `inline` variables | One-line constants in headers |
| `[[nodiscard]]` | Warn on ignored returns |
| `init`-form if/switch | Scope temp in condition |
| `<charconv>` | Fast number ⇄ string |
| `std::byte` | Type-safe byte buffer |
| `std::filesystem` | Portable paths/dirs |
| Execution policies | Parallel STL algorithms |

Next: C++20 highlights.
