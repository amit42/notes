# 5.2 — Iterators

> Iterators are C++'s **generalized pointers**. They abstract over "position in a container," letting the same algorithm work on `vector`, `list`, `set`, stream input, and more. STL algorithms are written against iterator concepts; understanding the categories tells you what algorithms can run on what containers.

## The basic idea

```cpp
std::vector<int> v{1, 2, 3, 4, 5};

auto it = v.begin();        // iterator pointing to first element
auto end = v.end();         // iterator one-past-the-last

while (it != end) {
    std::cout << *it << " ";
    ++it;
}
```

The half-open range `[begin, end)` is universal: `end` doesn't point to a valid element, just to "after the last."

```cpp
v.begin()  ──►  [ 1, 2, 3, 4, 5 ]  ──►  v.end()
                                       (past-the-end)
```

This is why standard algorithms take a pair: `std::sort(v.begin(), v.end())`.

## Iterator categories

Five (six with C++20 contiguous):

| Category | Operations | Examples |
|---|---|---|
| **Input** | `++`, `*` (read once) | `std::istream_iterator` |
| **Output** | `++`, `*=` (write once) | `std::ostream_iterator`, `std::back_inserter` |
| **Forward** | `++`, `*` (read multiple times) | `forward_list` iter |
| **Bidirectional** | + `--` | `list`, `set`, `map` iters |
| **Random access** | + `it + n`, `it - n`, `it[n]`, `it1 - it2`, `<`, `<=`, ... | `vector`, `deque`, `array` iters |
| **Contiguous** (C++20) | + memory is contiguous | `vector`, `array`, `string` iters |

Higher categories include all operations of lower ones. **Random access** is what you get with a `vector` — basically a pointer.

Why this matters: algorithms specify minimum iterator category. `std::sort` requires random access; `std::find` works with input.

## Pre-C++20 iterator tags

Iterators advertise their category via type traits:

```cpp
std::iterator_traits<Iter>::iterator_category  // tag type
```

Tags:
- `std::input_iterator_tag`
- `std::output_iterator_tag`
- `std::forward_iterator_tag`
- `std::bidirectional_iterator_tag`
- `std::random_access_iterator_tag`
- `std::contiguous_iterator_tag` (C++20)

Algorithms used **tag dispatch** to pick implementations. C++20 concepts replaced this.

## C++20 iterator concepts

```cpp
#include <iterator>

std::input_iterator<It>           // can read once, advance
std::output_iterator<It, T>       // can write T
std::forward_iterator<It>         // multi-pass
std::bidirectional_iterator<It>   // ++ and --
std::random_access_iterator<It>   // + n, [n], <
std::contiguous_iterator<It>      // contiguous in memory
```

These are concepts (chapter 4.5). Algorithms now constrain on them:

```cpp
template <std::random_access_iterator It>
void my_sort(It first, It last);
```

## Common iterator operations

```cpp
auto it = v.begin();
++it;             // advance one
it++;             // advance one (returns previous)
--it;             // back one (bidirectional)
it + 5;           // 5 ahead (random access)
it - 5;
it[3];            // *(it + 3) (random access)
it1 - it2;        // distance (random access)
*it = 5;          // assign through (mutable iterators)

// All iterators: ++, *, ==, !=
// Forward+: above, multi-pass
// Bidirectional+: --
// Random access: arithmetic, comparison
```

## Algorithms and iterator pairs

The STL pattern:

```cpp
std::sort(v.begin(), v.end());
std::find(v.begin(), v.end(), 5);
std::for_each(v.begin(), v.end(), [](int x) { /* ... */ });
std::copy(src.begin(), src.end(), dest.begin());
```

The `(first, last)` pair specifies a range. **Half-open** means `last` isn't included.

To process the first 10 elements:

```cpp
auto end_10 = v.begin() + std::min<size_t>(v.size(), 10);
std::for_each(v.begin(), end_10, /* ... */);
```

## Iterator adapters

Wrappers that change iteration behavior:

### `std::reverse_iterator`

```cpp
auto rbegin = v.rbegin();        // points to last element
auto rend = v.rend();            // points before first
for (auto it = rbegin; it != rend; ++it) {
    // iterates backward
}

// Or directly:
for (const auto& x : std::views::reverse(v)) { /* ... */ }   // C++20 ranges
```

### `std::back_inserter`, `std::front_inserter`, `std::inserter`

Output iterators that grow a container:

```cpp
std::vector<int> src{1, 2, 3};
std::vector<int> dst;
std::copy(src.begin(), src.end(), std::back_inserter(dst));
// dst is now {1, 2, 3}
```

`back_inserter` calls `push_back`; `front_inserter` calls `push_front`; `inserter(c, pos)` calls `insert(pos, ...)`.

### `std::move_iterator`

Iterates by moving instead of copying:

```cpp
std::vector<std::string> src{"a", "b", "c"};
std::vector<std::string> dst;
std::copy(std::make_move_iterator(src.begin()),
          std::make_move_iterator(src.end()),
          std::back_inserter(dst));
// strings are now in dst; src contains moved-from values
```

### Stream iterators

Treat streams as iterators:

```cpp
std::vector<int> v;
std::copy(std::istream_iterator<int>(std::cin),
          std::istream_iterator<int>(),       // default ctor = end
          std::back_inserter(v));

std::copy(v.begin(), v.end(),
          std::ostream_iterator<int>(std::cout, " "));
```

## Writing your own iterator

Pre-C++20 — inherit from `std::iterator` (deprecated in C++17) or implement the type traits:

```cpp
class MyIter {
public:
    using iterator_category = std::forward_iterator_tag;
    using value_type = int;
    using difference_type = std::ptrdiff_t;
    using pointer = int*;
    using reference = int&;

    int& operator*();
    MyIter& operator++();
    MyIter operator++(int);
    bool operator==(const MyIter& other) const;
    // ...
};
```

C++20 simpler — just satisfy the iterator concepts.

```cpp
class MyIter {
public:
    // ... member functions ...
};

static_assert(std::forward_iterator<MyIter>);
```

## Range-for (C++11)

The modern iteration syntax:

```cpp
for (auto& x : v) { /* ... */ }
```

Equivalent to:

```cpp
{
    auto __it = std::begin(v);
    auto __end = std::end(v);
    for (; __it != __end; ++__it) {
        auto& x = *__it;
        /* ... */
    }
}
```

Range-for works on:
- STL containers.
- C-style arrays (with the size in type).
- Anything with `begin()` and `end()`.
- C++20 ranges (much more flexible).

## C++20 ranges

A new layer that subsumes iterator pairs:

```cpp
#include <ranges>

std::vector<int> v{1, 2, 3, 4, 5};

// View: filter + transform, lazily
auto evens_doubled = v
    | std::views::filter([](int x) { return x % 2 == 0; })
    | std::views::transform([](int x) { return x * 2; });

for (int x : evens_doubled) {
    std::cout << x;
}
// Output: 4 8
```

Algorithms now also accept ranges directly:

```cpp
std::ranges::sort(v);                // no .begin()/.end()
std::ranges::find(v, 5);
```

Detailed more in chapter 6.5. The short version: prefer the ranges form for readability.

## Pitfalls

### 1. Dereferencing `end()`

```cpp
auto it = v.end();
*it;             // UB — end() doesn't point to a valid element
```

Always check `it != v.end()` before dereferencing.

### 2. Invalidated iterators

```cpp
std::vector<int> v{1, 2, 3};
auto it = v.begin();
v.push_back(4);   // may realloc; it is invalid
*it = 5;          // UB
```

Refer to container invalidation rules (chapter 5.1).

### 3. Off-by-one in algorithms

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
std::sort(v.begin(), v.end() - 1);    // ← excludes last element from sort
```

`end()` is one past the last. Make sure you mean what you wrote.

### 4. Modifying container during iteration

```cpp
for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it < 0) v.erase(it);      // UB — it is invalidated
}
```

For erase-while-iterating, use `it = v.erase(it)` and don't increment in the erase branch. Or use `std::erase_if`.

### 5. Comparing iterators from different containers

```cpp
std::vector<int> v1, v2;
auto it1 = v1.begin();
auto it2 = v2.begin();
it1 == it2;       // UB
```

Iterators are only comparable within the same range.

## Quick reference

| Operation | Available on |
|---|---|
| `++it`, `*it`, `it == jt`, `it != jt` | All iterators |
| `it->member` | Most non-output iterators |
| `--it` | Bidirectional+ |
| `it + n`, `it - n`, `it[n]`, `it1 - it2`, `<` | Random access+ |
| `std::distance(it1, it2)` | Any iterators (O(1) for random access, O(n) otherwise) |
| `std::advance(it, n)` | Any iterators (O(n) without random access) |
| `std::next(it)`, `std::prev(it)` | Generic forward/backward step |

Next: algorithms.
