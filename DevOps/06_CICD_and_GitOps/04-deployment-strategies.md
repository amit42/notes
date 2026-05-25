# 6.4 — Deployment Strategies: Rolling, Blue-Green, Canary

> A deployment strategy determines how new code reaches users — how much traffic, how fast, with what blast radius if something's wrong. The classics are **rolling**, **blue-green**, and **canary**, with **progressive delivery** (canary + automatic analysis) as the modern evolution. Pick by risk tolerance and rollback budget.

## The strategies at a glance

| Strategy | How | Downtime | Rollback speed | Cost |
|---|---|---|---|---|
| **Recreate** | Stop all old, start all new | Yes | Slow | None extra |
| **Rolling** | Gradually replace old with new | No | Slow | None extra |
| **Blue-green** | Run both; switch traffic | No | Instant | 2x during cutover |
| **Canary** | Send small % to new; ramp up | No | Fast | Small extra |
| **Progressive delivery** | Canary + automatic metric checks | No | Fastest, automatic | Small extra |

## Recreate

```
   t=0:  v1: [P1][P2][P3]
   t=1:  v1: [][][]            ← all old gone
   t=2:  v2: [P4][P5][P6]      ← all new starting
   t=3:  v2: ready
```

Downtime between t=1 and t=3.

**Use when:** old and new versions cannot coexist (e.g., DB schema migration making old version incompatible). Acceptable for internal tools, batch workers; never for user-facing services.

## Rolling

The K8s default for Deployments. Gradually replace.

```
   t=0:  v1: [P1][P2][P3]                   v2: []
   t=1:  v1: [P1][P2][P3]                   v2: [P4 starting]
   t=2:  v1: [P1][P2]      [removed]        v2: [P4]
   t=3:  v1: [P1][P2]                       v2: [P4][P5 starting]
   t=4:  v1: [P1]          [removed]        v2: [P4][P5]
   ...
   t=N:  v1: []                             v2: [P4][P5][P6]
```

No downtime; both versions live during the transition. Old + new coexist briefly — your app must tolerate this (no DB-schema incompatibilities).

K8s `maxSurge` and `maxUnavailable` control speed:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

**Sweet spot:** stateless services; you want zero downtime; you trust the new version reasonably.

**Pros:** simple, no extra infra.

**Cons:** rollback = another rolling update (slow); error blast radius grows as you roll forward.

## Blue-green

Two complete environments. One serves traffic ("blue"); deploy to the other ("green"); cut over.

```
   Before:                     After cutover:
   Router ──▶ blue (v1)        Router ──▶ green (v2)
              green (offline)             blue (still running v1)

   If problem, flip back to blue (instant rollback).
```

Implementation:

- Two ASGs / Deployments behind one LB.
- LB switches target group / service selector.
- Cutover is atomic (or nearly).

Variations:

- **DNS-based** — flip a CNAME. Slow (DNS TTL); avoid.
- **Load balancer-based** — flip the target group. Fast.
- **K8s Service selector swap** — change the selector to match `version=v2` Pods. Fast.

**Pros:**

- Instant rollback — flip back.
- Test in green before cutover (route a few requests to it).
- Old version still warm during the cutover; less risk of "didn't anticipate this load."

**Cons:**

- 2x infrastructure during cutover.
- More complex setup.
- DB / state changes are tricky (both versions write?).

**Use when:** you have spare capacity; rollback speed matters; the change is risky.

## Canary

Send a small % of traffic to the new version; expand gradually.

```
   t=0:  100% → v1
   t=1:  95% → v1, 5% → v2
   t=2:  watch metrics 5 min; if OK:
   t=3:  75% → v1, 25% → v2
   t=4:  watch; if OK:
   t=5:  0% → v1, 100% → v2
```

Implementation requires traffic splitting:

- **K8s Ingress / Service Mesh** (Istio, Linkerd, Cilium) — split by weight.
- **AWS App Mesh / ALB weighted target groups**.
- **Argo Rollouts** — declarative canary controller for K8s.
- **Flagger** — same idea, often used with Flux.

```yaml
# Argo Rollouts canary
apiVersion: argoproj.io/v1alpha1
kind: Rollout
spec:
  strategy:
    canary:
      steps:
      - setWeight: 10
      - pause: { duration: 5m }
      - setWeight: 25
      - pause: { duration: 5m }
      - setWeight: 50
      - pause: { duration: 10m }
      - setWeight: 100
```

**Pros:**

- Small blast radius for a bad version.
- Real-traffic validation before full rollout.
- Smooth ramp.

**Cons:**

- Both versions coexist (must tolerate it).
- Some users get v2 before others — debugging in this window can be confusing.
- Needs traffic-splitting infra.

**Use when:** changes to user-facing services; risk justifies extra controls.

## Progressive delivery (canary + analysis)

The modern best practice. Canary deployment + automatic metric analysis at each step. If metrics are bad, auto-rollback.

```yaml
strategy:
  canary:
    steps:
    - setWeight: 10
    - pause: { duration: 5m }
    - analysis:
        templates:
        - templateName: error-rate-check
          args: [{ name: service, value: api }]
    - setWeight: 50
    - analysis:
        templates: [{ templateName: error-rate-check }]
    - setWeight: 100
```

Where `error-rate-check` is something like:

```yaml
spec:
  metrics:
  - name: error-rate
    interval: 1m
    successCondition: result < 0.01
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          sum(rate(http_requests_total{service="{{args.service}}",status=~"5.."}[5m])) /
          sum(rate(http_requests_total{service="{{args.service}}"}[5m]))
```

If error rate exceeds 1% during the canary, auto-rollback. The human is only paged on failure, not on every deploy.

This is what "deploy 10x/day with confidence" looks like.

Tools:

- **Argo Rollouts + Argo Analysis** (with Prometheus / Datadog / NewRelic).
- **Flagger** (similar; uses Flux + service mesh).
- **AWS CodeDeploy** with custom alarms.

## Shadow / mirror deployments

Send a copy of production traffic to the new version, but discard responses.

```
   Real traffic ──▶ v1 (response back to user)
                ──▶ v2 (response discarded)
```

Validate the new version handles real-world traffic without affecting users.

Limitations:

- Writes go to v2 too unless you carefully isolate them (could double-write).
- Resource cost is 2x for that period.
- Diff analysis of responses is non-trivial.

Use sparingly; powerful for very risky changes.

## Feature flags (orthogonal)

Different axis: deploy code dark, enable per user.

```python
if feature_flag("new-checkout-flow", user):
    new_checkout(user)
else:
    old_checkout(user)
```

The code is in prod for everyone; the flag controls who sees the new behavior.

Benefits:

- **Decouple deploy from release.** Deploy whenever; release with a flag.
- **Per-user rollout.** 1% of users → 10% → 100%.
- **Kill switch.** Disable a feature without rolling back code.
- **A/B testing.**

Tools: **LaunchDarkly, Split, Flagsmith, OpenFeature** (open standard).

Cross-link: chapter 6.6 (Progressive Delivery and Feature Flags).

## Rolling vs blue-green vs canary — pick

```
   Internal tool, low traffic
      └─▶ Rolling (default K8s)

   User-facing, want instant rollback
      └─▶ Blue-green

   User-facing, risky change, want real-traffic test
      └─▶ Canary (with metrics)

   Daily deploys, fast feedback, automation
      └─▶ Progressive delivery (canary + analysis)
```

For most teams in 2026:

- **Stateless services:** progressive delivery with Argo Rollouts or Flagger.
- **Stateful with risky DB changes:** blue-green for the app + separate DB migration strategy.
- **Internal tools / batch:** rolling is fine.

## DB schema changes (the hard part)

The above strategies assume the new code is compatible with the old. DB schema changes break this.

The pattern: **make schema changes backward-compatible.**

```
   Step 1: Deploy code that reads old schema, writes new.
   Step 2: Migrate data.
   Step 3: Deploy code that uses new schema entirely.
   Step 4: Drop old columns.
```

Three deploys instead of one. Tedious but safe.

Or: short downtime maintenance window if you can afford it. (Many small companies do this on a quiet Sunday.)

## Common pitfalls

- **Rolling update with `maxUnavailable > 0` and only 2 replicas.** During rollout, you're at 50% capacity.
- **No readiness probes.** Traffic to not-ready Pods during deploy.
- **Blue-green with DB writes from both colors.** Data inconsistency.
- **Canary with no metrics.** Promote blind.
- **Auto-rollback without alarms tuned.** Flaps; manual escalation needed.
- **Feature flags forgotten.** "Why is this 6-month-old flag still here?"
- **Schema migrations + rolling deploy.** Old code sees new schema; crashes.
- **Manual rollback rehearsals never done.** First rollback under pressure is the worst.

## A realistic deploy diagram

```
   Push commit
         │
         ▼
   CI: build, test, scan, push image
         │
         ▼
   GitOps PR: bump dev image tag
         │
         ▼
   ArgoCD applies; K8s rolling update in dev
         │
         ▼
   Smoke tests pass
         │
         ▼
   GitOps PR: bump staging image tag (auto)
         │
         ▼
   ArgoCD applies; rolling update in staging
         │
         ▼
   E2E tests pass
         │
         ▼
   GitOps PR: bump prod image tag (manual approval)
         │
         ▼
   ArgoCD applies; Argo Rollouts canary:
       10% → analyze → 25% → analyze → 50% → 100%
         │
         ▼
   If any analysis fails: auto-rollback
   If success: alert sent; deploy done
```

A real deploy: minutes to hours from commit to 100% prod, with safety at every step.

## Summary

| Strategy | Best for |
|---|---|
| **Recreate** | When versions can't coexist; rare. |
| **Rolling** | Default for K8s Deployments. |
| **Blue-green** | Instant rollback; spare capacity. |
| **Canary** | Real-traffic validation; manual ramp. |
| **Progressive delivery** | Canary + automated analysis. Modern best practice. |
| **Shadow / mirror** | Very risky change; resource cost OK. |
| **Feature flags** | Decouple deploy from release. |

Default for 2026: **progressive delivery for user-facing services; rolling for internal; feature flags for product risk.**

Next: [6.5 Modern Toolchain — GitHub Actions, ArgoCD, Flux, Tekton](./05-modern-toolchain.md).
