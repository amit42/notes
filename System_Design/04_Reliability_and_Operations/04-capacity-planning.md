# 4.4 — Capacity Planning and Load Testing

> Capacity planning is the discipline of knowing your system's limits **before** users find them. The classic "first holiday load test" story: a retailer scaled up for Black Friday, ran a load test, found a dozen surprises, and rewrote half their system over the next month. The lesson — load testing isn't optional; it's where you find bugs that production can't safely expose you to.

## What capacity is

Capacity is the **rate of useful work** the system can sustain. It's expressed differently depending on the system:

- API service: requests per second at acceptable p99 latency.
- Database: writes per second; reads per second; storage throughput.
- Queue: messages per second per topic; per consumer.
- Storage: GB/s read+write; IOPS.
- Network: Gbps in/out.

Capacity is **not** a single number — it's a vector. You'll be limited by *whichever resource saturates first*, which varies by workload.

## The capacity model

A useful exercise: write out for each tier:

```
Service: API
  Per-instance capacity: 1000 req/s at p99 200ms
  Current instances: 50
  Peak utilisation target: 70%
  Effective peak capacity: 50 × 1000 × 0.7 = 35,000 req/s
  Current peak observed: 18,000 req/s
  Headroom: 17,000 req/s before scaling needed
  Scaling lead time: 5 minutes (auto-scaling) / 30 minutes (manual)
```

Repeat for each tier. Identify the **tightest** one — that's your overall capacity ceiling.

## The 70% rule

Run at no more than 70% utilisation on average. Why:

- **Bursts**: average is fine; peak is what kills you. 70% average ≈ 100% peak.
- **Failure tolerance**: if one of 5 nodes dies, the other 4 absorb the load. At 70% utilisation, going to 4 nodes raises utilisation to ~88% — survivable. At 90% utilisation, going to 4 nodes is 112% — outage.
- **Latency**: a queue's wait time blows up as utilisation approaches 1.0 (queuing theory). At 95% utilisation, average wait is 19× service time; at 99%, it's 99×.
- **Operational headroom**: you need slack for deploys, GC, occasional spikes.

For critical services, plan to **50% utilisation**. For batch workloads where latency doesn't matter, you can push past 70%.

## Mechanical advantage and convex returns

The canonical reference makes the point with two related ideas:

- **Mechanical advantage** — small improvements compound. Adding a connection pool with retry limits costs an afternoon and prevents 10 future outages.
- **Convex returns** — small bits of investment in stability yield disproportionate benefits when load grows. Spend 1 day fixing the slow query; save 100 hours of on-call pages.

The trap is to feel like you're spending engineering time on "boring" infrastructure. **It's the highest-leverage work you can do.**

## Predicting load growth

Three patterns to plan for:

### Steady linear growth

User base grows 5%/month. Provision quarterly; auto-scaling handles intra-quarter variation. Most products fit this most of the time.

### Predictable spikes

Black Friday for retail, NFL Sunday for sports, year-end for tax filing. **Pre-provision** — auto-scaling reacts to load, but reactive is too slow when the spike is a step function. Schedule extra capacity in advance.

### Viral / unpredictable spikes

A celebrity tweets your product; a TV show mentions you. You can't predict it. Defences:
- Auto-scaling with very generous max.
- Aggressive caching (a viral spike is mostly reads).
- Edge caching / CDN (absorbs the surge before it hits your servers).
- Graceful degradation (serve a static version of your homepage when overloaded).

Twitter's "Justin Bieber tweets" problem is a hot-key version of this; see [5.6 Twitter](../05_Case_Studies/06-twitter.md).

## Unbalanced capacities

One of the most common surprises : **upstream capacity exceeds downstream capacity**, but they look matched on paper.

- 100 app servers × 1000 req/s = 100,000 req/s upstream.
- DB tier handles 50,000 reads/s, 5,000 writes/s.
- At low load it works. At peak, the app tier can serve more requests than the DB can answer.

When the upstream maxes out, it crushes the downstream. Match capacities, or **make the upstream rate-limit itself to the downstream's max**.

## Load testing — types

| Type | What you measure |
|---|---|
| **Load test** | Behaviour at expected peak — does the system meet SLOs? |
| **Stress test** | Behaviour beyond peak — where do things break? |
| **Spike test** | Sudden load increase — how quickly does the system adapt? |
| **Soak test** | Sustained load over hours/days — leaks, drift, slow degradation |
| **Chaos test** | Failures introduced deliberately — does the system survive? |

Each catches different bugs. Run all of them, periodically.

## Designing a load test

Realistic load tests require:

1. **Production-shaped traffic** — not just GETs. Real user behaviour: write, read, search, retry on error.
2. **Realistic data** — empty caches are misleading; the cache hit rate during the test should match production.
3. **Realistic concurrency** — single-thread load tests don't expose lock contention.
4. **Geographic distribution** — local load tests don't show real network latency.
5. **External dependencies in the loop** — mock them only when necessary; real DBs are best.

Tools:
- **k6, Locust, JMeter** — open-source load generators.
- **Gatling** — high-performance JVM-based.
- **Production traffic mirroring** (Cloud Run / Linkerd / Envoy can copy live traffic to a staging system for realism).

## A representative "first holiday load test" story

The course's canonical story: a retailer prepared for Black Friday. They scaled up servers, doubled capacity, congratulated themselves. Ran a 2× load test. Found:

- Database connection limits silently capped throughput.
- Session store became the bottleneck (single Redis).
- A "rarely-used" admin endpoint did N+1 queries; under load it queued.
- Logging at debug level filled disks in 4 hours.
- The LB couldn't TLS-terminate fast enough.
- A timeout config was a year out of date.

None of these were code bugs; all of them were **systems** issues that production has but lab doesn't surface. The morals:

1. **Run load tests in production-like environments**, not just dev.
2. **Run them under realistic concurrency**, not just total RPS.
3. **Watch every metric**, not just success rate.
4. **Schedule rerun** — the system changes; the load tests must too.

## Operational metrics to watch during a load test

| Metric | What it tells you |
|---|---|
| Request rate (RPS) | The load you're applying |
| Success rate (%) | Did the requests succeed? |
| p50, p90, p99, p99.9 latency | User experience |
| CPU, memory, network per node | Saturation point |
| GC pause counts and duration | Memory pressure |
| Open connections | Pool exhaustion |
| Queue depths | Back-pressure / overload |
| Disk write / fsync latency | Hidden bottleneck |
| Cache hit rate | Cache effectiveness |
| Errors broken down by class | Why are we failing? |

When p99 latency starts climbing while p50 stays flat, you're approaching a bottleneck — a few requests are queueing while most are fine. When p50 also climbs, the bottleneck has affected everyone.

## Scaling effects — what changes at 10×

A classic observation on scaling effects: a system that works at 10 nodes can break at 100 nodes for new reasons:

- **N²** connection counts between services.
- **Gossip volume** increases.
- **Replication fan-out** stresses leaders.
- **Coordination service load** (ZK / etcd) climbs.
- **Logging / metrics aggregation** explodes (100× the log lines).
- **Deploy time** lengthens.
- **Cardinality of metrics** (per-node breakdowns) overwhelms time-series databases.

Plan for the next scale, not just the current one. When you grow 10×, the system you'll need is **structurally different**, not just bigger.

## Convex returns to operational investment

The principle: invest in operational practices that compound. Examples:

- Building a load-test framework saves 100s of hours later.
- A clear runbook for the on-call shaves 30 min off every incident.
- A canary deploy system catches bugs that would otherwise hit 100% of users.
- An auto-scaling that *works* (tested) replaces a human at 3 AM.
- Postmortem culture turns each incident into a permanent fix.

These aren't features users see — they're insurance.

## Common pitfalls

- **Capacity model is "it works."** "We've never failed" until you do.
- **Running at 95% utilisation.** No headroom; one failure is an outage.
- **Load testing only the happy path.** Misses errors, retries, degraded modes.
- **Load testing once.** Then forgotten as the system changes.
- **Load testing with caches pre-warmed.** Reality has cold caches sometimes (deploy, cache flush, partition).
- **Load testing without observability.** You'll see the failure but not why.
- **Ignoring p99 / p999.** Averages hide tail problems.
- **Unbalanced capacities.** Looks fine until peak; downstream tips over.

## Planned downtime and the change window

The canonical reference covers maintenance windows: deliberately scheduled times when the system is taken down for upgrades.

In 2026, planned downtime is rare for SaaS. Most teams achieve **zero-downtime deploys** via:

- Rolling updates with health checks.
- Blue-green deployments (run old + new side-by-side; cut over).
- Canary deployments (1% → 10% → 50% → 100%).
- Feature flags decoupling release from deploy.

But you still occasionally need planned downtime for:
- DB schema migrations that can't be done online.
- Major version upgrades of the storage tier.
- Datacenter / region migrations.

Plan it in advance, communicate, and have a rollback. A "planned downtime" that exceeds its window is a disaster.

## Summary

| Discipline | Default |
|---|---|
| Peak utilisation | ≤ 70% |
| Capacity model | Per-tier; identify tightest |
| Auto-scaling | Reactive + pre-provision for known spikes |
| Load test frequency | Quarterly, before major launches |
| Test types | Load + stress + soak + spike + chaos |
| Metrics | RPS, p99 latency, CPU, queue depth, errors |
| Rollout | Canary, blue-green, feature flag |

Capacity planning is a **boring**, **continuous**, **high-leverage** discipline. The teams that do it well rarely have public outages. The teams that don't, do.

Next: observability and SRE practice — knowing what your system is doing while it's doing it.
