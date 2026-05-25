# 10.4 — Modern C++ Style Guide

> A condensed style guide for modern C++. Most of these are not "personal preference" — they're the result of decades of bug postmortems. The aim: code that's safe, readable, performant.

## Naming

| Kind | Style |
|---|---|
| Type (class, struct, enum) | `PascalCase` |
| Function | `camelCase` or `snake_case` (pick one project-wide) |
| Variable | `snake_case` |
| Member variable | `snake_case_` (trailing underscore) or `m_name` |
| Constant | `kPascalCase` (Google) or `UPPER_CASE` |
| Namespace | `snake_case` |
| Template parameter | `PascalCase` (`typename T`, `typename ValueType`) |
| Macro | `UPPER_SNAKE_CASE` |

Pick a style; be consistent. Don't change mid-project.

## Files

- One class per file (mostly).
- `Foo.h` + `Foo.cpp` with matching names.
- Include the header in the `.cpp` first to verify it compiles standalone.
- `#pragma once` or include guards on every header.

## Includes

Order:

1. Corresponding header (`Foo.h` in `Foo.cpp`).
2. C system headers (`<cstdio>`).
3. C++ standard library (`<vector>`).
4. Other libraries (`<boost/whatever.hpp>`).
5. Project headers (`"myproject/foo.h"`).

Each group separated by a blank line.

## Const correctness

- Mark every method `const` that doesn't modify `*this`.
- Mark every variable `const` that doesn't change after init.
- Mark every parameter `const T&` for read-only large objects.

```cpp
class Account {
    int balance_;
public:
    int balance() const { return balance_; }    // const
    void deposit(int amt) { balance_ += amt; }   // not const
};
```

## Initialization

- Always initialize variables.
- Prefer `{}` (uniform init) over `=` and `()`.
- Default-initialize members in the class body: `int x_ = 0;`.

```cpp
int x{};                          // 0
std::string s{};                  // ""
std::vector<int> v{1, 2, 3};      // 3 elements
std::vector<int> v(10, 0);        // size 10 — use () for size-value
```

## `auto`

- Use for obvious types: iterators, lambdas, `make_*` results.
- Don't use for cross-API type contracts where the type matters for documentation.
- `const auto&` is the default for read-only range-for.

## Pointers and references

- References for non-null, non-rebindable.
- Smart pointers for owned heap memory.
- Raw pointers ONLY for non-owning, possibly-null observation.
- `nullptr`, never `NULL` or `0`.

## Resource management

- **Rule of zero**: members are RAII types → don't write special members.
- **Rule of five**: own a raw resource → all five special members (or `=delete` / `=default` clearly).
- **RAII for everything**: file handles, locks, transactions, hardware.

## Classes

- `class` for abstractions with invariants; `struct` for aggregates.
- `public` → `protected` → `private` order in declarations.
- `explicit` on single-argument constructors.
- `virtual ~Base() = default;` for polymorphic bases.
- `override` on every overridden method.

## Functions

- Pass by `const T&` for large read-only; by value for primitives or sink.
- Return by value (RVO + move makes it cheap).
- `[[nodiscard]]` for important returns.
- `noexcept` for moves, swaps, destructors, and simple utilities.

## Loops

- Range-for by default.
- `const auto&` in range-for unless modifying.
- `for (auto& [k, v] : map)` for map iteration.
- STL algorithms over hand-written loops.

## Error handling

- Exceptions for unexpected errors.
- `std::optional` / `std::expected` for expected errors.
- Constructors throw; destructors don't.
- Never let exceptions escape destructors.

## Concurrency

- `std::jthread` over `std::thread`.
- `std::scoped_lock` over `std::lock_guard` (C++17+).
- `std::atomic` for single-variable updates.
- `std::mutex` + RAII lock for everything else.
- `noexcept` move ops (essential for STL behavior).

## Templates

- `typename T` (not `class T`) for parameters.
- C++20 concepts for constraints; SFINAE only if you must support older C++.
- `if constexpr` for compile-time branches inside templates.
- Definitions in headers (templates are by definition `inline`).

## Comments

- Comments explain **why**, not **what** — the code shows what.
- One-line comments for non-obvious decisions.
- Doxygen-style comments on public APIs.
- Avoid commented-out code; delete it (git remembers).

```cpp
// Bad: comment restates the code
i++;  // increment i

// Good: comment explains the why
i++;  // adjust for off-by-one in the protocol
```

## Headers

- Forward-declare when possible to reduce include burden.
- `#include` only what you use directly.
- No `using namespace std;` in headers (pollutes every consumer).
- `using std::vector;` inside a namespace is OK.

## Modules (C++20)

When toolchain supports:
- `export module foo;` instead of `#ifndef FOO_H_`.
- Faster compile; better encapsulation.
- For new projects only — migrating existing code is hard.

## Macros

- Avoid macros unless absolutely necessary.
- Use `constexpr` / `inline functions` / templates instead.
- When you do use macros: `UPPER_SNAKE_CASE`, hygienic naming.

## Logging

- Use a library (spdlog).
- Don't `std::cout` in production code (use logger).
- Structured logging where possible.

## Common modernization rewrites

| Old | New |
|---|---|
| `typedef X Y;` | `using Y = X;` |
| `NULL` | `nullptr` |
| `std::auto_ptr` | `std::unique_ptr` |
| `boost::shared_ptr` | `std::shared_ptr` |
| Raw `new`/`delete` | `make_unique` / `make_shared` |
| `std::endl` in loops | `"\n"` |
| C-style cast | `static_cast`, etc. |
| `enum` | `enum class` |
| `0`/`NULL` for pointer | `nullptr` |
| `vector<bool>` | `vector<char>` or `bitset` |
| `vector<T>(c.begin(), c.end())` | `vector<T>{c.begin(), c.end()}` |
| Loops over indices | Range-for |
| `boost::lexical_cast` | `std::from_chars` / `std::to_chars` |
| `printf`-style format | `std::format` / `std::print` |
| `__FILE__` `__LINE__` | `std::source_location` |
| `std::thread` + join | `std::jthread` |

## Tools to enforce

- **clang-format**: auto-formats consistently.
- **clang-tidy**: catches anti-patterns.
- **Sanitizers**: in CI.
- **Compiler warnings**: `-Wall -Wextra -Werror`.

## The minimum CI

```yaml
- name: Build
  run: cmake --build build
- name: Test
  run: ctest --test-dir build --output-on-failure
- name: ASan
  run: cmake -DCMAKE_CXX_FLAGS=-fsanitize=address build/asan && ctest --test-dir build/asan
- name: clang-format
  run: clang-format --dry-run --Werror src/**/*.cpp
- name: clang-tidy
  run: clang-tidy src/**/*.cpp -- -std=c++20
```

If your project doesn't have at least this, add it. Pays for itself within weeks.

## Final principle

> **Write code that's easy to delete.** Small modules, clear interfaces, no hidden dependencies. The best C++ codebases aren't clever — they're boring, predictable, and easy to change.

End of Chapter 10. End of the C++ tome.
