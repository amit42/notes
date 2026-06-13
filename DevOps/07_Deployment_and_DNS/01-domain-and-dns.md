# 7.1 — Registering a Domain and the DNS Hierarchy

> Getting a website online starts with a name. You register a domain, point its NS records to a DNS provider, configure records, wait for propagation, and your name resolves to your IP. This chapter is the mental model of how DNS actually works, which makes "why isn't my domain resolving?" debuggable.

## A domain in 60 seconds

When you type `example.com` into a browser, the browser asks a DNS resolver: "what's the IP for `example.com`?" The resolver walks a hierarchy of DNS servers to find out, caches the answer, and returns the IP.

```
   Browser  ──▶  Resolver  ──▶  Root DNS servers     ("ask the .com TLD")
                          ──▶  .com TLD servers     ("ask example.com's NS")
                          ──▶  example.com NS       ("the A record is 93.184.216.34")
                          ◀──  cached for TTL
```

Three actors:

- **Registrar** (Namecheap, GoDaddy, Google Domains via Squarespace, Cloudflare Registrar, AWS Route 53) — sells you the domain name; you control the WHOIS info.
- **Registry** — operator of the TLD (e.g., Verisign for `.com`). The registrar relays your records to the registry.
- **DNS provider** — runs the authoritative nameservers for your domain. Could be the registrar or a separate provider (Cloudflare, Route 53, etc).

The split is important: **registration ≠ DNS hosting.** You can register at GoDaddy and host DNS at Cloudflare.

## Registering a domain

The mechanics:

1. **Choose a name + TLD.** `.com` if available; `.io`, `.dev`, `.app` for tech; ccTLDs for region-specific.
2. **Choose a registrar.** Cloudflare and Namecheap are cheap and reliable. Avoid GoDaddy upsells; they're notorious.
3. **Pay annually.** Most TLDs are $10-15/yr. Some niche ones are more.
4. **Verify WHOIS contact info.** ICANN requires accurate info. Enable WHOIS privacy unless you're a business that needs identity disclosure.
5. **Lock the domain.** Prevent transfer hijacks; enable "transfer lock."
6. **Enable two-factor on your registrar account.** A compromised registrar account = total loss of the domain.

### Hosting providers and registrars

| Registrar | Notes |
|---|---|
| **Cloudflare Registrar** | At-cost pricing. Limited TLDs. Requires Cloudflare DNS. |
| **Namecheap** | Cheap, reliable, no aggressive upsells. |
| **AWS Route 53** | A bit pricier ($12-15/yr for .com); convenient if you're on AWS. |
| **Porkbun** | Cheap, niche TLDs. |
| **Google Domains (now Squarespace)** | Recently migrated; clarity questionable. |
| **GoDaddy** | Avoid. Aggressive upsells, awful UX. |

For a critical business domain: register at a clean registrar, host DNS at a serious provider (Cloudflare or Route 53), enable two-factor + transfer lock + auto-renew. Yes, all three.

## The DNS hierarchy

```
   .                            (root)
   ├── com  ──▶  example.com  ──▶  www.example.com
   ├── org
   ├── net
   ├── io
   ├── dev
   ├── ...
   └── uk ──▶ co.uk ──▶ example.co.uk
```

Hierarchy resolved right-to-left. `www.example.com.`:

- `.` (root) knows the `.com` TLD nameservers.
- `.com` TLD knows `example.com` nameservers.
- `example.com` nameservers know the `www` record.

### Nameservers (NS records)

The most important DNS records are the **NS records** for your domain. They tell the world which servers are authoritative for `example.com`.

When you register, the registrar lets you set NS records:

```dns
   example.com:
     NS  ns1.cloudflare.com
     NS  ns2.cloudflare.com
```

Now Cloudflare's servers are authoritative for `example.com`. Whatever records Cloudflare serves for `example.com`, the world sees.

**Changing NS = changing DNS provider.** Takes effect within minutes to hours (TLD's TTL); typically up to 24h to fully propagate.

## How resolution actually works

```
   1. Browser asks OS resolver: "example.com?"
   2. OS asks local stub resolver (router or ISP DNS or 1.1.1.1).
   3. Stub asks recursive resolver.
   4. Recursive walks:
        a. ".": "ask .com TLD servers"
        b. ".com": "ask example.com's NS"
        c. example.com NS: "A record is 93.184.216.34"
   5. Recursive returns answer. Caches it (TTL).
   6. Stub returns. OS returns. Browser connects.
```

Most resolvers cache aggressively. After the first lookup, subsequent ones are fast.

### Public resolvers

A few options for your stub resolver:

- **1.1.1.1** (Cloudflare) — fast, privacy-focused.
- **8.8.8.8** (Google) — fast, well-supported.
- **9.9.9.9** (Quad9) — security-focused (blocks known-malicious domains).
- **ISP default** — varies. Often slow, sometimes intercepted.

For development/operations, set 1.1.1.1 + 1.0.0.2 (or 9.9.9.9) — faster and more reliable.

## Domain anatomy

```
   sub.example.co.uk
   │   │       │  │
   │   │       │  └── TLD (top-level domain)
   │   │       └───── second-level (ccTLD subdivision; .co under .uk)
   │   └───────────── apex / registered name
   └───────────────── subdomain
```

The **apex** (or "naked domain", "zone apex") is `example.com` itself — no subdomain. The apex has special DNS limitations (you can't CNAME the apex per RFC; chapter 7.2 covers).

## DNS propagation

After you change a record:

1. The change is at the authoritative server immediately.
2. Caches around the internet still hold the old value until their TTL expires.
3. New lookups (or after TTL expiry) get the new value.

**TTL is the speed-limit.** A record with TTL 3600 (1 hour) means stale caches for up to an hour. For high-stakes migrations:

- Lower TTL to 60-300 seconds **a day before** the change.
- Change the record.
- Wait until you've confirmed traffic moved.
- Optionally raise TTL back.

Tools to check propagation:

- `dig example.com @1.1.1.1` (check specific resolver).
- `dig +trace example.com` (walk the hierarchy).
- whatsmydns.net (visual check across many resolvers).

## Email and DNS

Even if your site is `https://example.com`, your email is sent through MX records. Three records every domain should have:

```dns
   example.com.  MX   10  mx1.mailprovider.com.
   example.com.  TXT  "v=spf1 include:mailprovider.com ~all"     # SPF
   default._domainkey.example.com. TXT "v=DKIM1; p=..."           # DKIM
   _dmarc.example.com. TXT "v=DMARC1; p=reject; rua=mailto:..."   # DMARC
```

- **MX** — where mail for this domain goes.
- **SPF** — which servers are allowed to send mail "from" this domain.
- **DKIM** — cryptographic signing of outbound mail.
- **DMARC** — policy: reject / quarantine mail failing SPF / DKIM checks.

Without SPF/DKIM/DMARC, your domain becomes easy to spoof (phishing). Set all three on day one.

If you don't send mail from this domain, set a null MX:

```dns
   example.com.  MX  0  .
```

Tells the world this domain has no mail.

## DNSSEC

DNS doesn't natively authenticate responses — a man-in-the-middle could spoof. DNSSEC adds cryptographic signatures.

Most providers (Cloudflare, Route 53) support DNSSEC. Enable it. Modern resolvers validate.

For most sites, DNSSEC is small added security. Worth it.

## DNS over HTTPS / TLS (DoH / DoT)

Privacy: traditional DNS is plaintext. DoH/DoT encrypt the query.

Modern stub resolvers (Cloudflare 1.1.1.1, Quad9 9.9.9.9) support both. Browsers (Firefox, Chrome) can use DoH directly.

Not your DNS *server's* problem (it answers in whatever protocol asked) — it's a client-side privacy feature.

## A complete domain checklist

For a new domain:

- [ ] Registered at a clean registrar.
- [ ] WHOIS privacy enabled (or business contact for legit business domains).
- [ ] Two-factor on the registrar account.
- [ ] Transfer lock enabled.
- [ ] Auto-renew enabled with a card that won't expire.
- [ ] NS records point to a serious DNS provider.
- [ ] DNSSEC enabled.
- [ ] Apex A or Alias record pointing to your service.
- [ ] `www` CNAME or Alias to apex (or vice versa).
- [ ] MX records (or null MX if you don't send email).
- [ ] SPF, DKIM, DMARC TXT records.
- [ ] TLS certificate via Let's Encrypt or ACM.

A domain done right takes 30 minutes. A domain done wrong is a years-long ongoing pain.

## Common pitfalls

- **No two-factor on registrar.** Hijack scenario.
- **Letting domain expire.** Recovery within grace period; after that, possibly auction.
- **Long TTL during migration.** Stale for hours.
- **Forgetting SPF/DKIM/DMARC.** Domain becomes phishing-friendly.
- **WHOIS leak.** Personal address public.
- **CNAME at apex.** Not technically valid per RFC; use Route 53 Alias or Cloudflare CNAME flattening.
- **No record for `www.` or apex.** One works, the other 404s.
- **Multiple A records meant for failover.** A records load-balance round-robin, not failover. Use health-checked DNS or actual LB.

## Summary

| Concept | One-line |
|---|---|
| Registrar | Where you bought the domain. |
| DNS provider | Who serves the authoritative records. |
| NS records | Point to the DNS provider. |
| Resolution | Hierarchy: root → TLD → your NS. |
| TTL | Cache duration; lower before migrations. |
| MX / SPF / DKIM / DMARC | Email plumbing. |
| DNSSEC | Authenticated DNS responses. |

Registrar + DNS provider + two-factor + transfer lock + DNSSEC + email records = a domain that doesn't bite you.

Next: [7.2 DNS Records — A, AAAA, CNAME, MX, TXT](./02-dns-records.md).
