# 9.3 — Graph and DP Patterns

> The two pillars of competitive algorithm work. Graphs model relationships; DP optimizes over choices. This chapter is a tour of the most-used patterns — code skeletons you'll recognize across hundreds of problems.

## Graph representation

Two common forms:

### Adjacency list

```cpp
std::vector<std::vector<int>> g(n);
// Add edge u → v
g[u].push_back(v);
g[v].push_back(u);     // for undirected

// For weighted edges:
std::vector<std::vector<std::pair<int, int>>> g(n);  // pair<dest, weight>
g[u].emplace_back(v, w);
```

Use for: most graphs. Space O(V + E). Iterate neighbors easily.

### Adjacency matrix

```cpp
std::vector<std::vector<int>> g(n, std::vector<int>(n, 0));
g[u][v] = 1;
```

Use for: dense graphs or when checking specific edges is hot.

Space O(V²); often too much for large n.

## BFS — Breadth-First Search

```cpp
std::vector<int> bfs(int start, const std::vector<std::vector<int>>& g) {
    std::vector<int> dist(g.size(), -1);
    dist[start] = 0;
    std::queue<int> q;
    q.push(start);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : g[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return dist;
}
```

O(V + E). Use for:
- Shortest path in **unweighted** graphs.
- Layer-by-layer exploration.
- Bipartite check (alternate-color BFS).

## DFS — Depth-First Search

```cpp
std::vector<bool> visited;
void dfs(int u, const std::vector<std::vector<int>>& g) {
    if (visited[u]) return;
    visited[u] = true;
    for (int v : g[u]) dfs(v, g);
}
```

O(V + E). Use for:
- Connectivity / components.
- Cycle detection.
- Topological sort.
- Tree traversal (preorder, inorder, postorder).
- Many DP-on-tree problems.

### Iterative DFS (avoid stack overflow)

```cpp
void dfs(int start, const std::vector<std::vector<int>>& g) {
    std::vector<bool> visited(g.size(), false);
    std::stack<int> stk;
    stk.push(start);
    while (!stk.empty()) {
        int u = stk.top(); stk.pop();
        if (visited[u]) continue;
        visited[u] = true;
        for (int v : g[u]) if (!visited[v]) stk.push(v);
    }
}
```

For graphs with depth > 10^5, iterative is safer than recursive.

## Dijkstra — shortest path with non-negative weights

```cpp
std::vector<int> dijkstra(int start, const std::vector<std::vector<std::pair<int, int>>>& g) {
    std::vector<int> dist(g.size(), INT_MAX);
    std::priority_queue<std::pair<int, int>, std::vector<std::pair<int, int>>, std::greater<>> pq;
    dist[start] = 0;
    pq.push({0, start});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;   // outdated entry
        for (auto& [v, w] : g[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}
```

O((V + E) log V). For weighted graphs without negative edges.

## Bellman-Ford — shortest path with negative weights

```cpp
std::vector<int> bellman_ford(int start, int n,
                              const std::vector<std::tuple<int, int, int>>& edges) {
    std::vector<int> dist(n, INT_MAX);
    dist[start] = 0;
    for (int i = 0; i < n - 1; ++i) {
        for (auto& [u, v, w] : edges) {
            if (dist[u] != INT_MAX && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }
    return dist;
    // n-th iteration with any update → negative cycle
}
```

O(V × E). Detects negative cycles. Use when graph has negative weights.

## Floyd-Warshall — all-pairs shortest path

```cpp
void floyd_warshall(std::vector<std::vector<int>>& dist) {
    int n = dist.size();
    for (int k = 0; k < n; ++k)
        for (int i = 0; i < n; ++i)
            for (int j = 0; j < n; ++j)
                if (dist[i][k] != INT_MAX && dist[k][j] != INT_MAX)
                    dist[i][j] = std::min(dist[i][j], dist[i][k] + dist[k][j]);
}
```

O(V³). For dense graphs or "all pairs" queries with small n (≤ 500).

## Topological sort

For DAGs (directed acyclic graphs):

### Kahn's algorithm (BFS-style)

```cpp
std::vector<int> top_sort(int n, const std::vector<std::vector<int>>& g) {
    std::vector<int> in_deg(n, 0);
    for (int u = 0; u < n; ++u) for (int v : g[u]) ++in_deg[v];
    std::queue<int> q;
    for (int i = 0; i < n; ++i) if (in_deg[i] == 0) q.push(i);
    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : g[u]) if (--in_deg[v] == 0) q.push(v);
    }
    return order.size() == n ? order : std::vector<int>{};  // empty if cycle
}
```

O(V + E). Returns empty on cycle.

## Minimum Spanning Tree (MST)

### Kruskal — sort edges, DSU

```cpp
int kruskal_mst(int n, std::vector<std::tuple<int, int, int>>& edges) {
    std::sort(edges.begin(), edges.end(),
              [](auto& a, auto& b) { return std::get<2>(a) < std::get<2>(b); });
    DSU dsu(n);
    int total = 0;
    for (auto& [u, v, w] : edges) {
        if (dsu.unite(u, v)) total += w;
    }
    return total;
}
```

O(E log E). With sparse graphs, faster than Prim's.

### Prim — extract-min, expand

Similar to Dijkstra. O((V + E) log V). Better for dense graphs.

## Dynamic Programming

### The recipe

1. **Identify state**: what defines a subproblem? (Smallest piece of info to describe a sub-answer.)
2. **Transition**: how does the answer for one state relate to others?
3. **Base case**: smallest sub-problem.
4. **Order**: in what order do you fill the table?
5. **Final answer**: where in the table?

### 1D DP examples

**Climbing stairs**: ways to climb n steps with 1 or 2 step moves.

```cpp
int ways(int n) {
    std::vector<int> dp(n + 1, 0);
    dp[0] = 1;
    for (int i = 1; i <= n; ++i) {
        if (i >= 1) dp[i] += dp[i - 1];
        if (i >= 2) dp[i] += dp[i - 2];
    }
    return dp[n];
}
```

O(n) time, O(n) space (reducible to O(1)).

**Longest increasing subsequence (LIS)** — O(n log n):

```cpp
int lis(std::vector<int>& v) {
    std::vector<int> tail;
    for (int x : v) {
        auto it = std::lower_bound(tail.begin(), tail.end(), x);
        if (it == tail.end()) tail.push_back(x);
        else *it = x;
    }
    return tail.size();
}
```

### 2D DP examples

**Knapsack** — items with weight/value, max weight W:

```cpp
int knapsack(std::vector<int>& w, std::vector<int>& v, int W) {
    int n = w.size();
    std::vector<std::vector<int>> dp(n + 1, std::vector<int>(W + 1, 0));
    for (int i = 1; i <= n; ++i) {
        for (int j = 0; j <= W; ++j) {
            dp[i][j] = dp[i - 1][j];
            if (w[i - 1] <= j) {
                dp[i][j] = std::max(dp[i][j], dp[i - 1][j - w[i - 1]] + v[i - 1]);
            }
        }
    }
    return dp[n][W];
}
```

O(n × W).

**Longest common subsequence (LCS)** — O(n × m):

```cpp
int lcs(const std::string& a, const std::string& b) {
    int n = a.size(), m = b.size();
    std::vector<std::vector<int>> dp(n + 1, std::vector<int>(m + 1, 0));
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            dp[i][j] = (a[i - 1] == b[j - 1])
                ? dp[i - 1][j - 1] + 1
                : std::max(dp[i - 1][j], dp[i][j - 1]);
    return dp[n][m];
}
```

### Bitmask DP

For small n (≤ 20):

```cpp
// e.g., Traveling Salesman — n cities, starting at 0
std::vector<std::vector<int>> dp(1 << n, std::vector<int>(n, INT_MAX));
dp[1][0] = 0;   // visited only city 0
for (int mask = 1; mask < (1 << n); ++mask) {
    for (int u = 0; u < n; ++u) {
        if (!(mask & (1 << u))) continue;
        if (dp[mask][u] == INT_MAX) continue;
        for (int v = 0; v < n; ++v) {
            if (mask & (1 << v)) continue;
            int new_mask = mask | (1 << v);
            dp[new_mask][v] = std::min(dp[new_mask][v], dp[mask][u] + cost[u][v]);
        }
    }
}
```

O(2^n × n²). For n ≤ 20.

### DP on trees

```cpp
int dfs(int u, int parent, const std::vector<std::vector<int>>& g, std::vector<int>& dp) {
    dp[u] = 1;   // base: just the node
    for (int v : g[u]) {
        if (v == parent) continue;
        dp[u] += dfs(v, u, g, dp);
    }
    return dp[u];
}
```

For tree-rooted problems: subtree sizes, subtree sums, rerooting, etc.

### Memoization (top-down DP)

```cpp
std::map<std::tuple<int, int>, int> memo;
int solve(int a, int b) {
    if (a == 0 || b == 0) return /* base */;
    auto key = std::tie(a, b);
    if (auto it = memo.find(key); it != memo.end()) return it->second;
    int result = /* recursive call(s) */;
    memo[key] = result;
    return result;
}
```

Easier to write than bottom-up DP. Slower due to hashmap overhead but works.

## Common pitfalls

### 1. Forgetting `int` overflow

```cpp
long long product = a * b;     // ← a, b are int; product overflows BEFORE assignment
long long product = (long long)a * b;   // OK
```

### 2. Recursion depth

Default stack ≈ 8 MB ≈ ~10⁵ stack frames. For deep recursion:
- Increase stack (compile flag).
- Use iterative DFS.

### 3. DP state explosion

If state is `(a, b, c, ...)`, table size is product of ranges. Be honest about how much memory you have.

### 4. Wrong DP order

```cpp
// Bottom-up: fill smaller states first
for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= m; ++j) {
        dp[i][j] = /* uses dp[i-1][*] or dp[i][j-1] */;
    }
}
```

Make sure dependencies are filled in.

### 5. BFS distance with adjacency list reading

If multiple edges between same nodes, BFS still works (first encounter sets distance). Just don't re-enqueue.

## Quick reference

| Problem | Algorithm | Complexity |
|---|---|---|
| Unweighted shortest path | BFS | O(V + E) |
| Weighted shortest path (≥0) | Dijkstra | O((V + E) log V) |
| Weighted shortest path (any) | Bellman-Ford | O(V × E) |
| All pairs shortest | Floyd-Warshall | O(V³) |
| Topological order (DAG) | Kahn's | O(V + E) |
| Connectivity | DSU / DFS | O(V + E α(V)) |
| MST | Kruskal / Prim | O(E log E) |
| LIS | Patience sort | O(n log n) |
| LCS | DP | O(n × m) |
| TSP small | Bitmask DP | O(2^n × n²) |
| Tree subtree | DFS + DP | O(V) |

End of Chapter 9. Next: Cross-Cutting concerns.
