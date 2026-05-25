# 3.7 — ConfigMaps and Secrets

> 12-factor says config lives outside the code. K8s gives you two primitives: **ConfigMap** for non-sensitive config, **Secret** for sensitive. Both are mounted into Pods as env vars or files. Both are *not* magic — Secrets are base64-encoded, not encrypted. Treat them as a "this is sensitive" marker, then use a real secret store for actual encryption.

## ConfigMaps

A ConfigMap is a key-value map of config data.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: info
  FEATURE_FLAGS: '{"new-checkout":true,"dark-mode":false}'
  config.yaml: |
    server:
      timeout: 30s
      pool_size: 10
    cache:
      ttl: 5m
```

Each entry is a string. Files (multi-line) are also strings.

## Consuming ConfigMaps in Pods

### As environment variables

```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    env:
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: LOG_LEVEL
    envFrom:
    - configMapRef:
        name: app-config       # all keys as env vars
```

### As files

```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    volumeMounts:
    - name: config
      mountPath: /etc/app
  volumes:
  - name: config
    configMap:
      name: app-config
```

Each key in the ConfigMap becomes a file: `/etc/app/LOG_LEVEL` containing "info", `/etc/app/config.yaml` containing the YAML, etc.

For specific files only:

```yaml
volumes:
- name: config
  configMap:
    name: app-config
    items:
    - key: config.yaml
      path: config.yaml
```

## Secrets

Same shape as ConfigMap, but values are base64-encoded:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-creds
type: Opaque
data:
  username: YWRtaW4=          # base64 "admin"
  password: cGFzc3dvcmQxMjM=  # base64 "password123"
```

Or `stringData` (lets you write plain text, K8s encodes):

```yaml
stringData:
  username: admin
  password: password123
```

### Consuming Secrets

Same patterns as ConfigMaps:

```yaml
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-creds
      key: password

volumeMounts:
- name: secrets
  mountPath: /run/secrets
  readOnly: true
volumes:
- name: secrets
  secret:
    secretName: db-creds
    defaultMode: 0400          # owner read-only
```

Mounting as files is often preferred — the secret isn't visible in `kubectl exec ... env` or `/proc/$pid/environ`.

## Secret types

K8s recognizes special types beyond `Opaque`:

```yaml
type: kubernetes.io/tls           # TLS cert + key (Ingress)
type: kubernetes.io/dockerconfigjson   # Registry credentials
type: kubernetes.io/basic-auth     # Username + password
type: kubernetes.io/ssh-auth       # SSH key
type: kubernetes.io/service-account-token   # SA token (auto-created)
```

These don't add encryption — they're just metadata for tooling.

## Secrets are NOT encrypted at rest by default

The single most important thing to know.

K8s stores Secrets in etcd as **base64-encoded plain text**. Anyone with etcd access (or kubectl get-secret access) reads them in plain text.

To actually encrypt:

1. **Enable etcd encryption at rest.** Managed K8s usually does this for you; verify.
2. **Use a KMS provider** for encryption keys (AWS KMS, GCP KMS, Azure Key Vault, HashiCorp Vault).
3. **For real secrets, use a dedicated secret manager** outside K8s and fetch at runtime.

### The dedicated-secret-manager pattern

Modern best practice:

```
   App Pod  ──▶  fetches secret from  ──▶  AWS Secrets Manager
                                                │
                                                ▼
                                          (encrypted at rest by AWS,
                                           rotated automatically)
```

Tools that integrate this with K8s:

- **External Secrets Operator** — syncs AWS Secrets Manager / Vault / GCP Secret Manager → K8s Secrets.
- **Secrets Store CSI Driver** — mounts secrets from external stores directly into Pods.
- **AWS Secrets Manager Sidecar / IRSA** — app uses IAM role to call AWS API directly.
- **Vault Agent Injector** — Vault sidecar injects secrets.

The goal: secrets never live in Git, ConfigMap, or even raw K8s Secret. K8s Secrets are a transient mount; the source of truth is the secret manager.

## ConfigMap and Secret hot-reload

Files mounted as volumes update when the ConfigMap/Secret changes (usually within a minute, eventual). Env vars do *not* update — they're set at Pod start.

For env-var-based config, you must restart Pods after a ConfigMap change. Tools like **Reloader** annotate Deployments to roll automatically on ConfigMap/Secret update.

```yaml
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```

## 12-factor config patterns

The classic pattern:

```yaml
# ConfigMap: non-sensitive, per-environment
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: info
  PORT: "8080"
  DATABASE_HOST: db.example.com

# Secret: sensitive
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  DATABASE_PASSWORD: ...

# Deployment uses both
spec:
  containers:
  - name: app
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: app-secrets
```

Now the app reads env vars; the ConfigMap/Secret is per-environment.

## Multiple environments

Per-environment overlays via Kustomize:

```
   manifests/
   ├── base/
   │   ├── deployment.yaml
   │   ├── service.yaml
   │   └── kustomization.yaml
   ├── overlays/
   │   ├── dev/
   │   │   ├── kustomization.yaml
   │   │   └── configmap.yaml
   │   ├── staging/
   │   │   ├── kustomization.yaml
   │   │   └── configmap.yaml
   │   └── prod/
   │       ├── kustomization.yaml
   │       └── configmap.yaml
```

```yaml
# overlays/prod/kustomization.yaml
resources:
- ../../base
configMapGenerator:
- name: app-config
  literals:
  - LOG_LEVEL=warn
  - DATABASE_HOST=prod-db.example.com
```

`kubectl apply -k ./overlays/prod` deploys the prod variant.

Helm is the alternative (templating-based; more flexible but more complex).

## ImagePullSecrets

A common Secret type — credentials to pull from private registries:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=myreg.com \
  --docker-username=user \
  --docker-password=password \
  --docker-email=email
```

```yaml
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: myreg.com/myorg/api:v1
```

For cloud-managed K8s, prefer **workload identity / IRSA** — node IAM role authenticates to ECR; no secret needed.

## Best practices

- **Never commit Secrets to Git in plain text.** Even base64 — it's *not* secret.
- **Use SealedSecrets / SOPS / ExternalSecrets for GitOps.** Encrypted in Git, decrypted by cluster.
- **Mount Secrets as files when possible.** Env vars leak more.
- **Set `defaultMode: 0400` on secret volumes.** Owner read-only.
- **Use IRSA / Workload Identity** in cloud K8s — eliminate static credentials.
- **Rotate.** Either via secret manager auto-rotation, or operator-driven.
- **Restrict access via RBAC.** Not everyone with cluster access should read Secrets. `get`/`list` permissions on `secrets` are sensitive.

## SealedSecrets and SOPS

For GitOps without leaking secrets:

**SealedSecrets** (Bitnami) — encrypt a Secret using the cluster's public key; commit the encrypted form; controller decrypts in cluster.

```bash
kubeseal -f secret.yaml -o yaml > sealed-secret.yaml
```

**SOPS** (Mozilla) — encrypts YAML/JSON values with KMS keys. Combined with Helm-secrets or Kustomize-sops.

Both let you commit encrypted secrets to Git safely. SealedSecrets is simpler; SOPS is more flexible and works outside K8s too.

## Common pitfalls

- **Believing "Secret" means encrypted.** It's base64; treat as cleartext.
- **Committing `kubectl get secret -o yaml` output to Git.** That's the cleartext.
- **Mounting all of `secrets/` when one key needed.** Use `items:` to narrow.
- **Forgetting `defaultMode`.** Mode 0644 lets sidecars read your secret.
- **Restarting after ConfigMap change forgotten.** Env vars cached at Pod start. Use Reloader or mount as files.
- **ConfigMap > 1 MB.** etcd limit. Split or move to file storage / S3.
- **Per-pod / per-replica unique config.** Don't. Use DownwardAPI to get pod name / IP at runtime.

## DownwardAPI

A way to expose Pod metadata to the container:

```yaml
env:
- name: POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
- name: POD_NAMESPACE
  valueFrom:
    fieldRef:
      fieldPath: metadata.namespace
- name: POD_IP
  valueFrom:
    fieldRef:
      fieldPath: status.podIP
```

Useful for logging, metrics ("which pod produced this log line?"), and a few clustering protocols.

## Summary

| Resource | For |
|---|---|
| **ConfigMap** | Non-sensitive config. Mount as env or files. |
| **Secret** | Sensitive config. base64, not encrypted. |
| **External secret store** | Real encryption + rotation. Sync via External Secrets Operator. |
| **SealedSecret / SOPS** | Encrypted secrets in Git. |
| **DownwardAPI** | Pod metadata to container. |

Best practice in one line: **ConfigMap for config, Secret as a transient mount, real secrets in a secret manager outside K8s.**

Next: [3.8 Volumes and Persistent Storage](./08-volumes-and-storage.md).
