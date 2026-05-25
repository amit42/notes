# 5.9 — API Rate Limiter

> Cap how many requests a client (IP, user, API key) can make in a window. A simple-sounding problem with surprisingly deep mechanics: **fixed window vs sliding window vs sliding window with counters**, **atomicity in distributed environments**, **per-IP vs per-user trade-offs**.

## Why rate limiting

- **Prevent abuse**: DDoS, brute-force login, scraping.
- **Protect downstream**: a misbehaving client doesn't crush the DB.
- **Fairness**: one user can't starve others.
- **Revenue**: paid tiers get higher limits.
- **Smoothing**: even out spiky traffic.

Throttle status: HTTP **429 Too Many Requests**, optionally with `Retry-After` header.

## Requirements

**Functional**:
- Limit each entity (user, IP, key) to N requests per window.
- Different limits per endpoint possible.
- Return 429 when exceeded.

**Non-functional**:
- High availability — if the rate limiter is down, your security is down.
- Low latency — adds at most a few ms per request.
- Distributed — works across many app servers.

## Algorithms

Four canonical algorithms; each has trade-offs.

### Fixed window

Track count per (entity, window) where window is e.g. the current minute.

```
counter["user:42"]["2026-05-25T14:30"] = 5
```

On each request:
- Compute current window.
- Increment counter; if > limit, reject.
- Counter expires when window passes.

**Problem**: a user can send `limit` at the very end of minute 14:30 and `limit` again at the very start of 14:31 — 2× the intended rate in 2 seconds.

**Pro**: tiny memory (one int per entity).

### Sliding window log

Store a list of timestamps per entity; on each request:

```
remove timestamps older than (now - window)
if count >= limit: reject
push current timestamp
```

**Accurate**: no edge-of-window cheating.

**Cost**: memory proportional to N (one timestamp per recent request). For 500 req/hr per user × 1 M users: ~500 M timestamps. Heavy.

### Sliding window with counters

Split the window into smaller buckets (e.g., for a 1-hour limit, 60 buckets of 1 minute each).

```
For limit=500/hr:
  buckets[0..59] each track count for that minute.
  On request:
    increment buckets[current_minute]
    sum = sum of last 60 buckets
    if sum >= 500: reject
```

**Memory**: 60 ints per entity vs N timestamps.

**Accuracy**: approximate (within one minute granularity); much better than fixed window.

**Memory math**: 500 req/hr per user, sliding-window-log = 12 KB; sliding-window-counters = 1.6 KB. 86% less memory.

The interview-favourite middle ground.

### Token bucket

Each entity has a bucket holding up to N tokens. Tokens refill at rate R per second. Each request consumes 1 token; if bucket empty, reject.

```
bucket = min(N, bucket + (now - last_refill) × R)
if bucket >= 1: bucket -= 1; allow
else: reject
```

**Bursty-tolerant**: lets a user burst N requests, then enforces R steady rate.

**Used by**: AWS API Gateway, Stripe, Cloudflare.

The most production-friendly default for user-facing APIs.

### Leaky bucket

Variation: bucket holds a queue of pending requests; processed at constant rate R; if bucket full, reject.

**Smoothing**: never bursts; constant rate.

## Distributed rate limiting

A typical setup has N app servers behind a LB. Where lives the counter?

### Option A: each server tracks independently

Cheap (no network). But:
- A user who happens to spread requests across servers can exceed the global limit.
- If a user is sticky to one server (via LB), local works.

### Option B: shared cache (Redis)

Counter lives in Redis. Each app server reads/writes there.

Pros: globally consistent limit.
Cons: extra ~1 ms per request; Redis is a SPOF.

### Option C: shared cache + local cache

Server checks local cache first (allow if clearly under limit); flush to Redis periodically.

Approximate but cheap.

**Default**: Redis-backed counter. The 1 ms is worth the correctness.

## Atomicity

In Option B, multiple servers might read the count concurrently:

```
server A reads count=99 for "user:42"
server B reads count=99 for "user:42"
both: count<100; allow
both: write count=100
→ user got 2 over the limit.
```

Solutions:

- **Lua script in Redis**: read + increment + check + write atomically.
- **INCR + EXPIRE**: Redis atomic increment.
- **Distributed lock**: heavy; only for low-frequency operations.

Use Lua scripts or atomic ops; locks are over-engineering for this.

## Memory estimates

For 1M unique users, 500 req/hr limit, sliding window with counters:

- 8 bytes user ID + 60 × (4 + 2) bytes per minute bucket + 20 bytes Redis overhead = ~400 bytes
- Total: ~400 MB. Easy single Redis.

For 100M unique IPs (per-IP rate limiting), at 4 bytes per IP:
- ~40 GB. Multi-node Redis cluster.

## Per-IP vs per-user vs hybrid

| Strategy | Pros | Cons |
|---|---|---|
| Per-IP | No auth needed; catches bots | NAT'd users share IP (shared limit hurts everyone) |
| Per-user | Targets actual entities | Requires auth; can't protect /login API itself |
| Per-API-key | Cleanest for developers | Doesn't apply to anonymous traffic |
| **Hybrid** | Catches both anonymous bursts and per-user abuse | Heavier; more state |

**Default**: hybrid for production APIs. Per-IP at the edge (Cloudflare), per-user/per-key at the app layer.

## What to limit

Different endpoints, different limits:

- **Login**: very strict (5/min per IP) to prevent brute force.
- **Search**: moderate (60/min) to prevent scraping.
- **Read APIs**: generous (1000/min) for app workflows.
- **Write APIs**: by tier — free tier 10/min, paid 1000/min.
- **Account creation**: very strict (20/day per IP).

Maintain a config: `(endpoint, scope) → limit`. Default any unspecified endpoint to a global limit.

## Returning 429

Best practice: include `Retry-After` header (seconds the client should wait) and an error body explaining what happened. Some include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` to be useful.

## Hard vs soft vs elastic throttling

The Grokking case distinguishes:

- **Hard**: never exceed the limit. Strict.
- **Soft**: allow some over-limit (e.g., 10%); useful for grace periods.
- **Elastic**: allow over-limit if system has capacity; controlled by global load. Used in API Gateway services where the goal is to give users the most value when resources are free.

## Implementation cheat sheet

For a typical API:

```python
def rate_limit(user_id, endpoint):
    key = f"rl:{endpoint}:{user_id}"
    window = current_minute()
    # sliding window with counters
    pipe = redis.pipeline()
    pipe.hincrby(key, str(window), 1)
    pipe.expire(key, 3600)
    counts = pipe.execute()
    
    # sum of last 60 minutes
    minutes = redis.hgetall(key)
    total = sum(int(c) for m, c in minutes.items() if int(m) >= window - 60)
    
    return total <= limit_for(endpoint)
```

Use Lua for atomicity in production; this Python is sketch only.

## Where to enforce

The rate limiter should be at the **edge** — before the request hits expensive backends.

```
[Client] → [CDN / WAF (basic per-IP)] → [LB] → [API Gateway (per-user, per-endpoint)] → [Backend]
```

CDNs and WAFs (Cloudflare, AWS WAF) can enforce simple per-IP limits at the edge — blocking traffic before it enters your infrastructure. Layer that with per-user limits at the API gateway.

## Failure modes

- **Redis down**: fail-open (let everyone through) or fail-closed (block everyone)?
  - Default: fail-open with alerting. Better users see no rate-limit than your service is down.
  - For security-critical (login): fail-closed.
- **Hot key**: one user / IP attacked → one Redis shard hot. Shard by user_id or IP.
- **Configuration mistake**: limit set too low; legitimate users blocked. Have a kill switch.

## What to deep-dive

- **Algorithm choice** — fixed vs sliding window with counters vs token bucket; trade-offs.
- **Distributed atomicity** — Lua scripts in Redis.
- **Per-IP vs per-user** — hybrid.
- **Memory** — calculate; show you understand the cost.
- **Edge enforcement** — CDN + API gateway combination.

## Pitfalls

- **Pure fixed window** in production — 2× burst exploit at window boundary.
- **No atomicity** — small race conditions allow over-the-limit.
- **Per-IP only** — NAT users share unfairly.
- **No fall-back when Redis down** — outage on Redis = outage on everything.
- **Limit set in code, not config** — operators can't change without deploy.

## Summary

| Decision | Choice |
|---|---|
| Algorithm | Token bucket (production) or Sliding window with counters |
| Storage | Redis cluster, atomic ops via Lua |
| Scope | Hybrid: per-IP at edge, per-user/key at app |
| Edge enforcement | CDN / WAF + API gateway |
| Fail mode | Fail-open with alert (default); fail-closed for security |
| Returns | 429 + Retry-After + X-RateLimit-* headers |

Rate limiting is a deceptively rich interview problem. The senior signal: **explain the algorithm trade-offs, mention atomicity, and recognise that edge + app layered enforcement is the production answer**.

Next: Twitter Search.
