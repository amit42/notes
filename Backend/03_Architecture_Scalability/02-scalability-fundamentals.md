# 3.2 — Scalability Fundamentals

> **Scalability** is the system's ability to handle increased load by adding resources. Two main axes: **vertical** (bigger box) and **horizontal** (more boxes). Modern apps lean horizontal because vertical hits hard ceilings; but vertical is simpler and cheaper for moderate scale.

## What "scalability" actually means

> Scalability is the capability of a system to handle a growing amount of work, or its potential to be enlarged to accommodate that growth.

In practice: if your traffic doubles, can your system keep up — within reason — by adding more resources?

Key clarifications:

- **Scalability ≠ performance.** A fast single-machine app can be the *opposite* of scalable if you can't add more machines to handle more users.
- **Scalability is about *increment***, not absolute size. A small service that can serve 10 users today and 10 million tomorrow with little code change is more scalable than a giant service that can't grow further.
- **Linear scalability** is the goal — 2× resources → 2× throughput. **Sub-linear** is normal (overhead eats into the gain). **Super-linear** is rare and usually means a bug.

## Vertical vs horizontal scaling

The two fundamental axes:

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| **Approach** | Bigger machine | More machines |
| **Mechanism** | Add CPU, RAM, disk to one server | Add more servers behind a load balancer |
| **Limit** | Largest machine money can buy | Software architecture (sharding, statelessness) |
| **Failure** | One machine = single point of failure | Multiple machines absorb failures |
| **Code changes** | None needed | Often significant (state, consistency) |
| **Deploy** | Downtime to upgrade | Rolling deploys possible |
| **Cost curve** | Non-linear — top-of-line hardware is exponentially priced | Linear — add commodity machines |

### Vertical scaling

You take your current machine and make it more powerful: more cores, more RAM, faster disk. The application doesn't know; it just runs on a fatter box.

```
   Before:       4-core, 16GB    →    After:    32-core, 256GB
       Same application, same code, same DB connection — just bigger.
```

✓ **Why it's appealing**: zero code changes. Same single-machine assumptions hold. Transactions remain trivial. Debugging stays simple.

✗ **The ceiling**: there's a largest possible machine. Even cloud providers cap at, e.g., 192 vCPU / 384 GB RAM for the biggest standard instances. Some workloads can't be served by any single machine.

✗ **The cost curve**: a machine 2× faster usually costs much more than 2× as much. Going from a $0.10/hr instance to a $10/hr instance is not 100× more performant.

### Horizontal scaling

You add more machines, putting a load balancer in front. Each machine runs a copy of the application.

```
                  Load Balancer
                 /     |     |     \
                ▼      ▼     ▼      ▼
             App-1  App-2  App-3  App-4
                  |     |     |     |
                  └─────┴──┬──┴─────┘
                           ▼
                       Database
```

✓ **No ceiling** (until you run out of money or the architecture's parallelism limit).
✓ **Failure isolation** — one machine down isn't catastrophic.
✓ **Cost is mostly linear** — add commodity boxes as needed.

✗ **Requires statelessness** — each request might land on any machine, so app servers can't hold per-user state in memory (use Redis / DB).
✗ **Cache coherence** — caches across machines need invalidation strategy.
✗ **Sticky sessions or shared session storage** to handle authentication.
✗ **Database becomes the bottleneck** — many app servers all hitting one DB.

## Which approach right now?

Most modern systems do **both**, in this order:

1. Start with one big-enough machine (vertical).
2. Add a load balancer + 2-3 machines (horizontal, lightly).
3. Scale horizontally as traffic grows.
4. Vertically scale the database (or its pieces) until you have to shard.
5. Eventually shard the database (chapter 4, microservices).

A team-of-3 startup might be vertical all the way to a million users. A team-of-50 will be horizontal from day 1 on AWS / GCP.

## What stops you from scaling — bottlenecks

In every system, *something* is the limit. Common bottlenecks:

| Bottleneck | Symptom | Fix |
|---|---|---|
| **CPU** | App servers pegged at 100% under load | Add servers (horizontal) or larger boxes |
| **Memory** | OOM kills, GC pauses | More RAM or fewer in-memory caches |
| **Database** | Slow queries, lock contention | Indexes, read replicas, caching, sharding |
| **Network** | Saturated bandwidth, packet loss | Bigger network, CDN |
| **Disk I/O** | High iowait, queue depth | Faster SSDs, NVMe, RAM-only data structures |
| **External APIs** | Slow third-party calls | Caching, async, fan-out limits |
| **Locks / contention** | Lots of threads waiting | Reduce shared state, more granular locking |

**The bottleneck is rarely where you guess.** Always measure. Profilers, APM tools, slow-query logs are how you find the actual constraint.

When you fix one bottleneck, the next-most-limited resource becomes the bottleneck. Performance work is whack-a-mole — relax.

## Stateless servers — the cardinal rule for horizontal scaling

For an app server to scale horizontally, **it cannot hold per-user state in memory**. If it does, requests from the same user must always hit the same server (sticky sessions), which limits flexibility.

Push state elsewhere:

- **Session state** → Redis or a database.
- **In-memory caches** → distributed cache (Redis, Memcached).
- **File uploads** → object storage (S3, GCS).
- **Background jobs** → queue (Kafka, RabbitMQ, SQS).

If your app is **fully stateless**, any request can land on any server. Load balancers distribute traffic. New servers can be spun up and torn down freely.

## What "horizontally scalable" requires

A horizontally-scalable system typically has:

1. **Stateless app servers** behind a load balancer.
2. A **shared state store** (DB / Redis) that itself can scale.
3. **Background workers** for slow tasks, taking jobs from a queue.
4. **A CDN** for static assets so app servers don't serve them.
5. **Health checks** so the LB knows which servers are healthy.
6. **Auto-scaling** that spins up/down based on metrics.

Modern cloud (AWS / GCP / Azure) gives you all of these as managed services. Kubernetes coordinates them.

## Testing scalability

You can't claim a system scales until you've tested it:

| Test type | What it does | Example |
|---|---|---|
| **Load test** | Steady traffic at expected production levels | "200 RPS sustained for 1 hour" |
| **Stress test** | Push past production levels until something breaks | "Ramp from 0 → 5000 RPS" |
| **Soak test** | Hold steady load for many hours / days | "1000 RPS for 48 hours" |
| **Spike test** | Sudden traffic burst | "Jump from 100 to 10000 RPS instantly" |
| **Breakpoint test** | Find where the system can no longer keep up | Increment load until response times blow up |

Tools: k6, JMeter, Locust, Gatling, Vegeta.

Without these, "scalable" is just a claim.

## The scalability hierarchy

A rough ladder of what you reach for as load grows:

```
0–1k users:    one server, one DB. You're fine.

1k–10k:        load balancer + 2–3 app servers. Stateless.

10k–100k:     + CDN for static. + Redis cache. Read replicas on DB.

100k–1M:       + background workers. + queue (Kafka/SQS). Sharded DB?

1M–10M:        + microservices for parts under load. + multiple regions.

10M+:          + custom infrastructure. Probably your own DC or extensive cloud.
```

At each step, the cost (engineering time, operational complexity) grows. **Don't skip ahead.** Build for the load you have, not the load you imagine you'll have.

## The premature optimization warning

The famous Knuth quote applies double to scalability:

> "Premature optimization is the root of all evil."

A startup spending 6 months on K8s + service mesh + auto-scaling for an app with 100 daily users is *killing themselves*. Build the simplest thing that works. Add complexity only when concrete pain forces it.

The corollary: **understand what would break first** at each level of scale. Then you're ready when it happens.

Next: high availability — keeping the system up when components fail.
