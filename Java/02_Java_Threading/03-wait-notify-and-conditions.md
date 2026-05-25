# 2.3 — `wait` / `notify` and `Condition` Variables

> Locks alone give you mutual exclusion but no way to **wait for something to be true**. For that you need condition variables: "I have the lock; the condition isn't true; release the lock, sleep, and re-acquire when someone signals me." Java's two flavors: the old `Object.wait/notify` and the modern `Condition` on a `Lock`.

## The problem condition variables solve

You hold a lock. You discover the condition you need isn't true. What now?

- **Spin** (busy-wait until it becomes true): wastes CPU.
- **Release and re-acquire periodically**: wastes CPU and adds latency.
- **Block until signaled**: the condition-variable answer.

A condition variable lets you:
1. Atomically release the lock and go to sleep.
2. Re-acquire the lock when signaled.

The atomicity is critical — if you released the lock, *then* slept, a signal could happen in between and you'd miss it.

## `Object.wait` and `notify`

Every Java `Object` has an associated monitor that supports `wait`, `notify`, `notifyAll`.

### The contract

- `obj.wait()` — must hold `obj`'s monitor (be inside `synchronized (obj)`). Atomically: releases the lock, waits. When notified (or interrupted, or spuriously woken), re-acquires the lock before returning.
- `obj.notify()` — wakes one arbitrary waiter on `obj`. Caller must hold `obj`'s monitor.
- `obj.notifyAll()` — wakes all waiters on `obj`.

### The producer-consumer template

```java
class BoundedBuffer<T> {
    private final Object lock = new Object();
    private final T[] buffer;
    private int count = 0, head = 0, tail = 0;
    
    public BoundedBuffer(int capacity) {
        buffer = (T[]) new Object[capacity];
    }

    public void put(T item) throws InterruptedException {
        synchronized (lock) {
            while (count == buffer.length) {
                lock.wait();
            }
            buffer[tail] = item;
            tail = (tail + 1) % buffer.length;
            count++;
            lock.notifyAll();  // wake any waiting consumers
        }
    }

    public T take() throws InterruptedException {
        synchronized (lock) {
            while (count == 0) {
                lock.wait();
            }
            T item = buffer[head];
            buffer[head] = null;
            head = (head + 1) % buffer.length;
            count--;
            lock.notifyAll();  // wake any waiting producers
            return item;
        }
    }
}
```

### Why `while`, not `if`

```java
while (count == buffer.length) {
    lock.wait();
}
```

Three reasons to use `while` not `if`:

1. **Spurious wakeups** — the JVM is allowed to return from `wait()` even without a `notify`. Rare in practice but legal.
2. **`notifyAll` wakes everyone** — when multiple consumers wake, only one can proceed; the others must re-check.
3. **State may have changed** — Mesa-style semantics. Between notify and re-acquisition, another thread may have changed the state.

Make it a hard habit: **always wait in a loop checking the condition.**

### `notify` vs `notifyAll`

| | When safe to use `notify` | Default |
|---|---|---|
| Single-condition queue (one waiting reason) | Yes | OK |
| Multiple conditions (e.g. notFull vs notEmpty on same lock) | No — could wake wrong thread | Use `notifyAll` |

`notifyAll` is the safe default. It costs a thundering-herd if many threads wake, but correctness > microoptimization.

If you need the efficiency of `notify`, use `Condition` instead (next section).

### `wait(timeout)`

```java
synchronized (lock) {
    long deadline = System.currentTimeMillis() + 1000;
    while (!condition) {
        long remaining = deadline - System.currentTimeMillis();
        if (remaining <= 0) break;
        lock.wait(remaining);
    }
}
```

A subtle thing: each iteration must compute the remaining time. `wait(timeout)` is not "wait at most this long total" — it's "wait at most this long this time, possibly spuriously waking up and starting fresh." You must track the deadline.

## `Condition` — the modern alternative

`java.util.concurrent.locks.Condition`, obtained from a `Lock`, replaces `wait`/`notify` with cleaner semantics.

```java
class BoundedBuffer<T> {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();
    private final T[] buffer;
    private int count = 0, head = 0, tail = 0;
    
    public BoundedBuffer(int capacity) {
        buffer = (T[]) new Object[capacity];
    }

    public void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (count == buffer.length) {
                notFull.await();
            }
            buffer[tail] = item;
            tail = (tail + 1) % buffer.length;
            count++;
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (count == 0) {
                notEmpty.await();
            }
            T item = buffer[head];
            buffer[head] = null;
            head = (head + 1) % buffer.length;
            count--;
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

### Why this is better than `wait`/`notify`

- **Multiple conditions per lock**. `notFull` and `notEmpty` are distinct. A producer signals `notEmpty` (consumers waiting), a consumer signals `notFull` (producers waiting). No risk of waking the wrong group.
- **`signal()` is safe**. Because each condition holds only the threads waiting for that condition, you can use `signal()` (one waiter) without correctness risk.
- **`awaitNanos`, `awaitUntil`** for deadline-based waits without manual time tracking.
- **`awaitUninterruptibly`** if you want to wait even when interrupted.

The translation table:

| `Object` | `Condition` |
|---|---|
| `wait()` | `await()` |
| `wait(ms)` | `await(time, unit)` or `awaitNanos(nanos)` |
| `notify()` | `signal()` |
| `notifyAll()` | `signalAll()` |

For new code: **use `Condition`**. The flexibility of multiple conditions per lock alone justifies it.

### A subtle gotcha

`Condition.await()` must be called while holding the associated `Lock`. If you forget:

```java
notFull.await();  // not holding the lock — throws IllegalMonitorStateException
```

Always `lock.lock()` → `try { ... condition.await() ... } finally { lock.unlock(); }`.

## Patterns built on condition variables

The JDK provides higher-level primitives that internalize condition variables. Prefer these when they fit:

### CountDownLatch

> "Wait until N events have happened."

```java
CountDownLatch latch = new CountDownLatch(3);

// Worker threads
new Thread(() -> { doWork(); latch.countDown(); }).start();
new Thread(() -> { doWork(); latch.countDown(); }).start();
new Thread(() -> { doWork(); latch.countDown(); }).start();

// Main
latch.await();  // wait for all 3 to count down
```

One-shot: cannot reset. Use for "wait until startup is complete," "wait until all workers signal done," etc.

### CyclicBarrier

> "All N parties wait until they all arrive, then all release together."

```java
CyclicBarrier barrier = new CyclicBarrier(4);

for (int i = 0; i < 4; i++) {
    new Thread(() -> {
        prep();
        barrier.await();  // wait for all 4
        sync();           // all start together
    }).start();
}
```

Reusable: after release, you can wait again. Used for phased parallel computations.

### Semaphore

Already discussed — counting-permit primitive.

### Phaser

A more flexible barrier; supports dynamic parties and multiple phases. Used in fork-join and tree-structured computations.

### Exchanger

Two threads exchange data:

```java
Exchanger<List<Item>> ex = new Exchanger<>();

// Thread A
List<Item> ourList = ...;
List<Item> theirList = ex.exchange(ourList);

// Thread B
List<Item> ourList = ...;
List<Item> theirList = ex.exchange(ourList);
```

Niche but useful for pipeline-stage exchange.

## When NOT to use `wait`/`notify` or `Condition`

If you're building producer-consumer: use `BlockingQueue`. Don't write your own.

If you're waiting on N events: `CountDownLatch`.

If you're waiting on rendezvous: `CyclicBarrier` or `Phaser`.

If you're rate-limiting: `Semaphore`.

`wait`/`notify`/`Condition` is the right tool for **custom synchronization primitives** that the JDK doesn't already provide. For everything else, reach for the JDK's wrappers.

## Common bugs

1. **Calling `notify`/`signal` without holding the lock**. Throws `IllegalMonitorStateException`.

2. **Calling `wait`/`await` without holding the lock**. Same error.

3. **Forgetting the `while` loop**. The classic Mesa-monitor bug.

4. **Using `Object.wait` on a `Condition`'s underlying lock** (or vice versa). Mix and match: pick one model and stick to it.

5. **Notifying the wrong condition with `notify`**. When you only have `Object.notify`, multiple condition predicates on the same monitor are unsafe with `notify` — always use `notifyAll`, or migrate to `Condition`.

6. **Releasing the lock before signaling**. `notify`/`signal` doesn't release the lock — but you should signal *before* exiting the lock if waiters might immediately enter, to be efficient. Modern JVMs handle either order well.

## Summary

| API | Built for |
|---|---|
| `Object.wait/notify` | Legacy; minimal cases |
| `Lock.Condition` | All custom condition signaling |
| `CountDownLatch` | One-shot N events |
| `CyclicBarrier` | Rendezvous of N parties, reusable |
| `Semaphore` | Counting permit |
| `BlockingQueue` | Producer-consumer |
| `Phaser` | Flexible multi-phase barrier |
| `Exchanger` | Two-thread data exchange |

End of Chapter 2. Next: concurrency patterns — producer-consumer, thread pools, classic problems.
