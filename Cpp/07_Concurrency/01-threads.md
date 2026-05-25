# 7.1 — `std::thread` and Thread Management

> C++11 brought a standard threading library. `std::thread` is a thin wrapper over an OS thread, with no built-in support for cancellation. C++20's `std::jthread` finally adds graceful shutdown. This chapter covers spawning, joining, and managing threads.

## Spawning a thread

```cpp
#include <thread>

std::thread t([] { std::cout << "hello from thread\n"; });
t.join();    // wait for it
```

You **must** call `.join()` (wait for completion) or `.detach()` (let it run forever) before `t`'s destructor runs. Otherwise: `std::terminate`.

### Parameters

```cpp
void worker(int id, const std::string& name);

std::thread t(worker, 1, "worker-1");
t.join();
```

Args are **copied** by default. To pass a reference, use `std::ref`:

```cpp
int counter = 0;
std::thread t(worker, std::ref(counter));
```

Without `std::ref`, `counter` would be copied.

### Lambdas and captures

```cpp
int n = 5;
std::thread t([n]() { std::cout << n; });        // captures by value
std::thread t([&n]() { std::cout << n; });       // captures by ref
```

When capturing by reference, ensure the referent outlives the thread.

## Joining and detaching

```cpp
std::thread t(work);
if (t.joinable()) t.join();   // safe — joins if not already
```

- `join()` — block until the thread finishes.
- `detach()` — let the thread run independently; can't be joined later.

**Detached threads are dangerous**: they can outlive `main`, access destroyed state, etc. **Prefer `join`** in 99% of cases.

## `std::jthread` (C++20) — joinable thread

```cpp
#include <thread>

std::jthread t([](std::stop_token st) {
    while (!st.stop_requested()) {
        do_work();
    }
});
// destructor joins automatically
```

`std::jthread`:
- Joins automatically on destruction.
- Supports cooperative cancellation via `std::stop_token`.

The token-based cancellation: the spawned function takes a `std::stop_token`; on `t.request_stop()`, `st.stop_requested()` becomes true. The thread checks and exits.

**Prefer `jthread`** in C++20 code. `std::thread` is now legacy.

## Identifying threads

```cpp
std::thread::id id = t.get_id();
std::this_thread::get_id();          // current thread's id

// Hash and use in maps:
std::unordered_map<std::thread::id, Stats> per_thread;

// Sleep
std::this_thread::sleep_for(std::chrono::milliseconds(100));
std::this_thread::sleep_until(deadline);

// Yield (hint scheduler — rarely useful)
std::this_thread::yield();
```

## Number of hardware threads

```cpp
unsigned n = std::thread::hardware_concurrency();
```

May return 0 if not detectable. Use as a default for thread-pool sizes.

## Thread-local storage

```cpp
thread_local int counter = 0;

void worker() {
    ++counter;     // each thread has its own counter
}
```

Useful for per-thread caches, RNGs, request context. Beware: `thread_local` variables in a thread pool live until the thread dies, which can be a long time.

## Passing data and returning values

`std::thread` itself doesn't return values. Options:

### `std::async` for fire-and-forget

```cpp
#include <future>

auto fut = std::async(std::launch::async, [] { return compute(); });
int result = fut.get();    // blocks until the function returns
```

`std::async` returns a `std::future`. The lambda runs on a separate thread (with `std::launch::async`). Detailed in chapter 7.4.

### `std::promise` / `std::future` pair

```cpp
std::promise<int> p;
std::future<int> f = p.get_future();

std::thread t([&p] {
    int n = compute();
    p.set_value(n);
});

int result = f.get();    // blocks until set_value
t.join();
```

The producer side fills a promise; the consumer side awaits the future. Useful for one-shot signaling between threads.

## Common pitfalls

### 1. Forgetting to join / detach

```cpp
void f() {
    std::thread t(work);
    // ← falls off the scope; t's destructor calls std::terminate
}
```

Always join or detach. Use `std::jthread` to make this automatic.

### 2. Detached threads accessing local state

```cpp
void f() {
    int counter = 0;
    std::thread t([&] { while (true) ++counter; });
    t.detach();
    // counter dies; thread keeps "updating" freed memory → UB
}
```

Detached threads must own their data or work with thread-safe shared state.

### 3. Passing references via `std::thread`

```cpp
void worker(int& counter);
int counter = 0;
std::thread t(worker, counter);    // ← COPIED, not referenced!
```

`std::thread` constructor copies args. Use `std::ref(counter)` for actual reference.

### 4. Lambda captures dangling

```cpp
std::thread spawn() {
    int local = 5;
    return std::thread([&local] { /* ... */ });   // ← dangling
}
```

Local dies; thread has dangling reference. Capture by value or extend the local's lifetime.

### 5. Exceptions in threads

```cpp
std::thread t([] {
    throw std::runtime_error("oops");
});
t.join();    // ← std::terminate — uncaught exception kills the process
```

Unhandled exceptions in `std::thread` terminate the program. Either catch inside the thread, or use `std::async` (catches and rethrows on `.get()`).

## Thread pools

Standard library doesn't ship a thread pool. Options:

1. **Roll your own** (a few dozen lines).
2. Use **`std::async`** — implementation-defined, may pool, may not.
3. Use a library — Intel TBB, Boost.Asio's strand, `std::execution` (C++26 proposed).

A minimal pool:

```cpp
class ThreadPool {
    std::vector<std::jthread> threads_;
    std::queue<std::function<void()>> tasks_;
    std::mutex mtx_;
    std::condition_variable cv_;
    bool done_ = false;
public:
    explicit ThreadPool(size_t n) {
        for (size_t i = 0; i < n; ++i) {
            threads_.emplace_back([this](std::stop_token st) { worker(st); });
        }
    }
    ~ThreadPool() {
        { std::lock_guard lock{mtx_}; done_ = true; }
        cv_.notify_all();
    }
    template <typename F>
    void submit(F&& f) {
        { std::lock_guard lock{mtx_}; tasks_.push(std::forward<F>(f)); }
        cv_.notify_one();
    }
private:
    void worker(std::stop_token st) {
        while (!st.stop_requested()) {
            std::function<void()> task;
            {
                std::unique_lock lock{mtx_};
                cv_.wait(lock, [&] { return done_ || !tasks_.empty(); });
                if (done_ && tasks_.empty()) return;
                task = std::move(tasks_.front());
                tasks_.pop();
            }
            task();
        }
    }
};
```

For production, use a battle-tested library.

## Summary

| Tool | Use |
|---|---|
| `std::thread` | Basic threading (legacy) |
| `std::jthread` | Auto-joining + cancellation (modern default) |
| `std::async` | Tasks with return values |
| `std::promise/future` | One-shot signaling |
| `thread_local` | Per-thread storage |
| `std::this_thread::sleep_for` | Pause |
| `hardware_concurrency()` | Pool size hint |

Next: mutexes and locks.
