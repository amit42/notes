# 3.3 — Pods and ReplicaSets

> A **Pod** is the smallest deployable unit in Kubernetes — one or more containers that share network and storage, scheduled together on a single node. A **ReplicaSet** ensures N pods of a given spec are always running. You'll rarely write either directly: Deployments (next chapter) own ReplicaSets, which own Pods. But understanding what's under the hood matters when debugging.

## What a Pod is

A Pod groups containers that **must live together**. They share:

- **Network namespace** — same IP, same port space. `localhost` inside one container reaches the others.
- **IPC namespace** — POSIX shared memory works between them.
- **Volume mounts** — both can mount the same volume.

They do *not* share:

- Filesystem (each container has its own).
- PID namespace by default (each sees only its own processes).

Most Pods have **one container**. Multi-container Pods are for sidecar patterns where the containers are intrinsically coupled.

### Minimal Pod manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello
  labels:
    app: hello
spec:
  containers:
  - name: web
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 500m
        memory: 256Mi
```

`apply` it and you get a Pod scheduled on some node, with nginx running. Done.

But: when this Pod dies, it stays dead. That's why you don't write Pods directly — you let controllers (ReplicaSet, Deployment) own them.

## Pod lifecycle

```
   Pending  ──▶ scheduled to a node  ──▶  Pulling image  ──▶  Running
                                                                  │
                                                                  ▼
                                                            Succeeded / Failed
                                                                  │
                                                                  ▼
                                                              Terminated
```

- **Pending** — created in etcd; not yet scheduled or image not yet pulled.
- **Running** — at least one container is running.
- **Succeeded** — all containers exited 0 (Job patterns).
- **Failed** — at least one container exited non-zero.
- **Unknown** — kubelet can't be reached.

You'll see these in `kubectl get pods`.

## Multi-container Pods and sidecar patterns

Common sidecar use cases:

### Logging sidecar

Main app writes logs to a file; sidecar tails the file and ships logs elsewhere.

```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    volumeMounts:
    - name: logs
      mountPath: /var/log
  - name: log-shipper
    image: fluent/fluent-bit
    volumeMounts:
    - name: logs
      mountPath: /var/log
      readOnly: true
  volumes:
  - name: logs
    emptyDir: {}
```

### Proxy / service mesh sidecar

A sidecar (Envoy in Istio, linkerd-proxy in Linkerd) handles all in/out network traffic for the app — mTLS, retries, metrics, circuit breakers. Set transparently by an admission controller.

### Init container

A container that runs *before* the main containers and must complete successfully. Use for migrations, waiting for dependencies, downloading config.

```yaml
spec:
  initContainers:
  - name: wait-for-db
    image: busybox
    command: ['sh', '-c', 'until nslookup db; do sleep 1; done']
  containers:
  - name: app
    image: myapp:v1
```

App container doesn't start until init containers succeed.

## Pod-level configuration

A Pod spec has many knobs. The important ones:

### Resource requests and limits

```yaml
resources:
  requests:
    cpu: 100m          # 0.1 CPU
    memory: 128Mi
  limits:
    cpu: 500m          # 0.5 CPU
    memory: 256Mi
```

- **Requests** are what the scheduler reserves. Total requests on a node ≤ node capacity.
- **Limits** are runtime caps. Exceeding memory limit → OOMKilled. Exceeding CPU limit → throttled.

**Set both, always.** Without requests, scheduling is chaos. Without limits, one Pod takes over.

Best practice: requests = expected steady-state usage; limits = 2-3x requests to absorb spikes.

### Liveness, readiness, startup probes

Three different questions:

```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    startupProbe:                # is the app started?
      httpGet:
        path: /healthz
        port: 8080
      failureThreshold: 30
      periodSeconds: 10          # gives 5 min for startup
    livenessProbe:               # is the app alive?
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
    readinessProbe:              # is the app ready for traffic?
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 5
```

- **livenessProbe.** Fails → kubelet restarts the container. Use for "deadlocked process" detection. **Don't use a heavy endpoint or external deps in liveness** — you'll cause restart cascades.
- **readinessProbe.** Fails → Pod removed from Service endpoints. Use for "not ready for traffic" (warming caches, waiting for downstream). Doesn't restart the Pod.
- **startupProbe.** For slow-starting apps. Until it succeeds, liveness/readiness don't run. Without it, a slow-starting app gets killed before it can finish startup.

The classic mistake: only setting liveness, pointing at a path that fails when the DB is slow. Result: every node restarting Pods during a DB hiccup. Use readiness for downstream, liveness only for "this container is wedged."

### Termination behavior

When a Pod is being shut down:

1. Pod is marked Terminating; removed from Service endpoints.
2. SIGTERM sent to PID 1.
3. K8s waits `terminationGracePeriodSeconds` (default 30s).
4. If still running, SIGKILL.

For graceful shutdown:

- Trap SIGTERM in the app; finish in-flight requests; exit.
- Set `terminationGracePeriodSeconds` to your typical request length + buffer.
- For really slow shutdown, use a `preStop` hook (sleep before SIGTERM to give load balancers time to drain).

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sleep", "10"]
```

### Security context

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
  containers:
  - name: app
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```

Mirror the container-runtime security hygiene from chapter 2.7.

### Node selection

```yaml
spec:
  nodeSelector:
    workload: api                # only nodes labeled this way
  
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: api
        topologyKey: kubernetes.io/hostname   # don't put two on same node
  
  tolerations:
  - key: workload
    operator: Equal
    value: spot
    effect: NoSchedule
```

- **nodeSelector / affinity:** "I want this Pod on certain nodes."
- **podAntiAffinity:** "Spread replicas across nodes / AZs."
- **Tolerations:** "I'm willing to run on tainted nodes" (e.g., spot instances tainted to keep regular workloads off).

Pod anti-affinity across AZs is the typical way to ensure a service survives an AZ failure.

## ReplicaSets

A ReplicaSet ensures a target number of Pods matching a label selector are running.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: api
spec:
  replicas: 3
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
        image: myreg/api:v1
```

Apply it: K8s creates 3 Pods matching the template, labeled `app=api`. Kill one — the ReplicaSet creates a replacement. Change `replicas: 5` — two more appear.

In practice, **you never write a ReplicaSet directly.** Deployments manage them for you (and add rolling updates on top). The reason to know about ReplicaSets:

- Debugging: `kubectl get rs` shows the current replicas; new ones are created during a Deployment update.
- Adoption: the ReplicaSet "adopts" any Pod matching its selector — if you have stale Pods with matching labels, weird things happen.

## Labels and selectors

The K8s "loose coupling" mechanism. Almost everything works by labels.

```yaml
metadata:
  labels:
    app: api
    tier: backend
    env: prod
    version: v1.2.3
```

A Service or ReplicaSet selects by label. Conventions (from K8s docs):

- `app.kubernetes.io/name` — application name.
- `app.kubernetes.io/instance` — instance id (helm release name).
- `app.kubernetes.io/version` — version of the app.
- `app.kubernetes.io/component` — what part of the app.
- `app.kubernetes.io/part-of` — bigger app this belongs to.

These conventions help observability and management tools. Adopt them.

## Annotations

Like labels but **not for selection** — for metadata that tools (and humans) read.

```yaml
metadata:
  annotations:
    deployment.kubernetes.io/revision: "5"
    kubectl.kubernetes.io/last-applied-configuration: ...
    fluxcd.io/automated: "true"
    sidecar.istio.io/inject: "true"
```

Service meshes, controllers, GitOps tools store config in annotations.

## Naked Pods: when (if ever)

You'd write a Pod directly only for:

- **Quick interactive debugging** — `kubectl run -it --rm debug --image=busybox -- sh`.
- **A truly one-shot Job** — but use a Job resource for that.

In production manifests, never write `kind: Pod`. Use Deployments (long-running), StatefulSets (stateful), Jobs (run-to-completion), CronJobs (scheduled), DaemonSets (one per node).

## Common pitfalls

- **No resource requests/limits.** Scheduling chaos, OOMKills, throttling, noisy neighbors.
- **Heavy liveness probes.** Probe failures cause restart cascades. Use readiness for external deps; liveness only for "process is wedged."
- **No graceful shutdown.** SIGKILL drops in-flight requests; users see errors during deploys.
- **`kubectl delete pod` and waiting.** A controller recreates it; you can't kill a managed Pod permanently.
- **Single-replica Deployments in prod.** A node restart kills your service.
- **No anti-affinity across AZs.** Three replicas, all on nodes in one AZ — an AZ failure takes you down.
- **Putting unrelated containers in one Pod.** They must scale together; they share network and lifecycle. If they're not coupled, use separate Pods + Services.

## Summary

| Concept | One-line |
|---|---|
| Pod | One or more containers sharing network + storage, scheduled together. |
| Multi-container Pod | For tightly coupled processes (sidecars, init containers). |
| Resource requests/limits | Set both. Requests for scheduling, limits for runtime. |
| Liveness | Restart on failure. Lightweight check. |
| Readiness | Pull from Service on failure. For "not ready for traffic." |
| Startup | For slow-starting apps. |
| ReplicaSet | Maintains N matching Pods. You never write directly. |
| Labels | The K8s coupling mechanism. |
| Annotations | Metadata for tools, not selection. |

Next: [3.4 Deployments and Rolling Updates](./04-deployments.md).
