# 4.5 — Concepts (C++20)

> Concepts are the biggest C++ template improvement in a decade. They let you express what a template requires from its type parameters, **clearly and with readable error messages**. They subsume most uses of SFINAE, `enable_if`, and tag dispatch.

## The problem concepts solve

Pre-concepts, a template like `std::sort` would error like:

```
error: no matching function for call to 'operator<'
note: in instantiation of function template specialization 'std::sort<MyType*>'
note: from 56 lines of __sort_recursive ...
```

Cryptic. The error is at the **point of failure** deep inside the algorithm, not at the **point of misuse** (your call site).

With concepts:

```cpp
template <typename T>
concept LessComparable = requires(T a, T b) { { a < b } -> std::convertible_to<bool>; };

template <LessComparable T>
void my_sort(std::vector<T>& v) { /* ... */ }
```

Error becomes:

```
error: no matching function for call to 'my_sort<MyType>'
note: candidate template ignored: constraints not satisfied
note: because 'MyType' does not satisfy 'LessComparable'
note: 'a < b' would be invalid: no operator< for MyType
```

Clear, at the call site, points to the missing operator.

## Defining a concept

```cpp
template <typename T>
concept Numeric = std::is_arithmetic_v<T>;

template <typename T>
concept Iterable = requires(T t) {
    t.begin();
    t.end();
};

template <typename T>
concept Hashable = requires(T t) {
    { std::hash<T>{}(t) } -> std::convertible_to<size_t>;
};
```

The `requires(T t) { ... }` block is a **requires expression** — a sequence of requirements.

### Kinds of requirements

```cpp
template <typename T>
concept Container = requires(T t, const T ct, size_t i) {
    // 1. Simple — expression must be valid
    t.size();

    // 2. Type — type must exist
    typename T::value_type;

    // 3. Compound — expression must be valid AND return convertible to X
    { t.size() } -> std::convertible_to<size_t>;

    // 4. Nested — another concept must hold
    requires std::default_initializable<T>;
};
```

Each line is a separate constraint. All must pass for the concept to be satisfied.

## Using concepts

Four syntactic forms — same meaning:

```cpp
// 1. As a template parameter constraint
template <std::integral T>
T half(T x) { return x / 2; }

// 2. With requires after template params
template <typename T>
    requires std::integral<T>
T half(T x) { return x / 2; }

// 3. With requires after the parameter list (trailing)
template <typename T>
T half(T x) requires std::integral<T> { return x / 2; }

// 4. Abbreviated function template
auto half(std::integral auto x) { return x / 2; }
```

All four are equivalent. Pick whichever reads best.

### `auto` with concepts (C++20)

```cpp
void f(std::integral auto x);        // shorthand for template <std::integral T> void f(T x);
void g(std::regular auto x, std::regular auto y);
```

For simple constraints, this is delightful.

## Built-in concepts (`<concepts>`)

Most-used:

| Concept | Means |
|---|---|
| `std::same_as<T, U>` | `T` and `U` are the same type |
| `std::convertible_to<F, T>` | `F` implicitly converts to `T` |
| `std::derived_from<D, B>` | `D` inherits publicly from `B` |
| `std::integral<T>` | Built-in integer |
| `std::signed_integral<T>` | Signed integer |
| `std::unsigned_integral<T>` | Unsigned integer |
| `std::floating_point<T>` | Float / double / long double |
| `std::default_initializable<T>` | `T{}` works |
| `std::copy_constructible<T>` | Has copy ctor |
| `std::move_constructible<T>` | Has move ctor |
| `std::copyable<T>`, `std::movable<T>` | Above plus assignment |
| `std::equality_comparable<T>` | Supports `==` and `!=` |
| `std::totally_ordered<T>` | Supports `<`, `<=`, `>`, `>=`, `==`, `!=` |
| `std::regular<T>` | Default-init + copy + comparable — the "well-behaved" concept |
| `std::semiregular<T>` | Default-init + copy (no equality) |
| `std::predicate<F, Args...>` | `F(args...)` returns bool-convertible |
| `std::invocable<F, Args...>` | `F` callable with `args...` |
| `std::range<R>` (in `<ranges>`) | Has begin/end |
| `std::input_range`, `std::output_range`, etc. | Range categories |

These are composable:

```cpp
template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;
```

## Composing concepts

```cpp
template <typename T>
concept Drawable = requires(T t) { t.draw(); };

template <typename T>
concept Movable = requires(T t, double x, double y) { t.move(x, y); };

template <typename T>
concept DrawableMovable = Drawable<T> && Movable<T>;
```

Use `&&` (and), `||` (or). Some restrictions on combining with `!` exist for subsumption — read carefully if hitting compiler limits.

## Concepts for class template constraints

```cpp
template <std::integral T>
class Counter {
    T count_ = 0;
public:
    void incr() { ++count_; }
};

Counter<int> c1;          // OK
Counter<double> c2;       // compile error — double doesn't satisfy std::integral
```

## Constrained methods

A method available only under certain constraints:

```cpp
template <typename T>
class Optional {
public:
    T& operator*();

    // Only when T supports comparison
    bool empty_or_equal(const T& other) const
        requires std::equality_comparable<T>
    {
        return !has_value() || (**this == other);
    }
};
```

`Optional<int>` has `empty_or_equal`; `Optional<NonComparable>` doesn't.

This is **vastly cleaner** than SFINAE for the same effect.

## Overload resolution with concepts

When multiple constrained overloads exist, the compiler picks the **most specific**:

```cpp
template <typename T>
void process(T x) { /* generic */ }

template <std::integral T>
void process(T x) { /* integer-specific */ }

template <typename T>
    requires std::integral<T> && (sizeof(T) > 4)
void process(T x) { /* big integer */ }

process(5);          // big-int? no — int is sizeof 4. integral wins.
process(5L);         // sizeof(long) > 4 (on 64-bit) → big-int wins
process(3.14);       // generic
```

The constraint subsumption rules ensure the most-specific overload wins.

## Concepts for iterator categories (`<iterator>`)

```cpp
template <std::input_iterator It>
void process(It first, It last);          // input — read once

template <std::forward_iterator It>
void process(It first, It last);          // forward — multi-pass

template <std::bidirectional_iterator It>
void process(It first, It last);

template <std::random_access_iterator It>
void process(It first, It last);
```

The STL uses these to constrain its algorithms. Pre-concepts, this was tag dispatch.

## Concepts with requires expressions — advanced

You can combine concepts with arbitrary requires expressions:

```cpp
template <typename T>
concept BasicArith = requires(T a, T b) {
    { a + b } -> std::convertible_to<T>;
    { a - b } -> std::convertible_to<T>;
    { a * b } -> std::convertible_to<T>;
};
```

The compound requirement `{ expr } -> Concept` says: "the expression must be valid and its result must satisfy the concept."

## Concepts in `if constexpr`

You can use a concept as a condition:

```cpp
template <typename T>
auto stringify(T x) {
    if constexpr (std::integral<T>) {
        return std::to_string(x);
    } else if constexpr (std::convertible_to<T, std::string>) {
        return std::string(x);
    } else {
        return T{};       // fallback
    }
}
```

Each branch can be valid only for the matching types.

## Trade-offs

**Pros**:
- Clear error messages.
- Self-documenting templates.
- Better overload resolution.
- Compose with `&&` / `||`.
- Subsume most SFINAE patterns.

**Cons**:
- C++20 only.
- Older compilers may not support fully.
- Some advanced metaprogramming still needs templates+SFINAE.

For new code, **use concepts**. For legacy code, leave the SFINAE alone unless you're refactoring.

## Pitfalls

### 1. Defining concepts in headers correctly

Concepts are templates and must be defined in headers (or `inline`). The compiler instantiates them at use sites.

### 2. Concept ambiguity in overload resolution

If two overloads have unrelated constraints, neither is "more specific":

```cpp
template <typename T> requires std::integral<T> void f(T);
template <typename T> requires (sizeof(T) > 4) void f(T);

f(5L);       // ambiguous on platforms where long is integral AND >4 bytes
```

Compose constraints to disambiguate.

### 3. `auto` parameters and constraint propagation

```cpp
auto f(std::integral auto x, std::integral auto y) {
    // x and y can be different integral types — independent template params
}
```

If you want them to be the **same** type, use `template <std::integral T>` explicitly.

### 4. Forgetting concepts apply to types, not values

```cpp
template <typename T>
concept Positive = requires(T t) { t > 0; };   // doesn't check that t IS positive at runtime
```

Concepts are compile-time. They check what operations exist, not what values are.

### 5. `requires` clause vs requires expression

Confusingly, the word `requires` has two roles:

```cpp
template <typename T> requires std::integral<T>      // requires clause (constraint)
T half(T x) { return x / 2; }

template <typename T>
concept Foo = requires(T t) { t.bar(); };            // requires expression (defines concept)
```

The first applies a constraint; the second defines a concept. Reads similarly; they're different.

## Quick reference

| Need | Tool |
|---|---|
| Constrain a template parameter | `template <Concept T>` |
| Constrain a function parameter | `void f(Concept auto x)` |
| Conditional method | `void m() requires Concept` |
| Constraint with extra logic | `requires(T a, T b) { /* expressions */ }` |
| Concept composition | `&&`, `\|\|` |
| Built-in concepts | `<concepts>`, `<iterator>`, `<ranges>` |
| Replace SFINAE | Almost always cleaner |

End of Chapter 4. Next: the Standard Library.
