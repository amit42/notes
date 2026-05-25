# 4.1 — Structs

> A **struct** is a typed collection of fields. Go's primary mechanism for grouping related data. Combined with methods (next chapter) and interfaces, structs implement Go's "OOP" without classes or inheritance.

## Declaring a struct

```go
type Person struct {
    Name    string
    Age     int
    Email   string
}

// Create
var p Person                                // zero values: "", 0, ""
p2 := Person{Name: "Alice", Age: 30, Email: "alice@example.com"}
p3 := Person{"Bob", 25, "bob@example.com"}  // positional (fragile; avoid)
p4 := Person{Name: "Charlie"}               // omitted fields = zero value
```

The **named-field** form is idiomatic. Positional is fragile (breaks if fields reorder).

### Accessing fields

```go
fmt.Println(p2.Name)        // Alice
p2.Age = 31
```

## Pointer to struct

```go
p := &Person{Name: "Alice"}
fmt.Println(p.Name)         // Go auto-dereferences
p.Age = 30                  // same — no explicit *p
```

You can pass a struct by value (copies it) or by pointer (avoid copy, allow mutation).

## Constructors

Go has no constructors. Convention: a `NewX` function:

```go
func NewPerson(name string, age int) *Person {
    return &Person{
        Name: name,
        Age:  age,
    }
}

p := NewPerson("Alice", 30)
```

Returning `*Person` is common (avoids copy when the struct is non-trivial).

## Comparing structs

Structs are comparable with `==` if all their fields are comparable:

```go
p1 := Person{Name: "Alice", Age: 30}
p2 := Person{Name: "Alice", Age: 30}
fmt.Println(p1 == p2)        // true
```

Structs containing slices, maps, or functions are NOT comparable (compile error on `==`).

## Anonymous structs

For one-off use without naming a type:

```go
point := struct {
    X, Y int
}{X: 1, Y: 2}
fmt.Println(point.X)
```

Common for table-driven tests:

```go
tests := []struct {
    name     string
    input    int
    expected int
}{
    {"zero", 0, 0},
    {"positive", 5, 25},
    {"negative", -5, 25},
}
for _, tt := range tests {
    if got := square(tt.input); got != tt.expected {
        t.Errorf("%s: got %d, want %d", tt.name, got, tt.expected)
    }
}
```

## Field tags

Strings attached to fields, used by reflection-based libraries (JSON, XML, DB):

```go
type User struct {
    ID        int    `json:"id" db:"user_id"`
    Name      string `json:"name" db:"name"`
    Email     string `json:"email,omitempty" db:"-"`
    Password  string `json:"-" db:"password_hash"`
}
```

- `json:"name"` — when serializing to JSON, use the key `name`.
- `json:"email,omitempty"` — omit the field if zero-valued.
- `json:"-"` — never serialize this field (security: don't expose Password).
- `db:"-"` — same idea for DB libraries.

Tags are just strings; libraries parse them via reflection.

## Anonymous (embedded) fields

A struct can include another type as an **embedded field** — by declaring the type with no name:

```go
type Address struct {
    City    string
    Country string
}

type Person struct {
    Name string
    Address           // embedded
}

p := Person{
    Name: "Alice",
    Address: Address{City: "NYC", Country: "USA"},
}

fmt.Println(p.City)         // promoted! Works as if Person had a City field.
fmt.Println(p.Address.City) // also works (explicit access)
```

Embedded fields are **promoted** — their fields and methods are accessible directly. This is how Go does composition. **Composition over inheritance** in action.

### Embedding for code reuse

```go
type Animal struct {
    Name string
}
func (a Animal) Greet() string { return "Hi, I'm " + a.Name }

type Dog struct {
    Animal           // embedded
    Breed string
}

d := Dog{Animal: Animal{Name: "Rex"}, Breed: "Lab"}
fmt.Println(d.Greet())   // "Hi, I'm Rex" — method promoted
```

Dog "inherits" Animal's behavior — except there's no inheritance, just embedding (composition).

You can **override** by defining the same method on `Dog`:

```go
func (d Dog) Greet() string { return "Woof, I'm " + d.Name }
```

### Multiple embedding

```go
type A struct { ... }
type B struct { ... }

type C struct {
    A
    B
}
```

If A and B have a field/method with the same name, you must qualify: `c.A.X` vs `c.B.X`. The compiler won't resolve ambiguity.

## Nested vs embedded

```go
type Person struct {
    Name    string
    Address Address       // named field — must access as p.Address.City
}

type Person struct {
    Name    string
    Address               // embedded — can access as p.City OR p.Address.City
}
```

Embed when you want field/method promotion. Use named fields when you don't.

## Visibility (exports)

Uppercase first letter = exported (visible from other packages):

```go
type User struct {
    ID    int     // exported
    Email string  // exported
    pass  string  // package-private — other packages can't see this
}
```

Common idiom: store sensitive data in unexported fields.

## Struct size and memory

Go pads struct fields for alignment. Field order affects size:

```go
type A struct {
    a bool    // 1 byte
    b int64   // 8 bytes — needs 7 bytes of padding before
    c bool    // 1 byte
}
// total: 24 bytes (1 + 7 pad + 8 + 1 + 7 pad)

type B struct {
    b int64   // 8 bytes
    a bool    // 1 byte
    c bool    // 1 byte
}
// total: 16 bytes (8 + 1 + 1 + 6 pad)
```

For struct-heavy code: sort fields large-to-small to minimize padding.

`unsafe.Sizeof(x)` shows the actual size in bytes.

## Methods are next

Structs without methods are just data containers. Add behavior with methods — covered in the next chapter.

## Quick reference

```go
type T struct {
    Field1 Type1
    Field2 Type2 `tag:"value"`
    Embedded                    // promoted fields/methods
}

// Create
t := T{Field1: ..., Field2: ...}
t := &T{...}

// Access
t.Field1
t.Embedded.X                     // explicit
t.X                              // promoted (if Embedded has X)

// Anonymous
x := struct{ A, B int }{1, 2}
```

Next: methods.
