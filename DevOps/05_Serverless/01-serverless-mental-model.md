# 5.1 — Serverless Mental Model

> Serverless = "you write code, the cloud runs it without exposing the servers." You don't think about VMs, instances, or scaling — you think about functions and events. Idle costs zero; under load, scaling is automatic to thousands of concurrent invocations. The pricing model — pay per invocation and per millisecond of compute — changes what's economical.

## What "serverless" actually means

There are servers. You don't see them.

The defining properties:

1. **No provisioning.** You don't pick instance types or count.
2. **Auto-scaling.** From zero to thousands of concurrent executions.
3. **Pay-per-use billing.** Idle is free.
4. **Managed runtime.** OS, patches, scaling are someone else's problem.

**Examples beyond Lambda:**

- DynamoDB (database).
- S3 (storage).
- SQS (queue).
- API Gateway (HTTP).
- CloudFront (CDN).
- Aurora Serverless v2 (relational DB).
- Step Functions (workflow).

Most "serverless apps" combine these. Lambda is the compute layer; the others are the surrounding infrastructure.

## The pricing axis

This is what changes everything.

```
   Traditional servers:
       Pay $X/hour per server, 24/7.
       Cost is proportional to provisioned capacity.

   Serverless:
       Pay $Y per invocation + $Z per ms of compute.
       Cost is proportional to actual work done.
```

Consequences:

- **No traffic = no cost.** Run a side project for free if traffic is light.
- **Burst is cheap.** Handling a 10x spike for 1 hour costs ~10x for that hour, not 10x for the day.
- **Steady high traffic is expensive.** A function with 1000 RPS 24/7 costs much more than equivalent EC2.

The Good Parts course frames it: "the cost of running an instance for one second is roughly the same on Lambda or on EC2 — but Lambda only runs when you actually need it."

## A first Lambda

```python
def lambda_handler(event, context):
    print("hello")
    return {"statusCode": 200, "body": "ok"}
```

That's it. Upload as a zip (or container image), pick a runtime, attach an IAM role, hook up a trigger.

- **event** — JSON payload that triggered the invocation (HTTP request, SQS message, S3 event, ...).
- **context** — runtime info (request ID, deadline, etc).
- **return value** — sent back to the caller (or ignored, for async triggers).

## The trigger model

Lambda doesn't run on its own. Something triggers it.

```
   ┌──────────────────────────────────────────┐
   │  Event source              triggers Lambda│
   ├──────────────────────────────────────────┤
   │  API Gateway / ALB           HTTP request │
   │  S3                          object event │
   │  SQS / Kinesis / DynamoDB    message      │
   │  SNS / EventBridge           event        │
   │  CloudWatch Events / EB      schedule     │
   │  Step Functions              task         │
   │  Cognito                     auth trigger │
   │  Direct invoke (SDK / CLI)   API call     │
   │  ...                                      │
   └──────────────────────────────────────────┘
```

The trigger determines:

- The event shape.
- Concurrency / batching behavior.
- Synchronous (caller waits) vs async (fire-and-forget).
- Retry behavior.

This list of triggers is the secret to Lambda's value — it's the glue for everything event-driven on AWS.

## Synchronous vs asynchronous invocation

**Synchronous:**

```
   Caller ──invoke──▶  Lambda  ──result──▶  Caller
                     (caller waits for response)
```

- API Gateway, ALB, direct invoke.
- Caller gets the response or error.
- If Lambda fails, caller sees the error.

**Asynchronous:**

```
   Caller ──fire and forget──▶  Lambda
                                  │
                                  ▼ on failure: retry, then DLQ
                                  ▼ on success: optionally trigger next thing
```

- SQS, SNS, S3, EventBridge.
- Lambda retries on failure (defaults: 3 retries with exponential backoff).
- Failed events go to a DLQ (configure it).

## The pricing model

Two charges per invocation:

1. **Per-request:** $0.20 per million.
2. **Per-GB-second of memory-time:** $0.0000166667 per GB-s.

The CPU you get scales linearly with memory. 1 GB ≈ ~1 CPU core. A 128 MB function runs slower than a 1 GB one; the cost differential is often offset by faster runtime.

Example: 100 ms function at 512 MB, 1 million invocations/month:

- Requests: 1M × $0.20 / 1M = **$0.20**
- Compute: 1M × 0.1s × 0.5 GB × $0.0000166667 = **$0.83**
- **Total: $1.03/month** plus 0.5 cent for free-tier-exhausted runtime.

That's the magic. A million invocations costs a dollar. **For low-traffic services, this is unbeatable.**

But:

Example: same function at 1000 RPS (= 2.6 billion invocations/month):

- Requests: $520
- Compute: $4,300
- **Total: ~$4,800/month**

For the same workload, ECS Fargate would cost ~$700/month (1-2 always-on tasks). **At steady high traffic, Lambda is more expensive.**

The crossover depends on workload; rule of thumb: above ~50% CPU utilization on a 24/7 basis, dedicated compute (ECS/EC2) wins.

## How request pricing affects architecture

The serverless course (Running Serverless Applications with AWS Lambda) makes a great point: **request pricing changes how you architect.**

### Consolidation matters

```
   Bad:
      Function A calls Function B calls Function C
      = 3 invocations per logical request

   Good:
      One function does A → B → C in one process
      = 1 invocation per logical request
```

Each Lambda → Lambda call is **+$0.20/million invocations**. Sounds small until you multiply by complexity.

### Caching matters

```
   Bad:
      Every API call hits DynamoDB for config data
      = 1 Lambda invocation + N DynamoDB requests

   Good:
      Cache config in Lambda memory between invocations
      = 1 Lambda invocation + 0 DynamoDB requests (warm)
```

Lambda instances are reused for subsequent invocations (warm starts). Module-level variables persist. Use this for caches, connection pools.

### Batching matters

```
   Bad:
      SQS triggers Lambda one message at a time
      = N invocations for N messages

   Good:
      Lambda batches up to 10 (or 10000 for Kinesis) per invocation
      = N / batchSize invocations
```

Configure `BatchSize` on SQS/Kinesis triggers.

## How request pricing affects security

Subtle point from the course: **with serverless, each function can have its own IAM role.** Granular permissions become free.

```
   Traditional EC2:
      One IAM role per VM
      Many concerns share the role
      Coarse-grained access

   Serverless:
      One role per Lambda function
      Each role grants only what that function needs
      Least-privilege practical
```

This is genuinely better security. Use it — don't reuse the same role across functions.

## How request pricing affects product

Another course insight: **features that would have been "too expensive" become cheap.**

- Generate a thumbnail on every upload? Trivial.
- Send a notification on every state change? Cheap.
- A daily report per user? Affordable.

You can build features that would have required dedicated infrastructure.

The flip side: **a runaway loop or accidental recursion is a financial bomb.** Always set:

- A reserved concurrency cap.
- CloudWatch billing alarms.
- DLQs to catch infinite retries.

## Cold starts

When no warm instance is available, Lambda spins up a new one:

```
   Cold start:
     1. Lambda picks a host
     2. Downloads code (or container image)
     3. Initializes runtime (JVM, .NET, Python interpreter)
     4. Runs your init code
     5. Invokes your handler
```

Time varies by runtime:

- Go, Rust, Node.js: 100-300ms.
- Python: 200-500ms.
- Java, .NET: 500-2000ms (JVM/CLR startup).

After the first invocation, the instance stays warm for ~5-15 min, ready to serve subsequent calls in microseconds.

**Mitigations:**

- Smaller deployment package (no `node_modules` you don't need).
- Lighter runtime (Node/Go > Java).
- **Provisioned Concurrency** — pre-warmed instances; you pay for them like reserved.
- **SnapStart** (Java) — snapshot of warmed JVM; ~10x faster cold start.

For latency-sensitive HTTPS endpoints with low/moderate traffic, cold starts are real UX issues. For async event processing, they don't matter.

## When serverless is right

- **Event-driven workloads.** S3 → process, SQS → handle, scheduled jobs.
- **Bursty / unpredictable traffic.**
- **Glue between services.** A small function bridging two SaaS APIs.
- **Low-traffic APIs.** A few thousand calls/day on Lambda is cents.
- **Backend for static sites.** Static frontend + Lambda for the API.

## When serverless is wrong

- **High, steady traffic.** Cost crossover.
- **Strict low-latency.** Cold starts.
- **Long-running tasks** (> 15 min).
- **Heavy CPU/GPU.** Lambda max 6 vCPU (at 10 GB memory).
- **Persistent connections.** Lambda doesn't hold connections; each invocation is fresh.
- **Stateful processing.** Lambda is stateless.

Chapter 5.6 covers the "when not to use" in depth.

## The serverless ecosystem beyond Lambda

A full serverless app uses:

- **API Gateway** (HTTP), or ALB, or App Sync (GraphQL).
- **DynamoDB** as the data store.
- **S3** for files and static content.
- **SQS/SNS/EventBridge** for events.
- **Step Functions** for workflows.
- **Cognito** for auth.
- **CloudFront** for CDN.
- **EventBridge Scheduler** for cron.

Most of these are themselves serverless (no instances to manage). The whole stack scales to zero.

## Tooling

To deploy serverless apps:

- **AWS SAM** (Serverless Application Model) — AWS-native; CloudFormation-flavored.
- **Serverless Framework** — third-party; mature.
- **AWS CDK** — TypeScript/Python/Go; modern.
- **Pulumi** — multi-cloud.
- **Terraform** — for everything, including Lambda.

Chapter 5.3 goes deep on SAM.

## Common pitfalls

- **Believing Lambda is always cheaper.** At steady load, it's not.
- **Cold start ignored on user-facing endpoints.** Set provisioned concurrency or use SnapStart.
- **One mega-function vs one tiny function per route.** Both are bad. Aim for "one function per logical unit of work."
- **No DLQ on async triggers.** Failed events vanish.
- **Reusing one role for all Lambdas.** Negates a security benefit.
- **Infinite recursion bomb.** S3 event triggers function that writes to S3 that triggers function that... Set a reserved concurrency cap or a billing alarm.
- **`-1` concurrency = unlimited cost.** Set a real cap.
- **Slow init code.** Lambda warm-starts skip init, but cold starts run it. Move heavy work into the handler or defer.

## Summary

| Property | One-line |
|---|---|
| Definition | You write functions; the cloud runs them; pay per use. |
| Triggers | HTTP, queues, events, schedules, S3, DynamoDB streams, ... |
| Sync vs async | Caller waits vs fire-and-forget. |
| Pricing | $0.20/million requests + GB-seconds. |
| Cold starts | 100ms-2s; mitigate with smaller packages, SnapStart, provisioned concurrency. |
| Right when | Event-driven, bursty, glue. |
| Wrong when | Steady high load, ultra-low latency, long-running, heavy compute. |

Next: [5.2 AWS Lambda — Anatomy and Constraints](./02-lambda-anatomy.md).
