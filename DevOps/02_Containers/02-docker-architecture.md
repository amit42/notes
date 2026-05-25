# 2.2 — Docker Architecture: Engine, Images, Containers

> Docker is a client / server tool with a layered image format. You talk to a daemon over a socket; the daemon talks to a container runtime; the runtime executes images that are layered, content-addressed, immutable filesystems. Understanding the pieces helps when you debug "why is this image 2 GB?" or "why does my container die immediately?"

## The architecture in one picture

```
   ┌──────────────────────────────────────────────────────────┐
   │  Your terminal                                            │
   │                                                           │
   │  $ docker run nginx                                       │
   │     │                                                     │
   │     ▼                                                     │
   │  ┌──────────────┐                                         │
   │  │ Docker CLI   │  (translates command into HTTP request) │
   │  └──────┬───────┘                                         │
   └─────────│─────────────────────────────────────────────────┘
             │ /var/run/docker.sock  (Unix socket, HTTP-ish API)
             ▼
   ┌──────────────────────────────────────────────────────────┐
   │  Docker Daemon (dockerd)                                  │
   │    - REST API                                             │
   │    - image management (pull / push)                       │
   │    - container lifecycle                                  │
   │    - network management                                   │
   │    - volume management                                    │
   └────────┬─────────────────────────────────────────────────┘
            │
            ▼
   ┌──────────────────────────────────────────────────────────┐
   │  containerd (or another OCI runtime)                      │
   │    - actually runs containers via runc                    │
   │    - manages container lifecycle                          │
   └────────┬─────────────────────────────────────────────────┘
            │
            ▼
   ┌──────────────────────────────────────────────────────────┐
   │  runc → creates namespaces + cgroups → starts process     │
   └──────────────────────────────────────────────────────────┘
```

When you type `docker run`, the CLI sends a JSON request to the daemon via the socket. The daemon checks if the image is local; if not, pulls it from a registry; then asks containerd to run it; containerd uses runc to set up namespaces, cgroups, and exec the entrypoint process.

The CLI is just a client. You could replace it with `curl` against `/var/run/docker.sock` — that's how `podman`, `nerdctl`, and tools like Portainer work against the same API.

## Images: the artifact

An image is a **layered, immutable, content-addressed filesystem bundle** plus metadata (what command to run, environment variables, ports, etc).

### Layers

Each instruction in a Dockerfile produces a layer. Layers stack via union filesystem (overlayfs on Linux):

```
   ┌────────────────────────────────────┐
   │ Layer 4: COPY ./app /app           │  ← your code
   ├────────────────────────────────────┤
   │ Layer 3: RUN pip install -r ...    │  ← dependencies
   ├────────────────────────────────────┤
   │ Layer 2: RUN apt-get install foo   │  ← system packages
   ├────────────────────────────────────┤
   │ Layer 1: FROM python:3.12-slim     │  ← base OS + Python
   └────────────────────────────────────┘
```

Three big consequences:

1. **Build caching.** If layer 1 and 2 haven't changed and you rebuild, Docker reuses cached layers. Only the top changed layers rebuild. This is why Dockerfile ordering matters — put rarely-changing things first.
2. **Storage efficiency.** Two images sharing a base layer share the same on-disk data. Pulling a new image only downloads the layers you don't have.
3. **Immutability.** Layers are content-addressed (SHA-256 of contents). A layer hash uniquely identifies its contents. You can't modify a layer; you can only add new ones on top.

### Image identity

An image is uniquely identified by its **digest** — `sha256:abc123...`. Tags (`nginx:1.25`) are mutable pointers; digests are immutable. In production, pin by digest:

```dockerfile
FROM python:3.12-slim@sha256:fbf3e1ce...
```

This guarantees the exact same bytes, forever. Otherwise, `nginx:latest` next week may be a different image with a vuln you didn't audit.

## Containers: the running instance

A container is **an image plus a thin writable layer on top, executing a process with the right namespaces and cgroups**.

```
   Container = image (read-only layers) + writable layer (copy-on-write)
                                          + running process(es)
                                          + namespaces (PID, NET, MNT, etc)
                                          + cgroup limits
```

Key properties:

- **Ephemeral.** When you stop and remove a container, the writable layer is discarded. Anything written inside the container is gone unless it was in a volume.
- **Single-purpose.** A container should run one process (or a tightly coupled set). Multiple loosely related processes belong in separate containers.
- **Identified by:** container ID (a UUID) and optionally a user-assigned name.

### Container lifecycle

```
   ┌────────┐ docker run    ┌────────┐ docker stop   ┌─────────┐
   │ image  │ ─────────────▶│running │──────────────▶│ stopped │
   └────────┘               └────────┘               └────┬────┘
                                                          │ docker rm
                                                          ▼
                                                       ┌──────┐
                                                       │ gone │
                                                       └──────┘
```

You can pause / unpause (freeze cgroup), kill (SIGKILL), and `exec` into a running container (start a new process in its namespaces — for debugging).

## Volumes: persisting state

Containers are ephemeral. To persist state across container restarts, mount a volume:

```
   ┌─────────────┐      ┌──────────────────────┐
   │  Container  │ ───▶ │ /data (mount point)  │ ──▶  volume backed by host disk
   └─────────────┘      └──────────────────────┘
```

Three types of mounts:

| Type | Where it lives | When |
|---|---|---|
| **Bind mount** | A path on the host (`-v /host/path:/container/path`) | Dev: mount your source code into the container for hot-reload. |
| **Named volume** | Managed by Docker (`-v myvol:/data`) | Prod-ish single-host setups. |
| **tmpfs mount** | RAM only | Ephemeral, fast, sensitive data. |

In production with Kubernetes, you use `PersistentVolume` and `PersistentVolumeClaim` (chapter 3.8). In Docker Compose dev, named volumes are fine.

## Networks

Each container gets a network namespace — its own interfaces, routing table, iptables rules. Docker manages networking via several drivers:

- **bridge** (default): A virtual switch on the host. Containers on the same bridge see each other; the host NATs traffic to/from the outside.
- **host**: Container shares the host's network namespace. No isolation; fastest. Used rarely.
- **none**: No networking at all. Useful for isolated batch jobs.
- **overlay**: Multi-host networking (Swarm or external SDN). Largely irrelevant outside Swarm; K8s has its own CNI plugins.

For local dev, default bridge networking + `-p host:container` port mapping is what you'll use.

### Port mapping

A container binds to ports inside its own namespace. To expose them to the host:

```bash
docker run -p 8080:80 nginx
# host port 8080 ─▶ container port 80
```

`EXPOSE` in a Dockerfile is documentation, not configuration — the actual mapping is at run time.

## The registry

Images are stored centrally and pulled by clients. The default is Docker Hub (`docker.io`), but you can run private registries (Harbor, AWS ECR, GCP Artifact Registry, GitHub Container Registry).

```
   docker push myregistry.com/myorg/myapp:v1.2.3
                ──▶ daemon uploads layers to registry
                ──▶ registry stores layers by content hash
                ──▶ tag points to manifest

   docker pull myregistry.com/myorg/myapp:v1.2.3
                ──▶ daemon downloads layers missing locally
                ──▶ assembles into the image
```

Registry == content-addressable blob store + metadata. We'll go deeper in 2.6.

## A typical day's commands

```bash
# Build an image
docker build -t myapp:v1 .

# Run it
docker run -d --name web -p 8080:80 myapp:v1

# Inspect what's running
docker ps                    # running containers
docker ps -a                 # also stopped
docker images                # local images
docker logs -f web           # tail logs
docker exec -it web bash     # shell inside

# Cleanup
docker stop web && docker rm web
docker rmi myapp:v1
docker system prune -a       # nuclear: delete unused images, containers, networks
```

These plus Compose are 95% of daily container work.

## Daemon vs daemonless: a 2026 note

Historically, Docker required the `dockerd` daemon running as root — a security headache. The modern alternatives:

- **Podman** — daemonless, rootless by default. Docker-CLI-compatible. Red Hat's default.
- **nerdctl** — Docker-like CLI for containerd directly (no Docker daemon).
- **rootless Docker** — modern Docker can run rootless if you set it up.
- **BuildKit / kaniko** — build images without a Docker daemon (good for CI).

If you're starting fresh today, Podman is a credible choice. But Docker remains the lingua franca and the documentation default.

## Common pitfalls

- **Building on a Mac, deploying on Linux x86_64.** Apple Silicon defaults to arm64. Build for the right arch (`docker buildx build --platform linux/amd64`).
- **Huge images.** Forgetting to multi-stage, leaving build tools in the final image. We'll see fixes in 2.3.
- **No `.dockerignore`.** Build context includes `node_modules`, `.git`, etc — slow builds and accidental secrets baked in.
- **Latest tag in production.** Tags are mutable. Pin by digest or immutable semver tag.
- **Privileged containers.** `docker run --privileged` disables most isolation. Rarely the right answer.
- **No resource limits.** A runaway container consumes all host memory. Always set `--memory` and `--cpus`.

## Summary

| Concept | One-line |
|---|---|
| Image | Immutable, layered filesystem + metadata, content-addressed. |
| Container | Running instance of an image with namespaces, cgroups, writable top layer. |
| Layer | One Dockerfile step's filesystem changes; cached, shareable. |
| Daemon | The `dockerd` server the CLI talks to (or use Podman daemonless). |
| Runtime | containerd → runc, where the actual `clone()`/`unshare()` happens. |
| Registry | Content-addressable blob store for images. |
| Volume | Persistent mount that survives the container. |
| Network | Each container gets its own NET namespace; bridge for local. |

Next: [2.3 Working with Images and Dockerfiles](./03-images-and-dockerfiles.md).
