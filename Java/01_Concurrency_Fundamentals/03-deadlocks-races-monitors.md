# 1.3 — Deadlocks, Race Conditions, Monitors

> The bugs unique to concurrent code don't fail predictably. They show up under load, on specific schedulers, after deploys. Three classic failure modes: **deadlock**, **race condition**, and **monitor mismanagement**. Understand each, recognize them in code, and have defensive patterns ready.

## Deadlock

Two or more threads each holding a lock the other needs. Each waits forever; nothing progresses.

```java
Object lockA = new Object();
Object lockB = new Object();

// Thread 1
synchronized (lockA) {
    synchronized (lockB) {  // waits for Thread 2 to release lockB
        // ...
    }
}

// Thread 2
synchronized (lockB) {
    synchronized (lockA) {  // waits for Thread 1 to release lockA
        // ...
    }
}
```

If both threads reach the inner synchronized first, both block forever.

### Coffman's four conditions

Deadlock requires **all four** to hold (Coffman 1971):

1. **Mutual exclusion** — at least one resource held in non-shareable mode.
2. **Hold and wait** — a thread holds resources while waiting for others.
3. **No preemption** — resources can't be forcibly taken away.
4. **Circular wait** — a cycle in the wait-for graph.

Break **any one** and you can't deadlock.

### Prevention strategies

1. **Lock ordering** — always acquire locks in a consistent order. Eliminates circular wait.
2. **Try-lock + back off** — `tryLock(timeout)`; if it fails, release everything and retry. Eliminates hold-and-wait.
3. **Single big lock** — only one lock to acquire, so no circular wait possible. Limits concurrency.
4. **Lock-free / message-passing** — avoid shared mutable state with locks altogether.

### Lock ordering — the most common solution

```java
// Order by hashCode (or any consistent ordering)
Object first, second;
if (System.identityHashCode(lockA) < System.identityHashCode(lockB)) {
    first = lockA; second = lockB;
} else {
    first = lockB; second = lockA;
}

synchronized (first) {
    synchronized (second) {
        // ... transfer logic ...
    }
}
```

Classic example: bank transfers. Acquire the lower-numbered account lock first.

### Detecting deadlock at runtime

A live deadlock makes threads stuck forever. To diagnose:

```bash
# Get a thread dump
jstack <pid>
# Or kill -3 <pid>

# Look for: "Found one Java-level deadlock"
```

`jstack` analyzes lock relationships and flags deadlocks explicitly. Also: `jconsole`, `VisualVM`.

In production: enable thread dumps; alarm if any deadlocks detected.

## Livelock

Threads keep changing state but make no progress. They're alive but not productive.

Example: two threads each politely back off when contention is detected. Both back off; both retry; both back off; ...

```java
// Pseudo-livelock
while (true) {
    if (other.busy) {
        sleep(random); // back off
        continue;
    }
    if (tryDo()) break;
}
```

Solutions: **exponential backoff with jitter**. Random delays at increasing durations. Eventually one wins.

This is the same pattern as Ethernet's CSMA/CD — collision detected, both back off random durations.

## Starvation

A thread is "alive" but can't make progress because higher-priority threads always preempt it.

Sources of starvation:
- **Priority inversion**: a low-priority thread holds a lock; a higher-priority thread waits. (Classic Mars Pathfinder bug.)
- **Unfair locks**: many threads contend; the same one always wins.
- **Read-write locks**: continuous readers starve writers (or vice versa, depending on policy).

Defenses:
- **Fair locks** — `new ReentrantLock(true)`. FIFO grant order. Slower throughput but no starvation.
- **Priority inheritance** — a thread holding a lock temporarily inherits the priority of the highest waiter. (JVM doesn't do this automatically; OS does, on real-time systems.)

## Race condition vs data race

Often conflated but distinct.

### Data race

Two threads access the same memory location, at least one writes, no synchronization between them. Detectable.

```java
int counter = 0;       // shared
// thread 1: counter++
// thread 2: counter++
// → data race
```

The Java memory model declares behavior undefined under data races. Effects can be wild: tearing (half-written values), reordering, perpetual stale reads.

### Race condition (general)

Program correctness depends on timing of unsynchronized events.

```java
// no data race — each call is synchronized
if (!map.containsKey(key)) {  // atomic
    map.put(key, value);      // atomic
}
// but the combination isn't atomic — race condition
```

Both atomic individually; the **combination** is racy. The thread that "wins" the check-then-act is timing-dependent.

The fix: atomic composite operations:

```java
map.putIfAbsent(key, value);  // atomic combined check-then-put
```

`ConcurrentHashMap` provides these atomic compound operations: `putIfAbsent`, `replace`, `compute`, `computeIfAbsent`.

## Monitors

A **monitor** is a synchronization construct that bundles:
1. A lock (for mutual exclusion).
2. One or more **condition variables** (for signaling between threads).

Java's monitor: every `Object` has an associated monitor. Accessed via `synchronized` + `wait`/`notify`.

```java
Object lock = new Object();

synchronized (lock) {
    while (!condition) {
        lock.wait();      // releases lock, waits to be notified
    }
    // condition is now true
}

// Elsewhere
synchronized (lock) {
    condition = true;
    lock.notifyAll();  // wakes all waiters
}
```

### The wait/notify protocol

Subtleties that often trip up beginners:

1. **`wait()` releases the lock and goes to sleep atomically**. Without this atomicity, you'd race between releasing the lock and waiting.

2. **`wait()` must be called inside `synchronized`** on the same object.

3. **Always `wait()` in a loop**, never an `if`:

```java
// Wrong — spurious wakeups exist
if (!condition) lock.wait();

// Correct
while (!condition) lock.wait();
```

Spurious wakeups can happen — `wait` can return without anyone calling `notify`. Always re-check the condition.

4. **`notify()` vs `notifyAll()`**:
   - `notify()` wakes one waiter (which one isn't specified — could starve some).
   - `notifyAll()` wakes all waiters; they re-contend for the lock.

   When in doubt, `notifyAll()`. The cost is small; correctness is more important.

5. **`notify` doesn't release the lock**. The signaled thread doesn't run until the signaller exits the `synchronized` block.

### Mesa vs Hoare monitors

Two schools of monitor semantics:

| Style | When the signaled thread runs |
|---|---|
| **Hoare** | Immediately. Signaller is suspended until signaled thread exits the monitor. |
| **Mesa** | Eventually. Signaled thread is queued; reacquires the lock at some later point. |

Java is **Mesa-style**. That's why you must `wait` in a loop — between `notify` and the waiter re-running, conditions may have changed. The signaled thread can't trust the condition is still true.

### `Condition` — the modern alternative

`Lock` objects offer `Condition` objects, which work like `wait`/`notify` but on an explicit lock:

```java
ReentrantLock lock = new ReentrantLock();
Condition notFull = lock.newCondition();
Condition notEmpty = lock.newCondition();

// Producer
lock.lock();
try {
    while (queue.full()) notFull.await();
    queue.add(item);
    notEmpty.signal();
} finally {
    lock.unlock();
}

// Consumer
lock.lock();
try {
    while (queue.empty()) notEmpty.await();
    Item item = queue.take();
    notFull.signal();
} finally {
    lock.unlock();
}
```

Advantages over `wait`/`notify`:
- **Multiple conditions per lock**. One condition for `notFull`, one for `notEmpty`. Signal the right one; no spurious wakeups for the wrong condition.
- **Explicit lock control**.
- **Interruptible wait**.

For new code: prefer `Condition` over `wait`/`notify`.

## Defensive checklist

When you write threaded code, verify:

1. **Shared mutable state identified**. Every field touched by multiple threads.
2. **All access synchronized**. Reads and writes both, under the same lock.
3. **No nested locks**, or consistent lock order if you must nest.
4. **No user code under locks** (callbacks, listeners, I/O).
5. **Critical sections short**. Compute outside; mutate inside.
6. **All waits in loops** (re-check condition after `wait`).
7. **Test under contention**. Single-threaded tests don't catch concurrency bugs.

## Tools

- **`jstack` / `jcmd`** — runtime thread dumps; deadlock detection.
- **VisualVM** — visual thread inspection.
- **JIT'd race detectors** — Java has fewer mature tools than C/C++/Go. Some commercial tools exist; otherwise, careful design + stress testing.
- **`@GuardedBy("lock")`** annotation (JCIP / JSR-305) — documents which lock protects a field. Some static analyzers can verify.

## Summary

| Bug | Cause | Defense |
|---|---|---|
| Deadlock | Locks acquired in different orders | Lock ordering; tryLock+backoff |
| Livelock | Threads keep yielding to each other | Randomized backoff |
| Starvation | Some thread never gets resource | Fair locks; priority inheritance |
| Data race | Unsynchronized access to shared state | Lock or atomic |
| Race condition | Composite operation not atomic | Use atomic compound ops or wrap with lock |
| Monitor bug | wait in if instead of while | Always while; understand Mesa semantics |

End of Chapter 1. Next: Java's threading model.
