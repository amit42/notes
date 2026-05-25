# 3.3 — High Availability and Redundancy

> **High availability (HA)** is the system's ability to keep running despite component failures. Achieved via **redundancy** (extra components ready to take over), **fault tolerance** (system keeps working with reduced functionality), and **monitoring** (detect and respond to problems). Often expressed as "number of nines": 99.9% (8.7 hours/year downtime) up to 99.99999% (3 seconds/year).

## What "high availability" means

A highly available system stays online during:

- **Software crashes** (memory leaks, unhandled exceptions, OOM kills)
- **Hardware failures** (disk crashes, NIC failures, power loss)
- **Human errors** (bad configurations — the biggest single cause)
- **Planned downtime** (maintenance, upgrades)

Expressed as a percentage of uptime, often visualized as "nines":

| Availability | Downtime per year | Downtime per month | Use case |
|---|---|---|---|
| 99% | 3.65 days | 7.2 hours | Most consumer apps |
| 99.9% ("three 9s") | 8.76 hours | 43.8 minutes | Standard business apps |
| 99.99% ("four 9s") | 52.6 minutes | 4.4 minutes | Critical business apps |
| 99.999% ("five 9s") | 5.26 minutes | 26.3 seconds | Telecom, banks |
| 99.9999% ("six 9s") | 31.5 seconds | 2.6 seconds | Aircraft, life-safety |
| 99.99999% ("seven 9s") | 3.15 seconds | 0.26 seconds | Aerospace, military |

Each additional nine costs **roughly an order of magnitude more** in engineering and infrastructure. For most apps, 99.9% is a reasonable target. Don't chase nines you don't need.

## Reasons systems fail

Knowing what fails is the first step to defending against it:

### Software crashes

- Memory leaks → eventual OOM.
- Unhandled exceptions on hot paths.
- Goroutine / thread explosions.
- Slow database queries that block the event loop.
- Cascade failures (one slow downstream blocks many callers).

### Hardware failures

- Disk failures (most common physical failure).
- NIC failures, network partitions.
- CPU faults (rare but happen).
- Power supply, cooling.

### Network failures

- Cable cuts (yes, an actual backhoe).
- BGP misconfigurations.
- DDoS attacks.
- DNS issues.

### Human errors — the leader

Per Google's SRE book, ~70% of outages are caused by configuration changes — human action. The 2017 Google network config error that took down half the internet in Japan. Facebook's 2021 BGP outage. Cloudflare's many self-inflicted outages.

**The corollary**: better tooling, automated checks, code review, and gradual rollouts dramatically reduce outage rates.

### Planned downtime

- Software updates (OS patches, app deploys).
- Hardware upgrades.
- Database migrations.

Planned downtime is the easy case — schedule it for low-traffic windows. But for "always-on" systems, even planned downtime is unacceptable, and you need rolling deploys + zero-downtime migration patterns.

## Two HA strategies

### 1. Fault tolerance — break gracefully

When a component fails, the system keeps running but possibly with **reduced functionality**.

Example: a social network has services for posts, comments, likes, image upload, search. If the image-upload service is down, the rest of the site still works. Users see "image upload temporarily unavailable" instead of "everything is broken."

This is sometimes called **fail-soft** behavior. It requires:

- **Decoupled services** — failures don't cascade.
- **Graceful degradation** in the UI — show what works, hide what doesn't.
- **Circuit breakers** — stop calling a failing service to avoid making things worse.

### 2. Redundancy — replace failed components

Have spare copies of every component. When one fails, another takes over.

Two flavors:

**Active-passive (cold/warm standby)**: spare nodes sit idle, ready to take over when an active node fails. Wastes the spare's capacity until needed.

```
   Active:   A1   A2   A3
   Passive:  P1   P2   P3   ← waiting

   If A1 dies → P1 takes over.
```

**Active-active (load sharing)**: all nodes run all the time, each handling a fraction of the load. If one dies, the others absorb its share. No waste.

```
   All active:  N1   N2   N3   N4
   N3 dies → load redistributed across N1, N2, N4.
```

Modern systems mostly use active-active because it's more efficient. Active-passive is still common for things like databases (one primary, several read replicas + standbys).

## Eliminating single points of failure

A **single point of failure (SPOF)** is anything where, if it dies, the whole system dies.

Common SPOFs to look for:

- **The database**. Without it, no app. → Replicas + automatic failover.
- **The load balancer**. → Active-active LB pair.
- **DNS**. → Multiple resolvers; long TTLs on critical records.
- **The CDN**. → Multi-CDN setup.
- **A specific microservice everyone depends on**. → Replicate it; add circuit breakers.
- **Your single cloud provider**. → Multi-cloud (expensive but real).
- **Your single region**. → Multi-region (more accessible).

Eliminating SPOFs is the core of HA design.

## Multi-region — surviving data center failures

A whole data center can fail (power, fire, natural disaster). To survive that, deploy in multiple regions.

```
   Region A (US-East)        Region B (US-West)
   ┌──────────────┐          ┌──────────────┐
   │ App servers  │          │ App servers  │
   │ DB primary   │ ◀───────▶│ DB replica   │
   │              │  async   │              │
   └──────────────┘          └──────────────┘
                Global Load Balancer (DNS-based routing)
```

Patterns:

- **Active-Active multi-region**: serve from all regions; users routed to nearest one.
- **Active-Standby multi-region**: one region active, another ready to take over.

Multi-region is expensive (~2× the infra cost) and complex (cross-region replication, conflict resolution). Only justified when the cost of region-failure downtime exceeds the cost of redundancy.

## HA Clustering — the core mechanism

A **highly available cluster** is a group of nodes running together, with:

1. **Heartbeat network**: nodes continuously check each other's health.
2. **Shared state**: usually via a distributed coordination service (ZooKeeper, etcd, Consul).
3. **Automatic failover**: when a node dies, its work is reassigned.

```
   ┌────────┐    ┌────────┐
   │ Node A │←──→│ Node B │
   └────────┘    └────────┘
        ↑           ↑
        │ heartbeat │
        ↓           ↓
   ┌────────┐    ┌────────┐
   │ Node C │←──→│ Node D │
   └────────┘    └────────┘

   Shared state in ZooKeeper / etcd
```

Coordination services solve the **split-brain** problem — what if two nodes both think they're the primary because the heartbeat between them broke? Quorum-based consensus (Raft, Paxos) prevents this.

## Monitoring and automation

HA without monitoring is impossible — you can't fix what you can't see.

What to monitor:

| Metric | Why |
|---|---|
| **Latency** | p50, p95, p99 per endpoint |
| **Error rate** | 4xx, 5xx per second |
| **Throughput** | Requests/sec, queue depth |
| **Saturation** | CPU, memory, disk, network usage |
| **Per-dependency health** | DB, Redis, downstream services |

The **four golden signals** (Google SRE): latency, traffic, errors, saturation.

What to alert on:

- Symptoms users care about (slow page loads, high error rate), not internal causes (CPU > 80%).
- Alert when something is **broken** *or* about to break. Not every fluctuation.
- Page humans for **urgency-now** issues. File tickets for "deal with tomorrow."

### Automation closes the loop

Once you can detect problems, automate the response:

- **Auto-scaling**: more traffic → more servers automatically.
- **Self-healing**: failed nodes auto-replaced (K8s, autoscaling groups).
- **Auto-rollback**: bad deploy detected → previous version restored.

This reduces the failures-caused-by-human-error rate dramatically.

## RPO and RTO — the recovery vocabulary

When something does go wrong, two metrics define your recovery target:

| Metric | Question it answers |
|---|---|
| **RPO** — Recovery Point Objective | How much data are you willing to lose? |
| **RTO** — Recovery Time Objective | How fast must you be back up? |

Examples:
- A bank's transaction DB: RPO ~0 (lose nothing), RTO ~minutes.
- A blog: RPO ~24 hours (lose at most a day of posts), RTO ~hours.
- A dev / staging environment: RPO ~weeks, RTO ~days.

The lower your RPO/RTO, the more expensive your HA setup. Set them based on business need, not pride.

## The discipline summary

To run a highly available system:

1. **Identify all SPOFs** — write them down.
2. **Add redundancy** where it matters; choose active-active where possible.
3. **Build for graceful degradation** — failures should be isolated.
4. **Monitor everything** — golden signals at minimum.
5. **Automate recovery** — humans are the slowest part.
6. **Test failure** — chaos engineering: kill random nodes and see what happens.
7. **Run postmortems** without blame — every outage is a chance to improve.

The result: a system that survives the inevitable failures of its components. Next: load balancing — the workhorse of HA infrastructure.
