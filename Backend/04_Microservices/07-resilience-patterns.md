# 4.7 — Resilience Patterns: Timeouts, Retries, Circuit Breakers, Bulkheads

> In a distributed system, **failure is the default**. Services time out. Networks blip. Downstream dependencies are slow or broken. Without resilience patterns, one slow service can cascade into a system-wide outage. Master four basics: **timeouts**, **retries**, **circuit breakers**, **bulkheads** — and you've defended against the most common failure modes.

## Why you need this

A naive service:

```
Service A calls Service B.
Service B is slow today.
Service A's threads pile up waiting for B.
Service A's thread pool exhausts.
Service A can't serve any traffic — including for unrelated endpoints.
Service A's clients pile up.
Cascade.
```

One slow downstream **bubbles up to take down the whole system**. Resilience patterns break that chain.

## 1. Timeouts

> "If you don't set a timeout, you've set an infinite timeout."

Every outbound network call should have a deadline. If it hasn't returned by then, give up.

```python
response = requests.get(url, timeout=2.0)   # 2 seconds, no more
```

### How to set timeout values

Pick based on:
- **Downstream's p99 latency**: the timeout should be larger than the 99th-percentile normal response time.
- **User patience**: a human waits for ~5 seconds before giving up on a page. Internal calls have less budget than that.

A typical pattern:
- DB queries: 500ms-2s.
- Internal RPC: 1-5s.
- External APIs: 5-30s.

Set timeouts at every layer:
- HTTP client.
- DB client.
- Total request budget (overall request shouldn't exceed N seconds).

### Cascade-aware timeouts

If service A has a 5s timeout, and A calls B, and B calls C — C shouldn't have a 5s timeout too (no headroom for the chain).

Use **deadline propagation**: the deadline is passed downstream as a header. Each service shrinks the budget for its own work. C knows it has 4.5s; D knows it has 4.0s; etc.

gRPC supports this natively. With REST, you propagate via a custom header.

## 2. Retries

When a call fails, retrying often succeeds. But retry must be done carefully or it makes things worse.

### When to retry

**Retryable**:
- Network errors (connection refused, timeout, etc.).
- 5xx HTTP errors (server problems).
- Specific rate-limit responses (with backoff).

**NOT retryable**:
- 4xx HTTP errors (your fault — retrying won't help).
- Validation failures.
- Non-idempotent operations (retry might double-charge).

### Idempotency is mandatory

A retried call might be processed twice (the original succeeded but the response was lost). The downstream must handle duplicate calls safely:

- Use **idempotency keys** so the server can dedupe.
- Use HTTP verbs honestly (GET safe, PUT idempotent, POST often not — be careful).

### Exponential backoff

Don't retry immediately and forever. Wait longer each time:

```
Attempt 1: fail
Wait 100ms.
Attempt 2: fail.
Wait 200ms.
Attempt 3: fail.
Wait 400ms.
...
```

Add **jitter** (small random variation) so many clients aren't retrying in lockstep:

```python
import random
sleep(min(base * (2 ** attempt) + random.uniform(0, 100), max_delay))
```

### Don't retry forever

Set a maximum: typically 3-5 attempts. After that, fail to the caller.

## 3. Circuit breakers

When a downstream is consistently failing, **stop calling it**. Calling a service that's down just slows you down without helping.

The circuit breaker has three states:

```
  CLOSED (normal): calls pass through. Track failures.
      │
      │ too many failures
      ▼
  OPEN (broken): immediately fail without calling downstream.
      │
      │ wait period elapses
      ▼
  HALF-OPEN: allow a few test calls. If they succeed → CLOSED. If they fail → OPEN.
```

### Why it helps

When B is down:
- Without breaker: every caller waits 5s for timeout. Threads pile up. A's pool exhausts.
- With breaker: after the first few failures, calls **fail immediately** (~1ms). A degrades gracefully.

A degrades to "feature unavailable" instead of "site down."

### Hystrix — the canonical implementation

Netflix's **Hystrix** popularized circuit breakers in Java. It's been deprecated (replaced by **Resilience4j**) but the patterns it codified are everywhere now.

Configure:
- Failure threshold (e.g., 50% failures in 20 calls).
- Open state duration (e.g., 5 seconds before going half-open).
- Timeout per call (different from breaker — protects each call).

Most languages have library equivalents: **Polly** (.NET), **Resilience4j** (Java), **opossum** (Node.js), **hyx** (Python), **gobreaker** (Go).

### Fallback values

When the breaker is open (or the call fails), return a **sensible default**:

```python
try:
    recommendations = recommendation_service.get(user_id)
except CircuitOpenException:
    recommendations = get_default_recommendations()  # cached or generic
```

Falling back to a degraded experience is much better than showing an error page.

## 4. Bulkheads

Named after ship compartments: if one section floods, the bulkheads prevent the whole ship from sinking.

In code: **isolate resources** so one slow downstream can't starve others.

### Thread pool isolation

Don't share one thread pool across all downstream calls. Use **separate pools per downstream**:

```
Thread pool for service A: 20 threads
Thread pool for service B: 20 threads
Thread pool for service C: 5  threads (low-priority)
```

If C goes slow, only its 5 threads block. A and B keep humming.

### Connection pool isolation

Same idea for DB connection pools — don't let one query type monopolize all connections.

### Semaphore isolation

Limit concurrent calls to a specific downstream:

```python
semaphore = Semaphore(10)  # max 10 concurrent calls

with semaphore:
    result = call_downstream()
```

If you're already at 10 in-flight, the 11th caller fails fast instead of queueing.

## Combining the patterns

A typical resilience setup combines all four:

```python
@circuit_breaker(failure_threshold=10, reset_timeout=30)
@retry(max_attempts=3, backoff="exponential")
@timeout(seconds=2)
@bulkhead(concurrent_limit=20)
def call_downstream():
    return http_client.get(url)
```

Order matters:
- **Timeout** wraps each individual call.
- **Retry** wraps the timed call (each attempt subject to timeout).
- **Bulkhead** limits concurrency.
- **Circuit breaker** wraps the whole thing.

## What service meshes give you for free

If you have a **service mesh** (Istio, Linkerd), most of these are configurable per-route without changing code:

```yaml
# Istio
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-svc
spec:
  http:
    - timeout: 2s
      retries:
        attempts: 3
        perTryTimeout: 1s
      route:
        - destination: { host: order-svc }
```

Set timeouts, retries, circuit breakers at the mesh level. Application code stays clean.

## Other resilience patterns

### Rate limiting

Reject requests that exceed a quota. Protects against load spikes and abusive clients.

```python
@rate_limit("10/second", per="ip")
def expensive_endpoint(): ...
```

Common algorithms: token bucket, leaky bucket, sliding window.

Implement at: API gateway (best), service mesh, or in-app.

### Throttling

Slow down requests instead of rejecting (200 with a delay or 429 with retry-after header).

### Load shedding

Under extreme load, deliberately drop low-priority requests to keep critical paths working.

```python
if cpu_usage > 0.9 and request.priority == "low":
    return 503, "service overloaded"
```

### Graceful degradation

Plan for what the service does when dependencies are down. The recommendation engine returns generic recs. The cart shows "items unavailable" instead of crashing.

### Health checks

Each service exposes a health endpoint. Load balancers and orchestrators use it to know who can serve traffic.

### Chaos engineering

Deliberately inject failures to find weak spots. **Chaos Monkey** (Netflix) randomly kills production instances. **Gremlin**, **Litmus**, **Chaos Mesh** are tools for this.

If your system can't survive Chaos Monkey killing a random instance, you're not ready for production.

## A reasonable default

For each outbound call from your service:

1. Set a **timeout**.
2. Wrap in a **circuit breaker**.
3. Allow **retry with exponential backoff + jitter** for retryable errors only.
4. **Bulkhead** per-downstream (separate thread/connection pools).
5. Have a **fallback** for when the call ultimately fails.

For each inbound endpoint:

1. **Rate limit** per client / route.
2. **Validate** input fast; reject malformed requests early.
3. **Health check** endpoint separate from business endpoints.
4. **Timeout** internally — abort if work takes too long.

## What kills systems despite all this

Even with patterns in place, systems still fall over from:

- **Retry storms**: every client retries simultaneously, multiplying load.
- **Cache stampede**: popular key expires, everyone hits the DB.
- **Cold cache after restart**: traffic hits a freshly-launched instance, overwhelms it.
- **Auto-scaling lag**: spike arrives faster than new instances can boot.
- **Resource exhaustion**: file descriptors, threads, memory.
- **Correlated failures**: dependent services failing together.

Build for these too: dead-letter queues, request hedging, deliberate retry budget, slow ramps for new instances.

## Summary

| Pattern | Defends against |
|---|---|
| **Timeout** | Slow / hung downstream |
| **Retry** | Transient network blip |
| **Circuit breaker** | Persistently-failing downstream |
| **Bulkhead** | One slow downstream starving others |
| **Rate limit** | Abusive / spiky callers |
| **Load shedding** | Overload |
| **Fallback** | Degrade gracefully when dependency fails |
| **Health check** | Removing broken instances from rotation |

Resilience is a discipline. It's the difference between "the site is down because Service X is slow" and "Service X is down; the site shows a graceful message." Practice the patterns until they're reflex.

Next: Kubernetes — orchestrating microservices at scale.
