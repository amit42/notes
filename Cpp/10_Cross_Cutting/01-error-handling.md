# 10.1 — Error Handling: Exceptions, `expected`, error codes

> C++ gives you multiple error-handling models: exceptions (the classic), error codes (C-style), `std::expected` (C++23, like Rust's `Result`). Each has trade-offs. Most modern code uses exceptions for unexpected errors and `expected` (or `optional`) for expected ones.

## Exceptions

```cpp
void deposit(int amt) {
    if (amt < 0) throw std::invalid_argument("amount must be non-negative");
    balance_ += amt;
}

try {
    deposit(-100);
} catch (const std::invalid_argument& e) {
    std::cout << e.what() << "\n";
} catch (const std::exception& e) {
    std::cout << "other error: " << e.what() << "\n";
}
```

### Standard exception hierarchy

```
std::exception
├── std::logic_error
│   ├── std::invalid_argument
│   ├── std::domain_error
│   ├── std::length_error
│   ├── std::out_of_range
│   └── std::future_error
└── std::runtime_error
    ├── std::range_error
    ├── std::overflow_error
    └── std::underflow_error
```

Other standard exceptions: `std::bad_alloc`, `std::bad_cast`, `std::bad_variant_access`, etc.

### When to use exceptions

- **Unexpected** errors that shouldn't happen in normal flow.
- Errors that can't be handled locally (propagate up).
- Constructor failures (the main path — constructors can't return error codes).

### When NOT to use exceptions

- Performance-critical hot paths (exceptions have throw-time cost).
- Embedded with `-fno-exceptions`.
- Errors that are part of normal flow (use `optional`, `expected`).

### Exception safety guarantees

The four levels (Abrahams):

1. **No-throw** — function won't throw. Mark `noexcept`.
2. **Strong** — if it throws, state is unchanged (transactional).
3. **Basic** — if it throws, state is valid but unspecified.
4. **None** — no guarantee.

Aim for **basic** at minimum; **strong** for important operations.

```cpp
// Basic: if throw, list is in a valid state but contents undefined
void append(T x) {
    list.push_back(x);    // may throw
    // ...
}

// Strong: copy-and-swap idiom
void append_strong(T x) {
    auto copy = list;
    copy.push_back(x);    // throws? list is untouched
    list = std::move(copy);
}
```

### `noexcept`

```cpp
void f() noexcept;        // promises not to throw
```

If a `noexcept` function does throw, `std::terminate` runs. So mark only when sure.

Mark `noexcept` on:
- Move operations (essential for STL behavior).
- Destructors (default).
- Swap.
- Simple getters / utilities that genuinely don't throw.

### Throwing destructors — never

```cpp
~Bad() { throw std::runtime_error("oops"); }
```

During stack unwinding (another exception in flight), this calls `std::terminate`. Always catch in destructors.

## Error codes — the C way

```cpp
enum class ParseError { Ok, Empty, NotANumber, Overflow };

ParseError parse(const std::string& s, int& out) {
    if (s.empty()) return ParseError::Empty;
    // ... try parse ...
    return ParseError::Ok;
}

int n;
auto err = parse(input, n);
if (err != ParseError::Ok) {
    handle_error(err);
} else {
    use(n);
}
```

Pros:
- No exception machinery.
- Predictable performance.
- Visible at every call site.

Cons:
- Forgettable — easy to ignore returns.
- Verbose.
- Doesn't propagate up automatically.

### `std::error_code`

The standard library's structured error-code type:

```cpp
std::error_code ec;
auto file_size = std::filesystem::file_size("data.txt", ec);
if (ec) {
    std::cout << ec.message();
}
```

Used in `<filesystem>` and `<system_error>` APIs as the "non-throwing" overload.

## `std::expected<T, E>` (C++23) — value or error

```cpp
#include <expected>

std::expected<int, std::string> parse(std::string_view s) {
    int n;
    auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), n);
    if (ec != std::errc{}) return std::unexpected("parse error");
    return n;
}

auto r = parse("42");
if (r) {
    std::cout << *r;
} else {
    std::cout << r.error();
}
```

Like Rust's `Result<T, E>`. Combines error-code clarity with type-level enforcement.

### Monadic operations

```cpp
auto result = parse(input)
    .transform([](int n) { return n * 2; })   // like map
    .and_then([](int n) -> std::expected<int, std::string> {  // like flatMap
        if (n > 100) return std::unexpected("too big");
        return n;
    })
    .or_else([](auto err) -> std::expected<int, std::string> { return 0; });
```

Pre-C++23: use `std::variant<T, ErrorType>` or write a small `Result` class. Or `outcome` library.

## When to use which

| Situation | Use |
|---|---|
| Truly exceptional, can't recover locally | Exception |
| Expected error (parse failure, lookup miss) | `optional` or `expected` |
| Performance-critical / embedded | `expected` or error code |
| Constructor failure | Exception (only option) |
| Public C API | Error code (no exceptions across C boundary) |

## Cleanup in error paths

RAII makes this easy:

```cpp
void process() {
    File f1{"a.txt"};
    File f2{"b.txt"};
    DBConnection db{config};
    
    do_work();   // throws? all three are cleaned up in reverse order
}
```

No `try/finally` boilerplate. This is **the** killer benefit of RAII.

## Try/catch patterns

### Re-throw

```cpp
try {
    risky();
} catch (const std::exception& e) {
    log("caught: " + std::string(e.what()));
    throw;          // re-throw same exception
}
```

### Wrap and rethrow

```cpp
try {
    risky();
} catch (const std::exception& e) {
    throw MyException("at higher level: " + std::string(e.what()));
}

// C++17:
try {
    risky();
} catch (...) {
    std::throw_with_nested(MyException("at higher level"));
}
// The original exception is accessible via std::rethrow_if_nested
```

### Catch-all

```cpp
try {
    risky();
} catch (...) {
    log("unknown error");
}
```

Only use to log and abort; never just swallow.

## `std::exception_ptr` — type-erased exception

```cpp
std::exception_ptr captured;
try {
    risky();
} catch (...) {
    captured = std::current_exception();
}

// Later, possibly on another thread:
try {
    std::rethrow_exception(captured);
} catch (const std::exception& e) {
    // handle
}
```

Used internally by `std::async`, `std::promise::set_exception`, etc. Lets you transport an exception across threads.

## Pitfalls

### 1. Exceptions in destructors

Already covered — never throw from a destructor during stack unwinding.

### 2. Catching by value (slicing)

```cpp
try { ... }
catch (std::exception e) { ... }       // ← slices any derived type
```

Always catch by const-reference:

```cpp
catch (const std::exception& e) { ... }
```

### 3. Order of catches

```cpp
try { ... }
catch (const std::exception& e) { ... }
catch (const std::runtime_error& e) { ... }   // ← unreachable; exception is base
```

Catch more-specific first; base last.

### 4. Resource leak before construction

```cpp
class Bad {
    int* a_;
    int* b_;
public:
    Bad() : a_(new int[100]), b_(new int[100]) {}    // if b's `new` throws, a leaks
    ~Bad() { delete[] a_; delete[] b_; }
};
```

Use smart pointers / containers — exception-safe by construction.

### 5. Ignored `expected`

```cpp
parse_input(s);   // ← throws away the return value silently
```

Mark with `[[nodiscard]]`:

```cpp
[[nodiscard]] std::expected<int, ParseError> parse_input(std::string_view s);
```

Now the compiler warns when the return is ignored.

## Quick reference

| Tool | Use |
|---|---|
| Exception | Unexpected errors; constructor failures |
| `noexcept` | Promise not to throw — required for STL move-on-realloc |
| Error code | C-style; explicit at every check |
| `std::error_code` | Standard error-code type |
| `std::optional<T>` | "Maybe a value" |
| `std::expected<T, E>` (C++23) | "Value or error" |
| `try`/`catch` | Local handling |
| `throw;` | Re-throw |
| `std::exception_ptr` | Transport exceptions across threads |

Next: testing and debugging.
