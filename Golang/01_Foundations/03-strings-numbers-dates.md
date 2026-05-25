# 1.3 — Strings, Numbers, Dates

> Quick tour of the common stdlib operations on the basic data types. Strings are UTF-8 bytes; conversion to and from numbers goes through `strconv`; dates and times via `time`.

## Strings

### Concatenation

```go
s := "Hello" + ", " + "World"
fmt.Println(s)

var b strings.Builder        // efficient for many concatenations
b.WriteString("Hello")
b.WriteString(", ")
b.WriteString("World")
s2 := b.String()
```

Use `strings.Builder` when concatenating in a loop — avoids creating many temporary strings.

### Indexing and slicing

```go
s := "hello"
b := s[0]              // 'h' (a byte, not a rune)
sub := s[1:4]          // "ell"
```

Indexing yields a **byte**. For UTF-8 strings with multi-byte characters, use runes:

```go
for _, r := range s {
    fmt.Printf("%c", r)   // iterates by rune
}

runes := []rune(s)
fmt.Println(runes[0])     // first rune
```

### Common operations (`strings` package)

```go
strings.Contains(s, "ell")            // true
strings.HasPrefix(s, "he")            // true
strings.HasSuffix(s, "lo")            // true
strings.ToLower(s), strings.ToUpper(s)
strings.TrimSpace("  hi  ")           // "hi"
strings.Replace(s, "l", "L", -1)      // -1 means replace all
strings.Split("a,b,c", ",")           // []string{"a", "b", "c"}
strings.Join([]string{"a", "b"}, ",") // "a,b"
strings.Index(s, "lo")                // 3
strings.Count(s, "l")                 // 2
```

### Strings and bytes

```go
s := "hello"
b := []byte(s)               // copy to byte slice
s2 := string(b)              // copy back

// Iterating bytes
for i := 0; i < len(s); i++ {
    fmt.Println(s[i])         // each byte
}
```

A `string` is immutable. To mutate, convert to `[]byte`, modify, convert back.

## Numbers

### `strconv` for parsing and formatting

```go
import "strconv"

// String -> int
n, err := strconv.Atoi("42")            // 42, nil
n2, err2 := strconv.ParseInt("FF", 16, 64) // 255 (hex)

// Int -> string
s := strconv.Itoa(42)                   // "42"
s2 := strconv.FormatInt(255, 16)        // "ff"

// String <-> float
f, err := strconv.ParseFloat("3.14", 64)
s3 := strconv.FormatFloat(3.14, 'f', 2, 64)  // "3.14"

// String <-> bool
b, err := strconv.ParseBool("true")
s4 := strconv.FormatBool(true)
```

### `fmt` for formatted output

```go
fmt.Printf("%d %s %f\n", 42, "hello", 3.14)

// Common verbs
%d   // decimal int
%b   // binary
%o   // octal
%x   // hex (lowercase)
%X   // hex (uppercase)
%c   // character
%s   // string
%q   // quoted string
%v   // default format
%+v  // struct with field names
%#v  // Go syntax representation
%T   // type
%f   // float
%e   // scientific notation
%t   // bool
```

`Sprintf` returns a string; `Fprintf` writes to a writer; `Println` auto-spaces and newlines.

### Math operations

```go
import "math"

math.Abs(-3.14)
math.Sqrt(2)
math.Pow(2, 10)
math.Min(a, b)        // float64 only
math.Max(a, b)
math.Floor(x), math.Ceil(x), math.Round(x)
math.Pi
math.MaxInt64, math.MinInt64
```

For arbitrary-precision math: `math/big` package (Int, Float, Rat).

### Integer overflow

Go does **not** check for integer overflow:

```go
var x int8 = 127
x++                   // x is now -128, no error
```

Be aware when working near type limits.

## Dates and Times

### Current time

```go
import "time"

now := time.Now()
fmt.Println(now)              // 2026-05-24 15:30:45.123 -0700 PDT
fmt.Println(now.Unix())       // seconds since epoch
fmt.Println(now.UnixNano())   // nanoseconds since epoch
```

### Constructing

```go
t := time.Date(2026, time.May, 24, 15, 30, 0, 0, time.UTC)
```

### Formatting

Go uses a **reference time** for format strings:
```
Mon Jan 2 15:04:05 MST 2006
```

Memorise that or look up the layout each time:

```go
t.Format("2006-01-02")          // "2026-05-24"
t.Format("Jan 2, 2006")         // "May 24, 2026"
t.Format("15:04:05")            // "15:30:00"
t.Format(time.RFC3339)          // "2026-05-24T15:30:00Z"
```

Common predefined: `time.RFC3339`, `time.RFC822`, `time.Kitchen`.

### Parsing

```go
t, err := time.Parse("2006-01-02", "2026-05-24")
```

### Durations

```go
d := 5 * time.Second
d2 := 1 * time.Hour + 30 * time.Minute

later := time.Now().Add(d)
duration := time.Since(now)       // duration since `now`
remaining := time.Until(later)

time.Sleep(2 * time.Second)
```

`time.Duration` is just `int64` (nanoseconds). The constants `time.Second`, `time.Millisecond`, etc., make it readable.

### Timers and tickers

```go
// Single firing
timer := time.NewTimer(3 * time.Second)
<-timer.C
fmt.Println("3 seconds passed")

// Periodic
ticker := time.NewTicker(1 * time.Second)
for t := range ticker.C {
    fmt.Println("tick", t)
}
```

Used heavily in concurrency (chapter 6).

## Common idioms

### Convert int to string

```go
// Don't do this
s := string(42)              // "*" — interprets 42 as a Unicode codepoint!

// Do this
s := strconv.Itoa(42)
// or
s := fmt.Sprintf("%d", 42)
```

### Build a string in a loop

```go
// Slow — creates a new string each time
s := ""
for i := 0; i < 1000; i++ {
    s += fmt.Sprintf("%d", i)
}

// Fast — uses internal buffer
var b strings.Builder
for i := 0; i < 1000; i++ {
    fmt.Fprintf(&b, "%d", i)
}
s := b.String()
```

### Compare floats with tolerance

```go
a, b := 0.1+0.2, 0.3
if a == b { /* not necessarily true */ }
if math.Abs(a-b) < 1e-9 { /* safe */ }
```

Standard floating-point caveats apply.

Next: pointers.
