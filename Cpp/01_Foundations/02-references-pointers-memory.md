# 1.2 — References, Pointers, and Memory

> Three things distinguish C++ from most other languages: it has **references**, it has **pointers**, and it gives you direct control over **object lifetime**. Used correctly, this gives you performance and safety. Used carelessly, you get dangling pointers, use-after-free, and segfaults. This chapter is the foundation.

## References

A **reference** is an alias for an existing object. Once bound, it cannot be re-bound.

```cpp
int x = 5;
int& r = x;      // r refers to x
r = 10;          // modifies x
// x is now 10
```

A reference must be initialized at declaration. There is no "null reference" — references always refer to a valid object (well, unless that object is destroyed; see dangling references).

### Const references

A `const` reference promises not to modify the referent:

```cpp
int x = 5;
const int& cr = x;
// cr = 10;       // compile error
x = 10;           // OK — modifying through the non-const original is fine
// cr is now 10
```

`const` references can also bind to **temporaries** (rvalues):

```cpp
void print(const std::string& s);
print("hello");        // OK: "hello" creates a temporary std::string
                       // The temp lives for the duration of the call
```

This is **the** canonical way to pass arguments cheaply: `void f(const T& x)`.

### References as function parameters

```cpp
// Pass-by-value: copies. Expensive for large types.
void process(std::vector<int> v);

// Pass-by-const-ref: no copy, can't modify.
void process(const std::vector<int>& v);

// Pass-by-non-const-ref: no copy, CAN modify.
void process(std::vector<int>& v);

// Pass-by-pointer: legacy / nullable case.
void process(std::vector<int>* v);
```

**Idioms**:
- Read-only large objects → `const T&`
- Modifiable large objects → `T&`
- Small built-ins (int, double, pointers) → `T` by value
- Optional / nullable → `T*` or `std::optional<T>` or `std::optional<std::reference_wrapper<T>>`
- Sink (you'll move from it) → `T` by value or `T&&`

### References as return types

```cpp
class Container {
    std::vector<int> data;
public:
    int& operator[](size_t i) { return data[i]; }
    const int& operator[](size_t i) const { return data[i]; }
};

Container c;
c[0] = 5;       // operator[] returns int&; modifying it modifies the vector
```

**Be careful**: returning a reference to a local variable is undefined behavior:

```cpp
int& bad() {
    int local = 5;
    return local;     // ← dangling reference; UB to use
}
```

The reference doesn't extend lifetime. Same applies to references to function-local objects, temporaries, etc.

### Reference semantics summary

- A reference is an **alias**, not a separate object.
- It must be initialized.
- It cannot be re-bound.
- It cannot be `nullptr`.
- It does not extend object lifetime (except: const-ref to a temporary extends the temporary's lifetime to the lifetime of the reference, but only in narrow cases — don't rely on this for return values).

## Pointers

A pointer is a variable that **holds an address**.

```cpp
int x = 5;
int* p = &x;       // p holds the address of x
*p = 10;           // dereference: writes 10 to x
// x is now 10

p = nullptr;       // pointers can be null
*p = 5;            // UB: dereferencing nullptr
```

Pointers can:
- Be `nullptr` (use this; not `NULL` or `0`).
- Be re-pointed to different objects.
- Point to nothing valid (dangling).
- Be arithmetic-able (`p++`, `p + 3`).

### `nullptr` — not `NULL`, not `0`

```cpp
int* p1 = nullptr;   // C++11 — preferred
int* p2 = NULL;      // C-style — works but doesn't disambiguate overloads
int* p3 = 0;         // works but discouraged

void f(int);
void f(int*);

f(NULL);             // ambiguous! NULL is just 0; might call f(int)
f(nullptr);          // unambiguous — calls f(int*)
```

`nullptr` has type `std::nullptr_t`, which converts to any pointer type. **Always use it.**

### Pointer arithmetic

For arrays and contiguous storage, pointers can be incremented:

```cpp
int arr[] = {10, 20, 30};
int* p = arr;
std::cout << *p;       // 10
std::cout << *(p + 1); // 20
std::cout << *(p + 2); // 30
```

Out-of-bounds pointer arithmetic that you dereference is UB. Modern code should use iterators, ranges, or `std::span` instead.

### Const and pointers — the subtle quartet

```cpp
int x = 5;

int*       p1 = &x;  // pointer to int — both x and p1 mutable
const int* p2 = &x;  // pointer to const int — can't modify *p2; can re-point p2
int* const p3 = &x;  // const pointer to int — can modify *p3; can't re-point p3
const int* const p4 = &x;  // can't do either
```

Mnemonic: read **right to left**.
- `int*` → "pointer to int"
- `const int*` → "pointer to (const int)"
- `int* const` → "(const) pointer to int"
- `const int* const` → "(const) pointer to (const int)"

You can also write `int const*` (same as `const int*`) — but most code uses `const T*`.

### Smart pointers — what you should usually use

Raw pointers in modern C++ should mean: **non-owning**. If a pointer *owns* its target (i.e., is responsible for deleting it), wrap it in a smart pointer:

```cpp
#include <memory>

auto p = std::make_unique<Widget>();   // owns; auto-deleted at scope exit
auto s = std::make_shared<Widget>();   // shared ownership; deleted on last release
std::weak_ptr<Widget> w = s;           // non-owning observer of shared_ptr
```

Detailed in chapter 6.3. The pre-C++11 era of `new`/`delete` is over for application code.

### When to use a raw pointer

Raw pointers (`T*`) still exist in modern C++ for:

1. **Non-owning references that can be null** — like `T&` but nullable.
2. **C interop** — interfacing with C libraries.
3. **Iterators in some contexts** — `std::span` uses a pointer internally.
4. **Implementing data structures** — linked lists, trees, etc., when you control ownership carefully.

For application logic, prefer references or smart pointers. Raw pointers should be the exception, not the rule.

## Arrays

```cpp
int arr[10];          // 10 ints, on the stack
arr[0] = 5;
int len = sizeof(arr) / sizeof(arr[0]);  // 10 — but only because we have the array

void f(int arr[10]) {
    // 'arr' is actually a pointer, not an array!
    // sizeof(arr) == sizeof(int*), NOT sizeof(int) * 10
}
```

**The big footgun**: when an array is passed to a function, it "decays" to a pointer. The size information is lost. This is why C-style functions take separate "buffer + length" pairs (`void process(int* arr, size_t n)`).

**Modern alternatives** to C-style arrays:

| Old | New | Why |
|---|---|---|
| `int arr[10]` | `std::array<int, 10>` | Size preserved, has methods |
| `int* arr + size_t n` | `std::span<int>` | Owns no data; views any contiguous range |
| `int arr[]` (heap-allocated) | `std::vector<int>` | Dynamic size, RAII |

```cpp
#include <array>
#include <span>
#include <vector>

std::array<int, 10> a;     // fixed-size; size is part of type
std::vector<int> v(10);    // dynamic size, grows as needed
std::span<int> s(v);       // view over v (or any contiguous range)

void process(std::span<int> data) {
    for (int& x : data) { /* ... */ }
}

process(a);     // works
process(v);     // works
process(span);  // works
```

For new code, **always prefer `std::vector` and `std::array`** over C-style arrays.

## Stack vs heap

```cpp
void f() {
    int x = 5;                  // stack — auto-cleaned at function return
    int* p = new int(5);        // heap — manual cleanup or leak
    delete p;
}
```

**Stack**:
- Fast allocation (just decrement stack pointer).
- Auto-cleanup at scope exit.
- Limited size (typically ~1-8 MB; varies).
- Lifetime tied to scope.

**Heap**:
- Slower allocation (free list, OS calls).
- Manual lifetime management.
- Limited by available memory (much larger than stack).
- Lifetime determined by program logic.

For most application data, **stack-allocate**. Reach for heap (via `make_unique`/`make_shared`) when:
- The size is large or dynamic.
- The lifetime exceeds the current scope.
- You're sharing ownership across modules.

### `new`/`delete` — and why to avoid them

The classic C++ allocator:

```cpp
Widget* w = new Widget(arg1, arg2);
delete w;                             // forget this → leak

Widget* arr = new Widget[10];
delete[] arr;                         // wrong delete → UB
```

Problems:
- Forgetting `delete` → leak.
- Calling `delete` twice → UB.
- Exception thrown between `new` and `delete` → leak.
- Returning ownership from a function → unclear who deletes.

**Solution**: smart pointers (chapter 6.3) or stack allocation with containers.

```cpp
auto w = std::make_unique<Widget>(arg1, arg2);
// auto-deleted at scope exit, even if exceptions are thrown.

std::vector<Widget> arr(10);
// allocated on the heap internally, but exposed as a stack object.
```

Application code in modern C++ should rarely contain `new` or `delete`. If you see them, suspect a bug.

## Memory layout

Useful to understand for performance:

```
high addresses
 ┌────────────────┐
 │ Command line   │
 │ args, env vars │
 ├────────────────┤
 │     Stack      │  ↓ grows down
 │                │
 │       ⋮        │
 │                │
 │     Heap       │  ↑ grows up
 ├────────────────┤
 │ Uninit data    │ (BSS)
 ├────────────────┤
 │ Init data      │ (data segment)
 ├────────────────┤
 │ Code           │ (text segment)
 └────────────────┘
low addresses
```

- **Stack** grows downward, heap grows upward (typically). They meet → out-of-memory.
- **Static** (file-scope, global, static-local) variables live in the data/BSS segment for the program's lifetime.
- **Code** is read-only (usually).

Modern systems randomize layout (ASLR) so absolute addresses aren't deterministic.

## Pointer-to-member

A weird C++ thing: you can take pointers to non-static class members:

```cpp
struct Point { int x, y; };

int Point::* mp = &Point::x;   // pointer to member x
Point p{3, 4};
std::cout << p.*mp;            // 3
```

Rarely used in application code. Useful for serialization frameworks and some template tricks.

## Common pitfalls

### 1. Dangling references / pointers

```cpp
int* dangling() {
    int x = 5;
    return &x;       // ← x dies; pointer is dangling
}
```

The classic UB. Same for references.

### 2. Iterator invalidation

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
auto it = v.begin();
v.push_back(6);     // may reallocate
*it;                // UB — it is dangling
```

Inserting into a vector can invalidate all iterators if reallocation occurs. Check the docs for your container — different containers have different invalidation rules.

### 3. Pointer arithmetic past the array end

```cpp
int arr[10];
int* p = arr + 11;     // OK — pointer arithmetic to one-past-end is OK
*p = 5;                // UB — dereferencing past-end
```

### 4. `delete`'ing through the wrong type

```cpp
class Base { /* no virtual destructor */ };
class Derived : public Base { };

Base* b = new Derived();
delete b;              // UB — slices, destructor of Derived not called
```

Whenever you have a polymorphic class, **make the destructor virtual**:

```cpp
class Base {
public:
    virtual ~Base() = default;
};
```

### 5. Forgetting `delete[]` for array `new[]`

```cpp
int* arr = new int[10];
delete arr;            // UB — should be delete[]
delete[] arr;          // correct
```

Modern: use `std::vector` and never write `new[]` / `delete[]`.

### 6. Returning `auto` deduces by value

```cpp
auto getName() {
    static std::string name = "foo";
    return name;         // returns by VALUE — copy
}

auto& getName() {        // explicit & — returns reference
    static std::string name = "foo";
    return name;
}
```

`auto` strips refs by default. Use `auto&` or specify a return type.

## Summary

| Concept | Default rule |
|---|---|
| References | Default for "non-null, can't be re-bound" |
| Smart pointers | Default for owning heap allocations |
| Raw pointers | Only for non-owning, possibly-null, possibly-arithmetic |
| `nullptr` | Always, never `NULL` or `0` |
| `new`/`delete` | Never in app code |
| Arrays | `std::array` or `std::vector`, not `int[10]` |
| Spans | `std::span` for "view of contiguous range" |
| Virtual destructor | For any polymorphic base class |

Next: control flow.
