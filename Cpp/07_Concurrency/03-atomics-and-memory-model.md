# 7.3 — Atomics and the Memory Model

> `std::atomic<T>` is the low-level concurrency primitive: lock-free single-variable operations with explicit memory ordering. Underneath, it sits on the C++ memory model — a formal contract about what reads/writes can see. Most code uses defaults; understand them in case you tune.

## `std::atomic<T>`

```cpp
#include <atomic>

std::atomic<int> counter{0};

counter.fetch_add(1);       // atomic ++ — returns old value
++counter;                  // also atomic (operator overload)
int x = counter.load();     // atomic read
counter.store(100);         // atomic write

// CAS
int expected = 5;
if (counter.compare_exchange_strong(expected, 10)) {
    // succeeded — was 5, now 10
} else {
    // failed — expected now holds actual value
}
```

Properties:
- Reads / writes happen as one indivisible operation.
- No torn reads (you never see half-updated state).
- Provides visibility guarantees (with default `memory_order_seq_cst`).

### What types can be atomic

```cpp
std::atomic<int>           ✓ trivial
std::atomic<bool>          ✓
std::atomic<T*>            ✓
std::atomic<std::shared_ptr<T>>  ✓ (C++20)
std::atomic<struct{int x, y;}>    ✓ if trivially-copyable
std::atomic<std::string>   ✗ (not trivially-copyable)
```

For non-trivial types, use a mutex.

### Is it lock-free?

```cpp
std::atomic<T> a;
bool lf = a.is_lock_free();          // runtime check
static_assert(std::atomic<int>::is_always_lock_free);
```

On modern hardware, `atomic<int>` / `atomic<void*>` / etc. are lock-free. Larger types may use internal locks (silently making `atomic<BigStruct>` no faster than a mutex).

## CAS — compare-and-swap

```cpp
bool compare_exchange_strong(T& expected, T desired,
                             std::memory_order success,
                             std::memory_order failure);
```

Semantics: if `*this == expected`, set to `desired` and return `true`. Otherwise, set `expected = *this` and return `false`.

Used for **lock-free updates**:

```cpp
std::atomic<int> total{0};

int add_capped(int delta, int cap) {
    int current = total.load();
    while (true) {
        if (current + delta > cap) return -1;
        if (total.compare_exchange_weak(current, current + delta)) {
            return current + delta;
        }
        // CAS failed — current is updated; retry
    }
}
```

`compare_exchange_weak` may fail spuriously (on some architectures); slightly faster in loops than `_strong`. Use `_strong` for one-shot checks; `_weak` in loops.

### `fetch_add`, `fetch_sub`, `fetch_or`, `fetch_and`, `fetch_xor`

For integer atomics:

```cpp
std::atomic<int> a{0};
int old = a.fetch_add(5);   // returns 0; a is now 5
```

These return the **previous** value. Useful for unique-ID generation, counters, flags.

## Memory ordering

The hard part. By default, atomic operations use `std::memory_order_seq_cst` (sequentially consistent) — slowest but most intuitive.

Six orderings (relevant for tuning):

| Order | Semantics |
|---|---|
| `memory_order_relaxed` | Atomicity only. No ordering relative to other ops. |
| `memory_order_consume` | Order dependent reads (deprecated — most compilers use `acquire`). |
| `memory_order_acquire` | This load + later ops form a happens-before relationship; no reordering down. |
| `memory_order_release` | Earlier ops + this store happen-before observers; no reordering up. |
| `memory_order_acq_rel` | Both — for RMW (read-modify-write). |
| `memory_order_seq_cst` | Global total ordering. Default. |

### Acquire / release — the workhorses

The most common non-default pattern:

```cpp
std::atomic<bool> ready{false};
int data;

// Producer
data = compute();
ready.store(true, std::memory_order_release);

// Consumer
while (!ready.load(std::memory_order_acquire)) { /* spin */ }
use(data);
```

Acquire/release establishes the happens-before edge: writes before `release` are visible after `acquire`. Faster than `seq_cst` on some architectures (esp. ARM).

### Relaxed — atomicity only

```cpp
std::atomic<int> counter{0};
counter.fetch_add(1, std::memory_order_relaxed);
```

Use for pure counters where the count's relationship to other state doesn't matter (statistics, telemetry). Fastest.

**Don't use `relaxed` for synchronization** — it doesn't establish ordering.

### `seq_cst` — when in doubt

The default and the most expensive. Provides global total ordering of all `seq_cst` operations. Easiest to reason about. **Default to it** unless profiling shows it matters.

## The C++ memory model

Without synchronization, the compiler and CPU may reorder reads / writes:

```cpp
// Code:
x = 1;
y = 2;

// Compiler / CPU may execute:
y = 2;
x = 1;
// (if no synchronization establishes order)
```

This is fine in a single thread. Across threads, you need atomics (or mutexes) to establish ordering.

### Happens-before

The fundamental relation: if action A **happens-before** B, then A's effects are visible to B.

Established by:
- Within a thread: program order.
- Mutex unlock → subsequent lock on same mutex.
- Atomic release → subsequent atomic acquire on same atomic.
- `std::thread` start → first action of new thread.
- `std::thread::join` returns → all actions of joined thread are visible.

Without one of these, no ordering guarantee.

## Atomic shared_ptr (C++20)

```cpp
std::atomic<std::shared_ptr<Widget>> p;

// Atomic update
auto new_widget = std::make_shared<Widget>();
p.store(new_widget);

// Atomic read
auto current = p.load();
if (current) current->use();
```

Concurrent updates to a shared pointer without external locks. Useful for "current config" or "current state" pointers.

## Lock-free patterns

### Spinlock

```cpp
class Spinlock {
    std::atomic_flag flag{};
public:
    void lock() {
        while (flag.test_and_set(std::memory_order_acquire)) {
            // spin
        }
    }
    void unlock() { flag.clear(std::memory_order_release); }
};
```

`std::atomic_flag` is the most-primitive — only `test_and_set` and `clear`. Lock-free guaranteed on all platforms.

Use when:
- Critical section is **very short** (a few instructions).
- Contention is **rare**.

Otherwise, a normal mutex is better. Spinlocks waste CPU when contended.

### Lock-free counter

```cpp
std::atomic<int> count{0};

void increment() { count.fetch_add(1, std::memory_order_relaxed); }
int get() { return count.load(std::memory_order_relaxed); }
```

Fast, simple. For pure counters.

### Lock-free queue (briefly)

Building a correct lock-free queue is famously hard — see Michael & Scott's papers. For most code, use a mutex-protected `std::queue` or a battle-tested library (Folly, TBB, MoodyCamel).

## Memory ordering example

A classic exam question:

```cpp
std::atomic<int> x{0}, y{0};

// Thread 1
x.store(1, std::memory_order_relaxed);
int r1 = y.load(std::memory_order_relaxed);

// Thread 2
y.store(1, std::memory_order_relaxed);
int r2 = x.load(std::memory_order_relaxed);
```

After both run, what are the possible `(r1, r2)`?

With `relaxed`: `(0, 0)` is possible! The CPU can buffer writes and reorder reads. The two threads see different orders.

With `seq_cst`: `(0, 0)` is impossible — one of the stores must precede globally.

This is why `relaxed` is dangerous: it provides atomicity but not ordering.

## Cache line / false sharing

Even atomic ops aren't free — they bounce cache lines between cores:

```cpp
struct Counters {
    std::atomic<int> a;
    std::atomic<int> b;   // probably in same cache line as a
};

// Thread 1 only touches a; Thread 2 only touches b
// But the cache line bounces — false sharing
```

Fix: pad to cache line size (typically 64 bytes):

```cpp
struct Counters {
    std::atomic<int> a;
    char pad1[64 - sizeof(int)];
    std::atomic<int> b;
    char pad2[64 - sizeof(int)];
};

// Or C++17:
alignas(std::hardware_destructive_interference_size) std::atomic<int> a;
alignas(std::hardware_destructive_interference_size) std::atomic<int> b;
```

`std::hardware_destructive_interference_size` is typically 64 (cache line).

## Pitfalls

### 1. `volatile` is NOT for threading

`volatile` is for memory-mapped I/O. It doesn't provide atomicity or memory ordering. Use `std::atomic`.

### 2. Compound `atomic` operations

```cpp
std::atomic<int> x{0};
if (x == 0) {     // ← race — x can change between this read and the next
    x = 1;
}

// Use CAS instead:
int expected = 0;
x.compare_exchange_strong(expected, 1);
```

### 3. Mixed atomic / non-atomic access

```cpp
std::atomic<int> a{0};
int* raw = reinterpret_cast<int*>(&a);
*raw = 5;     // ← non-atomic access — UB
```

Never bypass the atomic API.

### 4. `relaxed` for synchronization

```cpp
ready.store(true, std::memory_order_relaxed);
// data writes might not be visible yet
```

Use acquire/release or seq_cst for synchronization. `relaxed` only for unsynchronized counts.

### 5. Memory order on individual ops

```cpp
a.fetch_add(1, std::memory_order_relaxed);    // atomic op with relaxed order
a += 1;                                        // same atomic op with default seq_cst
```

The default is the slowest. Be deliberate when you specify a relaxed order.

## When to use atomics

- **Always**: simple counters/flags accessed by multiple threads.
- **Often**: lock-free single-pointer updates (cache, config).
- **Sometimes**: lock-free data structures (use proven implementations).
- **Rarely**: replace mutexes for short critical sections (spinlocks).

When in doubt, use a mutex. It's easier to reason about.

## Summary

| Tool | Use |
|---|---|
| `std::atomic<int>` etc. | Lock-free single-variable ops |
| `fetch_add`, `fetch_or` | Atomic RMW |
| `compare_exchange_strong/weak` | CAS |
| `std::memory_order_seq_cst` | Default; safest |
| `std::memory_order_acquire/release` | Faster sync; pair properly |
| `std::memory_order_relaxed` | Atomicity only; no sync |
| `std::atomic_flag` | Primitive flag for spinlocks |
| `alignas(...)` | Avoid false sharing |
| `std::atomic<shared_ptr>` | C++20 atomic pointer swap |

Next: futures, promises, async.
