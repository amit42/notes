# 3.2 — Thread Pools and Executors

> Don't create threads ad-hoc. Use a **thread pool** — a fixed set of worker threads that pull work from a queue. Java's `ExecutorService` API hides the pool mechanics; you submit tasks, the pool runs them. This is how essentially every production Java server handles concurrency.

## Why pool threads?

Thread creation in Java is **expensive**:

- ~1 MB stack allocation per thread (pre-Loom).
- OS-level thread setup ~microseconds.
- After creation, a thread sitting idle still costs memory.

If you spawn a thread per task:
- Thousands of tasks → thousands of threads → OOM.
- Each task pays thread-creation cost.

A pool fixes both: a bounded number of long-lived threads service many short tasks.

(Virtual threads, Java 21+, dissolve this trade-off for I/O-bound code. See chapter 2.1. The rest of this chapter assumes platform threads — the production reality for most Java versions.)

## The `Executor` family

```
Executor                   // execute(Runnable)
  └── ExecutorService      // + submit, shutdown, awaitTermination
        └── ScheduledExecutorService  // + schedule, scheduleAtFixedRate
```

You'll work with `ExecutorService` for general task submission and `ScheduledExecutorService` for delayed/periodic work.

## Creating executors

```java
ExecutorService fixed   = Executors.newFixedThreadPool(8);
ExecutorService cached  = Executors.newCachedThreadPool();
ExecutorService single  = Executors.newSingleThreadExecutor();
ExecutorService scheduled = Executors.newScheduledThreadPool(4);
ExecutorService virtual = Executors.newVirtualThreadPerTaskExecutor();  // Java 21+
```

### `newFixedThreadPool(N)`

N threads, unbounded `LinkedBlockingQueue`. Tasks queue if all threads are busy.

**Default choice** for CPU-bound work. Set N ≈ number of cores.

**Gotcha**: the queue is unbounded. Burst of submissions queues without limit; OOM possible. Acceptable when submission rate is naturally bounded by your callers; risky for high-throughput pipelines.

### `newCachedThreadPool()`

Unbounded thread count, `SynchronousQueue`. Each submission either uses an idle thread or spawns a new one. Idle threads die after 60s.

**Avoid** for production. Looks great in benchmarks; explodes when load spikes — you can end up with thousands of threads, each holding 1 MB stack.

### `newSingleThreadExecutor()`

One thread. Sequential processing. Useful when you need to serialize updates from many callers, or for a single ordered consumer.

### `newScheduledThreadPool(N)`

Supports delayed and periodic tasks:

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// Run once after delay
scheduler.schedule(() -> ping(), 10, TimeUnit.SECONDS);

// Run periodically (gap measured start-to-start)
scheduler.scheduleAtFixedRate(() -> heartbeat(), 0, 30, TimeUnit.SECONDS);

// Run periodically (gap measured end-to-start)
scheduler.scheduleWithFixedDelay(() -> retry(), 0, 30, TimeUnit.SECONDS);
```

Replaces older `Timer` (which used a single thread that died on exception). Use this, not `Timer`.

### `ThreadPoolExecutor` — the real configuration

For production work, **build a `ThreadPoolExecutor` directly** instead of using the `Executors` factory:

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    8,                              // corePoolSize
    16,                             // maximumPoolSize
    60, TimeUnit.SECONDS,           // keepAliveTime for non-core threads
    new ArrayBlockingQueue<>(1000), // bounded work queue
    new ThreadFactoryBuilder()
        .setNameFormat("worker-%d")
        .setUncaughtExceptionHandler(handler)
        .build(),
    new ThreadPoolExecutor.CallerRunsPolicy()  // rejection policy
);
```

Why every parameter matters:

- **`corePoolSize`** — threads always kept alive. Sized to typical concurrent work.
- **`maximumPoolSize`** — upper bound for bursts. Threads beyond `core` die after `keepAlive`.
- **`workQueue`** — **bounded** (`ArrayBlockingQueue`) so you have backpressure. Unbounded queue means `maximumPoolSize` is effectively unused.
- **`ThreadFactory`** — name your threads for debugging; install exception handler.
- **`RejectedExecutionHandler`** — what to do when queue full AND pool maxed.

### Sizing the pool

For CPU-bound work: **N = number of cores** (or +1 for hyperthreading).

For I/O-bound work: **N = cores × (1 + wait_time / compute_time)**. Often dozens.

Example: 8 cores, requests spend 90% I/O, 10% CPU → N ≈ 8 × (1 + 9) = 80. Tune from there.

Or: use virtual threads (Java 21+) and stop sizing.

### Rejection policies

When the queue is full and the pool maxed, what should happen?

| Policy | Behavior |
|---|---|
| `AbortPolicy` (default) | Throws `RejectedExecutionException`. Caller handles. |
| `CallerRunsPolicy` | Caller thread executes the task. Slows the producer. |
| `DiscardPolicy` | Silently drops the task. |
| `DiscardOldestPolicy` | Drops the oldest queued task; tries to submit again. |
| Custom | Implement `RejectedExecutionHandler`. |

`CallerRunsPolicy` is excellent for production: it provides automatic backpressure. The submitting thread is slowed down, throttling upstream.

## Submitting tasks

### `Runnable` vs `Callable`

| Interface | Returns | Throws | Use for |
|---|---|---|---|
| `Runnable` | `void` | unchecked only | Fire-and-forget |
| `Callable<V>` | `V` | checked exceptions | Tasks with results |

```java
Future<String> future = pool.submit(() -> {
    return fetchData();  // returns String
});

String result = future.get();           // blocks, throws ExecutionException
String result2 = future.get(5, TimeUnit.SECONDS);  // bounded wait
boolean done = future.isDone();
future.cancel(true);                    // interrupt the task
```

### `submit` vs `execute`

| | `execute(Runnable)` | `submit(Callable)` / `submit(Runnable)` |
|---|---|---|
| Returns | void | Future |
| Exception handling | UncaughtExceptionHandler | wrapped in `ExecutionException` from `get()` |

The catch with `submit`: if the task throws and **you never call `get()`**, the exception is silently swallowed. Either always check the Future, or use `execute` (which propagates exceptions to the uncaught handler).

### `invokeAll` and `invokeAny`

```java
List<Future<Result>> results = pool.invokeAll(tasks);
// All tasks run; this returns when all complete.

Result first = pool.invokeAny(tasks);
// Returns as soon as one task succeeds; cancels the rest.
```

`invokeAll` is a fan-out/fan-in primitive. `invokeAny` is "racing" — first to succeed wins.

## CompletableFuture — composing async work

For chained async work, `CompletableFuture` is the modern API:

```java
CompletableFuture<Profile> profile = CompletableFuture
    .supplyAsync(() -> fetchUser(userId), pool)
    .thenApplyAsync(user -> fetchProfile(user.id), pool)
    .thenApplyAsync(this::enrichProfile, pool)
    .exceptionally(ex -> defaultProfile());

Profile result = profile.get();
```

Important: `supplyAsync` etc. accept an `Executor`. **Always pass your own executor** — without one, they use the common `ForkJoinPool`, which can starve when used for blocking work.

### Combining futures

```java
CompletableFuture<A> a = fetchA();
CompletableFuture<B> b = fetchB();
CompletableFuture<C> c = a.thenCombine(b, (av, bv) -> combine(av, bv));

CompletableFuture<Void> all = CompletableFuture.allOf(a, b, c);
CompletableFuture<Object> any = CompletableFuture.anyOf(a, b, c);
```

`allOf` for fan-out + wait. `anyOf` for "first to finish wins."

### When CompletableFuture vs virtual threads?

Java 21+ choice:

- **Virtual threads + blocking style**: easier to read, easier to debug, full stack traces. Default for new code.
- **CompletableFuture**: still useful for stream-style composition, throttling, retry chains. Or when integrating with reactive APIs.

For most application code in modern Java: **prefer virtual threads + plain synchronous calls**, reach for `CompletableFuture` when composition is the natural fit.

## Shutdown

Always shut down executors when done:

```java
pool.shutdown();                              // no new tasks; existing run
boolean done = pool.awaitTermination(60, TimeUnit.SECONDS);
if (!done) {
    pool.shutdownNow();                       // interrupt running tasks
}
```

The two-phase shutdown is the recommended pattern:
1. `shutdown()` rejects new submissions but lets running tasks finish.
2. Wait some bounded time.
3. If they don't, `shutdownNow()` interrupts.

In a web server, do this on application shutdown (Spring's `@PreDestroy`, etc.). Otherwise, the JVM may exit with tasks half-done.

## Common pitfalls

### 1. Submitting from inside a pool task to the same pool

If the parent task waits for the child's result, and the pool is full: deadlock. The parent holds a thread; the child can't get one; nothing progresses.

Fix: don't do this. Or use a separate pool for the child work. Or use `CompletableFuture` chaining (which doesn't block waiting threads).

### 2. Blocking operations on `commonPool` / `ForkJoinPool`

`ForkJoinPool.commonPool()` is shared with parallel streams and other JDK uses. If you flood it with blocking I/O, you starve everything.

Always run blocking work on your own executor.

### 3. Mixing virtual and platform threads

If you have both, be deliberate about which pool runs which kind of work. Virtual threads on CPU-bound work do nothing helpful; platform threads doing massive concurrent I/O is wasteful.

### 4. Forgetting to handle exceptions in submitted tasks

```java
pool.submit(() -> {
    throw new RuntimeException();
});
// Silently swallowed if you never call .get()
```

Always either check the `Future` or use `execute()` with an uncaught exception handler.

### 5. ThreadLocal leaks in pooled threads

Pooled threads live forever. ThreadLocals accumulate. Always `remove()` in a finally:

```java
try {
    context.set(value);
    doWork();
} finally {
    context.remove();
}
```

## Worked example: a request processor

```java
public class RequestProcessor {
    private final ThreadPoolExecutor pool;
    
    public RequestProcessor() {
        this.pool = new ThreadPoolExecutor(
            16, 32, 60, TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(1000),
            r -> new Thread(r, "req-worker"),
            new ThreadPoolExecutor.CallerRunsPolicy()
        );
    }
    
    public CompletableFuture<Response> handle(Request req) {
        return CompletableFuture.supplyAsync(() -> {
            validate(req);
            Data data = fetchData(req);
            return buildResponse(data);
        }, pool);
    }
    
    public void shutdown() throws InterruptedException {
        pool.shutdown();
        if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
            pool.shutdownNow();
        }
    }
}
```

Notes:
- Bounded queue + max pool size + `CallerRunsPolicy` → bounded memory, automatic backpressure.
- Named threads for jstack/profiler debugging.
- Returns `CompletableFuture` so callers can compose without blocking.
- Clean shutdown protocol.

## Summary

| Choice | Recommendation |
|---|---|
| Pool factory | Build `ThreadPoolExecutor` yourself, not via `Executors.newX` |
| Queue | Bounded `ArrayBlockingQueue` |
| Rejection policy | `CallerRunsPolicy` for natural backpressure |
| Submit | `submit` if you'll handle the Future; `execute` otherwise |
| Composition | `CompletableFuture` for chained async; virtual threads + blocking style if Java 21+ |
| Shutdown | `shutdown` → `awaitTermination` → `shutdownNow` |
| Pool size, CPU-bound | ≈ number of cores |
| Pool size, I/O-bound | Higher; tune empirically. Or virtual threads. |

Next: common interview problems.
