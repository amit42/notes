# 8.4 — C++ for Embedded — Real Constraints

> Embedded C++ trades flexibility for **predictability**. Limited RAM, no heap (or very small one), real-time deadlines, no exceptions, no RTTI. Yet modern C++'s zero-cost abstractions (templates, `constexpr`, RAII) shine in embedded — you get high-level expressiveness without runtime overhead.

## The embedded constraints

| Constraint | What it forbids |
|---|---|
| Tiny RAM (KB) | Large containers, deep recursion |
| No heap | `new`, `malloc`, dynamic containers |
| Deterministic timing | Exceptions, RTTI, dynamic dispatch (sometimes) |
| Code size limits | Templates that bloat binary |
| No standard library (some) | Most of `<iostream>`, `<filesystem>` |

C++ scaling: not every C++ feature compiles into bloat. Templates, `constexpr`, RAII can be effectively **free** if used carefully.

## Disabling features

Standard embedded toolchain flags:

```
-fno-exceptions       # no try/catch; reduces binary size
-fno-rtti             # no dynamic_cast or typeid
-fno-unwind-tables    # remove unwinding data
-fno-asynchronous-unwind-tables
-ffunction-sections   # one section per function; helps linker dedup
-fdata-sections       # ditto for data
-Wl,--gc-sections     # linker drops unused sections
```

With `-fno-exceptions`:
- `throw` is a compile error.
- `std::terminate` on what would otherwise have been an uncaught exception.
- Some standard library headers refuse to include.

You give up `try`/`catch` but cut binary size noticeably.

## Manual memory management

Embedded code typically:
- **Static** for everything possible (file-scope `std::array`).
- **Stack** for short-lived locals.
- **Pools** for objects you allocate and free.
- No raw `new`/`malloc`.

```cpp
class System {
    static constexpr size_t kMaxConnections = 32;
    std::array<Connection, kMaxConnections> connections_;
    std::bitset<kMaxConnections> in_use_;
};
```

Predictable memory layout; no fragmentation.

## constexpr for compile-time precomputation

Where general C++ uses runtime tables, embedded C++ uses `constexpr` tables:

```cpp
constexpr auto build_sin_table() {
    std::array<float, 360> table{};
    for (int i = 0; i < 360; ++i) {
        float radians = i * 3.14159f / 180.0f;
        // approximate sin via Taylor series at compile time
        table[i] = /* ... */;
    }
    return table;
}

constexpr auto kSinTable = build_sin_table();

float fast_sin(int degrees) {
    return kSinTable[degrees % 360];
}
```

Table is in flash, not RAM. Lookup is a single memory access.

## RAII is essential

```cpp
class TimerGuard {
    Timer& timer_;
public:
    explicit TimerGuard(Timer& t) : timer_(t) { timer_.start(); }
    ~TimerGuard() { timer_.stop(); }
};

void critical_section() {
    TimerGuard guard{my_timer};
    // ... work ...
    // timer stopped automatically
}
```

RAII in embedded:
- Auto-release of hardware resources.
- Lock guards for ISR-safe critical sections.
- File / network handle management (if you have them).

## Avoid heap-using STL

```cpp
std::vector<int>             ✗ allocates on heap
std::string                  ✗ allocates (unless SSO and short)
std::map                     ✗
std::unordered_map           ✗

std::array<int, N>           ✓ stack/static
std::span<int>               ✓ view
etl::vector<int, N>          ✓ ETL (Embedded Template Library) — fixed capacity
boost::container::static_vector ✓ similar
```

ETL ([etlcpp.com](https://www.etlcpp.com)) is a popular header-only library providing fixed-capacity STL-like containers.

## Volatile and hardware

Memory-mapped registers need `volatile`:

```cpp
struct GPIORegisters {
    volatile uint32_t MODER;    // mode register
    volatile uint32_t IDR;      // input data register
    volatile uint32_t ODR;      // output data register
    // ...
};

constexpr uintptr_t GPIO_A_BASE = 0x4002'0000;
auto* gpio_a = reinterpret_cast<GPIORegisters*>(GPIO_A_BASE);

gpio_a->ODR = 0xFF;    // sets output
```

`volatile` prevents the compiler from optimizing away reads/writes — necessary for hardware that updates registers externally (sensor data) or where each write has a side effect.

**`volatile` is NOT for threading**. For multi-CPU shared memory, use `std::atomic`.

## Bit manipulation

```cpp
#include <bit>

// C++20 bit operations
std::has_single_bit(8);       // power of 2 check
std::bit_ceil(13);            // next power of 2
std::countl_zero(8u);         // leading zeros
std::countr_zero(8u);         // trailing zeros
std::popcount(0xF0);          // 4

// Set/clear/toggle bit
reg |= (1 << bit);            // set
reg &= ~(1 << bit);           // clear
reg ^= (1 << bit);            // toggle
bool is_set = reg & (1 << bit);
```

Modern `<bit>` operations are constexpr and replace compiler intrinsics for portable bit ops.

## Templates for zero-cost abstraction

Hardware registers vary; templates abstract them:

```cpp
template <uintptr_t Addr>
class GpioPin {
    static auto& reg() {
        return *reinterpret_cast<volatile uint32_t*>(Addr);
    }
public:
    static void set()   { reg() |= 1; }
    static void clear() { reg() &= ~1; }
    static bool read()  { return reg() & 1; }
};

using LedPin = GpioPin<0x4002'0014>;
LedPin::set();   // direct memory write — no function call after inlining
```

The `set` / `clear` functions inline to single instructions. Templates give you type-safety with zero runtime overhead.

## `static_assert` for compile-time hardware checks

```cpp
struct PacketHeader {
    uint8_t version;
    uint8_t flags;
    uint16_t length;
    uint32_t magic;
};

static_assert(sizeof(PacketHeader) == 8, "PacketHeader must be 8 bytes");
static_assert(std::is_trivially_copyable_v<PacketHeader>,
              "PacketHeader must be trivially copyable for memcpy");
```

Catches alignment / padding issues at compile time.

## Interrupt service routines (ISR)

ISR rules:
- **Fast** — every microsecond counts.
- **No exceptions**.
- **No allocation**.
- **Minimal work** — set a flag, queue something, return.

```cpp
extern "C" void EXTI0_IRQHandler() {
    // C linkage for the linker
    button_pressed_flag = true;
    EXTI->PR |= (1 << 0);    // clear pending bit
}
```

The actual handling happens in main loop on the `button_pressed_flag`.

### Atomic for ISR communication

```cpp
std::atomic<bool> button_pressed_flag{false};

void EXTI0_IRQHandler() {
    button_pressed_flag.store(true, std::memory_order_relaxed);
}

void main_loop() {
    while (true) {
        if (button_pressed_flag.exchange(false, std::memory_order_relaxed)) {
            handle_button();
        }
    }
}
```

ISR sets the flag; main loop polls. `std::atomic` ensures correctness without disabling interrupts.

## Real-time systems

Hard real-time: every operation has a deterministic upper bound. Embedded C++ for RTOS:

- **No `malloc`** in real-time threads.
- **No exceptions** (their cost varies).
- **No virtual** in hot paths (cost varies).
- **No STL containers that allocate**.
- **`constexpr`** where possible to push work to compile time.

The trade: more discipline; predictable performance.

## When to use C++ vs C in embedded

C++ wins:
- **Type safety** — `enum class`, templates, `constexpr`.
- **Zero-cost abstractions** — templates inline to nothing.
- **RAII** — automatic cleanup, deterministic.
- **Generic code** — write once, use for multiple hardware variants.

C wins:
- **Toolchain support** — every embedded chip has a C compiler; not all have full C++17.
- **Binary size** — without exceptions / RTTI, both are similar; with them, C++ can be bigger.
- **ABI stability** — C ABIs are simpler.

Modern embedded C++ (C++17 subset with `-fno-exceptions`, no RTTI, no heap) is competitive in size and faster to write than C.

## Build optimization for embedded

```bash
# Optimize for size
-Os

# Or aggressive size + dead code removal
-Os -ffunction-sections -fdata-sections -Wl,--gc-sections

# Link-time optimization
-flto
```

LTO can substantially cut binary size by inlining across translation units and removing unused code.

## Tools

- **`nm`, `objdump`, `size`** — inspect generated binary.
- **`-fstack-usage`** — report stack usage per function.
- **Map files** — see what's in the binary, where memory goes.
- **Coverage** — `gcov` / `lcov` work for embedded too (with care).

## Quick reference

| Embedded discipline | Practice |
|---|---|
| No heap | Static / stack / pools |
| No exceptions | `-fno-exceptions`; check returns or use `std::expected` |
| No RTTI | `-fno-rtti`; avoid `dynamic_cast` |
| Compile-time tables | `constexpr` arrays in flash |
| Hardware regs | `volatile` + memory-mapped struct |
| Bit ops | `<bit>` library, `constexpr` |
| ISR communication | `std::atomic` flags |
| Inline abstractions | Templates with `static` methods |
| Compile-time checks | `static_assert` on sizes / alignment |
| Build flags | `-Os -ffunction-sections -flto` |

End of Chapter 8. Next: Competitive Programming patterns.
