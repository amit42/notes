# 6.1 — Recurring Design Patterns

> Across the case studies in Chapter 5, the same patterns recur. Once you see them, every new problem becomes a composition: "this is Twitter's timeline + Pastebin's metadata-blob split + Ticketmaster's lock pattern." This chapter is the catalogue.

## 1. Metadata + Blob Split

**Pattern**: small structured rows in a fast DB; large opaque content in object storage.

**When**: any time you store user-uploaded content > 1 KB — files, photos, videos, pastes.

**Why it works**: DBs are tuned for small indexed rows; object stores are tuned for cheap durable bytes. Combining them gives both. Avoids:
- DB rows bloating indexes.
- Cache filling with blob bytes instead of metadata.
- Expensive per-GB DB storage cost.

**Examples**: [Pastebin](../05_Case_Studies/02-pastebin.md), [Instagram](../05_Case_Studies/03-instagram.md), [Dropbox](../05_Case_Studies/04-dropbox.md), [YouTube](../05_Case_Studies/07-youtube.md), Messenger media.

**Implementation**:
```
DB row:    paste_id, content_url=s3://bucket/key, size, created_at, ...
Storage:   s3://bucket/key → the actual bytes
```

Use signed URLs for direct client downloads to avoid proxying through your servers.

## 2. ID Generation: KGS or Snowflake

**Pattern**: globally unique IDs, generated without coordination, with embedded metadata (timestamp, shard hint).

**When**: any system that needs IDs at scale and must avoid the auto-increment-on-shard bottleneck.

**Two flavours**:

- **KGS (Key Generation Service)**: pre-generate a pool of short random strings; hand out. Used for [TinyURL](../05_Case_Studies/01-tinyurl.md), [Pastebin](../05_Case_Studies/02-pastebin.md).

- **Snowflake**: 64-bit ID = `[timestamp][machine_id][sequence]`. Used for [Twitter](../05_Case_Studies/06-twitter.md), [Instagram](../05_Case_Studies/03-instagram.md), Discord.

**Why it works**:
- No coordination per ID (Snowflake) or batched coordination (KGS).
- Sortable by time (Snowflake).
- Shard hint embedded means you know which shard from the ID alone.

**Pitfall**: KGS is a SPOF unless replicated; Snowflake needs clock-skew protection.

## 3. Shard by Hash with Consistent Hashing

**Pattern**: distribute data by `hash(key)` onto a ring with virtual nodes.

**When**: anywhere data outgrows one machine.

**Why it works**:
- Uniform distribution (with good hash + vnodes).
- Adding/removing a node only moves 1/N of data.
- No central coordination needed.

**Examples**: Cassandra, DynamoDB, Redis Cluster, every modern distributed cache.

**Pitfall**: range queries scatter across shards; hot keys still possible (need a separate hot-key strategy).

## 4. Read-Heavy → Cache + Replicate + CDN

**Pattern**: every layer between the user and the DB is a chance to absorb reads.

```
Client → Browser cache → CDN → Reverse proxy → App cache → Distributed cache → DB
```

**When**: read:write ratio > ~10:1 (most consumer products).

**Implementation**:
- CDN for static assets and cacheable APIs (Cache-Control).
- Redis for hot keys.
- Read replicas for the DB.
- Pre-compute timelines / feeds when possible.

**Result**: DB sees only the residual; can serve 100× the original load.

## 5. Write-Heavy → Shard + Queue + Async + LSM

**Pattern**: spread writes across shards; absorb bursts with a queue; use a write-optimised store.

**When**: writes > ~10 K/s sustained or bursty.

**Implementation**:
- Hash-shard the data.
- Queue inbound writes (Kafka) so producer never blocks.
- Background workers consume the queue at sustainable rates.
- Use Cassandra / HBase (LSM) for write-heavy storage.

**Examples**: [Messenger](../05_Case_Studies/05-messenger.md) (HBase), analytics ingestion, telemetry.

## 6. Pre-compute Hot Paths (Fanout-on-Write)

**Pattern**: when reads massively outnumber writes, pay the cost at write time so the read is trivial.

**When**: consumer feeds, timelines, recommendation lists.

**Implementation**: on write, push the new item into all consumers' pre-computed read structures.

**Mitigation for celebrities**: hybrid — push for normal users, pull for high-fanout sources.

**Examples**: [Twitter](../05_Case_Studies/06-twitter.md), [Instagram](../05_Case_Studies/03-instagram.md), [Newsfeed](../05_Case_Studies/12-newsfeed.md).

## 7. Hybrid Push / Pull

**Pattern**: split entities by "fanout cost"; push for cheap fanouts; pull for expensive ones.

**When**: skewed fanout distributions (a few celebrities + many regulars).

**Implementation**: a threshold (e.g., 5 K followers); decide push or pull per source.

**Trade-off**: tunable. Lower threshold = cheaper writes; higher = cheaper reads.

## 8. Inverted Index for Search

**Pattern**: maintain `term → list of document IDs`. Query by intersection of terms.

**When**: full-text search, tag/category lookup, anything answerable by "find documents containing X."

**Sharding**: by document (fan-out + aggregator); rarely by term (hot-term problem).

**Implementation tools**: Elasticsearch, Postgres GIN, Lucene-native systems.

**Examples**: [Twitter Search](../05_Case_Studies/10-twitter-search.md), product search, log search.

## 9. Spatial Index (QuadTree / Geohash)

**Pattern**: index 2D coordinates so radius queries are efficient.

**When**: location-based search.

**QuadTree**: adaptive grids; great for queryable points (places, drivers).
**Geohash**: 1D string encoding; great for DB-native (Redis GEO, Postgres GiST).
**R-tree**: bounding-box queries (regions).

**Examples**: [Yelp](../05_Case_Studies/13-yelp.md), [Uber](../05_Case_Studies/14-uber.md).

## 10. Hot-path Data Structure + Source-of-Truth DB

**Pattern**: keep a small, mutable, hot-path data structure (in memory or fast cache) for performance; the DB is the durable source-of-truth.

**Examples**:
- [Uber](../05_Case_Studies/14-uber.md) DriverLocationHT + lazy QuadTree.
- [Ticketmaster](../05_Case_Studies/15-ticketmaster.md) ActiveReservationsService + DB.
- [Messenger](../05_Case_Studies/05-messenger.md) connection registry + HBase.

**Recovery**: rebuild hot-path from DB on crash. The hot-path is *important*, not *durable*.

## 11. Connection Registry for Real-Time

**Pattern**: a fast map `user_id → server holding their connection`, so push notifications can be routed.

**When**: any real-time system with millions of long-lived connections.

**Implementation**: Redis hash; updated on connect/disconnect.

**Examples**: [Messenger](../05_Case_Studies/05-messenger.md), Slack, WhatsApp, game servers.

## 12. Long-Poll / WebSocket + Push + Replay

**Pattern**: persistent client connection for real-time; server pushes; on reconnect, replay missed messages from a log.

**When**: chat, multiplayer games, live updates.

**Components**:
- WebSocket for active sessions.
- Mobile push (APNs / FCM) for background.
- Per-conversation sequence numbers + ack model.
- Replay from durable log on reconnect.

## 13. Outbox / CDC for Atomic DB + Event

**Pattern**: when you need to atomically update the DB and emit an event, write both to the DB in one transaction; a separate process publishes events from the DB to Kafka.

**Why**: dual-write to DB + Kafka isn't atomic. Outbox makes it so.

**Implementation**:
- Application: writes business row + outbox row in one transaction.
- Outbox poller / CDC (Debezium): reads new outbox rows and publishes.

**Used everywhere** in event-driven microservices.

## 14. Bloom Filter for Cheap Negative Checks

**Pattern**: ask "has X been seen?" without storing all seen X.

**When**: dedup at scale, cache pre-check, LSM-tree SSTable filtering.

**Cost**: ~10 bits per item at 1% false-positive. Memory savings of ~5-10× over exact sets.

**Examples**: [Web Crawler](../05_Case_Studies/11-web-crawler.md) URL dedup, [Cassandra](../03_Distributed_Systems_Theory/05-bloom-filters.md) SSTable lookups.

## 15. Queue Decoupling + Async Processing

**Pattern**: instead of doing work in the request, accept the request, enqueue the work, return immediately. Work happens later.

**When**: any operation that takes > ~500 ms or where back-pressure matters.

**Examples**: image processing, email sending, ML inference, report generation, fanout.

**Tooling**: Kafka for streams; SQS / RabbitMQ / Sidekiq for jobs.

## 16. Idempotent Operations + Idempotency Keys

**Pattern**: every state-changing operation can be safely retried without double effect.

**Implementation**:
- Client generates a unique idempotency key per logical request.
- Server stores the key + result; subsequent retries return the same result.

**Example**: Stripe's `Idempotency-Key` header — the gold standard.

**When**: payments, "create" operations, anywhere at-least-once delivery meets state changes.

## 17. Optimistic Concurrency / Versioning

**Pattern**: include a version on each record; updates check it; on mismatch, retry.

```
UPDATE row SET ..., version=2 WHERE id=42 AND version=1
```

**When**: low-conflict updates; alternative to pessimistic locking.

**Examples**: most ORMs, MongoDB version field, Git.

## 18. Lazy Cleanup + Background GC

**Pattern**: don't try to clean up expired / orphan data on every operation; defer to a background process.

**Examples**: 
- Expired URL/paste cleanup ([TinyURL](../05_Case_Studies/01-tinyurl.md), [Pastebin](../05_Case_Studies/02-pastebin.md)).
- [Dropbox](../05_Case_Studies/04-dropbox.md) chunk GC after no reference.
- Cassandra tombstones + compaction.

**Trade-off**: storage cost during the lag; simplicity gained.

## 19. Capacity Headroom + Bounded Resources

**Pattern**: design every resource to be bounded; run at ≤70% utilisation.

**Examples**:
- TTLs on every cache.
- Connection pools sized for normal + burst.
- Log retention policies.
- Cache entry limits.

**Why**: see [4.4 Capacity Planning](../04_Reliability_and_Operations/04-capacity-planning.md). Avoids steady-state failures from unbounded growth.

## 20. The Resilient Client Recipe

**Pattern**: every cross-service call wrapped with timeout + retry + circuit breaker + fallback.

**Implementation** (see [4.2](../04_Reliability_and_Operations/02-timeouts-retries-circuit-breakers.md)):

```
call_service:
  if breaker.is_open(): return fallback()
  result = call_with_timeout(200ms)
    on success: record_success(breaker); return result
    on timeout / 5xx:
      record_failure(breaker)
      retry up to 2 with backoff + jitter
      if all fail: return fallback()
```

**Used everywhere**. Should be a 6-line library in your service template.

## Composition example: the canonical social product

Many of the patterns combined:

```
[Client] ─► [CDN]
              │
              ▼
            [LB]
              │
              ▼
       [Stateless API servers]   (resilient client recipe to all downstream)
              │
        ┌─────┼──────┬──────────┬──────────┐
        ▼     ▼      ▼          ▼          ▼
   [Redis] [DB]  [Search]   [Blob store]  [Kafka]
     ^                                       │
     │                                       ▼
   pre-computed timelines              [Async workers]
   updated by workers                  - fanout
                                       - search index
                                       - analytics
                                       - thumbnail/encode
```

This is the architecture under most of Chapter 5. Specifics vary; the skeleton is the same.

## Summary

| Pattern | One-liner |
|---|---|
| Metadata + blob split | Small in DB, big in object store |
| ID generation | KGS / Snowflake; embed time + shard |
| Consistent hashing | Shard with minimal rebalance cost |
| Read-heavy stack | Browser → CDN → cache → DB |
| Write-heavy stack | Queue → shard → LSM |
| Pre-compute | Fanout-on-write; trades write cost for read latency |
| Hybrid fanout | Push for cheap; pull for celebrities |
| Inverted index | Sharded by document for search |
| Spatial index | QuadTree / geohash / R-tree |
| Hot-path + DB | In-memory state, DB as truth |
| Connection registry | user_id → server map |
| Long-poll + replay | Real-time with reconnect resilience |
| Outbox / CDC | Atomic DB+event |
| Bloom filter | Cheap "definitely-not-in-set" check |
| Async queue | Decouple expensive work |
| Idempotency keys | Safe retry of state changes |
| Optimistic concurrency | Version check on update |
| Lazy GC | Background cleanup vs per-op cleanup |
| Capacity headroom | Bound everything; run ≤ 70% |
| Resilient client recipe | Timeout + retry + CB + fallback |

These 20 patterns are most of what you need. **A senior interview answer is a recognisable composition of them.** Memorise the names; in real systems you'll layer half a dozen.

Next: the anti-patterns — what *not* to do.
