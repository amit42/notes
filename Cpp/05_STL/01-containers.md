# 5.1 — Containers

> The Standard Library's containers are the bread and butter of C++ data structures. Three families: **sequence** (vector, deque, list, array), **associative** (set, map — ordered), **unordered associative** (unordered_set, unordered_map — hash-based). Picking the right one is the most impactful container decision. Default to `std::vector`; reach for others when you have a specific reason.

## Sequence containers

### `std::vector` — the default

```cpp
#include <vector>

std::vector<int> v;
v.push_back(1);
v.push_back(2);
v[0] = 5;
size_t n = v.size();
```

**Properties**:
- Contiguous memory.
- O(1) random access.
- Amortized O(1) `push_back` (occasionally reallocates).
- O(n) insertion/removal except at end.
- Cache-friendly iteration.

**When to use**: 90% of the time. Default container.

**Don't worry about**: small-vector optimization (some compilers / boost have it). Just use it.

### `std::array` — fixed size, on stack

```cpp
#include <array>

std::array<int, 10> a{};            // 10 ints, all 0
a[0] = 5;
a.size();                            // 10 (compile-time)
```

Like a C array but:
- Knows its size (member functions).
- Can be returned from functions, copied, passed by value.
- Used in `range-for`, structured bindings, etc.

**When to use**: when size is fixed at compile time. Avoids heap allocation.

### `std::deque` — double-ended queue

```cpp
#include <deque>

std::deque<int> d;
d.push_back(1);
d.push_front(0);   // O(1) — vector can't do this
```

**Properties**:
- Random access (O(1)).
- O(1) push/pop at both ends.
- **Not** contiguous (chunked internally).
- Iterators invalidated on push at either end.

**When to use**: when you need fast push/pop at both ends. Otherwise prefer vector.

### `std::list` — doubly-linked list

```cpp
#include <list>

std::list<int> l;
l.push_back(1);
auto it = l.begin();
l.insert(it, 0);      // O(1) — splicing
```

**Properties**:
- No random access.
- O(1) insert/erase at any position with iterator.
- Stable iterators (insertion/erase doesn't invalidate others).
- Each node is a separate allocation — cache-unfriendly.

**When to use**: rare. Only when you need stable iterators and frequent middle inserts/erases.

### `std::forward_list` — singly-linked list

Smaller (only forward pointers); fewer methods. Niche.

## Associative containers (ordered)

Implemented as red-black trees. Ordered by key.

### `std::set<T>`

Ordered set of unique keys:

```cpp
#include <set>

std::set<std::string> s;
s.insert("banana");
s.insert("apple");
s.insert("cherry");
// Iteration is in sorted order: apple, banana, cherry
```

- O(log n) insert, erase, find.
- Iterators: bidirectional, stable.
- Sorted iteration.

### `std::map<K, V>`

Ordered map:

```cpp
#include <map>

std::map<std::string, int> m;
m["apple"] = 1;
m["banana"] = 2;

auto it = m.find("apple");
if (it != m.end()) {
    std::cout << it->second;
}

for (const auto& [key, value] : m) { /* ... */ }
```

- O(log n) insert, erase, find.
- Sorted by key.

**Operator `[]` quirk**: `m["key"]` inserts a default-constructed value if "key" is absent. Use `.at()` (throws if absent) or `.find()` (returns iterator) to check without inserting.

### `std::multiset`, `std::multimap`

Allow duplicate keys. Rarely needed; usually `set<vector>` or `map<key, vector<value>>` is clearer.

## Unordered associative containers (hash-based)

Implemented as hash tables. Fast but no ordering.

### `std::unordered_set<T>`, `std::unordered_map<K, V>`

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> m;
m["apple"] = 1;
m["banana"] = 2;
```

- **Average** O(1) insert, erase, find.
- Worst case O(n) (collisions).
- Iteration order is unspecified.
- Requires `std::hash<K>` and `==` for `K`.

**When to use**: when you don't need ordered iteration and the lookups dominate. Faster than `map` for most use cases.

**When not to use**:
- You need ordered iteration → `map`.
- Your keys hash poorly (consider `map` or a better hash).
- You need stable iterators (rehashing invalidates).

### Custom keys

```cpp
struct Key { int a; std::string b; };

struct KeyHash {
    size_t operator()(const Key& k) const noexcept {
        return std::hash<int>{}(k.a) ^ (std::hash<std::string>{}(k.b) << 1);
    }
};

struct KeyEq {
    bool operator()(const Key& a, const Key& b) const {
        return a.a == b.a && a.b == b.b;
    }
};

std::unordered_map<Key, int, KeyHash, KeyEq> m;
```

Or specialize `std::hash<Key>` and provide `operator==` for the type.

## Container adapters

Sit on top of other containers; restrict the API:

### `std::stack<T>` (LIFO)

```cpp
std::stack<int> s;
s.push(1);
int top = s.top();
s.pop();
```

Default-backed by `std::deque`.

### `std::queue<T>` (FIFO)

```cpp
std::queue<int> q;
q.push(1);
int front = q.front();
q.pop();
```

Default-backed by `std::deque`.

### `std::priority_queue<T>` (heap)

```cpp
std::priority_queue<int> pq;
pq.push(3);
pq.push(1);
pq.push(2);
int top = pq.top();   // 3 (max-heap by default)
pq.pop();
```

Default-backed by `std::vector`. Default comparator is `std::less`, giving a max-heap. For min-heap:

```cpp
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;
```

## Picking the right container

```
                    Need ordered iteration?
                   /                       \
                  Yes                      No
                   |                        |
                std::map                 Need stable iterators?
                std::set                  /              \
                                        Yes              No
                                         |                |
                                       std::list     std::vector
                                                     (default!)
                                                          |
                                                     Need fast lookup?
                                                      /            \
                                                     Yes            No
                                                     |              |
                                              unordered_map     vector / array
```

Defaults:
- Sequence: `std::vector`.
- Lookup table: `std::unordered_map`.
- Sorted unique: `std::set`.

## Capacity vs size

```cpp
std::vector<int> v;
v.reserve(100);     // capacity ≥ 100; size still 0
v.size();           // 0
v.capacity();       // ≥ 100
```

`size()` is the count; `capacity()` is the allocated room. Growing past capacity reallocates.

**Pre-reserve when you know the size** — avoids re-allocations during fill.

## Iterators

Each container provides iterators:

```cpp
auto it = v.begin();          // first element
auto end = v.end();           // one past last
auto rit = v.rbegin();        // last (reverse)
auto rend = v.rend();         // one before first

while (it != end) {
    std::cout << *it;
    ++it;
}
```

Modern code uses range-for instead:

```cpp
for (const auto& x : v) { /* ... */ }
```

Detailed in chapter 5.2.

## Insertion and emplace

```cpp
std::vector<Widget> v;
v.push_back(Widget{1, 2, 3});            // construct then move
v.emplace_back(1, 2, 3);                 // construct in place — no temp
```

`emplace_back` constructs the object directly in the vector's storage from the given arguments. Slightly faster; preferred when constructing new elements.

Similarly: `emplace`, `emplace_front`, `emplace_hint`, `try_emplace`, `insert_or_assign`.

## Erase patterns

### Erase by iterator

```cpp
auto it = std::find(v.begin(), v.end(), 5);
if (it != v.end()) v.erase(it);    // O(n) for vector — shifts elements
```

### Erase-remove idiom (pre-C++20)

```cpp
v.erase(std::remove(v.begin(), v.end(), 5), v.end());
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());
```

`remove` moves matching elements to the end and returns the new logical end; `erase` actually removes them.

### `std::erase` and `std::erase_if` (C++20)

```cpp
std::erase(v, 5);
std::erase_if(v, [](int x) { return x % 2 == 0; });
```

Cleaner. Works on most containers.

## Container invariants and iterator invalidation

When you modify a container, iterators may be invalidated. Quick rules:

| Container | Insertion invalidates | Erasure invalidates |
|---|---|---|
| `vector` | All if realloc; from insert-point on otherwise | From erase-point on |
| `deque` | All iterators | Iterators except at ends |
| `list` | None | Only erased element |
| `set/map` | None | Only erased element |
| `unordered_*` | All if rehash | Only erased element |

This is one reason `list` and `map` are useful when you need stable iterators.

## Sizes (rough rules of thumb)

| Container | Bytes per element overhead |
|---|---|
| `vector<int>` | 4 (just the int) |
| `deque<int>` | 4 + small per-chunk overhead |
| `list<int>` | 4 + 16 (two pointers) |
| `set<int>` | 4 + ~30 (RB-tree node) |
| `unordered_set<int>` | 4 + ~16 (bucket pointer + next) |

`list` and `set` have substantial per-element overhead. For large counts of small types, `vector` wins on memory and cache.

## Common pitfalls

### 1. `vector<bool>` is special

`std::vector<bool>` is bit-packed — `v[0]` doesn't return `bool&`, it returns a proxy. Some surprising behaviors. Use `std::vector<char>` or `std::deque<bool>` if you need a true container of bool.

### 2. `map::operator[]` inserts

```cpp
if (m["missing"] == 5) { /* ... */ }
// "missing" is now in m with default value (0 for int)
```

Use `.find()` or `.contains()` (C++20) to check without inserting.

### 3. Reference invalidation

```cpp
std::vector<int> v{1, 2, 3};
int& ref = v[0];
v.push_back(4);   // may realloc — ref is now dangling
ref = 5;          // UB
```

### 4. Forgetting to reserve

```cpp
std::vector<int> v;
for (int i = 0; i < 1'000'000; ++i) v.push_back(i);
// ~20 reallocations along the way — slow
v.reserve(1'000'000);    // single allocation, much faster
```

### 5. `unordered_map` with poor hash

If your custom hash is weak, `unordered_map` degrades to O(n). Always test with realistic data.

## Quick reference

| Container | Random access | Insert/erase | Order |
|---|---|---|---|
| `vector` | O(1) | O(n) | Insertion order |
| `array` | O(1) | N/A (fixed) | Initial order |
| `deque` | O(1) | O(n) (middle), O(1) ends | Insertion order |
| `list` | None | O(1) with iter | Insertion order |
| `set/map` | None | O(log n) | Sorted by key |
| `unordered_set/map` | None | O(1) avg | Unspecified |
| `stack/queue/priority_queue` | adapter | adapter | LIFO/FIFO/heap |

Next: iterators.
