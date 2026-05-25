# 6.2 — Anti-Patterns and Smells

> The negative space of system design: things that look reasonable on a whiteboard but cause real-world pain. Most production outages are not from bad code; they're from one of these anti-patterns embedded in the architecture.

## 1. Synchronous waterfall calls

**Smell**: a user request triggers a chain of synchronous service calls — A → B → C → D → ... Each adds its own p99 to the total.

**Why it's bad**:
- Latency is the *sum*, not max.
- Any link's failure cascades.
- Tail latency multiplies.

**Fix**: parallelise independent calls; async-ify dependent ones via events; aggregate at the BFF / gateway.

```
Bad:    [A]──►[B]──►[C]──►[D]           (latency = sum of all)
Good:   [A] ─┬─►[B]   (parallel)
              ├─►[C]
              └─►[D]
        max(B, C, D) latency
```

## 2. Chatty cross-shard / cross-service queries

**Smell**: a single user operation requires reading from 50 shards or making 30 service calls.

**Why it's bad**:
- N×latency.
- High dependency on every shard being up.
- Tail latency = slowest of 50.

**Fix**: denormalise; pre-aggregate; co-locate data via partition key; reduce service hops via API composition.

The Twitter timeline scatter-gather is acceptable because **N is bounded** (200 followees) and they're independent. A "fetch the user's data, then their friends, then their friends' posts" chain across services is not.

## 3. One database for everything

**Smell**: a single shared database tier serves all services, all query patterns.

**Why it's bad**:
- One service's slow query takes down the others.
- Schema couplings emerge silently.
- Scaling means scaling the whole tier.
- Independent service ownership is impossible.

**Fix**: each service owns its database (microservices canonical pattern). Cross-service queries via API; shared data via events.

But: don't over-rotate. Two services can share a DB at small scale (the "modular monolith"); split when the team and pain force it. The anti-pattern is sharing the DB **without thinking about it**.

## 4. "We'll add a cache later"

**Smell**: read-heavy service designed without considering where caches go; assumption that caching is a late-stage optimisation.

**Why it's bad**:
- When you need a cache, you're already on fire.
- Adding a cache to a system that wasn't designed with cache-invalidation in mind is a stale-data minefield.

**Fix**: design cache locations from the start. Even if you don't *populate* the cache layer immediately, the architecture should clearly show where it goes.

## 5. Ignoring tail latency

**Smell**: dashboards show p50 latency; alerts on average error rate.

**Why it's bad**:
- p50 is what most users see; p99 is what users *remember*.
- A 5% slow tail is a 5% rage-uninstall rate.
- Tail dynamics worsen as you scale (a service of 100 nodes serving p99 of 1s means ~1% of requests hit the tail, and a single page might pull from 5 services → 5% chance of tail).

**Fix**: monitor and alert on p99 and p99.9; budget your tails; "hedge" requests (send 2 in parallel, take the first response) where appropriate; speculative retries for laggy backends.

## 6. Unbounded queues / growing-forever resources

**Smell**: a queue with no size cap; a cache with no TTL; a log file rotated only when "someone notices."

**Why it's bad**:
- Eventually fills memory / disk → OOM, disk full, process death.
- Failures take down everything that depends on it.
- "Worked fine for 6 months" is the classic.

**Fix**: bound everything. TTLs on caches. Max queue length. Log rotation. Retention policies on every data store. Plan for steady state from day 1.

## 7. Aggressive retries without backoff or jitter

**Smell**: client library that retries on every error with 100ms fixed interval.

**Why it's bad**:
- Multiplies load on a struggling downstream.
- Without jitter: synchronised retry storm.
- Retries through layers compound (3-layer system with 3 retries each = 27× original load).

**Fix**: exponential backoff with jitter. Cap total retries. Circuit-breaker the dependency. Retry budgets (cap retries to 10% of normal request rate).

## 8. Health checks that don't reflect ability to serve

**Smell**: `/health` returns 200 if the process is running, ignoring DB connection, downstream health, or memory pressure.

**Why it's bad**:
- LB routes traffic to broken instances.
- Or, alternative: health-check is too aggressive (fails when DB has a blip) and the LB pulls *all* instances, causing total outage.

**Fix**: differentiate **liveness** (am I alive?) from **readiness** (can I serve traffic?). Liveness restarts on failure. Readiness pulls from rotation. Both should be cheap; readiness should reflect critical-dependency health without cascading.

## 9. Sticky sessions everywhere

**Smell**: every service uses sticky sessions to keep state local.

**Why it's bad**:
- Hot users land on the same server forever.
- Deploys cause connection storms.
- Scaling is broken: you can't shift load.

**Fix**: stateless services. Session state in Redis or a token (JWT). Stickiness only where unavoidable (WebSocket, stateful streaming).

## 10. Implicit / hidden coupling

**Smell**: Service A and Service B don't call each other, but they read/write the same DB table — and they both have implicit assumptions about schema, ordering, transactions.

**Why it's bad**:
- One team's schema change breaks the other team silently.
- The coupling is invisible until production.

**Fix**: data ownership is explicit. If A and B both need user data, one of them owns it; the other calls A's API. Events publish state changes.

## 11. The bigger-server fix

**Smell**: every scaling problem is solved by buying a bigger DB instance.

**Why it's bad**:
- Eventually you run out of "bigger." Single-machine vertical limits are real.
- It defers, doesn't solve, the architectural problem.
- One day the bigger box has an outage, and your "scalability plan" is "buy another bigger box."

**Fix**: vertical scaling is a *first* response, not a *long-term* answer. At some point, shard. Plan for the migration before it's an emergency.

## 12. Caching dynamic content without versioning

**Smell**: caching dynamic responses with long TTL; users keep seeing yesterday's data.

**Why it's bad**:
- Stale data visible to users.
- Cache invalidation gets harder with every deploy.

**Fix**: shorter TTLs; explicit invalidation on writes; cache keys include versioning so deploys don't serve old serializations.

## 13. Premature microservices

**Smell**: a team of 5 engineers, building a new product, designs 15 microservices.

**Why it's bad**:
- Operational complexity is 15× a monolith's; team doesn't have the bandwidth.
- Cross-service debugging is hard.
- Services-team mismatch: too many services per engineer = nobody owns anything.

**Fix**: start with a **modular monolith**. Split when teams + pain dictate. See the [Backend tome's 4.10 Migration](../../Backend/04_Microservices/10-migration-from-monolith.md).

## 14. Logging like a print statement

**Smell**: 100 GB of free-text logs per day; nobody reads them; nobody can search them.

**Why it's bad**:
- $$$ in storage.
- Cannot find what happened during an incident.
- Sensitive data accidentally logged.

**Fix**: structured logging (JSON); levels (DEBUG / INFO / WARN / ERROR); centralised aggregation; data retention policies; sanitisation pipeline.

## 15. Metrics without alerts; alerts without runbooks

**Smell**: dashboard with 100 metrics, on-call never knows what's important; alerts that page at 3 AM but the on-call doesn't know what to do.

**Why it's bad**:
- Alert fatigue → real alerts ignored.
- MTTR (mean time to recovery) is hours instead of minutes.

**Fix**: alerts on **symptoms users feel**; every alert has a runbook; tier alerts (page / ticket / metric-only).

## 16. SPOF you forgot about

**Smell**: KGS is a single instance. The DNS provider has one account. The TLS certs are stored in one S3 bucket with no backup. The git repo has one S3 bucket. The deploy system has one orchestrator.

**Why it's bad**: things that "aren't part of the system" can take down the system. The deploy server dying means you can't roll back during an incident.

**Fix**: audit critical paths for SPOFs. Replicate. Have a manual fallback (a runbook to do a deploy without the tool).

## 17. No graceful shutdown

**Smell**: deploy kills containers immediately; clients see connection-reset errors during every deploy.

**Why it's bad**:
- 1-2% error rate on every deploy is "we're deploying," but is felt by users.
- Pre-shutdown graceful draining is 10 lines of code.

**Fix**: SIGTERM → return 503 from health → finish in-flight requests → exit. LB removes from rotation; new traffic goes elsewhere; in-flight finishes cleanly.

## 18. Trusting client clocks

**Smell**: server logic conditional on `Date.now()` from the client.

**Why it's bad**: clients lie, devices are wrong by hours.

**Fix**: server-side timestamps for anything that matters.

## 19. Trusting clients in general

**Smell**: "the front-end will validate that"; "the mobile app rate-limits itself."

**Why it's bad**: clients can be modified, debugged, malicious. Always re-validate on the server.

**Fix**: every check on the server; defence in depth.

## 20. Big-bang releases

**Smell**: 100% deploy of new code to production at once.

**Why it's bad**: a bug affects 100% of users. Rollback affects 100%. No early warning.

**Fix**: canary deploys (1% → 10% → 50% → 100%); feature flags decouple release from deploy; blue-green for instant rollback.

## 21. "Eventually consistent is fine" without saying *how* eventual

**Smell**: design says "we use eventual consistency"; nobody asks how late "eventual" is.

**Why it's bad**: users notice. "Why don't I see my own post?" is a user-facing bug.

**Fix**: specify staleness budget for each data type. Where strong consistency matters (read-your-writes for the poster), explicitly route to primary or use a version token.

## 22. Ignoring failure modes in design

**Smell**: a clean architecture diagram; nobody asked "what happens when X is down?"

**Why it's bad**: you find out in production.

**Fix**: for every component on the diagram, ask "what if it's down? slow? returning wrong data?" Add the fallback. The diagram looks messier; the system is more robust.

## 23. "It's just N×M; we can scale by adding more instances"

**Smell**: presumed linear scaling without measuring.

**Why it's bad**: at scale, shared resources saturate (DB, queue, coordination service); locks contend; network bandwidth between services dominates. Linear scaling is the exception, not the rule.

**Fix**: measure. Load test at 2×, 5×, 10×. Find the bottlenecks before customers do.

## 24. The "we'll add observability later" trap

**Smell**: launching a service without metrics, logs, traces.

**Why it's bad**: you'll have an incident before observability is built. Debugging blind extends MTTR by orders of magnitude.

**Fix**: instrumentation is part of "done." A service launches with at least RED metrics, structured logs, and request IDs.

## Summary

The 24 anti-patterns split into a few themes:

| Theme | Recurring smells |
|---|---|
| Synchronous & chatty | Waterfall calls, cross-shard fan-out, sync to slow downstream |
| State & coupling | Sticky sessions, shared DB, hidden coupling |
| Premature complexity | Microservices too early, big-bang, no graceful shutdown |
| Ignoring failure | No health-check discipline, no SPOF audit, no observability |
| Resources unbounded | Unbounded queues, no TTL, no retention |
| Bad operational hygiene | Logging without structure, alerts without runbooks |
| Trust mistakes | Client clocks, client validation, untested scaling |

**Recognising these in a design** — and proposing fixes — is the senior-engineer signature. In an interview, when the interviewer pushes on "what could go wrong?", scan this list.

Next: the cheat sheet for the night before your interview.
