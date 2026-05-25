# 6.5 — Modern Toolchain: GitHub Actions, ArgoCD, Flux, Tekton

> The source course (The DevOps Toolkit: Working with Jenkins X) was written when Jenkins X was the cutting edge of GitOps + K8s CI/CD. Today, Jenkins X is largely deprecated; the ecosystem has settled on a few clear winners. This chapter is the 2026 landscape — what you'd choose for a new project.

## The new normal in CI/CD

The 2020s saw a clear split between two layers:

- **CI** (build + test + package) — best done by code-collocated tools: GitHub Actions, GitLab CI, Bitbucket Pipelines.
- **CD** (deploy + reconcile) — best done by in-cluster GitOps agents: **ArgoCD** or **Flux**.

Jenkins X tried to be both. The market preferred separating concerns.

Jenkins, the original, is still alive but mostly used in legacy enterprise contexts.

## CI tools

### GitHub Actions

The default if your code is on GitHub. Tight integration with PRs, Issues, Releases.

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'npm' }
      - run: npm ci && npm test
```

**Strengths:**

- Marketplace of pre-built actions (thousands).
- Native GitHub integration (status checks, releases).
- Self-hosted runners or GitHub-hosted.
- Free tier generous for OSS.

**Weaknesses:**

- Vendor-locked to GitHub.
- Workflow complexity scales awkwardly.
- Limited reusability across organizations (composite actions + reusable workflows help but aren't perfect).

For most teams in 2026: GitHub Actions if you're on GitHub.

### GitLab CI

The default if your code is on GitLab.

```yaml
stages: [test, build, deploy]

test:
  stage: test
  image: node:20
  script: npm test

build:
  stage: build
  image: docker:24
  services: [docker:24-dind]
  script:
    - docker build -t myapp:$CI_COMMIT_SHA .
    - docker push myapp:$CI_COMMIT_SHA
```

Similar to GitHub Actions, with deeper integration into GitLab features (auto DevOps, security scanning built in, dashboards). Strong choice for self-hosted setups.

### CircleCI

A solid third-party CI. Notable: orbs (reusable config bundles), good UI, configuration validator.

For teams that don't use GitHub or want a higher-feature CI: CircleCI is a real option.

### Buildkite

Hybrid model: Buildkite hosts the orchestration; you run agents on your infrastructure. Good for teams with security requirements or specific hardware (custom runners, M-series Macs).

### Drone, Woodpecker, Concourse

Lighter-weight, self-hostable. Niche but valid.

### Jenkins (the original)

Still around. Plugin ecosystem is massive. But:

- UI-based pipelines (legacy).
- Jenkinsfile / Pipeline DSL works but feels dated.
- Operations are non-trivial.

In 2026: use only if you're already invested or have specific plugins you can't replace.

## CD / GitOps tools

### ArgoCD

The most popular GitOps for K8s. CNCF Graduated. Sponsored by Intuit / Akuity.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: api
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/manifests
    path: envs/prod/api
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: api
  syncPolicy:
    automated:
      prune: true
      selfHeal: false
    syncOptions:
      - CreateNamespace=true
```

**Strengths:**

- Great UI for visualizing app state.
- Sync waves, hooks, health checks.
- Multi-cluster (one ArgoCD manages many).
- Sub-projects: **Argo Rollouts** (canary/blue-green), **Argo Workflows** (general-purpose pipelines), **Argo Events** (event-driven triggers).

**Weaknesses:**

- Heavier than Flux.
- Sync logic can be opinionated.
- Multi-tenancy needs careful setup (Projects, RBAC).

### Flux

The other major GitOps tool. CNCF Graduated. Modular controllers (Source, Kustomize, Helm, Notification, Image-Update).

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: manifests
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/myorg/manifests
  ref: { branch: main }

---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: api
  namespace: flux-system
spec:
  interval: 5m
  path: ./envs/prod/api
  prune: true
  sourceRef:
    kind: GitRepository
    name: manifests
```

**Strengths:**

- Modular; you pick the controllers you need.
- Push notifications (less polling).
- Strong Helm support.
- Image-Update controller automates image bumps.

**Weaknesses:**

- Less polished UI (Weave GitOps adds one).
- More YAML to wire up vs ArgoCD's Application object.

### ArgoCD vs Flux: practical pick

They do similar things. Pick by:

- **Want a strong UI:** ArgoCD.
- **Want modular controllers and minimalism:** Flux.
- **Already on Argo Workflows or Rollouts:** ArgoCD.
- **Already on Flux's Image-Update / Helm:** Flux.

Both work. Migration between them is feasible. Most teams default to ArgoCD.

## Pipeline tools (cloud-native)

### Tekton

CNCF, K8s-native pipeline framework. Pipelines and tasks defined as K8s CRDs. Runs in your cluster.

```yaml
apiVersion: tekton.dev/v1beta1
kind: Pipeline
metadata:
  name: build-and-deploy
spec:
  tasks:
    - name: build
      taskRef:
        name: buildah
      params:
        - name: IMAGE
          value: myreg/api:$(params.revision)
    - name: deploy
      runAfter: [build]
      taskRef:
        name: kubectl-apply
```

**Strengths:**

- K8s-native, every concept is a resource.
- Reusable Task and Pipeline catalogs.
- Used by many CI/CD platforms (OpenShift Pipelines, Jenkins X uses Tekton under the hood, IBM Cloud).

**Weaknesses:**

- Verbose.
- Less mature ecosystem than GitHub Actions.
- Requires running it in your cluster.

For teams already on K8s with no GitHub dependency, Tekton is a credible alternative.

### Argo Workflows

The Tekton equivalent from the Argo project. DAG-based workflow engine. Similar to Tekton but with richer step-level features.

## Other notable tools

### Spinnaker

Netflix's deployment platform. Multi-cloud, sophisticated canary, baking AMIs. Heavyweight; common in larger enterprises.

### Harness

Commercial CD platform. Strong on AI-driven canary analysis. Used in regulated industries.

### CodeDeploy / CodePipeline (AWS)

AWS-native. CodeDeploy is solid for ECS/Lambda deploys with traffic-shifting. CodePipeline is workable but feels dated; most AWS-only teams use GitHub Actions + CodeDeploy.

### Octopus Deploy

Strong on Windows / .NET deployments. Niche elsewhere.

## A 2026 modern stack

For a new project:

```
   GitHub (code + Actions for CI)
        │
        ▼
   GitHub Actions:
     - Test
     - Build container image
     - Push to ECR / GHCR
     - Sign with cosign
     - Open PR in manifest repo to bump tag
        │
        ▼
   Manifest repo (Git)
        │
        ▼
   ArgoCD watches manifest repo
        │
        ▼
   Argo Rollouts handles canary deployment
        │
        ▼
   Prometheus + Argo Analysis verify metrics
        │
        ▼
   Cluster (EKS)
```

Or with Flux:

```
   GitHub Actions → push image with new tag
   Flux Image-Update detects new image, opens PR
   Flux Kustomize applies on merge
   Flagger handles canary with metrics
   Cluster
```

Both produce the same outcomes.

## Migration from Jenkins X

Jenkins X is mostly deprecated as of 2024. If you're on it:

1. Move CI to GitHub Actions / GitLab CI.
2. Move CD to ArgoCD or Flux.
3. Move pipelines (if you used Tekton-based Jenkins X v3) to standalone Tekton or Argo Workflows.
4. Keep the GitOps philosophy — that part transferred cleanly.

The "Ten Commandments of GitOps" from the source course are still right. The tooling moved.

## The deeper insight

The source course was right about one big thing: **GitOps as a philosophy outlived Jenkins X as a product.** The principles — Git as truth, declarative, idempotent, reconciliation-based, event-driven — are now the industry default. Tools are just current implementations.

When picking a new tool, ask:

- Does it follow declarative + reconciliation?
- Does it integrate with Git as the source?
- Does it expose APIs that other tools can drive?

If yes, you're in the modern paradigm.

## A note on simpler stacks

Not everyone needs the full GitOps + canary stack. For:

- **Small Heroku-style app** — Render / Fly / Vercel / Railway. They do CI/CD for you.
- **Mobile app** — Fastlane + GitHub Actions, deploy to TestFlight / Play Store.
- **Static site** — Cloudflare Pages, Netlify, Vercel. Push to Git, deployed.

The full Kubernetes + ArgoCD + Argo Rollouts stack is for teams running real production workloads at scale. Don't over-engineer.

## Common pitfalls

- **Picking the heaviest tool first.** Argo Rollouts when a rolling Deployment suffices.
- **Two CD tools fighting.** ArgoCD and Flux both managing the same resources. Pick one.
- **CI doing CD too.** `kubectl apply` from GitHub Actions in 2026 is a missed opportunity for GitOps.
- **Marketplace action sprawl.** Random third-party actions in your pipeline = supply chain risk. Pin SHA, prefer first-party.
- **Self-hosted runners with no security hygiene.** Compromised runner = compromised everything.
- **Continued Jenkins X usage.** Migrate; the community is mostly gone.

## Summary

| Layer | 2026 default |
|---|---|
| Code hosting | GitHub or GitLab |
| CI | GitHub Actions or GitLab CI |
| Registry | ECR / GHCR / GCR |
| CD (GitOps) | ArgoCD or Flux |
| Canary / progressive | Argo Rollouts or Flagger |
| Pipelines in cluster | Tekton or Argo Workflows |
| Multi-cloud deployment | Spinnaker or Harness |
| For tiny apps | Render / Fly / Vercel |

The toolchain matters less than the principles. Pick a coherent stack and apply GitOps + progressive delivery rigorously.

Next: [6.6 Progressive Delivery and Feature Flags](./06-progressive-delivery.md).
