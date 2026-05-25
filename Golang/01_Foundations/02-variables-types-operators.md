# 1.2 — Variables, Types, and Operators

> Go is statically typed with strong inference. Most declarations use `:=` and let the compiler figure out the type. Constants are first-class. Operators work like C/Java with a few twists.

## Files, keywords, identifiers

Every `.go` file starts with a `package` declaration:

```go
package main      // executable; must have a main() function
package mylib     // library; importable
```

Keywords (reserved):

```
break    default    func    interface    select
case     defer      go      map          struct
chan     else       goto    package      switch
const    fallthrough if      range        type
continue for        import  return       var
```

Just 25. The simplicity is the point.

**Identifiers**: letters, digits, `_`. Must start with a letter or `_`.

**Visibility** by case: **Uppercase first letter = exported** (visible from other packages). lowercase = package-private.

```go
package mylib

var PublicVar int          // accessible from other packages
var privateVar int         // not accessible

func PublicFunc() {}       // exported
func privateFunc() {}      // package-only
```

## Declaring variables

Three forms:

### 1. Full form

```go
var x int = 5
var y int               // zero value: 0
var z = 5               // type inferred
```

### 2. Short form (most common inside functions)

```go
x := 5                  // declare + assign + infer type
name := "Alice"
ratio := 3.14
```

`:=` is **only** usable inside functions and only for fresh declarations. Outside functions, use `var`.

### 3. Multiple declarations

```go
var (
    name = "Alice"
    age  = 30
    pi   = 3.14159
)

x, y, z := 1, 2, 3       // multiple short
a, b = b, a              // swap (no temp variable)
```

## Zero values

Every type has a **zero value** — what an uninitialized variable equals:

| Type | Zero value |
|---|---|
| `int`, `int8`, ..., `uint` | `0` |
| `float32`, `float64` | `0.0` |
| `bool` | `false` |
| `string` | `""` |
| pointers, slices, maps, channels, functions, interfaces | `nil` |
| structs | each field at its zero value |

No "undefined" or "uninitialized." `var x int` immediately means `x == 0`.

## Scope

- **Block scope**: variables declared inside `{}` are visible only inside.
- **Function scope**: parameters, local variables.
- **Package scope**: declared outside functions.
- **No** implicit globals across files within the same package — they share scope.

Variables in inner scopes can **shadow** outer ones. Compiler warns; `go vet` catches.

## Constants

```go
const Pi = 3.14159
const MaxItems = 100
const greeting = "Hello"

// Grouped
const (
    StatusOK    = 200
    StatusBad   = 400
    StatusError = 500
)
```

Constants are computed at compile time. Can be typed or untyped:

```go
const MaxAge int = 100         // typed
const Hello = "Hello"          // untyped
```

Untyped constants are flexible — they take on the type they're used in.

### `iota` — enum-like counters

```go
const (
    Sunday    = iota   // 0
    Monday             // 1
    Tuesday            // 2
    Wednesday          // 3
)
```

`iota` increments per line within a const block. Useful for enums:

```go
const (
    Red   = 1 << iota  // 1
    Green              // 2
    Blue               // 4
)
```

## Primitive types

### Integers

- **Sized**: `int8`, `int16`, `int32`, `int64`, `uint8` (alias `byte`), `uint16`, ..., `uint64`.
- **Platform**: `int`, `uint` (32 or 64 bit depending on platform).
- **Special**: `rune` (alias for `int32`, used for Unicode codepoints).

Default integer: `int`.

### Floats

- `float32`, `float64`. Default: `float64`.

### Booleans

`true`, `false`. No truthy/falsy values — `if 0` is a compile error.

### Strings

Immutable UTF-8 byte sequences:

```go
s := "Hello, 世界"
fmt.Println(len(s))           // 13 — bytes, not chars
for i, r := range s {
    fmt.Printf("%d: %c\n", i, r)  // iterate by rune
}
```

`len(s)` is byte length. To get the rune count: `utf8.RuneCountInString(s)`.

### Complex numbers

`complex64`, `complex128`. Rarely used.

## Type conversion

**No implicit conversion**. You must convert explicitly:

```go
i := 5
f := float64(i)
var x int8 = int8(i)
```

```go
i := 5
f := 3.0
// sum := i + f       // compile error
sum := float64(i) + f  // ok
```

This is strict but prevents bug classes (`int + float` mixing).

## Operators

### Arithmetic

`+`, `-`, `*`, `/`, `%`. Integer division truncates: `7 / 2 == 3`.

### Comparison

`==`, `!=`, `<`, `<=`, `>`, `>=`. Return `bool`.

### Logical

`&&`, `||`, `!`. Short-circuit.

### Bitwise

`&`, `|`, `^` (XOR), `<<`, `>>`, `&^` (AND NOT).

### Assignment

`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `&^=`.

### Address and dereference

`&x` — address of `x`. `*p` — dereference `p`.

### No `++` / `--` as expressions

```go
i++         // statement; ok
j := i++    // compile error — ++ is not an expression
```

This is one of Go's deliberate language simplifications.

## Type inference in detail

When the compiler infers a type:

```go
x := 5            // x is int (default integer)
y := 3.14         // y is float64 (default float)
z := "hello"      // z is string
b := true         // b is bool
a := []int{1,2}   // a is []int
```

For numeric literals without type context: integers → `int`, decimals → `float64`.

To force a specific type:

```go
var x int32 = 5
y := int32(5)
```

## Type aliases vs type definitions

```go
type MyInt = int       // alias — MyInt IS int (same type)
type Celsius int       // new type — Celsius is DISTINCT from int
```

The first is an alias (rarely useful). The second creates a new, type-safe wrapper. With `type Celsius int`, you can't accidentally add a Celsius to a Fahrenheit:

```go
type Celsius int
type Fahrenheit int

c := Celsius(20)
f := Fahrenheit(68)
// total := c + f       // compile error
```

## Quick reference

```go
// Declaration
var x int = 5
var x = 5
x := 5
const Pi = 3.14

// Conversion (explicit, always)
f := float64(x)

// Visibility
PublicVar     // exported
privateVar    // package-private

// Default integer = int, default float = float64
```

Next: strings, numbers, and dates — the building blocks of useful programs.
