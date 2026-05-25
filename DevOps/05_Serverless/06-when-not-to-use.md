# 5.6 — When to Use Serverless (and When Not)

> Serverless is celebrated as the future of compute; it's also overhyped and misapplied. This chapter is an honest take on when serverless wins, when it's a wash, and when it's straight-up the wrong tool.

## When serverless wins

### Bursty / unpredictable traffic

Variable load with deep idle periods is Lambda's home turf. An app that sees 10 requests/min on average but 1000 RPS spikes for a few minutes per day costs almost nothing on Lambda and would over-provision dramatically on EC2.

### Glue between services

A webhook receiver. An S3-event processor. An hourly cron job. A small bridge between two SaaS APIs. These are inherently event-driven and small — Lambda is exactly what they need.

### Backends for static sites

A static SPA (S3 + CloudFront) calling a small API. Lambda lets the API scale to zero when nobody's using the site. Cheap to host indefinitely.

### Event-driven processing pipelines

S3 upload → Lambda processes → DynamoDB → DynamoDB Stream → Lambda → SQS → Lambda. Each stage is independent, scales independently, handles failures independently. Hard to build this elegantly outside serverless.

### Prototyping and side projects

A side project on Lambda + DynamoDB + Cognito + S3 + CloudFront can run for $1-5/month. The same workload on ECS would be $50+ for an always-on tiny task.

### Quick wins for ops automation

"On every IAM user creation, send a Slack message." "On every CloudWatch alarm, run this remediation Lambda." Glue automation around AWS itself.

## When serverless is a wash

### Steady moderate traffic

Something like 50-500 RPS, 24/7. Lambda works fine; cost might be 1-3x what equivalent ECS would be. If the team is small and operationally constrained, the lower ops burden of Lambda often wins. If cost is critical, ECS Fargate edges out.

### CRUD APIs

Lambda + DynamoDB + API Gateway is a common pattern; Aurora Postgres + ECS is also fine. Real choice depends on data model and team familiarity, not the compute platform alone.

### Periodic background jobs

Cron + Lambda works. ECS Scheduled Tasks works. Either is fine. Lambda has a 15-min cap; if jobs run longer, ECS wins.

## When serverless is wrong

### Steady high traffic

Constant 1000+ RPS, 24/7. The Lambda bill exceeds equivalent dedicated compute by 3-10x. Move to ECS / EC2 / EKS.

A function processing 2.6 billion invocations/month at $1 per million requests = **$2,600 just in requests**, before any compute. Same workload on a small ECS task: $50/month.

### Strict low-latency

If your SLA is "p99 < 100ms" and a cold start is 500ms, Lambda is wrong. Mitigations (provisioned concurrency, SnapStart) help but never quite eliminate the tail.

For latency-critical services: ECS / EC2 with warm processes.

### Long-running tasks

15-minute hard cap. Video transcoding, big ML training, large batch ETL — Lambda can't do it.

Workarounds:

- **Split into chunks** processed by separate invocations (coordinate with Step Functions).
- **Move to ECS** (long-running task).
- **Use AWS Batch** for proper batch processing.

### Heavy CPU/GPU workloads

Lambda maxes at ~6 vCPU and no GPU. ML training, video rendering, HPC — wrong tool.

ECS / EKS / EC2 (with GPU instances), or SageMaker for ML, or AWS Batch for HPC.

### Persistent connections

Lambda doesn't hold long-lived connections. Each invocation is a fresh start (within an instance lifetime). Use cases that don't fit:

- WebSocket-based real-time chat (use API Gateway WebSocket but with caveats, or App Runner / ECS for a real socket server).
- Long-poll HTTP for SSE (technically possible but unergonomic).
- Database connection pooling — Lambda opens new connections per cold start; for RDS, use **RDS Proxy** to pool externally.

### Stateful processing

Lambda is stateless between invocations (other than warm-instance reuse). For:

- In-memory state machines that need to live across requests.
- Workers maintaining open subscriptions / consumers (Kafka consumers, etc).

Use ECS or EKS — long-running processes.

### Heavy local file I/O / large dependencies

`/tmp` is 512 MB (or up to 10 GB extra cost). Loading a 5 GB ML model on every cold start is brutal. Container images help (up to 10 GB) but startup is slow.

For these: ECS / EKS with a long-running container that loads the model once.

### Strict cost predictability

Lambda is billed per use. A traffic spike, a misconfiguration, a runaway recursion can spike cost 10-100x in hours. Fixed-capacity ECS gives you a predictable bill.

For a finance-controlled org that needs hard budget caps, fixed infra is often preferred.

### Vendor-lock-in averse

Lambda is AWS-specific. A serverless app glued to API Gateway, Lambda, DynamoDB, Step Functions has very high lock-in. Equivalent Azure Functions / GCP Cloud Functions exist but mapping isn't free.

Containerized workloads (K8s) are more portable. If multi-cloud is a real concern, that matters.

## The honest cost story

A common claim: "Lambda is much cheaper because you pay only for what you use." The honest version:

- **For low/bursty traffic:** **dramatically cheaper.** (factor of 5-100x)
- **For moderate traffic:** **comparable** to ECS.
- **For high steady traffic:** **expensive** (1.5-3x EC2 with Savings Plans).

Plus the hidden costs:

- **Observability** — CloudWatch Logs ingestion can dwarf compute cost.
- **API Gateway** — $1-3.50/million requests on top.
- **Egress** — Lambda outbound to internet hits NAT (if VPC'd) or AWS egress rates.
- **DynamoDB** — if it's the data store, request pricing matters.

Tools to estimate: AWS Pricing Calculator, **Vantage**, or simply run a representative load.

## The hidden complexity story

Serverless is "less ops" in the narrow sense — no instances to manage. But it adds:

- **Many small functions.** Each with its own deploy artifact, alarm, logs.
- **Distributed tracing complexity.** Following a request across Lambda → SQS → Lambda → DynamoDB is harder than within a monolith.
- **Cold start tuning.** Provisioned concurrency, SnapStart, smaller packages.
- **VPC + NAT gymnastics.** If you need VPC access.
- **Idempotency everywhere.** At-least-once delivery surfaces in many places.
- **Eventual consistency.** Many serverless services are eventually consistent.

A team that hasn't internalized event-driven design will struggle.

## The hybrid pattern

Most production systems aren't fully Lambda. They mix:

```
   ┌────────────┐
   │ CloudFront │  ← edge cache, TLS
   └─────┬──────┘
         │
   ┌─────▼──────┐
   │   ALB      │
   └─┬────┬────┬┘
     │    │    │
     ▼    │    ▼
   ECS   │   Lambda (rare paths, async work)
   tasks │
         ▼
       ECS (always-on background workers)
         │
   ┌─────▼────────────────────────┐
   │  RDS, DynamoDB, S3, SQS      │
   └──────────────────────────────┘
```

The HTTP-serving tier might be ECS (low latency, steady load). The async event processing is Lambda. The scheduled jobs are Lambda. The background workers consuming Kafka are ECS.

Pick the right tool for each workload, not one tool for everything.

## A decision matrix

For each workload, ask:

| Question | If yes → favor Lambda |
|---|---|
| Bursty traffic with deep idle? | Yes |
| Event-driven? | Yes |
| Glue / webhook / cron? | Yes |
| Independent failure / scaling per piece? | Yes |
| < 15 min execution? | Yes |
| < 10 GB memory? | Yes |
| No persistent connections? | Yes |
| Can tolerate cold starts? | Yes |
| Cost-sensitive at high steady load? | **No (use ECS)** |
| Need strict low-latency tail? | **No (use ECS)** |
| Need vendor portability? | **No (use K8s)** |

## When you outgrow Lambda

It happens. Common migration triggers:

- **Cost crossover** after scaling.
- **Cold start tail latency** users complain about.
- **15-min limit** hitting batch workloads.
- **Vendor lock-in** as company matures.

Migration paths:

- **Lambda → ECS Fargate** — relatively easy if your code is structured as request handlers and you containerize.
- **Lambda → EKS** — same idea, more orchestration.
- **Lambda → Step Functions** — if it's chaining you outgrew.

Don't over-react. A "scale crisis" in one Lambda doesn't mean the whole serverless strategy is wrong. Migrate the specific hot path, keep the rest.

## Common pitfalls (the "we tried Lambda and it failed" stories)

- **Built a synchronous request-handling chain of 5 Lambdas.** Cold-start latency stacked; users saw 3-second responses. Should have been one Lambda or ECS.
- **Lambda doing video transcoding.** Hit 15-min cap; jobs failed; pivoted to MediaConvert + Step Functions.
- **Lambda + RDS without RDS Proxy.** Burst traffic → connection exhaustion → outage.
- **One reserved-concurrency = 1.** Function serialized; latency through the roof.
- **No idempotency.** Duplicate charges in production.
- **Production at 5 RPS but $10K/month bill.** API Gateway + verbose CloudWatch Logs + frequent CW Insights queries dominated.

These aren't reasons to never use Lambda. They're reasons to use it for the right things.

## Summary

| Workload | Right tool |
|---|---|
| Event-driven / bursty / glue | **Lambda** |
| Bursty HTTPS APIs | **Lambda + API Gateway** (with provisioned concurrency on hot paths) |
| Steady HTTPS APIs | **ECS Fargate** or **App Runner** |
| Long-running batch | **AWS Batch** or ECS task |
| Heavy compute / GPU | **EC2** or **SageMaker** |
| Stateful background workers | **ECS** or **EKS** |
| Persistent connections (chat) | **ECS / EKS** (or API Gateway WebSocket for specific cases) |

Use Lambda for what it's good at. Don't force it where it isn't.

Next: [Chapter 6 — CI/CD and GitOps](../06_CICD_and_GitOps/01-cicd-mental-model.md).
