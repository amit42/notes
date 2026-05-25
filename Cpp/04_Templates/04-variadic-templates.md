# 4.4 — Variadic Templates and Fold Expressions

> Variadic templates (C++11) accept any number of template arguments. The mechanics are unusual at first — **parameter packs** and **pack expansion** — but the pattern recurs throughout the modern STL (`std::tuple`, `std::variant`, `make_unique`). C++17's **fold expressions** simplified the syntax dramatically.

## Parameter packs

```cpp
template <typename... Ts>            // template parameter pack
void f(Ts... args) {                  // function parameter pack
    // args is a pack of values
}

f(1, 2.0, "three");                   // Ts = {int, double, const char*}
```

`Ts` is a **type pack**; `args` is a **value pack**. The compiler instantiates `f` for each call's argument count.

```cpp
f();              // Ts = {}, args = {}
f(1);             // Ts = {int}, args = {1}
f(1, 2);          // Ts = {int, int}, args = {1, 2}
f(1, 2.0, "x");   // Ts = {int, double, const char*}, args = {1, 2.0, "x"}
```

## `sizeof...` — count of the pack

```cpp
template <typename... Ts>
void f(Ts... args) {
    constexpr size_t n = sizeof...(Ts);    // count of types
    constexpr size_t m = sizeof...(args);   // same — count of args
}
```

## Pack expansion

To use the pack, you **expand** it. Syntax: `pattern...`.

```cpp
template <typename... Ts>
void f(Ts... args) {
    g(args...);                  // expands to g(arg0, arg1, ...)
}

template <typename... Ts>
void h(Ts... args) {
    f(args + 1 ...);             // expands to f(arg0+1, arg1+1, ...)
}
```

The pattern can be arbitrary. Common patterns:

```cpp
make_tuple(args...)              // forward as-is
forward<Ts>(args)...             // perfect forwarding (chapter 6.2)
some_func(args...)               // pass through
std::vector{args...}             // initializer list
```

## Recursive variadic templates (the old way)

Pre-C++17, the pattern was recursive — peel off one arg at a time:

```cpp
void print() {}                       // base case

template <typename T, typename... Rest>
void print(T first, Rest... rest) {
    std::cout << first << " ";
    print(rest...);                   // recurse with one fewer
}

print(1, "hello", 3.14);   // prints: 1 hello 3.14
```

Each call resolves to one fewer arg. The base case stops the recursion.

## Fold expressions (C++17) — the modern way

Fold over a pack with an operator:

```cpp
template <typename... Ts>
auto sum(Ts... args) {
    return (args + ...);          // unary right fold
}

sum(1, 2, 3);                     // 1 + (2 + 3) = 6
```

Four fold forms:

| Form | Expansion |
|---|---|
| `(pack op ...)` | unary right fold: `e1 op (e2 op (e3 op e4))` |
| `(... op pack)` | unary left fold: `((e1 op e2) op e3) op e4` |
| `(pack op ... op init)` | binary right fold |
| `(init op ... op pack)` | binary left fold |

```cpp
template <typename... Ts>
auto sum(Ts... args) {
    return (0 + ... + args);      // binary left fold — works for 0 args too
}

sum();                            // 0 (uses init)
sum(1, 2, 3);                     // 0 + 1 + 2 + 3 = 6
```

### Fold with arbitrary operators

```cpp
template <typename... Ts>
void print(Ts... args) {
    ((std::cout << args << " "), ...);   // comma fold — calls << for each
    std::cout << "\n";
}

print(1, "hello", 3.14);
```

The `(... , expr)` pattern is the **comma fold** — applies `expr` to each element, ignoring results.

```cpp
template <typename... Ts>
bool all_true(Ts... args) {
    return (args && ...);            // logical-and fold
}

all_true(true, true, false);         // false
```

## Variadic class templates

```cpp
template <typename... Ts>
class Tuple {
    // Implementation: heterogeneous storage
};

Tuple<int, std::string, double> t;
```

The STL `std::tuple` is implemented this way (with private template recursion plus indexing).

```cpp
std::tuple<int, std::string> t{5, "hello"};
auto& s = std::get<1>(t);     // "hello"
auto& n = std::get<0>(t);     // 5
```

### Structured bindings on tuples

```cpp
std::tuple<int, std::string, double> t{5, "x", 3.14};
auto [a, b, c] = t;
// a = 5, b = "x", c = 3.14
```

Same syntax works on pair, tuple, struct, array.

## Perfect forwarding with variadic

`make_unique`, `make_shared`, `emplace_back` all use:

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

auto p = std::make_unique<Widget>(arg1, arg2, arg3);
```

`Args&&` is a forwarding reference (chapter 6.2); `std::forward` preserves lvalue/rvalue-ness through the call.

The pattern is rampant in modern C++. Anything that wants to "construct a T from any args" uses it.

## Indexing into a pack

Surprising omission from the language: you can't directly write `pack[i]`. Workarounds:

### `std::get` for tuples

```cpp
std::tuple<int, std::string, double> t{1, "x", 3.14};
auto& second = std::get<1>(t);
```

### Index sequences (C++14)

`std::index_sequence` generates a compile-time integer pack:

```cpp
template <typename Tuple, size_t... Is>
void print_tuple_impl(const Tuple& t, std::index_sequence<Is...>) {
    ((std::cout << std::get<Is>(t) << " "), ...);
}

template <typename... Ts>
void print_tuple(const std::tuple<Ts...>& t) {
    print_tuple_impl(t, std::index_sequence_for<Ts...>{});
}
```

`std::index_sequence_for<Ts...>` produces `std::index_sequence<0, 1, ..., N-1>`. Then you fold over the indices.

## Common patterns

### Forwarding everything

```cpp
template <typename F, typename... Args>
auto invoke(F&& f, Args&&... args) {
    return std::forward<F>(f)(std::forward<Args>(args)...);
}
```

Or just use `std::invoke` (C++17).

### Apply tuple to function

```cpp
auto sum_three(int a, int b, int c) { return a + b + c; }
std::tuple<int, int, int> t{1, 2, 3};
auto result = std::apply(sum_three, t);    // 6
```

`std::apply` unpacks a tuple into function arguments. Uses index_sequence trickery internally.

### Visit a variant

```cpp
std::variant<int, double, std::string> v = "hello";
std::visit([](const auto& x) { std::cout << x; }, v);
```

`std::visit` is variadic over the variant alternatives. Pair with an overloaded lambda for type-specific behavior (chapter 3.5).

## Pitfalls

### 1. Forgetting `...` in expansion

```cpp
template <typename... Ts>
void f(Ts... args) {
    g(args);     // ← compile error — missing ... — passes as a pack to g?
    g(args...);  // correct
}
```

The `...` is *always* required at the expansion point.

### 2. Confusing the order of fold

```cpp
template <typename... Ts>
auto subtract(Ts... args) {
    return (args - ...);    // right fold: a - (b - (c - d))
                            // NOT (((a - b) - c) - d)
}
```

For non-associative operators, the fold direction matters.

### 3. Empty pack edge case

```cpp
template <typename... Ts>
auto sum(Ts... args) {
    return (args + ...);     // ← compile error if sum() called (no args)
}
```

Unary folds fail on empty packs (except for `&&`, `||`, `,` which have identities). Use binary fold with an init value:

```cpp
return (0 + ... + args);    // OK for 0 args (returns 0)
```

### 4. Pack expansion inside lambdas

C++20 simplified this with `[...args = std::forward<Args>(args)]`:

```cpp
template <typename... Args>
auto make_callable(Args... args) {
    return [...args = std::move(args)]() {     // C++20 pack init-capture
        return process(args...);
    };
}
```

Pre-C++20, you'd capture by `[args...]` with rules a bit different from values.

### 5. Variadic doesn't mean any-type

```cpp
template <typename... Ts>
void f(Ts... args) {
    g(args)...;     // ← if Ts has 2 types, expands to g(arg0), g(arg1) — comma-fold needed
}
```

Beware: you need explicit fold or comma for "do something for each."

## Quick reference

| Syntax | Meaning |
|---|---|
| `typename... Ts` | Template parameter pack |
| `Ts... args` | Function parameter pack |
| `sizeof...(Ts)` | Number of types |
| `sizeof...(args)` | Number of args |
| `pattern...` | Expand the pack |
| `(args + ...)` | Right fold |
| `(... + args)` | Left fold |
| `(0 + ... + args)` | Binary left fold (handles empty) |
| `((cout << args), ...)` | Comma fold |
| `std::forward<Ts>(args)...` | Perfect-forward each |
| `std::index_sequence_for<Ts...>` | Compile-time integer pack |
| `std::apply` | Unpack tuple into function args |

Next: concepts.
