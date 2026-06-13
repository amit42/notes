# 7.5 — Hosting Strategies for Small to Medium Sites

> "Where should I host my site?" depends on the workload. A static landing page, a small Django app, a side-project SaaS, a Next.js blog — they all have different right answers. This chapter is a hosting decision tree based on actual workload, not on what's trendy.

## The spectrum

```
   Simpler  ◀──────────────────────────────────────────▶  More control

   Static    PaaS / serverless    Container PaaS    Managed K8s    Raw VMs
   (S3,     (Vercel, Netlify,    (Render, Fly,    (EKS, GKE,     (EC2, GCE,
   Pages,    Cloudflare Pages,   Railway, App     AKS)            DigitalOcean,
   Bunny)    Heroku, Lambda)     Runner)                          Hetzner)
```

You move right when you outgrow the left. Don't start on the right unnecessarily.

## Decision tree

```
   Static site (HTML, JS, CSS, images, no server logic)?
      └─▶ S3 + CloudFront, or Cloudflare Pages, or Netlify / Vercel.

   Static frontend + a few API endpoints?
      └─▶ Static host + Lambda / Cloudflare Workers / Vercel / Netlify functions.

   Full-stack web app (single service, low traffic)?
      └─▶ Render, Fly.io, Railway, App Runner, Heroku.

   Multiple services, real traffic, polyglot stack?
      └─▶ ECS Fargate or EKS / GKE.

   Specific OS / kernel / GPU requirements?
      └─▶ EC2 / GCE / dedicated VMs.

   Hobby project that must be cheap as possible?
      └─▶ Cloudflare Pages + Workers + R2, or Hetzner $5 VPS, or AWS free tier.
```

## Static sites

For HTML/CSS/JS without server-side rendering at request time:

### S3 + CloudFront

The AWS-native option. Free for tiny traffic.

```
   1. Create S3 bucket.
   2. Upload site files.
   3. Create CloudFront distribution with the bucket as origin (private via OAC).
   4. Point Route 53 at the distribution.
   5. ACM cert.
```

Pros: cheap, scalable, integrates with everything AWS.
Cons: more setup than alternatives; deploys via `aws s3 sync`.

### Cloudflare Pages

```
   1. Connect GitHub repo.
   2. Cloudflare builds on push.
   3. Cloudflare deploys globally.
```

Free tier: unlimited bandwidth, unlimited requests. Builds limited to 500/month free.

Pros: free, fast, automatic.
Cons: Cloudflare-native (vendor-ish).

### Netlify / Vercel

```
   1. Connect repo.
   2. Auto-deploy on push.
   3. Preview environments per PR.
```

Free tiers reasonable; paid tiers can get expensive at scale (bandwidth metering).

Pros: best DX, preview environments, optimized for SSGs and Next.js (Vercel).
Cons: pricing has caused real pain at scale.

### My pick for static

**Cloudflare Pages** for free; **S3 + CloudFront** if you're already on AWS; **Netlify / Vercel** for the DX and you don't mind the cost.

## Static + serverless functions

A SPA with a few API endpoints. The "Jamstack" pattern.

### Vercel / Netlify functions

The same platform that hosts the frontend also runs functions. Trivial to wire up.

```typescript
// pages/api/hello.ts (Vercel)
export default function handler(req, res) {
  res.json({ message: 'hello' });
}
```

Push; deployed.

### Cloudflare Workers

Edge-distributed serverless. Faster cold starts than Lambda (~5ms vs 100-300ms). Workers KV / Durable Objects for state.

```typescript
export default {
  async fetch(request) {
    return new Response('hello', { headers: { 'content-type': 'text/plain' } });
  }
}
```

Pros: ultra-fast edge, free tier generous.
Cons: smaller ecosystem, different runtime (V8 isolates, not full Node).

### AWS Lambda + API Gateway

The AWS-canonical version. Chapter 5 covered in depth.

## Single small web app — PaaS

For a single Django / Rails / Node / Go web app: a PaaS is the right tool.

### Render

```yaml
   render.yaml:
   services:
     - name: web
       type: web
       env: node
       buildCommand: npm install && npm run build
       startCommand: npm start
```

Connect repo; deploys on push. Includes managed Postgres / Redis. Automatic TLS.

Pros: modern Heroku-style DX; reasonable pricing.
Cons: less mature than Heroku; some edge cases.

### Fly.io

Fly machines run in regions around the world; container-based.

```toml
# fly.toml
app = "myapp"
[[services]]
  internal_port = 8080
  protocol = "tcp"
```

`fly launch` and `fly deploy` ship a container globally.

Pros: multi-region by default; great Postgres support.
Cons: occasional reliability issues; learning curve.

### Railway

Modern, opinionated PaaS. Very fast deploys; nice UI.

```
   Push to GitHub; Railway builds and deploys.
```

Pros: lovely DX; per-project pricing.
Cons: opinionated; some workflows awkward.

### Heroku

The original PaaS. Still works; pricing increased substantially in 2023.

For new projects: Render / Fly / Railway are usually better picks. Heroku for legacy.

### AWS App Runner

AWS's PaaS-style container service.

```
   1. Point at a Docker image or a repo.
   2. App Runner builds and deploys.
   3. Auto-scales; managed.
```

Pros: AWS-native, integrates with VPC.
Cons: premium pricing over ECS Fargate.

### Elastic Beanstalk

Older AWS PaaS. Still functional; modern teams prefer App Runner or ECS.

## My PaaS pick

**Render** or **Fly.io** for new builds. **App Runner** if you're already AWS-locked. **Heroku** only if you're legacy.

## Container orchestration

If you have multiple services, autoscaling, complex deploys: ECS / EKS / GKE / AKS.

Cross-reference: chapters 3 and 4.

The threshold:

- **2-5 services:** PaaS is fine.
- **5-20 services:** ECS Fargate.
- **20+ services or polyglot or scale:** Kubernetes.

## Raw VMs

For specific OS-level needs or extreme cost optimization:

- **AWS EC2** — most flexibility, most ops work.
- **DigitalOcean** — simple UX, predictable pricing.
- **Hetzner** — cheapest reasonable VMs in Europe; aggressive pricing.
- **OVH** — similar to Hetzner.

A $5/month Hetzner VPS can host a small SaaS with Docker Compose + Caddy + Postgres. For side projects or budget-extreme cases, this beats all the cloud options.

The trade-off: you patch the OS, configure backups, set up monitoring yourself.

## A side-project hosting playbook

For a $0-5/month side project:

### Option 1: Pure free tier

- **Cloudflare Pages** for frontend (free, unlimited bandwidth).
- **Cloudflare Workers** for API (free tier 100k requests/day).
- **Cloudflare D1** (SQLite) or **Supabase** free tier for DB.
- **Cloudflare R2** for object storage.

All-free, no credit card surprise.

### Option 2: Small AWS

- **S3 + CloudFront** frontend.
- **Lambda + API Gateway** backend.
- **DynamoDB** (on-demand, low usage).
- **Route 53** for DNS.

~$5-15/month for low traffic.

### Option 3: One VPS

- **Hetzner CX22** ($5/month).
- **Docker Compose** for app + Postgres.
- **Caddy** for TLS + reverse proxy.
- **Restic** for backups to Backblaze B2.

Total ~$7/month, all under your control.

## A small SaaS playbook (~$50-200/month)

- **Frontend:** Cloudflare Pages or Vercel.
- **Backend:** Render or Fly.io, or AWS App Runner.
- **DB:** Managed Postgres (Neon, Supabase, Render Postgres, RDS).
- **Cache:** Upstash Redis or ElastiCache.
- **Background jobs:** Render workers / Fly machines / Lambda + SQS.
- **Object storage:** S3 or Cloudflare R2.
- **Email:** Postmark / SendGrid / SES.
- **Monitoring:** Better Stack / Datadog / Grafana Cloud free tier.

This is hundreds of teams' real-world stack.

## A medium-stage SaaS ($1k-10k/month infra)

- **AWS or GCP** with serious IaC (Terraform / CDK).
- **ECS Fargate** or **EKS / GKE**.
- **Aurora Postgres** Multi-AZ.
- **ElastiCache Redis**.
- **SQS / EventBridge** for async work.
- **CloudFront + WAF** for edge.
- **Datadog or Grafana** observability stack.
- **CI** via GitHub Actions; **CD** via ArgoCD (if K8s) or CodeDeploy (if ECS).

Now you're in real DevOps territory. Chapters 3-6 cover this.

## What to skip

- **"Multi-cloud from day one."** No. Single cloud until you have a real reason.
- **"Kubernetes for the side project."** No. PaaS first.
- **"Our own datacenter."** No.
- **"On-prem to save money."** Rarely worth it under massive scale.
- **"Building our own PaaS."** Definitely no.

Each of these has a flag-day decision behind it. Skip until you have specific evidence to justify the move.

## Hosting and the team

Hosting choice should match team capacity:

| Team | Right hosting |
|---|---|
| Solo developer | Static + serverless or PaaS. |
| 2-5 engineers | PaaS or ECS Fargate. |
| 5-20 engineers | ECS Fargate or EKS / GKE. |
| 20+ engineers, platform team | Managed K8s + serious tooling. |

Above all: don't pick hosting that demands ops effort your team can't give. K8s for a team of 3 without a platform engineer is a road to misery.

## Common pitfalls

- **Cloud lock-in before validating product.** Building heavy AWS dependencies before product-market fit.
- **Going PaaS for a heavy compute workload.** Render / Fly aren't designed for big ML training.
- **Choosing K8s for a 1-service app.** Massive overkill.
- **Choosing EC2 for a generic web app.** EC2 is good when you need it; usually you don't.
- **Switching too often.** Each hosting migration costs weeks. Pick once, stay.
- **Pricing tier surprise.** Free tiers have limits. Read them.
- **No backups.** PaaS-managed DBs have backups, but verify and test.

## A note on cost

For most small-to-medium sites, **infrastructure cost is dwarfed by labor cost.** Spending $200/month more on a PaaS that saves your engineer 4 hours/week is a net win. Optimize ops time, not the bill, until the bill is real.

## Summary

| Workload | Default |
|---|---|
| Static site | Cloudflare Pages or S3 + CloudFront |
| Static + functions | Vercel / Netlify, or Cloudflare Workers, or Lambda |
| Single small app | Render / Fly / Railway / App Runner |
| Many services | ECS Fargate, then EKS / GKE |
| Specific OS / GPU | EC2 / GCE |
| Hobby / cheap | Hetzner VPS + Docker Compose + Caddy |

Pick by current need; migrate when the need outgrows the tier.

Next: [Chapter 8 — Cloud Architecture Patterns](../08_Cloud_Architecture_Patterns/01-well-architected.md).
