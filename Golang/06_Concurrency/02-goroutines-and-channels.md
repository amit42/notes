# 6.2 — Goroutines and Channels

> **Goroutines** are functions launched concurrently with `go`. **Channels** are typed conduits for sending values between them. Together they're the foundation of Go's concurrency.

## Goroutines

Launch one:

```go
func main() {
    go sayHello()           // runs concurrently
    fmt.Println("main")
    time.Sleep(time.Second)  // give the goroutine time to run
}

func sayHello() {
    fmt.Println("hello from goroutine")
}
```

`go` schedules the function to run. It does **not** block — `main` continues immediately.

### Goroutine with anonymous function

```go
go func() {
    fmt.Println("inline")
}()

go func(n int) {
    fmt.Println(n)
}(42)
```

You pass arguments to anonymous goroutines at launch time. **Don't** rely on captured variables changing across iterations (the classic loop-variable trap from chapter 2.2 applies here too).

### Why you need synchronization

If `main` returns, all goroutines are killed:

```go
func main() {
    go func() { fmt.Println("hi") }()
    // main returns immediately; goroutine may or may not print
}
```

You need a way to wait. The naive `time.Sleep` works for examples but is wrong for real code. Use:

- **WaitGroup** (sync.WaitGroup).
- **Done channel**.
- **Context cancellation**.

(All covered in chapter 6.3.)

## Channels

A channel is a typed conduit. Declare with `chan T`:

```go
ch := make(chan int)         // unbuffered
ch := make(chan int, 5)      // buffered, capacity 5
```

### Send and receive

```go
ch <- 42              // send 42 to ch
x := <-ch             // receive from ch into x
fmt.Println(<-ch)     // receive and use directly
```

### Blocking behavior

**Unbuffered channels**:
- Send blocks until another goroutine receives.
- Receive blocks until another goroutine sends.

This synchronization is the **point** — two goroutines meet at the channel.

```go
ch := make(chan int)

go func() {
    ch <- 42        // blocks here
}()

fmt.Println(<-ch)   // receives 42; sender unblocks
```

Without the goroutine, you'd deadlock — the main goroutine would block on `ch <- 42`.

**Buffered channels** of capacity N:
- Send blocks only if the buffer is full.
- Receive blocks only if the buffer is empty.

```go
ch := make(chan int, 3)
ch <- 1            // doesn't block; buffer has room
ch <- 2
ch <- 3
ch <- 4            // BLOCKS — buffer full

go func() { fmt.Println(<-ch) }()
ch <- 4            // now works (buffer had a slot freed)
```

### Closing a channel

The sender signals "no more values" by closing:

```go
ch := make(chan int)

go func() {
    for i := 0; i < 3; i++ {
        ch <- i
    }
    close(ch)
}()

for v := range ch {
    fmt.Println(v)    // 0, 1, 2 — loop exits when ch is closed
}
```

After close:
- Receives return the **zero value** for the channel type.
- Receives can use the `, ok` form: `v, ok := <-ch` — `ok` is `false` after close.
- Sending to a closed channel **panics**.
- Closing an already-closed channel **panics**.

Rule: **only the sender closes**. (For complex multi-sender cases, you need coordination.)

### range over channel

```go
for v := range ch {
    process(v)
}
// exits when ch is closed
```

Equivalent to:

```go
for {
    v, ok := <-ch
    if !ok { break }
    process(v)
}
```

`range` over a channel is the idiomatic consumer loop.

## Producer-consumer pattern

```go
func producer(ch chan<- int) {
    defer close(ch)
    for i := 0; i < 10; i++ {
        ch <- i
    }
}

func consumer(ch <-chan int) {
    for v := range ch {
        fmt.Println("got:", v)
    }
}

func main() {
    ch := make(chan int)
    go producer(ch)
    consumer(ch)
}
```

Note the **directional channel types**:
- `chan<- int` — send-only.
- `<-chan int` — receive-only.

These are restrictions visible in the type system — the producer can only send, the consumer can only receive. Catches bugs at compile time.

## Channel as semaphore

A buffered channel can act as a counting semaphore:

```go
sem := make(chan struct{}, 3)   // allow 3 concurrent

func work(id int) {
    sem <- struct{}{}            // acquire
    defer func() { <-sem }()     // release

    // do work
}

for i := 0; i < 100; i++ {
    go work(i)
}
```

Up to 3 goroutines hold the semaphore at any time; the rest block on send.

## Common patterns

### Generator (lazy sequence)

```go
func generate() <-chan int {
    ch := make(chan int)
    go func() {
        defer close(ch)
        for i := 0; ; i++ {
            ch <- i * i
            if i >= 1000 { return }
        }
    }()
    return ch
}

for n := range generate() {
    fmt.Println(n)
}
```

The goroutine produces values; the caller consumes via `range`.

### Pipeline

A series of stages connected by channels:

```go
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * n
        }
    }()
    return out
}

// Pipeline: numbers -> squares -> printed
nums := generate()
squares := square(nums)
for n := range squares {
    fmt.Println(n)
}
```

Each stage is independent, runs concurrently with the others. Memory-efficient for streams of any size.

### Fan-out (multiple consumers)

```go
ch := make(chan int)

for i := 0; i < 3; i++ {       // 3 workers
    go func(id int) {
        for v := range ch {
            process(id, v)
        }
    }(i)
}

for i := 0; i < 100; i++ {
    ch <- i
}
close(ch)
```

Multiple goroutines receive from the same channel. The runtime distributes values among them — each value goes to exactly one consumer.

### Fan-in (multiple producers, one consumer)

```go
func merge(in1, in2 <-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    
    wg.Add(2)
    go func() {
        defer wg.Done()
        for v := range in1 { out <- v }
    }()
    go func() {
        defer wg.Done()
        for v := range in2 { out <- v }
    }()
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

Combines multiple input channels into one. Useful when collecting results from parallel workers.

## select — choosing among channels

```go
select {
case v := <-ch1:
    fmt.Println("from ch1:", v)
case v := <-ch2:
    fmt.Println("from ch2:", v)
case ch3 <- 42:
    fmt.Println("sent to ch3")
default:
    fmt.Println("nothing ready")
}
```

`select` waits until one case is ready. If multiple are ready, picks one at random. The `default` case makes it non-blocking.

### Timeout pattern

```go
select {
case v := <-ch:
    fmt.Println("got:", v)
case <-time.After(2 * time.Second):
    fmt.Println("timeout")
}
```

After 2 seconds, the `time.After` channel fires. The whole select returns.

### Quit pattern

```go
done := make(chan struct{})

go func() {
    for {
        select {
        case <-done:
            return        // exit goroutine
        case v := <-ch:
            process(v)
        }
    }
}()

// later: close(done) to signal exit
close(done)
```

When `done` is closed, the receive returns immediately, the goroutine exits. The whole "done channel" pattern is canonical.

### Polling pattern (non-blocking)

```go
select {
case v := <-ch:
    return v
default:
    return 0   // ch not ready
}
```

The `default` case makes the select non-blocking. Useful for "if a value is ready, take it; otherwise move on."

## Common pitfalls

### Goroutine leaks

```go
func processInBackground(input <-chan int) {
    go func() {
        for v := range input {
            send(v)
        }
    }()
}
```

If `input` is never closed and nothing's sending, this goroutine sits in `<-input` forever. **Goroutine leak**.

Always have a path for goroutines to exit. Use `context.Context`:

```go
go func() {
    for {
        select {
        case v := <-input:
            send(v)
        case <-ctx.Done():
            return
        }
    }
}()
```

### Sending to a closed channel

```go
ch := make(chan int)
close(ch)
ch <- 5     // PANIC: send on closed channel
```

Receiving from a closed channel is fine (returns zero value). Sending panics.

If multiple senders, they need to coordinate who closes.

### Closing a nil channel

```go
var ch chan int
close(ch)   // PANIC: close of nil channel
```

Always initialize with `make` before using.

### Closing twice

```go
close(ch)
close(ch)   // PANIC: close of closed channel
```

Use `sync.Once` if you need closer-safe behavior.

## Quick reference

```go
// Channel
ch := make(chan T)        // unbuffered
ch := make(chan T, n)     // buffered

// Send / receive
ch <- v
v := <-ch
v, ok := <-ch             // ok = false if closed

// Close
close(ch)                 // sender only; not on nil; not twice

// Directional types
chan<- T                  // send-only
<-chan T                  // receive-only

// Range
for v := range ch { ... } // exits on close

// Select
select {
case v := <-ch1: ...
case ch2 <- x: ...
case <-time.After(d): ...
default: ...
}
```

Idioms:
- **Goroutine + channel** is the basic concurrent unit.
- **Producer closes, consumer ranges**.
- **Directional types** for clarity and safety.
- **Done channel + select** for graceful exit.
- **time.After + select** for timeouts.

Next: sync primitives and coordination.
