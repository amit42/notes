# 1.4 — Pointers

> Go has pointers — values that hold memory addresses — but with **no pointer arithmetic**. Pointers exist for two reasons: passing references to functions (so they can modify the original) and avoiding copying large structs.

## What a pointer is

A pointer holds the **memory address** of another value:

```go
x := 42
p := &x         // p points to x
fmt.Println(*p) // 42 — dereference

*p = 100        // assign through pointer
fmt.Println(x)  // 100
```

| Operator | Meaning |
|---|---|
| `&x` | "address of x" — yields a pointer |
| `*p` | "value at p" — dereferences |

The type of `&x` where `x` is `int` is `*int`.

## Declaring pointers

```go
var p *int            // nil pointer
x := 5
p = &x                // now p points to x

p2 := new(int)        // allocates an int, returns a pointer
*p2 = 10              // ok

// new is rarely used; usually you do this:
p3 := &SomeStruct{}
```

`new(T)` allocates a zero-valued T and returns `*T`. Most idiomatic Go uses `&T{...}` instead.

## Nil pointers

```go
var p *int
if p != nil {
    fmt.Println(*p)
}
*p = 5                // RUNTIME PANIC: nil pointer dereference
```

Always check for nil before dereferencing, especially in function parameters.

## Why pointers exist in Go

### 1. Passing by reference for mutation

By default, Go passes function arguments **by value** — a copy:

```go
func increment(x int) {
    x++              // modifies the local copy
}

func main() {
    n := 5
    increment(n)
    fmt.Println(n)   // still 5
}
```

To modify the caller's value, pass a pointer:

```go
func increment(p *int) {
    *p++
}

func main() {
    n := 5
    increment(&n)
    fmt.Println(n)   // 6
}
```

### 2. Avoiding copies of large structs

```go
type BigStruct struct {
    data [10000]int
}

func process(b BigStruct) { ... }       // copies all 10000 ints
func processPtr(b *BigStruct) { ... }   // copies just the pointer (8 bytes)
```

For anything bigger than a few words, pass a pointer.

## No pointer arithmetic

```go
p := &arr[0]
p++              // compile error
```

You can't walk memory with `p++` or `p+1`. To access nearby elements, use slice indexing.

This restriction is deliberate — it eliminates a major class of memory-corruption bugs.

## Pointer to a struct

```go
type Person struct {
    Name string
    Age  int
}

p := &Person{Name: "Alice", Age: 30}

// Two equivalent ways to access fields
fmt.Println((*p).Name)   // explicit dereference
fmt.Println(p.Name)      // shortcut — Go auto-dereferences
```

`p.Name` works because Go automatically dereferences struct pointers for field access. Most idiomatic.

## Pointer to a function argument vs return

You can return a pointer to a local variable from a function safely:

```go
func newPerson(name string) *Person {
    p := Person{Name: name}
    return &p           // safe — Go's GC keeps it alive
}
```

This would be undefined behavior in C (returning address of a stack local). In Go, the compiler does **escape analysis** and heap-allocates the variable if it escapes. No leaks; no dangling pointers.

## When to use pointers, when not to

### Use a pointer when:

- The function needs to mutate the caller's value.
- The struct is large (avoid copying).
- You want to indicate "this might be nil / optional."
- The method needs a pointer receiver (chapter 4).

### Don't use a pointer when:

- The value is small and you don't need to mutate.
- Pointer adds indirection for no benefit.
- It muddies the API (callers wonder if nil is meaningful).

Rule of thumb: structs over 1 KB → pointer; structs under 32 bytes → value; in between, depends.

## Common pitfalls

### Pointer to loop variable

```go
// WRONG — all entries point to the same memory
var ptrs []*int
for i := 0; i < 3; i++ {
    ptrs = append(ptrs, &i)
}
for _, p := range ptrs {
    fmt.Println(*p)   // all print 3, not 0, 1, 2
}
```

Each loop iteration **reuses** the same `i`. To capture, copy:

```go
for i := 0; i < 3; i++ {
    i := i           // shadow with local copy
    ptrs = append(ptrs, &i)
}
```

> Go 1.22 fixed this — loop variables now scoped per iteration. But if you're on older Go, this trap is real.

### Comparing pointers

```go
a := &Person{Name: "X"}
b := &Person{Name: "X"}
fmt.Println(a == b)        // false — different addresses
fmt.Println(*a == *b)      // true — same values
```

`==` on pointers compares addresses. Use `*a == *b` for value comparison.

### nil interface vs nil pointer

A subtle trap:

```go
var p *Person = nil
var i interface{} = p
fmt.Println(i == nil)      // false! Surprising.
```

An interface is `(type, value)`. Here `i` has type `*Person` and value `nil` — not the same as the zero-value interface (no type, no value). Common interview question; common bug source.

## Idiomatic Go

The community has settled some conventions:

- Receiver names are short: `p`, `s`, `b` for pointers.
- Return `*T` from constructors: `func NewClient() *Client`.
- For getters: prefer value receivers if struct is small.
- For setters / mutating methods: use pointer receivers.
- Don't write `var p *Person = nil` — `var p *Person` is sufficient.

## Quick reference

```go
// Take address
p := &x

// Dereference
*p = ...

// Allocate
p := new(T)
p := &T{...}

// Check nil before deref
if p != nil { ... }

// Field access via pointer (Go auto-derefs)
p.Field    // not (*p).Field

// No pointer arithmetic
// p++ is a compile error
```

Next: control flow.
