# 2.4 — DNS (Domain Name System)

> DNS is the internet's phone book. It translates human-friendly names (`example.com`) to machine-friendly IP addresses (`185.27.134.5`). It's a globally-distributed, hierarchical, heavily-cached database. When DNS breaks, the internet appears broken — even though packets are still flowing.

## The problem DNS solves

Computers route packets by IP address. Humans remember names. Without DNS, you'd be typing `185.27.134.5` instead of `example.com`. Worse — IPs change. Names should be stable.

DNS is the **translation layer**: name → IP.

## How a DNS lookup works (the simple version)

```
   Browser                    DNS Resolver               Authoritative
                                                         Name Server
     │                              │                          │
     │ "What's IP of example.com?" │                          │
     │ ─────────────────────────▶   │                          │
     │                              │                          │
     │                              │ "What's IP of            │
     │                              │  example.com?"          │
     │                              │ ──────────────────────▶  │
     │                              │                          │
     │                              │ ◀──── 185.27.134.5 ────  │
     │                              │                          │
     │ ◀──── 185.27.134.5 ────      │                          │
     │                              │                          │
   Browser opens TCP connection to 185.27.134.5:443
```

In reality there's more — multiple resolvers, caching layers, root and TLD servers — but this is the shape of every lookup.

## The DNS hierarchy

Domain names are read **right to left**:

```
www.example.com.
└─┬─┘ └────┬────┘ └┬┘
host    domain    TLD ("Top Level Domain"). The trailing dot is the root.
```

Behind the scenes, the resolution walks down the hierarchy:

```
1. Resolver asks the root server: "Where can I find .io?"
2. Root says: "Ask the .io TLD server at <some IP>"
3. Resolver asks .io: "Where can I find example.com?"
4. .io says: "Ask the authoritative server at <some IP>"
5. Resolver asks example.com's authoritative server: "Where is www.example.com?"
6. Authoritative: "It's at 185.27.134.5"
```

That's a worst-case fully-cold lookup. With caching, most lookups skip many steps.

## DNS record types

DNS isn't just name → IP. It stores many kinds of records:

| Record | What it returns | Example |
|---|---|---|
| **A** | IPv4 address | `example.com → 185.27.134.5` |
| **AAAA** | IPv6 address | `example.com → 2001:db8::1` |
| **CNAME** | Alias to another name | `www.foo.com → foo.com` |
| **MX** | Mail server for the domain | `example.com → mx1.example.com` |
| **NS** | Authoritative name server for the domain | `example.com → ns1.cloudflare.com` |
| **TXT** | Arbitrary text (used for SPF, DKIM, verification) | `v=spf1 include:_spf.google.com ~all` |
| **SRV** | Service location (host + port) | `_sip._tcp.example.com → 10 60 5060 sip.example.com` |
| **PTR** | Reverse lookup (IP → name) | `5.134.27.185.in-addr.arpa → example.com` |
| **SOA** | "Start of Authority" — metadata about the zone | (one per zone) |

For backend work, you'll touch **A** (most common), **CNAME** (CDN/subdomain aliasing), **MX** (email), and **TXT** (domain ownership verification, SPF, DKIM, DMARC for email).

## Resolvers — recursive vs authoritative

Two roles in DNS:

| Role | What they do |
|---|---|
| **Authoritative name server** | The source of truth for a zone (e.g. `example.com`'s NS records). |
| **Recursive resolver** | Asks authoritative servers on your behalf. Caches results. Your ISP runs one. So does Google (8.8.8.8), Cloudflare (1.1.1.1). |

Your laptop typically talks to a recursive resolver (configured at the OS or router level). The resolver does the walking-the-hierarchy on your behalf.

## Caching — why DNS is fast

Every DNS record has a **TTL** (Time To Live) — how long resolvers should cache it before re-querying.

```
TTL = 300       # cache for 5 minutes
TTL = 86400     # cache for 1 day
TTL = 3600      # cache for 1 hour (common default)
```

Caching happens at every layer:

- **Browser** caches resolved names for a short time.
- **OS resolver cache** (e.g., `nscd` on Linux, DNS Client service on Windows).
- **Recursive resolver** (your ISP / Google / Cloudflare) — biggest cache, most lookups served from here.

This is why a typical DNS lookup completes in **milliseconds**, not tens of milliseconds.

The trade-off: when you change a DNS record, **the change propagates as cached copies expire**. If you set TTL to 86400, expect about a day for the world to see the update. Set lower TTLs before planned changes.

## Looking up DNS yourself

Two tools every backend engineer should know:

```bash
# What IP for this name?
dig example.com
dig +short example.com

# Specific record type
dig MX gmail.com
dig TXT example.com
dig NS example.com

# Reverse: what name for this IP?
dig -x 185.27.134.5

# Through a specific resolver
dig @8.8.8.8 example.com

# Simpler / less detailed
nslookup example.com

# Trace the full resolution path
dig +trace example.com
```

When something feels broken, the first question is usually "is DNS lying to me?" — `dig` is your sanity check.

## DNS messages

DNS itself is a protocol over **UDP port 53** (with TCP fallback for large responses or zone transfers).

A DNS message has:

- **Header** — transaction ID, flags (query vs response, recursion desired, etc.), counts.
- **Question section** — what you're asking.
- **Answer section** — the records being returned.
- **Authority section** — which name servers can speak for this zone.
- **Additional section** — extra records that might be useful.

Most modern deployments use **DNS over HTTPS** (DoH) or **DNS over TLS** (DoT) for privacy. Plain DNS leaks every name you look up to anyone on the network path.

## Email-related DNS

A domain's DNS includes records that govern how email works for it:

| Record | Purpose |
|---|---|
| **MX** | Where to send mail for this domain |
| **SPF** (TXT) | Which servers are authorized to send mail as this domain |
| **DKIM** (TXT) | Public key for signing outgoing mail |
| **DMARC** (TXT) | Policy for what to do with mail that fails SPF/DKIM |

Misconfigured email DNS is the #1 reason your transactional emails land in spam. If you operate a domain that sends mail, set all four.

## Common DNS gotchas

### Stale cache

You change a DNS record. Your machine still resolves to the old IP. The fix: wait for the cache to expire, or flush it manually.

```bash
# macOS
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

# Linux (systemd-resolved)
sudo systemd-resolve --flush-caches

# Windows
ipconfig /flushdns

# Browser — usually a separate cache; check chrome://net-internals/#dns
```

### CNAME at apex

You can't put a CNAME on the root domain (`example.com` itself), only on subdomains (`www.example.com`). To alias the root, use **ANAME** / **ALIAS** (vendor-specific) or just hard-code A records.

### TTL during migrations

If you're switching servers and a DNS record has a 24-hour TTL, you'll have a day-long window where some users see the old server and some see the new. Either:

- Lower the TTL well in advance (1 day before you change).
- Run both old and new servers for the propagation window.

### DNS poisoning / spoofing

Old DNS was unauthenticated — attackers could inject fake responses. **DNSSEC** adds cryptographic signatures to prevent this. Adoption is partial; for most consumers, **DoH/DoT** (using a trusted resolver) is the practical defense.

### The "DNS is down" debug

When users report "the site is down" and your dashboards say "everything's fine", DNS is often the culprit. Check:

1. Authoritative servers responding? (`dig +trace yourdomain.com`)
2. Is the recursive resolver chain healthy? (Try multiple resolvers.)
3. Has anything in the DNS configuration changed recently?
4. Is the TTL on the relevant records sane?

## Why this all matters for backend engineers

You'll set up DNS for every domain you ship. You'll wonder why an MX record isn't taking effect. You'll debug a stale resolver during a migration. You'll wire up a CDN with a CNAME. You'll configure SPF/DKIM/DMARC to stop your emails landing in spam.

DNS is the silent prerequisite to everything else. When it works (~99.99% of the time) you don't think about it. When it breaks, knowing where the bones are buried turns a "site down" into a "DNS misconfig, fixing now."

Next: TCP, the reliable transport.
