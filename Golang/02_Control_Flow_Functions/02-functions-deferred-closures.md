# 2.2 — Functions, Defer, and Closures

> Functions in Go are first-class values. They can return multiple values, accept variable arguments, be passed around, and form closures. `defer` runs cleanup code reliably. These are the building blocks of idiomatic Go.

## Function basics

```go
func add(a int, b int) int {
    return a + b
}

func add(a, b int) int {        // same; types can be merged
    return a + b
}
```

The return type comes after the parameter list. Multiple parameters of the same type can be declared once.

### Multiple return values

```go
func divmod(a, b int) (int, int) {
    return a / b, a % b
}

q, r := divmod(10, 3)
```

This is **the** Go idiom for "value, error":

```go
func parseAge(s string) (int, error) {
    n, err := strconv.Atoi(s)
    if err != nil {
        return 0, fmt.Errorf("invalid age: %w", err)
    }
    return n, nil
}

age, err := parseAge("42")
if err != nil {
    return err
}
```

### Named return values

```go
func divmod(a, b int) (quotient, remainder int) {
    quotient = a / b
    remainder = a % b
    return                 // "naked" return — returns named values
}
```

Useful for documentation. Don't overuse — naked returns get confusing fast.

### Variadic parameters

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)               // 6
sum(1, 2, 3, 4, 5)         // 15

// Pass a slice
nums := []int{1, 2, 3}
sum(nums...)               // unpack
```

`...int` accepts any number of `int` args; inside the function, it's a `[]int`.

### Functions are values

```go
adder := func(a, b int) int { return a + b }
fmt.Println(adder(2, 3))   // 5

// Pass to other functions
func apply(f func(int, int) int, a, b int) int {
    return f(a, b)
}
fmt.Println(apply(adder, 4, 5))   // 9
```

Function types: `func(int, int) int`, `func(string) (int, error)`, etc.

### Anonymous functions

```go
func main() {
    func() {
        fmt.Println("immediately invoked")
    }()

    f := func(x int) int { return x * 2 }
    fmt.Println(f(5))      // 10
}
```

## Defer

`defer` schedules a function call to run when the surrounding function returns:

```go
func process(filename string) error {
    f, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer f.Close()         // will run when process() returns

    // ... use f
    return nil
}
```

Whether you return normally or via early return, `f.Close()` runs.

### Defer rules

1. **LIFO order**: multiple defers run in reverse declaration order.
2. **Arguments evaluated at defer time**, not at call time.
3. **Defers run even on panic** (unless the program exits).

```go
func example() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
    fmt.Println("body")
}
// Prints: body, 3, 2, 1
```

Argument evaluation gotcha:

```go
func main() {
    x := 1
    defer fmt.Println(x)    // x evaluated NOW (1)
    x = 2
}
// Prints 1, not 2
```

To capture later state, defer a closure:

```go
x := 1
defer func() { fmt.Println(x) }()   // closure captures x by reference
x = 2
// Prints 2
```

### Common uses

```go
// File cleanup
file, _ := os.Open(path)
defer file.Close()

// Lock release
mu.Lock()
defer mu.Unlock()

// Timing
start := time.Now()
defer func() { log.Println("took", time.Since(start)) }()

// Stack trace on panic
defer func() {
    if r := recover(); r != nil {
        log.Println("recovered:", r)
    }
}()
```

## Closures

A closure is a function that **captures variables from its surrounding scope**:

```go
func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

c := makeCounter()
fmt.Println(c())   // 1
fmt.Println(c())   // 2
fmt.Println(c())   // 3
```

Each call to `makeCounter()` returns a fresh closure with its own `count`.

### What "captures" means

The closure shares the variable with the surrounding scope. It doesn't copy:

```go
func main() {
    x := 5
    inc := func() { x++ }
    inc()
    fmt.Println(x)    // 6
}
```

Both `inc` and `main` see the same `x`.

### Closures over loop variables

The classic gotcha:

```go
funcs := []func(){}
for i := 0; i < 3; i++ {
    funcs = append(funcs, func() { fmt.Println(i) })
}
for _, f := range funcs {
    f()
}
// Pre-Go 1.22: prints 3, 3, 3
// Go 1.22+:    prints 0, 1, 2
```

Each iteration used to reuse the same `i`. Now each iteration has its own. If targeting older Go, you must shadow:

```go
for i := 0; i < 3; i++ {
    i := i              // capture per iteration
    funcs = append(funcs, func() { fmt.Println(i) })
}
```

### Closure as a callback

```go
func filter(items []int, pred func(int) bool) []int {
    var result []int
    for _, x := range items {
        if pred(x) {
            result = append(result, x)
        }
    }
    return result
}

odds := filter([]int{1,2,3,4,5}, func(x int) bool { return x%2 == 1 })
// [1, 3, 5]
```

## Recursion

```go
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1)
}
```

Go does **not** do tail-call optimization. Deep recursion can blow the stack. Default goroutine stack starts small but grows. For deeply recursive algorithms, consider rewriting iteratively or use explicit stack.

## init() functions

A function named `init()` runs automatically before `main()`. Each file can have one (or more).

```go
package main

import "fmt"

func init() {
    fmt.Println("initializing")
}

func main() {
    fmt.Println("main")
}
// Prints: initializing, main
```

Used for: package setup, global validation, registering. Don't overuse — implicit init code is hard to debug.

## main() function

The entry point — only in package `main`:

```go
package main

func main() {
    // program starts here
}
```

When `main()` returns, the program exits.

## Higher-order functions

Functions that take or return functions. Common patterns:

### Map / filter / reduce (manual)

Go doesn't have a built-in `map`/`filter`/`reduce`. You write them yourself or use generics (Go 1.18+):

```go
func Map[T, U any](items []T, fn func(T) U) []U {
    result := make([]U, len(items))
    for i, x := range items {
        result[i] = fn(x)
    }
    return result
}

doubled := Map([]int{1,2,3}, func(x int) int { return x * 2 })
```

Many Go codebases just write the explicit `for` loop — usually clearer.

## Quick reference

```go
// Function
func name(params) returnType { ... }
func name(params) (a, b returnType) { ... }   // multiple returns
func name(items ...T) { ... }                  // variadic

// Defer
defer cleanup()
defer func() { ... }()         // closure

// Closure
counter := func() int { ... }
```

Idioms:
- **Multiple return: `(result, error)`** — pervasive.
- **Defer for cleanup** — every file open, every mutex lock, every started timer.
- **Closures for callbacks** — sorting, filtering, HTTP handlers.

Next: arrays and slices.
