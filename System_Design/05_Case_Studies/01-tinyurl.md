# 5.1 — TinyURL (URL Shortener)

> The simplest "interesting" system-design problem. Easy to scope; introduces sharding, caching, ID generation, and the read-heavy pattern that recurs in 80% of real systems. If you can't drive this problem confidently in 30 minutes, work this case until you can.

## Requirements

**Functional**:
- Given a long URL, return a short alias (e.g., `tinyurl.com/abc123`).
- Visiting the short URL redirects to the long URL.
- Optional: user-specified custom alias.
- Optional: expiration time.

**Non-functional**:
- High availability (downtime breaks every redirect).
- Low latency for redirects (< 100 ms).
- Short URLs must be unguessable (no sequential IDs).

**Out of scope** (call this out!): analytics dashboards beyond basic click counts, abuse detection, user accounts beyond API keys.

## Capacity estimation

Standard assumptions: 500 M new URLs/month, 100:1 read:write ratio.

- **Write QPS**: 500M / (30 × 86400) ≈ **200/s** average; ~600/s peak.
- **Read QPS**: 100 × 200 = **20K/s** average; ~60K/s peak.
- **Storage** (5 years): 500M × 12 × 5 = 30 B entries × 500 bytes = **15 TB**.
- **Cache** (20% of reads): 20% × 1.7B daily reads × 500 B ≈ **170 GB**.
- **Bandwidth**: writes ~100 KB/s; reads ~10 MB/s. Modest.

This is read-heavy. The optimisation point is the read path.

## API

```
POST /shorten
  { url, custom_alias?, expire_date?, api_key }
  → { short_url }

GET /:alias
  → 302 redirect to long URL
  (no API key needed; public)

DELETE /:alias
  (with api_key auth, only the creator)
```

## Data model

Single table is fine:

```
URLs:
  short_key:      VARCHAR(8) PRIMARY KEY     # the alias
  long_url:       TEXT                       # destination
  creator_id:     INT (nullable)
  created_at:     TIMESTAMP
  expires_at:     TIMESTAMP (nullable)
```

Optional `Users` table for API-key holders, quotas, billing.

## Generating the short key

Two approaches; both are interview-worthy.

### Approach A — Hash and truncate

Hash the long URL (MD5, SHA-256), base62-encode, take first 7-8 chars.

Pros: stateless, no central service.
Cons:
- Same URL → same key (might not be what users want).
- Collisions: rare for 7 base62 chars (62^7 ≈ 3.5 T) but possible. Handle by re-hashing with salt.
- Doesn't support custom aliases naturally.

### Approach B — KGS (Key Generation Service)

A dedicated service pre-generates 7-char base62 strings (62^7 ≈ 3.5T → plenty) and hands them out.

```
KGS:
  - generated_keys (UNUSED) table: pre-filled with random keys
  - used_keys table: keys handed out
  - in-memory batch of ~10K keys, refilled from DB
```

App servers request a batch of 1000 keys from KGS, use locally, refill when low.

Pros:
- No collisions ever.
- Custom aliases handled separately (check used_keys for conflict).
- Trivial: just hand out the next key.

Cons:
- KGS is a SPOF. Solution: 2 replicas (active-passive), or pre-shard the key space (KGS A generates even-prefixed, KGS B generates odd-prefixed).
- Some keys "wasted" if app server crashes with un-used keys in memory. With trillions available, doesn't matter.

**Default for interview**: KGS. It's the cleaner answer; mention both, justify the choice.

## High-level architecture

```
[Client] ─► [CDN] ─► [Load Balancer (L7)] ─► [App Servers (stateless)]
                                                   │
                                ┌──────────────────┼─────────────────┐
                                ▼                  ▼                 ▼
                          [Redis cache]      [URLs DB]            [KGS]
                                                   │
                                              (sharded)
```

- **CDN** in front to absorb redirect traffic geographically — but redirects are tiny, mostly CDN doesn't help unless you serve real content too.
- **LB** at L7.
- **App servers** stateless; auto-scaling.
- **Redis cache** for hot URLs (170 GB; 2-3 replicas for HA).
- **URLs DB** sharded by `short_key` (hash partitioning, consistent hashing).
- **KGS** as a separate service (5 nodes, even/odd split).

## Database choice

15 TB of small, key-lookup-only data with no relations. **NoSQL** fits perfectly:

- **DynamoDB** (managed; "infinite" scale).
- **Cassandra** (self-hosted; tunable consistency).
- **Aurora MySQL/Postgres** with sharding if you prefer SQL — works fine at this scale with effort.

**Default**: DynamoDB if cloud-friendly; Cassandra if you want self-hosted.

## Sharding strategy

Shard by **hash(short_key)** with consistent hashing — uniform distribution; simple; no hotspots from sequential growth.

Don't shard by created_at — that creates hot recent shards.

## Caching

Hot keys are accessed millions of times; cold keys never. Cache the top 20%.

- **Redis** cluster with ~256 GB total memory (sized 1.5× to allow growth).
- TTL: a few hours (URLs rarely change; long TTL OK).
- **Cache-aside** with single-flight on miss.

Hit rate target: 90%+. With that, DB only sees ~6K reads/s peak — easy.

## Read path

```
1. GET /abc123 hits LB → app server.
2. App checks Redis: `url:abc123`.
   - Hit → 302 redirect.
3. Miss → DB lookup (sharded by hash(abc123)).
4. If found → populate cache; 302 redirect.
5. If not found → 404.
```

Average latency target: < 50 ms (CDN + Redis hit path).

## Write path

```
1. POST /shorten with long URL.
2. App requests a key from KGS (or uses a cached batch).
3. App writes (short_key, long_url, ...) to DB.
4. App returns the short URL.
5. (Optional) cache the new key so the next read is hot.
```

## Purging / expiration

Lazy + scheduled cleanup:

- On any read of an expired URL, return 404 and delete inline.
- Background job runs nightly to remove expired rows.
- Reuse the short_key (push back to KGS's unused pool).

## Analytics

If "click count per URL" is required:

- **Don't increment a counter on each click** (write amplification; hot keys).
- Instead, log clicks to a queue (Kafka), aggregate offline in batches, update a counter.
- Or use Redis HyperLogLog for unique-visitor approximate counts.

For "where do clicks come from" / "what time of day" — funnel into a data warehouse (BigQuery, Snowflake) and query offline.

## Security and abuse

- **API keys with rate limits** prevent abuse (see [5.9 Rate Limiter](./09-rate-limiter.md)).
- **Malicious URL scanning**: integrate with Google Safe Browsing or similar to refuse known-bad URLs.
- **Phishing-target URLs**: optional warning interstitial for redirects to flagged domains.

## Failure modes to discuss

- **KGS down**: app servers fall back to their local batch (lasts hours); KGS has standby.
- **Cache down**: app servers degrade to DB; DB might tip over → degrade further to "503 retry."
- **One shard down**: redirects for that shard's keys 404; other 90%+ of traffic fine.
- **Hot key (one viral URL)**: cache absorbs it; if it's so hot it saturates one Redis shard, replicate that key to multiple Redis nodes.

## What to deep-dive in an interview

Pick one or two:

- **KGS design** — central pool, batching, even/odd split, failure handling.
- **Sharding** — consistent hashing; how a new node joins.
- **Cache strategy** — what we cache; TTL; stampede defense.
- **DB choice** — DynamoDB vs Cassandra vs sharded SQL.
- **Analytics pipeline** — Kafka → S3 → batch ETL → warehouse.

## Common pitfalls

- **Using auto-increment IDs**: predictable; users guess each other's URLs.
- **No cache**: 20K reads/s straight to DB; expensive and slow.
- **Caching with infinite TTL**: deleted URLs still resolve via cache.
- **Sharding by sequence (insertion order)**: last shard hot.
- **No abuse / rate limit**: someone fills the keyspace with spam.

## Summary

| Decision | Choice |
|---|---|
| ID generation | KGS, base62, 7 chars |
| Storage | DynamoDB or Cassandra, sharded by hash(short_key) |
| Cache | Redis cluster, ~170 GB, cache-aside, TTL hours |
| Read path | CDN → LB → app → cache → DB |
| Read:write | 100:1; optimise reads |
| Analytics | Queue clicks; batch aggregate |
| Abuse | API keys + rate limits |

TinyURL is the simplest interview problem; that's why it shows up. Drive it with the framework: requirements → estimate → API → model → high-level → sharding deep-dive → bottlenecks. A clean 30-minute walk-through here means you can do harder problems by composition.

Next: Pastebin — TinyURL's content-storing cousin.
