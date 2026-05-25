# 1.4 — HTTP Push vs Pull, and Server-Side vs Client-Side Rendering

> Plain HTTP is a **pull** protocol — the client asks, the server answers. For real-time updates (chat, notifications, live scores), you need a way for the server to **push** to the client. There are several mechanisms, each with different trade-offs. Separately, the choice between **server-side** and **client-side rendering** determines where HTML gets assembled.

## Pull — the default

The client requests data; the server responds. Period.

```
   Client                          Server
     │                                │
     │ ── HTTP GET /messages ──▶      │
     │ ◀─── 200 OK [data] ────        │
     │                                │
     │  (waits / polls / sleeps)      │
     │                                │
     │ ── HTTP GET /messages ──▶      │
     │ ◀─── 200 OK [data] ────        │
```

The client decides when to ask. For most read-heavy uses (browsing a catalog, reading articles, viewing dashboards), pull is perfect.

### Polling — repeatedly pulling

When the client wants "fresh" data, it polls — repeatedly asks. Two flavours:

**Short polling**: the client asks every N seconds.

```js
setInterval(() => fetch('/api/messages'), 5000);  // every 5s
```

Simple, but wasteful. Most requests return nothing new. Bandwidth wasted, server load wasted.

**Long polling**: the client opens a request and the server holds it open until there's something new to send (or a timeout fires).

```
   Client                          Server
     │                                │
     │ ── GET /messages?since=N ──▶   │
     │                                │
     │  (server holds the request)    │
     │                                │
     │      ... 30s pass ...          │
     │                                │
     │  (new message arrives)         │
     │ ◀── 200 OK [data] ────         │
     │                                │
     │ ── GET /messages?since=N ──▶   │
     │  (re-opens immediately)        │
```

Better than short polling — fewer round-trips when nothing's happening. Still kludgy, and ties up a server connection per client.

Today, long polling is mostly a fallback when WebSockets aren't available.

## Push — server-initiated

For real-time apps (chat, notifications, collaborative editing, live scores, multiplayer games), pull-based polling can't keep up. You need **push** — the server tells the client when something changes.

Three modern push mechanisms:

### 1. Server-Sent Events (SSE)

A one-way push channel from server to client, over a single HTTP connection that stays open.

```js
const events = new EventSource('/api/notifications');
events.onmessage = (e) => console.log('got:', e.data);
```

The server streams `data: ...\n\n` messages over the connection indefinitely.

| ✓ | ✗ |
|---|---|
| Simple HTTP, no special protocol | One-way only (server → client) |
| Built into browsers (`EventSource`) | Works over HTTP/1.1, less efficient at scale than HTTP/2 |
| Auto-reconnect | Some firewalls/proxies kill long-lived connections |

Use SSE when:
- You only need server → client.
- The events are infrequent (notifications, status updates).

### 2. WebSockets

A full-duplex (both-ways) persistent connection. Starts as HTTP and "upgrades" to the WebSocket protocol.

```js
const ws = new WebSocket('wss://api.example.com/chat');
ws.onmessage = (e) => console.log('received:', e.data);
ws.send('hello server');
```

| ✓ | ✗ |
|---|---|
| Bi-directional, low latency | More complex protocol; needs a WS-compatible server |
| Efficient for high-frequency messages | Stateful (one connection per client) |
| Persistent connection | Doesn't compose with HTTP caches / CDNs |

Use WebSockets when:
- Bi-directional communication is needed (chat, multiplayer games, collaborative editing).
- Messages flow frequently in both directions.

WebSockets are now first-class on every modern browser and server framework.

### 3. HTTP/2 server push (and HTTP/3)

Within an HTTP/2 connection, the server can proactively push resources the client hasn't yet asked for — useful for preloading CSS/JS/images you know it'll need.

Not really a chat-style "push" mechanism though. Browser support for HTTP/2 push has dwindled; mostly the platform encourages alternatives (preload headers, service workers).

### Webhooks — server-to-server push

For backend-to-backend, you typically register a **webhook URL**. When something happens, the source service POSTs to your URL. Example: Stripe POSTs to `/your-webhook` when a payment succeeds.

```
   Service A          Service B
     │                     │
   (event happens)         │
     │                     │
     │ ── POST /webhook ──▶│
     │ ◀── 200 OK ─────────│
```

Used heavily for: payment confirmations, GitHub events, third-party integrations.

## Push vs. pull — when to use which

| Need | Use |
|---|---|
| Static or semi-static data (pages, articles) | Pull (cache aggressively) |
| User-initiated actions, CRUD | Pull (REST) |
| Periodic refresh (every minute or more) | Short polling |
| Server-driven updates (notifications, live data) | SSE |
| Bi-directional real-time (chat, gaming, collab) | WebSocket |
| Backend → backend events | Webhooks |

Don't over-engineer. A chat app needs WebSockets. A dashboard that refreshes every 30 seconds is fine with polling.

---

## Client-side vs server-side rendering

Now a different axis: **where does HTML get built?**

### Server-side rendering (SSR)

The server assembles the full HTML and sends it ready-to-render.

```
   Server                                Client browser
     │                                          │
     │ ── builds full HTML ──┐                  │
     │                       │                  │
     │ ◀─────────────────────┘                  │
     │                                          │
     │ ── HTTP response ─── full HTML ──────▶   │
     │                                          │
     │                                  (browser parses + paints)
```

Examples: classic PHP/Rails/Django apps. The server queries the database, fills in a template, returns HTML.

| ✓ | ✗ |
|---|---|
| Fast initial paint (HTML arrives ready) | Every interaction reloads the page (or partial — Turbo, htmx) |
| SEO-friendly (search engines see content immediately) | Server load per page render |
| Works without JavaScript | More server cycles |

### Client-side rendering (CSR)

The server sends a minimal HTML shell + JS. The browser runs the JS, fetches data via APIs, and builds the UI in the browser.

```
   Server                                Client browser
     │                                          │
     │ ── HTTP GET / ─────────────────────────▶  │
     │ ◀── HTML shell + JS bundle ──────────    │
     │                                          │
     │                                   (JS runs, fetches data)
     │ ◀── HTTP GET /api/data ──────────────    │
     │ ── JSON response ────────────────────▶   │
     │                                          │
     │                                   (JS builds UI)
```

Examples: React, Vue, Angular single-page apps (SPAs).

| ✓ | ✗ |
|---|---|
| Smooth in-app navigation (no full reload) | Slow initial paint (must download + run JS first) |
| Rich interactivity | Worse for SEO (search engines see empty shell) |
| Server is just an API | More client work — slower on low-end devices |

### Hybrid — the modern default

Frameworks like **Next.js, Nuxt, Remix, SvelteKit** combine both:

- **First page load**: server-side rendered (fast paint, good SEO).
- **Subsequent navigation**: client-side rendered (no full reload, smooth feel).
- **Data fetching**: can happen on either side, picked per route.

For 2026 production apps, hybrid SSR/CSR is the default for non-trivial frontends. Pure SSR (Rails+Turbo, Phoenix+LiveView, htmx) is having a small renaissance for teams that don't want a heavy JS framework.

## Edge rendering and static generation

Two more variants worth knowing:

### Static Site Generation (SSG)

HTML is built **at build time**, not at request time. Deploys a folder of static `.html` files.

- Fastest possible serving (CDN edge).
- No server runtime needed.
- Limited to content that doesn't depend on per-request data.

Examples: blogs, docs, marketing sites. Frameworks: Hugo, Jekyll, Next.js with `getStaticProps`, Astro.

### Edge Rendering

Same as SSR, but the rendering happens on a CDN edge worker close to the user (Cloudflare Workers, Vercel Edge, Deno Deploy). Combines SSR freshness with CDN locality.

## The summary table

| Pattern | When to use |
|---|---|
| **Static (CDN)** | Marketing site, blog, docs |
| **SSR** | Public content where SEO matters, traditional web app |
| **CSR (SPA)** | Internal apps, app-like UX, where SEO isn't critical |
| **Hybrid SSR + CSR** | Most modern public apps (Next.js etc.) |
| **Edge rendering** | Global apps that need low latency + dynamic data |

For backend engineers, the takeaway: **how the frontend renders shapes what the backend needs to expose**. SSR backends serve full HTML pages. CSR backends serve JSON APIs. Hybrid backends do both — usually as separate routes within the same server.

Up next: frontends, frameworks, software stacks — putting the language and tool choices in context.
