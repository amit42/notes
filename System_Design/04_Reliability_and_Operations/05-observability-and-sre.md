# 4.5 — Observability and SRE Practice

> "If you can't measure it, you can't manage it." Observability is the discipline of making a system's internal state visible from outside. SRE — Site Reliability Engineering — is the broader practice that turns observability into reliability outcomes. This chapter covers the four golden signals, SLO-driven engineering, the difference between monitoring and observability, and postmortem culture.

## The three pillars of observability

Modern monitoring rests on three data types:

1. **Metrics** — numeric time-series. Cheap; aggregate-friendly. CPU usage, request rate, latency p99.
2. **Logs** — discrete timestamped events. Detailed; expensive to store; great for forensic analysis.
3. **Traces** — sequences of timed spans across services. Show how a single request flowed through the system.

You need all three. Metrics tell you *something is wrong*. Logs tell you *what happened*. Traces tell you *where in the system it happened*.

A fourth is sometimes added: **events / annotations** — deploys, config changes, incidents, marked on the timeline for context.

## Monitoring vs observability

Subtle but important distinction:

- **Monitoring**: known-unknowns. Pre-defined dashboards, alerts, metrics for "things we already know to watch."
- **Observability**: unknown-unknowns. Can you investigate a novel failure without re-instrumenting and re-deploying?

A monitored system has dashboards for the issues you anticipated. An observable system lets you ad-hoc query state to debug issues you didn't anticipate. Both matter; observability subsumes monitoring.

The practical difference: observability requires **high-cardinality** data (dimension on user_id, endpoint, region, etc.) — which metrics systems often can't handle well, but logs and structured events can.

## The four golden signals

From Google's SRE book — for any user-facing service, monitor four things:

1. **Traffic** — rate of work (requests/sec, queries/sec).
2. **Errors** — rate of failed requests (5xx, exceptions).
3. **Latency** — distribution of request times (p50, p99, p99.9).
4. **Saturation** — how full the system is (CPU, memory, queue depth, connection pool usage).

These four cover most issues. A spike in errors → a bug. A latency climb without traffic change → a downstream issue. Saturation rising → capacity problem.

## The RED method (for services)

A common variant for service-level monitoring:

- **R**ate — requests per second.
- **E**rrors — errors per second.
- **D**uration — latency distribution.

Simple, comprehensive for most APIs.

## The USE method (for resources)

For machines and resources:

- **U**tilisation — % busy.
- **S**aturation — extra work queued.
- **E**rrors — resource-level errors.

Used for diagnosing infrastructure issues.

## Metrics: what to collect

For each service:

- Request rate, error rate, latency (RED).
- CPU, memory, disk, network per node.
- Queue depths, thread pool occupancy.
- DB connection pool occupancy.
- Cache hit rate.
- GC pause count and duration (for managed runtimes).
- Circuit-breaker state changes.

Per request:

- Endpoint (`/api/v1/users`).
- HTTP status.
- User ID (sometimes; cardinality risk).
- Region / AZ.
- Cache hit/miss.
- Downstream calls and their latencies.

## Cardinality and cost

**High-cardinality** dimensions blow up metric storage. A metric with `user_id` as a label could have millions of distinct time series — many TS databases can't handle that.

Strategies:

- Keep metrics low-cardinality (region, endpoint, status code, NOT user_id).
- Use logs / traces for high-cardinality investigation (you can query log records by user_id).
- Or use a modern observability database (Honeycomb, Datadog APM, ClickHouse) that handles high cardinality natively.

A rule of thumb: a Prometheus deployment chokes around ~10 million active time series. Plan dimensions accordingly.

## Logs: what to log

- **Request logs** — one per request, with key fields.
- **Application events** — significant state transitions.
- **Errors** with full context (stack trace, request ID, user ID if relevant).
- **External calls** — what was sent, what was received, how long.
- **Audit events** for security-relevant actions.

Don't log:
- Every line of normal flow.
- PII / secrets (passwords, full credit cards, full tokens).
- High-frequency repetitive events (DEBUG floods).

Structured logging (JSON, key-value) > free-text — searchable, parseable, machine-queryable.

## Tracing — connecting the dots

A distributed trace shows a single request's path through services:

```
Request /checkout (trace_id=abc):
  ├── api-gateway: 5 ms
  ├── auth-service: 12 ms
  ├── cart-service: 18 ms
  │    └── product-db: 8 ms
  ├── inventory-service: 80 ms  ← spent here
  │    └── inventory-db: 65 ms  ← actually here
  ├── payment-service: 200 ms
  │    └── stripe-api: 180 ms   ← actually here
  └── total: 320 ms
```

Each span has a trace_id (the whole journey), a span_id (this hop), a parent_span_id (who called me), and timing. Spans are stitched together by an APM tool.

Tools: Jaeger, Zipkin, Datadog APM, Honeycomb, New Relic. OpenTelemetry is the open-standard collection layer.

**Sampling**: capturing every trace is too expensive. Sample 1-5% of traces; sample 100% of errors. Trace head-based sampling (decide at request start) is fast; tail-based (decide after the trace completes) is more accurate but harder to implement.

## Alerting — the noise problem

Bad alerting:
- Pages on every metric anomaly.
- 100 alerts/day; humans tune them out.
- "Alert that fires at 2 AM but is benign" — the on-call ignores it; misses the real one.

Good alerting:
- **Alert on symptoms users experience**, not causes.
  - Page on "5% of users seeing 5xx," not "CPU is at 80%."
- **Alert on SLO budget burn rate**, not raw metrics.
- **Tiered alerts**: pager (wake the human) vs ticket (investigate Monday) vs metric (look on dashboards).
- **Every alert has a runbook**. If you can't write a runbook, you don't understand the alert.

## SLIs, SLOs, and SLAs

A common framework for what "reliable" means quantitatively:

- **SLI (Service Level Indicator)**: a measurement of behaviour. "Fraction of requests that complete in <200ms."
- **SLO (Service Level Objective)**: a target for SLIs. "99% of requests in <200ms over 30 days."
- **SLA (Service Level Agreement)**: a contractual / external promise to customers, usually weaker than SLO ("99.5% uptime per month, refund if not").

**SLOs are internal; SLAs are external.** SLA breaches cost money; SLO breaches signal you should slow down feature work.

## Error budgets

The cleverness of SLOs: if your SLO is 99.9% availability, your **error budget** is 0.1% — about 43 minutes/month.

- Use the budget on deploys, experiments, risk.
- When the budget's exhausted, freeze risky changes; focus on reliability.
- When you have lots of budget left, you can take more risk.

This frames the tension between reliability and feature work as a budget, not a fight. Both sides know the rules.

## The four golden signals → SLOs

For each user-facing endpoint, define:

- **Availability SLO**: 99.9% of requests succeed (HTTP 2xx-4xx; not 5xx).
- **Latency SLO**: 99% of requests complete in <300 ms.
- (Optional) **Quality SLO**: 99.5% of search responses are relevant.

The SLO **defines what "working" means**. Everything in monitoring funnels back to "are we hitting the SLO?"

## Postmortems

After every significant incident:

1. Write a **blameless postmortem**. Document timeline, impact, root cause, action items.
2. Share widely — postmortems are educational for the whole org.
3. **Track action items** to completion. A postmortem that doesn't lead to fixes is theatre.
4. Re-read postmortems quarterly to find patterns.

Blameless ≠ no accountability. It means: focus on **the system that allowed the failure**, not the human who pressed the button. People will share information openly if they're not punished for honesty.

Good postmortems answer:

- What was the impact (users / time / dollars)?
- What was the timeline?
- What went well (we caught it fast, the rollback worked).
- What went poorly (alert was noisy, rollback took 30 min).
- What can we prevent / detect faster / mitigate faster?

## Dashboards that matter

The on-call should be able to glance at a dashboard during an incident and answer: "is the system healthy? what's degraded?"

Layout:

- **Top: golden signals** — overall RPS, error rate, p99 latency, saturation.
- **Middle: per-service rows** — same four signals per service.
- **Bottom: dependency map** — DB, cache, queue health.

A dashboard with 50 panels is unread; a dashboard with 8 well-chosen panels is the on-call's lifeline.

## Common pitfalls

- **Monitoring without alerts.** "We knew about it" but didn't get paged.
- **Alerts without runbooks.** On-call wakes up to an alert with no guidance.
- **Logging too much.** $$ on storage; needle-in-haystack at debug time.
- **Logging too little.** Can't reconstruct what happened.
- **Tracking averages only.** Tails kill you; track percentiles.
- **No request ID in logs.** Can't correlate logs from different services for one request.
- **Custom monitoring stack.** Building Prometheus / Datadog yourself is a project.
- **Postmortems become CYA exercises.** Blame creeps in; people stop being honest.
- **SLOs that don't match user pain.** "99% of requests succeed" includes a slow-but-OK p99; users churn.

## Real-world tools

| Need | Default |
|---|---|
| Metrics | Prometheus + Grafana (self-host); Datadog / Cloud monitoring (managed) |
| Logs | ELK / OpenSearch (self-host); Loki, Datadog, Splunk (managed) |
| Tracing | Jaeger, Tempo (self-host); Honeycomb, Datadog APM (managed) |
| Unified | Datadog, New Relic, Honeycomb, Grafana Cloud |
| Open standard | OpenTelemetry (collection layer); pluggable backend |
| Alerting | PagerDuty, Opsgenie |
| Incident management | PagerDuty, FireHydrant, incident.io |

**Default**: OpenTelemetry for collection; Datadog or Grafana stack for backend; PagerDuty for paging.

## SRE practices to adopt

The Google SRE book recommends:

1. **Embrace risk**: 100% uptime is the wrong goal; an error budget aligns with reality.
2. **Define SLOs explicitly**: per service.
3. **Eliminate toil**: automate repetitive operational work.
4. **Monitor with golden signals**: avoid alert sprawl.
5. **Practice incident response**: drills, runbooks, on-call rotations.
6. **Postmortem culture**: blameless, action-oriented.
7. **Release engineering as a discipline**: canary, feature flags, instrumented rollouts.
8. **Capacity planning**: predict; pre-provision.

Even a small team can adopt 80% of this with low overhead, and reap most of the benefit.

## Summary

| Practice | Default |
|---|---|
| Pillars | Metrics + logs + traces |
| Golden signals | Rate, errors, latency, saturation |
| Alert on | User-visible symptoms; SLO burn |
| Latency | Track percentiles, not averages |
| Tracing | Sample 1-5% normal + 100% errors |
| Runbooks | One per alert |
| SLO | 99-99.9% for most consumer products |
| Error budget | Use for risk; freeze on burn |
| Postmortems | Blameless; track action items |

Observability + SRE is the difference between "we hope it works" and "we know it does, and when it doesn't, we know within seconds." It's also the framework for **arguing back** when feature pressure threatens reliability: SLOs and budgets turn debate into math.

That ends Chapter 4. Next: Chapter 5 — the case studies you'll actually be asked about.
