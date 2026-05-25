# 1.6 — Micro Frontends

> If microservices on the backend let independent teams own services, **micro frontends** apply the same idea to the UI. Each team owns a vertical slice (its API + its UI), composed at runtime into one app. It's an answer to monolithic frontends where 20 teams fight in one React codebase. Like microservices, micro frontends are mostly **overkill** — but in the right org, they unblock real velocity.

## The motivating problem

A 10-team org with a single SPA repo. Every team's PR competes for review. Bundles bloat. Deploys are coordinated. A bug in team A's code breaks team B's feature in production. Frontend monoliths suffer the same coordination tax that drove the microservices movement on the backend.

Micro frontends are the architectural answer: **each team ships its own frontend independently**, and the runtime composes them.

## Integration approaches

Five common patterns, from least to most modern:

### 1. iframe-based composition (legacy)

```html
<div>
  <iframe src="https://orders.example.com/orders-widget"></iframe>
</div>
```

- Pros: full isolation (separate document, JS contexts, even origins).
- Cons: ugly UX (sizing/styling friction), poor cross-frame communication, accessibility issues.
- **Don't pick this for new work** unless isolation is paramount (e.g., embedding 3rd-party widgets).

### 2. Server-side composition / SSI

The server stitches HTML fragments from different upstream services before responding.

```nginx
# Edge proxy includes other services' HTML chunks
<!--# include virtual="/orders-widget" -->
```

- Pros: SEO-friendly, fast first paint.
- Cons: tight runtime coupling at the edge; complexity in caching layers.
- Used by some legacy CMS-style apps; rare for new SPAs.

### 3. Build-time composition

Each team publishes an npm package; the shell app installs them at build time.

- Pros: simple model — just npm dependencies.
- Cons: defeats the whole point — every change requires a coordinated rebuild and redeploy of the shell. Effectively monolithic.

### 4. Runtime composition via Module Federation (modern default)

Webpack 5+ introduced **Module Federation**: a build-time configuration that allows one bundle to dynamically load code from another, served independently.

```js
// shell webpack config
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    orders: 'orders@https://orders.example.com/remoteEntry.js',
    profile: 'profile@https://profile.example.com/remoteEntry.js',
  },
});

// shell code
const Orders = React.lazy(() => import('orders/Widget'));
```

The shell knows about the remote at config time; at runtime, it lazy-loads the remote's bundle directly from the remote's origin. Each remote deploys independently.

- Pros: independent deploys, shared chunks (React, react-dom) deduplicated automatically, the modern default.
- Cons: still requires coordination on shared library versions; tooling immaturity outside Webpack (Vite catching up).

### 5. single-spa + similar frameworks

A meta-framework that loads multiple SPAs into one shell, regardless of their internal framework (React, Vue, Angular can coexist).

```js
registerApplication({
  name: 'orders',
  app: () => import('orders-app'),
  activeWhen: ['/orders'],
});
```

- Pros: framework-agnostic, mature.
- Cons: extra runtime, route conflicts, harder upgrades.

## The shell vs the remotes

A typical micro-frontend app has:

| Layer | Role |
|---|---|
| **Shell (root config)** | Auth, routing, shared state, error boundaries, layout |
| **Remotes (apps)** | Each owns a route or vertical slice |
| **Shared library** | Design system, utilities — versioned package |

The shell is the only point of coordination. Remotes never reference each other directly.

```
                   ┌─────────────────────┐
                   │   Shell (root)      │
                   │  Auth, Layout, Nav  │
                   └─────────┬───────────┘
                             │
        ┌────────────────────┼─────────────────────┐
        ▼                    ▼                     ▼
  ┌───────────┐       ┌────────────┐       ┌────────────┐
  │  Orders   │       │  Profile   │       │  Checkout  │
  │  (Team A) │       │  (Team B)  │       │  (Team C)  │
  └───────────┘       └────────────┘       └────────────┘
```

## Trade-offs

The **case for** micro frontends:
- 10+ teams owning distinct verticals.
- Independent deploys are valuable to the business.
- A coordinated release of the whole app blocks 5+ teams.
- Bundles are growing past 3-4 MB.

The **case against** (most teams):
- Duplicated dependencies in each remote (React, design system).
- Cross-remote interactions are awkward (events, shared state).
- Debugging across remote boundaries is harder.
- More infra (each remote needs a build pipeline, hosting, CDN).
- Performance cost: extra network requests on first load.

## When NOT to use

- **< 5 frontend teams** — coordination is solvable with branching, code review, ownership.
- **Coupling between features** — if changing X always means changing Y, they belong in one app.
- **You're already on a fast framework with code-splitting** — Next.js + RSCs + route-level code-split solves most "huge bundle" complaints.

## Cross-cutting concerns

Even with independent deploys, you need shared infrastructure:

| Concern | How |
|---|---|
| **Auth** | Shell handles login; passes user context (token, cookie) into remotes |
| **Routing** | Shell owns top-level; remotes own sub-routes via prefixed paths |
| **State** | Avoid shared state. If unavoidable: shared store via a package, or events |
| **Design system** | One published design system; lockstep version upgrades or backwards-compat policy |
| **Telemetry** | Each remote reports under its own service name; correlation via shared trace IDs |
| **Performance budgets** | Per-remote bundle size budgets in CI |

## 2026 guidance

- **Default**: Module Federation if you must. Tooling has matured (Vite has plugins; Rspack supports it natively).
- **Avoid iframes** for net-new apps.
- **For most teams**: a well-structured monolith with code-splitting (Next.js App Router, Remix, vanilla React with React.lazy) beats micro frontends on both performance and developer experience. Use the architecture only when team coordination is the actual bottleneck.

## Summary

| Approach | Use when |
|---|---|
| iframe | Embedding hostile / 3rd-party content |
| Server-side composition | SSR / SEO with legacy stack |
| Build-time composition | Don't (monolith in disguise) |
| **Module Federation** | Modern default for true micro frontends |
| single-spa | Mixed-framework legacy migration |

Micro frontends are an organizational solution, not a technical one. If a single team can't ship cleanly today, splitting the codebase rarely fixes that.

Next: mobile apps.
