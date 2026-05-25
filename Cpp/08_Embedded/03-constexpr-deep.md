# 8.3 — `constexpr` Deep Dive

> `constexpr` shifts computation to compile time. Each C++ standard has widened what's allowed. C++20 made `constexpr` essentially "any code that doesn't do I/O or non-constexpr allocation." Used well, `constexpr` eliminates runtime work and enables compile-time correctness checks.

## What `constexpr` does

```cpp
constexpr int square(int x) { return x * x; }

constexpr int n = square(5);     // computed at compile time → 25
int y = square(runtime_value);   // runs at runtime — same function, runtime call
```

A `constexpr` function:
- **Can** run at compile time (if all args are compile-time).
- **Falls back** to runtime when args aren't.

It's not "must run at compile time" — for that, use `consteval`.

## Evolution

| Standard | What's allowed in constexpr |
|---|---|
| C++11 | One-line return; no locals, loops, branches |
| C++14 | Multi-statement, local vars, loops, branches |
| C++17 | Lambdas, `if constexpr`, more |
| C++20 | virtual, try/catch, dynamic alloc (limited), std::vector/string |
| C++23 | More — almost everything works |

By C++20, you can:

```cpp
constexpr int sum_of_squares(int n) {
    std::vector<int> squares;
    for (int i = 1; i <= n; ++i) {
        squares.push_back(i * i);
    }
    int total = 0;
    for (int x : squares) total += x;
    return total;
}

constexpr int r = sum_of_squares(10);   // computed at compile time
```

The `std::vector` is allocated and destroyed within the constexpr context. The compiler can do this because no allocation outlives the function.

## `consteval` — must be compile-time

```cpp
consteval int square(int x) { return x * x; }

constexpr int n = square(5);     // OK
int x = square(runtime);          // compile error — not constant expression
```

Use when you want to **enforce** compile-time evaluation.

## `constinit` — compile-time init for mutable

```cpp
constinit int counter = 0;        // initialized at compile time
counter = 5;                       // can still be modified at runtime
```

Like `constexpr` for initialization, but doesn't make the variable `const`. Use for:
- Avoiding static-initialization-order-fiasco.
- Globals that should be ready before any constructor runs.

## `constexpr` variables vs functions vs methods

```cpp
// constexpr variable: compile-time constant
constexpr int kMax = 100;

// constexpr function: may run at compile time
constexpr int compute(int x) { return x * 2; }

// constexpr method: may run at compile time on a constexpr object
class Point {
    int x_, y_;
public:
    constexpr Point(int x, int y) : x_(x), y_(y) {}
    constexpr int x() const { return x_; }
};

constexpr Point p{3, 4};      // p is a compile-time object
constexpr int px = p.x();     // computed at compile time
```

`constexpr` methods naturally compose with `constexpr` objects.

## What can't be `constexpr`?

The boundary at C++20:
- **I/O** — no `std::cout`, no file ops.
- **Most asm / intrinsics**.
- **Non-`constexpr` library calls** (some).
- **Allocations outside the function** — must be created and destroyed within.

In general: pure functions can be `constexpr`; impure ones can't.

## `if constexpr`

Compile-time branch:

```cpp
template <typename T>
constexpr int size_of() {
    if constexpr (std::is_pointer_v<T>) {
        return sizeof(void*);
    } else {
        return sizeof(T);
    }
}
```

The branch not taken isn't even compiled. Used to write generic code that compiles for different types.

## `constexpr` constructors and destructors

A class with `constexpr` constructor can be used in `constexpr` contexts:

```cpp
class String {
    char data_[256];
    size_t size_;
public:
    constexpr String(const char* s) : size_(strlen_constexpr(s)) {
        for (size_t i = 0; i < size_; ++i) data_[i] = s[i];
    }
    constexpr size_t size() const { return size_; }
};

constexpr String hello{"hello"};
static_assert(hello.size() == 5);
```

C++20 added `constexpr` destructors (allowing destructors in constexpr contexts).

## Practical uses

### Compile-time tables

```cpp
constexpr auto make_squares() {
    std::array<int, 100> result{};
    for (int i = 0; i < 100; ++i) result[i] = i * i;
    return result;
}

constexpr auto kSquares = make_squares();

int x = kSquares[5];    // looked up at runtime, but table built at compile-time
```

### Validation at compile time

```cpp
constexpr bool is_valid_port(int p) {
    return p >= 0 && p <= 65535;
}

constexpr int kPort = 80;
static_assert(is_valid_port(kPort));
```

### `static_assert` with `constexpr` predicate

```cpp
constexpr bool fits_in_byte(int x) { return x >= 0 && x <= 255; }

template <int N>
class FixedField {
    static_assert(fits_in_byte(N), "N must fit in a byte");
    char value = N;
};
```

### Compile-time string ops

```cpp
constexpr bool starts_with(std::string_view s, std::string_view prefix) {
    return s.substr(0, prefix.size()) == prefix;
}

static_assert(starts_with("hello world", "hello"));
```

### Template metaprogramming replacement

Old:

```cpp
template <int N>
struct Factorial { static constexpr int value = N * Factorial<N-1>::value; };
template <>
struct Factorial<0> { static constexpr int value = 1; };

int x = Factorial<5>::value;
```

New:

```cpp
constexpr int factorial(int n) {
    return (n <= 1) ? 1 : n * factorial(n - 1);
}

constexpr int x = factorial(5);
```

Same compile-time computation; much clearer.

## Compile-time computation cost

`constexpr` evaluation happens during compilation. **It can slow down compilation**:

- Trivial constexpr functions: free.
- Heavy compile-time computation (e.g., 100k iterations): can add seconds.

Profile your compile times if you go nuts with constexpr.

## Pitfalls

### 1. `const` ≠ `constexpr`

```cpp
const int a = some_function();     // runtime const
constexpr int b = 5;                // compile-time const
```

`const` just means "can't modify"; `constexpr` means "computable at compile time."

### 2. Hidden runtime dependencies

```cpp
constexpr int compute() {
    return rand();   // ← not constexpr; compile error if used in constexpr context
}
```

Anything calling a non-constexpr function isn't constexpr.

### 3. `constexpr` virtual (C++20)

C++20 added constexpr virtual functions, but in practice they're tricky to use. Most production code avoids them.

### 4. `consteval` and SFINAE

`consteval` functions can't be used in some metaprogramming patterns where `constexpr` would work. Restricted to "must-compile-time" uses.

### 5. Forgetting `constexpr` on a method

```cpp
class S {
    int x_;
public:
    constexpr S(int x) : x_(x) {}
    int get() const { return x_; }    // ← not constexpr — can't use in constexpr context
};

constexpr S s{5};
constexpr int n = s.get();    // compile error — get() not constexpr
```

If a method might be useful at compile time, mark it `constexpr`.

## Quick reference

| Tool | Use |
|---|---|
| `constexpr` variable | Compile-time constant |
| `constexpr` function | May run at compile time |
| `constexpr` method | Method on constexpr objects |
| `consteval` (C++20) | Must run at compile time |
| `constinit` (C++20) | Compile-time init, runtime mutable |
| `if constexpr` (C++17) | Compile-time branch |
| `static_assert` + constexpr predicate | Compile-time invariants |
| Lookup tables built constexpr | Free runtime lookup |
| Compile-time string ops | Validate at compile time |

Next: C++ for embedded systems.
