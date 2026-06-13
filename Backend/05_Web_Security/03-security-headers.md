# 5.3 — Security Headers

> HTTP response headers are how the server tells the browser to enforce additional security policies. The major ones — **HSTS**, **CSP**, **X-Frame-Options**, **CORS** — each defend against a specific class of attack. Configuring them well is a high-leverage, low-cost security investment.

## The major security headers

A summary table; each section below explains in depth.

| Header | Defends against | Severity |
|---|---|---|
| `Strict-Transport-Security` | HTTP downgrade attacks | Critical |
| `Content-Security-Policy` | XSS, code injection | High |
| `X-Frame-Options` / `frame-ancestors` (in CSP) | Clickjacking | High |
| `X-Content-Type-Options: nosniff` | MIME sniffing attacks | Medium |
| `Referrer-Policy` | Info leakage via referer | Medium |
| `Permissions-Policy` | Unwanted browser APIs (camera, geo) | Medium |
| `Cross-Origin-*` (CORS, COEP, COOP, CORP) | Cross-origin attacks | High |
| `Expect-CT` | Cert misissuance (deprecated, was useful) | Historical |

## HTTP Strict Transport Security (HSTS)

Forces the browser to use HTTPS for your domain.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

- `max-age=31536000` — remember for 1 year.
- `includeSubDomains` — applies to subdomains too.
- `preload` — get added to the HSTS preload list (built into browsers).

Without HSTS, a user typing `http://yourdomain.com` first hits HTTP. An on-path attacker can hijack that initial request. With HSTS, after the first visit, the browser refuses to use HTTP at all.

### HSTS preload

For maximum protection, submit your domain to the **HSTS preload list** (https://hstspreload.org). Once accepted, browsers ship the list — *every* visit, even the first, goes via HTTPS.

⚠️ Preload is **hard to undo**. Browsers may take a year+ to drop a domain. Only preload if you're sure you'll always have HTTPS.

## Content Security Policy (CSP)

The most powerful security header. Defends against **XSS** (cross-site scripting) and various injection attacks.

CSP tells the browser **what resources it's allowed to load**: scripts, styles, images, fonts, etc. Anything else is blocked.

A starter policy:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; object-src 'none';
```

What each directive means:

| Directive | Says |
|---|---|
| `default-src 'self'` | Default: only same-origin |
| `script-src 'self' https://cdn.example.com` | Scripts: same-origin + cdn.example.com |
| `style-src 'self' 'unsafe-inline'` | Styles: same-origin + inline |
| `img-src 'self' data: https:` | Images: same-origin, data URIs, any HTTPS |
| `object-src 'none'` | No `<object>`, `<embed>` |
| `frame-ancestors 'none'` | Can't be embedded in iframes (replaces X-Frame-Options) |
| `report-uri /csp-violations` | Browser POSTs violations here |

### Why CSP is hard

CSP often breaks legitimate functionality at first — inline scripts, third-party widgets, eval, etc. The typical path:

1. **Start with `report-only` mode**: browser reports violations but doesn't block.
   ```http
   Content-Security-Policy-Report-Only: default-src 'self'; report-uri /csp-reports
   ```
2. **Watch the reports**; fix violations or add the source to allow-list.
3. **Switch to enforce mode** when reports are quiet.

GitHub famously took **months** to converge on a working CSP. It's worth it — CSP is one of the strongest XSS defenses.

### Avoiding `unsafe-inline` and `unsafe-eval`

These directives weaken CSP significantly. Modern alternatives:

- **Nonces**: server generates a random nonce per request, includes it in the CSP and on `<script>` tags. Only scripts with matching nonce execute.
- **Hashes**: include a hash of allowed inline scripts in the CSP. Only matching scripts execute.

Both are more setup but much safer than `unsafe-inline`.

## X-Frame-Options / frame-ancestors

Defends against **clickjacking** — an attacker embeds your site in a hidden iframe and tricks users into clicking buttons in it.

Old header:
```http
X-Frame-Options: DENY        # never embed in a frame
X-Frame-Options: SAMEORIGIN  # only embed in same-origin frames
```

Modern equivalent (via CSP):
```http
Content-Security-Policy: frame-ancestors 'none';
```

`frame-ancestors 'none'` is preferred; supersedes X-Frame-Options. Set both for backward compatibility.

## X-Content-Type-Options: nosniff

```http
X-Content-Type-Options: nosniff
```

Tells the browser: "do not try to guess the content type." Without it, browsers sometimes interpret a `.txt` file as HTML, enabling clever XSS attacks.

Set it. Always. No downside.

## Cross-Origin Resource Sharing (CORS)

By default, browsers block JavaScript on `site-a.com` from making AJAX requests to `site-b.com`. This is the **same-origin policy**.

When you legitimately need cross-origin access (your frontend at `app.example.com` calling your API at `api.example.com`), you opt in with **CORS** headers.

The basics — your API responds:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
```

For credentialed requests (cookies, Authorization header), the browser does a **preflight** OPTIONS request first to check whether the cross-origin call is allowed.

### CORS misconfigurations

Common mistakes:

❌ `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true` — browsers reject this combination; it would be a security disaster.

❌ Reflecting the `Origin` header without validation: an attacker's site can fake the origin and the server echoes it back.

✅ Maintain an allowlist of origins; reject everything else.

### CORS vs proxies

If a third-party API doesn't allow your origin via CORS, the workaround is a **server-side proxy**: your server fetches from the API; your frontend fetches from your server.

```
Browser ── AJAX ──▶ your /api/proxy ──▶ third-party API
        ◀──────── data ────────────────────────────────
```

This bypasses CORS (your server has no same-origin restriction). Use sparingly — proxies add latency and you become responsible for the requests.

## Referrer-Policy

Controls what info is sent in the `Referer` header on outgoing links and requests.

```http
Referrer-Policy: strict-origin-when-cross-origin
```

Common values:

| Value | Behavior |
|---|---|
| `no-referrer` | Never send Referer |
| `same-origin` | Send only to same origin |
| `strict-origin` | Send only the origin, not the full URL |
| `strict-origin-when-cross-origin` | Full URL for same-origin; origin only for cross-origin (good default) |
| `no-referrer-when-downgrade` | Old browser default — leaks full URL |

Why it matters: URLs often contain sensitive info (query params, session tokens). Don't leak them to third parties.

## Permissions-Policy (formerly Feature-Policy)

Controls which browser features your site (and embedded iframes) can use:

```http
Permissions-Policy: camera=(), microphone=(), geolocation=(self), payment=(self)
```

- `camera=()` — no one can use camera (including your own site).
- `geolocation=(self)` — only your own site.
- `payment=(self "https://payment-provider.example.com")` — your site + one specific iframe.

Useful when you embed third-party iframes — restrict what they can access.

## Cross-Origin-Embedder/Opener/Resource Policy (COEP, COOP, CORP)

A newer family of headers that enable **cross-origin isolation** — necessary for features like SharedArrayBuffer (used in performance-critical apps).

For most apps, you don't need these. If you're building something performance-critical that uses SharedArrayBuffer, read up.

## Expect-CT (deprecated)

Was a header to ensure the cert is in a Certificate Transparency log. As of 2021, CT is mandatory; the header is deprecated. Don't set it on new sites.

## Reporting API

Modern security violations can be reported via the **Reporting API**:

```http
Content-Security-Policy: default-src 'self'; report-to csp-endpoint;
Report-To: { "group": "csp-endpoint", "max_age": 10886400, "endpoints": [{ "url": "https://example.com/reports" }] }
```

You receive structured violation reports. Useful for spotting attacks in progress, finding misconfigurations, or detecting users running malicious extensions.

## A practical starter set

For a typical web app, set:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-abc123' https://cdn.example.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; object-src 'none'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

Tune from there. Run **securityheaders.com** against your site for an audit.

## Setting headers

Where to set them:

- **In your application** (per-framework — Express middleware, Django middleware, etc.).
- **At the load balancer / CDN** (Cloudflare, AWS ALB, NGINX) — single place to manage.

A reverse proxy / CDN is the easiest place. Headers stay consistent across services.

## When headers are too strict

Don't ship a CSP / CORS policy that breaks your site. Use **Report-Only** modes first; verify nothing breaks; then enforce. Roll out cautiously.

Beware "I locked down the headers and now my analytics is broken" — fix the analytics integration, don't loosen the policy.

## Summary

Security headers are **cheap to set, powerful in effect**. Two hours of work configuring them can defend against many attack classes. The cost of not setting them is a real vulnerability. **Just do it.**

Next: cookies and session security.
