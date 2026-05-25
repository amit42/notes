# 7.5 — Parallel STL and Coroutines

> Two C++17+/C++20 features for higher-level concurrency: **parallel STL algorithms** (C++17) for data-parallel operations, and **coroutines** (C++20) for structured async. Both reduce the boilerplate of writing concurrent code — when applied correctly.

## Parallel STL — C++17

Most STL algorithms accept an `execution policy`:

```cpp
#include <execution>
#include <algorithm>

std::vector<int> v = /* ... */;

std::sort(std::execution::seq, v.begin(), v.end());       // sequential (default)
std::sort(std::execution::par, v.begin(), v.end());       // parallel
std::sort(std::execution::par_unseq, v.begin(), v.end()); // parallel + vectorized
std::sort(std::execution::unseq, v.begin(), v.end());     // vectorized (C++20)

std::transform(std::execution::par, v.begin(), v.end(), dst.begin(), f);
std::reduce(std::execution::par, v.begin(), v.end(), 0);
std::for_each(std::execution::par, v.begin(), v.end(), f);
```

### Policies

| Policy | Semantics |
|---|---|
| `seq` | Sequential — same as no policy |
| `par` | Threads — element operations may run on different threads, but each operation runs sequentially |
| `par_unseq` | Threads + SIMD — operations may be interleaved within a thread (no thread synchronization within element) |
| `unseq` (C++20) | SIMD only — same thread, vectorized |

### Function requirements

For parallel algorithms, the function/predicate must be **thread-safe**:

- No shared mutable state without synchronization.
- No throwing exceptions (in `par_unseq` / `unseq`; if you throw, `std::terminate`).
- No vectorization-unfriendly operations (in `_unseq`: no mutex, no I/O).

```cpp
// Safe — purely functional
std::transform(std::execution::par, v.begin(), v.end(), v.begin(),
               [](int x) { return x * 2; });

// Unsafe — shared mutable state
std::vector<int> shared;
std::for_each(std::execution::par, v.begin(), v.end(),
              [&](int x) { shared.push_back(x); });   // ← race
```

### Reduce — parallel-friendly accumulate

```cpp
int sum = std::reduce(std::execution::par, v.begin(), v.end(), 0);
```

`std::reduce` (C++17) is like `std::accumulate` but **may parallelize**. Requirement: the operation is **associative** and **commutative** (default `+` is both).

For non-commutative operations, use `std::reduce` only when order doesn't matter, or stick to `std::accumulate`.

### When parallel STL helps

- Large data (millions of elements).
- Pure operations (no shared state).
- Element work is non-trivial (a few microseconds at least).

For small data or trivial operations, the threading overhead dominates and parallel is slower than sequential. **Profile.**

### Implementation availability

- MSVC: full parallel STL since 2017.
- libstdc++ (GCC): requires Intel TBB at link time.
- libc++ (Clang): partial.

Check your build setup. Some projects don't compile with `std::execution::par` simply because TBB isn't linked.

## Coroutines (C++20)

Coroutines let you write asynchronous / suspendable code as if it's synchronous:

```cpp
#include <coroutine>

generator<int> count_up_to(int n) {
    for (int i = 0; i < n; ++i) {
        co_yield i;       // pauses; returns i; resumes when needed
    }
}

for (int x : count_up_to(5)) {
    std::cout << x;      // 0 1 2 3 4
}
```

Three new keywords:
- `co_yield expr` — produce a value; suspend.
- `co_await expr` — wait for an async value; suspend.
- `co_return [expr]` — finish.

### What makes a function a coroutine

Any function that uses `co_yield`, `co_await`, or `co_return` is a coroutine. It can't be `constexpr`, `consteval`, or have a deduced return type at the same time as being a coroutine.

The return type must be a **coroutine type** — a type with specific machinery (a `promise_type`, `awaiter` types). The standard library provides almost none of this until C++23's `std::generator`.

### `std::generator` (C++23)

```cpp
#include <generator>

std::generator<int> fib() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;
        std::tie(a, b) = std::make_tuple(b, a + b);
    }
}

for (int x : fib() | std::views::take(10)) {
    std::cout << x;      // 0 1 1 2 3 5 8 13 21 34
}
```

A lazy, infinite generator. Use with ranges' `take` etc.

### Async coroutines — needs a framework

C++20 / C++23 don't ship async coroutine types. To do `co_await` on a network read, you need:

- **asio** — Boost's network library, supports coroutines.
- **libunifex** — Facebook's structured concurrency.
- **cppcoro** — older, mostly superseded.
- **C++26 `std::execution`** — proposed.

Pattern:

```cpp
asio::awaitable<std::string> fetch(asio::io_context& io, const std::string& url) {
    auto sock = asio::tcp::socket(io);
    co_await sock.async_connect(/* ... */);
    co_await asio::async_write(sock, /* request */);
    std::string response;
    co_await asio::async_read(sock, /* into response */);
    co_return response;
}

asio::co_spawn(io, fetch(io, "https://example.com"), asio::detached);
```

Reads like synchronous code; doesn't block threads.

### Why coroutines

In traditional thread-per-connection models, blocking I/O wastes a thread. Async with callbacks is ugly (callback hell). Coroutines let async code look synchronous:

```cpp
// Synchronous-looking, actually async
auto data = co_await fetch(url);
auto parsed = co_await parse(data);
co_return process(parsed);
```

No thread is blocked during the awaits. The coroutine suspends, freeing the thread to do other work, and resumes when the await completes.

### Coroutine memory

Coroutines allocate a small **coroutine frame** for their state (locals, suspension point). Usually heap-allocated. Some compilers can elide the allocation in some cases.

For hot paths with millions of coroutines, frame allocation can be measurable. The trade-off: vs threads, coroutines are still vastly cheaper.

### Lazy vs eager start

In C++20's coroutines:
- A coroutine starts when first invoked (eager) or stays suspended until first awaited (lazy). Determined by `initial_suspend()` of the coroutine type.

Most generator types are **lazy** (don't run until iterated). Most async coroutine types are **eager** (start running immediately, await for first suspension).

### Stackful vs stackless

C++ coroutines are **stackless**: they only save the variables in the coroutine itself, not the whole call stack. Calling another function from within a coroutine doesn't suspend.

To `co_await` from a nested call, the nested function must itself be a coroutine.

This is faster than stackful coroutines (e.g., goroutines) but requires more explicit coroutine usage throughout the call chain.

## Practical advice

For most C++ code as of 2026:

- **Parallel STL**: easy win for data-parallel work on large inputs. Use `std::reduce`, `std::for_each`, `std::transform`, `std::sort` with `par`.
- **Coroutines**: pick a framework if you're doing async I/O. Don't roll your own coroutine types (the protocol is intricate).
- **Threads + futures**: still the right answer for simple parallel tasks without I/O.
- **Lock-free / atomic**: only when profiled and necessary.

## Common pitfalls

### 1. Parallel STL with side effects

```cpp
std::ofstream out("log.txt");
std::for_each(std::execution::par, v.begin(), v.end(),
              [&out](int x) { out << x; });   // ← interleaved writes — undefined
```

`par` allows different elements on different threads. Stream operations on a shared stream aren't thread-safe.

### 2. `par_unseq` with mutex

```cpp
std::mutex m;
std::for_each(std::execution::par_unseq, v.begin(), v.end(),
              [&](int x) {
                  std::lock_guard l{m};   // ← prohibited under par_unseq
                  shared.push_back(x);
              });
```

`par_unseq` and `unseq` forbid synchronization primitives in the operation. Use `par` instead.

### 3. Coroutine lifetime

```cpp
std::generator<int> bad() {
    int local = 5;
    co_yield local;     // ← borrows from frame; OK
    co_yield ref_to_caller_local;     // ← needs lifetime analysis
}
```

Coroutine frames live until completion. Lifetime of values within the frame is straightforward. References to caller locals are trickier — the coroutine resumes when the caller has yielded control.

### 4. Eager-coroutine fire-and-forget

```cpp
asio::co_spawn(io, my_coroutine(), asio::detached);
```

Like detached threads — easy to lose the result, and exceptions disappear. Prefer holding a handle (with completion).

### 5. Mixing futures and coroutines

Some libraries make `std::future` `co_await`able; others don't. Pick a framework and stay within its idioms.

## Quick reference

| Feature | Use |
|---|---|
| `std::execution::par` | Parallel STL algorithms |
| `std::execution::par_unseq` | Parallel + SIMD (relaxed sync) |
| `std::reduce` | Parallel-friendly aggregate |
| `co_yield`, `co_await`, `co_return` | Coroutine keywords |
| `std::generator` (C++23) | Lazy generator |
| asio / libunifex | Async I/O framework with coroutines |
| `std::execution` (C++26 proposed) | Standard senders/receivers model |

End of Chapter 7. Next: Performance and Embedded.
