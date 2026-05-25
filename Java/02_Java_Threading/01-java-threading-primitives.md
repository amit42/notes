# 2.1 — Java Threading Primitives

> Java has had threading since 1.0. The model: `Thread` represents an OS thread; `Runnable`/`Callable` represent a unit of work. Threads are platform threads (one Java thread = one OS thread) — though as of Java 21, **virtual threads** (Project Loom) decouple the two. This chapter covers both worlds.

## `Thread` and `Runnable`

The two-line "hello threads":

```java
Thread t = new Thread(() -> System.out.println("hi from " + Thread.currentThread().getName()));
t.start();
t.join();  // wait for it to finish
```

Three building blocks:

| Class | Role |
|---|---|
| `Thread` | Represents a thread of execution |
| `Runnable` | Code to be run — `void run()` |
| `Callable<V>` | Code that returns a value — `V call() throws Exception` |

### Subclassing Thread vs implementing Runnable

You **can** subclass `Thread`:

```java
class MyThread extends Thread {
    public void run() { /* ... */ }
}
new MyThread().start();
```

You **should** implement `Runnable` (or use a lambda) and pass it to `Thread`:

```java
new Thread(() -> { /* ... */ }).start();
```

Or — better — use an `ExecutorService` (chapter 3.2). Direct `Thread` creation is a smell in modern code unless you have a specific reason.

### Thread lifecycle

```
            ┌──────┐
            │ NEW  │   created, not yet started
            └──┬───┘
               │ start()
               ▼
         ┌──────────┐
         │ RUNNABLE │ ◀───────┐  schedulable; may or may not be running
         └─┬────────┘         │
   sync/IO │                  │
           ▼                  │
       ┌───────┐              │
       │BLOCKED│ ──────locked──┘
       └───┬───┘
           │
           │ wait() / sleep() / join()
           ▼
       ┌──────────┐
       │ WAITING  │
       │TIMED_WAIT│
       └──────────┘
           │ done
           ▼
       ┌─────────┐
       │TERMINATED│
       └─────────┘
```

Inspect via `Thread.getState()` — returns the enum. Useful for debugging stuck threads.

### `start()` vs `run()`

- `start()` — creates a new OS thread; calls `run()` on that thread.
- `run()` — just runs synchronously on the current thread.

Calling `run()` instead of `start()` is the #1 newbie threading bug. Looks the same; isn't.

### Daemon vs user threads

```java
t.setDaemon(true);  // before start()
```

- **User threads** keep the JVM alive.
- **Daemon threads** are killed when all user threads exit.

Use daemon for background utilities (e.g., monitoring) that shouldn't keep the app running by themselves. Be aware: daemons are killed abruptly — they don't get a chance to clean up.

## Joining

```java
Thread t = new Thread(work);
t.start();
t.join();        // wait for t to finish
t.join(1000);    // wait up to 1000 ms
```

`join()` blocks the caller until the target thread terminates. Frequently used in test code or for ad-hoc fan-out/fan-in (better: use an Executor and `Future.get()`).

## Sleeping and yielding

```java
Thread.sleep(1000);   // pause this thread for 1s; releases CPU but NOT locks
Thread.yield();       // hint to scheduler: I'm willing to be preempted now
```

Two pitfalls:

- `sleep` doesn't release any locks. Sleeping while holding a lock blocks every other thread that wants it.
- `yield` is a hint, not a guarantee. Useful for testing; mostly useless in production.

`sleep` is for cooperative delays (rate-limiting a loop), not for synchronization. To wait for an event, use `wait`/`Condition` or a `CountDownLatch`.

## Interruption

The standard way to ask a thread to stop:

```java
Thread t = new Thread(work);
t.start();
// ... later
t.interrupt();
```

What `interrupt()` does:
- Sets the thread's "interrupted" flag.
- If the thread is blocked in `sleep`, `wait`, `join`, etc., that call throws `InterruptedException`.

Otherwise, the running code must **check the flag** and respond:

```java
while (!Thread.currentThread().isInterrupted()) {
    doWork();
}
```

### Handling InterruptedException

The standard pattern:

```java
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    // 1. Restore the interrupted status (cleared on catch)
    Thread.currentThread().interrupt();
    // 2. Decide whether to abort or continue
    return;
}
```

**Never swallow `InterruptedException`** without either:
1. Restoring the interrupt flag (`Thread.currentThread().interrupt()`), or
2. Propagating it as `throws InterruptedException`.

Otherwise, downstream code doesn't know the thread was interrupted.

### Why interruption (not `stop()`)?

`Thread.stop()` exists but is deprecated. It abruptly aborts execution, potentially mid-lock-acquisition. The state is corrupted. Don't use it.

Interruption is **cooperative** — the thread chooses when and how to respond.

## ThreadLocal

A field that has a separate value per thread:

```java
ThreadLocal<SimpleDateFormat> dateFormatter = ThreadLocal.withInitial(
    () -> new SimpleDateFormat("yyyy-MM-dd"));

// In any thread
dateFormatter.get().format(date);  // each thread has its own formatter
```

Use cases:
- Per-thread mutable utility objects (formatters, parsers).
- Per-request context (user ID, trace ID) that flows implicitly through a request handler.

Pitfalls:
- **Memory leaks in thread pools**: when a pooled thread runs many requests, ThreadLocal values can accumulate. Always `remove()` in a finally.
- **Hard to propagate across async boundaries**: ThreadLocal stays with the thread; if you hand work to another thread (executor), the context doesn't follow.

Modern Java has `ScopedValue` (Java 21+) which is safer for the per-request-context use case.

## UncaughtExceptionHandler

By default, an exception that escapes `run()` kills the thread silently (well, prints to stderr but doesn't propagate anywhere). To catch:

```java
Thread.setDefaultUncaughtExceptionHandler((t, e) -> {
    log.error("Thread {} died with exception", t.getName(), e);
});

// Or per-thread
thread.setUncaughtExceptionHandler((t, e) -> { /* ... */ });
```

A common production hygiene step. Without this, exceptions in worker threads silently disappear.

## Virtual threads (Java 21+)

The big shift in Java 21: **virtual threads** (Project Loom).

A virtual thread is a Thread, but **not** backed 1:1 by an OS thread. The JVM manages a small pool of OS threads ("carriers") and **schedules many virtual threads onto them**, suspending/resuming on blocking calls.

```java
Thread vt = Thread.startVirtualThread(() -> {
    // runs as a virtual thread
});

// Or
ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor();
ex.submit(task);
```

Implications:

- **Cheap**. You can have millions of virtual threads. An OS thread costs ~1MB stack; a virtual thread costs ~KBs.
- **Blocking is no longer expensive**. When a virtual thread blocks on I/O, the carrier thread can run another virtual thread.
- **Same Thread API**. Locks, ThreadLocal, etc. all still work.

When to use:
- **I/O-heavy server code** with many concurrent requests. Replace your bounded thread pool with `Executors.newVirtualThreadPerTaskExecutor()` and "one thread per request" becomes practical again.

When NOT to use:
- **CPU-bound work**. Virtual threads don't help; you still have the same number of cores. Use a fixed-size pool.
- **Code that holds locks for long periods**. Virtual threads can "pin" themselves to a carrier under `synchronized`. Use `ReentrantLock` instead (no pinning).
- **Native I/O that the JVM can't intercept**. Some JNI / native blocking still pins the carrier.

Virtual threads dramatically simplify the "should I use async or thread-per-request?" question for many Java services. Default to virtual threads + blocking style for new server code; only reach for reactive frameworks (Reactor, Mutiny) when you have a specific reason.

## Cost of platform threads (the pre-Loom model)

Pre-Loom, OS threads were expensive:
- ~1MB stack each.
- Context-switch cost: ~microseconds.
- A 32GB box can fit ~32k threads before running out of stack memory.

This is why **thread pools** with bounded sizes existed — you don't want to spawn a thread per request on a high-traffic server. The trade-off: bounded pool means requests queue or get rejected at peak load.

Virtual threads dissolve this trade-off for I/O-heavy workloads.

## Thread priority

```java
t.setPriority(Thread.MAX_PRIORITY);  // 10
t.setPriority(Thread.NORM_PRIORITY); // 5 (default)
t.setPriority(Thread.MIN_PRIORITY);  // 1
```

In theory, the JVM maps to OS priorities. In practice, **mostly ignored**. The OS doesn't reliably distinguish 10 levels of Java priority. Don't rely on this for behavior.

## Summary

| API | Use for |
|---|---|
| `Thread`, `Runnable` | Building blocks, but prefer `ExecutorService` |
| `Callable`, `Future` | Tasks with return values |
| `join()` | Wait for thread to finish |
| `sleep()` | Cooperative delay (not synchronization) |
| `interrupt()` + `isInterrupted()` | Cooperative cancellation |
| `ThreadLocal` | Per-thread state; `remove()` in finally with pools |
| Virtual threads | I/O-bound concurrency, Java 21+ |

Next: the Java Memory Model — what makes `volatile` necessary in the first place.
