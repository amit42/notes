# 4.9 — PaaS and Serverless

> **PaaS** (Platform as a Service) abstracts away the infrastructure — give it your code, it runs it. **Serverless** goes further — you only pay for what you use, and the platform scales to zero when idle. Both are alternatives to running K8s yourself. Both have specific niches where they shine.

## The infrastructure spectrum

```
   You manage more ◀──────────────────────▶ Provider manages more

   Bare metal → VMs → Containers → PaaS → Serverless functions
   (IaaS)     (IaaS) (IaaS+K8s)  (PaaS) (FaaS)
```

Each step trades control for convenience.

## PaaS — Platform as a Service

You provide the code; the platform runs it. The platform handles servers, scaling, networking, deploys.

### Examples

| PaaS | Notes |
|---|---|
| **Heroku** | The original; great DX |
| **Cloud Foundry** | Open source; enterprise-popular |
| **Google App Engine** | GCP's PaaS |
| **AWS Elastic Beanstalk** | AWS's PaaS |
| **Railway, Render, Fly.io** | Modern Heroku-style |
| **Vercel, Netlify** | PaaS specialized for frontend + edge |

### What you get

- Git push → deploy (no Dockerfile needed, often).
- Auto-scaling.
- Built-in HTTPS, load balancing.
- Logging and metrics dashboards.
- Add-ons (managed DBs, Redis, etc.).

### What you give up

- **Less control** over runtime, networking, file system.
- **Vendor lock-in** to platform-specific config.
- **Cost** at scale — PaaS markup vs raw cloud.

### When PaaS is the right choice

- **Startups** that need to ship fast without ops staff.
- **Side projects** and prototypes.
- **Mid-size apps** where the engineering cost of K8s exceeds the savings.

A team of 3 building an MVP should be on a PaaS, not K8s.

## Serverless — Function as a Service

Run functions on demand. The platform spins up an instance for each request, runs your function, returns the result, then tears down.

### Examples

| Service | Provider |
|---|---|
| **AWS Lambda** | The original |
| **GCP Cloud Functions** / **Cloud Run** | GCP |
| **Azure Functions** | Microsoft |
| **Cloudflare Workers** | Edge functions, V8 isolates |
| **Vercel Edge Functions** | Edge, on Cloudflare |
| **Deno Deploy** | Modern alternative |

### How it works

```
   Request arrives → platform spins up an instance (cold start)
                  → runs your function
                  → returns response
                  → keeps instance warm for a bit
                  → tears down when idle
```

You pay **per invocation + per millisecond of execution**, not per server.

### What you give up

- **Cold starts**: first invocation after idle takes 100ms-several seconds (depending on runtime, package size).
- **Execution limits**: max runtime (15 min on Lambda), memory.
- **No persistent state** — each invocation is independent.
- **Vendor lock-in**: deeply tied to the platform.
- **Debugging is harder** than long-running services.

### What you gain

- **Scales to zero** — no idle cost.
- **Scales infinitely** (subject to account limits).
- **No ops** — no servers, OS, patches, capacity planning.
- **Per-millisecond pricing** — cost-efficient for spiky workloads.

### Where serverless shines

- **Event-driven workloads**: react to S3 uploads, Kafka events, schedules.
- **APIs with unpredictable traffic**: low average but occasional spikes.
- **Background tasks**: image resizing, PDF generation, email sending.
- **Glue code**: small services that connect existing systems.
- **Scheduled jobs**: cron-style work, no infrastructure needed.

### Where serverless is wrong

- **Steady high-throughput workloads**: pricing exceeds running EC2/K8s.
- **Long-running processes**: > 15 min limit on Lambda.
- **Low-latency apps**: cold starts kill p99.
- **WebSocket / streaming**: better suited to dedicated services.
- **Heavy local state / caching**: each invocation starts fresh.

### Specific case: Cloudflare Workers and edge computing

Cloudflare Workers run on V8 isolates at the edge (300+ data centers globally). Cold starts are sub-millisecond. Limits are lower (50ms CPU, 128MB) but ideal for:

- HTTP middleware (auth, rate limiting, A/B tests).
- API responses near users.
- Personalization at the edge.

The "serverless at the edge" trend is making low-latency global apps much easier.

## PaaS vs Serverless vs K8s — when to use each

A rough decision tree:

```
Is this a small/early app?
├── Yes → PaaS (Railway, Render, Fly.io)
└── No
    ├── Is the workload event-driven, spiky, or simple-functional?
    │   └── Yes → Serverless (Lambda, Workers)
    │
    ├── Do you need fine-grained control + multi-service orchestration?
    │   └── Yes → K8s (managed)
    │
    └── Hybrid → Run main services on K8s, use serverless for background work
```

Many real systems use **all three**:
- Main API on K8s.
- Front-end on Vercel (PaaS).
- Image processing on Lambda (serverless).
- Heavy data pipelines on EMR / batch jobs.

## Cloud Foundry — the enterprise PaaS

Quick note on Cloud Foundry since it's prominent in enterprise settings.

- Open-source PaaS, used by Pivotal (now VMware Tanzu), IBM, SAP.
- `cf push` deploys an app.
- Built-in services for routing, scaling, logging.
- Multi-cloud (runs on AWS, Azure, on-prem).

For new projects, Cloud Foundry feels heavy compared to Heroku-style options. It's mostly a fit for large enterprises that have standardized on it.

## Containers + serverless — the middle ground

A newer category: **container-based serverless** runs your container image with serverless economics.

| Service | What it does |
|---|---|
| **GCP Cloud Run** | Run any container; auto-scale; serverless billing |
| **AWS Fargate** | Run containers without managing the underlying nodes |
| **AWS App Runner** | Similar to Cloud Run on AWS |
| **Azure Container Apps** | Microsoft's version |

These give you:
- The flexibility of containers (any language, any framework).
- The economics of serverless (pay per use, auto-scale to zero).
- Less platform lock-in than pure FaaS.

For many teams in 2026, **Cloud Run / App Runner / Container Apps** is the best default — better than Lambda for HTTP services, less complexity than K8s.

## The big takeaway

Not every workload needs full K8s. Pick the abstraction that matches the workload:

| Workload | Best fit |
|---|---|
| Marketing site | Static hosting (Vercel, Netlify, S3+CloudFront) |
| Side project | PaaS (Railway, Render, Fly.io) |
| Steady production service | K8s OR Cloud Run |
| Background async jobs | Serverless (Lambda + queue) |
| Spiky API endpoints | Serverless or Cloud Run |
| Real-time / WebSocket | Long-running container (K8s, Fargate) |
| Edge compute | Cloudflare Workers, Vercel Edge |
| Cron jobs | Serverless (EventBridge → Lambda) |

## Honest summary

Modern cloud has *too many* options. Pick based on actual needs:

- **Optimize for shipping, not infra resumes**. PaaS or container-serverless beats K8s for most teams under 30 engineers.
- **Use serverless for the right shape of workload**. Don't force a steady-state API onto Lambda.
- **K8s is great when you need it**. But "need" is more often "want."

The cloud-native era is good news: there's a right-sized tool for almost every workload. Knowing the options lets you pick well.

Next chapter section: migrating from a monolith — the Strangler Fig pattern.
