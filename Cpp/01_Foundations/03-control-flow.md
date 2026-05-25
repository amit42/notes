# 1.3 — Control Flow and Expressions

> Most of C++ control flow mirrors C. A few additions matter: range-for, structured bindings, `if`/`switch` with init, and `if constexpr`. Use modern forms; they're safer and clearer.

## if / else

Standard:

```cpp
if (x > 0) {
    do_a();
} else if (x < 0) {
    do_b();
} else {
    do_c();
}
```

### C++17: `if` with init

```cpp
if (auto it = m.find(key); it != m.end()) {
    use(it->second);
}
```

The variable `it` is scoped to the `if` and any `else` branch. Cleaner than declaring above and checking inside.

### `if constexpr` (C++17)

Compile-time branch — eliminated entirely if not taken. Used in templates:

```cpp
template <typename T>
auto describe(T x) {
    if constexpr (std::is_integral_v<T>) {
        return "integer";
    } else if constexpr (std::is_floating_point_v<T>) {
        return "float";
    } else {
        return "other";
    }
}
```

The non-taken branches don't need to compile for `T` — they can refer to type-specific operations.

## switch

```cpp
switch (color) {
    case Red:   handle_red();   break;
    case Green: handle_green(); break;
    case Blue:  handle_blue();  break;
    default:    handle_other();
}
```

Forgetting `break` causes **fall-through** — usually a bug. C++17 added `[[fallthrough]]` to mark deliberate fall-through:

```cpp
case 1:
    do_a();
    [[fallthrough]];  // intentional, suppresses warning
case 2:
    do_b();
    break;
```

### `switch` with init (C++17)

```cpp
switch (auto v = compute(); v) {
    case 0:  /* ... */; break;
    default: /* ... */;
}
```

## Loops

### for

```cpp
for (int i = 0; i < n; ++i) { /* ... */ }
```

Pre-increment (`++i`) vs post-increment (`i++`): for built-in types, the compiler optimizes both to the same. For class types (iterators), pre-increment can be cheaper. **Default to `++i`.**

### Range-for (C++11)

```cpp
for (const auto& x : container) { /* read */ }
for (auto& x : container)       { /* modify */ }
for (auto x : container)        { /* copy — rare; for small types */ }
```

Range-for works on:
- Any STL container.
- C-style arrays (with size in the type).
- `std::string`, `std::string_view`.
- `std::initializer_list`.
- Anything with `begin()` and `end()` (including ranges in C++20).

### while / do-while

```cpp
while (cond) { /* body */ }      // may run 0 times
do { /* body */ } while (cond);  // runs at least once
```

`do-while` is unusual; most uses can be rewritten as `while`.

## break, continue, return

- `break` exits the innermost loop / switch.
- `continue` jumps to the next iteration.
- `return` exits the function.

**No labeled break in C++**. To break out of nested loops, refactor into a function with `return`, or use a flag:

```cpp
// Refactor:
[] {
    for (...) {
        for (...) {
            if (done) return;
        }
    }
}();

// Or named-loop trick (less clear):
done: ;
for (...) {
    for (...) {
        if (cond) goto done;
    }
}
```

`goto` is allowed but rarely justified.

## Structured bindings (C++17)

Decompose tuples/pairs/structs at the binding site:

```cpp
std::map<std::string, int> m = {{"a", 1}, {"b", 2}};
for (const auto& [key, value] : m) {
    std::cout << key << " → " << value << "\n";
}

// On a tuple
auto [x, y, z] = std::tuple{1, 2.0, "three"};

// On a struct
struct Point { int x, y; };
Point p{3, 4};
auto [px, py] = p;
```

**Massively improves readability** for paired/grouped data. Default to structured bindings whenever destructuring.

## Expressions and operators

### Operator precedence (the most-asked subset)

| Tier (high → low) | Operators |
|---|---|
| 1 | `::` |
| 2 | `.`, `->`, `[]`, `()` (call) |
| 3 | unary `++` `--`, `!`, `~`, `-`, `&`, `*`, `(cast)`, `sizeof`, `new`, `delete` |
| 4 | `.*`, `->*` |
| 5 | `*`, `/`, `%` |
| 6 | `+`, `-` |
| 7 | `<<`, `>>` |
| 8 | `<`, `<=`, `>`, `>=` |
| 9 | `==`, `!=` |
| ... | ... |
| ... | `=`, `+=`, etc. |
| Last | `,` |

When unsure, **add parentheses**. Better to over-parenthesize than to have a precedence bug.

### Short-circuit evaluation

```cpp
if (p != nullptr && p->valid()) { /* safe */ }
//                ^^ short-circuits if left is false
```

`&&` and `||` short-circuit. Use this to guard against null derefs, out-of-bounds, etc.

### Comma operator

```cpp
int x = (a, b, c);   // evaluates a, b, c left-to-right; result is c
```

Rarely useful in modern C++. Often a typo for `,` in function args.

### Three-way comparison (C++20)

```cpp
auto cmp = a <=> b;  // returns std::strong_ordering / weak_ordering / partial_ordering
if (cmp < 0)  /* a < b */;
if (cmp == 0) /* a == b */;
if (cmp > 0)  /* a > b */;
```

Lets you define one operator that gives you all six (`<`, `<=`, `>`, `>=`, `==`, `!=`):

```cpp
struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;
};
// Now you can use <, <=, ==, !=, >, >= on Point.
```

## Conditional (ternary) operator

```cpp
auto x = (cond) ? value_if_true : value_if_false;
```

Used for assignment cases. Prefer to multi-line `if` when both expressions are simple:

```cpp
// Good
auto pluralize = (n == 1) ? "item" : "items";

// Bad — overlong ternary
auto result = complex_call_with_many_args(...) ? handle_thing(...) : recover_from_error(...);
```

For complex branches, just write `if`.

## Assignment vs initialization

Subtle but important:

```cpp
T x;
x = expr;     // assignment — calls operator=
T x = expr;   // initialization — calls copy-ctor (or converting ctor)
T x(expr);    // direct-init — calls T(expr)
T x{expr};    // direct-list-init
```

Initialization happens once when the object is created. Assignment happens every time you re-assign. They invoke different functions.

## Compound assignment

```cpp
a += b;   // a = a + b   (but evaluates a only once)
a -= b;
a *= b;
a /= b;
a %= b;
a &= b;
a |= b;
a ^= b;
a <<= b;
a >>= b;
```

For class types, `+=` etc. can be more efficient than the corresponding binary op (no temporary). For built-ins, the compiler makes them equivalent.

## sizeof, alignof

```cpp
sizeof(int)              // typically 4 — size in bytes
sizeof(std::string)      // implementation-defined; commonly 24-32

alignof(int)             // alignment requirement — typically 4
alignof(double)          // typically 8

// sizeof works on objects too:
int x;
sizeof(x);               // same as sizeof(int)

// sizeof an array gives total bytes:
int arr[10];
sizeof(arr);             // 40 (10 * sizeof(int))
sizeof(arr) / sizeof(arr[0]);  // 10 — get count
```

**Caveat**: arrays-decay-to-pointers means `sizeof` inside a function that takes `int arr[]` gives `sizeof(int*)`, not the array size.

## Expression noexcept-ness (C++11)

```cpp
auto x = noexcept(throw_or_not());  // bool — compile-time check
```

Used in templates to write code that's noexcept iff its arguments are. Detailed in chapter 10.1.

## Common pitfalls

### 1. Assignment in condition

```cpp
if (x = 5) { }       // ← assigns 5 to x, then tests; almost always a typo
if (x == 5) { }      // intended
```

Some compilers warn for unparen'd assignment in conditions. Enable warnings.

### 2. Off-by-one in loops

```cpp
for (int i = 0; i <= v.size(); ++i) { v[i] = 0; }  // ← off by one, UB
//                ^^
for (int i = 0; i < v.size(); ++i)  { v[i] = 0; }  // correct
```

Range-for avoids this entirely:
```cpp
for (auto& x : v) x = 0;
```

### 3. `for (auto x : v)` over a vector of expensive types

```cpp
std::vector<std::string> v = /* ... */;
for (auto x : v) { /* uses x */ }       // ← copies each string!
for (const auto& x : v) { /* uses x */ } // ← no copy
```

Default to `const auto&` for range-for; promote to `auto` (copy) only when you specifically need it.

### 4. Comparing signed and unsigned

```cpp
size_t n = v.size();
for (int i = 0; i < n; ++i) { }    // ← warning: signed-unsigned comparison
```

Either match types (`size_t i`) or use range-for / iterators / `std::ssize` (C++20 — returns signed size).

### 5. `switch` without `break`

```cpp
case 1:
    do_a();         // ← falls through to case 2 — bug or intentional?
case 2:
    do_b();
    break;
```

Use `[[fallthrough]]` to mark deliberate fall-through; otherwise expect a warning.

## Summary

| Construct | Use for |
|---|---|
| `if` with init (C++17) | Scoped temporary in condition |
| `if constexpr` (C++17) | Compile-time branching in templates |
| Range-for (C++11) | Iterating containers — the default |
| Structured bindings (C++17) | Destructuring pairs / tuples / structs |
| `<=>` (C++20) | One-line definition of all six comparisons |
| `[[fallthrough]]` (C++17) | Mark deliberate switch fall-through |
| `std::ssize` (C++20) | Signed size to avoid signed/unsigned mismatch |

Next: `const` and `constexpr`.
