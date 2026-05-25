# 4.8 — The Good Parts: Opinionated AWS Defaults

> AWS has ~200 services and most teams don't need most of them. This chapter is a short list of "if you're new to AWS, pick these as defaults." The methodology: when the cost of acquiring new information is high and the cost of deviating is low, **stick with a default you already understand**.

## The default heuristic, restated

> Instead of searching for the *best* option, use a default — an option that gives you high confidence it will work. Something you've used or understand. It doesn't have to be optimal. It just needs to be reliable enough to ship.

You only deviate from defaults when you've explicitly hit their limits.

The opposite — searching for the optimal service per task — is the **optimization fallacy**. AWS makes it tempting because there are usually 3-5 services that could plausibly do any given job. Resist.

## The shortlist

The Good Parts course condenses ~200 services into nine "good parts." Loosely:

| Service | Default for |
|---|---|
| **EC2** | Compute (when nothing higher-level fits). |
| **S3** | Storage of any blob, ever. |
| **DynamoDB** | Database, especially for new workloads. |
| **Lambda** | Event-driven compute, glue. |
| **ALB** | HTTP load balancing. |
| **Route 53** | DNS. |
| **CloudFormation** | Infrastructure as code. |
| **SQS** | Asynchronous work queue. |
| **Kinesis** | High-throughput streaming. |

Notice what's *not* on the list:

- **Beanstalk** — too magical; if you want PaaS, use a real PaaS (Heroku, Render, Fly) or App Runner.
- **CodeCommit** — use GitHub.
- **CodeBuild / CodePipeline / CodeDeploy** — workable but GitHub Actions is simpler.
- **OpsWorks** — legacy.
- **EFS** — almost always S3 instead.
- **WorkSpaces / Connect / Chime / etc** — niche.

You can build a complete production system with the nine above plus IAM and VPC.

## EC2 as default compute

Not "default for new workloads" — default for "when you don't know what else to use." If you have a long-running process, you can put it on EC2.

The course's framing: EC2 is the most flexible. ECS/Fargate adds container orchestration; Lambda adds serverless. EC2 underlies them all. Knowing EC2 well is foundational.

**Pricing tip:** On-demand to start; Reserved or Savings Plans for steady-state.

## S3 as default storage

Whenever you need to store data, the first question is: "Does S3 work?" Usually yes.

Examples:

- User uploads → S3.
- Application logs → S3.
- DB backups → S3.
- Static website → S3 + CloudFront.
- Data lake → S3.

S3's properties make it almost magical: 11-nine durability, infinite scale, lifecycle to Glacier for archive, cheap per GB. You'll keep coming back to it.

## DynamoDB as default database

This is the **opinionated** one. Most courses default to RDS; The Good Parts defaults to DynamoDB. The rationale:

- Predictable performance at any scale.
- Serverless: no instance to size or maintain.
- Pricing scales linearly with usage.
- No "Friday-night surprise" maintenance windows.
- Combined with Lambda, full serverless.

The trade-off: DynamoDB is a B-tree at scale, not a SQL engine. You design data models around access patterns up front; you can't decide later "let me JOIN customers and orders." If you can structure your data as key-based access patterns, DynamoDB is hard to beat.

**My opinionated nuance:** For *new* projects where access patterns are clear, DynamoDB is great. For projects where data relationships matter (most B2B/CRM/CMS workloads), Aurora Postgres remains the better default. Pick by data model, not by hype.

**Strong recommendation regardless:**

- **Start with on-demand pricing.** No capacity planning.
- **Avoid Local Secondary Indexes.** The 10 GB partition limit will bite.
- **Use Global Secondary Indexes carefully.** They have their own consistency caveats.

## Lambda as default for event-driven work

For anything triggered by an event (S3 upload, queue message, scheduled time, HTTP request with bursty load), Lambda is the default. Pay-per-use, scales automatically.

What Lambda *isn't* for: see chapter 5.6. Steady-state, latency-critical, long-running, heavy-compute — Lambda is the wrong tool.

## ALB as default load balancer

For HTTP/HTTPS, always. Even for single-instance services you want behind an ALB for:

- TLS termination.
- Health checks (auto-removal of dead instances).
- Future scale without re-architecting.
- WAF integration.
- Logging.

NLB only for non-HTTP or specific ultra-low-latency needs. CLB is legacy.

## Route 53 as default DNS

Even if your domain is registered elsewhere, point its NS records at Route 53 for:

- Fast, reliable resolution.
- Health-check-based failover.
- Alias records (free CNAME-like at zone apex).
- Tight integration with ACM (TLS), CloudFront, ALB.

## CloudFormation as default IaC

Or — increasingly more popular — **AWS CDK** (which compiles to CloudFormation), **Terraform**, or **Pulumi**.

The Good Parts picks CloudFormation because it's AWS-native, free, integrates with all services. Modern teams often pick:

- **CDK** — type-safe, real-language IaC (TypeScript, Python, Go, Java).
- **Terraform** — multi-cloud, biggest ecosystem.
- **Pulumi** — type-safe, multi-cloud.

For a pure-AWS shop, CDK is excellent. For multi-cloud or polyglot teams, Terraform.

What matters is **"all infrastructure is in code"** — not which tool.

## SQS as default async queue

For decoupling, retry, durable work — always SQS. (Or SNS+SQS for fan-out.)

No reason to use anything else unless you have specific needs (ordering for FIFO; streaming for Kinesis; richer routing for EventBridge).

## Kinesis as default for streams

For high-throughput, ordered, replayable streams. The course mentions Kinesis Data Streams; Kinesis Firehose for "just dump it to S3 / Redshift" is also a great default.

For Kafka semantics or multi-cloud, MSK (Managed Kafka) is the alternative.

## A complete reference app, sketched

A real B2B SaaS, the "good parts" way:

```
                            Route 53
                               │
                               ▼
                          CloudFront
                               │
                          ┌────┴────┐
                          ▼         ▼
                         ALB     S3 (static UI assets)
                          │
                       Fargate or EC2 instances (your app)
                          │
                  ┌───────┼────────┬───────┐
                  ▼       ▼        ▼       ▼
              DynamoDB  RDS     SQS    S3 (uploads)
              (some)    (some)
                          │
                       ALB-side WAF + Cognito for auth
                          │
                       Lambda for async work:
                           - S3 upload → image resize
                           - SQS message → fulfillment
                           - EventBridge → notifications
                       Kinesis Firehose for analytics → S3
                       Step Functions for multi-step ops
                       CloudWatch + CloudTrail for observability
                       IAM Identity Center for human access
                       Secrets Manager for credentials
                       KMS for encryption keys
                       CloudFormation / CDK for all of the above
```

This is ~12-15 services. You can run a real business on this stack.

## What you skip — and why

Some services that look enticing but you can usually defer:

- **AppSync** (managed GraphQL). Cool, but adds complexity. Use only if GraphQL is core.
- **Cognito User Pools**. Auth at AWS scale. Workable but limited UX customization; many teams prefer Auth0 / WorkOS / Okta.
- **Amplify**. Convenience layer; can paint you into a corner.
- **DocumentDB**. MongoDB-compatible; not actually MongoDB. Use real MongoDB Atlas if you need it, or Postgres with JSONB.
- **OpsWorks**. Chef/Puppet era. Use Ansible or just Docker.
- **CodeStar / CodeCommit / CodeBuild / CodePipeline**. Workable. GitHub Actions or GitLab CI is simpler.
- **WAF Classic**. Use WAFv2.
- **EFS** as default. S3 almost always.
- **DataSync / Storage Gateway**. Specific migration tools.
- **Inspector, Macie, GuardDuty**. Good but not day-one. Add as your security posture matures.

## When to deviate from defaults

The deviation rule: have a concrete reason.

- **"DynamoDB doesn't support JOINs and we need them."** → Aurora.
- **"Lambda cold starts kill UX."** → ECS Fargate.
- **"SQS isn't ordered."** → SQS FIFO or Kinesis.
- **"S3 doesn't have POSIX semantics."** → EFS (rarely; usually fix the assumption).
- **"CloudFormation is verbose for our team."** → CDK.

Each deviation is a deliberate choice with a justified reason. Not "I read about a cool new service."

## Anti-patterns from learning AWS

A few common mistakes:

- **Service collection.** Using 30 services because they're there. Each is more vendor lock-in and more cognitive load.
- **Reinventing wheels.** Building your own queue, your own metrics — AWS already has these.
- **Optimization too early.** Right-sizing instances on day three.
- **Click-ops.** Building infrastructure in the console.
- **Distrusting managed services.** "Let's run our own Postgres on EC2." Almost never the right call.
- **Trusting managed services blindly.** "RDS handles backups so we don't need to test recovery." Test everything.

## Summary

| Default service | For |
|---|---|
| **EC2** | Generic compute. |
| **S3** | Storage of anything blob-like. |
| **DynamoDB** *(or Aurora Postgres)* | Database. |
| **Lambda** | Event-driven, glue, bursty. |
| **ALB** | HTTP load balancing. |
| **Route 53** | DNS. |
| **CloudFormation** *(or CDK / Terraform)* | Infrastructure as code. |
| **SQS** | Async work queue. |
| **Kinesis** | High-throughput stream. |

Plus the infrastructure: IAM, VPC, CloudFront, CloudWatch, Secrets Manager, KMS, ACM.

**The principle:** ship with defaults; optimize later when concrete evidence demands it.

Next: [Chapter 5 — Serverless](../05_Serverless/01-serverless-mental-model.md).
