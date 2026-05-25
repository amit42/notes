# 2.6 — Registries and Image Distribution

> A registry is the content-addressable store that holds images. Without one, every machine that runs your container has to build the image from source — slow, brittle, irreproducible. With one, builds happen once (in CI) and a binary identical image is pulled wherever it needs to run.

## What a registry actually is

A registry is **a server that speaks the OCI Distribution Spec** — an HTTP API for uploading and downloading content-addressable blobs (layers) plus a manifest that ties them together. That's it; the rest is policy (auth, retention, scanning, replication).

```
   docker push myreg.com/foo/bar:v1
        │
        │ 1. PUT manifest /v2/foo/bar/manifests/v1
        │ 2. PUT each layer to /v2/foo/bar/blobs/uploads/...
        │    (only ones the registry doesn't already have)
        ▼
   ┌──────────────────────────────────────┐
   │  Registry                            │
   │   blobs: sha256:abc..., sha256:def...│
   │   manifests: foo/bar:v1 → [list of   │
   │              blob digests + config]  │
   └──────────────────────────────────────┘
```

Layers are deduplicated globally — two images sharing the same `python:3.12-slim` base store one copy of the base layers in the registry.

## The main registries

| Registry | Hosted by | Strengths |
|---|---|---|
| **Docker Hub** | Docker, Inc. | Free public images; community standard for OSS. |
| **GitHub Container Registry (GHCR)** | GitHub | Free for public; integrated with Actions; tight repo-IAM. |
| **AWS ECR** | AWS | Private, IAM-integrated, regional; built-in scanning. |
| **GCP Artifact Registry** | Google | Multi-format (Docker, Maven, npm, etc); IAM-integrated. |
| **Azure Container Registry (ACR)** | Microsoft | Multi-region replication; ACR Tasks. |
| **Harbor** | Self-hosted, CNCF | Full-featured OSS; scanning, replication, signing. |
| **Quay** | Red Hat | OSS-friendly; granular permissions; vuln scanning. |

For a typical AWS workload, ECR is the default. For multi-cloud or self-hosted, Harbor is the modern choice.

## Tagging strategies

A tag is a mutable pointer to a manifest. Conventions matter:

### Semantic versioning

```
v1.2.3            # exact
v1.2              # latest patch in 1.2.x
v1                # latest minor in 1.x
latest            # latest overall (dangerous)
```

For releases of an internal service or library, semver is a fit.

### Git-derived

```
git-abc123        # commit SHA, fully immutable
git-abc123-dirty  # uncommitted changes during build
main-abc123       # branch + SHA
```

For continuously-deployed services. Every commit gets a unique tag; deploy = update the tag in the manifest.

### Date + build

```
2026.05.25-1234    # date + build number
nightly             # rolling nightly
```

### Combined

```
v1.2.3-git-abc123
v1.2.3-amd64
v1.2.3-arm64
```

The pragmatic rule: **at least one immutable tag per build**, optionally a moving tag like `latest` or `v1` for convenience.

## The `latest` tag

A misnomer. `latest` is just a tag — Docker doesn't update it for you; whoever pushes can set it. Conventions:

- For OSS images on Docker Hub, `latest` usually means "current stable."
- For your own images, never deploy `latest` to production. Always pin.

If a CI accidentally pushes a bad image with `:latest`, and your production deploys `:latest`, you've shipped a bug. Pin tags or digests.

## Pulling and pushing

```bash
# Pull
docker pull nginx:1.25
docker pull myreg.com/foo/bar:v1.2.3

# Push (must be logged in)
docker login myreg.com
docker tag local-image:v1 myreg.com/foo/bar:v1.2.3
docker push myreg.com/foo/bar:v1.2.3

# Pull by digest (immutable)
docker pull nginx@sha256:abc123...
```

The image name format:

```
[registry/][namespace/]repository[:tag][@digest]
```

`nginx` is shorthand for `docker.io/library/nginx:latest`.

## Authentication

Each registry has its own auth model:

- **Docker Hub:** username + access token (passwords deprecated).
- **ECR:** AWS IAM credentials. `aws ecr get-login-password | docker login ...`. Tokens expire every 12 hours; CI re-logs in each run.
- **GHCR:** GitHub PAT or `GITHUB_TOKEN` in Actions.
- **GCP / Azure:** OIDC / service account based.

For K8s clusters pulling from private registries, you'll create an `imagePullSecret` — a Secret holding the registry credentials.

## Multi-architecture images

A single tag can map to multiple architectures via a manifest list:

```
   nginx:1.25 (manifest list)
   ├── linux/amd64 → sha256:abc...
   ├── linux/arm64 → sha256:def...
   └── linux/arm/v7 → sha256:ghi...
```

When you `docker pull` on an ARM Mac, Docker picks the arm64 image automatically.

Build for multiple archs with `buildx`:

```bash
docker buildx create --use
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myreg.com/foo/bar:v1 \
  --push .
```

In 2026, Apple Silicon laptops and ARM-based cloud instances (AWS Graviton) make multi-arch table-stakes.

## Image signing and provenance

Signing answers "who built this image?" Provenance answers "from what source?" Both became mainstream after Sigstore (2022).

### Cosign

```bash
cosign sign myreg.com/foo/bar:v1
cosign verify --certificate-identity=... myreg.com/foo/bar:v1
```

Keyless signing via OIDC (Sigstore Fulcio) is the modern default — no keys to manage.

### SLSA provenance

Build systems (GitHub Actions with `slsa-framework`) attach a signed attestation of "this image was built from this git commit by this workflow." Verifiable downstream — anyone can prove the image came from the source they expect.

For regulated industries (supply-chain security), signing + provenance + admission controller (Sigstore policy controller in K8s) blocks unsigned images.

## Vulnerability scanning

Every serious registry scans images for known CVEs. Triggered on push:

```
   Push image → registry scans layers against CVE DB
                ├── critical?  →  reject / alert
                └── lower?     →  report, allow
```

Tools:

- **Trivy** (Aqua) — fast, free, broadly used.
- **Snyk Container** — paid, deep policy.
- **Docker Scout** — built into Docker Desktop.
- **ECR / ACR / GCR built-in scanning**.

For a serious team:

1. Run Trivy in CI on every PR. Fail builds on new critical/high vulns.
2. Use built-in scanning in the registry as a second line.
3. Have a process to triage / fix old vulns weekly.

## Caching and pull-through proxies

In a busy team, many CI jobs pull `node:20-alpine`, paying egress and time each time. Solutions:

- **Pull-through cache.** A local registry that caches upstream images. Docker can run as one (`docker run -p 5000:5000 registry:2`).
- **ECR has a built-in pull-through cache** to Docker Hub, GitHub, Quay.
- **K8s nodes cache** locally — same image pulled to same node only once.

Saves real money in large CI fleets.

## Image lifecycle and retention

Registries grow without bound. Old images cost storage; some are kept for forensics/rollback.

Lifecycle policies:

```
   keep last 10 tagged images per repository
   delete untagged images > 30 days old
   keep all images matching tag prefix "v1.*"
```

Configure these on day one. Every cloud registry supports lifecycle rules; Harbor has retention policies; Docker Hub has limited free-tier retention.

## Private vs public images

For internal services, default to private. Public is for:

- OSS releases (your company's open-source library).
- Public demos.

Make a habit of pushing to private; promote to public only deliberately.

## A complete CI / registry workflow

```
   git push → GitHub
        │
        ▼
   GitHub Actions builds image with multi-stage Dockerfile
        │
        ├── tag: ghcr.io/org/app:git-${SHA}
        ├── tag: ghcr.io/org/app:v1.2.3 (on release tag)
        │
        ▼
   docker buildx push --platform linux/amd64,linux/arm64
        │
        ▼
   Sigstore signs the image with OIDC
        │
        ▼
   Trivy scans; pipeline fails on CRITICAL
        │
        ▼
   ArgoCD detects new tag in manifest repo, deploys to K8s
        │
        ▼
   K8s admission controller verifies signature before pulling
```

Each step is policy: every image deployed to prod was built by your CI from a known commit, scanned, signed, and pulled by digest.

## Common pitfalls

- **Pushing with `:latest` and deploying `:latest`.** A new push silently updates production.
- **Not pinning the registry's base images.** `FROM python:3.12-slim` updates monthly; pin by digest.
- **Forgetting to log in to private registries in K8s.** ImagePullBackOff — set up `imagePullSecrets`.
- **Building on amd64, deploying to arm64.** Container starts then immediately fails with `exec format error`.
- **No lifecycle policies.** TB of old images.
- **Storing credentials in CI logs.** Use OIDC where possible; don't `echo $TOKEN`.
- **Pulling Docker Hub from many nodes — rate-limited.** Anonymous pulls capped at 100/6h. Use a pull-through cache or auth.

## Summary

| Concept | One-line |
|---|---|
| Registry | Content-addressable store of images. |
| Tag | Mutable pointer to a manifest. Digest is immutable. |
| Manifest list | Multi-arch index. |
| Push / pull | HTTP API uploads / downloads layers. |
| Sign | Cosign + Sigstore for provenance. |
| Scan | Trivy in CI; built-in registry scanning. |
| Lifecycle | Set retention; cost adds up. |

Next: [2.7 Docker Security and Production Hygiene](./07-docker-security.md).
