# 1.1 — Threads, Processes, and the Vocabulary of Concurrency

> Before any Java-specific concurrency, internalize the vocabulary: **program**, **process**, **thread**. Then **concurrency vs parallelism**, **synchronous vs asynchronous**, **I/O-bound vs CPU-bound**, **throughput vs latency**. These pairs of opposites get conflated in interviews and code reviews. Know them precisely.

## Program vs Process vs Thread

| Term | What it is |
|---|---|
| **Program** | A passive set of instructions on disk (`.exe`, `.jar`, etc.). |
| **Process** | A running instance of a program. Has its own memory, file handles, PID. |
| **Thread** | A unit of execution **within** a process. Multiple threads share memory. |

Concrete example: opening Chrome creates a **process**. Each tab spawns one or more **threads** (and in modern Chrome, often its own process for isolation).

### Why threads share memory

Threads inside the same process share:
- Heap memory.
- Global variables.
- Open files / sockets.
- The address space.

They have **their own**:
- Stack.
- Program counter.
- Registers.

This is why thread-shared mutable state is the source of so many concurrency bugs — they're literally pointing at the same bytes.

## Concurrency vs Parallelism

The most-asked interview question, paraphrasing Rob Pike:

| | Concurrency | Parallelism |
|---|---|---|
| Definition | Multiple tasks **structured** to run independently | Multiple tasks actually **running** at the same time |
| Requires multiple CPUs? | No | Yes |
| Example | Single-CPU OS juggling many programs | Two programs on two cores |

Concurrent code can be parallel if you have CPUs. Parallel code is necessarily concurrent. Sequential code is neither.

A single-core CPU running 50 threads is **concurrent but not parallel** — only one thread runs at any instant; the scheduler switches between them.

## Cooperative vs Preemptive multitasking

How does the scheduler decide when to switch threads?

| Model | How |
|---|---|
| **Cooperative** | Threads voluntarily yield. If a thread won't yield, it monopolizes the CPU. |
| **Preemptive** | The OS forcibly interrupts threads on a timer / event. |

Modern OSes use **preemptive** scheduling. Cooperative is historical (early Windows, classic Mac OS) and now rare except in specific systems (some embedded RTOSes, event-loop concurrency in JavaScript).

Goroutines (Go) are cooperatively scheduled within the Go runtime, but the runtime is preempted by the OS — so from your code's view, preemption can happen anywhere.

## Synchronous vs Asynchronous

Different axis: how a caller relates to the work being done.

| Mode | Caller behavior |
|---|---|
| **Synchronous** | Caller waits for the work to finish before continuing. |
| **Asynchronous** | Caller dispatches the work and continues immediately. |

```java
// Synchronous
String result = api.fetch(url);   // blocks until done
process(result);

// Asynchronous (CompletableFuture)
api.fetchAsync(url).thenAccept(result -> process(result));
// continues immediately; callback runs later
```

Async lets you do something else while waiting. Critical for IO-heavy code.

## I/O-Bound vs CPU-Bound

What's the bottleneck of your work?

| | I/O-Bound | CPU-Bound |
|---|---|---|
| Spends time | Waiting for disk/network/DB | Computing |
| Speed up by | Concurrency (do other work while waiting) | Parallelism (use more cores) |

A web server is mostly I/O-bound — most of its time is waiting for DB queries. Concurrency (handling many requests during the wait) helps enormously.

A scientific simulation is CPU-bound — every cycle is spent computing. Parallelism (more cores) helps; concurrency alone doesn't.

If you mix them up, you optimize wrong:
- Adding more threads to a CPU-bound task on a single core doesn't help — they fight for the same CPU.
- Adding more cores to an I/O-bound task that always blocks on the network doesn't help — the network is still the bottleneck.

## Throughput vs Latency

How much vs how fast?

| Metric | Question it answers |
|---|---|
| **Throughput** | How many operations per second? |
| **Latency** | How long does one operation take? |

Often you can trade them:
- **Batch**: process many things together — higher throughput, higher per-item latency.
- **Single**: process one at a time — lower throughput, lower latency.

A database might do:
- 10,000 transactions/sec at 50 ms each.
- 100,000 transactions/sec batched at 200 ms each.

10× throughput at 4× latency. Choose based on use case.

## Critical sections

A **critical section** is code that accesses shared state and must run "as if alone" — no other thread interleaving partway through.

```java
// Critical section: must be atomic
balance = balance - amount;
```

Without synchronization, two threads doing this in parallel can lose updates:
1. Thread A: `read balance = 100`.
2. Thread B: `read balance = 100`.
3. A: `compute 100 - 50 = 50`.
4. B: `compute 100 - 30 = 70`.
5. A: `write balance = 50`.
6. B: `write balance = 70`.

Final balance: 70 instead of 20. Both updates "happened" but only one stuck.

Solution: protect with **locks** so only one thread is in the critical section at a time.

## Race conditions

A **race condition** is a bug where program behavior depends on **the timing** of unsynchronized concurrent events.

Race conditions are nondeterministic — they show up under load, on certain hardware, after deployment. They're the hardest concurrency bugs.

Categories:
- **Data race**: concurrent unsynchronized read/write to a memory location. Detectable by race detectors.
- **Race condition (semantic)**: even with no data race, the program's logic depends on timing in a wrong way. Harder to catch.

```java
// Not a data race (each variable accessed with sync)
// But still a semantic race condition
if (!cache.contains(key)) {            // A
    cache.put(key, expensiveCompute()); // B
}
// Two threads can both check (A) before either puts (B).
// Then both compute expensiveCompute() — wasted work.
```

Avoid: design protocols where any execution interleaving is correct.

## Liveness — beyond correctness

Beyond "no bugs," concurrent code has **liveness** properties:

| Property | What it means |
|---|---|
| **Deadlock** | Two+ threads waiting on each other forever. No progress. |
| **Livelock** | Threads keep changing state but make no progress. |
| **Starvation** | A thread never gets CPU / resource. |

Deadlocks are easier to detect (everything stops). Livelock and starvation are subtler — the program runs but stalls.

## The mental model

When designing concurrent code, ask:

1. **What's shared?** Mutable state shared across threads needs protection.
2. **How is it shared?** Locks (synchronized, Lock), atomics (volatile, AtomicInteger), or message-passing (BlockingQueue).
3. **What invariants must hold?** Identify the invariants under concurrent access, then design synchronization to preserve them.
4. **What are the failure modes?** Deadlock potential (lock ordering), starvation, race conditions.

Concurrency is hard. Pretending otherwise is how production systems crash at 3 AM. Be careful; lean on existing primitives (java.util.concurrent) rather than rolling your own locks.

Next: synchronization, mutexes, semaphores.
