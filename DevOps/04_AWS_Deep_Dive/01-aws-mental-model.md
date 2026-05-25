# 4.1 — The AWS Mental Model

> AWS has ~200 services. You don't need to know them all — you need a mental model of the categories and how they fit together. The default heuristic from "The Good Parts of AWS" applies hard: pick the service you understand that won't fail you, then optimize later. This chapter is the map.

## The categories

Every AWS service is in one of these buckets:

| Category | What it is | Examples |
|---|---|---|
| **Compute** | "Run my code" | EC2, ECS, EKS, Lambda, Fargate, Batch |
| **Storage** | "Hold my data" | S3, EBS, EFS, FSx, Glacier |
| **Database** | "Hold my structured data" | RDS, Aurora, DynamoDB, ElastiCache, Redshift |
| **Networking** | "Wire it together" | VPC, ALB/NLB, Route 53, CloudFront, API Gateway |
| **Security & Identity** | "Who can do what" | IAM, KMS, Secrets Manager, ACM, Cognito |
| **Application Integration** | "Decouple my services" | SQS, SNS, EventBridge, Step Functions, MQ |
| **Analytics** | "Crunch a lot of data" | Athena, EMR, Kinesis, Glue, Redshift |
| **AI/ML** | "Predict things" | SageMaker, Bedrock, Comprehend, Rekognition |
| **Management & Governance** | "See and control it" | CloudWatch, CloudTrail, Config, Systems Manager |
| **DevOps** | "Ship it" | CodeCommit, CodeBuild, CodePipeline, CodeDeploy |
| **Migration** | "Get me into AWS" | DMS, Snowball, Application Migration Service |

For a backend service, you'll touch Compute, Storage, Database, Networking, Security, and Application Integration. That's 80% of the value with 20% of the services.

## The connective tissue: IAM

```
   ┌───────────────┐
   │     User      │  (human or workload)
   └───────┬───────┘
           │
           │ assumes
           ▼
   ┌───────────────┐
   │     Role      │  (has a policy)
   └───────┬───────┘
           │
           │ allowed by
           ▼
   ┌───────────────┐
   │    Policy     │  (JSON: which actions on which resources)
   └───────┬───────┘
           │
           ▼
   ┌───────────────┐
   │   Resource    │  (S3 bucket, DynamoDB table, ...)
   └───────────────┘
```

**Everything in AWS is mediated by IAM.** Every API call is "this principal (user/role) tries to do this action on this resource — is it allowed?"

This is the single most important concept. Master IAM (chapter 4.6) and the rest of AWS becomes operable.

## Regions and AZs

```
   ┌─────────────────────────────────────────────────────────┐
   │ Region: us-east-1                                       │
   │                                                         │
   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
   │  │ AZ-1a   │  │ AZ-1b   │  │ AZ-1c   │  │ AZ-1d/e │    │
   │  │ (1+ DC) │  │ (1+ DC) │  │ (1+ DC) │  │ (etc.)  │    │
   │  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │
   └─────────────────────────────────────────────────────────┘

   ┌─────────────────────────────────────────────────────────┐
   │ Region: eu-west-1                                       │
   │ ... etc                                                 │
   └─────────────────────────────────────────────────────────┘

   Edge locations (CloudFront, Route 53) — small POPs around the world.
   Local Zones, Wavelength, Outposts — special hardware closer to customers / on-prem.
```

- **Region** = geographic area. ~30 globally.
- **AZ** = isolated data center within a region. Connected by low-latency, redundant fiber.
- **Edge location** = CloudFront/Route 53 POP. Hundreds globally.

**Resources are scoped:**

- **Global:** IAM users, Route 53 hosted zones, CloudFront distributions.
- **Regional:** S3 buckets (region-bound but globally addressable), DynamoDB tables, EC2 instances, VPCs, ALBs.
- **AZ-specific:** subnets, EBS volumes, EC2 instances.

You pick a region for each workload. Pick by:

- **Customer proximity** — lower latency.
- **Data residency** — GDPR, sovereign requirements.
- **Service availability** — newer services launch in us-east-1 first.
- **Cost** — varies 10-30% region to region.

Default for English-speaking US-centric companies: **us-east-1** (cheapest, all services, biggest blast radius from outages) or **us-west-2** (almost as good, fewer outages).

## The AWS console vs CLI vs IaC

Three ways to operate AWS:

| Way | When |
|---|---|
| **Console** | Learning, one-off investigation. |
| **CLI / SDK** | Scripting, debugging. |
| **IaC** (CloudFormation, CDK, Terraform, Pulumi) | All production state. |

**Console is for exploration, not production.** Production infrastructure lives in code (Terraform / CDK), reviewed via PR, applied through CI/CD. The console is for "let me look at why this is broken."

The cost of click-ops:

- No history.
- No rollback.
- No reproducibility.
- Drift.
- People modifying resources without anyone knowing.

## The default heuristic (paraphrased from the Good Parts course)

When picking a service, ask:

1. **Have I used it before?** → Use it.
2. **Is it the highest-confidence option?** → Use it.
3. **Is the cost of deviating from a default high?** → Stick with the default.

The "best" service is the one you can ship with today. The third-best service used confidently beats the theoretical best you've never run.

The course (chapter 4.8 covers this in depth) recommends a small core: **EC2, S3, DynamoDB, Lambda, ALB, Route 53, CloudFormation, SQS, Kinesis.** ~9 services cover most workloads. Add more only when need is concrete.

## Accounts and Organizations

AWS account = the unit of billing and isolation. Modern best practice: **many accounts, organized via AWS Organizations.**

```
   Organization
   ├── Root account (billing only — no workloads)
   ├── Security account (audit, GuardDuty, CloudTrail aggregation)
   ├── Networking account (Transit Gateway, shared VPCs)
   ├── Sandbox accounts (per developer / experimentation)
   ├── Dev accounts (per team)
   ├── Staging account
   └── Prod accounts (per environment, per region)
```

Why many accounts:

- **Blast radius isolation** — a dev account can't accidentally delete prod.
- **IAM blast radius** — admin in one account ≠ admin everywhere.
- **Billing per account** — clean cost attribution.
- **Service quotas** — quotas are per-account; many accounts = more quota.

Tools: AWS Organizations, AWS Control Tower (governance), AWS SSO / IAM Identity Center (SSO across accounts).

This was a hard-earned best practice; not obvious from the AWS docs. Adopt early — it's painful to migrate later.

## Tagging

Every AWS resource can be tagged: `{Key: Value}`. Tags are the basis for:

- **Cost allocation** (Cost Explorer by tag).
- **IAM** (allow only resources with specific tags).
- **Automation** (tools target by tag).

Minimum tags for any production resource:

```
   Environment: prod / staging / dev
   Owner: team-name or email
   Service: payments-api / order-processor
   ManagedBy: terraform / cloudformation / cdk
   CostCenter: ...
```

Enforce via IAM (require tags on creation) or service control policies. Without this, finance can't tell which team owns the $50K/month EC2 fleet.

## A "first AWS workload" template

What does a minimal-but-real AWS workload look like? A common pattern:

```
   ┌──────────────────────────────────────────────────────┐
   │  Route 53 (DNS)                                      │
   │      │                                               │
   │      ▼                                               │
   │  CloudFront (CDN + WAF + TLS)                        │
   │      │                                               │
   │      ▼                                               │
   │  ALB (Application Load Balancer)                     │
   │      │                                               │
   │      ▼                                               │
   │  ECS Fargate tasks (or EC2 ASG, or EKS Pods)         │
   │      │                                               │
   │      ▼                                               │
   │  RDS Postgres (or DynamoDB) (Multi-AZ)               │
   │                                                      │
   │  + S3 for blobs                                      │
   │  + SQS for async work                                │
   │  + CloudWatch Logs + Metrics                         │
   │  + IAM roles per workload                            │
   │  + VPC: public subnets for ALB, private for app+DB   │
   │  + Secrets Manager for credentials                   │
   └──────────────────────────────────────────────────────┘
```

That's a production-ready pattern. CDK or Terraform expresses it in a few hundred lines.

## What this chapter covers next

- **4.2 Compute** — EC2, ECS, EKS, Lambda. When to pick which.
- **4.3 Storage** — S3, EBS, EFS, Glacier.
- **4.4 Databases** — RDS, Aurora, DynamoDB, ElastiCache.
- **4.5 Networking** — VPC, subnets, ALB, Route 53, CloudFront.
- **4.6 IAM** — the connective tissue.
- **4.7 Application Integration** — SQS, SNS, EventBridge, Kinesis.
- **4.8 Good Parts** — opinionated default heuristic recommendations.

## Common pitfalls

- **One AWS account for everything.** Blast radius nightmare. Move to Orgs early.
- **Click-ops in production.** No history, no audit. Use IaC.
- **Default VPC for production.** Default VPC has gotchas (no isolation, weird subnet sizing). Build your own.
- **IAM `*:*`** — admin policies for "convenience." Inevitable abuse.
- **No tags.** Cost attribution impossible.
- **Trusting "us-east-1 is the default."** It has the most services but also the most outages. Pick deliberately.

## Summary

| Idea | One-line |
|---|---|
| ~200 services in ~11 categories | You only need 9-15 of them initially. |
| IAM mediates everything | Master IAM first. |
| Region + AZ + Edge | Pick region for users/data; multi-AZ for HA. |
| Multi-account Organizations | Day-one practice; painful to retrofit. |
| Console for exploration; IaC for production | Click-ops doesn't scale. |
| Default heuristic | Use what you know; optimize later. |
| Tag everything | Cost, access, automation. |

Next: [4.2 Compute — EC2, ECS, EKS, Lambda](./02-compute.md).
