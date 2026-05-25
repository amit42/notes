# 6.6 — Progressive Delivery and Feature Flags

> The shift from "deploy = release" to "deploy != release" is the most important DevOps idea of the 2020s. **Progressive delivery** is canary deployment plus automated metric analysis. **Feature flags** decouple code being deployed from features being released. Together, they let teams ship many times per day with low risk.

## The decoupling

```
   Traditional:
      Deploy = release.
      All users get the new code immediately.
      Risk = full code change × full user base.

   Modern:
      Deploy ≠ release.
      Deploy = code is in production but inert.
      Release = enable the feature for users (incrementally).
      Risk = small slice of code change × small slice of users.
```

This is the foundation. Two techniques implement it:

- **Progressive delivery** controls traffic shifting (canary, blue-green, etc).
- **Feature flags** control feature exposure at the request level, often per-user.

They overlap; you use both together.

## Progressive delivery — automated canary

The big idea: every deploy is a canary; metrics decide if it's safe to continue.

```
   Deploy v2
        │
        ▼
   Route 10% of traffic to v2
        │
        ▼
   Wait 5 minutes; query metrics
        │
        ▼
   Are error rate / latency / custom KPI OK?
        ├── Yes ──▶ Route 25%; repeat.
        └── No  ──▶ Rollback. Page on-call.
```

Tools:

- **Argo Rollouts** (with Prometheus, Datadog, NewRelic providers).
- **Flagger** (similar; pairs with Flux).
- **AWS CodeDeploy** with custom alarms.
- **Spinnaker** (Netflix's Kayenta automated canary analysis).

### Argo Rollouts example

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api
spec:
  replicas: 5
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - analysis:
            templates: [{ templateName: success-rate }]
        - setWeight: 25
        - pause: { duration: 5m }
        - analysis:
            templates: [{ templateName: success-rate }]
        - setWeight: 50
        - pause: { duration: 10m }
        - analysis:
            templates: [{ templateName: success-rate }]
        - setWeight: 100
```

The `success-rate` AnalysisTemplate:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
    - name: success-rate
      successCondition: result[0] >= 0.99
      failureLimit: 2
      interval: 1m
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_requests_total{job="api",status!~"5.."}[2m])) /
            sum(rate(http_requests_total{job="api"}[2m]))
```

If success rate drops below 99% during a step, the rollout is aborted and rolled back.

### Multiple metrics

A canary should check several things:

```yaml
spec:
  metrics:
    - name: success-rate
      successCondition: result[0] >= 0.99
      provider: { ... }
    - name: p99-latency
      successCondition: result[0] < 500
      provider: { ... }
    - name: error-budget
      successCondition: result[0] > 0
      provider: { ... }
```

All must pass; any failure aborts.

### The on-call benefit

```
   Without progressive delivery:
      Deploy → outage → page on-call → on-call debugs → rollback.
      MTTR: 5-30 min.

   With progressive delivery:
      Deploy → canary fails → auto-rollback → on-call notified (info only).
      MTTR: ~automated rollback time, often < 1 min.
```

The on-call's job shifts from "fix the outage" to "investigate why the canary failed." Quality of life improvement.

## Feature flags

Different axis. Flags decouple feature **release** (visible to users) from code **deploy** (in production).

```python
def checkout(user, cart):
    if feature_flags.enabled("new-checkout-v2", user=user):
        return new_checkout_flow(user, cart)
    else:
        return old_checkout_flow(user, cart)
```

The new code is in production for everyone. The flag controls who exercises it.

### Use cases

- **Trunk-based development.** Ship incomplete code behind a flag.
- **Per-user rollout.** Test with 1% of users → 5% → 50% → 100%.
- **Kill switch.** Disable a feature if it's misbehaving (no rollback).
- **A/B testing.** Compare conversion rates between two flows.
- **User segmentation.** Beta users get a flag enabled; everyone else doesn't.
- **Long-lived branches eliminated.** Code can sit behind a flag for weeks safely.

### Flag types

- **Release flags** — temporary; remove after rollout.
- **Operational flags** — long-lived; control behavior (e.g., enable expensive logging on demand).
- **Permission flags** — gate features by plan / user role.
- **Experiment flags** — A/B test variants.

### Tools

- **LaunchDarkly** — the leader. Paid.
- **Split.io** — A/B testing focused.
- **Flagsmith** — open source, self-hosted option.
- **Unleash** — open source, mature.
- **OpenFeature** — vendor-neutral SDK standard.

For a self-hosted option, Unleash or Flagsmith. For paid SaaS, LaunchDarkly is the most polished.

Building your own: a config file or DB table works for simple cases. Don't roll a complex one.

### Flag hygiene

Flags accumulate. After a feature is fully rolled out:

1. Mark the flag for removal.
2. Track a "stale flag" metric.
3. In a sprint, remove flag references from code (PR removes the flag block).
4. Delete from the flag service.

Without hygiene, you end up with hundreds of dead flags polluting the codebase. Plan removal *when you add* the flag.

## The complete picture

A real "deploy 10x/day with no fear" setup:

```
   Engineer commits "new checkout v2 behind flag" code
         │
         ▼
   CI: tests pass, build image, sign
         │
         ▼
   GitOps PR bumps image; merged automatically (since all tests pass)
         │
         ▼
   ArgoCD applies; Argo Rollouts canary:
       10% traffic → analysis (success rate, p99 latency, error budget)
       25% → analysis
       50% → analysis
       100% → all healthy
         │
         ▼
   Code now in prod for 100% of users — but flag is off; no behavior change.
         │
         ▼
   Product / engineer enables flag for 1% of users (in LaunchDarkly)
         │
         ▼
   Monitor: conversion rate, errors specific to new flow
         │
         ▼
   Enable for 10%, then 50%, then 100%
         │
         ▼
   Disable flag; remove flag references in next PR
```

The deploy and the release are completely separate. Engineering ships continuously; product gates user-facing exposure.

## Why this is hard

Two technical capabilities are required:

1. **Real-time metrics.** Without sub-minute observability, automated canary analysis is impossible. You need Prometheus or equivalent + dashboards + alerting.
2. **Feature flag infra.** Out-of-process flags (don't hard-code; use a service).

Two cultural capabilities:

1. **Trust in automation.** Engineers must be willing to let auto-rollback happen without panicking.
2. **Discipline on flag hygiene.** Otherwise, flags become tech debt.

The technical part is solvable in weeks. The cultural part takes longer.

## Combining with deploy strategies

| Combination | Use |
|---|---|
| Rolling + no flag | Internal tool; low risk. |
| Rolling + flag | Most user-facing features. |
| Canary + no flag | Engineering-only changes (no feature). |
| Canary + flag | High-risk user-facing features (most common in mature orgs). |
| Blue-green + flag | Heavy migrations; instant rollback + slow per-user release. |
| Shadow + flag | Truly risky changes; validate without exposing. |

## Anti-patterns

- **"All-or-nothing" deploys.** If a deploy is the only way to release, your blast radius is huge.
- **Flags everywhere with no removal.** Tech debt city.
- **Hard-coded flags in code.** Should be runtime config, not compile-time.
- **No metrics, just hopes.** "We deployed, it seems fine" doesn't scale.
- **Canary analysis with too few metrics.** Error rate alone misses many regressions.
- **Manual canary that's "always 100%".** Defeats the purpose.

## Common pitfalls

- **Metrics not stable enough for auto-analysis.** Test the analysis offline before trusting it.
- **Auto-rollback flapping.** Spurious metric noise causes rollback / re-deploy loop. Tune thresholds.
- **Flags + code paths drifting.** Both branches need testing; many teams test only the new one.
- **Flag service down → app fails open or fails closed?** Both have consequences. Decide explicitly.
- **Per-user flags evaluating in hot path.** Latency added per request. Cache flag evaluations.

## The org maturity ladder

Where teams typically are:

1. **Manual deploys, no canary.** "Click deploy on Friday at 11 AM, watch the dashboards." Most starting orgs.
2. **CI/CD with rolling, manual rollback.** GitHub Actions deploys; humans monitor.
3. **Continuous Delivery + feature flags.** Decouple deploy from release; flag everything risky.
4. **Continuous Deployment + canary.** Automation deploys; humans observe.
5. **Progressive delivery + flags everywhere.** Auto-rollback; per-user staged releases; experiments are routine.

Each step takes months. Don't skip ahead before the foundation is solid.

## Summary

| Concept | One-line |
|---|---|
| Deploy ≠ release | Code can be in prod, inert, until enabled. |
| Progressive delivery | Canary + automated metric analysis + auto-rollback. |
| Feature flag | Runtime control over which users see a feature. |
| Both together | Ship daily with safety; release gradually per user. |
| Tooling | Argo Rollouts / Flagger + LaunchDarkly / Unleash / OpenFeature. |

The mature setup: code deploys constantly; features release deliberately; metrics decide both.

Next: [Chapter 7 — Deployment and DNS](../07_Deployment_and_DNS/01-domain-and-dns.md).
