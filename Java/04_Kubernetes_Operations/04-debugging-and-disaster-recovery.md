# 4.4 — Debugging and Disaster Recovery

> When things go wrong (and they will), the operator's job is two-fold: **debug**, get the system healthy again; and **recover**, restore from whatever was lost. This chapter covers the common debugging patterns, the disaster recovery primitives, and how to design clusters that are recoverable rather than re-buildable.

## Debugging Kubernetes — the playbook

### The first 60 seconds

When an alert fires, before deep diving:

1. **Has something just changed?** Check deploy history, config changes, infrastructure changes in the last hour. ~70% of production incidents follow a recent change.
2. **Is it user-impacting?** Check the symptoms dashboard — error rate, latency, traffic.
3. **Is it spreading or localized?** One pod, one service, one zone, or the whole cluster?

### Drilling into a pod

```bash
# What's the pod doing?
kubectl get pod <name> -o wide

# Describe — events, status, recent restarts
kubectl describe pod <name>

# Logs (current + previous)
kubectl logs <name>
kubectl logs <name> --previous       # last terminated container

# Multiple containers
kubectl logs <name> -c <container>

# Shell in
kubectl exec -it <name> -- sh
```

### Drilling into a node

```bash
kubectl get nodes
kubectl describe node <name>           # capacity, allocatable, conditions
kubectl top node                       # current usage
kubectl get pods --field-selector spec.nodeName=<node>
```

`describe node` shows conditions like `MemoryPressure`, `DiskPressure`, `PIDPressure` — kubelet's signals that this node is unhealthy.

### Common pod failures

| Symptom | Likely cause |
|---|---|
| `Pending` indefinitely | No node can fit the pod (resources, taints, affinities). `describe pod` shows scheduler reasoning. |
| `CrashLoopBackOff` | Container crashes on startup. Check `logs --previous`. Often missing env var, bad config, init failure. |
| `ImagePullBackOff` | Image not found / no permission / DNS. Check imagePullSecrets, registry availability. |
| `OOMKilled` | Container exceeded its memory limit. Either raise the limit or fix the leak. |
| `Error` (terminated) | Container exited non-zero. Logs will tell. |
| `Evicted` | Node ran out of resources; kubelet killed lower-priority pods. Set proper `priorityClassName` and resources. |
| `ContainerCreating` for ages | Volume not attaching, image pull slow, network setup stuck. |

### Network debugging

When pods can't reach each other:

```bash
# DNS working?
kubectl exec -it <pod> -- nslookup <service>

# Service has endpoints?
kubectl get endpoints <service>

# Pod-to-pod connectivity
kubectl exec -it <pod-a> -- curl http://<pod-b-ip>:<port>

# NetworkPolicy blocking?
kubectl get networkpolicies -A

# Service mesh in the way? (Istio, Linkerd)
kubectl logs <pod> -c istio-proxy
```

A common gotcha: a pod's `service` has no endpoints because the **label selector doesn't match** any pods. Always verify endpoints exist.

### When everything's broken: `kubectl debug`

For a pod that won't start (no shell to exec into), the **debug** command creates an ephemeral container with debugging tools alongside:

```bash
kubectl debug -it <pod> --image=busybox --target=<container>
```

Or attach an ephemeral container with networking tools:

```bash
kubectl debug -it <node>/<node-name> --image=ubuntu
```

### Cluster-wide health

```bash
# All control plane components OK?
kubectl get componentstatuses

# kubelet on every node?
kubectl get nodes

# Critical pods?
kubectl get pods -n kube-system

# API server response time
time kubectl get nodes
```

Slow API server = control plane degraded. Most operations cascade.

## Diagnosing memory leaks

For Java apps in containers, OOMKills are common. Diagnostic steps:

1. **Heap dump on OOM**:
   ```yaml
   env:
   - name: JAVA_TOOL_OPTIONS
     value: "-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heapdump"
   ```
   Capture the dump to a persistent volume; analyze with VisualVM / Eclipse MAT.

2. **JVM metrics**: Micrometer + JMX exposes heap/non-heap/GC. Watch for steady growth.

3. **Right-size the container limit relative to the heap**:
   - JVM heap should be ~50-70% of the container memory limit.
   - JVM uses non-heap (metaspace, code cache, native memory) — leave room.
   - Use `-XX:+UseContainerSupport` (default in modern JDKs) — JVM respects cgroup limits.

4. **Native leaks**: rare in pure Java; common when using JNI / Netty / off-heap caches. Different tooling (`pmap`, NMT).

## Disaster recovery primitives

### Backups

Three layers to back up:

1. **etcd** — the cluster's source of truth. All Kubernetes objects live here.
2. **Persistent volumes** — stateful data (Postgres data, Redis snapshots, etc.).
3. **Config (as code)** — your Helm charts, manifests, Kustomize bases. Should be in git.

#### etcd backup

```bash
ETCDCTL_API=3 etcdctl snapshot save backup.db \
    --endpoints=https://etcd:2379 \
    --cacert=ca.crt --cert=client.crt --key=client.key
```

Schedule daily (or more often). Test restores quarterly — backups you've never restored are not backups.

In managed K8s (GKE, EKS, AKS), the control plane (including etcd) is managed by the cloud — you don't directly back it up. But you still need application-level backups.

#### Persistent volume backup

Tools:

- **Velero** — popular open-source K8s backup. Backs up resources + PVs (via volume snapshots).
- **Cloud-native** — GCP Backup for GKE, AWS Backup for EKS, Azure Backup.
- **App-level** — `pg_dump` for Postgres, Redis BGSAVE; ship to S3.

A common pattern: Velero for the "snapshot of the cluster" + app-level for high-value data with PITR (Point-In-Time Recovery).

```yaml
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: daily-backup
  namespace: velero
spec:
  schedule: "0 2 * * *"
  template:
    includedNamespaces: ['production']
    storageLocation: s3-backups
    ttl: 720h0m0s   # 30 days retention
```

#### GitOps as recovery

The cleanest pattern: cluster state is in git. If the cluster is destroyed, you:

1. Provision a new cluster (Terraform).
2. Install Argo CD / Flux.
3. Point at your git repo.
4. Argo applies everything; cluster reconciles to git state.

This is much faster than restoring from etcd backup. Combined with PV snapshots for stateful data, you can rebuild from scratch in hours.

### Recovery testing

Backups + manifests are necessary but not sufficient. You need:

- **Recovery runbooks**. Step-by-step. Tested.
- **Recovery drills**. Quarterly: destroy a non-prod cluster, restore from backup, measure time.

Without drills, your "recovery plan" is a fiction.

## Failure modes and design for resilience

### Single zone failure

Most cloud K8s clusters can span zones. **Always do this**:

- Multiple node pools across zones.
- Pod anti-affinity to spread replicas across zones.

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchExpressions:
          - key: app
            operator: In
            values: [web]
        topologyKey: topology.kubernetes.io/zone
```

When one zone fails, the other zones still serve.

### Region failure

Less common but real (AWS us-east-1 outages, Google Cloud incidents). For mission-critical:

- **Multi-region active-active** — hardest, expensive, needs careful data replication.
- **Multi-region active-passive** — easier; one region serves; another is warm.
- **Region failover via DNS** — Route53/Cloud DNS health checks shift traffic.

Most workloads don't need this. The threshold: "does our business literally die in a region outage?" If yes, multi-region. Otherwise, single-region with good cross-zone is enough.

### etcd loss

If etcd is irrecoverable and you don't have a backup: the cluster is gone. **Period**. You rebuild from your IaC + Argo CD git source.

This is why GitOps is the recovery story. Your git repo is your real cluster definition; everything else can be regenerated.

### Storage loss

Volume snapshots are at the cloud provider level. If your whole cloud region disappears, you also need **cross-region backups**:

- Velero with multi-region object storage.
- Database-level replication to a different region.
- Snapshot replication for critical PVs.

## Common disaster scenarios + responses

### Scenario 1: One pod crashlooping

- Check `logs --previous`. Usually a startup failure.
- Did config change? Roll back the deployment.
- Is a dependency down? (DB, cache, downstream service).
- If it's a single pod and others are healthy, restart it: `kubectl delete pod <name>`.

### Scenario 2: Service serving 5xx

- Check error rate per pod — is it all pods or specific ones?
- Is the upstream healthy? (DB, downstream services).
- Was there a recent deploy? Roll back.
- Are downstream dependencies degraded? (DNS issue, network).

### Scenario 3: Cluster autoscaler stuck

- Check autoscaler logs.
- Are pods Pending? Why?
- Is the node pool at max? Bump the max or add another pool.
- Cloud quota? Request more.

### Scenario 4: Whole cluster unhealthy

- Is the control plane up? `kubectl get nodes` — does it respond?
- Are etcd / API server / controllers running?
- Is something exhausting control plane (too many objects, big leader-election storms)?
- If managed: open a support ticket immediately; meanwhile, deploy to a backup cluster.

### Scenario 5: Data corruption

- Stop writes. (Block the writers — scale to zero, kill the ingress.)
- Identify the scope. Last known-good time?
- Restore to a new instance (don't overwrite the corrupted one — preserve for forensics).
- Validate restored data.
- Switch traffic.

### Scenario 6: Accidental deletion

- If the resource has finalizers or hasn't fully terminated yet, `kubectl edit` to remove finalizers and recover.
- If gone but you have GitOps + Argo CD: Argo will recreate from git.
- If gone and not in git: restore from Velero or recreate manually.

The lesson: **everything important should be in git** (or otherwise recoverable from declarative source).

## Multi-cloud K8s — observation

Many orgs end up with K8s across providers — GKE, EKS, AKS, on-prem. Concerns:

| Concern | Notes |
|---|---|
| Cluster API differences | All conform to K8s API; differences are in installation, networking, storage |
| Cross-cluster networking | Service meshes (Istio, Linkerd) can span. Or DNS-based discovery. |
| Multi-cluster ops | Tools like Argo CD ApplicationSet can deploy across clusters. |
| Identity | Federate IAM where possible (Workload Identity Federation). |

Multi-cluster increases complexity meaningfully. Do it when there's a real reason (disaster recovery, compliance/data locality, vendor lock-in concerns). Not for "we use multiple clouds."

## Observability for incidents

When investigating an incident:

1. **Time-window correlation**: line up logs, metrics, traces in the incident window.
2. **Reproduce if possible**: traffic replay, log replay.
3. **Postmortem**: write up what happened, blameless. Record action items.

A good postmortem has:
- Timeline (with timestamps).
- Detection (how did we find out — alert, customer, exec).
- Impact (what did users see; how many were affected).
- Root cause (the technical reason).
- Contributing factors (process, culture, missing alerts).
- Action items (with owners and dates).

## Capacity planning

Beyond incidents, capacity is the silent killer.

- **Headroom**: never run at >80% of any resource. The next spike has nowhere to go.
- **Growth tracking**: weekly/monthly trends on traffic, data, compute. Forecast.
- **Pre-scaling**: known events (Black Friday, product launches) → scale before the event, not during.
- **Pressure testing**: load test before launches; verify autoscaling triggers and node provisioning are fast enough.

## Summary

| Area | Practice |
|---|---|
| Debugging | `kubectl describe` + `logs` + `events` are 80% of incident triage. |
| Backups | etcd (or managed) + PV snapshots + Velero + GitOps for manifests. |
| Recovery drills | Quarterly. Without drills, your plan is fiction. |
| Resilience | Multi-AZ by default. Multi-region only for mission-critical. |
| Postmortems | Blameless. Action items with owners. |
| Capacity | Headroom + growth tracking + pre-scaling. |

End of Chapter 4 and end of the Kubernetes operations book. See the Backend tome (chapter 4.8) for foundational K8s concepts; this chapter assumed you already knew them.

This concludes the Java Ecosystem book.
