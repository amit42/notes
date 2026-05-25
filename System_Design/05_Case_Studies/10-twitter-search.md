# 5.10 — Twitter Search

> Full-text search over hundreds of billions of tweets. The data structure is an **inverted index** (covered in [2.5 Indexes](../02_Building_Blocks/05-indexes.md)); the system-design problems are **sharding it**, **keeping it fresh**, and **fault tolerance**.

## Requirements

**Functional**:
- Search query → tweets matching, ranked by relevance / recency.
- Boolean queries: AND, OR.
- Sort options.

**Non-functional**:
- Low latency (< 200 ms).
- Index reflects recent tweets within seconds.

## Estimation

- 1.5B users; 800M DAU.
- 400 M tweets/day (Grokking number; reality is higher).
- 500 M searches/day → ~6K searches/s avg.
- Each tweet 300 bytes; 5-year storage: 730 B tweets × 300 B = 200 TB raw; ~500 TB with replication.
- Indexed terms per tweet (excluding stop-words): ~15.
- Index size: 730 B × 15 × ~5 bytes (term + tweet_id ref) = ~50 TB.

The index is large; the queries are moderate; the freshness requirement is what makes the system hard.

## The inverted index

```
"hello"   → [tweet_id_1, tweet_id_2, ...]   (sorted)
"world"   → [tweet_id_5, tweet_id_7, ...]
```

Query "hello AND world" → intersect the two lists.

Components:
- **Tokenizer**: handles unicode, hashtags, mentions, URLs.
- **Stop-word filter**: remove "the," "and," "a."
- **Stemmer / normaliser**: optional; for Twitter usually skipped (hashtags matter literally).
- **Posting list per term**: sorted tweet IDs.

## Storage

Per-term posting lists. Could be:

- **In-memory**: Fast but huge. For 50 TB index, would need ~340 servers each holding ~144 GB.
- **On-disk with mmap**: Lucene's approach; OS caches hot terms.
- **Hybrid**: hot terms in memory; cold on disk.

For the freshness target, recent tweets (last 30 days) are in memory; older on disk.

## Sharding

The same two strategies as in [2.5](../02_Building_Blocks/05-indexes.md):

### Shard by term

Each shard owns a subset of terms ("a-m" on one, "n-z" on another). To search "hello world": find shards for "hello" and "world"; query both.

Pros:
- Each query hits only a few shards.
- Each shard's posting list is concentrated.

Cons:
- **Hot terms**: queries for "love" hit one shard hard.
- **Imbalance**: some terms are 1000× more common.

### Shard by tweet (document)

Each shard holds an inverted index for *its* documents. To search: query *every* shard; aggregate.

Pros:
- Balanced storage and writes.
- Easy to add capacity.

Cons:
- Every query is scatter-gather over all shards.
- Aggregator must merge and rank.

**Default**: shard by document. The fan-out cost is amortised across parallel shards; the hot-term problem is worse than the fan-out problem.

## Index updates

A tweet is posted → must be indexed quickly.

Approaches:

### Synchronous (on write path)

Block the tweet creation until indexed.
- Pros: fresh.
- Cons: adds latency to writes; index outage takes down posting.

### Asynchronous (via queue)

Tweet write → Kafka → indexer workers → inverted index.
- Pros: tweets posted instantly; indexing decoupled.
- Cons: a few seconds of lag.

**Default**: async via Kafka. The few-second lag is acceptable.

## Real-time vs near-real-time

For "search results include tweets from 5 seconds ago": **near-real-time**. Tweets indexed in a write-optimised structure (in-memory segments), merged into the main index periodically.

Twitter's "Earlybird" was a custom Lucene-derived system for this. Its trick: a separate fast-write recent-tweets index, queried alongside the main one.

## Query path

```
1. User searches "hello world."
2. Aggregator picks the query plan (which shards, which order).
3. Aggregator queries N shards in parallel.
4. Each shard runs its local inverted-index lookup, returns matching tweet_ids + scores.
5. Aggregator merges results, sorts by score / recency, fetches tweet bodies.
6. Returns top 20.
```

p99 latency target 200 ms. The bottleneck is the slowest shard's tail.

## Ranking

Scores are computed per-shard (TF-IDF, BM25) and merged. Modern: ML re-rank at the aggregator stage using features (likes, retweets, recency, user-graph distance).

For interview, mention:
- **Recency** primary signal.
- **Engagement** (likes, retweets, replies) as boost.
- **Author reputation** (followers, verified).
- **User personalisation** (social graph).
- **Spam filter** to deboost.

## Fault tolerance

**Each shard has 2+ replicas.** Reads can hit any replica; writes go to primary; replicate.

If a shard dies and replicas also die, you need to **rebuild** the index for that shard. Two options:

1. **Re-index from tweet storage**: iterate the underlying tweet DB; for each tweet that should be on this shard, re-extract terms. Slow but complete.
2. **Reverse index**: maintain a separate "TweetID → which shard" map. When a shard needs rebuild, fetch its tweet list; index them.

Twitter's Earlybird uses approach 2 with an Index-Builder server that holds the reverse map.

## Caching

Hot queries (trending searches) hit cache. Memcache / Redis stores recent query results.

LRU eviction. Hot queries can return in ~10 ms vs 100+ ms full-index lookup.

## What to deep-dive

- **Inverted index storage** — per-shard structure; in-memory + disk.
- **Sharding by document** — fan-out + aggregator pattern.
- **Asynchronous indexing pipeline** — Kafka → indexer workers.
- **Fault tolerance + rebuild** — reverse map for shard recovery.
- **Ranking** — TF-IDF baseline → ML re-rank.

## Pitfalls

- **Synchronous indexing** — couples tweet posting to index health.
- **Sharding by term** without considering hot-term skew.
- **No tail-latency control** — slowest shard kills p99.
- **No reverse map** — rebuild requires iterating the entire corpus.
- **Forgetting personalisation** — generic ranking returns spam-style content for relevance queries.

## Summary

| Decision | Choice |
|---|---|
| Index | Inverted index |
| Sharding | By document (tweet), fan-out + aggregator |
| Storage | In-memory for recent (~30 days) + on-disk for older |
| Updates | Async via Kafka → indexer workers |
| Freshness | ~seconds; merge memory + disk indices |
| Ranking | BM25 baseline + ML re-rank |
| Rebuild | Reverse index map |
| Cache | LRU for hot queries |

Twitter Search is the canonical "inverted index at scale" problem. **The senior moves: shard-by-document, async indexing, and the reverse index for rebuild**. With those three, you've covered the architecture.

Next: web crawler.
