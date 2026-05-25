# 1.2 — Key Characteristics of Distributed Systems

> Five qualities you tune in every distributed-system design: **scalability, reliability, availability, efficiency, manageability**. They all sound good, but they trade off — you cannot maximise all five. The senior engineer's job is to know *which one* the product needs most and to give up the rest deliberately.

## The five qualities

### Scalability

The system's ability to handle growing load without performance loss. Two flavours:

- **Vertical scaling** ("scale up") — bigger machine. Easy, expensive, hits a ceiling, requires downtime to swap hardware.
- **Horizontal scaling** ("scale out") — more machines. Harder (requires statelessness, sharding, load balancing) but no ceiling and no downtime per node.

In 2026 you scale horizontally for anything beyond a small product. Postgres, MySQL still scale vertically *first*; Cassandra, Dynamo, Kafka are horizontal by design. Your app servers should be stateless from day one so they can scale horizontally trivially.

Scalability is *not* just throughput. A scalable system handles 10× data, 10× QPS, *and* 10× operational complexity. The hardest of the three is the last — operations get harder faster than capacity does.

### Reliability

The probability the system continues to function correctly over a period, even when components fail. A reliable system survives node failures, network partitions, and disk failures.

Reliability is bought with **redundancy**: every critical component has at least one hot replica, every byte is stored at least 3×, every cluster has at least 3 nodes (so quorum survives one loss).

The amount of redundancy is a knob: 2× replication is cheap but a single failure during a re-replication can lose data; 3× is the canonical default; 5×+ is what S3/Spanner do at the bottom of their stacks.

### Availability

The fraction of time the system is operating. Expressed as nines:

| Nines | Downtime per year | Downtime per month |
|---|---|---|
| 99% (2 nines) | 3.65 days | 7.2 hours |
| 99.9% (3 nines) | 8.76 hours | 43 minutes |
| 99.99% (4 nines) | 52 minutes | 4.3 minutes |
| 99.999% (5 nines) | 5.26 minutes | 26 seconds |

Each extra nine roughly 10× the cost. **Don't promise five nines if you only need three**. Most consumer products aim at 3.5 nines; payment processors at 4; telecoms and life-critical at 5.

**Reliability vs availability**: a reliable system is available (the corollary holds). An available system isn't necessarily reliable — you can be available by routing around failed components without correcting the underlying failure, which catches up eventually. Reliability is the structural property; availability is what users see.

### Efficiency

How fast and how cheaply the system delivers work. Two standard measures:

- **Latency** — time to first response (a user-perceived metric).
- **Throughput** — work done per unit time (a system-perceived metric).

These two often trade off: batching writes increases throughput but adds latency. Caching reduces both. Replicating reads improves throughput but makes invalidation harder, which can hurt p99 latency.

**Care about tail latency**, not just average. A system at 100ms p50 and 5s p99 is unusable; a system at 200ms p50 and 250ms p99 is great. Tails get worse, not better, as you scale. (See [Section 4.1 — Failure Modes](../04_Reliability_and_Operations/01-failure-modes.md) for *why* tails grow.)

### Serviceability / Manageability

How easily the system can be operated, debugged, repaired, and evolved. The most under-appreciated quality.

Concretely:
- Can you diagnose a failure from the metrics without reading code?
- Can you deploy a new version without downtime?
- Can a new engineer understand the architecture in a week?
- Can you roll back a bad release in 5 minutes?

A system with great manageability is often *less* internally elegant — it has explicit telemetry, defensive logging, sometimes-redundant tooling — but it survives the 3 AM page. **Designs without manageability built in age into outages.**

## How the qualities trade off

The non-obvious truths:

- **Consistency vs availability** — CAP, covered in [1.3](./03-cap-and-consistency.md).
- **Scalability vs simplicity** — every shard, replica, and partition adds complexity. Sometimes the answer is "buy a bigger Postgres."
- **Availability vs durability** — accepting writes during a partition (high availability) can mean accepting writes that will be rolled back (low durability). Banks pick durability, social products pick availability.
- **Throughput vs latency** — batching, queueing, and async processing all raise throughput at the cost of per-request latency.
- **Efficiency vs reliability** — running at 95% utilisation is efficient but leaves no headroom for failure; running at 50% is "wasteful" but survives a region loss.
- **Performance vs cost** — a CDN is fast but expensive; a single-region origin is cheap but slow far away.

A useful tool: write your top three required characteristics in priority order *before* designing. "Availability, then efficiency, then manageability; consistency last" anchors all subsequent decisions.

## Picking your defaults

For different product categories, the typical priority ordering:

| Product | Priorities |
|---|---|
| Banking / payments | Consistency → reliability → availability → efficiency → manageability |
| Social media (feed, likes) | Availability → efficiency → manageability → consistency → reliability |
| Messaging | Reliability → availability → consistency → efficiency → manageability |
| Search / recommendations | Efficiency → availability → manageability → consistency → reliability |
| Internal admin tools | Manageability → reliability → consistency → availability → efficiency |
| Ticketing / inventory | Consistency → reliability → manageability → availability → efficiency |
| IoT / telemetry | Throughput (efficiency) → availability → manageability → reliability → consistency |

This isn't doctrine — it's a starting frame. Always reason from the product, not the technology.

## Concrete examples of trade-offs in real systems

- **Cassandra** picks availability and scalability; it sacrifices strong consistency by default (tunable per query).
- **Postgres** picks consistency, reliability, and manageability; it sacrifices horizontal scalability (you scale up; sharding is a manual project).
- **MongoDB** picks scalability and developer-ergonomics; it has historically sacrificed consistency (now tunable).
- **S3** picks durability (11 nines!) and availability; it sacrifices write latency for some operations.
- **Redis** picks efficiency (in-memory, single-threaded) and simplicity; it sacrifices durability (snapshot-only by default).
- **Kafka** picks throughput and durability (append-only log); it sacrifices low per-message latency and ease of small-message processing.

Knowing *what each tool gives up* is the system-design vocabulary you bring to interviews.

## A worked trade-off: Instagram's news feed

Instagram pre-generates the news feed for each user when an account they follow posts. This trades:

- **Higher write cost** (a celebrity post fans out to millions of feed writes) for…
- **Lower read latency** (loading the feed is a single lookup, not a join across followed accounts).

It also accepts:

- **Stale data** — a feed can be 10s old. Consistency is sacrificed.
- **Higher storage** — feeds stored explicitly per user. Efficiency (cost) is sacrificed.

The trade made sense because feeds are 1000× more read than written. If feeds were read once per post, you'd flip the trade and compute on read.

## Common pitfalls

- **"Highly available, strongly consistent, infinitely scalable."** No. Pick two.
- **Optimising the wrong axis.** A startup with 100 users does not need 5 nines. A bank with 100 users *does*.
- **Tuning for averages, not tails.** Your monitoring shows 100ms p50; users churn at 5s p99.
- **Treating consistency as binary.** It's a spectrum: see [1.3](./03-cap-and-consistency.md).
- **Ignoring manageability.** A system you can't operate is a system that goes down.

## Summary

| Quality | What it means | How to buy more |
|---|---|---|
| Scalability | Grows with load | Stateless app servers + horizontal data tier |
| Reliability | Survives failures | Redundancy: replicas, multi-AZ, multi-region |
| Availability | Up when users need it | Redundancy + automated failover + degradation |
| Efficiency | Latency & throughput | Cache, batch, parallelism, locality |
| Manageability | Operable & evolvable | Observability, automation, simplicity |

Five qualities. Pick the two or three that matter most for *your* product. Give up the others *on purpose*. That choice — made consciously and explained well — is the system-design skill.

Next: CAP and the consistency spectrum.
