# 7.3 — TLS, HTTPS, and Let's Encrypt

> Every public website should serve HTTPS. **Let's Encrypt** made TLS certificates free and automatable starting in 2016. There's no reason in 2026 to run plain HTTP. This chapter is what TLS does, how Let's Encrypt works, and how to automate cert renewal without ever thinking about it.

## What TLS actually does

TLS provides three guarantees over a TCP connection:

1. **Encryption.** The data on the wire is unreadable to eavesdroppers.
2. **Integrity.** The data isn't tampered with in transit.
3. **Authentication.** The client knows the server is who it claims to be (via the cert).

The client doesn't authenticate to the server by default (TLS is one-way). For mutual TLS (mTLS), both sides present certs — used in zero-trust networks, service meshes.

## The handshake (simplified)

```
   Client ──ClientHello (cipher suites, SNI=example.com)──▶ Server
   
   Server ──ServerHello (chosen cipher)──▶ Client
   Server ──Certificate (signed by CA)──▶ Client
   Server ──KeyExchange──▶ Client
   
   Client validates cert (chain to trusted CA, hostname matches, not expired, not revoked).
   
   Client ──KeyExchange + ChangeCipherSpec──▶ Server
   
   (Now both sides have a shared session key.)
   
   Encrypted application data flows.
```

Modern TLS 1.3 reduces this to one round-trip (TLS 1.2 was two). Connection setup is fast.

## What's in a certificate

```
   Subject: CN=example.com  (or wildcards: CN=*.example.com)
   Subject Alternative Names (SAN): example.com, www.example.com, api.example.com
   Issuer: CN=R3 (Let's Encrypt's intermediate CA)
   Valid: 2026-04-01 to 2026-06-30 (90 days for Let's Encrypt)
   Public key: RSA 2048 / ECDSA P-256
   Signature: signed by R3's private key
```

The cert is signed by an intermediate CA (R3), which is signed by a root CA (ISRG Root X1). Browsers trust the root; the chain validates.

**SAN** is what matters — that's the list of names the cert is valid for. `CN` is legacy.

## Cert types

- **Domain Validated (DV)** — proves you control the domain. Free (Let's Encrypt). Most websites.
- **Organization Validated (OV)** — DV + organization verified. Paid. Some enterprises.
- **Extended Validation (EV)** — OV + extra vetting (legal entity, address). Paid. Showed green bar in old browsers (gone now). Mostly obsolete.

For 99% of sites, **DV via Let's Encrypt is enough.**

## Let's Encrypt and ACME

Let's Encrypt is a free, automated CA. Powered by the ACME protocol (RFC 8555). The flow:

```
   1. Client (your server / cert manager) requests a cert for example.com.
   2. ACME server (Let's Encrypt): "prove you control example.com."
   3. Client completes a challenge:
        - HTTP-01: serve a file at http://example.com/.well-known/acme-challenge/...
        - DNS-01: create a TXT record at _acme-challenge.example.com.
        - TLS-ALPN-01: serve a special TLS handshake.
   4. ACME server verifies. If pass, issues the cert.
   5. Client downloads + stores the cert.
   6. Renew before expiry (Let's Encrypt: every 60 days for 90-day certs).
```

Free, automatic, no human in the loop.

### Rate limits

- 50 new certs per registered domain per week.
- 5 duplicate certs per week.
- More via documented requests for special cases.

For most teams: never an issue.

## Automation tools

You almost never call ACME directly. You use a tool:

- **Certbot** — Let's Encrypt's official client. Runs on the server.
- **acme.sh** — pure shell ACME client.
- **lego** — Go-based ACME client.
- **cert-manager** — Kubernetes-native cert manager (the K8s default).
- **Caddy** — web server with built-in ACME.
- **Traefik** — same, reverse proxy.

For different deployment models:

| Deployment | Tool |
|---|---|
| Single VM, nginx | Certbot in a cron job. |
| Single VM, Caddy | Built-in. |
| Kubernetes Ingress | cert-manager. |
| AWS ALB | ACM (issues + renews for you). |
| CloudFlare in front | They handle TLS at the edge. |
| GCP / Azure managed | Their cert services. |

## Certbot example

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get a cert
sudo certbot --nginx -d example.com -d www.example.com

# Certbot modifies the nginx config to use the cert
# and sets up auto-renewal via systemd timer (cron in older systems)
```

That's it. The cert lives in `/etc/letsencrypt/live/example.com/`. Renewal is automatic.

To test renewal:

```bash
sudo certbot renew --dry-run
```

## Caddy (the easy mode)

Caddy is a web server that does ACME natively.

```caddy
# Caddyfile
example.com {
    reverse_proxy localhost:8080
}
```

Run it; it gets a cert and serves HTTPS automatically. No flags, no config, no cron.

For a side project, Caddy is a 90% reduction in TLS complexity.

## cert-manager (Kubernetes)

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

```yaml
# Then annotate any Ingress to get a cert:
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls
```

cert-manager creates the Secret, renews 30 days before expiry.

## AWS ACM

For AWS-hosted apps (ALB, CloudFront, API Gateway), use ACM:

```
   1. In ACM, request a cert for example.com (and *.example.com if wildcard).
   2. ACM gives you DNS validation records.
   3. Add them to Route 53 (one click if Route 53 is the DNS).
   4. ACM verifies; cert issued; auto-renews.
   5. Attach the cert ARN to your ALB / CloudFront.
```

Pros:

- Free.
- Auto-renews.
- Tightly integrated with AWS LB / CDN.
- No private key to manage (lives in AWS, never leaves).

Cons:

- AWS-specific. The cert can only be used with AWS services.
- ACM-issued certs not exportable.

For most AWS apps, ACM > Let's Encrypt — fewer moving parts.

## Wildcard certs

```
   *.example.com
```

Covers any single-level subdomain: `api.example.com`, `www.example.com`, but NOT `foo.bar.example.com` (multi-level).

Let's Encrypt supports wildcards but only via DNS-01 challenge (not HTTP-01) — you need to be able to update DNS programmatically.

Use cases:

- Many subdomains, don't want a cert per one.
- Per-customer subdomains (`customer1.example.com`, `customer2.example.com`).

Watch for: wildcard cert revoked → all subdomains broken. Per-host certs are more granular.

## HTTPS redirects

After enabling HTTPS, redirect HTTP → HTTPS:

```nginx
# nginx
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}
```

Or set HTTP server returns 301 unconditionally.

For ALB: add a listener on 80 with a redirect-to-443 rule.

## HSTS

```http
   Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Set in HTTP response. Tells the browser: "always use HTTPS for this domain (and subdomains) for the next year." Subsequent visits never try HTTP.

Once HSTS is enabled, **you can't go back to HTTP** without HSTS expiration. Test thoroughly first.

`preload` opt into the [HSTS preload list](https://hstspreload.org/) — baked into browsers, so the very first visit uses HTTPS.

## TLS versions and ciphers

In 2026, configure:

- **TLS 1.3** preferred.
- **TLS 1.2** for compatibility.
- **Disable TLS 1.0, 1.1, SSL 3.0** (all deprecated, vulnerable).
- **Strong cipher suites** (ECDHE-based, AES-GCM or ChaCha20).

Tools to test:

- **SSL Labs / Qualys SSL Test** — comprehensive grade (aim for A or A+).
- **testssl.sh** — script.

Modern reverse proxies (nginx, Caddy, ALB) ship sane defaults. Don't hand-roll TLS config.

## OCSP and revocation

If a cert is compromised, the CA revokes it. Browsers check via OCSP (Online Certificate Status Protocol).

**OCSP stapling** has the server include the OCSP response in the TLS handshake — faster, more private than the browser asking the CA directly.

```nginx
ssl_stapling on;
ssl_stapling_verify on;
```

Most modern setups handle this automatically.

## CT logs

Every cert issued by a public CA is logged in **Certificate Transparency (CT) logs** — public, append-only logs anyone can search.

Use `crt.sh` to find all certs ever issued for your domain. Useful for spotting:

- Unauthorized cert issuance.
- Forgotten certs.

Combined with CAA records (chapter 7.2), you get strong defense against rogue cert issuance.

## Common pitfalls

- **Forgot to renew, cert expired.** Outage. Automate everything.
- **HTTP-01 challenge fails behind a CDN.** Use DNS-01 challenge.
- **Wildcard cert with HTTP-01.** Doesn't work; use DNS-01.
- **HSTS too aggressive too soon.** Hard to undo.
- **Mixed content warning.** Page loads HTTPS, embeds HTTP resource. Browser blocks. Use protocol-relative URLs or HTTPS-only.
- **Self-signed certs in production.** Browser warnings; users learn to ignore them.
- **Forgot to disable TLS 1.0/1.1.** Compliance issues.
- **DNS CAA blocks new CA.** Need to add CAA entry first.

## A complete TLS stack

For a typical production setup:

- ACM cert on ALB (cloud-native).
- Strict-Transport-Security header.
- HTTPS redirect.
- TLS 1.2+ only.
- CAA records (chapter 7.2).
- Cert expiry monitoring (Datadog, Pingdom, internal alert).
- OCSP stapling.
- HTTP/2 enabled.

This is "TLS configured correctly, set it and forget it."

## Summary

| Concept | One-line |
|---|---|
| TLS | Encrypts + authenticates the connection. |
| DV cert | Free via Let's Encrypt / ACM. Most sites. |
| Let's Encrypt | Free, automated CA via ACME protocol. |
| Certbot / Caddy / cert-manager | The tools that talk ACME. |
| ACM | AWS's managed cert service; auto-renews; can't export. |
| HSTS | "Always HTTPS for this site." |
| Wildcard cert | One cert, many single-level subdomains. |
| TLS 1.3 | Modern default. Disable older. |
| CAA + CT logs | Defense against rogue cert issuance. |

Free TLS that auto-renews has no good excuse for HTTPS to ever go down.

Next: [7.4 CDN — CloudFront and the Edge](./04-cdn-and-edge.md).
