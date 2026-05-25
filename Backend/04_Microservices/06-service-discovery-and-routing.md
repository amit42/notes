# 4.6 — Service Discovery and Routing

> In a microservices system, services move around — autoscaling spawns new instances, failures kill old ones, deployments shuffle them. **Service discovery** is how services find each other dynamically. **Routing** decides which instance to call.

## The problem

In a static, monolithic world, you hard-code `database.example.com:5432`. Done.

In a dynamic, microservices world:

- An instance of the User Service might be at `10.0.1.42:8080` for 5 minutes, then `10.0.2.18:8080`, then gone entirely.
- New instances come and go on auto-scaling.
- Health changes — a healthy instance might fail in 30 seconds.

Hard-coding addresses doesn't work. You need a **discovery mechanism**.

## Client-side vs server-side discovery

Two flavors:

### Client-side discovery

The client (calling service) queries a **registry**, gets a list of instances, picks one.

```
   Caller                    Registry
     │                          │
     │ "Where is order-svc?"    │
     │ ────────────────────────▶│
     │                          │
     │ ◀── [10.0.1.5, 10.0.2.8] │
     │                          │
   Caller picks one (load-balancing), calls directly.
```

Examples: **Netflix Eureka + Ribbon**, **Consul** with smart clients.

✓ No extra hop.
✓ Client can choose smartly (least-connections, fastest, etc.).
✗ Each client implements discovery + LB.
✗ Multi-language: every language needs a client library.

### Server-side discovery

A **load balancer** (or service mesh) sits between caller and callee. Caller calls "the LB for order-svc"; LB picks an instance.

```
   Caller ──▶ Load Balancer ──▶ Instance 1
                              ──▶ Instance 2
                              ──▶ Instance 3
   (Registry updates the LB about instances)
```

Examples: **Kubernetes Services**, **AWS ELB**, **Istio**, **Linkerd**.

✓ Clients don't know about discovery — just call a stable name.
✓ Centralized policy (rate limits, retries, observability).
✗ Extra network hop.
✗ The LB itself must be highly available.

For most modern teams running Kubernetes: server-side discovery via K8s services is the default. No extra setup needed.

## Common service discovery tools

### Netflix Eureka

The original microservices service discovery from Netflix's stack.

- Servers maintain the registry.
- Clients register themselves on startup (and send heartbeats).
- Clients query the registry to find others.

Eureka favors **availability** over **consistency** — under network partition, it keeps returning known instances (even if some are stale). For microservices, that's usually the right trade.

Eureka is largely superseded by Kubernetes-based discovery in 2026 but still used in many existing Spring Cloud / Netflix-OSS shops.

### HashiCorp Consul

A more general service mesh + discovery platform.

- Key-value store + service catalog.
- Health checks built-in.
- DNS interface (services can be discovered via standard DNS queries — `order-svc.service.consul`).
- ACL system.

Consul is popular for non-K8s deployments and for multi-data-center setups.

### Kubernetes Services

In Kubernetes, every Service has a stable DNS name and a virtual IP. Pods come and go; the Service abstracts over them.

```
order-svc.default.svc.cluster.local → kube-proxy load-balances to live pod IPs
```

K8s does the registration, health checks, and load balancing automatically. For teams already on K8s, this is the default and almost-free.

### etcd, ZooKeeper

Underlying coordination services. Not used directly for discovery typically; used by higher-level tools (K8s uses etcd; Kafka used ZooKeeper).

## Routing

Once you've found instances, **routing** is choosing which one to call.

### Round-robin

Simple, fair, ignores load.

### Random

Surprisingly good under uniform conditions.

### Least connections

Send to the instance currently handling the fewest calls. Good for long-lived requests.

### Least response time

Track instance latencies; send to the fastest.

### Consistent hashing

Same caller / cache key → same instance. Useful for sticky sessions, edge-cache routing.

### Geolocation-aware

Prefer instances geographically close to the caller.

In modern stacks, load balancers (K8s services, Envoy, ALB) handle this automatically. You configure the algorithm; the LB does the work.

## API Gateway and edge routing

External traffic enters the system through an **API gateway** — the single front door:

```
Internet ──▶ API Gateway ──┬──▶ Service A
                           ├──▶ Service B
                           └──▶ Service C
```

The gateway handles:
- Authentication (JWT validation, OAuth flows).
- Rate limiting per client / endpoint.
- TLS termination.
- Request routing (URL → service).
- Response aggregation.
- Logging and metrics.
- DDoS shielding.

Tools: **Kong**, **Envoy**, **Traefik**, **AWS API Gateway**, **GCP API Gateway**, **Apigee**, **Tyk**.

For internal calls (service-to-service), discovery is via the cluster's mechanism (K8s, Consul). The gateway is the boundary.

## Zuul — Netflix's gateway

A specific case worth knowing: **Zuul** is Netflix's API gateway. Used in many Spring Cloud apps.

Zuul filters incoming requests:
- Authentication.
- Routing based on URL patterns.
- Response transformation.
- Dynamic configuration (no restart on routing changes).

A request lifecycle in Zuul:
1. **Pre-filter**: auth, logging.
2. **Routing filter**: pick downstream service.
3. **Post-filter**: response transformation, metrics.
4. **Error filter**: handle failures.

Modern alternatives like Spring Cloud Gateway and Envoy have largely replaced Zuul in new systems.

## Service mesh — the modern answer

A **service mesh** is infrastructure that handles inter-service communication transparently. Each service has a **sidecar proxy** (typically Envoy) that intercepts all in/out traffic.

```
   Service A ──▶ Sidecar A ──▶ Network ──▶ Sidecar B ──▶ Service B
                                                  
   (Sidecars handle: discovery, routing, retry, TLS, observability)
```

The sidecar handles:
- Service discovery and load balancing.
- mTLS (mutual TLS — encrypted, authenticated service-to-service).
- Retries, timeouts, circuit breakers.
- Distributed tracing.
- Traffic shaping (canary, A/B, shadow traffic).

Services themselves know nothing about networking — they just call `localhost`.

Common meshes:

| Mesh | Notes |
|---|---|
| **Istio** | Most full-featured, complex |
| **Linkerd** | Lightweight, simpler |
| **Consul Connect** | Integrated with Consul ecosystem |
| **Cilium** | eBPF-based, modern |

Service meshes solve a lot of microservices complexity, but they add their own operational burden. **Default in 2026: use one if you're at scale, skip it if you're small.**

## Real-world: discovery + routing in Kubernetes

For most teams running K8s, the answer is built-in:

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: order-svc
spec:
  selector:
    app: order
  ports:
    - port: 8080
```

Now any pod can call `http://order-svc:8080` and K8s:
- Looks up matching pods (`app: order`).
- Load-balances across them (round-robin by default).
- Removes failed pods automatically.

Configure ingress (external entry) for external traffic:

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /orders
            backend:
              service:
                name: order-svc
                port:
                  number: 8080
```

Add a service mesh (Istio, Linkerd) when you need observability, mTLS, advanced traffic management.

## Health checks — the foundation

Discovery is useless without health checks. Each service exposes a health endpoint:

```
GET /health → 200 OK if healthy, 503 if not
```

Layers of health:
- **Liveness**: am I alive? (used to restart crashed services)
- **Readiness**: am I ready to serve traffic? (used to gate traffic)

K8s polls both. Failed liveness → restart. Failed readiness → drop from load balancer.

A good health check:
- Quick to compute (no expensive queries).
- Captures all critical dependencies (DB connectivity, downstream APIs).
- Reports the most useful state, not just "the process is running."

## Summary

| Question | Answer |
|---|---|
| How do services find each other? | Service discovery (Eureka, Consul, K8s Services) |
| Client-side or server-side LB? | Server-side (K8s, mesh) usually wins for new systems |
| What's at the edge? | API gateway (Kong, Envoy, AWS API Gateway) |
| What's a service mesh? | Infrastructure for inter-service comm — discovery + retry + mTLS + observability |
| Default in K8s? | Built-in via Services + Ingress. Add mesh if scale demands. |
| What's the foundation of all this? | Health checks |

Discovery and routing are the unglamorous plumbing. They're invisible when they work, catastrophic when they don't. K8s makes them mostly free for new teams.

Next: resilience patterns — surviving inevitable failures.
