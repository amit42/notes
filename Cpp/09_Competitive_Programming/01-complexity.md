# 9.1 — Complexity Analysis

> The bedrock of algorithmic problem-solving. Knowing how an algorithm scales tells you whether it'll finish in the time limit (or this decade). Big-O captures the asymptotic behavior; in competitive programming, you also need to estimate **constants** roughly to predict actual runtime.

## Big-O — the basics

`f(n) = O(g(n))` means: for some constants `c` and `n₀`, `f(n) ≤ c·g(n)` for all `n ≥ n₀`.

In practice: "ignoring constants and lower-order terms, `f` grows like `g`."

| Complexity | Name | Typical |
|---|---|---|
| `O(1)` | Constant | Array index, hash lookup |
| `O(log n)` | Logarithmic | Binary search, balanced tree ops |
| `O(n)` | Linear | Single pass |
| `O(n log n)` | Linearithmic | Sort, FFT |
| `O(n²)` | Quadratic | Nested loops |
| `O(n³)` | Cubic | Matrix mul, triple loops |
| `O(2ⁿ)` | Exponential | Brute-force subsets |
| `O(n!)` | Factorial | Permutations |

### Big-Omega and Big-Theta

- `Ω(g)` — lower bound: `f(n) ≥ c·g(n)` eventually.
- `Θ(g)` — both: tight bound.

In competitive code, you usually care about big-O (worst case). Average case sometimes matters.

## Rough operation budget

Most competitive judges allow ~1 second. Modern CPUs do roughly **10^8 simple operations per second**:

| n size | What fits |
|---|---|
| n ≤ 11 | O(n!) |
| n ≤ 20 | O(2^n · n) |
| n ≤ 100 | O(n^4) |
| n ≤ 500 | O(n^3) |
| n ≤ 5,000 | O(n^2 log n) |
| n ≤ 10,000 | O(n^2) |
| n ≤ 100,000 | O(n log² n) |
| n ≤ 1,000,000 | O(n log n) |
| n ≤ 10,000,000 | O(n) |
| n ≤ 10^9 | O(log n) or O(√n) |

This table is a rough estimate. Constants matter — `O(n)` with a 1000× constant may not beat `O(n log n)` with a small constant for moderate `n`.

## Amortized complexity

When some operations are expensive but average out:

```cpp
std::vector<int> v;
for (int i = 0; i < n; ++i) v.push_back(i);
// Amortized O(n) total — each push_back averages O(1)
// even though some pushes trigger O(k) reallocation
```

`push_back`:
- Most calls: O(1).
- Occasional resize: O(current size) — but happens log(n) times.
- Total cost: O(n), so amortized O(1) per call.

### Aggregate analysis

When analyzing an algorithm with mixed operations, sum the costs over the whole sequence and divide.

### Potential method

Define a potential function Φ; amortized cost = actual cost + Δ(Φ). Useful for complex data structures (e.g., splay trees, Fibonacci heaps).

## Common patterns and their complexity

### Two-pointer / sliding window — O(n)

```cpp
int subarray_sum_target(std::vector<int>& v, int target) {
    int l = 0, r = 0, sum = 0;
    while (r < v.size()) {
        sum += v[r];
        while (sum > target) sum -= v[l++];
        if (sum == target) return r - l + 1;
        ++r;
    }
    return -1;
}
```

Each element moved past `l` or `r` once. Total: O(n).

### Binary search — O(log n)

```cpp
int find(std::vector<int>& v, int target) {
    int lo = 0, hi = v.size();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (v[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return (lo < v.size() && v[lo] == target) ? lo : -1;
}
```

Halves the range each iteration.

**Use `std::lower_bound` / `std::upper_bound`** from `<algorithm>` for production code — same complexity, less error-prone.

### Divide and conquer — typically O(n log n)

Master theorem: `T(n) = aT(n/b) + f(n)`.

For merge sort: `T(n) = 2T(n/2) + n` → O(n log n).
For binary search: `T(n) = T(n/2) + 1` → O(log n).

### Greedy — varies

Often O(n log n) if sorting is needed; O(n) if not.

### Dynamic programming — varies

Time = number of states × work per state.
Space = number of states (often).

Typical:
- 1D DP: O(n) states × O(1) work = O(n).
- 1D DP with O(n) transitions: O(n²).
- 2D DP: O(n²) states × O(1) work = O(n²).
- 2D DP with O(n) transitions: O(n³).

## Space complexity

Don't forget memory. A 10^9 array of `int` is 4 GB — won't fit.

Typical budgets:
- 256 MB — most online judges.
- That's 64 million `int`, or 32 million `long long`.

`std::vector<int>(10^7)` is fine; `std::vector<int>(10^9)` isn't.

### Reducing space

- **Rolling arrays in DP**: if state only depends on previous row, use 2 rows instead of n.
- **In-place algorithms**: modify input instead of building output.
- **Bitset**: 8x denser than `vector<bool>`.

## Common pitfalls

### 1. Hidden complexity in standard ops

- `std::string + std::string` — O(n + m), copies both.
- `std::map::operator[]` — O(log n) per call.
- `std::unordered_map::find` — O(1) average, O(n) worst.
- `std::list::size` — O(n) before C++11; O(1) since.

Read the docs.

### 2. Cache effects

Two algorithms with same big-O can differ 10x in practice:

```cpp
// Row-major iteration: cache-friendly
for (int i = 0; i < n; ++i)
    for (int j = 0; j < n; ++j)
        v[i][j];

// Column-major: cache-unfriendly
for (int j = 0; j < n; ++j)
    for (int i = 0; i < n; ++i)
        v[i][j];
```

Both O(n²), but the first can be 5–10x faster due to cache lines.

### 3. Constant factors

`O(n log n)` with FFT has a much higher constant than `O(n log n)` with merge sort. For small n, simpler O(n²) can win.

Microoptimization rule: if your algorithm fits in time, ship it. If it doesn't, profile.

### 4. Recursion depth

```cpp
int fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }
fact(1000000);    // stack overflow
```

Default stack is ~1-8 MB. Iterate or use heap-allocated explicit stack.

### 5. Modular arithmetic overflow

```cpp
long long n = 1'000'000'007;
int x = (int)(n * n);    // overflow — int can't hold 10^18
```

Use `long long` (or `__int128` if compiler supports) for products.

## Quick reference

| Use case | Complexity goal |
|---|---|
| n ≤ 12 | O(n!) brute force |
| n ≤ 20 | O(2^n) — subset enumeration |
| n ≤ 100 | O(n³) — matrix-style DP |
| n ≤ 5,000 | O(n²) |
| n ≤ 10⁵ | O(n log n) |
| n ≤ 10⁶ | O(n log n) — tight |
| n ≤ 10⁷ | O(n) |
| n ≥ 10⁸ | O(log n) or O(√n) — structure-aware |

For competitive programming, **estimate complexity first**, then code.

Next: sorting, searching, data structures.
