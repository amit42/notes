# 2.7 — Docker Security and Production Hygiene

> Containers aren't a security boundary — they're a packaging primitive. A misconfigured container is roughly as exploitable as a misconfigured process on a VM, sometimes worse because of the shared kernel. This chapter is the production hygiene checklist that turns "we run Docker" into "we run Docker safely."

## The security mental model

The shared kernel is the key fact: a kernel vulnerability that lets a process break out of its namespaces is a "container escape." Examples (rare but real): `CVE-2019-5736` (runc breakout), `CVE-2022-0185` (filesystem mounting), Dirty Pipe variants. These get patched fast but they exist.

```
   Container A (compromised) ──escape──▶  Host kernel  ──▶  Host
                                                ▲
                                                │  defense in depth:
                                                │  - non-root user
                                                │  - capabilities dropped
                                                │  - seccomp profile
                                                │  - SELinux/AppArmor
                                                │  - read-only rootfs
```

Defense in depth: each mitigation slows or stops an attacker. None is sufficient alone.

## Threat model: what to defend against

For most teams:

1. **Vulnerable application** (SQLi, RCE) → attacker gets shell in container. Goal: contain the blast radius.
2. **Vulnerable image** (base image with known CVE) → image compromised before it runs. Goal: catch in CI.
3. **Supply chain** (malicious dependency in a Dockerfile, typo-squat on `python` image) → bad code in your runtime. Goal: provenance + signing.
4. **Misconfigured deployment** (privileged container, mounted docker socket, root user) → escape to host. Goal: secure defaults.

A serious team addresses all four.

## The hygiene checklist

### Image build

**Use minimal base images.**

```dockerfile
# Bad: 800 MB, full Ubuntu, dozens of unused tools = larger attack surface
FROM ubuntu:22.04

# Better: 80 MB Debian-slim
FROM python:3.12-slim

# Best for static binaries: distroless or scratch
FROM gcr.io/distroless/static
```

Less in the image = less to be vulnerable.

**Pin base image versions / digests.**

```dockerfile
FROM python:3.12.3-slim@sha256:abc123...
```

`python:latest` could be a different image next week with new CVEs.

**Use multi-stage builds.** Build tools (gcc, npm, maven) don't need to ship.

**Don't bake secrets into images.** Anyone who pulls the image gets them. Common mistakes:

- `ENV API_KEY=...` in Dockerfile.
- `ARG SECRET=...` (still visible in layer history).
- Copying `.env` files into the image.

For build-time secrets, use BuildKit:

```dockerfile
# syntax=docker/dockerfile:1.4
RUN --mount=type=secret,id=mygit-token \
    git clone https://$(cat /run/secrets/mygit-token)@github.com/...
```

```bash
docker buildx build --secret id=mygit-token,src=$HOME/.git-token .
```

The secret is only in the layer for that one RUN, not persisted.

**Run as non-root.**

```dockerfile
RUN useradd -r -u 1000 -g users app
USER app
```

Most base images run as root by default. Many official images have a non-root user available (`node`, `postgres`, `redis`). Use it.

**Scan images in CI.**

```yaml
- name: Trivy scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'myreg/myapp:${{ github.sha }}'
    severity: 'CRITICAL,HIGH'
    exit-code: '1'
```

Fail builds on new critical vulns. Triage existing ones with a tracked process.

**Sign images.** Sigstore + cosign on every push. Verify before deploy.

### Runtime

**Drop capabilities.**

```bash
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp
```

Linux capabilities are slices of root powers. Default Docker grants ~14 capabilities. `--cap-drop=ALL` strips them all; then add only what you need. Common adds:

- `NET_BIND_SERVICE` for binding to ports < 1024.
- `CHOWN`, `SETUID`, `SETGID` for installers (avoid in runtime).

**Don't run privileged.** `--privileged` disables almost all isolation. The only legitimate use cases: Docker-in-Docker for CI, certain device-access workloads.

**Use read-only root filesystems.**

```bash
docker run --read-only --tmpfs /tmp --tmpfs /run myapp
```

Prevents an attacker from modifying app binaries or installing tools. Writable paths are explicit and tmpfs.

**Set resource limits.**

```bash
docker run --memory=512m --cpus=0.5 --pids-limit=100 myapp
```

Without limits, a container can DoS the host (fork bomb, memory leak, CPU exhaustion).

**Don't mount the docker socket.** `-v /var/run/docker.sock:/var/run/docker.sock` gives the container full control of the host's Docker daemon — and through it, the host. Avoid in untrusted containers; only consider for trusted CI runners with isolation.

**Use a user-defined network.** The default bridge gives all containers a flat network with no isolation. User-defined networks support DNS and let you isolate tiers.

**Apply seccomp / AppArmor profiles.** Default Docker has a reasonable seccomp filter; don't disable it (`--security-opt seccomp=unconfined`).

### Secrets

**Don't put secrets in env vars if you can avoid it.** They're visible in:

- `docker inspect <container>`.
- Process listings (`/proc/$pid/environ`).
- Crash dumps.
- Logs (if your app accidentally prints env at startup).

**Better options:**

- **Files mounted via secrets.** Docker Compose `secrets:`, K8s Secret as volume. App reads from `/run/secrets/foo`.
- **Secret manager at startup.** App fetches from AWS Secrets Manager / Vault on boot. Short-lived in memory only.
- **Workload identity (preferred in cloud).** Container assumes an IAM role; SDK calls AWS APIs without static credentials.

For local dev, env vars are pragmatic. For production, move up.

### Networking

**Restrict ingress.** Only expose what's externally needed. A database container with `-p 5432:5432` is a database open to the internet. Bind to `127.0.0.1` or skip publishing entirely if only other containers need it.

**Use network policies.** In Kubernetes, NetworkPolicy resources limit which pods can talk to which (default-deny is the goal). In Docker, separate user-defined networks per tier.

**TLS everywhere.** Container-to-container traffic should be TLS too (mTLS via service mesh in K8s).

### Host hardening

**Keep the host kernel patched.** Container security depends on kernel security.

**Run hosts dedicated to containers.** Don't run unrelated services on the container host.

**Disable Docker daemon TCP socket without TLS.** `dockerd -H tcp://0.0.0.0:2375` is an instant root-on-the-host service. If you absolutely need remote Docker API, use TLS with client certs.

**Use rootless Docker / Podman** where feasible. The daemon and containers run as a non-root user; even a container escape lands you as a regular user.

## Known anti-patterns

| Anti-pattern | Why it's bad |
|---|---|
| `--privileged` | Disables most security. |
| Mounting docker socket | Container → host control. |
| Running as root | Container escape → root on host. |
| `latest` tag in prod | Mutable, unauditable. |
| Secrets in env vars or build args | Leak through inspection. |
| No resource limits | One container can DoS host. |
| Disabling seccomp | Removes a kernel-level safety net. |
| `--network=host` for untrusted | No network isolation. |
| Public registry mirror without auth | Anyone can poison images. |

## Patching strategy

Containers reframe patching. With VMs you patch the OS in place; with containers, you rebuild and redeploy.

```
   1. CVE published affecting libssl.
   2. Base image (python:3.12-slim) updated upstream within hours-days.
   3. Your CI rebuilds your image weekly; new base means new image.
   4. Deploy the new image.
```

Implications:

- Rebuild images on a schedule (weekly, monthly), not just on app code changes.
- Watch base-image security advisories (or use Dependabot / Renovate to auto-PR base image bumps).
- Pin to digests, but rotate the digests deliberately.

## A production-leaning Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.6
FROM python:3.12.3-slim@sha256:fbf3e1ce... AS builder

WORKDIR /app
RUN pip install --no-cache-dir poetry==1.8.2
COPY pyproject.toml poetry.lock ./
RUN poetry export -f requirements.txt -o requirements.txt && \
    pip wheel --no-cache-dir -r requirements.txt -w /wheels

FROM python:3.12.3-slim@sha256:fbf3e1ce...

# Non-root user
RUN groupadd -r app -g 1000 && useradd -r -u 1000 -g app app

WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir --no-index /wheels/* && rm -rf /wheels

COPY --chown=app:app src/ ./src/

USER app

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health').read()"]

CMD ["uvicorn", "src.app:app", "--host", "0.0.0.0", "--port", "8000"]
```

And the corresponding run command:

```bash
docker run -d \
  --name api \
  --restart=unless-stopped \
  --read-only --tmpfs /tmp \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --memory=512m --cpus=0.5 --pids-limit=200 \
  -p 127.0.0.1:8080:8000 \
  -e DATABASE_URL_FILE=/run/secrets/db_url \
  -v db-creds:/run/secrets:ro \
  myreg/api:v1.2.3@sha256:abc123...
```

Each option is hardening. None is gratuitous.

## Common pitfalls

- **"It works, so we're done."** Working and secure are different. Run a baseline scan.
- **Trusting the registry implicitly.** Scan on every push, sign on every release.
- **Ignoring host security in pursuit of container security.** A compromised host owns every container.
- **Hiding behind a "trusted internal" network.** Zero-trust says the network isn't trusted either. mTLS / NetworkPolicy still apply.
- **Forgetting about rebuilds.** Patching means rebuilding; rebuilding means a schedule.

## Summary

| Layer | Mitigation |
|---|---|
| Base image | Minimal, pinned, scanned. |
| Build | Multi-stage, no secrets in image. |
| Image | Signed, scanned, immutable tag. |
| Runtime | Non-root, cap-drop, read-only rootfs, resource limits. |
| Secrets | Files or secret manager, not env. |
| Network | Limit exposure, segment, mTLS. |
| Host | Kernel patched, rootless where possible. |
| Process | Sign, scan, rotate. |

Next: [Chapter 3 — Kubernetes](../03_Kubernetes/01-why-kubernetes.md).
