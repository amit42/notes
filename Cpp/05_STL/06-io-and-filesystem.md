# 5.6 — IO Streams and Filesystem

> C++ stream IO (`<iostream>`) is verbose but reasonably safe. `<fstream>` for files, `<sstream>` for in-memory. `<filesystem>` (C++17) finally gives a portable path / directory API. For modern formatted output, prefer `std::format` and `std::print` (C++23) over the stream operators.

## The stream model

```cpp
#include <iostream>

std::cout << "hello " << 42 << "\n";       // formatted output
std::cerr << "error\n";                    // stderr

int n;
std::cin >> n;                             // formatted input
```

Three core streams:
- `std::cin` — input.
- `std::cout` — output (buffered).
- `std::cerr` — error (unbuffered).
- `std::clog` — error (buffered).

### Stream state

```cpp
int n;
std::cin >> n;
if (!std::cin) {                  // failed input
    std::cin.clear();              // reset failbit
    std::cin.ignore(/* whatever */);
}
```

Stream states:
- `good()` — no errors.
- `eof()` — reached end of input.
- `fail()` — read or format error.
- `bad()` — irrecoverable.

Most code just uses `if (stream) { ... }` (`operator bool` returns "no failure").

## File streams

```cpp
#include <fstream>

std::ifstream in("data.txt");          // read
if (!in) { /* failed to open */ }

std::string line;
while (std::getline(in, line)) {
    process(line);
}

std::ofstream out("log.txt");          // write
out << "logged: " << event << "\n";

// RAII — closes on destruction
```

### Modes

```cpp
std::ofstream out("log.txt", std::ios::app);     // append
std::ofstream out("data.bin", std::ios::binary);  // binary
std::fstream io("rw.txt", std::ios::in | std::ios::out);
```

| Mode | Effect |
|---|---|
| `std::ios::in` | Open for input |
| `std::ios::out` | Open for output |
| `std::ios::app` | Append (writes go to end) |
| `std::ios::ate` | Open and seek to end (writes go where you seek) |
| `std::ios::trunc` | Truncate (default for output) |
| `std::ios::binary` | Binary mode (no newline translation) |

## In-memory streams

```cpp
#include <sstream>

std::stringstream ss;
ss << "x=" << 1 << ", y=" << 2;
std::string s = ss.str();

std::istringstream is{"42 3.14 hello"};
int n; double d; std::string str;
is >> n >> d >> str;
```

Useful for:
- Building strings with `<<` semantics.
- Parsing structured text.

For new code in C++20+, **prefer `std::format`** for building strings; `<charconv>` for fast parsing.

## Manipulators

Modify stream formatting:

```cpp
#include <iomanip>

std::cout << std::hex << 255;          // ff
std::cout << std::oct << 8;            // 10
std::cout << std::dec << 10;           // 10

std::cout << std::fixed << std::setprecision(2) << 3.14159;  // 3.14
std::cout << std::scientific << 0.001;                       // 1.00e-03

std::cout << std::setw(10) << "x";         // "         x"
std::cout << std::left << std::setw(10) << "x";  // "x         "
std::cout << std::setfill('0') << std::setw(4) << 5;  // "0005"

std::cout << std::boolalpha << true;       // "true" not 1
std::cout << std::endl;                    // newline + flush
```

**Pitfall**: manipulators are sticky — setting `std::hex` persists for subsequent integer output until you set another base. Use `std::format` for clarity:

```cpp
std::cout << std::format("{:x}", 255);     // "ff" — no global state changed
```

## `std::endl` vs `"\n"`

`std::endl` writes a newline **and flushes**. `"\n"` just writes the newline.

```cpp
for (int i = 0; i < 1'000'000; ++i) {
    std::cout << i << std::endl;     // ← flushes 1M times; slow
}
```

Use `"\n"` by default. Use `std::endl` (or `std::flush`) when you specifically need a flush.

## `std::print` (C++23)

The modern formatted output:

```cpp
#include <print>

std::print("x = {}, y = {}\n", x, y);          // to stdout
std::println("x = {}, y = {}", x, y);          // with newline
std::print(std::cerr, "error\n");              // to stderr
```

Much faster than `std::cout <<` (no virtual dispatch on streams) and uses `std::format` syntax.

If you're on C++23, use this. Pre-23, use `std::format` + `std::cout`.

## File-handling tips

### Reading a file into a string

```cpp
#include <fstream>
#include <sstream>

std::ifstream in("file.txt");
std::stringstream ss;
ss << in.rdbuf();
std::string content = ss.str();
```

Or, more efficiently:

```cpp
std::ifstream in("file.txt", std::ios::ate);
auto size = in.tellg();
std::string content(size, '\0');
in.seekg(0);
in.read(content.data(), size);
```

### Reading line by line

```cpp
std::ifstream in("file.txt");
std::string line;
while (std::getline(in, line)) {
    // process line — no trailing newline
}
```

### Binary read/write

```cpp
struct Header { uint32_t magic; uint16_t version; };

Header h;
std::ifstream in("file.bin", std::ios::binary);
in.read(reinterpret_cast<char*>(&h), sizeof(h));
```

For binary, beware:
- Endianness.
- Struct padding/alignment.
- Versioning.

For portable serialization, consider a real library (protobuf, FlatBuffers, Cap'n Proto).

## `<filesystem>` (C++17)

Portable filesystem API:

```cpp
#include <filesystem>
namespace fs = std::filesystem;

fs::path p = "/usr/local/bin";
p /= "myapp";                          // path concatenation: /usr/local/bin/myapp

p.filename();                          // "myapp"
p.extension();                         // ""
p.parent_path();                       // "/usr/local/bin"

fs::exists(p);
fs::is_directory(p);
fs::is_regular_file(p);
fs::file_size(p);
fs::last_write_time(p);

fs::create_directories("a/b/c");
fs::remove("file.txt");
fs::remove_all("dir");
fs::rename("old.txt", "new.txt");
fs::copy("src.txt", "dst.txt");
fs::current_path();                    // CWD
fs::temp_directory_path();             // /tmp etc.
```

### Iterating directories

```cpp
for (const auto& entry : fs::directory_iterator("/some/path")) {
    std::cout << entry.path() << "\n";
}

for (const auto& entry : fs::recursive_directory_iterator("/some/path")) {
    std::cout << entry.path() << "\n";
}
```

### Path manipulation

```cpp
fs::path p = "/a/b/c.txt";
p.parent_path();       // "/a/b"
p.filename();          // "c.txt"
p.stem();              // "c"
p.extension();         // ".txt"
p.replace_extension(".bak");   // "/a/b/c.bak"

fs::absolute(p);       // make absolute relative to CWD
fs::canonical(p);      // resolve symlinks (file must exist)
```

### Path on Windows vs POSIX

`fs::path` handles separator differences. Use the operators (`/`) instead of literal strings:

```cpp
fs::path p = fs::path{"data"} / "files" / "config.json";
// Becomes "data/files/config.json" on POSIX, "data\\files\\config.json" on Windows
```

## Common pitfalls

### 1. Mixing formatted and unformatted IO

```cpp
int n;
std::cin >> n;
std::string s;
std::getline(std::cin, s);   // ← reads the leftover newline as an empty string
```

`>>` leaves the newline in the buffer. `getline` consumes it. To recover:

```cpp
std::cin >> n;
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
std::getline(std::cin, s);
```

### 2. `std::endl` in tight loops

Slow. Use `"\n"`.

### 3. Closing a stream

`fstream` closes in its destructor (RAII). You usually don't need `.close()` explicitly.

### 4. Stream errors silently set

```cpp
int n;
std::cin >> n;
// If user typed "abc", n is 0 and cin is in fail state
process(n);   // uses 0 silently
```

Check after read:

```cpp
if (!(std::cin >> n)) {
    /* handle error */
}
```

### 5. `printf` formatting vs streams

If you're tempted to use `printf` for performance, consider `std::format` / `std::print` — same speed, type-safe.

## Quick reference

| Stream task | Tool |
|---|---|
| Console out | `std::cout`, `std::println` (C++23) |
| Console err | `std::cerr` |
| Read file | `std::ifstream` + `std::getline` |
| Write file | `std::ofstream` |
| Build string | `std::format` (C++20) |
| Parse text | `<charconv>`, or `std::istringstream` |
| Format number | `std::format("{:.2f}", 3.14)` |
| Path | `std::filesystem::path` |
| Directory listing | `std::filesystem::directory_iterator` |

End of Chapter 5. Next: Modern C++.
