# 5.7 — `<chrono>` and `<random>`

> Two stdlib facilities that you'll touch in nearly every non-trivial program: timing/dates (`<chrono>`) and random-number generation (`<random>`). Both replace ancient C APIs (`clock()`, `time()`, `rand()`) that are still common in tutorials but should never appear in modern C++.

## `<chrono>` — the type-safe time library

C++11 introduced `<chrono>` as a strongly-typed replacement for `time_t` / `clock_t`. The library has three concepts:

```
clock ─── tells what time is now ──── time_point
                                          │
                                          │ subtraction
                                          ▼
                                       duration
```

### The three clocks

| Clock | What it measures | Monotonic? | Use for |
|---|---|---|---|
| `std::chrono::system_clock` | wall-clock time | no (NTP can jump it) | dates, timestamps, "when did this happen" |
| `std::chrono::steady_clock` | monotonic time since some epoch | yes | benchmarking, timeouts, "how long did this take" |
| `std::chrono::high_resolution_clock` | implementation-defined | maybe | not recommended — usually just an alias for one of the above |

**Default to `steady_clock` for measuring intervals**. Use `system_clock` only when you actually need wall-clock time (logging, scheduling against a calendar).

```cpp
#include <chrono>
using namespace std::chrono;

auto t0 = steady_clock::now();
do_work();
auto t1 = steady_clock::now();
auto elapsed = duration_cast<milliseconds>(t1 - t0).count();
std::cout << "Took " << elapsed << " ms\n";
```

### Durations

`std::chrono::duration<Rep, Period>` is a strongly-typed count of ticks. Pre-defined typedefs:

```cpp
nanoseconds   // 10^-9
microseconds  // 10^-6
milliseconds  // 10^-3
seconds       // base
minutes       // 60
hours         // 3600
```

Plus C++20: `days`, `weeks`, `months`, `years`.

```cpp
auto d1 = milliseconds(500);
auto d2 = seconds(2);
auto sum = d1 + d2;            // type: milliseconds (common unit)
std::cout << sum.count();       // 2500
```

**`duration_cast` truncates** (toward zero):

```cpp
auto ms = milliseconds(1500);
auto s  = duration_cast<seconds>(ms);     // 1, not 2
auto f  = duration<double>(ms).count();   // 1.5 (float duration)
```

For non-truncating conversion, use a floating-point duration: `duration<double>` or `duration<double, std::milli>`.

### Time points

A `time_point` is `clock + duration_since_epoch`:

```cpp
auto now = system_clock::now();
auto epoch_ns = now.time_since_epoch().count();   // nanoseconds since 1970-01-01 UTC
```

For `steady_clock`, the epoch is unspecified — only differences are meaningful.

### `chrono_literals` (C++14)

```cpp
using namespace std::chrono_literals;

auto a = 24h;
auto b = 100ms;
auto c = 5min + 30s;
std::this_thread::sleep_for(2s);
```

Use these everywhere. They make code self-documenting and prevent unit-confusion bugs.

### C++20 calendar types

C++20 finally added a proper calendar/timezone library:

```cpp
#include <chrono>
using namespace std::chrono;

auto date = 2026y / January / 15;          // year_month_day
auto next = date + months{1};               // 2026-02-15

system_clock::time_point tp = sys_days{date} + 10h + 30min;

// Time zones
auto zoned = zoned_time{"America/New_York", tp};
std::cout << zoned << "\n";
```

For pre-C++20 code, use [Howard Hinnant's date library](https://github.com/HowardHinnant/date) — same API; it was the basis for the standard proposal.

### Sleep and timeouts

```cpp
#include <thread>
using namespace std::chrono_literals;

std::this_thread::sleep_for(500ms);
std::this_thread::sleep_until(steady_clock::now() + 5s);

// Used by mutex/condition_variable
std::mutex m;
std::unique_lock lk{m};
std::condition_variable cv;
cv.wait_for(lk, 1s, [&]{ return ready; });
```

Pass durations directly; never compute "milliseconds as an `int`" yourself.

### Stopwatch pattern

```cpp
class Stopwatch {
    std::chrono::steady_clock::time_point start_ = std::chrono::steady_clock::now();
public:
    void reset() { start_ = std::chrono::steady_clock::now(); }

    template <typename Duration = std::chrono::milliseconds>
    auto elapsed() const {
        return std::chrono::duration_cast<Duration>(
            std::chrono::steady_clock::now() - start_);
    }
};

// Usage
Stopwatch sw;
do_work();
std::cout << "Elapsed: " << sw.elapsed().count() << " ms\n";
```

For RAII-style scoped timing:

```cpp
class ScopedTimer {
    std::chrono::steady_clock::time_point start_ = std::chrono::steady_clock::now();
    const char* label_;
public:
    explicit ScopedTimer(const char* label) : label_(label) {}
    ~ScopedTimer() {
        auto elapsed = std::chrono::steady_clock::now() - start_;
        std::cout << label_ << ": "
                  << std::chrono::duration_cast<std::chrono::microseconds>(elapsed).count()
                  << " µs\n";
    }
};

void compute() {
    ScopedTimer t{"compute"};
    // ...
}   // prints on scope exit
```

### When NOT to use `<chrono>`

- **Date arithmetic before C++20** without Hinnant's date library — the language built-ins were inadequate. C interop (`ctime`, `localtime`) was the only path.
- **Cross-process timestamps** — `steady_clock` epochs differ across processes; use `system_clock` when you need to compare timestamps from different machines.
- **High-precision timestamping in hard real-time** — `high_resolution_clock` is usually fine but the standard doesn't promise monotonicity or specific resolution. For hard real-time, use platform-specific clocks (e.g., `CLOCK_MONOTONIC_RAW` on Linux).

### Summary table — `<chrono>`

| Task | Tool |
|---|---|
| Benchmark code | `steady_clock::now()` + `duration_cast<ms>` |
| Wall-clock time | `system_clock::now()` |
| Wait for time | `std::this_thread::sleep_for(2s)` |
| Timeout on condvar | `cv.wait_for(lk, 100ms, pred)` |
| Date arithmetic (C++20) | `year_month_day` + `months{N}` |
| Time zones (C++20) | `zoned_time{"America/New_York", tp}` |
| Stopwatch | wrap `steady_clock::now()` in a class |

---

## `<random>` — proper random numbers

`rand()` is broken in modern C++:
- **Tiny state** (typically 32 bits) — patterns recur quickly.
- **Modulo bias** — `rand() % N` is biased unless `N` divides `RAND_MAX + 1`.
- **Not thread-safe** in the standard sense.
- **Quality varies wildly** across platforms.

Use `<random>`.

### The two-component design

`<random>` separates **generation** (a stream of uniformly-distributed bits) from **distribution** (mapping those bits to a useful range/shape).

```cpp
#include <random>

std::random_device rd;             // entropy source — for seeding
std::mt19937 gen{rd()};            // PRNG, seeded from rd

std::uniform_int_distribution<int> dist{1, 100};
int x = dist(gen);                 // uniform integer in [1, 100]
```

### Engines (generators)

| Engine | Properties |
|---|---|
| `std::mt19937` | Mersenne Twister, 32-bit. Default workhorse. |
| `std::mt19937_64` | 64-bit variant. |
| `std::minstd_rand` | Linear congruential. Smaller state, lower quality. |
| `std::ranlux48` | Higher quality, slower. |
| `std::default_random_engine` | Implementation-defined; **avoid** for portability. |

For most code: `std::mt19937` is correct.

### `std::random_device`

A non-deterministic entropy source (on Linux: `/dev/urandom`; on Windows: `RtlGenRandom`). Use it **once** to seed your PRNG — calling it repeatedly is slow and may exhaust entropy on some platforms.

```cpp
std::random_device rd;
std::mt19937 gen{rd()};
// don't call rd() again — use gen() for actual numbers
```

On some platforms `random_device` may be deterministic (older MinGW). For cryptographic use, **don't trust `<random>`** — use `std::random_device` only for seeding non-crypto PRNGs.

### Distributions

```cpp
std::uniform_int_distribution<int>      d1{0, 99};      // ints in [0, 99]
std::uniform_real_distribution<double>  d2{0.0, 1.0};   // doubles in [0, 1)
std::normal_distribution<double>        d3{0.0, 1.0};   // mean 0, stddev 1
std::bernoulli_distribution             d4{0.7};        // bool, p=0.7

// Less-common but available:
// poisson_distribution, exponential_distribution, gamma_distribution,
// binomial_distribution, discrete_distribution, piecewise_*
```

A distribution is callable: `dist(gen)` consumes bits from the generator and returns a value.

### Seeding pitfalls

`std::mt19937 gen{rd()}` seeds with **32 bits** even though the engine has a much larger state. For high-quality seeding:

```cpp
std::random_device rd;
std::seed_seq seq{rd(), rd(), rd(), rd(), rd(), rd(), rd(), rd()};
std::mt19937 gen{seq};
```

### Common idioms

```cpp
// Random integer in [a, b]
int random_int(int a, int b) {
    static std::mt19937 gen{std::random_device{}()};
    std::uniform_int_distribution<int> dist{a, b};
    return dist(gen);
}

// Shuffle a vector
std::shuffle(v.begin(), v.end(), gen);

// Pick a random element
auto& pick = v[std::uniform_int_distribution<size_t>{0, v.size()-1}(gen)];
```

### Why `rand()` is bad — concretely

```cpp
// BAD
int n = rand() % 6 + 1;          // biased: rand() max isn't a multiple of 6
srand(time(nullptr));             // seed resolution: 1 second

// GOOD
std::mt19937 gen{std::random_device{}()};
std::uniform_int_distribution<int> dice{1, 6};
int n = dice(gen);
```

The bias is small for small `N`, large for `N` close to `RAND_MAX`. The shuffle bias from a biased PRNG is severe — `random_shuffle` (deprecated in C++14, removed in C++17) was buggy specifically because of `rand()`.

### When NOT to use `<random>`

- **Cryptography** — `std::mt19937` is **not** cryptographically secure. Use OS APIs (`getrandom()`, `BCryptGenRandom`), libsodium, or OpenSSL for keys/nonces.
- **Reproducible simulations** — fine to use `<random>`, but seed deterministically (`std::mt19937 gen{42}`) and document it.
- **Embedded with no entropy source** — `std::random_device` may not work; seed from a hardware TRNG or persistent state.

### Summary table — `<random>`

| Need | Tool |
|---|---|
| One-shot PRNG | `mt19937 gen{random_device{}()};` |
| Uniform int | `uniform_int_distribution<int>{a, b}` |
| Uniform float | `uniform_real_distribution<double>{a, b}` |
| Coin flip | `bernoulli_distribution{p}` |
| Gaussian | `normal_distribution<double>{mu, sigma}` |
| Shuffle | `std::shuffle(begin, end, gen)` |
| Crypto-secure | not `<random>` — use OS/libsodium |

See [9.2](../09_Competitive_Programming/02-sorting-and-ds.md) for `std::shuffle` and adversarial-hash mitigations using `<random>` as a hash seed.
