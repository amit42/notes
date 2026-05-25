# 3.4 — Deployments and Rolling Updates

> A **Deployment** is the workhorse abstraction for stateless services in Kubernetes. It manages a ReplicaSet, ensures N replicas, and — crucially — handles **rolling updates**: gradually replacing old Pods with new ones, with zero downtime if you set probes correctly. This is where K8s really shows its value over hand-rolled orchestration.

## Anatomy of a Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels:
    app: api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: myreg/api:v1.2.3
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
```

A Deployment has three layers:

1. **Deployment** — your desired state and update strategy.
2. **ReplicaSet** — manages the actual Pod count for a specific spec/image. A new one is created for each Deployment update.
3. **Pod** — runs the containers.

```
   Deployment "api"
        │
        ├── ReplicaSet "api-abc123" (image v1.2.3)
        │       ├── Pod api-abc123-1
        │       ├── Pod api-abc123-2
        │       └── Pod api-abc123-3
        │
        └── ReplicaSet "api-def456" (image v1.2.4 — old, scaled to 0 after update)
```

After update, the old ReplicaSet stays around (scaled to 0) for rollback history.

## Rolling updates

You change `image: v1.2.3` to `image: v1.2.4` and `kubectl apply`. K8s:

1. Creates a new ReplicaSet with the v1.2.4 spec, target 1 Pod (the `maxSurge`).
2. New Pod starts, passes readiness probe.
3. New Pod added to Service endpoints; old Pod removed.
4. Old ReplicaSet scaled down to 2.
5. New ReplicaSet scaled up to 2; repeat.
6. Eventually: new = 3, old = 0.

```
   t=0:  v1: [P1, P2, P3]               v2: [ ]
   t=1:  v1: [P1, P2, P3]               v2: [P4 (pending → ready)]
   t=2:  v1: [P1, P2]                   v2: [P4]
   t=3:  v1: [P1, P2]                   v2: [P4, P5]
   t=4:  v1: [P1]                       v2: [P4, P5]
   ...
   t=N:  v1: []                         v2: [P4, P5, P6]
```

Throughout, total Pods ≤ `replicas + maxSurge` and ≥ `replicas - maxUnavailable`. Traffic is served continuously by whichever Pods are Ready.

### maxSurge and maxUnavailable

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%         # how many extras during update (over replicas)
    maxUnavailable: 0     # how many can be missing at once
```

- `maxSurge: 25%, maxUnavailable: 25%` (default) — balanced, but transient under-capacity.
- `maxSurge: 1, maxUnavailable: 0` — never under capacity; needs spare scheduling room.
- `maxSurge: 0, maxUnavailable: 1` — never over capacity, allows brief under-capacity.

For prod, `maxSurge ≥ 1, maxUnavailable: 0` keeps you at-or-above target capacity throughout.

### The two strategies

```yaml
strategy:
  type: RollingUpdate    # gradual; default
  # or
  type: Recreate         # kill all old, then create new — downtime
```

- **RollingUpdate** is the default and right for stateless services.
- **Recreate** is for when old and new can't coexist (e.g., schema migrations that change shared resources). Causes downtime; use carefully.

For more sophisticated patterns (blue-green, canary), you'd use a layer above Deployment — chapter 6.4.

## The deploy command

In practice, you do one of:

```bash
# Pure declarative: change the manifest in Git, apply
kubectl apply -f deployment.yaml

# Imperative shortcut for image bump:
kubectl set image deployment/api api=myreg/api:v1.2.4

# Watch the rollout
kubectl rollout status deployment/api

# History
kubectl rollout history deployment/api
kubectl rollout history deployment/api --revision=5

# Roll back
kubectl rollout undo deployment/api
kubectl rollout undo deployment/api --to-revision=3
```

For production, use the GitOps pattern: change the manifest in Git, let ArgoCD / Flux apply it (chapter 6). Avoid imperative `kubectl set image` in prod — there's no Git trail.

## Why readiness probes are essential here

Without a readiness probe, K8s considers a Pod "ready" as soon as the container starts. If your app takes 30s to warm up:

1. New Pod starts. Container running, but app not yet listening.
2. K8s removes an old Pod (replaced it, after all).
3. New Pod added to Service endpoints. Requests sent → fail (app isn't ready).
4. Users see 502s during deploys.

With a readiness probe:

1. New Pod starts. Probe fails — app not ready.
2. Pod NOT added to Service endpoints; old Pod NOT removed.
3. App warms up; probe passes.
4. Pod added to endpoints; old Pod removed.
5. Smooth transition.

**Readiness probes are how zero-downtime deploys happen.** If you skip them, you have orchestration without orchestration's benefit.

## PodDisruptionBudget

What if you have 3 replicas and the cluster needs to drain a node (e.g., node upgrade)? Without protection, K8s might evict 2 of your 3 Pods at once. PDB prevents that:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
```

Or equivalently:

```yaml
spec:
  maxUnavailable: 1
```

During voluntary disruption (node drains, autoscaler removing a node), K8s respects PDB. Set for production services.

## Other workload kinds

Deployment is for stateless. For other patterns:

### StatefulSet

For stateful workloads — databases, Kafka, anything with stable identity and per-replica storage.

- Pods get stable names: `db-0`, `db-1`, `db-2`.
- Each gets its own PersistentVolumeClaim.
- Ordered start/stop (db-0 before db-1).

Use only if you need it. Most apps don't.

### DaemonSet

One Pod per node. For node-level agents (logging shippers, monitoring agents, CNI plugins).

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      containers:
      - name: node-exporter
        image: prom/node-exporter
```

### Job

Run to completion. For batch tasks.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: import
spec:
  template:
    spec:
      containers:
      - name: importer
        image: myreg/importer:v1
        args: ["--input", "s3://bucket/data.csv"]
      restartPolicy: OnFailure
  backoffLimit: 3
```

K8s creates the Pod; when it exits 0, Job is complete. Retries with backoff on failure.

### CronJob

Job, scheduled.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-backup
spec:
  schedule: "0 2 * * *"     # 2 AM daily
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: myreg/backup:v1
          restartPolicy: OnFailure
```

## Picking the right kind

```
   Long-running web service / API   → Deployment
   Stateful database, Kafka         → StatefulSet
   Per-node agent                   → DaemonSet
   One-shot batch task              → Job
   Scheduled batch task             → CronJob
```

## Operating Deployments in production

A few practices:

- **Always set probes.** Readiness at minimum.
- **Always set resource requests AND limits.**
- **Always set replicas ≥ 2.** Single-replica is single-point-of-failure.
- **Spread across AZs with podAntiAffinity.** Or use `topologySpreadConstraints` (newer, cleaner).
- **Set a PodDisruptionBudget.** For voluntary disruptions.
- **maxSurge ≥ 1, maxUnavailable: 0.** Or budget headroom in cluster.
- **Roll out one at a time when in doubt.** `maxSurge: 1, maxUnavailable: 0`.

### topologySpreadConstraints (modern AZ spreading)

```yaml
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: api
```

Cleaner than podAntiAffinity for "spread evenly across zones."

## Observing a rollout

```bash
kubectl rollout status deployment/api --timeout=5m
kubectl get pods -l app=api -w               # watch
kubectl describe deployment api              # events, conditions
```

If something's wrong:

```bash
kubectl rollout pause deployment/api         # halt the rollout
kubectl rollout resume deployment/api        # continue
kubectl rollout undo deployment/api          # revert to previous ReplicaSet
```

The `pause` + `resume` flow is great for canary-like deploys: bump image, pause after a few pods, verify, then resume.

## Common pitfalls

- **No readiness probe → traffic to not-ready Pods during deploy.** Users see errors.
- **Liveness probe failing immediately on new image, killing Pods in a loop.** Wrong path, wrong port, app crash on startup.
- **maxUnavailable: 25%, replicas=2.** During a rollout, 1 Pod is unavailable — you're at 50% capacity. Set 0 or use higher replica count.
- **Forgetting RollingUpdate strategy when changing CMD.** Pods restart in place even if image hasn't changed.
- **`kubectl edit` for image bumps.** Bypasses Git; nobody knows what changed.
- **No PDB on services with replicas > 1.** Node drains kill them all at once.
- **Long startup with no startupProbe.** Liveness kills the Pod before it's ready.

## Summary

| Resource | Use |
|---|---|
| **Deployment** | Stateless services. Most apps. |
| **StatefulSet** | DBs and stateful workloads. |
| **DaemonSet** | One per node (agents). |
| **Job** | Run-to-completion task. |
| **CronJob** | Scheduled job. |

| Concept | One-line |
|---|---|
| Rolling update | Gradual replace, zero downtime if probes set. |
| `maxSurge` / `maxUnavailable` | Throttle the rollout. |
| Readiness probe | Pod gets traffic only when ready. |
| PodDisruptionBudget | Protect from voluntary evictions. |
| `kubectl rollout` | Status, history, undo, pause/resume. |
| AZ spread | `topologySpreadConstraints` or `podAntiAffinity`. |

Next: [3.5 Services and Internal Networking](./05-services-and-networking.md).
