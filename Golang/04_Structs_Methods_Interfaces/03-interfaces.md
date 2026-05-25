# 4.3 — Interfaces

> An **interface** in Go is a set of method signatures. Any type that has all those methods **implicitly satisfies** the interface — no `implements` keyword. This is **structural typing**. Combined with Go's small standard interfaces (io.Reader, error, Stringer), it's the source of much of Go's expressiveness.

## Defining an interface

```go
type Animal interface {
    Sound() string
    Name() string
}
```

Three things:
1. The interface name (Animal).
2. A set of method signatures (Sound, Name).
3. **No implementation**.

## Implicit implementation

```go
type Dog struct{ name string }

func (d Dog) Sound() string { return "Woof" }
func (d Dog) Name() string  { return d.name }

type Cat struct{ name string }

func (c Cat) Sound() string { return "Meow" }
func (c Cat) Name() string  { return c.name }
```

No `implements Animal` declaration. The compiler sees that Dog and Cat have all the methods Animal requires, so they **automatically** satisfy it.

```go
var animals []Animal = []Animal{Dog{"Rex"}, Cat{"Whiskers"}}
for _, a := range animals {
    fmt.Println(a.Name(), "says", a.Sound())
}
```

This is **structural typing**: "if it walks like a duck and quacks like a duck..."

## Why implicit?

Implicit satisfaction means:

- **Decoupling**: a third-party type can satisfy your interface without modification.
- **Retrofitting**: you can write new interfaces and existing types automatically satisfy them.
- **Smaller code**: no boilerplate "implements" declarations.

Trade-off: harder to find which types satisfy an interface (your IDE / `gopls` does this).

## The empty interface

`interface{}` (or `any` in Go 1.18+) is the **empty interface** — every type satisfies it.

```go
var x any = 5
x = "hello"
x = []int{1, 2}
// x can hold anything
```

Used for:
- Generic containers (pre-Go 1.18).
- Function arguments that accept any type (e.g., `fmt.Println`).
- Storing heterogeneous values.

Cost: you need **type assertions** or **type switches** to recover the underlying type.

## Type assertions

```go
var i interface{} = "hello"

s := i.(string)         // panics if i isn't actually a string

s, ok := i.(string)     // safe form: ok=true if assertion holds
if ok {
    fmt.Println(s)
}
```

The `, ok` form is essential — don't let your code panic on unexpected types.

## Type switch

For checking multiple possible types:

```go
func describe(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("int: %d\n", v)
    case string:
        fmt.Printf("string: %q\n", v)
    case []int:
        fmt.Printf("slice of ints, length %d\n", len(v))
    default:
        fmt.Printf("unknown type: %T\n", v)
    }
}
```

`v` takes the asserted type in each case. The `default` case has the original interface type.

## Small interfaces — the Go style

Idiomatic Go interfaces are **small** — often 1-3 methods. The standard library is full of single-method interfaces:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

type Stringer interface {
    String() string
}
```

Compose them with embedding:

```go
type ReadWriter interface {
    Reader
    Writer
}

type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}
```

The benefit: huge interoperability. Any type with a Read method works with `io.Reader`-consuming functions.

```go
// All of these are io.Readers
*os.File
*bytes.Reader
*strings.Reader
*bufio.Reader
*http.Response.Body
net.Conn
```

When you write a function that takes an `io.Reader`, all of these (and many more) work.

## The interface composition principle

> "The bigger the interface, the weaker the abstraction." — Rob Pike

Small interfaces are reusable. Large interfaces force every implementer to know everything.

Bad:
```go
type Animal interface {
    Eat() error
    Sleep() error
    Move() error
    Reproduce() error
    Communicate(string) error
    Hunt() error
    // ... 20 more
}
```

Better — separate by capability:
```go
type Eater interface { Eat() error }
type Mover interface { Move() error }
type Communicator interface { Communicate(string) error }
```

A function that only needs `Move()` takes a `Mover`. Maximum flexibility.

## The `error` interface

The built-in `error` is just:

```go
type error interface {
    Error() string
}
```

Anything with an `Error() string` method is an error. This is why custom errors are easy:

```go
type NotFoundError struct{ ID int }
func (e *NotFoundError) Error() string { return fmt.Sprintf("not found: %d", e.ID) }

return &NotFoundError{ID: 42}
```

## Embedded interfaces

Interfaces can embed other interfaces:

```go
type ReadCloser interface {
    Reader
    Closer
}
```

A type satisfies `ReadCloser` if it satisfies both `Reader` and `Closer`.

## Empty interface in containers (pre-generics)

Before Go 1.18, `interface{}` was how you wrote generic containers:

```go
type Stack []interface{}

func (s *Stack) Push(x interface{}) { *s = append(*s, x) }
func (s *Stack) Pop() interface{} { ... }
```

Now with generics:

```go
type Stack[T any] []T

func (s *Stack[T]) Push(x T) { *s = append(*s, x) }
func (s *Stack[T]) Pop() T { ... }
```

Type-safe; no assertions needed when popping.

Most existing Go code uses `interface{}` containers. New code uses generics.

## nil interface vs typed nil

A classic Go trap:

```go
type MyError struct{}
func (m *MyError) Error() string { return "oops" }

func doSomething() error {
    var p *MyError = nil
    return p           // returns a non-nil interface containing nil pointer
}

err := doSomething()
if err != nil {
    fmt.Println(err)   // prints! Surprised? You returned `nil` (a typed pointer)
}
```

The returned interface has type `*MyError` and value `nil`. The interface itself is NOT nil — it's `(*MyError, nil)`.

Fix: return nil directly when there's no error:

```go
func doSomething() error {
    if conditionForError {
        return &MyError{}
    }
    return nil           // untyped nil
}
```

This is the most-asked Go interview gotcha. Memorize it.

## The reflect package

For inspecting types and values at runtime:

```go
import "reflect"

x := 42
t := reflect.TypeOf(x)        // int
v := reflect.ValueOf(x)       // 42

fmt.Println(t, v)
```

Reflection is powerful but:
- Slow.
- Loses type safety.
- Generally avoided unless you're writing a library (JSON marshalling, ORMs, etc.).

For application code: prefer interfaces over reflection.

## Implementation tricks

### Compile-time interface check

To verify a type satisfies an interface at compile time:

```go
var _ Animal = Dog{}     // compiler verifies Dog implements Animal
```

If Dog doesn't satisfy Animal, this fails to compile. Useful as a contract guard.

### Interface in a function signature

```go
func WriteThing(w io.Writer, s string) error {
    _, err := w.Write([]byte(s))
    return err
}
```

Accepts any Writer. File, network connection, byte buffer, even an HTTP response — all work.

This is the "accept interfaces, return structs" idiom: take interfaces to maximize what callers can pass; return concrete types so callers have full power.

## Real-world examples

### io.Reader / Writer ecosystem

Pipelining readers and writers — building blocks for all of Go's IO:

```go
// Copy from one to another
io.Copy(dst, src)

// Compress, encrypt, write to file:
file, _ := os.Create("out.gz")
gz := gzip.NewWriter(file)
io.Copy(gz, src)
gz.Close()
file.Close()
```

### sort.Interface

For custom sorting:

```go
type byAge []Person
func (a byAge) Len() int           { return len(a) }
func (a byAge) Less(i, j int) bool { return a[i].Age < a[j].Age }
func (a byAge) Swap(i, j int)      { a[i], a[j] = a[j], a[i] }

sort.Sort(byAge(people))
```

(Modern Go: use `sort.Slice` with a comparator function.)

### http.Handler

```go
type Handler interface {
    ServeHTTP(w http.ResponseWriter, r *http.Request)
}
```

One method. Any HTTP framework / library that wraps net/http composes with this.

## Quick reference

```go
// Define
type I interface {
    M1() T1
    M2(x T2) T3
}

// Implicit satisfaction — no "implements"
type S struct{}
func (s S) M1() T1     { ... }
func (s S) M2(x T2) T3 { ... }

// Use
var i I = S{}

// Type assertion
x, ok := i.(S)         // safe
x := i.(S)             // panics if wrong

// Type switch
switch v := i.(type) {
case S:  ...
case T:  ...
default: ...
}

// Empty interface
var x any = ...        // accepts anything
```

Idioms:
- **Small interfaces** — 1-3 methods.
- **Accept interfaces, return concrete types.**
- **Compose interfaces** by embedding.
- **`String() string`** to control printing.
- **`Error() string`** for custom errors.

Interfaces are Go's superpower. Master them and you'll write much more flexible code.

Next: packages and modules.
