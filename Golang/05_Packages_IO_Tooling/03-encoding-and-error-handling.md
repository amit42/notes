# 5.3 — JSON, XML, and Error Handling

> Go's `encoding/json` and `encoding/xml` use struct tags to map between data formats and Go types. **Errors** in Go are explicit values, not exceptions — every fallible call returns an `error`. `panic`/`recover` exist for genuinely unrecoverable situations, not for control flow.

## JSON

The most common data format. Go's `encoding/json` handles it via reflection.

### Marshalling — Go to JSON

```go
import "encoding/json"

type Person struct {
    Name  string `json:"name"`
    Age   int    `json:"age"`
    Email string `json:"email,omitempty"`
}

p := Person{Name: "Alice", Age: 30}
data, err := json.Marshal(p)
fmt.Println(string(data))   // {"name":"Alice","age":30}

// Pretty
data, _ = json.MarshalIndent(p, "", "  ")
fmt.Println(string(data))
// {
//   "name": "Alice",
//   "age": 30
// }
```

The struct tag `json:"name"` says "in JSON, this field is called 'name'." The `omitempty` flag skips zero-valued fields.

### Unmarshalling — JSON to Go

```go
data := []byte(`{"name":"Alice","age":30}`)

var p Person
err := json.Unmarshal(data, &p)
if err != nil {
    return err
}
fmt.Println(p.Name)    // Alice
```

Pass a pointer to the target struct.

### Streaming

For large JSON, use the Decoder / Encoder:

```go
// Decoder reads from a Reader
dec := json.NewDecoder(file)
var p Person
dec.Decode(&p)

// Encoder writes to a Writer
enc := json.NewEncoder(os.Stdout)
enc.SetIndent("", "  ")
enc.Encode(p)
```

Avoids loading the whole document into memory.

### Tag options

```go
type T struct {
    Field1 string `json:"-"`                  // never serialize
    Field2 string `json:"field2,omitempty"`   // skip if zero
    Field3 string `json:"field3,string"`      // serialize as JSON string
}
```

### Unknown fields

By default, unknown JSON fields are silently ignored. To error on them:

```go
dec := json.NewDecoder(r)
dec.DisallowUnknownFields()
dec.Decode(&p)
```

Useful for strict APIs.

### Working with map[string]interface{}

When you don't know the shape:

```go
var raw map[string]interface{}
json.Unmarshal(data, &raw)

if v, ok := raw["name"]; ok {
    if s, ok := v.(string); ok {
        fmt.Println("name:", s)
    }
}
```

This is awkward. Prefer typed structs whenever you know the shape.

### Nested structs

```go
type Address struct {
    City    string `json:"city"`
    Country string `json:"country"`
}

type Person struct {
    Name    string  `json:"name"`
    Address Address `json:"address"`
}

// JSON: {"name":"Alice","address":{"city":"NYC","country":"USA"}}
```

### Custom marshalling

For types that need special handling:

```go
type Date time.Time

func (d Date) MarshalJSON() ([]byte, error) {
    return []byte(`"` + time.Time(d).Format("2006-01-02") + `"`), nil
}

func (d *Date) UnmarshalJSON(data []byte) error {
    s := string(data)
    s = strings.Trim(s, `"`)
    t, err := time.Parse("2006-01-02", s)
    if err != nil {
        return err
    }
    *d = Date(t)
    return nil
}
```

`MarshalJSON` and `UnmarshalJSON` override default behavior.

## XML

Similar API. Use `encoding/xml`:

```go
type Book struct {
    XMLName xml.Name `xml:"book"`
    Title   string   `xml:"title"`
    Author  string   `xml:"author"`
}

b := Book{Title: "Go Programming", Author: "Donovan & Kernighan"}
data, _ := xml.MarshalIndent(b, "", "  ")
fmt.Println(string(data))
// <book>
//   <title>Go Programming</title>
//   <author>Donovan &amp; Kernighan</author>
// </book>

// Unmarshal
var b2 Book
xml.Unmarshal(data, &b2)
```

Same idea — struct tags map fields to XML elements. Less common than JSON in modern Go.

## Other encodings

- **gob**: Go's binary encoding. Compact, fast, but Go-only. Used internally by `net/rpc`.
- **protobuf**: Cross-language binary. Use the `protoc` compiler + generated code.
- **MessagePack**: third-party libraries.
- **YAML**: `gopkg.in/yaml.v3`.

For most app-to-app HTTP: JSON. For high-throughput RPC: gRPC + protobuf.

## Error handling

Go's error model: every fallible function returns an `error` as its last return value.

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    log.Fatal(err)
}
fmt.Println(result)
```

No exceptions. The caller decides what to do with errors.

### Creating errors

```go
import "errors"

errors.New("something went wrong")

import "fmt"
fmt.Errorf("failed to read %s: %v", path, err)
```

### Wrapping errors

Go 1.13+ adds error wrapping with `%w`:

```go
if err != nil {
    return fmt.Errorf("read config: %w", err)
}
```

Callers can use `errors.Is` and `errors.As` to inspect wrapped errors:

```go
if errors.Is(err, io.EOF) {
    // err (or some wrapped version of it) is io.EOF
}

var pathErr *os.PathError
if errors.As(err, &pathErr) {
    // err wraps an *os.PathError; pathErr is now set
}
```

This is the modern pattern. Wrap errors as they bubble up to add context.

### Custom error types

```go
type NotFoundError struct {
    Resource string
    ID       int
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s not found: %d", e.Resource, e.ID)
}

// Use
return &NotFoundError{Resource: "user", ID: 42}

// Check
var nfe *NotFoundError
if errors.As(err, &nfe) {
    // handle specifically
}
```

### Sentinel errors

Common sentinels (predefined errors you compare with `==` or `errors.Is`):

```go
var (
    ErrNotFound       = errors.New("not found")
    ErrPermissionDenied = errors.New("permission denied")
)

// Usage
if errors.Is(err, ErrNotFound) {
    // handle
}
```

Common in the stdlib: `io.EOF`, `sql.ErrNoRows`, `context.DeadlineExceeded`.

### Idiomatic error handling

```go
result, err := doSomething()
if err != nil {
    return fmt.Errorf("doing thing: %w", err)
}
// continue with result
```

You'll write this **a lot**. Go embraces verbose explicit errors over implicit propagation.

## Panic and Recover

For truly exceptional situations:

```go
func mustNotBeZero(x int) {
    if x == 0 {
        panic("zero!")
    }
}
```

`panic` unwinds the stack, runs all `defer`s, and (if not recovered) terminates the program with a stack trace.

`recover` catches a panic — usable only inside a deferred function:

```go
func safe() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("recovered:", r)
        }
    }()
    
    risky()       // may panic
}
```

### When to panic

- **Programmer error**: invariant violation, impossible state.
- **Initialization failure**: e.g., `regexp.MustCompile("bad regex")` panics if the regex is invalid.
- Never for "normal" error flow.

### When to recover

- At process boundaries (an HTTP handler doesn't want to crash the whole server because one request had a bug).
- Almost nowhere else.

The standard idiom:

```go
func httpHandler(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("panic in handler: %v", r)
            http.Error(w, "internal error", 500)
        }
    }()
    
    actualHandler(w, r)
}
```

## Errors are values

Because errors are values, you can:

- **Store them**: `errs := []error{}`.
- **Pass them**: `func(err error) error { ... }`.
- **Compose them**: `errors.Join(err1, err2)` (Go 1.20+).

This is more flexible than exceptions in many ways.

## Common pitfalls

### Returning &error from a function

```go
// BAD — returns a non-nil interface
type MyError struct{}
func (m *MyError) Error() string { return "oops" }

func doIt() error {
    var p *MyError = nil
    return p          // returns non-nil interface containing typed nil
}

err := doIt()
if err != nil { ... }   // always true!
```

Fix: return `nil` directly when there's no error.

### Ignoring errors

```go
data, _ := json.Marshal(x)   // bad — silently swallows errors
```

Don't `_`-out errors unless you've genuinely thought about it. If you really don't care:

```go
data, _ := json.Marshal(x)   // _ is a deliberate "don't care"
```

But: this should be rare and commented.

### Logging then returning

```go
if err != nil {
    log.Println(err)
    return err
}
```

The error gets logged twice (here, and by whoever handles it upstream). Pick one: either handle (and log) here, or return (and let caller decide).

## Quick reference

```go
// JSON
data, _ := json.Marshal(v)
json.Unmarshal(data, &v)
json.MarshalIndent(v, "", "  ")
json.NewDecoder(r).Decode(&v)
json.NewEncoder(w).Encode(v)

// Errors
errors.New("msg")
fmt.Errorf("ctx: %w", err)
errors.Is(err, target)
errors.As(err, &target)

// Panic / recover (use sparingly)
panic("msg")
defer func() {
    if r := recover(); r != nil { ... }
}()
```

Next: testing.
