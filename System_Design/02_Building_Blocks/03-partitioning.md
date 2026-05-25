# 2.3 — Data Partitioning and Sharding

> Partitioning (a.k.a. sharding) splits one big logical dataset across many physical machines. It's how systems grow past the limits of a single server's CPU, memory, and disk. Every interview at scale requires you to articulate **how you'd partition**. This chapter covers the three partitioning schemes, the rebalancing pain, and how to design IDs so partitioning is painless.

## Why partition

A single server has limits — CPU, RAM, disk, IOPS, network. Vertical scaling has a ceiling and downtime cost. After roughly:

- **~10 TB** of data, a single Postgres becomes painful.
- **~100 K writes/s**, you've maxed a single MySQL primary.
- **~1 M ops/s** of any kind, you're definitely sharded.

Partition early enough that the migration is a deliberate decision, not a fire drill.

## The three schemes

### Horizontal partitioning (sharding)

Rows go to different shards. The most common scheme.

```
shard_0:   user_id 1-1000000
shard_1:   user_id 1000001-2000000
shard_2:   ...
```

The mapping function — range, hash, or directory — distinguishes the variants below.

### Vertical partitioning

Tables go to different shards. Example: put `users` on one DB, `photos` on another, `messages` on a third.

Simple, but limited: each individual table still hits the single-server ceiling for that feature. Cross-table queries (joins) become application-level work. Most teams use vertical partitioning as a *first* step before horizontal — it's an easy way to scale by feature.

### Functional partitioning

Closely related to vertical: each service has its own database. This is the microservices default. The user-service owns the user DB, the orders-service owns orders, etc.

## Horizontal partitioning strategies

### Range-based

Each shard owns a contiguous range of the key.

```
shard_0: user_id 1 - 1M
shard_1: user_id 1M - 2M
```

Pros:
- Range queries are efficient (scan one or two shards).
- Easy to reason about.

Cons:
- **Hotspots**. If user_id is sequential and recent IDs are most active, the last shard gets all traffic.
- Adding capacity requires re-splitting ranges, which means data movement.

Use when: queries are range-based (time-series, lexicographic), and the key distribution is reasonably uniform.

### Hash-based

```
shard = hash(key) % N
```

Pros:
- Uniform distribution (assuming a good hash and reasonable keys).
- No hot ranges.

Cons:
- **Range queries scatter** across all shards.
- **Adding a shard remaps almost everything** (when N changes, `hash(key) % N` returns a different value for most keys). Solved by **consistent hashing** ([3.1](../03_Distributed_Systems_Theory/01-consistent-hashing.md)).

Use when: access is mostly point lookups by key; you can give up cheap range queries.

### Directory-based

A separate lookup service maps each key to its shard.

```
directory_service.lookup("user:42")  →  shard_3
```

Pros:
- Total flexibility — move any key to any shard.
- Easy rebalancing (just update the directory).

Cons:
- **Directory is itself a system to scale and make HA** (it's a single point of failure if you build it naively).
- One extra network hop per access.
- Cache-invalidation problems when the mapping changes.

Use when: data has very uneven distribution; you need to migrate hot keys without re-sharding everyone.

### Round-robin

`shard_i = i % N`. Trivially balanced for writes; useless for lookups (you don't know which shard has your data without scanning all). Used for write-only logs that you later batch-read.

### Composite

Combine techniques. Twitter shards by *tweet_id*, where tweet_id embeds *epoch_time + sequence*. This is effectively hash by ID for distribution, with timestamp embedded for range queries.

## Choosing the partition key

Get this wrong and you'll re-shard at 2 AM in 18 months. The rules:

1. **High cardinality.** The key has many distinct values. Don't shard by status (4 values) — you get 4 shards.
2. **Even distribution.** No single value dominates traffic. Don't shard by country_code if 60% of users are in the US.
3. **Locality** for common queries. Most queries hit one shard. Shard by user_id if you mostly query "user's stuff."
4. **Stability.** The key doesn't change. Don't shard by `last_modified_at`; rows would move.

Common keys:

| Application | Good key | Why |
|---|---|---|
| Social media | user_id | Most queries are "user's posts" |
| Photo storage | photo_id (with embedded user_id hint) | Spreads load; can locate by photo_id |
| Messaging | conversation_id | Both users' messages on same shard |
| E-commerce | account_id (tenant) | Multi-tenant isolation |
| Logs / time series | (date, source) | Time + source spreads |
| URL shortener | hash(short_code) | Lookups are by short_code |

## ID design — the under-appreciated lever

Distributed-friendly IDs unlock partitioning without surprises. Two canonical patterns:

### Snowflake-style IDs

64-bit, structured:

```
[ 1 bit unused ][ 41 bits timestamp ][ 10 bits machine ][ 12 bits sequence ]
```

- Sortable by time (the timestamp prefix).
- Unique across machines (the machine ID).
- Generated locally (no coordination).
- Tells you when and where it was created.

Twitter, Discord, Instagram all use variants of this.

### KGS (Key Generation Service)

A central service pre-generates a pool of IDs (e.g., 6-character base62 strings) and hands them out on request. Used by TinyURL, Pastebin.

- No prediction (good for short URLs).
- Removes ID collisions.
- Adds a service to operate.

Replicate the KGS, cache a batch per app server, and you have a robust ID generator.

## Rebalancing — the painful operation

Suppose you have 4 shards and you need to add a 5th.

With naive `hash % N`:
- N=4 → N=5 means **80% of keys change shard**. Migration is a multi-hour outage at scale.

With consistent hashing:
- Adding a node moves ~1/N of keys. For N=5, that's ~20%. Background migration; no downtime.

With virtual nodes:
- Each physical node owns many ring positions. Adds an extra layer; migrations are smoother and more uniform.

**Default**: design for consistent hashing from day 1, even if you start with one shard. The cost is negligible; the benefit (no painful re-shard) is huge.

## Cross-shard queries — what they cost

Once data is sharded, queries that touch multiple shards become *scatter-gather*: ask every shard, merge results.

- **Latency** = slowest shard, not average. p99 of one shard becomes p50 of the scatter-gather.
- **CPU** scales with shard count: more shards = more parallel work but more aggregation.
- **Result merging** costs RAM in the aggregator.

Mitigations:
- **Pre-compute** the aggregate so you don't scatter-gather at request time (e.g., Twitter's pre-computed timelines).
- **Co-locate** related data on the same shard via a smart partition key.
- **Denormalize** so the join isn't needed.
- **Limit fan-out** with a sharding scheme that lets you target one shard for common queries.

### Joins across shards

Basically don't. The fixes:

1. **Denormalise** — embed the joined fields. Costs storage, gives back join cost.
2. **Application-level join** — fetch both sides separately and merge. Works for two small result sets.
3. **Materialised view** — pre-compute the join, store on a single shard. Stale by definition.

In Cassandra/DynamoDB, joins are simply not a primitive. The data model is shaped by your query pattern.

### Referential integrity

Foreign keys across shards aren't enforced. Application code must:

- Validate before writes ("the user_id exists on shard X").
- Run periodic cleanup of dangling references.
- Use sagas or compensating transactions for cross-shard consistency.

## Hot shards / hot keys

Even a well-chosen partition key can develop hotspots:

- Celebrity user with 100M followers.
- Trending hashtag.
- Promotional campaign that creates a single hot key.

Mitigations:

- **Detect at runtime**: monitor per-key QPS; alert when a key exceeds threshold.
- **Cache the hot key** in front of the shard.
- **Split the hot key**: a key like `tweet:trending:#superbowl` becomes `tweet:trending:#superbowl:0..63` randomised.
- **Replicate the hot key** across more shards; read from any replica.
- **Reverse-shard**: for write-heavy hot keys, shard by *secondary* attribute (e.g., for a hot user's tweets, shard by tweet_id within their data so writes spread).

## Partitioning in practice — what each system gives you

| System | Sharding | Rebalancing |
|---|---|---|
| **Cassandra** | Partition key + consistent hashing with virtual nodes | Adds/removes nodes online; streams data |
| **DynamoDB** | Partition key (with optional sort key) | Fully managed; AWS rebalances behind the scenes |
| **MongoDB sharded** | Shard key; range or hash | Chunk balancer moves data in the background |
| **Vitess (MySQL)** | Keyspace + sharding scheme | Built for online resharding |
| **Postgres (vanilla)** | Application-level; no built-in shard manager | Manual; teams use Citus, AWS Aurora limitless, or roll their own |
| **Spanner / CockroachDB** | Automatic range-based + leader balancing | Automatic re-splitting and rebalancing |
| **Kafka** | Topic partitions (set at topic creation) | Add brokers; partitions can be reassigned online |
| **Elasticsearch** | Shards per index (set at creation) | Reshard requires reindex |
| **HBase** | Region splits (auto) | Auto by region server |

**Default in 2026**: pick a database that handles sharding for you (Cassandra, DynamoDB, Spanner, Vitess). Application-level sharding over a vanilla Postgres is a project, not a feature.

## When *not* to partition

- **You don't have to yet.** A single Postgres on a modern instance handles tens of TB and tens of K writes/s. Sharding is operationally expensive — defer it.
- **Your query patterns are all join-heavy.** Sharding wrecks joins; rethink the data model first.
- **Your access is uniformly distributed and small.** A multi-tenant SaaS at 1 K users on small data probably doesn't need it.
- **You can scale vertically further.** Sometimes a bigger box is the right answer for two more years.

## Common pitfalls

- **Picking a low-cardinality key.** "Shard by country" → 200 shards, 50% in 5 countries.
- **No plan for adding shards.** Hash % N doesn't tolerate N changing.
- **Cross-shard transactions everywhere.** Your design has implicit two-phase commits and you don't know it.
- **Ignoring the operational tax.** 64 shards = 64 backups, 64 monitoring dashboards, 64 versions to upgrade.
- **Premature partitioning.** A 10 GB dataset doesn't need 16 shards.
- **Forgetting metadata sharding.** You sharded your data, but your metadata DB (catalog, directory) is single-instance.

## Summary

| Question | Default |
|---|---|
| Scheme? | Hash-based with consistent hashing |
| Key? | High-cardinality, locality-friendly, stable |
| When? | When single-node ceiling is approaching, not before |
| Rebalancing? | Use a system that supports online resharding |
| Cross-shard joins? | Denormalise; design data model around access |
| ID generation? | Snowflake or KGS; embed timestamp + shard hint |
| Hot keys? | Detect, cache, split, replicate |

Sharding is one of the highest-leverage system-design choices and one of the most expensive to get wrong. Pay attention to the key choice; pay even more attention to making rebalancing operationally feasible.

Next: replication — partitioning's sibling.
