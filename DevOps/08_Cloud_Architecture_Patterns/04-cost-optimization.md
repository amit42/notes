# 8.4 — Cost Optimization

> Chapter 1.6 introduced the cost mental model; this chapter is the architectural patterns for keeping the bill under control as you scale. Cost optimization isn't a one-time exercise; it's a continuous discipline. The teams that do it well treat cost as a metric alongside latency and reliability.

## The cost-attribution problem

Before optimizing, you need to know **who and what is spending what.** Without that:

- "Why is the bill $50K higher this month?"
- *Silence.*

The minimum:

1. **Tag everything** — `Environment`, `Team`, `Service`, `CostCenter`, `Owner`.
2. **Enforce tagging** via SCP or admission policy.
3. **Cost reports by tag** — AWS Cost Explorer, GCP Billing, Azure Cost Management.
4. **Showback or chargeback** to teams.
5. **Per-feature unit economics** — cost per user, per API call, per upload.

Without #1-5, you're optimizing in the dark.

## The four cost drivers (re-stated)

```
   Compute    (EC2, ECS, Lambda, RDS, ...)
   Storage    (S3, EBS, RDS storage, snapshots)
   Data transfer (egress, NAT, inter-AZ, inter-region)
   Managed services (each has its own pricing axis)
```

Each needs its own optimization strategy.

## Compute optimization

### Right-sizing

The most common waste. Look at CloudWatch CPU and memory utilization over weeks. If average < 20% with no spikes near 100%, you can downsize.

Tools:

- **AWS Compute Optimizer** — flags over-provisioned instances and recommends sizes.
- **CloudWatch metrics + manual review** — works for smaller fleets.

Right-sizing alone often saves 30-50%.

### Spot / preemptible

For fault-tolerant workloads: 60-90% off.

```
   Use spot for:
     - CI build runners
     - Batch jobs
     - Dev environments
     - Stateless web tiers with checkpoint/restart
     - ML training (with checkpoints)
   
   Don't use spot for:
     - Single-instance databases
     - Critical real-time services
     - Pods that can't tolerate eviction
```

In K8s, mix spot + on-demand node groups. Karpenter excels at this.

### Reserved Instances / Savings Plans

After 3-6 months of usage data, identify the steady-state baseline.

- **Compute Savings Plans** (most flexible) — $X/hr commitment, any region, any compute type. ~30-50% off.
- **EC2 Instance Savings Plans** — commit to specific instance family.
- **Reserved Instances** — commit to specific instance type/region. Most savings (up to 70%) but least flexible.

Buy for the **predictable** portion of your bill. A 50% commit + 50% on-demand is a common balance.

### Graviton (ARM)

AWS Graviton instances (m6g, c6g, etc) are 20-40% cheaper than equivalent Intel. Performance is often better for many workloads (JVM, Go, Node, Python).

**Default new workloads to ARM if your stack supports it.**

### Shutdown when not in use

- Dev environments shut down on nights / weekends.
- Sandboxes deleted after 7 days.
- Old snapshots aged out.

Schedule via Lambda + CloudWatch Events. Saves real money on multi-environment setups.

### Lambda for spiky workloads

Pay only when invoked. For workloads idle most of the time, Lambda is unbeatable. (Chapter 5.)

### Wrong-size databases

DBs are often over-provisioned because nobody wants to be the one who undersized them. Audit periodically. Aurora Serverless v2 scales automatically.

## Storage optimization

### S3 lifecycle policies

Tier old data:

```
   Day 0-30:    S3 Standard
   Day 30-90:   S3 Standard-IA
   Day 90-365:  S3 Glacier Instant
   Day 365+:    S3 Glacier Deep Archive (or delete)
```

For logs / backups / cold data, the savings are 10-50x.

### EBS

- Use **gp3** (cheaper than gp2 with same performance).
- Right-size IOPS / throughput (provisioned beyond defaults costs).
- Delete unused volumes (orphans from terminated EC2).
- Old snapshots: lifecycle via Data Lifecycle Manager.

### Snapshot retention

```
   Daily snapshots: keep 7 days
   Weekly:          keep 4 weeks
   Monthly:         keep 12 months
   (yearly:         keep N years for compliance)
```

Lifecycle policies enforce.

### Versioned buckets

Versioning enabled, no lifecycle for old versions → old versions pile up indefinitely. Add a noncurrent-version lifecycle (e.g., delete after 90 days).

## Data transfer optimization

### Egress to internet

- **CDN in front of everything public.** Cheaper egress; cached at edge.
- **Compress responses** (gzip, brotli).
- **Cache aggressively** to reduce origin fetches.

### Cross-AZ

A microservice graph spread across 3 AZs racks up cross-AZ transit. Mitigations:

- **Topology-aware routing** (K8s Topology Aware Routing). Prefers same-AZ Pods.
- **Accept the cost** for HA. The math: cross-AZ cost vs an outage is usually cost wins.

### Cross-region

- Don't replicate cross-region unless DR requires.
- For multi-region active-active: budget egress carefully.

### NAT Gateway

A NAT Gateway at 1 Gbps sustained = $1,500/month just in data processing. Reduce by:

- **VPC endpoints** for S3, DynamoDB, SQS, ECR — free interfaces directly to AWS services.
- **Interface endpoints** for other AWS services — cheap.
- **Single NAT per region** if HA isn't required (but lose AZ HA on egress).

Almost everyone over-spends on NAT data. Audit yours.

## Managed service traps

### CloudWatch Logs

- $0.50 per GB ingested.
- Verbose Lambdas can spend $1000s on logs.
- Set retention (default = never expire).
- Sample / filter logs at the source.
- For high-volume, ship to S3 (cheaper) and query with Athena.

### Load balancers

- $20-30/month per ALB just for existing.
- Audit and consolidate. One ALB can serve many Ingresses (path / host routing).

### ECS Fargate / Lambda steady load

Crossover to ECS-on-EC2 with Reserved Instances around $5K/month sustained.

### DynamoDB

- On-demand is great for bursty; expensive at steady high load.
- Move to provisioned + autoscaling once usage is predictable.
- GSIs cost extra; audit which are used.

### S3 Standard

For data accessed once a year: ridiculous. Always lifecycle.

### EC2 idle

`t` instances that never burst — overpaying for capacity you don't use.

## Architecture-level cost wins

### Cache aggressively

- Edge cache (CDN).
- Application cache (Redis).
- Database query cache.

Each layer reduces downstream work. CloudFront cache → fewer origin requests → less compute + less DB load + less data transfer.

### Async / batch

- Queue work; process during off-peak.
- Batch jobs on spot.

### Avoid premium services for simple problems

- Don't use Aurora for a 10 GB DB; use RDS Postgres.
- Don't use SageMaker for a simple model; deploy on ECS.
- Don't use API Gateway for a single function; use Function URL.

## A cost-optimization checklist

In rough priority:

1. [ ] **Tag everything.** Without tags, you're flying blind.
2. [ ] **Set up cost alerts.** Account-level and per-team.
3. [ ] **Cost Explorer / Anomaly Detection enabled.**
4. [ ] **Right-size compute** every quarter.
5. [ ] **Shutdown non-prod on nights/weekends.**
6. [ ] **S3 lifecycle policies** for all buckets.
7. [ ] **gp3 EBS** instead of gp2.
8. [ ] **Snapshots / image cleanup** lifecycle.
9. [ ] **VPC endpoints** to reduce NAT.
10. [ ] **CDN in front of public content.**
11. [ ] **Savings Plans** for steady workloads.
12. [ ] **Spot for fault-tolerant.**
13. [ ] **CloudWatch Logs retention** set.
14. [ ] **ALB consolidation.**
15. [ ] **Audit unused resources** (orphan volumes, idle NATs, unused ALBs).
16. [ ] **Graviton** for new workloads.
17. [ ] **Aurora Serverless v2** for variable DBs.
18. [ ] **Lambda** for bursty workloads.

Even 5-6 of these typically saves 30-50% of the bill.

## FinOps as a practice

For larger orgs ($1M+/year cloud):

- **FinOps Foundation** lists practices and roles.
- **Dedicated FinOps role** — sits between engineering and finance.
- **Unit economics** — cost per user, per request.
- **Engineering metrics include cost.** SLOs include cost-per-something.
- **Quarterly cloud reviews** — recurring optimization sprint.

Tools:

- **Cloudability / Apptio** — enterprise FinOps.
- **Vantage** — modern cost dashboards.
- **OpenCost / Kubecost** — K8s cost attribution.
- **CUR (Cost & Usage Reports)** with Athena for custom queries.

## When to NOT optimize

- **In the first year of a startup.** Engineering time > $200/month savings.
- **For a hobby project.** $20/month is fine.
- **For a workload you might delete.** Optimization sunk cost.
- **Below 10% of total spend per area.** Optimize the big numbers first.

Pareto applies: 80% of the cost comes from 20% of the resources. Find them first.

## Common pitfalls

- **Optimizing the wrong thing.** Spending two weeks to save $50/month.
- **Reserved Instances bought speculatively.** Stuck with the wrong type.
- **Aggressive right-sizing → performance issues.** Test before shipping.
- **CDN caching things it shouldn't.** Stale or leaked content.
- **Migration cost forgotten.** Sometimes the "optimization" eats months of engineering.
- **No cost ownership.** Engineering blames finance; finance blames engineering.

## A war story pattern

Common cost-bloat story:

1. Team launches a microservice.
2. Set to t3.large with `min=3, max=20` because "we want to handle spikes."
3. Traffic = 50 RPS, average. CPU usage = 5%.
4. Three t3.large running 24/7 = $200/month.
5. After review: t3.small × 2 = $30/month. 85% saving, no impact.

This pattern across 30 services = thousands per month.

## Summary

| Lever | Saving |
|---|---|
| Right-size | 30-50% |
| Spot for fault-tolerant | 60-90% on compute |
| Savings Plans for steady | 30-50% |
| Lifecycle storage | 50-95% on cold data |
| VPC endpoints | NAT data fees gone |
| CDN | 70-90% on public egress |
| Graviton | 20-40% on compute |
| CloudWatch Logs retention | Variable, often huge |
| Aurora Serverless v2 | For variable DBs |
| Shutdown non-prod off-hours | ~70% of dev cost |

Cost is a continuous metric. Make engineering own it.

Next: [8.5 Cloud-Native Principles and Application Migration](./05-cloud-native-and-migration.md).
