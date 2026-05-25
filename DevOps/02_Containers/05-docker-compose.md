# 2.5 — Docker Compose for Multi-Container Apps

> Compose is a declarative way to define and run **multi-container applications on a single host**. One `docker-compose.yml` describes services, their networks, volumes, and dependencies. One command (`docker compose up`) brings everything up. It's the gold-standard developer-experience tool for "run my stack locally" and a reasonable choice for small production setups on a single VM.

## What Compose is, and isn't

**Is:**

- A YAML spec for grouped containers.
- Container orchestration *for a single host*.
- Excellent for: local dev, integration tests in CI, small VMs hosting a side project.

**Isn't:**

- A multi-host orchestrator (that's Kubernetes or Swarm).
- Production-grade for serious workloads (no rolling updates, no HA, single-host blast radius).
- Service discovery across machines.

If you outgrow Compose, the migration to Kubernetes is mostly translating YAML — the concepts map cleanly.

## A first `docker-compose.yml`

```yaml
services:
  web:
    image: nginx:1.25-alpine
    ports:
      - "8080:80"
    depends_on:
      - api

  api:
    build: ./api
    environment:
      - DATABASE_URL=postgres://db:5432/app
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

Run it:

```bash
docker compose up -d              # background
docker compose ps                 # see status
docker compose logs -f api        # tail logs
docker compose down               # stop + remove
docker compose down -v            # also remove volumes (nukes the DB)
```

Three services, one volume. Compose creates a user-defined bridge network automatically. Inside the network, containers reach each other by service name — `api` resolves to the API container, `db` to the database.

## The service model

Each service block describes one container (or a group of replicas).

### Image vs build

```yaml
services:
  api:
    image: myregistry/api:v1.2.3      # pull from registry
  
  worker:
    build: ./worker                    # build from local Dockerfile
  
  web:
    build:
      context: ./web
      dockerfile: Dockerfile.prod
      args:
        VERSION: 1.0
```

`build` builds locally; `image` pulls from a registry. You can use both — build and also tag the result.

### Environment

```yaml
services:
  api:
    environment:
      - LOG_LEVEL=info
      - DATABASE_URL=${DATABASE_URL}      # read from host env
    env_file:
      - .env.local
      - .env.${ENV}                       # variable substitution
```

Compose reads `.env` from the current dir automatically — a convention for putting secrets out of YAML and out of Git (`.env` belongs in `.gitignore`).

### Ports

```yaml
services:
  web:
    ports:
      - "8080:80"                  # host:container
      - "127.0.0.1:8443:443"       # bind to specific iface
      - "3000-3005:3000-3005"      # range
```

Only services that need external access need `ports`. Internal traffic between services in the same Compose project doesn't need port publishing — they use the internal network.

### Volumes

```yaml
services:
  db:
    volumes:
      - db-data:/var/lib/postgresql/data    # named volume
      - ./initdb:/docker-entrypoint-initdb.d:ro   # bind mount, read-only
      - /tmp                                 # anonymous volume (rarely useful)

volumes:
  db-data:                                  # declare named volume
```

The top-level `volumes:` block names the volume; it's then referenced inside services. Compose creates the volume on `up` and (if `down -v`) deletes it.

### Networks

Compose creates one default network. You can define more:

```yaml
services:
  frontend:
    networks: [public, internal]
  backend:
    networks: [internal]
  db:
    networks: [internal]

networks:
  public:
  internal:
    internal: true                          # no NAT out
```

Allows isolating tiers — the DB has no internet access; only services on the same network can talk.

### Depends on

```yaml
services:
  api:
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
```

Controls startup order. With `condition: service_healthy`, Compose waits for the upstream's healthcheck to pass before starting the dependent. Without the condition, it only waits for container start (not app readiness) — usually not enough.

### Healthchecks

```yaml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
```

`start_period` is grace time for slow-starting apps; failures during it don't count against `retries`.

### Restart

```yaml
services:
  api:
    restart: unless-stopped       # or: no, on-failure, always
```

## Profiles

Conditionally enable services:

```yaml
services:
  api:
    # always on
  debug-ui:
    image: dpage/pgadmin4
    profiles: ["debug"]
```

```bash
docker compose up                  # api only
docker compose --profile debug up  # api + debug-ui
```

Useful for optional dev-time tools (pgadmin, kafka UI, etc) without bloating the default stack.

## Override files

Compose merges multiple files:

```bash
docker compose up                                            # uses compose.yml + compose.override.yml
docker compose -f compose.yml -f compose.prod.yml up         # explicit overlays
```

Common pattern:

- `compose.yml` — base.
- `compose.override.yml` — local-dev tweaks (bind mounts for hot reload, debug env vars). Auto-loaded.
- `compose.prod.yml` — production overrides (specific image tags, no build, more replicas).

### `compose.override.yml` (auto-loaded for dev)

```yaml
services:
  api:
    build: ./api              # build locally instead of pull
    volumes:
      - ./api:/app            # hot reload by mounting source
    environment:
      - DEBUG=1
    command: uvicorn app:app --reload
```

## Scaling

```bash
docker compose up -d --scale api=3
```

Three replicas of the `api` service. Compose load-balances DNS lookups across them (round-robin within the user-defined bridge).

For real load balancing, put nginx or HAProxy in front. For real *high availability*, leave Compose for Kubernetes — single-host scaling can't survive the host dying.

## Compose vs Compose v2

A note on confusion:

- `docker-compose` (Python, hyphenated) — the original tool, now legacy.
- `docker compose` (Go, plugin built into modern Docker CLI) — current.

Same YAML format; same semantics. Use `docker compose` (no hyphen) in new work.

## A realistic dev stack

```yaml
services:
  api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgres://app:app@db/app
      - REDIS_URL=redis://cache:6379
      - QUEUE_URL=amqp://rabbit:5672
    volumes:
      - ./api:/code
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
      rabbit:
        condition: service_started

  worker:
    build: ./api
    command: python -m worker
    environment:
      - DATABASE_URL=postgres://app:app@db/app
      - QUEUE_URL=amqp://rabbit:5672
    depends_on:
      - rabbit
      - db

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10

  cache:
    image: redis:7-alpine
    volumes:
      - cache-data:/data

  rabbit:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"     # management UI

volumes:
  db-data:
  cache-data:
```

`docker compose up` brings up a full dev stack — API, worker, Postgres, Redis, RabbitMQ. A new engineer goes from `git clone` to "everything running locally" in minutes.

## Compose for small production

Compose is a *credible* production tool for small workloads where:

- Single VM is sufficient (~few thousand requests/min).
- HA via multi-AZ isn't required.
- You're OK rebooting the host for updates.

The recipe: rent a VM, install Docker, drop a `compose.prod.yml`, set up systemd to `docker compose up` on boot, and run `docker compose pull && docker compose up -d` for deploys. Add a reverse-proxy container (Caddy / Traefik / nginx) for TLS via Let's Encrypt.

Caddy + Compose stack for a side project:

```yaml
services:
  caddy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy-data:/data
    depends_on: [api]

  api:
    image: myregistry/api:${VERSION:-latest}

volumes:
  caddy-data:
```

`Caddyfile`:

```
api.example.com {
  reverse_proxy api:8080
}
```

That's it — TLS via Let's Encrypt automatic. Many small SaaS projects run this for years.

## Common pitfalls

- **Hot reload mount overwrites `node_modules`.** Mount `./app:/app` but exclude `node_modules` with a volume on top, or use `delegated:` consistency on macOS.
- **`depends_on` without `condition: service_healthy`.** Containers start in order but apps aren't ready when the next starts.
- **`.env` committed to Git.** Always `.gitignore`. Use `.env.example` with placeholder values.
- **Using Compose as a multi-host orchestrator.** That's Swarm or K8s.
- **Variable substitution surprises.** `${VAR}` substitutes from the shell env or `.env`. If missing, Compose warns and inserts empty string — common cause of "why didn't my service get the env var."
- **Persistent volume forgotten on `down -v`.** That deletes data. `down` alone preserves volumes.

## Summary

| Compose primitive | Purpose |
|---|---|
| `services` | Container definitions. |
| `image` / `build` | Use a registry image or build locally. |
| `environment` / `env_file` | Runtime config. |
| `ports` | Host port mapping. |
| `volumes` | Persistent or shared storage. |
| `networks` | Isolation between groups of services. |
| `depends_on` | Startup ordering, with healthcheck condition. |
| `healthcheck` | What "ready" means. |
| `restart` | What happens when the container dies. |
| `profiles` | Conditional services. |
| Overrides | Layer compose files for env-specific config. |

Next: [2.6 Registries and Image Distribution](./06-registries.md).
