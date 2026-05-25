# 4.2 — Compute: EC2, ECS, EKS, Lambda

> AWS has five+ ways to run your code. They differ in how much of the stack AWS manages, what scaling looks like, and what pricing model fits. Picking the right tier for each workload is the single most consequential AWS architectural decision.

## The compute stack

```
   you manage  ──────────────────────────────────▶  AWS manages

   EC2          ECS on EC2     ECS on Fargate    Lambda
   (VMs)        (containers     (containers        (functions)
                 on your VMs)    on AWS-managed)

   EKS variants run K8s on EC2 or Fargate; same continuum.
```

Each step up the stack removes ops work and adds AWS premium.

## EC2 — Elastic Compute Cloud

Virtual machines. The original AWS service. Still the foundation under everything.

### Instance types

A naming convention: **family + generation + size + optional suffix**.

```
   m5.large       — general purpose, 5th gen, large (2 vCPU, 8 GB)
   c6i.xlarge     — compute-optimized, 6th gen Intel, xlarge (4 vCPU, 8 GB)
   r6g.4xlarge    — memory-optimized, 6th gen Graviton, 4xlarge (16 vCPU, 128 GB)
   t3.micro       — burstable, 3rd gen, micro (1-2 vCPU, 1 GB)
   m7i-flex.large — flex (burstable general purpose)
   g5.2xlarge     — GPU
   i4i.large      — storage-optimized (NVMe)
   x2idn.16xlarge — extreme memory
```

Families:

| Family | For |
|---|---|
| **t** | Burstable. Cheap, accumulates CPU credits when idle, bursts. Good for low-utilization apps and dev. |
| **m** | General purpose. The default for most workloads. |
| **c** | Compute-optimized. Higher CPU/RAM ratio. Web servers, batch. |
| **r / x** | Memory-optimized. In-memory caches, big databases. |
| **i / d** | Storage-optimized. Local NVMe SSD. |
| **g / p** | GPU. ML training/inference. |

Generations: newer is faster and often cheaper per unit. Use 6th/7th gen unless you have a reason.

**Graviton (g suffix):** ARM-based AWS CPUs. ~20-40% cheaper and often faster. **Default for new workloads if your stack supports ARM** (most do — JVM, Python, Go, Node).

### Pricing models

| Model | Discount | Commitment |
|---|---|---|
| **On-demand** | 0% | None. Cancel anytime. |
| **Reserved Instances (RI)** | 30-70% | 1 or 3 years, specific type. |
| **Savings Plans (Compute)** | 30-66% | 1 or 3 years, $X/hour across compute. |
| **Spot** | 60-90% | Can be terminated with 2 min notice. |

Mix-and-match for cost optimization. A typical pattern: baseline on Savings Plans, spike on on-demand, batch/stateless tier on spot.

### EC2 in practice

```bash
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type m6i.large \
  --key-name my-key \
  --security-group-ids sg-0abc \
  --subnet-id subnet-0xyz \
  --iam-instance-profile Name=my-role \
  --user-data file://bootstrap.sh
```

`user-data` is a script that runs at boot — install packages, fetch config, register with the LB.

For production:

- Always behind an **Auto Scaling Group** (multi-AZ, health checks).
- Always with an **IAM instance profile** (role-based AWS access).
- Never with hard-coded SSH keys; use Systems Manager Session Manager.
- Never with `0.0.0.0/0` SSH; use Session Manager or a bastion.

### When EC2 is right

- Anything that doesn't fit higher abstractions cleanly.
- K8s nodes (EKS managed node group = EC2).
- Workloads with specific OS / kernel requirements.
- Cost-optimized steady-state compute at scale.

### When EC2 is wrong

- New web app from scratch — start with ECS Fargate.
- Event-driven workload — Lambda.
- Anything you'd write a `systemd` unit for to run a single container — use ECS instead.

## ECS — Elastic Container Service

AWS's container orchestrator. Predates K8s' AWS dominance; still widely used and a great choice if you don't need full K8s.

### ECS concepts

- **Cluster** — logical grouping of capacity.
- **Task definition** — like a Pod spec: containers, env, ports, resources.
- **Task** — running instance of a task definition.
- **Service** — keeps N tasks running; handles rolling updates; integrates with ALB.

### Launch types

```
   ECS on EC2          — you bring the EC2 nodes; ECS schedules tasks on them.
   ECS on Fargate      — AWS runs serverless containers; no EC2 to manage.
```

**Fargate is the modern default.** No nodes to patch, autoscale, or worry about. Slight premium over EC2 (~20% per vCPU-hour), buys back enormous ops time.

### Task definition (simplified)

```json
{
  "family": "api",
  "containerDefinitions": [{
    "name": "api",
    "image": "1234.dkr.ecr.us-east-1.amazonaws.com/api:v1.2.3",
    "cpu": 256,
    "memory": 512,
    "essential": true,
    "portMappings": [{"containerPort": 8080}],
    "environment": [
      {"name": "LOG_LEVEL", "value": "info"}
    ],
    "secrets": [
      {"name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:..."}
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/api",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "api"
      }
    }
  }],
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "taskRoleArn": "arn:aws:iam::1234:role/api-task-role",
  "executionRoleArn": "arn:aws:iam::1234:role/ecsTaskExecutionRole"
}
```

### Service

```bash
aws ecs create-service \
  --cluster prod \
  --service-name api \
  --task-definition api:5 \
  --desired-count 3 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[...],securityGroups=[...]}" \
  --load-balancers "targetGroupArn=...,containerName=api,containerPort=8080" \
  --health-check-grace-period-seconds 60 \
  --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100"
```

Three tasks behind an ALB. Rolling deploys handled by ECS.

### When ECS is right

- Small to medium container workload.
- AWS-only strategy.
- Want managed orchestration without K8s' complexity.
- 5-20 services.

### When ECS is wrong

- Multi-cloud or hybrid — K8s is portable; ECS isn't.
- Very large scale, polyglot services — K8s ecosystem (Helm, operators, service mesh) wins.
- You already have K8s expertise.

## EKS — Elastic Kubernetes Service

Managed K8s on AWS. Control plane in AWS' hands ($73/month/cluster); you bring the worker nodes (EC2 or Fargate).

Use when:

- You want K8s.
- You don't want to manage the control plane.

Same considerations as chapter 3 — K8s is more complex than ECS but more powerful and portable.

### EKS node options

- **Managed Node Groups** — EC2, AWS handles AMI upgrades and rolling updates.
- **Self-managed nodes** — you manage AMIs (rare; only if you need custom).
- **EKS on Fargate** — serverless Pods, no EC2 nodes. Higher per-Pod cost; tight constraints (no DaemonSets, limited).
- **Karpenter** — AWS's just-in-time node provisioning. Better than Cluster Autoscaler for diverse workloads.

For most: managed node groups + Karpenter or Cluster Autoscaler.

## Lambda — Functions as a Service

The fully managed end. You write a function; AWS runs it on triggers.

Full coverage in chapter 5. Headlines:

- **Triggers:** HTTP (API Gateway), S3 events, SQS / SNS / EventBridge, schedules, DynamoDB streams, direct invoke.
- **Runtime:** Python, Node.js, Java, Go, Rust, .NET, Ruby, custom (container images).
- **Limits:** 15 min execution, 10 GB memory, 250 MB deployment package (or 10 GB container image).
- **Concurrency:** scales to thousands of parallel instances automatically.

### When Lambda is right

- Event-driven workloads.
- Bursty traffic.
- Glue code between services.
- HTTP APIs with unpredictable load.

### When Lambda is wrong

- Steady high traffic (cost 5-10x ECS at constant load).
- Latency-critical (cold starts 100ms - few seconds).
- Long-running workloads.
- Heavy CPU/GPU.

## Fargate vs EC2 cost crossover

Fargate is more per vCPU than equivalent EC2:

| | EC2 m6i.large | Fargate equivalent |
|---|---|---|
| 2 vCPU, 8 GB | ~$0.10/hr | ~$0.13/hr |

But Fargate has no node-management overhead. Below ~$5K/month of steady compute, Fargate's simplicity wins. Above, EC2 (with Savings Plans + autoscaling) wins on cost.

## Picking the compute tier — a decision tree

```
   Event-driven, bursty, < 15 min execution
      └─▶ Lambda

   Long-running container workload, AWS-only, 5-20 services
      └─▶ ECS Fargate (no nodes) or ECS on EC2 (more control)

   Long-running container workload, multi-cloud, 20+ services, complex
      └─▶ EKS (with Karpenter)

   Specific OS, weird kernel, K8s nodes, baseline at scale
      └─▶ EC2 directly

   Static site / SPA
      └─▶ Not compute. S3 + CloudFront. Or Amplify / App Runner.

   "I want to run a binary, no orchestration"
      └─▶ ECS Fargate or App Runner
```

App Runner deserves a mention: a "give us a container or a repo, get a URL" PaaS-style service. Simpler than ECS for tiny apps; less mature; pricing premium.

## Common pitfalls

- **EC2 with no ASG.** Single host, no HA. Always behind an ASG (or part of an ECS/EKS cluster).
- **No IAM instance profile.** Embedding AWS credentials in user-data or app code.
- **ECS task with too few resources.** OOMKills under spike.
- **EKS for a single small service.** Overkill; ECS Fargate or App Runner is simpler.
- **Lambda for a steady-state web app.** Cost surprise; cold start UX issues.
- **No Savings Plan for steady workload.** Paying 100% on-demand for predictable load.
- **`t` instances for sustained load.** CPU credits exhaust; performance crashes silently. Use `m` for sustained.

## Summary

| Service | Right when |
|---|---|
| **Lambda** | Event-driven, bursty, glue. |
| **ECS Fargate** | Containers, no node ops, AWS-only. |
| **ECS on EC2** | Cost-tuned containers. |
| **EKS** | K8s, portability, scale, ecosystem. |
| **EC2** | OS control, K8s nodes, cost-tuned baseline. |
| **App Runner** | Tiny PaaS-style apps. |

Default for greenfield: **ECS Fargate**. Default for serious microservices: **EKS**. Default for glue / events: **Lambda**.

Next: [4.3 Storage — S3, EBS, EFS, Glacier](./03-storage.md).
