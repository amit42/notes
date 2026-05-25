# 4.3 — Monitoring and Alerting

> Production Kubernetes without monitoring is blindfolded. You need metrics (Prometheus), logs (Loki / ELK), and traces (Jaeger / Tempo). On top, alerting that **wakes you when something's user-facing-broken** and stays silent when it isn't. This is the single most leverage area for operational maturity.

## The three pillars

| Pillar | Question it answers | Tool |
|---|---|---|
| **Metrics** | "What's the system doing now?" | Prometheus, Datadog, CloudWatch |
| **Logs** | "What did this specific request do?" | Loki, ELK, Splunk, Datadog |
| **Traces** | "How does this request flow through services?" | Jaeger, Tempo, Datadog APM |

These complement. You start with a metric ("error rate is up"), drill to logs ("which requests are failing?"), then to traces ("the failure is in the payment service's downstream"). Most modern observability tools blur these together.

## Metrics: Prometheus + Grafana

The dominant open stack.

### How Prometheus works

```
   ┌──────────┐         ┌──────────────┐
   │  Pod    │ exposes  │  /metrics   │  HTTP endpoint, plain text
   │  app    │ ───────▶ │  endpoint    │
   └──────────┘         └──────┬───────┘
                               │ Prometheus scrapes every 15-30s
                               ▼
                        ┌──────────────┐
                        │  Prometheus  │  pull-based; stores time series
                        │   server     │
                        └──────┬───────┘
                               │
                ┌──────────────┴──────────────┐
                ▼                             ▼
         ┌──────────┐               ┌──────────────┐
         │ Grafana  │               │ Alertmanager │
         │ (dashbd) │               │  (alerts)    │
         └──────────┘               └──────────────┘
```

Apps expose `/metrics` via a Prometheus client library (Micrometer for Java, `prometheus_client` for Python, etc.). Prometheus pulls. Pull (vs push) means failed scrapes are visible, and you don't need a central push gateway.

### The Four Golden Signals (Google SRE book)

Always measure these for any user-facing service:

1. **Latency** — how long requests take.
2. **Traffic** — requests/second.
3. **Errors** — error rate (5xx, business errors).
4. **Saturation** — how full the system is (CPU, memory, queue depth).

If you alert on these four, you'll catch most user-visible problems.

### RED method (per service)

For request-driven services:
- **R**ate — requests per second.
- **E**rrors — error rate.
- **D**uration — request latency.

```promql
# Rate
sum(rate(http_requests_total[1m])) by (service)

# Error rate
sum(rate(http_requests_total{status=~"5.."}[1m])) by (service)
/ sum(rate(http_requests_total[1m])) by (service)

# P95 latency
histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))
```

### USE method (per resource)

For infrastructure resources:
- **U**tilization — % busy.
- **S**aturation — degree of overload (queue depth).
- **E**rrors — error events.

CPUs, disks, network — apply USE.

### Metric types

Prometheus has four:

| Type | Use for |
|---|---|
| **Counter** | Monotonically increasing (requests, errors, bytes). Query with `rate()`. |
| **Gauge** | Up and down (memory used, queue depth, temperature). |
| **Histogram** | Distribution of observations (latency, response size). Generates buckets. |
| **Summary** | Same idea as histogram but with pre-computed quantiles. Less flexible; prefer histogram. |

### Instrumentation example (Java with Micrometer)

```java
@Component
public class OrderController {
    private final MeterRegistry registry;
    private final Counter ordersPlaced;
    private final Timer orderLatency;
    
    public OrderController(MeterRegistry registry) {
        this.registry = registry;
        this.ordersPlaced = registry.counter("orders_placed_total");
        this.orderLatency = registry.timer("orders_latency_seconds");
    }
    
    @PostMapping("/orders")
    public Order place(@RequestBody Order req) {
        return orderLatency.record(() -> {
            ordersPlaced.increment();
            return processOrder(req);
        });
    }
}
```

Micrometer adapts to Prometheus, StatsD, CloudWatch, Datadog — write once, ship to any backend.

### Labels — power and danger

```promql
http_requests_total{service="web", method="POST", status="200"}
```

Labels are key-value tags on metrics. Powerful for slicing. Dangerous if you put high-cardinality values in them.

**Anti-pattern**: putting user ID, request ID, or trace ID as a label. Each unique value creates a new time series. Prometheus chokes; storage explodes.

**Pattern**: low-cardinality labels (service, region, environment, route, status code). For high-cardinality data, use logs/traces.

## Logs: structured and centralized

Two key disciplines:

### 1. Structured logging

Don't write:
```
INFO 2026-05-24 12:34:56 Order placed for user 42 amount 99.99
```

Write:
```json
{
  "level": "INFO",
  "ts": "2026-05-24T12:34:56Z",
  "msg": "order placed",
  "user_id": 42,
  "amount": 99.99,
  "order_id": "abc123"
}
```

JSON lets you query: "all logs for user 42," "all orders > $1000." Plain text needs regex.

For Java: Logback or Log4j2 with a JSON encoder (e.g., `logback-jackson-json`).

### 2. Centralize

Don't `kubectl logs` to a single pod. With autoscaling, that pod might be gone tomorrow. Ship logs to a central store:

- **Loki + Grafana** — like Prometheus but for logs. Indexes only labels; logs themselves are compressed bulk. Cheap.
- **ELK (Elasticsearch / Logstash / Kibana)** — heavyweight, full-text indexing. Powerful but expensive.
- **Datadog, Splunk, etc.** — managed, expensive.
- **Cloud-native** — CloudWatch (AWS), Cloud Logging (GCP), Log Analytics (Azure).

Pattern: a log forwarder (Fluentd, Fluent Bit, Vector, Promtail) runs as a DaemonSet on every node, tailing pod logs and shipping to the central store.

### Log levels — discipline

| Level | Use for |
|---|---|
| `ERROR` | Something failed; needs investigation. Alarmable. |
| `WARN` | Something unusual but handled. Watch. |
| `INFO` | Significant events (request received, batch completed). |
| `DEBUG` | Detail for development; off in production. |
| `TRACE` | Verbose; rarely emitted. |

Common mistake: too much at INFO. Logs are expensive at scale. Be selective.

## Traces: distributed request flow

A trace follows a single request as it flows through your services.

```
Request → API Gateway → Auth Service → Order Service → Payment → Email
   100ms      5ms          10ms           30ms           50ms      5ms

trace:    [============================ 100ms =============================]
gateway:  [===========================================================]
auth:        [===========]
order:                      [============]
payment:                                  [==================]
email:                                                       [====]
```

Each step is a **span**. Spans nest hierarchically. A trace is a tree of spans.

### Why it matters

For a slow request, traces show **where** the time went. Was it the DB? A downstream service? Network? Without traces, you guess from logs.

For an error, traces show the **full causal chain** — the upstream service that triggered the downstream failure.

### Instrumentation

The standard: **OpenTelemetry (OTel)**. A vendor-neutral SDK that emits traces, metrics, and logs. Most backends accept OTel data.

In a Spring Boot app:
```xml
<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-spring-boot-starter</artifactId>
</dependency>
```

Or auto-instrument via the Java OTel agent:
```bash
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.traces.exporter=otlp \
     -Dotel.exporter.otlp.endpoint=http://otel-collector:4318 \
     -jar myapp.jar
```

Zero code changes; emits traces for HTTP, JDBC, Kafka, etc.

### Sampling

Tracing every request is expensive. Sample:

- **Head sampling**: decide at start, sample N% of all traces.
- **Tail sampling**: decide at end, prefer error / slow traces.

Tail sampling is more useful operationally — the 99% of normal traces don't help; the 1% of slow ones are what you need.

## Alerting

The hard part of monitoring isn't collecting data — it's alerting effectively.

### What to alert on

Alert on **symptoms**, not causes. The user doesn't care that disk is 90% full; they care that the site is slow.

Good alerts:
- "P95 latency for `/checkout` > 2s for 5 minutes."
- "Error rate > 5% for 2 minutes."
- "0 successful health checks in the last 10 minutes."

Bad alerts:
- "CPU > 80%." (User impact? Unknown.)
- "Disk > 80%." (Maybe a problem, maybe not.)
- "Pod restarted." (Routine; only if rate is high.)

### SLOs and error budgets

Service Level Objectives — quantified reliability targets.

- **SLI** (indicator): "the fraction of `/checkout` requests succeeding within 1s."
- **SLO** (objective): "99.5% of `/checkout` requests succeed within 1s, measured over 30 days."
- **Error budget**: 100% - 99.5% = 0.5% allowed badness over the window.

Alert when you're **burning the error budget too fast** — not when there's a single bad data point. This is "multi-window, multi-burn-rate alerting" from the Google SRE workbook.

Example burn-rate alert:
- 14.4× budget burn for 5 minutes (would exhaust 30-day budget in 2 days) → page now.
- 6× burn for 1 hour → page if sustained.
- 1× burn for a day → ticket.

### Page vs ticket vs nothing

| Severity | Response |
|---|---|
| **Page** | User-impacting now. Wake someone. |
| **Ticket** | Will be user-impacting eventually. Fix during business hours. |
| **Email / nothing** | Informational. Read if curious. |

Cardinal rule: **every page should be actionable and user-impacting**. If not, suppress or downgrade. Alert fatigue is the #1 cause of missed real alerts.

### Runbooks

Every alert should have a **runbook**: a doc explaining what the alert means and the first 3-5 things to check. Linked from the alert itself.

Without runbooks, the on-call engineer wastes the first 20 minutes Googling. With them, they're triaging immediately.

## Alertmanager and routing

Prometheus's Alertmanager handles:

- **Deduplication**: many alerts about the same thing → one notification.
- **Grouping**: 50 pods failing the same way → one alert.
- **Routing**: route by severity/team to PagerDuty / Slack / email.
- **Silencing**: ack alerts during maintenance.
- **Inhibition**: if "node down" fires, suppress all "pod on that node failed" alerts.

```yaml
route:
  receiver: 'default'
  group_by: ['alertname', 'cluster']
  routes:
  - match: { severity: critical }
    receiver: 'pagerduty'
  - match: { severity: warning }
    receiver: 'slack-alerts'
receivers:
- name: 'pagerduty'
  pagerduty_configs:
  - service_key: '...'
- name: 'slack-alerts'
  slack_configs:
  - api_url: '...'
    channel: '#alerts'
```

## Dashboards

Two kinds:

### 1. Service health dashboards

One per service. Show RED metrics (rate, errors, duration). Show resource saturation. Top of dashboard = current state; below = recent trends.

### 2. Overview / business dashboards

Cross-cutting business metrics: orders/min, signups/hr, payment processing rate. The signal for "is something product-bad?" — independent of any specific service.

**Tip**: every alert should have a "go to dashboard" link in its notification. When paged, you should land on a dashboard that shows the problem visually.

## Kubernetes-specific monitoring

Beyond service metrics, monitor the cluster itself:

| Metric | Why |
|---|---|
| Pod restart count | A spike means something's crashing. |
| Pod CPU/memory utilization | Capacity planning + HPA debugging. |
| Pending pod count | Cluster autoscaler not keeping up. |
| Node not-ready count | Hardware / kubelet trouble. |
| etcd latency | etcd is the cluster's source of truth; latency = cluster slow. |
| API server latency | Many control-plane operations depend on it. |
| Image pull failures | Often DNS or registry issues. |

The Kubernetes community publishes [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts) — Helm chart that installs Prometheus, Alertmanager, Grafana, default rules, default dashboards. Strong default starting point.

## Common pitfalls

1. **Alerting on causes instead of symptoms** — endless noise; misses real problems.
2. **No structured logs** — debugging becomes regex archaeology.
3. **High-cardinality labels** — Prometheus memory blows up.
4. **No tracing** — distributed problems take 10× longer to debug.
5. **Per-team siloed observability** — when a problem crosses teams, no one has the full picture. Unify the stack.
6. **Storing logs at INFO forever** — pay for noise. Tier storage; reduce retention for low-severity.
7. **Dashboards no one looks at** — review and prune quarterly.

## Summary

| Layer | Tool | Discipline |
|---|---|---|
| Metrics | Prometheus | RED method per service, USE per resource |
| Logs | Loki / ELK | Structured (JSON); centralized; tiered retention |
| Traces | OpenTelemetry + Jaeger/Tempo | Auto-instrument; tail sample |
| Alerts | Alertmanager | Symptoms not causes; SLO burn rates; pages must be actionable |
| Dashboards | Grafana | Service health + business overview; linked from alerts |

Next: debugging and disaster recovery.
