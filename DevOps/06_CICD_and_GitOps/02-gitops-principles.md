# 6.2 — GitOps: Principles and Practice

> **GitOps** is the philosophy of using **Git as the single source of truth** for both application code and infrastructure / deployment state. Every change is a commit; the system continuously reconciles itself with the Git state. No more "kubectl edit in prod and forget to update the repo." This chapter is the principles (synthesised from the Jenkins X course's "Ten Commandments" and modernized) and how they map to today's tools (ArgoCD, Flux).

## The core idea in one sentence

```
   Git contains the desired state of the world.
   An agent in the cluster continuously makes reality match.
```

If you change Git, the cluster changes. If someone changes the cluster directly, the agent reverts it (or alerts). Git is the truth.

This contrasts with traditional "push-based" CI/CD where the pipeline calls `kubectl apply` and you hope it worked.

## The pull-based model

```
   Pull-based (GitOps):

   Developer  ──commit──▶  Git repo  ◀──poll──  Agent in cluster
                                                      │
                                                      ▼
                                              Apply to cluster
```

The agent (ArgoCD, Flux) lives *in* the cluster, periodically (or on webhook) pulls the latest desired state from Git, and applies. If the cluster drifts, the agent corrects.

Compare push-based:

```
   Push-based (traditional CI/CD):

   Developer ──commit──▶ Git repo ──build──▶ CI ──kubectl apply──▶ Cluster
                                                                       │
                                                              (drift undetected)
```

CI has credentials to the cluster; if CI is down, deploys are blocked; the cluster has no idea what's "supposed to" be running.

Pull-based wins on: drift detection, security (no cluster credentials in CI), reliability (agent recovers from transient failures).

## The principles (refined)

The Jenkins X course lists "Ten Commandments of GitOps." Distilled and modernized:

### 1. Git is the only source of truth

All app code, manifests, config, infrastructure definitions live in Git. Anything not in Git doesn't exist.

If a value isn't in Git, you can't:

- Review its change.
- Roll back to a previous version.
- Reconstruct the system.

### 2. Declarative, idempotent state

Express *what* you want, not *how* to get there. Kubernetes manifests are inherently declarative. So are Terraform, CloudFormation, CDK.

Imperative scripts (do step A, then B, then C) break when re-run. Declarative ("here's the final state") can be applied many times safely.

### 3. Every change is a commit

The *only* way to change production is to commit to Git. No SSH-and-edit. No `kubectl edit` for a hotfix.

Practically:

- Developers PR changes to a manifest repo.
- Reviewers approve.
- Merge → agent picks up → cluster converges.
- Audit trail is the Git history.

### 4. Communication is asynchronous

You push a change; the agent acks; the actual converge happens later. You don't block on "is it deployed yet?" — you observe.

This is event-driven thinking applied to infrastructure.

### 5. Processes run as long as needed, no longer

Cluster workloads scale to zero when idle. CI builds run in ephemeral pods. Infrastructure is rebuilt from declarative state, not manually maintained.

### 6. Binaries in registries, configs in Git

Code, manifests, configs → Git. Built binaries (container images, Helm charts, libraries) → registries.

Don't store binaries in Git (large, can't diff). Don't store config in registries (no review, no history).

### 7. Environment state per-environment branch or repo

```
   manifests-repo/
     ├── envs/
     │   ├── dev/
     │   ├── staging/
     │   └── prod/
```

Or separate repos per env. Or one repo with branches. The point: you can reconstruct "what was running in prod on 2026-04-12" from a single Git ref.

### 8. Same coding practices for envs as for code

Promotion from staging to prod is a PR. Reviewed, approved, merged. Not a click in a UI.

This is the killer feature — your infrastructure change history looks just like your code change history.

### 9. Webhooks-only writes

Humans don't apply manifests directly. Webhooks (Git → agent) are the only path to changes in the cluster.

Disable direct cluster access for application changes. Reserve `kubectl edit` for emergency.

### 10. APIs everywhere

The whole stack must be programmable. Manual UI steps break automation. If a tool can't be driven by an API, it has no place in your GitOps stack.

## Repository layout patterns

### Mono-repo

One repo for everything (apps + manifests). Simple. Works for small teams.

```
   my-app/
     ├── src/                  # app code
     ├── manifests/            # K8s YAML
     │   ├── base/
     │   └── overlays/
     │       ├── dev/
     │       ├── staging/
     │       └── prod/
     └── .github/workflows/    # CI
```

### App repo + manifest repo

App code and deploy state separated.

```
   my-app/                       my-app-manifests/
     ├── src/                      ├── dev/
     ├── Dockerfile                ├── staging/
     └── .github/workflows/        └── prod/
         (builds image, updates
          manifest repo with tag)
```

CI builds the image and opens a PR in the manifest repo to update the tag. ArgoCD applies from the manifest repo.

Pros: clean separation of concerns. Cons: more repos to manage.

### Mono-repo for manifests, per-service for code

Often the best for medium organizations. Each app is its own repo (clean ownership); deploy state is one big repo (cluster-level view).

## Common GitOps tools

### ArgoCD

CNCF graduated. The most popular.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: api
spec:
  source:
    repoURL: https://github.com/myorg/manifests
    path: prod/api
    targetRevision: HEAD
  destination:
    server: https://kubernetes.default.svc
    namespace: api-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

This Application points ArgoCD at a directory in a manifest repo. ArgoCD reads it, computes desired vs current, applies changes.

Strengths:

- Excellent UI for diffing desired vs current.
- Multi-cluster.
- Hooks (pre-sync, post-sync, sync-fail).
- Sync waves (ordered application).

### Flux

The other major CNCF GitOps tool. More modular (Source, Kustomize, Helm, Notification controllers).

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: manifests
spec:
  interval: 1m
  url: https://github.com/myorg/manifests
  ref:
    branch: main

---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: api
spec:
  interval: 5m
  path: ./prod/api
  prune: true
  sourceRef:
    kind: GitRepository
    name: manifests
```

Strengths:

- Lighter weight than ArgoCD.
- Better Helm integration.
- Push-via-notification model.

ArgoCD vs Flux is mostly preference. Both work; pick one and stay.

### Other patterns

- **Jenkins X** — full GitOps platform; this is what the source course teaches. Largely superseded by ArgoCD + Tekton.
- **Werf** — GitOps-friendly build + deploy.
- **Spinnaker** — Netflix's deployment platform; rich features; heavy.

## A complete GitOps flow

```
   1. Developer commits code change
   2. Push to GitHub
   3. GitHub Actions builds + tests + pushes image to ECR with tag sha-abc123
   4. Same workflow updates manifests-repo: pr to bump image tag in dev/api/deployment.yaml
   5. PR auto-approved (dev) or human-approved (prod)
   6. Merge to main
   7. ArgoCD detects change (webhook or poll), pulls new manifest
   8. ArgoCD applies to cluster
   9. K8s rolling update happens
   10. ArgoCD reports sync status; alerts on failure
```

Total time: minutes.

## Promoting between environments

A common pattern using a manifest repo:

```
   manifests/
     ├── envs/
     │   ├── dev/api/values.yaml     image: api:abc123
     │   ├── staging/api/values.yaml image: api:abc123  ← promoted from dev
     │   └── prod/api/values.yaml    image: api:xyz789  ← still old version
```

Promotion = bump the image tag in the next env's values file.

Automated:

```yaml
# CI on successful dev tests:
- run: |
    cd manifests
    sed -i "s/api:.*$/api:${{ github.sha }}/" envs/staging/api/values.yaml
    git commit -am "promote api to ${{ github.sha }} → staging"
    gh pr create --base main --title "Promote api to staging"
```

The PR is the audit trail. Reviewer approves → merge → ArgoCD applies → staging updates.

For prod, often the same flow but the PR needs explicit human approval.

## Drift detection and self-healing

ArgoCD continuously diffs desired (Git) vs actual (cluster). If they diverge:

- **Manual mode**: alert; human resolves.
- **Auto-sync, no self-heal**: apply changes from Git, but don't undo manual cluster changes.
- **Auto-sync + self-heal**: revert any manual change to match Git.

For production, self-heal is opinionated:

- Pro: cluster always matches Git. No "snowflakes."
- Con: in-incident manual fixes get reverted. Need to disable self-heal during incident response.

A reasonable default: auto-sync on, self-heal off. Use audit dashboards to detect drift; revert via PR.

## Secrets in GitOps

You can't commit secrets to Git in plain text. Options:

- **SealedSecrets (Bitnami)** — encrypted with cluster's public key; commit safely; cluster decrypts.
- **SOPS + KMS** — encrypt values; controller decrypts via KMS (Mozilla SOPS + Flux/ArgoCD integration).
- **External Secrets Operator** — sync from AWS Secrets Manager / Vault into K8s Secrets at runtime.

Chapter 3.7 covered these. The right answer for GitOps: secrets *referenced* in Git, *stored* in a real secret manager.

## Common pitfalls

- **Manual `kubectl apply` in prod.** Defeats the whole purpose.
- **Manifest repo split that creates merge conflicts.** Each service its own folder; rare conflicts.
- **No environment isolation.** Dev manifests accidentally apply to prod.
- **GitOps for everything, even one-off scripts.** GitOps is for *state*, not commands.
- **Sync waves abused.** Trying to coordinate deploys via wave numbers — too clever; use Helm hooks or separate Applications.
- **Self-heal during incidents.** Lock or disable when fighting fires.
- **Pruning enabled with brittle ownership labels.** ArgoCD prune deletes resources not in Git — careful with cross-Application overlaps.
- **Secrets in Git in cleartext.** Use SealedSecrets / SOPS / External Secrets.

## When GitOps doesn't fit

- **Pure serverless stacks.** Lambda/SAM/Terraform-driven workflows don't always benefit from in-cluster GitOps agents. The pattern still holds (Git → CI → deploy), just without ArgoCD.
- **One-off operational tasks** (DB migrations, data backfills). These are workflow runs, not state. Use a job queue or pipeline, not GitOps.
- **Very small teams / projects.** GitOps overhead may exceed value. A `kubectl apply` from CI is fine until scale demands more.

## Summary

| Principle | One-line |
|---|---|
| Git = source of truth | Everything in Git. |
| Declarative | What, not how. |
| Pull-based | Agent in cluster pulls; no cluster credentials in CI. |
| Continuous reconciliation | Drift auto-detected / corrected. |
| Async + APIs everywhere | Event-driven, programmable. |
| Per-env state | Reconstructable from Git ref. |

Tools: **ArgoCD or Flux** for K8s. Same principles apply to other declarative systems (Terraform Cloud, Atlantis).

GitOps is the modern default for K8s-based platforms. Adopt it once your manifests exceed a handful of resources.

Next: [6.3 Pipeline Patterns](./03-pipeline-patterns.md).
