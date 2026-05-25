# 5.2 — IO and Files

> Go's `io` package centers on two interfaces: `Reader` and `Writer`. Files, network connections, byte buffers — all support these. Combined with `bufio` for buffering and `os` for files, you have everything for reading, writing, and processing data streams.

## The core interfaces

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Read fills a byte slice; Write consumes one. Both return how many bytes processed plus a possible error.

End of stream is signaled by `io.EOF` from a `Read`.

## Reading from a file

```go
import (
    "io"
    "os"
)

func readAll(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()

    return io.ReadAll(f)
}
```

`os.Open` returns a `*os.File` (which is an `io.Reader`). `defer f.Close()` cleans up. `io.ReadAll` reads the entire stream into memory.

For convenience:

```go
data, err := os.ReadFile(path)
// reads the whole file in one call
```

### Reading line by line

```go
import "bufio"

func readLines(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()

    scanner := bufio.NewScanner(f)
    for scanner.Scan() {
        line := scanner.Text()
        fmt.Println(line)
    }
    return scanner.Err()
}
```

`bufio.Scanner` reads efficiently with internal buffering. Default split function is by lines.

### Reading with a buffer

```go
import "bufio"

reader := bufio.NewReader(f)
line, err := reader.ReadString('\n')   // read until delimiter
```

`bufio.Reader` provides `ReadByte`, `ReadString`, `ReadBytes`, `ReadLine` — useful for parsing.

## Writing to a file

```go
func writeFile(path, content string) error {
    return os.WriteFile(path, []byte(content), 0644)
}
```

`0644` is the file mode (owner read/write, group read, other read).

For streaming writes:

```go
f, err := os.Create(path)          // creates or truncates
if err != nil {
    return err
}
defer f.Close()

w := bufio.NewWriter(f)
defer w.Flush()                    // important — flush buffer before close

for _, line := range lines {
    w.WriteString(line + "\n")
}
```

`bufio.NewWriter` buffers internally; you must `Flush()` to ensure bytes hit disk.

### File open modes

```go
os.Create(path)                                  // create or truncate
os.Open(path)                                    // open read-only
os.OpenFile(path, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)  // explicit flags
```

Flags:
- `O_RDONLY`, `O_WRONLY`, `O_RDWR`
- `O_CREATE`: create if not exists
- `O_APPEND`: append on writes
- `O_TRUNC`: truncate on open
- `O_EXCL`: error if file exists (with O_CREATE)

Combine with bitwise OR.

## Copying

`io.Copy(dst, src)` is the most useful one-liner in the language:

```go
src, _ := os.Open("input.txt")
dst, _ := os.Create("output.txt")
io.Copy(dst, src)
```

It moves bytes from any Reader to any Writer:

```go
// Download to file
resp, _ := http.Get(url)
defer resp.Body.Close()

f, _ := os.Create("download.bin")
defer f.Close()

io.Copy(f, resp.Body)
```

`io.Copy` works because both `resp.Body` (a Reader) and `f` (a Writer) implement the right interfaces.

## Common readers and writers

| Type | What it does |
|---|---|
| `*os.File` | Files |
| `*bytes.Buffer` | In-memory byte buffer, both Reader and Writer |
| `*strings.Reader` | Read from a string |
| `bytes.NewReader([]byte)` | Read from a byte slice |
| `*bufio.Reader` / `*bufio.Writer` | Buffered I/O |
| `*gzip.Reader` / `*gzip.Writer` | Gzip compression |
| `*net.Conn` | Network connection |
| `*http.Request.Body`, `*http.Response.Body` | HTTP bodies |
| `os.Stdin`, `os.Stdout`, `os.Stderr` | Standard I/O |

Compose them:

```go
// Read gzipped file
f, _ := os.Open("data.gz")
defer f.Close()
gz, _ := gzip.NewReader(f)
defer gz.Close()
scanner := bufio.NewScanner(gz)
for scanner.Scan() { fmt.Println(scanner.Text()) }
```

`gzip.Reader` wraps `io.Reader`; `bufio.Scanner` wraps an `io.Reader`. Pipeline.

## Reading command-line input

```go
import "bufio"

reader := bufio.NewReader(os.Stdin)
fmt.Print("Enter your name: ")
name, _ := reader.ReadString('\n')
name = strings.TrimSpace(name)
```

Or `fmt.Scan`:

```go
var name string
fmt.Print("Enter: ")
fmt.Scanln(&name)
```

`bufio.Scanner` works on `os.Stdin` too:

```go
scanner := bufio.NewScanner(os.Stdin)
for scanner.Scan() {
    line := scanner.Text()
    fmt.Println("got:", line)
}
```

## Command-line arguments

```go
import "os"

func main() {
    args := os.Args
    // args[0] = program name
    // args[1..] = arguments
    fmt.Println(args)
}
```

For real CLIs, use the `flag` package:

```go
import "flag"

func main() {
    name := flag.String("name", "world", "name to greet")
    verbose := flag.Bool("v", false, "verbose mode")
    flag.Parse()

    fmt.Printf("Hello, %s!\n", *name)
    if *verbose {
        fmt.Println("(verbose mode on)")
    }
}
```

Run: `./prog -name=Alice -v`.

For more sophisticated CLIs: `cobra` (used by kubectl, docker) or `urfave/cli`.

## Working with directories

```go
// List directory
entries, err := os.ReadDir(path)
for _, e := range entries {
    fmt.Println(e.Name(), e.IsDir())
}

// Walk recursively
filepath.Walk(root, func(path string, info os.FileInfo, err error) error {
    if !info.IsDir() {
        fmt.Println(path, info.Size())
    }
    return nil
})

// Modern walker (Go 1.16+) — more efficient
filepath.WalkDir(root, func(path string, d fs.DirEntry, err error) error {
    fmt.Println(path)
    return nil
})

// Create directories
os.Mkdir(path, 0755)              // single
os.MkdirAll(path, 0755)           // including parents

// Remove
os.Remove(path)                   // single file or empty dir
os.RemoveAll(path)                // recursive
```

## Path manipulation

```go
import "path/filepath"

filepath.Join("dir", "file.txt")       // OS-specific separator
filepath.Base("/a/b/c.txt")            // "c.txt"
filepath.Dir("/a/b/c.txt")             // "/a/b"
filepath.Ext("c.txt")                  // ".txt"
filepath.Abs("relative/path")          // absolute path
filepath.Clean("a//b/../c")            // "a/c"
```

Use `filepath` for filesystem paths (handles OS differences). Use `path` for URL paths (always `/`).

## io utility functions

```go
// Discard output (like /dev/null)
io.Copy(io.Discard, src)

// Read at most n bytes
io.LimitReader(src, 1024)

// Tee: read from src, also copy to dst
io.TeeReader(src, dst)

// Pipe: connect a reader and writer in-memory
r, w := io.Pipe()
go func() { defer w.Close(); io.Copy(w, src) }()
io.Copy(dst, r)
```

## Error handling

IO errors are common. Always check:

```go
n, err := r.Read(buf)
if err != nil {
    if err == io.EOF {
        // end of stream — normal
    } else {
        return fmt.Errorf("read failed: %w", err)
    }
}
```

`io.EOF` is the standard end-of-stream signal — not really an error, but uses the error channel.

## Concurrent IO

Files in Go can be read/written concurrently, but you typically protect with synchronization:

```go
var mu sync.Mutex
mu.Lock()
defer mu.Unlock()
io.Copy(file, src)
```

Network connections work the same way.

## Quick reference

```go
// Read whole file
data, err := os.ReadFile(path)

// Write whole file
os.WriteFile(path, data, 0644)

// Open for streaming
f, _ := os.Open(path)             // read
f, _ := os.Create(path)           // write (truncate)
defer f.Close()

// Read line by line
scanner := bufio.NewScanner(r)
for scanner.Scan() { fmt.Println(scanner.Text()) }

// Buffered write
w := bufio.NewWriter(f)
defer w.Flush()

// Copy
io.Copy(dst, src)

// Stdin
flag.Parse()                       // for command-line flags
```

Next: JSON, XML, and error handling.
