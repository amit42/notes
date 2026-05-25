# 2.4 — Running Containers: CLI, Volumes, Networks

> Once the image exists, you have to run it. `docker run` has dozens of flags; the useful ones cluster around a few themes: how the container exposes itself to the network, what state it has access to, what resources it can use, and what happens when it crashes.

## `docker run` anatomy

```bash
docker run [OPTIONS] IMAGE[:TAG] [COMMAND] [ARG...]
```

Everything between `run` and `IMAGE` is configuration. Everything after `IMAGE` overrides the image's `CMD`.

A typical production-leaning command:

```bash
docker run -d \
  --name api \
  --restart=unless-stopped \
  -p 8080:8080 \
  -e DATABASE_URL=postgres://... \
  -v api-data:/data \
  --memory=512m --cpus=0.5 \
  --read-only --tmpfs /tmp \
  myregistry/api:v1.2.3
```

Walk through it: detached, named, auto-restart on failure, port-mapped, env vars, persistent volume, resource limits, read-only root filesystem with a writable `/tmp`.

## Foreground vs detached

```bash
docker run -it nginx          # foreground, attached, tty (typical for shell)
docker run -d nginx           # detached, runs in background
```

`-it` = `--interactive --tty`: keep stdin open and allocate a TTY. Use for interactive sessions (`docker run -it ubuntu bash`).

`-d` is the production mode — start and return immediately.

## Naming containers

By default, Docker generates a fun random name (`pensive_einstein`). Always set `--name`:

```bash
docker run -d --name web nginx
docker logs web
docker stop web
```

Easier than copying container IDs every time.

## Restart policies

What does the daemon do if the container exits?

| Policy | Behavior |
|---|---|
| `--restart=no` (default) | Don't restart. |
| `--restart=on-failure[:max-retries]` | Restart if exit code ≠ 0. |
| `--restart=always` | Restart no matter what. |
| `--restart=unless-stopped` | Restart unless you manually stopped it. |

`unless-stopped` is the sane default for production-leaning single-host setups. (For K8s, restart is managed by the orchestrator — chapter 3.)

## Port mapping

```bash
-p HOST_PORT:CONTAINER_PORT       # publish on host
-p 127.0.0.1:8080:80              # bind to specific host interface
-p 8080:80/udp                    # UDP
-P                                # publish all EXPOSE'd ports on random host ports
```

The container listens on `CONTAINER_PORT` (e.g., 80 inside an nginx container); `HOST_PORT` is what users on the host hit. The mapping is just iptables.

Pitfalls:

- Forgetting that the app inside must listen on `0.0.0.0`, not `127.0.0.1`. `127.0.0.1` is internal to the container's namespace; you can't map a host port to it.
- Port conflicts. Two `docker run -p 80:80` fail; the second errors.

## Environment variables

```bash
-e KEY=value                       # set explicitly
-e DATABASE_URL                    # pass-through from current env
--env-file .env                    # load from file
```

For runtime config — DB URLs, feature flags, log levels. Don't bake them into the image.

For secrets, env vars are *acceptable* for most setups but suboptimal — they show up in `docker inspect` and process listings. Better: read from a secret manager (Vault, AWS Secrets Manager) at startup, or mount via tmpfs.

## Volumes

Three flavors, picked with `-v` or the more explicit `--mount`:

### Bind mount

A specific path on the host maps to a path in the container.

```bash
docker run -v /Users/me/project:/app -w /app node:20 npm test
```

Use cases:

- **Dev hot-reload**: mount source code into the container so changes propagate.
- **Sharing host files**: mounting `/var/run/docker.sock` (the "docker-in-docker" pattern).
- **Config files**: drop an nginx.conf into `/etc/nginx/`.

Gotcha: file ownership matches the host — if you `bind-mount` your home dir into a container running as root, files created by the container belong to root on your host.

### Named volume

Docker-managed, lives in `/var/lib/docker/volumes/`. Survives container deletion.

```bash
docker volume create pgdata
docker run -v pgdata:/var/lib/postgresql/data postgres:16
```

Better than bind mounts for stateful services because Docker manages the path.

### Anonymous volume

A volume without a name. Use rarely — they're hard to identify and clean up.

### tmpfs

In-memory mount. Empty at startup; gone at stop.

```bash
docker run --tmpfs /tmp myapp
```

Good for ephemeral / sensitive scratch data.

## Networking modes

```bash
--network=bridge          # default: a private network, NATted out
--network=host            # share host's network namespace (no isolation)
--network=none            # no network at all
--network=my-net          # user-defined bridge (better DNS)
```

### User-defined bridges

Better than the default bridge — they include DNS resolution by container name.

```bash
docker network create my-net
docker run -d --name db --network=my-net postgres:16
docker run -d --name app --network=my-net \
   -e DATABASE_URL=postgres://db:5432/foo \
   myapp:v1
```

Inside `app`, the hostname `db` resolves to the postgres container. This is the basis for Docker Compose's container-name-as-hostname.

### Host networking

```bash
docker run --network=host nginx
```

No virtual network; the container binds directly to the host's interfaces. Fastest (no NAT) but breaks isolation. Sometimes used for high-throughput proxies.

## Resource limits

A container without limits can consume all host memory or CPU. Always set them.

```bash
--memory=512m              # OOM-killed if exceeds
--memory-swap=512m         # max memory + swap
--cpus=0.5                 # half a CPU
--cpu-shares=512           # relative weight (vs others; 1024 is default)
--pids-limit=100           # max processes inside
```

Without `--memory`, a memory leak in the container can take down the host. `--cpus` prevents one container from starving others.

In production with K8s, this lives in the Pod spec (chapter 3).

## Logging

By default, Docker captures stdout/stderr from PID 1 of the container.

```bash
docker logs api               # all logs
docker logs -f api            # follow
docker logs --tail=100 api    # last 100 lines
docker logs --since=10m api   # last 10 minutes
```

Logging drivers control where logs go:

- `json-file` (default) — local JSON file. Forget to rotate and disks fill up.
- `journald` — systemd journal.
- `syslog`, `fluentd`, `awslogs`, `gcplogs`, `gelf` — ship elsewhere.

For production, ship logs out of the host (CloudWatch, ELK, Loki) — chapter `../Java/04_Kubernetes_Operations/03-monitoring-and-alerting.md` goes deep.

## Running interactive shells

```bash
docker exec -it container_name bash   # shell in a running container
docker run -it --rm ubuntu bash       # one-shot interactive container
```

`--rm` cleans up the container after exit. Useful for ephemeral debugging containers.

## Inspecting containers

```bash
docker ps                       # running
docker ps -a                    # also stopped
docker inspect <name>           # JSON dump of everything
docker stats                    # live CPU / memory / I/O
docker top <name>               # process list inside container
docker diff <name>              # filesystem changes vs image
docker logs <name>              # logs
docker exec -it <name> sh       # shell
```

`docker inspect` is a goldmine for debugging — IP addresses, mount points, env vars, network attachments, restart policy. JSON, so pipe through `jq`.

## Lifecycle commands

```bash
docker start <name>            # start a stopped container
docker stop <name>             # SIGTERM, wait, SIGKILL after timeout
docker kill <name>             # SIGKILL immediately
docker pause / unpause          # freeze cgroup
docker restart <name>          # stop + start
docker rm <name>               # remove (must be stopped first; -f to force)
```

`docker stop` sends SIGTERM, waits 10s (default), then SIGKILL. For your app to shut down cleanly, the entrypoint process must handle SIGTERM. Shell-form `CMD` doesn't propagate signals — exec-form does.

## Security flags

```bash
--read-only                                      # read-only root filesystem
--tmpfs /tmp                                     # writable in-memory mount
--cap-drop=ALL --cap-add=NET_BIND_SERVICE        # drop capabilities
--security-opt=no-new-privileges                 # block escalation
--user=1000:1000                                 # run as non-root UID
--pids-limit=100                                 # cap forks
```

For production, prefer `--read-only` with explicit tmpfs / volumes for writable paths. Forces the app to be deliberate about state.

## Putting it together

A complete, production-leaning command:

```bash
docker run -d \
  --name api \
  --restart=unless-stopped \
  --network=app-net \
  -p 127.0.0.1:8080:8080 \
  -e LOG_LEVEL=info \
  -e DATABASE_URL=postgres://... \
  -v api-data:/data \
  --memory=512m --cpus=0.5 --pids-limit=200 \
  --read-only --tmpfs /tmp \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --user=1000:1000 \
  myregistry/api:v1.2.3@sha256:abc...
```

Far more flags than you started with, but every one is justified: HA, resource bounded, networked, logged, immutable image, non-root, capability-restricted.

In Kubernetes, every one of these has an equivalent in the Pod spec.

## Common pitfalls

- **Forgetting `--rm` on one-shot containers.** Accumulates stopped containers. `docker container prune` cleans them up.
- **No `--memory` limit.** A leak kills the host.
- **App binds `127.0.0.1` instead of `0.0.0.0`.** Port mapping silently does nothing.
- **No graceful shutdown.** App ignores SIGTERM; `docker stop` waits 10s, then SIGKILLs, dropping in-flight requests.
- **Privileged + bind-mount the docker socket.** This gives container code complete control of the host. Avoid except for very controlled CI runners.
- **`latest` tag in prod.** Same as before — pin the version.
- **Forgetting `--restart`.** Container crashes overnight; no traffic served.

## Summary

| Concept | Lever |
|---|---|
| Background run | `-d` |
| Naming | `--name` |
| Auto-restart | `--restart=unless-stopped` |
| Ports | `-p host:container` |
| Env | `-e`, `--env-file` |
| Persistent state | `-v name:/path` |
| Network | `--network=user-defined-bridge` |
| Limits | `--memory`, `--cpus` |
| Security | `--read-only`, `--cap-drop`, `--user` |
| Debug | `docker exec -it ... sh`, `docker logs -f`, `docker inspect` |

Next: [2.5 Docker Compose for Multi-Container Apps](./05-docker-compose.md).
