# 5.4 — Testing and Benchmarking

> Go ships with a **built-in testing framework** — no separate library needed. `go test` runs tests; `go test -bench=.` runs benchmarks. Table-driven tests are idiomatic. Coverage and race-detection are also built-in. Testing is **part of the language**.

## File naming

Tests live in files ending with `_test.go`:

```
mypackage/
├── math.go
└── math_test.go
```

The test file is part of the same package. Test functions, helper functions, and benchmark functions live here.

## Writing a test

```go
// math.go
package mypackage

func Add(a, b int) int { return a + b }
```

```go
// math_test.go
package mypackage

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}
```

Test function rules:
- Name starts with `Test`.
- Takes `*testing.T`.
- Lives in `_test.go` file.

Run with:

```bash
go test                # current package
go test ./...          # all packages recursively
go test -v             # verbose
go test -run TestAdd   # specific test
```

## t.Error vs t.Fatal

```go
t.Error("message")      // record failure, continue test
t.Errorf("...", args)
t.Fatal("message")      // record failure, stop test
t.Fatalf("...", args)
```

Use `Fatal` when subsequent assertions would crash (e.g., a nil pointer to dereference).

## Table-driven tests — the idiomatic pattern

For multiple cases of the same function, define a table:

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 2, 3, 5},
        {"negative", -2, -3, -5},
        {"zero", 0, 0, 0},
        {"mixed", -2, 5, 3},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)
            if got != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d", tt.a, tt.b, got, tt.expected)
            }
        })
    }
}
```

`t.Run(name, fn)` creates a **subtest**. Subtests get individual pass/fail status:

```bash
$ go test -v
=== RUN   TestAdd
=== RUN   TestAdd/positive
--- PASS: TestAdd/positive (0.00s)
=== RUN   TestAdd/negative
--- PASS: TestAdd/negative (0.00s)
...
```

You can also `go test -run TestAdd/positive` to run a specific subtest.

## Setup and teardown

Per-test:

```go
func TestSomething(t *testing.T) {
    setUp()
    defer tearDown()
    
    // test body
}
```

Per-package (TestMain):

```go
func TestMain(m *testing.M) {
    setUp()
    code := m.Run()
    tearDown()
    os.Exit(code)
}
```

`TestMain` runs before any test in the package; you control when tests execute and what cleanup happens.

## Helpers

For shared setup code:

```go
func setupDB(t *testing.T) *sql.DB {
    t.Helper()                    // mark as helper; test failure reports caller's line
    db, err := openTestDB()
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() { db.Close() })
    return db
}

func TestUsers(t *testing.T) {
    db := setupDB(t)
    // use db
}
```

`t.Helper()` makes test failures point to the calling line, not the helper function. `t.Cleanup` registers a cleanup function (alternative to defer; runs even if test panics).

## Assertions

Go's stdlib has no assertion library. You write conditions:

```go
if got != want {
    t.Errorf("got %v, want %v", got, want)
}
```

Verbose, but every test is self-documenting. Many teams use `testify/assert` for ergonomics:

```go
import "github.com/stretchr/testify/assert"

assert.Equal(t, expected, got, "they should be equal")
assert.NoError(t, err)
```

The stdlib approach is more idiomatic; testify is popular for terse tests.

## Test data

Place test fixtures in `testdata/` directory — Go's tooling treats it specially (excluded from builds):

```
mypackage/
├── thing.go
├── thing_test.go
└── testdata/
    ├── input1.json
    └── expected1.json
```

```go
data, _ := os.ReadFile("testdata/input1.json")
```

## Comparing complex values

For deep comparison, use `reflect.DeepEqual`:

```go
if !reflect.DeepEqual(got, want) {
    t.Errorf("got %v, want %v", got, want)
}
```

Or use `github.com/google/go-cmp/cmp` for better output:

```go
import "github.com/google/go-cmp/cmp"

if diff := cmp.Diff(want, got); diff != "" {
    t.Errorf("mismatch (-want +got):\n%s", diff)
}
```

`go-cmp` is the modern standard. The diff output makes failures much more debuggable.

## Coverage

```bash
go test -cover                          # quick percentage
go test -coverprofile=cover.out         # write coverage data
go tool cover -html=cover.out           # visualize in browser
go tool cover -func=cover.out           # function-level summary
```

Aim for "enough" coverage — not 100%. Code paths that are obvious or trivial don't need explicit tests.

## Race detector

The single most useful Go testing feature:

```bash
go test -race ./...
```

Detects data races (concurrent access to shared variables without synchronization). Slower (~2-10x), but catches real bugs. **Always run in CI with `-race`.**

## Benchmarks

Benchmarks measure performance.

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}
```

Function name starts with `Benchmark`. The framework runs the loop enough times to get a stable measurement, adjusting `b.N`.

Run:

```bash
go test -bench=. -benchmem
```

Output:

```
BenchmarkAdd-8       1000000000           0.27 ns/op           0 B/op           0 allocs/op
```

- `1000000000` = iterations chosen by the framework.
- `0.27 ns/op` = per-iteration time.
- `0 B/op` = bytes allocated per op.
- `0 allocs/op` = allocations per op.

The `-benchmem` flag reports allocations. For perf-sensitive code, watch allocations carefully — they often dominate.

### Comparing benchmarks

Use `benchstat`:

```bash
go install golang.org/x/perf/cmd/benchstat@latest

go test -bench=. -count=10 > old.txt
# make changes
go test -bench=. -count=10 > new.txt

benchstat old.txt new.txt
# shows statistically meaningful differences
```

### Benchmark sub-cases

```go
func BenchmarkFunc(b *testing.B) {
    cases := []struct{ n int }{{10}, {100}, {1000}}
    for _, c := range cases {
        b.Run(fmt.Sprintf("n=%d", c.n), func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                doSomething(c.n)
            }
        })
    }
}
```

Like subtests, for benchmarks.

## Fuzzing (Go 1.18+)

Generate random inputs to find edge cases:

```go
func FuzzReverse(f *testing.F) {
    f.Add("hello")            // seed corpus
    f.Add("")
    
    f.Fuzz(func(t *testing.T, s string) {
        r := reverse(s)
        rr := reverse(r)
        if rr != s {
            t.Errorf("Reverse twice should be identity: %q -> %q -> %q", s, r, rr)
        }
    })
}
```

Run with `go test -fuzz=FuzzReverse`. The runtime generates random inputs, looking for crashes or test failures.

When it finds a failing input, it saves it to `testdata/fuzz/...` so the test will fail on subsequent runs even without fuzzing.

## Examples (executable documentation)

```go
func ExampleAdd() {
    fmt.Println(Add(2, 3))
    // Output: 5
}
```

The framework runs the function, captures stdout, and compares with the `// Output:` comment. Useful as both documentation and lightweight tests — examples appear in `go doc`.

## Common pitfalls

### Shared state between tests

Tests should be **independent**. Don't depend on order. Each test sets up its own state.

```go
// BAD
var globalState string

func TestA(t *testing.T) {
    globalState = "from A"
}

func TestB(t *testing.T) {
    if globalState != "from A" { ... }   // depends on TestA running first!
}
```

### Tests that depend on time

```go
// BAD
if time.Now().Sub(then) > 100*time.Millisecond { ... }
```

Flaky on slow machines / under load. Either use a fake clock (inject) or be generous with margins.

### Not using subtests for tables

```go
// BAD — first failure stops at the loop, hard to know which case
for _, tt := range tests {
    got := Func(tt.input)
    if got != tt.want {
        t.Errorf("...")
    }
}

// GOOD — each case is independently reported
for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        got := Func(tt.input)
        if got != tt.want {
            t.Errorf("...")
        }
    })
}
```

## Quick reference

```go
// Test
func TestXxx(t *testing.T) {
    if !condition { t.Errorf("...") }
}

// Subtest
t.Run("name", func(t *testing.T) { ... })

// Helper
func helperFn(t *testing.T) { t.Helper(); ... }

// Cleanup
t.Cleanup(func() { ... })

// Skip
t.Skip("reason")

// Benchmark
func BenchmarkXxx(b *testing.B) {
    for i := 0; i < b.N; i++ { ... }
}

// Fuzz
func FuzzXxx(f *testing.F) {
    f.Add(seedInput)
    f.Fuzz(func(t *testing.T, x string) { ... })
}
```

Commands:

```bash
go test                       # current package
go test ./...                 # all packages
go test -v                    # verbose
go test -run Pattern          # filter by name
go test -race                 # with race detector
go test -cover                # coverage summary
go test -bench=.              # run benchmarks
go test -fuzz=FuzzName        # run fuzzing
```

Testing in Go is **practical and pervasive**. The lack of magic makes tests easy to read and modify. Lean on subtests, table-driven patterns, and the race detector.

Next chapter: concurrency, the part that justifies Go's existence.
