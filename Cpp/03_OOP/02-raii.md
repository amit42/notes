# 3.2 — Constructors, Destructors, RAII

> **RAII (Resource Acquisition Is Initialization)** is the most important idiom in C++. The deal: a resource is acquired in a constructor; it's released in the destructor. Because destructors run **deterministically** at scope exit (even on exceptions), this gives you automatic cleanup with no `try/finally` boilerplate. Almost every C++ pattern is some application of RAII.

## The problem RAII solves

In a language without destructors:

```cpp
File* f = open("data.txt");
try {
    process(f);
} catch (...) {
    close(f);
    throw;
}
close(f);
```

You must manually pair acquisition (`open`) with release (`close`) in every code path. Easy to forget; ugly with multiple resources.

## The RAII way

Wrap the resource in a class. Acquire in ctor, release in dtor:

```cpp
class File {
    FILE* fp_;
public:
    explicit File(const char* path) : fp_(std::fopen(path, "r")) {
        if (!fp_) throw std::runtime_error("can't open");
    }
    ~File() {
        if (fp_) std::fclose(fp_);
    }
    File(const File&) = delete;             // ban copy
    File& operator=(const File&) = delete;
    File(File&& other) noexcept : fp_(other.fp_) { other.fp_ = nullptr; }
    File& operator=(File&& other) noexcept {
        if (this != &other) {
            if (fp_) std::fclose(fp_);
            fp_ = other.fp_;
            other.fp_ = nullptr;
        }
        return *this;
    }
    // ... operations on fp_ ...
};

void use() {
    File f{"data.txt"};
    process(f);
    // f.~File() runs here — even if process() throws
}
```

Now there's nothing to forget. Scope exit handles cleanup automatically.

## Resources RAII manages

Any "thing that must be paired with cleanup" qualifies:

| Resource | RAII wrapper |
|---|---|
| Heap memory | `std::unique_ptr`, `std::shared_ptr` |
| File handle | `std::fstream`, custom wrapper around `FILE*` |
| Mutex lock | `std::lock_guard`, `std::unique_lock`, `std::scoped_lock` |
| Database connection | Custom wrapper |
| Socket | Custom wrapper |
| Temp file | Custom wrapper that deletes on dtor |
| Allocation from custom pool | Custom wrapper |
| Open transaction | Wrapper that commits or rolls back on dtor |

Any C-API that has `open`/`close`, `acquire`/`release`, `lock`/`unlock` — wrap it.

## RAII and exceptions

The killer feature: **destructors run during stack unwinding**.

```cpp
void process() {
    std::lock_guard lock{mutex_};       // acquires lock
    auto data = fetch();                // might throw
    update_state(data);                 // might throw
    notify();                           // might throw
}
// lock released no matter what
```

Without RAII, exception safety is brutal — you need `try/catch` with manual cleanup at every level. With RAII, exception safety is the default.

## Standard RAII tools

### `std::unique_ptr`

Owns a heap-allocated object exclusively:

```cpp
{
    auto p = std::make_unique<Widget>(args...);
    p->use();
    // when p goes out of scope: delete called automatically
}
```

Detailed in chapter 6.3.

### `std::lock_guard` / `std::scoped_lock`

Locks one (or several) mutexes:

```cpp
{
    std::lock_guard lock{mtx_};        // acquires mtx_
    // ... critical section ...
    // mtx_ released here
}

{
    std::scoped_lock lock{mtx1, mtx2}; // C++17 — multi-lock with deadlock avoidance
    // ...
}
```

### `std::unique_lock`

Lock with more flexibility — can defer, transfer, unlock early:

```cpp
std::unique_lock lock{mtx_};
// ... can manually .unlock() and .lock() again ...
```

Used with `std::condition_variable::wait`.

### `std::ifstream` / `std::ofstream` / `std::fstream`

File streams that auto-close on destruction:

```cpp
{
    std::ofstream out{"log.txt"};
    out << "writing...\n";
}   // file closed
```

## The rule of zero

If a class only contains members that are themselves RAII-managed (containers, smart pointers, etc.), **you usually don't need to write a destructor at all**:

```cpp
class UserSession {
    std::string username_;
    std::unique_ptr<Database> db_;
    std::vector<Event> events_;
public:
    UserSession(std::string u, std::unique_ptr<Database> d)
        : username_(std::move(u)), db_(std::move(d)) {}
    // No explicit dtor — compiler-generated handles everything.
};
```

This is the **rule of zero**: if you don't allocate raw resources, the compiler-generated special members do the right thing. **Aim for this.**

## When you do write the destructor

You write `~T()` when:
- You own a raw resource (C API handle, etc.).
- You want side effects: logging, metrics, finalization.
- For polymorphic base classes — make it `virtual` (chapter 3.4).

If you write `~T()`, the compiler suppresses the move operations. You then need to implement (or `=default`) them. See "rule of five" (chapter 3.3).

## Scope-exit utilities

Sometimes you want RAII-style cleanup for ad-hoc code without writing a whole class:

```cpp
// C++23: std::scope_exit
// Pre-C++23: write your own
template <typename F>
class ScopeExit {
    F f_;
public:
    explicit ScopeExit(F f) : f_(std::move(f)) {}
    ~ScopeExit() { f_(); }
    ScopeExit(const ScopeExit&) = delete;
};

template <typename F>
ScopeExit<F> make_scope_exit(F f) { return ScopeExit<F>{std::move(f)}; }

void use() {
    auto cleanup = make_scope_exit([&] {
        log("done");
        unregister();
    });
    // ... work ...
    // cleanup runs at scope exit
}
```

GSL provides `gsl::finally`; Boost provides `boost::scope_exit`. Pick one or write your own — five lines.

## RAII for transactions

A common pattern beyond memory:

```cpp
class Transaction {
    Connection& conn_;
    bool committed_ = false;
public:
    explicit Transaction(Connection& c) : conn_(c) { conn_.begin(); }
    ~Transaction() {
        if (!committed_) conn_.rollback();    // auto-rollback on early exit
    }
    void commit() {
        conn_.commit();
        committed_ = true;
    }
};

void process() {
    Transaction tx{conn};
    do_work();
    tx.commit();   // explicit commit; if we throw before this, rollback runs
}
```

This pattern — "commit on success, rollback on exception" — generalizes well. Think of it whenever you have a paired begin/commit-or-rollback.

## RAII discipline

A few practices:

1. **For every "open," write the matching "close"** in the destructor before you write anything else.
2. **Make destructors `noexcept`** (the default for compiler-generated ones). A throwing destructor during stack unwinding calls `std::terminate`.
3. **Make destructors fast**. Slow destructors at scope exit pile up.
4. **Order matters**: members destroyed in reverse declaration order. If `A` depends on `B`, declare `B` first so it outlives `A`.

## Common pitfalls

### 1. Destructor that throws

```cpp
class Bad {
public:
    ~Bad() { send_metric(); }    // ← if this throws during stack unwinding: std::terminate
};
```

Always catch in destructors:

```cpp
~Bad() noexcept {
    try { send_metric(); }
    catch (...) { /* log, swallow */ }
}
```

### 2. Resource leak in constructor

```cpp
class TwoResource {
    File f_;
    Database d_;
public:
    TwoResource(const char* path) : f_(path), d_(/* might throw */) {}
};
```

If `Database`'s ctor throws, `f_` is destroyed (already-constructed members are unwound). RAII handles this. **But**: if you split the work between init list and body, and the body throws, only init-list members are destroyed. Prefer init-list.

### 3. Raw `new` without ownership wrapper

```cpp
class Bad {
    Widget* w_;
public:
    Bad() : w_(new Widget()) {}
    ~Bad() { delete w_; }
    // forgot to handle copy/move → leak or double-free
};
```

Just use `std::unique_ptr<Widget>` — handles everything.

### 4. Copying a non-copyable resource

If you wrap a raw resource, **delete the copy operations** (or write them carefully). Otherwise the default copy duplicates the pointer, leading to double-free.

### 5. Forgetting destruction order

```cpp
class Service {
    ThreadPool pool_;
    std::vector<Task> tasks_;
};
```

`tasks_` is destroyed first (reverse declaration order), then `pool_`. If a task references the pool — careful. If `pool_` is destroyed first because of a different declaration order, dangling.

Most clean code makes this a non-issue by being deliberate about ownership.

## Summary

| Practice | Why |
|---|---|
| Wrap resources in RAII classes | Automatic cleanup; exception safety |
| Rule of zero | Use existing RAII types; don't write your own dtor unless needed |
| `noexcept` destructor | Required for exception safety guarantees |
| RAII for transactions | "commit on success, rollback on failure" |
| Scope-exit utilities | Ad-hoc cleanup without a full class |
| Manage one resource per class | Simpler invariants; better composition |

Next: the Rule of Five (and Zero).
