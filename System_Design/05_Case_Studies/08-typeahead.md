# 5.8 — Typeahead Suggestion

> Auto-complete: as you type, suggest the top phrases starting with what you've typed. Sub-200ms response. The core data structure is a **Trie**, plus a few clever optimisations to make it big-cluster-friendly and update-friendly.

## Requirements

**Functional**:
- Suggest top 10 phrases for any prefix the user types.
- Suggestions reflect global popularity (recently).

**Non-functional**:
- Latency: < 200 ms per keystroke.
- 5 B searches/day → ~60K queries/s.

## Estimation

- 5 B queries/day; ~60K QPS.
- Assume 20% are unique strings → 100 M unique terms indexed.
- Each term avg 15 chars × 2 bytes = 30 bytes → 3 GB of raw term data.
- With per-node ranking metadata: ~25 GB total for the trie + ranks (5 years' growth).

Easily fits in memory on a single machine. The problem is **latency** more than scale.

## The Trie data structure

A tree where each path from root spells a word:

```
                (root)
                  │
              ┌───┼───┬───┐
              c   d   g   ...
              │   │
              a   o
             /│
            p p (P denotes terminal)
           /│
          t a
          │ │
          a i (CAPTAIN, CAPITAL share "CAP")
```

To find all completions of "cap": traverse to the "p" node; walk the subtree; collect every terminal.

### Compression

Most internal nodes have one child. Collapse them:

```
"capt" stored as one node containing the full prefix "capt".
```

Reduces memory ~5×.

## The naïve problem: subtree traversal cost

For prefix "a", the subtree could be huge — millions of terms start with "a." Walking the subtree at query time is too slow.

### Solution: pre-compute top-K at each node

At every trie node, store the **top 10 phrases** in its subtree.

Now: prefix lookup → traverse to the node → read its 10 cached phrases. Constant-time.

Memory cost: increases each node's storage. Optimisation: store references (pointers) to the terminal nodes, not full phrases.

### Top-K calculation

When the trie is built, each node calculates its top 10 from its children's top 10s. Bottom-up.

For 100 M terms × ~15 chars depth × 10 refs × 8 bytes ≈ ~120 GB? In practice with prefix compression and reference dedup, more like 25-50 GB.

## Updates

Search frequencies change constantly. Updating the trie on every query is too expensive.

### Batched, offline updates

1. Log every query to a file / Kafka topic.
2. Periodically (every hour), batch-process via MapReduce / Spark:
   - Count occurrences in the last hour.
   - For each term, update its frequency using exponential moving average (EMA):
     `new_freq = α × recent_count + (1 - α) × old_freq`.
3. Rebuild or incrementally update the trie offline.
4. Hot-swap into the serving cluster.

### Hot swap

- Build a new trie offline.
- Push to a "shadow" server; warm caches.
- Update the load balancer to direct traffic to the new server.
- Decommission the old.

Or, master-slave: update slave; promote slave to master; old master becomes slave.

### Sampling

If logging every query is too expensive at 60K QPS, sample 1 in 1000. Frequencies are approximate but proportional.

## Distribution / sharding

The whole trie fits in memory on one machine for many products, but you want:

- HA: replicas.
- Read scaling.
- Maybe segmented for very large keyspaces.

### Replication

Just replicate the whole trie across N servers. Query any one. Read scaling is linear in N.

### Sharding (when needed)

If the trie grows beyond one machine:

- **Range-based**: terms starting with A-D on server 1, E-H on server 2, etc.
  - Pro: query for prefix "ap" hits only one server.
  - Con: uneven shard sizes; hot ranges.
- **Hash-based**: each term hashes to a server.
  - Pro: even load.
  - Con: query for prefix "ap" must hit *all* servers to aggregate. Fan-out.
- **Capacity-based**: dynamic; split server when full; route via a directory.
  - Pro: flexible.
  - Con: directory complexity; LB needs the routing.

Typeahead usually fits range-based (depth-by-character) reasonably well; for a single language, the distribution isn't *that* skewed.

## Server architecture

```
[Client typing] ──debounce/throttle──► [LB] ─► [Aggregator]
                                                   │
                                  ┌────────────────┼─────────────────┐
                                  ▼                ▼                 ▼
                              [Trie shard A]  [Trie shard B]   [Trie shard C]
                                                   │
                                  ┌────────────────┘
                                  ▼
                          (merge top 10 across shards)
```

Or, if no sharding: just LB to replicas of the full trie.

## Client optimisations

The client can hide latency too:

1. **Don't query on every keystroke** — debounce 50 ms.
2. **Cancel in-flight requests** when the user types more.
3. **Wait until ~2 chars** typed; before that, suggestions are too broad.
4. **Pre-fetch** suggestions for likely next characters.
5. **Cache local history** — the user's recent queries; show first.
6. **Establish connection early** — open the WebSocket / HTTP keep-alive when the search box gets focus, not on first keystroke.
7. **Push parts of the trie to CDN/ISP** for static prefix queries.

These shave 100s of ms off perceived latency.

## Personalisation

A user's typeahead should be biased by their history.

- Store per-user recent searches.
- At query time, merge personal results before global.
- "Personal first, then global" is the typical UX.

Personal data lives in a separate cache (Redis) keyed by user_id; the trie remains global.

## Ranking factors

Top-K within a prefix isn't just by raw frequency:

- **Recency**: a query trending today beats one popular a year ago.
- **User location**: "weath" → "weather in mumbai" if you're in Mumbai.
- **Language**: filter by user's language.
- **Demographics**: optional.

The simplest interview model: EMA-weighted frequency. Productionised systems run ML on top.

## Failure modes

- **Server crash**: replicas still serve.
- **Hot prefix**: load balance among replicas; the simplest prefix ("a") hits all shards if hash-sharded.
- **Trie update lag**: stale trending topics; not catastrophic.
- **Memory pressure**: rebuild more frequently with smaller top-K.

## Persistence

For server restart: snapshot the trie to disk periodically. On startup, load snapshot; replay any updates that came after the snapshot.

Snapshot format: serialise tree depth-first with char + count of children. The Grokking example: tree "C(2) A(2) R(1) T P O(1) D" — easy to reconstruct.

## What to deep-dive

- **Trie + top-K caching at each node** — the algorithmic core.
- **Offline batch updates** — Kafka log → Spark → new trie.
- **Sharding strategies** — range vs hash vs capacity.
- **Client-side optimisations** — debounce, pre-fetch, cache.
- **Personalisation** — per-user history blended with global.

## Pitfalls

- **Building trie at query time** instead of pre-computing top-K.
- **Updating trie on every query** — too expensive.
- **No sampling** — 60K QPS × full logging × frequency-update overhead.
- **No client debounce** — server hammered.
- **Whole subtree at query time** — slow.

## Summary

| Decision | Choice |
|---|---|
| Index | Trie (compressed; top-K cached per node) |
| Updates | Offline batch via Kafka + Spark, hot-swap |
| Frequency | EMA-weighted |
| Sharding | Range or capacity-based; replicate for read scaling |
| Latency budget | < 200 ms; client debounces |
| Persistence | Periodic snapshot |
| Personalisation | Per-user cache merged at query time |

Typeahead is a small, focused problem with elegant mechanics. The signal-of-seniority moves: **top-K cached at each node**, **offline batch updates**, **client debounce/cancel**. Bringing those up is the difference between a textbook trie and a production typeahead.

Next: API rate limiter.
