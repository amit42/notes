# Go (Golang) — A Refined Study Book

## What Go is, briefly

Go is a statically-typed, compiled, garbage-collected language designed at Google in 2007 by Robert Griesemer, Rob Pike, and Ken Thompson. Its priorities:

- **Simplicity** — small language, few features.
- **Concurrency** — goroutines and channels are first-class.
- **Compilation speed** — fast builds even for large programs.
- **Tooling** — formatter, race detector, test runner, profiler all built in.

If you're coming from Python, you'll appreciate the type system and speed. From Java, you'll appreciate the brevity. From C, you'll appreciate the GC. From Rust, you'll appreciate the simplicity (at the cost of borrow-checker safety).

## What this book covers

```
1. Foundations             ── variables, types, pointers, basics
2. Control Flow & Functions  ── if/switch/for, functions, defer, closures
3. Collections             ── arrays, slices, maps
4. Structs, Methods, Interfaces ── Go's "OOP" model
5. Packages, IO, Tooling   ── stdlib, files, JSON, errors, testing
6. Concurrency             ── goroutines, channels, sync, patterns
7. Web and Networking      ── net/http, templates, gRPC, app layout
```

23 chapters total. Each is short, focused, and idiomatic.

## Reading paths

### Cover-to-cover

The chapters build on each other. Each chapter assumes the previous.

### "I'm familiar with another language, just teach me Go"

Read chapters 1, 4, 6. Skim the rest.

### "I just need concurrency"

Read chapter 6 directly. The other chapters provide context but aren't strictly required for concurrency.

### "I'm preparing for a Go interview"

Read chapters 4 (interfaces!), 6 (concurrency!), and 1.2 (the type system). These are what interviewers probe.

---

## Chapter 1 — Foundations

- [1.1 Overview and Philosophy](./01_Foundations/01-overview-and-philosophy.md) — *History, what makes Go different.*
- [1.2 Variables, Types, Operators](./01_Foundations/02-variables-types-operators.md) — *Identifiers, type inference, constants, operators.*
- [1.3 Strings, Numbers, Dates](./01_Foundations/03-strings-numbers-dates.md) — *strconv, times, common idioms.*
- [1.4 Pointers](./01_Foundations/04-pointers.md) — *What they are, when to use them.*

## Chapter 2 — Control Flow & Functions

- [2.1 Control Flow](./02_Control_Flow_Functions/01-control-flow.md) — *if/else, switch, for, defer-related basics.*
- [2.2 Functions, Defer, Closures](./02_Control_Flow_Functions/02-functions-deferred-closures.md) — *Definition, multiple returns, variadic, defer, closures, recursion.*

## Chapter 3 — Collections

- [3.1 Arrays and Slices](./03_Collections/01-arrays-and-slices.md) — *Fixed arrays vs slices, capacity, append, copy.*
- [3.2 Maps](./03_Collections/02-maps.md) — *Declaration, lookup, idioms.*

## Chapter 4 — Structs, Methods, Interfaces

- [4.1 Structs](./04_Structs_Methods_Interfaces/01-structs.md) — *Composite types, tags, anonymous, embedded.*
- [4.2 Methods](./04_Structs_Methods_Interfaces/02-methods.md) — *Value vs pointer receivers, method sets.*
- [4.3 Interfaces](./04_Structs_Methods_Interfaces/03-interfaces.md) — *Structural typing, type assertions, type switch, empty interface, reflection.*

## Chapter 5 — Packages, IO, Tooling

- [5.1 Packages and Modules](./05_Packages_IO_Tooling/01-packages-and-modules.md) — *go.mod, imports, visibility, third-party deps.*
- [5.2 IO and Files](./05_Packages_IO_Tooling/02-io-and-files.md) — *Reading, writing, command-line input, buffers.*
- [5.3 JSON, XML, Error Handling](./05_Packages_IO_Tooling/03-encoding-and-error-handling.md) — *encoding/json, encoding/xml, errors, panic, recover.*
- [5.4 Testing and Benchmarking](./05_Packages_IO_Tooling/04-testing-and-benchmarking.md) — *go test, table-driven tests, benchmarks.*

## Chapter 6 — Concurrency

- [6.1 Concurrency Fundamentals](./06_Concurrency/01-concurrency-fundamentals.md) — *CSP, concurrency vs parallelism, races, deadlocks, starvation.*
- [6.2 Goroutines and Channels](./06_Concurrency/02-goroutines-and-channels.md) — *Spawning, channel types, buffered channels, range, close.*
- [6.3 Sync and Coordination](./06_Concurrency/03-sync-and-coordination.md) — *WaitGroup, mutex, select, sync, runtime.*
- [6.4 Concurrency Patterns](./06_Concurrency/04-concurrency-patterns.md) — *Generator, fan-in/fan-out, sequencing, timeouts, leaky bucket, futures, workers.*

## Chapter 7 — Web and Networking

- [7.1 `net/http` Servers](./07_Web_and_Networking/01-net-http-server.md) — *Handlers, ServeMux, middleware, routing libraries, production-grade `http.Server`.*
- [7.2 Templates](./07_Web_and_Networking/02-templates.md) — *`text/template` vs `html/template`, syntax, composition, XSS-safe rendering, `templ`.*
- [7.3 RPC and gRPC](./07_Web_and_Networking/03-rpc-and-grpc.md) — *`net/rpc` (legacy), gRPC with protobuf, streaming, Connect, REST vs gRPC vs GraphQL.*
- [7.4 The HTTP Client](./07_Web_and_Networking/04-http-client.md) — *Timeouts (always set!), connection pooling, retries, circuit breakers, observability.*
- [7.5 End-to-End Web App](./07_Web_and_Networking/05-web-app-tutorial.md) — *Project layout, config, structured logging, graceful shutdown, idiomatic DI.*

---

## Cheat-sheet — the whole book in 70 lines

### Foundations

- One language. One way. Strong opinions, weakly held.
- `var x int = 5`, `x := 5`, `const Pi = 3.14`. Type inference is heavy.
- Pointers exist but no pointer arithmetic. `&x` to take address, `*p` to dereference.
- Strings are immutable, UTF-8. `s[i]` returns a byte; use `for _, r := range s` for runes.

### Functions

- Multiple returns: `func div(a, b int) (int, error) { ... }`.
- Idiomatic Go returns `(result, error)` and checks immediately.
- `defer` runs when function returns. LIFO order.
- Functions are first-class. Closures work.

### Collections

- **Arrays**: fixed size. `[5]int`. Rarely used directly.
- **Slices**: dynamic. `[]int{1,2,3}`. Built on arrays. Has length AND capacity.
- `append(s, x)` may or may not allocate. Always reassign: `s = append(s, x)`.
- **Maps**: `map[K]V`. Zero value of missing key returned. Use `v, ok := m[k]` to check existence.

### Structs, Methods, Interfaces

- Structs are value types. `type Person struct { Name string }`.
- Methods: `func (p Person) Greet()` (value receiver) or `func (p *Person) Update()` (pointer).
- Interfaces are structural — implicitly satisfied. `type Reader interface { Read([]byte) (int, error) }`.
- Empty interface `interface{}` (or `any` in Go 1.18+) holds any value.
- No inheritance. Composition via embedded fields.

### Tooling

- `go fmt` formats. Non-negotiable.
- `go vet` checks. Run in CI.
- `go test ./...` runs all tests in subdirectories.
- `go mod init`, `go mod tidy` for dependency management.

### Concurrency

- **Goroutine** = lightweight thread, managed by Go runtime. Spawn with `go fn()`.
- **Channel** = typed conduit. `ch := make(chan int)`. Send `ch <- x`; receive `x := <-ch`.
- Channels block — unbuffered channel send blocks until receiver ready.
- **CSP** mantra: "Don't communicate by sharing memory; share memory by communicating."
- `select { case <-ch1: ... case <-ch2: ... case <-time.After(1*time.Second): ... }` for choice.
- `sync.WaitGroup` for "wait for N goroutines to finish."
- `sync.Mutex` when you must guard shared state (often a smell — prefer channels).
- Patterns: worker pool, fan-out/fan-in, generator, timeout via select.

### Web and Networking

- `net/http` is production-grade out of the box — no framework needed for most APIs.
- Always set timeouts on `http.Server` (slow-loris) and `http.Client` (hangs).
- `http.HandleFunc("METHOD /path/{id}", ...)` works in Go 1.22+. For richer routing, chi.
- Use `html/template` for HTML — auto context-aware escaping defends against XSS.
- Service-to-service: gRPC + protobuf (or Connect for HTTP/JSON compatibility). REST for public APIs.
- Client: reuse one `http.Client`, close `resp.Body`, retry idempotent calls with backoff + jitter.
- Project layout: `cmd/<bin>/main.go`, `internal/...`. DI via struct constructors. `log/slog` for structured logs.
- Graceful shutdown: `signal.NotifyContext` + `srv.Shutdown(ctx)`.

---

