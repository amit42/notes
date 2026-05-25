# 9.2 — Sorting, Searching, and Core Data Structures

> The bread-and-butter algorithms of competitive programming. C++'s STL provides most of what you need; this chapter is a refresher on what's available, common patterns, and the few things you'll write yourself (segment trees, Fenwick trees, union-find).

## Sorting

### `std::sort`

```cpp
std::vector<int> v = {3, 1, 4, 1, 5};
std::sort(v.begin(), v.end());                   // ascending
std::sort(v.begin(), v.end(), std::greater<>{}); // descending
std::sort(v.begin(), v.end(),
          [](int a, int b) { return a % 10 < b % 10; });
```

Introsort (quicksort + heapsort fallback). Worst-case O(n log n).

### `std::stable_sort`

Preserves order of equal elements. Use when secondary key matters.

### Sort by multiple keys

```cpp
struct Person { std::string name; int age; };
std::sort(p.begin(), p.end(),
          [](const Person& a, const Person& b) {
              return std::tie(a.name, a.age) < std::tie(b.name, b.age);
          });
```

`std::tie` packages references into a tuple; tuple comparison is lexicographic.

C++20: `std::ranges::sort(p, {}, &Person::name)` — projection picks the key.

### Custom comparators

```cpp
auto cmp = [](int a, int b) { return std::abs(a) < std::abs(b); };
std::sort(v.begin(), v.end(), cmp);
```

The comparator must define **strict weak ordering** — `<`, not `<=`.

## Binary search

### Find a value

```cpp
std::sort(v.begin(), v.end());
bool found = std::binary_search(v.begin(), v.end(), 5);
```

### Find a position

```cpp
auto it = std::lower_bound(v.begin(), v.end(), 5);  // first ≥ 5
auto it2 = std::upper_bound(v.begin(), v.end(), 5); // first > 5
auto [lo, hi] = std::equal_range(v.begin(), v.end(), 5);

int idx = it - v.begin();   // convert to index
```

`lower_bound` is the workhorse: "where would 5 go to keep the array sorted?"

### Binary search on the answer

A common competitive trick: when looking for an optimal value, binary-search the value space:

```cpp
// Find largest x such that check(x) is true
int lo = 0, hi = max_value;
while (lo < hi) {
    int mid = lo + (hi - lo + 1) / 2;
    if (check(mid)) lo = mid;
    else hi = mid - 1;
}
// answer is lo
```

Used when:
- `check` is monotone (if `x` works, all smaller `x` work too — or vice versa).
- You can compute `check` quickly.

## Core data structures

### `std::vector`

Use for: dynamic arrays, stacks, sequences. Default.

### `std::array<T, N>`

Use for: fixed-size arrays. Faster than vector when size is compile-time.

### `std::deque`

Use for: queue with random access.

### `std::stack` / `std::queue` / `std::priority_queue`

Adapter wrappers. Use:

```cpp
std::stack<int> stk;
stk.push(1); stk.top(); stk.pop();

std::queue<int> q;
q.push(1); q.front(); q.pop();

std::priority_queue<int> pq;            // max-heap
pq.push(1); pq.top(); pq.pop();

std::priority_queue<int, std::vector<int>, std::greater<>> min_pq;  // min-heap
```

### `std::set` / `std::map`

Ordered (red-black tree). O(log n).

```cpp
std::set<int> s;
s.insert(5);
auto it = s.lower_bound(3);    // ordered ops

std::map<std::string, int> m;
m["foo"] = 5;
```

### `std::unordered_set` / `std::unordered_map`

Hash-based. Average O(1), worst O(n).

```cpp
std::unordered_set<int> us;
std::unordered_map<std::string, int> um;
```

For competitive programming, `unordered_*` can degrade to O(n²) if the adversary picks hash-colliding inputs. **Use `std::set` / `std::map`** unless O(log n) is too slow.

### `std::bitset<N>`

Compile-time-sized bit array. 8x smaller than `vector<bool>`.

```cpp
std::bitset<1000> bs;
bs.set(5);
bs.flip();
int n = bs.count();
auto str = bs.to_string();
```

Operations are vectorized — `bs1 |= bs2` is fast.

Use for:
- Sieve of Eratosthenes for primes.
- Subset / set-cover problems.
- DP with O(n²) states stored as bits.

### `std::string`

Familiar but worth noting: many operations (`substr`, `find`) work well for stringy DP.

## Patterns

### Coordinate compression

When values are large but you only care about relative order:

```cpp
std::vector<int> values = /* original */;
std::vector<int> sorted_unique = values;
std::sort(sorted_unique.begin(), sorted_unique.end());
sorted_unique.erase(std::unique(sorted_unique.begin(), sorted_unique.end()),
                    sorted_unique.end());

// Map original value to compressed index
auto compress = [&](int x) {
    return std::lower_bound(sorted_unique.begin(), sorted_unique.end(), x)
           - sorted_unique.begin();
};

// Now values fit in [0, sorted_unique.size())
```

Used in: segment trees, BIT, geometric algorithms with large coordinates.

### Prefix sums

```cpp
std::vector<int> v = {3, 1, 4, 1, 5};
std::vector<int> prefix(v.size() + 1, 0);
for (int i = 0; i < v.size(); ++i)
    prefix[i + 1] = prefix[i] + v[i];

// Sum from l to r (inclusive)
int sum_lr = prefix[r + 1] - prefix[l];
```

O(n) preprocessing → O(1) range sum queries.

For 2D: 2D prefix sums.

### Difference array

For range updates with point queries:

```cpp
std::vector<int> diff(n + 1, 0);

void update(int l, int r, int val) {
    diff[l] += val;
    diff[r + 1] -= val;
}

// After all updates, compute prefix sum for actual values
int x[n];
int run = 0;
for (int i = 0; i < n; ++i) {
    run += diff[i];
    x[i] = run;
}
```

## Custom data structures you'll write

### Union-Find (DSU)

```cpp
class DSU {
    std::vector<int> parent, rank_;
public:
    DSU(int n) : parent(n), rank_(n, 0) {
        std::iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);  // path compression
    }
    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        if (rank_[px] < rank_[py]) std::swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) ++rank_[px];
        return true;
    }
};
```

O(α(n)) per operation — essentially constant. Used for:
- Kruskal's MST.
- Connected components.
- Graph queries with union/find.

### Fenwick tree (BIT)

```cpp
class BIT {
    std::vector<int> tree_;
public:
    BIT(int n) : tree_(n + 1, 0) {}
    void update(int i, int val) {
        for (++i; i < tree_.size(); i += i & -i) tree_[i] += val;
    }
    int query(int i) {  // prefix sum [0, i]
        int sum = 0;
        for (++i; i > 0; i -= i & -i) sum += tree_[i];
        return sum;
    }
    int range_sum(int l, int r) {
        return query(r) - (l ? query(l - 1) : 0);
    }
};
```

O(log n) per update or query. Smaller and simpler than segment tree; only supports invertible ops (sum, XOR).

### Segment tree

```cpp
class SegTree {
    std::vector<int> tree_;
    int n_;
public:
    SegTree(int n) : tree_(4 * n, 0), n_(n) {}
    void update(int i, int val, int node = 1, int lo = 0, int hi = -1) {
        if (hi == -1) hi = n_ - 1;
        if (lo == hi) { tree_[node] = val; return; }
        int mid = (lo + hi) / 2;
        if (i <= mid) update(i, val, 2*node, lo, mid);
        else update(i, val, 2*node+1, mid+1, hi);
        tree_[node] = tree_[2*node] + tree_[2*node+1];
    }
    int query(int l, int r, int node = 1, int lo = 0, int hi = -1) {
        if (hi == -1) hi = n_ - 1;
        if (r < lo || hi < l) return 0;
        if (l <= lo && hi <= r) return tree_[node];
        int mid = (lo + hi) / 2;
        return query(l, r, 2*node, lo, mid) + query(l, r, 2*node+1, mid+1, hi);
    }
};
```

O(log n) per operation. Supports any associative op (sum, min, max, GCD).

For competitive code: write once, paste into each contest. Variations: lazy propagation for range updates.

### Sparse table (for static RMQ)

```cpp
class SparseTable {
    std::vector<std::vector<int>> st;
public:
    SparseTable(const std::vector<int>& v) {
        int n = v.size(), log = std::__lg(n) + 1;
        st.assign(log, std::vector<int>(n));
        st[0] = v;
        for (int k = 1; k < log; ++k)
            for (int i = 0; i + (1 << k) <= n; ++i)
                st[k][i] = std::min(st[k-1][i], st[k-1][i + (1 << (k-1))]);
    }
    int query(int l, int r) {   // inclusive
        int k = std::__lg(r - l + 1);
        return std::min(st[k][l], st[k][r - (1 << k) + 1]);
    }
};
```

O(n log n) build; O(1) query for range min/max. Static — can't update.

## Common pitfalls

### 1. Iterator invalidation in algorithms

```cpp
std::vector<int> v;
auto it = v.begin();
v.push_back(1);   // may invalidate it
```

### 2. `std::map[key]` insertion

```cpp
std::map<int, int> m;
if (m[5] > 0) { /* ... */ }  // inserts m[5] = 0!
```

Use `m.find(5) != m.end() && m[5] > 0` or C++20 `m.contains(5)`.

### 3. Hash adversarial input

`unordered_map<int, int>` can be O(n²) on adversarial keys. For online judges, use `map` or seed your hash:

```cpp
struct custom_hash {
    size_t operator()(int x) const {
        x = ((x >> 16) ^ x) * 0x45d9f3b;
        x = ((x >> 16) ^ x) * 0x45d9f3b;
        x = (x >> 16) ^ x;
        return x;
    }
};
std::unordered_map<int, int, custom_hash> m;
```

### 4. Stack overflow in DFS

Deep recursion can blow the stack. Iterative DFS with explicit stack avoids it.

### 5. Wrong comparator (not strict weak ordering)

```cpp
auto bad = [](int a, int b) { return a <= b; };   // ← not strict
std::sort(v.begin(), v.end(), bad);                // UB
```

Use `<`, not `<=`.

## Quick reference

| Need | Tool |
|---|---|
| Sort | `std::sort` (intro), `std::stable_sort` |
| Sort by composite key | `std::tie` or projection (C++20) |
| Binary search | `std::lower_bound`, `std::upper_bound` |
| Sorted set/map | `std::set`, `std::map` |
| Hash set/map (with risk) | `std::unordered_*` |
| Bit array | `std::bitset` |
| Prefix sum | manual `prefix[]` |
| Difference array | range update + final prefix |
| Coordinate compression | sort+unique+`lower_bound` |
| Union-Find | DSU class |
| Range sum/update | Fenwick or Segment Tree |
| Static range min | Sparse table |

Next: graph and DP patterns.
