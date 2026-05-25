# 3.1 — Producer-Consumer / Blocking Queue

> The single most useful concurrency pattern. One or more **producers** generate work; one or more **consumers** process it. A bounded **queue** between them decouples their rates, smooths bursts, and provides backpressure. Variants of this pattern underlie thread pools, message queues, request pipelines, batch ingestion — almost every concurrent system.

## The shape of the pattern

```
   Producer ──put──▶  ┌─────────┐  ──take──▶ Consumer
   Producer ──put──▶  │  Queue  │  ──take──▶ Consumer
   Producer ──put──▶  └─────────┘  ──take──▶ Consumer
```

Properties:
- Producers and consumers run concurrently.
- The queue is the only shared mutable state.
- The queue is **bounded** — when full, producers block (or back off). When empty, consumers block.
- This **bounded blocking** gives you **backpressure**: if consumers slow down, the queue fills, producers slow down. The system self-throttles instead of OOM-ing.

## Why bounded matters

An unbounded queue looks simpler but is a footgun:

- If producers outpace consumers, the queue grows forever. Eventually OOM.
- Latency for in-flight items grows without bound. By the time a request is processed, it may have timed out.
- You lose visibility — you can't tell the system is overloaded until it crashes.

**Always bound your queues.** The capacity should be tuned, but it must be finite.

## Use `BlockingQueue` — don't write your own

```java
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// Producer
queue.put(task);  // blocks if full

// Consumer
Task t = queue.take();  // blocks if empty
process(t);
```

That's the whole pattern. The `BlockingQueue` interface handles all the wait/notify mechanics internally.

### Choosing a `BlockingQueue` implementation

| Implementation | Best for |
|---|---|
| `ArrayBlockingQueue` | Bounded, fixed capacity, predictable allocation. Default choice. |
| `LinkedBlockingQueue` | Optionally bounded; high throughput on single-producer-single-consumer. Be careful with the unbounded form. |
| `SynchronousQueue` | Capacity zero — every `put` directly hands off to a `take`. Used by `Executors.newCachedThreadPool`. |
| `PriorityBlockingQueue` | Items ordered by priority. Unbounded — beware. |
| `DelayQueue` | Items released only after their delay expires. For scheduled tasks. |
| `LinkedTransferQueue` | High-throughput unbounded; supports direct handoff via `transfer`. |

`ArrayBlockingQueue` with a reasonable capacity is the safe default for most application code.

### The method matrix

`BlockingQueue` has four sets of put/take semantics:

| What | Block | Throw | Return special | Time out |
|---|---|---|---|---|
| Insert | `put(e)` | `add(e)` | `offer(e)` returns false | `offer(e, time, unit)` |
| Remove | `take()` | `remove()` | `poll()` returns null | `poll(time, unit)` |

Use:
- `put`/`take` for the standard blocking pattern.
- `offer`/`poll` with timeout when you want bounded waits.
- `offer`/`poll` (non-blocking) when you have a fallback (e.g., shed load instead of waiting).

## Patterns with multiple producers and consumers

`BlockingQueue` implementations are thread-safe — multiple producers and consumers can use the same queue without external synchronization.

```java
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// N producers
for (int i = 0; i < numProducers; i++) {
    executor.submit(() -> {
        while (!shutdown) {
            Task t = generateTask();
            queue.put(t);
        }
    });
}

// M consumers
for (int i = 0; i < numConsumers; i++) {
    executor.submit(() -> {
        while (!shutdown) {
            Task t = queue.take();
            process(t);
        }
    });
}
```

The queue handles concurrent access. You worry about the higher-level logic.

## The shutdown problem

Worker threads doing `queue.take()` block forever waiting. How do you stop them at shutdown?

### Approach 1: Poison pill

Add a special "stop" task; consumers check for it:

```java
final Task POISON = new Task() { /* sentinel */ };

// Shutdown
for (int i = 0; i < numConsumers; i++) {
    queue.put(POISON);
}

// Consumer
Task t = queue.take();
if (t == POISON) {
    queue.put(POISON);  // forward to other consumers
    return;
}
process(t);
```

Works but has gotchas — must put one poison pill per consumer (or have the first consumer to receive it re-publish).

### Approach 2: Interrupt

```java
// Shutdown
for (Thread t : consumerThreads) {
    t.interrupt();
}

// Consumer
while (!Thread.currentThread().isInterrupted()) {
    try {
        Task t = queue.take();
        process(t);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        return;  // exit on interrupt
    }
}
```

The cleaner pattern. `take()` throws `InterruptedException` when interrupted. Handle it; restore the interrupt; exit the loop.

### Approach 3: Use ExecutorService

The standard. `ExecutorService.shutdown()` / `shutdownNow()` handles all this. See chapter 3.2.

## Capacity tuning

How big should the queue be?

- **Too small**: producers block frequently; throughput drops.
- **Too big**: memory pressure; long latencies for queued items.

Rules of thumb:

- **Latency target**: max queue size × per-item processing time should be ≤ acceptable latency.
- Example: 100 items × 50 ms each = 5 second worst-case latency for tail-of-queue.

- **Memory budget**: queue × item size ≤ memory budget.

- **Backpressure threshold**: queue capacity should be enough to smooth normal bursts but small enough to push back during sustained overload.

A common reasonable starting point: **capacity = 10× consumer count**, then tune from there.

## Why this pattern beats just spawning threads

Without a queue:

```java
// For each incoming task
new Thread(() -> process(task)).start();
```

Problems:
- No backpressure — burst of 10,000 tasks spawns 10,000 threads. OOM.
- No bounded concurrency — too many threads contending.
- Thread creation cost on every task.

With a bounded queue + fixed-size consumer pool:

- Concurrency bounded to consumer pool size.
- Threads reused — no creation cost per task.
- Bursts buffer in the queue up to a bound; beyond that, producers wait or shed.

This is why `ExecutorService` (chapter 3.2) is built on this pattern.

## Variation: Single-producer single-consumer

A common special case. SPSC queues can be lock-free with very high throughput. For these:

- `LinkedBlockingQueue` works fine.
- For extreme performance, look at LMAX Disruptor, JCTools, or hand-written ring buffers.

But: for 99% of application code, `ArrayBlockingQueue` is enough.

## Variation: Multiple queues / sharding

If one queue is a bottleneck (contention on its internal lock):

```
Producer ──hash──▶ Queue 1 ──▶ Consumer 1
Producer ──hash──▶ Queue 2 ──▶ Consumer 2
Producer ──hash──▶ Queue 3 ──▶ Consumer 3
```

Partition by some key (e.g., session ID) so related work goes to the same queue. Trade-off: lose dynamic load balancing — one queue can be full while another is idle.

This is the same logic as Kafka topic partitioning.

## Variation: Work stealing

Used by `ForkJoinPool`. Each thread has its own queue:
- Pushes work to its own queue (cheap, no contention).
- When out of work, "steals" from another thread's queue.

Excellent for recursive/divide-conquer work. The JDK's `ForkJoinPool` (and `parallelStream`) does this. Less suitable for "request-handling" style work where every task is roughly equal cost.

## Worked example: a logging pipeline

```java
public class AsyncLogger {
    private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(10000);
    private final Thread writer;
    private volatile boolean running = true;
    
    public AsyncLogger(Path file) {
        writer = new Thread(() -> {
            try (BufferedWriter w = Files.newBufferedWriter(file)) {
                while (running || !queue.isEmpty()) {
                    String msg = queue.poll(100, TimeUnit.MILLISECONDS);
                    if (msg != null) {
                        w.write(msg);
                        w.newLine();
                    }
                }
            } catch (Exception e) { /* ... */ }
        });
        writer.setDaemon(false);
        writer.start();
    }
    
    public void log(String msg) {
        if (!queue.offer(msg)) {
            // Queue full — drop or block. Here: drop and increment a counter.
            dropped.incrementAndGet();
        }
    }
    
    public void shutdown() throws InterruptedException {
        running = false;
        writer.join();
    }
}
```

The application thread doesn't wait for disk I/O — it just enqueues. The writer thread flushes asynchronously. If the disk is slow, the queue absorbs the burst; if it stays slow, the queue fills and we drop (or block, depending on policy).

## When NOT to use producer-consumer

- **No real concurrency**. If the producer waits for the consumer's result, the queue is just overhead.
- **Strict ordering required across producers**. A queue gives ordering within a single producer's submissions, but with multiple producers, interleaving is arbitrary. Use single-producer, or partition.
- **Latency-critical, very low task count**. The queue adds context switches; direct calls are faster for the trivial case.

## Summary

| Question | Answer |
|---|---|
| Bounded or unbounded? | **Always bounded** for safety. |
| Which `BlockingQueue`? | `ArrayBlockingQueue` by default. |
| How big? | 10× consumer count starting; tune by latency/memory budget. |
| How to shut down? | Use `ExecutorService` if possible, or interrupt + handle `InterruptedException`. |
| Block, drop, or throw on full? | Depends on system. Drop in non-essential paths (logs, telemetry). Block when correctness requires the work to happen. |

Next: thread pools and executors.
