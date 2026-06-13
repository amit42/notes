# 7.2 — DNS Records: A, AAAA, CNAME, MX, TXT

> The records in a zone file do all the actual work — pointing names to IPs, aliasing names to other names, listing mail servers, encoding metadata for verification. This chapter is each record type, what it does, and the common mistakes.

## The records you'll use

| Record | Maps to | Use |
|---|---|---|
| **A** | IPv4 address | Most common. `example.com → 93.184.216.34`. |
| **AAAA** | IPv6 address | IPv6 equivalent. |
| **CNAME** | Another name | Alias. `www.example.com → example.com`. |
| **MX** | Mail server name + priority | Where email goes. |
| **TXT** | Free text | Verification, SPF, DKIM, DMARC. |
| **NS** | Nameserver names | Delegation. |
| **SOA** | Zone metadata | Auto-managed. |
| **PTR** | Hostname | Reverse DNS (IP → name). |
| **SRV** | Service location | Rare in web; common in microservices / SIP. |
| **CAA** | Certificate Authority | Restrict who can issue certs for this domain. |
| **Alias / ANAME** | Like CNAME but works at apex | Provider-specific (Route 53, Cloudflare). |

## A and AAAA records

```dns
   example.com.    A     93.184.216.34
   example.com.    AAAA  2606:2800:220:1::93:184:216:34
   api.example.com. A    1.2.3.4
```

The basic "name → IP" mapping. AAAA is the IPv6 version. Many sites have both (dual stack).

Multiple A records:

```dns
   example.com.  A  1.2.3.4
   example.com.  A  5.6.7.8
```

Resolvers return one at random (or all, depending on client). This is **round-robin DNS** — primitive load balancing. Not a failover mechanism (no health check), not weighted (50/50 only), and resolvers may cache one.

For real load balancing: use a real LB (ALB, NLB, Cloudflare); for failover, use DNS health checks (Route 53 health check + failover record).

## CNAME — aliasing

```dns
   www.example.com.  CNAME  example.com.
```

When someone looks up `www.example.com`, DNS returns "look at example.com instead." The resolver follows the chain to get the final IP.

### CNAME rules

- **CNAME cannot coexist with other records on the same name.** No A + CNAME for the same name.
- **CNAME cannot be at the zone apex.** `example.com` itself can't be a CNAME — only subdomains can.

The apex restriction is annoying. You want `example.com` to point at your ALB's DNS name (`abc.us-east-1.elb.amazonaws.com`), but you can't CNAME the apex. Workarounds:

- **Route 53 Alias records** — looks like a CNAME, works at the apex, costs nothing (Route 53-specific).
- **Cloudflare CNAME flattening** — automatically resolves the target at lookup time, so the apex appears as an A record.

These are why Route 53 + ALB or Cloudflare + ALB are common stacks.

## MX records

Define where mail for this domain goes.

```dns
   example.com.  MX  10  mx1.example-mail.com.
   example.com.  MX  20  mx2.example-mail.com.
```

Priority (the number): lower is preferred. If `mx1` is unreachable, sending servers try `mx2`.

If you use Google Workspace:

```dns
   example.com.  MX  1   ASPMX.L.GOOGLE.COM.
   example.com.  MX  5   ALT1.ASPMX.L.GOOGLE.COM.
   example.com.  MX  5   ALT2.ASPMX.L.GOOGLE.COM.
   example.com.  MX  10  ALT3.ASPMX.L.GOOGLE.COM.
   example.com.  MX  10  ALT4.ASPMX.L.GOOGLE.COM.
```

(These are Google's actual MX targets.)

### Null MX

If you don't send/receive mail at this domain:

```dns
   example.com.  MX  0  .
```

Tells senders "no mail server; reject silently." Prevents bounces and clarifies intent.

## TXT records

Free-form text. Used for:

- **Domain verification.** "Add this TXT record to prove you own the domain."
- **SPF.** Sender policy.
- **DKIM.** Public key for mail signing.
- **DMARC.** Policy for failed SPF/DKIM.

### SPF

```dns
   example.com.  TXT  "v=spf1 include:_spf.google.com include:mailprovider.com ~all"
```

Translation: legitimate mail comes from Google's SPF and mailprovider.com's SPF; "softfail" anything else (~all). Use `-all` (hardfail) once you're confident.

### DKIM

```dns
   selector1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIGfMA0GCS..."
```

The mail provider gives you the value. The selector (e.g., `selector1`) is provider-specific.

### DMARC

```dns
   _dmarc.example.com.  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; pct=100"
```

`p=reject` — outright reject mail failing SPF/DKIM. Start with `p=none` for monitoring; move to `p=quarantine` then `p=reject` as you fix issues.

`rua=` is where aggregate reports are sent. Use a free service like dmarcian or postmark to analyze.

## NS records

Delegation:

```dns
   example.com.   NS  ns1.cloudflare.com.
   example.com.   NS  ns2.cloudflare.com.
```

For subdomain delegation:

```dns
   internal.example.com.  NS  ns1.internal-dns.com.
   internal.example.com.  NS  ns2.internal-dns.com.
```

Now `internal.example.com` and below is served by a different DNS provider.

## SOA record

The "Start of Authority" record. Auto-managed by your DNS provider. Contains:

- Primary nameserver.
- Admin contact email (with `.` instead of `@`).
- Serial number (incremented on changes).
- Refresh / retry / expire intervals.
- Minimum TTL.

You won't edit it directly.

## CAA records

Restrict which Certificate Authorities can issue TLS certs for your domain:

```dns
   example.com.  CAA  0 issue "letsencrypt.org"
   example.com.  CAA  0 issue "amazon.com"
   example.com.  CAA  0 iodef "mailto:security@example.com"
```

Now only Let's Encrypt and AWS ACM can issue. Any other CA (in compliance) must refuse.

Defense against unauthorized cert issuance. Set on production domains.

## Alias / ANAME — the "CNAME at apex" trick

```dns
   example.com.  ALIAS  abc.us-east-1.elb.amazonaws.com.
```

Looks like a CNAME, works at the apex. Provider-specific:

- **Route 53 Alias** — for AWS resources (ALB, CloudFront, S3 website, Elastic Beanstalk).
- **Cloudflare CNAME flattening** — automatic CNAME-at-apex for any target.
- **DNSimple ALIAS**, **Dnsmadeeasy ANAME** — similar functionality.

Without one of these, you can't point your apex at an ALB / CloudFront without a CNAME workaround (and they're not really workable).

## DNS record format

The canonical format (`dig` output, BIND zone files):

```dns
   name        TTL  class  type  data

   example.com. 300  IN     A     93.184.216.34
   www         300  IN     CNAME example.com.
   *.dev       300  IN     CNAME dev-fallback.example.com.
```

- **name** — the record name. Trailing `.` means absolute; no trailing `.` means relative to the zone.
- **TTL** — seconds resolvers should cache.
- **class** — almost always `IN` (Internet).
- **type** — record type.
- **data** — content (IP, name, text).

Wildcards (`*.subdomain`) match any unset subdomain.

## TTL strategy

- **Stable records:** 3600 (1 hour) or higher.
- **Records you might change soon:** 300 (5 min) or lower.
- **Before a planned migration:** lower to 60 a day in advance.

Don't leave TTLs at 5 seconds forever — increases load on your DNS servers.

## A complete zone, sketched

```dns
   example.com.        300  IN  SOA   ns1.cloudflare.com. dns.cloudflare.com. (...)
   example.com.        300  IN  NS    ns1.cloudflare.com.
   example.com.        300  IN  NS    ns2.cloudflare.com.

   example.com.        300  IN  A     93.184.216.34
   example.com.        300  IN  AAAA  2606:2800:220:1::93:184:216:34
   www                 300  IN  CNAME example.com.

   api                 300  IN  CNAME prod-api.us-east-1.elb.amazonaws.com.

   example.com.        300  IN  MX  1  aspmx.l.google.com.
   example.com.        300  IN  TXT "v=spf1 include:_spf.google.com -all"

   selector1._domainkey 300 IN  TXT "v=DKIM1; k=rsa; p=MIGfMA0..."
   _dmarc              300  IN  TXT "v=DMARC1; p=reject; rua=mailto:..."

   example.com.        300  IN  CAA   0 issue "letsencrypt.org"
   example.com.        300  IN  CAA   0 issue "amazon.com"
```

That's most of what you need.

## Common pitfalls

- **CNAME at apex.** Use Alias / CNAME flattening or A record directly.
- **Multiple records confusing.** A + CNAME on same name = invalid.
- **MX with wrong priority.** Higher = lower preference. Counter-intuitive.
- **Long TTL during migration.** Lower it the day before.
- **SPF without DKIM/DMARC.** All three needed for real email security.
- **DMARC `p=reject` from day one.** You'll bounce legit mail. Start with `p=none`.
- **Trailing `.` confusion.** `www` vs `www.` is different. Web UIs handle it but BIND files are strict.
- **CAA blocking your CA.** Set CAA before you need a cert from a new CA; otherwise issuance fails.

## Tools to debug DNS

```bash
   dig example.com                 # default lookup
   dig example.com A               # A records
   dig example.com MX              # MX records
   dig example.com TXT             # TXT records
   dig example.com ANY             # everything (many resolvers refuse this now)
   dig +short example.com          # IP only
   dig +trace example.com          # walk the hierarchy
   dig @1.1.1.1 example.com        # ask specific resolver
   
   nslookup example.com            # alternative
   host example.com                # alternative
   
   whois example.com               # registration info
```

`dig` is the standard. Learn it.

## Summary

| Record | Use |
|---|---|
| **A / AAAA** | Name → IP. |
| **CNAME** | Alias (not at apex). |
| **Alias / ANAME** | CNAME-at-apex (provider-specific). |
| **MX** | Mail destination. |
| **TXT** | Verification, SPF, DKIM, DMARC. |
| **NS** | Delegation. |
| **CAA** | Restrict TLS cert issuers. |

Most websites need: A + AAAA for apex, CNAME for `www`, MX for email, SPF/DKIM/DMARC TXTs, CAA for cert security. That covers 90% of zones.

Next: [7.3 TLS, HTTPS, and Let's Encrypt](./03-tls-and-letsencrypt.md).
