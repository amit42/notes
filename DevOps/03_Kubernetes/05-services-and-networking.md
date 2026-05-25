# 3.5 — Services and Internal Networking

> Pods are ephemeral — their IPs come and go. A **Service** is the stable network identity in front of a group of Pods: a name and an IP that don't change while the Pods behind them do. Services + DNS are how Kubernetes does service discovery without you wiring anything by hand.

## The problem

You deploy `api` as a Deployment with 3 replicas. Each Pod gets an IP from the cluster network. Those IPs aren't stable: rolling deploy gives new IPs; node failure gives new IPs; autoscaling adds/removes IPs.

A consumer (`web`) needs to call `api`. What address does it use?

```
   Without Service:
      web ──▶  api Pod 10.244.1.5
                       (now gone — Pod was replaced)
      web ──▶  ??
```

Solution:

```
   With Service:
      web ──▶  Service "api" (stable IP, stable DNS)
                       │
                       ├──▶  api Pod 10.244.1.7  (current)
                       ├──▶  api Pod 10.244.2.3  (current)
                       └──▶  api Pod 10.244.3.9  (current)
```

The Service IP and DNS name don't change. The Service's endpoint list (which Pods to send to) is updated as Pods come and go.

## A Service in YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
  - port: 80           # the Service port
    targetPort: 8080   # the Pod's container port
    protocol: TCP
```

Three things:

- **selector** — labels of the Pods this Service routes to.
- **port** — the port the Service exposes.
- **targetPort** — the port on the Pods.

Apply it. Now any client in the cluster can call:

```
   http://api          # within the same namespace
   http://api.default  # explicit namespace
   http://api.default.svc.cluster.local  # full FQDN
```

Cluster DNS (CoreDNS, kube-dns) resolves `api` to the Service's ClusterIP. Kube-proxy on each node sets up iptables (or IPVS, or eBPF) rules that redirect traffic to a Pod IP.

## Service types

```yaml
spec:
  type: ClusterIP        # internal only (default)
  # or
  type: NodePort         # opens a port on every node
  # or
  type: LoadBalancer     # provisions a cloud LB
  # or
  type: ExternalName     # DNS alias to external host
```

### ClusterIP (default)

Internal-only. Gets a virtual IP from the cluster's service CIDR. Reachable only from inside the cluster.

Use for: all service-to-service traffic inside the cluster. The default.

### NodePort

Opens a port (30000-32767 by default) on **every node**. Hitting any node IP on that port forwards to the Service.

Use for: rare cases of external access without a cloud LB. Mostly a stepping stone to LoadBalancer or Ingress.

### LoadBalancer

In a cloud cluster, asks the cloud to provision a public load balancer (AWS ALB/NLB, GCP forwarding rule). Gets a public IP/DNS name.

Use for: a single TCP/UDP service that needs internet exposure (databases, special protocols). Expensive at scale — each LoadBalancer Service = one cloud LB ($$).

For HTTP services, **prefer Ingress** (next section).

### ExternalName

A DNS CNAME to an external host. Useful for migrations or external dependencies.

```yaml
spec:
  type: ExternalName
  externalName: my-rds.example.com
```

Now Pods can call `db.default.svc.cluster.local` and resolve to RDS.

### Headless Services

A special case: `clusterIP: None`. No virtual IP, no proxying — DNS returns the Pod IPs directly.

```yaml
spec:
  clusterIP: None
  selector:
    app: db
```

Used by StatefulSets (so each Pod has its own DNS name) and clients that want their own load balancing.

## How Services actually work

Three implementations of kube-proxy, behind the scenes:

- **iptables mode** (default): each Service IP gets iptables DNAT rules to a random backend Pod. Simple, works, scales poorly above ~10k Services.
- **IPVS mode**: Linux Virtual Server kernel module. Better scale, more LB algorithms.
- **eBPF / Cilium**: replaces kube-proxy with eBPF programs. Fastest, most observable.

For most teams, the default is fine. Cilium is increasingly common at scale.

## Service discovery

Inside a Pod, two ways to discover other Services:

### DNS (the right way)

```
   http://api              # same namespace
   http://api.payments     # cross-namespace
   http://api.payments.svc.cluster.local   # fully qualified
```

CoreDNS resolves these names from K8s API state. No config in the app.

### Environment variables (the old way)

When a Pod starts, kubelet injects env vars for every Service that exists at that moment:

```
   API_SERVICE_HOST=10.96.43.12
   API_SERVICE_PORT=80
```

**Don't rely on this.** Only Services that existed at Pod startup time are injected; the Pod must restart to pick up new ones. DNS is dynamic and reflects reality.

## Endpoints and EndpointSlices

Behind every Service is an `Endpoints` object listing the current Pod IPs:

```bash
kubectl get endpoints api
# NAME   ENDPOINTS                                  AGE
# api    10.244.1.7:8080,10.244.2.3:8080,...        5m
```

For larger clusters, K8s now uses `EndpointSlice` (multiple smaller objects) to avoid the single-large-object scaling problem.

You usually don't touch these — controllers maintain them. But `kubectl describe service api` shows endpoints, which is useful for debugging "why isn't traffic reaching my Pod?"

## Pod readiness gates Service endpoints

A Pod is only added to a Service's endpoints when its **readiness probe** passes. This is how zero-downtime deploys work — see chapter 3.4.

Implication: a Pod with a failing readiness probe is still "Running" but receives no Service traffic. Useful for graceful warmup / shutdown.

## Sessions / sticky sessions

By default, Services round-robin among Pods. No session affinity. For sticky sessions:

```yaml
spec:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800
```

Each client IP sticks to a Pod for the timeout. Useful for legacy stateful apps; avoid in cloud-native designs (push state to Redis/DB).

For more sophisticated routing (headers, cookies), use a service mesh or Ingress.

## Network policies

Without policies, **all Pods can talk to all Pods**. This is K8s' default and rarely what you want for production.

A NetworkPolicy is a per-namespace allowlist:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-from-web
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: web
    ports:
    - protocol: TCP
      port: 8080
```

Translation: "Pods labeled `app=api` accept traffic only from Pods labeled `app=web` on port 8080."

**Important:** NetworkPolicies require a CNI that supports them — Calico, Cilium. The default AWS VPC CNI did not initially; check your cluster.

Default-deny pattern (recommended for prod):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

Then add explicit allow rules. Now your namespace is locked down by default.

## Service mesh (the next layer)

When you outgrow basic Services + NetworkPolicies, a service mesh adds:

- **mTLS between all Pods** without app changes.
- **Fine-grained routing** (e.g., 10% traffic to v2).
- **Retries, timeouts, circuit breakers** at the proxy.
- **Observability** — request-level metrics, traces.

Players: **Istio**, **Linkerd**, **Cilium Service Mesh**, **Consul Connect**.

Mesh adds operational complexity. Add it only when you need the features. Many teams operate K8s for years without a mesh.

## DNS deep-dive

CoreDNS is the cluster DNS. By default:

- `<service>.<namespace>.svc.cluster.local` — Service.
- `<pod-ip>.<namespace>.pod.cluster.local` — Pod (rarely used).
- External names go to upstream DNS (configured in CoreDNS).

Pods get a `resolv.conf` with the cluster DNS server and search paths so `api` (short name) resolves correctly within the namespace.

DNS issues are common K8s pains. Tools:

- `kubectl exec pod -- nslookup api`
- `kubectl get pods -n kube-system -l k8s-app=kube-dns`
- `kubectl logs -n kube-system <coredns-pod>`

## Common pitfalls

- **Wrong selector.** Service selector `app=api` but Pods labeled `name=api` → Endpoints is empty, no traffic.
- **Port confusion.** `port` vs `targetPort` mixed up.
- **Pod readiness probe wrong.** Service has no endpoints (all Pods unready).
- **LoadBalancer per service.** Each costs money; consolidate behind Ingress.
- **No NetworkPolicy in prod.** Lateral movement after compromise is trivial.
- **Cross-namespace name resolution surprise.** `api` (short) only works in the same namespace; use `api.payments` for cross-NS.
- **DNS cache TTL too long in apps.** Long-lived connections to stale Pod IPs.
- **Headless Service for the wrong reason.** If you don't need per-Pod DNS, use a regular Service.

## Summary

| Service type | Use |
|---|---|
| **ClusterIP** | Internal traffic. Default. |
| **NodePort** | Rarely; debug or bare metal. |
| **LoadBalancer** | One per non-HTTP service. |
| **ExternalName** | CNAME to external. |
| **Headless** | StatefulSet, custom client LB. |

| Concept | One-line |
|---|---|
| Service IP | Stable VIP for a group of Pods. |
| DNS | `<svc>.<ns>.svc.cluster.local` resolves to Service IP. |
| Endpoints | The list of current backend Pods. Auto-maintained. |
| NetworkPolicy | Pod-level firewall. Needs CNI support. |
| Service mesh | mTLS + routing + observability. Add when needed. |

Next: [3.6 Ingress and External Traffic](./06-ingress.md).
