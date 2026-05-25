# 7.6 — Singletons (Done Right) and the ABA Problem

> Two topics that sit at the intersection of concurrency and "things every C++ engineer should know but most get wrong." The thread-safe Singleton was a research topic for ten years; the modern answer is anticlimactic. The ABA problem is the classic gotcha of lock-free programming — easy to ignore until it eats your data structure.

## Thread-safe Singleton

The Singleton pattern: "exactly one instance of this class, lazily created."

The thread-safety question: how do you guarantee that two threads calling `getInstance()` simultaneously don't each construct an instance?

### Option 1: Meyers Singleton (the right answer since C++11)

```cpp
class Logger {
public:
    static Logger& instance() {
        static Logger inst;
        return inst;
    }
private:
    Logger() = default;
    ~Logger() = default;
    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;
};
```

**This is thread-safe in C++11 and later.** The C++ standard (§6.7.4) guarantees that the static local variable `inst` is initialized exactly once, even with concurrent access. The compiler emits the equivalent of a once-flag check around the constructor call.

**Use this by default.** It's three lines, has no allocation, and the language does the work.

The only legitimate reasons to use something else:

- You need explicit control of destruction order (Meyers singletons destruct in reverse-construction order, which is sometimes wrong for cross-singleton dependencies — the "static destruction fiasco").
- You need to construct on a specific thread.
- You need polymorphic singletons (rare and usually a sign you don't actually want a singleton).

### Option 2: `std::call_once` + `std::once_flag`

```cpp
class Logger {
    static std::unique_ptr<Logger> inst_;
    static std::once_flag flag_;

    static void init() { inst_ = std::make_unique<Logger>(); }

public:
    static Logger& instance() {
        std::call_once(flag_, &init);
        return *inst_;
    }
};

std::unique_ptr<Logger> Logger::inst_;
std::once_flag Logger::flag_;
```

Equivalent thread-safety guarantee, explicit. Slightly heavier than Meyers — measurable in microbenchmarks (~5 ns extra per call), irrelevant in real code.

### Option 3: Double-Checked Locking Pattern (DCLP) — the broken pattern

You will see code like this in 1990s/2000s textbooks:

```cpp
class Logger {
    static Logger* inst_;
    static std::mutex m_;
public:
    static Logger* instance() {
        if (!inst_) {                    // first check — fast path
            std::lock_guard lk{m_};
            if (!inst_) {                // second check — under lock
                inst_ = new Logger();
            }
        }
        return inst_;
    }
};
```

**This is broken** on every C++ standard before C++11, and broken with raw pointers even in C++11. Why?

`inst_ = new Logger()` is three operations:

1. Allocate memory for `Logger`.
2. Run the `Logger` constructor.
3. Assign the resulting pointer to `inst_`.

**The compiler and CPU may reorder these as 1 → 3 → 2.** Then:

- Thread A executes step 1, then step 3 (publishes the pointer), then is preempted before step 2.
- Thread B reads `inst_` (non-null!), skips the lock, returns the pointer.
- Thread B uses a half-constructed object → undefined behavior.

**`volatile` doesn't fix this** — `volatile` in C++ has nothing to do with thread synchronization; it only prevents the *compiler* from caching the value in a register. It doesn't prevent CPU reordering or other compiler reordering across `volatile` accesses to *other* variables.

### Option 4: DCLP done right — `std::atomic<T*>` with acquire/release

```cpp
class Logger {
    static std::atomic<Logger*> inst_;
    static std::mutex m_;
public:
    static Logger* instance() {
        Logger* p = inst_.load(std::memory_order_acquire);
        if (!p) {
            std::lock_guard lk{m_};
            p = inst_.load(std::memory_order_relaxed);
            if (!p) {
                p = new Logger();
                inst_.store(p, std::memory_order_release);
            }
        }
        return p;
    }
};
```

This works because:

- The **release-store** of the constructed pointer synchronizes with any **acquire-load**.
- A thread that sees a non-null pointer is guaranteed to see the fully-constructed object underneath (see [7.3 Atomics and Memory Model](./03-atomics-and-memory-model.md)).

But **don't write this code**. The Meyers Singleton produces equivalent guarantees with three lines of mundane C++. The atomic DCLP is here as a teaching example for the memory model, not as a recommended pattern.

### Cost comparison (representative, x86-64)

| Pattern | Per-call cost (cached) | Init thread-safety |
|---|---|---|
| Meyers singleton (C++11+) | ~1 ns | language-guaranteed |
| `call_once` | ~5 ns | yes |
| DCLP with `std::atomic` + release-acquire | ~1 ns | yes, but tedious |
| Plain `new` in `getInstance` (no lock) | races | broken |
| DCLP without atomics | races | broken |

**Default to Meyers.** The pattern's complexity exists to compensate for pre-C++11 limitations that no longer apply.

### When NOT to use a Singleton at all

Most "Singletons" in real codebases are global mutable state with bad testing properties dressed up in a class. Before reaching for any of the above:

- Can this just be a function-local `static`? (One-call helpers like a regex cache.)
- Can you pass an instance as a constructor argument (dependency injection)?
- Does it really need to be globally unique, or just program-wide accessible?

If your `Logger` is a Singleton because "there's only one log destination," fine. If your `DatabaseConnection` is a Singleton because "we only need one," you've just made it impossible to test code that touches the database.

## The ABA problem

ABA is a hazard specific to **lock-free programming** with compare-and-swap (CAS).

The setup:

```
Thread T1 reads value of x:           x == A
Thread T2 modifies x:                  A → B → A
Thread T1 does CAS(expected=A, new=...): succeeds!
```

T1 thinks "nothing changed" because the value is still `A`. But the world *did* change — and if `A` is a pointer, the memory it pointed to might have been freed and reallocated for something else.

### Concrete example — a lock-free stack

```cpp
template <typename T>
struct LockFreeStack {
    struct Node { T value; Node* next; };
    std::atomic<Node*> head_{nullptr};

    void push(T v) {
        auto* n = new Node{std::move(v), nullptr};
        n->next = head_.load(std::memory_order_relaxed);
        while (!head_.compare_exchange_weak(n->next, n,
                std::memory_order_release, std::memory_order_relaxed)) {}
    }

    std::optional<T> pop() {
        Node* old_head = head_.load(std::memory_order_acquire);
        while (old_head &&
               !head_.compare_exchange_weak(old_head, old_head->next,
                   std::memory_order_acquire, std::memory_order_acquire)) {}
        if (!old_head) return std::nullopt;
        T v = std::move(old_head->value);
        delete old_head;            // <-- problematic
        return v;
    }
};
```

The ABA scenario:

```
Stack: HEAD -> A -> B -> C

T1: starts pop()
    reads old_head = A
    reads A->next = B           (about to CAS HEAD from A to B)
    preempted

T2: pops A, deletes A
    Stack: HEAD -> B -> C
    pops B, deletes B
    Stack: HEAD -> C
    pushes A back (perhaps from a freelist that reused A's address)
    Stack: HEAD -> A -> C       (A is a new node; A->next is now C, not B!)

T1: resumes
    CAS HEAD: expected=A, new=B (the cached B-pointer from before)
    CAS SUCCEEDS — A is on top
    HEAD is now B — but B was deleted! → undefined behavior
```

The CAS succeeded because the **value** of `HEAD` matched `A` (the recycled address). The CAS has no way to detect the intermediate changes.

### Remedies

#### 1. Tagged pointers (DWCAS)

Pair the pointer with a counter and CAS the whole 128-bit value:

```cpp
struct TaggedPtr { Node* ptr; uintptr_t tag; };
std::atomic<TaggedPtr> head_;
```

Every modification increments the tag. CAS now compares both pointer **and** tag — same-address-different-time fails. Requires `cmpxchg16b` on x86-64; portable via `std::atomic<>` for trivially-copyable types if `is_lock_free()`.

**Limitations**: tag eventually wraps (unlikely with 64-bit tag, possible with 32-bit). Doubles the atomic word size.

#### 2. Hazard pointers

Each thread publishes the pointers it's currently using. Other threads must not free those pointers. When a thread wants to delete a node, it scans all hazard pointers; if any thread is using it, the deletion is deferred to a "to-be-freed" list, retried later.

Properties: deterministic reclamation latency, no allocation in the hot path, complex to implement.

C++26 is expected to standardize hazard pointers (P2530); for now, see [folly/HazPtr](https://github.com/facebook/folly).

#### 3. Epoch-based reclamation

Threads enter an "epoch." Memory deleted in epoch N isn't actually freed until all threads have left epoch N. Used in Crossbeam (Rust), URCU (Linux).

Properties: faster than hazard pointers on read paths, longer reclamation latency, threads that stall forever pin memory forever.

#### 4. Read-Copy-Update (RCU)

Readers proceed lock-free with a snapshot; writers atomically swap in a new version; old versions are freed only after all in-flight readers have finished. Linux kernel's primary lock-free strategy.

#### 5. Don't free — leak deliberately

For singletons and other long-lived structures, you can simply never `delete` nodes. Removes ABA entirely (the pointer can't be recycled). Useful when total allocations are bounded.

#### 6. Use `std::atomic<std::shared_ptr<T>>` (C++20)

C++20 added atomic operations on `shared_ptr`. Reference counting handles the lifetime; no manual reclamation needed. Slower than hand-rolled hazard pointers, much easier to get right.

```cpp
std::atomic<std::shared_ptr<Node>> head_;
```

### When NOT to write lock-free code

If you're reading this section and don't already know **why** you need lock-free, the answer is **don't**. Lock-free correctness is brutally hard. The performance benefit only materializes when:

- Lock contention has been measured and shown to dominate cost.
- The data structure is in a hot path (lock-free is overhead on the uncontended path).
- You have time to validate with tools like ThreadSanitizer, relacy, and adversarial testing.

For 95% of code, a `std::mutex` is correct, fast, and obviously right. Reach for lock-free when you've measured a contention bottleneck — not before.

## Summary table

| Need | Use |
|---|---|
| Thread-safe lazy global | Meyers Singleton (function-local static) |
| Initialize-on-first-call | `std::call_once` with `std::once_flag` |
| Pre-C++11 DCLP | broken — port to C++11 |
| Atomic pointer publishing | `std::atomic<T*>` with release-store / acquire-load |
| Lock-free data structure | use a library (folly, libcds) unless you must |
| Reclamation in lock-free DS | hazard pointers, epoch-based, RCU, `atomic<shared_ptr>` |
| ABA mitigation | tagged pointers (DWCAS) or hazard pointers |

See also: [7.3 Atomics and Memory Model](./03-atomics-and-memory-model.md), [6.3 Smart Pointers](../06_Modern_Cpp/03-smart-pointers.md).
