# 2.5 — Indexes

> An index is a data structure that lets you find rows fast. Without indexes, every query is a full table scan. With them, you trade write speed and storage for read speed. This chapter covers the basics, the write-cost trade-off, and the **inverted index** that powers every search system from Google to Twitter Search.

## What an index is

A library card catalog is the canonical analogy. The catalog isn't the books; it's a sorted list of (title → shelf location). Looking up a book by title goes through the catalog (fast) instead of walking the stacks (slow).

In a database, an index on column X is a sorted structure (usually a **B-tree** or **LSM tree**) holding (X-value → row-pointer). The query planner uses it to seek directly to the row instead of scanning the table.

For a 1 TB table with no index, finding one row is a 1 TB scan. With an index, it's a few B-tree node reads — maybe a few KB.

## When to add an index

Index a column when:
- It's frequently used in `WHERE` clauses (`WHERE user_id = ?`).
- It's used in `ORDER BY` for large result sets.
- It's used in `JOIN` predicates.
- It enforces uniqueness (`UNIQUE` index).

Don't index a column when:
- The table is tiny (the planner will table-scan anyway, faster).
- The column has very low cardinality (a boolean column on a million-row table has two index entries; useless).
- The column is rarely queried but frequently written (every write pays index cost).

## The write-cost trade-off

Each `INSERT`, `UPDATE` (of an indexed column), and `DELETE` must update every index on the table:

```
INSERT INTO users (id, name, email, country)
  → writes 1 row to the table
  → updates index on id
  → updates index on email
  → updates index on country
```

A table with 10 indexes has 10× the write work. For write-heavy systems, indexes can become the bottleneck.

Rule of thumb:
- **Read-heavy table**: many indexes are fine. Add anything that helps.
- **Write-heavy table**: ruthlessly minimal indexes. Only the access patterns that *must* be fast.

## Compound (multi-column) indexes

```sql
CREATE INDEX idx_user_post_date ON posts (user_id, created_at DESC);
```

This index can serve queries on `user_id` alone *or* on `(user_id, created_at)` together. It cannot serve queries on `created_at` alone — the index is sorted by `user_id` first.

The order matters: put the more-selective column first if you do queries on the prefix; put the most common equality predicate first.

For "give me user 42's last 20 posts sorted by date" this compound index makes it a single index seek + 20-row range scan. Without `created_at` in the index, the DB seeks to user 42's posts then sorts them in memory.

## Covering indexes

If your query only reads columns that are *in* the index, the DB can answer from the index alone and never touch the table. This is a **covering index**.

```sql
SELECT user_id, name FROM users WHERE user_id = 42;
-- if there's an index on (user_id, name), this is index-only.
```

Faster, but the index is larger. Trade-off again.

## Clustered vs non-clustered

- **Clustered index**: the table is *physically stored in index order*. Reading a range is sequential — fast. Only one clustered index per table (you can only sort the data one way). Default in MySQL/InnoDB; the primary key.
- **Non-clustered (secondary) index**: a separate structure pointing to row locations. Many per table.

Postgres uses heap tables (no clustered index by default) but supports `CLUSTER` to reorder. CockroachDB / Spanner are clustered by primary key by design.

## LSM-tree indexes

For write-heavy workloads, B-trees suffer from random I/O on update. LSM (Log-Structured Merge) trees:

- Buffer writes in memory (memtable).
- Flush to immutable sorted files on disk (SSTables) when full.
- Periodically compact files in the background to maintain sorted order.

Reads can hit memtable + several SSTables; **Bloom filters** ([3.5](../03_Distributed_Systems_Theory/05-bloom-filters.md)) on each SSTable skip the ones that definitely don't have the key.

LSM-trees power Cassandra, RocksDB, LevelDB, HBase, Bigtable.

Trade-off:
- ✓ Fast writes (sequential I/O, batched).
- ✗ Slower reads (must check multiple files).
- ✗ Background compaction can spike CPU/IO.

Use B-trees for balanced workloads; use LSM for write-heavy (logs, time-series, telemetry).

## The inverted index — how search works

An **inverted index** maps each *term* to the list of *documents* that contain it.

```
"hello"  → [doc 7, doc 42, doc 99, doc 105]
"world"  → [doc 42, doc 99, doc 200]
```

Query "hello AND world" intersects the two lists: doc 42 and doc 99.

Components of a real inverted index:

- **Tokenizer** — splits text into terms (handles punctuation, case, multi-word phrases).
- **Stop-word removal** — drop "the," "a," "and."
- **Stemming** — "running," "ran," "runs" all map to "run."
- **Posting list** — sorted document IDs per term.
- **Term frequency / IDF** — for ranking.

Storage cost: for English, ~10-30% of the document corpus size.

Examples:
- Lucene (the engine inside Elasticsearch, Solr).
- Twitter's Earlybird (real-time tweet index).
- Postgres GIN indexes.

### Sharding an inverted index

Two strategies (covered in [5.10 Twitter Search](../05_Case_Studies/10-twitter-search.md)):

1. **Shard by document**: each shard holds an inverted index for its documents. Queries fan out to all shards; aggregate.
2. **Shard by term**: each shard holds the posting list for a subset of terms. Queries hit only the shards holding the query terms. Hot terms become hot shards.

Most production systems shard by document (Twitter, ES default) because it balances load better and parallelises naturally.

## Specialised indexes

| Index type | What it's for |
|---|---|
| **B-tree** | Ranged, ordered access — the default |
| **Hash** | Equality only; fast lookup, no range |
| **GIN** (Generalised Inverted) | Full-text search, JSONB, array operations in Postgres |
| **GiST** | Geometric, range, custom data types |
| **R-tree** | Spatial — bounding boxes, points |
| **QuadTree** | 2D spatial subdivision (Yelp, Uber — see [5.13](../05_Case_Studies/13-yelp.md)) |
| **Geohash** | Spatial encoded as 1D string |
| **Bitmap** | Low-cardinality columns; data warehouses |
| **Bloom filter** | "Definitely not in set" check; per-SSTable in LSM |
| **Vector** | ANN (approximate nearest neighbor); ML embeddings (pgvector, Pinecone) |

## Indexes and writes — the cost

Concrete numbers for a typical Postgres setup:

- A table with no indexes: insert ~100K rows/s on commodity SSD.
- One non-clustered index: ~50K/s (2× cost).
- Five indexes: ~10K/s (10× cost).

If you don't need fast reads on a column, don't index it. Audit your indexes; drop unused ones (Postgres `pg_stat_user_indexes` shows usage).

## Partial and expression indexes

Index only a subset of rows:

```sql
CREATE INDEX idx_active_users ON users (email) WHERE deleted_at IS NULL;
```

Smaller index, faster lookup for the common "active" query. Works in Postgres, SQL Server.

Index a computed expression:

```sql
CREATE INDEX idx_lower_email ON users (LOWER(email));
```

Lets `WHERE LOWER(email) = ?` use the index without full scan.

## When to skip the index

- **Tiny table** (under ~10K rows): table scan is faster than index lookup.
- **Very low cardinality** column (boolean, status with 3 values): index is useless.
- **Write-only or rarely-read** columns: index cost without payoff.
- **Frequently-updated columns**: every update rewrites the index.

Use `EXPLAIN ANALYZE` (or your DB's equivalent) to verify the index is actually used.

## Common pitfalls

- **Indexing everything "to be safe."** Each index taxes writes; collectively they bury write performance.
- **Forgetting compound index column order.** `(user_id, date)` and `(date, user_id)` are different indexes with different uses.
- **Functions in WHERE clauses defeating indexes.** `WHERE LOWER(email) = ?` doesn't use `idx_email`; needs an expression index.
- **Out-of-date statistics.** Query planner picks bad plans; `ANALYZE`.
- **Too-wide covering indexes.** Cover a query that's run 100×/day; cost storage and write speed forever.
- **No index for the obvious query.** Auditing slow queries reveals the missing one.
- **Forgetting LSM compaction cost.** Cassandra-style writes are cheap until compaction spikes CPU.

## Summary

| Question | Default |
|---|---|
| Default index type? | B-tree |
| Index every WHERE column? | No — index the high-cardinality, frequently-queried ones |
| Compound order? | Most-selective or most-equality-used first |
| For full text? | Inverted index (GIN, Elasticsearch) |
| For spatial? | R-tree, QuadTree, geohash |
| Write-heavy? | LSM tree (Cassandra, RocksDB) |
| Audit? | Find unused indexes; drop them |

Indexes are how you turn a database from a search-engine to a hash-table. Use them, but **don't over-use**: every index is a cost paid on every write forever.

Next: proxies and API gateways — the connectors between everything else.
