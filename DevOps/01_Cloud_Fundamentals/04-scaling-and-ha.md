# 1.4 — Scaling, Elasticity, and High Availability

> The cloud's killer feature is elasticity: you add capacity in seconds and remove it when you don't need it. Done well, you can serve a 100x traffic spike with no degradation and no over-provisioning bill. Done badly, you autoscale into your monthly budget at 3am. This chapter covers the mental model: vertical vs horizontal scaling, regions, AZs, redundancy, and replication.

## Vertical vs horizontal scaling

Two ways to make a system handle more load:

- **Vertical scale (scale-up).** Bigger machine. 4 vCPUs → 32 vCPUs. Simple, no app change. Hits a ceiling — single-machine size is bounded.
- **Horizontal scale (scale-out).** More machines. 1 instance → 10 instances behind a load balancer. No ceiling in principle. Requires the app to be stateless or to coordinate state externally.

```
   Vertical                          Horizontal

   ┌─────┐                          ┌────┐ ┌────┐ ┌────┐ ┌────┐
   │  ▲  │                          │ s1 │ │ s2 │ │ s3 │ │ s4 │
   │  ▲  │   "bigger"               └────┘ └────┘ └────┘ └────┘
   │  ▲  │                                "more"
   └─────┘
```

In the cloud, you start vertical (cheap and simple), then go horizontal when the vertical ceiling is in sight or cost crossover hits (very large EC2 instances get expensive per-vCPU).

## Statelessness — the prerequisite for horizontal scale

For horizontal scale to work, any request must be servable by *any* instance. That means no local state.

```
   Bad:                              Good:

   Pod A: session={user:1}           Pod A: stateless
   Pod B: session={user:2}           Pod B: stateless
   Pod C: session={user:3}           Pod C: stateless
                                     ↓ ↓ ↓
                                     Redis: session store
```

State lives in:

- **Caches** (Redis, Memcached) for sessions, ephemeral data.
- **Databases** for durable data.
- **Object storage** (S3) for blobs.
- **Caches at the edge** (CDN, browser) for read-mostly content.

Statelessness applies at the *instance* level. The system has state; the compute layer doesn't.

## Auto-scaling

The cloud's elasticity manifests as **auto-scaling groups** (AWS terminology; similar on GCP, Azure, K8s).

```
   ┌──────────────────────────────────────────────┐
   │  Auto Scaling Group                          │
   │                                              │
   │   ┌───┐ ┌───┐ ┌───┐                          │
   │   │ A │ │ B │ │ C │   ← active instances     │
   │   └───┘ └───┘ └───┘                          │
   │                                              │
   │  min=2  max=10  desired=3                    │
   │                                              │
   │  Scale up:  CPU > 70% for 5 min              │
   │  Scale down: CPU < 30% for 15 min            │
   └──────────────────────────────────────────────┘
```

The group has a min, max, and desired count. A scaling policy decides when to change the desired count based on metrics (CPU, request rate, queue depth). New instances are launched from a **launch template** that defines AMI, instance type, user-data script.

Three flavors of scaling triggers:

- **Reactive (metric-based).** Scale on CPU, RAM, request rate, custom CloudWatch metric. The common case.
- **Scheduled.** Scale up at 8am, down at 8pm. Useful for predictable diurnal traffic.
- **Predictive (ML-based).** Algorithms predict load and pre-provision. AWS Predictive Scaling, GCP autoscaler ML mode.

### The autoscaling pitfalls

- **Scale-up is slower than you think.** A new EC2 instance takes 1-3 min to launch, register with the LB, and pass health checks. If your traffic spike is 30s long, autoscaling won't help — pre-provision headroom.
- **Scale-down too aggressive = thrashing.** Cool-down periods prevent rapid up/down cycles.
- **Health checks must be correct.** A bad health check makes new instances die immediately and the group thrashes.
- **App startup time matters.** A JVM that takes 60s to warm up means slow scale-up. Optimize startup.

## Regions and Availability Zones

Hyperscalers organize physical capacity hierarchically.

```
   ┌────────────────────────────────────────────────────────────┐
   │  Region: us-east-1 (Northern Virginia)                     │
   │                                                            │
   │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌──────────┐ │
   │  │   AZ-1a   │  │   AZ-1b   │  │   AZ-1c   │  │   AZ-1d  │ │
   │  │           │  │           │  │           │  │          │ │
   │  │ ┌───────┐ │  │ ┌───────┐ │  │ ┌───────┐ │  │ ┌──────┐ │ │
   │  │ │ DC 1  │ │  │ │ DC 2  │ │  │ │ DC 3  │ │  │ │ DC 4 │ │ │
   │  │ └───────┘ │  │ └───────┘ │  │ └───────┘ │  │ └──────┘ │ │
   │  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └────┬─────┘ │
   │        │              │              │             │       │
   │        └──────────────┴──────────────┴─────────────┘       │
   │                  inter-AZ links (low latency)              │
   └────────────────────────────────────────────────────────────┘
       │                                                 │
       └─── inter-region links (transit + egress $) ─────┘
```

- **Region** — a geographic area (us-east-1, eu-west-1, ap-southeast-2). Pick by user proximity, regulatory requirements, service availability.
- **Availability Zone (AZ)** — an isolated data center *within* a region. Physically separate (different power, cooling, networking) but connected with low-latency links (~1-2ms within a region).
- **Edge location** — small CDN POPs around the world for CloudFront / Cloud CDN. Different concept.

**The rule of thumb:** deploy across multiple AZs within a region for HA against a data center failure. Deploy across multiple regions only for true geographic distribution or DR.

## High availability (HA)

HA = the system stays up despite component failures.

The basic recipe in the cloud:

1. **Stateless app tier, multi-AZ.** Auto-scaling group spread across 3 AZs. If one AZ dies, two-thirds of capacity is still available and the ASG launches replacements in the surviving AZs.
2. **Load balancer that's itself multi-AZ.** ALB/NLB by default are multi-AZ.
3. **Database with multi-AZ replication.** RDS Multi-AZ; Aurora's storage layer; DynamoDB (always multi-AZ).
4. **Data backed up to a different region** (for DR, not just HA).
5. **Health checks at the load balancer.** Pull bad instances out automatically.

```
                     ┌──────────────┐
   Users ──── DNS ─▶ │  Route 53    │
                     │  (multi-AZ)  │
                     └──────┬───────┘
                            │
                     ┌──────▼───────┐
                     │     ALB      │  multi-AZ by default
                     └──────┬───────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
        ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
        │   AZ-a    │ │   AZ-b    │ │   AZ-c    │
        │ app x 2   │ │ app x 2   │ │ app x 2   │
        └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
              │             │             │
              └─────────────┼─────────────┘
                            │
                     ┌──────▼───────┐
                     │   RDS multi-AZ │
                     │   (primary in  │
                     │   AZ-a, replica│
                     │   in AZ-b)     │
                     └────────────────┘
```

This pattern survives:

- A single instance crash (ASG replaces).
- A single AZ failure (capacity drops by ~33%, system continues).
- A DB failover (~30-60s of write unavailability during RDS Multi-AZ failover).

It does *not* survive:

- A full region outage (rare but real — AWS us-east-1 has had bad ones).
- A logical failure (bad config push to all AZs simultaneously).
- A noisy-neighbor at the platform level.

For those, you need multi-region (DR) and progressive deployment (chapter 6 / 8).

## Redundancy and replication

Two related but distinct concepts:

- **Redundancy.** Extra capacity so a failure doesn't take you down. Three app instances when two would suffice. Two ALBs in front of one fleet (rare). Multi-AZ database replicas.
- **Replication.** Copying data so a single failure doesn't lose it. Sync (slow, durable) or async (fast, eventually consistent). Cross-AZ within a region; cross-region for DR.

**Replication modes:**

- **Sync replication.** Write acknowledged only after replica confirms. Strong durability; latency penalty (~1-2ms per AZ hop). RDS Multi-AZ is sync.
- **Async replication.** Write acknowledged after primary; replica catches up. Faster writes; small data-loss window on failover. Read replicas typically async.

The CAP trade-off (consistency vs availability) shows up here — sync = C, async = A.

## Cloud-native HA patterns

Beyond multi-AZ:

- **Auto-healing.** Health-check fails → instance terminated → ASG replaces. The instance is "cattle, not pets."
- **Load shedding.** Under overload, drop non-critical work. Better degraded than down.
- **Circuit breakers.** Stop calling a downstream that's failing. Fail fast instead of timing out.
- **Bulkheads.** Isolate workloads so one's failure doesn't cascade.
- **Chaos engineering.** Deliberately break things (Netflix's Chaos Monkey) to verify HA holds.

These overlap with the Resilience patterns in `../Backend/04_Microservices/07-resilience-patterns.md`.

## Common pitfalls

- **Single-AZ deployments.** Easy to forget. Subnets default to one AZ; if your ASG launches in one subnet, you're single-AZ.
- **Database HA forgotten.** App tier multi-AZ, DB single-AZ. The DB fails, the app stack is useless.
- **"It's autoscaling" as load testing.** Autoscaling doesn't protect from app-level bugs that scale with load (DB connection exhaustion, etc).
- **Cost from over-provisioning headroom.** Headroom > 50% suggests autoscaling isn't tuned.
- **Stateful workloads with naive scaling.** Scaling a stateful Pod down loses data unless persistent storage is properly attached.

## Summary

| Concept | One-line |
|---|---|
| Vertical scale | Bigger machine. Simple, has a ceiling. |
| Horizontal scale | More machines. Needs statelessness. |
| Auto-scaling | Reactive (metric), scheduled, or predictive. Min / max / desired. |
| Region | Geographic area. |
| Availability Zone | Isolated data center within a region. |
| Multi-AZ default | The HA baseline — always deploy across ≥ 2 AZs. |
| Replication | Sync (strong, slow) or async (fast, lossy). |
| HA != DR | HA = stay up within a region. DR = recover from regional disaster. |

Next: [1.5 Storage on the Cloud — Object, Block, File](./05-cloud-storage.md).
