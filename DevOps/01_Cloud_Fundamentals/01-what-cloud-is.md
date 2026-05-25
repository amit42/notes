# 1.1 — What Cloud Is and Why It Won

> The **cloud** is renting compute, storage, and networking from someone else's data center over the public internet, paid per second of use, controlled through an API. That sentence sounds banal, but the consequences — capacity on demand, geographic distribution as a checkbox, "infrastructure as code" — are what reshaped how software is built since around 2008.

## A one-paragraph history

Pre-cloud, getting an application online meant buying physical servers, racking them in your own building or a colocation facility, running CAT-6 to a switch, calling an ISP for a fat pipe, and then maintaining all of it. Capacity planning was a year-ahead exercise; mistakes cost six figures. AWS launched S3 (March 2006) and EC2 (August 2006) and let you skip every step of that. Google App Engine (2008), Heroku (2007), Microsoft Azure (2010), and Google Cloud (2011) followed. By the mid-2010s, a startup with a credit card could outscale a Fortune 500 IT department within a week. That's the cloud's killer feature: capacity is no longer something you order — it's something you decide to use, *now*.

## Why the cloud won

The technical story is real but secondary. The economic story is the one that decided it.

### Economics

Three things shifted:

1. **CapEx → OpEx.** Servers used to be a balance-sheet asset depreciated over 3-5 years. Cloud is a monthly bill — operating expense. This matters enormously to finance teams, especially at startups burning runway.
2. **Economies of scale at hyperscaler magnitude.** AWS, GCP, and Azure run literally millions of servers. Their per-server cost — for power, cooling, networking, hardware procurement, and staffing — is a small fraction of what a mid-size enterprise pays. They pass *some* of that saving on.
3. **Pay for use, not for peak.** A site that does 100 RPS most of the day and 10,000 RPS for one hour previously needed 10,000 RPS of always-on capacity. With autoscaling, you pay for the average plus a small headroom.

### Convenience

A few things you used to need a sysadmin and a week for:

- Spin up a Linux box: `aws ec2 run-instances ...` — 30 seconds.
- Add 500 GB of storage: API call. Done.
- Deploy globally: pick another region, click a button.
- Roll back a bad change: a previous version is still around.

You're not *supposed* to think about the data center. The data center is the cloud provider's problem.

### Reliability you can't build yourself

A serious cloud provider gives you multiple isolated data centers within a region (Availability Zones), inter-AZ replication for most managed services, and global anycast networks with DDoS protection at the edge. Replicating that at a single company would cost hundreds of millions.

## What the cloud actually is, technically

Strip away the marketing, and a cloud is:

```
   ┌──────────────────────────────────────────────────────────┐
   │  API surface  (HTTP, JSON, signed requests)              │
   ├──────────────────────────────────────────────────────────┤
   │  Control plane  (your "create EC2 instance" lands here)  │
   ├──────────────────────────────────────────────────────────┤
   │  Hypervisors / orchestrators  (KVM, Firecracker, Borg)   │
   ├──────────────────────────────────────────────────────────┤
   │  Bare-metal servers, switches, storage arrays, disks     │
   ├──────────────────────────────────────────────────────────┤
   │  Data centers — power, cooling, networking, security     │
   └──────────────────────────────────────────────────────────┘
```

Every "service" you use — EC2, S3, Lambda, RDS — is a different abstraction layered on top of those bare-metal servers. You pay for the abstraction. The lower-level abstractions (EC2) are cheaper per unit of compute; the higher ones (Lambda, DynamoDB) are more expensive but pull more operational work off your plate.

## The big three (and the rest)

| Provider | Strengths | Market share (2025) |
|---|---|---|
| **AWS** | Broadest service catalog. The "default" for new projects. Strong enterprise. | ~32% |
| **Microsoft Azure** | Tight Microsoft / AD / O365 integration. Strong enterprise. | ~23% |
| **Google Cloud (GCP)** | Best-in-class Kubernetes (origin of K8s), strong data/ML, BigQuery. | ~11% |
| **Others** | Alibaba (China), Oracle, IBM, DigitalOcean, Linode, OVH (Europe). | ~34% combined |

You can write an entire career on AWS alone. For most teams, the choice of cloud is decided once — at company founding or first migration — and rarely revisited. The "multi-cloud" dream is mostly a way to scare your incumbent provider into discounts, with the occasional real exception (regulatory, vendor risk).

## Cloud-native vs cloud-hosted

A subtle but important distinction.

- **Cloud-hosted** is a 1995-era application running on a cloud VM. You used the cloud as cheaper hardware. Lots of legacy enterprise lives here.
- **Cloud-native** is built with the cloud's assumptions: ephemeral compute, managed services, autoscaling, IaC, multi-AZ. The 12-factor methodology, containers, Kubernetes, serverless — all cloud-native.

A cloud-hosted monolith on a single EC2 instance gets you maybe 20% of the cloud's benefit. A cloud-native architecture gets you 100% of the benefit and the cost (complexity, vendor lock-in). Pick deliberately.

## Where the cloud loses

It's not all upside.

- **Egress costs.** Data going *into* the cloud is free. Data going *out* (across regions, out to the internet, between services) is metered and expensive at scale. Plan your data flow around this. Petabytes of egress can run six figures.
- **Vendor lock-in.** Managed services (DynamoDB, Lambda, Cosmos DB) are convenient and hard to leave. Container workloads on K8s are portable; SQS-driven workflows aren't.
- **Cost surprises.** A bug that triggers a Lambda loop, an unused NAT gateway, an open S3 bucket with public reads, a forgotten Redshift cluster — bills can spike 10x. You need cost monitoring.
- **Latency floors.** For ultra-low-latency (microsecond) workloads — HFT, real-time game tick servers — colocation still wins.
- **Compliance carveouts.** Some regulated workloads (defense, parts of healthcare, regional data residency) need on-prem or sovereign cloud.

## Common pitfalls

- **Treating cloud as "cheap servers."** You'll over-pay and under-leverage. Use managed services where they fit.
- **Optimizing too early.** Reserved instances, savings plans, spot — make these decisions after 3-6 months of usage data, not at day one.
- **Ignoring egress.** Architecting for cross-region replication without computing the egress bill first.
- **Permission sprawl.** Giving everyone (and every service) admin to "move fast" creates a security debt that compounds.
- **Mistaking the dashboard for the system.** A pretty cloud console doesn't replace observability.

## Summary

| If you remember nothing else | |
|---|---|
| Cloud = compute + storage + network rented over an API. | The defining property is on-demand. |
| Pay for use, not peak. | Real savings come from elasticity, not from cheaper servers. |
| Big three: AWS, Azure, GCP. | Pick one and learn it deeply. |
| Cloud-native > cloud-hosted. | If you're not using managed services, you're not getting most of the benefit. |
| Egress is the cost trap. | Plan data flow before scale. |

Next: [1.2 Service Models — IaaS, PaaS, SaaS, FaaS](./02-service-models.md).
