# 4.1 — Function and Class Templates

> Templates are C++'s mechanism for **compile-time generic programming**. You write code once, the compiler instantiates a version for each type used. Zero runtime cost; full type safety. They're also the most complex feature in the language — error messages are notorious. Modern C++ (especially C++20 concepts) makes them more pleasant.

## Function templates

```cpp
template <typename T>
T max(T a, T b) {
    return (a > b) ? a : b;
}

int x = max(3, 5);           // max<int>(3, 5)
double d = max(2.5, 4.5);    // max<double>(2.5, 4.5)
```

The compiler **deduces** `T` from the arguments and instantiates a function for that type.

### Multiple template parameters

```cpp
template <typename T, typename U>
auto add(T a, U b) {
    return a + b;
}

add(1, 2.5);     // returns double
```

### Explicit template arguments

When deduction can't infer a type:

```cpp
template <typename T>
T make_default() { return T{}; }

auto x = make_default<int>();      // can't deduce — provide explicitly
```

You can supply some args explicitly:

```cpp
template <typename T, typename U>
T cast(U x) { return static_cast<T>(x); }

cast<int>(3.14);     // T=int (explicit), U=double (deduced)
```

## Class templates

```cpp
template <typename T>
class Box {
    T value_;
public:
    Box(T v) : value_(std::move(v)) {}
    T& get() { return value_; }
    const T& get() const { return value_; }
};

Box<int> b1{5};
Box<std::string> b2{"hello"};
```

Each `Box<T>` is a distinct type.

### Method definitions outside the class

```cpp
template <typename T>
class Box {
    T value_;
public:
    void set(T v);
};

template <typename T>
void Box<T>::set(T v) {     // note template parameters repeated
    value_ = std::move(v);
}
```

A bit verbose. For small methods, define inside the class.

### Member function templates

A non-template class can have template methods, and a template class can have additional template methods:

```cpp
template <typename T>
class Box {
public:
    template <typename U>
    Box<U> convert() const {
        return Box<U>{static_cast<U>(value_)};
    }
};
```

## Template argument deduction (C++17 CTAD)

C++17 lets you skip class template arguments when the compiler can deduce them:

```cpp
std::pair p{1, "hello"};         // std::pair<int, const char*>
std::vector v{1, 2, 3};          // std::vector<int>

template <typename T>
class Wrapper {
public:
    Wrapper(T t) : t_(std::move(t)) {}
private:
    T t_;
};

Wrapper w{5};                    // Wrapper<int>
```

Sometimes the deduction is imperfect; you can write **deduction guides**:

```cpp
template <typename T> Wrapper(T) -> Wrapper<T>;
```

For most uses, CTAD just works. For tricky cases, supply explicit args.

## Type parameters vs non-type parameters

```cpp
template <typename T>        // type parameter
template <int N>             // non-type parameter — integer
template <auto V>            // non-type with auto (C++17)
template <typename T, int N> // mixed

template <typename T, size_t N>
class Array {
    T data_[N];
public:
    constexpr size_t size() const { return N; }
};

Array<int, 5> a;
```

Non-type parameters must be **compile-time constants**. Used for things like fixed-size buffers and dimensions.

### What can be a non-type parameter

- Integral types: `int`, `unsigned`, `bool`, `enum`, `char`.
- Pointer or reference to function/object with linkage.
- C++20: floating-point, class types (limited).

## Template template parameters

A template parameter that's itself a template:

```cpp
template <template <typename> class Container, typename T>
void process(Container<T>& c) { /* ... */ }

std::vector<int> v;
process(v);    // OK
```

Rarely needed. Mostly used for metaprogramming.

## Default template arguments

```cpp
template <typename T = int>
class Box { T value_; };

Box<> b;           // T = int
Box<double> b2;
```

Useful for common defaults: `std::vector<T, Allocator = std::allocator<T>>`.

## `typename` and `template` disambiguators

When a template uses a dependent name (something that depends on a template parameter), C++ sometimes can't tell if it's a type, a value, or a template. You disambiguate:

```cpp
template <typename T>
void f() {
    T::value_type x;              // ← ambiguous: is value_type a type or a static member?
    typename T::value_type x;     // unambiguous — it's a type
}

template <typename T>
void g() {
    T::template inner<int> i;     // unambiguous — inner is a member template
}
```

These look strange but are necessary. You'll see them in any serious template code.

## Template instantiation

Templates are compiled on demand. When you write:

```cpp
Box<int> b{5};
```

The compiler generates a `Box<int>` class as if you wrote it manually. This happens per-translation-unit; the linker dedupes.

**Implication**: the template **definition** must be visible when used. That's why templates almost always live in headers.

### Explicit instantiation

You can force instantiation in one TU:

```cpp
// .h
template <typename T> void process(T x);

// .cpp
template <typename T> void process(T x) { /* ... */ }
template void process<int>(int);          // explicit — generates code for int
template void process<double>(double);    // explicit — generates code for double

// other TUs:
extern template void process<int>(int);   // don't instantiate here
```

Reduces compile time when many TUs use the same instantiations.

## Forwarding references — covered later

`T&&` in a template has special meaning ("forwarding reference"). Covered in chapter 6.2 with move semantics.

## Header-only vs separate-template

Almost all templates are header-only — definition in header, instantiated where used.

Exception: when you have a small, known set of types, you can declare in header and define in `.cpp` with explicit instantiation:

```cpp
// matrix.h
template <typename T> class Matrix { /* declarations */ };

// matrix.cpp
template <typename T> /* definitions */
template class Matrix<int>;        // instantiate
template class Matrix<double>;
template class Matrix<float>;
```

Users get `Matrix<int>`, `Matrix<double>`, `Matrix<float>` — that's it. Helps compile time but limits flexibility.

## `auto` and template deduction (the same rules)

The deduction rules for `auto x = expr;` are mostly the same as `template <typename T> void f(T x); f(expr);`. Mostly.

```cpp
auto x = 5;            // int
auto& y = x;           // int&
const auto& z = x;     // const int&
auto&& w = x;          // int& (lvalue → ref-collapse)
auto&& w = 5;          // int&& (rvalue)
```

`auto` strips reference and top-level cv. Use `auto&` to preserve reference, `const auto&` for const-ref.

## Templates and overload resolution

A non-template function is preferred over a template instantiation, all else equal:

```cpp
template <typename T> void f(T x) { std::cout << "template\n"; }
void f(int x) { std::cout << "int\n"; }

f(5);        // "int"
f(5.0);      // "template"  (no double overload)
```

## Variadic templates — placeholder

Templates accepting **any number** of arguments. Covered in chapter 4.4. Quick taste:

```cpp
template <typename... Args>
void log(Args... args) {
    (std::cout << ... << args) << "\n";    // C++17 fold expression
}

log("user=", 42, " status=", "ok");
```

## Common pitfalls

### 1. Two-phase name lookup

```cpp
template <typename T>
struct Derived : T {
    void f() {
        member_of_T();        // ← ambiguous: is this a free function or T's member?
        this->member_of_T();  // unambiguous
    }
};
```

Names that depend on `T` are looked up **at instantiation**. Non-dependent names are looked up at **first parsing**. To avoid surprises, use `this->` for member access in templates inheriting from `T`.

### 2. Two definitions of the same template specialization

If two `.cpp` files have different definitions of `Box<int>`, **UB** (ODR violation). The compiler likely won't catch it; the linker might.

### 3. Cryptic error messages

Template errors are notoriously long. Tips:
- Compile with `-fconcepts-diagnostics-depth=2` or your compiler's equivalent.
- Use concepts (C++20) for clear error messages.
- Look at the **first** template error, not the cascade.

### 4. SFINAE accidents

A template that looks generic might only work for some types — and fail to compile for others. Tools like concepts and `requires` (C++20) make this explicit. See chapter 4.3.

### 5. Templates and `inline`

Templates are implicitly inline — the compiler handles multiple definitions across TUs (it picks one). You don't need to mark them `inline` explicitly.

## Quick reference

| Construct | Syntax |
|---|---|
| Function template | `template <typename T> T foo(T x);` |
| Class template | `template <typename T> class Box { ... };` |
| Non-type parameter | `template <int N> ...` |
| Auto non-type | `template <auto V> ...` (C++17) |
| Default arg | `template <typename T = int> ...` |
| CTAD | `std::vector v{1,2,3};` |
| Method template in class | `template <typename U> void convert() { ... }` |
| Explicit instantiation | `template class Matrix<int>;` |
| Variadic | `template <typename... Args>` |
| `typename` disambig | `typename T::inner_type` |
| `template` disambig | `t.template foo<int>()` |

Next: template parameters and arguments.
