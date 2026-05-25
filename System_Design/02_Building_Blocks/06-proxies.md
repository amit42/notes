# 2.6 — Proxies and API Gateways

> A proxy is a server that sits between clients and other servers, forwarding requests. It sounds simple, but the *kind* of proxy and *where* it sits define a lot of a system's behaviour. This chapter covers the four flavours: forward proxy, reverse proxy, API gateway, and service mesh sidecar.

## Forward vs reverse proxy

```
Forward proxy (client-side):
    [Client] ─► [Forward Proxy] ─► [Server]
    (Server doesn't know who the real client is.)

Reverse proxy (server-side):
    [Client] ─► [Reverse Proxy] ─► [Server pool]
    (Client doesn't know which server it actually reached.)
```

- **Forward proxy** acts on behalf of *clients*. Used for outbound traffic — corporate web filtering, anonymization, accessing geo-restricted content, caching outbound requests. Examples: Squid, corporate proxies, Tor.
- **Reverse proxy** acts on behalf of *servers*. Used for inbound traffic — load balancing, TLS termination, caching, rate limiting. Examples: nginx, HAProxy, Envoy, Cloudflare.

In system design, you'll talk about reverse proxies 95% of the time.

## What a reverse proxy gives you

1. **Load balancing** — distributes requests across a backend pool (see [2.1](./01-load-balancing.md)).
2. **TLS termination** — handle HTTPS at the proxy, talk plain HTTP (or mTLS) to backends. Reduces backend CPU.
3. **Caching** — cache responses at the edge (Varnish, nginx, Cloudflare).
4. **Compression** — gzip/brotli at the proxy, raw at the backend.
5. **Request routing** — by URL, host, header, weight (for canaries).
6. **Authentication** — central place to validate API keys, JWTs, OAuth tokens.
7. **Rate limiting** — per-IP or per-user throttles.
8. **Header rewriting** — add `X-Forwarded-For`, strip internal headers.
9. **Response shaping** — pagination, format conversion.
10. **Hiding the backend** — clients never see the real server IPs.

A modern stack often has *two* reverse proxies in series: edge (Cloudflare or AWS ALB) + internal (nginx or Envoy in K8s). Each adds value.

## API gateway — the reverse proxy with opinions

An **API gateway** is a reverse proxy specialised for API traffic. It adds:

- **Per-route policies** (auth, rate-limit, transformations).
- **API key / OAuth management**.
- **API composition** — fanning out a single client call to multiple backend services and aggregating.
- **Protocol translation** (REST → gRPC, GraphQL → REST).
- **Developer portal** — self-service signup, docs, analytics.

Examples:
- **Kong**, **Apigee**, **Tyk** — self-hosted/managed enterprise API gateways.
- **AWS API Gateway**, **GCP API Gateway**, **Azure API Management** — cloud-managed.
- **Envoy** with a custom config layer — what most microservices teams roll.

### BFF (Backend-for-Frontend)

A variant: an API gateway *per client type* (mobile, web, partner). Each BFF tailors the API to that client's screen size / capabilities. Heavier than a generic gateway but gives client teams more autonomy.

## Service mesh

A **service mesh** (Istio, Linkerd, Consul Connect) is a proxy *injected into every service pod* as a sidecar. It handles east-west traffic between services.

```
       [Service A]                [Service B]
            │                          │
       [Sidecar A] ◄── mTLS ──► [Sidecar B]
            │                          │
       (no app changes needed)
```

What the mesh gives you, for free:

- **mTLS everywhere** — every service-to-service call is encrypted and authenticated.
- **Traffic management** — canaries, traffic splitting, retries, circuit breakers without code changes.
- **Observability** — request graphs, latency histograms, error rates per service-pair.
- **Authorisation policies** — "service A can call B's GET /users but not POST /users."

Cost: an extra hop per call (typically <1 ms), more pods to operate, configuration complexity.

**Default**: don't run a service mesh unless you have ~10+ services. For 3-4 services, the operational tax exceeds the benefit. Linkerd is the easiest to start with; Istio is the most powerful (and complex).

## Open vs closed proxies

- **Closed proxy** — only specific users/networks can connect through it. Standard for corporate forward proxies.
- **Open proxy** — anyone on the internet can use it. Reputationally toxic (used by spammers) but exists for anonymity (Tor exit nodes).

A reverse proxy is always closed to the outside (clients can use it for forwarding, but its config is locked down to specific backends).

## TLS termination patterns

```
Pattern A: TLS terminate at edge; plaintext internal
  client ──HTTPS──► [edge proxy] ──HTTP──► [backend]
  ✓ simple, fast backends
  ✗ no encryption in DC
  → fine for internal DCs you trust; not for cross-AZ over public

Pattern B: TLS terminate at edge; new TLS to backend
  client ──HTTPS──► [edge proxy] ──HTTPS──► [backend]
  ✓ encrypted everywhere
  ✗ double TLS cost (small)

Pattern C: TLS pass-through (SNI routing)
  client ──HTTPS──► [edge proxy SNI route] ──HTTPS──► [backend]
  ✓ end-to-end encryption, edge can't read
  ✗ edge can't do L7 (URL routing, header inspection)

Pattern D: Service-mesh mTLS
  service ──mTLS via sidecar──► service
  ✓ every hop authenticated and encrypted
  ✗ operational complexity
```

Default in 2026: pattern B for the edge (re-TLS to backend), pattern D for east-west once you have a mesh.

## Caching at the proxy

Reverse proxies often cache. nginx, Varnish, and Cloudflare all do.

```
Cache-Control: public, max-age=300, s-maxage=600
                       ▲ browser    ▲ proxy/CDN
```

- A response cacheable for 5 min in the browser and 10 min in the CDN.
- The CDN absorbs most traffic; the origin sees only the residual.

For static assets, this is the default and obvious. For *dynamic* responses, **short TTLs with stale-while-revalidate** turn a public API into a nearly-zero-origin-load service.

## Reverse proxies in front of databases

Yes, this is a thing.

- **PgBouncer** for Postgres — connection pooling. Postgres connection is expensive (~10 MB per backend), so an external pooler lets 1000 client connections share 50 DB connections.
- **ProxySQL** for MySQL — connection pool + query routing (reads to replicas, writes to primary).
- **Vitess** for sharded MySQL — full proxy with shard awareness.
- **AWS RDS Proxy** — managed connection pooling.

You should always have a connection pool in front of an OLTP DB. The DB doesn't scale connections; the proxy does.

## Common pitfalls

- **No connection pool to the DB.** App servers each open 100 connections to DB; DB tips over.
- **No timeout on the proxy.** A slow backend hangs proxy threads; the proxy becomes the bottleneck.
- **Single proxy instance.** SPOF; needs active-passive or active-active HA.
- **Caching dynamic responses without Vary headers.** Logged-in users get each other's personalised data.
- **Trusting `X-Forwarded-For` from the client.** Spoofable; only trust the IP set by your own edge.
- **Header propagation gaps.** Request ID lost mid-mesh; tracing breaks.
- **Service mesh CRDs proliferating.** Mesh policies multiply; debugging an "unknown 403 between services" becomes an archaeology project.

## When *not* to use each

- **API gateway for tiny services.** If you have one service, nginx is enough. API gateways add operational surface area.
- **Service mesh for small teams.** Linkerd or Istio is a real operational commitment; not worth it under ~10 services.
- **Forward proxy for users.** Annoying for legitimate users; only do it for compliance reasons.
- **TLS pass-through where you need L7.** Routing by URL becomes impossible.

## Real-world choices in 2026

| Need | Default |
|---|---|
| Edge HTTPS termination | Cloudflare (managed) or AWS ALB |
| Self-hosted reverse proxy | nginx for simplicity, Envoy for programmability |
| API gateway | Kong (self-hosted), AWS API Gateway (cloud) |
| Service mesh | Linkerd (simple), Istio (powerful) |
| DB connection pool | PgBouncer (Postgres), ProxySQL (MySQL), RDS Proxy (managed) |
| Modern unified gateway/mesh | Envoy as both edge and mesh |

## Summary

| Question | Default |
|---|---|
| Forward or reverse? | Reverse, for inbound traffic |
| API gateway? | Use one once you have ≥5 services or external API consumers |
| Service mesh? | Use one once you have ≥10 services |
| TLS termination? | Re-TLS to backend; pass-through only when you must |
| DB pool? | Always; PgBouncer / RDS Proxy / etc. |
| Tool? | nginx (basic), Envoy (modern), Cloudflare (edge) |

Proxies are the *unsung* infrastructure of distributed systems. Almost every other building block sits behind one. Get them right and the rest of the system is more flexible; get them wrong and you have a SPOF or a security hole.

Next: message queues — the way services talk asynchronously.
