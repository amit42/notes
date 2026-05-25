# 6.3 — Interview Cheat Sheet

> The condensed crib for the 30 minutes before an interview. Skim, breathe, walk in.

## The framework

```
1. Clarify requirements           (5 min) — FR, NFR, scope, scale
2. Estimate                       (5 min) — QPS, storage, bandwidth, memory
3. APIs                           (5 min) — 2-3 method signatures
4. Data model                     (5 min) — 5 entities, relations, sizes
5. High-level design              (10 min) — 5-8 boxes
6. Deep dive                      (10 min) — 2 components; trade-offs
7. Bottlenecks                    (5 min) — what breaks at 10×
```

## Numbers to know cold

```
1 ns      L1 cache
100 ns    Main memory
10 µs     Send 1 KB over network
1 ms      Sequential 1 MB read from SSD
10 ms     HDD seek
50 ms     Cross-AZ RTT (some clouds)
150 ms    Cross-continent RTT

1 GB ≈ 10^9 bytes
1 TB ≈ 10^12 bytes
1 PB ≈ 10^15 bytes

86,400 s/day
2^32 ≈ 4 B
2^64 ≈ 1.8 × 10^19

Read:write defaults:
  URL shortener, social feed: 100:1
  E-commerce browse vs buy: 1000:1
  YouTube views vs uploads: 200:1
  Messaging: 1:1
  Analytics ingestion: 1:1000

Peak factor: 2-3× average
Replication factor: 3× storage
Headroom target: 70% utilisation
80/20 rule: 20% of items get 80% of traffic
```

## Stack defaults

```
HTTP API → REST + JSON; gRPC for service-to-service
Cache → Redis
DB (default) → Postgres
DB (scale) → Cassandra / DynamoDB
Search → Elasticsearch
Queue → Kafka (events) / SQS (jobs)
Blob → S3
CDN → Cloudflare (small/medium) / CloudFront (large)
Container → Docker → K8s if you have ≥5 services
LB → Cloud-managed (ALB / NLB)
ID gen → KGS or Snowflake-style
Auth → JWTs + OAuth (use a managed provider)
```

## The canonical architecture

```
[Client] → [CDN] → [LB] → [API servers, stateless]
              ↓
   [Cache (Redis)] ─── for hot reads
              ↓
   [Primary DB] ─── sharded, replicated
              ↓
   [Blob store (S3)] ─── for media
              ↓
   [Async queue (Kafka)] ─── fanout, analytics, search index
              ↓
   [Workers]
```

About half of all interviews are a variant of this.

## When asked for a "deep dive," pick one

- **Sharding strategy** — hash with consistent hashing; embed timestamp in IDs.
- **Cache architecture** — cache-aside; TTL + invalidate-on-write; single-flight for stampede.
- **News feed** — hybrid push (regular users) + pull (celebrities).
- **Real-time push** — WebSocket + connection registry + replay on reconnect.
- **Spatial index** — QuadTree with adaptive grids; reverse index for rebuild.
- **Concurrency** — SERIALIZABLE + SELECT FOR UPDATE; in-memory hot-path + DB truth.
- **Resilience** — timeout + retry with jitter + circuit breaker + fallback.

Pick one you can explain in 5 minutes; offer it when the interviewer says "go deeper on X."

## Phrases that earn points

- "Let me confirm the scope with you before I design…"
- "I'll do some back-of-the-envelope first…"
- "Read:write ratio is ~100:1, so we'll optimise the read path heavily."
- "I'd shard by *X*, with consistent hashing to avoid painful rebalancing later."
- "We need to protect against the celebrity problem here — the hybrid push/pull model handles it."
- "We have a thundering-herd risk on this cache key; I'd use single-flight."
- "Every cross-service call has a timeout, retry with jitter, circuit breaker, and a fallback."
- "I'd default to cache-aside; explicit invalidate on write."
- "Eventual consistency is fine for likes; strong consistency for inventory."
- "Tail latency matters here — p99 is the user experience, not p50."
- "What's the failure mode if *X* is down? Here's how the system degrades…"

## Common interviewer follow-ups

| Q | A skeleton |
|---|---|
| "How would you handle a hot key?" | Detect via per-key QPS metric; cache; replicate; or split the key by adding a suffix. |
| "What if the cache is down?" | Graceful degradation to DB with circuit breaker; rate-limit at edge to protect DB. |
| "How do you generate unique IDs?" | KGS for short URLs; Snowflake-style for high-volume systems with sortable IDs. |
| "What about consistency?" | Specify per data type: strong for *X*; eventual for *Y*. Mention PACELC. |
| "How do you migrate a schema?" | Online: add new column → backfill → write to both → switch reads → drop old. Never lock the table at scale. |
| "What if traffic 10×?" | Identify the tightest bottleneck (probably DB / cache). Sharding or replicating to address. Maybe pre-compute more. |
| "How do you ensure ordering?" | Per-entity sequence numbers (per-conversation in chat, per-partition in Kafka). Cross-entity ordering usually not needed. |
| "How do you handle multi-region?" | Async replication between regions; regional primaries; or active-active with conflict resolution; trade-off is latency vs availability. |
| "What about security?" | TLS everywhere; auth at the edge; rate limit; least-privilege IAM; secrets management; encrypted at rest. |
| "How do you deploy?" | Canary 1% → 10% → 100%; feature flags; rollback within minutes. |
| "Observability?" | Metrics (RED), structured logs, distributed traces, alerts on SLO burn. |

## The pre-flight checklist

Before the interview, in your head:

- ✓ Can I rattle off the latency numbers and powers of two?
- ✓ Can I draw the canonical architecture in 60 seconds?
- ✓ Do I know the read:write ratio of every case study?
- ✓ Can I explain consistent hashing in 90 seconds?
- ✓ Can I explain the hybrid timeline model in 90 seconds?
- ✓ Can I describe a circuit breaker and the 3 states?
- ✓ Can I describe the metadata + blob split with a concrete example?
- ✓ Do I have a deep-dive topic ready when prompted?

## The 5 rules

1. **Don't draw before estimating.** Numbers first.
2. **Don't list technologies; justify each choice.** "I'd use Kafka because we need durable event streams and downstream replay."
3. **Mention what you give up.** Trade-offs win interviews.
4. **Mention failure modes.** "What if X is down?" is a free senior-signal moment.
5. **Drive the conversation.** Silence is worse than wrong; ask "would you like me to deep-dive into X?"

## What to not do

- Don't memorise architectures verbatim; you'll be in the wrong sub-problem.
- Don't say "we'll use the same architecture as Twitter" — say *which parts* and *why*.
- Don't argue with the interviewer's premise; clarify, then proceed.
- Don't get hung up on one detail; move on after stating your choice.
- Don't pretend to know things you don't. "I'm not sure but I'd start with X and validate."

## When stuck

- Restate the problem and your assumptions out loud.
- Pick the next bottleneck and address it.
- Refer back to the framework: "I've covered estimation and APIs; should I move to the high-level design?"

## A 90-second self-warmup

Read this aloud before the interview:

> "I'll start by clarifying the requirements with you. Then I'll do a back-of-the-envelope estimate — QPS, storage, bandwidth, memory. I'll write down 2-3 API signatures, then sketch the data model. I'll draw the high-level architecture in 5-8 boxes, walk through the read and write paths, and then we can deep-dive on whichever component you want — likely sharding, caching, or the news-feed problem. I'll close by walking through what breaks at 10× scale and what we'd do about it."

Then go in.

## After the interview

- **Send your thank-you note.** A short, specific reference to something you discussed.
- **Write down what you said.** Patterns of weakness emerge; you'll do better next round.
- **Don't be hard on yourself for missed points.** SDIs are open-ended; you can't cover everything; the interviewer values *signal*, not *completeness*.

---

You've got this. The framework + the patterns + a habit of stating trade-offs is 90% of what good system design looks like. The remaining 10% is calibration to your specific role.

Good luck.
