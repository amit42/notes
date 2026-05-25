# System Design — A Refined Study Book

## What this book is

The Grokking course supplies the foundational glossary and the canonical case studies (TinyURL, Twitter, YouTube, etc). The *Distributed Systems: Real World* course (Michael Nygard's *Release It!* in slide form) supplies the production-grade reality: timeouts, circuit breakers, bulkheads, cascading failures. The Scalability module fills in the deep-system details: how Dynamo, Cassandra, and Kafka actually work.

Where topics overlap with the [Backend tome](../Backend/00_Index.md) — load balancing, caching, CAP, message queues — I cross-reference rather than re-derive, and focus this book on the **system design interview** lens: estimation, sharding, picking trade-offs, and naming the failure modes.

## Reading paths

### Interview prep (1-2 weeks)

1. Chapter 1 (Foundations) — vocabulary.
2. Chapter 2 (Building Blocks) — the lego pieces every design uses.
3. Chapter 5 (Case Studies) — work through 6-8 of these. Don't memorise; absorb the patterns.
4. Chapter 6 (Patterns and Anti-Patterns) — the night before.

### Production engineer (cover-to-cover)

Chapters build on each other. Chapter 4 (Reliability and Operations) is the chapter most courses skip and most engineers need most.

### "I need to design X tomorrow"

- Read-heavy social product → Chapter 5: Instagram + Newsfeed + Twitter.
- Storage-heavy product → Chapter 5: Dropbox + YouTube.
- Real-time / location product → Chapter 5: Uber + Yelp + Messenger.
- High-write throughput → Chapter 5: Twitter + Rate Limiter + Web Crawler.
- Anything → Chapter 2 (building blocks) then 6 (patterns).

---

## Chapter 1 — Foundations

The vocabulary, the trade-offs, the interview process.

- [1.1 The System Design Interview](./01_Foundations/01-the-interview.md) — *The 7-step framework; back-of-the-envelope arithmetic; how to drive a 45-minute discussion.*
- [1.2 Key Characteristics of Distributed Systems](./01_Foundations/02-key-characteristics.md) — *Scalability, reliability, availability, efficiency, manageability — and why they trade off.*
- [1.3 CAP, PACELC, and Consistency Models](./01_Foundations/03-cap-and-consistency.md) — *CAP done properly; PACELC; the consistency spectrum; what each major system picks.*
- [1.4 Back-of-the-Envelope Estimation](./01_Foundations/04-estimation.md) — *Latency numbers, traffic math, storage math, the cheat sheet you should memorise.*

## Chapter 2 — Building Blocks

The components every design assembles.

- [2.1 Load Balancing](./02_Building_Blocks/01-load-balancing.md) — *L4 vs L7, algorithms, health checks, GSLB, sticky sessions; where in the stack LBs sit.*
- [2.2 Caching](./02_Building_Blocks/02-caching.md) — *Where caches live, strategies, eviction, invalidation, stampedes, CDNs.*
- [2.3 Data Partitioning and Sharding](./02_Building_Blocks/03-partitioning.md) — *Range vs hash vs directory; rebalancing; cross-shard joins.*
- [2.4 Replication and Redundancy](./02_Building_Blocks/04-replication.md) — *Leader/follower, leaderless, sync vs async, read-replicas, quorums.*
- [2.5 Indexes](./02_Building_Blocks/05-indexes.md) — *What indexes are, the write-cost trade-off, inverted indexes for search.*
- [2.6 Proxies and API Gateways](./02_Building_Blocks/06-proxies.md) — *Forward, reverse, API gateway; what each is for.*
- [2.7 Message Queues](./02_Building_Blocks/07-queues.md) — *Point-to-point vs pub-sub; Kafka deep-dive; delivery semantics.*
- [2.8 SQL vs NoSQL](./02_Building_Blocks/08-sql-vs-nosql.md) — *Decision matrix; the four NoSQL flavors; when polyglot persistence helps.*
- [2.9 Real-Time Push: Long-Polling, WebSockets, SSE](./02_Building_Blocks/09-realtime-push.md) — *When each fits; mobile gotchas.*

## Chapter 3 — Distributed Systems Theory

How distributed systems actually agree on things.

- [3.1 Consistent Hashing](./03_Distributed_Systems_Theory/01-consistent-hashing.md) — *Hash rings, virtual nodes; why every storage system uses this.*
- [3.2 Consensus, Quorum, and Leader Election](./03_Distributed_Systems_Theory/02-consensus-and-leader-election.md) — *Paxos/Raft sketches, quorum reads/writes, Chubby/ZooKeeper for coordination.*
- [3.3 Vector Clocks, Time, and Conflicts](./03_Distributed_Systems_Theory/03-time-and-clocks.md) — *Lamport timestamps, vector clocks, last-write-wins, hybrid logical clocks.*
- [3.4 Gossip, Failure Detection, Merkle Trees](./03_Distributed_Systems_Theory/04-gossip-and-failure-detection.md) — *How clusters track membership; anti-entropy.*
- [3.5 Bloom Filters and Probabilistic Data Structures](./03_Distributed_Systems_Theory/05-bloom-filters.md) — *When approximate is good enough.*

## Chapter 4 — Reliability and Operations

The chapter most courses skip. From Nygard's *Release It!* mindset.

- [4.1 Failure Modes and Cascading Failures](./04_Reliability_and_Operations/01-failure-modes.md) — *Cracks, fan-in, integration points, slow responses, thundering herds.*
- [4.2 Timeouts, Retries, and Circuit Breakers](./04_Reliability_and_Operations/02-timeouts-retries-circuit-breakers.md) — *The three fundamentals of resilient integration.*
- [4.3 Bulkheads and Graceful Degradation](./04_Reliability_and_Operations/03-bulkheads-and-degradation.md) — *Partitioning blast radius; shed-load, fail-fast, back-pressure.*
- [4.4 Capacity Planning and Load Testing](./04_Reliability_and_Operations/04-capacity-planning.md) — *Headroom, scaling-effect math, unbalanced capacities.*
- [4.5 Observability and SRE Practice](./04_Reliability_and_Operations/05-observability-and-sre.md) — *SLOs, error budgets, the four golden signals, postmortems.*

## Chapter 5 — Case Studies

The Grokking canon, restructured and modernised.

- [5.1 TinyURL — URL Shortener](./05_Case_Studies/01-tinyurl.md) — *KGS, base62, read-heavy caching, the simplest interesting design.*
- [5.2 Pastebin](./05_Case_Studies/02-pastebin.md) — *Object storage + metadata split; the cousin of TinyURL.*
- [5.3 Instagram](./05_Case_Studies/03-instagram.md) — *Photo storage, news-feed pre-generation, sharding by PhotoID, hot users.*
- [5.4 Dropbox](./05_Case_Studies/04-dropbox.md) — *Chunking, deduplication, sync workflow, metadata vs block storage.*
- [5.5 Facebook Messenger](./05_Case_Studies/05-messenger.md) — *Persistent connections, online/offline status, HBase for messages.*
- [5.6 Twitter](./05_Case_Studies/06-twitter.md) — *Timeline generation, fanout-on-write vs read, sharding by TweetID.*
- [5.7 YouTube / Netflix](./05_Case_Studies/07-youtube.md) — *Video pipeline, transcoding, CDN, thumbnails, dedup.*
- [5.8 Typeahead Suggestion](./05_Case_Studies/08-typeahead.md) — *Trie in memory, top-k per node, offline updates.*
- [5.9 API Rate Limiter](./05_Case_Studies/09-rate-limiter.md) — *Fixed window, sliding window, sliding window with counters; per-IP vs per-user.*
- [5.10 Twitter Search](./05_Case_Studies/10-twitter-search.md) — *Inverted index, sharding strategies, ranking.*
- [5.11 Web Crawler](./05_Case_Studies/11-web-crawler.md) — *URL frontier, politeness, dedup, bloom filters in production.*
- [5.12 Facebook Newsfeed](./05_Case_Studies/12-newsfeed.md) — *Fanout-on-write vs on-load, hybrid for celebrities, ranking.*
- [5.13 Yelp / Nearby Friends](./05_Case_Studies/13-yelp.md) — *QuadTrees, geohashing, grid sizing.*
- [5.14 Uber](./05_Case_Studies/14-uber.md) — *High-update QuadTree, driver location HT, pub-sub for clients.*
- [5.15 Ticketmaster](./05_Case_Studies/15-ticketmaster.md) — *Reservations, fairness, concurrency with serializable transactions.*

## Chapter 6 — Patterns and Anti-Patterns

What recurs across systems.

- [6.1 Recurring Design Patterns](./06_Patterns_and_Anti_Patterns/01-recurring-patterns.md) — *Read-heavy → cache + replicate; write-heavy → shard + queue; metadata + blob split; KGS for ID generation; pre-compute hot paths.*
- [6.2 Anti-Patterns and Smells](./06_Patterns_and_Anti_Patterns/02-anti-patterns.md) — *Synchronous waterfall; chatty cross-shard; one-DB-for-everything; ignoring tails; "we'll add a cache" as architecture.*
- [6.3 Interview Cheat Sheet](./06_Patterns_and_Anti_Patterns/03-interview-cheatsheet.md) — *A condensed crib for the 30 minutes before your interview.*

---

## The whole book in 100 lines

A condensed cheat-sheet.

### Foundations

- **Drive the interview**: clarify scope → estimate → APIs → data model → high-level → deep-dive → bottlenecks.
- Big-O of design isn't time complexity, it's QPS, storage, bandwidth. Get the **numbers** before the **picture**.
- Distributed systems care about: scalability, reliability, availability, efficiency, manageability — they trade off.
- **CAP**: pick C or A under partition; PACELC says C-vs-L is the bigger daily trade-off.

### Building blocks

- **Load balance** at every tier; default to L7 (HAProxy / nginx / cloud LB); use consistent hashing for backends with state.
- **Cache aggressively**: browser → CDN → app → Redis → DB. Default cache-aside + TTL + explicit invalidate. Single-flight to kill stampedes.
- **Shard by hash** by default; consistent hashing to avoid downtime; embed shard hint in IDs when you can.
- **Replicate** for availability; one leader for writes; many followers for reads; treat replica lag as a first-class concern.
- **Queue** to decouple producer from consumer. Kafka for events; SQS / RabbitMQ for work. Always design a DLQ.
- **Push** via WebSockets for bi-directional; SSE for server→client; long-poll only when you must.
- Default DB: Postgres. Default NoSQL: DynamoDB or Cassandra. Default cache: Redis. Default queue: Kafka.

### Distributed systems theory

- **Consistent hashing** with virtual nodes is the default partition scheme for any keyspace that grows.
- **Consensus** (Raft / Paxos / ZAB) lives inside one service (Chubby, ZooKeeper, etcd); your app calls it, doesn't reinvent it.
- **Quorum** R + W > N gives strong reads in leaderless systems.
- **Vector clocks** track causality across replicas; LWW with NTP is enough for most apps; HLC if you care.
- **Gossip** for membership at scale (Cassandra, Dynamo). **Merkle trees** for anti-entropy / repair.
- **Bloom filters** when "maybe in set" is good enough: LSM-tree reads, caches, dedup at crawl scale.

### Reliability and operations

- **Every integration point is a chance to fail**. Wrap with timeout + retry + circuit breaker.
- **Cascading failures** happen because resource pools drain. Timeouts are the cure; circuit breakers are the splint.
- **Bulkheads** keep one tenant's burst from killing others. Partition by customer / function / pool.
- **Slow is the new down**: tail latency kills you, not error rate.
- **Capacity model**: keep ≤70% utilisation; load-test ≥2× expected peak; scale on signal not gut.
- **SLOs not SLAs**: 99.9% availability budget = 43 minutes/month of failure to spend. Burn it on releases.

### Case studies — the recurring moves

- **Estimate first**: users → DAU → reads/writes → storage → bandwidth → memory.
- **Split metadata from blobs**: small DB rows + S3/object-store for large objects (Pastebin, Dropbox, YouTube, Instagram).
- **Generate IDs centrally** (KGS for TinyURL/Pastebin, snowflake for Twitter/Instagram). Embed timestamp + shard.
- **Pre-compute timelines** (Instagram, Twitter, Newsfeed). Push-on-write for normal users; pull for celebrities.
- **Spatial indexes**: QuadTree or geohash for Yelp/Uber; dynamic grids when density varies.
- **Inverted indexes** for search (Twitter Search, Typeahead). Sharded by document or by term.
- **Bloom filters + checksums** for dedup at crawl/storage scale (Web Crawler, Dropbox chunks, YouTube).
- **Long-poll/WebSocket + push-when-online + store-then-deliver-on-reconnect** for messaging.
- **Reservations** for booking systems: hold seats with a TTL + serialise on the seat row.

### Patterns and anti-patterns

- **Read-heavy** → cache + read-replica + CDN + pre-compute.
- **Write-heavy** → shard + queue + write-back cache + LSM/append-only.
- **Don't synchronise across services for read paths**. Async events. Cache locally.
- Beware: chatty cross-shard queries; "we'll add a cache later"; ignoring tail latency; SPOF-by-shared-DB.

---

---

## By the numbers

| Chapter | Files | Topic |
|---|---:|---|
| 1. Foundations | 4 | Interview framework, characteristics, CAP, estimation |
| 2. Building Blocks | 9 | LB, cache, partition, replication, indexes, proxies, queues, SQL/NoSQL, push |
| 3. Distributed Systems Theory | 5 | Consistent hashing, consensus, time, gossip, bloom filters |
| 4. Reliability and Operations | 5 | Failure modes, timeouts/CB, bulkheads, capacity, SRE |
| 5. Case Studies | 15 | TinyURL through Ticketmaster |
| 6. Patterns and Anti-Patterns | 3 | Recurring patterns, smells, cheat sheet |
| **Total** | **41** | one unified system-design book |

Cross-references to the Backend tome use relative links like `../Backend/03_Architecture_Scalability/05-caching.md`. When you see one, that material is presented in more depth there; this book adds the system-design lens on top.
