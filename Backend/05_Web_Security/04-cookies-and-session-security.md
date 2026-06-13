# 5.4 — Cookies and Session Security

> **Cookies** are how HTTP carries state across requests — primarily for authentication. Get them wrong and an attacker can impersonate users, steal sessions, or trigger unwanted actions. The defenses are well-understood: `HttpOnly`, `Secure`, `SameSite`, encrypt sensitive contents, generate IDs with CSPRNG, expire them carefully.

## What a cookie is

A small piece of data the server tells the browser to store, and the browser sends back on subsequent requests to the same domain.

Set by the server:
```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict
```

Sent by the browser on each request:
```http
GET /dashboard HTTP/1.1
Cookie: session_id=abc123
```

## Why cookies matter for security

Cookies often carry authentication tokens. An attacker who steals a session cookie can **impersonate the user** for as long as the cookie is valid. No password reset, no MFA — just direct access.

Cookie security is therefore essential for any site with a login system.

## Cookie attributes — the defenses

Every cookie attribute does something specific. Set them deliberately.

### HttpOnly

```http
Set-Cookie: session=abc; HttpOnly
```

The cookie cannot be read by JavaScript (`document.cookie` doesn't see it).

Why it matters: defends against **XSS** stealing the cookie. An XSS bug in your site is bad, but with `HttpOnly`, the attacker still can't grab the session cookie via injected JS.

**Always set for session cookies.** No reason not to.

### Secure

```http
Set-Cookie: session=abc; Secure
```

The cookie is sent **only over HTTPS**. Browsers won't send it on plain-HTTP requests.

Why it matters: prevents the cookie from being intercepted on plaintext links. Combine with HSTS for full protection.

**Always set for session cookies.** No exceptions in production.

### SameSite

```http
Set-Cookie: session=abc; SameSite=Strict
```

Controls when the browser sends the cookie on **cross-site requests**.

| Value | Sent on cross-site? |
|---|---|
| `Strict` | Never. Even when clicking a link to your site from another. |
| `Lax` | Only on top-level navigation (clicking a link). Not on background requests. |
| `None` | Always. Must combine with `Secure`. |

**SameSite is the modern CSRF defense.** Default for new cookies in browsers is `Lax`, which is reasonable.

Use `Strict` for the most sensitive cookies (admin sessions, banking). Use `Lax` for general session cookies. Use `None` only when you genuinely need cross-site cookies (and audit the risk).

### Domain

```http
Set-Cookie: session=abc; Domain=example.com
```

Limits which domains receive the cookie. By default, only the exact host that set it. With `Domain=example.com`, all subdomains receive it (`api.example.com`, `www.example.com`).

Be careful with broad domains: a subdomain compromise can leak cookies set for the parent.

### Host-only cookies

If you **don't** set `Domain=`, the cookie is only sent to the exact host. This is safer; recommended unless you need cross-subdomain sharing.

### Path

```http
Set-Cookie: session=abc; Path=/admin
```

Limits the cookie to specific URL paths. Mostly cosmetic; security-wise, anyone with a same-origin XSS can request any path.

### Expires / Max-Age

```http
Set-Cookie: session=abc; Max-Age=3600
```

How long the cookie persists. Without either, it's a **session cookie** — deleted when the browser closes (browsers actually retain these longer in practice, but conceptually transient).

Long-lived persistent cookies (`Max-Age=31536000`) require strong security; they're juicier targets.

## Session vs persistent cookies

| Type | Lifetime | Use |
|---|---|---|
| **Session cookie** | Until browser closed | Standard login session |
| **Persistent cookie** | Until expiry | "Remember me" |

Persistent cookies need extra care — longer attack window, often more sensitive.

## Supercookies — and why they're bad

Cookies set on too-broad domains (.com, .co.uk) used to be possible — they'd attach to every site on that TLD. Browsers now block these (the "Public Suffix List"), but be aware of the concept.

## Encrypt cookie contents

Storing plaintext data in cookies is dangerous, even with `HttpOnly`. Anyone (curl, a stolen browser) can read it and tamper.

Example anti-pattern:

```http
Set-Cookie: profile=dXNlcm5hbWU9TGVCcm9uLHJvbGU9dXNlcg==
                    (base64-encoded "username=LeBron, role=user")
```

An attacker decodes, changes `role=user` to `role=admin`, re-encodes, replays the cookie — now they're admin.

The fix: **don't put trust-relevant data in cookies**. Either:

1. Store only an **opaque session ID** in the cookie. Look up the real data on the server.
2. Use a **signed token** (JWT, signed cookie) — server signs with a secret; can detect tampering.

### JSON Web Tokens (JWTs)

A JWT is a self-contained signed token:

```
header.payload.signature
```

The server signs with its secret key. The client carries the JWT; the server verifies the signature on each request. If the token was tampered with, the signature won't match.

JWTs are popular but easy to misuse:

- ✅ Use with proper algorithms (HS256 with secret, or RS256 with key pair).
- ❌ Never accept `alg: none`.
- ❌ Don't put sensitive data in the payload (it's base64, not encrypted).
- ❌ JWTs don't expire automatically until their `exp` claim. Server can't revoke an unexpired JWT without extra infrastructure.

For **stateless** auth with short-lived tokens (15-60 minutes) + refresh tokens, JWTs work well. For long sessions or revocable sessions, an opaque-token + server-side store is simpler.

## Generating session IDs

Bad: incremental IDs.

```
session_id = "user_1234567"   # easily guessable
```

An attacker can iterate IDs and hijack sessions.

Good: cryptographically random.

```python
import secrets
session_id = secrets.token_urlsafe(32)   # 256 bits of entropy
```

Use the language's CSPRNG (cryptographically secure pseudo-random number generator), not `Math.random()`, not `time.time()`, not anything predictable.

## Session storage on the server

Options:

| Storage | When to use |
|---|---|
| **In-memory** (one process) | Single-server dev only — doesn't survive restart, doesn't scale |
| **Database** | Simple; persistent; works with single DB |
| **Redis** | Default for production; fast, supports TTL natively |
| **Signed JWT / signed cookie** | Stateless — no server-side storage. Can't revoke without extra effort. |

For a typical web app: store session data in Redis, keyed by session ID (the cookie).

## Session invalidation

When a user logs out, their session should be **invalidated**.

For server-stored sessions: delete the session from Redis. Subsequent requests with the cookie fail.

For JWTs: hard. Options:
- Maintain a **server-side denylist** of revoked tokens until they expire.
- Use **short-lived** access tokens with a server-side revocation list for refresh tokens.

The latter is more common: 15-min access JWT + 7-day refresh token (revocable via DB lookup).

## Session invalidation in a stateless architecture

Specific challenge: in microservices, where multiple services validate JWTs independently, revocation is hard. Options:

1. **Short-lived JWTs** + refresh token in a central auth service.
2. **Token introspection** — services ask the auth service "is this token still valid?" (loses the stateless benefit).
3. **Distributed denylist** — published to all services via pub/sub.

Pick based on your security needs and operational tolerance.

## CSRF — Cross-Site Request Forgery

The attack:

1. User is logged in to `your-bank.com` (has a session cookie).
2. User visits `evil.com`.
3. `evil.com` contains a form that POSTs to `your-bank.com/transfer?amount=1000&to=attacker`.
4. The browser sends the user's cookies along (cross-site automatic).
5. Bank thinks user authorized the transfer.

### CSRF defenses

**Modern (best): SameSite cookies**.
```http
Set-Cookie: session=abc; SameSite=Strict
```

Browsers won't send the cookie on cross-site form submits. CSRF impossible.

**Classic: CSRF tokens**.
- Server generates a random token per session.
- Embeds it in forms as a hidden field.
- Validates that the token matches on submit.
- `evil.com` can submit the form but can't include the token.

Most frameworks generate CSRF tokens automatically. Combine with `SameSite=Lax` for defense in depth.

**Pre-flight CORS check**: CORS prevents cross-origin XHR from including credentials by default. So purely-AJAX endpoints are CSRF-safe if they reject form-encoded content types and require a non-simple header (e.g., `Authorization: Bearer ...`).

## Session fixation

Attack: attacker sets a known session ID, then convinces the victim to log in with that session. The attacker now shares the session.

Defense: **rotate the session ID on login**. Generate a fresh ID; abandon the pre-login one.

```python
def on_login(user):
    session.invalidate_old_id()
    session.id = generate_secure_id()
    session.user = user
```

Most frameworks do this automatically. Check that yours does.

## Logging cookies — never

Never log cookie values. Logs flow to many systems with various access controls. A leaked log full of session cookies is a disaster.

Filter at the logging layer — strip Cookie / Set-Cookie headers, redact session IDs.

## A concrete checklist for cookie security

For every session cookie:

- [ ] `HttpOnly` set.
- [ ] `Secure` set.
- [ ] `SameSite=Lax` (minimum) or `Strict`.
- [ ] No `Domain=` set unless absolutely required.
- [ ] Cookie value is an opaque random ID, not data.
- [ ] Server-side session expires after reasonable inactivity (15-60 minutes typical).
- [ ] Session rotated on login.
- [ ] Session invalidated on logout.
- [ ] Cookies never logged.
- [ ] Use HTTPS everywhere (HSTS).

Hit these and your cookies are in solid shape.

Next: common web vulnerabilities (SQL injection, XSS, CSRF, SSRF).
