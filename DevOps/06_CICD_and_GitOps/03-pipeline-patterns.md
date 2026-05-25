# 6.3 — Pipeline Patterns

> Building a CI/CD pipeline isn't writing one big YAML file — it's composing recognizable patterns. Once you've seen them, designing a new pipeline becomes "which patterns do I need?" instead of "where do I start?" This chapter catalogs the patterns that recur in production-grade pipelines.

## Pattern 1: Fan-out / fan-in

Independent jobs run in parallel; a final job aggregates results.

```
                    ┌──▶ Lint  ───┐
   trigger ────┬───▶│              ├─▶ Build ─▶ Test ─▶ Deploy
               ├───▶│  Test (unit)│
               └───▶│  Security scan ─┘
```

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]
  test:
    runs-on: ubuntu-latest
    steps: [...]
  scan:
    runs-on: ubuntu-latest
    steps: [...]
  build:
    needs: [lint, test, scan]   # wait for all three
    runs-on: ubuntu-latest
    steps: [...]
```

Parallelism = faster pipeline. Three 5-min jobs in parallel = 5 min total, not 15.

## Pattern 2: Matrix builds

Run the same workflow across multiple combinations (versions, OSes, architectures).

```yaml
jobs:
  test:
    strategy:
      matrix:
        node: [18, 20, 22]
        os: [ubuntu-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with: { node-version: '${{ matrix.node }}' }
      - run: npm test
```

6 jobs run in parallel. Common for libraries supporting multiple versions or for cross-platform code.

## Pattern 3: Caching dependencies

Without caching, every CI run fetches `node_modules` / pip wheels / maven jars from scratch.

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'     # auto-cache npm

- uses: actions/cache@v4
  with:
    path: ~/.gradle/caches
    key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*') }}
```

5-10x speedup on subsequent builds. Watch cache size and eviction.

For Docker builds:

```yaml
- uses: docker/build-push-action@v5
  with:
    cache-from: type=registry,ref=myreg/myapp:buildcache
    cache-to: type=registry,ref=myreg/myapp:buildcache,mode=max
```

Layer cache stored in registry; shared across CI runners.

## Pattern 4: Path filtering / change detection

Only run jobs when relevant files changed.

```yaml
on:
  pull_request:
    paths:
      - 'src/**'
      - 'tests/**'
      - 'package.json'
      - '.github/workflows/ci.yml'
```

Or with a tool like `dorny/paths-filter` for in-job branching:

```yaml
- uses: dorny/paths-filter@v3
  id: changes
  with:
    filters: |
      api: src/api/**
      web: src/web/**

- if: steps.changes.outputs.api == 'true'
  run: ./test-api.sh

- if: steps.changes.outputs.web == 'true'
  run: ./test-web.sh
```

Saves time in mono-repos. Don't run the whole pipeline for a README change.

## Pattern 5: Build once, promote across envs

```
   ┌─────────────────┐
   │ Build           │ produces image:sha-abc123
   └────────┬────────┘
            │
   ┌────────▼────────┐
   │ Deploy to dev   │
   └────────┬────────┘
            │ smoke tests pass
   ┌────────▼──────────┐
   │ Deploy to staging │  (same image)
   └────────┬──────────┘
            │ e2e tests pass + approval
   ┌────────▼─────────┐
   │ Deploy to prod   │  (same image)
   └──────────────────┘
```

The artifact (container image) is built once, never rebuilt. Each environment is config-only.

Anti-pattern: re-running `npm run build` for prod — race conditions, dep version drift, "works in staging fails in prod" mysteries.

## Pattern 6: Pull request previews

For each PR, deploy a preview environment.

```
   PR opened
        │
        ▼
   Build image with tag pr-123
        │
        ▼
   Create namespace pr-123 in K8s
        │
        ▼
   Deploy to it; assign DNS pr-123.preview.example.com
        │
        ▼
   Run e2e tests against preview
        │
        ▼
   Comment on PR with preview link
        │
        ▼
   On PR close: tear down namespace
```

Massive productivity boost. PR reviewers click the link and see the change in a real environment.

Tools: **Vercel / Netlify** (frontend), **Render / Fly** (apps), **Argo Rollouts + namespace per PR** (K8s), homegrown.

## Pattern 7: Manual approval gates

For prod deploys, sometimes you want a human.

```yaml
deploy-prod:
  needs: deploy-staging
  runs-on: ubuntu-latest
  environment: production    # GitHub Environment with required reviewers
  steps:
    - run: ./deploy.sh prod
```

GitHub Environments support required reviewers, wait timers, branch restrictions. Use for prod.

For Continuous Deployment (no manual gate), skip this. For Continuous Delivery, include.

## Pattern 8: Concurrency control

Don't deploy two builds to the same environment simultaneously.

```yaml
concurrency:
  group: deploy-prod
  cancel-in-progress: false
```

`cancel-in-progress: false` queues; `true` cancels older runs. For deploys, queue (don't cancel mid-deploy). For PR builds, cancel (waste of resources on outdated commits).

## Pattern 9: Reusable workflows / composite actions

Don't copy-paste the same workflow across repos.

GitHub Actions:

```yaml
# .github/workflows/deploy-ecs.yml (in shared repo)
on:
  workflow_call:
    inputs:
      service:
        type: string
        required: true
      cluster:
        type: string
        required: true

jobs:
  deploy:
    ...
```

```yaml
# In your service repo
jobs:
  deploy:
    uses: myorg/shared-workflows/.github/workflows/deploy-ecs.yml@main
    with:
      service: api
      cluster: prod
```

Now changes to deploy logic happen in one place.

## Pattern 10: Pre-flight checks

Before deploying, verify the system is healthy enough to deploy.

```yaml
- name: Check current health
  run: |
    if ! curl -sf https://api.example.com/health; then
      echo "Service unhealthy; aborting deploy"
      exit 1
    fi
- name: Check for active incidents
  run: |
    if [ "$(curl -s status-page-api/active-incidents | jq length)" -gt 0 ]; then
      echo "Active incidents; aborting"
      exit 1
    fi
- name: Deploy
  run: ./deploy.sh
```

Don't deploy on top of an outage. Don't deploy during a maintenance window.

## Pattern 11: Post-deploy verification

```yaml
- name: Deploy
  run: ./deploy.sh

- name: Wait for rollout
  run: kubectl rollout status deployment/api -n prod --timeout=10m

- name: Smoke tests
  run: ./smoke-tests.sh

- name: Check error rate
  run: |
    error_rate=$(query_prometheus "rate(http_requests_total{status=~'5..',svc='api'}[5m])")
    if (( $(echo "$error_rate > 0.01" | bc -l) )); then
      echo "Elevated error rate; rolling back"
      kubectl rollout undo deployment/api -n prod
      exit 1
    fi
```

Deploy isn't done when the rollout completes; it's done when the system is verified healthy.

## Pattern 12: Auto-rollback on alarm

For continuous deployment, automate rollback so humans aren't required.

With ArgoCD Rollouts or AWS CodeDeploy:

- Define a metric (error rate, latency).
- During deploy, shift small % of traffic.
- If metric exceeds threshold, auto-rollback.

Cross-link: chapter 6.4 (Deployment Strategies) goes deeper.

## Pattern 13: Pinned tools, ephemeral runners

Runners (the machines that execute jobs) should be ephemeral. Each job starts in a fresh container; nothing persists.

Tools versions pinned per project:

```yaml
- uses: actions/setup-go@v5
  with: { go-version: '1.22.3' }   # pin patch, not just minor
```

This prevents "the build broke because the runner image updated."

## Pattern 14: Idempotent deploys

A failed deploy followed by a retry should not leave the system in a half-broken state. Use:

- Declarative manifests (`kubectl apply -f`, `terraform apply`, `helm upgrade --install`).
- ArgoCD / Flux (continuous reconciliation).
- CodeDeploy deployment groups with rollback.

Avoid scripts that do "if X then Y, else Z, then SSH and..." imperative chains.

## Pattern 15: Notify on outcome

```yaml
- name: Notify Slack
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
    payload: |
      {
        "text": "Deploy failed: ${{ github.workflow }} - ${{ github.run_id }}"
      }
    webhook-url: ${{ secrets.SLACK_WEBHOOK }}
```

For deploys: notify on success and failure. For PR builds: silent on success, ping on failure.

## Pattern 16: Pipeline metadata in artifacts

Tag artifacts with provenance:

```dockerfile
LABEL org.opencontainers.image.created="2026-05-25T10:00:00Z"
LABEL org.opencontainers.image.source="https://github.com/myorg/myapp"
LABEL org.opencontainers.image.revision="${SHA}"
LABEL org.opencontainers.image.version="1.2.3"
```

Or in Helm chart `Chart.yaml`. Or in S3 object metadata.

Later, "what built this?" is one inspection away.

## Pattern 17: Secrets via OIDC

Modern: CI authenticates to AWS via OIDC, no static credentials.

```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::1234:role/github-deploy
    aws-region: us-east-1
```

CI assumes the role via OIDC token (short-lived). No `AWS_ACCESS_KEY_ID` secret.

Configure on the AWS side: an IAM role with a trust policy accepting tokens from GitHub Actions' OIDC issuer.

## A pipeline-design checklist

For a new service's pipeline:

- [ ] Pinned tool versions.
- [ ] Cached dependencies.
- [ ] Lint + test in parallel.
- [ ] Security scans (image, deps, secrets).
- [ ] Build once, immutable tag.
- [ ] Push to registry.
- [ ] Deploy to dev automatically.
- [ ] Smoke tests after deploy.
- [ ] Deploy to staging after dev tests pass.
- [ ] e2e tests in staging.
- [ ] Deploy to prod (gated or auto).
- [ ] Post-deploy verification + alarms.
- [ ] Slack/Teams notification on deploy or failure.
- [ ] OIDC auth, no static creds.
- [ ] Concurrency control on deploys.

## Common pitfalls

- **Slow CI.** > 15 min from commit to deploy = developers context-switch.
- **Flaky tests retried.** Hide flakiness; erode confidence.
- **Caches with bad keys.** Cache misses on every run.
- **No path filtering in monorepo.** Touching README runs the full pipeline.
- **Two pipelines defining the same env.** Conflicting deploys.
- **Static AWS keys in CI.** Use OIDC.
- **No rollback strategy.** A failed deploy is now your weekend.

## Summary

| Pattern | When |
|---|---|
| Fan-out / fan-in | Parallel independent jobs. |
| Matrix builds | Cross-version, cross-OS. |
| Caching | Always. |
| Path filtering | Mono-repos. |
| Build once, promote | Always. |
| PR previews | DX boost. |
| Manual gates | Continuous Delivery (not Deployment). |
| Concurrency control | Deploys. |
| Reusable workflows | Shared logic across repos. |
| Pre-flight / post-flight checks | Production deploys. |
| Auto-rollback | Continuous deployment. |
| OIDC for cloud creds | Modern default. |

Next: [6.4 Deployment Strategies — Rolling, Blue-Green, Canary](./04-deployment-strategies.md).
