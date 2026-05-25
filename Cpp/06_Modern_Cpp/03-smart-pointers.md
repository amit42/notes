# 6.3 — Smart Pointers

> Smart pointers replace `new`/`delete` for owning heap memory. Three flavors: `std::unique_ptr` (exclusive ownership), `std::shared_ptr` (reference counting), `std::weak_ptr` (non-owning observer of a `shared_ptr`). For 95% of cases: `unique_ptr` is the right answer.

## Why smart pointers

```cpp
Widget* w = new Widget();
// ... lots of code, possibly with exceptions ...
delete w;
```

Problems:
- Easy to forget `delete`.
- Easy to double-delete if cleanup paths overlap.
- Easy to leak on exception.
- Easy to use-after-free.

Smart pointers fix all of these by tying lifetime to scope (RAII).

## `std::unique_ptr<T>` — exclusive ownership

```cpp
#include <memory>

auto p = std::make_unique<Widget>(arg1, arg2);
p->use();
// p deleted at scope exit; Widget destroyed.
```

Properties:
- Owns the pointer exclusively — non-copyable.
- Moveable.
- Zero overhead vs raw pointer (same size, same dispatch).
- `delete` runs in destructor.

```cpp
std::unique_ptr<Widget> p = std::make_unique<Widget>();
std::unique_ptr<Widget> q = p;             // ← compile error — non-copyable
std::unique_ptr<Widget> r = std::move(p);  // OK — move transfers ownership
// now p is empty; r owns the Widget.
```

### `std::make_unique` (C++14)

```cpp
auto p = std::make_unique<Widget>(a, b, c);
```

Preferred over `std::unique_ptr<Widget>(new Widget(a, b, c))`:
- Cleaner syntax.
- Exception-safe (no chance of leak between `new` and ctor failure).
- Single allocation in some cases.

### Custom deleter

```cpp
auto file_deleter = [](FILE* fp) { if (fp) std::fclose(fp); };
std::unique_ptr<FILE, decltype(file_deleter)> fp{std::fopen("data.txt", "r"), file_deleter};
```

The deleter type is part of the `unique_ptr` type. For function pointers / classes, you can specify the type directly.

Custom deleters let `unique_ptr` manage any resource, not just heap memory.

### Array form

```cpp
std::unique_ptr<int[]> arr{new int[10]};
arr[5] = 0;
```

But for arrays, **prefer `std::vector`**.

### `release()` and `reset()`

```cpp
auto p = std::make_unique<Widget>();
Widget* raw = p.release();         // releases ownership; returns raw pointer; p is now empty
delete raw;                        // you're responsible for deletion now

p.reset(new Widget());             // replaces the managed object; old one deleted
p.reset();                         // deletes the managed object; p is empty
```

### `unique_ptr` as a function parameter / return

```cpp
std::unique_ptr<Widget> create();           // return — gives up ownership
void take(std::unique_ptr<Widget> w);       // by value — takes ownership
void borrow(const Widget& w);               // by ref — doesn't take ownership
void use_through(Widget* w);                // by pointer — observer, optionally nullable
```

**Idiom**: pass `unique_ptr` **by value** to transfer ownership; otherwise pass the **wrapped object** (or pointer to it).

## `std::shared_ptr<T>` — reference counting

```cpp
auto p = std::make_shared<Widget>(args...);
auto q = p;                  // both share ownership; ref count = 2
{
    auto r = p;              // ref count = 3
}                            // ref count = 2
// p, q go out of scope eventually; ref count → 0; Widget destroyed
```

Properties:
- **Shared** ownership — destruction when last `shared_ptr` releases.
- Has a **control block** with ref count.
- Larger than raw pointer (2x usually — pointer + control block).
- Copy is cheap (atomic increment); destroy is cheap (atomic decrement).

### `std::make_shared` (C++11)

```cpp
auto p = std::make_shared<Widget>(args...);
```

vs `std::shared_ptr<Widget>(new Widget(args...))`:
- Single allocation (object + control block together).
- Exception-safe.

**Caveat**: with `make_shared`, the object's memory isn't freed until the last `shared_ptr` AND the last `weak_ptr` are gone. If you have long-lived `weak_ptr`s, this can keep memory around longer than expected.

### When to use `shared_ptr`

- Ownership genuinely shared (e.g., graph nodes referenced from multiple sides).
- Lifetime depends on multiple references.
- Plugin systems where ownership boundaries are unclear.

**Don't reach for `shared_ptr` by default.** It's heavier than `unique_ptr` and the shared ownership often signals unclear design.

### Reference counting cost

```cpp
auto p1 = std::make_shared<Widget>();
auto p2 = p1;                    // atomic ref-count increment — not free
p2.reset();                      // atomic decrement — not free
```

In tight loops or hot paths, atomic operations can be measurable. Profile.

## `std::weak_ptr<T>` — non-owning observer

```cpp
auto p = std::make_shared<Widget>();
std::weak_ptr<Widget> w = p;       // observes; doesn't extend lifetime

if (auto locked = w.lock()) {       // promotes to shared_ptr if still alive
    locked->use();
} else {
    // Widget has been destroyed
}
```

Use cases:
- **Caches**: don't keep things alive just because the cache references them.
- **Cycles**: break circular `shared_ptr` references.
- **Observer**: refer to an object without keeping it alive.

### Breaking cycles

```cpp
class Parent;
class Child;

class Parent {
    std::shared_ptr<Child> child_;
};
class Child {
    std::shared_ptr<Parent> parent_;     // ← cycle! never destroyed
};

// Fix: one direction is weak.
class Child {
    std::weak_ptr<Parent> parent_;
};
```

## Raw pointers in modern C++

Raw pointers (`T*`) still have a role:
- **Non-owning, possibly-null observation**.
- **Iterators in some contexts** (`vector::data()`).
- **C interop**.

**They should NOT mean owning.** If a raw pointer owns, you have a bug waiting to happen — use a smart pointer.

```cpp
void process(const Widget*);            // non-owning observer (can be null)
void process(const Widget&);            // non-owning, non-null
void process(std::unique_ptr<Widget>);  // takes ownership
```

## `enable_shared_from_this`

When a class needs to hand out a `shared_ptr` to itself:

```cpp
class Worker : public std::enable_shared_from_this<Worker> {
public:
    std::shared_ptr<Worker> get_ref() {
        return shared_from_this();    // returns shared_ptr to *this, sharing the same control block
    }
};

auto w = std::make_shared<Worker>();
auto ref = w->get_ref();   // both point to the same Worker, same control block
```

Without `enable_shared_from_this`, `std::shared_ptr<Worker>(this)` creates a **second** control block — double-free disaster.

**Constraint**: only works when the object is **already owned by a `shared_ptr`**. Don't call `shared_from_this()` from a constructor.

## Aliasing constructor

A `shared_ptr` that shares the control block of another but points to a different object:

```cpp
struct Owner { Widget w; };
auto o = std::make_shared<Owner>();
std::shared_ptr<Widget> w_alias(o, &o->w);   // shares Owner's control block, points to w
```

Used rarely; for letting a `shared_ptr<Widget>` keep an `Owner` alive.

## Pitfalls

### 1. `shared_ptr` cycles

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> prev;     // ← cycle
};
```

Never destroyed. Use `weak_ptr` for one direction.

### 2. Mixing raw and smart for the same object

```cpp
Widget* raw = new Widget();
std::unique_ptr<Widget> p1{raw};
std::unique_ptr<Widget> p2{raw};   // ← TWO unique_ptrs to the same object — double-free
```

Once an object is managed, don't construct other owners from the raw pointer.

### 3. `std::unique_ptr` parameter via `T*`

```cpp
void take(std::unique_ptr<Widget> w);
Widget* raw = some_other_owner();
take(std::unique_ptr<Widget>(raw));   // ← double-ownership
```

Be careful constructing `unique_ptr` from raw pointers.

### 4. Forgetting `make_unique` / `make_shared` for `new`

```cpp
process(std::shared_ptr<Widget>(new Widget()), risky_call());
```

If `risky_call()` throws between `new` and `shared_ptr` construction, the Widget leaks. `make_shared` is exception-safe:

```cpp
process(std::make_shared<Widget>(), risky_call());
```

### 5. Calling `shared_from_this()` in a constructor

```cpp
class Worker : public std::enable_shared_from_this<Worker> {
public:
    Worker() {
        auto self = shared_from_this();   // ← UB — no shared_ptr exists yet
    }
};
```

Only call from methods, after the object is already managed.

## Quick reference

| Pointer | Ownership | Copy | Use |
|---|---|---|---|
| `T*` | None | Trivial | Non-owning observer, possibly null |
| `T&` | None | N/A (just reference) | Non-owning, non-null |
| `std::unique_ptr<T>` | Exclusive | Move-only | Default heap-allocation owner |
| `std::shared_ptr<T>` | Shared | Copy + atomic ref count | Shared ownership |
| `std::weak_ptr<T>` | None | Cheap copy | Observer of shared_ptr; breaks cycles |

**Decision tree**:
- Need a heap object? → `make_unique`.
- Need shared ownership? → `make_shared`.
- Need to observe shared without owning? → `weak_ptr`.
- Need to take a raw resource? → `unique_ptr` with custom deleter.
- Need C interop? → raw pointer at the boundary; wrap as soon as you cross it.

Next: C++17 highlights.
