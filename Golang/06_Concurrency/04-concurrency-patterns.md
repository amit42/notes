# 6.4 — Concurrency Patterns

> Recipes that come up in real Go programs: worker pool, fan-out/fan-in, pipeline, timeout, rate-limiting, futures, generators. Each is a small set of channels + goroutines composed in a specific way.

## Worker pool

N fixed workers processing tasks from a queue.

```go
func main() {
    tasks := make(chan int, 100)
    results := make(chan int, 100)
    
    // Spawn workers
    var wg sync.WaitGroup
    for w := 0; w < 5; w++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            for task := range tasks {
                results <- process(id, task)
            }
        }(w)
    }
    
    // Feed tasks
    go func() {
        for i := 0; i < 100; i++ {
            tasks <- i
        }
        close(tasks)        // workers exit their range loop
    }()
    
    // Close results once all workers done
    go func() {
        wg.Wait()
        close(results)
    }()
    
    // Consume
    for r := range results {
        fmt.Println(r)
    }
}
```

Why this is good:
- Fixed concurrency (5 workers); won't overwhelm the system.
- Tasks distributed automatically among workers.
- Clean shutdown via channel close.

Pattern: N workers, 1 task channel, 1 result channel.

## Fan-out / Fan-in

A specific subcase: multiple parallel workers reading from one channel, results merged into one channel.

```go
// Fan-out: launch N workers consuming from `in`
func fanOut(in <-chan int, n int, fn func(int) int) []<-chan int {
    out := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        ch := make(chan int)
        out[i] = ch
        go func() {
            defer close(ch)
            for v := range in {
                ch <- fn(v)
            }
        }()
    }
    return out
}

// Fan-in: merge multiple channels into one
func fanIn(chans []<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    for _, ch := range chans {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                out <- v
            }
        }(ch)
    }
    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}

// Usage
in := generate()
workers := fanOut(in, 5, expensive)
results := fanIn(workers)
for r := range results { fmt.Println(r) }
```

Parallelizes a CPU-bound transform across N goroutines, then collects results in one channel.

## Pipeline

A sequence of stages, each transforming and forwarding to the next:

```go
// Stage 1: generate
func generate() <-chan int {
    ch := make(chan int)
    go func() {
        defer close(ch)
        for i := 0; i < 100; i++ { ch <- i }
    }()
    return ch
}

// Stage 2: square
func square(in <-chan int) <-chan int {
    ch := make(chan int)
    go func() {
        defer close(ch)
        for n := range in { ch <- n * n }
    }()
    return ch
}

// Stage 3: print
func main() {
    nums := generate()
    squares := square(nums)
    for s := range squares { fmt.Println(s) }
}
```

Each stage runs concurrently. Memory use is O(stages × buffer-per-channel), not O(total items). Pipelines are how you process unbounded streams memory-efficiently.

## Timeout

Use `select` + `time.After`:

```go
func fetchWithTimeout(url string, timeout time.Duration) (string, error) {
    ch := make(chan string)
    
    go func() {
        ch <- fetch(url)
    }()
    
    select {
    case result := <-ch:
        return result, nil
    case <-time.After(timeout):
        return "", errors.New("timeout")
    }
}
```

After `timeout`, the goroutine continues running (you can't kill it from outside) but its result is ignored. For long-running operations, propagate a `context` so the operation itself can stop.

## Cancellation

Use `context.WithCancel`:

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

go func() {
    for {
        select {
        case <-ctx.Done():
            return
        case <-time.After(time.Second):
            doWork()
        }
    }
}()

time.Sleep(5 * time.Second)
cancel()                          // signal goroutine to stop
```

Pattern: every long-running goroutine has a `select` that includes `<-ctx.Done()`. Cancellation cascades through nested contexts.

## Rate limiting

Limit how often an action happens.

### Using time.Tick

```go
limiter := time.Tick(200 * time.Millisecond)  // every 200ms

for req := range requests {
    <-limiter                                 // wait until next tick
    process(req)
}
```

`time.Tick` is a `<-chan time.Time` that fires periodically. Receive on it to enforce the rate.

### Token bucket

For burst-tolerant rate limiting:

```go
import "golang.org/x/time/rate"

limiter := rate.NewLimiter(rate.Limit(10), 5)  // 10/sec, burst of 5

for req := range requests {
    err := limiter.Wait(ctx)   // blocks until allowed
    if err != nil { break }
    process(req)
}
```

Allows brief bursts up to capacity, smooths to the long-term rate.

## Generators (lazy sequences)

```go
func fibonacci() <-chan int {
    ch := make(chan int)
    go func() {
        a, b := 0, 1
        for {
            ch <- a
            a, b = b, a+b
        }
    }()
    return ch
}

// Usage — take first 10
fib := fibonacci()
for i := 0; i < 10; i++ {
    fmt.Println(<-fib)
}
```

The goroutine runs forever, producing values on demand. Caller pulls when ready. Backpressure is implicit: if the consumer is slow, the goroutine blocks at the next send.

> ⚠️ The generator goroutine leaks if the consumer stops. To avoid, pass a context for cancellation.

## Sequencing — ordering parallel results

```go
func process(items []int) []int {
    results := make([]int, len(items))
    var wg sync.WaitGroup
    
    for i, item := range items {
        wg.Add(1)
        go func(i, item int) {
            defer wg.Done()
            results[i] = expensive(item)
        }(i, item)
    }
    
    wg.Wait()
    return results       // in original order
}
```

Parallelize work but preserve order by writing to a pre-sized slice indexed by position.

## Futures

A "promise" of a future value:

```go
func async(fn func() int) <-chan int {
    ch := make(chan int, 1)
    go func() {
        ch <- fn()
    }()
    return ch
}

futureA := async(expensiveA)
futureB := async(expensiveB)
// both run in parallel

a := <-futureA
b := <-futureB
// blocks until each is ready
```

Buffered channel of size 1 so the producer can write and exit even before the consumer reads.

## Leaky bucket

```go
const burstSize = 5
const tokenRate = 100 * time.Millisecond

func leakyBucket() chan<- request {
    bucket := make(chan request, burstSize)
    
    go func() {
        for req := range bucket {
            process(req)
            time.Sleep(tokenRate)
        }
    }()
    
    return bucket
}

bucket := leakyBucket()
for req := range incoming {
    select {
    case bucket <- req:
        // accepted
    default:
        // bucket full; reject
        log.Println("dropped:", req)
    }
}
```

Each request waits its turn; the rate is enforced by the consumer's sleep. Requests beyond the buffer are dropped.

## Multiplexing

Read from several channels into one:

```go
func merge(channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    wg.Add(len(channels))
    
    for _, c := range channels {
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                out <- v
            }
        }(c)
    }
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

Same as fan-in. Use case: aggregating results from parallel work.

## Chaining computation

```go
// Chain: each operation forwards its result to the next
nums := generate()
squared := square(nums)
filtered := filter(squared, isEven)
sum := reduce(filtered, 0, add)
```

Each stage is a goroutine + channel. Highly composable.

## Anonymous closure for state

When a closure captures a variable, you get shared mutable state across goroutines (be careful):

```go
var counter int
incr := func() { counter++ }   // closure over `counter`

for i := 0; i < 1000; i++ {
    go incr()   // RACE!
}
```

Use atomic or mutex:

```go
var counter int64
incr := func() { atomic.AddInt64(&counter, 1) }
```

## Recover with goroutines

`recover()` only works in the goroutine where the panic happened. Each goroutine needs its own `defer/recover`:

```go
for i := 0; i < 10; i++ {
    go func(id int) {
        defer func() {
            if r := recover(); r != nil {
                log.Printf("goroutine %d panicked: %v", id, r)
            }
        }()
        risky(id)
    }(i)
}
```

A panic in a goroutine that's not recovered will crash the whole program. Be defensive at goroutine boundaries.

## Quit channel pattern

Closing a channel as a broadcast signal:

```go
quit := make(chan struct{})

// Spawn many goroutines
for i := 0; i < 100; i++ {
    go func() {
        for {
            select {
            case <-quit:
                return
            case <-time.After(time.Second):
                doSomething()
            }
        }
    }()
}

// Signal everyone to exit
close(quit)
```

Closing `quit` unblocks every `<-quit` simultaneously. All goroutines see the signal at once.

This is a fundamental Go idiom — though `context.WithCancel` is the modern replacement.

## Errgroup — coordinated error handling

For "spawn N goroutines, fail fast if any errors":

```go
import "golang.org/x/sync/errgroup"

var g errgroup.Group

g.Go(func() error { return doA() })
g.Go(func() error { return doB() })
g.Go(func() error { return doC() })

if err := g.Wait(); err != nil {
    log.Println("at least one failed:", err)
}
```

With `errgroup.WithContext`, on the first error the context is canceled, signalling other goroutines to stop. Common in production Go code.

## Quick reference

```go
// Worker pool
for i := 0; i < N; i++ {
    go func() { for task := range tasks { ... } }()
}

// Fan-in
for _, ch := range channels {
    go func(c <-chan T) { for v := range c { out <- v } }(ch)
}

// Pipeline
ch1 := stage1()
ch2 := stage2(ch1)
ch3 := stage3(ch2)

// Timeout
select {
case v := <-ch: ...
case <-time.After(d): ...
}

// Cancellation
select {
case <-ctx.Done(): return
case ...:
}

// Errgroup
g.Go(fn)
err := g.Wait()
```

## When patterns are overkill

Concurrency adds complexity. For:
- Sub-millisecond work, just call sequentially.
- I/O that's already async (HTTP/2, gRPC client), don't add another layer.
- Simple sequential pipelines, regular function calls beat channels.

Default to **simpler code**. Add concurrency when profiling shows it's worth it.

This concludes the Go book. You now know the language, the standard library, the tooling, and the canonical patterns. The next step is writing real programs — Go is best learned by use.

