# 3.5 — Caching

> **Caching** is keeping a copy of expensive-to-compute data in fast storage, so subsequent requests can read it without redoing the work. It's the single biggest performance lever for read-heavy systems. The hard part isn't adding a cache — it's **invalidating** it correctly.

> "There are only two hard things in computer science: cache invalidation and naming things." — Phil Karlton

## Why cache

Caching wins on three axes:

1. **Latency** — reading from memory is ~100x faster than reading from disk; reading from local memory is ~1000x faster than reading from a remote service.
2. **Throughput** — every cache hit is a database query that didn't happen.
3. **Cost** — fewer DB queries = smaller DB needed.

The cost: complexity. Caches go stale; the data in cache might not match the source of truth.

## Where caches live

Caches stack at multiple layers — each closer to the user is faster (but smaller and more local):

```
   Client browser cache         (per-user, ms latency)
            ↓
   CDN edge cache               (regional, ms latency)
            ↓
   Reverse-proxy cache (Varnish, NGINX)   (per-DC, sub-ms)
            ↓
   In-process application cache (per-server, sub-ms, fastest)
            ↓
   Distributed cache (Redis, Memcached)    (shared, ~1ms)
            ↓
   Database                     (source of truth, ~10-100ms)
```

A well-designed system uses **multiple layers**. Browser caches static assets; CDN caches them once per region; app server caches hot keys; only on a full miss does the request hit the database.

## What to cache

Good candidates:

- **Read-heavy, write-rare data** — user profiles, product catalogs, configuration.
- **Expensive computations** — aggregations, rendered HTML, ML predictions.
- **External API responses** — third-party data that doesn't change often.
- **Session data** — small per-user state.

Bad candidates:

- **Write-heavy data** — invalidation churn outweighs benefit.
- **Per-user, rare-access data** — low hit rate.
- **Data where staleness is dangerous** — financial balances, inventory counts, security tokens (be careful).

Rule of thumb: **the higher the read:write ratio, the more caching helps**.

## Cache strategies

How and when does data enter / leave the cache?

### Cache-aside (lazy loading)

```python
def get_user(user_id):
    user = cache.get(f"user:{user_id}")
    if user is None:
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        cache.set(f"user:{user_id}", user, ttl=300)  # 5 min TTL
    return user
```

Most common pattern.

✓ Only cache what's read.
✓ Cache miss = simply fall through to DB.
✗ First request after a write must miss (data stale until next read).

### Read-through

The cache itself fetches from the backing store on miss. Application just asks the cache.

```python
user = cache.get_or_fetch(f"user:{user_id}", lambda: db.query(...))
```

✓ Application logic doesn't know about misses.
✗ Requires a cache layer that supports it (some Redis libraries; some ORMs).

### Write-through

Every write goes to the cache **and** to the database synchronously.

```python
def update_user(user_id, data):
    db.update(user_id, data)
    cache.set(f"user:{user_id}", data)   # keep cache in sync
```

✓ Cache is always fresh.
✗ Writes are slower (two stores to write).
✗ Wastes cache space on rarely-read writes.

### Write-back (write-behind)

Writes go to the cache; cache eventually persists to the DB.

✓ Very fast writes.
✗ Data loss risk if cache crashes before persisting.

Used in: write-heavy workloads where some loss is acceptable (analytics counters, leaderboards).

### Write-around

Writes go straight to the DB, bypassing the cache. The cache only fills on reads (cache-aside style).

✓ Avoids polluting cache with write-once-read-never data.

## Eviction policies

Caches have finite size. When full, the cache evicts something to make room:

| Policy | What it evicts |
|---|---|
| **LRU** (Least Recently Used) | Oldest accessed item |
| **LFU** (Least Frequently Used) | Least-often accessed item |
| **FIFO** | Oldest inserted item |
| **TTL** | Items past their TTL (not strictly eviction, but expiration) |
| **Random** | Random item — surprisingly OK, simpler |

Most caches use **LRU** as default. Redis offers all of the above as configuration options.

## TTL — expire items by time

Set a **time-to-live** per key. The cache returns expired items as misses.

```python
cache.set("user:42", user_data, ttl=300)   # expires in 5 minutes
```

TTL is the easiest invalidation mechanism — set it and forget it. Trade-off: stale data lives for up to TTL after the underlying source changes.

**Pick TTL based on tolerable staleness**:

| Data | Reasonable TTL |
|---|---|
| Live inventory counts | 1-10 seconds |
| User profile | 5-60 minutes |
| Product catalog | 1-24 hours |
| Static content (images) | days to years |

## Cache invalidation — the hard problem

When the underlying data changes, you need to either:

1. **Update the cache** with the new value (write-through), or
2. **Delete the cached entry** so the next read refreshes it (cache-aside + explicit invalidation), or
3. **Wait for the TTL to expire** (passive invalidation).

The complication: many systems have **multiple cache layers**, and you need to invalidate all of them.

### Common invalidation patterns

**Explicit deletion on write**:
```python
def update_user(user_id, data):
    db.update(user_id, data)
    cache.delete(f"user:{user_id}")     # next read re-populates
```

**Cache-then-DB consistency challenges**:

What if:
1. Process A writes "new value" to DB.
2. Process A deletes cache.
3. Process B reads from cache → miss → reads old value (DB hasn't yet propagated to replicas?) → re-populates cache with old value.
4. DB primary has new value; cache has old.

To avoid: write to cache **after** DB write completes, and use single-flight to dedupe concurrent fills.

### Cache stampede / thundering herd

When a popular cached item expires, many concurrent requests miss simultaneously, all hammer the DB to refresh. The DB slows down. More requests pile up. Cascade failure.

Defenses:

- **Probabilistic early expiration**: refresh slightly before TTL with some probability.
- **Mutex / single-flight**: only one concurrent miss does the work; others wait.
- **Stale-while-revalidate**: serve stale data while async-refreshing.

## Distributed caching — Redis and Memcached

For caches shared across multiple app servers, you need a network-accessible cache. The two dominant options:

### Memcached

- Simple key-value store.
- LRU eviction.
- Multi-threaded.
- No persistence — pure cache.
- Reliable, boring, fast.

### Redis

- Much richer data structures (strings, hashes, lists, sets, sorted sets, streams, geo, JSON).
- LRU/LFU/random eviction options.
- Optional persistence (RDB snapshots + AOF logs).
- Single-threaded for core operations (predictable performance).
- Also used as a database, message broker, etc.

For most teams in 2026: **default to Redis**. It does everything Memcached does plus much more. Use Memcached only if you have a specific reason (extreme simplicity, multi-threaded perf, vendor inertia).

## CDN caching — the edge layer

CDNs (Content Delivery Networks) cache content at servers distributed worldwide:

```
Client (Mumbai) → Mumbai edge cache → origin server (US-East)
```

The Mumbai cache holds copies of common content. Most requests are served from there — fast (< 50ms) and never hit your origin.

**Cache-Control headers** tell the CDN (and browsers) how to cache:

```http
Cache-Control: public, max-age=3600          # cache for 1 hour anywhere
Cache-Control: private, no-cache             # only the user's browser can cache; revalidate every time
Cache-Control: no-store                      # don't cache at all (sensitive data)
```

**ETag** and **Last-Modified** headers let clients revalidate without re-downloading:

```http
ETag: "abc123"   # if-none-match next time
```

If the resource hasn't changed, the server returns **304 Not Modified** with no body — saves bandwidth.

## A real cache stack

For a typical product:

| Layer | What | Hit rate target |
|---|---|---|
| Browser cache | static assets | very high |
| CDN | static + cacheable API responses | high (95%+) |
| App-server in-memory | hot config, computed values | medium |
| Redis | session data, query results | medium-high |
| Database | source of truth | low (everything else missed) |

Each layer takes traffic the next one would have served. The DB sees only the residual.

## When caching makes things worse

Honest caveats:

- **Stale data bugs** — users seeing yesterday's price because the cache hasn't expired.
- **Cache poisoning** — wrong data cached for everyone (set a key once, serve it for the TTL).
- **Cache stampedes** — popular keys expiring at the same time crash backends.
- **Cache as a SPOF** — if Redis goes down and the app doesn't gracefully degrade, the site goes down.

Always design for "cache might be empty / wrong / down" — degrade to DB if it is.

## When not to cache

- Strong consistency required (financial state, inventory deductions).
- Per-user data that's rarely re-read.
- Data that changes faster than the cache can be invalidated.
- Anywhere the engineering complexity of keeping cache fresh > the performance benefit.

Don't cache prematurely. Profile first; add caching where it actually helps.

## The summary

| Question | Answer |
|---|---|
| Cache strategy default | Cache-aside |
| TTL default | "as long as you can stand" — typically minutes to hours |
| Invalidation default | Explicit deletion on write |
| Layer order | Browser → CDN → app → Redis → DB |
| Eviction default | LRU |
| Distributed cache default | Redis |
| Stampede defense | Single-flight + early refresh |
| Don't cache | Strongly-consistent, write-heavy, sensitive data |

Caching is one of those topics where the *concepts* are simple but the *operations* are subtle. Practice on a small system before you trust yourself on a big one.

Next: message queues — moving work out of the request path.
