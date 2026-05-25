# 2.3 — Lambdas and `std::function`

> Lambdas (C++11) compress "function object" into a one-liner. They're the standard way to pass callbacks, predicates, and comparators in modern C++. Pair with `std::function` for type erasure when you need to store callbacks of different shapes.

## Lambda syntax

```cpp
auto f = [](int x) { return x + 1; };
int y = f(5);   // 6
```

Anatomy:

```
[capture](parameters) specifier -> return-type { body }
   │         │           │            │            │
   │         │           │            │            └── what it does
   │         │           │            └── optional; usually deduced
   │         │           └── e.g., mutable, noexcept, constexpr
   │         └── parameter list (can be empty)
   └── what's captured from enclosing scope
```

### Trivial cases

```cpp
auto greet = []() { return "hello"; };
auto noop = []{};            // no params can drop ()
greet();
```

## Captures

The list in `[...]` tells the lambda what to grab from its enclosing scope.

```cpp
int n = 10;

auto by_val = [n](int x) { return x * n; };       // copies n
auto by_ref = [&n](int x) { return x * n; };      // refers to n; reflects later changes
auto all_val = [=](int x) { return x * n; };      // copy everything used
auto all_ref = [&](int x) { return x * n; };      // ref everything used
```

### Hybrid captures

```cpp
auto f = [=, &n](int x) { return x * n + base; };  // copy everything but n by ref
auto g = [&, n](int x) { return x * n + base; };   // ref everything but n by copy
```

### Init-capture (C++14) — capture by move or with renaming

```cpp
auto ptr = std::make_unique<Widget>();
auto f = [p = std::move(ptr)]() { p->use(); };    // move into the lambda

auto g = [count = 0]() mutable { return ++count; };   // create a fresh counter
```

`mutable` is needed because lambda's `operator()` is `const` by default — captures are otherwise read-only.

### `this` capture

To use member variables of the enclosing class:

```cpp
class Server {
    std::string name_;
public:
    auto greeter() {
        return [this]() { return "Hello from " + name_; };
    }
};
```

- `[this]` captures the pointer (shallow — beware dangling if the object is destroyed).
- `[*this]` (C++17) captures a **copy** of `*this`. Safer if the lambda outlives the object.

```cpp
auto safe_greeter() {
    return [*this]() { return "Hello from " + name_; };   // owns a copy
}
```

## Lambda → function object

A lambda is sugar for a class with `operator()`:

```cpp
auto f = [n](int x) { return x * n; };
// is roughly:
class __Lambda {
    int n_;                              // capture
public:
    __Lambda(int n) : n_(n) {}
    int operator()(int x) const { return x * n_; }
};
```

Implications:
- Each lambda has a **unique anonymous type**. You can't write the type out (use `auto`).
- Lambdas can be stored in containers via `std::function` (type-erased) or templated containers.

## Return type deduction

By default, the compiler infers the return type. If multiple `return` statements have different types, you'll need to specify:

```cpp
auto f = [](int x) -> double {
    if (x > 0) return 1.0;
    else return 0;          // would be int without explicit return type
};
```

For lambdas, just write `-> ReturnType` after the parameter list.

## `mutable`

The lambda's call operator is `const` by default — captures are immutable inside:

```cpp
auto f = [count = 0]() { ++count; return count; };       // compile error
auto g = [count = 0]() mutable { ++count; return count; }; // OK
```

`mutable` is unrelated to the `mutable` keyword for class members. Same word, different role.

## `constexpr` lambdas (C++17)

```cpp
auto sq = [](int x) constexpr { return x * x; };
constexpr int n = sq(5);    // computed at compile time
```

C++17 lambdas are `constexpr` by default when possible. You rarely need to add the keyword.

## Generic lambdas (C++14)

`auto` parameters:

```cpp
auto add = [](auto a, auto b) { return a + b; };
add(1, 2);          // int + int
add(1.0, 2.0);      // double + double
add(std::string{"a"}, "b");  // string + const char*
```

Each call instantiates a separate version, like a template.

## Template parameters in lambdas (C++20)

C++20 added explicit template parameter syntax for lambdas:

```cpp
auto f = []<typename T>(std::vector<T>& v) {
    return v.size();
};
```

Useful when you need to refer to the parameter pack type explicitly.

## `std::function` — type erasure

Lambdas have unique types. To store callbacks of different lambdas (and function pointers and `bind` results) in one container, use `std::function`:

```cpp
#include <functional>

std::function<int(int)> f;

f = [](int x) { return x + 1; };
f = some_function_pointer;
f = MyFunctor{};

f(5);
```

Trade-off: `std::function` is **type-erased**, which means:
- Pro: uniform handling of different callable shapes.
- Con: ~virtual call overhead. Not as fast as a direct lambda call.

For hot loops where you know the type, **prefer a templated callable parameter** over `std::function`:

```cpp
// Fast — inlinable
template <typename F>
void for_each(std::vector<int>& v, F f) {
    for (int& x : v) f(x);
}

// Slower — type-erased
void for_each(std::vector<int>& v, std::function<void(int&)> f) {
    for (int& x : v) f(x);
}
```

## Common uses of lambdas

### As STL predicates / comparators

```cpp
std::vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};

// Sort descending
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });

// Count even
auto evens = std::count_if(v.begin(), v.end(),
                           [](int x) { return x % 2 == 0; });

// Transform
std::transform(v.begin(), v.end(), v.begin(),
               [](int x) { return x * 2; });
```

### As callbacks

```cpp
class EventLoop {
    std::vector<std::function<void()>> handlers_;
public:
    void register_handler(std::function<void()> f) {
        handlers_.push_back(std::move(f));
    }
};

loop.register_handler([this]() { handle_timeout(); });
```

### As scope guards / RAII

```cpp
auto cleanup = [&] {
    file.close();
    log_completion();
};
// at scope exit, manually invoke cleanup(), or use std::experimental::scope_exit
```

C++23 has `std::scope_exit` and friends; pre-23 you can write your own:

```cpp
template <typename F>
struct ScopeExit {
    F f;
    ~ScopeExit() { f(); }
};
// Usage:
ScopeExit guard{[&] { cleanup(); }};
```

## `std::bind` — mostly historical

Pre-C++14, `std::bind` was used to fix some arguments and return a callable:

```cpp
auto add = [](int a, int b) { return a + b; };
auto add5 = std::bind(add, 5, std::placeholders::_1);
add5(3);   // 8
```

Lambdas with `auto` are clearer:

```cpp
auto add5 = [add](int b) { return add(5, b); };
```

Use lambdas. `std::bind` is mostly obsolete.

## Pitfalls

### 1. Capture by reference outliving the captured object

```cpp
std::function<int()> make_counter() {
    int n = 0;
    return [&n]() { return ++n; };       // ← dangling — n dies at return
}
```

`n` is on the stack of `make_counter`; the returned lambda holds a reference to it. UB to call the returned lambda.

Fix: capture by value (or by `init-capture` move).

### 2. `[=]` is implicit copy of `this` in member functions

```cpp
class Widget {
    int x_;
public:
    auto make_lambda() {
        return [=]() { return x_; };    // pre-C++20: implicitly captures `this` (the pointer)
    }
};
```

Subtle: `[=]` in C++17 captures `this` as a pointer (not a copy). If the Widget dies, dangling. C++20 deprecated `[=, this]` and requires explicit `[=, this]` or `[*this]`.

### 3. Mutating captured-by-value without `mutable`

```cpp
auto f = [count = 0]() { ++count; };   // error — operator() is const
auto g = [count = 0]() mutable { ++count; };
```

### 4. `std::function` overhead in hot paths

Don't write `std::function` parameters in performance-critical code. Use templated callable parameters.

### 5. Generic lambda overload ambiguity

```cpp
auto f = [](auto x) { return 1; };
auto g = [](int x) { return 2; };

// Both are viable for f(5); template typically loses in tie-breaking
```

Be aware of overload resolution rules for generic lambdas.

## Quick reference

| Construct | Use |
|---|---|
| `[](args) { body }` | Lambda — first-class anonymous function |
| `[x]`, `[&x]` | Capture by value / by ref |
| `[=]`, `[&]` | Capture-all-by-value / by-ref (be cautious) |
| `[x = expr]` | Init-capture: arbitrary expression, move support |
| `mutable` | Allow modifying captures |
| `auto` params | Generic lambda (C++14) |
| `template<>` params | Generic lambda with explicit template (C++20) |
| `std::function` | Type-erase callables |
| Templated callable | Faster than `std::function`; preferred in hot paths |

Next: function objects in depth.
