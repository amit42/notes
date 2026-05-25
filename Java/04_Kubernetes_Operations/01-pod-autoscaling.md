# 4.1 — Pod Autoscaling (HPA)

> The **Horizontal Pod Autoscaler** automatically scales the number of pod replicas based on observed metrics. Define what "load" means (CPU, memory, custom metrics); set a target; the HPA controller adjusts replica count to keep the metric at target. This is *the* foundation of elastic Kubernetes services.

## What autoscaling solves

Without it, you have two bad options:
- **Provision for peak**: enough pods to handle worst-case traffic. Most of the time, you waste compute.
- **Provision for average**: cheap most of the time; falls over during spikes.

Autoscaling adapts: more replicas under load, fewer when idle. You pay for what you need.

## Three autoscalers, three concerns

Kubernetes has **three** autoscalers, often confused:

| Autoscaler | What it scales | When you use |
|---|---|---|
| **HPA** — Horizontal Pod Autoscaler | Number of pod replicas | The default. Pods are stateless or load-balanced. |
| **VPA** — Vertical Pod Autoscaler | Pod's CPU/memory **requests** | Stateful workloads that can't be replicated easily. Rare. |
| **Cluster Autoscaler** | Number of nodes | Always — runs alongside HPA. (Next chapter.) |

HPA scales **out**; VPA scales **up**; cluster autoscaler scales the underlying infra. They cooperate.

## How HPA works

A controller running in `kube-system` periodically (every 15s by default):

1. Reads metrics for the target deployment's pods.
2. Computes desired replica count: `desired = ceil(current * (currentMetric / targetMetric))`.
3. Updates the deployment's `replicas` field.
4. Kubernetes' deployment controller spins pods up or down to match.

The math, concretely: you have 10 pods at 80% CPU; target is 50%. Desired = `ceil(10 * (80/50)) = ceil(16) = 16` pods.

```
   ┌───────────┐         ┌──────────────────┐
   │   HPA     │ reads ▶ │  Metrics Server  │
   └───┬───────┘         └────────┬─────────┘
       │                          ▲
       │ writes                   │ scrapes
       ▼                          │
   ┌──────────────┐         ┌─────┴─────┐
   │  Deployment  │ ──────▶ │  kubelets │
   │  replicas=N  │         └───────────┘
   └──────────────┘
```

## A minimum HPA spec

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
```

What this says:
- Target: the `web` Deployment.
- Keep replica count between 3 and 50.
- Aim for ~60% CPU utilization across pods (relative to their CPU request).

Critical: **the metric is relative to the pod's CPU `request`**, not its limit. You must set CPU requests on your pods or the HPA can't compute utilization.

```yaml
resources:
  requests:
    cpu: 500m       # baseline; HPA uses this
    memory: 512Mi
  limits:
    cpu: 1000m      # ceiling
    memory: 1Gi
```

## Memory-based autoscaling

```yaml
metrics:
- type: Resource
  resource:
    name: memory
    target:
      type: Utilization
      averageUtilization: 70
```

**Caveat**: memory autoscaling is tricky. JVM apps in particular often pre-allocate large heaps and only release reluctantly. Memory might stay at 70% forever regardless of load — scaling on it doesn't track work.

**For JVM apps**: scale on CPU or custom metrics (requests/sec). Memory scaling rarely works as intended.

## Custom metrics

CPU and memory are crude proxies for "load." Better signals: requests/sec, queue length, latency.

```yaml
metrics:
- type: Pods
  pods:
    metric:
      name: http_requests_per_second
    target:
      type: AverageValue
      averageValue: 100      # 100 RPS per pod
```

Or `type: Object` for a metric on something other than the pods (e.g., the request queue depth on a Kafka topic).

To make custom metrics work:
1. **Expose** the metric from your app (Prometheus endpoint).
2. **Install** the Prometheus Adapter or KEDA (more on KEDA below).
3. **Register** the metric in the Kubernetes custom metrics API.

### KEDA — event-driven autoscaling

[KEDA](https://keda.sh) extends Kubernetes with scaling on **external events**: Kafka topic lag, RabbitMQ depth, SQS messages, Prometheus query, cron schedule, etc.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: kafka-consumer-scaler
spec:
  scaleTargetRef:
    name: my-consumer
  minReplicaCount: 0       # KEDA supports scale-to-zero
  maxReplicaCount: 50
  triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka:9092
      consumerGroup: my-group
      topic: my-topic
      lagThreshold: "100"
```

**Big differentiator vs HPA**: KEDA supports **scale to zero**. Pods can disappear entirely when idle and come back when work arrives. HPA's `minReplicas` must be ≥ 1.

Default to HPA; reach for KEDA when:
- You need scale-to-zero.
- You need event-driven (e.g., Kafka lag).
- You need scaling on metrics HPA can't access easily.

## Behavior tuning

By default, HPA can scale aggressively. You usually want to smooth it.

```yaml
behavior:
  scaleUp:
    stabilizationWindowSeconds: 0
    policies:
    - type: Percent
      value: 100             # double pods
      periodSeconds: 60
    - type: Pods
      value: 4
      periodSeconds: 60
    selectPolicy: Max
  scaleDown:
    stabilizationWindowSeconds: 300    # wait 5min of low load
    policies:
    - type: Percent
      value: 10              # remove 10% at a time
      periodSeconds: 60
```

The interview-worthy points:
- **`stabilizationWindowSeconds`** for scale-down — wait this long with low load before actually removing pods. Avoids flapping.
- **Multiple policies** with `selectPolicy: Max` (scale up fast) or `Min` (scale down slow).
- **Scale-up fast, scale-down slow** is a common discipline: respond to load quickly; release resources cautiously.

## Pod readiness, startup, and graceful shutdown

Autoscaling is only as good as your pod lifecycle.

### Readiness probes
A pod isn't in the load balancer pool until its readiness probe passes. Without one:
- New pods take requests before they're warm → request errors.
- Crashing pods keep receiving traffic.

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Startup probes
For slow-starting apps (JVMs warming up the JIT). Without it, kubelet may kill the pod for liveness failure before it's actually broken.

```yaml
startupProbe:
  httpGet: { path: /health/startup, port: 8080 }
  failureThreshold: 30      # up to 30 × 10s = 5 min to start
  periodSeconds: 10
```

### Pre-stop hook + graceful termination
When a pod scales down, Kubernetes sends SIGTERM. Your pod should:
1. Stop accepting new traffic (close ingress).
2. Finish in-flight requests.
3. Exit.

```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 10 && /app/graceful-stop.sh"]
terminationGracePeriodSeconds: 30
```

The `sleep 10` is important: ingress controllers may take seconds to notice the pod is leaving. The sleep gives time for the deregistration to propagate before the app stops accepting requests.

## Common HPA pitfalls

### 1. No CPU request → HPA can't compute utilization

Symptom: HPA reports `<unknown>` for current utilization. Fix: set `resources.requests.cpu`.

### 2. Metric latency vs scaling latency

The metrics-server scrapes every 15s; HPA reacts every 15s; pods take 30s+ to start. From "load spike" to "more pods serving traffic" is **roughly a minute** at best.

For burst loads: pre-scale (cron-based with KEDA), or accept the burst-handling latency.

### 3. Stateful workloads

Don't HPA stateful services blindly. Adding a Postgres replica doesn't help if the database can't shard. HPA fits **stateless, load-balanceable** workloads.

### 4. Cold caches in new pods

A scaled-up pod may have an empty cache. Initial requests are slow; latency spikes during scale-up. Mitigate with **cache warming** before serving traffic (use the startup probe to gate readiness).

### 5. PodDisruptionBudget interactions

When scaling down, K8s may want to evict pods. A `PodDisruptionBudget` (PDB) can block this for safety:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: web }
```

Always set a PDB for production workloads. Otherwise, simultaneous events (HPA scale-down + node drain) can leave you with zero pods.

### 6. Scaling on average vs P95

`averageUtilization: 60` means **average** across pods. If one pod is at 100% and 9 are at 50% (avg 55%), HPA won't scale up — but that one pod's users see bad latency.

Better: scale on **request latency P95** or **request rate** — metrics that correlate with user pain.

## Worked example: web service HPA

Stateless HTTP service, 16-core nodes, target 100 RPS per pod:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 100
  metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: 100
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70   # safety net
  behavior:
    scaleUp:
      policies:
      - type: Percent
        value: 100              # can double
        periodSeconds: 30
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 25
        periodSeconds: 60
```

Notes:
- Two metrics: RPS (primary) + CPU (safety net). HPA picks the higher of the two scaling decisions.
- Scale-up fast (double per 30s); scale-down conservatively (25% per minute, only after 5min of low load).
- `min=3` for HA (survives node loss).
- `max=100` caps blast radius if your custom metric is broken.

## Summary

| Concept | Remember |
|---|---|
| HPA | Scales pod replicas. Always set CPU requests. |
| Metric | Use RPS or latency for HTTP services. CPU is a fallback. |
| Memory autoscaling | Avoid for JVM apps. |
| KEDA | For scale-to-zero and external event sources. |
| Behavior | Scale up fast, scale down slow. Stabilization window prevents flapping. |
| Pod lifecycle | Readiness + startup probes + pre-stop hook are prerequisites. |
| PDB | Always set one. |

Next: cluster autoscaling — the layer below.
