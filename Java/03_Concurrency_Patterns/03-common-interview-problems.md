# 3.3 — Common Concurrency Interview Problems

> A guided tour of the problems that recur in senior-engineering interviews. For each: the canonical statement, the trap, and a clean Java solution. Don't memorize — understand the trade-offs.

## 1. Bounded Blocking Queue (from scratch)

**Statement**: Implement a bounded thread-safe queue with `put` and `take`, both blocking when full/empty respectively.

**Trap**: People reach for `notify` and `if`. Both are bugs — `notify` may wake the wrong-direction waiter; `if` doesn't handle spurious wakeups.

**Solution** — use `ReentrantLock` with two `Condition`s (`notFull`, `notEmpty`). Always wait in a `while` loop on the right condition; signal the right condition after the action. (Code in chapter 2.3.)

**The interview point**: demonstrate you understand why `Condition`s separated by direction is cleaner than one monitor with `notifyAll`.

## 2. Producer-Consumer (multiple producers, multiple consumers)

**Statement**: N producer threads, M consumer threads, shared queue.

**Trap**: People worry about coordinating producers among themselves and consumers among themselves. They don't have to coordinate — the queue's internal locking handles it.

**Solution**: just use `BlockingQueue.put` / `take`. Optionally a poison-pill or interrupt for shutdown.

**Interview point**: explain why an unbounded queue is dangerous (no backpressure). Always size your queue.

## 3. Readers-Writers Lock

**Statement**: Many readers can read concurrently; writers need exclusive access.

**Naïve attempt**: one mutex; everyone fights. Loses concurrency among readers.

**Solution**: `ReadWriteLock`:

```java
ReadWriteLock rw = new ReentrantReadWriteLock();

public V read(K k) {
    rw.readLock().lock();
    try { return map.get(k); }
    finally { rw.readLock().unlock(); }
}

public void write(K k, V v) {
    rw.writeLock().lock();
    try { map.put(k, v); }
    finally { rw.writeLock().unlock(); }
}
```

**Edge cases to discuss**:
- **Writer starvation**: a steady stream of readers may never let a writer in. Use a fair lock (`new ReentrantReadWriteLock(true)`) to prevent.
- **Reader starvation**: less common but possible the other way under writer-favoring policies.
- **Better alternative**: `StampedLock` (Java 8+) with optimistic reads — readers don't block at all in the optimistic path.

## 4. H2O Synchronization (CyclicBarrier classic)

**Statement**: Two threads represent H atoms; one represents O. Bond them into H₂O — every two H and one O should pass together; no atom passes alone.

**Trap**: Trying to use shared counters with `synchronized` is awkward (you need to know when 2H + 1O are all available simultaneously).

**Solution**: `CyclicBarrier`:

```java
CyclicBarrier barrier = new CyclicBarrier(3);
Semaphore hSem = new Semaphore(2);  // only 2 H at a time
Semaphore oSem = new Semaphore(1);  // only 1 O at a time

void hydrogen(Runnable release) throws InterruptedException, BrokenBarrierException {
    hSem.acquire();
    barrier.await();
    release.run();
    hSem.release();
}

void oxygen(Runnable release) throws InterruptedException, BrokenBarrierException {
    oSem.acquire();
    barrier.await();
    release.run();
    oSem.release();
}
```

`CyclicBarrier(3)` means three threads call `await`, then all three proceed together. Combined with semaphores limiting how many H/O are in flight, exactly 2H+1O reach the barrier each round.

## 5. Print Foo / Bar Alternately

**Statement**: Two threads. One should print "Foo" N times, the other "Bar" N times. They must alternate strictly: Foo, Bar, Foo, Bar, ...

**Solution** — Semaphores:

```java
class FooBar {
    private Semaphore fooLock = new Semaphore(1);
    private Semaphore barLock = new Semaphore(0);
    
    public void foo(Runnable printFoo) throws InterruptedException {
        for (int i = 0; i < n; i++) {
            fooLock.acquire();
            printFoo.run();
            barLock.release();
        }
    }
    
    public void bar(Runnable printBar) throws InterruptedException {
        for (int i = 0; i < n; i++) {
            barLock.acquire();
            printBar.run();
            fooLock.release();
        }
    }
}
```

`fooLock` starts available (Foo goes first). After Foo prints, releases `barLock` so Bar can go. After Bar, releases `fooLock`. The two semaphores ping-pong.

**Variants**: Print numbers 1..N with three threads (FizzBuzz threaded version). Same pattern, just more semaphores.

## 6. Dining Philosophers

**Statement**: Five philosophers sit at a round table. Between each pair, a chopstick. A philosopher needs **both adjacent chopsticks** to eat. Avoid deadlock and starvation.

**Naïve solution**: each picks up left, then right. Deadlock if everyone picks up left simultaneously (everyone holds left, waits for right forever).

**Solutions**:

### Resource ordering
Number chopsticks 0–4. Each philosopher always picks up the lower-numbered first.

```java
void eat(int leftChopstick, int rightChopstick) {
    int first  = Math.min(leftChopstick, rightChopstick);
    int second = Math.max(leftChopstick, rightChopstick);
    
    synchronized (chopsticks[first]) {
        synchronized (chopsticks[second]) {
            // eat
        }
    }
}
```

Breaks the circular wait condition. No deadlock.

### Asymmetric
Four philosophers grab left first; one grabs right first. Breaks symmetry → breaks circular wait.

### Try-and-back-off
Grab left; `tryLock` on right; if fails, release left, sleep a random time, retry. Risk of livelock without jitter.

### Concurrent count limit
Allow at most 4 philosophers at the table at once (using a semaphore). With one chair always empty, at least one philosopher has both chopsticks available.

**Interview point**: discuss Coffman's four deadlock conditions and which solution breaks which.

## 7. Single Thread Singleton (Double-Checked Locking)

**Statement**: Implement a thread-safe lazy singleton.

**Trap**: The classic double-checked-locking is **broken** without `volatile` because of the JMM (chapter 2.2).

**Correct (DCL)**:

```java
public class Singleton {
    private static volatile Singleton instance;
    
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

**Cleaner**: initialization-on-demand holder.

```java
public class Singleton {
    private Singleton() {}
    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }
    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

JVM class-loading semantics guarantee lazy + thread-safe.

**Interview point**: explain why `volatile` is necessary in DCL. Bonus: mention the holder pattern as the cleaner alternative.

## 8. Bounded Concurrency with Semaphore

**Statement**: Allow at most N concurrent calls to an expensive API.

**Solution**:

```java
Semaphore sem = new Semaphore(10);

public Result call() throws InterruptedException {
    sem.acquire();
    try {
        return expensiveApi();
    } finally {
        sem.release();
    }
}
```

That's it. The semaphore caps concurrency.

## 9. Rate Limiting with Token Bucket

**Statement**: Allow at most N requests per second.

**Solution** — token bucket using a `Semaphore` + a scheduler:

```java
class TokenBucket {
    private final Semaphore tokens;
    private final int capacity;
    
    public TokenBucket(int capacity, int refillPerSecond) {
        this.capacity = capacity;
        this.tokens = new Semaphore(capacity);
        
        ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();
        scheduler.scheduleAtFixedRate(() -> {
            int needed = capacity - tokens.availablePermits();
            if (needed > 0) tokens.release(Math.min(needed, refillPerSecond));
        }, 1, 1, TimeUnit.SECONDS);
    }
    
    public boolean tryAcquire() {
        return tokens.tryAcquire();
    }
}
```

Or use Guava's `RateLimiter` which handles this elegantly with smoothing.

## 10. Async Future Chaining

**Statement**: Fetch user → fetch profile → enrich with social → return combined. Each step is an async call.

**Solution** — `CompletableFuture`:

```java
public CompletableFuture<EnrichedProfile> enrich(String userId) {
    return fetchUser(userId)
        .thenCompose(user -> fetchProfile(user.id))
        .thenCombine(fetchSocial(userId), this::enrich)
        .exceptionally(ex -> defaultProfile());
}
```

**Interview points**:
- `thenApply` vs `thenCompose`: `thenApply` accepts a function returning a value; `thenCompose` accepts a function returning a `CompletableFuture` (flatMap).
- Always pass an explicit `Executor` to async stages.
- `exceptionally` recovers; `handle` lets you observe both success and failure.

## 11. Atomic Counter Without Locking

**Statement**: A shared counter incremented by many threads.

**Solutions**:

| Approach | Why |
|---|---|
| `synchronized` block | Works but slow under contention. |
| `AtomicInteger.incrementAndGet()` | CAS-based, lock-free. Default choice. |
| `LongAdder` | Best under heavy contention. Sacrifices read consistency for write speed. |

```java
LongAdder counter = new LongAdder();
counter.increment();
long current = counter.sum();   // may be slightly stale under concurrent writes
```

**Interview point**: under low/medium contention, `AtomicInteger` wins. Under heavy contention, `LongAdder` wins by spreading writes across multiple cells.

## 12. Detecting Deadlock at Runtime

**Statement**: Write code that detects a deadlock has occurred.

**Solution** — JMX:

```java
ThreadMXBean bean = ManagementFactory.getThreadMXBean();
long[] deadlocked = bean.findDeadlockedThreads();
if (deadlocked != null) {
    ThreadInfo[] info = bean.getThreadInfo(deadlocked);
    // log thread names + stack traces
}
```

Run this periodically as a health check. If non-null, deadlock has occurred — alert.

## 13. Implement a Thread-Safe LRU Cache

**Statement**: Most-recently-used items kept; oldest evicted.

**Naïve**: `Collections.synchronizedMap(new LinkedHashMap)`. Works but coarse — every operation locks.

**Better**: `ConcurrentHashMap` + `ConcurrentLinkedQueue` of access order. Doable but tricky.

**Better still**: just use a real LRU library — Caffeine, Guava Cache. Production-grade, much better than rolling your own.

**Interview point**: focus on the invariants — eviction order matches access order. Discuss trade-offs: strict LRU is expensive; approximate LRU (W-TinyLFU, used by Caffeine) is faster and often better in practice.

## 14. Bound a Worker Pool's Submission Rate

**Statement**: Producers shouldn't be allowed to overwhelm consumers.

**Solution**: bounded queue + `CallerRunsPolicy`:

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    8, 16, 60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(1000),
    Executors.defaultThreadFactory(),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

When queue is full, the submitter runs the task themselves. Producer slows down naturally.

## 15. Future with Timeout and Cancellation

**Statement**: Run a task with a max time bound; cancel if exceeded.

**Solution**:

```java
Future<Result> future = pool.submit(task);
try {
    Result r = future.get(5, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    future.cancel(true);  // interrupt the task
    // handle timeout
}
```

**`cancel(true)` vs `cancel(false)`**:
- `true`: interrupt the executing thread. The task must check `Thread.interrupted()` to actually stop.
- `false`: only prevents starting if not yet started. Doesn't affect running tasks.

**Pitfall**: tasks doing blocking work that doesn't respond to interruption (some native code) can't be canceled. Design tasks to be interruptible.

## Tactics for the interview

Beyond specific problems:

1. **State the invariants first**. "The queue must always satisfy size ∈ [0, capacity]. `take` must only see items put before it."
2. **Reach for `BlockingQueue` / `Semaphore` / `CountDownLatch` before rolling your own**. Show familiarity with the JDK.
3. **Always wait in `while`**. The interviewer will probably ask "why not `if`?" Be ready to explain spurious wakeups.
4. **Discuss starvation and fairness** when relevant. Most don't volunteer this; it impresses.
5. **Talk about `synchronized` vs `Lock`**. Know when each is appropriate.
6. **Volatile vs Atomic vs Lock** — the visibility / atomicity matrix from chapter 2.2.
7. **Modern Java**: mention virtual threads (Java 21+) when the problem is about thread cost.

## Closing thought

These problems are old. The Java patterns have evolved over 25 years; the underlying concepts haven't. If you understand:
- Locks and what they protect.
- Condition variables and `while`-loops.
- The JMM at a working level (visibility via `synchronized` / `volatile`).
- BlockingQueue, Semaphore, CountDownLatch as composition primitives.
- When CAS / Atomic helps and when it doesn't.

...you can derive every solution above. Don't memorize templates. Understand the building blocks.

End of Chapter 3 and the concurrency half of the book. Next: Kubernetes operations.
