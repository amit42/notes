# 4.2 — Template Parameters and Arguments

> Three categories of template parameters: **type**, **non-type** (compile-time constants), and **template template**. Each behaves slightly differently in deduction and instantiation. This chapter covers the rules so you can read and write template-heavy code confidently.

## Type parameters

```cpp
template <typename T>       // typename and class are equivalent here
template <class T>          // historical; same meaning
```

The argument can be **any type** — built-in, class, pointer, reference, function type:

```cpp
Box<int>            // built-in
Box<std::string>    // class
Box<int*>           // pointer
Box<int&>           // reference (sometimes useful)
Box<void(int)>      // function type
```

### Reference and const collapse rules

When a deduced type is a reference, **reference collapse** applies:

| Pattern | Becomes |
|---|---|
| `T& &` | `T&` |
| `T& &&` | `T&` |
| `T&& &` | `T&` |
| `T&& &&` | `T&&` |

Only `&& &&` stays `&&` — all combinations involving an lvalue ref collapse to lvalue.

This is what makes forwarding references work:

```cpp
template <typename T>
void f(T&& x);              // forwarding reference

int n = 5;
f(n);          // T = int&,  T&& = int& && = int&    (binds to n)
f(5);          // T = int,   T&& = int&&            (binds to 5)
```

Detailed in chapter 6.2.

## Non-type parameters

```cpp
template <int N>            // integer
template <bool B>           // bool
template <char C>           // char
template <size_t N>         // unsigned
template <int* P>           // pointer to int (with linkage)
template <auto V>           // C++17 — type deduced
template <typename T, T N>  // dependent
```

```cpp
template <size_t N>
class Array {
    int data_[N];
public:
    constexpr size_t size() const { return N; }
};

Array<10> a;        // size 10
Array<100> b;       // different type from Array<10>
```

Each non-type argument creates a distinct type.

### What can be a non-type argument

- Integral / enumeration values: `5`, `Color::Red`.
- Pointer/reference to an object or function with **linkage** (i.e., not a local).
- `nullptr`.
- C++20: floats and structural class types.

```cpp
constexpr int kSize = 100;
Array<kSize> a;        // OK — constexpr

int x;
template <int* P> class T;
T<&x> t;               // OK at namespace scope
```

### `auto` non-type parameters (C++17)

```cpp
template <auto V>
struct Constant {
    static constexpr auto value = V;
};

Constant<5>::value;        // int 5
Constant<'a'>::value;      // char 'a'
Constant<3.14>::value;     // C++20: double 3.14
```

The type is deduced from the argument. Useful for "compile-time constants of any type."

## Template template parameters

A parameter that is itself a template:

```cpp
template <template <typename> class Container>
void f() {
    Container<int> c;
}

f<std::vector>();    // ← pass a template, not an instantiation
```

Common use: type traits and metaprogramming.

```cpp
template <template <typename, typename...> class Cont, typename... Args>
auto make(Args&&... args) {
    return Cont{std::forward<Args>(args)...};
}
```

In real code, you'll see this mostly in libraries.

## Parameter packs (variadic)

```cpp
template <typename... Args>
void f(Args... args) { /* ... */ }
```

`Args` is a **type pack**; `args` is a **value pack**. Each call deduces the pack.

Covered in chapter 4.4.

## Default template arguments

```cpp
template <typename T = int, size_t N = 10>
class Buffer { /* ... */ };

Buffer<> b;             // T = int, N = 10
Buffer<double> b2;      // T = double, N = 10
Buffer<double, 100> b3;
```

Restrictions:
- For class templates, defaults work in any position (with parameters after defaults explicitly named or also defaulted).
- For function templates, more flexible.

## Template argument deduction

Given a function template call, the compiler tries to deduce template arguments from the call's argument types.

### Basic deduction

```cpp
template <typename T> void f(T x);

f(5);                  // T = int
f(3.14);               // T = double
f("hello");            // T = const char* (array-to-pointer decay)
```

### Deduction from references

```cpp
template <typename T> void f(T& x);   // T deduced without ref
template <typename T> void g(const T& x);
template <typename T> void h(T&& x);  // forwarding ref

int n = 5;
f(n);          // T = int
g(n);          // T = int
g(5);          // T = int (5 binds to const int&)
h(n);          // T = int&
h(5);          // T = int
```

### Deduction can fail

```cpp
template <typename T> void f(T a, T b);

f(1, 2.0);          // ← deduction error: T = int from a; T = double from b; conflict
f<double>(1, 2.0);  // OK — explicit T
```

If deduction is ambiguous or conflicting, supply explicit args.

### CTAD — Class Template Argument Deduction

C++17 lets you skip class args when constructor args are sufficient:

```cpp
std::pair p{1, "a"};     // std::pair<int, const char*>
std::vector v{1, 2, 3};  // std::vector<int>

template <typename T>
struct Wrapper {
    Wrapper(T x) : x_(x) {}
    T x_;
};

Wrapper w{5};            // Wrapper<int>
```

CTAD uses constructors plus optional **deduction guides**:

```cpp
template <typename T> Wrapper(T) -> Wrapper<T>;
```

Standard library types ship with deduction guides. Your own types might need them for tricky cases.

## Specialization

A template can be **specialized** for specific types:

```cpp
template <typename T>
class Storage {                  // primary template
public:
    void store(T x) { /* generic */ }
};

template <>
class Storage<bool> {            // explicit specialization for bool
public:
    void store(bool x) { /* bit-packed implementation */ }
};

Storage<int> a;     // primary
Storage<bool> b;    // specialized
```

Used for type-specific optimizations (e.g., `std::vector<bool>`, controversially).

### Partial specialization (class templates only)

```cpp
template <typename T, typename U>
class Pair { /* primary */ };

template <typename T>
class Pair<T, T> { /* both types equal */ };

template <typename T>
class Pair<T, int> { /* second always int */ };

template <typename T>
class Pair<T*, int> { /* first is pointer */ };
```

Function templates **cannot** be partially specialized — but they can be **overloaded** to similar effect.

## `requires` (C++20)

Constrain template parameters:

```cpp
template <typename T>
    requires std::integral<T>
T half(T x) { return x / 2; }

half(10);       // OK — int
half(3.14);     // compile error — not integral
```

Or use a concept directly as a parameter type:

```cpp
template <std::integral T>
T half(T x) { return x / 2; }
```

Or in trailing form:

```cpp
template <typename T>
T half(T x) requires std::integral<T> { return x / 2; }
```

Detailed in chapter 4.5.

## Pitfalls

### 1. Two function-template signatures look similar but differ subtly

```cpp
template <typename T> void f(T t);          // by value
template <typename T> void g(T& t);         // by reference
template <typename T> void h(T&& t);        // forwarding ref
template <typename T> void k(const T& t);   // by const ref
```

For an `int n;`:
- `f(n)`: `T = int`, copy.
- `g(n)`: `T = int`, ref.
- `h(n)`: `T = int&`, ref-collapse to `int&`.
- `k(n)`: `T = int`, const ref.

Subtleties matter. Pick deliberately.

### 2. `T` deduced vs `T` explicit

```cpp
template <typename T>
void f(std::vector<T>& v);

std::vector<int> v;
f(v);              // T = int — deduced from container element type
```

This **only** works if the parameter has a deducible form. `void f(typename Vec<T>::value_type x)` cannot deduce `T`.

### 3. CTAD with initializer-list

```cpp
std::vector v{1, 2, 3};        // vector<int> with 3 elements
std::vector v(1, 2);           // vector<int>, 1 element of value 2 (size-value ctor)
```

The `{}` vs `()` distinction matters. CTAD doesn't disambiguate.

### 4. Specialization "shouldn't add a member"

A specialization can have completely different members than the primary. This is sometimes useful, sometimes a footgun:

```cpp
template <typename T> struct S { int x; };
template <> struct S<int> { std::string y; };

// S<int> doesn't have x at all!
```

Be deliberate; otherwise it's confusing.

### 5. Default args at the end

For mixed type and non-type:

```cpp
template <typename T, size_t N = 10> class A;   // OK
template <size_t N = 10, typename T> class B;   // compile error — defaulted param before non-defaulted
```

Defaults trail.

## Quick reference

| Parameter kind | Syntax | Example arg |
|---|---|---|
| Type | `typename T` | `int`, `std::string` |
| Non-type | `int N`, `auto V` | `5`, `Color::Red` |
| Template template | `template <typename> class C` | `std::vector` |
| Pack | `typename... Args` | `int, double, std::string` |

Next: specialization and SFINAE.
