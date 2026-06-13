# 5.2 — HTTP vs HTTPS and Encryption

> **HTTP** is plain text on the wire — anyone in between can read or tamper with it. **HTTPS** wraps it in TLS encryption, ensuring confidentiality and integrity, and authenticating the server's identity via certificates. **HTTP/2** and **HTTP/3 (over QUIC)** add efficiency. In 2026, HTTPS is mandatory — there's no good reason to ever use plain HTTP.

## What plain HTTP exposes

When a browser sends `GET /api/account` over HTTP, the request travels through:

- The user's Wi-Fi router.
- Their ISP.
- Many internet backbone routers.
- Possibly attackers on the same network (coffee shops are notorious).

**Every one of these can read every byte and modify any of them.**

What's exposed:
- The full URL (including query params).
- All headers (including session cookies → impersonation).
- Request and response bodies (including passwords, credit cards).

What can be modified:
- Inject malicious JavaScript into HTML responses.
- Change form values during submission.
- Replace content (ads, malware injection).

Plain HTTP is suitable for *exactly nothing* on the public internet today.

## HTTPS = HTTP over TLS

HTTPS is HTTP carried over **TLS** (Transport Layer Security). The application protocol is unchanged; the bytes on the wire are encrypted.

What TLS provides:

1. **Confidentiality** — only the client and server can read the messages.
2. **Integrity** — the messages haven't been modified in transit.
3. **Authentication** — the client knows it's talking to the genuine server (via certificates).

The first two are obvious. The third is critical: encryption without authentication is useless — you could be encrypting your bank password to an attacker's server, encrypted just fine.

## How TLS works — handshake overview

A simplified TLS 1.3 handshake (TLS 1.2 is similar but slower):

```
   Client                                                       Server
     │                                                              │
     │ ── ClientHello (TLS versions, cipher suites) ───────────▶    │
     │                                                              │
     │ ◀── ServerHello + Certificate + KeyShare ─────────────────   │
     │                                                              │
     │ ── Finished ────────────────────────────────────────────▶    │
     │                                                              │
     │ ════════ encrypted application data flows ═══════════════    │
```

TLS 1.3 reduced the handshake from 2 round-trips (in 1.2) to 1. For repeat connections, "0-RTT" can send data with the first packet.

Key cryptographic operations:

- **Asymmetric crypto** (RSA, ECDSA): used during the handshake to securely exchange a symmetric session key.
- **Symmetric crypto** (AES-GCM, ChaCha20-Poly1305): used for the actual data — much faster than asymmetric.

## Certificates and PKI

The server proves its identity using an **X.509 certificate**. The certificate:

- Identifies the server (its domain name).
- Contains a public key.
- Is signed by a **Certificate Authority (CA)** that the browser trusts.

The browser ships with a list of trusted CAs (DigiCert, Let's Encrypt, Sectigo, etc.). Any certificate signed by one of those is trusted.

### Let's Encrypt

The free, automated CA that made HTTPS universal. Anyone can get a free TLS cert for their domain via the **ACME** protocol. Tools: Certbot, Caddy (which automates it), Cert-Manager (for K8s).

There is no excuse to not have HTTPS today. **Just do it.**

### Cert lifecycle

Certs have expirations (typically 90 days from Let's Encrypt, 1 year from commercial CAs). They must be renewed before expiry. Automate this.

Common automation:
- **certbot** (Linux servers).
- **Caddy** (web server with auto-HTTPS).
- **Cert-Manager** (Kubernetes).
- **AWS Certificate Manager** (managed).

## Certificate verification — what can go wrong

Two failure modes:

### Expired certs

The cert has passed its expiration date. Browsers refuse to connect. The site appears broken.

**Cause**: someone forgot to renew. The fix: automation + monitoring + alerts before expiry.

### Wrong-domain certs

The cert is for `api.example.com` but you're visiting `www.example.com`. Browser refuses.

**Cause**: misconfigured cert. Fix: get a multi-domain or wildcard cert.

### Self-signed certs

You signed your own cert; no public CA vouches for it. Browsers refuse (with a scary warning) unless the user explicitly trusts it.

Acceptable in: local dev, internal-only systems with custom-installed CAs.
Not acceptable in: public-facing production. Use Let's Encrypt.

### Browser-installed certs / corporate proxies

Some enterprises install their own CA on employee machines and intercept HTTPS for inspection. Technically a man-in-the-middle attack — accepted by the org but worth knowing about. Employees on corporate machines can be inspected.

## HTTPS Everywhere

A few mechanisms enforce HTTPS:

### Strict-Transport-Security (HSTS) header

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Once a browser sees this, it remembers: "for max-age seconds, never use HTTP for this domain." Defeats SSL-strip attacks and accidental HTTP links.

`preload` adds your domain to the **HSTS preload list** built into browsers, so even the first visit goes via HTTPS.

### HTTP redirects

A common setup: HTTP server on port 80 just redirects to HTTPS:

```
GET http://example.com/foo
→ 301 Moved Permanently
   Location: https://example.com/foo
```

Combined with HSTS, browsers cache the redirect so the second visit goes straight to HTTPS.

### TLS termination at the load balancer

Common pattern: TLS terminates at the LB (or CDN), then plain HTTP inside your network.

```
Client ── HTTPS ──▶ Load Balancer ── HTTP ──▶ App Server
```

Acceptable when:
- The internal network is trusted (your own VPC).
- Plus mTLS or service mesh encryption for service-to-service.

NOT acceptable when:
- The internal network is shared / multi-tenant.
- Any traffic crosses an untrusted boundary.

For genuinely sensitive workloads (banking, health), do **end-to-end TLS**.

## HTTP/2 and HTTP/3

Beyond security, HTTPS often comes with performance benefits.

### HTTP/2

Released 2015. Notable features:

- **Multiplexing**: many concurrent requests on one TCP connection.
- **Header compression** (HPACK): smaller request/response overhead.
- **Binary protocol** instead of text.

Both clients and servers must support it. Most modern stacks do.

### HTTP/3 (over QUIC)

Released 2022. Runs over QUIC (which is over UDP). Improvements over HTTP/2:

- **No head-of-line blocking**: a packet loss on one stream doesn't stall others.
- **Faster handshakes**: 0-RTT for resumed connections.
- **Connection migration**: survives client network changes (Wi-Fi → cellular).

Adoption is rapid (Cloudflare, Google, Microsoft, Apple). Browsers and CDNs negotiate the best version with the server.

Action item: enable HTTP/2 and HTTP/3 in your server config. The performance win is real.

## Mutual TLS (mTLS)

Standard TLS authenticates the **server** to the client. **Mutual TLS** also authenticates the **client** to the server, using a client certificate.

```
Client cert → presented at TLS handshake → server validates
```

Used in:
- **Microservices internal traffic**: services authenticate each other.
- **API access**: clients have unique cert per integration.
- **VPNs and remote-access tools**.

In a service mesh (Istio, Linkerd), mTLS between services is **automatic** — sidecars handle the certs and rotation. Worth the configuration for any non-trivial microservices system.

## What else can leak

Even with HTTPS, some info leaks:

- **DNS lookups**: the browser asks for `bank.com` — that hostname is visible (unless you use DoH/DoT).
- **Server Name Indication (SNI)**: the cert is fetched by hostname; the hostname is exposed during the TLS handshake (until **Encrypted Client Hello** is universally adopted).
- **Traffic timing and size**: even if encrypted, an observer can guess what you're doing by request patterns.

Defenses for the truly paranoid: VPN, Tor, encrypted DNS.

## A practical checklist for HTTPS

For any production system:

1. ✅ **All routes over HTTPS** (HTTP redirects to HTTPS).
2. ✅ **HSTS enabled** with at least 6-month max-age.
3. ✅ **TLS 1.2 minimum**, prefer **TLS 1.3**.
4. ✅ **Strong cipher suites** (drop RC4, 3DES, etc.).
5. ✅ **Cert auto-renewal**.
6. ✅ **HTTP/2 enabled**.
7. ✅ **HTTP/3 enabled** (if CDN / LB supports).
8. ✅ **Monitor cert expiry** with alerts 30 days out.
9. ✅ **Run an SSL Labs check** periodically: https://www.ssllabs.com/ssltest/

A perfect SSL Labs score isn't necessary; a solid A is. Anything in C/D/F territory needs immediate fixing.

## What you don't need to worry about

Modern frameworks and platforms handle most TLS for you:

- AWS / GCP / Azure load balancers terminate TLS with managed certs.
- Cloudflare / Vercel / Netlify auto-provision Let's Encrypt certs.
- Kubernetes Ingress + Cert-Manager handles it.

You're rarely setting up `openssl` directly. But you should understand the concepts when things go wrong (and they will).

Next: security headers — the cluster of HTTP response headers that defend against common attacks.
