# 8.2 — Memory Management and Allocators

> C++ gives you control over memory at every level. From `new`/`delete` to custom allocators to PMR (polymorphic memory resources). Most code uses the defaults; embedded and performance-critical systems often roll their own. This chapter covers the layers.

## The default allocator

`new` ultimately calls `operator new`, which usually calls `malloc`. `delete` calls `operator delete` → `free`.

```cpp
auto p = new Widget();
delete p;

// Roughly equivalent to:
void* mem = operator new(sizeof(Widget));    // → malloc
new (mem) Widget();                          // placement new — runs ctor
// Later:
p->~Widget();                                // destructor
operator delete(p);                          // → free
```

For most code, that's all you need: smart pointers + container allocation = no thought required.

## Replacing global `new` / `delete`

You can override globally:

```cpp
void* operator new(size_t size) {
    auto* p = my_alloc(size);
    if (!p) throw std::bad_alloc();
    return p;
}

void operator delete(void* p) noexcept {
    my_free(p);
}
```

All `new` / `delete` throughout the program then use yours. Used in:
- Memory leak detection libraries (track every allocation).
- Embedded systems with custom memory layouts.
- Profile-driven allocation analysis.

## Class-specific `new` / `delete`

```cpp
class Widget {
public:
    static void* operator new(size_t size);
    static void operator delete(void* p);
};

auto* w = new Widget();    // calls Widget::operator new
delete w;                  // calls Widget::operator delete
```

Used for object pools — when you have many objects of one type, custom allocation can dramatically beat the general allocator.

## Placement new

Construct an object at a specific memory location:

```cpp
char buf[sizeof(Widget)];
auto* w = new (buf) Widget();      // construct in buf
w->use();
w->~Widget();                       // explicit destructor
```

You manage allocation; placement new just runs the constructor. Used for:
- Custom allocator backends.
- Variant-like types that hold different types in the same storage.
- Memory-mapped data.

## Object pools

A common pattern: pre-allocate N objects; recycle them:

```cpp
template <typename T, size_t N>
class Pool {
    alignas(T) char storage_[N][sizeof(T)];
    std::array<T*, N> free_;
    size_t free_count_;
public:
    Pool() {
        for (size_t i = 0; i < N; ++i) free_[i] = reinterpret_cast<T*>(storage_[i]);
        free_count_ = N;
    }
    T* allocate() {
        if (free_count_ == 0) return nullptr;
        return free_[--free_count_];
    }
    void deallocate(T* p) {
        free_[free_count_++] = p;
    }
};

Pool<Connection, 100> pool;

Connection* c = pool.allocate();
new (c) Connection(/* args */);
// use
c->~Connection();
pool.deallocate(c);
```

For high-frequency allocation/deallocation of one type, pools are dramatically faster than the general allocator. Used in game engines, real-time systems, network buffers.

## Custom allocators for STL containers

STL containers accept an allocator type:

```cpp
template <typename T, typename Alloc = std::allocator<T>>
class vector;
```

You can write a custom allocator and use it:

```cpp
class MyAllocator {
public:
    using value_type = int;
    int* allocate(size_t n) { /* ... */ }
    void deallocate(int* p, size_t n) { /* ... */ }
};

std::vector<int, MyAllocator> v;
```

Most code uses `std::allocator` (default → malloc). Custom allocators matter for:
- Specific memory pools.
- Embedded targets without a heap.
- High-perf code with known allocation patterns.

## Polymorphic memory resources (PMR, C++17)

The "custom allocators that don't infect every type" answer:

```cpp
#include <memory_resource>
namespace pmr = std::pmr;

// Use stack memory as the buffer
char buf[1024];
pmr::monotonic_buffer_resource res{buf, sizeof(buf)};

pmr::vector<int> v{&res};        // allocates from buf
v.push_back(1); v.push_back(2);
// no heap allocation — buf has the data
```

The `pmr::vector<int>` is a different type from `std::vector<int>` (uses `pmr::polymorphic_allocator<int>`), but it doesn't carry the resource type as a template parameter — it holds a runtime pointer.

### `pmr::monotonic_buffer_resource`

Allocates from a fixed buffer; "deallocates" by doing nothing. Reset to reclaim the whole buffer.

Use case: short-lived allocations (per-request, per-frame). Pay no per-allocation cost; reset frees all at once.

### `pmr::unsynchronized_pool_resource`, `pmr::synchronized_pool_resource`

Pool of fixed-size blocks. Free blocks reused; growable.

### Chaining resources

```cpp
char buf[1024];
pmr::monotonic_buffer_resource fast{buf, sizeof(buf), pmr::new_delete_resource()};
// First allocate from buf; if exhausted, fall back to heap (new_delete_resource).

pmr::vector<int> v{&fast};
```

A common pattern: stack-buffer with heap fallback.

## Alignment

```cpp
alignas(16) char buf[64];        // 16-byte aligned
alignas(std::max_align_t) char buf2[64];

struct alignas(64) CacheLine {   // cache-line aligned
    int data[16];
};
```

Used for:
- Cache-line alignment (avoid false sharing).
- SIMD requirements (aligned loads).
- Hardware buffers.

```cpp
alignof(int);                    // typically 4
alignof(double);                 // typically 8
alignof(std::max_align_t);       // most-aligned scalar
```

## Avoiding dynamic allocation entirely

For embedded / real-time systems where `malloc` is forbidden:

1. **Static storage** for everything:
   ```cpp
   std::array<Widget, MAX_WIDGETS> widgets;
   ```

2. **Stack allocation**:
   ```cpp
   alignas(Widget) char buf[sizeof(Widget) * 10];
   auto* w = new (buf) Widget();
   ```

3. **Pools** (above).

4. **`pmr` with stack buffer** — get STL convenience without heap.

5. **Standard containers, custom allocators that don't go to heap**.

## `new`/`delete` overrides and exceptions

`operator new` throws `std::bad_alloc` on failure. Variants:

```cpp
auto* p = new Widget();              // throws on failure
auto* p = new(std::nothrow) Widget(); // returns nullptr on failure
```

The `nothrow` variant is occasionally useful, especially in embedded contexts where exceptions are off.

## `noexcept` and allocations

Methods that allocate can throw `std::bad_alloc`:

```cpp
void f() noexcept {
    std::vector<int> v;
    v.push_back(1);   // ← can throw bad_alloc; std::terminate
}
```

If `noexcept` matters (e.g., for move ops), be sure the body doesn't allocate (or use `nothrow`).

## Memory leaks and tools

- **`-fsanitize=address` (ASan)** — finds use-after-free, double-free, leaks.
- **`-fsanitize=memory` (MSan)** — uninitialized reads.
- **Valgrind** — slow but thorough.

These tools should be a normal part of CI.

## Common pitfalls

### 1. Raw `new` without smart pointer

```cpp
Widget* w = new Widget();    // ← who owns this?
// ... easy to forget delete or double-delete
```

Always wrap in smart pointer.

### 2. `delete` what was `new[]`'d (or vice versa)

```cpp
int* arr = new int[10];
delete arr;     // ← UB; should be delete[]
```

Don't write either; use `std::vector` / `std::array`.

### 3. Allocating in `noexcept`

```cpp
void cleanup() noexcept {
    std::vector<int> log;       // may throw on push_back
    log.push_back(state);       // ← std::terminate
}
```

### 4. Alignment for SIMD

```cpp
std::vector<float> v(1000);
// Some SIMD intrinsics require 16-byte aligned data
// std::vector's allocator doesn't guarantee alignment greater than alignof(float)

// Fix: aligned allocator
std::vector<float, AlignedAlloc<float, 16>> v;
```

C++17 `std::vector<T>` with `T` having extended alignment works correctly.

### 5. PMR allocator type mismatch

```cpp
pmr::vector<int> v;          // uses default resource (new/delete)
std::vector<int> v2;         // different type — uses std::allocator
v2 = v;                       // compile error — different types
```

Pick one: PMR throughout, or stdlib.

## Quick reference

| Tool | Use |
|---|---|
| `std::make_unique` / `make_shared` | Default allocation |
| `new`/`delete` | Avoid in app code |
| Placement new | Build in pre-allocated memory |
| Object pools | Fast alloc/dealloc for one type |
| PMR (C++17) | STL with runtime-chosen allocator |
| `monotonic_buffer_resource` | Reset-to-reclaim alloc |
| `pool_resource` | Block-pool alloc |
| `alignas(N)` | Align to N bytes |
| Sanitizers | Catch leaks / UB at runtime |

Next: `constexpr` deep dive.
