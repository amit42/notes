# 4.3 — Specialization, SFINAE, and Constraints

> Templates aren't just "generic code." You can **specialize** them for specific types, **filter** which types are valid via SFINAE, or — in C++20 — express constraints directly with **concepts** and **requires**. The newer mechanisms are vastly clearer; most legacy code uses SFINAE.

## Full specialization

```cpp
template <typename T>
struct Storage {
    void store(T x) { /* generic */ }
};

template <>
struct Storage<bool> {              // full specialization for bool
    void store(bool x) { /* bit-packed */ }
};
```

The specialization can have completely different members, operations, or behavior.

```cpp
template <typename T>
const char* type_name() { return "unknown"; }

template <> const char* type_name<int>()    { return "int"; }
template <> const char* type_name<double>() { return "double"; }
template <> const char* type_name<std::string>() { return "string"; }
```

A type-introspection idiom.

## Partial specialization (class templates only)

```cpp
template <typename T>
struct is_pointer { static constexpr bool value = false; };

template <typename T>
struct is_pointer<T*> { static constexpr bool value = true; };

is_pointer<int>::value;    // false
is_pointer<int*>::value;   // true
```

Function templates **cannot** be partially specialized. The workaround: overload.

```cpp
template <typename T>
void f(T) { /* generic */ }

template <typename T>
void f(T*) { /* pointer overload — NOT a partial specialization */ }
```

This is technically overloading, not specialization, but achieves the same end.

## SFINAE — Substitution Failure Is Not An Error

A core template mechanism: if substituting a type into a template fails, the compiler **silently removes that template from the overload set** rather than erroring.

```cpp
template <typename T>
auto f(T x) -> decltype(x.size()) { return x.size(); }     // version A

template <typename T>
int f(T x) { return 0; }                                    // version B

f(std::vector<int>{1, 2, 3});    // A — has .size()
f(5);                            // B — 5 has no .size(); A is removed
```

The trick: `decltype(x.size())` is a substitution. If `x` doesn't have `.size()`, that substitution fails — but it's not an error, just removes version A from consideration. Version B is then the only viable candidate.

### `std::enable_if`

The classic SFINAE tool:

```cpp
#include <type_traits>

template <typename T,
          typename = std::enable_if_t<std::is_integral_v<T>>>
T half(T x) { return x / 2; }

half(10);       // OK
half(3.14);     // template substitution fails; no overload found
```

`enable_if_t<cond>` is `void` if `cond`, else substitution failure.

It can go in:
- Return type: `std::enable_if_t<cond, R>`.
- Default template arg (above).
- A parameter type (least common).

**SFINAE is verbose and produces terrible error messages.** Use concepts (C++20) when available.

### `if constexpr` (C++17) as an alternative

For runtime-style conditions on types:

```cpp
template <typename T>
auto half(T x) {
    if constexpr (std::is_integral_v<T>) {
        return x / 2;
    } else {
        return x * 0.5;
    }
}
```

Cleaner than SFINAE for many cases. But: doesn't constrain which types can call the function — you'd compile errors at the call to `half` only if the body doesn't compile for the type.

## Type traits

`<type_traits>` provides compile-time predicates and transformations:

| Trait | What it does |
|---|---|
| `is_integral_v<T>` | True if `T` is a built-in integer |
| `is_floating_point_v<T>` | True for `float`, `double`, etc. |
| `is_pointer_v<T>` | True for pointers |
| `is_reference_v<T>` | True for references |
| `is_const_v<T>` | True for `const`-qualified types |
| `is_same_v<T, U>` | True if `T` and `U` are the same type |
| `is_base_of_v<B, D>` | True if `B` is a base of `D` |
| `is_convertible_v<F, T>` | True if `F` implicitly converts to `T` |
| `remove_cv_t<T>` | Strips `const` and `volatile` |
| `remove_reference_t<T>` | Strips refs |
| `decay_t<T>` | Strips cv-refs, decays arrays/functions |
| `enable_if_t<C, T>` | Conditional template (above) |
| `conditional_t<C, A, B>` | Compile-time if-else for types |

```cpp
template <typename T>
void process(T x) {
    using BaseT = std::remove_cv_t<std::remove_reference_t<T>>;
    // ...
}

// Or just:
template <typename T>
void process(T x) {
    using BaseT = std::decay_t<T>;
    // ...
}
```

`decay_t` is the convenient hammer when you want "the bare type."

### `static_assert` with type traits

```cpp
template <typename T>
class Buffer {
    static_assert(std::is_trivially_copyable_v<T>,
                  "Buffer<T> requires T to be trivially copyable");
    // ...
};
```

Gives clear errors at compile time instead of cryptic template ones later.

## Concepts (C++20)

The modern replacement for SFINAE:

```cpp
template <typename T>
concept Integral = std::is_integral_v<T>;

template <Integral T>           // T must satisfy Integral
T half(T x) { return x / 2; }

half(10);       // OK
half(3.14);     // clear compile error: "double does not satisfy Integral"
```

Concepts:
- Look like normal template constraints.
- Have **clear error messages**.
- Can be combined with `&&` and `||`.

```cpp
template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;
```

### Built-in concepts (`<concepts>`)

| Concept | Means |
|---|---|
| `std::integral<T>` | `is_integral_v<T>` |
| `std::floating_point<T>` | `is_floating_point_v<T>` |
| `std::same_as<T, U>` | Same type |
| `std::convertible_to<F, T>` | `F` convertible to `T` |
| `std::derived_from<D, B>` | `D` inherits from `B` |
| `std::regular<T>` | Default-constructible, copyable, comparable |
| `std::default_initializable<T>` | Can be default-constructed |
| `std::movable<T>` | Move-constructible and -assignable |
| `std::copyable<T>` | Above + copy |
| `std::invocable<F, Args...>` | `F` callable with `Args...` |

### `requires` clauses and expressions

```cpp
template <typename T>
concept Container = requires(T t) {
    typename T::value_type;          // must have a value_type
    { t.size() } -> std::convertible_to<size_t>;   // .size() returns size_t-convertible
    { t.begin() };
    { t.end() };
};

template <Container C>
void process(C& c) { /* ... */ }
```

`requires(T t) { ... }` defines what operations must be valid for the type to satisfy the concept.

### Constraining methods

Constraints on member functions:

```cpp
template <typename T>
class Box {
public:
    T value;

    // Only available when T is integral
    void halve() requires std::integral<T> {
        value /= 2;
    }
};
```

Concepts dramatically improve error messages. **Use them in new code.**

## Class template specialization with traits

```cpp
template <typename T, bool IsIntegral = std::is_integral_v<T>>
struct Container;

template <typename T>
struct Container<T, true> {       // integral version
    // bit-packed storage
};

template <typename T>
struct Container<T, false> {      // non-integral version
    std::vector<T> data_;
};

Container<int> a;                  // uses integral version
Container<std::string> b;          // uses generic version
```

The user doesn't supply the second arg; it's deduced from the trait.

## Variable templates (C++14)

```cpp
template <typename T>
constexpr bool is_integral_v = std::is_integral<T>::value;
```

This is how `<type_traits>` provides the `_v` aliases. You can write your own:

```cpp
template <typename T>
constexpr size_t type_size_v = sizeof(T);

size_t s = type_size_v<int>;        // 4 (usually)
```

## Common pitfalls

### 1. SFINAE error messages

Pre-concepts, an enable_if failure looks like:

```
error: no matching function for call to 'half(double)'
note: candidate template ignored: substitution failure [with T = double]:
      no type named 'type' in 'struct std::enable_if<false, double>'
```

Cryptic. Concepts give:

```
error: no matching function for call to 'half(double)'
note: candidate template ignored: constraints not satisfied
note: because 'std::integral<double>' evaluated to false
```

Much better.

### 2. Specialization in wrong namespace

```cpp
// in your header, outside std:
template <> struct std::hash<MyType> { /* ... */ };    // OK at namespace scope only
```

Specializations of `std::hash` must be at namespace scope (since C++20, you can also write `template<> struct hash<MyType>` inside `namespace std`).

### 3. Function-template specialization vs overload

```cpp
template <typename T> void f(T) { /* generic */ }
template <> void f<int>(int) { /* specialized */ }

void f(int) { /* overload */ }

f(5);        // overload wins (non-template preferred)
```

Subtle. Overloads almost always preferred over specializations.

### 4. `decltype` in `enable_if` returning the wrong type

```cpp
template <typename T>
auto f(T x) -> decltype(x.size()) { return x.size(); }
```

If `x.size()` returns `int`, then `f` returns `int`. If you want to return `bool` instead, use `decltype(x.size(), bool{})`:

```cpp
template <typename T>
auto f(T x) -> decltype(x.size(), bool{}) { return true; }
```

The comma operator: evaluates the left for SFINAE; returns the right.

### 5. Concept "and" vs "or" subtleties

```cpp
template <typename T>
concept C = std::integral<T> && (sizeof(T) > 2);
```

Compound concepts can be inscrutable. Decompose:

```cpp
template <typename T>
concept LargeInteger = std::integral<T> && sizeof(T) > 2;
```

## Quick reference

| Tool | Use |
|---|---|
| Full specialization | Override behavior for one specific type |
| Partial specialization (class) | Override for a category of types (pointers, refs) |
| Function overload | Specialization-like for functions |
| SFINAE (`enable_if`) | Restrict templates pre-C++20 |
| `if constexpr` | Conditional code paths inside the body |
| Type traits | Inspect types at compile time |
| Concepts (C++20) | Modern, clear constraints |
| `requires` expression | Define new concept |
| `static_assert` + traits | Clear compile-time error messages |

Next: variadic templates.
