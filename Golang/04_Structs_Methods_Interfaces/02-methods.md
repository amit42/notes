# 4.2 — Methods

> A **method** is a function with a **receiver** — the type it's defined on. Methods provide behavior; structs provide state. Together they form Go's answer to "objects."

## Defining a method

```go
type Rectangle struct {
    Width, Height float64
}

// Method
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Use
r := Rectangle{Width: 3, Height: 4}
fmt.Println(r.Area())   // 12
```

The `(r Rectangle)` is the **receiver**. Inside the method, `r` is the instance.

## Value vs pointer receivers

Two flavours:

```go
func (r Rectangle) Area() float64 { ... }      // value receiver
func (r *Rectangle) Scale(f float64) {         // pointer receiver
    r.Width *= f
    r.Height *= f
}
```

| Value receiver | Pointer receiver |
|---|---|
| Operates on a **copy** | Operates on the **original** |
| Can't mutate original | Can mutate |
| OK for small structs | Needed for mutation or large structs |
| Method works on both `T` and `*T` callers | Same |

```go
r := Rectangle{Width: 3, Height: 4}
r.Scale(2)
fmt.Println(r.Width)   // 6 — modified

// Go auto-takes address for pointer methods
// equivalent to (&r).Scale(2)
```

### Rule of thumb for picking

- **Mutation needed** → pointer receiver.
- **Large struct** (> ~32 bytes) → pointer receiver (avoid copying).
- **Small, immutable** → value receiver.
- **Consistency**: if any method uses pointer receiver, prefer pointers for all of them on that type.

The third point matters because mixing causes subtle bugs:

```go
type T struct { ... }
func (t T) M1() { ... }    // value receiver
func (t *T) M2() { ... }   // pointer receiver

// Calling M1 with a pointer or M2 with a value: Go often "just works" but...
```

## Methods on any type, not just structs

You can attach methods to any type defined in your package (not just structs):

```go
type Celsius float64

func (c Celsius) Fahrenheit() float64 {
    return float64(c)*9/5 + 32
}

t := Celsius(20)
fmt.Println(t.Fahrenheit())  // 68
```

You can't add methods to types from other packages (no monkey-patching). To add behavior, define a new type that wraps it:

```go
type MyTime time.Time

func (t MyTime) Pretty() string {
    return time.Time(t).Format("Mon Jan 2, 2006")
}
```

## Methods on slices, maps

```go
type IntList []int

func (l IntList) Sum() int {
    total := 0
    for _, v := range l {
        total += v
    }
    return total
}

xs := IntList{1, 2, 3, 4}
fmt.Println(xs.Sum())   // 10
```

Useful for adding sort, filter, etc., behavior to specific slice types.

## Methods vs functions

```go
// Method
func (r Rectangle) Area() float64 { ... }
r.Area()

// Function
func Area(r Rectangle) float64 { ... }
Area(r)
```

Functionally equivalent. The method form:
- Reads more naturally for code that "belongs to" a type.
- Allows the type to satisfy interfaces.

The function form:
- Doesn't require the function to be defined in the same package as the type.

Idiomatic Go uses methods for type-related behavior, functions for utilities.

## Method sets

The **method set** of a type determines what interfaces it satisfies.

| Receiver type | Method set of T | Method set of *T |
|---|---|---|
| value receiver | yes | yes |
| pointer receiver | NO | yes |

```go
type R struct{}
func (r R) V() { ... }      // value receiver
func (r *R) P() { ... }     // pointer receiver

var r R
r.V()          // ok
r.P()          // ok (Go auto-takes address)

var rp *R = &r
rp.V()         // ok
rp.P()         // ok
```

Both work in direct calls. The difference shows up with **interfaces**:

```go
type Stringer interface {
    String() string
}

type Foo struct{}
func (f *Foo) String() string { return "foo" }

var s Stringer
s = Foo{}      // compile error — Foo has no String() method (only *Foo does)
s = &Foo{}     // ok
```

If you store an interface value, the value's method set determines what satisfies the interface. **Pointer-receiver methods are NOT in the method set of the non-pointer value.**

This is the most common Go interface gotcha. Be aware.

## Method expressions and method values

```go
type Rect struct{ W, H float64 }
func (r Rect) Area() float64 { return r.W * r.H }

// Method value — bound to a specific instance
r := Rect{3, 4}
areaFn := r.Area              // captures r
fmt.Println(areaFn())         // 12

// Method expression — takes the receiver as first arg
areaFn2 := Rect.Area
fmt.Println(areaFn2(r))       // 12
```

Less commonly used; useful for callbacks.

## Methods on embedded types

When you embed, the outer type "inherits" the inner type's methods:

```go
type Animal struct { Name string }
func (a Animal) Greet() string { return "Hi, I'm " + a.Name }

type Dog struct {
    Animal      // embedded
    Breed string
}

d := Dog{Animal: Animal{Name: "Rex"}, Breed: "Lab"}
fmt.Println(d.Greet())   // "Hi, I'm Rex"
```

`Greet` is promoted to `Dog`. Calling `d.Greet()` is equivalent to `d.Animal.Greet()`.

You can **override** by defining a method with the same name on the outer:

```go
func (d Dog) Greet() string { return "Woof, I'm " + d.Animal.Name }
```

Now `d.Greet()` uses the Dog version.

## Idiomatic patterns

### Constructor + methods

```go
type Client struct {
    apiKey string
    baseURL string
    httpClient *http.Client
}

func NewClient(apiKey string) *Client {
    return &Client{
        apiKey: apiKey,
        baseURL: "https://api.example.com",
        httpClient: &http.Client{Timeout: 10 * time.Second},
    }
}

func (c *Client) GetUser(id int) (*User, error) { ... }
func (c *Client) ListUsers() ([]User, error) { ... }
```

Return `*Client`. Methods are on `*Client`. Standard Go API design.

### `String()` for custom printing

The `fmt` package uses `String() string` if defined:

```go
func (p Person) String() string {
    return fmt.Sprintf("%s (%d)", p.Name, p.Age)
}

p := Person{"Alice", 30}
fmt.Println(p)   // "Alice (30)" — calls p.String()
```

The `Stringer` interface (from `fmt`) is `interface { String() string }`. Satisfying it changes how `fmt.Print*` displays your type.

### `Error()` for custom errors

```go
type NotFoundError struct { ID int }
func (e *NotFoundError) Error() string { return fmt.Sprintf("not found: %d", e.ID) }

err := &NotFoundError{ID: 42}
fmt.Println(err)   // "not found: 42"
```

Satisfies the built-in `error` interface.

## Non-exported methods

Lowercase first letter = package-only:

```go
type Cache struct { ... }

func (c *Cache) Get(key string) (interface{}, bool) { ... }    // exported
func (c *Cache) cleanup() { ... }                              // private
```

Useful for internal helpers that shouldn't be part of the public API.

## Quick reference

```go
// Define
func (r ReceiverType) MethodName(params) returnType { ... }
func (r *ReceiverType) MethodName(params) returnType { ... }   // pointer receiver

// Calling
x.MethodName()        // Go auto-takes address for pointer receivers when needed

// Method set rule
// Pointer receiver methods are NOT in T's method set, only in *T's
```

Idioms:
- **Pointer receiver when method mutates** or struct is large.
- **`String()` method** for custom printing.
- **`Error()` method** for custom error types.
- **`NewT()` constructor functions** returning `*T`.

Next: interfaces — where methods earn their keep.
