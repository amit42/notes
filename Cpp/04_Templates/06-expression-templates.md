# 4.6 — Expression Templates

> Expression templates encode an expression as a compile-time tree of proxy types so it can be evaluated **lazily, in a single fused loop, with zero intermediate allocations**. They're the technique behind Eigen, xtensor, Blaze, and the numerical guts of every serious C++ linear-algebra library. They are also one of the highest-complexity template techniques in the language — write them once, use them forever, but think hard before introducing them to your codebase.

## The problem

A natural-feeling vector arithmetic class looks like this:

```cpp
template <typename T>
class Vec {
    std::vector<T> data_;
public:
    Vec(std::size_t n) : data_(n) {}
    T  operator[](std::size_t i) const { return data_[i]; }
    T& operator[](std::size_t i)       { return data_[i]; }
    std::size_t size() const           { return data_.size(); }
};

template <typename T>
Vec<T> operator+(const Vec<T>& a, const Vec<T>& b) {
    Vec<T> r(a.size());
    for (std::size_t i = 0; i < a.size(); ++i) r[i] = a[i] + b[i];
    return r;
}
template <typename T>
Vec<T> operator*(const Vec<T>& a, const Vec<T>& b) {
    Vec<T> r(a.size());
    for (std::size_t i = 0; i < a.size(); ++i) r[i] = a[i] * b[i];
    return r;
}
```

Now write:

```cpp
Vec<double> result = x + x + y * y;
```

What happens?

```
1. tmp1 = y * y           // allocate Vec, n multiplies
2. tmp2 = x + x           // allocate Vec, n adds
3. tmp3 = tmp2 + tmp1     // allocate Vec, n adds
4. result = tmp3          // copy
```

**Three allocations** of size `n`, **three full passes** over the data. For a vector of size 10⁶, that's 24 MB of `double` traffic where 8 MB would suffice. The compiler **cannot** fuse these because `operator+` returns a `Vec` — it doesn't know you're going to compose it with another `+`.

This is the fundamental cost of natural-syntax overloaded operators on container-like types.

## The solution: lazy expression objects

Instead of `operator+` returning a `Vec`, have it return a **proxy** that represents "the addition" — not the result:

```cpp
template <typename L, typename R>
class AddExpr {
    const L& lhs_;
    const R& rhs_;
public:
    AddExpr(const L& l, const R& r) : lhs_(l), rhs_(r) {}
    auto operator[](std::size_t i) const { return lhs_[i] + rhs_[i]; }
    std::size_t size() const             { return lhs_.size(); }
};

template <typename L, typename R>
class MulExpr {
    const L& lhs_;
    const R& rhs_;
public:
    MulExpr(const L& l, const R& r) : lhs_(l), rhs_(r) {}
    auto operator[](std::size_t i) const { return lhs_[i] * rhs_[i]; }
    std::size_t size() const             { return lhs_.size(); }
};
```

The operators now return expression objects:

```cpp
template <typename L, typename R>
AddExpr<L, R> operator+(const L& l, const R& r) { return {l, r}; }

template <typename L, typename R>
MulExpr<L, R> operator*(const L& l, const R& r) { return {l, r}; }
```

And `Vec` gets a templated `operator=` that **drives** the expression tree:

```cpp
template <typename T>
class Vec {
    std::vector<T> data_;
public:
    Vec(std::size_t n) : data_(n) {}
    T  operator[](std::size_t i) const { return data_[i]; }
    T& operator[](std::size_t i)       { return data_[i]; }
    std::size_t size() const           { return data_.size(); }

    template <typename Expr>
    Vec& operator=(const Expr& e) {
        for (std::size_t i = 0; i < size(); ++i) data_[i] = e[i];
        return *this;
    }
};
```

Now revisit:

```cpp
Vec<double> result(n);
result = x + x + y * y;
```

What the compiler sees:

```
result.operator=( AddExpr<AddExpr<Vec, Vec>, MulExpr<Vec, Vec>> { ... } )
```

In the assignment loop:

```cpp
data_[i] = ((x[i] + x[i]) + (y[i] * y[i]));
```

**One loop. One allocation (the destination). No temporaries.** Three full passes collapsed into one fused element-wise computation.

## What's happening: a compile-time tree

The compiler builds, at the type level, an expression tree:

```
        AddExpr
        /     \
   AddExpr    MulExpr
   /    \     /     \
  x      x   y       y
```

Each node has a templated `operator[](i)` that recursively computes the value at index `i`. Inlining collapses the whole tree into straight-line arithmetic.

This is **lazy evaluation in C++**, achieved via templates. The "computation" only happens when the assignment iterates and triggers each `operator[](i)`.

## Where this is used in real libraries

- **Eigen** — the standard for dense and sparse linear algebra in C++. `MatrixXd c = a * b + d` triggers a fused expression-template evaluation.
- **xtensor** — n-dimensional arrays, NumPy-like syntax.
- **Blaze** — high-performance math library; among the fastest in benchmarks.
- **Boost.uBLAS** — older, less performant; was an early ET pioneer.

All of these expose natural mathematical syntax while compiling to optimal vectorized loops.

## C++20 ranges: a more modern alternative for some cases

For non-numeric **lazy pipelines**, C++20 ranges deliver a lot of the same benefit with a cleaner programming model:

```cpp
auto pipeline = v | std::views::filter(is_even)
                  | std::views::transform(square)
                  | std::views::take(10);

for (auto x : pipeline) std::cout << x;   // fused, no intermediates
```

`std::views::*` are lazy — they don't allocate, they're just pull-iterators. Same "no intermediate temps" benefit, with a documented standard library design.

**The catch**: ranges don't compose into expression trees over arithmetic. You can't write `a + b * c` with `views::`. For elementwise vector math, expression templates remain the technique.

## When NOT to use expression templates

- **Compile times**. Expression-template-heavy code in Eigen compiles slowly — sometimes 10x longer per file than equivalent runtime code. The error messages are notoriously bad.
- **Lifetime hazards**. The proxy classes hold **references** to the operands. This works for `result = x + y` (operands outlive the expression). It explodes if you `auto e = x + y;` and then mutate `x` — `e` still references the original `x`.

  ```cpp
  Vec<double> x(10, 1.0), y(10, 2.0);
  auto e = x + y;            // dangling-ish: e holds references
  x = something_else;        // e[i] now reflects the new x
  ```

  Some libraries (Eigen) detect this and force materialization with `.eval()`.
- **Mixed scalar / vector / tensor types**. Each pairwise operator combination needs a proxy. Library authors need careful design (CRTP base class for "is-an-expression," tag dispatching, concept constraints).
- **Simple code**. If your `Vec` is for "occasional small math," the three-allocation overhead is irrelevant. Expression templates only pay off in **inner loops over large data**.

Add expression templates only when:
1. You have measured an allocation/memory-traffic bottleneck.
2. The number of operator combinations is small enough to maintain.
3. You're willing to budget compile-time and error-message cost.

## A more idiomatic modern formulation

Real-world ET libraries use **CRTP** (see [4.3 Specialization & SFINAE](./03-specialization-sfinae.md) — same area of templates) to provide a common base for "anything that supports `operator[](i)` and `size()`":

```cpp
template <typename Derived>
class VecExpr {
public:
    auto operator[](std::size_t i) const {
        return static_cast<const Derived&>(*this)[i];
    }
    std::size_t size() const {
        return static_cast<const Derived&>(*this).size();
    }
};

template <typename T>
class Vec : public VecExpr<Vec<T>> { /* as before */ };

template <typename L, typename R>
class AddExpr : public VecExpr<AddExpr<L, R>> { /* as before */ };
```

This makes `operator+` only accept "vec-like things":

```cpp
template <typename L, typename R>
auto operator+(const VecExpr<L>& l, const VecExpr<R>& r) {
    return AddExpr<L, R>{static_cast<const L&>(l), static_cast<const R&>(r)};
}
```

C++20 concepts can replace the CRTP base with a `VecLike` concept — same idea, cleaner syntax.

## Summary

| Property | Naive operators | Expression templates |
|---|---|---|
| Syntax | `r = x + x + y * y` | `r = x + x + y * y` |
| Allocations per expr | O(operators) | 1 (destination) |
| Passes over data | O(operators) | 1 |
| Compile time | fast | slow |
| Error messages | manageable | brutal |
| Lifetime risk | none | reference-to-temporary hazards |
| When to use | small / occasional math | hot inner loops over large arrays |

For numeric C++, use **Eigen** or **xtensor** — they have done this work. Roll your own only if you're learning the technique or building a domain-specific DSL where existing libraries don't fit.

See also: [4.3 Specialization and SFINAE](./03-specialization-sfinae.md), [4.5 Concepts](./05-concepts.md) for the constraint mechanism that makes ET code readable in C++20.
