# 3.5 — Bloom Filters and Probabilistic Data Structures

> Sometimes "yes / no" is enough — you don't need the actual value, you just need to know whether a key *might* exist. Probabilistic data structures answer set-membership and count queries at a fraction of the memory of exact structures, at the cost of bounded false-positive rates. Bloom filters are the classic; HyperLogLog and Count-Min Sketch are the other two you should know.

## Bloom filter — the basic idea

A Bloom filter is a bit array + K hash functions. To **add** an item: hash it K times; set those K bits to 1. To **check** if an item is present: hash it K times; if all K bits are 1, it's *probably* there; if any bit is 0, it's *definitely not*.

```
bit array of size m, initially all 0:
[0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

add("apple"):
  hash1("apple") % m = 3
  hash2("apple") % m = 7
  hash3("apple") % m = 11
  set those bits:
[0 0 0 1 0 0 0 1 0 0 0 1 0 0 0 0]

contains("apple"):
  bits 3, 7, 11 all set → YES (probably).

contains("banana"):
  hashes to bits 3, 9, 12
  bit 9 is 0 → NO (definitely not).

contains("cherry"):
  hashes to bits 3, 7, 11 (coincidentally same as apple)
  all set → YES (probably) — but cherry was never added!
  → false positive.
```

The trade-off:

- **False positives possible**: it says "yes" when the answer is "no."
- **False negatives impossible**: if it says "no," the answer really is no.

This asymmetry is what makes Bloom filters useful.

## When false positives are OK

Bloom filters fit anywhere that:

1. The downstream cost of "false positive → check the truth" is cheap.
2. The cost of "false negative" would be unacceptable (data loss, wrong answer).
3. Memory is the constraint.

Examples:

- **LSM-tree reads** (Cassandra, RocksDB, LevelDB, Bigtable): each SSTable has a Bloom filter. To find a key, check the filter; if "no," skip the SSTable. False positive → check the SSTable anyway (slow but correct). False negative would silently lose data.
- **Web crawlers** ([5.11 Web Crawler](../05_Case_Studies/11-web-crawler.md)): "have we visited this URL?" False positive → skip a URL we haven't seen (small loss). False negative → re-crawl unnecessarily.
- **Caches**: "is this key in the cache?" Filter says no → go to DB (cheap-ish). False positive → wasted cache lookup. Better than always going to DB.
- **CDN cache hierarchy**: "does the upstream cache have this?" Filter says yes → ask. False positive → tiny extra hop.
- **Dedup**: "have we seen this item?" Filter says yes → check fully; no → it's new. Used in spam filtering, file dedup.

## Math of Bloom filters

For a Bloom filter with:
- **m** bits.
- **n** items inserted.
- **k** hash functions.

The probability of false positive after n insertions is approximately:

```
P(false positive) ≈ (1 - e^(-kn/m))^k
```

Optimal k for given m and n:

```
k_opt ≈ (m/n) × ln(2)  ≈ 0.69 × (m/n)
```

Memory per item for a given false-positive rate:

```
m/n ≈ -1.44 × log2(p)
```

So for **1% false-positive rate**, you need about **9.6 bits per item** — vastly less than storing the items themselves. For **0.1%**, ~14.4 bits. For **0.01%**, ~19.2 bits.

For 1 billion items at 1% false positive:
- ~10 bits/item × 1 B = ~1.2 GB.
- Compare to a hash set of 1 B 8-byte keys: ~8 GB + hash table overhead.

A 6× memory saving.

## Limitations

- **No deletion** (vanilla Bloom). Removing a bit might affect other items that share it.
  - Fix: **Counting Bloom filter** — replace bits with small counters; increment on add, decrement on remove. ~4× memory.
- **No iteration**. You can't list the items in a Bloom filter.
- **Fixed size**. Re-sizing requires re-inserting all items.
  - Fix: **Scalable Bloom filter** — chain filters of increasing size.
- **Fixed false-positive rate**. Insert too many items, rate degrades.

## Cuckoo filters

A modern alternative: Cuckoo filters support deletion natively, often faster lookups, similar memory. Worth knowing about but Bloom filters are still the more common default.

## HyperLogLog — count distinct

How many unique users visited your site today? Exact: a set of user IDs in memory — could be many GB. HyperLogLog: ~1.5 KB for **2% accuracy on counts up to billions**.

The idea: hash each item; look at the position of the leading bit; track the maximum across all items. Use a logarithm of that to estimate cardinality. Variants use multiple "buckets" of leading-bit-positions and merge for better accuracy.

Used in:
- **Redis** (PFADD, PFCOUNT) — ~12 KB per HLL with ~0.8% error.
- **Google analytics** — billions of unique-visitor counts.
- **PostgreSQL extension postgres-hll**.

Properties:
- **Mergeable**: union of two HLLs gives the union cardinality. Merge counts from many shards.
- **Constant memory**: ~12 KB regardless of cardinality.

When NOT to use HLL: when you need exact counts (e.g., billing).

## Count-Min Sketch — count per key (approximately)

For "how many times did each key appear?" with bounded memory.

Two-dimensional counter array; each item is hashed K times; increment the corresponding counters; reading takes the minimum across the K counters (overcounts are possible, undercounts impossible).

Used in: streaming analytics, top-K queries, heavy-hitter detection, network monitoring.

## Skip lists

Not probabilistic in the same way, but a randomised structure: each node has a random number of "forward pointers" at different levels, giving O(log N) operations with simple insertion/deletion. Used in Redis sorted sets, LevelDB.

## Real-world places you'll find these

| Structure | Where |
|---|---|
| **Bloom filter** | Cassandra/HBase/LevelDB SSTable lookups, BigTable SSTables, Chrome's safe-browsing, Bitcoin SPV |
| **Counting Bloom** | Akamai cache layer |
| **HyperLogLog** | Redis HLL, Google's many internal services, Snowflake's `APPROX_COUNT_DISTINCT` |
| **Count-Min Sketch** | Twitter's Heron stream-processing, network traffic anomaly detection |
| **Cuckoo filter** | Newer LSM-tree implementations as the modern alternative to Bloom |

## A worked design moment

You're designing a web crawler ([5.11](../05_Case_Studies/11-web-crawler.md)). You crawl 15 billion URLs. To dedup, you need "have we seen this URL?"

- Exact set of 15 B 200-byte URLs = 3 TB. Infeasible to keep in memory.
- 4-byte hash of each URL → 60 GB. Plausible but heavy.
- **Bloom filter at 1% false-positive rate** → ~18 GB. Lookups are O(1) and fast.

A 1% false positive means ~1% of new URLs get skipped (we think we've seen them but haven't). For a crawler, that's acceptable: we'd skip ~150 M URLs out of 15 B. Compared to the alternative (drop the dedup entirely, re-crawl indefinitely, or scale to a 60 GB hash table), the Bloom filter wins.

## A useful interview moment

When you encounter "very large dataset, set-membership query, OK with rare wrong-positive answers," **say "Bloom filter"** out loud. It's the signature line that signals you know the textbook trick. Apply it for:

- Cache pre-checks ("is it in any cache before I waste a network call?").
- Spam / malware lists.
- Dedup in crawlers, ingestion pipelines.
- "Have we already processed this event?" (idempotency in stream processing — but actually, for exactly-once you usually want stronger guarantees).

## Common pitfalls

- **Used for exact-count.** Bloom filters tell you "in / not in." Use HLL for counts.
- **Filter too small.** False-positive rate climbs past usability as you insert more.
- **No periodic rebuild.** As items are "removed" (in a counting Bloom) or as the keyspace evolves, the filter accuracy degrades. Rebuild occasionally.
- **Hash functions correlated.** All K hashes derived from the same seed via `hash1 + i × hash2` is a known speedup, but if hash1 and hash2 are correlated, false-positive rate degrades.
- **Filter as the source of truth.** If you say "no" based on a Bloom filter saying "no", that's a *negative* result and you're safe. If you say "yes" based on the filter alone, you're wrong sometimes — always verify.

## Summary

| Structure | Answers | Memory | False positives | False negatives |
|---|---|---|---|---|
| Hash set (exact) | in set? | O(N × key_size) | None | None |
| **Bloom filter** | in set? | ~10 bits/item @ 1% FP | Yes (bounded) | No |
| Counting Bloom | in set? + remove | ~40 bits/item @ 1% FP | Yes (bounded) | No |
| Cuckoo filter | in set? + remove | ~12 bits/item @ 1% FP | Yes (bounded) | No |
| HyperLogLog | distinct count | ~12 KB total | Bounded error (~1%) | Bounded error |
| Count-Min Sketch | count per key | ~MB per stream | Overcount only | None |

Bloom filters are one of those "remember it once, use it forever" data structures. Wherever you have "very large set, want to skip work for items that aren't in it," **start with Bloom**. The math is forgiving; the memory savings are large.

That ends Chapter 3. Next, Chapter 4: the failure modes most production engineers learn the hard way.
