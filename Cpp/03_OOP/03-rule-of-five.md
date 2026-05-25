# 3.3 — The Rule of Five (and Zero)

> Every class implicitly has five "special members": destructor, copy ctor, copy assign, move ctor, move assign. They control how the object is cleaned up, copied, and moved. The **Rule of Five** says: if you need to write any one of them, you probably need all five. The **Rule of Zero** says: if you can rely on compiler-generated versions of all five, do so.

## The five special members

```cpp
class T {
public:
    ~T();                       // 1. destructor
    T(const T&);                // 2. copy constructor
    T& operator=(const T&);     // 3. copy assignment
    T(T&&) noexcept;            // 4. move constructor
    T& operator=(T&&) noexcept; // 5. move assignment
};
```

Plus the default constructor (sometimes called the "rule of six" when included).

The compiler generates each automatically unless you do something that suppresses it.

## What the compiler generates

| You declare | Compiler suppresses |
|---|---|
| Any constructor | Default constructor |
| Destructor | Move ctor and move assign |
| Copy ctor | Move ctor and move assign |
| Copy assign | Move ctor and move assign |
| Move ctor or move assign | Copy ctor and copy assign (now deleted) |

Default-generated implementations:
- Destructor: empty (members destroyed in reverse declaration order).
- Copy ctor / assign: memberwise copy.
- Move ctor / assign: memberwise move.

## When the defaults are fine — Rule of Zero

For most classes, the compiler-generated versions are correct. Examples:

```cpp
class UserData {
    std::string name_;
    std::vector<int> scores_;
    std::unique_ptr<Connection> conn_;
public:
    UserData(std::string n) : name_(std::move(n)) {}
    // No copy/move/destructor needed:
    //   destructor: empty (members handle themselves)
    //   copy: deleted (unique_ptr is non-copyable)
    //   move: defaulted, works correctly
};
```

If every member is RAII-managed and the default behavior is correct, **don't write the five**. The compiler does it right.

This is the **rule of zero**. **Aim for it**. Most application classes can.

## When you need the Rule of Five — owning a raw resource

```cpp
class Buffer {
    int* data_;
    size_t size_;
public:
    Buffer(size_t n) : data_(new int[n]), size_(n) {}
    
    ~Buffer() { delete[] data_; }
    
    Buffer(const Buffer& other) : data_(new int[other.size_]), size_(other.size_) {
        std::copy(other.data_, other.data_ + size_, data_);
    }
    
    Buffer& operator=(const Buffer& other) {
        if (this == &other) return *this;
        delete[] data_;
        data_ = new int[other.size_];
        size_ = other.size_;
        std::copy(other.data_, other.data_ + size_, data_);
        return *this;
    }
    
    Buffer(Buffer&& other) noexcept : data_(other.data_), size_(other.size_) {
        other.data_ = nullptr;
        other.size_ = 0;
    }
    
    Buffer& operator=(Buffer&& other) noexcept {
        if (this == &other) return *this;
        delete[] data_;
        data_ = other.data_;
        size_ = other.size_;
        other.data_ = nullptr;
        other.size_ = 0;
        return *this;
    }
};
```

That's a lot of code. **Each one is easy to get wrong.** And in modern C++, you almost never need to write this — `std::vector<int>` does it all for you:

```cpp
class Buffer {
    std::vector<int> data_;
public:
    explicit Buffer(size_t n) : data_(n) {}
    // no special members written — rule of zero
};
```

## Copy-and-swap idiom

When you do need to write copy assignment, the copy-and-swap idiom handles self-assignment and exception safety cleanly:

```cpp
class Buffer {
    int* data_;
    size_t size_;
    
    void swap(Buffer& other) noexcept {
        using std::swap;
        swap(data_, other.data_);
        swap(size_, other.size_);
    }
    
public:
    Buffer& operator=(Buffer other) {     // takes by VALUE — copy happens at call site
        swap(other);
        return *this;
    }
    // ... copy ctor, dtor, etc.
};
```

The trick: `operator=` takes by **value**. The copy happens in the parameter. Then `swap` is `noexcept`. If the copy throws, `*this` is untouched. Self-assignment-safe automatically.

C++11 added move semantics, making copy-and-swap less necessary — but it remains a clean idiom when applicable.

## Move semantics — the core idea

A **move** transfers ownership cheaply:

```cpp
std::string a = "hello world";
std::string b = std::move(a);   // a's buffer is now b's; a is empty
```

The move ctor steals the resource; the moved-from object is in a "valid but unspecified" state.

### `noexcept` on move

Move operations should be `noexcept` whenever possible:

```cpp
Buffer(Buffer&& other) noexcept : data_(other.data_), size_(other.size_) {
    other.data_ = nullptr;
    other.size_ = 0;
}
```

Why: `std::vector<Buffer>` will move elements on reallocation **only if** the move is `noexcept`. Otherwise it copies. For owning types, the move is essentially a pointer transfer — should never throw.

### Moved-from objects

After moving from an object, you can:
- Destroy it.
- Assign to it (giving it a new state).

You generally **cannot**:
- Use its current value (it's "unspecified").

```cpp
std::string a = "hello";
std::string b = std::move(a);
std::cout << a;            // unspecified — could be empty, could be the string. Don't rely.
a = "world";               // OK — reassigning is fine
```

For STL types, moved-from objects are usually empty, but that's not guaranteed by the standard.

## `=default` and `=delete`

```cpp
class T {
public:
    T() = default;                          // explicitly use compiler-generated
    T(const T&) = delete;                   // ban copy
    T(T&&) = default;                       // allow move
    ~T() = default;
};
```

Use `=default` to:
- Document intent (I want the default; I'm being explicit).
- Bring back a special member the compiler suppressed.

Use `=delete` to:
- Ban copying (e.g., for handles).
- Forbid specific overloads.

## The non-copyable, movable pattern

A common pattern for unique-owner types:

```cpp
class FileHandle {
    FILE* fp_;
public:
    explicit FileHandle(const char* path) : fp_(std::fopen(path, "r")) {}
    ~FileHandle() { if (fp_) std::fclose(fp_); }
    
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
    
    FileHandle(FileHandle&& other) noexcept : fp_(other.fp_) { other.fp_ = nullptr; }
    FileHandle& operator=(FileHandle&& other) noexcept {
        if (this != &other) {
            if (fp_) std::fclose(fp_);
            fp_ = other.fp_;
            other.fp_ = nullptr;
        }
        return *this;
    }
};
```

Or simpler — wrap in `unique_ptr` with a custom deleter:

```cpp
struct FileDeleter { void operator()(FILE* fp) const { if (fp) std::fclose(fp); } };
using FileHandle = std::unique_ptr<FILE, FileDeleter>;

FileHandle fh{std::fopen("data.txt", "r")};
// auto-closes on destruction; non-copyable; movable
```

## The non-movable, non-copyable pattern

For singletons or types that absolutely must not be copied or moved:

```cpp
class Mutex {
public:
    Mutex(const Mutex&) = delete;
    Mutex(Mutex&&) = delete;
    Mutex& operator=(const Mutex&) = delete;
    Mutex& operator=(Mutex&&) = delete;
};
```

`std::mutex`, `std::condition_variable`, etc., are like this.

## Self-assignment check

When writing copy-assign manually, handle self-assignment:

```cpp
T& operator=(const T& other) {
    if (this == &other) return *this;
    // ... assign ...
    return *this;
}
```

Otherwise: `a = a` may corrupt `a` (if you delete `a`'s buffer then try to copy from it).

Move-assignment also needs it (a `std::move(a) = a` style call shouldn't crash).

Copy-and-swap eliminates this concern.

## Compiler-generated equality, hashing, etc.

C++20 adds default `<=>` for structures:

```cpp
struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;
};

// Now you can use ==, !=, <, <=, >, >= on Point
```

No more writing comparisons by hand for simple aggregates.

For hashing, you still need to specialize `std::hash` yourself (chapter 2.4).

## When move is the same as copy

For trivially-copyable types (built-ins, plain structs of built-ins), move and copy are the same operation:

```cpp
struct Point { int x, y; };
Point p1{3, 4};
Point p2 = std::move(p1);     // same as copy — no benefit
```

The compiler still generates both; `std::move` is just a static cast. No harm.

## Common pitfalls

### 1. Forgetting `noexcept` on move

```cpp
class T {
public:
    T(T&&) { /* ... */ }       // not noexcept
};
```

Result: `std::vector<T>` falls back to copy on reallocation. Performance regression.

### 2. Move that leaves the source in invalid state

```cpp
T(T&& other) : data_(other.data_) {}    // ← forgot to null out other.data_
// later, other's destructor double-frees data_
```

Always null/reset the source after moving.

### 3. Throwing destructor

```cpp
~T() { send_metric(); }       // can throw
```

If a destructor throws during stack unwinding (already unwinding from another exception), `std::terminate`. Always `noexcept` destructors. Default destructors are `noexcept` automatically.

### 4. Using moved-from objects

```cpp
auto v = std::move(other);
other.size();             // unspecified
```

Treat moved-from as opaque. Re-assign before reading.

### 5. Rule-of-five but skipping move

```cpp
class T {
public:
    T(const T&);
    T& operator=(const T&);
    ~T();
    // forgot move — compiler suppresses move since we declared dtor
    // Performance: every copy is full copy, no opportunity to move
};
```

Either default the move operations, or explicitly delete them — but be deliberate.

## Best practice: rule of three flavors

In modern C++, classes generally fall into three buckets:

1. **Rule of zero** (default everything): the typical class.
2. **Non-copyable, movable** (delete copy, default/customize move): unique-owner resources.
3. **Non-copyable, non-movable** (delete both): mutex-like primitives.

Plain old "rule of five" (full custom implementations) is rare — usually means you're writing a smart-pointer-like or container-like primitive.

## Summary

| Class kind | Action |
|---|---|
| Application-level (members are RAII types) | **Rule of zero** — write nothing |
| Owns one raw resource | Wrap in smart pointer with deleter, or rule-of-five with `noexcept` move |
| Mutex-like (no copy, no move) | Delete all four; only default ctor and dtor |
| C++20 aggregate | `auto operator<=>(...) = default;` for free comparisons |
| Custom assignment | Copy-and-swap idiom for safety |

Next: inheritance.
