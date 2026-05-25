# 3.4 — Load Balancing

> A **load balancer** sits in front of a cluster of servers and distributes incoming requests among them. It enables horizontal scaling, hides failed servers, and is itself a key piece of HA infrastructure. Algorithms range from trivial (round-robin) to sophisticated (least-response-time, geolocation-aware).

## What a load balancer does

```
                Clients
                   │
                   ▼
            ┌─────────────┐
            │Load Balancer│  ← health-checks backends
            └──┬──┬──┬──┬─┘
               │  │  │  │
               ▼  ▼  ▼  ▼
            ┌──┐┌──┐┌──┐┌──┐
            │S1││S2││S3││S4│
            └──┘└──┘└──┘└──┘
```

Three jobs:

1. **Distribute** incoming requests across a pool of servers.
2. **Health check** the servers — only send traffic to healthy ones.
3. **Failover** — if a server dies mid-conversation, route subsequent requests elsewhere.

Bonus: handles SSL/TLS termination, response caching, rate limiting, and DDoS shielding.

## Health checks

To know which servers are healthy, the LB periodically probes each backend:

- HTTP probe: GET `/health` and expect 200.
- TCP probe: open a TCP connection on the service port.
- Custom probe: ping a specific endpoint that exercises critical dependencies.

Servers that fail the check are marked **out-of-service** and removed from the rotation. When they come back, the LB starts sending traffic again.

Tuning matters:
- **Probe interval**: every few seconds. Too frequent → overhead. Too slow → slow failover.
- **Failure threshold**: 2-3 consecutive failures before marking down. Avoids flapping on transient hiccups.
- **Recovery threshold**: a few consecutive successes before marking up again.

## Load-balancing algorithms

How does the LB pick which backend gets the next request?

### Round-robin

Cycle through servers in order: S1 → S2 → S3 → S4 → S1 → ...

✓ Simple, even distribution under uniform workload.
✗ Ignores server load. A server doing slow work gets the same share as one doing fast work.

### Weighted round-robin

Give more powerful servers more requests. Server weight 3 gets 3x as many turns as server weight 1.

✓ Accounts for heterogeneous hardware.

### Least connections

Send each request to the server with the fewest active connections.

✓ Naturally adapts to load — overloaded servers get fewer new requests.
✓ Especially good for long-lived connections (WebSockets, long polling).

### Least response time

Track each server's response time; send to the fastest.

✓ Responsive to actual performance, not just connection count.
✗ More overhead — must measure response times.

### IP hash (or consistent hashing)

Hash the client's IP address; pick the server based on the hash.

✓ Same client always goes to same server (**sticky session**).
✗ If a server dies, a fraction of clients are reassigned.

Consistent hashing minimizes reassignment when servers come/go — important when you have many servers.

### Geolocation

Route to the server geographically closest to the client.

✓ Lowest latency.
✓ Often combined with multi-region deployments.

### Random

Pick uniformly at random.

✓ Surprisingly good — under sufficiently random load, performs nearly as well as round-robin.

## Layers — L4 vs L7

Load balancers operate at different OSI layers:

### Layer 4 — Transport-level

Decisions based on **IP + port** only. The LB doesn't see the HTTP content.

| ✓ | ✗ |
|---|---|
| Very fast | Can't route by URL, header, or content |
| Protocol-agnostic (works for TCP, UDP, gRPC) | Less intelligent routing |
| Lower CPU usage | |

Examples: AWS NLB, HAProxy in L4 mode.

### Layer 7 — Application-level

Decisions based on **HTTP content** — URL, headers, cookies, body.

| ✓ | ✗ |
|---|---|
| Route `/api/*` to one cluster, `/images/*` to another | More CPU per request |
| Read cookies for sticky sessions | Slower than L4 |
| SSL termination | |
| Content-based routing, rewriting, caching | |

Examples: AWS ALB, NGINX, HAProxy in HTTP mode, Envoy, Traefik.

Most modern web apps use L7 in front, L4 deeper in (for internal service-to-service routing).

## Sticky sessions

Sometimes you *need* a client to keep hitting the same backend — for example, if the backend caches session data in process memory.

Options:

1. **Source-IP hashing** — same IP → same server.
2. **Cookie-based affinity** — LB sets a cookie identifying the server.
3. **URL parameter** — encode server ID in the URL.

Sticky sessions limit scalability — a popular user's traffic concentrates on one server. Prefer **statelessness** (push session state to Redis / DB) so any request can go anywhere.

## DNS load balancing — a different mechanism

Instead of a single LB in front, you publish **multiple A records** for your domain:

```
example.com → 1.2.3.4, 1.2.3.5, 1.2.3.6
```

The DNS resolver picks one (often in a round-robin fashion). The client connects directly to whichever IP it got.

✓ Free; no LB to operate.
✓ Naturally geo-routes if you use a smart DNS provider (Route 53 latency-based, Cloudflare).
✗ DNS caching delays failover — when a server dies, clients keep trying its IP until TTL expires.
✗ No real-time health checks (DNS doesn't know if a backend just crashed).
✗ Less control than a real LB.

In practice: use **DNS LB to direct traffic to regions / data centers**, and use real load balancers **within** each region.

## Where load balancers live

A typical architecture has several:

```
                  Clients
                     │
                     ▼ DNS
                ╔════════╗
                ║Global LB║  (CDN / Route 53)  — geographic routing
                ╚═══╤════╝
        ┌──────────┴──────────┐
        ▼                     ▼
   ┌─────────┐           ┌─────────┐
   │Region A │           │Region B │
   │  (LB)   │           │  (LB)   │  — regional routing
   └────┬────┘           └────┬────┘
        │                      │
   ┌────┴─────┐          ┌─────┴────┐
   ▼          ▼          ▼          ▼
   App-1    App-2      App-3      App-4
        │           │
        ▼           ▼
   ┌─────────┐ ┌─────────┐
   │ DB LB   │ │ Cache LB│  — internal LBs for backends
   └────┬────┘ └────┬────┘
        │           │
    DB cluster    Redis cluster
```

Load balancers can sit in front of *any* tier — app servers, databases, caches, message brokers.

## Common load balancer software

| Tool | Type | Notes |
|---|---|---|
| **NGINX** | L4/L7 | Most popular web LB; also reverse proxy |
| **HAProxy** | L4/L7 | High-performance, battle-tested |
| **Envoy** | L7 | Modern, service-mesh-friendly |
| **Traefik** | L7 | Auto-config, Docker/K8s friendly |
| **AWS ELB / ALB / NLB** | Managed | AWS's three LB flavors |
| **GCP Load Balancer** | Managed | GCP's offering |
| **Cloudflare** | CDN + LB | Global, DDoS-shielding |

For most teams in 2026: use the cloud's managed LB. The savings in operational work pay off many times over.

## DDoS protection at the LB

The LB is also your first line of defense:

- **Rate limiting** per IP / per route.
- **Connection limits** to prevent SYN floods.
- **Web Application Firewall (WAF)** to filter known-bad requests.
- **Bot detection** via challenges (CAPTCHAs, JS challenges).

Cloudflare and AWS Shield front for many sites because they have global capacity to absorb attacks before they reach your origin servers.

## Putting it together

A typical request to your service:

1. Client looks up `api.example.com` via **DNS**. Geo-routed DNS returns the IP of the nearest region's LB.
2. Client connects to **global / regional LB** (often the same in cloud).
3. LB **health-checks the backends**, picks one (e.g., least-connections).
4. LB **terminates TLS**, forwards plain HTTP to backend.
5. Backend processes the request, possibly calling internal services via **internal LBs**.
6. Response flows back up the stack.

A modern app spends a few milliseconds in LBs total. The improvement in reliability and scaling is enormous.

Next: caching — the single biggest performance lever beyond proper indexing.
