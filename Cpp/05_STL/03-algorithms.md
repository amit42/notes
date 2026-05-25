# 5.3 — Algorithms

> `<algorithm>` and `<numeric>` give you ~120 generic operations: find, sort, transform, accumulate, partition, etc. The mantra: **"no naked loops."** If you're writing a `for` loop over a container, there's almost always an algorithm that expresses the intent more clearly. This chapter covers the most-used ones and the principles for picking the right one.

## The "no naked loops" mantra

```cpp
// Naked loop — what is it doing?
std::vector<int> result;
for (size_t i = 0; i < v.size(); ++i) {
    if (v[i] > 0) result.push_back(v[i] * 2);
}

// Algorithm — intent is clearer
std::vector<int> result;
std::ranges::copy(v | std::views::filter([](int x) { return x > 0; })
                     | std::views::transform([](int x) { return x * 2; }),
                  std::back_inserter(result));
```

The algorithm version's vocabulary (`filter`, `transform`, `copy`) explicitly names the operation. The loop hides it inside body logic.

Loops are still appropriate for:
- Complex multi-pass logic that no algorithm captures.
- Side effects that don't fit `for_each`.
- Performance-critical hot paths where you've measured.

For everything else: reach for an algorithm.

## Querying

### `std::find`, `std::find_if`, `std::find_if_not`

```cpp
auto it = std::find(v.begin(), v.end(), 5);
if (it != v.end()) { /* found at position it */ }

auto it2 = std::find_if(v.begin(), v.end(), [](int x) { return x > 100; });
```

C++20 ranges form:

```cpp
auto it = std::ranges::find(v, 5);
auto it2 = std::ranges::find_if(v, [](int x) { return x > 100; });
```

### `std::count`, `std::count_if`

```cpp
auto n = std::count(v.begin(), v.end(), 5);
auto m = std::count_if(v.begin(), v.end(), [](int x) { return x > 0; });
```

### `std::all_of`, `std::any_of`, `std::none_of`

```cpp
bool all_positive = std::all_of(v.begin(), v.end(),
                                 [](int x) { return x > 0; });
bool has_negative = std::any_of(v.begin(), v.end(),
                                 [](int x) { return x < 0; });
```

### `std::min`, `std::max`, `std::minmax`

```cpp
int m = std::min(a, b);
int m = std::min({a, b, c, d});            // initializer list
auto it = std::min_element(v.begin(), v.end());
auto [min_it, max_it] = std::minmax_element(v.begin(), v.end());
```

## Modifying

### `std::copy`, `std::move`

```cpp
std::vector<int> dst(src.size());
std::copy(src.begin(), src.end(), dst.begin());

std::move(src.begin(), src.end(), dst.begin());
// src elements are moved-from (use only for moveable types)
```

For appending, combine with `back_inserter`:

```cpp
std::copy(src.begin(), src.end(), std::back_inserter(dst));
```

### `std::transform`

Map one range to another:

```cpp
std::vector<int> doubled(v.size());
std::transform(v.begin(), v.end(), doubled.begin(),
               [](int x) { return x * 2; });

// Two-input transform
std::vector<int> sums(a.size());
std::transform(a.begin(), a.end(), b.begin(), sums.begin(),
               std::plus<>{});
```

### `std::fill`, `std::generate`

```cpp
std::vector<int> v(100);
std::fill(v.begin(), v.end(), 0);             // all zeros

std::generate(v.begin(), v.end(),
              [n = 0]() mutable { return n++; });  // 0, 1, 2, ...

std::iota(v.begin(), v.end(), 0);              // simpler — 0, 1, 2, ...
```

### `std::replace`, `std::replace_if`

```cpp
std::replace(v.begin(), v.end(), 0, -1);        // replace 0 → -1
std::replace_if(v.begin(), v.end(),
                [](int x) { return x < 0; }, 0);  // negatives → 0
```

### `std::remove`, `std::remove_if`

**Quirk**: doesn't actually remove. Moves keepers to the front; returns the new logical end:

```cpp
auto new_end = std::remove(v.begin(), v.end(), 5);
v.erase(new_end, v.end());      // actually remove
```

The "erase-remove idiom." C++20 simplifies with `std::erase`:

```cpp
std::erase(v, 5);                       // C++20
std::erase_if(v, [](int x) { return x < 0; });
```

### `std::unique`

Removes consecutive duplicates (requires sorted input for global dedup):

```cpp
std::sort(v.begin(), v.end());
v.erase(std::unique(v.begin(), v.end()), v.end());
```

### `std::reverse`

```cpp
std::reverse(v.begin(), v.end());
```

### `std::rotate`

```cpp
std::rotate(v.begin(), v.begin() + 3, v.end());
// First 3 elements move to the end
```

## Sorting and ordering

### `std::sort`

```cpp
std::sort(v.begin(), v.end());                  // ascending
std::sort(v.begin(), v.end(), std::greater<>{}); // descending
std::sort(v.begin(), v.end(),
          [](const auto& a, const auto& b) { return a.priority < b.priority; });
```

Average O(n log n). Introsort (quicksort + heapsort fallback).

### `std::stable_sort`

Preserves order of equal elements. O(n log² n) worst case.

### `std::partial_sort`

Sort only the first N:

```cpp
std::partial_sort(v.begin(), v.begin() + 10, v.end());
// First 10 elements are the 10 smallest, sorted
```

### `std::nth_element`

Place the Nth smallest at position N; everything before is ≤, after is ≥, no further ordering:

```cpp
std::nth_element(v.begin(), v.begin() + 50, v.end());
// v[50] is the median; v[0..49] are ≤ it, v[51..] are ≥
```

Fast for finding "kth smallest" without full sort.

### `std::is_sorted`, `std::is_sorted_until`

```cpp
bool sorted = std::is_sorted(v.begin(), v.end());
```

## Binary search (sorted ranges)

```cpp
bool exists = std::binary_search(v.begin(), v.end(), 5);
auto lower = std::lower_bound(v.begin(), v.end(), 5);  // first ≥ 5
auto upper = std::upper_bound(v.begin(), v.end(), 5);  // first > 5
auto [lo, hi] = std::equal_range(v.begin(), v.end(), 5); // range of 5s
```

All O(log n) on random-access iterators.

## Numeric

### `std::accumulate`

```cpp
#include <numeric>
int total = std::accumulate(v.begin(), v.end(), 0);     // sum

double product = std::accumulate(v.begin(), v.end(), 1.0, std::multiplies<>{});
```

### `std::reduce` (C++17) — parallel-friendly

Like `accumulate` but **may parallelize**:

```cpp
int total = std::reduce(std::execution::par, v.begin(), v.end(), 0);
```

Requires associative + commutative operation (default is `+`).

### `std::partial_sum` / `std::inclusive_scan` / `std::exclusive_scan`

Running sums:

```cpp
std::vector<int> v{1, 2, 3, 4};
std::vector<int> result(v.size());
std::partial_sum(v.begin(), v.end(), result.begin());
// result = {1, 3, 6, 10}
```

`inclusive_scan` is the C++17 generalized (parallel-friendly) version. `exclusive_scan` shifts by one (first element is the init value).

### `std::adjacent_difference`

```cpp
std::vector<int> v{1, 3, 6, 10};
std::vector<int> diffs(v.size());
std::adjacent_difference(v.begin(), v.end(), diffs.begin());
// diffs = {1, 2, 3, 4}  (each is current - previous)
```

### `std::inner_product`

```cpp
int dot = std::inner_product(a.begin(), a.end(), b.begin(), 0);
// sum of a[i] * b[i]
```

### `std::iota`

Fill with sequential values:

```cpp
std::vector<int> v(10);
std::iota(v.begin(), v.end(), 0);     // 0, 1, 2, ..., 9
```

## Partitioning

```cpp
auto pivot = std::partition(v.begin(), v.end(),
                            [](int x) { return x > 0; });
// All positives before pivot; all non-positives after.
// Order of equal elements not preserved.

auto pivot2 = std::stable_partition(...);
```

Useful for divide-and-conquer.

## Heap operations (priority queue helpers)

```cpp
std::vector<int> v{3, 1, 4, 1, 5, 9, 2, 6};
std::make_heap(v.begin(), v.end());     // re-arrange into max-heap

v.push_back(7);
std::push_heap(v.begin(), v.end());

std::pop_heap(v.begin(), v.end());      // largest → end
v.pop_back();                            // remove it
```

`std::priority_queue` internally uses these.

## Set operations (requires sorted ranges)

```cpp
std::set_union(a.begin(), a.end(), b.begin(), b.end(),
               std::back_inserter(result));
std::set_intersection(...);
std::set_difference(...);
std::set_symmetric_difference(...);
```

Operate on sorted ranges, output to an iterator. Fast (linear) versus the set-typed versions.

## Parallel algorithms (C++17)

Many algorithms accept an `execution policy`:

```cpp
#include <execution>

std::sort(std::execution::par, v.begin(), v.end());
std::for_each(std::execution::par_unseq, v.begin(), v.end(), f);
std::transform(std::execution::par, src.begin(), src.end(), dst.begin(), f);
```

Policies:
- `std::execution::seq` — sequential (default).
- `std::execution::par` — parallel.
- `std::execution::par_unseq` — parallel + vectorized (relaxed: no thread synchronization within element).
- `std::execution::unseq` (C++20) — vectorized but not threaded.

**Caveats**:
- Your operation must be thread-safe (no shared mutable state in lambdas without sync).
- Profile — for small inputs, sequential is faster.

## C++20 ranges versions

All algorithms have `std::ranges::` equivalents that take a range directly:

```cpp
std::ranges::sort(v);                    // no .begin()/.end()
std::ranges::find(v, 5);
std::ranges::any_of(v, predicate);
```

Plus **projections** — extract a key for the operation:

```cpp
struct Person { std::string name; int age; };
std::vector<Person> people = /* ... */;

std::ranges::sort(people, std::less<>{}, &Person::age);
// Sort by age (the projection)
```

The projection replaces the awkward "comparator on extracted key" idiom.

## Pitfalls

### 1. `remove` doesn't remove

Always pair with `erase`. C++20: prefer `std::erase` / `std::erase_if`.

### 2. Algorithms returning iterators

Most algorithms return iterators (often to results). Check vs `end()`:

```cpp
auto it = std::find(v.begin(), v.end(), 5);
if (it == v.end()) {
    // not found
}
```

### 3. Wrong iterator category

```cpp
std::sort(myList.begin(), myList.end());    // ← compile error: list iterators not random access
```

`std::list` has its own `.sort()` method. STL algorithms requiring random access don't work on lists.

### 4. Modifying during a query algorithm

```cpp
std::for_each(v.begin(), v.end(), [&](int& x) {
    if (x < 0) v.push_back(-x);   // ← UB — invalidates iterators
});
```

Never modify the container being iterated.

### 5. Lambdas without captures

```cpp
std::transform(v.begin(), v.end(), v.begin(), [](int x) { return x * factor; });
// ← factor isn't captured! Compile error.
std::transform(v.begin(), v.end(), v.begin(), [factor](int x) { return x * factor; });
```

## Quick reference

| Operation | Algorithm |
|---|---|
| Search for value | `find`, `find_if` |
| Count | `count`, `count_if` |
| Check predicate | `all_of`, `any_of`, `none_of` |
| Min/max | `min`, `max`, `minmax_element` |
| Copy/move | `copy`, `move` |
| Map | `transform` |
| Aggregate | `accumulate`, `reduce` |
| Filter (then erase) | `remove_if` + `erase`, or `erase_if` |
| Dedup adjacent | `unique` + `erase` |
| Sort | `sort`, `stable_sort`, `partial_sort`, `nth_element` |
| Binary search (sorted) | `binary_search`, `lower_bound`, `upper_bound` |
| Heap | `make_heap`, `push_heap`, `pop_heap` |
| Set ops (sorted) | `set_union`, `set_intersection`, ... |
| Parallel | execution policy on most algorithms |
| Range form | `std::ranges::algorithm(v, ...)` |

Next: strings.
