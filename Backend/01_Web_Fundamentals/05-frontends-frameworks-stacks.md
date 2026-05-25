# 1.5 — Frontends, Frameworks, and Software Stacks

> Frontend (browser) and backend (server) speak different languages and have different concerns. **Frameworks** standardise how each is built. **Stacks** are the named combinations of language + framework + database that recur in production. Knowing the common ones lets you read job descriptions and architecture diagrams quickly.

## Frontend — the client side

What runs in the browser. Three languages, three roles:

| Language | What it does |
|---|---|
| **HTML** | Structure — what content exists and how it nests |
| **CSS** | Presentation — colours, fonts, layout, animations |
| **JavaScript** | Behaviour — interaction, fetch, dynamic updates |

Plus increasingly **TypeScript** (JS with types) is the default for non-trivial apps.

### HTML in 30 seconds

HTML is a markup language. You wrap content in **tags** that describe its meaning:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Welcome</h1>
    <p>This is a <a href="/about">link to about</a>.</p>
  </body>
</html>
```

Tags come in opening/closing pairs (`<p>...</p>`); some are self-closing (`<img>`, `<br>`). Tags carry **attributes** that add information (`<a href="/about">`).

### CSS in 30 seconds

CSS styles HTML. Three ways to attach styles:

| Method | Where the CSS lives |
|---|---|
| **Inline** | In the HTML tag's `style` attribute. Avoid. |
| **Internal** | Inside `<style>` in the HTML head. OK for small things. |
| **External** | In a separate `.css` file linked from HTML. Preferred. |

```css
/* External: styles.css */
h1 { color: blue; font-size: 24px; }
.container { display: flex; max-width: 800px; }
```

Linked from HTML:

```html
<link rel="stylesheet" href="styles.css">
```

Modern CSS adds layout systems (Flexbox, Grid), animations, custom properties (variables), and preprocessors (Sass, Less) that compile to CSS.

### JavaScript in 30 seconds

JS makes pages interactive. You can:
- Listen for events (clicks, scroll, keypress).
- Fetch data from the server.
- Manipulate the page (DOM).
- Hold state.

Modern frontend frameworks abstract over raw DOM manipulation.

## Frontend frameworks

Building a complex UI by hand-coding DOM updates is painful. Frameworks turn the UI into **declarative components** — you describe what the UI *should* look like for a given state; the framework figures out what to change.

The major ones:

| Framework | Style | Notes |
|---|---|---|
| **React** | Component model, JSX (HTML-in-JS) | Most popular; broad ecosystem |
| **Vue** | Component model, template syntax | Smooth learning curve; popular in Asia |
| **Angular** | Full framework (DI, routing, etc.) | Enterprise-favoured, opinionated |
| **Svelte** | Compile-time framework | Smaller bundle, simpler model |
| **Solid** | React-like API, no virtual DOM | Newer, performance-focused |

For new projects in 2026, default to **React + TypeScript** unless you have a specific reason otherwise. The ecosystem (libraries, hiring, docs) is largest.

### Meta-frameworks

These wrap a UI framework with routing, server-side rendering, and other production concerns:

- **Next.js** (React) — dominant in production
- **Nuxt** (Vue)
- **Remix** (React, slightly different philosophy)
- **SvelteKit** (Svelte)

For a non-trivial app, you almost always reach for one of these instead of bare React/Vue/Svelte.

## Micro-frontends

When a frontend grows large (multiple teams, multiple business domains), you can split it across teams the way backends split into microservices. Each team owns part of the UI as a self-contained unit.

| ✓ | ✗ |
|---|---|
| Teams ship independently | Coordination overhead |
| Tech-stack diversity per piece | Bundle bloat (multiple framework copies) |
| Smaller blast radius for changes | Auth, design, performance harder to keep consistent |

Use micro-frontends when the org is genuinely large and the cost of monolithic frontend coordination outweighs the integration cost. Default for new mid-sized projects: monolithic frontend.

## Backend frameworks

A backend framework gives you routing, request handling, ORM, middleware, and other ergonomics on top of a programming language.

Common pairings:

| Language | Frameworks | Common in |
|---|---|---|
| **Node.js / TypeScript** | Express, Fastify, NestJS, Koa | Startups, fullstack JS teams |
| **Python** | Django, Flask, FastAPI | ML/data-heavy backends, scripts-grown-up |
| **Ruby** | Rails | Mature SaaS, classical webapps |
| **Java / Kotlin** | Spring (Boot), Quarkus, Micronaut | Enterprise, JVM shops |
| **Go** | Gin, Echo, Fiber, stdlib | Performance-critical services, infra |
| **C# / .NET** | ASP.NET Core | Microsoft-stack enterprises |
| **PHP** | Laravel, Symfony | Legacy + lots of CMSes (WordPress) |
| **Rust** | Axum, Actix | Performance-critical or embedded backends |
| **Elixir** | Phoenix | Real-time, concurrent apps (chat, multiplayer) |

The framework's job:

- Map HTTP requests to handler functions (routing).
- Parse request bodies and query params.
- Talk to databases (or wrap an ORM).
- Run middleware (auth, logging, rate limiting).
- Render responses (JSON, HTML).

## Node.js — the JS-on-server world

A quick aside: Node.js is the runtime that lets JavaScript run **outside the browser**. Without Node, JS was browser-only. With Node, you can write a backend in JS too.

A bare-bones Node HTTP server:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(3000, () => {
  console.log('Server listening on port 3000');
});
```

Why Node took off:
- One language across frontend and backend.
- Fast for I/O-heavy workloads (async event loop).
- Huge package ecosystem (npm).
- Easy for fullstack JS teams.

Limitations: not great for CPU-heavy work (single-threaded). Use Go, Rust, or worker processes for that.

## Software stacks — named combinations

A **stack** is a recurring combination of language + frameworks + database. Knowing the common ones is conversational shorthand:

### Classical full-stack JS

- **MEAN**: MongoDB + Express + Angular + Node
- **MERN**: MongoDB + Express + React + Node (more common today)
- **MEVN**: MongoDB + Express + Vue + Node

### Python-heavy

- **Django + Postgres** — classic for content sites and admin-heavy apps
- **FastAPI + Postgres** — modern, type-driven, popular for ML-adjacent APIs

### Ruby

- **Rails + Postgres** — the original "convention-over-configuration" stack

### Microsoft

- **.NET + SQL Server** — enterprise standard for Microsoft-aligned orgs

### JVM

- **Spring Boot + Postgres / Oracle** — enterprise Java
- **Spring Boot + Kafka + Kubernetes** — modern microservices on the JVM

### Go-flavored

- **Go + Postgres + Redis** — modern infra-heavy services

### LAMP — the classic

- **L**inux + **A**pache + **M**ySQL + **P**HP — dominated web 1.0 → 2.0
- Still powers WordPress and a vast amount of legacy web

When you say "we're a Rails shop" or "we use Next.js + Postgres", you're naming the stack. Stacks define hiring, libraries, deployment patterns.

## Software process — how teams build

Brief tour of how the engineering process is structured around the code:

| Model | Description | When it works |
|---|---|---|
| **Waterfall** | Sequential: requirements → design → build → test → deploy | Highly regulated, stable requirements (rare in web) |
| **Incremental** | Build in small chunks, each adding value | Most teams today; the default |
| **TDD** (Test-Driven Development) | Write tests first, code to pass them | Critical-correctness code (payments, parsers) |
| **Reuse-oriented** | Compose from existing libraries / services | Most modern teams via npm/pip/etc. |
| **Agile / Scrum / Kanban** | Iterative, small batches, frequent feedback | The default for most product teams |

Concrete tooling around the process:

- **Version control**: Git. Hosted on GitHub, GitLab, Bitbucket.
- **CI/CD**: GitHub Actions, CircleCI, Jenkins — automate build, test, deploy on every commit.
- **Containers + orchestration**: Docker + Kubernetes (covered in chapter 4).
- **Observability**: logs, metrics, traces. Datadog, New Relic, Prometheus + Grafana.

## What does this mean for backend engineering?

Three takeaways from this whirlwind:

1. **The frontend dictates what your APIs need to expose.** SSR backends serve HTML; CSR backends serve JSON; hybrid backends do both.

2. **Pick stack diversity intentionally**. Heterogeneous stacks (microservices in different languages) work — but only when the team is large enough to justify the cost. Default to a single stack until you can't.

3. **Frameworks are a tool, not a religion.** Most production backends use one. Pick one that suits the language and team. Don't argue about React vs Vue when the actual bottleneck is the database.

This concludes the Web Fundamentals chapter. Next chapter goes deep into networking — the foundations everything else rides on.
