# 2.2 — The Java Memory Model and `volatile`

> The Java Memory Model (JMM) defines what reads and writes can see across threads. It's stranger than most people expect: without synchronization, you cannot count on **any** order between threads, even on simple variables. `volatile`, `synchronized`, and `final` are the levers that establish ordering. This chapter explains what the JMM guarantees and what it doesn't.

## The naïve mental model is wrong

Most programmers imagine memory as a single shared blackboard:

```
Thread A writes x = 1 → all threads see x = 1 immediately
```

This is **not** how Java works. Or any modern language on modern hardware.

The reality:

- Each CPU has caches. Writes by one CPU may not be visible to another until cache coherency catches up.
- The JIT compiler reorders instructions for performance.
- The CPU itself reorders instructions and memory operations.

Without synchronization, the **JMM allows** the compiler and CPU to do all of this.

### A famous example

```java
class Demo {
    int x = 0;
    int y = 0;

    void thread1() {
        x = 1;
        int r1 = y;
    }

    void thread2() {
        y = 1;
        int r2 = x;
    }
}
```

After both threads finish, what are the possible values of `(r1, r2)`?

Naïvely: `(0,1)`, `(1,0)`, `(1,1)`. **Not `(0,0)`**, because somebody had to go first.

Actual JMM: **`(0,0)` is possible**. The compiler / CPU may reorder writes vs reads, or buffer writes so they aren't visible yet. Without `volatile` or other synchronization, you have no guarantee.

This is the kind of thing that makes "naïve concurrent code that seems to work" fail at scale.

## The happens-before relation

The JMM is built on the **happens-before** relation:

> If action A happens-before action B, then the effects of A are visible to B.

Some happens-before edges:

1. **Program order**: within a single thread, statements happen-before subsequent ones.
2. **Monitor lock**: unlock of a monitor happens-before subsequent lock of the same monitor.
3. **Volatile**: a write to a volatile field happens-before subsequent reads of the same field.
4. **Thread start**: `Thread.start()` happens-before the started thread's first action.
5. **Thread join**: every action in a thread happens-before the return of `join()` on that thread.
6. **Final fields**: initialization of a `final` field happens-before reading it (subject to safe publication).

Happens-before is **transitive**. If A → B and B → C, then A → C.

You construct correctness in concurrent code by ensuring there's a happens-before path from every write that must be visible to every read that must see it.

## What `volatile` actually does

`volatile field x` provides three guarantees:

1. **Atomicity of read and write** (for `int`/`reference`; `long`/`double` get this only when volatile).
2. **Visibility**: a write to `x` is immediately visible to subsequent reads of `x` by other threads.
3. **Ordering**: reads and writes of `x` are not reordered with other reads/writes by the compiler/CPU. Specifically: a write to `x` happens-before any subsequent read of `x`.

What `volatile` does NOT give you:
- **Compound atomicity**: `x++` is still read-modify-write, racy.
- **Mutual exclusion**: two threads can write at the same time.

### The classic `volatile` use cases

#### 1. Status flag

```java
private volatile boolean shutdown = false;

public void worker() {
    while (!shutdown) {
        doWork();
    }
}

public void stop() {
    shutdown = true;
}
```

Without `volatile`, the worker thread might cache `shutdown` and never see the update.

#### 2. Safe publication of an immutable object

```java
private volatile Config config;

public void loadConfig() {
    Config c = new Config();
    c.set("key", "value");
    config = c;  // volatile write — publishes the fully-initialized object
}

public Config getConfig() {
    return config;  // sees fully-initialized
}
```

The happens-before relation guarantees that writes to `c`'s fields (before the volatile write to `config`) are visible to a reader who reads `config` and sees the new value.

#### 3. Double-checked locking (only correct with volatile)

```java
private volatile Singleton instance;

public Singleton getInstance() {
    if (instance == null) {                  // first check, no lock
        synchronized (this) {
            if (instance == null) {           // second check, under lock
                instance = new Singleton();
            }
        }
    }
    return instance;
}
```

Without `volatile`, a reader could see a partially-constructed `Singleton` (assignment happened, but fields not yet visible). This is the canonical example of the JMM's subtlety.

In modern Java, the recommendation is to use the **initialization-on-demand holder** idiom instead:

```java
public class Singleton {
    private Singleton() {}
    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }
    public static Singleton getInstance() { return Holder.INSTANCE; }
}
```

JVM class-loading semantics guarantee safety; no `volatile` or explicit locking needed.

## What `synchronized` gives you (beyond mutual exclusion)

`synchronized` is not just mutex. It also has memory semantics:

- Entering `synchronized` is a **lock acquire**: prior actions by other threads that released this monitor are visible.
- Exiting `synchronized` is a **lock release**: writes inside the block are visible to subsequent acquirers.

So `synchronized` is implicitly establishing happens-before, even on non-volatile fields:

```java
private int counter = 0;        // plain int

public synchronized void inc() { counter++; }
public synchronized int get() { return counter; }
```

This is safe — because of `synchronized`'s memory semantics, every reader through `get()` sees every write through `inc()`.

This is why "use `synchronized` (or any lock)" is the easy correct answer for most concurrency: you get atomicity and visibility together.

## `final` and safe publication

A `final` field, once set in the constructor, is **immutably** visible to other threads provided the object is safely published:

```java
public class Point {
    private final int x;
    private final int y;
    public Point(int x, int y) { this.x = x; this.y = y; }
}
```

Other threads observing a fully-constructed `Point` see the correct `x` and `y`, even without synchronization.

But: "safely published" matters. If you do:

```java
// Thread A
Point p = new Point(3, 4);
sharedRef = p;        // unsafe publication if sharedRef isn't volatile
                      // and there's no other synchronization
```

Then thread B reading `sharedRef` might see the reference but not the field values yet.

Safe publication mechanisms:
- Store in a **volatile** field.
- Store in a `final` field of another object.
- Store under a lock.
- Use `Atomic*Reference`.
- Initialize in a static initializer (the class loader publishes).

`String` is `final`-fielded so even without volatile, you can pass a `String` between threads safely — but again, only if the *reference* itself was safely published.

## Out-of-thin-air reads

A pathological JMM detail: in principle, without synchronization, the JVM can produce "out-of-thin-air" values for data races. In practice, JVM implementations don't do this, but the JMM only formally rules it out for `volatile`. The lesson: **don't write code that relies on races to work.**

## The `Atomic*` classes and the memory model

`AtomicInteger`, `AtomicReference`, etc. provide:
- **Atomic** compound operations (`compareAndSet`, `getAndAdd`).
- **Volatile-like** memory semantics: the underlying field is volatile.

So they handle both atomicity and visibility. Use them when you need a lock-free single-variable updater.

## VarHandle (Java 9+)

`VarHandle` is a low-level API for fine-grained memory access semantics — useful when implementing concurrent data structures. Provides:

- `get` / `set` — plain access.
- `getOpaque` / `setOpaque` — visibility without ordering.
- `getAcquire` / `setRelease` — half-barrier.
- `getVolatile` / `setVolatile` — full volatile semantics.
- `compareAndSet`, `compareAndExchange` — CAS.

This is for library writers. Application code should reach for `Atomic*` or `synchronized`.

## A practical mental model

When writing concurrent code:

1. **Default to `synchronized` or `Lock`**. They give atomicity + visibility + ordering. Easy to reason about.
2. **Use `volatile`** for simple flags, references to immutable snapshots, or in the rare double-checked-locking case.
3. **Use `Atomic*`** for single-variable counters and reference updates without locking.
4. **Use immutable objects** with `final` fields and safe publication. Then concurrent reads need no synchronization at all.
5. **Avoid clever lock-free code** unless you really need it. The bugs are subtle and load-dependent.

## The interview phrasing

A common question: "Does `volatile` make `counter++` thread-safe?"

**No**. `++` is read-modify-write — three operations. `volatile` only makes each access atomic, not the combination. Two threads each doing `counter++` can both read the same value, both increment, both write the same value. One increment is lost.

Use `AtomicInteger` or `synchronized` instead.

## Summary

| Tool | Atomicity | Visibility | Ordering | Atomic compound ops |
|---|---|---|---|---|
| Plain field | No | No | No | No |
| `volatile` | Yes (single read/write) | Yes | Yes | No |
| `synchronized` | Yes | Yes | Yes | Yes (the whole block) |
| `Atomic*` | Yes | Yes | Yes | Yes (the provided ops) |
| `final` (immutable) | N/A (write-once) | Yes (safe pub) | Yes | N/A |

Next: `wait`/`notify` and modern `Condition`.
