# 7.2 — Mutexes, Locks, and Condition Variables

> Mutual exclusion in C++ via `std::mutex` and RAII lock wrappers. Plus condition variables for signaling between threads. The standard library covers basics well; for advanced cases reach for `<atomic>` (chapter 7.3) or `<futures>` (7.4).

## `std::mutex`

```cpp
#include <mutex>

std::mutex mtx;
int shared = 0;

void increment() {
    std::lock_guard lock{mtx};   // RAII: acquires on construction, releases on destruction
    ++shared;
}
```

Don't call `.lock()` / `.unlock()` directly except in rare cases — RAII wrappers handle it safely.

### `std::lock_guard`

The simplest RAII mutex wrapper:

```cpp
std::lock_guard lock{mtx};
// critical section
// lock released here
```

- Non-copyable, non-movable.
- Always acquires immediately.
- Always releases on destruction.

### `std::unique_lock`

More flexible:

```cpp
std::unique_lock lock{mtx};
// ... critical section ...
lock.unlock();
// ... non-critical work ...
lock.lock();
// ... again ...
```

- Can unlock and re-lock manually.
- Can be transferred (movable).
- Used with `std::condition_variable::wait`.

Slightly more overhead than `lock_guard`. Use only when you need its features.

### `std::scoped_lock` (C++17) — multi-mutex

```cpp
std::scoped_lock lock{mtx1, mtx2, mtx3};
// All three locked atomically (deadlock-free).
```

`std::scoped_lock` uses a deadlock-avoidance algorithm internally — you can pass multiple mutexes in any order and it won't deadlock.

**Prefer `scoped_lock`** over `lock_guard` even for single-mutex cases in C++17+.

## Mutex types

| Mutex | When to use |
|---|---|
| `std::mutex` | Default — single owner |
| `std::recursive_mutex` | Same thread can lock multiple times (rare; usually a smell) |
| `std::timed_mutex` | Supports `try_lock_for` / `try_lock_until` |
| `std::recursive_timed_mutex` | Both |
| `std::shared_mutex` | Reader-writer; many readers OR one writer |
| `std::shared_timed_mutex` | Above + timeouts |

### `std::shared_mutex` (C++17) — reader-writer

```cpp
#include <shared_mutex>

std::shared_mutex rw;

Value read(Key k) {
    std::shared_lock lock{rw};       // readers — many can share
    return map_.at(k);
}

void write(Key k, Value v) {
    std::unique_lock lock{rw};       // writer — exclusive
    map_[k] = v;
}
```

For read-heavy workloads. Slower than `std::mutex` under contention but lets readers proceed in parallel.

## Condition variables

For "wait until something is true":

```cpp
#include <condition_variable>

std::mutex mtx;
std::condition_variable cv;
std::queue<int> q;

void producer() {
    {
        std::lock_guard lock{mtx};
        q.push(42);
    }
    cv.notify_one();
}

void consumer() {
    std::unique_lock lock{mtx};
    cv.wait(lock, [&] { return !q.empty(); });
    int x = q.front(); q.pop();
    lock.unlock();
    process(x);
}
```

The protocol:
- Hold the lock; check the predicate.
- If not met: `wait(lock, pred)` releases lock and sleeps.
- When notified, reacquires lock and re-checks predicate (handles spurious wakeups).

### `notify_one` vs `notify_all`

- `notify_one()` — wakes one waiter (arbitrary).
- `notify_all()` — wakes all waiters.

Use `notify_all` when multiple waiters wait on **different** predicates over the same condition; use `notify_one` when any waiter can proceed.

### `wait_for`, `wait_until`

```cpp
auto status = cv.wait_for(lock, std::chrono::seconds(1),
                          [&] { return !q.empty(); });
if (status) {
    // condition met
} else {
    // timeout
}
```

## `std::call_once`

For one-time initialization:

```cpp
#include <mutex>

std::once_flag init_flag;
Config* config = nullptr;

Config* get_config() {
    std::call_once(init_flag, [] {
        config = new Config(load_from_file());
    });
    return config;
}
```

Guaranteed to run the function exactly once across all threads. Even cleaner: a static local (Meyers singleton):

```cpp
Config& get_config() {
    static Config c{load_from_file()};   // C++11 thread-safe
    return c;
}
```

C++11 made function-local statics thread-safe. Prefer this when you can.

## `std::latch` and `std::barrier` (C++20)

### `std::latch` — countdown to zero

```cpp
#include <latch>

std::latch ready{3};       // wait for 3 events

// Workers
for (int i = 0; i < 3; ++i) {
    threads.emplace_back([&] {
        // ... do prep ...
        ready.count_down();   // notify
    });
}
ready.wait();               // main waits until count reaches 0
```

One-shot. Once it hits zero, can't be reused.

### `std::barrier` — reusable rendezvous

```cpp
#include <barrier>

std::barrier sync{4, [] {
    // optional completion: runs when all 4 arrive
}};

// Workers
for (int i = 0; i < 4; ++i) {
    threads.emplace_back([&] {
        do_phase_1();
        sync.arrive_and_wait();    // all wait until 4 arrive
        do_phase_2();
        sync.arrive_and_wait();    // and again
    });
}
```

Resets after each cycle. Used for phased parallel computations.

## `std::semaphore` (C++20)

A counting permit:

```cpp
#include <semaphore>

std::counting_semaphore<10> sem{5};   // max 10, initial 5 permits

sem.acquire();         // decrement (block if 0)
// ... use resource ...
sem.release();         // increment

std::binary_semaphore bs{0};    // 0 or 1 — equivalent to a "signal"
bs.acquire();          // waits
// other thread:
bs.release();
```

Useful for:
- Limiting concurrency (max N parallel ops).
- Resource pools.
- Signaling.

## Lock-free hints

For hot paths, lock-based synchronization can be a bottleneck. Alternatives:
- **Atomics** for single-variable updates (chapter 7.3).
- **Lock-free data structures** (research-grade; tricky).
- **Per-thread state** with periodic aggregation.

Profile before reaching for lock-free.

## Common pitfalls

### 1. Forgetting to lock

```cpp
void increment() {
    ++shared;        // ← race condition without lock
}
```

Trivial bug, easy to introduce. Compile-time tools (TSan) catch some at runtime.

### 2. Holding a lock through a callback

```cpp
std::lock_guard lock{mtx};
listener_->on_event(data);     // ← user code under lock — risk of deadlock
```

Never call user code under a lock. Copy out, release lock, then invoke.

### 3. Lock order mismatch — deadlock

```cpp
// Thread 1
{ std::lock_guard l1{mtx1}; std::lock_guard l2{mtx2}; ... }

// Thread 2
{ std::lock_guard l1{mtx2}; std::lock_guard l2{mtx1}; ... }   // ← different order — deadlock
```

Fix: same order everywhere, or use `std::scoped_lock` for multi-mutex.

### 4. `wait` without predicate

```cpp
cv.wait(lock);    // ← spurious wakeup possible — must re-check
```

Always use the predicate overload:

```cpp
cv.wait(lock, [&] { return cond; });
```

### 5. Recursive mutex as a hammer

```cpp
std::recursive_mutex mtx;    // ← usually a design smell
```

If a thread keeps re-locking, you probably want to restructure. `recursive_mutex` is a band-aid.

### 6. Reading mid-update

```cpp
// Thread 1
std::lock_guard lock{mtx};
update(struct_a, struct_b);

// Thread 2 — no lock
auto local = struct_a;       // ← race
```

All accesses (reads AND writes) must hold the lock for shared mutable state.

## Quick reference

| Primitive | Use |
|---|---|
| `std::mutex` | Mutual exclusion |
| `std::lock_guard` | Single-mutex RAII |
| `std::scoped_lock` (C++17) | Multi-mutex RAII; deadlock-free |
| `std::unique_lock` | Flexible RAII; for `cv.wait` |
| `std::shared_mutex` | Reader-writer |
| `std::condition_variable` | Wait until predicate true |
| `std::call_once` / `static` | One-time init |
| `std::latch` (C++20) | Countdown to zero |
| `std::barrier` (C++20) | Reusable rendezvous |
| `std::semaphore` (C++20) | Counting permit |

Next: atomics and memory model.
