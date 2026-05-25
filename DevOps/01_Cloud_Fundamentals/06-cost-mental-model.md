# 1.6 — Cost Mental Model and Pricing Gotchas

> The cloud's "pay only for what you use" pitch is half-true. The other half is that what you use is *much harder to predict* than what you used to buy. Bills get surprising. This chapter is the cost mental model that prevents the bad surprises.

## The four cost axes

Every cloud bill is composed of charges on four axes:

1. **Compute time** — instance-hours, vCPU-seconds, Lambda invocations.
2. **Storage** — GB-months in S3, EBS, RDS storage, snapshots.
3. **Data transfer** — egress to the internet, between regions, between AZs (yes, sometimes).
4. **Managed-service premiums** — API requests, DB IOPS, NAT gateway data processed, ALB rule evaluations.

You optimize each axis differently. Optimizing only #1 (the obvious one) leaves a lot of money on the table.

## Compute pricing levers

For long-running compute (EC2 / GCE / Azure VMs), there are four pricing models:

### On-demand

Pay per second of use. Most expensive baseline. No commitment.

**Use when:** unpredictable workload, short-term, dev/test, anything you might delete tomorrow.

### Reserved Instances / Committed Use Discount (CUD)

Commit to N hours of a specific instance type for 1 or 3 years. Get 30-70% off.

**Use when:** steady-state production workloads after 3-6 months of usage data.

**The trap:** committing to the wrong instance type or region. Reserve for what you actually use, not what you might.

### Savings Plans (AWS) / Flexible commitments

Commit to $X/hour of compute spend, any region, any service. ~30-50% off. More flexible than RIs.

**Use when:** you're confident on total spend but might shift workload between services.

### Spot Instances / Preemptible VMs

Bid on spare capacity. ~60-90% off on-demand. Can be terminated with 2 min (AWS) or 30 sec (GCP) notice.

**Use when:** fault-tolerant batch workloads, CI builders, ML training, stateless web tiers with checkpoint/restart logic.

**Real-world combo:** prod web tier = 70% spot + 30% on-demand for stability. Build/ML = 100% spot.

## The egress trap

This is the single biggest cost surprise for teams new to the cloud.

```
   Source       ──▶  Destination          Cost (AWS, rough)
   ──────────────────────────────────────────────────────────
   Same AZ           Same AZ              $0
   Within region     Cross-AZ             $0.01/GB (each way!)
   Region            Different region     $0.02/GB
   Region            Internet             $0.09/GB
   Region            CloudFront (CDN)     $0
   CloudFront        Internet             $0.085/GB
```

**A few common cost bombs:**

- **NAT gateway data processed.** $0.045/GB on top of the egress charge. A NAT gateway at 1 Gbps of constant traffic costs ~$1,500/month just in data processing.
- **Cross-AZ chatter.** A noisy microservice graph with services in different AZs racks up cross-AZ charges. Either pin services to AZs (sacrifice HA), use a service mesh that's AZ-aware, or accept the cost.
- **Cross-region replication.** S3 cross-region replication is convenient but every GB written = a GB of egress.
- **API endpoints over internet vs VPC endpoints.** Calling S3 from EC2 over the public internet path has egress; calling via a VPC endpoint is free.

**Practical mitigation:**

- Use a CDN in front of public-facing content. CloudFront → internet is cheaper than S3/EC2 → internet, and the CDN caches.
- Use VPC endpoints (free interfaces to S3, DynamoDB, etc) — avoid NAT entirely for AWS-internal traffic.
- Compress responses (gzip, brotli).
- Don't replicate across regions unless you need to.

## Managed-service hidden costs

Managed services price weirdly. Examples:

| Service | Sneaky cost |
|---|---|
| **NAT Gateway** | $0.045/GB processed + $0.045/hour. Per AZ. Adds up. |
| **Application Load Balancer** | $0.0225/hour + LCU charges. A test ALB you forgot = $20/month. |
| **RDS** | Storage costs separate; backups beyond free tier; IOPS for io2; multi-AZ doubles cost. |
| **DynamoDB** | Read/write capacity units; on-demand mode is more expensive per request but no capacity management. |
| **CloudWatch Logs** | $0.50/GB ingested + $0.03/GB stored. Verbose logs can dwarf compute cost. |
| **EKS** | $0.10/hour per cluster ($73/month) — even an empty cluster. |
| **Inter-AZ DB replication traffic** | Charged at cross-AZ rates. |

The general lesson: read pricing pages, set up cost alerts.

## The cost surprise: a war story pattern

A common pattern that surprises teams:

1. Engineer adds a debug log statement that fires on every request.
2. Production traffic = 1,000 RPS, so 86 million logs / day.
3. Each log is 500 bytes, so 43 GB / day = 1.3 TB / month ingested.
4. CloudWatch Logs ingestion: $0.50/GB × 1,300 = **$650/month** for one log statement.
5. The engineer never sees it because they don't look at the billing dashboard.

Or:

1. Lambda function is misconfigured to retry on failure with no backoff.
2. A bad downstream returns errors for 4 hours.
3. Lambda re-invokes ~10,000 times during the failure window.
4. Plus the downstream calls that go to DynamoDB / S3.
5. **$300 spent in 4 hours** before someone notices.

The mitigation is cost monitoring (next section), but the prevention is engineering discipline — log levels, retry budgets, idempotency keys.

## Cost monitoring and alerts

The absolute minimum:

1. **Account-level billing alert.** Email when monthly forecast exceeds $X. Configure on day one.
2. **Per-service budget alerts.** EC2 budget, Lambda budget, S3 budget. Set when you scale up.
3. **Cost allocation tags.** Tag every resource with `Project`, `Environment`, `Owner`. Tools like AWS Cost Explorer, GCP Billing Reports group by tag.
4. **Anomaly detection.** AWS Cost Anomaly Detection, GCP Cost Anomaly. Catches the "Lambda runaway" pattern early.
5. **A weekly or monthly cost review.** Someone owns the spreadsheet. Not just the CFO — engineering owns this too.

Third-party tools that help: CloudHealth, Spot.io, Vantage, Datadog Cost Management. The big three's native tools (Cost Explorer, GCP Cost Reports, Azure Cost Management) are good enough for most teams.

## Cost optimization checklist

In rough priority order:

1. **Turn off what you're not using.** Dev environments running 24/7. Forgotten EC2 instances. Unused EBS volumes (orphaned from terminated instances). NAT gateways in unused VPCs.
2. **Right-size.** A t3.medium is enough for most workloads. CloudWatch CPU at 5% says you're paying for too much.
3. **Move to spot for fault-tolerant workloads.** CI runners, batch jobs, dev environments.
4. **Buy reservations / savings plans after 3-6 months.** Cover the steady-state portion of your bill.
5. **Tier storage.** Lifecycle policies on S3 (Standard → IA → Glacier). EBS snapshots' lifecycle.
6. **CDN in front of public content.** 70-90% saving on egress.
7. **VPC endpoints over NAT.** Free transit to AWS services.
8. **Compress logs and metrics ingestion.** Sample or filter low-value logs before ingest.
9. **Right-size databases.** RDS often over-provisioned. Aurora Serverless v2 scales to zero now.
10. **Multi-region only if you need it.** It doubles or triples costs.

## The cost vs reliability tension

Every cost optimization is a slight reduction in reliability or developer convenience:

- Spot = 60% saving but instances can vanish.
- Reserved = saving but commitment lock-in.
- Right-sizing = saving but less headroom for spikes.
- CDN caching = saving but eventual-consistency for content updates.
- Single-AZ = ~30% saving but no HA.
- Skipping multi-region DR = save 2-3x but no protection from regional outage.

Make these trade-offs explicitly. "Cost-optimization" that breaks production on the next outage isn't optimization.

## FinOps as a discipline

For organizations spending > $1M/year on cloud, FinOps becomes a thing — a cross-functional practice (engineering + finance + ops) for cost accountability. The FinOps Foundation has formalized this. Key practices:

- **Show-back / charge-back.** Each team sees its cloud bill.
- **Unit economics.** Cost per user, per transaction, per request.
- **Continuous optimization.** Cost as a metric on the same dashboards as latency and error rate.
- **Engineering KPIs that include cost.** A 10% latency win that costs 30% more in cloud may be a bad trade.

For most teams under $1M/year, the above checklist is enough. Don't over-engineer.

## Common pitfalls

- **No cost alerts on day one.** The first surprise bill could be 10x expected.
- **Tagging not enforced.** Six months in, you can't tell which team owns the $50K/month EC2 fleet.
- **Optimizing the wrong thing.** Spending two engineer-weeks to save $50/month.
- **Confusing list price with effective price.** Reserved discounts, savings plans, EDPs (Enterprise Discount Programs) all change the math. List price is a starting estimate.
- **Treating cost as ops' problem.** Engineering writes the code that drives the bill. Engineering owns the bill.

## Summary

| Lever | Saving |
|---|---|
| Turn off unused | 100% of that resource |
| Right-size | 20-50% |
| Spot for fault-tolerant | 60-90% on compute |
| Reserved / SP for steady | 30-70% |
| CDN for public content | 70-90% on egress |
| VPC endpoints | NAT data fees gone |
| Log filtering | Variable; often huge |

Cost monitoring: alerts, tags, weekly review. Make engineering own it.

Next: [Chapter 2 — Containers](../02_Containers/01-why-containers.md).
