# 4.2 — Timeouts, Retries, and Circuit Breakers

> Three patterns, used together, contain almost every cascading failure: **timeouts** stop you waiting forever on a stuck dependency; **retries** absorb transient failures; **circuit breakers** stop you hammering a dependency that's down. The Backend tome's [4.7 Resilience Patterns](../../Backend/04_Microservices/07-resilience-patterns.md) covers the microservices framing; this chapter goes deeper on the trade-offs and the gotchas.

## Timeouts — the most underused control

**Every** I/O operation must have a timeout. Network calls, DB queries, file reads, anything that can hang.

Without timeouts, your service is at the mercy of every downstream's worst day. A 30-second hang on a single DB query holds a thread for 30 seconds; under load, that's enough to exhaust your thread pool and bring down the service.

### What to timeout on

Three timeout categories you'll see in HTTP clients:

- **Connection timeout** — how long to wait for the TCP/TLS handshake. 1-5 seconds is standard.
- **Read timeout** — how long after sending a request before giving up on a response. Service-specific; usually 1-10 seconds.
- **Total / request timeout** — overall budget for the whole request. Often shorter than read for fast endpoints.

For DB queries: **statement_timeout** (Postgres) and per-query timeouts at the application layer.

For HTTP servers: **request timeout** (whole-request) and **idle keep-alive timeout** (connection reuse).

### Picking the timeout

Use percentile-based reasoning:

- p99 of a healthy downstream is X ms.
- Set your timeout at 2-3× p99.
- If the downstream regularly approaches your timeout, that's a signal.

For most consumer-facing APIs, **1-second total timeout** is a good default. If a downstream genuinely takes longer, make the upstream async (queue the work) — don't hold a user request open for 30 seconds.

### Devoid of timeouts — a real risk

Many libraries don't set timeouts by default. Java's `URLConnection`, Python's `requests` (without `timeout=`), most JDBC drivers. **Audit your libraries** — set timeouts explicitly. A library that does I/O without a timeout argument is a footgun.

### Resource-pool timeouts

A timeout on the call isn't enough — the **acquisition** of the resource (connection from the pool) also needs a timeout. Otherwise a starved pool blocks new requests indefinitely.

```
pool.getConnection(timeout=2s)  // wait at most 2s for a connection
connection.executeQuery(query, timeout=5s)  // execute the query, max 5s
```

Both timeouts. Always.

## Retries — when and how

If the underlying operation is **idempotent** and the failure looks **transient**, retry. Otherwise: don't.

### Idempotent vs not

- **Idempotent**: doing it twice has the same effect as doing it once. GET requests, "set value to X," "create user with ID Y" (assuming Y is the unique key).
- **Not idempotent**: doing it twice has different effects. POST that creates a new user with auto-generated ID; "increment counter by 1."

Retrying a non-idempotent operation can corrupt state (double-charge a credit card; create two orders).

### Making operations idempotent

Most operations *can* be made idempotent with effort:

- **Client-generated UUIDs** for entities (creates "if not exists" semantics).
- **Idempotency keys** in headers (e.g., Stripe's `Idempotency-Key`): server stores the key and dedupes requests.
- **Conditional updates** (`UPDATE ... WHERE version = X`) — natural retry, no double effect.

Stripe's idempotency-key design is the gold standard; mirror it for any payment-like operation.

### Backoff

Don't retry immediately. Don't retry at a constant interval. Use **exponential backoff with jitter**.

```python
def retry_with_backoff(operation, max_retries=5):
    for attempt in range(max_retries):
        try:
            return operation()
        except TransientError:
            if attempt == max_retries - 1:
                raise
            base = 2 ** attempt          # 1, 2, 4, 8, 16 seconds
            jitter = random.uniform(0, base * 0.5)
            sleep(base + jitter)
```

The **jitter** matters: without it, every retrying client wakes at the same moment, slamming the downstream simultaneously (a self-DDoS). Random jitter desynchronises them.

### When *not* to retry

- **The operation is non-idempotent** and you don't have an idempotency key.
- **The failure is permanent** (4xx errors except 408, 429): retrying won't help.
- **The downstream is overloaded** (5xx with retry-after; or your circuit breaker is open) — retrying makes it worse.
- **You're already up against the timeout budget**: a retry will exceed it.

### Retry budget

A modern pattern: track retries globally and **cap them at, say, 10% of normal request rate**. If retry rate exceeds 10%, the downstream is clearly overloaded; don't add more retries until it recovers.

Implemented in some service meshes (Envoy supports retry budgets); often rolled by hand in client libraries.

## Circuit breakers — stop calling when it hurts

Inspired by household electrical breakers: when current is too high (too many failures), trip the breaker; calls fail immediately without attempting the broken downstream. After a cool-off period, allow a probe call; if it succeeds, close the breaker; if it fails, stay open.

### Three states

```
CLOSED → (failure threshold reached) → OPEN
                                          │
                                  (cool-off elapses)
                                          │
                                          ▼
                                      HALF-OPEN
                                          │
                                  ┌──── (probe call) ─────┐
                                  │                        │
                            (success)                  (failure)
                                  │                        │
                                  ▼                        ▼
                              CLOSED                     OPEN
```

- **Closed**: normal operation; track failures.
- **Open**: fail fast without calling; immediately return error / fallback.
- **Half-open**: a single test call to check if downstream recovered. If yes → closed; if no → back to open.

### Failure threshold

"Too many failures" — what counts? Two common approaches:

- **Count-based**: trip after N consecutive failures, or N failures in a window.
- **Density / rate-based**: trip when failure rate over the last window exceeds X%.

Density-based is usually better — handles bursty traffic better than count-based.

### Fallback behaviour

When the breaker is open, what does the caller see? Three options:

1. **Immediate error** — fail fast. The upstream knows to handle the error.
2. **Cached / stale fallback** — return the last successful response.
3. **Generic / degraded response** — "feature unavailable" without the real data.

Choose deliberately. A search endpoint can degrade to "results temporarily unavailable" while a critical lookup might need to error so the user retries.

### Per-process vs global circuit breakers

A circuit breaker should generally live **in each process**. Sharing state across processes adds another distributed-system problem; the slight loss in efficiency (each process discovers the failure independently) is worth the simplicity.

Service meshes can share circuit-breaker state across all instances of a caller — Envoy does this — but it's optional.

### Surface and observe

A breaker's state matters operationally. Log every state change; report the open / half-open count as a metric; alert when too many breakers are open.

Frequent state changes are a signal: maybe the threshold is too sensitive, or the downstream is flapping.

## Combining them

The three patterns compose:

```
Caller wants to call Service X.

1. Check circuit breaker:
   - If OPEN → return fallback immediately.
2. Make the call with a timeout.
3. On success → record success in breaker; return result.
4. On timeout / 5xx → record failure in breaker; maybe retry with backoff;
   if all retries fail, fail to caller.
```

The retry happens *inside* the breaker's "calling" path — each retry's failure counts as one breaker-failure. Be careful not to double-count.

## Real libraries

| Tool | Notes |
|---|---|
| **Resilience4j** (Java) | Modern; modular; the recommended Hystrix replacement |
| **Polly** (.NET) | Composable resilience policies |
| **Pyramid / Tenacity** (Python) | Retry libraries |
| **Hystrix** (Java) | Netflix's classic; now in maintenance mode |
| **gRPC built-in** | gRPC has retry, deadline, and load-balancing primitives |
| **Envoy / Istio** | Service-mesh-level: timeouts, retries, circuit breakers all configurable |
| **AWS SDK retries** | Built-in exponential backoff with jitter; "adaptive" retry mode in v3 |

**Default in 2026**: use the service mesh (Envoy/Istio) for service-to-service resilience; use a language-native library (Resilience4j, Polly, Tenacity) for in-process resilience.

## Composing timeouts up the stack

A user request flows through services A → B → C. Each has a timeout. They must add up to less than the user's expected timeout.

```
User browser: 2 s patience
A timeout for the whole request: 1.8 s
A → B call: 1.5 s  (B and any retries must fit)
B → C call: 1.2 s
```

The pattern: **each layer's downstream timeout < its own timeout, with a buffer**. Otherwise the user sees a hang even though every individual service "succeeded according to its own clock."

This is also why **request deadlines** (gRPC's pattern) are better than per-call timeouts: each downstream call uses the *remaining* time from the deadline, not a fresh timeout that might exceed the parent's.

## Common pitfalls

- **No timeout.** Inherits every downstream's worst day.
- **Same timeout for fast and slow operations.** "All ops timeout at 30s" means a 50-ms API and a 5-s batch both wait equally; tune separately.
- **Retrying non-idempotent operations.** Double-charges.
- **No jitter on retry backoff.** Self-DDoS.
- **Retry storms.** Three layers each retry 3 times → 27× the original load on the bottom layer.
- **Per-layer timeouts that don't add up.** Top-level times out before the bottom even started its retry.
- **Circuit breaker without fallback.** "Breaker open → error to user" is sometimes right, but often you can serve stale or degraded.
- **No observability on breakers.** They open and close silently; you don't know your downstream was flaky.
- **Treating circuit breakers as performance optimisation.** They're failure-containment. Don't trip them under load.

## What good resilience looks like

For a typical API endpoint:

```
client_call("GET /user/42")
  └── timeout 500ms
      └── retry up to 2 times with jitter (only on 5xx, 408, 429)
          └── circuit breaker by downstream service
              └── fallback: serve from cache, or return degraded JSON
                  └── log breaker state changes, alert on open
```

That's the production-quality recipe. Six lines in your client library; the difference between an outage during a downstream slowdown and a 200-with-stale-data.

## Summary

| Pattern | Default |
|---|---|
| Timeout | Yes, always. 2-3× downstream p99 |
| Retry on transient (5xx, 408, 429) | Up to 3 times; exponential backoff + jitter |
| Don't retry | Non-idempotent ops without idempotency key; permanent errors |
| Circuit breaker | Yes, around every external call |
| Failure threshold | Rate-based ~50% over a 30s window |
| Fallback | Stale cache > generic error > propagate error |
| Library | Resilience4j (JVM), Polly (.NET), Tenacity (Py), service mesh for east-west |
| Observability | Log breaker states; metric on open/half-open count |

Cascading failures kill systems. **Timeouts, retries with jitter, and circuit breakers**, applied at every integration point, contain cascades. Together they cost 50 lines of code per service and prevent millions of dollars of outage.

Next: bulkheads and graceful degradation.
