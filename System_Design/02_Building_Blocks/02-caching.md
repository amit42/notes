# 2.2 — Caching

> Caching is the single biggest performance lever for read-heavy systems. The Backend tome's [3.5 Caching](../../Backend/03_Architecture_Scalability/05-caching.md) covers strategies, eviction, and invalidation in depth. This chapter adds the **system-design lens**: where to place caches, how big they need to be, and what fails when they're wrong.

## The cache hierarchy in a real system

```
   Browser cache               (per-user, ms; controlled by Cache-Control)
        ↓
   CDN edge cache              (regional, ms; for static + cacheable API)
        ↓
   Reverse-proxy cache         (datacenter, sub-ms; Varnish, nginx)
        ↓
   In-process app cache        (per-server, ns; Caffeine, Guava)
        ↓
   Distributed cache           (cluster-wide, ~1 ms; Redis, Memcached)
        ↓
   Database                    (source of truth, ~10-100 ms)
```

Each layer absorbs requests from the next. A well-tuned stack has 95%+ CDN hit rate for static, 80%+ Redis hit rate for hot data, and the DB sees only the residual.

## Application-server cache vs distributed cache

**In-process** (in the app server's own memory):
- Sub-microsecond access.
- Doesn't survive restarts.
- Doesn't coordinate across servers — each server has its own copy, which can diverge.
- Best for tiny, very hot data (config, feature flags, rendered fragments).

**Distributed** (Redis, Memcached, accessed over network):
- ~1 ms access.
- Survives app-server restarts.
- All app servers see the same value.
- Best for shared state (sessions, hot rows, query results).

**Two-tier hybrid**: each app server has a tiny in-process cache in front of Redis. Most modern apps do this. Be careful about consistency: the in-process layer can serve stale data for the TTL window even after Redis is invalidated. Pick a short TTL (seconds, not minutes) at the app tier.

## Sizing the cache

The textbook rule: **20% of items generate 80% of reads.** So cache the top 20% of keys.

```
cache_size = total_unique_items × 0.20 × bytes_per_item × overhead_factor
```

Where overhead_factor is ~1.3 for Redis (string overhead, hash-map slack).

For TinyURL with 1.7 B reads/day and 500-byte rows: 20% of unique hot URLs × 500 B ≈ tens of GB. Fits on one machine, but replicate for read scaling and HA.

For Twitter, you might cache the last 3 days of tweets (smallest window covering most reads): 100 M tweets/day × 3 × 300 B ≈ 90 GB. Fits in a small Redis cluster.

The exact percentage isn't sacred. **Measure hit rate** and iterate. If you're at 70% hit rate, add 50% more cache memory; if you're at 99% you can probably shrink.

## Cache key design

Get this right at the start; it's painful to change later.

```
user:42                       # whole user object
user:42:friends               # secondary access pattern
post:abc123                   # whole post
post:abc123:likes:count       # derived counter
session:tok_xyz               # session
feed:user:42:page:0           # feed page
search:"hello world":page:0   # query result
```

Rules:
- **Namespace by entity type** to avoid collisions.
- **Use a delimiter** consistently (`:` is conventional).
- **Embed the query parameters** that change the result (page, sort, filter).
- **Include a version** if your serialization might change: `user:v2:42`.
- **Avoid putting user-controlled data** in keys without sanitization (SSRF for caches isn't a thing, but key explosion is).

## Cache strategies

The five canonical strategies (the Backend tome explains each in detail):

| Strategy | When write | When read |
|---|---|---|
| **Cache-aside (lazy)** | Bypass cache; write DB; delete cache | Read cache; on miss, read DB and populate cache |
| **Read-through** | Same as cache-aside | Cache library handles DB read on miss |
| **Write-through** | Write cache and DB synchronously | Always read cache |
| **Write-back / write-behind** | Write cache; cache flushes to DB async | Always read cache |
| **Write-around** | Write DB only; bypass cache | Read cache; on miss, read DB (don't populate) |

**Default**: cache-aside. It's simple, the cache failure modes are obvious, and it's what most teams already do without realising it has a name.

## The hard problem: invalidation

Three options when underlying data changes:

1. **TTL-based** (passive) — set a TTL; the cache returns expired entries as misses. Stale up to TTL. Easiest.
2. **Explicit deletion on write** — application code deletes the cache entry on every write to the DB.
3. **Pub-sub invalidation** — write triggers an event that all caches subscribe to and act on. Used in big multi-region setups.

**Default**: combine (1) and (2). Set a TTL of "as long as you can tolerate" + delete-on-write for fast invalidation. Pure TTL invalidation is OK when staleness is cheap (likes, view counts); explicit invalidation matters when freshness matters (profile after edit).

### The cache-then-DB race

A classic bug:

```
Process A:  write DB(new value)
Process A:  delete cache
Process B:  read cache → miss
Process B:  read DB → still old value (replica lag, or pre-commit)
Process B:  populate cache(old value)
Process A:  primary now has new value; cache has old.
```

Fixes:
- Use single-flight (only one in-flight load per key).
- Add a short delay before re-populating after invalidation.
- Use change-data-capture (CDC) — the cache subscribes to DB write-ahead log directly and updates / invalidates atomically with commits.

## Cache stampede / thundering herd

A popular cached item expires; thousands of concurrent requests miss, all hammer the DB. The DB slows; more requests queue; cascade.

Three defences (in order of how much you should reach for them):

1. **Single-flight** — only one concurrent miss does the load; other requests wait. Built into many libraries; trivial to roll yourself with a per-key mutex.
2. **Probabilistic early expiration** — refresh slightly before TTL with some probability proportional to age. The "XFetch" algorithm.
3. **Stale-while-revalidate** — return the stale value while asynchronously fetching the fresh one. Standard in HTTP caches; great for read-heavy services.

If you take only one thing from this chapter into an interview: **mention single-flight as a defense against stampedes**. It's the #1 detail that distinguishes a senior answer from a textbook one.

## Cache as a source of failure

A cache is a *performance optimisation*, not a *correctness component*. But teams treat it as the latter, and then it fails:

- **Cache server goes down → DB is hit at 10× its provisioned load → DB falls over.** Mitigation: design app servers to gracefully degrade with cache unavailable (probably by failing fast or serving cached-but-stale fallback).
- **Cache fills with garbage** because a writer pushed huge values. Mitigation: cap value size at the cache.
- **Cache poisoning** — wrong value cached for everyone. Mitigation: validate values before cache.set; include version in key for canary changes.
- **Cache TTL is too long** — outdated data persists during an incident. Mitigation: kill-switch or flush command operators can hit.

## CDN — the edge cache

CDNs are caches at hundreds of edge nodes worldwide. They:

- Serve static assets (images, JS, CSS, video chunks) close to the user.
- Cache cacheable API responses for short TTLs.
- Absorb DDoS traffic before it reaches your origin.
- Terminate TLS near the user, reducing handshake RTT.

**Cache-Control headers** control CDN behaviour:

```http
Cache-Control: public, max-age=86400      # cache for a day in CDN + browser
Cache-Control: private, no-cache          # only the browser; revalidate every time
Cache-Control: no-store                   # don't cache anywhere
Cache-Control: s-maxage=300, max-age=10   # CDN 5min, browser 10s
```

For dynamic content: short s-maxage (10-60s) gives a CDN big absorption with low staleness. Use stale-while-revalidate to serve stale during fetch.

**Default CDN**: Cloudflare for small/medium, Fastly or CloudFront for large/programmable, Akamai for enterprise.

## Eviction policies

When the cache is full:

| Policy | Picks for eviction |
|---|---|
| **LRU** (Least Recently Used) | Oldest accessed key |
| **LFU** (Least Frequently Used) | Least-touched key |
| **TTL-only** | Items past TTL; no eviction otherwise (returns OOM on insert) |
| **Random** | Random key |
| **FIFO** | Oldest inserted |

**Default**: LRU. Redis offers approximate LRU + approximate LFU; both perform well. Don't agonise over the choice unless you've measured a problem.

## Cache placement decisions in an interview

When you're asked "where would you cache?" for a system, list:

- **CDN** for static and any cacheable API.
- **Edge / reverse proxy** for region-local cacheable responses.
- **App-server local** for tiny hot config.
- **Redis** for shared session, query results, hot rows.
- **DB query cache** — usually disable (it's a footgun; old MySQL query cache caused famous performance disasters).

Then say *what gets evicted first if memory is tight* — that's the senior signal.

## When *not* to cache

- **Strong consistency required.** Inventory, financial balances, ticket holds — never cache without explicit invalidate semantics.
- **Per-user, low-reuse data.** Hit rate near 0 means you're paying cache cost for no benefit.
- **Data that changes faster than the cache TTL can be invalidated.** Better to read DB.
- **Tiny data sets** where the DB has it in its own cache (Postgres shared_buffers).
- **Premature.** Profile first. Caching adds operational complexity; only buy it when measurement says so.

## Common pitfalls

- **Treating cache as a system of record.** It can disappear at any time. Always have the DB as truth.
- **Stampedes from synchronised TTLs.** If you set TTL=300 for everything, after a flush they all expire together. Add jitter: `ttl = 300 + random(0, 30)`.
- **Caching nulls inconsistently.** If a key exists in the DB now but didn't 5 minutes ago, did you cache the null? Use negative caching with short TTL.
- **Over-large values.** Caching a 5 MB rendered page wastes cache memory; cache the fragments.
- **Manual invalidation in many places.** Centralise; an out-of-band write you forgot to invalidate becomes a stale-data bug.
- **No metric on cache hit rate.** Without it you have no feedback loop for sizing or strategy.

## Summary

| Question | Default |
|---|---|
| Strategy? | Cache-aside |
| TTL? | As long as you can tolerate; seconds-hours typical |
| Invalidation? | TTL + explicit delete-on-write |
| Eviction? | LRU |
| Distributed cache? | Redis |
| Stampede defense? | Single-flight + jittered TTL + stale-while-revalidate |
| Edge cache? | CDN for everything cacheable |
| Hit-rate target? | 80%+ for hot reads; measure or you're guessing |

The hard part of caching is invalidation; the cheap-but-real win is sizing it adequately and serving the right keys. Two paragraphs of cache discussion can lift a system-design answer from B to A — especially if you name a stampede defence and a graceful-degradation strategy.

Next: data partitioning — how a system grows past one machine.
