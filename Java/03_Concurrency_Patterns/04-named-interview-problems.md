# 3.4 — Named Interview Problems: Walked-Through Case Studies

> Chapter 3.3 catalogued the recurring problems at a high level. This chapter walks through the **named** problems — the ones with proper nouns ("Uber Ride," "Barber Shop," "H2O Synchronization") that every senior Java concurrency interview will draw from. For each: the problem statement, the primitives to reach for, a working implementation, common interviewer variants, and the pitfalls that cost candidates the offer.
>
> These are interview pieces. Don't memorize the code — internalize the **decision** in each one: which primitive, why, and what would break with a wrong one.

## 1. Blocking Queue / Bounded Buffer (from scratch)

**Problem**. Implement a bounded thread-safe queue with `enqueue(T)` and `dequeue() -> T` that block on full and empty respectively. **Don't use `java.util.concurrent.BlockingQueue`** — implement it.

**Primitives**. `synchronized` + `wait`/`notifyAll`, OR `ReentrantLock` + two `Condition`s.

**Implementation** — `ReentrantLock` with two conditions (the cleaner version):

```java
public class BoundedBuffer<T> {
    private final Object[] buf;
    private int head = 0, tail = 0, size = 0;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull  = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    public BoundedBuffer(int capacity) {
        this.buf = new Object[capacity];
    }

    public void enqueue(T item) throws InterruptedException {
        lock.lock();
        try {
            while (size == buf.length) notFull.await();   // while, not if
            buf[tail] = item;
            tail = (tail + 1) % buf.length;
            ++size;
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    @SuppressWarnings("unchecked")
    public T dequeue() throws InterruptedException {
        lock.lock();
        try {
            while (size == 0) notEmpty.await();
            T item = (T) buf[head];
            buf[head] = null;
            head = (head + 1) % buf.length;
            --size;
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

**Variants the interviewer asks**:
- "Now with multiple producers and consumers" — works as-is; the per-`Condition` `signal` is fine.
- "Now using `synchronized`+`wait`/`notify` instead" — you'd use one monitor with `notifyAll()` (not `notify` — `notify` can wake the wrong-direction waiter and deadlock the queue).
- "What if `put` and `take` had timeouts" — `notFull.awaitNanos(timeout)` / `awaitUntil(deadline)`.

**Pitfalls**:
- `if` instead of `while` — spurious wakeups will let a consumer dequeue from an empty buffer.
- Single `Condition` with `signal()` — may wake the wrong direction; with one `Condition` you must `signalAll()`.
- Forgetting `notFull.signal()` after dequeue — producers block forever.

## 2. Rate Limiting Using Token Bucket Filter

**Problem**. Bucket holds at most `MAX` tokens. Tokens refill at 1 per second. Threads call `getToken()` — blocks if no token available, otherwise consumes one and returns. Asked at Uber, Oracle.

**Primitives**. `synchronized` + `wait`. Cleverness: **don't spawn a refill thread**. Compute available tokens lazily from elapsed time.

**Implementation**:

```java
public class TokenBucketFilter {
    private final int maxTokens;
    private long lastRequestTime = System.currentTimeMillis();
    private long possibleTokens = 0;

    public TokenBucketFilter(int maxTokens) {
        this.maxTokens = maxTokens;
    }

    public synchronized void getToken() throws InterruptedException {
        possibleTokens += (System.currentTimeMillis() - lastRequestTime) / 1000;
        if (possibleTokens > maxTokens) possibleTokens = maxTokens;
        if (possibleTokens == 0) {
            wait(1000);                                // wait up to a second
            possibleTokens = 1;                        // by definition refilled
        }
        --possibleTokens;
        lastRequestTime = System.currentTimeMillis();
    }
}
```

The key insight: tokens accrue **without** a background thread. The next caller computes "how many would have arrived since last call" and uses one.

**Variants**:
- Smoothing — Guava's `RateLimiter` allows configurable warmup; tokens accrue continuously rather than in 1/s steps.
- Distributed rate limit — use Redis with Lua, not in-process.
- Per-user buckets — `ConcurrentHashMap<UserId, TokenBucketFilter>`.

**Pitfalls**:
- Spawning a refill thread — interviewer's test of judgment. Mentioning the lazy approach matters.
- Integer overflow on long-elapsed time computation — multiply / divide in long; cap to `maxTokens` immediately.
- Not handling the case `possibleTokens == 0` after waiting — assume the wait gave you exactly one.

## 3. Thread-Safe Deferred Callback

**Problem**. `registerCallback(Callback cb, long delaySeconds)` runs `cb` after `delaySeconds`. Multiple callbacks may be registered; closest-due fires first. **One worker thread** processes them.

**Primitives**. `PriorityQueue` (min-heap by due-time), `ReentrantLock` + `Condition`. (`ScheduledExecutorService` is the production answer but the interview point is to implement it.)

**Implementation**:

```java
public class DeferredCallbackExecutor {
    private final PriorityQueue<DueCallback> heap =
        new PriorityQueue<>(Comparator.comparingLong(c -> c.dueAtMs));
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition newWork = lock.newCondition();

    public void start() {
        Thread worker = new Thread(this::run);
        worker.setDaemon(true);
        worker.start();
    }

    public void registerCallback(Runnable cb, long delaySeconds) {
        long dueAt = System.currentTimeMillis() + delaySeconds * 1000L;
        lock.lock();
        try {
            heap.offer(new DueCallback(cb, dueAt));
            newWork.signal();                          // wake worker in case it's sleeping past us
        } finally {
            lock.unlock();
        }
    }

    private void run() {
        lock.lock();
        try {
            while (true) {
                while (heap.isEmpty()) newWork.await();
                long now = System.currentTimeMillis();
                DueCallback head = heap.peek();
                if (head.dueAtMs <= now) {
                    heap.poll();
                    lock.unlock();
                    try { head.cb.run(); }
                    finally { lock.lock(); }
                } else {
                    newWork.awaitNanos((head.dueAtMs - now) * 1_000_000L);
                }
            }
        } catch (InterruptedException ignored) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlock();
        }
    }

    private record DueCallback(Runnable cb, long dueAtMs) {}
}
```

**The critical bit**: when a *closer* callback is registered while the worker is sleeping for a *farther* one, the `signal()` wakes the worker; it re-evaluates the heap top.

**Variants**:
- "Use `DelayQueue` instead" — yes, that's the production answer. `DelayQueue<DelayedCallback>` + a single consumer.
- "What if `cb.run()` is slow / throws" — run it outside the lock (as shown); catch and log.
- Periodic callbacks — use a `ScheduledExecutorService` with `scheduleAtFixedRate`.

**Pitfalls**:
- Running `cb` while holding the lock — slow callbacks block all registrations.
- `wait()` for fixed durations — closer callbacks will be late.
- Forgetting the recheck after `await` — the new top might still be in the future.

## 4. Unisex Bathroom

**Problem**. A single bathroom. Either men or women, never both. At most 3 people at a time.

**Primitives**. State variable (`String inUseBy`), counter, `Semaphore`, `ReentrantLock` + `Condition`.

**Implementation**:

```java
public class UnisexBathroom {
    private String inUseBy = "none";        // "none" | "men" | "women"
    private int employeesInside = 0;
    private final Semaphore maxEmployees = new Semaphore(3);
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition genderChange = lock.newCondition();

    public void maleUseBathroom(String name) throws InterruptedException {
        lock.lock();
        try {
            while (inUseBy.equals("women")) genderChange.await();
            ++employeesInside;
            inUseBy = "men";
        } finally { lock.unlock(); }

        maxEmployees.acquire();
        useBathroom(name);
        maxEmployees.release();

        lock.lock();
        try {
            if (--employeesInside == 0) {
                inUseBy = "none";
                genderChange.signalAll();
            }
        } finally { lock.unlock(); }
    }

    public void femaleUseBathroom(String name) throws InterruptedException {
        // symmetric — swap "men"/"women"
    }

    private void useBathroom(String name) throws InterruptedException {
        Thread.sleep(3000);
    }
}
```

**Variants**:
- "Avoid starvation" — when one gender finishes, give the other gender priority for the next round. Track a queue or fairness counter.
- "What if a 4th person arrives during use" — they'll block on `maxEmployees.acquire()` until someone exits.

**Pitfalls**:
- Mixing the semaphore acquire **inside** the lock — deadlock (lock held while waiting for permit).
- `signal()` instead of `signalAll()` when gender changes — wakes one waiter; the others stay blocked.
- Forgetting `--employeesInside` on exception — use try/finally.

## 5. Implementing a Barrier

**Problem**. `Barrier(N)`. Each of `N` threads calls `await()`; the first `N-1` block until the `N`th arrives, then all proceed.

**Primitives**. `synchronized` + `wait`/`notifyAll`. Counter.

**Implementation**:

```java
public class Barrier {
    private final int totalThreads;
    private int waiting = 0;
    private int generation = 0;          // ← critical for reusability

    public Barrier(int totalThreads) { this.totalThreads = totalThreads; }

    public synchronized void await() throws InterruptedException {
        int gen = generation;
        ++waiting;
        if (waiting == totalThreads) {
            ++generation;                // start new generation
            waiting = 0;
            notifyAll();
        } else {
            while (gen == generation) wait();
        }
    }
}
```

**The generation counter** makes the barrier **reusable**. Without it, a thread that calls `await()` a second time before the previous batch fully exits could falsely satisfy a new round.

**Variants**:
- "What if a thread leaves between rounds and re-enters" — generation counter handles it.
- "Compare with `CyclicBarrier`" — same idea; `CyclicBarrier` also accepts a `Runnable` barrier action.
- "Compare with `CountDownLatch`" — one-shot vs reusable; latch counts to 0 then is done forever.
- "Compare with `Phaser`" — dynamic party count, multiple phases. More flexible, more complex.

**Pitfalls**:
- No generation counter — the second use of the barrier is racy.
- `notify()` instead of `notifyAll()` — only one thread wakes; rest stay blocked.
- Counting waiters with no lock — race condition.

## 6. Uber Ride Problem

**Problem**. Republicans and Democrats arrive for rides. A 4-seat car may carry all D, all R, or 2D+2R — **never** 1D+3R or 3D+1R (a fistfight). The 4th seated rider calls `drive()`.

**Primitives**. `Semaphore` (one per party with permit count gating mixed/pure), `ReentrantLock`, `CyclicBarrier(4)`.

**Implementation**:

```java
public class UberSeating {
    private int dems = 0, reps = 0;
    private final ReentrantLock lock = new ReentrantLock();
    private final Semaphore demsWaiting = new Semaphore(0, true);
    private final Semaphore repsWaiting = new Semaphore(0, true);
    private final CyclicBarrier barrier = new CyclicBarrier(4);

    public void seatDemocrat() throws Exception {
        lock.lock();
        boolean rider = false;
        try {
            ++dems;
            if (dems == 4) {                          // 4 Ds: all-D ride
                demsWaiting.release(3);
                dems -= 4;
                rider = true;
            } else if (dems >= 2 && reps >= 2) {      // 2D + 2R
                demsWaiting.release(1);
                repsWaiting.release(2);
                dems -= 2;
                reps -= 2;
                rider = true;
            } else {
                lock.unlock();                        // release before waiting
                demsWaiting.acquire();
            }
        } finally {
            if (rider) lock.unlock();
        }
        seated();
        barrier.await();
        if (rider) drive();                           // exactly one driver
    }

    public void seatRepublican() throws Exception {
        // symmetric
    }

    private void seated() { /* simulate */ }
    private void drive()  { /* simulate */ }
}
```

**Variants**:
- "What about starvation if R arrivals dominate" — fair semaphores or explicit FIFO ordering.
- "Add a 5th rider type" — generalize to "find any valid 4-combination."

**Pitfalls**:
- Calling `drive()` from every thread — must be exactly one.
- Holding the lock across `acquire()` — deadlock.
- Off-by-one on counter decrements — only the orchestrating thread (the one that found the valid group) consumes the slots.

## 7. Dining Philosophers

**Problem**. Five philosophers around a circular table; 5 forks between them. Each needs both adjacent forks to eat. Avoid deadlock and starvation.

**Primitives**. `Semaphore[]` (one per fork) — OR — a global table-mutex + per-philosopher condition variables — OR — the **resource-hierarchy** trick: pick up lower-indexed fork first.

**Implementation** — resource hierarchy (simplest correct solution):

```java
public class DiningPhilosophers {
    private final Semaphore[] forks;
    private final int N;

    public DiningPhilosophers(int n) {
        this.N = n;
        this.forks = new Semaphore[n];
        for (int i = 0; i < n; i++) forks[i] = new Semaphore(1);
    }

    public void philosopher(int id) throws InterruptedException {
        int leftFork  = id;
        int rightFork = (id + 1) % N;
        int first  = Math.min(leftFork, rightFork);
        int second = Math.max(leftFork, rightFork);

        while (!Thread.currentThread().isInterrupted()) {
            think();
            forks[first].acquire();
            forks[second].acquire();
            try { eat(); }
            finally {
                forks[second].release();
                forks[first].release();
            }
        }
    }
}
```

**Variants**:
- "Asymmetric" — `N-1` philosophers pick up left first; one picks up right first. Also breaks circular wait.
- "Concurrency limit" — semaphore allowing only `N-1` philosophers at the table; at least one always has both forks.
- "Try-and-back-off" — `tryAcquire(timeout)` with random retry. Risks livelock without jitter.

**Pitfalls**:
- Naive `acquire(left); acquire(right)` — every philosopher holds left and waits for right → deadlock.
- Asymmetric approach without proving fairness — one philosopher may starve.

## 8. Barber Shop

**Problem**. Shop with `N` waiting chairs + 1 barber chair. If barber sleeping and customer arrives — wake barber. If chairs full — customer leaves. Coordinate barber and customers.

**Primitives**. Counter (`waitingCustomers`), `Semaphore` (customers wait on; barber wait on), `ReentrantLock`.

**Implementation**:

```java
public class BarberShop {
    private static final int CHAIRS = 3;
    private int waitingCustomers = 0;
    private final ReentrantLock lock = new ReentrantLock();
    private final Semaphore customerReady = new Semaphore(0);   // barber waits on this
    private final Semaphore barberReady   = new Semaphore(0);   // customer waits on this
    private final Semaphore haircutDone   = new Semaphore(0);
    private final Semaphore leaveBarberChair = new Semaphore(0);

    public void customerWalksIn() throws InterruptedException {
        lock.lock();
        try {
            if (waitingCustomers == CHAIRS) return;  // leave; chairs full
            ++waitingCustomers;
        } finally { lock.unlock(); }

        customerReady.release();        // wake barber if asleep
        barberReady.acquire();          // wait for barber to call you

        getHairCut();

        haircutDone.release();          // tell barber you're done
        leaveBarberChair.acquire();     // barber confirms you can leave

        lock.lock();
        try { --waitingCustomers; }
        finally { lock.unlock(); }
    }

    public void barber() throws InterruptedException {
        while (true) {
            customerReady.acquire();    // sleep until a customer wakes us
            barberReady.release();      // call them
            cutHair();
            haircutDone.acquire();      // wait for customer's confirmation
            leaveBarberChair.release(); // dismiss them
        }
    }

    private void getHairCut() { /* simulate */ }
    private void cutHair()    { /* simulate */ }
}
```

**Variants**:
- Multiple barbers — array of barber-chair semaphores; customer claims the first available.
- Tip the barber more for priority — priority queue ordering.

**Pitfalls**:
- Not decrementing `waitingCustomers` until after the haircut — the count would over-include the customer currently in the barber chair.
- Skipping the `haircutDone`/`leaveBarberChair` handshake — the barber may start the next customer before the previous one has vacated the chair.

## 9. Ordered Printing (FooBar / Three-Threads-In-Order)

**Problem**. Three threads. T1 prints "First", T2 prints "Second", T3 prints "Third". Output must be `FirstSecondThird` regardless of thread start order.

**Primitives**. Two `Semaphore`s (or `CountDownLatch`es).

**Implementation**:

```java
public class OrderedPrinting {
    private final Semaphore secondReady = new Semaphore(0);
    private final Semaphore thirdReady  = new Semaphore(0);

    public void printFirst() {
        System.out.print("First");
        secondReady.release();
    }
    public void printSecond() throws InterruptedException {
        secondReady.acquire();
        System.out.print("Second");
        thirdReady.release();
    }
    public void printThird() throws InterruptedException {
        thirdReady.acquire();
        System.out.print("Third");
    }
}
```

**Variants — FooBar print N times alternately**:

```java
public class FooBar {
    private final int n;
    private final Semaphore fooLock = new Semaphore(1);
    private final Semaphore barLock = new Semaphore(0);

    public FooBar(int n) { this.n = n; }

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

`fooLock` starts with 1 permit (Foo runs first); `barLock` starts with 0. They ping-pong.

**Variants — Print Zero/Even/Odd to interleave `010203...`** — same pattern with three semaphores.

**Pitfalls**:
- Trying to do this with one mutex and a shared counter — works but is more code and harder to extend.
- Using `volatile` flags + busy-wait — burns CPU, never the right answer in interviews.

## 10. Build a Molecule (H2O Synchronization)

**Problem**. Many H and O threads arrive in any order. Group them as exactly 2H+1O, then release each group together. Excess threads wait. Must enforce 2:1 ratio strictly.

**Primitives**. `Semaphore`s for atom-arrival gating + `CyclicBarrier(3)` for joint release.

**Implementation**:

```java
public class H2OBuilder {
    private final Semaphore hSem = new Semaphore(2);    // up to 2 H concurrently
    private final Semaphore oSem = new Semaphore(1);    // up to 1 O concurrently
    private final CyclicBarrier bond = new CyclicBarrier(3);

    public void hydrogen(Runnable releaseH) throws Exception {
        hSem.acquire();
        bond.await();           // all 3 must arrive
        releaseH.run();
        hSem.release();
    }

    public void oxygen(Runnable releaseO) throws Exception {
        oSem.acquire();
        bond.await();
        releaseO.run();
        oSem.release();
    }
}
```

The semaphores ensure no more than 2H and 1O are in flight at any time; the barrier ensures all three reach the bond point before any proceeds. Each "bond" completes a molecule.

**Variants**:
- Hard interview move: do it **without** `CyclicBarrier`. Use `Phaser` (slightly cleaner) or hand-rolled latch + counters.
- "Multiple molecules in parallel" — already works; the semaphores reset after each release.
- Generalize to NH₃: `Semaphore` of 3 for H, of 1 for N, barrier of 4.

**Pitfalls**:
- Releasing the semaphores before the barrier — too many atoms enter, ratio broken.
- Forgetting the barrier reset is automatic for `CyclicBarrier` — that's its point; `CountDownLatch` wouldn't work here.

## 11. Fizz Buzz (Threaded)

**Problem**. Four threads. T-fizz prints "fizz" when number divisible by 3 only. T-buzz prints "buzz" when divisible by 5 only. T-fb prints "fizzbuzz" when divisible by 15. T-num prints the number otherwise. For `n = 15`: `1, 2, fizz, 4, buzz, fizz, 7, 8, fizz, buzz, 11, fizz, 13, 14, fizzbuzz`.

**Primitives**. Four `Semaphore`s; a single coordinator thread orchestrates which to wake — OR — `synchronized` + state variable.

**Implementation** — semaphore + coordinator:

```java
public class MultithreadedFizzBuzz {
    private final int n;
    private int current = 1;
    private final Semaphore fizzSem = new Semaphore(0);
    private final Semaphore buzzSem = new Semaphore(0);
    private final Semaphore fizzbuzzSem = new Semaphore(0);
    private final Semaphore numberSem = new Semaphore(0);
    private final Semaphore done = new Semaphore(0);

    public MultithreadedFizzBuzz(int n) { this.n = n; }

    // Coordinator releases the right semaphore for each i, then awaits done.
    public void coordinator() throws InterruptedException {
        for (int i = 1; i <= n; i++) {
            current = i;
            if (i % 15 == 0) fizzbuzzSem.release();
            else if (i % 3 == 0) fizzSem.release();
            else if (i % 5 == 0) buzzSem.release();
            else numberSem.release();
            done.acquire();
        }
    }

    public void fizz() throws InterruptedException {
        while (true) {
            fizzSem.acquire();
            if (current > n) { done.release(); return; }
            System.out.print("fizz,");
            done.release();
        }
    }
    // buzz(), fizzbuzz(), number() are symmetric
}
```

The **coordinator pattern** is the cleanest: one thread decides per `i` which printer to wake, then waits for it to finish before moving to `i+1`. Without a coordinator, every printer would need to inspect `current` and only the matching one would print — workable but more code.

**Variants**:
- No coordinator allowed — each thread loops over `current`, prints if it matches its condition, increments `current`. Use a single shared lock + `Condition`.
- General "print number series with N filter threads" — same pattern.

**Pitfalls**:
- Multiple printers waking on the same `i` and racing on `current` — only one should print per number.
- Off-by-one — `current` and `i` must align; the coordinator updates `current` before releasing.

## Closing thoughts

These problems are linguistically diverse but use a small toolkit:

- **`BlockingQueue` / `ReentrantLock` + `Condition`** for bounded buffers and signaling.
- **`Semaphore`** for capacity (up-to-N constraints) and turn-taking.
- **`CyclicBarrier` / `Phaser` / `CountDownLatch`** for joint-arrival and one-shot signaling.
- **`PriorityQueue` + lock + condition** for "wake on smallest due time."

For interviews:

1. **Name the primitive first**, then write code. "I'll use two `Condition`s on a single `ReentrantLock` because I need direction-aware signaling."
2. **State invariants explicitly**. "The counter never exceeds the capacity. The lock protects the counter."
3. **Always `while`, never `if`** around `await()` / `wait()`.
4. **Run the unhappy path** mentally before declaring done. "What if this thread is interrupted right after `acquire`?"
5. **Mention production alternatives**. "In production, this is `DelayQueue` / `ScheduledExecutorService`."

For production: **don't write these from scratch.** `java.util.concurrent` has been hardened over twenty years. The skill these interviews test is whether you understand the primitives well enough to use the library correctly.

See also: [3.3 Common Interview Problems](./03-common-interview-problems.md) for the higher-level catalog, [2.3 wait/notify and Conditions](../02_Java_Threading/03-wait-notify-and-conditions.md) for the `wait`/`notify` mechanics, [3.1 Producer-Consumer](./01-producer-consumer.md) for the canonical bounded-buffer treatment.
