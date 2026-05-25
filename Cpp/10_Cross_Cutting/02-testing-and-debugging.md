# 10.2 — Testing and Debugging

> Modern C++ has multiple solid testing frameworks (GoogleTest, Catch2, doctest) and powerful diagnostic tools (sanitizers, debuggers, static analyzers). This chapter is the practical overview — pick a framework, set up sanitizers in CI, and use the tools.

## Testing frameworks

### GoogleTest

```cpp
#include <gtest/gtest.h>

TEST(MathTest, BasicAddition) {
    EXPECT_EQ(2 + 2, 4);
    ASSERT_NE(nullptr, ptr);
    EXPECT_THROW(risky_call(), std::runtime_error);
    EXPECT_NO_THROW(safe_call());
}

TEST(MathTest, FloatingPoint) {
    EXPECT_NEAR(sqrt(2.0), 1.4142, 0.001);
}

class MyFixture : public ::testing::Test {
protected:
    void SetUp() override { /* per-test setup */ }
    void TearDown() override { /* cleanup */ }
};
TEST_F(MyFixture, UsesFixture) { /* ... */ }
```

Run: `./my_test --gtest_filter=MathTest.*`.

Most widely used C++ test framework. Bundled mock library (GoogleMock).

### Catch2

```cpp
#define CATCH_CONFIG_MAIN
#include <catch2/catch.hpp>

TEST_CASE("Math", "[math]") {
    REQUIRE(2 + 2 == 4);
    CHECK(0.1 + 0.2 == Approx(0.3));
}

TEST_CASE("Sections") {
    int x = 1;
    SECTION("increment") { ++x; REQUIRE(x == 2); }
    SECTION("decrement") { --x; REQUIRE(x == 0); }
}
```

Header-only (Catch2 v2) or library (v3). Lightweight, expressive. Good for new projects.

### doctest

```cpp
#define DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN
#include <doctest/doctest.h>

TEST_CASE("Math") {
    CHECK(2 + 2 == 4);
}
```

Fastest to compile. Tests can live in the same TU as production code (`#ifdef DOCTEST_CONFIG_DISABLE` to strip them).

### Pick one

For new code: any of the three. GoogleTest if you'll write mocks; doctest if compile speed matters; Catch2 for expressive macros.

## Mocking

Most code doesn't need mocks — write small, testable units. When you do, GoogleMock:

```cpp
class IDatabase {
public:
    virtual std::string query(const std::string&) = 0;
};

class MockDatabase : public IDatabase {
public:
    MOCK_METHOD(std::string, query, (const std::string&), (override));
};

TEST(UserService, FindsUser) {
    MockDatabase db;
    EXPECT_CALL(db, query("SELECT * FROM users WHERE id=42"))
        .WillOnce(::testing::Return("Alice"));
    UserService svc{db};
    EXPECT_EQ(svc.find_user(42), "Alice");
}
```

Or roll your own — for one interface, a hand-written stub is often clearer than a mock framework.

## Property-based testing

Generate inputs randomly and check invariants:

```cpp
// With rapidcheck:
rc::check("sort is idempotent", [](const std::vector<int>& v) {
    auto sorted = v;
    std::sort(sorted.begin(), sorted.end());
    auto twice = sorted;
    std::sort(twice.begin(), twice.end());
    return sorted == twice;
});
```

Useful for: algorithms with invariants, serialization round-trips, parsers.

## Sanitizers — runtime bug catchers

Compile with `-fsanitize=...`:

### AddressSanitizer (ASan)

```bash
g++ -fsanitize=address -g -O1 main.cpp
```

Catches:
- Heap buffer overflow.
- Stack buffer overflow.
- Use-after-free.
- Use-after-return.
- Use-after-scope.
- Double-free.
- Memory leaks.

Slowdown: ~2x. **Always run tests with ASan in CI.**

### ThreadSanitizer (TSan)

```bash
g++ -fsanitize=thread -g -O1 main.cpp
```

Catches data races. Slowdown: ~5-15x.

Run threaded tests under TSan to catch race conditions early.

### UndefinedBehaviorSanitizer (UBSan)

```bash
g++ -fsanitize=undefined -g main.cpp
```

Catches:
- Signed integer overflow.
- Null pointer deref.
- Out-of-bounds array access (some).
- Misaligned access.

Lightweight; include in every test build.

### MemorySanitizer (MSan)

```bash
clang++ -fsanitize=memory main.cpp
```

Catches reads of uninitialized memory. Clang-only.

### Compose

`-fsanitize=address,undefined` runs both. ASan and TSan are incompatible (separate runs).

## Debuggers

### GDB

```bash
gdb ./my_program
(gdb) break main
(gdb) run
(gdb) step / next / continue / finish
(gdb) print var / print *ptr
(gdb) bt        # backtrace
(gdb) info locals
(gdb) frame 3   # switch stack frame
(gdb) watch var # break when var changes
```

### LLDB

Similar interface, used on macOS / clang-based projects:

```bash
lldb ./my_program
(lldb) b main
(lldb) run
(lldb) p var
(lldb) bt
```

### IDE debuggers

- CLion, Visual Studio, VS Code all have integrated debugging.

For complex problems: a debugger is still faster than print statements.

## Static analysis

### Clang-tidy

```bash
clang-tidy main.cpp -checks='*,-readability-magic-numbers' -- -std=c++20
```

Catches:
- Modernization opportunities (`use-auto`, `make-unique`).
- Performance (`unnecessary-copy`).
- Bugs (`use-after-move`).
- Style (depends on config).

Run in CI for new code. Be selective with checks — some are noisy.

### cppcheck

Standalone static analyzer; complements clang-tidy.

### Compiler warnings

The cheapest static analyzers:

```bash
g++ -Wall -Wextra -Wpedantic -Werror main.cpp
```

Common useful warnings:
- `-Wshadow` — shadowing.
- `-Wconversion` — narrowing.
- `-Wold-style-cast` — C-style casts.
- `-Wnon-virtual-dtor` — missing virtual destructor.

`-Werror` makes warnings fail the build. Recommended for new projects.

## Profiling

### Perf (Linux)

```bash
perf record -g ./my_program
perf report
```

Sample-based CPU profiling. Shows hot functions and call stacks.

### Google Benchmark

For microbenchmarks:

```cpp
#include <benchmark/benchmark.h>

static void BM_sort(benchmark::State& state) {
    std::vector<int> v(state.range(0));
    std::iota(v.begin(), v.end(), 0);
    std::random_shuffle(v.begin(), v.end());
    for (auto _ : state) {
        std::sort(v.begin(), v.end());
    }
}
BENCHMARK(BM_sort)->Range(1024, 1 << 20);
BENCHMARK_MAIN();
```

### Tracy

Frame profiler with low overhead — useful for games and real-time apps.

## Logging

For diagnostic output beyond simple `std::cout`:

- **spdlog** — fast, header-only, popular.
- **fmtlib** — also provides `std::format`-compatible API pre-C++20.
- **glog** — Google's logging, integrates with GoogleTest.

```cpp
#include <spdlog/spdlog.h>

spdlog::info("user {} logged in", username);
spdlog::warn("slow query: {}", query);
spdlog::error("connection failed: {}", err.what());
```

Levels: trace, debug, info, warn, error, critical. Configure at runtime.

## Assertions

```cpp
#include <cassert>

assert(ptr != nullptr);     // disabled in -DNDEBUG (release)
```

`assert` is compile-time disabled in release builds. Use for **invariants you assume hold**; not for input validation.

For invariants that should run in release too:

```cpp
if (ptr == nullptr) throw std::logic_error("invariant violated");
```

Or a custom `ENSURE` macro that's always on.

C++26 may add `<contract>` — contracts as a first-class feature.

## Continuous integration setup

Minimum CI for a C++ project:

```
1. Build with multiple compilers (GCC, Clang, MSVC).
2. Run tests under ASan + UBSan.
3. Run thread tests under TSan.
4. Run clang-tidy.
5. Run clang-format to enforce style.
6. Run with -Wall -Wextra -Werror.
```

This catches the vast majority of bugs before they merge.

## Common pitfalls

### 1. `assert(side_effecting_call())` in NDEBUG builds

```cpp
assert(success = init_subsystem());   // ← may not execute in release
```

Don't put side effects in `assert`. Capture the return outside:

```cpp
bool ok = init_subsystem();
assert(ok);
```

### 2. Test fixtures shared across tests

```cpp
class MyFixture : public ::testing::Test {
protected:
    static int state;     // shared across tests — order-dependent
};
```

Each TEST runs in its own fresh fixture. Static state defeats this.

### 3. ASan + Valgrind together

Don't combine. ASan replaces the allocator with its own; Valgrind also replaces it. Pick one.

### 4. Sanitizer noise from third-party libraries

```cpp
#define ASAN_NO_INSTRUMENT __attribute__((no_sanitize("address")))
```

If a third-party library is noisy, suppress it locally. But first ensure their bug isn't real.

### 5. Performance regressions in tests

Tests using release-optimized code can hide bugs. Use debug or sanitizer builds for **correctness** tests; release builds for performance regression tests.

## Quick reference

| Tool | Use for |
|---|---|
| GoogleTest / Catch2 / doctest | Unit testing |
| GoogleMock | Mocking |
| rapidcheck | Property-based tests |
| ASan | Heap/stack bugs |
| TSan | Data races |
| UBSan | Undefined behavior |
| MSan | Uninitialized memory (Clang) |
| GDB / LLDB | Debugger |
| Clang-tidy | Static analysis |
| `-Wall -Wextra -Wpedantic -Werror` | Compiler warnings |
| spdlog | Logging |
| Google Benchmark | Microbenchmarking |
| perf | CPU profiling |

Next: build systems.
