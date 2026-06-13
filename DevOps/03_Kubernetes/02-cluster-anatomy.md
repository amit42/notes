# 3.2 — Cluster Anatomy and `kubectl`

> A Kubernetes cluster is a set of machines (nodes) running a few well-defined components. The control plane stores state and makes decisions; nodes execute workloads. `kubectl` is your remote control. Understanding the pieces helps when things go wrong — "why isn't my Pod scheduling?" is answered by knowing which component does scheduling.

## The architecture

```
   ┌──────────────────────────────────────────────────────────────┐
   │  Control Plane                                                │
   │                                                               │
   │  ┌──────────┐  ┌────────────┐  ┌─────────────────────┐        │
   │  │   API    │  │ Scheduler  │  │ Controller Manager  │        │
   │  │  Server  │  │            │  │ (Deployment, RS,    │        │
   │  │          │  │            │  │  Service, Node...)  │        │
   │  └────┬─────┘  └────┬───────┘  └────┬────────────────┘        │
   │       │             │               │                          │
   │       │   ┌─────────┴───────────────┴───────┐                  │
   │       │   │           etcd                  │                  │
   │       │   │    (state of the cluster)       │                  │
   │       │   └─────────────────────────────────┘                  │
   │       │                                                        │
   │  ┌────▼────────────┐                                           │
   │  │ Cloud Ctrl Mgr  │  ── manages LB, volumes, etc, via cloud   │
   │  └─────────────────┘                                           │
   └─────────┬─────────────────────────────────────────────────────┘
             │ HTTPS, mTLS
   ┌─────────┴─────────────────────────────────────────────────────┐
   │  Worker Nodes                                                  │
   │                                                                │
   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
   │  │   Node 1     │  │   Node 2     │  │   Node 3     │         │
   │  │  kubelet     │  │  kubelet     │  │  kubelet     │         │
   │  │  kube-proxy  │  │  kube-proxy  │  │  kube-proxy  │         │
   │  │  container   │  │  container   │  │  container   │         │
   │  │  runtime     │  │  runtime     │  │  runtime     │         │
   │  │              │  │              │  │              │         │
   │  │  ┌──────┐    │  │  ┌──────┐    │  │  ┌──────┐    │         │
   │  │  │ Pod  │    │  │  │ Pod  │    │  │  │ Pod  │    │         │
   │  │  └──────┘    │  │  └──────┘    │  │  └──────┘    │         │
   │  └──────────────┘  └──────────────┘  └──────────────┘         │
   └────────────────────────────────────────────────────────────────┘
```

## Control plane components

### API server (`kube-apiserver`)

The front door. Every read or write to cluster state goes through it. Speaks REST/JSON over HTTPS; authenticated and authorized; validates and persists to etcd.

`kubectl`, controllers, kubelets — all clients of the API server.

### etcd

A distributed key-value store holding cluster state. **The only stateful component.** If etcd is gone, the cluster is gone. Managed services run it for you; self-hosters back it up religiously.

### Scheduler (`kube-scheduler`)

Watches for unscheduled Pods. For each, picks a node based on:

- Resource requests (CPU, memory) vs available capacity.
- Node selectors, affinity rules, taints/tolerations.
- Anti-affinity (don't put two replicas on the same node).
- Custom schedulers can layer policy.

### Controller manager (`kube-controller-manager`)

Many control loops in one binary:

- **Deployment controller:** ensures ReplicaSets match Deployment spec.
- **ReplicaSet controller:** ensures Pod count matches replicas.
- **Node controller:** notices when nodes go unhealthy.
- **Endpoints controller:** populates Service endpoints.
- **ServiceAccount controller:** creates default service accounts in new namespaces.

Each loop watches the API server for changes to its resources and reconciles.

### Cloud controller manager

For managed K8s: integrates with the cloud (LoadBalancer Service → provisions an ELB; PersistentVolume → provisions an EBS volume).

## Node components

### Kubelet

The agent on each node. Watches the API server for Pods assigned to its node; tells the container runtime to run them; reports back health.

### kube-proxy

Implements the Service abstraction at the OS level — iptables / IPVS / eBPF rules that route Service IPs to Pod IPs.

### Container runtime

containerd or CRI-O. Actually pulls images and runs containers.

### CNI plugin

Container Network Interface. Allocates IPs to Pods and sets up routes. Examples: Calico, Cilium, Flannel, AWS VPC CNI. Picking the right one is part of cluster design.

## The reconciliation loop

This is the **defining design principle** of K8s.

```
   1. Desired state: "I want 3 Pods of app=api running."
   2. Actual state (in cluster right now): "I see 2 Pods, one is missing."
   3. Reconcile: controller creates 1 more Pod.
   4. Loop: repeat forever.
```

No imperative "create this Pod" — you declare the desired state, and the system perpetually moves reality toward it. Lose a Pod, it's recreated. Lose a whole node, the Pods on it are rescheduled elsewhere. This is what makes K8s self-healing.

Implications:

- You don't fix things; you change the desired state.
- "kubectl delete Pod" doesn't actually remove the Pod permanently if a Deployment owns it — a new one appears.
- Idempotency: applying the same manifest twice does nothing.

## `kubectl` — the swiss army knife

Almost everything you do in K8s is via `kubectl`. The pattern:

```bash
   kubectl <verb> <resource> [name] [flags]
```

### Reading

```bash
kubectl get pods                          # in the current namespace
kubectl get pods -n my-namespace          # specific namespace
kubectl get pods -A                       # all namespaces
kubectl get pods -o wide                  # extra columns
kubectl get pod my-pod -o yaml            # full YAML
kubectl get pod my-pod -o json | jq .status.containerStatuses
kubectl get -f manifest.yaml              # match objects in a file
kubectl get all                           # pods, services, deployments, etc
kubectl get all,configmap,secret          # union
```

`describe` gives a human-readable summary with events (which is invaluable for debugging):

```bash
kubectl describe pod my-pod
kubectl describe node node-1
kubectl describe svc my-service
```

### Writing

```bash
kubectl apply -f manifest.yaml            # declarative: create or update
kubectl apply -f ./manifests/             # apply all in directory
kubectl apply -k ./overlays/prod          # apply Kustomize overlay
kubectl delete -f manifest.yaml
kubectl edit deployment api               # opens in $EDITOR
```

For one-off creates (imperative):

```bash
kubectl run nginx --image=nginx           # quick pod (avoid in prod manifests)
kubectl create deployment api --image=myreg/api:v1
kubectl scale deployment api --replicas=5
kubectl set image deployment/api api=myreg/api:v1.2.3
kubectl rollout undo deployment/api       # roll back
```

**Use `kubectl apply -f` declaratively in production.** Imperative commands skip Git, leave no record.

### Debugging

```bash
kubectl logs my-pod                       # logs from PID 1
kubectl logs my-pod -c sidecar            # specific container in multi-container Pod
kubectl logs -f my-pod                    # follow
kubectl logs -l app=api --all-containers  # by label selector
kubectl logs my-pod --previous            # logs from the previous instance (after restart)
kubectl exec -it my-pod -- sh             # shell inside
kubectl port-forward svc/api 8080:80      # local 8080 → cluster Service port 80
kubectl cp my-pod:/path/to/file ./file    # copy out
kubectl top pod                           # CPU/memory (needs metrics-server)
kubectl top node
```

### Events

```bash
kubectl get events --sort-by='.lastTimestamp'
kubectl get events --field-selector type=Warning
```

Events tell you why things failed (image pull, OOMKilled, scheduling failures). Always check events when something's wrong.

## kubeconfig

`kubectl` connects to a cluster via `~/.kube/config` (or `KUBECONFIG` env var). The file has:

```yaml
clusters:
  - name: prod
    cluster:
      server: https://prod.example.com
      certificate-authority-data: ...
contexts:
  - name: prod-admin
    context:
      cluster: prod
      user: admin
      namespace: default
users:
  - name: admin
    user:
      token: ...
current-context: prod-admin
```

A **context** = cluster + user + namespace. Switch with:

```bash
kubectl config get-contexts
kubectl config use-context prod-admin
kubectl config set-context --current --namespace=my-ns
```

Tools that simplify multi-cluster:

- **`kubectx`** — switch contexts.
- **`kubens`** — switch namespaces.
- **`k9s`** — terminal UI for K8s.

Best practice: have separate contexts for dev / staging / prod, and use prompt indicators (`kube-ps1`) so you know which cluster you're about to nuke.

## API resources and versions

Every K8s object has:

- `apiVersion` — group + version (`apps/v1`, `v1`, `networking.k8s.io/v1`).
- `kind` — resource type (Pod, Deployment, Service).
- `metadata` — name, namespace, labels, annotations.
- `spec` — desired state.
- `status` — current state (managed by the system, you don't write it).

```bash
kubectl api-resources                     # list everything
kubectl explain deployment.spec.template  # inline docs
```

Resources are versioned; `v1` is GA, `v1beta1` is beta (may change). Sticking to `v1` / `apps/v1` is safe.

## Cluster sizing

A practical starting point for a small production cluster:

- **Managed control plane** — provided.
- **Worker nodes:** 3+ for HA, spread across 3 AZs.
- **Node size:** medium (8 vCPU, 32 GB) — bigger nodes pack better; tiny nodes waste system overhead.
- **Node groups:** one for general workloads, one for "system" pods (monitoring, ingress), optionally one for spot/preemptible builds.

Cluster autoscaler (chapter `../../Java/04_Kubernetes_Operations/02-cluster-autoscaling.md`) adds nodes when Pods can't be scheduled.

## A first session

```bash
# Get cluster info
kubectl cluster-info
kubectl get nodes

# Create a simple Pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: hello
spec:
  containers:
  - name: nginx
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
EOF

# Check it's running
kubectl get pod hello
kubectl describe pod hello

# Talk to it (port-forward from outside the cluster)
kubectl port-forward pod/hello 8080:80 &
curl http://localhost:8080
kill %1

# Clean up
kubectl delete pod hello
```

Replace each step's manual command with a manifest in Git, and you have GitOps (chapter 6).

## Common pitfalls

- **Forgetting the namespace.** `kubectl get pods` in the wrong namespace shows nothing. `-n` it or set the default.
- **`kubectl edit` for ad-hoc changes.** Untracked, lost on next manifest apply. Edit Git, apply.
- **No `--dry-run=client -o yaml`.** Don't manually write YAML — generate scaffolds: `kubectl create deployment ... --dry-run=client -o yaml`.
- **Killing controllers' Pods.** Delete the Deployment, not the Pods. The controller will recreate Pods you delete.
- **Mixing contexts.** Apply prod manifest to dev or vice versa. Use prompt indicators.
- **Missing RBAC.** `kubectl` works locally but the service account in cluster doesn't have permissions; CI fails mysteriously.

## Summary

| Component | Job |
|---|---|
| API server | Front door for all reads/writes. |
| etcd | State storage. |
| Scheduler | Picks node for each new Pod. |
| Controller manager | Reconciliation loops. |
| Kubelet | Runs Pods on a node. |
| kube-proxy | Implements Services at network level. |
| CNI | Pod networking. |

| `kubectl` verb | Use |
|---|---|
| `get` / `describe` | Read. |
| `apply -f` | Declarative create/update. |
| `delete -f` | Remove. |
| `logs` / `exec` / `port-forward` | Debug. |
| `rollout` / `scale` | Operate. |

Next: [3.3 Pods and ReplicaSets](./03-pods-and-replicasets.md).
