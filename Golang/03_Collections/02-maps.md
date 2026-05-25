# 3.2 — Maps

> A map is Go's hash table: `map[K]V`. O(1) lookup, insertion, deletion. Iteration order is **random** by design.

## Declaration and initialization

```go
// Nil map (can't write to it!)
var m map[string]int
// m["x"] = 1   → runtime panic: assignment to entry in nil map

// Empty map
m := map[string]int{}
m := make(map[string]int)
m := make(map[string]int, 100)   // preallocate for ~100 entries

// Map literal
m := map[string]int{
    "alice":   30,
    "bob":     25,
    "charlie": 35,
}
```

Always initialize before writing. `var m map[string]int` is a nil map.

## Operations

```go
m["alice"] = 30          // insert / update
age := m["bob"]          // read; returns 0 (zero value) if missing
delete(m, "charlie")     // remove
len(m)                    // number of entries
```

### Checking for existence

```go
age, exists := m["bob"]
if exists {
    fmt.Println("Bob's age:", age)
} else {
    fmt.Println("Bob not found")
}
```

The two-return form: `value, ok`. **Idiomatic** for distinguishing "key present with zero value" from "key absent."

Without it:

```go
age := m["bob"]
// age is 0 — is Bob 0 years old, or not in the map?
```

Use the `, ok` form whenever this distinction matters.

## Iteration

```go
for key, value := range m {
    fmt.Println(key, value)
}

// Just keys
for key := range m {
    fmt.Println(key)
}

// Just values
for _, value := range m {
    fmt.Println(value)
}
```

**Iteration order is random**. Go deliberately randomizes it to prevent programmers from relying on a particular order. Don't write tests that assume order.

If you need ordering:

```go
import "sort"

keys := make([]string, 0, len(m))
for k := range m {
    keys = append(keys, k)
}
sort.Strings(keys)
for _, k := range keys {
    fmt.Println(k, m[k])
}
```

## Key types

Keys must be **comparable** with `==`. Allowed:

- Numeric types (int, float, etc.)
- Strings
- Bool
- Pointers
- Channels
- Interfaces (if the underlying type is comparable)
- Structs and arrays (if all their fields are comparable)

NOT allowed:
- Slices
- Maps
- Functions

If you want a slice-like key, convert to a string or use a struct with array fields.

## Value types

Any type. Slices, maps, structs, functions — all fine.

```go
// Map of slices
groups := map[string][]string{
    "fruits":   {"apple", "banana"},
    "veggies":  {"carrot", "kale"},
}

// Map of maps
table := map[string]map[string]int{
    "row1": {"a": 1, "b": 2},
    "row2": {"a": 3, "b": 4},
}
```

### Modifying map values

You can't modify a struct field through a map index expression:

```go
type Person struct { Age int }
m := map[string]Person{"alice": {Age: 30}}

// m["alice"].Age = 31   // compile error

// Workarounds:
p := m["alice"]
p.Age = 31
m["alice"] = p

// Or use pointer values
m2 := map[string]*Person{"alice": &Person{Age: 30}}
m2["alice"].Age = 31    // works
```

For frequently-mutated map values, store pointers.

## Common patterns

### Counting

```go
counts := map[string]int{}
for _, word := range words {
    counts[word]++          // zero value is 0; pre-increment works
}
```

### Set (using map as set)

```go
set := map[string]bool{}
set["apple"] = true
set["banana"] = true

if set["apple"] {
    fmt.Println("contains apple")
}

// Or use map[string]struct{} for memory efficiency
set2 := map[string]struct{}{}
set2["apple"] = struct{}{}
_, exists := set2["apple"]
```

`map[string]struct{}` uses zero memory per entry (struct{} is 0 bytes).

### Inverting

```go
inv := make(map[int]string, len(m))
for k, v := range m {
    inv[v] = k
}
```

### Group by

```go
type User struct { Country string; Name string }
users := []User{...}

byCountry := map[string][]User{}
for _, u := range users {
    byCountry[u.Country] = append(byCountry[u.Country], u)
}
```

The `append` works because reading a missing key returns the zero value (`nil` for `[]User`), and `append(nil, x)` returns `[]User{x}`.

## Maps are reference types

Like slices, maps share underlying state:

```go
m := map[string]int{"a": 1}
n := m              // m and n point to the same map
n["a"] = 99
fmt.Println(m["a"]) // 99 — both see the change
```

To copy a map, iterate and assign:

```go
copy := make(map[string]int, len(m))
for k, v := range m {
    copy[k] = v
}
```

## Concurrency caveat

Maps are **not safe for concurrent use**. Reading and writing from multiple goroutines without synchronization will crash with a race condition (Go's runtime detects it).

```go
// UNSAFE
go func() { m["x"] = 1 }()
go func() { _ = m["x"] }()
```

Options:
1. **Wrap with mutex**: `sync.Mutex` around all access.
2. **Use sync.Map**: standard library concurrent map for specific patterns.
3. **Single-writer model**: only one goroutine writes; others communicate via channels.

`sync.Map` is good when:
- Keys are written once and read many times.
- Different goroutines update different keys.

For simple cases, `map[K]V` + mutex is clearer.

## Performance notes

- Maps preallocated with `make(map[K]V, N)` perform better when you know the rough size.
- Iteration over large maps is slow — O(n) and randomized.
- Frequent insertions/deletions cause occasional rehashing — amortized O(1) but can spike.

For workloads needing ordered access, use a different data structure (sorted slice, balanced tree library).

## Quick reference

```go
// Create
m := make(map[K]V)
m := make(map[K]V, hint)
m := map[K]V{key: val, ...}

// Read / write
m[k] = v
v := m[k]
v, ok := m[k]            // check existence
delete(m, k)
len(m)

// Iterate (random order!)
for k, v := range m { ... }
```

Idiomatic uses: counters, sets, lookup tables, grouping. Pervasive in Go code.

Next: structs.
