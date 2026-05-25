# 5.4 — Strings, `string_view`, and Text Processing

> C++ strings have a tortured history. C-style `char*` is unsafe; `std::string` is the standard owning class; `std::string_view` (C++17) is the non-owning view. Plus regex, conversion, formatting (`<format>` in C++20). This chapter covers the modern toolkit.

## `std::string`

```cpp
#include <string>

std::string s = "hello";
s += " world";          // append
s.size();               // 11
s[0];                   // 'h'
s.substr(0, 5);         // "hello"
s.find("world");        // 6
s.replace(0, 5, "bye"); // "bye world"
```

Properties:
- Owns its character buffer.
- Null-terminated (for C-API interop).
- Mutable.
- Small-string optimization on most implementations (short strings live in-place; longer ones heap-allocate).

### String literals

```cpp
const char* p = "hello";              // C-style
std::string s1 = "hello";             // implicit conversion
std::string s2 = std::string{"hello"};

using namespace std::string_literals;
auto s3 = "hello"s;                   // std::string literal (C++14)
```

The `s` suffix produces a `std::string` directly — avoids implicit conversion.

## `std::string_view` (C++17)

A **non-owning** view over a contiguous range of characters:

```cpp
#include <string_view>

std::string_view sv = "hello";       // can view a literal
std::string s = "hello world";
std::string_view sv2 = s;            // can view a string
std::string_view sub = sv2.substr(0, 5);  // "hello" — no allocation

void print(std::string_view sv);     // ← prefer this over const std::string& for params
print("hello");                      // works
print(s);                            // works
```

**The right choice for read-only string parameters.** It works for both `std::string` and `const char*` without any conversion overhead.

### `string_view` pitfalls

`string_view` doesn't own the underlying characters. **Lifetime matters**:

```cpp
std::string_view bad() {
    std::string s = "hello";
    return s;            // ← dangling — s dies; sv points to freed memory
}

std::string_view good(const std::string& s) {
    return s;            // OK — s outlives sv
}
```

Also: `string_view` is not null-terminated by default. If you pass it to a C API expecting null-terminated, you need to first construct a `std::string` from it.

## Conversion

### `string` → `int`, `double`, etc.

```cpp
std::string s = "123";
int n = std::stoi(s);            // throws if not a number
long l = std::stol(s);
double d = std::stod("3.14");

// C++17: std::from_chars — non-throwing, locale-independent, fast
#include <charconv>
int n;
auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), n);
if (ec == std::errc{}) { /* success */ }
```

`std::from_chars` is the modern fast-path. Use it in performance-sensitive parsing.

### Number → `string`

```cpp
std::string s = std::to_string(42);          // "42"
std::string s2 = std::to_string(3.14);       // "3.140000" — annoying

// C++17 std::to_chars — fast, formattable
char buf[32];
auto [ptr, ec] = std::to_chars(buf, buf + sizeof(buf), 3.14, std::chars_format::fixed, 2);
std::string s3{buf, ptr};                    // "3.14"
```

### `std::format` (C++20)

The modern, type-safe `printf` replacement:

```cpp
#include <format>

std::string s = std::format("{} + {} = {}", 1, 2, 3);
// "1 + 2 = 3"

std::string s2 = std::format("Pi is {:.2f}", 3.14159);
// "Pi is 3.14"

std::string s3 = std::format("{:>10}", "right");
// "     right"
```

Format spec:
- `{:>10}` — right-align in width 10.
- `{:<10}` — left-align.
- `{:^10}` — center.
- `{:.3f}` — float with 3 decimals.
- `{:x}` — hex.
- `{:#x}` — hex with `0x` prefix.
- `{:0>5}` — pad with 0 to width 5.

Almost everything Python's f-string can do.

### Pre-C++20: `std::stringstream`

```cpp
#include <sstream>

std::stringstream ss;
ss << "x=" << 1 << ", y=" << 2.5;
std::string s = ss.str();
```

Useful but slower than `std::format`. Use `std::format` when available.

## Searching and manipulating

```cpp
std::string s = "hello world";

s.find("world");              // 6 (or std::string::npos)
s.rfind("world");             // search from end
s.find_first_of("aeiou");     // first vowel
s.find_first_not_of("hel");   // first char not in "hel"

s.starts_with("hello");       // C++20
s.ends_with("world");         // C++20
s.contains("orld");           // C++23

s.substr(0, 5);               // "hello"
s.append(" again");
s.insert(0, "say ");
s.erase(0, 4);                // remove first 4
s.replace(0, 5, "bye");
```

### Splitting

The C++ standard library still lacks a built-in string-split. C++20 ranges:

```cpp
#include <ranges>

std::string s = "a,b,c,d";
auto parts = s | std::views::split(',');
for (auto&& part : parts) {
    std::string p{part.begin(), part.end()};
    // ...
}
```

Pre-C++20, write your own or use Boost.

```cpp
std::vector<std::string> split(const std::string& s, char delim) {
    std::vector<std::string> result;
    std::stringstream ss(s);
    std::string item;
    while (std::getline(ss, item, delim)) {
        result.push_back(item);
    }
    return result;
}
```

### Joining

```cpp
std::string join(const std::vector<std::string>& parts, const std::string& sep) {
    std::string result;
    for (size_t i = 0; i < parts.size(); ++i) {
        if (i > 0) result += sep;
        result += parts[i];
    }
    return result;
}
```

C++23 added `std::ranges::join_with`. C++20 has `std::ranges::join`. Pre-23, write your own or use Boost.

## Regular expressions

```cpp
#include <regex>

std::regex pattern{R"(\d+)"};           // raw string for backslash hygiene
std::string s = "abc 123 def 456";

std::smatch match;
if (std::regex_search(s, match, pattern)) {
    std::cout << match[0];              // "123"
}

// Iterate all matches
auto begin = std::sregex_iterator(s.begin(), s.end(), pattern);
auto end = std::sregex_iterator{};
for (auto it = begin; it != end; ++it) {
    std::cout << it->str() << "\n";
}

// Replace
std::string r = std::regex_replace(s, pattern, "NUM");   // "abc NUM def NUM"
```

**Performance warning**: `std::regex` is one of the **slowest** regex implementations of any major language. For hot paths, consider RE2 (Google) or Boost.Regex.

**Use raw strings (`R"(...)"`)** for regex patterns — avoids double-escaping.

## Locale-aware vs locale-independent

```cpp
std::stoi("3,14");      // depends on locale — might be 3 or 314
```

The standard `<locale>` operations vary with the system locale. For most code, this is a footgun. Use locale-independent alternatives:

- `std::from_chars` — locale-independent.
- `std::format` — locale-independent by default.
- Manual parsing.

If you need locale-aware formatting (rare), be explicit.

## Common idioms

### Trim

```cpp
std::string trim(std::string s) {
    auto isspace = [](char c) { return std::isspace(static_cast<unsigned char>(c)); };
    auto first = std::ranges::find_if_not(s, isspace);
    auto last = std::ranges::find_if_not(s | std::views::reverse, isspace).base();
    return std::string{first, last};
}
```

### Case-insensitive compare

```cpp
bool iequal(std::string_view a, std::string_view b) {
    return std::ranges::equal(a, b,
        [](char x, char y) {
            return std::tolower(static_cast<unsigned char>(x)) ==
                   std::tolower(static_cast<unsigned char>(y));
        });
}
```

(Always cast to unsigned char for `std::tolower` — signed chars can cause UB.)

### Sprintf-like to string

```cpp
auto s = std::format("{} ms", duration);    // C++20

// Pre-C++20:
std::stringstream ss;
ss << duration << " ms";
auto s = ss.str();
```

## Pitfalls

### 1. `string_view` lifetime

Documented above. **Never** return a `string_view` viewing a local string.

### 2. `std::tolower`/`std::isspace` on signed char

```cpp
char c = '\xC3';        // signed, value -61 on most platforms
std::tolower(c);        // UB — out of range
std::tolower(static_cast<unsigned char>(c));   // OK
```

### 3. `string + const char*` and operator precedence

```cpp
std::string s = "hello";
auto r = s + " world";                    // OK
auto r2 = "hello" + " world";             // compile error — char* + char* doesn't exist
auto r3 = "hello" + std::to_string(5);    // OK — string on right
```

`std::string` overloads `+`, but two `const char*` can't add.

### 4. `s[i]` doesn't bounds-check

Use `s.at(i)` for checked access (throws on out-of-range).

### 5. `std::regex` perf

Documented. Don't use in hot paths.

## Quick reference

| Need | Tool |
|---|---|
| Read-only string parameter | `std::string_view` |
| Owning string | `std::string` |
| Build string from pieces | `std::format` (C++20) or `stringstream` |
| Parse number from string | `std::from_chars` (fast) or `std::stoi` (throws) |
| Number to string | `std::to_chars` (fast) or `std::format` |
| Regex | `std::regex` (slow) or RE2 (fast) |
| Split | C++20 `views::split` or write your own |
| Trim | `find_if_not` |
| Starts/ends/contains | C++20/23 methods |

Next: utilities — optional, variant, any, tuple, span.
