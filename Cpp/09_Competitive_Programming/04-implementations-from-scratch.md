# 9.4 — Implementations From Scratch

> Every data structure and algorithm here exists in the STL in a faster, safer, more general form. You should **always reach for the stdlib in production code**. This chapter exists for one reason: in interviews and contests, you will be asked to implement these from scratch — and understanding what's underneath `std::sort` and `std::priority_queue` makes you a better user of them.
>
> Code below is didactic, not production-ready. It uses templates where idiomatic, RAII where applicable, but skips edge-cases the stdlib spends pages on (allocator awareness, exception safety, iterator categories).

## Sorting algorithms

### Insertion sort — `O(n²)` time, `O(1)` space

```cpp
template <typename It>
void insertion_sort(It first, It last) {
    for (auto it = std::next(first); it != last; ++it) {
        auto val = std::move(*it);
        auto j = it;
        while (j != first && val < *std::prev(j)) {
            *j = std::move(*std::prev(j));
            --j;
        }
        *j = std::move(val);
    }
}
```

**Idea**: maintain a sorted prefix; for each new element, shift larger elements right and drop it in.

**Use it when**: `n < 16` or array is nearly-sorted. `std::sort` itself falls back to insertion sort on small subranges — it's not obsolete, just narrowly applicable.

**Pedagogical insight**: this is the sort your brain does when sorting playing cards in your hand.

### Bubble sort — `O(n²)` time, `O(1)` space

```cpp
template <typename It>
void bubble_sort(It first, It last) {
    for (auto end = last; end != first; --end) {
        bool swapped = false;
        for (auto it = first; std::next(it) != end; ++it) {
            if (*std::next(it) < *it) {
                std::iter_swap(it, std::next(it));
                swapped = true;
            }
        }
        if (!swapped) return;   // already sorted
    }
}
```

**Use it when**: never, in production. Included because every textbook has it and it's the simplest sort to explain.

**Pedagogical insight**: the early-exit on `!swapped` makes it `O(n)` on already-sorted input — same as insertion sort, but slower on everything else.

### Merge sort — `O(n log n)` time, `O(n)` space

```cpp
template <typename It>
void merge_sort(It first, It last) {
    auto n = std::distance(first, last);
    if (n < 2) return;
    auto mid = std::next(first, n / 2);
    merge_sort(first, mid);
    merge_sort(mid, last);
    std::inplace_merge(first, mid, last);   // stdlib does the merge
}
```

Or without `inplace_merge`:

```cpp
template <typename T>
void merge_sort(std::vector<T>& v, int lo, int hi) {
    if (hi - lo < 2) return;
    int mid = lo + (hi - lo) / 2;
    merge_sort(v, lo, mid);
    merge_sort(v, mid, hi);

    std::vector<T> buf;
    buf.reserve(hi - lo);
    int i = lo, j = mid;
    while (i < mid && j < hi) {
        buf.push_back(v[i] <= v[j] ? std::move(v[i++]) : std::move(v[j++]));
    }
    while (i < mid) buf.push_back(std::move(v[i++]));
    while (j < hi)  buf.push_back(std::move(v[j++]));
    std::move(buf.begin(), buf.end(), v.begin() + lo);
}
```

**Use it when**: you need **stable** sort and `O(n log n)` worst-case. The stdlib's `std::stable_sort` is essentially this.

**Pedagogical insight**: divide-and-conquer; the recursion tree has `log n` levels and each level merges `n` elements total — hence `n log n`. Parallelizes well (each half is independent).

### Quick sort — `O(n log n)` avg, `O(n²)` worst, `O(log n)` space (stack)

```cpp
template <typename It>
void quick_sort(It first, It last) {
    auto n = std::distance(first, last);
    if (n < 2) return;
    auto pivot = *std::next(first, n / 2);
    auto mid1 = std::partition(first, last, [&](const auto& x) { return x < pivot; });
    auto mid2 = std::partition(mid1, last, [&](const auto& x) { return !(pivot < x); });
    quick_sort(first, mid1);
    quick_sort(mid2, last);
}
```

This is a three-way partition (Dutch national flag) which handles duplicates well.

**Use it when**: `std::sort` already does this for you. Introsort = quicksort + heapsort fallback on bad pivots + insertion sort on small ranges.

**Pedagogical insight**: pivot choice matters. First-element pivot makes sorted input `O(n²)`. Median-of-three or random pivot makes the bad case astronomically unlikely.

### Heap sort — `O(n log n)` time, `O(1)` space

```cpp
template <typename It>
void heap_sort(It first, It last) {
    std::make_heap(first, last);
    for (auto end = last; end != first; --end) {
        std::pop_heap(first, end);   // moves max to end-1, restores heap on [first, end-1)
    }
}
```

**Use it when**: you need guaranteed `O(n log n)` worst-case **and** `O(1)` space. Quicksort beats it in practice on real data because heap sort has poor cache locality (jumping `2i+1`, `2i+2` thrashes the cache).

**Pedagogical insight**: a heap sort is "repeatedly extract the max." Building the heap is `O(n)` (counterintuitively, not `O(n log n)`); the `n` extractions are `O(n log n)` total.

## Linked list

### Singly linked list

```cpp
template <typename T>
class SinglyLinkedList {
    struct Node {
        T value;
        std::unique_ptr<Node> next;
        explicit Node(T v) : value(std::move(v)) {}
    };
    std::unique_ptr<Node> head_;
    std::size_t size_ = 0;
public:
    void push_front(T v) {
        auto node = std::make_unique<Node>(std::move(v));
        node->next = std::move(head_);
        head_ = std::move(node);
        ++size_;
    }

    bool pop_front() {
        if (!head_) return false;
        head_ = std::move(head_->next);
        --size_;
        return true;
    }

    bool contains(const T& v) const {
        for (auto* p = head_.get(); p; p = p->next.get())
            if (p->value == v) return true;
        return false;
    }

    std::size_t size() const { return size_; }
};
```

**Complexity**: `push_front` / `pop_front` `O(1)`. `contains` / `at(i)` `O(n)`.

**Use it when**: never roll this yourself. `std::forward_list` is the singly-linked equivalent; `std::list` is doubly-linked. Both are themselves rarely used — `std::vector` wins on cache locality almost always.

**Pedagogical insight**: `unique_ptr` for `next` is the modern style — destruction recursively destroys the tail. **Watch out**: very long lists cause stack overflow during recursive `unique_ptr` destruction. Production code uses iterative cleanup.

### Doubly linked list — sketch

```cpp
template <typename T>
class DoublyLinkedList {
    struct Node {
        T value;
        Node* prev = nullptr;
        std::unique_ptr<Node> next;
    };
    std::unique_ptr<Node> head_;
    Node* tail_ = nullptr;
    // push_back / pop_back / push_front / pop_front in O(1)
    // erase(iterator) in O(1) — the killer feature
};
```

**Pedagogical insight**: the `O(1)` erase given an iterator is the only reason `std::list` exists. If you don't need it, use `std::vector`.

## Stack

```cpp
template <typename T>
class Stack {
    std::vector<T> data_;
public:
    void push(T v)         { data_.push_back(std::move(v)); }
    void pop()             { data_.pop_back(); }
    T& top()               { return data_.back(); }
    const T& top() const   { return data_.back(); }
    bool empty() const     { return data_.empty(); }
    std::size_t size() const { return data_.size(); }
};
```

All operations `O(1)` amortized.

**Use it when**: `std::stack<T>` is the stdlib adapter — it's literally this, over `std::deque` by default. Use it directly.

**Pedagogical insight**: this is the simplest "adapter" pattern in the stdlib — `std::stack` and `std::queue` are not containers; they're thin wrappers over containers.

## Queue (ring buffer)

```cpp
template <typename T>
class RingQueue {
    std::vector<T> data_;
    std::size_t head_ = 0, tail_ = 0, size_ = 0;
public:
    explicit RingQueue(std::size_t cap) : data_(cap) {}

    bool push(T v) {
        if (size_ == data_.size()) return false;   // full
        data_[tail_] = std::move(v);
        tail_ = (tail_ + 1) % data_.size();
        ++size_;
        return true;
    }
    bool pop() {
        if (size_ == 0) return false;
        head_ = (head_ + 1) % data_.size();
        --size_;
        return true;
    }
    T& front() { return data_[head_]; }
    bool empty() const { return size_ == 0; }
};
```

**Use it when**: `std::queue<T>` is over `std::deque` — also `O(1)` enqueue/dequeue but grows dynamically. Ring buffer is fixed-size and lock-free-friendly; useful in embedded and high-perf logging.

**Pedagogical insight**: the wraparound (`% data_.size()`) makes this a "circular buffer." Distinguishing "empty" from "full" is the classic gotcha — store a `size_` counter or sacrifice one slot.

## Heap / Priority queue

```cpp
template <typename T, typename Cmp = std::less<T>>
class MaxHeap {
    std::vector<T> a_;
    Cmp cmp_;

    void sift_up(std::size_t i) {
        while (i > 0) {
            auto p = (i - 1) / 2;
            if (cmp_(a_[p], a_[i])) {
                std::swap(a_[p], a_[i]);
                i = p;
            } else break;
        }
    }

    void sift_down(std::size_t i) {
        auto n = a_.size();
        while (true) {
            auto l = 2 * i + 1, r = 2 * i + 2, m = i;
            if (l < n && cmp_(a_[m], a_[l])) m = l;
            if (r < n && cmp_(a_[m], a_[r])) m = r;
            if (m == i) break;
            std::swap(a_[i], a_[m]);
            i = m;
        }
    }

public:
    void push(T v) {
        a_.push_back(std::move(v));
        sift_up(a_.size() - 1);
    }
    void pop() {
        a_[0] = std::move(a_.back());
        a_.pop_back();
        if (!a_.empty()) sift_down(0);
    }
    const T& top() const { return a_[0]; }
    bool empty() const   { return a_.empty(); }
};
```

`push` / `pop` `O(log n)`. `top` `O(1)`.

**Use it when**: `std::priority_queue<T>` is the stdlib version. For min-heap: `std::priority_queue<T, std::vector<T>, std::greater<T>>`. The stdlib version is feature-equivalent.

**Pedagogical insight**: heap is an **implicit tree** stored in an array — node `i`'s children are `2i+1`, `2i+2`. No pointers, perfect cache locality. This is also why `std::priority_queue` is faster than a balanced BST for the same operations.

## Binary Search Tree

```cpp
template <typename T>
class BST {
    struct Node {
        T value;
        std::unique_ptr<Node> left, right;
        explicit Node(T v) : value(std::move(v)) {}
    };
    std::unique_ptr<Node> root_;

    static void insert_into(std::unique_ptr<Node>& node, T v) {
        if (!node) { node = std::make_unique<Node>(std::move(v)); return; }
        if (v < node->value)      insert_into(node->left,  std::move(v));
        else if (node->value < v) insert_into(node->right, std::move(v));
        // equal: ignore (set semantics)
    }

    static bool contains_in(const Node* node, const T& v) {
        if (!node) return false;
        if (v < node->value)      return contains_in(node->left.get(),  v);
        if (node->value < v)      return contains_in(node->right.get(), v);
        return true;
    }

public:
    void insert(T v) { insert_into(root_, std::move(v)); }
    bool contains(const T& v) const { return contains_in(root_.get(), v); }

    template <typename F>
    void inorder(F f) const {
        std::function<void(const Node*)> visit = [&](const Node* n) {
            if (!n) return;
            visit(n->left.get());
            f(n->value);
            visit(n->right.get());
        };
        visit(root_.get());
    }
};
```

**Complexity**: average `O(log n)`, worst `O(n)` (degenerate tree on sorted insert). Without rebalancing, it's a footgun.

**Use it when**: `std::set<T>` / `std::map<K, V>` are red-black trees (self-balancing, guaranteed `O(log n)`). Always use them instead.

**Pedagogical insight**: in-order traversal of a BST yields a sorted sequence. This is also why `std::set` iteration is sorted. Deletion is the tricky operation: three cases (leaf, one child, two children — for two children, replace with in-order successor).

## Hash Table

```cpp
template <typename K, typename V, typename Hash = std::hash<K>>
class HashTable {
    using Bucket = std::list<std::pair<K, V>>;   // chaining for collisions
    std::vector<Bucket> buckets_;
    std::size_t size_ = 0;
    Hash hasher_;

    std::size_t bucket_index(const K& k) const {
        return hasher_(k) % buckets_.size();
    }

    void rehash(std::size_t new_cap) {
        std::vector<Bucket> new_buckets(new_cap);
        for (auto& b : buckets_)
            for (auto& [k, v] : b)
                new_buckets[hasher_(k) % new_cap].emplace_back(std::move(k), std::move(v));
        buckets_ = std::move(new_buckets);
    }

public:
    HashTable() : buckets_(8) {}

    void insert(K k, V v) {
        if (size_ > buckets_.size()) rehash(buckets_.size() * 2);   // load factor 1
        auto& b = buckets_[bucket_index(k)];
        for (auto& [ek, ev] : b) {
            if (ek == k) { ev = std::move(v); return; }
        }
        b.emplace_back(std::move(k), std::move(v));
        ++size_;
    }

    V* find(const K& k) {
        for (auto& [ek, ev] : buckets_[bucket_index(k)])
            if (ek == k) return &ev;
        return nullptr;
    }
};
```

**Complexity**: average `O(1)` insert / lookup, worst `O(n)` if all keys collide.

**Use it when**: `std::unordered_map<K, V>` is the stdlib version. Note `std::unordered_map` uses chaining (just like above); some other languages (Rust's `HashMap`) use open addressing for better cache behavior.

**Pedagogical insight**: the load factor (size / buckets) controls collision rate. When it exceeds a threshold (1.0 here; ~0.75 in `std::unordered_map`), rehash. Rehashing is `O(n)` but amortized `O(1)` per insert. Open addressing (linear/quadratic probing, Robin Hood) is the alternative to chaining — better cache locality, more complex deletion.

## Summary table

| Structure | From-scratch impl | Stdlib equivalent | When stdlib is right |
|---|---|---|---|
| Insertion sort | trivial | inside `std::sort` | always |
| Bubble sort | trivial | n/a | never use bubble |
| Merge sort | divide+merge | `std::stable_sort` | need stable + `n log n` worst |
| Quick sort | partition+recurse | `std::sort` | almost always |
| Heap sort | make_heap+pop_heap | n/a as algo; heap via `std::priority_queue` | need `O(1)` space + guarantee |
| Linked list | `unique_ptr` chain | `std::list`, `std::forward_list` | almost never (use `vector`) |
| Stack | `vector` adapter | `std::stack` | always |
| Queue | ring buffer | `std::queue` (over `deque`) | almost always |
| Heap | array+sift | `std::priority_queue` | always |
| BST | recursive + `unique_ptr` | `std::set`, `std::map` | always |
| Hash table | bucket array + chaining | `std::unordered_map` | almost always — except adversarial inputs (see 9.2) |

## Closing thought

Knowing these implementations doesn't make you a better C++ programmer — it makes you a better user of the STL. When `std::sort` runs in 2 ms on your million-element vector, you know it's because introsort balances worst-case with cache locality. When `std::priority_queue` is 10x faster than your hand-rolled BST-based pq, you know it's because of cache-friendly array layout. When you reach for `std::unordered_map` and an adversarial input degrades you to `O(n)`, you know to seed your hash or switch to `std::map`.

The point of writing them once is so you never need to write them again.

See [9.2 Sorting, Searching, Core DS](./02-sorting-and-ds.md) for the STL-first idioms; this chapter is the under-the-hood companion.
