# 4.5 — Networking: VPC, Subnets, ALB, Route 53, CloudFront

> Before you launch a service on AWS, you build the network it lives in. A **VPC** is your private network in AWS; subnets carve it into zones; security groups gate traffic; ALBs distribute it; Route 53 routes the world to you; CloudFront accelerates the edge. Get the network right and the rest is easier.

## VPC — Virtual Private Cloud

Your isolated network in AWS. A range of private IPs you own, subdivided into subnets, with routing and gateway controls.

```
   VPC: 10.0.0.0/16   (64k IPs)
   ├── Public subnet  10.0.1.0/24  (AZ-a)
   ├── Public subnet  10.0.2.0/24  (AZ-b)
   ├── Public subnet  10.0.3.0/24  (AZ-c)
   ├── Private subnet 10.0.11.0/24 (AZ-a)
   ├── Private subnet 10.0.12.0/24 (AZ-b)
   └── Private subnet 10.0.13.0/24 (AZ-c)
```

**The standard structure:** one VPC per environment, public subnets for internet-facing components (ALBs, NAT gateways), private subnets for everything else (apps, databases).

### Subnets

A subnet is a range of IPs within one AZ. Each subnet is either:

- **Public** — has a route to an Internet Gateway. Resources here can talk to the internet directly.
- **Private** — no direct internet route; outbound goes through a NAT gateway in a public subnet.

Pattern: 3 public + 3 private subnets (one of each per AZ for multi-AZ HA).

### Gateways

- **Internet Gateway (IGW)** — connects a VPC to the internet. Attaches to a VPC; routes traffic to/from public subnets.
- **NAT Gateway** — allows private subnet outbound to internet (e.g., for software updates) without exposing them. Lives in a public subnet. **Costs $0.045/hour + $0.045/GB processed.** Expensive at scale.
- **VPC endpoints** — private connection to AWS services (S3, DynamoDB, SQS, ECR) without going through the internet. **Free for gateway endpoints (S3, DynamoDB); paid but cheap for interface endpoints.**

### Default VPC

Every account has a default VPC. **Don't use it for production.** Build your own. The default has weird sizing, no defined subnet purpose, and gets weird as you scale.

### CIDR sizing

For a VPC, `/16` (65k addresses) is generous and avoids future pain. Each subnet `/24` (256 addresses; ~250 usable). Reserve room for VPC peering / future subnets.

### VPC peering, Transit Gateway

For connecting VPCs:

- **VPC peering** — 1:1 connection. Cheap. Not transitive (peering A↔B and B↔C doesn't make A↔C).
- **Transit Gateway** — hub-and-spoke. Connect many VPCs through one TGW. More expensive but scales.

For multi-account architectures, TGW or AWS PrivateLink-based networking is the modern default.

## Security groups and NACLs

Two layers of firewall.

### Security groups

Stateful firewall at the **instance / ENI** level. Allow rules only (no deny).

```yaml
# Example: ALB security group
ingress:
  - port: 443, source: 0.0.0.0/0  # HTTPS from anywhere
  - port: 80,  source: 0.0.0.0/0  # HTTP (redirect to HTTPS)

# Example: app security group
ingress:
  - port: 8080, source: alb-sg     # only from ALB

# Example: database security group
ingress:
  - port: 5432, source: app-sg     # only from app
```

Common pattern: chain SGs by reference (ALB → app → DB). No CIDR ranges except at the edge.

### NACLs (Network ACLs)

Stateless firewall at the **subnet** level. Allow and deny rules. Evaluated in order.

Most production use leaves NACLs at default-allow and relies on security groups. NACLs are for edge cases (block a specific IP range, defense in depth).

## Load balancing — ALB and NLB

AWS offers three load balancers; you'll use the first two.

### ALB (Application Load Balancer)

L7 (HTTP/HTTPS, gRPC, WebSocket). Routes by host, path, headers. Integrates with WAF, ACM (certs), Cognito.

```yaml
listeners:
  - port: 443
    protocol: HTTPS
    certificate: arn:aws:acm:...
    rules:
      - condition: host=api.example.com
        action: forward → api-target-group
      - condition: host=web.example.com
        action: forward → web-target-group
      - default: forward → default-tg
```

Target group = group of EC2 instances, ECS tasks, IPs, or Lambda functions. Health-checked.

**Cost:** $0.0225/hr + LCU charges (~$0.008/LCU/hr). One ALB serves many services via host/path routing.

Use for: HTTP/HTTPS apps. The default LB.

### NLB (Network Load Balancer)

L4 (TCP, UDP, TLS). Ultra-low latency, millions of QPS, static IPs.

Use for: non-HTTP protocols, ultra-high performance, applications needing static IPs.

### CLB (Classic Load Balancer)

Legacy. Don't use for new work.

### Target groups

The interesting layer. A target group:

- Lists targets (instance IDs, IPs, Lambda functions).
- Health-checks them.
- Has its own port and protocol.

Multiple ALB rules can route to the same target group. One target group can serve multiple ALBs.

## Route 53 — DNS

AWS's managed DNS. Authoritative for your domains.

### Hosted zones

- **Public** — visible to the internet.
- **Private** — visible only to specific VPCs.

A public zone for `example.com` lets you create records:

- **A** — IPv4 address.
- **AAAA** — IPv6.
- **CNAME** — alias to another domain.
- **Alias** (Route 53-specific) — like CNAME but works at zone apex and is free.
- **MX** — mail.
- **TXT** — verification, SPF, DKIM.
- **NS** — delegation.

### Routing policies

- **Simple** — one answer.
- **Weighted** — split traffic by weight (canary, A/B).
- **Latency-based** — route to lowest-latency region.
- **Geolocation** — route by user country.
- **Failover** — primary + secondary; health-check-driven.
- **Multivalue** — multiple healthy answers.

For a multi-region active-active setup: latency-based + health checks.

### Health checks

Route 53 health-checks endpoints; failed records are pulled. Combine with weighted/multivalue for resilient setups.

### Domain registration

Route 53 is also a registrar. Registering through Route 53 is convenient (one less account); but transferring is fine.

## CloudFront — CDN

AWS's CDN. ~400 edge locations.

### What CloudFront does

```
   User in Tokyo  ──▶  Edge POP in Tokyo  ──▶  Origin (S3 bucket in us-east-1)
                       cached for X seconds         (only on cache miss)
```

- Caches at the edge.
- TLS termination at the edge.
- HTTP/2 and HTTP/3.
- Custom domains + ACM certs.
- DDoS protection (Shield Standard included).
- WAF integration.
- Lambda@Edge or CloudFront Functions for edge logic.

### Distributions

A CloudFront distribution is a config: origin(s), behaviors (which path → which origin), cache policies, security.

```yaml
origins:
  - id: s3-static
    domainName: my-bucket.s3.us-east-1.amazonaws.com
    s3OriginConfig: { originAccessControl: ... }
  - id: alb-api
    domainName: alb-123.us-east-1.elb.amazonaws.com
    customOriginConfig: { httpPort: 80, protocolPolicy: http-only }

behaviors:
  - pathPattern: /api/*
    targetOriginId: alb-api
    cachePolicy: CachingDisabled
  - default
    targetOriginId: s3-static
    cachePolicy: CachingOptimized
```

Static content cached aggressively; API not cached.

### Origin Access Control (OAC)

Make S3 bucket private; CloudFront authenticates to it via OAC. Users can only reach the bucket through CloudFront.

**This is the production setup for S3-hosted static sites.** Old "Origin Access Identity" (OAI) is legacy; use OAC.

### Cost

- **$0.085/GB out to internet** (US/EU) — cheaper than direct S3/EC2 egress.
- **$0.0075 / 10k HTTPS requests**.
- Free tier: 1 TB/month + 10M HTTPS requests/month.

For public-facing sites, **always put CloudFront in front of S3 and ALBs** — cost-wise and performance-wise. The free tier covers most small sites.

### Cache invalidation

```bash
aws cloudfront create-invalidation \
  --distribution-id E1234 \
  --paths "/*"
```

$0.005 per invalidation path after the first 1,000/month. Cheap; use after deploys.

Better: **version your asset URLs** (hash in the filename). New file = new URL = new cache entry; no invalidation needed.

## A complete network diagram

```
                       ┌────────────┐
                       │   User     │
                       └─────┬──────┘
                             │
                       Route 53 (DNS)
                             │
                             ▼
                       CloudFront (CDN)
                             │
                             ▼
                       Web ACL (WAF)
                             │
        ┌────────────────────┼────────────────────┐
        │                                         │
        ▼                                         ▼
   ALB (public)                                S3 (private via OAC)
   ┌─────────────────────────┐                static assets
   │  port 443 → app TG      │
   └──────┬──────────────────┘
          │
          │   VPC: 10.0.0.0/16
          ▼
   ┌───────────────────────────────────────────────┐
   │  Public subnets (3 AZs)                       │
   │    - ALB ENIs                                 │
   │    - NAT Gateway (per AZ)                     │
   └───────────────────────────────────────────────┘
   ┌───────────────────────────────────────────────┐
   │  Private subnets (3 AZs)                      │
   │    - ECS / EKS / EC2 app instances            │
   │    - egress via NAT Gateway                   │
   └───────────────────────────────────────────────┘
   ┌───────────────────────────────────────────────┐
   │  Private DB subnets (3 AZs)                   │
   │    - RDS (Multi-AZ)                           │
   │    - ElastiCache                              │
   └───────────────────────────────────────────────┘
```

This is the textbook setup. Most production AWS networks look essentially like this.

## VPC endpoints — save on egress

```
   EC2 in private subnet ──VPC endpoint──▶ S3
                          (free)
                          
   vs. without endpoint:
   
   EC2 ──▶ NAT Gateway ──▶ Internet ──▶ S3
                          (paid)
```

Gateway endpoints for S3 and DynamoDB are free; interface endpoints (for SQS, ECR, Secrets Manager, etc) cost ~$0.01/hour but save NAT data charges.

For any AWS service called frequently from private subnets, set up a VPC endpoint.

## IPv6

AWS supports dual-stack VPCs since 2020+. For new networks consider dual-stack (`/56` IPv6 CIDR), especially if you have egress-heavy workloads or hit free-tier limits on IPv4 elastic IPs.

## Common pitfalls

- **Default VPC for production.** Build your own.
- **One subnet per AZ.** Public/private/DB tiers should be separate subnets.
- **0.0.0.0/0 on database SG.** Lateral compromise becomes catastrophic.
- **No private subnets.** Everything in public = everything on the internet.
- **One NAT Gateway for all AZs.** Single point of failure + cross-AZ data charges. Run one per AZ.
- **No VPC endpoints.** NAT data charges dominate the bill.
- **Missing CloudFront for public content.** 10x the egress cost.
- **CNAME at the apex (`example.com`).** Use Route 53 Alias.

## Summary

| Component | Job |
|---|---|
| **VPC** | Your private network in AWS. |
| **Subnets** | Per-AZ slices; public or private. |
| **IGW** | Internet door for public subnets. |
| **NAT GW** | Outbound internet for private subnets. |
| **VPC endpoint** | Private path to AWS services. |
| **Security group** | Stateful firewall, allow-only, instance-level. |
| **NACL** | Stateless firewall, subnet-level. |
| **ALB** | L7, HTTPS, host/path routing. Default LB. |
| **NLB** | L4, ultra-low latency, static IPs. |
| **Route 53** | DNS + health-checked routing. |
| **CloudFront** | CDN, TLS at edge, DDoS protection. |

Next: [4.6 Identity and Access Management (IAM)](./06-iam.md).
