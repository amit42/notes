# 3.10 — Production-Ready Clusters

> Everything in chapters 3.1-3.9 is the *what*. This chapter is the *how* — cluster topology, node groups, addons, the autoscaling story, and the operations skills you build on top. For autoscaling, monitoring, logging, debugging, disaster recovery deep dives, this chapter cross-links into the existing `Java/04_Kubernetes_Operations/` tome rather than re-deriving.

## What "production-ready" means

A cluster is production-ready when:

- **Workloads are HA** — multiple replicas, spread across AZs, with PDBs.
- **Resource limits are set everywhere** — no Pod runs unbounded.
- **RBAC is least-privilege** — humans use SSO; workloads use ServiceAccounts with IRSA / WI.
- **Network is segmented** — default-deny NetworkPolicies.
- **Storage has backups** — VolumeSnapshots, Velero, or managed-DB backups.
- **You can deploy without `kubectl edit`** — GitOps applies manifests from Git (chapter 6).
- **Observability exists** — metrics, logs, traces shipped off-cluster.
- **Autoscaling works** — HPA on workloads, cluster autoscaler on nodes.
- **You've tested failure modes** — node failure, AZ failure, secret rotation.

Most "I just spun up an EKS cluster" deployments fail half of these. The work is incremental hardening.

## Managed K8s topology

```
                ┌─────────────────────────────────────────────────┐
                │          Managed control plane (AWS/GCP/Azure)   │
                │          API server, etcd, scheduler,            │
                │          controllers — multi-AZ                  │
                └────────────────────┬────────────────────────────┘
                                     │ HTTPS
   ┌──────────────────────┬──────────┴───────┬──────────────────────┐
   │ Node Group: system   │ Node Group: app  │ Node Group: spot     │
   │ (small, on-demand)   │ (medium, on-dem.)│ (large, spot)        │
   │ - ingress-controller │ - app pods       │ - batch / CI / ML    │
   │ - cert-manager       │                  │                      │
   │ - monitoring         │                  │                      │
   │ - cluster-autoscaler │                  │                      │
   └──────────────────────┴──────────────────┴──────────────────────┘
```

Node groups separate concerns:

- **System** — critical infra (ingress, observability, autoscaler). On-demand, never spot. Often tainted so app Pods don't land there.
- **App / general** — your services. On-demand or mixed (spot for some workloads).
- **Spot / preemptible** — batch jobs, dev environments, fault-tolerant services. Big saving.
- **GPU / special hardware** — taint for the relevant workloads.

```yaml
# Spot node taint
taints:
- key: workload
  value: spot
  effect: NoSchedule

# Pod tolerates the taint
tolerations:
- key: workload
  operator: Equal
  value: spot
  effect: NoSchedule
```

## Essential cluster addons

A bare K8s cluster doesn't do much. Add:

| Addon | What | Why |
|---|---|---|
| **CoreDNS** | Cluster DNS | Built-in but check it's healthy. |
| **CNI** (Calico, Cilium, AWS VPC CNI) | Pod networking | Required. |
| **CSI drivers** | Storage | EBS/EFS/whatever you use. |
| **Ingress controller** (nginx, AWS LB Ctrl) | External HTTP routing | Needed for any web traffic. |
| **cert-manager** | TLS automation | Let's Encrypt without manual ops. |
| **Cluster Autoscaler** or **Karpenter** | Node scaling | Add nodes when Pods can't schedule. |
| **Metrics Server** | CPU/memory metrics | Needed for HPA, `kubectl top`. |
| **Prometheus + Grafana** | Metrics | Observability. |
| **Loki / ELK / Datadog** | Logs | Ship logs off cluster. |
| **Jaeger / Tempo** | Traces | For microservices. |
| **External Secrets Operator** | Secret sync | Real secrets from cloud KMS. |
| **Velero** | Cluster backup | DR. |
| **OPA / Kyverno** | Admission policies | Enforce rules. |
| **ArgoCD / Flux** | GitOps | Declarative deploys. |
| **Sealed Secrets / SOPS** | Secret-in-Git | GitOps-friendly secrets. |

For a small/new cluster, start with: CNI, ingress, cert-manager, metrics-server, autoscaler, GitOps tool. Add the rest as you need them.

## Autoscaling

Two layers:

1. **Workload (Pod) scaling** — HPA, VPA, KEDA.
2. **Cluster (node) scaling** — Cluster Autoscaler or Karpenter.

Full deep dive in cross-linked chapters:

- [Pod autoscaling (HPA)](../../Java/04_Kubernetes_Operations/01-pod-autoscaling.md) — when, how, custom metrics, KEDA.
- [Cluster autoscaling](../../Java/04_Kubernetes_Operations/02-cluster-autoscaling.md) — Cluster Autoscaler vs Karpenter, spot, scheduling.

Quick reference:

- **HPA** scales replicas on CPU/memory/custom metrics. Default tool.
- **VPA** scales a Pod's resource requests. Useful for stateful single-instance workloads. Risky to combine with HPA.
- **KEDA** scales on external metrics (queue depth, Kafka lag, custom).
- **Cluster Autoscaler** scales node groups based on unschedulable Pods.
- **Karpenter** (AWS-born, now generalizing) replaces CA with smarter, faster scaling and instance picking.

## Monitoring and observability

Cross-link: [Monitoring and alerting](../../Java/04_Kubernetes_Operations/03-monitoring-and-alerting.md) covers Prometheus, Grafana, Loki, Jaeger, SLOs, alerting strategy.

Headline:

- **Metrics:** Prometheus (or managed equivalent — AMP, GCP Managed Prometheus, Datadog).
- **Logs:** Ship to a log aggregator outside the cluster (Loki, ELK, CloudWatch, Datadog).
- **Traces:** Distributed tracing (Jaeger, Tempo, X-Ray, Datadog APM).
- **Dashboards:** Grafana is the default; managed alternatives exist.
- **Alerts:** Alertmanager or your managed alerting. **Symptoms not causes; user-impact only.**

Default alert set for any service:

- High error rate (5xx > N%).
- High latency (p99 > N ms).
- Pod restart loop (CrashLoopBackOff).
- Out of capacity (HPA pinned at max).
- Disk filling (>85%).

Save the rest for incident debugging, not paging.

## Debugging

Cross-link: [Debugging and disaster recovery](../../Java/04_Kubernetes_Operations/04-debugging-and-disaster-recovery.md).

Quick debug muscle memory:

```bash
# Pod won't start
kubectl describe pod X            # events at bottom
kubectl logs X --previous         # last attempt's logs
kubectl get events --sort-by='.lastTimestamp'

# Pod runs but no traffic
kubectl get endpoints svc-X       # are Pods in the endpoint list?
kubectl describe svc X            # selector match the Pod labels?
kubectl exec ANOTHER -- curl svc-X.namespace.svc.cluster.local

# Slow / failing application
kubectl top pod                   # resource usage
kubectl exec -it X -- sh          # shell in
kubectl port-forward pod/X 8080:80   # local poke
```

90% of K8s debugging is `describe`, `logs`, and `events`.

## Disaster recovery

The questions DR answers:

- **RPO (Recovery Point Objective):** how much data can you lose? (How recent is the last good backup?)
- **RTO (Recovery Time Objective):** how long to recover from total loss?

For most apps:

- **App tier is stateless** — DR is just "deploy from Git to a new cluster." Minutes.
- **Cluster config is in Git** — re-apply manifests; cluster reconstituted.
- **Data is the hard part.** Managed DBs handle their own backups + cross-region replication. PVCs need VolumeSnapshots + Velero.

A real DR test: tear down a non-prod cluster, restore from backups, validate the app comes up. Do this annually.

## Upgrades

K8s releases every 4 months. Each cluster supports ~3 minor versions back.

**Upgrade strategy:**

1. **Upgrade control plane first.** Managed services do this; click a button.
2. **Upgrade node groups.** Rolling — new AMI / image, drain old nodes one at a time.
3. **Test workloads after each upgrade.** Some APIs deprecate (or remove).

For zero-downtime workload preservation:

- PodDisruptionBudgets respected during drain.
- Workloads must tolerate Pod evictions.
- Run drained nodes' replacement before draining the next.

For deprecated APIs, check `kubectl deprecations` or use `pluto` to scan manifests.

## Helm and Kustomize

You'll quickly outgrow hand-written YAML.

### Helm

A package manager. Charts are templated YAML; values.yaml parameterizes them.

```bash
helm install nginx ingress-nginx/ingress-nginx -f values.yaml
helm upgrade nginx ingress-nginx/ingress-nginx -f values.yaml
helm rollback nginx 1
```

Strengths: huge ecosystem (Bitnami, official charts), templating power.
Weaknesses: templating in YAML is awkward; `helm install` is imperative; values surface area is huge.

### Kustomize

Built into `kubectl`. Overlays base YAML with patches.

```
base/
overlays/dev/      kustomization.yaml + patches
overlays/staging/  kustomization.yaml + patches
overlays/prod/     kustomization.yaml + patches
```

```bash
kubectl apply -k overlays/prod
```

Strengths: declarative, no templating, plays well with GitOps.
Weaknesses: more verbose for parametric differences.

In practice, many teams use **Helm for third-party** (Prometheus chart, ingress chart) and **Kustomize for in-house** (your own apps).

## A complete starter cluster checklist

For a new EKS / GKE / AKS cluster, do these on day one:

- [ ] Multi-AZ node groups across 3 zones.
- [ ] System node group separated from app workloads (taints).
- [ ] Cluster autoscaler or Karpenter installed.
- [ ] Metrics server installed.
- [ ] CNI configured with NetworkPolicy support.
- [ ] Ingress controller (AWS LB or nginx) installed.
- [ ] cert-manager + Let's Encrypt configured.
- [ ] External Secrets Operator for cloud secret manager integration.
- [ ] Pod Security Admission set per namespace.
- [ ] Default-deny NetworkPolicies per namespace.
- [ ] RBAC: SSO via OIDC; ServiceAccounts use IRSA / WI.
- [ ] Resource quotas per non-system namespace.
- [ ] Prometheus / Grafana stack (or managed equivalent).
- [ ] Log shipping to external store.
- [ ] ArgoCD or Flux configured against a manifest repo.
- [ ] Velero or equivalent backup tool.
- [ ] Cost monitoring enabled (Kubecost, OpenCost, or cloud-native).

Most teams take weeks to get through this. Start small; layer the rest in.

## The honest pitfalls

- **Treating K8s as a hammer.** Static sites and tiny apps don't need it.
- **Skipping the foundations.** Resource limits, NetworkPolicies, PSA — these aren't optional in prod.
- **Multi-tenant without isolation.** Quotas + RBAC + PSA + NetworkPolicy. All four, not three.
- **Self-hosting where managed wins.** RDS, managed K8s, managed Redis. Run on K8s only what justifies it.
- **No GitOps.** Without ArgoCD/Flux, prod state drifts from Git. Audit nightmare.
- **Underestimating ops cost.** A K8s platform needs at least one full-time owner once it's serious.
- **One mega-cluster.** Two clusters (prod + non-prod minimum). Eventually per-region.
- **Not testing recovery.** A backup you've never restored isn't a backup.

## Summary

| Layer | Default |
|---|---|
| Control plane | Managed (EKS / GKE / AKS). |
| Node groups | Separated by role; spot for fault-tolerant. |
| Networking | CNI with NetworkPolicy support; default-deny. |
| Storage | Cloud CSI; backup via VolumeSnapshot / Velero. |
| Identity | SSO + OIDC; workload IRSA / WI. |
| Policy | PSA per namespace; OPA/Kyverno for custom. |
| Observability | Prometheus + Loki + Tempo (or managed). |
| Deploys | GitOps with ArgoCD / Flux. |
| Autoscaling | Karpenter (AWS) or Cluster Autoscaler + HPA. |
| Backup | Velero + managed-DB backups. |

For autoscaling depth → `../../Java/04_Kubernetes_Operations/01-pod-autoscaling.md`, `.../02-cluster-autoscaling.md`.
For monitoring depth → `../../Java/04_Kubernetes_Operations/03-monitoring-and-alerting.md`.
For debug + DR depth → `../../Java/04_Kubernetes_Operations/04-debugging-and-disaster-recovery.md`.

Next: [Chapter 4 — AWS Deep Dive](../04_AWS_Deep_Dive/01-aws-mental-model.md).
