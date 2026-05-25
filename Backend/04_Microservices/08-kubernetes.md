# 4.8 — Kubernetes for Microservices

> **Kubernetes (K8s)** is the de-facto orchestrator for containerized microservices. It schedules containers across machines, restarts failed ones, scales up/down based on load, manages secrets and config, exposes services via DNS, and handles rolling deployments. For any serious microservices setup in 2026, K8s is the default.

## Why containers + orchestrator

Before containers, deploying many services meant managing VMs, configuring OS-level dependencies, dealing with "works on my machine" problems.

**Containers** (Docker) bundle an application with all its dependencies into a portable image. A container image runs the same way on a developer laptop, in CI, and in production.

But you still need to:
- Run many containers across many machines.
- Restart failed containers.
- Scale up when load increases.
- Route traffic to healthy instances.
- Manage secrets and configs.
- Roll out new versions without downtime.

That's what **Kubernetes** does.

## Core concepts in 60 seconds

### Pod

The smallest unit. Wraps **one or more containers** that share storage and network.

For most apps: one container per Pod.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-svc-abc
spec:
  containers:
    - name: app
      image: my-registry/order-svc:v1.2.3
      ports:
        - containerPort: 8080
```

Pods are **ephemeral** — they live and die. You don't manage them directly.

### Deployment

A higher-level abstraction that manages **replicas** of a Pod.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-svc
spec:
  replicas: 3                    # 3 copies
  selector:
    matchLabels:
      app: order
  template:
    metadata:
      labels:
        app: order
    spec:
      containers:
        - name: app
          image: my-registry/order-svc:v1.2.3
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

A Deployment ensures N Pods are running. If one dies, it creates a replacement. If you update the image, it does a **rolling deploy**.

### Service

A stable DNS name + IP for accessing a set of Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-svc
spec:
  selector:
    app: order
  ports:
    - port: 80
      targetPort: 8080
```

Now any Pod in the cluster can call `http://order-svc:80` — K8s load-balances to the matching Pods.

### Ingress

Routes external HTTP traffic to Services.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: order-svc
                port:
                  number: 80
```

The Ingress controller (NGINX, Traefik, Envoy-based) implements the HTTP routing.

### ConfigMap and Secret

Configuration and secrets, decoupled from images.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
data:
  DATABASE_URL: "postgres://..."
  LOG_LEVEL: "info"
```

Mounted into the Pod as env vars or files.

### Namespace

A virtual cluster within the cluster. Use to separate environments (dev, staging, prod) or teams.

```bash
kubectl get pods -n production
```

## How it actually works

```
┌─────────────────────────────────────────────────┐
│              Control Plane                      │
│  ┌────────┐  ┌────────────┐  ┌───────────────┐ │
│  │ etcd   │  │ API Server │  │ Scheduler     │ │
│  └────────┘  └────────────┘  └───────────────┘ │
│              ┌────────────┐  ┌───────────────┐ │
│              │ Controller │  │ Cloud         │ │
│              │ Manager    │  │ Controller    │ │
│              └────────────┘  └───────────────┘ │
└─────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │ Node 1  │       │ Node 2  │       │ Node 3  │
   │ kubelet │       │ kubelet │       │ kubelet │
   │ + pods  │       │ + pods  │       │ + pods  │
   └─────────┘       └─────────┘       └─────────┘
```

**Control plane** components:

- **API Server**: REST API for everything. `kubectl` talks to it.
- **etcd**: the cluster's source of truth (a key-value store).
- **Scheduler**: decides which node each new Pod runs on.
- **Controller Manager**: runs control loops (e.g., "Deployment wants 3 Pods, only 2 exist — create one").

**Node** components:

- **kubelet**: agent on each node; runs containers as instructed.
- **kube-proxy**: implements Service load balancing.
- **Container runtime** (containerd, Docker): actually runs the containers.

## Declarative model

You don't tell K8s what to do step-by-step. You declare what you want; K8s makes it happen.

```
You: "I want 3 Pods of this Deployment"
K8s: continuously reconciles reality with your desired state
     If a Pod dies, creates a new one.
     If a node dies, recreates Pods elsewhere.
     If you scale to 5, creates 2 more.
```

This is **reconciliation loops** — control loops that compare desired vs actual and act on the diff.

## Service discovery — free with K8s

In K8s, service discovery is built in. A Service object provides:

1. A stable **DNS name** (`order-svc.namespace.svc.cluster.local`).
2. A stable **virtual IP**.
3. **Load balancing** across matching Pods (round-robin by default).
4. **Health-aware**: kube-proxy only routes to ready Pods.

Your services just call `http://order-svc` (within the same namespace) or `http://order-svc.other-ns`. K8s handles the rest.

This is why "service discovery" is a non-problem for K8s users — it's solved by default.

## Failure handling

K8s self-heals:

- **Pod dies** → Deployment creates a replacement.
- **Node dies** → Pods on it are rescheduled to other nodes.
- **Pod fails liveness probe** → kubelet restarts it.
- **Pod fails readiness probe** → removed from Service rotation, but not restarted.

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

Set both. Liveness is "is the process alive?" — if not, restart. Readiness is "should I receive traffic?" — if not, drop from load balancer but don't restart.

## Rolling deployments

Update the image; K8s gradually replaces old Pods with new:

```bash
kubectl set image deployment/order-svc app=my-registry/order-svc:v1.2.4
```

K8s:
1. Creates a new Pod with v1.2.4.
2. Waits for it to be ready.
3. Removes one old v1.2.3 Pod.
4. Repeat.

If the new version fails readiness, K8s halts the rollout. You can `kubectl rollout undo` to revert.

Rolling strategies:
- **RollingUpdate** (default): gradual replacement.
- **Recreate**: kill all old, then start new (downtime, faster).
- **Blue/Green**: deploy alongside, switch traffic atomically.
- **Canary**: route a small % to new, expand if healthy.

For real blue/green or canary at the traffic level: use a service mesh (Istio, Linkerd) or Argo Rollouts.

## Auto-scaling

K8s scales in three dimensions:

### Horizontal Pod Autoscaler (HPA)

Scale Pod replicas based on metrics (CPU, memory, custom):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-svc-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-svc
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

If average CPU > 70%, scale up; if much lower, scale down.

### Vertical Pod Autoscaler (VPA)

Adjusts CPU/memory requests for Pods based on actual usage. Less common.

### Cluster Autoscaler

Scales the **number of nodes** in the cluster up/down based on demand. If HPA wants more Pods than fit, more nodes get added.

## Stateful workloads — the harder side

Most of the above assumes stateless services. For databases, queues, file storage:

- **StatefulSet**: Pods with stable identities (Pod 0, Pod 1, ...) and persistent volumes.
- **PersistentVolume + PersistentVolumeClaim**: storage that survives Pod restarts.
- **Operators**: extensions that automate stateful-app management (Postgres Operator, Kafka Operator, etc.).

For most teams: **don't run stateful workloads in K8s yourself**. Use managed services (RDS, Cloud SQL, MSK, ElastiCache) and run stateless apps in K8s.

## Managed K8s — the practical choice

Running K8s yourself is non-trivial. Most teams use managed offerings:

| Provider | Service |
|---|---|
| AWS | EKS |
| GCP | GKE |
| Azure | AKS |
| Oracle | OKE |
| DigitalOcean | DOKS |

These handle control plane operations. You pay per cluster + per node.

For local dev: **Docker Desktop** (with K8s enabled), **Minikube**, **kind**, or **k3d**.

## What K8s won't solve

- **Application design**: bad services don't get better in K8s.
- **Observability**: you need to add logging (Loki, Elasticsearch), metrics (Prometheus), tracing (Jaeger). K8s gives you the events; you build the dashboards.
- **CI/CD**: K8s is the deploy target; you need a CI/CD pipeline (Argo CD, Flux, GitHub Actions) to deploy to it.
- **Cost optimization**: nodes cost money. Autoscaling helps but you still need to right-size requests.
- **Security**: K8s has a learning curve for RBAC, network policies, pod security contexts.

## A reasonable starter setup

For a team going to K8s for the first time:

1. **Managed K8s** (EKS / GKE / AKS).
2. **Helm** for application packaging.
3. **Argo CD** or **Flux** for GitOps deployment.
4. **Prometheus + Grafana** for metrics.
5. **Loki** or **Datadog** for logs.
6. **Cert-Manager** for TLS certs.
7. **Ingress-NGINX** or **Traefik** for ingress.
8. **Add a service mesh** only when you outgrow basic K8s networking.

This stack handles 80% of microservices needs.

## The honest take

K8s is **the right tool for serious microservices at scale**. But:

- It's **complex**. Expect a multi-week learning curve.
- It's **operational overhead**. Even managed K8s requires expertise.
- It's **overkill for small apps**. A monolith on a single VM beats K8s for a 5-person team with one service.

The line: when you have multiple services, multiple environments, multiple teams, and need automation — K8s pays off. Below that, simpler deploys (VMs, ECS, App Runner, Heroku, Railway) are fine.

## Summary

| Concept | One-line |
|---|---|
| Pod | One or more co-located containers |
| Deployment | Manages N replicas of a Pod |
| Service | Stable DNS + LB for Pods |
| Ingress | External HTTP routing |
| ConfigMap / Secret | Decoupled config |
| HPA | Auto-scale Pods on metrics |
| Self-healing | K8s restarts/replaces failed Pods automatically |
| Rolling update | Default deploy strategy |
| Service discovery | DNS-based, built in |

Next: PaaS and serverless — alternatives to running your own infrastructure.
