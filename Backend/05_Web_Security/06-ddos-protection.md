# 5.6 — DDoS Protection

> A **Denial of Service (DoS)** attack tries to make your service unavailable. A **Distributed DoS** uses many machines (botnets) for massive scale. Defense at small scale is application-level (rate limiting, validation). At large scale, you need infrastructure (CDN with DDoS shielding) — nobody handles a real DDoS solo.

## Anatomy of a DDoS

DDoS attacks come in three broad categories.

### 1. Volumetric — overwhelm the network

Flood the target's network bandwidth with traffic. Typical: UDP reflection / amplification (DNS, NTP, memcached). Attackers spoof source IPs; tiny request triggers huge responses.

```
   Attacker (small request) ──▶ Public DNS server ──▶ Target (huge response)
```

The largest DDoS attacks ever recorded (Tbps scale) are volumetric. You can't fight Tbps from your own servers.

### 2. Protocol — exhaust connection resources

Exploit weaknesses in protocols. Examples:

- **SYN flood**: send many SYNs without completing the handshake; the server allocates per-connection state until it runs out.
- **Slowloris**: open many connections, send headers very slowly; the server keeps them open waiting for data.

Defended by SYN cookies, connection limits, timeouts.

### 3. Application-layer — exhaust app resources

Send legitimate-looking HTTP requests at high rate, but ones that are expensive to serve (complex search, large downloads, etc.).

Hardest to defend — looks like real traffic.

## Why anyone DDoSes you

- **Vandalism / lulz**.
- **Extortion** — "pay us or we keep attacking."
- **Competition** — competitors knocking you offline.
- **Political** — hacktivism.
- **Smokescreen** — distraction while attackers exploit something else.

If you're a small target, you're unlikely to face a true Tbps DDoS. If you're a bank, financial exchange, gaming service, or political target, you absolutely will.

## Notable DDoS attacks (historical)

- **GitHub (2018)**: 1.35 Tbps memcached amplification attack. Mitigated by Akamai/Prolexic.
- **AWS Shield Advanced (2020)**: 2.3 Tbps attack on an AWS customer.
- **Dyn (2016)**: Mirai botnet attacked Dyn DNS; took down half the internet's east-coast services (Twitter, Reddit, Spotify) by extension.
- **GitHub (2015)**: a state-actor attack on the Great Cannon — sustained traffic from compromised browser scripts in China.

The lesson: even fully-prepared infrastructure providers occasionally take damage from massive attacks.

## Defense layers

### Layer 1: Application-level rate limiting

Limit how many requests any one client can make in a time window.

```python
@rate_limit("100/minute", per="ip")
def expensive_endpoint(): ...
```

Algorithms:
- **Token bucket**: tokens accrue at rate X; each request consumes one. Burst-friendly.
- **Leaky bucket**: requests fill a bucket; processed at rate X. Smoother.
- **Sliding window**: count requests in the past N seconds.

Implement at the API gateway / load balancer ideally; not in the application (your application shouldn't waste CPU rejecting).

### Layer 2: WAF (Web Application Firewall)

Identifies and blocks malicious-looking requests by signature and behavior:

- SQL injection patterns.
- Known bot user-agents.
- Geo-blocking.
- Rate per (IP, route).
- Customer rules.

Examples: AWS WAF, Cloudflare WAF, Akamai, F5.

### Layer 3: CDN with DDoS shielding

The single most effective defense at scale. Put a CDN (Cloudflare, Akamai, Fastly, AWS Shield) in front of your origin.

What they bring:

- **Capacity**: hundreds of data centers worldwide; tens of Tbps of total bandwidth. They absorb attacks you couldn't.
- **Anycast routing**: attack traffic is spread across the network, never concentrated at your origin.
- **Always-on DDoS protection**: automatic detection and mitigation.
- **Bot management**: distinguishes legitimate users from bots (CAPTCHAs, JS challenges).
- **Static caching**: serves cached content even when the origin is down.

For most websites: **Cloudflare's free tier** provides surprisingly robust DDoS protection. Set it up; you're orders of magnitude harder to attack.

### Layer 4: Cloud platform features

AWS / GCP / Azure offer DDoS protection at the platform level:

- **AWS Shield Standard** — automatic, free, included with AWS services.
- **AWS Shield Advanced** — paid tier with proactive engagement, cost protection during attacks.
- **GCP Cloud Armor** — equivalent.
- **Azure DDoS Protection** — equivalent.

For sensitive workloads on cloud, enable advanced DDoS protection.

## Don't make yourself an amplifier

If you run public-facing services:

- Don't run **open recursive DNS resolvers** on the public internet (used for amplification).
- Don't run **open NTP servers** with the `monlist` command enabled.
- Don't run **memcached** without authentication, on the public internet (used in the GitHub 1.35 Tbps attack).
- Don't expose internal services that respond to spoofed requests.

If you're not part of the problem, you're part of the solution.

## Application-level DDoS — sneakier

Easier to attack, harder to defend. Examples:

- **Search query bombing**: send expensive search queries (`*` wildcard scans across millions of rows).
- **API endpoint abuse**: hammering an endpoint that triggers expensive ML inference.
- **Cart-pollution**: adding huge numbers of items to a cart to exhaust DB.

Defense:

- **Authentication required** for expensive operations.
- **Rate limits per user**, not just per IP.
- **Quotas** (e.g., max 100 search queries per hour per user).
- **Cost-aware throttling**: track "computation cost" per user, throttle once exceeded.
- **CAPTCHAs** for sensitive operations.

### Bot management

Distinguish humans from bots:

- Easy bots: caught by user-agent filtering and simple challenges.
- Sophisticated bots: use real browsers (Headless Chrome, Puppeteer). Need behavioral analysis, fingerprinting, CAPTCHAs.

Services like reCAPTCHA, hCaptcha, Cloudflare Turnstile do most of the work.

## What to do during a DDoS

If you're actively under attack:

1. **Enable CDN / WAF aggressive mode**. Cloudflare's "Under Attack Mode" challenges every visitor with a JS check.
2. **Identify attack characteristics**. What URLs? What IPs? What user-agents? What countries?
3. **Block targeted patterns** — specific IPs, user-agents, countries (if attack is geo-concentrated).
4. **Cache aggressively** to keep static content served even if dynamic is suffering.
5. **Communicate**: status page updates, customer comms.
6. **Don't panic-rebuild**: avoid major infra changes mid-attack. Wait for the storm to pass.

If your traffic is overwhelming despite all defenses, you may need to engage your cloud provider / CDN's incident-response team. Larger providers have dedicated DDoS-response teams.

## Capacity planning for DDoS

Two questions:

1. How much sustained traffic can you absorb?
2. How quickly can you scale?

Plans:
- **Auto-scaling** with sane upper limits.
- **Static fallbacks**: even if dynamic backends are dead, serve a static "we're sorry, come back soon" page.
- **Graceful degradation**: shed less-important features under load.
- **Budgets**: pre-decide what you'll pay for during an attack (cloud costs can spike massively).

## A practical setup

For most production systems:

1. ✅ **CDN in front** (Cloudflare, Fastly, CloudFront with WAF).
2. ✅ **WAF rules** for SQL injection, XSS, common bot patterns.
3. ✅ **Rate limiting** per IP at the LB / CDN.
4. ✅ **Per-user quotas** in the application for expensive operations.
5. ✅ **Authentication required** before expensive operations.
6. ✅ **Static fallback** for the homepage / critical pages.
7. ✅ **Monitoring + alerts** on traffic anomalies.
8. ✅ **Runbook** for "what we do during a DDoS."
9. ✅ **Auto-scaling** with reasonable max limits (to control cost).

For high-stakes targets: **AWS Shield Advanced, Cloudflare Enterprise, Akamai Kona** — paid services with dedicated SOCs and capacity guarantees.

## What you can't defend against alone

A determined attacker with a botnet can generate traffic that exceeds any single network's capacity. The only defense is **share the burden** — distributed networks (CDNs, anycast routes) that absorb attacks across hundreds of locations.

No company self-hosts effective DDoS defense for serious attacks. Use the CDN. Pay for advanced tiers when warranted.

## The honest summary

- **Small-scale defenses**: rate limiting, validation. Effective for application-layer abuse.
- **Mid-scale defenses**: WAF, bot management. Effective for sophisticated bot attacks.
- **Large-scale defenses**: CDN with DDoS shielding. Required for any serious attack.

Set the small-scale defenses always. Add CDN for any public-facing site. Add paid DDoS protection if your business depends on always-on availability.

Next: bug bounty programs and responsible disclosure.
