# 3.9 — Namespaces, RBAC, and Resource Quotas

> A K8s cluster is one giant pool of compute. Without partitioning, every team can break every other team's stuff and read every other team's secrets. **Namespaces** give you a virtual cluster within a cluster. **RBAC** restricts who can do what within them. **Resource quotas** prevent any one tenant from starving the others. Together, they're how multi-tenant K8s actually works.

## Namespaces

A namespace is a logical partition of cluster resources. Most resources (Pods, Services, Deployments, ConfigMaps, Secrets, PVCs) are namespaced. A few (Nodes, ClusterRoles, PersistentVolumes) are cluster-scoped.

```bash
kubectl get namespaces
# NAME              STATUS   AGE
# default           Active   30d
# kube-system       Active   30d
# kube-public       Active   30d
# kube-node-lease   Active   30d
```

The four bootstrapped ones; you create your own:

```bash
kubectl create namespace payments
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payments
  labels:
    team: platform
    env: prod
```

### Working within a namespace

```bash
kubectl apply -f deployment.yaml -n payments
kubectl get pods -n payments
kubectl get pods --all-namespaces       # cluster-wide
kubectl config set-context --current --namespace=payments   # default for this context
```

Most teams use `kubens` to switch quickly.

### Namespace strategies

A few common patterns:

| Strategy | Pros | Cons |
|---|---|---|
| **One per team** | Clear ownership. | Cross-team services in same env get awkward. |
| **One per environment** (`dev`, `staging`, `prod`) | Simple. | Doesn't scale to many teams. |
| **One per environment per team** (`payments-dev`, `payments-prod`) | Combines both. | Many namespaces. |
| **One cluster per environment, namespace per team** | Strongest isolation. | More clusters to manage. |

For most teams, **one cluster per environment + one namespace per service/team** is a fine middle ground.

### Cross-namespace DNS

Within a namespace, Services resolve by short name (`api`). Across namespaces:

```
   api.payments              # explicit namespace
   api.payments.svc          # explicit subdomain (Service)
   api.payments.svc.cluster.local   # FQDN
```

## RBAC: Role-Based Access Control

K8s authorization is one of:

- **AlwaysAllow** — for testing; don't use.
- **ABAC** — attribute-based; legacy.
- **RBAC** — role-based; modern default.
- **Webhook** — defer to external service.
- **Node authorizer** — for kubelet → API auth.

For all non-kubelet access, you use RBAC.

### The four-object model

```
   Subject  (user, group, ServiceAccount)
       │
       │  RoleBinding / ClusterRoleBinding
       ▼
   Role / ClusterRole  (permissions)
```

- **Role** — permissions within a namespace.
- **ClusterRole** — cluster-wide permissions (or as templates for RoleBindings).
- **RoleBinding** — gives a Subject a Role within a namespace.
- **ClusterRoleBinding** — gives a Subject a ClusterRole across the cluster.

### A Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: payments
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
```

Translation: "In the `payments` namespace, allows reading Pods and Pod logs."

### A RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: alice-can-read-pods
  namespace: payments
subjects:
- kind: User
  name: alice@example.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Now Alice can read Pods in `payments` namespace.

### ClusterRoles for common patterns

Built-in ClusterRoles:

- **cluster-admin** — God mode.
- **admin** — all resources within a namespace.
- **edit** — most resources in a namespace; can't change RBAC.
- **view** — read-only.

A typical binding for a dev:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-can-edit-payments
  namespace: payments
subjects:
- kind: Group
  name: dev-team
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: edit
  apiGroup: rbac.authorization.k8s.io
```

Devs can do everything in `payments` but can't grant themselves more.

### ServiceAccounts

For *workloads* (Pods making API calls), you don't use user accounts; you use ServiceAccounts.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deploy-controller
  namespace: payments
```

```yaml
# Use in a Pod
spec:
  serviceAccountName: deploy-controller
  containers:
  - name: app
    image: ...
```

The Pod gets a token mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`. K8s libraries pick it up automatically and authenticate to the API server.

Grant the ServiceAccount permissions via RoleBinding:

```yaml
subjects:
- kind: ServiceAccount
  name: deploy-controller
  namespace: payments
roleRef:
  kind: Role
  name: deployer
```

### Workload identity (cloud)

For Pods that need to call cloud APIs (AWS, GCP), traditional service accounts with long-lived credentials are bad. **Workload identity** lets a K8s ServiceAccount assume a cloud IAM role:

- **AWS:** IRSA (IAM Roles for Service Accounts) — annotate the SA with an IAM role ARN; AWS SDK in the Pod uses OIDC tokens to assume the role.
- **GCP:** Workload Identity — link a K8s SA to a GCP SA.
- **Azure:** Workload Identity (preview/GA).

No static credentials; access is scoped and audited via cloud IAM.

### Identifying who you are

```bash
kubectl auth whoami
kubectl auth can-i list pods --namespace=payments
kubectl auth can-i delete deployment --namespace=payments --as=alice
```

`can-i` is invaluable for debugging RBAC.

## Authentication

RBAC tells what's allowed; authentication tells who you are. K8s supports:

- **Client certificates** — admin bootstrap.
- **OIDC** — modern enterprise: SSO via Okta, Auth0, Google, AzureAD.
- **Webhook** — defer to external.
- **Tokens** — long-lived, bearer tokens (legacy; avoid).
- **Service account tokens** — for workloads.

Managed K8s usually wires up cloud IAM as the auth layer:

- AWS EKS — IAM users / roles authenticate; mapped to K8s users via `aws-auth` ConfigMap (or modern Pod Identity).
- GCP GKE — gcloud auth; mapped via Workload Identity.
- Azure AKS — Entra ID (formerly AzureAD).

## Resource quotas

Without limits, a single team can fill the cluster. ResourceQuota caps namespace usage:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payments-quota
  namespace: payments
spec:
  hard:
    requests.cpu: "10"          # total Pod CPU requests
    requests.memory: 20Gi
    limits.cpu: "20"            # total Pod CPU limits
    limits.memory: 40Gi
    persistentvolumeclaims: "10"
    services.loadbalancers: "2" # don't let them create 50 ALBs
    pods: "100"
    secrets: "20"
    configmaps: "20"
```

Now Pod creation that would exceed these limits is rejected at the API server. Forces the team to think about resource needs.

## LimitRange

Default and constrain per-container limits:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: payments
spec:
  limits:
  - default:                # default if not specified
      cpu: 500m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    max:                    # disallow Pods bigger than this
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 10m
      memory: 32Mi
    type: Container
```

Without this, Pods with no resource requests are scheduled chaotically. LimitRange forces sane defaults.

## Pod Security

Older K8s had PodSecurityPolicy (deprecated 1.21). Replaced by:

### Pod Security Admission (PSA)

Namespace-level policy via labels:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payments
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

Three policies:

- **privileged** — anything goes.
- **baseline** — disallows known bad (host namespaces, privileged, etc).
- **restricted** — strict (non-root, drop all caps, etc).

Use `restricted` for production app namespaces; `baseline` for system namespaces; `privileged` for kube-system only.

### OPA / Gatekeeper / Kyverno

For richer policies (which images, which registries, required labels, no `latest` tag):

- **Gatekeeper** — OPA-based; ConstraintTemplates + Constraints.
- **Kyverno** — K8s-native YAML policies; simpler.

Production-grade clusters run one of these as an admission controller.

## A multi-tenant setup, sketched

```
   Cluster: prod-us-east-1
   ├── kube-system          # system Pods
   │     PSA: privileged
   ├── ingress-system       # nginx-ingress, cert-manager
   │     PSA: baseline
   ├── monitoring           # Prometheus, Grafana
   │     PSA: baseline
   ├── payments             # Team Payments
   │     PSA: restricted
   │     ResourceQuota: 50 CPU, 100 GB RAM, 20 LBs
   │     RBAC: payments-team can edit
   ├── orders               # Team Orders
   │     same pattern
   └── users                # Team Users
         same pattern
```

Each team has a namespace; each namespace has quotas, security policy, and RBAC bindings.

## Common pitfalls

- **cluster-admin everywhere.** RBAC erosion. Use least privilege.
- **No quotas in shared clusters.** One bug → cluster wedged.
- **Default ServiceAccount with API access.** Pods can manipulate cluster state by accident. Disable auto-mount: `automountServiceAccountToken: false`.
- **PSA not set; PSP removed.** Workloads run as root, mount host paths, etc.
- **RBAC granted by binding to `system:` groups carelessly.** They include kubelets — granting them admin breaks the cluster.
- **Hand-managed `aws-auth` ConfigMap.** Use Terraform / GitOps for this; manual edits drift.
- **NetworkPolicy missing.** Pod isolation is namespace-level by default? **No.** All Pods can talk to all Pods regardless of namespace, until you add NetworkPolicies. Set default-deny.

## Default-deny across namespaces

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-cross-ns
  namespace: payments
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}       # only same-namespace Pods
```

Now Pods in `payments` only accept traffic from other Pods in `payments`. Cross-namespace must be explicitly allowed.

## Summary

| Concept | One-line |
|---|---|
| Namespace | Virtual cluster; most resources are namespaced. |
| Role / RoleBinding | Permissions in a namespace. |
| ClusterRole / ClusterRoleBinding | Cluster-wide permissions. |
| ServiceAccount | Identity for workloads. |
| Workload identity (IRSA) | K8s SA → cloud IAM role. No static creds. |
| ResourceQuota | Cap namespace resource consumption. |
| LimitRange | Default / min / max per Pod. |
| PSA | Per-namespace pod security policy. |
| OPA/Kyverno | Custom admission policies. |
| NetworkPolicy | Pod-level firewall. Default-deny. |

Next: [3.10 Production-Ready Clusters](./10-production-clusters.md).
