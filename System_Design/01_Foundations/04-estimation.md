# 1.4 — Back-of-the-Envelope Estimation

> System design is arithmetic before it's architecture. This chapter is the cheat sheet of numbers and the templates for using them. Memorise the latency numbers and the powers of two; the rest is practice. In an interview you should be able to produce *plausible* numbers within an order of magnitude in under five minutes.

## Latency numbers every programmer should know

These are the Jeff Dean numbers, updated lightly for 2026 hardware. Memorise them.

```
L1 cache reference                    0.5 ns
Branch mispredict                     5   ns
L2 cache reference                    7   ns
Mutex lock/unlock                    25   ns
Main memory reference                100  ns
Compress 1 KB with zstd              ~2   µs
Send 1 KB over 1 Gbps network        ~10  µs
SSD random read                      ~150 µs   (NVMe: ~50 µs)
Read 1 MB sequentially from memory   ~3   µs
Read 1 MB sequentially from SSD      ~1   ms
Round trip within a datacenter       ~500 µs
TCP packet round trip cross-DC same region  ~1-2 ms
HDD seek                             ~10  ms
Read 1 MB sequentially from HDD      ~30  ms
TLS handshake                        ~50  ms first time
Cross-continent network RTT          ~150 ms
```

Key implications:
- **Memory is 100× slower than L1, but 1000× faster than SSD.**
- **Network is 5000× slower than memory but 10× faster than disk seek.**
- A datacenter RTT (~500 µs) is shorter than an SSD random read (~150 µs is best case for NVMe, more for older).
- One cross-region RTT can blow your latency budget — go async whenever possible.

## Powers of two

```
2^10 = 1024              ~ 1 thousand     (Kilo)
2^20 = 1,048,576         ~ 1 million      (Mega)
2^30 = 1,073,741,824     ~ 1 billion      (Giga)
2^32 = 4,294,967,296     ~ 4 billion      (= IPv4 / 32-bit int)
2^40                     ~ 1 trillion     (Tera)
2^50                     ~ 1 quadrillion  (Peta)
2^53                     largest integer in JS doubles
2^63                     half of 64-bit signed int range
```

Implications:
- 32-bit integers overflow before 5 billion. Twitter and Reddit IDs had to grow.
- 64-bit IDs effectively never overflow.
- Base62 in 7 chars → 62^7 ≈ 3.5T URLs (TinyURL has ample room).
- A 64-bit key with 41-bit timestamp + 23-bit sequence per ms gives 8M IDs per ms (Snowflake-style).

## Time-to-second conversions

```
1 second               1 s
1 minute              60 s
1 hour              3,600 s
1 day              86,400 s   ≈ 10^5
1 year         31,536,000 s   ≈ 3 × 10^7
```

Remember: **86,400 s/day**. Almost every QPS calculation starts with this.

## Storage units (in bytes)

```
1 KB = 10^3 (1000)            (precision: 1024 if binary; usually fine to ignore for estimates)
1 MB = 10^6
1 GB = 10^9
1 TB = 10^12
1 PB = 10^15
1 EB = 10^18
```

Useful equivalences:
- 1 GB = ~1000 paperback books of text.
- 1 TB = ~250,000 high-quality photos.
- 1 PB = the text of ~250 million books, or ~1 month of YouTube uploads at modest scale.

## The traffic estimation template

Almost every interview estimation follows this recipe:

```
1. Users (total)         e.g. 500M
2. DAU (% of total)      e.g. 200M (40%)
3. Actions per user/day  e.g. 2 posts, 50 reads
4. Actions per second    = (DAU × actions) / 86,400
5. Peak factor           ≈ 2-3× average (apply to step 4)
```

Example — Twitter:
- 1 B users; 200 M DAU; each posts 0.5 tweets/day, reads 100 tweets/day.
- Writes: 200 M × 0.5 / 86,400 ≈ **1,150 tweets/s** average.
- Reads: 200 M × 100 / 86,400 ≈ **230 K reads/s** average.
- Peak: maybe 3 K writes/s and 1 M reads/s.

## The storage estimation template

```
1. Items per day              from traffic estimate
2. Bytes per item             from data model
3. Bytes per day              = items × bytes
4. Multiply by years          for retention
5. Multiply by replication    typically 3×
6. Divide by capacity factor  to keep headroom (~70%)
```

Example — TinyURL:
- 500 M shortenings/month → ~12 B in 2 years.
- Each row: 500 bytes (URL + metadata).
- 12 B × 500 = 6 TB raw → 18 TB replicated → ~26 TB with headroom.
- Easily fits on a single Cassandra cluster or RDS multi-AZ at this size.

## The bandwidth estimation template

```
Ingress  = writes/s × bytes/write
Egress   = reads/s × bytes/read
```

Example — Twitter media:
- 100 M tweets/day, every 5th has a 200 KB photo.
- Photo ingress: (100M / 5 × 200 KB) / 86,400s ≈ **45 MB/s**.
- Photo egress: 28 B feed views × every-5th has photo × 200 KB / 86,400s ≈ **13 GB/s**.

That number drives "we need a CDN" decisively.

## The memory estimation template

For caches, indexes, in-memory data:

```
1. Set of items to cache         e.g. top 20% of daily traffic
2. Size per item                 e.g. row bytes
3. Total memory                  = #items × size
4. Account for overhead          ~30% for hash-table / Redis structures
```

Example — TinyURL cache:
- 20 K reads/s × 86,400 ≈ 1.7 B reads/day; 20% = 340 M unique URLs.
- After dedup hot keys, maybe 100 M unique.
- 100 M × 500 B = 50 GB → fits in a single Redis with replicas.

## Number of servers needed

```
servers = peak_QPS / per-server_QPS_capacity
```

Per-server capacity rule-of-thumb:
- **Stateless API server**: 1-10 K QPS for typical CPU-bound work.
- **Postgres / MySQL primary**: 10-50 K simple reads/s, 1-10 K writes/s.
- **Redis**: 50-200 K operations/s per instance.
- **Cassandra node**: 10-50 K ops/s; scales by adding nodes.
- **Kafka broker**: 100 K - 1 M messages/s with adequate disk.

These are very rough; profile your actual workload. But for interviews, they let you do the math.

Example — Twitter app servers:
- 1 M reads/s peak, 5 K QPS per server → **200 app servers** minimum, plus headroom (~300).

## Read:write ratio heuristics

Knowing the ratio sets your architecture priorities:

| Product type | Read:Write |
|---|---|
| URL shortener | 100:1 |
| Social-media reads (feed, profile) | 100:1 to 1000:1 |
| E-commerce browse vs purchase | 1000:1 |
| Messaging (1-on-1) | 1:1 |
| YouTube views vs uploads | 200:1 |
| Search queries vs index updates | 100:1 |
| Analytics ingestion | 1:1000 (write-heavy!) |
| IoT telemetry | 1:N (write-heavy) |

Read-heavy → cache, read replicas, CDN, pre-compute.
Write-heavy → shard, queue, write-back cache, append-only logs (Kafka, LSM trees).

## The 80/20 hot-key rule

For most products, **20% of items get 80% of the traffic**. Twitter, YouTube, e-commerce, search — all obey this.

Implications:
- Caching the top 20% buys you 80% of traffic relief.
- Sharding by item ID gives reasonable spread; sharding by user can create hot users.
- A single hot key can saturate a server even if the rest of the cluster is idle. Design for this (cache the hot key, replicate it, or shard-by-id to scatter).

## Worked example: design Instagram-scale photo storage

Numbers (from the Grokking case study):
- 500 M users; 1 M DAU; 2 M new photos/day.
- Avg photo: 200 KB.
- Retention: 10 years.

Storage:
- 2 M × 200 KB = 400 GB/day.
- Times 365 × 10 = 1,460 TB ≈ **1.5 PB raw**.
- × 3 replication = **4.5 PB**.
- Plus thumbnails (5× per photo, ~5 KB each) = 2 M × 5 × 5 KB = 50 GB/day = ~180 TB/decade.

Bandwidth:
- Upload: 400 GB / 86,400 s ≈ **5 MB/s** (modest).
- Read (200:1 ratio): 1 GB/s peaks; with CDN, origin sees maybe 100 MB/s.

Server count:
- App servers handling photo metadata: 100 K reads/s peak / 5 K per server = **20 servers**, call it 30 with headroom.
- Cache servers for hot metadata: 20% of DAU × 1 KB row = small, ~1 GB; one Redis cluster easily.

These are *back-of-the-envelope*. The interviewer doesn't need them exact; they need them *plausible*.

## Common pitfalls

- **Forgetting peak factor.** 2-3× average isn't optional.
- **Forgetting replication.** Always 3× your raw bytes for storage estimates.
- **Forgetting headroom.** Plan to 70% utilisation, not 100%.
- **Hidden costs.** Indexes, write-ahead logs, snapshots, secondary indices can double DB storage.
- **Treating reads and writes the same.** A 100 KB tweet read is much cheaper than a 100 KB tweet write that fans out to followers.
- **Ignoring tail.** Peak traffic is 3× average; tail latency is 10× p50.
- **Confusing bits and bytes.** A "1 Gbps" link is 125 MB/s.

## Summary

| Quantity | Formula |
|---|---|
| QPS | DAU × actions / 86,400 × peak |
| Storage | QPS × bytes × 86,400 × days × replication / 0.7 |
| Bandwidth | QPS × payload bytes |
| Server count | peak QPS / per-server capacity × 1.5 headroom |
| Cache size | 20% × daily read traffic × bytes |

Memorise the [latency numbers](#latency-numbers-every-programmer-should-know) and [powers of two](#powers-of-two). With those plus the templates above, you can estimate any system to within an order of magnitude in under five minutes. That's the foundation everything else in this book rests on.

Next — Chapter 2 starts with the building block every design begins from: the load balancer.
