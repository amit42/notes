# 4.6 — The MEAN Stack (and modern alternatives)

> The classic JavaScript full-stack: **M**ongoDB + **E**xpress + **A**ngular + **N**ode. A common starter pattern for "I want one language across the stack." This chapter walks the architecture, project layout, and modern alternatives (MERN, Next.js, Remix). Use it as a roadmap if you're building a small/medium full-stack JS app.

## The stack at a glance

```
┌────────────────────────────────┐
│  Browser (Angular SPA)         │  ← UI, client-side routing
└─────────────┬──────────────────┘
              │  HTTP/JSON
┌─────────────▼──────────────────┐
│  Node.js + Express             │  ← REST API
│  (controllers, middleware)     │
└─────────────┬──────────────────┘
              │  Mongoose ODM
┌─────────────▼──────────────────┐
│  MongoDB                       │  ← document store
└────────────────────────────────┘
```

One language (JavaScript / TypeScript) on the browser, the server, and the data model. Mongoose adds schema-like guarantees over MongoDB.

## When MEAN makes sense

- You already know Angular and want one team across the stack.
- The data is naturally document-shaped (variable schema, nested objects).
- You're starting from scratch and want to ship a CRUD app quickly.

## When MEAN doesn't make sense

- **Relational data** with many joins → use Postgres + Prisma / Drizzle.
- **You don't already know Angular** → MERN (React) or Vue or SvelteKit are usually easier to pick up.
- **Server-rendered SEO matters** → Next.js or Remix beats client-side Angular for SEO out of the box.
- **Production-grade typed end-to-end** → tRPC, GraphQL with codegen.

## Project layout

A pragmatic structure:

```
my-app/
├── packages/                  # if monorepo
│   ├── api/                   # Express server
│   │   ├── src/
│   │   │   ├── models/        # Mongoose schemas
│   │   │   │   ├── User.ts
│   │   │   │   └── Order.ts
│   │   │   ├── routes/        # Express routers
│   │   │   │   ├── users.ts
│   │   │   │   └── orders.ts
│   │   │   ├── middleware/    # auth, error-handling
│   │   │   ├── services/      # business logic
│   │   │   ├── config.ts
│   │   │   └── index.ts       # server entry
│   │   └── package.json
│   └── web/                   # Angular SPA
│       ├── src/app/
│       │   ├── components/
│       │   ├── services/      # HTTP clients
│       │   ├── models/        # TS interfaces matching API
│       │   └── app.module.ts
│       └── package.json
└── package.json
```

Or, single repo with `api/` and `web/` siblings — both work. The monorepo helps when you want to share TS interfaces between client and server.

## Express skeleton

```typescript
// api/src/index.ts
import express from 'express';
import mongoose from 'mongoose';
import { userRouter } from './routes/users';
import { orderRouter } from './routes/orders';

const app = express();
app.use(express.json());
app.use(authMiddleware);
app.use('/api/users', userRouter);
app.use('/api/orders', orderRouter);
app.use(errorMiddleware);

await mongoose.connect(process.env.MONGO_URL!);
app.listen(3000, () => console.log('server on :3000'));
```

A modern variant uses **Fastify** instead of Express (faster, better TypeScript support, schema validation built in).

## Mongoose schema

```typescript
// api/src/models/User.ts
import { Schema, model } from 'mongoose';

const UserSchema = new Schema({
  email:    { type: String, required: true, unique: true, index: true },
  name:     { type: String, required: true },
  passwordHash: { type: String, required: true, select: false },  // not returned by default
  createdAt: { type: Date, default: Date.now },
});

UserSchema.index({ email: 1 });

export const User = model('User', UserSchema);
```

```typescript
// api/src/routes/users.ts
import express from 'express';
import { User } from '../models/User';

export const userRouter = express.Router();

userRouter.get('/:id', async (req, res) => {
    const user = await User.findById(req.params.id);
    if (!user) return res.status(404).json({ error: 'not found' });
    res.json(user);
});

userRouter.post('/', async (req, res) => {
    const user = await User.create(req.body);
    res.status(201).json(user);
});
```

## Auth flow

Standard JWT pattern:

1. `POST /auth/login` → server validates credentials, returns JWT.
2. Client stores JWT (httpOnly cookie preferred; localStorage if you must — XSS risk).
3. Every subsequent request: `Authorization: Bearer <jwt>` header.
4. Server middleware verifies the JWT and attaches `req.user`.

```typescript
// api/src/middleware/auth.ts
import jwt from 'jsonwebtoken';
export function authMiddleware(req, res, next) {
    const token = req.headers.authorization?.replace('Bearer ', '');
    if (!token) return res.status(401).json({ error: 'unauthorized' });
    try {
        req.user = jwt.verify(token, process.env.JWT_SECRET!);
        next();
    } catch (e) {
        res.status(401).json({ error: 'invalid token' });
    }
}
```

See [Backend/05_Web_Security/04-cookies-and-session-security.md](../../Backend/05_Web_Security/04-cookies-and-session-security.md) for production-grade JWT discussion.

## Angular client skeleton

```typescript
// web/src/app/services/user.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class UserService {
    constructor(private http: HttpClient) {}
    get(id: string) { return this.http.get<User>(`/api/users/${id}`); }
    create(user: NewUser) { return this.http.post<User>('/api/users', user); }
}
```

```typescript
// web/src/app/users/user-list.component.ts
@Component({ /* ... */ })
export class UserListComponent {
    users$ = this.userService.list();
    constructor(private userService: UserService) {}
}
```

## Modern MEAN alternatives (2026 stack)

| Alternative | What's different | Why |
|---|---|---|
| **MERN** | React instead of Angular | Easier learning curve, larger ecosystem |
| **Next.js + Mongoose** | One framework, SSR + API routes | SEO, simpler deploy (Vercel) |
| **Next.js + Prisma + Postgres** | Replace MongoDB with Postgres | Relational queries, type-safe with Prisma |
| **Remix + Drizzle + Postgres** | Web-platform-first | Simpler mental model |
| **tRPC + Next.js** | Replace REST with end-to-end typed RPC | No API contracts to maintain |
| **SvelteKit** | Replace Angular/React with Svelte | Smaller bundles, simpler reactivity |

The MERN / Next.js + Postgres + Prisma combo is the most common 2026 production stack for full-stack JS startups.

## Deployment

| Component | Where |
|---|---|
| MongoDB | MongoDB Atlas (managed) — see [05-mongodb-atlas-and-serverless.md](./05-mongodb-atlas-and-serverless.md) |
| API | Vercel, Railway, Fly.io, AWS App Runner, or container on K8s |
| Web | Vercel, Netlify, Cloudflare Pages, S3+CloudFront for static SPAs |

For ~production:
- Atlas free tier → Atlas dedicated cluster (M10+) when you outgrow free.
- API on Vercel functions or a Railway service.
- SPA on Vercel / Netlify / Pages, with API behind same domain for cookie auth.

## What's missing from this tutorial

This is a roadmap, not a step-by-step build guide. To actually ship:

1. **Validation** — `zod` or `joi` on the request body before hitting Mongoose.
2. **Pagination** — every list endpoint needs cursor or offset pagination.
3. **Error handling** — central error middleware mapping exceptions to status codes.
4. **Testing** — Jest for unit, Supertest for HTTP, Playwright for end-to-end.
5. **Observability** — request logging (`pino`), error reporting (Sentry), metrics (Prometheus or hosted).
6. **CI/CD** — see [DevOps/06_CICD_and_GitOps/](../../DevOps/06_CICD_and_GitOps/01-cicd-mental-model.md).

## Summary

| Aspect | MEAN traditional | 2026 default |
|---|---|---|
| Frontend | Angular | React or Next.js |
| Server | Express | Express or Fastify or Next.js API routes |
| ODM | Mongoose | Mongoose if MongoDB; Prisma/Drizzle if Postgres |
| DB | MongoDB | MongoDB or Postgres |
| Auth | JWT cookies | JWT cookies or Lucia Auth or Clerk |
| Deploy | Heroku (RIP) → custom | Vercel / Railway / Fly.io |

MEAN is still a perfectly viable stack; the J-everywhere story is its main selling point. But Postgres + Next.js + Prisma + tRPC has eaten most of that niche for new projects.

Next chapter: cross-cutting database concerns (chapter 5).
