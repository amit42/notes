# 6.1 — Concurrency Fundamentals

> Go was designed for concurrency. Its model is **CSP** (Communicating Sequential Processes) — independent processes communicating via channels, not sharing memory directly. Three key concepts to internalize: concurrency vs parallelism, data races, and the canonical hazards (races, deadlocks, starvation).

## Concurrency vs parallelism

These often get conflated. They're different.

| | Concurrency | Parallelism |
|---|---|---|
| Definition | Multiple tasks **structured** to run independently | Multiple tasks actually running at the **same time** |
| Requires multiple CPUs? | No | Yes |
| Example | Single-CPU OS juggling many programs | Multiple programs running simultaneously across cores |

Rob Pike's famous one-liner:

> "Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once."

You can write concurrent code that runs on one CPU (with no parallelism). You can write parallel code that's not concurrent (think SIMD). Go gives you concurrency primitives; the Go runtime decides if and when they map to actual parallel execution.

## CSP — Communicating Sequential Processes

Tony Hoare's 1978 paper introduced CSP. The core idea:

> Independent processes communicate by **passing messages** through channels.

The slogan, attributed to Rob Pike:

> "Don't communicate by sharing memory; share memory by communicating."

Most languages give you locks (mutexes) to protect shared memory. Go encourages passing data through channels instead. The shared memory is implicit in the message; the channel is the synchronization.

Both models work. Go supports both (sync.Mutex exists). But idiomatic Go reaches for channels first.

## Data races

A **data race** is when two goroutines access the same memory location concurrently, and at least one access is a write.

```go
var counter int

go func() { counter++ }()
go func() { counter++ }()
```

`counter++` is not atomic — it's "read counter, add 1, write counter." Two concurrent `counter++`s can:

1. Both read `counter = 0`.
2. Both compute `0 + 1 = 1`.
3. Both write `1`.

You expected `2`, got `1`. Data race.

Go's runtime detects this with `go run -race` or `go test -race`. **Always run tests with `-race`.**

### Race-free options

1. **Mutex**: lock around access.
2. **Atomic operations**: `sync/atomic`.
3. **Channels**: pass ownership of the data.

All three work. Channels are the most Go-idiomatic.

## Deadlocks

A **deadlock** is when goroutines are waiting on each other forever, with no possible progress.

Classic case:

```go
ch := make(chan int)
ch <- 5      // blocks forever — no receiver
```

No one will ever read from `ch`. The main goroutine is stuck. Go's runtime detects all-goroutines-blocked and reports:

```
fatal error: all goroutines are asleep - deadlock!
```

### Common deadlock patterns

**Cyclic lock dependency**:

```go
// Goroutine 1
mu1.Lock(); mu2.Lock(); ...

// Goroutine 2
mu2.Lock(); mu1.Lock(); ...   // opposite order
```

If G1 acquires mu1 and G2 acquires mu2 simultaneously, both wait forever for the other's lock.

**Fix**: acquire locks in a consistent order across all goroutines.

**Unbuffered channel with no receiver**:

```go
ch := make(chan int)
ch <- 5   // deadlock — no one reading
```

**Forgetting to close a channel** in a `range` loop:

```go
for v := range ch {  // blocks forever if no one closes ch
    ...
}
```

## Starvation

**Starvation** is when a goroutine never gets to run because others monopolize resources.

Example: a heavily-contended mutex where some goroutines repeatedly fail to acquire it.

Less obvious than deadlock, but real. Often a sign of bad design — too much contention on a single resource.

### Fixes

- **More granular locking**: shard the data.
- **Lock-free designs**: atomic ops.
- **Fair locking**: Go's `sync.Mutex` isn't strictly fair; if fairness matters, design around it.

## Liveness vs safety

Two categories of concurrency property:

| Property | Means | Violated by |
|---|---|---|
| **Safety** | Bad things never happen | Data races, invariant violations |
| **Liveness** | Good things eventually happen | Deadlocks, starvation |

Sometimes you trade one for the other. Strong correctness (safety) often requires more synchronization, which risks reducing throughput (liveness).

## The Go concurrency model

In Go:

- **Goroutines** are independently-executing functions, managed by the Go runtime.
- **Channels** are typed conduits for messages between goroutines.
- **The runtime scheduler** multiplexes goroutines onto OS threads.

You don't manage OS threads directly. You launch goroutines; Go decides how many threads to use (set via `GOMAXPROCS`, default = number of CPUs).

### Goroutines vs threads

| | OS thread | Goroutine |
|---|---|---|
| Stack size | ~MB | ~KB (grows dynamically) |
| Setup cost | Microseconds | Nanoseconds |
| Max practical | ~10,000s | Millions |
| Scheduling | OS preemptive | Go runtime cooperative + async preemption |

Spawning a goroutine is essentially free. You can have hundreds of thousands routinely; the language is designed for it.

### M:N scheduling

The Go runtime multiplexes **M** goroutines onto **N** OS threads. Goroutines that block (on I/O, channel) are parked; the OS thread picks up another goroutine. Goroutines that hog CPU are preempted (since Go 1.14).

This is how Go achieves millions of concurrent goroutines on a handful of OS threads.

## Goroutine lifecycle

```go
go someFunction()      // spawn — returns immediately
```

The goroutine runs in the background. When the function returns, the goroutine ends.

There's no built-in way to "wait for this goroutine to finish" except via:
- A `sync.WaitGroup`.
- A "done" channel.
- A context cancellation.

If `main()` returns while goroutines are running, **they're killed** without cleanup. So real apps either:
- Wait for goroutines to finish before main returns.
- Run them as servers that don't terminate.

## The mental model

When designing concurrent code:

1. **What units of work are independent?** Each becomes a goroutine.
2. **What data flows between them?** Each path becomes a channel.
3. **What's the exit / shutdown mechanism?** Often a "done" channel or context.

This is **CSP design**: describe the system as message-passing actors with explicit communication paths.

## When concurrency isn't worth it

Easy to over-use. Counter-indicators:

- **Tiny task units**: spawning a goroutine takes time. For sub-microsecond work, just call sequentially.
- **All work is CPU-bound, single-stream**: you're not going to speed up with concurrency on a single core (parallelism would help, but a single-threaded loop may be faster than channels).
- **Locks dominate**: if every goroutine spends most time waiting on a mutex, you have too much contention. Simplify.

Always **profile** before assuming concurrency will help. `go test -bench` + `pprof`.

## What you'll learn in this chapter

- **6.2** Goroutines and channels — the basics, in depth.
- **6.3** Sync primitives — WaitGroup, Mutex, select, sync.Once, etc.
- **6.4** Concurrency patterns — fan-out/fan-in, workers, timeouts, generators.

By the end you'll be able to design and implement concurrent Go programs idiomatically.

## A few notes on terminology

- **Process**: OS-level isolation (separate memory). Not the focus here.
- **Thread**: OS-managed unit of execution. Multiple threads in one process share memory.
- **Goroutine**: Go's lightweight execution unit. Mapped onto threads by the runtime.
- **Coroutine**: a more general term; goroutine is Go's specific implementation.

Strictly, goroutines are coroutines that the Go scheduler manages preemptively. From your code's perspective, they look like ultra-light threads.

Next: goroutines and channels in detail.
