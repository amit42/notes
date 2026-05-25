# 1.2 — Synchronization, Mutexes, Semaphores

> When multiple threads share state, you need primitives to coordinate access. Three foundational primitives: **mutex** (mutual exclusion), **semaphore** (counting access), and **monitor** (object-encapsulated lock + condition). Java offers all three, layered on top of low-level OS facilities. The language-level shortcuts (`synchronized`, `wait`/`notify`) are the most common; the `java.util.concurrent` versions are more flexible.

## Mutex — the simplest primitive

A **mutex** ("mutual exclusion") allows only one thread at a time to hold it. Use cases:

```
acquire(mutex)
  // critical section — only this thread is here
release(mutex)
```

If another thread tries to acquire while held, it **blocks** until released.

In Java, the primitive way is `synchronized`:

```java
private final Object lock = new Object();
private int counter = 0;

public void increment() {
    synchronized (lock) {
        counter++;
    }
}
```

While one thread is inside the `synchronized` block, no other thread can enter any block on the same lock object.

### `synchronized` on methods

Two shorter forms:

```java
public synchronized void increment() {
    counter++;
}
// equivalent to synchronized (this) { counter++; }

public static synchronized void log(String msg) {
    history.add(msg);
}
// static: lock is the Class object (here, MyClass.class)
```

### Reentrant locks

Java's `synchronized` is **reentrant** — the same thread can re-acquire a lock it already holds without deadlocking itself.

```java
public synchronized void outer() {
    inner();  // re-acquires the same lock; OK
}

public synchronized void inner() {
    counter++;
}
```

This matters because mutual recursion or callbacks within the same object would otherwise deadlock.

## Semaphores — counting access

A **semaphore** is a mutex that allows N concurrent holders instead of 1. The semaphore has a count; `acquire` decrements (blocking if 0), `release` increments.

```java
Semaphore connectionPool = new Semaphore(10);  // 10 simultaneous holders

public void doWork() throws InterruptedException {
    connectionPool.acquire();   // wait if 10 already in use
    try {
        // use a connection
    } finally {
        connectionPool.release();
    }
}
```

Use cases:
- **Limit concurrency**: max N database connections, max N parallel downloads.
- **Resource pool**: N identical instances to share.
- **Throttling**: max N requests per unit time (combine with a periodic refill).

A semaphore with initial count `1` is effectively a **binary semaphore** — a mutex but without ownership tracking. This subtle difference means a different thread can release it than acquired it. Useful for some signalling patterns; mostly an antipattern.

## ReentrantLock — the modern alternative

`synchronized` is simple but limited. `java.util.concurrent.locks.ReentrantLock` is more flexible:

```java
private final ReentrantLock lock = new ReentrantLock();

public void increment() {
    lock.lock();
    try {
        counter++;
    } finally {
        lock.unlock();
    }
}
```

The verbosity buys you:

- **`tryLock()`** — non-blocking attempt; returns true/false. Avoids deadlock when you can fall back.
- **`tryLock(timeout)`** — bounded wait.
- **`lockInterruptibly()`** — abandon the wait if interrupted.
- **Fairness** — `new ReentrantLock(true)` grants in FIFO order (default is non-fair, faster but potentially starving).
- **Multiple condition variables** — see below.

Use `synchronized` for simple cases. Reach for `ReentrantLock` when you need any of these features.

### ReadWriteLock

When reads vastly outnumber writes:

```java
ReadWriteLock rw = new ReentrantReadWriteLock();

public Value read(Key k) {
    rw.readLock().lock();
    try { return map.get(k); }
    finally { rw.readLock().unlock(); }
}

public void write(Key k, Value v) {
    rw.writeLock().lock();
    try { map.put(k, v); }
    finally { rw.writeLock().unlock(); }
}
```

Multiple readers can hold the read lock concurrently. Writers are exclusive. Good for read-heavy caches.

Even better for many cases: `StampedLock` (Java 8+) with optimistic-read mode.

## Volatile — the lightweight signal

`volatile` is not a lock — it's a visibility guarantee. A `volatile` field:

1. Reads see the latest write from any thread.
2. Writes are immediately visible to other threads.
3. No reordering of `volatile` reads/writes by the compiler.

Use cases:

```java
private volatile boolean stop = false;

public void run() {
    while (!stop) {
        doWork();
    }
}

public void shutdown() {
    stop = true;  // visible to the running thread immediately
}
```

What `volatile` does NOT give you:
- **Atomicity** of compound operations. `volatile int counter; counter++;` is still racy (read-modify-write isn't atomic).
- **Mutual exclusion**. Two threads can write at the same time; the last writer wins.

If you need atomicity on a counter: use `AtomicInteger` instead.

## Atomics — lock-free single-variable updates

`java.util.concurrent.atomic` provides single-variable atomic operations using CPU-level CAS (compare-and-swap) instructions:

```java
AtomicInteger counter = new AtomicInteger(0);

counter.incrementAndGet();    // atomic ++
counter.compareAndSet(5, 10); // if currently 5, set to 10; atomically
counter.getAndAdd(7);         // atomic +=7
```

Faster than locking for simple updates. The mental model: hardware-level locking, scoped to a single memory location.

Beyond `AtomicInteger` / `AtomicLong` / `AtomicReference`:

- **`AtomicReferenceArray`** — atomic operations on array elements.
- **`LongAdder` / `LongAccumulator`** — for very hot contended counters (faster than `AtomicLong` under contention).

## The classic problems

Three problems that recur in concurrency design:

### Producer-consumer

A producer puts items into a queue; a consumer takes them out. Both run concurrently.

Naive solution would race on the queue. Correct solution: a thread-safe queue with blocking:

```java
BlockingQueue<Item> queue = new ArrayBlockingQueue<>(100);

// Producer
queue.put(item);  // blocks if full

// Consumer
Item item = queue.take();  // blocks if empty
```

The `BlockingQueue` interface (and its implementations `ArrayBlockingQueue`, `LinkedBlockingQueue`, `SynchronousQueue`, etc.) hide all the wait/notify mechanics.

Covered in depth in chapter 3.1.

### Reader-writer

Many readers can read concurrently; writers need exclusive access.

Solution: `ReadWriteLock` (above) or `StampedLock`.

### Dining philosophers

Five philosophers, five chopsticks; each needs two adjacent chopsticks to eat. Naive solution (always pick up left first, then right) deadlocks (everyone holds left, waits for right).

Solutions:
- **Resource ordering**: number the chopsticks; always pick the lower-numbered first.
- **Asymmetric**: one philosopher reaches right-first; everyone else left-first.
- **Try-and-back-off**: pick up left; try-lock right; if fails, release left and retry.

It's a classic teaching example of deadlock and how lock-ordering disciplines avoid it.

## Lock acquisition patterns

A few practical rules:

### Always pair lock/unlock in try-finally

```java
lock.lock();
try {
    // ...
} finally {
    lock.unlock();
}
```

If you skip the try-finally and an exception fires, the lock is held forever. The `synchronized` keyword does this automatically.

### Keep critical sections small

Hold the lock for the minimum time needed. Long critical sections serialize everything; they kill concurrency.

```java
// Bad
synchronized (lock) {
    Item item = computeExpensive();  // doesn't need the lock
    shared.add(item);                // needs the lock
}

// Good
Item item = computeExpensive();
synchronized (lock) {
    shared.add(item);
}
```

### Never call user code under a lock

```java
synchronized (lock) {
    listener.onEvent(item);  // who knows what this does
}
```

The listener might call back into your code, acquire another lock, block on I/O, etc. — opening you to deadlocks and unbounded stalls. Compute or copy outside; call user code outside.

### Use a different lock for unrelated state

```java
// Bad — one lock for everything
public synchronized void incA() { a++; }
public synchronized void incB() { b++; }

// Good — separate locks
private final Object lockA = new Object();
private final Object lockB = new Object();
public void incA() { synchronized (lockA) { a++; } }
public void incB() { synchronized (lockB) { b++; } }
```

Frees unrelated calls to run in parallel.

## What about `wait` and `notify`?

These are the lowest-level synchronization primitives. They're how Java's monitors work. Covered in chapter 2.3.

For now, know: `wait`/`notify` let a thread block until another thread signals a condition. They're called *under* a `synchronized` block.

## Summary

| Primitive | When to use |
|---|---|
| `synchronized` | Default for simple mutual exclusion. Works everywhere. |
| `ReentrantLock` | When you need tryLock, timeouts, multiple conditions, fairness. |
| `Semaphore` | Limiting concurrent access to N. |
| `ReadWriteLock` / `StampedLock` | Read-heavy workloads. |
| `volatile` | A boolean flag, a publisher-of-reference, single-variable visibility. |
| `AtomicInteger` etc. | Lock-free single-variable counters and CAS loops. |
| `BlockingQueue` | Producer-consumer. Use instead of building your own queue. |
| `wait`/`notify` | Almost never directly. Use `Condition` on a `Lock` instead. |

Next: deadlocks, races, monitors.
