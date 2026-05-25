# 5.1 — Web Security Fundamentals

> Web security is about **defending users and data against attackers**. The defenses are stacked across many layers — network, transport, application, authentication, authorization. A single weakness anywhere can be exploited. The discipline is **assume hostile input, validate at every layer, follow least privilege, never trust the client**.

## What "secure" actually means

Security is about three pillars (the **CIA triad**):

| Pillar | What it protects |
|---|---|
| **Confidentiality** | Data is not read by unauthorized parties |
| **Integrity** | Data is not tampered with by unauthorized parties |
| **Availability** | Authorized parties can access the system when they need to |

Most attacks target one or more of these. Securing a system means defending all three.

## The attacker's view

A few categories of attacker to keep in mind:

| Attacker | Resources | Motive |
|---|---|---|
| **Script kiddie** | Low | Vandalism, attention |
| **Criminal** | Moderate | Money (ransomware, fraud, data theft) |
| **Hacktivist** | Variable | Political, ideological |
| **Nation-state** | Very high | Espionage, sabotage |
| **Insider** | Privileged access | Various — disgruntled employee, social-engineered user |

Your defenses need to match the threat. A bank defends against nation-states. A side project defends against script kiddies. Don't over-engineer; don't under-engineer.

## Attack surface

The **attack surface** is everything an attacker can interact with:

- Open ports.
- Public web endpoints.
- Email systems.
- Login forms.
- Public APIs.
- Mobile apps.
- Third-party integrations.
- Cloud configurations.
- Internal employees (social engineering).

**Reducing attack surface** is the first principle of security. Only expose what you need; close everything else.

## Three foundational principles

### 1. Defense in depth

Don't rely on a single security control. Stack many. If an attacker breaks through one, the others should slow or stop them.

Example for a login endpoint:
- Rate limiting at the load balancer.
- Input validation in the application.
- Password hashing with strong algorithm.
- Account lockout after N failures.
- MFA on sensitive accounts.
- Logging + alerting on suspicious patterns.

If any one of these is bypassed, the others still help.

### 2. Least privilege

Every component, user, and service should have **the minimum permissions** needed to do its job.

- A web app's DB user should have access only to specific tables, not the whole DB.
- Engineers should have prod access only when needed.
- A microservice's IAM role should grant only specific S3 paths.

When (not if) something gets compromised, least privilege limits the blast radius.

### 3. Never trust the client

Anything that comes from a user-controlled environment (browser, mobile app, scripts) **can be tampered with**.

- The client says "I'm an admin"? Verify on the server.
- The client uploads an image? Re-encode it server-side.
- The client sends a price? Compute the price on the server.

Move all security-relevant logic to the server. The client is for display only.

## The OWASP Top 10

The Open Web Application Security Project (OWASP) publishes a recurring list of the most critical web security risks. The 2021 list:

1. **Broken Access Control** — users accessing data they shouldn't.
2. **Cryptographic Failures** — broken or missing encryption.
3. **Injection** — SQL, NoSQL, LDAP, command injection.
4. **Insecure Design** — flaws in the design itself.
5. **Security Misconfiguration** — defaults, missing patches.
6. **Vulnerable and Outdated Components** — known-bad dependencies.
7. **Identification and Authentication Failures** — broken login.
8. **Software and Data Integrity Failures** — supply-chain attacks.
9. **Security Logging and Monitoring Failures** — can't detect attacks.
10. **Server-Side Request Forgery (SSRF)** — tricking your server into making requests for the attacker.

Each chapter that follows covers parts of this list. Memorize the names; you'll see them in security audits forever.

## The OWASP resources

Beyond the Top 10:

- **OWASP Cheat Sheet Series** — practical guides on hardening (Docker, password storage, CORS, etc.).
- **OWASP Developer Guide** — comprehensive security guidance.
- **OWASP Testing Guide** — how to test for security issues.
- **OWASP ASVS** (Application Security Verification Standard) — checklist of requirements.
- **OWASP ZAP** — open-source tool for finding vulnerabilities.

Read them. They're free, written by people who do this for a living.

## A few cardinal rules

### Always use HTTPS

There is no production reason to serve over plain HTTP in 2026. Free certs via Let's Encrypt. Browsers shame HTTP. Set `Strict-Transport-Security` to force HTTPS.

### Never log secrets

Tokens, passwords, credit-card numbers, API keys — never in logs. Filter at the logging layer. The danger: logs flow to many systems (dashboards, APMs, SIEM tools), each with its own access controls and retention. Once a secret hits logs, it's hard to know where it's been.

### Hash passwords properly

Use **bcrypt, scrypt, or Argon2**. Not MD5. Not SHA-256. Not anything fast. Password hashing should be **deliberately slow** to make brute-force impractical.

### Generate cryptographically secure random IDs

Session tokens, password-reset tokens, API keys — use a CSPRNG (cryptographically secure pseudo-random number generator), not `Math.random()`, not auto-increment IDs.

```python
import secrets
session_id = secrets.token_urlsafe(32)
```

### Validate input — whitelist, don't blacklist

Whitelist what you accept; reject everything else. Blacklisting what's "bad" always misses new variants.

### Patch dependencies

Tools like Dependabot, Snyk, GitHub's security alerts will tell you which dependencies have known vulnerabilities. **Update them**. Most attacks exploit known issues, not zero-days.

### Have a security.txt

Set up `/.well-known/security.txt` with a contact for reporting vulnerabilities. Make it easy for researchers to tell you about issues.

```
Contact: mailto:security@example.com
Expires: 2026-12-31T23:59:59Z
Preferred-Languages: en
Canonical: https://example.com/.well-known/security.txt
```

### Run a bug bounty (when ready)

When your security posture is mature, bug bounty programs (HackerOne, Bugcrowd) crowdsource security testing. Not for early-stage products — wait until you can respond to reports promptly.

## What this chapter covers

The rest of chapter 5:

- **5.2** — HTTP vs HTTPS, TLS, encryption mechanics.
- **5.3** — Security headers (HSTS, CSP, X-Frame-Options, CORS, etc.).
- **5.4** — Cookies and session security.
- **5.5** — Common vulnerabilities (SQL injection, XSS, CSRF, SSRF).
- **5.6** — DDoS protection.
- **5.7** — Bug bounty programs and responsible disclosure.

Each is a deep topic. Security is the discipline of **caring about all of them at once**. The attacker needs to find one bug; you need to defend against all of them.

Next: HTTP vs HTTPS and TLS.
