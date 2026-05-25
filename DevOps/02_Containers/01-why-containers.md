# 2.1 — Why Containers

> Containers package an application with everything it needs — runtime, libraries, system tools, config — into a portable, layered image that runs identically on a laptop, in CI, in staging, and in production. The "works on my machine" problem dies the moment you switch. This chapter is about why this primitive — not invented by Docker but popularized by it — reshaped software delivery.

## The world before containers

Imagine deploying a Python 3.9 service onto a server that already runs Python 2.7 for another team. You can:

- Install Python 3.9 alongside 2.7 and hope path resolution works.
- Use `virtualenv` and pray system libraries don't clash.
- Spin up a separate VM (1 GB RAM, 30s boot, full OS overhead).

Now multiply by ten services with different runtimes, different library versions, different `glibc` expectations. The result was either:

- **One big VM per server**, with dependency hell (the "snowflake" model).
- **One VM per service**, with massive resource overhead and slow provisioning.

Containers solved this by giving you VM-like isolation at process-level cost.

## What a container actually is

A container is **a process (or process group) running in isolated namespaces with a private root filesystem image**, sharing the host's kernel.

Two Linux primitives make this possible:

1. **Namespaces.** Per-process views of system resources. There are namespaces for PIDs, networking, filesystem mounts, user IDs, hostnames, IPC. A container has its own namespaces, so its `/` is private and its processes can't see the host's processes.
2. **Cgroups (control groups).** Limit and account for resource usage — CPU shares, memory cap, I/O bandwidth.

```
   ┌──────────────────────────────────────────────────────────┐
   │              Host kernel (single, shared)                │
   ├──────────────────────────────────────────────────────────┤
   │   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
   │   │Container │  │Container │  │Container │  │ Container │ │
   │   │  A       │  │  B       │  │  C       │  │  D        │ │
   │   │ python3.9│  │ python2.7│  │ node18   │  │ openjdk21 │ │
   │   │ libs     │  │ libs     │  │ libs     │  │ libs      │ │
   │   │ /        │  │ /        │  │ /        │  │ /         │ │
   │   └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
   └──────────────────────────────────────────────────────────┘
```

Each container thinks it has its own filesystem and process tree. The host kernel runs them all.

## Containers vs VMs

```
   VMs:                              Containers:

   ┌─────┐ ┌─────┐ ┌─────┐           ┌─────┐ ┌─────┐ ┌─────┐
   │ App │ │ App │ │ App │           │ App │ │ App │ │ App │
   ├─────┤ ├─────┤ ├─────┤           ├─────┴─┴─────┴─┴─────┤
   │ Libs│ │ Libs│ │ Libs│           │  Libs (in image)    │
   ├─────┤ ├─────┤ ├─────┤           ├─────────────────────┤
   │ OS  │ │ OS  │ │ OS  │           │ Host OS (shared)    │
   ├─────┴─┴─────┴─┴─────┤           ├─────────────────────┤
   │   Hypervisor        │           │  Container runtime  │
   ├─────────────────────┤           ├─────────────────────┤
   │  Host hardware      │           │   Host hardware     │
   └─────────────────────┘           └─────────────────────┘
```

| Property | VM | Container |
|---|---|---|
| Boot time | 30s - few minutes | ~100ms |
| Memory overhead | 512 MB - few GB (full OS) | A few MB |
| Isolation | Strong (separate kernel) | Strong but kernel-shared |
| Density | 10s per host | 100s - 1000s per host |
| OS choice per workload | Yes (Linux + Windows mix) | Same kernel family |
| Portability | VM image bound to hypervisor | Image runs anywhere with runtime |

**Use VMs when:** you need different OS kernels (mixed Linux + Windows), strong security boundary (a hostile multi-tenant compute), or full OS-level customization.

**Use containers when:** you want speed, density, repeatable builds, and most modern app workloads.

In practice, the cloud-native default is containers, often running *on top of* VMs (managed K8s nodes are VMs). The hypervisor provides the security boundary; containers provide the packaging and orchestration.

## What containers solve (and what they don't)

### What they solve

- **"Works on my machine."** Same image on laptop, CI, staging, prod.
- **Dependency hell.** Each container has its own libs and runtime.
- **Slow deployments.** Image pulls + container starts in seconds.
- **Density.** 100 containers on a host where you could only run 10 VMs.
- **Reproducible builds.** A Dockerfile codifies the build environment.
- **Microservices viability.** Without containers, 100 services × 100 hosts = unmanageable. With containers + orchestrator, it's routine.

### What they don't solve

- **State.** Containers are ephemeral; the data lives somewhere else (volumes, databases, object storage).
- **Networking complexity.** Now you have N containers talking to M services on opaque IPs. Orchestrators (K8s) and service mesh handle this — non-trivial.
- **Security.** A misconfigured container is as insecure as anything else. The shared kernel is an attack surface.
- **Distributed-system problems.** Containers don't make a 50-service system any easier to debug, monitor, or coordinate.

## DevOps and containers

Containers didn't create DevOps but they accelerated it. The build-package-deploy pipeline becomes uniform:

```
   git push  ──▶  CI builds image  ──▶  push to registry  ──▶  K8s pulls  ──▶  running
```

The same image is what you run locally, what CI tests, what staging deploys, what production runs. The deployment unit (the image) and the runtime contract (the container) are stable across environments. Everything else — config, secrets, scale — is environment-specific configuration, not different artifacts.

This is the deployment promise of "build once, run anywhere" — but for software, not Java applets.

## The container ecosystem

The Docker era (2013-2017) standardized the format. Then it fragmented as the layer cake formalized:

- **Image format:** OCI (Open Container Initiative) — vendor-neutral standard. Docker images are OCI images.
- **Runtime:** runc, containerd, CRI-O, Kata (VM-isolated containers). All execute OCI images.
- **CLI / build tool:** Docker, Podman (rootless), nerdctl, buildah (just builds), kaniko (build in K8s).
- **Orchestrator:** Kubernetes (de facto), Docker Swarm (legacy), Nomad.
- **Registry:** Docker Hub, ECR, GCR, ACR, Harbor, Quay, ghcr.

For most teams, you'll touch:

- **Docker CLI** for local development.
- **Dockerfile** for image definition.
- **A registry** (ECR for AWS, GCR for GCP, GHCR for GitHub-hosted).
- **Kubernetes** for production (Chapter 3).

You almost never think about the runtime (containerd) directly.

## Containers are not just for ops

A common misconception: "containers are devops tooling." They're equally a *developer experience* improvement.

- New team member onboarding: `docker-compose up` instead of a 3-page README.
- Local development matching production exactly.
- Trying a new database: `docker run -d postgres:16` and you have it.
- CI testing against a real Redis instead of a mock.

If a developer hasn't internalized that containers improve *their* daily work, they'll resist them. The pitch isn't "you must use containers because the orchestrator demands it." It's "your laptop becomes prod-like in one command."

## When containers are the wrong tool

- **A static binary with no dependencies.** Go binary running on a VM, no containers needed. Containers add cycle time. Some teams do this for embedded edge nodes.
- **A heavy desktop app.** Electron apps aren't going in containers.
- **Single-VM workloads with no need for portability.** A legacy app on a dedicated VM, only updated yearly. Containerizing is sometimes more work than value.
- **GPU workloads requiring host-level driver setup.** Doable but not transparent.

But for the modern backend web app world, containers are the default.

## Common pitfalls

- **Treating a container like a VM.** SSH-ing into containers, modifying files in running containers, taking "container snapshots" instead of building new images. The container is *immutable*; if something needs to change, build a new image and redeploy.
- **Storing state in the container filesystem.** It's wiped when the container restarts. Use volumes or external state stores.
- **Running as root inside the container.** Default for most base images; serious security risk. Use `USER` directive.
- **`latest` tag in production.** "What version is in prod?" "latest." "Which build?" "...latest." Always use immutable tags.
- **Massive images.** A 2 GB Node.js image with all of `node_modules` and the JDK installed is common. Multi-stage builds and `distroless` / `alpine` base images keep it tiny.

## Summary

| Container = | A process with private namespaces, cgroup limits, and an image-as-rootfs. |
|---|---|
| VS VMs | Lighter, faster, denser. Shares kernel — slightly weaker isolation. |
| Solves | Dependency conflicts, "works on my machine," reproducible deploys. |
| Doesn't solve | State, network complexity, distributed-system problems. |
| Image | An immutable bundle. |
| Container | A running instance of an image. |
| Production | Run them under an orchestrator (Kubernetes — chapter 3). |

Next: [2.2 Docker Architecture — Engine, Images, Containers](./02-docker-architecture.md).
