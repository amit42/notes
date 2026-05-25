# 6.1 — The CI/CD Mental Model

> Continuous Integration, Continuous Delivery, Continuous Deployment — three related concepts often conflated. CI means "every commit is built and tested." CD-1 means "every passing commit is deployable on demand." CD-2 means "every passing commit is deployed automatically." This chapter is the vocabulary and the value of each.

## The three terms

```
   Commit ──▶ CI ──▶ Continuous Delivery ──▶ Continuous Deployment
                    (manual gate to deploy)   (auto deploy)
```

### CI — Continuous Integration

Every commit (or pull request) triggers an automated pipeline that:

1. **Builds** the code (compile, lint).
2. **Tests** (unit, integration, static analysis).
3. **Packages** an artifact (jar, container image, deployment bundle).
4. **Publishes** the artifact to a registry.

The benefit: integration problems are caught immediately, not at the end of a sprint. The build either passes or fails; the codebase is always in a known state.

### CD — Continuous Delivery

The artifact is always ready to deploy. Every passing build is, in principle, deployable to production. The actual deployment requires a manual gate (an approver clicks "deploy"), but everything technical is automated.

The benefit: deployments are routine, not events. Rollback is fast because you have a working previous version.

### CDeployment — Continuous Deployment

No manual gate. Every passing build deploys automatically. Possible because:

- Tests are trustworthy.
- Deploy strategies (canary, blue-green) catch regressions.
- Rollback is fast and automatic on alarm.

The benefit: lead time from commit to prod is minutes, not days. Engineers ship many times per day.

**Not every team needs continuous deployment.** Many production-grade systems use continuous delivery with manual gates for regulated reasons.

## Why CI/CD matters

The DORA research (State of DevOps reports) consistently shows: **elite teams deploy multiple times per day with low change-failure rates.** The path to that is automation, small changes, fast feedback.

Translated to practical impact:

- **Smaller changes per deploy** → easier to debug when something goes wrong.
- **More frequent deploys** → less batching, less merge pain.
- **Faster feedback** → bugs caught in minutes, not weeks.
- **Confidence to refactor** → tests cover regression.

The opposite — long-lived branches, big merge events, manual QA cycles, deploy on Fridays — is where teams get stuck.

## The classic pipeline

```
   ┌───────┐  ┌────────┐  ┌──────┐  ┌────────┐  ┌────────┐  ┌──────┐  ┌──────┐
   │ Commit│─▶│  Lint  │─▶│Build │─▶│  Test  │─▶│ Scan   │─▶│Package│─▶│Deploy│
   └───────┘  └────────┘  └──────┘  └────────┘  └────────┘  └──────┘  └──┬───┘
                                                                          │
                                                                  ┌───────▼────────┐
                                                                  │ Smoke / Canary │
                                                                  └───────┬────────┘
                                                                          │
                                                                  ┌───────▼────────┐
                                                                  │ Promote / Rollback│
                                                                  └────────────────┘
```

Each stage gates the next. A failure stops the pipeline; somebody investigates.

## Stages in detail

### Build

Compile, transpile, generate. For a containerized app:

```yaml
- docker buildx build --platform linux/amd64,linux/arm64 -t myapp:${SHA} .
```

Should be deterministic — same source produces same artifact. Helps caching, reproducibility, supply-chain audits.

### Lint

Static checks. Catch the obvious without running code.

- Language linters: ESLint, Pylint, golangci-lint, ktlint.
- Format: Prettier, Black, gofmt.
- Type check: mypy, tsc.
- Infra: tflint, kube-linter, kubescore.

Fast. Run on every commit.

### Test

Multiple layers:

- **Unit tests** — fastest; ms-seconds each.
- **Integration tests** — touching DB, cache, etc.
- **Contract tests** — verify API expectations.
- **End-to-end tests** — full stack, slowest.

Pyramid: many unit, fewer integration, few e2e. Run units on every commit; e2e nightly or pre-prod.

### Security scans

- **Container image scan** (Trivy, Snyk) — known CVEs.
- **SAST** (Semgrep, CodeQL, Snyk Code) — code-level patterns.
- **Dependency scan** (Dependabot, Renovate, Snyk) — third-party CVEs.
- **Secrets scan** (gitleaks, trufflehog) — credentials in code.
- **IaC scan** (tfsec, checkov, kube-bench) — infra misconfig.

Run as policy gates — fail on critical, warn on high.

### Package

Produce the deploy artifact:

- Container image pushed to registry.
- jar/zip/binary uploaded to artifact store.
- Helm chart packaged.

Tag immutably (semver, git SHA, build number).

### Deploy

Apply manifests / call API to deploy. Modes:

- **Imperative** (kubectl set image, ECS update-service) — quick but un-Git-tracked.
- **Declarative IaC** (apply Helm chart, Terraform plan/apply).
- **GitOps** (commit manifest to repo; ArgoCD/Flux applies). Most modern.

### Verify

After deploying, prove it works:

- Health checks pass.
- Smoke tests succeed.
- Key metrics (latency, error rate) within thresholds.
- Canary metrics good before promoting.

If verification fails: auto-rollback or page a human.

## Environments

A typical promotion path:

```
   dev      ──▶  staging  ──▶  prod
   (commit)     (PR merge)   (release tag / time / manual)
   auto-deploy   auto-deploy   auto or gated
```

Or more elaborately:

```
   dev → staging → canary → 10% prod → 50% prod → 100% prod
```

Each environment runs the same code, with environment-specific config. The artifact is the same; only ConfigMaps / Secrets / DNS differ.

## Branching strategies and CI/CD

### Trunk-based (recommended)

Short-lived branches; merge to main daily; feature flags for incomplete work.

- Easiest CI: every push to main builds and deploys.
- Fewest merge headaches.
- Encourages small, frequent commits.

### Gitflow (legacy)

Long-lived develop branch, release branches, hotfix branches, main.

- Heavyweight; merge pain.
- Compatible with CI but doesn't really do CD.
- Use only if a team can't do trunk-based (regulated release schedules, etc).

### GitHub Flow

Feature branches off main; PRs gate merge; deploy from main.

- Middle ground.
- Common at GitHub-hosted projects.

The 2026 default: trunk-based with PR gates and feature flags for risky work.

## Pipelines as code

Every modern CI/CD has its pipeline definition in code, in the repo:

```
   .github/workflows/ci.yml         # GitHub Actions
   .gitlab-ci.yml                   # GitLab CI
   Jenkinsfile                      # Jenkins
   .circleci/config.yml             # CircleCI
   .buildkite/pipeline.yml          # Buildkite
   azure-pipelines.yml              # Azure DevOps
   bitbucket-pipelines.yml          # Bitbucket
```

This is non-negotiable. UI-defined pipelines (older Jenkins) don't scale; they're a black box.

## A complete starter pipeline (GitHub Actions)

```yaml
name: CI / CD
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run build

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # for OIDC
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::1234:role/github-deploy
          aws-region: us-east-1
      - uses: aws-actions/amazon-ecr-login@v2
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: |
            1234.dkr.ecr.us-east-1.amazonaws.com/api:${{ github.sha }}
            1234.dkr.ecr.us-east-1.amazonaws.com/api:latest
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: 1234.dkr.ecr.us-east-1.amazonaws.com/api:${{ github.sha }}
          severity: CRITICAL
          exit-code: 1

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::1234:role/github-deploy
          aws-region: us-east-1
      - run: |
          aws ecs update-service \
            --cluster staging \
            --service api \
            --force-new-deployment

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::1234:role/github-deploy
          aws-region: us-east-1
      - run: |
          aws ecs update-service \
            --cluster prod \
            --service api \
            --force-new-deployment
```

A real pipeline: test → build → scan → deploy staging → deploy prod (gated via GH Environments approval).

## Build artifacts: same build, many envs

A core principle: **build once, deploy many.**

```
   Build:   image tagged sha-abc123
              │
              ├── deploy to dev
              ├── deploy to staging
              └── deploy to prod
```

The same image runs in all environments. Differences live in config. This guarantees the prod-running artifact is the same one that passed staging tests.

The anti-pattern: rebuilding the image for prod from the same source — small differences (cache, toolchain version, race) can cause "passed in staging, failed in prod" bugs.

## Build caching

CI minutes are expensive. Without caching, every build pulls all deps, recompiles everything.

- **Layer cache** in Docker builds.
- **Dependency cache** (`actions/cache` for npm/pip/maven).
- **Test result cache** (turbo, nx, bazel, gradle).
- **Buildx cache** to remote registry.

Good cache strategy can cut CI time 5-10x.

## Common pitfalls

- **Slow CI.** > 15 min from commit to deploy = developers context-switch. Optimize aggressively.
- **Flaky tests.** Tolerated flakiness erodes trust in CI. Fix or remove.
- **Manual steps.** "Click here, then run this, then SSH there." Every manual step is a future incident.
- **No staging environment.** Or staging != prod. Bugs slip through.
- **Build artifacts rebuilt per environment.** Different environments may have subtly different builds.
- **Long-lived feature branches.** Merge hell. Trunk-based or feature flags.
- **Deploy on Friday.** Or just before holidays. Reduces visibility / fix bandwidth.

## Summary

| Concept | One-line |
|---|---|
| CI | Every commit builds and tests. |
| CD (delivery) | Every passing commit is deployable on demand. |
| CDeployment | Every passing commit auto-deploys. |
| Pipeline | Build → test → scan → package → deploy → verify. |
| Build once, deploy many | Same artifact across envs. |
| Pipelines as code | Versioned, reviewed like any code. |
| Trunk-based + feature flags | Modern default. |

Next: [6.2 GitOps — Principles and Practice](./02-gitops-principles.md).
