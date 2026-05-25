# 8.1 — Performance Idioms: RVO, NRVO, Copy Elision

> Modern C++ relies on the compiler eliminating most copies. Understanding the rules (and when they break) is the difference between "elegant returning value" and "expensive copying everywhere." This chapter covers the optimizations and how to write code that triggers them.

## RVO — Return Value Optimization

When a function returns a temporary, the compiler **constructs it directly in the caller's space** — no copy, no move:

```cpp
struct Widget {
    int data[100];
    Widget() = default;
    Widget(const Widget&) { std::cout << "copy\n"; }
    Widget(Widget&&) { std::cout << "move\n"; }
};

Widget make() {
    return Widget{};         // RVO — constructed directly in caller
}

auto w = make();             // no "copy" or "move" printed
```

The returned `Widget{}` is constructed in `w`'s storage. Zero overhead.

## NRVO — Named Return Value Optimization

Same idea, but for named locals:

```cpp
Widget make() {
    Widget w;        // NRVO can place w directly in caller's space
    w.configure();
    return w;        // no copy
}
```

NRVO requires the compiler to identify a single named return — multiple return paths with different locals break it:

```cpp
Widget make_complex(bool cond) {
    if (cond) {
        Widget a;
        return a;    // NRVO for a — but only if this is the only return
    } else {
        Widget b;
        return b;    // can't NRVO both
    }
    // → at least one of these moves instead of NRVOing
}
```

## C++17 mandatory copy elision

For prvalues (right-hand-side temporaries), elision is **required** since C++17:

```cpp
struct NoCopy {
    NoCopy() = default;
    NoCopy(const NoCopy&) = delete;
    NoCopy(NoCopy&&) = delete;
};

NoCopy make() { return NoCopy{}; }    // OK in C++17 — no copy/move needed
auto x = make();                        // OK
```

You can now return non-movable types by value. Big deal for lock guards, scope guards, etc.

For named values (NRVO), elision is still **optional** (compiler-dependent), but most compilers do it.

## `return std::move(x)` — almost always wrong

```cpp
Widget make() {
    Widget w;
    return std::move(w);    // ← PREVENTS NRVO; forces a move
}
```

`std::move` casts to rvalue ref, which prevents the compiler from doing NRVO. You end up with an explicit move where you could have had elision (zero cost).

**Rule**: just `return w;`. The compiler will elide if it can, move if not.

The one exception: if the local is being returned as a base reference or something where the move is essential — almost never relevant in practice.

## Inputs and copy elision

When passing by value, the parameter is constructed in place:

```cpp
void process(Widget w);            // w is the local in process

process(Widget{});                 // C++17: no copy/move; w is constructed in place
process(make());                   // same — make() returns directly into w's storage
```

## Move semantics as a fallback

When elision can't happen, move semantics kick in:

```cpp
std::vector<int> v;
v = make_vec();    // assignment — RVO fills a temporary; then move-assign
```

For `std::vector`, move is cheap (pointer swap), so this is still O(1).

## Sink parameters — by value or rvalue ref

When a function will keep the argument:

```cpp
class Manager {
    std::vector<Widget> widgets_;
public:
    void add(Widget w) {                // sink — takes by value
        widgets_.push_back(std::move(w));
    }
};

Widget local;
manager.add(local);              // copy → local copy → move into vector
manager.add(std::move(local));   // move → param → move into vector
manager.add(Widget{});           // construct in place → move into vector (RVO)
```

The "by value" pattern handles both lvalue (copy then move) and rvalue (move then move). Total cost: never more than one extra move.

Alternative: two overloads:

```cpp
void add(const Widget& w) { widgets_.push_back(w); }      // copy
void add(Widget&& w) { widgets_.push_back(std::move(w)); } // move
```

Faster for the lvalue case (no extra move) but more code. **Choose pass-by-value** unless profiling shows the extra move is costly.

## `emplace_back` vs `push_back`

```cpp
v.push_back(Widget(a, b, c));     // construct + move (or copy)
v.emplace_back(a, b, c);          // construct in place
```

`emplace_back` forwards the args to `Widget`'s constructor inside the vector's storage. Skips a temporary. Usually equivalent in performance with elision; sometimes slightly better.

**Default to `emplace_back` for new constructions**; `push_back` is fine when you already have a value.

## Loop optimizations

Compilers know:
- **Loop hoisting**: invariants moved outside the loop.
- **Vectorization (SIMD)**: simple loops over `vector<int>` can autovectorize.
- **Unrolling**: repeating the body N times to amortize loop overhead.
- **Inlining**: function calls within hot loops disappear.

Help the compiler:
- Keep loop bodies simple.
- Use `restrict`-like idioms (no aliasing) where possible.
- Use `const`-qualified inputs.
- Profile-guided optimization (PGO).

## Cache-friendly code

Modern CPUs are memory-bound on most workloads. **Cache friendliness** often matters more than algorithmic complexity at small scales:

```cpp
// Iterate row-major
std::vector<std::vector<int>> grid(n, std::vector<int>(n));
for (int i = 0; i < n; ++i)
    for (int j = 0; j < n; ++j)
        grid[i][j];          // cache hit on each row

// Column-major iteration over the same — cache miss
for (int j = 0; j < n; ++j)
    for (int i = 0; i < n; ++i)
        grid[i][j];          // jumps across rows
```

For dense matrices: prefer linear memory (`std::vector<int>` indexed as `data[i*n + j]`) over `vector<vector<int>>` (pointers, fragmentation).

## Small Buffer Optimization (SBO)

Many STL types (most `std::string` implementations, `std::function`) have SBO: small values are stored inline, large ones on the heap.

```cpp
std::string s = "hi";        // inline storage; no heap allocation
std::string s2 = "long string " + std::to_string(very_long);  // heap
```

You don't typically control SBO directly, but knowing it exists helps you reason about why a short string doesn't allocate.

## Avoid premature pessimization

Some "performance" patterns hurt more than help:

1. **`std::move` of trivially-copyable types** — pointless. `std::move(int)` is no faster than copying.

2. **Pass-by-const-ref of `int`** — slower (indirection) than pass-by-value.

3. **Manual `std::vector<int>::reserve` for tiny vectors** — overhead of the call exceeds savings.

4. **Sprintf when you have `format`** — comparable speeds; `format` is type-safe.

5. **Hand-rolled `for` loops vs `std::*algorithm`** — algorithms can be faster (vectorization, parallel STL).

Profile first; optimize the hotspot.

## Profiling

Tools:
- **`perf` on Linux** — sample-based CPU profiling.
- **Instruments on macOS** — same.
- **VTune on Intel** — detailed.
- **`gprof`** — old but works.
- **Google Benchmark** — microbenchmarking framework.
- **Tracy** — frame profiler.

Profile before optimizing. The hot spot is rarely where you expect.

### Microbenchmarks with Google Benchmark

```cpp
#include <benchmark/benchmark.h>

static void BM_my_func(benchmark::State& state) {
    std::vector<int> v(state.range(0), 5);
    for (auto _ : state) {
        auto result = std::accumulate(v.begin(), v.end(), 0);
        benchmark::DoNotOptimize(result);
    }
}
BENCHMARK(BM_my_func)->Range(1024, 1<<20);
BENCHMARK_MAIN();
```

Output: timing per `state.range(0)`.

## Compile-time vs runtime

`constexpr` shifts work to compile time:

```cpp
constexpr int square(int x) { return x * x; }
constexpr int n = square(5);        // 25 — computed at compile time

// At runtime: zero cost
```

For trigonometric tables, lookup tables, precomputed constants — `constexpr` is the modern way (replacing macros and pre-build steps).

## Inlining

The compiler decides what to inline:
- Small functions: usually inlined.
- Large functions: usually not.
- `inline` keyword: a hint, but mostly about linker dedup (chapter 1.5).
- `__attribute__((always_inline))` (GCC/Clang): force.
- `[[gnu::always_inline]]` (C++17 attribute syntax): force.

Inlining lets the compiler do further optimization (constant folding, dead code elimination, register allocation). Hot small functions benefit most.

## Common pitfalls

### 1. Returning by reference from a temporary

```cpp
const std::string& bad() { return std::string{"hi"}; }   // ← dangling
```

Lifetime ends; reference is dangling. Return by value.

### 2. Excessive `std::string` allocations

```cpp
std::string s;
for (int i = 0; i < N; ++i) s += "x";    // grows incrementally; ~log(N) reallocs
```

Better:

```cpp
std::string s;
s.reserve(N);    // single allocation
for (int i = 0; i < N; ++i) s += "x";
```

### 3. Returning `auto` strips ref

```cpp
auto get_data() { return cache.data; }   // ← copies!
auto& get_data() { return cache.data; }  // returns ref
```

### 4. Iterator invalidation in hot loops

```cpp
for (auto& x : v) {
    if (x < 0) v.erase(/* ... */);    // ← may invalidate; UB
}
```

Use `erase`-`remove`-`if` or build a new vector.

### 5. Premature lock-free

Lock-free code is harder to write correctly. Try a mutex; profile; if it's the bottleneck, **then** consider lock-free.

## Quick reference

| Optimization | What |
|---|---|
| RVO / NRVO | Compiler builds return value in caller's space |
| Mandatory copy elision (C++17) | Required for prvalues |
| Move semantics | Pointer/state transfer when elision can't apply |
| `emplace_back` | Construct in place; skip temporary |
| Sink by value | Versatile parameter for "I'll keep this" |
| Reserve before fill | Avoid growth reallocations |
| `constexpr` | Compile-time computation |
| Cache-friendly memory | Linear over fragmented |
| Profile-guided | Measure before optimizing |

Next: memory and allocators.
