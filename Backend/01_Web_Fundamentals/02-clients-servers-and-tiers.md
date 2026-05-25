# 1.2 — Clients, Servers, and Architectural Tiers

> Web applications are organised into **tiers** — physical or logical layers of responsibility. Knowing how many tiers your application has (and why) is one of the first architectural decisions you make.

## Client-server, the simplest model

In the client-server model, two roles exist:

| Role | What it does |
|---|---|
| **Client** | Requests resources. Sends queries, displays results. Lives on the user's device. |
| **Server** | Hosts resources. Receives queries, computes responses, sends them back. Lives on a powerful, always-on machine somewhere. |

A request goes from client → server; a response comes back server → client. The server is generally **stateless** with respect to any individual client, identifying clients via session cookies or tokens.

```
   Client device                         Server
   ──────────────                        ─────────
   browser, mobile app  ◀── network ──▶ application + database
```

Servers are typically:

- **More powerful** than client devices (more RAM, CPU, faster network).
- **Always running**, accessible 24/7.
- **Shared** among many clients — one server handles thousands or millions of users.

Clients are typically:

- **Less powerful** but ubiquitous — every laptop, phone, tablet, smart-TV.
- **Stateless** with respect to the server (they hold session info but the canonical state lives server-side).
- **Multiple kinds**: browsers, native mobile apps, IoT devices, command-line tools (`curl`), API integrations, etc.

## Types of clients

Not every client is a browser:

| Client type | What it is | Examples |
|---|---|---|
| **Web browser** | Renders HTML/CSS/JS over HTTP. | Chrome, Firefox, Safari |
| **Mobile app** | Native code that calls server APIs. | iOS / Android apps |
| **Desktop app** | Native UI that talks to remote APIs. | Slack desktop, Spotify |
| **IoT / embedded** | Constrained devices. | Smart sensors, watches |
| **API integration** | Server-to-server. | Webhooks, scheduled jobs, microservices |

The server doesn't usually care what the client is — it just receives HTTP/HTTPS requests and responds. That's the freedom the model gives you.

## Architectural tiers

A **tier** is a deployable, isolated piece of the application. Each tier runs in its own process (and usually on its own machine). Inter-tier communication crosses the network.

This is distinct from a **layer**, which is a logical division within a single tier (presentation layer, business logic layer, data access layer — all within the same process).

The conventional tier counts:

### Single-tier

Everything on one device. The application, the data, the UI — all on the same machine.

Examples: a stand-alone calculator, a desktop game with local save files, a Microsoft Word installation reading local files.

| ✓ | ✗ |
|---|---|
| No network involved | No sharing — each user has their own copy |
| Simple to deploy | Can't synchronise across devices |
| Works offline | Hard to update centrally |

Single-tier is largely irrelevant for modern web apps but underpins much of the "local-first" software movement.

### Two-tier (client + server)

Client and server. The client does some UI work; the server holds data and serves it.

In the simplest two-tier setup, the client talks directly to a database (no application server in between):

```
  Client (UI + business logic) ──▶ Database (storage)
```

Examples: a desktop app that connects directly to a shared SQL database. Older client-server enterprise apps.

| ✓ | ✗ |
|---|---|
| Centralised data | Client carries business logic — multiple clients must be kept in sync |
| Multiple users share data | Database connections exposed to clients (security risk) |
| | Hard to scale clients independently of storage |

Modern web apps rarely use a clean two-tier architecture.

### Three-tier (presentation, logic, data) — **the dominant model**

The standard modern web app structure:

```
  Client            App Server              Database
  (browser, app)    (business logic)        (storage)
       │                  │                      │
       │ ── HTTP ──▶      │                      │
       │                  │ ── SQL/queries ──▶   │
       │                  │ ◀────── results ──   │
       │ ◀── HTTP ──      │                      │
```

The three tiers map to:

1. **Presentation tier** — the client (browser, mobile app). Renders the UI.
2. **Application tier** — the server-side application code. Handles business logic, orchestrates data access.
3. **Data tier** — the database (and possibly cache, search index). Stores and retrieves data.

Why this won:

- **Separation of concerns**: each tier can be developed, deployed, and scaled independently.
- **Security**: clients never touch the database directly. The app tier validates and authorizes.
- **Scaling**: you can add more app servers without touching the database, or vice versa.
- **Multi-client**: the same app tier serves browsers, mobile apps, third-party API consumers.

This is the model you should default to.

### N-tier — when three isn't enough

For larger applications, the three-tier model splits further:

```
  Client → CDN → Load Balancer → Web Servers → API Gateway → 
  → Application Services → Cache → Database (with replicas)
```

Each box is its own tier. You might also add:

- **Background workers** consuming a job queue.
- **Search index** (Elasticsearch).
- **Object storage** (S3) for files.
- **Message broker** (Kafka, RabbitMQ) for async communication.

N-tier is what modern cloud apps look like in production. The trade-off is operational complexity — more tiers means more things to monitor, deploy, secure.

## When to add a tier

Three questions:

1. **Does the tier have a distinct responsibility?** (Not just "another machine for performance" — that's horizontal scaling, not a new tier.)
2. **Is the tier independently deployable and scalable?** Can it grow or shrink without affecting the others?
3. **Does separation buy security, fault isolation, or development velocity?**

If yes to all three, add the tier. Otherwise, you're just adding latency and complexity.

## The "tier" decision in practice

Most web apps start as three-tier:

- Browser → Rails/Django/Node server → Postgres

As they scale, they grow extra tiers:

- Add a CDN in front (caches static assets).
- Add a load balancer (distributes across multiple app servers).
- Add a cache (Redis) between app and DB.
- Add background workers (Sidekiq / Celery) for slow tasks.
- Split the monolith into microservices.

Each addition solves a specific scaling or organizational problem. **Don't add tiers preemptively** — let the bottleneck dictate the architecture.

Up next: REST APIs, the dominant protocol for client-server communication on the modern web.
