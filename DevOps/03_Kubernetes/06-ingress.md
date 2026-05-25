# 3.6 — Ingress and External Traffic

> A Service of type `LoadBalancer` exposes one service to the internet through one cloud load balancer — which costs money per service. **Ingress** is K8s' answer to "I have ten HTTP services, please route them all through one external load balancer based on hostname or path." It's how production K8s gets HTTP traffic in.

## The problem

Without Ingress:

```
   internet ──▶ AWS ALB ──▶ Service A (LoadBalancer)
   internet ──▶ AWS ALB ──▶ Service B (LoadBalancer)
   internet ──▶ AWS ALB ──▶ Service C (LoadBalancer)
```

Three ALBs. $20-50/month each in baseline costs. Three sets of DNS. Three TLS certs.

With Ingress:

```
                                          ┌──▶ Service A
                                          │
   internet ──▶ ALB ──▶ Ingress Ctrl ─────┼──▶ Service B
                                          │
                                          └──▶ Service C
```

One ALB. The Ingress Controller (typically running as a Deployment inside the cluster) terminates the cloud LB and routes by host/path to internal Services.

## Ingress Controllers

The Ingress *resource* is just configuration. You need an **Ingress Controller** running in the cluster to implement it. Common choices:

| Controller | Notes |
|---|---|
| **nginx-ingress** | Most popular OSS. Ubiquitous. |
| **AWS Load Balancer Controller** | Provisions actual ALBs from Ingress objects. AWS-native. |
| **GCE Ingress** | Same idea, on GCP. |
| **Traefik** | Modern, Let's Encrypt built-in. |
| **HAProxy Ingress** | HAProxy-based. |
| **Contour** | Envoy-based, CNCF. |
| **Istio Gateway** | If you have Istio, use its Gateway instead of Ingress. |

For AWS EKS, the AWS Load Balancer Controller is the modern default — every Ingress becomes a real ALB.

## A minimal Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
```

Translation: "Requests to `api.example.com` go to Service `api` port 80."

Now you point DNS for `api.example.com` at the Ingress Controller's public LB IP/hostname, and traffic flows.

## Path-based routing

```yaml
spec:
  rules:
  - host: example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
      - path: /admin
        pathType: Prefix
        backend:
          service:
            name: admin
            port:
              number: 80
```

One hostname, three services routed by path.

## Host-based routing

```yaml
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
  - host: web.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

Multiple hostnames pointing at the same Ingress, routed to different Services. Each host needs its own DNS record pointing at the Ingress.

## TLS

```yaml
spec:
  tls:
  - hosts:
    - api.example.com
    - web.example.com
    secretName: example-tls
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
```

The `secretName` references a Secret of type `kubernetes.io/tls` with `tls.crt` and `tls.key`. The Ingress Controller terminates TLS, then forwards plain HTTP to the backend Service.

For automated certs, use **cert-manager** + **Let's Encrypt**:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

```yaml
# Annotation on the Ingress:
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

Cert-manager creates and renews the Secret automatically.

## Default backend

Requests not matching any rule go to a default backend (usually returns 404).

```yaml
spec:
  defaultBackend:
    service:
      name: error-page
      port:
        number: 80
```

## Pulling it together: nginx-ingress

The deployed components:

```
                  Internet
                     │
                     ▼
            Cloud LoadBalancer
            (provisioned by Service of type LoadBalancer for nginx-ingress)
                     │
                     ▼
         ┌───────────────────────────┐
         │ nginx-ingress controller  │  ← reads Ingress objects from API
         │ (Deployment, 2+ replicas) │  ← reloads nginx config on changes
         └─────────────┬─────────────┘
                       │
              ┌────────┼────────┐
              │        │        │
        ┌─────▼───┐ ┌─▼────┐ ┌─▼─────┐
        │ Service │ │ Svc B│ │ Svc C │
        │   A     │ │      │ │       │
        └─────────┘ └──────┘ └───────┘
```

You install the controller via Helm or a manifest. It runs as a Deployment, exposed by a single LoadBalancer Service. The controller watches Ingress resources and reconfigures nginx accordingly.

## AWS Load Balancer Controller

Different model. Instead of running nginx, it provisions real AWS ALBs:

```
   Ingress (annotation: alb)  ──▶ controller asks AWS API
                                  ──▶ AWS creates an ALB
                                  ──▶ ALB target groups point to NodePorts or Pod IPs
```

Pros:

- No in-cluster proxy hop — ALB → Pod directly.
- Native AWS features (WAF, Shield, Cognito auth, sticky sessions).
- ALB is managed by AWS.

Cons:

- AWS-only.
- One ALB per Ingress (unless you use `alb.ingress.kubernetes.io/group.name` to consolidate).
- ALB takes a couple minutes to provision.

For EKS, this is the modern default.

## Gateway API — the future of Ingress

In 2026, the Kubernetes Gateway API is stabilizing as the successor to Ingress. It addresses Ingress's main shortcomings:

- Role separation: cluster operators define `GatewayClass`/`Gateway`; app teams define `HTTPRoute`/`TLSRoute`.
- More expressive routing (headers, query params, weights).
- TCP/UDP routing as first-class.

If starting fresh, look into Gateway API (with controllers like Cilium, Istio, Envoy Gateway). For existing setups, Ingress remains widely supported.

## Common annotations

Ingress Controllers configure themselves via annotations. Examples:

```yaml
metadata:
  annotations:
    # nginx-ingress
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/rate-limit-rpm: "60"
    
    # AWS Load Balancer Controller
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS": 443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...
    alb.ingress.kubernetes.io/group.name: shared-alb
    
    # cert-manager
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

Read your controller's docs for the full list.

## Production patterns

### Shared ALB across many Ingresses (AWS)

```yaml
metadata:
  annotations:
    alb.ingress.kubernetes.io/group.name: prod-shared
```

Multiple Ingress objects with the same `group.name` share one ALB. Saves cost without giving up the Ingress abstraction.

### WAF in front

```yaml
metadata:
  annotations:
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:...
```

AWS WAF for L7 protection (SQL injection, XSS, geo-block).

### Authentication at the edge

```yaml
metadata:
  annotations:
    alb.ingress.kubernetes.io/auth-type: cognito
    alb.ingress.kubernetes.io/auth-idp-cognito: '{"UserPoolArn":"..."}'
```

ALB integrates with Cognito (or OIDC) — users authenticate before the request reaches your app. Move auth concerns up the stack.

### Geographic / regional routing

For multi-region setups, the cloud DNS routes to the nearest Ingress (Route 53 latency-based; Cloud DNS geo). Each region runs its own ingress.

## Common pitfalls

- **No Ingress Controller installed.** Ingress objects do nothing. Check with `kubectl get pods -n ingress-nginx`.
- **DNS pointing to the wrong LB.** Common after migrations — old LB still around.
- **TLS Secret in wrong namespace.** Ingress and Secret must be in the same namespace (or controller config allows cross-NS).
- **Path collisions.** Two Ingresses match `/`; whichever sorts first wins. Use distinct hosts.
- **Default class confusion.** Controllers look at `ingressClassName` (modern) or `kubernetes.io/ingress.class` annotation (legacy).
- **Too many Services of type LoadBalancer.** Use Ingress + one ALB for HTTP services.
- **Forgetting `pathType: Prefix`.** Without it, only exact matches work.

## Summary

| Concept | One-line |
|---|---|
| Ingress | HTTP/HTTPS routing for many Services through one LB. |
| Ingress Controller | The thing implementing Ingress (nginx, AWS LB, Traefik, ...). |
| Path / host routing | Multiple Services behind one entrypoint. |
| TLS | Termination at the controller; cert-manager + Let's Encrypt for automation. |
| Annotations | Per-controller configuration. |
| Gateway API | Modern successor to Ingress; adopt going forward. |
| AWS LB Controller | Real ALBs from Ingress, AWS-native features. |

Next: [3.7 ConfigMaps and Secrets](./07-config-and-secrets.md).
