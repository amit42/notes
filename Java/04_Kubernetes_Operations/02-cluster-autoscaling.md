# 4.2 — Cluster Autoscaling

> HPA scales pods. But pods need nodes to land on. When HPA wants more pods than the cluster's nodes can hold, the **cluster autoscaler** kicks in — it adds (or removes) nodes from the cluster. This is what makes "elastic Kubernetes" actually elastic. The pod and cluster autoscalers cooperate; together, they let you provision for actual load.

## The cooperation

```
       Traffic spikes
              │
              ▼
       ┌────────────┐
       │    HPA     │  "I need 30 more pods"
       └─────┬──────┘
             │
             ▼
       ┌────────────┐
       │ Scheduler  │  "Can't fit 30 pods. Some are Pending."
       └─────┬──────┘
             │
             ▼
       ┌────────────────────┐
       │ Cluster Autoscaler │  "Adding 4 more nodes."
       └─────┬──────────────┘
             │
             ▼
       ┌────────────┐
       │   Cloud    │  "Spinning up nodes."
       │  Provider  │
       └────────────┘
```

The scheduler is the messenger: it tries to place pods, marks them Pending if it can't, and the cluster autoscaler treats Pending pods as the signal to scale.

## How the cluster autoscaler works

The cluster autoscaler is a deployment running in your cluster. It watches:
- **Pending pods** that can't be scheduled.
- **Underutilized nodes** that could be removed.

Every 10s (default):

1. **Scale up**: Are there pending pods that would fit on a hypothetical new node? Scale up.
2. **Scale down**: Are any nodes underutilized (<50% by default)? Can their pods fit elsewhere? Remove the node.

Implementation varies by cloud — GKE, EKS, AKS each have their own. The behavior is similar; the wiring differs.

## Cloud-specific

| Cloud | Cluster Autoscaler / Replacement |
|---|---|
| **GKE** | Built-in. Enable per node pool. GKE Autopilot manages nodes entirely. |
| **EKS** | Install Cluster Autoscaler manually; ties to Auto Scaling Groups. **Karpenter** is the modern alternative — much faster, more flexible. |
| **AKS** | Built-in. Enable per node pool. |
| **Self-hosted** | Cluster Autoscaler + your cloud provider's API. |

**Karpenter** (AWS-built, now open) deserves a special mention:
- Provisions nodes based on **actual pod needs**, not pre-defined ASG types.
- Mixes instance types automatically.
- Faster (~30s) than classic Cluster Autoscaler (~2-3 min).

If you're on EKS, default to Karpenter for new clusters.

## Node pool design

A cluster doesn't have one big homogeneous pool of nodes. It has **node pools** — groups of nodes with shared properties.

Common pools:

| Pool | Use |
|---|---|
| **system** | kube-system pods, monitoring, ingress. Small, predictable. |
| **on-demand** | Always-on, mission-critical workloads. Reserved instances for cost. |
| **spot / preemptible** | Bursty, fault-tolerant workloads. Much cheaper. |
| **GPU** | ML / accelerated workloads. Expensive; isolated. |
| **memory-optimized** | Pods needing large RAM. |
| **CPU-optimized** | Compute-heavy pods. |

The cluster autoscaler scales each pool independently. Pods land on the right pool via:

- **`nodeSelector`** — labels (simple).
- **`nodeAffinity`** — labels (flexible, with preferences).
- **`tolerations`** + **taints** — keep "wrong" pods off (e.g., GPU node taint, only GPU pods tolerate).

```yaml
spec:
  nodeSelector:
    workload: ml
  tolerations:
  - key: gpu
    operator: Equal
    value: "true"
    effect: NoSchedule
```

## Spot / preemptible instances

Cloud providers offer cheap interruptible nodes:
- **AWS Spot**: up to 90% discount, can be reclaimed with ~2min warning.
- **GCP preemptible**: 60-80% discount, hard 24-hour max lifetime, ~30s notice.
- **Azure Spot**: similar to AWS.

**Use them for**:
- Stateless workers.
- Batch jobs.
- Worker pools where pod loss is tolerable.

**Don't use for**:
- Stateful services (databases, persistent caches).
- Long-running jobs without checkpointing.
- Critical path workloads where pod loss = user impact.

**Best practice**: mix. Run pods on spot but **keep a minimum on on-demand** as the safety net.

```yaml
# On-demand for the safety net
nodeSelector:
  capacity-type: ON_DEMAND
# OR spot for the cheap surge
nodeSelector:
  capacity-type: SPOT
```

With Karpenter or with cluster autoscaler's "expander" logic, you can request mixed-type pools and let the autoscaler optimize.

## Bin-packing and fragmentation

A subtle issue: even with spare capacity, pods can fail to schedule because of fragmentation.

Example: 5 nodes, each 50% used. Total capacity: 50% × 5 = 2.5 nodes worth. But every individual node has only 50% free. A pod requesting 60% won't fit anywhere.

The cluster autoscaler will add a node for this pending pod. But if you knew the shape of your pods, you could **bin-pack** — use the **descheduler** to migrate pods toward denser packing during low load, freeing whole nodes to terminate.

Tools:
- [Kubernetes Descheduler](https://github.com/kubernetes-sigs/descheduler) — moves pods around for better packing.
- Karpenter's **consolidation** — natively tries to reduce fragmentation.

## Cluster autoscaler limits

What the cluster autoscaler **can't** do:

1. **It doesn't predict load**. It reacts to Pending pods. If a traffic spike causes 100 Pending pods, it scales — but during the 1-2 minutes node provisioning takes, those pods aren't running.

2. **It doesn't migrate running pods**. A node sitting at 30% with 10 pods stays at 30% until pods naturally die. The descheduler can help (above).

3. **It respects PDBs**. A pod with a PodDisruptionBudget that would be violated by removing it blocks the node-down. Misconfigured PDBs can keep nodes around indefinitely.

4. **It can't shrink a node pool below `minSize`**. Configure carefully.

## Cost optimization patterns

A few practices that meaningfully cut cluster spend:

### 1. Right-size requests

Most pods request more than they use. Look at **actual** usage (Prometheus, kubectl top) over a week; set requests to ~P90 of actual.

VPA can recommend right-sizing without enforcing — leave it in "Off" or "Initial" mode and just read its suggestions.

### 2. Mix node sizes

Don't use only one node type. Smaller nodes pack small pods better; larger nodes serve large pods better. Karpenter does this automatically.

### 3. Schedule periodic scale-down

Most services have idle time. Spot/preemptible pools should aggressively scale down during low-traffic periods.

### 4. Use Karpenter consolidation

Karpenter actively moves pods to denser packing. Significant savings on dynamic workloads.

### 5. Watch for runaway HPAs

A misconfigured HPA (wrong target, broken metric) can balloon replicas. Cap `maxReplicas` thoughtfully; alert on sustained high replica counts.

### 6. Spot for stateless, on-demand for stateful

Hybrid is almost always cheaper than all-on-demand.

## Resource quotas — prevent runaway

If multiple teams share a cluster, a single team's misbehavior shouldn't bankrupt the org. **ResourceQuotas** cap per-namespace consumption:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "100"
    requests.memory: 200Gi
    limits.cpu: "200"
    limits.memory: 400Gi
    pods: "200"
```

If team-a tries to schedule pods exceeding 100 CPU requests, scheduling fails. The cluster autoscaler **won't** add nodes to enable it.

Combine with **LimitRange** for default requests/limits at the namespace level.

## Common pitfalls

### 1. Cluster autoscaler not adding nodes

Reasons:
- Pending pod requests more CPU/memory than any single node type can offer.
- Node pool at `maxSize`.
- Cloud quota exceeded.
- Misconfigured permissions on the autoscaler.
- Pod has nodeAffinity / tolerations that can't be satisfied.

`kubectl describe pod <pending-pod>` usually shows the reason.

### 2. Nodes not scaling down

- PDB blocking eviction.
- Pod has `cluster-autoscaler.kubernetes.io/safe-to-evict: false` annotation.
- Local storage on the pod (cluster autoscaler is conservative about evicting these).
- Underutilization threshold not met (default 50%).

Check `kubectl logs -n kube-system cluster-autoscaler-*` for explicit messages.

### 3. Surge traffic outpaces node provisioning

Node provisioning takes 2-3 minutes (faster with Karpenter, ~30s). If your traffic spike is faster than that, autoscaling doesn't help during the spike.

Defenses:
- **Pre-scale** for known events (scheduled jobs, marketing campaigns).
- **Buffer** with idle capacity (set `minReplicas` higher than strictly needed).
- **Bursty caching / queueing** in front to absorb the spike while pods spin up.

### 4. Spot interruption storms

If many spot nodes get reclaimed simultaneously, you can lose more pods than your PDBs allow. Defenses:
- **Diversify instance types** (don't depend on one type).
- **Spread across zones**.
- **Run a minimum on-demand baseline**.
- Tools like AWS [Node Termination Handler](https://github.com/aws/aws-node-termination-handler) cleanly drain spot nodes before reclamation.

## A working cluster topology

For a small-to-mid web service:

```
Production cluster:
  ├── system pool         (3 × on-demand, m5.large)
  │     - kube-system, ingress, monitoring
  ├── app-on-demand pool  (3-10 × on-demand, m5.xlarge)
  │     - baseline for app, never goes below 3
  ├── app-spot pool       (0-30 × spot, mixed types)
  │     - surge capacity, cheap
  └── (optional) GPU pool (0-2 × g4dn.xlarge, on-demand)
        - tainted, only GPU pods land here
```

Combined with KEDA / HPA for pod scaling:
- Web pods scale 3 → N on RPS, mostly land on spot.
- System pods stay pinned to system pool.
- ML jobs run on GPU pool only.

## Summary

| Concept | Remember |
|---|---|
| Cluster autoscaler | Adds nodes for Pending pods; removes underutilized nodes. |
| Karpenter | Modern AWS alternative. Faster, more flexible. |
| Spot/preemptible | Big cost savings for stateless workloads. |
| Node pools | Separate by workload type with taints + nodeSelector. |
| Resource quotas | Prevent any one team from runaway consumption. |
| PDB | Required for safe scale-down. |
| Right-size requests | The single biggest cost win. |

Next: monitoring and alerting.
