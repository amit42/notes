# 4.10 — Migrating from a Monolith

> Most successful microservices systems started as monoliths. You **shouldn't** rewrite the monolith from scratch — that's the canonical bad idea. Instead, **incrementally extract services** while the monolith keeps running. The dominant pattern: **Strangler Fig**.

## Why teams migrate

Common pressures that justify breaking up a monolith:

1. **Build times** — your monolith takes 20 minutes to build and test.
2. **Deploy risk** — one change in one module risks breaking everything.
3. **Team size** — too many engineers stepping on each other.
4. **Scaling shape** — one feature dominates the load; you'd like to scale just it.
5. **Tech-stack diversity** — you want one part in a different language.
6. **Independent SLAs** — payments need 99.99%; the rest 99%.

If none of these are biting, **stay monolithic**. Migration is months of work.

## What NOT to do: the "rewrite"

The single most common failure mode:

> "Our monolith is a mess. Let's rewrite it as microservices. Two-year project."

What actually happens:
- Year 1: building the new system. Old system keeps running and changing.
- Year 2: new system can't catch up to old's features. Bugs in both.
- Year 3: cancel the rewrite or run two systems forever.

**Don't rewrite. Migrate incrementally.**

## Strangler Fig — the canonical pattern

Named after the strangler fig tree, which grows around an existing tree until it eventually replaces it.

The idea:
1. Put a **routing layer** (API gateway, reverse proxy) in front of the monolith.
2. For each feature you want to extract, build a **new microservice**.
3. Update the routing layer to send that feature's URLs to the new service.
4. Repeat.
5. Eventually the monolith handles nothing (or stays as a small piece).

```
Before:                          During (incremental):                After:
                                                                       
   Clients                          Clients                             Clients
      │                                │                                   │
      ▼                                ▼                                   ▼
  ┌──────────┐                   ┌─────────┐                          ┌─────────┐
  │ Monolith │                   │ Router  │                          │ Router  │
  └──────────┘                   └─┬───┬───┘                          └─┬┬┬┬┬┬──┘
                                   │   │                                │││││││
                                   ▼   ▼                                ▼▼▼▼▼▼▼
                              ┌─────┐ ┌─────────┐                  Many services
                              │ New │ │Monolith │
                              │ svc │ │  (rest) │
                              └─────┘ └─────────┘
```

Each step is small. At every point, the system works. You can pause migration at any state.

## The migration playbook

A repeatable sequence to extract each service:

### Step 1: Pick a clear bounded context

Don't extract random functions. Find a chunk of the monolith that:
- Is one team's responsibility.
- Has clear data ownership (its tables aren't shared with other parts).
- Has reasonable cohesion (the code touches similar concepts).
- Won't require touching every other module to extract.

Good first candidates: notifications, image processing, search, payment integration. Things that are already somewhat isolated.

Bad first candidates: the core ordering flow, user authentication, the main DB transaction logic. Save these for last (or never).

### Step 2: Build the new service alongside

Build the new service without disconnecting the monolith. Keep the old code path running:

```
Monolith ── inline call ──▶ existing code (still works)
       │
       │ also call ──▶  new microservice  (for validation)
       │
       │ compare results
```

This is **shadow traffic** — the monolith calls both implementations, compares results, but uses the monolith's response. You learn whether the new service is correct without risking production.

### Step 3: Migrate writes (carefully)

Once shadow reads confirm the new service is correct:

1. **Dual-write**: monolith writes to both old and new data stores.
2. **Verify** that the new data matches the old.
3. **Switch reads** to the new service.
4. **Backfill** any historical data.
5. **Stop dual-writing** — new service is now source of truth.

Each step can be days or weeks. Don't rush. Verify at every checkpoint.

### Step 4: Route traffic via the gateway

Update your routing layer to send the relevant URLs / requests to the new service instead of the monolith.

If something goes wrong, **route back** to the monolith. Pre-rehearsed rollback.

### Step 5: Delete the old code

When you're confident the new service handles everything: delete the old code from the monolith.

Don't skip this step — leaving dead code rots. It's confusing for new engineers and tempts maintenance.

### Step 6: Repeat

Pick the next bounded context. Do it again. Over months/years, the monolith shrinks.

## Common patterns during migration

### Database-first vs code-first

Two extraction approaches:

**Database-first**: split the data first. Stand up a new DB for the new service; migrate data; then move code to use it.

**Code-first**: move code to a new service that still uses the monolith's DB. Then later, migrate the tables.

Code-first is usually faster but leaves you with shared DB temporarily — accept that as a transition state, not a final state.

### Anti-corruption layer

The new service shouldn't reflect the monolith's design quirks. Wrap interactions with an **ACL** that translates between the new clean model and the legacy mess.

```
   New service (clean model)  ←──ACL──→  Monolith (legacy model)
```

Eventually the ACL goes away (when the monolith disappears). Until then, it's the translation layer.

### Branch by abstraction

A pattern from Continuous Delivery. Within the monolith:

1. Add an **interface / abstraction** in front of the to-be-extracted code.
2. Make the existing code an implementation of that interface.
3. Add a **new implementation** that calls the new service.
4. Feature-flag which implementation is used.
5. Switch over, validate, delete the old implementation.

Avoids a long-lived branch. Everything stays merged in main throughout.

### Outbox pattern for events

If the monolith writes data and other services need to know, use the **outbox pattern**: monolith writes to its DB + an outbox table. A dispatcher reads outbox rows and publishes events. New services subscribe to those events.

This decouples the monolith from the new event-driven services without touching its write paths everywhere.

## Anti-patterns to avoid

### 1. Big-bang migration

"On launch day, we'll switch everything to the new system." This is the rewrite anti-pattern. Don't.

### 2. "Microservices by Slack channels"

You extract services because two teams don't want to talk. The services share databases, share schemas, can't deploy independently. You've doubled the deploy count without buying any of the benefits.

### 3. Distributed monolith

Many services, but they're tightly coupled. One service can't be deployed without coordinating with 4 others. Worse than a monolith.

### 4. Stopping mid-migration

You extract 3 services in year 1, then management priorities shift. You're stuck running a monolith + 3 services forever. Plan for completion, or don't start.

### 5. Migrating without organizational change

Microservices require team ownership, on-call, observability, DevOps. If the org isn't ready, no amount of K8s will save you.

## The honest timeline

A realistic migration from monolith to microservices:

| Phase | Duration | Activities |
|---|---|---|
| Foundation | 3-6 months | Set up K8s/CI/CD/observability, ingress, service mesh |
| First extractions | 6-12 months | 2-3 services extracted, learning curve |
| Steady extractions | 12-24 months | Most services extracted |
| Long tail | 12+ months | Last hard pieces of monolith. Some teams never finish. |

**Three years** is a realistic full-migration timeline for a non-trivial monolith. Plan accordingly.

## When NOT to migrate

Honest assessment — some monoliths should stay monoliths:

- Team size < 15 engineers.
- The monolith is working fine; pain is theoretical not actual.
- No clear bounded-context boundaries.
- No DevOps maturity (K8s, observability, CI/CD).
- The codebase is already modularized internally and that's enough.

For these, refactor toward a **modular monolith** instead — clear internal boundaries, separate modules with explicit interfaces, but one deployment unit. You get many of the architectural benefits without the operational cost.

## A working migration: GitHub's example

GitHub famously spent years migrating from a Rails monolith to microservices and back to a "majestic monolith." They found that for their workload — primarily Git operations + web — a single, well-modularized monolith was the right answer. They extracted only what genuinely needed to be extracted.

This is an important counterexample to "everyone is doing microservices." Sometimes the answer is "be excellent at monolithic engineering."

## Summary

| Question | Answer |
|---|---|
| Should I rewrite my monolith? | No. Migrate incrementally. |
| Where to start? | A clear, somewhat-isolated bounded context. |
| How to extract safely? | Shadow traffic → dual-write → switch reads → delete old. |
| What if I want to give up mid-way? | Plan for incremental wins; each extracted service should pay off. |
| Should I always migrate? | No. Modular monoliths are great for many teams. |
| Timeline? | 2-3 years for full migration of a non-trivial monolith. |

This concludes the Microservices chapter. The patterns here are real but should be applied **only when the team and organization are ready**. Many systems do better without them. Pick consciously.

Next chapter: Web Security.
