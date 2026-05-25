# 1.2 — Service Models: IaaS, PaaS, SaaS, FaaS

> Cloud services sit on a spectrum from "rent a server" to "call a function." The further you move up the stack, the less infrastructure you manage and the more you pay per unit of compute. Knowing where on the spectrum a service sits — and where on the spectrum your workload *should* sit — is the single most important architectural decision you'll make on the cloud.

## The spectrum in one diagram

```
                you manage  ──────────────────────────▶ provider manages

   On-prem    IaaS         PaaS        FaaS (Serverless)        SaaS

   Hardware   Hardware     Hardware    Hardware                 Hardware
   OS         OS           OS          OS                       OS
   Runtime    Runtime      Runtime     Runtime                  Runtime
   App        App          App         App                      App
                                       Auto-scale, infra        End-user UI

   Examples:  EC2          App Engine   Lambda                   Gmail
              GCE          Heroku       Cloud Functions          Salesforce
              Azure VMs    Beanstalk    Azure Functions          Slack
```

Each row above the dashed boundary is what *you* manage; below is what the cloud provider manages. You move up the stack to reduce ops burden; you move down for control and cost predictability at high scale.

## IaaS — Infrastructure as a Service

You rent virtual machines, virtual disks, virtual networks. The provider handles the physical hardware, the hypervisor, and the data center. You handle the OS, the runtime, the app.

**Examples:** EC2, Google Compute Engine, Azure VMs, DigitalOcean Droplets.

**What you get:**

- A Linux or Windows VM with an SSH/RDP login.
- Choice of size (vCPU, memory) from dozens of "instance types."
- Block storage volumes you attach.
- Virtual network for ingress / egress.

**What you do:**

- Install your runtime, patch the OS, harden the kernel.
- Configure firewalls, fail2ban, log shipping.
- Set up backups, monitoring, the works.

**When IaaS is right:**

- You have specific OS-level requirements (kernel modules, custom drivers).
- You need predictable performance at the lowest cloud price (EC2 with reserved pricing).
- You're lifting a legacy workload to the cloud unchanged.
- You're running Kubernetes nodes (K8s wants its own VMs).

**When it's wrong:**

- You're building a new web app from scratch — start higher up the stack.
- Your team has no Linux sysadmin skills.
- You want to focus on application logic, not patch cycles.

## PaaS — Platform as a Service

You give the provider your code (or a container image), and they run it. They handle OS, runtime, scaling, load balancing.

**Examples:** Heroku, Google App Engine, AWS Elastic Beanstalk, Azure App Service, Render, Fly.io, Railway.

**What you get:**

- `git push heroku main` and your app is live in 30 seconds.
- Auto-scaling under traffic (within configured limits).
- Built-in TLS, load balancing, logging, metrics.
- Add-ons for databases, queues, caches.

**What you do:**

- Write code that conforms to the platform's contract (12-factor, usually).
- Configure environment variables for secrets.
- Pick instance sizes and replica counts.

**When PaaS is right:**

- Greenfield app that fits 12-factor (stateless, env-var config, ephemeral disk).
- Small or medium team without dedicated ops.
- Cost of dev time > cost of compute markup.

**When it's wrong:**

- Heavy custom OS requirements.
- Vendor lock-in is a hard no.
- Cost at scale: PaaS markup over IaaS is typically 2-5x. At $50K/month, that bites.

PaaS popularity died down a bit in the late 2010s as managed Kubernetes ate the niche. It's coming back via "platform engineering" — Render, Fly, Railway are essentially PaaS-on-K8s for the modern era.

## SaaS — Software as a Service

You don't run any infrastructure. Someone else runs the software; you log in.

**Examples:** Gmail, Salesforce, Slack, Notion, Stripe, GitHub.

**What you get:**

- A working application accessed via browser or API.
- Support, SLAs, updates "for free" (in the price).

**What you do:**

- Sign up, pay the monthly bill, integrate via API.

SaaS isn't really infrastructure — it's the end product. But it's listed because the line between PaaS and SaaS blurs for developer-facing tools (GitHub is SaaS but provides CI as PaaS).

## FaaS — Function as a Service (Serverless)

You write a function. The cloud runs it when triggered. Idle = $0; load = automatic scale.

**Examples:** AWS Lambda, Google Cloud Functions, Azure Functions, Cloudflare Workers, Vercel functions.

**What you get:**

- Sub-second startup of a function instance.
- Automatic concurrency — 1 request or 10,000, the cloud spins up enough.
- Pay-per-millisecond billing. Idle costs zero.

**What you do:**

- Write the function and its dependencies (within size limits — typically 50-250 MB).
- Configure triggers (HTTP, S3 upload, queue message, schedule).
- Stay within constraints: stateless, no local persistence, max 15 min run, max 10 GB memory (AWS).

**When FaaS is right:**

- Event-driven workloads (S3 → process → DB).
- Bursty traffic with deep idle periods.
- Glue code between SaaS / cloud services.
- APIs with unpredictable load.

**When it's wrong:**

- Steady, high-load workloads — Lambda costs 5-10x EC2 at constant traffic.
- Strict low-latency requirements — cold starts are 100ms - few seconds.
- Long-running jobs (> 15 min).
- Heavy CPU/GPU workloads.

Chapter 5 covers serverless properly.

## How they actually compose

A real architecture mixes models:

```
                              ┌───────────┐
   User ──── HTTPS ─────────▶ │ CloudFront│  (SaaS-ish edge CDN)
                              └─────┬─────┘
                                    │
                              ┌─────▼─────┐
                              │    ALB    │  (managed L7 LB)
                              └─────┬─────┘
                                    │
                       ┌────────────┼────────────┐
                       │            │            │
                  ┌────▼────┐  ┌────▼────┐  ┌────▼────┐
                  │ ECS task│  │ Lambda  │  │ ECS task│  (PaaS-ish containers)
                  │ "/api"  │  │"/upload"│  │ "/web"  │
                  └────┬────┘  └────┬────┘  └────┬────┘
                       │            │            │
                  ┌────▼────────────▼────────────▼────┐
                  │           RDS (PaaS-ish DB)        │
                  │           S3  (SaaS-ish storage)   │
                  │           SQS (SaaS-ish queue)     │
                  └────────────────────────────────────┘
```

Each layer chooses the right model. The web/API tier might be PaaS-style containers; uploads go through Lambda (event-driven); the DB is managed (you don't run Postgres yourself).

## The "right" service model

A pragmatic decision tree:

1. **Does an existing SaaS solve this problem?** If yes, buy it. Don't build email, payments, observability, identity from scratch. Use Gmail/Stripe/Datadog/Auth0.
2. **Is it event-driven with bursty load?** FaaS / Lambda.
3. **Is it a long-running web service with predictable load?** PaaS or managed K8s (next tier up from IaaS, but with less ops).
4. **Do you need OS-level control?** IaaS, but justify it.

## Common pitfalls

- **Building too low.** Greenfield apps on raw EC2 + custom auto-scaling, when ECS / EKS / Beanstalk would have done it for half the work.
- **Building too high too early.** Going full serverless before validating the load pattern; cold starts kill the UX and the bill is surprising.
- **Mixing without a plan.** Every service in a different model with no clear boundary. Operational nightmare.
- **Ignoring lock-in.** DynamoDB, Lambda, Cosmos DB — easy in, very hard out. For a startup that's fine; for a regulated bank moving multi-cloud, it's an issue.

## Summary

| Model | You manage | Provider manages | Example | Sweet spot |
|---|---|---|---|---|
| **IaaS** | OS, app | Hardware | EC2 | Control, K8s nodes, legacy lift |
| **PaaS** | App | OS, runtime | Heroku | Greenfield apps, small teams |
| **FaaS** | Function | Everything else | Lambda | Event-driven, bursty, glue |
| **SaaS** | Nothing | Everything | Gmail | Buy don't build |

Next: [1.3 Deployment Models — Public, Private, Hybrid, Multi-cloud](./03-deployment-models.md).
