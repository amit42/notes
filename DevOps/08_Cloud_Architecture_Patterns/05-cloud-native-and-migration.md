# 8.5 — Cloud-Native Principles and Application Migration

> **Cloud-native** is a property of applications built with cloud assumptions — ephemeral compute, managed services, autoscaling, declarative infra. The opposite is **cloud-hosted** legacy: a monolith on a VM doing things the way it did in 2005. This chapter covers the principles, the "12-factor" baseline, and the realistic migration strategies for moving from legacy to cloud-native.

## Cloud-native, defined

A cloud-native app:

- **Runs in containers** (or as functions).
- **Externalizes state** — no local files, no in-memory session.
- **Twelve-factor** config (env vars, no embedded creds).
- **Horizontally scalable** by default.
- **Resilient** to instance failure (no "pet" servers).
- **Declaratively deployed** via IaC.
- **Observable** through metrics, logs, traces.
- **Continuously deployed** via automated pipeline.

The CNCF defines it similarly but with K8s + GitOps baked in.

## The 12-factor app

The 2011 manifesto that became cloud-native baseline. Twelve principles:

1. **Codebase.** One repo per app; many deploys (envs).
2. **Dependencies.** Explicitly declared (package.json, requirements.txt); no system-wide installs.
3. **Config.** Environment variables, not files in the repo.
4. **Backing services.** DB, cache, queues are "attached resources" — swap by changing config.
5. **Build, release, run** are separate stages.
6. **Processes** are stateless; share-nothing.
7. **Port binding** — the app self-hosts its port; no app server config.
8. **Concurrency** via the process model — scale by adding processes.
9. **Disposability.** Fast startup; graceful shutdown.
10. **Dev/prod parity.** Same backends, same OS, same toolchain.
11. **Logs** as event streams (stdout/stderr) — let the platform handle them.
12. **Admin processes** (migrations, one-off tasks) are first-class deploys.

These are the unstated assumptions of every container orchestrator. A non-12-factor app on K8s is fighting the platform.

## Cloud-native principles in modern reality

The 12-factor is canon; on top, modern practices add:

- **Microservices** *when justified* — not by default.
- **API-first** — every internal service has a versioned API.
- **Event-driven** for decoupling — queues / events for async work.
- **GitOps** for deploys — Git is the truth.
- **Observability** is first-class — not an afterthought.
- **Security shift-left** — scans in CI, IAM least-privilege.
- **Cost as a signal** — cost included in metrics dashboards.

## The migration problem

You have a legacy monolith on bare metal or VMs. You want to move to the cloud. The honest options, ordered by effort and value:

### The 6 (or 7) Rs

A widely cited framework, originally from Gartner:

| R | Description | Effort | Cloud-native? |
|---|---|---|---|
| **Retire** | Don't migrate; turn it off. | Low | n/a |
| **Retain** | Keep on-prem for now. | Low | n/a |
| **Relocate** | Lift to cloud VMware (Outposts, etc). | Low | No |
| **Rehost** ("lift and shift") | Move to cloud VMs unchanged. | Low | No |
| **Replatform** ("lift, tinker, shift") | Move, but use managed services where easy (RDS instead of self-hosted MySQL). | Medium | Partially |
| **Repurchase** | Replace with SaaS (e.g., move from in-house CRM to Salesforce). | Variable | Yes |
| **Refactor / Re-architect** | Rewrite as cloud-native (microservices, serverless). | High | Yes |

Most large migrations use a mix.

### Honest evaluation

For each app:

- **Is it strategic?** If not → retire / repurchase.
- **Is it actively developed?** If not → rehost / replatform; refactor is wasted.
- **Is it the highest-leverage to modernize?** Customer-facing > internal; on growth path > stable.

Don't refactor everything. Choose a few apps where the refactor pays off.

## Rehost ("lift and shift")

Move to cloud VMs unchanged.

Pros:

- Fastest. Tools (AWS Application Migration Service, Azure Migrate) automate.
- No app code change.

Cons:

- Not cloud-native — same legacy patterns, now on rented hardware.
- May not be cheaper (cloud markup vs depreciated on-prem).

Use as a stepping stone: rehost to exit the data center, then incrementally improve.

## Replatform ("lift, tinker, shift")

Move with selective improvements:

- Use RDS instead of self-hosted MySQL.
- Use S3 instead of NFS file shares.
- Use SSM Parameter Store instead of `/etc/myapp.conf`.

Pros:

- Moderate effort, real benefits.
- Each replatform is local — DB this quarter, file storage next.

Cons:

- Still not cloud-native at the app level.
- Some changes touch the app (config locations, connection strings).

**Practical default for legacy migrations.** Lift, then incrementally replatform.

## Refactor / re-architect

Rewrite or significantly restructure.

The two patterns:

### Big-bang rewrite

Whole new system, eventual switch.

- Rarely successful.
- Long time to value (12+ months).
- High risk.

### Strangler Fig

Cross-link: `../Backend/04_Microservices/10-migration-from-monolith.md`.

```
   1. Put a proxy in front of the monolith.
   2. Carve off one feature/service; build it cloud-native.
   3. Route that feature's traffic to the new service.
   4. Repeat. Slowly the monolith shrinks.
   5. Eventually retire the monolith.
```

Takes years for big systems but produces continuous value.

## Migration architectural patterns

### Hybrid with Direct Connect

```
   On-prem ───VPN or AWS Direct Connect───▶ AWS VPC
```

Bridge networks during migration. Apps move one at a time; data syncs.

### Database Migration Service (DMS)

AWS DMS replicates from source DB to target (potentially different engine — Oracle → Postgres).

- One-time bulk migration.
- Ongoing CDC for cutover.
- Cross-region replication.

For DB-heavy migrations, DMS is essential.

### Storage Gateway

Bridges on-prem file/block storage to S3/Glacier — gradual migration.

### Snowball / Snowmobile

For massive data, ship a physical device.

## Common migration challenges

### Data gravity

Once data is on-prem, moving it is expensive (egress) and slow. Network transfer at ~1 Gbps:

- 10 TB = ~24 hours.
- 1 PB = 3 months.

For big data, Snowball / Snowmobile.

### Latency between halves

App on-prem, DB in cloud (or vice versa) = high latency.

Strategy: migrate paired components together.

### Identity bridging

On-prem AD + cloud IAM. Tools: AWS IAM Identity Center with AD Connector, Azure Entra Connect.

### License rules

Microsoft, Oracle, SAP licenses often restrict cloud deployment. Verify before lifting.

### Network NAT / firewall rules

Old apps may have hard-coded IPs. Verify before moving.

## Modernization patterns post-migration

After rehosting, modernize step by step:

1. **Containerize.** Wrap the app in Docker. Run in ECS or EKS.
2. **Externalize state.** Move file storage to S3, sessions to ElastiCache.
3. **Replatform DBs.** Self-hosted MySQL → RDS.
4. **Decompose.** Strangler Fig: carve off high-value services.
5. **Refactor for autoscaling.** Make app horizontally scalable.
6. **CI/CD.** GitOps; pipelines.
7. **Observability.** Metrics, logs, traces.
8. **Cost optimize.** Reserved Instances, lifecycle, right-size.

Each step is months. Don't rush. Plan a 2-5 year roadmap.

## When NOT to modernize

- **Steady, stable, no roadmap.** Rehosting is fine; let it ride.
- **Compliance frozen.** Can't change.
- **Sunset planned in 2 years.** Refactor cost isn't recovered.
- **Limited engineering capacity.** Stable lift > unstable refactor.

Modernization is an investment that pays off when the system needs to evolve. If it doesn't, don't bother.

## A real migration timeline

For a midsize SaaS moving from a colo data center to AWS:

- **Q1-Q2:** Plan; set up AWS Org + accounts; networking foundation; identity integration; first non-critical apps rehosted.
- **Q3-Q4:** Rehost majority. Replatform databases to RDS. Set up DR.
- **Year 2 Q1-Q2:** Decompose critical services. Containerize. ECS deploys.
- **Year 2 Q3-Q4:** Modernize observability. GitOps. Continuous delivery.
- **Year 3:** Lambda for new event-driven work. Refactor highest-value services. Retire monolith pieces.

2-3 years from "all on-prem" to "mostly cloud-native." Most enterprises hit speed bumps and take longer; that's normal.

## The cloud-native journey

```
   Cloud-hosted (lift-and-shift)
       │
       │  containerize, externalize state
       ▼
   Containerized on cloud (ECS / K8s)
       │
       │  decompose, replatform
       ▼
   Microservices on K8s with managed backing services
       │
       │  serverless where appropriate, GitOps, observability
       ▼
   Cloud-native: serverless / containers, GitOps, full observability,
                 progressive delivery, cost-tracked
```

Each step takes months. Don't expect to leapfrog.

## Common pitfalls

- **Lift-and-shift and stop.** "We're cloud now" — same problems on rented hardware.
- **Rewrite everything at once.** Multi-year project; never ships.
- **No migration strategy.** Each team picks own approach; chaos.
- **Underestimating data migration.** Egress + downtime are real.
- **Skipping the "set up Orgs/accounts/IAM" step.** Live with the consequences for years.
- **Cloud cost surprise post-lift.** Lifting isn't free; reserved instances + right-sizing must follow.

## The "do less" advice

If you don't have a strong reason to migrate, don't. On-prem still works for many workloads. Cloud is a strategic choice; "cloud-native" is even more so.

The opposite advice: many teams stay on-prem long after the case is clear. If the data center lease ends or hardware is EOL, the math gets compelling.

## Summary

| Concept | One-line |
|---|---|
| Cloud-native | Built with cloud assumptions; containers, externalized state, autoscale, observability. |
| 12-factor | The baseline app contract for cloud-native. |
| 6/7 Rs | Migration strategies: retire, retain, relocate, rehost, replatform, repurchase, refactor. |
| Rehost | Fast, minimum cloud-native. |
| Replatform | Selective managed-service adoption. Practical default. |
| Refactor | Highest value, highest cost. Strangler Fig for big systems. |
| Migration timeline | Multi-year for enterprise. Plan accordingly. |

The goal isn't "we're on the cloud." The goal is "we're shipping value faster, with more reliability, at justifiable cost." Cloud-native is the means.

---

