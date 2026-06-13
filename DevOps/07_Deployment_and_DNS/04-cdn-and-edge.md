# 7.4 — CDN: CloudFront and the Edge

> A **CDN** (Content Delivery Network) caches your content at hundreds of edge locations around the world. Users hit the nearest edge — faster page loads, less load on your origin, lower egress costs. Plus DDoS protection, TLS at the edge, and a place to run edge logic. For any public-facing site, a CDN is table stakes.

## Why CDN

Without a CDN:

```
   User in Tokyo  ──~150ms~──▶  Origin server in us-east-1
   Every request makes the trip.
   Egress charged at origin's region.
   Origin handles every request.
```

With a CDN:

```
   User in Tokyo  ──~10ms~──▶  Edge POP in Tokyo  ──cache hit──▶  Reply
                                                  ──cache miss──▶  Origin (us-east-1)
                                                                    cache & reply
```

Benefits:

- **Latency:** 10x faster for cached content.
- **Bandwidth cost:** egress from CDN is cheaper per GB than from origin.
- **Origin load:** offloads requests to the edge.
- **DDoS defense:** CDN absorbs volumetric attacks.
- **TLS termination:** edge handles HTTPS handshakes.

## The big CDNs

| | Strengths |
|---|---|
| **CloudFront** | AWS-native. Tight integration with S3, ALB, ACM. |
| **Cloudflare** | Free tier, broadest feature set, Workers (edge compute), DDoS focus. |
| **Fastly** | Developer-friendly, instant purge, real-time logs. Used by big tech sites. |
| **Akamai** | Enterprise, largest legacy footprint. |
| **Bunny** | Cheap, growing. |

For AWS-hosted apps: **CloudFront** is the natural default.

For everything else (or as a competitive choice): **Cloudflare**'s free tier is genuinely useful.

## How a CDN actually works

The big idea: at each POP (Point of Presence), a cache server holds copies of your content. Requests for cached content are served from the cache; misses go to the origin.

```
   ┌───────────────────────────────────────────────┐
   │ CDN POP (e.g., Tokyo)                         │
   │  ┌──────────────┐                             │
   │  │ Cache server │ ── HIT  ─▶ reply             │
   │  └──────┬───────┘                             │
   │         │ MISS                                 │
   │         ▼                                     │
   │  ┌──────────────┐                             │
   │  │ Origin shield│ ── (regional aggregation)   │
   │  └──────┬───────┘                             │
   └─────────┼─────────────────────────────────────┘
             │ (cross-region fetch)
             ▼
        Origin (S3, ALB, ECS, etc)
```

Many CDNs add an **origin shield** — a regional cache aggregating misses before hitting origin, reducing origin load further.

## What to cache

Cache aggressively:

- **Static assets:** JS, CSS, images, fonts, videos. Set long TTLs (1 year for hashed filenames).
- **Public API responses:** if they don't depend on user.
- **HTML for static sites:** with short TTL or cache-bust on deploy.

Don't cache:

- Per-user content (auth-dependent responses).
- Real-time data (live scores, stock prices).
- HTTPS responses with `Set-Cookie` (CDN sees cookies; cached per-user becomes a leak).

## Cache headers

The server controls caching via headers:

```http
   Cache-Control: public, max-age=31536000, immutable
```

- `public` — anyone can cache (CDN, browser).
- `private` — only the user's browser.
- `max-age=N` — seconds to cache.
- `immutable` — never check for changes (for hashed filenames).
- `no-cache` — check with server before serving cached.
- `no-store` — don't cache at all.
- `s-maxage=N` — same as max-age but only for shared caches (CDN).

```http
   ETag: "abc123"
   Last-Modified: ...
```

For conditional requests. The CDN / browser uses these to ask "still fresh?" without downloading the full body.

## Cache key

What identifies a cached response?

```
   Default key:  method + URL
   With Vary:    + selected request headers (e.g., Accept-Encoding, language)
```

Be careful with `Vary: User-Agent` — cache fragmentation across thousands of UA strings = no cache.

Custom cache keys (provider-specific) let you include or exclude query params, headers, etc.

## CloudFront in detail

### Distribution structure

```yaml
Distribution:
  Origins:
    - Id: s3-static
      DomainName: my-bucket.s3.us-east-1.amazonaws.com
      OriginAccessControlId: !Ref OAC
      S3OriginConfig: {}
    - Id: alb-api
      DomainName: alb.us-east-1.elb.amazonaws.com
      CustomOriginConfig:
        HTTPPort: 80
        OriginProtocolPolicy: http-only
  DefaultCacheBehavior:
    TargetOriginId: s3-static
    ViewerProtocolPolicy: redirect-to-https
    CachePolicyId: !Ref CachingOptimized
  CacheBehaviors:
    - PathPattern: /api/*
      TargetOriginId: alb-api
      ViewerProtocolPolicy: redirect-to-https
      CachePolicyId: !Ref CachingDisabled
      OriginRequestPolicyId: !Ref AllViewerExceptHostHeader
  ViewerCertificate:
    AcmCertificateArn: !Ref Certificate
    SslSupportMethod: sni-only
    MinimumProtocolVersion: TLSv1.2_2021
  Aliases:
    - example.com
    - www.example.com
  WebACLId: !Ref WAF
```

Multiple origins; behavior per path pattern. The default behavior catches everything not matched.

### Cache policies

CloudFront has built-in cache policies:

- **CachingOptimized** — long TTL, no query params in cache key.
- **CachingDisabled** — no caching (for dynamic APIs).
- **CachingOptimizedForUncompressedObjects** — for already-compressed assets.

Custom: define your own with cache key includes (specific headers, query params, cookies).

### Origin Access Control (OAC)

For S3 origins: make the bucket private, give CloudFront an OAC, requests via CloudFront authenticate to S3. Direct S3 access is forbidden.

This is the modern way; old "Origin Access Identity" (OAI) is being deprecated.

### Edge logic — Lambda@Edge and CloudFront Functions

- **Lambda@Edge** — full Lambda, runs in specific edges. Can modify requests/responses. Use for: A/B tests, header rewrites, auth.
- **CloudFront Functions** — lightweight JS, sub-millisecond. Use for: simple URL rewrites, header manipulation, redirects.

Functions are cheaper and faster; use Lambda@Edge only when you need more.

### Invalidation

When you push new content, you need to bust the cache:

```bash
aws cloudfront create-invalidation \
  --distribution-id E1234 \
  --paths "/*"
```

- $0.005/path after the first 1,000/month — usually free.
- Takes a few minutes to propagate.

**Better:** version the filenames. `main.abc123.js` is unique; the new version has a different name; the CDN automatically caches it as new. No invalidation needed.

Static-site bundlers (Webpack, Vite, etc) hash filenames by default. Use that.

## Cloudflare in detail

Cloudflare's model:

- Point your domain's NS to Cloudflare.
- All DNS resolution + traffic flows through Cloudflare.
- Free tier: CDN, free TLS, DDoS protection.
- Paid: rules, analytics, Workers (edge compute), R2 (S3-compatible storage).

For non-AWS hosts or as a frontend for an AWS origin: Cloudflare is excellent.

Common pattern:

```
   Cloudflare (NS + CDN)
        │
        ▼
   AWS ALB origin
        │
        ▼
   ECS / EC2 / Lambda
```

You get Cloudflare's edge + AWS's compute.

## CDN gotchas

### Cache poisoning

If query params or headers vary independently but you've keyed the cache wrongly, two users get each other's responses. Test thoroughly.

### Cookies and caching

`Set-Cookie` in the response. If the CDN caches it, the next user gets your session cookie. **Strip cookies** at the CDN or set `Cache-Control: private`.

### Personalized content cached

If your home page shows "Welcome, Alice" — and you cache the HTML — the next user sees "Welcome, Alice." Either:

- Render the username client-side (fetch from API after page load).
- Don't cache the HTML (set `private` or `no-store`).
- Vary the cache by user (rare; usually defeats caching).

### Cache stampede

Many users miss simultaneously; origin slammed. Mitigations:

- CDN's origin shield reduces fanout.
- Stale-while-revalidate (serve stale, refresh in background).
- Pre-warm cache before traffic spike.

### TLS at the edge

Modern CDNs terminate TLS at the edge and re-establish to origin. The origin sees the CDN's IP. To get the real client IP, look for `X-Forwarded-For` or `True-Client-IP`.

For real client IP at origin, configure your application to trust these headers — and configure your LB to set them.

## CDN cost model

CloudFront (rough US/EU rates):

- First 10 TB/month: $0.085/GB.
- HTTPS requests: $0.0075 / 10k.
- Free tier: 1 TB/month + 10M requests/month.

Cloudflare free tier:

- Unlimited bandwidth.
- DDoS protection.
- TLS.
- 100k Worker invocations/day.

For most small sites, Cloudflare free tier or CloudFront free tier cover the cost entirely.

At scale (TB+ of egress), comparison matters. Bunny and Fastly often beat CloudFront on raw bandwidth pricing.

## Common patterns

### Static site

```
   Route 53 (DNS)
        │
        ▼
   CloudFront (CDN + TLS)
        │
        ▼
   S3 (private, OAC)
```

A static site (Hugo, Astro, Next.js export, plain HTML): pushes generate files to S3; CloudFront serves them. Trivial, fast, ~$0/month for low traffic.

### SPA + API

```
   Route 53
        │
        ▼
   CloudFront
        ├─▶ /api/*  →  ALB → ECS / Lambda
        └─▶ /*      →  S3 (the React/Vue/etc app)
```

The SPA assets cached at edge; API not cached (dynamic).

### Multi-region

```
   Route 53 latency-based routing
        │
        ├─▶ CloudFront with origin in us-east-1
        ├─▶ CloudFront with origin in eu-west-1
        └─▶ CloudFront with origin in ap-southeast-2
```

Or one CloudFront distribution with multiple origins selected by Lambda@Edge based on user location.

## Common pitfalls

- **No CDN for public content.** Slower + more expensive.
- **CDN caching authenticated pages.** Session leakage.
- **No cache-bust on deploy.** Stale assets for hours / days.
- **Long TTL on root HTML.** A bad deploy is hard to roll back.
- **Cache key includes all query params.** Per-user query bloats the cache.
- **CDN at origin = no IP filtering.** Origin must allow only CDN's IPs to prevent bypass.
- **`Vary: User-Agent`.** Cache fragmentation.
- **Caching CORS-protected responses without Vary on Origin.** Cross-origin requests cached incorrectly.

## Summary

| Concept | One-line |
|---|---|
| CDN | Cache at edge POPs near users. |
| Cache headers | `Cache-Control` directs CDN + browser. |
| Cache key | What identifies a cached response (URL + Vary headers). |
| OAC | Private S3 via CDN. |
| Invalidation | Bust cached entries (or version filenames). |
| Edge logic | Lambda@Edge / CloudFront Functions / Workers. |
| TLS at edge | CDN does the handshake. |

For any public site: CDN is non-optional. Set it up early.

Next: [7.5 Hosting Strategies for Small to Medium Sites](./05-hosting-strategies.md).
