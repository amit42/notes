# 2.4 — Function Objects and Predicates

> A **function object** (or "functor") is any object with `operator()`. Lambdas are the modern face. The classic functor classes in `<functional>` (`std::less`, `std::greater`, `std::plus`...) still earn their place as default predicates and in templated APIs.

## What's a function object?

```cpp
struct Doubler {
    int operator()(int x) const { return x * 2; }
};

Doubler d;
int y = d(5);            // 10
```

`d` is an object; `d(5)` is a function call. Underneath, lambdas compile to exactly this kind of struct.

### Why use a class instead of a lambda?

- **Reusability**: a named class can be reused across files. Lambdas are anonymous and tied to their definition site.
- **State**: classes can have explicit member variables; lambdas use captures (similar but less explicit).
- **Inheritance**: classes can derive from common interfaces.
- **Default constructibility**: STL containers sometimes need default-constructible functors (especially older STL idioms).

For one-off uses, lambdas. For named, reusable predicates, a class.

## `<functional>` standard functors

The STL provides standard arithmetic and comparison functors:

| Functor | Behavior |
|---|---|
| `std::plus<T>` | `a + b` |
| `std::minus<T>` | `a - b` |
| `std::multiplies<T>` | `a * b` |
| `std::divides<T>` | `a / b` |
| `std::modulus<T>` | `a % b` |
| `std::negate<T>` | `-a` |
| `std::equal_to<T>` | `a == b` |
| `std::not_equal_to<T>` | `a != b` |
| `std::less<T>` | `a < b` (default for `std::sort`, `std::set`, etc.) |
| `std::greater<T>` | `a > b` |
| `std::less_equal<T>`, `std::greater_equal<T>` | as expected |
| `std::logical_and<T>`, `std::logical_or<T>`, `std::logical_not<T>` | as expected |
| `std::bit_and<T>`, `std::bit_or<T>`, `std::bit_xor<T>` | as expected |
| `std::identity` (C++20) | returns the argument unchanged |

```cpp
#include <functional>
#include <algorithm>

std::vector<int> v = {3, 1, 4, 1, 5};
std::sort(v.begin(), v.end(), std::greater<int>{});   // descending
```

### Transparent functors (C++14)

C++14 introduced "transparent" functors that don't need an explicit type:

```cpp
std::sort(v.begin(), v.end(), std::greater<>{});      // deduces type
```

The empty `<>` lets the functor accept any types in its `operator()`. Convenient and lets you compare heterogeneous types where appropriate.

## Predicates

A **predicate** is a function (or callable) returning `bool`. STL algorithms use them heavily:

```cpp
auto is_even = [](int x) { return x % 2 == 0; };

auto cnt = std::count_if(v.begin(), v.end(), is_even);
auto it = std::find_if(v.begin(), v.end(), is_even);
v.erase(std::remove_if(v.begin(), v.end(), is_even), v.end());
```

A predicate should be **pure** — no side effects, no mutable state. The STL algorithms may call your predicate multiple times on the same element; mutating state would be a bug.

## Comparators

A **comparator** is a callable returning whether `a` should come before `b` (strict weak ordering). STL sorts and ordered containers use them:

```cpp
struct Order { int id; double total; };
std::vector<Order> orders;

// Sort by id
std::sort(orders.begin(), orders.end(),
          [](const Order& a, const Order& b) { return a.id < b.id; });

// Multiple keys (lexicographic)
std::sort(orders.begin(), orders.end(),
          [](const Order& a, const Order& b) {
              return std::tie(a.id, a.total) < std::tie(b.id, b.total);
          });
```

### `std::tie` for lexicographic compares

`std::tie` makes a tuple of references; comparing tuples is lexicographic. Standard trick for multi-key sorts.

### C++20: `<=>` and `std::strong_ordering`

```cpp
struct Order {
    int id;
    double total;
    auto operator<=>(const Order&) const = default;   // generates all 6 comparisons
};

std::sort(orders.begin(), orders.end());   // uses operator< from <=>
```

For new code, default the spaceship operator and you get sorting for free.

## Hash function objects

For unordered containers (`std::unordered_map`, `std::unordered_set`), you need a **hash**:

```cpp
struct MyKey {
    int a;
    std::string b;
};

struct MyKeyHash {
    size_t operator()(const MyKey& k) const noexcept {
        size_t h1 = std::hash<int>{}(k.a);
        size_t h2 = std::hash<std::string>{}(k.b);
        return h1 ^ (h2 << 1);    // simple combine
    }
};

struct MyKeyEq {
    bool operator()(const MyKey& a, const MyKey& b) const {
        return a.a == b.a && a.b == b.b;
    }
};

std::unordered_set<MyKey, MyKeyHash, MyKeyEq> set;
```

A better hash combiner: use `boost::hash_combine` or roll your own with mixing constants. The naïve XOR is OK for distinct fields but can collide.

### Specializing `std::hash`

Alternative: specialize `std::hash` for your type:

```cpp
namespace std {
    template<>
    struct hash<MyKey> {
        size_t operator()(const MyKey& k) const noexcept {
            return /* combine */;
        }
    };
}

std::unordered_set<MyKey> set;   // now just works
```

Adding to `namespace std` is generally frowned upon, but specializing `std::hash` for your own types is the **one exception** explicitly allowed.

## Stateful function objects

Lambdas with captures are stateful. Sometimes you want explicit state in a class:

```cpp
class Counter {
    int count_ = 0;
public:
    int operator()() { return ++count_; }
};

Counter c;
c(); c(); c();   // 1, 2, 3
```

For most uses, an init-captured lambda is cleaner:

```cpp
auto counter = [count = 0]() mutable { return ++count; };
```

## Special standard wrappers

### `std::reference_wrapper`

A copyable thing that holds a reference:

```cpp
int x = 5;
std::reference_wrapper<int> r = std::ref(x);
r.get() = 10;              // modifies x
// x is now 10
```

Used when you want to put references in containers (which require copyable elements) or pass refs through `std::bind`/threads:

```cpp
void worker(int& counter);
int counter = 0;
std::thread t(worker, std::ref(counter));   // pass by reference
```

Without `std::ref`, `std::thread` would copy `counter`.

### `std::invoke` (C++17)

Generic call-anything:

```cpp
auto sq = [](int x) { return x * x; };
int n = std::invoke(sq, 5);          // 25

struct S { int x = 42; int get() const { return x; } };
S s;
auto val = std::invoke(&S::get, s);  // call member function
auto data = std::invoke(&S::x, s);   // get member variable
```

Handy in template code where you don't know if you'll get a function pointer, a lambda, or a member.

## Polymorphic function wrappers

Already covered briefly. Trade-offs:

| Wrapper | Pros | Cons |
|---|---|---|
| `std::function<R(Args...)>` | Type-erased, holds any callable | Heap alloc possible; virtual-call overhead |
| `std::move_only_function` (C++23) | Like `std::function` but supports move-only callables (e.g., capturing `unique_ptr`) | Newer; might not be everywhere |
| Templated callable param | Fast (inlinable) | Templatized API; not storable in a non-template container |
| `std::function_ref` (post-C++23) | Non-owning reference to callable; fast | Lifetime concerns |

```cpp
// API for fast inline calls:
template <typename F>
void apply(F f) { f(); }

// API for storable / heterogeneous callbacks:
class EventBus {
    std::vector<std::function<void(Event)>> handlers_;
};
```

## Pitfalls

### 1. Predicates with side effects

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};
int sum = 0;
auto cnt = std::count_if(v.begin(), v.end(),
                          [&](int x) { sum += x; return x % 2 == 0; });
// sum's value is unspecified — algorithm may call predicate any number of times
```

Don't mutate state in predicates. Use `std::for_each` or a manual loop instead.

### 2. Non-strict comparator

Comparators must be **strict weak ordering**: irreflexive, transitive, and equivalence-respecting.

```cpp
auto bad_cmp = [](int a, int b) { return a <= b; };   // NOT strict (a <= a is true)
std::sort(v.begin(), v.end(), bad_cmp);              // UB
```

Must be `<`, not `<=`. Same for custom types.

### 3. Hash collisions

Naïve XOR-of-hashes collides easily. Use a good combiner.

### 4. Capturing too much in `[&]`

```cpp
auto huge_lambda = [&]() { /* ... */ };   // captures everything — can hide accidental refs
```

Be explicit when it matters. `[&x, &y]` is clearer than `[&]`.

## Quick reference

| Goal | Tool |
|---|---|
| One-off predicate | Lambda |
| Named, reusable predicate | Class with `operator()` |
| Standard arithmetic / comparison | `std::less`, `std::plus`, etc. |
| Multi-key sort | `std::tie` |
| Modern comparator | `auto operator<=>(...) = default;` |
| Heterogeneous callback container | `std::function` |
| Fast callable parameter | Templated `F` parameter |
| Storing references in containers | `std::reference_wrapper` |
| Generic call | `std::invoke` |
| Hash combine | Use a real combiner (Boost / FNV / etc.), not raw XOR |

End of Chapter 2. Next: Object-Oriented Programming.
