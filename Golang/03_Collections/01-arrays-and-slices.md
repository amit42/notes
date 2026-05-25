# 3.1 — Arrays and Slices

> **Arrays** in Go are fixed-size sequences — rarely used directly. **Slices** are dynamic, resizable views over arrays — used everywhere. Understanding slice mechanics (length vs capacity, the underlying array) is essential.

## Arrays

```go
var a [5]int                    // zero-valued: [0 0 0 0 0]
b := [3]string{"a", "b", "c"}
c := [...]int{1, 2, 3, 4}       // length inferred (4)
```

The size is **part of the type**: `[3]int` and `[5]int` are different types. This makes arrays rigid; you almost always want a slice.

```go
len(a)       // 5
a[0] = 99
a[4]         // 0
```

Arrays are **values** — copied on assignment and function call:

```go
a := [3]int{1, 2, 3}
b := a               // full copy
b[0] = 99
fmt.Println(a[0])    // still 1
```

For large arrays, pass a pointer or use a slice.

## Slices

A slice is a struct of:
1. **Pointer** to an underlying array.
2. **Length** (number of accessible elements).
3. **Capacity** (size of the underlying array).

```go
s := []int{1, 2, 3}             // slice literal
t := make([]int, 5)             // length 5, capacity 5
u := make([]int, 5, 10)         // length 5, capacity 10
```

`make` allocates the underlying array.

```go
len(s)        // 3
cap(s)        // 3 — slice literals start with cap == len
```

### Slice operations

```go
s := []int{10, 20, 30, 40, 50}

s[0]            // 10
s[2]            // 30
s[1:3]          // [20 30] — sub-slice
s[:2]           // [10 20] — from start
s[3:]           // [40 50] — to end
s[:]            // [10 20 30 40 50] — full slice
```

Sub-slicing **shares the underlying array** — no copy:

```go
s := []int{1, 2, 3, 4, 5}
sub := s[1:3]
sub[0] = 99
fmt.Println(s)        // [1 99 3 4 5] — original modified!
```

This is a common source of bugs. If you need an independent copy, use `copy` or `append([]int{}, s...)`.

### append

`append` adds elements to a slice. May allocate a new underlying array:

```go
s := []int{1, 2, 3}
s = append(s, 4)              // [1 2 3 4]
s = append(s, 5, 6, 7)        // multiple at once
s = append(s, []int{8, 9}...) // append a slice
```

**You must reassign** the result. `append` may return a new slice with a different backing array.

When append exceeds capacity, Go allocates a **larger** underlying array (typically 2× cap when small, then 1.25× as it grows) and copies. Existing slices pointing to the old array are unaffected.

```go
s := []int{1, 2, 3}
t := append(s, 4)
s[0] = 99
fmt.Println(t)        // may or may not show 99 depending on whether append reallocated
```

This is subtle. Don't rely on shared backing after append.

### copy

```go
src := []int{1, 2, 3}
dst := make([]int, 3)
n := copy(dst, src)        // copies min(len(src), len(dst)) elements; returns n
```

`copy` is the explicit way to duplicate data between slices.

### len vs cap

```go
s := make([]int, 3, 10)
fmt.Println(len(s), cap(s))   // 3 10

s = append(s, 99)
fmt.Println(len(s), cap(s))   // 4 10 — no allocation, used spare cap

// Filling capacity
for i := 0; i < 7; i++ {
    s = append(s, i)
}
fmt.Println(len(s), cap(s))   // 11 ?? — once cap is hit, allocation happens
```

Knowing capacity helps you preallocate for performance:

```go
s := make([]int, 0, 1000)   // length 0, cap 1000
for i := 0; i < 1000; i++ {
    s = append(s, i)         // no reallocation
}
```

### Common operations

```go
// Iterate
for i, v := range s {
    fmt.Println(i, v)
}

// Reverse
for i, j := 0, len(s)-1; i < j; i, j = i+1, j-1 {
    s[i], s[j] = s[j], s[i]
}

// Delete element at index i (preserves order)
s = append(s[:i], s[i+1:]...)

// Delete element at index i (faster, doesn't preserve order)
s[i] = s[len(s)-1]
s = s[:len(s)-1]

// Insert at index i
s = append(s[:i], append([]int{newVal}, s[i:]...)...)

// Filter
var result []int
for _, x := range s {
    if x > 10 {
        result = append(result, x)
    }
}
```

### Multidimensional slices

```go
grid := make([][]int, 3)
for i := range grid {
    grid[i] = make([]int, 5)
}
grid[1][2] = 99
```

Each row is a separate slice — they don't have to be the same length (jagged).

### Bytes and slices

`[]byte` is a slice of bytes — used heavily for raw data, networking, file I/O:

```go
s := "hello"
b := []byte(s)          // copy
s2 := string(b)         // copy back

// Modify
b[0] = 'H'
fmt.Println(string(b))  // "Hello"
```

`string` and `[]byte` are mostly interchangeable but require explicit conversion.

## Memory considerations

### Slice of slice can hold large memory

```go
big := make([]byte, 1<<30)     // 1 GB
small := big[:10]              // 10 bytes... but the 1 GB is still referenced
```

`small` holds the underlying 1 GB array alive. To free the rest, copy:

```go
small := append([]byte{}, big[:10]...)
big = nil                       // now the 1 GB can be GC'd
```

### Pre-allocate when you know the size

```go
// Bad — multiple reallocations
var s []int
for i := 0; i < 1000; i++ {
    s = append(s, i)
}

// Good — single allocation
s := make([]int, 0, 1000)
for i := 0; i < 1000; i++ {
    s = append(s, i)
}
```

For huge slices, this is a significant perf win.

## Strings vs slices

A `string` is **immutable**; `[]byte` is mutable. Use strings for text constants, []byte when you need to mutate or do byte-level work.

```go
// Read-only — string is fine
const greeting = "Hello"

// Buffer manipulation — []byte
buf := make([]byte, 0, 1024)
buf = append(buf, "hello"...)    // strings can be appended to []byte
```

## When to use array vs slice

| Need | Use |
|---|---|
| Fixed-size sequence, known at compile time | Array |
| Dynamic, resizable | Slice |
| Pass by reference (no copy) | Slice (or pointer to array) |
| Cryptography, hashes (fixed-size) | Array (e.g., `[32]byte`) |

For 95%+ of code: **slice**.

## Quick reference

```go
// Declare
var a [5]int                   // array
s := []int{1, 2, 3}            // slice literal
s := make([]int, n)            // slice with length n, cap n
s := make([]int, n, m)         // length n, cap m

// Sub-slice
s[i:j]                         // shares backing array

// Append
s = append(s, x)
s = append(s, items...)        // append a slice

// Length / capacity
len(s), cap(s)

// Copy
copy(dst, src)
```

Next: maps.
