# 4.3 — Bulkheads and Graceful Degradation

> A ship's hull is divided into sealed compartments — **bulkheads**. A breach in one compartment doesn't sink the ship. The same idea, applied to software: partition resources so a failure in one part doesn't take down the whole. This chapter covers bulkheads and the family of "fail gracefully" patterns: shed load, fail fast, back-pressure, governor, and steady state.

## Why bulkheads

Without bulkheads, a single resource shared by many callers is a single point of overload:

- One pool of threads serves all endpoints — a slow `/search` exhausts the pool; `/login` becomes unavailable.
- One DB connection pool serves all queries — a slow report query starves transactional queries.
- One Redis instance serves all caches — one tenant's burst evicts everyone's keys.

Bulkheads partition the pool so each user / endpoint / class of work gets its own slice. A storm in one slice doesn't drain the others.

## Granularities of bulkheading

You can bulkhead at many levels, from coarse to fine:

```
Region / DC      ← entire failure domain (active-active multi-region)
Cluster          ← K8s namespaces for noisy tenants
Server           ← per-tenant or per-class server pools
Process          ← multiple processes for isolation (Erlang style)
Thread pool      ← within a process, separate pools per endpoint or class
Connection pool  ← separate DB / HTTP pools
CPU              ← process pinning to cores
Memory           ← cgroups / quotas
```

Pick the granularity to match the failure mode you want to contain. For most services, **thread-pool bulkheads** are the cheap, high-impact win.

## Thread-pool bulkheads

```
                ┌──── Search Pool (50 threads) ────► slow downstream OK
Service A ─────┤
                ├──── Login Pool (20 threads) ────► not affected by Search
                │
                └──── Admin Pool (10 threads) ────► always available
```

If Search downstream slows, only the Search pool fills; Login keeps running. Without bulkheads, all 80 threads would be available to any endpoint and the slow Search would exhaust them all.

Resilience4j and Hystrix call this **bulkhead isolation** (with thread pools or semaphores).

## Tenant / customer bulkheads

In multi-tenant systems, one tenant's burst can crush shared infrastructure. Bulkhead by tenant:

- **Big tenant gets a dedicated cluster** of app servers / databases.
- **Small tenants share** a "default" pool with rate limits.

Slack does this with their "tier-1, tier-2, tier-3 customer" infrastructure — top-tier customers get isolated capacity; smaller customers share.

## Bulkheads in cloud architectures

Cloud providers give you bulkheads for free if you use them:

- **Multi-AZ deployment**: AZ-level fault isolation.
- **Multi-region**: region-level fault isolation.
- **Serverless functions**: each invocation is its own compartment; one bad request can't affect another.
- **Container-per-tenant**: K8s namespaces with resource quotas.

Use them.

## The trade-off

Bulkheading wastes capacity. Three pools of 20 threads each can serve 60 concurrent requests on the **same** endpoint; one pool of 60 threads can serve 60 concurrent requests on **any** endpoint. Bulkheading sacrifices the latter to bound the former.

For services with very uneven load patterns, bulkheading can leave threads idle in one pool while the other is overloaded. Tune pool sizes to your traffic mix.

## Graceful degradation — the family of patterns

When you can't serve fully, serve partially. Better than total failure.

### Fail fast

Don't tie up resources on requests you know will fail. If a precondition is unmet (a known-down dependency, a missing required header, an expired token), return immediately.

```python
if circuit_breaker.is_open("downstream-x"):
    return error_502_fast()  # without trying to call downstream-x
```

Fail fast preserves your own capacity for the requests you *can* serve.

### Let it crash

Erlang's philosophy: when a process gets into a bad state, kill it; a supervisor restarts a clean one. Don't try to recover in place. Modern stateless systems work the same way: a misbehaving pod is killed by K8s; a healthy replacement spins up.

For this to work, processes must be **cheap to restart** and the system must be **resilient to one process being briefly down**.

### Shed load

When you're overloaded, **deliberately drop requests** to keep the rest healthy. Better to serve 90% of users well than to serve 100% of users badly.

```python
if cpu > 90% or queue_depth > THRESHOLD:
    return 503 with retry-after
```

Variations:
- Drop low-priority traffic first (analytics writes vs user logins).
- Drop biggest-impact requests (large pagination) first.
- Increase tail-trimming (drop slow queries) first.

### Back-pressure

Tell upstream "I can't take more" instead of letting the queue grow unboundedly.

In a pull model (consumer pulls): consumer slows down; producer's queue grows; producer eventually slows / drops.

In a push model (producer pushes): producer-side rate limit; explicit 503 / 429 responses; explicit channel signalling (TCP window, reactive streams).

Modern reactive libraries (RxJava, Project Reactor) have explicit back-pressure semantics. Use them when you have producer/consumer pipelines.

### Governor

A self-limit: cap the rate of expensive operations regardless of incoming traffic. Useful when an operation can hurt the system even when individual requests are fine.

```python
# Bulk import API: globally cap to 100 imports/min, regardless of who's asking
if global_imports_per_minute > 100:
    return 429
```

The governor is the safety value that protects you from yourself.

### Steady state

Design so the system can run forever without operator intervention. A classic operational maxim:

- **Bounded data**: TTLs, retention policies, automatic cleanup. Avoid "forever-growing" anything.
- **Bounded logs**: rotate, prune.
- **Bounded queues**: cap; drop when full.
- **Idempotent operations** so retries are safe.

A common pattern: a service runs fine for 6 months, then crashes. Reason: some unbounded resource (a log file, a queue, a cache) finally filled the disk. Design for steady state from day 1.

## Combining the patterns

A robust service has all of these layered:

```
Edge (LB / proxy):
  - Rate limit per IP / user.
  - Reject obviously bad traffic.
  - WAF, DDoS shield.

Service layer:
  - Bulkhead thread pools per endpoint class.
  - Circuit breaker per downstream.
  - Timeout on every I/O.
  - Retry with backoff on transient.

Downstream calls:
  - Connection pool per service, sized for normal load.
  - Pool acquisition timeout.

Inside the service:
  - Shed load when CPU > 90%.
  - Drop / 429 when queue depth > threshold.
  - Governor on expensive operations.

Storage:
  - Bounded retention (TTL).
  - Cleanup jobs for orphan data.
  - Quotas per tenant.
```

## Real-system examples

- **Netflix**: Hystrix invented the bulkhead-as-software pattern; multiple thread pools per dependency in client code.
- **AWS Lambda**: each invocation is a sandbox; runaway code can only affect itself.
- **K8s** with CPU/memory limits: cgroups bulkhead each pod.
- **Postgres connection pools** (PgBouncer): separate pools for different services / query types.
- **Cassandra**: per-keyspace and per-table resource accounting in newer versions.
- **Cloudflare**: each customer gets a per-zone rate-limit budget.

## Common pitfalls

- **One thread pool for everything.** A slow endpoint takes down the whole service.
- **No back-pressure**: unbounded queues OOM.
- **Sharing across tenants without bulkheads**: noisy-neighbour problem.
- **Bulkheads too small**: underutilised at normal load.
- **Bulkheads too large**: don't actually isolate; the system tips over before the pool fills.
- **Forgetting the "everything is fine" case.** If your design needs the bulkhead to be busy at normal load, you've sized wrong.
- **No load shedding**: when overloaded, *every* request takes longer; eventually everyone times out and no one gets served. Better to serve 80% and reject 20%.
- **Cascading retries from clients**: clients in a tight retry loop turn 1× outage into 10× load.

## A worked example: shedding load

Service X has 1000 req/s capacity. Today it's at 1200 req/s — over capacity.

Without shedding: queue grows; latency for all requests grows; eventually everyone times out; effective throughput drops to ~0.

With shedding:
- At 1000 req/s, the service is healthy.
- The 200 extra are rejected with 503 + `Retry-After: 30`.
- Clients (with circuit-breakers) back off.
- Service serves its 1000 req/s well.
- The 200 rejected come back staggered.

**Total served > with no shedding.** This is the counter-intuitive truth: aggressive rejection is often the best way to maximise served traffic during overload.

## "Throttle to survive"

A useful mental model:

> When you can't serve everyone, serve *as many as you can* with the resources you have. Reject the rest cleanly. Recover when load drops.

The alternative — try to serve everyone, fail to serve anyone — is what "death spiral" looks like.

## Summary

| Pattern | When |
|---|---|
| Bulkhead (thread/pool) | Multiple endpoint classes share resources |
| Bulkhead (tenant) | Multi-tenant SaaS |
| Bulkhead (region/AZ) | Disaster isolation |
| Fail fast | Known-bad request; broken downstream |
| Let it crash | Process state is suspect; restart cheap |
| Shed load | Overloaded; preserve throughput for some |
| Back-pressure | Async pipelines |
| Governor | Self-cap dangerous operations |
| Steady state | Always — bounded growth |

Combined with timeouts/retries/CB ([4.2](./02-timeouts-retries-circuit-breakers.md)), these patterns are the operational backbone of any production system. **Defaulting to degraded mode under stress is what separates Netflix from a college project.**

Next: capacity planning and load testing — predicting the load before it predicts you.
