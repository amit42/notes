# 2.1 — Load Balancing

> A load balancer (LB) takes incoming requests and distributes them across a pool of backend servers. It is the first piece of infrastructure every horizontally-scaled system needs. The Backend tome's [3.4 Load Balancing](../../Backend/03_Architecture_Scalability/04-load-balancing.md) goes deeper on the basics; this chapter focuses on **where** to place LBs, **how** to choose the algorithm, and **how** they break.

## What a load balancer does

Three things, in order of importance:

1. **Distribute load** across healthy backends so no one server gets crushed.
2. **Remove unhealthy backends** from rotation via health checks.
3. **Hide the backend pool** from clients — clients address one URL; the LB picks the server.

Secondary capabilities: TLS termination, request routing (L7), authentication, request logging, rate limiting at the edge.

## Where load balancers sit

A well-designed system has LBs at **every tier**:

```
Internet
   │
   ▼
[Global LB / GeoDNS]              ← steers users to nearest region
   │
   ▼
[Regional LB / L4 (TCP)]          ← terminates TLS, distributes to L7
   │
   ▼
[Application LB / L7 (HTTP)]      ← routes by URL, host, header
   │           │            │
   ▼           ▼            ▼
[Web tier]  [API tier]   [Static tier]
   │
   ▼
[Internal LB]                     ← distributes calls to internal services
   │
   ▼
[App servers]
   │
   ▼
[Cache LB]                        ← consistent hashing across cache nodes
   │
   ▼
[Cache pool]
   │
   ▼
[DB proxy / Read-replica LB]      ← directs reads to replicas, writes to primary
   │
   ▼
[DB pool]
```

Three placements you should call out explicitly in interviews:

1. **Between clients and web servers** — the edge LB. Usually L4 + L7 + TLS termination.
2. **Between web/API servers and internal services** — internal LBs. Service mesh sidecars (Istio/Linkerd) do this automatically.
3. **Between app servers and the DB / cache** — DB proxies (PgBouncer, ProxySQL, Vitess) and cache routers.

## L4 vs L7

| Aspect | L4 (transport) | L7 (application) |
|---|---|---|
| Knows about | IP, TCP/UDP ports | HTTP method, URL, headers, body |
| Speed | Very fast (~µs) | Slower (~ms) |
| Routing | By IP/port hash | By URL path, host, cookies, headers |
| Sticky sessions | By source IP | By cookie |
| TLS | Pass-through (or terminate) | Always terminates |
| Examples | NLB (AWS), HAProxy L4, IPVS | ALB (AWS), nginx, HAProxy L7, Envoy, Traefik |

**Default to L7** unless you have a specific reason to use L4 (extreme QPS, non-HTTP protocols, TLS pass-through for end-to-end encryption requirements). L7's routing flexibility is worth the latency cost for almost all web traffic.

## Load-balancing algorithms

| Algorithm | How it picks | Best for |
|---|---|---|
| **Round-robin** | Next server in order | Equal-spec backends, stateless work |
| **Weighted round-robin** | RR with per-server weights | Heterogeneous backends |
| **Least connections** | Server with fewest active conns | Long-lived connections (WebSockets, DB) |
| **Least response time** | Fewest conns + lowest avg latency | Mixed-load APIs |
| **Least bandwidth** | Server with lowest Mbps | Streaming, large transfers |
| **IP hash / source hash** | Hash(client IP) → server | Sticky sessions without cookies |
| **URL hash / consistent hash** | Hash(URL or key) → server | Caches, sharded backends |
| **Random** | Random pick | Stateless, when balance > predictability |
| **Power of two choices** | Pick 2 random, route to less-loaded | Modern systems; near-optimal with low coordination |

**Defaults**: weighted round-robin for app servers, least-connections for DB pools, consistent hashing for caches. *Power of two random choices* is what most modern in-memory LBs (Envoy, Linkerd) use — it has surprisingly strong theoretical guarantees with near-zero overhead.

## Health checks

LBs only forward traffic to **healthy** backends. Health checks probe each backend periodically and remove failing nodes from the pool until they recover.

Three styles:

- **Active** — LB pings each backend (e.g., GET /health every 5s). Standard.
- **Passive** — LB watches real traffic; if a backend errors above a threshold, mark it unhealthy.
- **Self-reporting** — backends push health to a registry (Consul, Eureka); LB reads from there.

A good health-check endpoint:
- Returns 200 if the server can serve real traffic — not just "the process is up."
- Checks downstream dependencies that are critical (DB connection, cache reachability) but doesn't cascade them (don't let a brief Redis blip take down all your app servers).
- Is cheap; avoid /health that runs a full integration test.
- Returns a quick 503 during graceful shutdown so the LB drains traffic.

**Beware of false-positive cascades**: if your health check fails when the DB is slow, and *all* your servers depend on the DB, the LB will mark all of them unhealthy and you'll have an outage on top of an outage. The fix: separate "I'm alive" (liveness) from "I can do useful work" (readiness). Kubernetes formalises this distinction.

## Sticky sessions

Some applications require a user's requests to land on the same backend (in-memory session, WebSocket connection). Stickiness options:

- **Cookie-based** (L7) — LB inserts a cookie identifying the chosen backend.
- **IP hash** (L4) — hash source IP. Breaks behind NAT / corporate proxies where many users share an IP.
- **Token-based** — server returns a token; client sends it on retry.

**Default**: don't be sticky. Make app servers stateless and keep session state in Redis or a token (JWT). Stickiness undermines elasticity: a hot user lands on a server that can't scale away.

For WebSocket / long-lived connections, stickiness is unavoidable — but make the connection cheap to re-establish so the LB can drain a node.

## Single point of failure

A single LB is itself a SPOF. Two patterns:

- **Active-passive pair** — one LB serves traffic; the other waits. On failure, virtual IP fails over (keepalived + VRRP for self-hosted; managed by the cloud provider for AWS NLB/ALB).
- **Active-active** — both LBs serve traffic; DNS gives clients multiple IPs (or BGP anycast steers them).

In a cloud, the managed LB is already redundant within an AZ; multi-AZ deployment is one configuration flag. Use it.

## Global server load balancing (GSLB)

For multi-region deployments, you need a way to steer users to the nearest healthy region. Two main approaches:

1. **GeoDNS** — DNS returns different IPs based on the resolver's location. Cheap; relies on TTL for failover (slow: 30 s - 60 s). Used by Cloudflare, Route 53.
2. **Anycast** — one IP advertised from multiple regions via BGP; the network routes to the closest. Used by Google, AWS Global Accelerator, modern CDNs. Very fast failover; routing semantics are spooky if you have stateful traffic.

GSLB also handles regional failover: if a whole region is down, redirect to another. Plan the failover *capacity* — you don't want region A's traffic to crush region B's smaller cluster.

## Real load-balancing tools (2026 defaults)

| Need | Tool |
|---|---|
| Cloud-managed, L4 | AWS NLB, GCP TCP LB, Azure Standard LB |
| Cloud-managed, L7 | AWS ALB, GCP HTTP(S) LB, Azure App Gateway |
| Self-hosted edge, L4/L7 | HAProxy, nginx |
| Self-hosted, modern API gateway | Envoy, Traefik, Caddy |
| Service mesh sidecar | Envoy (via Istio), Linkerd |
| Geo-DNS / global | Route 53, Cloudflare, NS1 |
| DB connection pool | PgBouncer (Postgres), ProxySQL (MySQL) |
| K8s ingress | nginx-ingress, Traefik, AWS ALB controller |

**Default**: use the cloud-managed LB at the edge. Use Envoy or nginx where you need self-hosting. Use the cloud's service-mesh add-on or Istio for east-west traffic.

## When *not* to load-balance

- **Singletons.** A leader-elected service has one active; standby; an LB in front confuses clients. Use service discovery + leader-election directly.
- **Database primaries.** One writer; reads go through replicas. An LB across primaries causes split-brain.
- **Sticky-by-design workflows.** A long-running streaming job pinned to a worker needs scheduler-based assignment, not load balancing.
- **Very small workloads.** If you have 100 QPS, a single server is fine. Adding an LB adds latency and operational surface area without benefit.

## Common pitfalls

- **Health check that's too lenient.** Returns 200 even when DB is down. The LB sends real traffic to broken nodes.
- **Health check that's too strict.** Times out under load. The LB pulls all nodes from rotation and you have an outage.
- **No drain on deploys.** A rolling deploy that kills app servers mid-request causes user-visible errors. Wire SIGTERM → return 503 from health → wait for in-flight requests → exit.
- **TLS termination only at the LB.** End-to-end encryption is sometimes a requirement; consider TLS pass-through or mTLS to backends.
- **Asymmetric LB capacity.** Active-passive: the standby has half your peak capacity? On failover you tip over. Test failover under realistic load.
- **Forgetting LB cost.** AWS ALB has per-LCU and per-hour pricing; large-scale services spend real money here. Audit.

## Summary

| Question | Default |
|---|---|
| L4 or L7? | L7 for HTTP traffic |
| Algorithm? | Weighted RR or least-connections; consistent hashing for caches |
| Health check? | Active, /health, cheap, separate liveness vs readiness |
| Sticky? | No — stateless apps + token sessions |
| Where? | Every tier: edge, internal, DB proxy, cache router |
| HA? | Multi-AZ managed LB or active-passive HAProxy with VRRP |
| Multi-region? | Anycast > GeoDNS for low failover latency |
| Tool? | Managed (ALB/cloud) at edge; Envoy/HAProxy/nginx self-hosted |

Load balancing is foundational and looks simple. Subtle problems live in health checks, drains, and stickiness — most LB-related outages are not about distribution but about misbehaviour at the edges.

Next: caching — the second universal building block.
