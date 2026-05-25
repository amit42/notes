# 7.4 — Futures, Promises, and `async`

> The `<future>` header provides one-shot asynchronous value passing. `std::async` for running a task asynchronously; `std::promise`/`std::future` for explicit producer-consumer signaling. Modest in scope vs. richer frameworks (asio, coroutines), but useful for simple async work.

## `std::async`

Run a function asynchronously, get a future for its result:

```cpp
#include <future>

auto fut = std::async(std::launch::async, [] { return compute(); });

// Do other work...

int result = fut.get();    // blocks until done; rethrows if the task threw
```

### Launch policies

```cpp
std::async(std::launch::async, f);          // always async, on a new thread
std::async(std::launch::deferred, f);       // lazy — runs on first .get()
std::async(std::launch::async | std::launch::deferred, f);  // implementation chooses
std::async(f);                              // default — either may happen
```

**Recommendation**: always pass `std::launch::async` explicitly. The default may or may not be async, which is rarely what you want.

### `std::async` thread management

The implementation may use a thread pool, may create a new thread per call, or may run inline (with deferred). Unspecified. For most uses, this is fine; for hot paths, use a dedicated thread pool.

### Futures and exceptions

```cpp
auto fut = std::async(std::launch::async, [] {
    throw std::runtime_error("oops");
    return 42;
});

try {
    int x = fut.get();      // rethrows the exception
} catch (const std::exception& e) {
    std::cout << e.what();   // "oops"
}
```

Exceptions in the task are captured and re-thrown on `.get()`. Much nicer than `std::thread`, which terminates on uncaught exceptions.

## `std::future<T>`

The handle on the result:

```cpp
std::future<int> fut = /* ... */;

fut.valid();         // true if has a shared state
fut.get();           // block + retrieve; invalidates the future
fut.wait();          // block without retrieving
fut.wait_for(std::chrono::seconds(1));    // wait with timeout
fut.wait_until(deadline);

bool ready = (fut.wait_for(std::chrono::seconds(0)) == std::future_status::ready);
```

`get()` can only be called **once**. After that, `valid()` returns false.

### `std::shared_future`

If multiple consumers need to wait:

```cpp
std::shared_future<int> sf = fut.share();
auto sf2 = sf;            // copyable, unlike future
auto sf3 = sf;

// Multiple threads can call sf.get() — same value
```

Used when one async result is consumed by many.

## `std::promise<T>` / `std::future<T>` pair

Manual control:

```cpp
std::promise<int> p;
std::future<int> f = p.get_future();

std::thread t([&p] {
    int n = compute();
    p.set_value(n);
});

int x = f.get();         // waits for set_value
t.join();
```

Use when:
- You need to signal completion explicitly.
- You want to set an exception:
  ```cpp
  p.set_exception(std::make_exception_ptr(std::runtime_error("oops")));
  ```

### `std::packaged_task<T()>`

Wraps a callable into something that can be invoked later, producing a future:

```cpp
std::packaged_task<int(int)> task{[](int x) { return x * 2; }};
std::future<int> fut = task.get_future();

// Run later, on any thread
task(5);

int result = fut.get();    // 10
```

Used to put tasks into a queue for a worker thread to pick up.

## Composing futures

The standard library's futures are **not** composable like JavaScript Promises:

```cpp
// No .then(), .all(), .race() in C++17
auto fut = std::async(...);
fut.then([](auto f) { ... });    // ← doesn't exist
```

C++23 added `std::execution` (senders/receivers) for composable async. Pre-23, options:

1. **Coroutines** (C++20) — `co_await` on futures (with a library).
2. **Boost.Future** — has `.then()`, `.unwrap()`.
3. **Folly Futures** — Facebook's library.
4. **Wait manually** — `.get()` in sequence.

For new code with a library: prefer coroutines or a futures-with-continuations library.

## Performance considerations

- **Thread creation cost**: each `std::async(std::launch::async, ...)` may create a new thread (~microseconds). Not for tight loops; use a thread pool.
- **Future overhead**: ~allocation of shared state. Cheap but not free.
- **Chained `.get()`**: serializes work. Plan parallelism deliberately.

## Patterns

### Fork-join

```cpp
auto a = std::async(std::launch::async, work_a);
auto b = std::async(std::launch::async, work_b);
auto c = std::async(std::launch::async, work_c);

auto result = combine(a.get(), b.get(), c.get());
```

Simple parallelism. Three tasks fan out; results join at the end.

### Wait for any

```cpp
std::vector<std::future<int>> futures;
// ... fill ...

// Manual poll loop
while (true) {
    for (auto& f : futures) {
        if (f.valid() && f.wait_for(0ms) == std::future_status::ready) {
            // first one done
            return f.get();
        }
    }
    std::this_thread::sleep_for(1ms);
}
```

Awkward. Use a library or coroutines if you need this often.

### Timeout

```cpp
auto fut = std::async(std::launch::async, work);
if (fut.wait_for(std::chrono::seconds(5)) == std::future_status::ready) {
    auto result = fut.get();
} else {
    // timeout — but the task keeps running unless you arrange cancellation
}
```

`std::future` has **no cancellation**. The task runs to completion regardless. Set up cancellation via `std::stop_token` (with `jthread`) or your own atomic flag.

## Cancellation

Pre-C++20: no built-in. Pattern:

```cpp
std::atomic<bool> cancel{false};

auto fut = std::async(std::launch::async, [&] {
    while (!cancel) { do_step(); }
    return result;
});

// Cancel
cancel = true;
fut.get();
```

C++20: use `std::jthread` + `std::stop_token` (chapter 7.1).

## Common pitfalls

### 1. Forgetting to specify `std::launch::async`

```cpp
auto fut = std::async(f);    // ← may run lazily (on get()) — surprise
```

Always: `std::async(std::launch::async, f)`.

### 2. Discarding the future

```cpp
std::async(std::launch::async, f);    // ← destructor of the future blocks until task completes!
```

The `std::future` returned by `std::async` (with async policy) has a special destructor that **blocks** until the task completes. So this looks like fire-and-forget but isn't — it blocks the calling thread at the statement boundary.

Either save the future, or use a thread/jthread.

### 3. Mixing async tasks and shared state

```cpp
int counter = 0;
auto a = std::async(std::launch::async, [&] { counter++; });
auto b = std::async(std::launch::async, [&] { counter++; });
a.get(); b.get();
// counter is 1 or 2 — race
```

Async tasks share normal memory rules. Synchronize accesses.

### 4. Calling `get()` twice

```cpp
auto fut = std::async(std::launch::async, work);
int x = fut.get();
int y = fut.get();    // ← UB — already invalidated
```

Use `std::shared_future` for multiple consumers.

### 5. Exceptions in detached async

```cpp
std::async(std::launch::async, [] { throw std::runtime_error("oops"); });
// ← the temporary future blocks; exception is then thrown on its destruction
```

This is exception-flow chaos. Always save the future.

## Quick reference

| Construct | Use |
|---|---|
| `std::async(launch::async, f)` | Run f asynchronously, get future |
| `std::future<T>::get()` | Block and retrieve (once) |
| `std::shared_future<T>` | Multi-consumer future |
| `std::promise<T>::set_value` | Manual completion |
| `std::packaged_task` | Wrap callable for later invocation |
| `std::launch::async` | Force a new thread |
| `std::launch::deferred` | Lazy — runs on first `.get()` |
| Composition | Library or coroutines (no stdlib `.then()` until C++23 `std::execution`) |

Next: parallel STL and coroutines.
