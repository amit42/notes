# 3.1 — Why Kubernetes (and When Not)

> **Kubernetes (K8s)** is the de-facto orchestrator for containerized workloads. It schedules containers across machines, restarts failed ones, scales replicas under load, manages secrets and config, exposes services with DNS, and rolls deployments out with zero downtime. For any serious multi-service container workload in 2026, K8s is the default — but for small workloads, it's overkill.

## The orchestration problem

Containers solve the "package the app" problem. Then you face a new one: running *many* containers across *many* machines, reliably.

Manual approach:

```
   - SSH into VM1, docker run service-a
   - SSH into VM2, docker run service-b
   - SSH into VM3, docker run service-c
   - VM1 crashes; reschedule service-a somewhere
   - service-b needs more replicas; SSH into 5 more VMs
   - rolling deploy of service-c: stop one, start new one, repeat
   - service-a needs to find service-b's current IPs
   - ...
```

This is a disaster at any scale. You need:

1. **Scheduling.** "Put this container somewhere with capacity." Considering CPU/memory needs, anti-affinity, locality.
2. **Self-healing.** Container died → restart it. Node died → reschedule its containers elsewhere.
3. **Scaling.** Watch metrics, add/remove replicas.
4. **Service discovery.** Containers should find each other by name, not IP.
5. **Rolling deployments.** Update without downtime.
6. **Configuration.** Inject config and secrets at runtime.
7. **Networking.** Routes between containers across hosts.
8. **Resource isolation.** No noisy neighbors.

That's Kubernetes.

## A 60-second mental model

```
                              ┌────────────────────────────┐
                              │  Control Plane              │
                              │   (api-server, scheduler,   │
                              │    controller-manager, etcd)│
                              └──────────────┬──────────────┘
                                             │
                  ┌──────────────┼─────────────┐
                  │              │             │
              ┌───▼───┐      ┌───▼───┐      ┌──▼────┐
              │ Node 1│      │ Node 2│      │ Node 3│
              │ kubelet│     │ kubelet│     │kubelet│
              │ Pod  Pod    │ Pod   │      │ Pod   │
              │ Pod         │ Pod   │      │ Pod   │
              └───────┘     └───────┘      └───────┘
```

You give the **control plane** declarative desired state: "I want 3 replicas of this image with these env vars and 500m CPU each." K8s figures out *which nodes*, *when to restart things*, and *how to network them* — and continually reconciles reality with that desired state.

You almost never SSH into a node. The cluster is the abstraction.

## What you tell K8s (and what it does)

```yaml
# This is what you write
apiVersion: apps/v1
kind: Deployment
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
```

Apply it: `kubectl apply -f deployment.yaml`. K8s does:

1. Validates and stores the Deployment in etcd.
2. Deployment controller creates a ReplicaSet (manages replica count).
3. ReplicaSet creates 3 Pod specs.
4. Scheduler picks nodes for each Pod.
5. Kubelet on each node pulls the image and runs the container.
6. Kubelet reports health back to the control plane.
7. If a Pod crashes, the ReplicaSet creates a replacement.
8. If you change `replicas: 5`, the ReplicaSet scales up to 5.
9. If you change the image, a new ReplicaSet is created with the new image; old one drained gradually — a rolling deploy.

All of that is the reconciliation loop. The user expresses desire; controllers converge reality.

## The K8s API as the operating model

Everything in K8s is an **object** stored in etcd, defined by a YAML schema, retrievable through the API:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get configmaps
kubectl get secrets
kubectl get nodes
kubectl get nodes -o yaml          # the full object
```

You manipulate objects:

```bash
kubectl apply -f manifest.yaml      # create / update declaratively
kubectl edit deployment api         # open in editor
kubectl delete deployment api       # delete
```

The K8s API is the user interface. CLI, dashboards, GitOps tools all hit the API.

## When K8s is right

- **Many services, many environments.** 5+ microservices across dev / staging / prod justifies K8s.
- **Need autoscaling, HA, rolling deploys.** All built-in.
- **Team with platform skills (or willing to learn).** K8s has a real learning curve.
- **Multi-cloud or hybrid.** K8s is portable in a way most managed services aren't.
- **Polyglot stack.** Different languages, frameworks — K8s doesn't care.

## When K8s is overkill

- **Single small service.** A VM with systemd or `docker compose up` is simpler and cheaper.
- **Static site, simple web app.** Use a static host (Netlify, Vercel, S3 + CloudFront) or PaaS.
- **Pure serverless workloads.** Use Lambda / Cloud Run / Cloud Functions; K8s doesn't help.
- **Tiny team, no platform engineer.** K8s ops burden eats a small team alive. Use a managed PaaS (Heroku, Render, Fly).
- **You've already bet on a higher abstraction.** K8s is one rung up from VMs; if your team is shipping fast on Render or Vercel, don't downgrade.

Cross-link: `../Backend/04_Microservices/09-paas-and-serverless.md` covers the alternatives more deeply.

## Managed K8s vs self-hosted

You can run K8s yourself with `kubeadm`, `kops`, `k3s`, `RKE`. Don't.

Use a managed offering:

| Provider | Service | Notes |
|---|---|---|
| AWS | **EKS** | Most common in AWS; control plane $73/month/cluster. |
| GCP | **GKE** | Most polished; autopilot mode is even more managed. |
| Azure | **AKS** | Free control plane. |
| DigitalOcean | DOKS | Cheap and simple. |
| Linode | LKE | Cheap and simple. |

Managed K8s = "control plane is someone else's problem." You manage workloads, configs, autoscaling policies. The provider runs the API server, etcd, controllers, upgrades.

Self-host only if:

- You're regulated/air-gapped and can't use a cloud control plane.
- You're a hyperscaler.
- You're a hobbyist who wants to learn.

## The K8s learning curve

Be honest with the team:

- **Day 1.** Pods, Services, Deployments, ConfigMaps, Secrets. A week of practice.
- **Month 1.** Ingress, RBAC, namespaces, resource limits, basic Helm charts. Operational fluency.
- **Month 3-6.** Networking deep (CNI, NetworkPolicy), observability, autoscaling tuning, custom resources.
- **Year 1.** Operators, service mesh, multi-cluster, fancy operators. The fun stuff.

A common mistake: jumping to K8s and operating it shallowly. The default config of a managed cluster has many footguns (no resource limits, public load balancers, broad RBAC). You need to harden it before it serves production.

## Where this chapter goes

The next 9 sections cover the production-essential primitives:

- **3.2** Cluster anatomy, `kubectl`.
- **3.3** Pods, ReplicaSets.
- **3.4** Deployments and rolling updates.
- **3.5** Services and internal networking.
- **3.6** Ingress and external traffic.
- **3.7** ConfigMaps and Secrets.
- **3.8** Volumes and persistent storage.
- **3.9** Namespaces, RBAC, resource quotas.
- **3.10** Production cluster topology and cross-links to ops chapters.

For **autoscaling, monitoring, logging, debugging, disaster recovery**, see the existing ops chapters at `../../Java/04_Kubernetes_Operations/` — already written, no need to re-derive.

## Common pitfalls (preview)

- **No resource requests / limits.** A pod with no requests can be scheduled anywhere; with no limits can starve neighbors. Set both.
- **Single-replica deployments.** A node restart kills your service. Always ≥ 2 replicas for HA, spread across AZs.
- **Stateful services without proper storage.** Pods are ephemeral; mount a PersistentVolumeClaim.
- **Public LoadBalancer Services.** Each makes a public IP and costs money. Use Ingress for HTTP fan-out.
- **Hand-written YAML for everything.** Use Helm, Kustomize, or a higher-level tool (CDK8s, Pulumi).
- **No GitOps.** Manual `kubectl apply` in production → audit nightmare. Use ArgoCD / Flux (chapter 6).

## Summary

| K8s = | Container orchestrator, declarative, reconciliation-loop based. |
|---|---|
| You give it | Desired state (YAML manifests). |
| It gives you | Scheduling, self-healing, scaling, networking, service discovery, rolling deploys, config injection. |
| Right when | Multiple services, real production needs, polyglot stack, team can handle the curve. |
| Wrong when | Single small service, can use a PaaS or serverless. |
| Default install | Managed (EKS / GKE / AKS), not self-hosted. |

Next: [3.2 Cluster Anatomy and `kubectl`](./02-cluster-anatomy.md).
