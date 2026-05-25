# 5.2 — AWS Lambda: Anatomy and Constraints

> A Lambda function is a piece of code, plus configuration (memory, timeout, env vars, IAM role), plus zero or more triggers. The constraints — execution time, memory, package size, concurrency — define what fits Lambda and what doesn't. Working *with* the constraints is what separates working serverless from frustrated serverless.

## The execution environment

When Lambda invokes your function, it does:

```
   1. Pick an execution environment (cold or warm).
   2. Pass the event JSON to your handler.
   3. Wait up to `timeout` for handler to return.
   4. Charge for elapsed ms × configured memory.
   5. Keep environment warm for ~5-15 min (often more).
```

The execution environment is roughly: a Firecracker microVM with your code, runtime, and `/tmp` (writable scratch).

```
   ┌────────────────────────────────────────┐
   │  Firecracker microVM                   │
   │                                        │
   │  ┌──────────────────────────────────┐  │
   │  │ Runtime (Python/Node/Java/Go)   │  │
   │  ├──────────────────────────────────┤  │
   │  │ Your code (handler + deps)      │  │
   │  ├──────────────────────────────────┤  │
   │  │ /tmp (writable, ephemeral)      │  │
   │  └──────────────────────────────────┘  │
   │                                        │
   │  Environment variables                 │
   │  IAM role credentials (auto-rotated)   │
   │  Network interface (VPC if configured) │
   └────────────────────────────────────────┘
```

## The limits

| Limit | Default | Max |
|---|---|---|
| Memory | 128 MB | 10,240 MB (10 GB) |
| vCPU | scales with memory | ~6 at 10 GB |
| Execution time | 3 seconds | 900 seconds (15 minutes) |
| /tmp scratch | 512 MB | 10 GB |
| Deployment package (zip) | 50 MB direct upload / 250 MB via S3 (unzipped) | — |
| Deployment package (container image) | 10 GB | — |
| Concurrency (default per region) | 1,000 | unlimited (raise via support) |
| Payload (sync invoke) | 6 MB | 6 MB |
| Payload (async invoke) | 256 KB | 256 KB |
| Env vars | 4 KB total | 4 KB |

**The 15-minute timeout is the killer.** Anything longer needs Step Functions, ECS, or Fargate.

## Memory and CPU

You configure memory. CPU scales proportionally.

| Memory | Approx vCPU | Notes |
|---|---|---|
| 128 MB | ~0.083 | Smallest, slowest. |
| 1 GB | 0.66 | A common default. |
| 1.769 GB | 1 (full vCPU) | The point of "full single CPU." |
| 10 GB | ~6 | Max compute power. |

**Counterintuitively, sometimes more memory is cheaper.** A function that runs 2x faster at 2x memory costs the same — but with half the latency. Use **AWS Lambda Power Tuning** (a Step Function tool) to find the sweet spot.

## Cold starts in depth

```
   Cold start:
      ├─ Lambda picks/creates a microVM    (~ms)
      ├─ Downloads deployment package      (depends on size)
      ├─ Starts runtime                    (varies by language)
      ├─ Runs your INIT code (module load) (your code)
      └─ Invokes handler                   (your code)

   Warm start:
      └─ Invokes handler                   (your code)
```

Things you control:

- **Smaller package** → faster download.
- **Lighter runtime** → faster startup.
- **Less init code** → faster init phase.

Things you can't:

- AWS's internal scheduling of microVMs.

### Cold start by runtime (rough)

| Runtime | Cold start |
|---|---|
| Rust / Go (native) | 100-200 ms |
| Node.js / Python | 200-500 ms |
| Java (no SnapStart) | 1-3 s |
| Java with SnapStart | 200-300 ms |
| .NET | 500-1500 ms |
| Custom runtime (container image) | varies; usually slower |

### Mitigations

- **Provisioned Concurrency.** Pre-warm N instances; they're always ready. Pay for them like a reservation.
- **SnapStart** (Java only currently). Takes a snapshot of an initialized environment; restores instead of cold-starting. ~10x speedup.
- **Smaller packages.** Strip dependencies; multi-stage container builds.
- **Tier triggers.** Cache stays warmer on frequent invocations. Schedule a "warm-up" Lambda that pings yours every few minutes (cheap, ugly hack).

## Concurrency

Lambda runs N instances of your function in parallel, where N = current incoming requests / function duration. Each instance handles one request at a time (no in-process concurrency).

```
   1 RPS × 1s function    = 1 concurrent execution.
   100 RPS × 1s function  = 100 concurrent executions.
   100 RPS × 100ms function = 10 concurrent executions.
   1000 RPS × 100ms function = 100 concurrent executions.
```

By default, the account has 1000 concurrent executions across all functions in a region. Hit it and new invocations get throttled.

### Reserved concurrency

```yaml
ReservedConcurrentExecutions: 100
```

Caps how many concurrent executions this function can have. Two uses:

1. **Limit blast radius.** A runaway recursion can't consume the entire account quota.
2. **Reserve capacity.** Critical function isn't starved by other functions hitting the account cap.

Caveats: setting reserved concurrency at 100 means 100 max — even if the rest of the account isn't busy.

### Provisioned concurrency

```yaml
ProvisionedConcurrentExecutions: 10
```

Keeps 10 instances pre-warmed. Cold starts go to zero for the first 10 concurrent requests; bursts above that face normal cold starts.

For latency-sensitive HTTPS endpoints: provisioned concurrency for the baseline; absorb spikes with normal scaling.

Pricing: ~$0.015 per GB-hour. A 1 GB function with 10 provisioned = ~$110/month, in addition to invocation costs.

## Networking

Two modes:

### No VPC (default)

Lambda runs on AWS-managed networking; has internet access; can call AWS APIs over the AWS backbone.

**Use this if you don't need VPC access.** Cold starts are faster.

### VPC

Lambda runs ENIs in your VPC. Can reach VPC resources (RDS, ElastiCache, internal ALBs).

```yaml
VpcConfig:
  SubnetIds: [subnet-...]
  SecurityGroupIds: [sg-...]
```

Cost: a small cold-start penalty (~100-200ms historically; much improved). For outbound internet, the VPC must have a NAT Gateway (which has its own cost).

**Only attach to VPC when needed.**

## Environment variables

```yaml
Environment:
  Variables:
    LOG_LEVEL: info
    DB_HOST: db.example.com
```

Up to 4 KB total. For larger config, use SSM Parameter Store or Secrets Manager.

Env vars are visible in the console and to anyone with `Lambda:GetFunction` permission. Don't put secrets here directly — store secret references, fetch at runtime.

## Logging

`print()` (or any stdout) goes to **CloudWatch Logs**, group `/aws/lambda/<function-name>`.

```python
import logging
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    logger.info("processing %s", event["id"])
    ...
```

CloudWatch Logs ingestion: $0.50/GB. Verbose Lambdas can have huge log bills. Use log levels.

For structured logging, output JSON; CloudWatch Insights and many APM tools parse it.

## Layers

A way to share code/dependencies across multiple Lambdas.

```yaml
Layers:
  - !Ref MySharedLayer
  - !Ref AnotherLayer
```

A layer is a zip of files extracted into `/opt/...` in the Lambda environment. Use cases:

- Heavy dependencies (NumPy, Pandas, native binaries).
- Shared internal libraries.
- The AWS SDK for older runtimes (default included in modern ones).

Limit: 5 layers per function; 50 MB unzipped layer.

## Container images

Instead of zip, Lambda can run OCI images up to 10 GB. Build like any container:

```dockerfile
FROM public.ecr.aws/lambda/python:3.12

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app.py ${LAMBDA_TASK_ROOT}

CMD ["app.lambda_handler"]
```

Push to ECR; reference in Lambda config. Lets you reuse Docker workflows; lets you ship big dependencies (ML libs); lets you use custom system libs.

Slight cold-start penalty over zip but generally manageable.

## The Lambda programming model

Handler signature varies by runtime but the core is:

```python
def lambda_handler(event, context):
    # event: dict (decoded JSON) from the trigger
    # context: runtime info
    # return: dict (will be JSON-encoded if needed)
    return {"statusCode": 200, "body": "ok"}
```

The course's "Running Serverless Applications" emphasizes:

- **Init outside the handler** for reuse across invocations.

```python
import boto3

# Init code runs on cold start
dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("orders")

def lambda_handler(event, context):
    # Handler runs every invocation
    table.put_item(Item={"id": event["id"], ...})
    return {"statusCode": 200}
```

The `dynamodb` client is created once on cold start and reused for warm invocations — saves SSL handshake time, conn pool.

- **Keep handlers small.** A 100-line handler is plenty.
- **Don't fork processes.** Lambda's worker model dislikes child processes you don't reap.
- **Don't sleep / poll for events.** Use the event-driven model; another invocation is the next event.

## Testing locally

`sam local invoke` runs the function in a Docker container that mimics the Lambda environment.

```bash
sam local invoke MyFunction -e events/event.json
sam local start-api    # local API Gateway emulator
```

Useful for development; not a substitute for testing in dev AWS.

## Common pitfalls

- **Cold start affecting user UX.** Use provisioned concurrency for HTTPS endpoints.
- **Lambda inside a VPC for no reason.** Slower cold starts; needs NAT for internet.
- **Init code that's slow.** A 5s import = a 5s cold start.
- **Too much memory "to be safe."** Costs you; tune with Power Tuning.
- **Lambda holding DB connections.** Each cold start opens new connections — RDS connection exhaustion. Use RDS Proxy.
- **Lambda timeout < API Gateway timeout.** API Gateway gives up; Lambda continues running and charges. Set Lambda timeout < API Gateway timeout.
- **Verbose logging in hot paths.** CloudWatch Logs bill exceeds compute bill.
- **No DLQ.** Async failures lost.
- **Lambda calling Lambda calling Lambda.** Costly; deep dependency graph. Refactor.

## Summary

| Concept | One-line |
|---|---|
| Execution env | Firecracker microVM with your code + runtime. |
| Limits | 15 min, 10 GB RAM, 10 GB image. |
| Memory ↔ CPU | More memory = proportional more CPU. |
| Cold start | First invocation per microVM. Mitigate with provisioned concurrency, SnapStart. |
| Concurrency | One request per instance; auto-scales. |
| Reserved concurrency | Cap or reserve. |
| Provisioned concurrency | Pre-warmed instances. |
| VPC | Only when needed; minor cold-start penalty. |
| Layers | Shared dependencies. |
| Container images | Up to 10 GB; reuse Docker workflow. |

Next: [5.3 Building Lambda Apps with SAM](./03-sam-and-iac.md).
