# 1.4 — `const`, `constexpr`, and Qualifiers

> The fastest way to make C++ safer is to mark things `const`. The compiler will then yell when you accidentally modify what you shouldn't, and the optimizer can be more aggressive. `constexpr` goes further: it computes at compile time. Modern C++ is built on these qualifiers.

## `const` — the basics

`const` means "this can't be modified through this binding":

```cpp
const int x = 5;
x = 10;          // compile error

const std::string greeting = "hello";
greeting += "!"; // compile error
```

Two equivalent ways to write it:

```cpp
const int x = 5;   // most common
int const x = 5;   // equivalent — but uncommon
```

The reading rule is "right-to-left": `int const*` is "pointer to (const int)".

## `const` and pointers (refresher)

```cpp
int x = 5;
const int* p1 = &x;        // (const int) pointer — can't modify *p1
int* const p2 = &x;        // const (int*) — can't re-point p2
const int* const p3 = &x;  // both
```

## `const` member functions

A class method marked `const` promises not to modify the object:

```cpp
class Counter {
    int count = 0;
public:
    int get() const { return count; }       // doesn't modify *this
    void increment() { ++count; }            // does modify *this
};

const Counter c;
c.get();        // OK
c.increment();  // compile error — can't call non-const method on const object
```

**Discipline**: mark every method `const` that doesn't logically modify the object. This:
- Lets `const` instances work.
- Documents intent.
- Lets the compiler check.

### `mutable` — escape hatch

Sometimes a member must be modifiable even in a `const` context (e.g., a cache, a mutex):

```cpp
class Cache {
    mutable std::mutex m_;
    mutable std::map<int, std::string> cache_;
public:
    std::string get(int key) const {
        std::lock_guard lock(m_);   // m_ is mutable — OK to modify in const method
        if (auto it = cache_.find(key); it != cache_.end()) {
            return it->second;
        }
        auto value = expensive_compute(key);
        cache_[key] = value;        // cache_ is mutable — OK to modify
        return value;
    }
};
```

**Use sparingly.** `mutable` is "this thing is conceptually-const-but-physically-modifying." Common for synchronization and lazy caching. Don't use it to circumvent const-correctness on logically-mutating operations.

## `const` overloading

You can overload methods by const-ness:

```cpp
class Container {
    std::vector<int> data;
public:
    int& operator[](size_t i)       { return data[i]; }  // non-const: returns mutable ref
    const int& operator[](size_t i) const { return data[i]; }  // const: returns const ref
};

Container c1;
c1[0] = 5;             // calls non-const

const Container c2 = c1;
auto x = c2[0];        // calls const
// c2[0] = 5;          // compile error — const overload returns const ref
```

This is the standard idiom for STL-style containers.

## `const` correctness — a discipline

The rule:
1. **Mark parameters `const&`** for read-only large objects.
2. **Mark methods `const`** when they don't modify.
3. **Mark variables `const`** when they don't change after init.
4. **Mark return types `const`** when returning a reference that shouldn't be modified.

Result: the compiler enforces the contract. Many bugs become compile errors.

```cpp
// Const-correct
class Account {
    int balance_ = 0;
public:
    int balance() const { return balance_; }
    void deposit(int amt) { balance_ += amt; }
    void withdraw(int amt) {
        if (amt > balance_) throw InsufficientFunds();
        balance_ -= amt;
    }
};

void audit(const Account& a) {
    // Can call a.balance(); cannot call a.deposit() — compiler enforces
}
```

## `constexpr` — compile-time computation

`constexpr` makes things computable at compile time:

```cpp
constexpr int square(int x) { return x * x; }
constexpr int n = square(5);   // computed at compile time → 25

int arr[square(10)];           // OK — 100 is a compile-time constant
```

Two distinct uses:

### `constexpr` variables

```cpp
constexpr int kMax = 100;            // compile-time constant
constexpr double kPi = 3.14159265;   // compile-time constant
```

Replaces:
- `#define MAX 100` (preprocessor — no type, no scope)
- `const int kMax = 100;` (runtime constant, possibly)

`constexpr` variables are **stronger** than `const`: they must be initialized with a compile-time expression. The compiler can fold them into the binary.

### `constexpr` functions

```cpp
constexpr int fib(int n) {
    return (n < 2) ? n : fib(n - 1) + fib(n - 2);
}

constexpr int x = fib(10);   // compile-time
int y = fib(some_runtime_value);  // also OK — falls back to runtime
```

A `constexpr` function is **conditionally** evaluated at compile time:
- If all args are constexpr → compiler runs it at compile time.
- Otherwise → runs at runtime, like a normal function.

This means: write your function `constexpr` once, get both worlds.

### What can be `constexpr`?

Each C++ version expands the rules:

| Version | What's allowed |
|---|---|
| C++11 | Single-return functions, no local vars, no loops |
| C++14 | Multiple statements, local vars, loops, `if` |
| C++17 | `if constexpr`, lambdas |
| C++20 | virtual functions, try-catch, dynamic allocation (limited), almost everything |

C++20 made `constexpr` so capable that many algorithms can run entirely at compile time.

### `consteval` (C++20)

A stricter `constexpr` — must run at compile time:

```cpp
consteval int square(int x) { return x * x; }

constexpr int a = square(5);   // OK — compile-time
int b = square(runtime_value); // compile error — runtime not allowed
```

Use `consteval` when you want to enforce "this MUST be compile-time."

### `constinit` (C++20)

Initialize at compile time but allow runtime mutation:

```cpp
constinit int counter = 0;     // initialized at compile time
// later
counter = 5;                   // can be modified at runtime
```

Useful for global/static variables to ensure they're initialized before any constructor runs (no static initialization order fiasco — they're done at compile time).

## `volatile`

Different beast from `const`: **`volatile` tells the compiler "don't optimize accesses to this."**

Use case: memory-mapped hardware registers.

```cpp
volatile uint32_t* status_register = reinterpret_cast<uint32_t*>(0x4000'0000);
while ((*status_register & READY_BIT) == 0) { /* wait */ }
```

Without `volatile`, the compiler might cache the read and never see updates from hardware.

**Common misuse**: `volatile` for multithreading. It does NOT provide atomicity or synchronization — use `std::atomic` instead. `volatile` is for hardware/MMIO. Period.

## `constexpr` vs `const`

| `const` | `constexpr` |
|---|---|
| Read-only binding | Compile-time computable |
| Can be runtime-init | Must be compile-time-init |
| All types | Literal types (integers, floats, pointers, some structs) |
| For mutability discipline | For compile-time optimization |

Example:

```cpp
const int a = some_function();       // runtime-init (if some_function isn't constexpr)
constexpr int b = some_function();   // compile error if some_function isn't constexpr
```

**Default to `constexpr`** when you have a compile-time value. Fall back to `const` only when you need runtime init.

## Practical: `const` literally everywhere

Modern C++ habit:

```cpp
const auto name = build_name(user);   // const if not reassigned
const auto& items = get_items();      // const& for read-only borrow
for (const auto& item : items) { ... } // const ref in range-for

void process(const std::string& s);   // const-ref params

class Foo {
    void update();           // mutates
    int get() const;         // doesn't mutate
    const std::string& name() const { return name_; }  // returns const view
};
```

The result: code where mutation is the exception, immutability is the default. Easier to reason about; easier to parallelize; fewer bugs.

## `if constexpr` (C++17) — compile-time branching

Inside a template, branch on a compile-time predicate:

```cpp
template <typename T>
auto get_size(const T& x) {
    if constexpr (std::is_same_v<T, std::string>) {
        return x.size();
    } else if constexpr (std::is_arithmetic_v<T>) {
        return sizeof(x);
    } else {
        return std::size(x);   // generic
    }
}
```

The branches not taken don't even need to compile. This replaces a ton of SFINAE machinery.

## `static_assert` — compile-time checks

```cpp
static_assert(sizeof(int) >= 4, "this code assumes int is at least 32-bit");

template <typename T>
class Buffer {
    static_assert(std::is_trivially_copyable_v<T>,
                  "Buffer requires trivially-copyable types");
    // ...
};
```

C++17 dropped the message requirement: `static_assert(cond);` is now valid.

Use `static_assert` aggressively in templates to give better error messages.

## Common pitfalls

### 1. `const` doesn't deeply propagate

```cpp
const std::vector<int*> v = /* ... */;
*v[0] = 5;       // OK! v itself is const, but the int* it holds isn't
```

For deep const, you need `std::vector<const int*>` or build your own wrapper.

### 2. Returning `const` by value

```cpp
const std::string make_name();   // ← the const is useless
```

For return-by-value, `const` doesn't add anything (you can't modify the return value anyway). Drop it.

For return-by-reference, `const` is meaningful — it prevents the caller from modifying the source object.

### 3. `constexpr` requires every step to be constexpr

```cpp
constexpr int compute() {
    auto v = std::vector<int>{1, 2, 3};  // ← pre-C++20: not allowed in constexpr
    return v.size();
}
```

C++20 broadened this dramatically, but on older standards, you're limited.

### 4. `mutable` abuse

```cpp
class BadCounter {
    mutable int count_ = 0;
public:
    int get() const { ++count_; return count_; }   // ← `get` shouldn't mutate
};
```

`mutable` is for orthogonal state (caches, sync primitives), not to circumvent const.

## Summary

| Tool | Use for |
|---|---|
| `const` variable | Read-only binding, runtime or compile-time init |
| `const` method | Method doesn't modify `*this` |
| `const&` parameter | Read-only large arg |
| `constexpr` variable | Compile-time constant |
| `constexpr` function | Computable at compile-time when args are constexpr |
| `consteval` (C++20) | Must run at compile time |
| `constinit` (C++20) | Static init at compile-time; runtime mutation OK |
| `volatile` | Hardware-mapped memory, NOT threading |
| `mutable` | Logically-const-but-physically-modifying members |
| `static_assert` | Compile-time invariants |
| `if constexpr` (C++17) | Compile-time branching in templates |

Next: the build model — headers, translation units, ODR, linkage.
