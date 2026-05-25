# 2.3 — Working with Images and Dockerfiles

> A Dockerfile is a build recipe — a sequence of instructions that produce a layered image. Writing a good one is part programming, part performance optimization, part security hygiene. This chapter is the patterns that separate a 1.5 GB monolith image from a 30 MB production-grade one.

## A minimal Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

That's a complete, runnable image for a Python web service. Each line is an instruction; each instruction creates (or reuses) a layer. Let's go through them.

## The core instructions

### FROM

The base image. Every Dockerfile starts here.

```dockerfile
FROM python:3.12-slim
FROM node:20-alpine
FROM golang:1.22 AS builder       # named, for multi-stage
FROM gcr.io/distroless/static     # minimal, no shell
FROM scratch                       # absolutely empty (for static binaries)
```

The base image choice is one of the most consequential decisions:

- **`-slim` variants** (e.g., `python:3.12-slim`): trimmed Debian, ~80 MB. Good default.
- **`-alpine` variants** (e.g., `node:20-alpine`): musl libc, ~10 MB base. Smallest, but musl vs glibc surprises are real (especially for Python wheels and Go cgo).
- **`distroless`**: Google's "no package manager, no shell, just runtime" images. Most secure, hardest to debug.
- **`scratch`**: empty. For static binaries (Go, Rust).
- **Full distros** (`ubuntu`, `debian`): for dev or when you need a full toolchain.

### WORKDIR

Sets the working directory for subsequent `RUN`, `COPY`, `CMD`. Creates it if missing.

```dockerfile
WORKDIR /app
```

Don't `cd` in a `RUN`; use `WORKDIR`. `cd` only affects that one `RUN`.

### COPY (and ADD)

Copies files from the build context (the directory you ran `docker build` from) into the image.

```dockerfile
COPY requirements.txt .
COPY src/ ./src/
COPY --chown=app:app . .
```

`ADD` does the same plus URL fetching and tar extraction — but it's rarely the right choice. Prefer `COPY` and explicit `RUN curl/tar`.

### RUN

Executes a command in a new layer. The state after the command is what gets committed.

```dockerfile
RUN pip install -r requirements.txt
RUN apt-get update && apt-get install -y curl \
    && rm -rf /var/lib/apt/lists/*
```

**Cleanup matters.** Anything you leave on disk after a RUN bloats the image. Common patterns:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

The `--no-install-recommends`, `apt-get clean`, and `rm -rf /var/lib/apt/lists/*` together can shave 100+ MB off an image.

### EXPOSE

Documents the port the container listens on. *Doesn't actually open the port* — that's `-p` at run time.

```dockerfile
EXPOSE 8000
```

### CMD vs ENTRYPOINT

The trickiest pair. They define what runs when the container starts.

```dockerfile
CMD ["uvicorn", "app:app", "--host", "0.0.0.0"]
```

vs

```dockerfile
ENTRYPOINT ["uvicorn", "app:app"]
CMD ["--host", "0.0.0.0"]
```

Rules of thumb:

- Use `CMD` for the default command. Easy to override: `docker run myimage ls /tmp`.
- Use `ENTRYPOINT` if your image should always run a specific binary, with `CMD` providing default args.
- Always use the JSON ("exec form") array, not shell form. Shell form runs through `/bin/sh -c` which means signal handling is broken — the container won't gracefully shut down on SIGTERM.

### ENV

Set environment variables.

```dockerfile
ENV PYTHONUNBUFFERED=1 \
    PORT=8000 \
    PATH=/app/bin:$PATH
```

ENV vars set at build time are baked into the image. For runtime config (secrets, environment-specific URLs), use `-e` at run time or K8s ConfigMap/Secret.

### USER

By default containers run as root. For security, switch to an unprivileged user.

```dockerfile
RUN useradd -r -u 1000 -g users app && chown -R app /app
USER app
```

Many base images already have an `app` or `node` user. Use it.

### ARG

Build-time variables, distinct from ENV.

```dockerfile
ARG VERSION=dev
LABEL version=$VERSION
```

```bash
docker build --build-arg VERSION=1.2.3 .
```

ARG values don't persist into the running container's env (unless you re-assign with ENV). Good for things like the version tag in a label.

## Multi-stage builds

The single biggest image-size win. The pattern: build in a fat image; copy only the resulting artifact into a tiny final image.

### Go example (small static binary)

```dockerfile
# Stage 1: build
FROM golang:1.22 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /app ./cmd/server

# Stage 2: runtime
FROM gcr.io/distroless/static
COPY --from=builder /app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

Final image: ~15 MB. Without multi-stage, you'd ship the entire Go toolchain (1 GB+).

### Node.js example

```dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

Three stages: install only prod deps, build, then assemble the runtime image. The final image excludes dev dependencies and source.

### Python example

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
RUN pip install --no-cache-dir poetry
COPY pyproject.toml poetry.lock ./
RUN poetry export -o requirements.txt && \
    pip wheel --no-cache-dir -r requirements.txt -w /wheels

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/*
COPY src/ ./src/
USER 1000
EXPOSE 8000
CMD ["uvicorn", "src.app:app", "--host", "0.0.0.0"]
```

## Layer ordering for cache efficiency

Layers cache from the top down. If layer N changes, every layer N+1, N+2, ... rebuilds. So:

```dockerfile
# Bad: any code change invalidates the dependency install
COPY . .
RUN pip install -r requirements.txt

# Good: dependencies cached independently of code changes
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

The standard pattern: **dependencies before code**. Code changes far more often than dependencies.

## Tags and versioning

Every image gets a tag. The tag is just a pointer; the image is identified by digest.

```
   myregistry.com/myorg/myapp:v1.2.3      # immutable semver (best for prod)
   myregistry.com/myorg/myapp:1.2         # major.minor — moves as patches roll
   myregistry.com/myorg/myapp:latest      # mutable — fine for dev, never for prod
   myregistry.com/myorg/myapp:git-abc123  # commit SHA — perfectly immutable
```

**Production discipline:**

- Tag every release with an **immutable** tag (semver or git SHA).
- Avoid `latest` in production deployments.
- For ultimate certainty, pin by digest in your K8s manifest: `myapp@sha256:...`.

## `.dockerignore`

Like `.gitignore` but for the build context. Skip files that shouldn't go into the image (or even into the daemon's transient context):

```
.git
.github
node_modules
.env
.env.*
*.log
__pycache__
*.pyc
dist/
build/
```

A missing `.dockerignore` is a common cause of:

- Slow builds (sending 500 MB of `node_modules` to the daemon).
- Accidentally baking `.env` with secrets into a layer.
- Cache busting on irrelevant file changes.

## Image-size discipline

Practical targets:

| Language | Reasonable size | Excellent size |
|---|---|---|
| Go | 50 MB | 10 MB |
| Rust | 80 MB | 15 MB |
| Python | 200 MB | 80 MB |
| Node | 200 MB | 80 MB |
| Java | 300 MB | 150 MB (with `jlink` JRE) |

Tools to inspect: `docker images`, `dive` (TUI for browsing layers), `docker history`.

## Healthchecks

Make a container declare whether it's healthy. K8s and orchestrators use it.

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

In K8s, you'll configure liveness/readiness probes directly in the Pod spec instead — but the same idea.

## Common pitfalls

- **Forgetting to use a `.dockerignore`.** Adds minutes to build time and risks leaking secrets.
- **Multi-stage build copying the wrong thing.** `COPY --from=builder /` copies the entire root — accidentally bringing build tools in.
- **`ADD` URL into a layer.** Cached forever; updates require cache bust.
- **`apt-get install` in multiple `RUN`s.** Each layer keeps cleanup separate. Combine into one `RUN` chain.
- **Building on the wrong architecture.** `docker buildx build --platform linux/amd64,linux/arm64` for cross-platform CI.
- **Not pinning base image versions.** `FROM python` (no tag) defaults to `latest` — which changes. Always pin to a specific version.
- **Putting secrets in the image.** Build args don't fully hide them; the layer history exposes them. Use `--mount=type=secret` (BuildKit) for build-time secrets.

## Summary

| Instruction | Use |
|---|---|
| `FROM` | Base image. Pick `slim`/`alpine`/`distroless` for size. |
| `WORKDIR` | Set the working dir. |
| `COPY` | Add files from build context. |
| `RUN` | Execute a command, create a layer. Chain + cleanup. |
| `CMD` | Default command. Use exec-form array. |
| `ENTRYPOINT` | Fixed command. CMD provides default args. |
| `EXPOSE` | Doc the port. |
| `USER` | Non-root. Always set in prod. |
| `ENV` / `ARG` | Runtime / build-time vars. |
| `HEALTHCHECK` | Container's health endpoint. |

Two practices that produce 10x improvement:

- **Multi-stage builds** — separate build tools from runtime.
- **Layer ordering** — dependencies before code.

Next: [2.4 Running Containers — CLI, Volumes, Networks](./04-running-containers.md).
