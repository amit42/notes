# Backend — A Refined Study Book

## What this book is

Opinionated; takes 2026 best-practice defaults.
## Reading paths

### Cover-to-cover

The chapters build on each other. Read in order for a full backend foundation.

### "I need to understand a specific topic fast"

Each chapter is self-contained. Jump to where you need.

### "I'm interviewing"

Read chapters 1, 3, 4 (microservices), and 5 (security). System design rounds draw heavily from chapters 3 and 4.

### "I'm building something new"

Chapter 1 → 3 give you the architectural vocabulary. Chapter 5 keeps you out of trouble.

---

## Chapter 1 — Web Fundamentals

The conceptual map of how the web works.

- [1.1 What Is the Web?](./01_Web_Fundamentals/01-what-is-the-web.md) — *Layers, end-systems, packets, TCP, HTTP/HTTPS, ports, DNS at a glance.*
- [1.2 Clients, Servers, and Tiers](./01_Web_Fundamentals/02-clients-servers-and-tiers.md) — *Single / two / three / N-tier architectures.*
- [1.3 REST APIs](./01_Web_Fundamentals/03-rest-apis.md) — *Resources, verbs, status codes, statelessness; anti-patterns.*
- [1.4 Push vs Pull, SSR vs CSR](./01_Web_Fundamentals/04-push-vs-pull.md) — *Polling, SSE, WebSockets, webhooks. Server-side, client-side, hybrid rendering.*
- [1.5 Frontends, Frameworks, Stacks](./01_Web_Fundamentals/05-frontends-frameworks-stacks.md) — *HTML/CSS/JS roles, major frameworks, common stacks, Node.js.*
- [1.6 Micro Frontends](./01_Web_Fundamentals/06-micro-frontends.md) — *Module Federation, single-spa, when to actually need them.*
- [1.7 Mobile Apps](./01_Web_Fundamentals/07-mobile-apps.md) — *Native, cross-platform (RN/Flutter), hybrid, PWAs, mobile BaaS.*

## Chapter 2 — Networking

The protocols every backend engineer should know.

- [2.1 Internet Fundamentals](./02_Networking/01-internet-fundamentals.md) — *RFCs, end-systems, access networks, topologies, packet switching.*
- [2.2 OSI and TCP/IP Layers](./02_Networking/02-osi-and-tcp-ip-layers.md) — *5 layers, encapsulation, end-to-end argument.*
- [2.3 HTTP and HTTPS](./02_Networking/03-http-and-https.md) — *Methods, status codes, HTTPS/TLS, HTTP/1.1/2/3, cookies.*
- [2.4 DNS](./02_Networking/04-dns.md) — *Hierarchy, records, resolvers, TTLs, common gotchas.*
- [2.5 TCP Deep Dive](./02_Networking/05-tcp-deep-dive.md) — *Handshake, sequence numbers, flow + congestion control, AIMD, slow start.*
- [2.6 UDP](./02_Networking/06-udp.md) — *When to use it, QUIC, when not.*
- [2.7 IP and Routing](./02_Networking/07-ip-routing.md) — *IPv4/IPv6, CIDR, NAT, ARP, DHCP, ICMP, OSPF, BGP.*
- [2.8 Data Link and Ethernet](./02_Networking/08-data-link-and-ethernet.md) — *Frames, MAC addresses, switches, CSMA/CD vs CSMA/CA.*

## Chapter 3 — Architecture and Scalability

The patterns and principles that shape modern backend systems.

- [3.1 Monolith vs Microservices](./03_Architecture_Scalability/01-monolith-vs-microservices.md) — *When to pick which.*
- [3.2 Scalability Fundamentals](./03_Architecture_Scalability/02-scalability-fundamentals.md) — *Vertical vs horizontal; bottlenecks; statelessness; testing scalability.*
- [3.3 High Availability and Redundancy](./03_Architecture_Scalability/03-high-availability-and-redundancy.md) — *Nines, failure modes, active-active vs active-passive, multi-region.*
- [3.4 Load Balancing](./03_Architecture_Scalability/04-load-balancing.md) — *Algorithms, L4 vs L7, sticky sessions, DNS LB, common tools.*
- [3.5 Caching](./03_Architecture_Scalability/05-caching.md) — *Where caches live, strategies (cache-aside, write-through), eviction, invalidation, stampedes.*
- [3.6 Message Queues](./03_Architecture_Scalability/06-message-queues.md) — *Point-to-point vs pub-sub; Kafka, RabbitMQ, SQS; delivery semantics, DLQs.*
- [3.7 Data Ingestion and Pipelines](./03_Architecture_Scalability/07-data-ingestion-and-pipelines.md) — *Batch vs streaming, lambda/kappa, CDC, the modern data stack.*
- [3.8 Event-Driven Architecture](./03_Architecture_Scalability/08-event-driven-architecture.md) — *Events vs commands, event sourcing, CQRS, polyglot persistence.*
- [3.9 CAP Theorem and Consistency Models](./03_Architecture_Scalability/09-cap-and-consistency.md) — *CAP, PACELC, the consistency spectrum, real-system choices.*
- [3.10 Architecture Styles Beyond Client-Server](./03_Architecture_Scalability/10-architecture-styles.md) — *Hexagonal, shared-nothing, P2P, federated, decentralized social networks.*

## Chapter 4 — Microservices

The full pattern catalog, from design to deployment.

- [4.1 Microservices Overview](./04_Microservices/01-microservices-overview.md) — *What they are, what you gain, what you lose, the 12-chapter map.*
- [4.2 Domain-Driven Design and Bounded Contexts](./04_Microservices/02-ddd-and-bounded-contexts.md) — *Finding the right service boundaries.*
- [4.3 Integration Patterns: Sync vs Async](./04_Microservices/03-integration-patterns.md) — *REST/gRPC vs events; API gateway, BFF, outbox.*
- [4.4 Kafka and Event-Based Communication](./04_Microservices/04-kafka-and-eventing.md) — *The dominant event-streaming platform.*
- [4.5 Sagas and Distributed Transactions](./04_Microservices/05-sagas-and-distributed-transactions.md) — *Choreography vs orchestration; workflow engines; outbox.*
- [4.6 Service Discovery and Routing](./04_Microservices/06-service-discovery-and-routing.md) — *Eureka, Consul, K8s; API gateways; service meshes.*
- [4.7 Resilience Patterns](./04_Microservices/07-resilience-patterns.md) — *Timeouts, retries, circuit breakers, bulkheads, fallbacks.*
- [4.8 Kubernetes for Microservices](./04_Microservices/08-kubernetes.md) — *Pods, Deployments, Services, Ingress; auto-scaling.*
- [4.9 PaaS and Serverless](./04_Microservices/09-paas-and-serverless.md) — *Alternatives to K8s; when each fits.*
- [4.10 Migrating from a Monolith](./04_Microservices/10-migration-from-monolith.md) — *Strangler Fig; the realistic timeline; modular monolith as alternative.*

## Chapter 5 — Web Security

The defenses every backend engineer must know.

- [5.1 Web Security Fundamentals](./05_Web_Security/01-security-fundamentals.md) — *CIA triad, attack surface, defense in depth, least privilege, OWASP Top 10.*
- [5.2 HTTP vs HTTPS and Encryption](./05_Web_Security/02-http-https-encryption.md) — *TLS, certificates, HSTS, mTLS, HTTP/2 / HTTP/3.*
- [5.3 Security Headers](./05_Web_Security/03-security-headers.md) — *HSTS, CSP, X-Frame-Options, CORS, Referrer-Policy, Permissions-Policy.*
- [5.4 Cookies and Session Security](./05_Web_Security/04-cookies-and-session-security.md) — *HttpOnly, Secure, SameSite; JWTs; session IDs; CSRF defenses.*
- [5.5 Common Vulnerabilities](./05_Web_Security/05-common-vulnerabilities.md) — *SQL injection, XSS, CSRF, SSRF, command injection, broken access control.*
- [5.6 DDoS Protection](./05_Web_Security/06-ddos-protection.md) — *Attack categories, application/WAF/CDN defenses, what to do during an attack.*
- [5.7 Bug Bounties and Disclosure](./05_Web_Security/07-bug-bounties-and-disclosure.md) — *Programs, scope, severity, triage; security.txt.*

---

## The whole book in 100 lines

A condensed cheat-sheet.

### Web fundamentals

- Web = layered protocols (physical → data link → network → transport → application).
- Clients/servers exchange messages; servers always-on, clients ephemeral.
- 3-tier (UI / app server / DB) is the modern default; N-tier scales further.
- REST APIs: resources as URLs, HTTP verbs (GET/POST/PUT/DELETE), HTTP status codes mean the categories you'd expect.
- Real-time: SSE for server→client, WebSockets for bi-directional, webhooks for server→server.
- SSR for SEO + fast paint; CSR for app-like UX; hybrid (Next.js etc.) for the best of both.

### Networking

- Five layers in TCP/IP model. Each adds a header on send, strips on receive.
- TCP = reliable, ordered, slow setup (1.5 RTT handshake). UDP = fast, unordered, no reliability.
- HTTP/1.1 reuses TCP connections (keep-alive). HTTP/2 multiplexes. HTTP/3 runs over QUIC.
- DNS resolves names → IPs hierarchically with caching. TTL controls cache duration.
- IPv4 is exhausted; NAT and IPv6 handle it. CIDR notation is fundamental.
- BGP routes packets between ASes; OSPF within. BGP misconfigs cause real outages.

### Architecture and Scalability

- Default: monolith. Microservices when team and pain force it.
- Scale vertically first; horizontally when ceiling hits. Stateless apps required for horizontal scaling.
- Load balancers distribute requests. L4 fast, L7 smart (URL-routing, etc).
- Cache aggressively: browser → CDN → app → Redis → DB.
- Cache invalidation is the hard part. Use TTLs + explicit invalidate; beware stampedes.
- Queues decouple producer from consumer. Kafka for events; SQS/RabbitMQ for work.
- Event-driven: pub/sub for fanout, event sourcing for full history, CQRS for read/write separation.
- CAP theorem: pick C or A under partition. Most modern systems are AP with selective strong-consistency.

### Microservices

- Bounded contexts = service boundaries. One team owns 1-3 services.
- Each service owns its data. No shared DBs.
- Sync (REST/gRPC) for user-facing immediate; async (events) for fanout and decoupling.
- Sagas for cross-service transactions. Outbox pattern for atomic DB+event writes.
- Service discovery via K8s/Consul/Eureka. API gateway at the edge.
- Resilience: timeouts, retries with backoff, circuit breakers, bulkheads, fallbacks.
- K8s for orchestration if scale justifies; PaaS/serverless otherwise.
- Migrate via Strangler Fig — extract one service at a time. Never rewrite.

### Security

- Defense in depth, least privilege, never trust the client.
- HTTPS everywhere; HSTS to enforce. Let's Encrypt for free certs.
- Security headers cheap and powerful: CSP, HSTS, X-Frame-Options, CORS.
- Cookies: HttpOnly + Secure + SameSite for sessions. Never store data in cookies, only opaque IDs.
- SQL injection → parameterized queries always. XSS → auto-escape + CSP. CSRF → SameSite + tokens. SSRF → allowlist destinations.
- Broken access control = the most common bug. Always check ownership in queries.
- Passwords with bcrypt/scrypt/Argon2. Never log secrets.
- DDoS at scale: CDN with shielding. Set rate limits at LB.
- Run security.txt + bug bounty when ready.

---

---

## What's in this book — by the numbers

| Chapter | Files | Topic |
|---|---:|---|
| 1. Web Fundamentals | 5 | Setting the stage |
| 2. Networking | 8 | Internet, OSI, HTTP, DNS, TCP/UDP, IP, data link |
| 3. Architecture and Scalability | 9 | Monoliths, scaling, HA, LB, caching, queues, EDA, CAP |
| 4. Microservices | 10 | DDD, integration, Kafka, sagas, discovery, resilience, K8s, PaaS, migration |
| 5. Web Security | 7 | TLS, headers, cookies, vulnerabilities, DDoS, bug bounties |
| **Total** | **39** | one unified backend book |
