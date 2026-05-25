# C++ — A Comprehensive Tome

## How to read this book

C++ is the language with the most overlap between "easy to learn" and "easy to misuse." This book is structured for the modern reader who wants idiomatic, safe C++ — not the C-with-classes style of 30-year-old textbooks.

**Reading paths:**

- **"I'm new to C++"** — read chapters 1 → 2 → 3 → 5 → 6 in order. Skip everything after 6 until you've written code.
- **"I know old C++, want to learn modern C++"** — chapters 6, 7, then revisit 4 and 5 with modern eyes.
- **"I write embedded C++"** — chapters 1, 6, 8, plus 7's atomics section.
- **"I'm preparing for interviews"** — chapters 1–7 for the language; chapter 9 for problem patterns.

## Cross-cutting principle

> **C++ is a strict-default language.** Prefer `const`, `constexpr`, `auto`, smart pointers, references over raw pointers, RAII over manual cleanup, algorithms over loops, the STL over hand-rolled containers. Departures from these defaults should be deliberate and locally documented.

This is the through-line of the book. Each chapter reinforces it.

---

## Chapter 1 — Foundations

- [1.1 Types, Variables, Initialization](./01_Foundations/01-types-and-initialization.md)
- [1.2 References, Pointers, and Memory](./01_Foundations/02-references-pointers-memory.md)
- [1.3 Control Flow and Expressions](./01_Foundations/03-control-flow.md)
- [1.4 Const, constexpr, and Qualifiers](./01_Foundations/04-const-and-constexpr.md)
- [1.5 The Build Model — Compilation Units, Headers, Linkage](./01_Foundations/05-build-model.md)

## Chapter 2 — Functions and Lambdas

- [2.1 Functions, Parameters, and Return](./02_Functions_and_Lambdas/01-functions-and-parameters.md)
- [2.2 Overloading and Default Arguments](./02_Functions_and_Lambdas/02-overloading.md)
- [2.3 Lambdas and std::function](./02_Functions_and_Lambdas/03-lambdas.md)
- [2.4 Function Objects and Predicates](./02_Functions_and_Lambdas/04-function-objects.md)

## Chapter 3 — Object-Oriented Programming

- [3.1 Classes, Members, and Access Control](./03_OOP/01-classes-and-access.md)
- [3.2 Constructors, Destructors, RAII](./03_OOP/02-raii.md)
- [3.3 The Rule of Five (and Zero)](./03_OOP/03-rule-of-five.md)
- [3.4 Inheritance and Virtual Functions](./03_OOP/04-inheritance.md)
- [3.5 Polymorphism and Type Erasure](./03_OOP/05-polymorphism.md)

## Chapter 4 — Templates and Generic Programming

- [4.1 Function and Class Templates](./04_Templates/01-function-and-class-templates.md)
- [4.2 Template Parameters and Arguments](./04_Templates/02-template-parameters.md)
- [4.3 Specialization and SFINAE](./04_Templates/03-specialization-sfinae.md)
- [4.4 Variadic Templates and Fold Expressions](./04_Templates/04-variadic-templates.md)
- [4.5 Concepts (C++20)](./04_Templates/05-concepts.md)
- [4.6 Expression Templates](./04_Templates/06-expression-templates.md)

## Chapter 5 — The Standard Library

- [5.1 Containers — Sequence, Associative, Unordered](./05_STL/01-containers.md)
- [5.2 Iterators](./05_STL/02-iterators.md)
- [5.3 Algorithms](./05_STL/03-algorithms.md)
- [5.4 Strings, string_view, and Text Processing](./05_STL/04-strings.md)
- [5.5 Utilities — optional, variant, any, tuple, span](./05_STL/05-utilities.md)
- [5.6 IO Streams and Filesystem](./05_STL/06-io-and-filesystem.md)
- [5.7 `<chrono>` and `<random>`](./05_STL/07-chrono-and-time.md)

## Chapter 6 — Modern C++ (C++11/14/17/20)

- [6.1 auto, decltype, and Range-for](./06_Modern_Cpp/01-auto-and-range-for.md)
- [6.2 Move Semantics and Rvalue References](./06_Modern_Cpp/02-move-semantics.md)
- [6.3 Smart Pointers](./06_Modern_Cpp/03-smart-pointers.md)
- [6.4 C++17 Highlights — Structured Bindings, if constexpr, Fold](./06_Modern_Cpp/04-cpp17-highlights.md)
- [6.5 C++20 Highlights — Concepts, Ranges, Coroutines, Modules](./06_Modern_Cpp/05-cpp20-highlights.md)

## Chapter 7 — Concurrency

- [7.1 std::thread and Thread Management](./07_Concurrency/01-threads.md)
- [7.2 Mutexes, Locks, and Condition Variables](./07_Concurrency/02-mutexes-and-locks.md)
- [7.3 Atomics and the Memory Model](./07_Concurrency/03-atomics-and-memory-model.md)
- [7.4 Futures, Promises, and async](./07_Concurrency/04-futures-and-async.md)
- [7.5 Parallel STL (C++17) and Coroutines (C++20)](./07_Concurrency/05-parallel-stl-and-coroutines.md)
- [7.6 Singletons (Done Right) and the ABA Problem](./07_Concurrency/06-singleton-and-aba.md)

## Chapter 8 — Embedded and Performance

- [8.1 Performance Idioms — RVO, NRVO, Copy Elision](./08_Embedded/01-performance-idioms.md)
- [8.2 Memory and Allocators](./08_Embedded/02-memory-and-allocators.md)
- [8.3 constexpr and Compile-Time Computation](./08_Embedded/03-constexpr-deep.md)
- [8.4 C++ for Embedded — Real Constraints](./08_Embedded/04-cpp-for-embedded.md)

## Chapter 9 — Competitive Programming Patterns

- [9.1 Complexity Analysis](./09_Competitive_Programming/01-complexity.md)
- [9.2 Sorting, Searching, Data Structures](./09_Competitive_Programming/02-sorting-and-ds.md)
- [9.3 Graph and DP Patterns](./09_Competitive_Programming/03-graph-and-dp.md)
- [9.4 Implementations From Scratch](./09_Competitive_Programming/04-implementations-from-scratch.md)

## Chapter 10 — Cross-Cutting Concerns

- [10.1 Error Handling — Exceptions, expected, error_code](./10_Cross_Cutting/01-error-handling.md)
- [10.2 Testing and Debugging](./10_Cross_Cutting/02-testing-and-debugging.md)
- [10.3 Build Systems and Toolchain](./10_Cross_Cutting/03-build-systems.md)
- [10.4 Modern C++ Style Guide](./10_Cross_Cutting/04-style-guide.md)

---

## Cheat-sheet — modern C++ defaults

```cpp
// 1. const/constexpr everything that doesn't change
constexpr int kMaxRetries = 5;
const std::string config_path = "/etc/foo";

// 2. auto for the obvious; explicit when not
auto it = container.begin();           // type is obvious
std::map<std::string, int> counts;     // explicit because aggregate

// 3. References > pointers
void process(const Data& d);           // not Data*

// 4. Smart pointers > raw new/delete
auto p = std::make_unique<Widget>();   // not new Widget()

// 5. RAII for all resources
{
    std::lock_guard lock{mutex};       // auto-releases
    std::ifstream in{file};            // auto-closes
}

// 6. Range-for > index loops
for (const auto& item : items) { ... } // not for (size_t i = 0; ...

// 7. STL algorithms > hand-loops
std::sort(v.begin(), v.end());         // not nested loops
auto it = std::find_if(v.begin(), v.end(), pred);

// 8. nullptr, never NULL or 0
T* p = nullptr;

// 9. enum class > plain enum
enum class Color { Red, Green, Blue };

// 10. emplace_back over push_back when constructing
v.emplace_back(arg1, arg2);
```

These defaults are non-negotiable in modern C++. Departures cost performance, safety, or readability — usually all three.

---

