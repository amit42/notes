# 1.3 — REST APIs

> **REST** (Representational State Transfer) is the dominant style for designing web APIs. The client treats server resources as URLs; standard HTTP verbs (GET, POST, PUT, DELETE) describe what to do with them. Stateless, cacheable, and — done well — a joy to work with.

## What REST actually is

REST is an **architectural style**, not a protocol. Roy Fielding coined it in his 2000 PhD thesis. It defines a set of constraints; if your API satisfies them, it's RESTful.

The five core constraints:

1. **Client-server**: separation of concerns, client doesn't know server internals.
2. **Stateless**: each request carries everything needed to process it. Server holds no session state.
3. **Cacheable**: responses must say whether they're cacheable and for how long.
4. **Uniform interface**: a consistent way to identify and manipulate resources (the "REST verbs").
5. **Layered system**: intermediaries (caches, gateways, load balancers) can sit between client and server transparently.

Most "REST APIs" you'll meet satisfy 3–4 of these. That's fine — REST is a discipline, not a religion.

## Resources and URLs

In REST, the **resource** is the noun, and the URL is its address.

```
  https://api.example.com/users/42/orders/100
                          └─┬─┘ └┬┘└─┬──┘└┬┘
                           |    |    |     └─ specific order
                           |    |    └─ orders collection (of user 42)
                           |    └─ specific user
                           └─ users collection
```

URLs are **hierarchical** and made of nouns (not verbs):

| ✅ Good | ❌ Bad |
|---|---|
| `/users` | `/getAllUsers` |
| `/users/42` | `/getUser?id=42` |
| `/users/42/orders` | `/getUserOrders?userId=42` |

The HTTP verb does the verb work — see next section.

## HTTP verbs — what to do with resources

Five primary verbs:

| Verb | Use | Idempotent? | Safe? |
|---|---|---|---|
| **GET** | Read a resource | Yes | Yes |
| **POST** | Create a new resource (or trigger a side-effect) | No | No |
| **PUT** | Replace a resource | Yes | No |
| **PATCH** | Partial update | Often yes | No |
| **DELETE** | Remove a resource | Yes | No |

Two key terms:

- **Safe**: doesn't change server state. GET should never modify anything.
- **Idempotent**: applying the same operation N times has the same effect as applying it once. PUT and DELETE are idempotent; POST usually isn't.

### Examples

```http
GET    /users               → list all users
GET    /users/42            → fetch user 42
POST   /users               → create a new user (body in payload)
PUT    /users/42            → replace user 42
PATCH  /users/42            → modify some fields of user 42
DELETE /users/42            → delete user 42

GET    /users/42/orders     → orders of user 42
POST   /users/42/orders     → create new order for user 42
GET    /users/42/orders/100 → specific order of user 42
```

The verb + URL together describe the operation. The request body (for POST/PUT/PATCH) carries the data; the response carries the result.

## Status codes — what happened

The response carries a three-digit status code. The first digit tells you the broad category:

| Range | Meaning | Common examples |
|---|---|---|
| **1xx** | Informational | 100 Continue (rare) |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirect | 301 Moved Permanently, 304 Not Modified |
| **4xx** | Client error — *you* messed up | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity |
| **5xx** | Server error — *we* messed up | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

### A common-status cheat sheet for typical REST APIs

| Operation | Success | Failure modes |
|---|---|---|
| GET /resource | 200 OK | 404 Not Found |
| POST /resource | 201 Created | 400, 409 Conflict, 422 |
| PUT /resource | 200 OK or 204 No Content | 400, 404 |
| DELETE /resource | 204 No Content | 404, 409 |
| Authentication missing/wrong | n/a | 401 Unauthorized |
| Authenticated but not allowed | n/a | 403 Forbidden |

Use `404` only when the resource doesn't exist; `403` when it exists but the user can't see it.

## Request/response anatomy

A typical REST request:

```http
POST /users HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbG...
Content-Type: application/json
Content-Length: 73

{
  "name": "Alice",
  "email": "alice@example.com"
}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /users/42

{
  "id": 42,
  "name": "Alice",
  "email": "alice@example.com",
  "createdAt": "2026-05-24T15:30:00Z"
}
```

Key headers:

- `Content-Type` — what's in the body (almost always `application/json` for REST today).
- `Authorization` — credentials, usually a Bearer token (JWT, OAuth) or API key.
- `Accept` — what content types the client can handle.
- `Location` — for 201 Created, where the new resource lives.
- `Cache-Control` — how (and whether) the response should be cached.

## Statelessness — the most important constraint

Every request must carry everything needed to process it. The server holds **no session state** between requests.

This means:

- Each request includes its own authentication (token in header).
- The server can't say "remember what you told me last time" — the client must repeat it.
- Any server in a cluster can handle any request from any client (huge scaling win).

Practical implications:

- **No server-side sessions** (or, if you have them, store them in a shared cache like Redis, not in process memory).
- **JWTs and bearer tokens** carry the user's identity and permissions in every request.
- **Idempotency keys** for POSTs that should be safe to retry.

The trade-off: requests are bigger (more headers), and some patterns (like multi-step workflows) require client-side coordination. The win: massive scalability.

## What people get wrong

Common REST anti-patterns:

### 1. Verbs in URLs

```
❌ POST /api/createUser
✅ POST /api/users
```

### 2. GETs that modify state

```
❌ GET /api/users/42/delete
✅ DELETE /api/users/42
```

A GET request that has side-effects can be triggered by web crawlers, link prefetchers, browser back buttons — disaster.

### 3. Returning 200 for errors

```
❌ HTTP/1.1 200 OK
   { "error": "user not found" }
✅ HTTP/1.1 404 Not Found
   { "message": "user not found" }
```

The HTTP status code is the primary error signal. Use it.

### 4. Inconsistent naming

```
❌ /getUserById, /users/{id}/fetch, /retrieve-user/{id}
✅ /users/{id}
```

Pick a convention. Use it everywhere. Make it kebab-case or snake-case consistently.

### 5. Returning everything always

Endpoints that return every field of every related resource make payloads huge. Allow filtering:

```
GET /users/42?fields=name,email
GET /users/42?include=orders
```

Or use a query language like GraphQL when REST gets cumbersome.

## Where REST stops fitting

REST shines for:

- CRUD APIs (create, read, update, delete on resources).
- Public APIs (third parties consuming them).
- Cacheable read-heavy APIs.

REST gets awkward for:

- **Real-time updates** (use WebSockets, Server-Sent Events).
- **Streaming** (use HTTP/2 streams or gRPC).
- **Complex multi-resource queries** (use GraphQL).
- **Internal RPC at high throughput** (use gRPC, which has typed schemas and binary encoding).

For 90% of public-facing APIs, REST is still the right choice in 2026. Knowing when to reach for the alternatives is the skill.

Up next: push vs. pull — how clients and servers can communicate beyond simple request/response.
