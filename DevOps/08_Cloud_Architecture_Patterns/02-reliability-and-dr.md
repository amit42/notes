# 8.2 — Reliability and Disaster Recovery

> **Reliability** is the system staying up; **disaster recovery (DR)** is bringing it back when it doesn't. Both are measured by two numbers: **RTO** (how long to recover) and **RPO** (how much data you can lose). This chapter is how to think about both, the strategies that map to different RTO/RPO targets, and the honest engineering trade-offs.

## RTO and RPO

```
   ┌─────────────────────────────────────────────────────────┐
   │                                                         │
   │   ─────► time                                           │
   │                                                         │
   │   Normal ops    Disaster     Recovery     Normal ops    │
   │                    │              │                     │
   │   ─────────────────┴──────────────┴────────────────►    │
   │                    ▲              ▲                     │
   │                    │              │                     │
   │              "last good backup"   "system back up"       │
   │                                                         │
   │   RPO = how much data lost (last good backup → disaster)│
   │   RTO = how long down (disaster → system back up)       │
   │                                                         │
   └─────────────────────────────────────────────────────────┘
```

- **RPO (Recovery Point Objective)** = the max acceptable data loss, measured as time since the last good backup. "RPO 1 hour" = at worst, we lose the last hour of data.
- **RTO (Recovery Time Objective)** = the max acceptable time to recover. "RTO 4 hours" = within 4 hours of a disaster, the system is back.

These define how much engineering you do. Lower RTO/RPO = more engineering, more cost.

Typical targets:

| Business type | RTO | RPO |
|---|---|---|
| Side project | hours-days | hours |
| Internal tool | 1 day | hours |
| B2B SaaS | 1-4 hours | minutes |
| Customer-facing | < 1 hour | < 5 minutes |
| Payment / banking | minutes | zero (sync replication) |

Decide deliberately. "Zero" RTO and RPO sound great but cost orders of magnitude more than "hours."

## Levels of resilience

```
   Higher cost / lower RTO+RPO ──▶ Stronger resilience

   Single-AZ           ◄──    Worst (no redundancy)
   Multi-AZ            ◄──    Survives single-AZ failure
   Multi-region (warm)  ◄──    Survives regional failure (some downtime)
   Multi-region (active-active) ◄── Survives regional failure (no downtime)
```

Most production should be at least Multi-AZ. Multi-region only when the business case justifies the cost.

## Multi-AZ — the baseline

For HA within a region. Always.

```
   ┌──────────────────────────────────────────────────────────┐
   │ Region: us-east-1                                        │
   │                                                          │
   │  ┌────────────┐  ┌────────────┐  ┌────────────┐          │
   │  │   AZ-a     │  │   AZ-b     │  │   AZ-c     │          │
   │  │ App x 2    │  │ App x 2    │  │ App x 2    │          │
   │  │ NAT Gw     │  │ NAT Gw     │  │ NAT Gw     │          │
   │  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘          │
   │        └────────┬───────┴────────────────┘                │
   │                 │                                         │
   │         ┌───────▼────────┐  ┌────────────┐                │
   │         │  RDS Multi-AZ  │  │  S3 (auto- │                │
   │         │  primary AZ-a, │  │  multi-AZ) │                │
   │         │  standby AZ-b  │  │            │                │
   │         └────────────────┘  └────────────┘                │
   └──────────────────────────────────────────────────────────┘
```

Survives:

- Single EC2 instance failure (ASG replaces).
- Single AZ failure (~33% capacity loss; auto-recovery in surviving AZs).
- DB primary failure (RDS Multi-AZ failover, ~30-60s write unavailability).

Doesn't survive:

- Regional outage.
- Bad config push to all AZs.
- Logical disaster (data corruption replicating to standby).

For most workloads, multi-AZ is sufficient.

## Multi-region patterns

For higher resilience, multi-region. Several patterns:

### Backup-only multi-region

```
   Primary: us-east-1 (running)
   Backup:  us-west-2 (cold; just data backups)

   Failover: manual; provision new infra from IaC; restore data. RTO hours.
```

Cheapest multi-region. Good for "we can't lose data but downtime of a few hours is acceptable."

### Pilot light

```
   Primary: us-east-1 (running)
   Pilot light: us-west-2 (DB replica running; app stack at zero replicas)

   Failover: scale up app replicas; switch DNS. RTO ~tens of minutes.
```

Async DB replication. Cheap (one DB replica, idle app infra). Failover faster than backup-only.

### Warm standby

```
   Primary: us-east-1 (full capacity)
   Standby: us-west-2 (reduced capacity, ~10-30% of prod)

   Failover: scale up standby; switch DNS. RTO ~minutes.
```

Standby always running but smaller. Promote to full capacity on disaster.

### Active-active

```
   us-east-1 (50% of traffic) ◀── DNS / Anycast ──▶ us-west-2 (50% of traffic)
   
   Both serve users; data replicated bidirectionally.
   Failover: DNS reroutes; the other region absorbs. RTO ~seconds.
```

Most expensive (double the prod infrastructure). Best RTO. Complex (two-way replication is hard).

## DR strategy by RTO/RPO

```
   RTO ~hours, RPO ~hours:     Backup-only
   RTO ~tens of min, RPO ~min: Pilot light
   RTO ~min, RPO ~min:         Warm standby
   RTO ~seconds, RPO ~seconds: Active-active
```

Most companies sit at pilot light or warm standby for their critical workloads.

## Database replication strategies

The DB is the hard part. Options:

### RDS Multi-AZ (sync, within region)

Standard HA. ~30-60s failover. Use for any production RDS.

### Aurora Global Database

```
   Primary (us-east-1) ──async (~1s lag)──▶ Secondary (us-west-2)
                                            (read replica)
                                            promotable in failover
```

For Aurora Postgres / MySQL: cross-region replication built in. Failover by promoting secondary.

### DynamoDB Global Tables

Multi-region, multi-master DynamoDB. Writes accepted in any region; eventually consistent across regions (~seconds).

For active-active patterns, DynamoDB is unique — its model makes multi-master tractable.

### Postgres logical replication

Self-managed Postgres can do async logical replication. Complex; mostly for specialized setups.

### Custom replication

For special cases — write to both regions from the app layer. Painful; usually a bad idea.

## Backup strategy

Independent of DR:

- **Automated:** RDS PITR, EBS snapshots, S3 versioning.
- **Cross-region:** copy snapshots to another region.
- **Cross-account:** copy snapshots to a separate "backup" account. Protects from compromise / accidental deletion.
- **Immutable:** S3 Object Lock for compliance.
- **Tested:** restore drills annually at minimum.

**A backup you've never restored isn't a backup.** Run a "restore game day" once a year. Restore the DB to a fresh environment; verify the app comes up; verify the data is sane.

## Application-level reliability

Cross-link: `../Backend/04_Microservices/07-resilience-patterns.md` covers in depth.

In summary:

- **Timeouts.** Every network call has one.
- **Retries with backoff + jitter.** Not naive retry-on-error.
- **Circuit breakers.** Stop calling broken downstreams.
- **Bulkheads.** Isolate failure to subsets of users / resources.
- **Graceful degradation.** Show a placeholder, not a 500, when a non-critical service is down.
- **Fail closed for security, open for availability.** Pick deliberately per workload.
- **Idempotency.** All write operations idempotent so retries don't double-charge.

## Chaos engineering

The discipline of deliberately breaking things to verify reliability.

```
   1. Hypothesis: "if AZ-a goes down, the app continues at reduced capacity."
   2. Inject failure: terminate all instances in AZ-a.
   3. Observe: did the system survive? At what cost?
   4. Learn / fix.
```

Tools:

- **Chaos Monkey** (Netflix) — random instance termination.
- **AWS Fault Injection Simulator** — managed chaos for AWS resources.
- **Gremlin** — commercial chaos platform.
- **LitmusChaos** — K8s-native chaos.

Start with simple experiments in non-prod. Earn the right to chaos in prod.

## What can go wrong — failure modes

A non-exhaustive list:

- **Single VM failure** (hardware, OS panic).
- **AZ failure** (power, network).
- **Regional failure** (rare, but happens).
- **Cloud provider failure** (multi-region outage).
- **DNS failure** (Route 53 outages have happened).
- **Bad deploy** (everywhere at once, unless using canary).
- **Database corruption** (replicates to all replicas).
- **Configuration error** (apply to all envs at once).
- **Cost overrun** (no alarms, runaway).
- **DDoS / attack.**
- **Insider error** (rm -rf / dropped table).

For each: a runbook, automation, or accepted risk. Document the decision.

## Multi-cloud as DR

Some teams hold "another cloud" as DR.

Reality check:

- AWS hasn't had a true multi-region outage taking everything down in 15+ years.
- Operating two clouds is huge ops cost.
- DR drills usually fail or take days.

For most teams, multi-region within one cloud > multi-cloud for DR. Multi-cloud makes sense for:

- Specific regulatory requirements.
- Genuine vendor-risk strategies.
- Niche service availability.

## Game days

A focused incident-response practice:

1. Pick a failure mode (e.g., "primary DB is unreachable").
2. Notify the team; pretend it just happened.
3. The on-call executes the runbook.
4. Time it; document gaps.
5. After: fix gaps in the runbook and architecture.

Run quarterly. Builds muscle memory; surfaces gaps.

## A reliability roadmap

For a typical SaaS scaling up:

- **Month 1-3:** Multi-AZ everywhere. ASGs. RDS Multi-AZ. CloudFront in front of public traffic.
- **Month 3-6:** Health checks, autoscaling, alarms. Runbooks for top-5 incident types.
- **Month 6-12:** Cross-region backups. DR plan (warm standby or pilot light for critical).
- **Year 2:** Chaos engineering. Game days. Multi-region active-passive.
- **Year 3+:** Active-active for highest-tier workloads.

Don't try to do it all at once. Each step takes weeks-months.

## Common pitfalls

- **No DR plan at all.** "We hope it doesn't happen."
- **DR plan that's never tested.** Brittle when needed.
- **RTO / RPO not defined.** No clear target.
- **Multi-region for the sake of it.** Doubles complexity and cost; rarely the right first move.
- **Backups in the same account as prod.** A compromised account = compromised backups.
- **Backup retention < incident detection time.** You discover a bug 8 days ago, but backups only go back 7.
- **Restoring from snapshot tested once, 3 years ago.** Now the schema's different.
- **Failover automation that's never been triggered.** Trust nothing untested.

## Summary

| Concept | One-line |
|---|---|
| RTO | Max time down before "broken." |
| RPO | Max data lost. |
| Multi-AZ | Default for prod. Survives single-AZ failure. |
| Pilot light | Idle infra in second region, data replicating. RTO ~tens of min. |
| Warm standby | Smaller running stack in second region. RTO ~minutes. |
| Active-active | Both regions serving traffic. RTO ~seconds. Hardest, most expensive. |
| Backups | Automated, tested, cross-region, cross-account. |
| Chaos engineering | Test the resilience you claim to have. |
| Game days | Practice incident response. |

Plan for the realistic threats (AZ failure, bad deploys, partial outage). Multi-region only when warranted.

Next: [8.3 Security on the Cloud — Defense in Depth](./03-security-defense-in-depth.md).
