# 1.3 — Deployment Models: Public, Private, Hybrid, Multi-cloud

> *Service model* (IaaS / PaaS / etc) is **what** you rent. *Deployment model* is **where it lives** — in a shared public data center, a private one, or some mixture. The four options trade off cost, control, regulatory fit, and lock-in. Most companies end up in two or three of them at once.

## The four models

```
   ┌────────────────────────────────────────────────────────────┐
   │  Public cloud                                              │
   │  Multi-tenant, hyperscaler infra                           │
   │  Examples: AWS, Azure, GCP                                 │
   ├────────────────────────────────────────────────────────────┤
   │  Private cloud                                             │
   │  Single-tenant, owned or dedicated infra                   │
   │  Examples: VMware private cloud, OpenStack, AWS Outposts   │
   ├────────────────────────────────────────────────────────────┤
   │  Hybrid cloud                                              │
   │  Public + private, with workload portability between       │
   │  Examples: SAP on-prem + bursting to AWS                   │
   ├────────────────────────────────────────────────────────────┤
   │  Multi-cloud                                               │
   │  Workloads spread across multiple public providers         │
   │  Examples: prod on AWS + DR on GCP                         │
   └────────────────────────────────────────────────────────────┘
```

## Public cloud

The default for new workloads in 2026.

**What it is:** Shared infrastructure owned by AWS / Azure / GCP / Alibaba / etc. Your VM runs on a hypervisor that's also running other customers' VMs (multi-tenancy). Your data lives on storage systems whose physical drives are shared. You're isolated by software (hypervisor, VPC, IAM), not by physical separation.

**Pros:**

- Lowest unit cost (economies of scale).
- Massive catalog of managed services.
- Global presence — deploy in Tokyo and Frankfurt with a click.
- No CapEx; OpEx scales linearly with usage.

**Cons:**

- Multi-tenancy means "noisy neighbor" risk (mostly mitigated by isolation, but it exists).
- Cost predictability is harder than capacity planning was.
- Regulatory and data residency concerns in regulated industries.
- Vendor lock-in for managed services.

**When public is the right default:**

- Startups, mid-market, most enterprise greenfield.
- Anything customer-facing.
- Anything where elasticity matters.

## Private cloud

Your own infrastructure, or a dedicated slice of someone else's, running cloud-style abstractions (self-service, API, multi-AZ, autoscaling).

**What it is:** A pool of virtualized infra in your data center (or in a colo, or in a hyperscaler's "outpost") that *you* control and that supports cloud-style provisioning. Tools: VMware Cloud Foundation, OpenStack, Nutanix, AWS Outposts, Azure Stack, Google Anthos.

**Pros:**

- Full physical control.
- Predictable cost at very large scale (5,000+ servers).
- Meets data sovereignty / air-gap requirements.
- No multi-tenancy concerns.

**Cons:**

- Massive CapEx + dedicated ops team.
- Scaling is procurement-paced, not API-paced.
- You re-build all the things hyperscalers give you for free (multi-AZ, IAM, etc).
- The "cloud experience" requires real investment to achieve internally.

**When private is right:**

- Regulatory mandates (defense, classified, certain banks).
- Cost analysis at huge scale where public cloud premium dwarfs in-house ops.
- Latency-critical workloads where the cloud's nearest region is too far.

**When it's wrong:**

- "We want control." That's almost never the right reason. You'll spend years rebuilding what AWS gave you free.
- Cost optimization at < 1,000 servers. The numbers don't work.

## Hybrid cloud

A combination of public + private (or public + on-prem) with workloads moving between them.

**What it is:** Some workloads run in your data center; some in AWS. You connect them with VPN or a direct private link (AWS Direct Connect, Azure ExpressRoute, GCP Interconnect). Common patterns:

- **Cloud bursting.** Steady-state on-prem; spikes go to the cloud.
- **Lift-and-shift partial.** Legacy in the data center; new builds in the cloud.
- **Edge + cloud.** Latency-sensitive logic on-prem; analytics in the cloud.
- **Backup / DR.** Primary on-prem; disaster recovery in the cloud (and vice versa).

**Pros:**

- Use each environment where it's strongest.
- Gradual migration path from on-prem to cloud.
- Hedge against full lock-in.

**Cons:**

- Two operational worlds to maintain.
- Network complexity — latency between halves, egress costs.
- Identity, monitoring, security must work across both.
- Tool fragmentation; nothing is fully native to either side.

**When hybrid is right:**

- Mid-migration enterprise.
- Genuine regulatory split (regulated data on-prem, non-regulated in cloud).
- Edge workloads (retail stores, manufacturing).

**When it's wrong:**

- As a "best of both worlds" hope without a real driver. You usually get the worst of both.

## Multi-cloud

Workloads spread deliberately across multiple public providers.

**What it is:** Production on AWS *and* GCP. Or different services on different clouds. Or a single application multi-region across two providers.

**Pros (claimed):**

- Vendor lock-in mitigation.
- Negotiation leverage.
- Provider-specific best-of-breed (BigQuery on GCP for analytics; SQS on AWS for queues).
- Disaster recovery against a whole-provider outage.

**Cons (real):**

- Massive operational overhead. Two IAM systems, two networking models, two monitoring stacks.
- "Lowest common denominator" architecture — you can't use the best managed services because they're not portable.
- Egress costs between providers — petabytes can cost millions.
- Skill cost — your team now needs depth in two clouds.

**When multi-cloud is right:**

- Genuine vendor-risk concerns (regulatory, geopolitical).
- A specific service is *only* available on one provider (Google's BigQuery, Cloudflare Workers' edge presence) and you genuinely need it alongside your incumbent.
- True DR against provider failure (rare — AWS hasn't had a multi-region outage that lasted hours).

**When it's wrong:**

- Hedging against an outage you've never measured.
- "Best of breed" without quantifying the value of each best.
- "Vendor lock-in" as a vague fear without a concrete migration plan.

The honest take: most "multi-cloud" stories are either a single workload on a second cloud for one specific service, or two business units each picked their own cloud. True multi-cloud where the same app runs on AWS *and* GCP simultaneously is rare and operationally brutal.

## Decision matrix

| If you're... | Default to... |
|---|---|
| A startup | Single public cloud (probably AWS). |
| A new product at an enterprise | Public cloud, same as the rest of the company if possible. |
| A regulated workload (HIPAA, PCI, GDPR sensitive) | Public cloud with appropriate compliance certs (all big three have HIPAA / PCI). |
| A defense / classified workload | Sovereign cloud (AWS GovCloud, Azure Government) or private. |
| Mid-migration from on-prem | Hybrid for the migration window. Plan to be fully cloud in 2-4 years. |
| Worried about a provider outage | Multi-region within one cloud first. Multi-cloud only if you have a measured business case. |

## How they compose

A real enterprise often runs all four simultaneously:

- **Public** — main customer-facing app on AWS.
- **Private** — sensitive financial systems in an on-prem data center.
- **Hybrid** — Direct Connect linking the two for replication.
- **Multi-cloud** — analytics on GCP BigQuery because it's better.

That's fine. What's *not* fine is doing this by accident, without an architectural rationale per workload.

## Common pitfalls

- **"Multi-cloud" as resume padding.** Resist building it just to look impressive.
- **Hybrid with no migration plan.** Hybrid should be a phase, not a destination.
- **Underestimating identity.** Federating identity across clouds and on-prem is the single hardest hybrid/multi-cloud problem.
- **Ignoring data gravity.** Data is heavy. Whichever cloud the data lives in becomes the cheapest place to compute against it. Plan around that.

## Summary

| Model | Sweet spot | Big risk |
|---|---|---|
| Public | Default for greenfield, customer-facing | Lock-in, cost surprises |
| Private | Regulated, scale, latency | CapEx, ops burden |
| Hybrid | Migration window, edge + cloud | Tooling fragmentation |
| Multi-cloud | Specific second-cloud need | Operational complexity |

Next: [1.4 Scaling, Elasticity, and High Availability](./04-scaling-and-ha.md).
