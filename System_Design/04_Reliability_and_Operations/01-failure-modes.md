# 4.1 — Failure Modes and Cascading Failures

> Distributed systems fail in ways that single-process programs don't. This chapter is a tour of how systems break in production — drawn largely from Michael Nygard's *Release It!* — and **why** building for the happy path leaves you with 3 AM pages. The single most-important idea: a small "crack" doesn't stay a crack; it propagates and amplifies until it brings down the system.

## The shape of real outages

A typical post-mortem reads like a chain reaction:

1. **A small thing fails** — a single DB query slows down because of a missing index, a flaky network, a config change.
2. **The slow query holds a resource** — a DB connection, a worker thread, a memory allocation.
3. **The resource pool fills** — every new request to that path waits for a connection.
4. **Upstream callers time out and retry** — multiplying the load on the already-slow system.
5. **Upstream services exhaust their own pools** — they're all stuck waiting on the slow downstream.
6. **The cascade spreads** — what was one slow query is now an outage.

The crack in step 1 was tiny. By step 6 it's catastrophic. The path between is what this chapter is about.

## Cracks and propagation

Every system has latent defects. Most never trigger. When they do, they start as small failures — a single thread that doesn't return, a memory leak, a slow disk. The system's job is to **contain** the crack so it doesn't propagate.

The mechanism by which cracks jump between layers is almost always one of these:

- **A blocked resource pool** (DB connections, HTTP clients, thread pools).
- **An unbounded queue** (memory grows; eventually OOMs).
- **An aggressive retry loop** (multiplies the upstream load).
- **A shared resource** (one tenant's burst affects another).
- **A bad integration point** (a third-party API hangs and your service does too).

The defences (covered in [4.2](./02-timeouts-retries-circuit-breakers.md) and [4.3](./03-bulkheads-and-degradation.md)) work by **breaking the propagation path**: timeouts limit how long a thread can block; circuit breakers stop retrying a known-down dependency; bulkheads isolate pools so a burst in one doesn't kill another.

## The most common failure modes

### Slow responses (not full outages)

A service that returns errors fast is much easier to handle than one that just takes a very long time to respond. Slow responses tie up resources upstream; cascading.

If you have to fail, **fail fast**. A 500 in 50 ms is better than a 200 in 30 s.

### Thundering herd / dogpile

A popular cached resource expires. Thousands of concurrent requests all miss the cache, all hit the DB at once. The DB slows down. Stragglers pile up. The DB falls over.

Defence: single-flight, jittered TTLs, stale-while-revalidate. (See [2.2 Caching](../02_Building_Blocks/02-caching.md).)

### Resource pool exhaustion

The classic: a DB pool of 50 connections; each request holds one for the duration of a query; one slow query holds its connection for 60 s; requests queue waiting for connections; eventually the pool is fully held by slow queries and new requests time out.

Defence: aggressive query timeouts, observed pool usage with alerting, separate pools for different query classes.

### Memory leaks and slow GC

Heap fills; GC runs longer; pauses extend; the JVM/runtime stops the world for seconds; clients time out; load balancer marks the server unhealthy; cascade.

Defence: monitor heap usage and GC pauses; kill servers preventatively before they tip over; auto-scaling that replaces aging instances.

### Unbounded result sets

A query returns 10 M rows when you expected 100. The server allocates memory; OOMs. Or a paginated API returns a huge first page; the client OOMs.

Defence: always paginate; enforce server-side max page sizes; LIMIT on every query.

### Self-denial attacks

You send your own service into a death spiral by inadvertently sending it too much work. A retry storm; a marketing email that drives every user to log in simultaneously; a misconfigured client polling 100×/s.

Defence: rate limit at the edge; instrument retries; load-test the "everyone arrives at once" scenario.

### Integration-point failures

Calling out to a third party (payment gateway, email service, social login provider). They go slow or down; your service inherits their misery if you call them on the request path.

Defence: timeouts; circuit breakers; async-ify the call; fallback ("payment failed, here's a queue for retry").

### Configuration mistakes

Push a config that doubles the connection pool max; push a feature flag that turns on a slow code path for 100% of users. Half of all real outages are config changes, not code.

Defence: canary configs; staged rollouts; instrument the change with an automatic rollback trigger.

### Capacity surprises

Your scaling assumption was 2× peak; today you're at 4×. New servers can't spin up fast enough; existing servers tip over.

Defence: realistic capacity model with headroom (≤70% utilisation); pre-provision for predictable spikes; auto-scaling reactive thresholds.

### Bad deploys / non-graceful shutdowns

Rolling deploy kills servers mid-request. Long-running requests fail. Users see errors during every deploy.

Defence: graceful shutdown (SIGTERM → drain → wait → exit); LB drain timeout matching the longest expected request.

## Cascading failures — the canonical pattern

A diagram:

```
[Service A]  (calls)  [Service B]  (calls)  [Service C]
                                                 │
                                            (slowdown)
                                                 │
                                            ◄────┴─────►
                                                 │
              ┌──────────────────────────────────┘
              │
        B's threads block on C
              │
        B's thread pool exhausted
              │
        B starts returning 500 / timing out
              │
        A's threads block on B
              │
        A's thread pool exhausted
              │
        A starts returning 500
              │
   System-wide outage from a slowdown in C.
```

The math is gruesome: if C's p99 latency goes from 50 ms to 5 s, and B has 50 threads, B can hold at most 50 ÷ 5 s ≈ 10 requests/s downstream from C. If B's incoming rate is 200 req/s, B's queue fills in seconds.

This is why **timeouts everywhere** is non-negotiable. Without them, slow downstream → upstream hangs → upstream's upstream hangs → outage.

## High fan-in services — extra scrutiny

Services that many others call (auth service, user service, feature-flag service) have **high fan-in**. When they fail, every caller fails. Treat them with extra defensive care:

- Tighter timeouts.
- Aggressive caching of their responses.
- Circuit breakers ready.
- Multi-AZ replicated.
- Saturation alerts.
- Drills: run a "auth-service is slow" game day.

## Scaling effects — the surprise of size

What works at 10 machines breaks at 100. The "scaling effect" failure modes:

- **N² connections** — every node connecting to every other node = quadratic. Use gossip or a coordinator.
- **N² messages** — broadcast in mesh topologies. Use hierarchical aggregation.
- **Synchronisation contention** — a global lock with N waiters scales until N is too big.
- **Shared infrastructure saturation** — when one service grew 10×, it saturated the shared DNS / shared NAT / shared LB.
- **Self-similar load** — 10 nodes all retrying at once create 10× the original load.

When you scale by 10×, **measure** what new bottlenecks appear. They will.

## Unbalanced capacities

A service tier has 100 servers each capable of 1 K QPS. The downstream tier has 5 servers capable of 5 K QPS each — also 25 K total. But the upstream can *burst* to 100 K (it has the headroom); the downstream can't.

If upstream peaks, downstream is crushed. The mitigation: match capacities; or make the upstream throttle its rate to downstream's capacity.

## Shared resources

Database, Kafka cluster, Redis — many tenants. One tenant's burst:
- Saturates the DB CPU; all queries slow.
- Fills the Kafka topic; all consumer groups lag.
- Exhausts Redis memory; evicts everyone's keys.

**Bulkheads** ([4.3](./03-bulkheads-and-degradation.md)) isolate this. So does **quotas / rate limiting per tenant**.

## Chain of failure

Real outages are often a *chain*: a small initial failure, then a series of consequences and reactions that each add to the disaster.

Example (from airline case study):
1. Configuration change to the booking-availability system caused a stuck SQL transaction.
2. Stuck transaction held DB connections.
3. Connection pool exhausted; new requests blocked.
4. App servers ran out of threads; load balancer marked them unhealthy.
5. LB pulled them from rotation; remaining servers got more load.
6. Cascade; flights grounded.

Each step amplified. The fix would have been *anywhere*: timeouts on the SQL transaction, alarming on connection-pool usage, separate pools per query type, circuit breaker around the booking system, fail-fast on degradation.

## Murder by the masses

a service goes down because *every* user retried at once. Marketing pushed a notification → 1 M users opened the app simultaneously → auth tier crushed.

Defence:
- **Jitter** every periodic action.
- **Exponential backoff with jitter** on retries.
- **Edge rate limiting** before traffic hits your core.

## Common pitfalls

- **No timeout.** Default to infinite blocking; cascade waits to happen.
- **Aggressive retries with no backoff.** Multiply load on a struggling downstream.
- **One pool for everything.** A burst on path X starves paths Y and Z of the same pool.
- **No load-test under realistic failure.** "Works fine in QA" doesn't mean "survives prod incidents."
- **Hand-coded retry logic in 50 places.** Inconsistent backoff, missing jitter, no metrics. Centralise in a library.
- **No degraded mode.** All-or-nothing: either fully up or fully down. Build for partial functionality.
- **Trusting health checks.** A health check that returns 200 while the DB is unreachable. Health checks must check what actually serves traffic.

## What good operators do

- **Game days**: deliberately break things in production-like environments. Netflix's Chaos Monkey kills production instances. Walk through "what happens if our payment provider goes down?"
- **Postmortems** for every incident, blameless. Document the cracks; build mechanisms to break propagation.
- **Tight SLOs** on tail latency, not just averages. p99 is what users feel.
- **Runbooks** for every alert. The 3 AM on-call shouldn't be figuring it out from scratch.
- **Dashboards that the on-call can read in 30 seconds** — request rate, error rate, p99 latency, queue depth, top errors.

## Summary

| Pattern | What it does | Fix |
|---|---|---|
| Slow response | Ties up resources | Timeout aggressively |
| Thundering herd | All miss the cache together | Single-flight, jittered TTLs |
| Pool exhaustion | Blocked threads / connections | Limit per-operation; separate pools |
| Memory leak | Slow GC, OOM | Monitor; rotate instances |
| Unbounded result | Server / client OOM | Always paginate; max page size |
| Self-denial | You DDoS yourself | Jitter, rate-limit at edge |
| Integration-point hang | External dep ties up your service | Timeout + circuit-break + async |
| Bad config | Bad day | Canary + automatic rollback |
| Capacity surprise | Overload | Headroom; auto-scale on signal |
| Bad deploy | User-visible errors | Graceful shutdown; rolling drain |
| Cascading failure | Local crack → system-wide | All of the above, layered |

Failures are inevitable. **Cascade is not.** The discipline of contained failures, repeated across every integration point and every resource pool, is what separates "we had a slow afternoon" from "the airline grounded its flights for 6 hours."

Next: timeouts, retries, and circuit breakers — the three patterns that contain cascades.
