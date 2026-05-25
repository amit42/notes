# 1.5 — The Build Model: Compilation Units, Headers, Linkage, ODR

> C++ inherits a build model from C that's strange compared to most modern languages. Every `.cpp` file is compiled separately (a "translation unit"); a linker then stitches them together. Headers are copy-paste mechanisms, not modules. The **One Definition Rule** governs what can appear where. This chapter explains the moving parts so you can debug link errors and avoid surprises.

## The compilation flow

```
   foo.cpp ──┐
             │── preprocessor ── compiler ── foo.o
   foo.h ──┘                                   │
                                               │
   bar.cpp ──┐                                 │
             │── preprocessor ── compiler ── bar.o ── linker ── executable
   bar.h ──┘                                                       
                                                                  
              (also: libstdc++.a, libc.a, etc.)                   
```

Each `.cpp` file is one **translation unit**. The compiler sees the `.cpp` plus everything `#include`'d.

## Headers and the preprocessor

`#include "foo.h"` literally **copies and pastes** the contents of `foo.h` into the current file before compilation:

```cpp
// foo.h
int square(int x) { return x * x; }

// main.cpp
#include "foo.h"
int main() { return square(5); }
```

If two `.cpp` files include `foo.h`, each gets its own copy of `square`. At link time, the linker sees two definitions of `square` — and errors with "multiple definition."

### Fix 1: declare in header, define in .cpp

```cpp
// foo.h
int square(int x);            // declaration only

// foo.cpp
int square(int x) { return x * x; }   // one definition

// main.cpp
#include "foo.h"
int main() { return square(5); }
```

Now only `foo.cpp` provides the definition. Linker is happy.

### Fix 2: `inline`

`inline` tells the compiler "multiple definitions allowed across translation units; pick one":

```cpp
// foo.h
inline int square(int x) { return x * x; }
```

Now you can include `foo.h` from many `.cpp` files; the linker dedupes. The `inline` doesn't actually mean "inline the function" anymore — that's an optimization hint the compiler ignores. It's the deduplication that matters.

**Templates and `constexpr` functions are implicitly `inline`**, which is why you can define them in headers.

### Header guards

To prevent multiple inclusion *within a single translation unit*:

```cpp
// foo.h
#ifndef MYPROJECT_FOO_H_
#define MYPROJECT_FOO_H_

// ... contents ...

#endif
```

Or, on most compilers:

```cpp
#pragma once
```

`#pragma once` is not standard but universally supported. Most projects use it.

## The One Definition Rule (ODR)

The fundamental rule:

> **Every entity (function, variable, class, template) used in a program must have exactly one definition** — across all translation units.

Exceptions:
- Declarations can be repeated.
- `inline` entities may have multiple identical definitions across translation units.
- Templates are by-definition inline (one definition per *instantiation*).
- Type definitions (`class`, `struct`, `enum`) may have one definition *per translation unit* if all definitions are identical.

**Violating ODR is undefined behavior**. The linker catches some violations; many slip through and cause runtime bugs.

## Linkage

Each name in C++ has a **linkage**: how widely it's visible.

| Linkage | Meaning |
|---|---|
| **External** | Visible across translation units (the default for non-`static` non-`const` globals and functions) |
| **Internal** | Visible only within the current translation unit (`static` globals, anonymous-namespace contents, `const` globals in C++) |
| **None** | Function-local variables; not visible to the linker |

### External linkage (default)

```cpp
// foo.cpp
int counter = 0;          // external linkage — visible to linker
void increment();         // external — declaration

// bar.cpp
extern int counter;       // external — declaration
void increment() {        // external — definition
    ++counter;
}
```

### Internal linkage (`static` at file scope)

```cpp
// foo.cpp
static int counter = 0;   // internal — only foo.cpp sees this
static void helper() {}   // internal
```

`bar.cpp` can have its own `counter` without conflict; each is private to its TU.

### Anonymous namespace — preferred over `static`

```cpp
// foo.cpp
namespace {
    int counter = 0;       // internal — same effect as static
    void helper() {}
}
```

Modern C++ prefers anonymous namespaces because:
- Works for types (which `static` doesn't).
- Less ambiguous (the keyword `static` does several different things).

## extern "C"

For C interop:

```cpp
extern "C" {
    #include <some_c_header.h>
}

extern "C" void exported_for_c_callers();
```

Tells the compiler to use C's name-mangling (or lack thereof) for these declarations. Necessary for:
- Calling C library functions from C++.
- Exporting C++ functions to be called from C / other languages / dlopen.

## The build model in detail

Compiling `foo.cpp`:

1. **Preprocessor** runs first.
   - Resolves `#include` (copy-paste headers).
   - Expands `#define` macros.
   - Strips comments.
   - Resolves `#if`/`#ifdef` conditionals.
   - Output: a single big `.i` file with all the source visible.

2. **Compiler** runs second.
   - Parses the `.i` into an AST.
   - Type-checks.
   - Generates assembly / object code.
   - Output: `foo.o` (object file).

3. **Linker** runs after all `.cpp` → `.o` are built.
   - Resolves symbols across object files.
   - Pulls in libraries (`.a` static, `.so`/`.dll` shared).
   - Output: an executable or library.

Errors at each stage look different:
- Preprocessor: missing include, unbalanced `#if`.
- Compiler: type errors, syntax errors.
- Linker: "undefined reference," "multiple definition."

## Common link errors

### "undefined reference to X"

The compiler saw a declaration of `X` but no `.o` file provided a definition.

Causes:
- Forgot to compile/link the `.cpp` containing the definition.
- Mismatched signatures (the declaration and definition aren't ABI-compatible).
- Missing library on the link line.
- C/C++ mismatch — forgot `extern "C"` somewhere.

### "multiple definition of X"

Two `.o` files each define `X`.

Causes:
- Defined a function in a header (without `inline`).
- Defined a global in a header.
- Both `.cpp` files `#include` a header that defines a function.

Fix: put definition in `.cpp`, or mark `inline`, or move into an anonymous namespace.

### Static initialization order fiasco

```cpp
// foo.cpp
const std::string greeting = "hello";

// bar.cpp
extern const std::string greeting;
const std::string banner = "*** " + greeting + " ***";   // ← may run before greeting is initialized!
```

Globals across TUs have **undefined initialization order**. If one global depends on another in a different TU, you can crash before `main` runs.

Solutions:
- Avoid cross-TU global dependencies. Globals should be self-contained or use the **Construct on First Use** idiom:
  ```cpp
  const std::string& greeting() {
      static const std::string g = "hello";
      return g;
  }
  ```
- `constinit` (C++20) — compile-time initialization, no order issues.

## `inline` in detail

C++17 added `inline variables`:

```cpp
// header.h
inline int counter = 0;        // C++17 — OK in header, one across TUs
```

Before C++17, you had to declare in header and define in one TU. C++17 made it a one-liner.

Also: `inline` for member functions defined inside the class — they're implicitly inline.

```cpp
class Foo {
public:
    int get() const { return x; }   // implicitly inline
};
```

## Translation units and templates

Templates have a quirky relationship with the build model. A template is a **recipe**, not code. The compiler generates code (an **instantiation**) when the template is used with specific types.

For the compiler to instantiate a template, it must see the **definition**, not just a declaration. Therefore:

```cpp
// Usually: full definition in the header
// my_template.h
template <typename T>
T identity(T x) { return x; }
```

This is why heavy template libraries (Eigen, Boost) are header-only — there's nothing to compile separately. Trade-off: compile times balloon.

### Explicit instantiation

You can force instantiation in one TU and declare it as available elsewhere:

```cpp
// my_template.h
template <typename T> T identity(T x);

// my_template.cpp
template <typename T> T identity(T x) { return x; }
template int identity<int>(int);          // explicit instantiation
template double identity<double>(double); // explicit instantiation

// caller.cpp
extern template int identity<int>(int);   // tell compiler: don't instantiate
```

Reduces compile time when many TUs use the same instantiations.

## Modules (C++20)

The future. Modules replace headers entirely:

```cpp
// my_module.cppm  (module interface unit)
export module my_module;
export int square(int x) { return x * x; }

// caller.cpp
import my_module;
int main() { return square(5); }
```

Benefits over headers:
- No textual inclusion — compiler caches parsed modules.
- No macro pollution.
- No ODR issues.
- Faster compilation.
- Cleaner symbol visibility (`export` is explicit).

**Reality**: as of 2026, module support is still uneven across compilers and build systems. Adopt incrementally; mostly stick to headers for portability today.

## Practical build hygiene

A few rules:

1. **Header per .cpp, with the same base name** — `Foo.h` + `Foo.cpp`. Easy to navigate.
2. **One class per file** — easier reviews, easier moves.
3. **Forward declarations** — when a header only needs to know a type's name (e.g., for pointers/references), forward-declare instead of including the full header:
   ```cpp
   class Widget;   // forward declaration
   void process(Widget* w);   // OK — only needs Widget's name
   ```
   Saves include-time costs.
4. **Header guards or `#pragma once`** on every header.
5. **No `using namespace std;`** in headers — pollutes every TU that includes them.
6. **Minimize header dependencies** — heavy include chains slow compilation dramatically.
7. **Definitions of templates and `inline` functions stay in headers**.
8. **Use compile-firewalls** (PIMPL idiom) to reduce recompilation when implementation changes — covered briefly in chapter 3.

## Quick reference

| Construct | Where it lives |
|---|---|
| Class declaration | header |
| Class member function definition | usually `.cpp`; in header if `inline` or small |
| Template definition | header |
| Free function declaration | header |
| Free function definition | `.cpp` (or header if `inline`) |
| Global variable declaration | header (with `extern`) |
| Global variable definition | one `.cpp` |
| `inline` variable (C++17) | header |
| Type alias (`using`) | header |
| `constexpr` function | header (implicitly inline) |
| Anonymous-namespace stuff | `.cpp` only |

End of Chapter 1. Next: Functions and Lambdas.
