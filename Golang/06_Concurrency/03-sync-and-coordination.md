# 6.3 — Sync and Coordination

> Beyond channels, Go's `sync` package provides traditional sync primitives — **Mutex**, **RWMutex**, **WaitGroup**, **Once**, **Pool**, **Cond**. Use them when channels are awkward (e.g., guarding a shared map). The `sync/atomic` package offers lock-free atomic operations.

## sync.WaitGroup

Wait for N goroutines to finish.

```go
import "sync"

func main() {
    var wg sync.WaitGroup
    
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            doWork(id)
        }(i)
    }
    
    wg.Wait()         // blocks until all Done() called
    fmt.Println("all workers finished")
}
```

API:
- `Add(n)`: register N more goroutines to wait for.
- `Done()`: mark one goroutine complete. Equivalent to `Add(-1)`.
- `Wait()`: block until count reaches zero.

### Idioms

**Add before go**:

```go
wg.Add(1)
go func() {
    defer wg.Done()
    ...
}()
```

If you `Add` inside the goroutine, the parent might `Wait` before the goroutine even starts. Add first, spawn second.

**Defer the Done**:

```go
go func() {
    defer wg.Done()   // runs even if function panics
    ...
}()
```

## sync.Mutex

Mutual exclusion. Only one goroutine can hold the lock at a time.

```go
var (
    mu    sync.Mutex
    count int
)

func increment() {
    mu.Lock()
    defer mu.Unlock()
    count++
}
```

`defer mu.Unlock()` immediately after `Lock()` is the standard idiom. Ensures release even on panic.

### When to reach for Mutex over channel

Use a Mutex when:
- Guarding shared state in place (map, counter, struct).
- The pattern is "read-modify-write" on shared memory.
- Channel-passing would be awkward (e.g., for a shared cache).

Use channels when:
- Producer-consumer pattern.
- Pipelining.
- Signaling.

Idiomatic Go uses channels more, but mutexes are common for things like shared maps and counters.

### sync.RWMutex

Distinguishes readers from writers. Many readers can hold the lock simultaneously; writers are exclusive.

```go
var (
    mu sync.RWMutex
    cache = map[string]string{}
)

func get(key string) string {
    mu.RLock()
    defer mu.RUnlock()
    return cache[key]
}

func set(key, val string) {
    mu.Lock()
    defer mu.Unlock()
    cache[key] = val
}
```

Use when reads vastly outnumber writes. For balanced workloads, `sync.Mutex` is often faster (less overhead).

## sync.Once

Execute a function exactly once, even if called from multiple goroutines.

```go
var (
    initialized bool
    initOnce    sync.Once
    resource    *Resource
)

func getResource() *Resource {
    initOnce.Do(func() {
        resource = expensiveInit()
    })
    return resource
}
```

`Once.Do(fn)` runs `fn` exactly the first time it's called; subsequent calls do nothing. Used for lazy initialization, singleton patterns.

## sync.Map

A concurrent-safe map with specific use-case optimization.

```go
var m sync.Map

m.Store("key", value)
v, ok := m.Load("key")
m.Delete("key")
m.LoadOrStore("key", default)
m.Range(func(k, v interface{}) bool {
    fmt.Println(k, v)
    return true   // continue iteration
})
```

Optimized for:
- Keys written once and read many times.
- Different goroutines updating different keys.

Trade-offs:
- No type safety — keys and values are `interface{}`.
- For balanced read/write workloads, a `Map + Mutex` often performs better.

Most teams use `map + Mutex` and reach for `sync.Map` only when profiling justifies it.

## sync.Cond

Condition variable. Wait for a condition to become true; signal when it changes.

```go
var (
    mu sync.Mutex
    c  = sync.NewCond(&mu)
    queue []int
)

// Consumer
go func() {
    mu.Lock()
    for len(queue) == 0 {
        c.Wait()              // releases mu, waits, re-acquires
    }
    item := queue[0]
    queue = queue[1:]
    mu.Unlock()
    process(item)
}()

// Producer
mu.Lock()
queue = append(queue, item)
mu.Unlock()
c.Signal()                    // wake one waiter
// or c.Broadcast() to wake all
```

Conditions are rarely needed in Go — channels usually do the job more cleanly. But useful when you have a complex shared-state-based wait condition.

## sync.Pool

A pool of reusable objects. Reduces GC pressure for objects that are frequently allocated and discarded.

```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func processRequest() {
    buf := bufferPool.Get().(*bytes.Buffer)
    buf.Reset()
    defer bufferPool.Put(buf)
    
    // use buf
}
```

Pool may discard objects between GC cycles. Don't rely on pooled objects to persist. Don't put expensive-to-create objects in a pool that's rarely used.

Common use: reusable buffers, decoders/encoders.

## sync/atomic

Lock-free atomic operations on integers and pointers.

```go
import "sync/atomic"

var counter int64

go func() {
    atomic.AddInt64(&counter, 1)
}()

current := atomic.LoadInt64(&counter)
atomic.StoreInt64(&counter, 0)
atomic.CompareAndSwapInt64(&counter, old, new)
```

Operations:
- `AddInt32`, `AddInt64`, `AddUint32`, etc.
- `LoadInt32`, `LoadInt64`, etc.
- `StoreInt32`, etc.
- `CompareAndSwap*` (CAS) — atomic compare-and-set.
- `SwapInt32`, etc.

For Go 1.19+: `atomic.Int64`, `atomic.Pointer[T]` etc. — cleaner API.

```go
var counter atomic.Int64
counter.Add(1)
v := counter.Load()
```

### When to use atomics

- Simple counters that many goroutines increment.
- Lock-free single-value updates.
- Performance-critical paths where mutex overhead matters.

For anything more complex, use a mutex. Atomics are easy to get wrong (ABA problem, memory ordering issues).

## Comparison

```go
// Counter — many concurrent increments

// Option 1: Mutex
var mu sync.Mutex
var count int
mu.Lock(); count++; mu.Unlock()

// Option 2: Atomic
var count int64
atomic.AddInt64(&count, 1)

// Option 3: Channel of increments
incCh := make(chan struct{})
go func() {
    var count int
    for range incCh {
        count++
    }
}()
```

For a simple counter: atomic is fastest. For a complex shared structure: mutex. For producer-consumer flow: channel.

## Deadlock detection

Go's runtime detects all-goroutines-blocked:

```
fatal error: all goroutines are asleep - deadlock!
```

It does **not** detect deadlocks involving locks. The race detector helps but isn't a deadlock detector.

For complex lock-using code, the discipline is:
- Acquire locks in a consistent order.
- Hold locks for short periods.
- Never call user code while holding a lock (might call back).

## Context

The `context` package isn't strictly in `sync`, but it's the canonical way to **signal cancellation** across goroutines.

```go
import "context"

ctx, cancel := context.WithCancel(context.Background())
defer cancel()                          // cancel when this function exits

go func() {
    for {
        select {
        case <-ctx.Done():
            return                       // signaled to stop
        case <-time.After(time.Second):
            doWork()
        }
    }
}()

// Trigger cancellation
cancel()
```

Variants:
- `context.WithCancel(parent)`: manual cancel.
- `context.WithTimeout(parent, duration)`: auto-cancel after duration.
- `context.WithDeadline(parent, time)`: auto-cancel at specific time.
- `context.WithValue(parent, key, val)`: attach a value (request IDs, etc.).

`ctx.Done()` returns a channel that's closed when the context is canceled. Use in `select` for graceful exit.

Idiom: every function that does I/O or potentially blocks should accept a `ctx context.Context` as its first argument:

```go
func fetchData(ctx context.Context, url string) ([]byte, error) {
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    return http.DefaultClient.Do(req)
}
```

Now if the context is canceled, the HTTP request is aborted.

## Best practices

### Avoid global mutable state

Even with synchronization, global state makes testing and reasoning hard. Pass dependencies explicitly.

### Keep lock scope small

```go
// BAD — holding the lock during work
mu.Lock()
defer mu.Unlock()
doExpensiveWork()
result := compute(sharedState)

// GOOD — take a snapshot under the lock, work outside
mu.Lock()
snapshot := sharedState
mu.Unlock()
result := compute(snapshot)
```

### Use `go vet -shadow` and `-race`

The compiler doesn't catch some shadowing issues; `go vet` does. `-race` catches concurrent access bugs at test time.

```bash
go test -race ./...
```

Make this part of CI.

### Prefer channels for coordination

If you find yourself building elaborate locking schemes, ask whether a channel-based design would be simpler.

```go
// BAD — mutex + condition variable
mu.Lock()
for !ready { cond.Wait() }
mu.Unlock()

// GOOD — channel
<-ready
```

## Quick reference

```go
// WaitGroup
var wg sync.WaitGroup
wg.Add(N)
defer wg.Done()
wg.Wait()

// Mutex
var mu sync.Mutex
mu.Lock(); defer mu.Unlock()

// RWMutex
mu.RLock(); defer mu.RUnlock()    // for readers
mu.Lock(); defer mu.Unlock()      // for writers

// Once
var once sync.Once
once.Do(func() { ... })

// Atomic (Go 1.19+)
var counter atomic.Int64
counter.Add(1)
v := counter.Load()

// Context
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()
```

Idioms:
- **Defer the unlock** immediately after lock.
- **Pass context** as first arg to I/O / async functions.
- **Run tests with -race**.

Next: concurrency patterns — the practical recipes.
