# 8.3 — Security on the Cloud: Defense in Depth

> **Defense in depth** means multiple layers of security, so a single failure doesn't expose everything. For cloud infrastructure: network → identity → application → data, with audit and detection threaded through. This chapter is the layered model and the practices that lift each layer.

## The threat model

What you're defending against:

- **External attackers** scanning, exploiting public services.
- **Compromised credentials** (phished, leaked).
- **Compromised dependencies** (poisoned npm package, malicious container image).
- **Insider threats** (intentional or accidental).
- **Lateral movement** (one foothold expanding).
- **Data exfiltration** (steal data and leave).
- **Ransomware / destruction** (encrypt or delete data).

A good architecture makes each of these expensive or detectable.

## The layered model

```
   ┌────────────────────────────────────────────────────┐
   │  Edge: WAF, DDoS protection, CDN                   │
   ├────────────────────────────────────────────────────┤
   │  Network: VPC, subnets, security groups, NACLs     │
   ├────────────────────────────────────────────────────┤
   │  Identity: IAM, MFA, SSO, least privilege          │
   ├────────────────────────────────────────────────────┤
   │  Workload: container hygiene, secrets, dependencies │
   ├────────────────────────────────────────────────────┤
   │  Data: encryption at rest, in transit, KMS         │
   ├────────────────────────────────────────────────────┤
   │  Audit: CloudTrail, GuardDuty, SIEM                │
   └────────────────────────────────────────────────────┘
```

Each layer should be independently sufficient — defense in depth means assume the layer above failed.

## Edge

The internet hits here first.

### CDN / WAF

- **CloudFront / Cloudflare** absorbs DDoS (volumetric attacks).
- **AWS WAF / Cloudflare WAF** filters L7 attacks (SQL injection, XSS, geo-block, bot detection).
- **AWS Shield Standard** is included free with CloudFront. **Shield Advanced** ($3k/month) for serious targets.

Set common WAF rules:

- AWS Managed Rules — common attacks.
- Rate limiting per IP.
- Country block (if you only serve specific regions).
- Bot detection (real bot traffic is significant for most sites).

### Bot management

Aggressive bot scraping = real cost. Cloudflare Bot Management or AWS WAF Bot Control help. Combined with rate limiting + invisible captcha.

## Network

### VPC structure

```
   VPC: 10.0.0.0/16
   ├── Public subnets:  ALBs, NAT Gateways
   ├── App subnets:     application servers (private)
   └── DB subnets:      databases (private; no internet route)
```

Tiers in separate subnets; route tables prevent crossing where unwanted.

### Security groups (SGs)

The instance-level firewall:

```
   ALB SG:    inbound 443 from 0.0.0.0/0
   App SG:    inbound 8080 from ALB SG
   DB SG:     inbound 5432 from App SG
```

Chain by reference; never by IP range except at the edge. NACLs (subnet-level, stateless) are usually defaults; tune for defense in depth.

### NetworkPolicies (K8s)

Default-deny in every namespace; explicit allowlists. See chapter 3.9.

### Service mesh / mTLS

For pod-to-pod TLS in K8s: Istio, Linkerd, Cilium. Adds operational complexity; justified for zero-trust environments or compliance.

### Private connectivity to AWS services

- **VPC endpoints** for S3, DynamoDB, SQS — traffic doesn't go through the internet.
- **PrivateLink** for service-to-service across VPCs / accounts.

This prevents data exfiltration via AWS APIs even from a compromised instance.

## Identity

Chapter 4.6 covered IAM. Key practices:

- **No long-lived access keys.** SSO + role assumption.
- **MFA mandatory** for humans.
- **Workload identity** (IRSA / Workload Identity) for services.
- **Least privilege** — narrow Actions and Resources.
- **Permissions boundaries** — cap what anyone can grant themselves.
- **Service Control Policies** at the org level — guardrails.
- **Cross-account roles** — for centralized audit / security.

### Break-glass procedure

Define a process for emergency access:

1. Specific "break-glass" role; not normally usable.
2. Requires MFA + multiple approvers.
3. All actions logged separately.
4. Auto-revoke after 1 hour.
5. Reviewed weekly.

The wrong answer is "the CTO has root and we use it when needed" — root use must be exceptional.

## Workload security

### Containers

Chapter 2.7 covered. In summary:

- Minimal images, pinned versions, scanned for CVEs, signed.
- Non-root runtime; read-only rootfs; cap-drop.
- No secrets in images; mount via secret manager.
- Resource limits to prevent host exhaustion.

### Code

- **SAST** (CodeQL, Semgrep) — find vulnerable code patterns.
- **DAST** — runtime testing.
- **Dependency scanning** — Snyk / Dependabot / Renovate.
- **Secret scanning** — gitleaks / GitHub secret scanning. Block PRs that leak secrets.

### Supply chain

- Image signing (Sigstore / cosign).
- SBOMs (Software Bill of Materials) for every release.
- SLSA-aligned provenance.
- Internal mirrors of critical OSS deps.

## Data

### Encryption at rest

Default to encryption at rest:

- **S3** — SSE-S3 default; SSE-KMS for sensitive data.
- **EBS** — encrypted by default in modern accounts.
- **RDS / Aurora** — set at creation; can't change after.
- **DynamoDB** — encrypted by default.
- **ElastiCache** — at-rest + in-transit (both).

For sensitive data: **customer-managed KMS keys (CMKs)**. Lets you:

- Audit access via CloudTrail (every KMS use is logged).
- Restrict access by IAM (separately from the resource).
- Rotate independently.

### Encryption in transit

TLS everywhere. Internal too (mTLS or app-level TLS).

### Tokenization / pseudonymization

For especially sensitive data (PII, payment info): tokenize at ingress. The actual data lives in a vault accessed by few services.

### Data classification

Tag data by sensitivity. Apply controls (KMS, access policies) accordingly.

### Backups

Backups must be encrypted too. And in a separate AWS account ideally (compromise blast radius).

## Audit and detection

You will be compromised at some point. Detection determines whether you find out in minutes or months.

### CloudTrail

Every API call. Enable a multi-region trail; send to S3 in a separate "security" account; immutable Object Lock.

### GuardDuty

ML-based threat detection. Flags anomalies — unusual IAM usage, cryptomining, port scanning. Cheap; enable account-wide.

### Config

Tracks configuration changes; detects drift from policy.

### Security Hub

Aggregates findings from GuardDuty, Config, Inspector, plus third-party tools.

### SIEM

A SIEM (Splunk, Datadog Cloud SIEM, Sumo Logic, Elastic Security) consolidates logs from many sources for centralized alerting and forensic search.

For larger orgs, a SIEM is essential. For smaller, the AWS-native combo is workable.

### Logging hygiene

- CloudTrail in a separate, locked-down account.
- VPC Flow Logs (for forensics).
- ALB / WAF access logs.
- Application logs (with no PII or secrets).
- DB audit logs (RDS supports).

## Specific common attack defenses

### Account takeover

- **MFA mandatory.** No exceptions.
- **Phishing-resistant MFA** for admins (hardware keys, not SMS).
- **Anomaly detection** on logins.

### Lateral movement

- **NetworkPolicy / SG segmentation.**
- **No shared credentials across environments.**
- **Smaller blast radius per IAM role.**

### Exfiltration

- **VPC endpoints** for AWS service access (so traffic doesn't go through NAT to the internet).
- **DLP** at the network egress.
- **Egress allowlists** at NAT or via egress firewall.

### Ransomware

- **S3 versioning + MFA Delete + Object Lock** — data immutable.
- **Cross-account backups** — separate account hold.
- **Disaster recovery plan** that doesn't depend on prod credentials.

### Insider error / mass delete

- **MFA for delete operations** via IAM condition.
- **Lifecycle policies** instead of manual deletion.
- **Versioning + soft delete** on S3 / databases.

## Compliance frameworks

If you have to comply with one of these, security choices are partly determined:

- **SOC 2** — most common for SaaS. Annual audit; controls per Trust Service Criteria.
- **HIPAA** — US healthcare data. AWS / GCP / Azure have HIPAA BAAs and "eligible services."
- **PCI DSS** — payment cards. Strict scoping; consider outsourcing to a tokenization vendor (Stripe).
- **GDPR** — EU personal data. Data residency, right to erasure.
- **ISO 27001** — general infosec management standard.

All three big clouds have compliance attestations covering most frameworks. The work is using them correctly.

## The "least privilege" routine

For a new IAM role / NetworkPolicy / firewall rule:

1. Start with **deny all.**
2. Find one thing that's broken.
3. Grant the minimum to fix it.
4. Repeat.

The opposite — start with `*:*` and try to narrow — doesn't work in practice. Always start narrow.

## What about Zero Trust?

The "zero trust" buzzword: don't trust anything based on network location; verify every request.

Concretely:

- Every service call authenticated (mTLS or signed tokens).
- Every resource access authorized (IAM, RBAC).
- Network position doesn't grant access (VPN ≠ trusted).

The cloud-native version of this is already what mature setups do — IAM + IRSA + mTLS via service mesh. Zero Trust is a marketing wrapper around well-understood practices.

## Common pitfalls

- **One AWS account.** Compromise = total loss.
- **Wide IAM roles "for convenience."** Eventual abuse.
- **No CloudTrail.** Can't investigate.
- **Secrets in env vars in repos.** Get scanned and exploited fast.
- **Public S3 buckets.** Frequent leak cause.
- **No MFA on root.** First thing to fix.
- **Backups in same account.** Won't help during compromise.
- **Trust the network.** It's not 1995.
- **Security review at the end.** Should be early and continuous.

## The minimum viable security baseline

For any production AWS deployment, day-one:

- [ ] CloudTrail in all regions, sending to a separate logging account.
- [ ] GuardDuty enabled.
- [ ] AWS Organizations + IAM Identity Center (SSO).
- [ ] Block Public Access at the account level (S3).
- [ ] Encryption at rest enabled for all storage.
- [ ] MFA mandatory; root locked.
- [ ] No long-lived access keys.
- [ ] Default-deny security groups; allowlists.
- [ ] Private subnets for app + DB tiers.
- [ ] WAF in front of public ALBs.
- [ ] Secrets in Secrets Manager (not env / Git).
- [ ] Tags on every resource for accountability.
- [ ] Monthly access review.

This is a few days of work. Skip it and you'll inherit pain.

## Summary

| Layer | Lever |
|---|---|
| Edge | CDN, WAF, DDoS protection |
| Network | VPC, SGs, NACLs, NetworkPolicy |
| Identity | IAM, MFA, SSO, least privilege |
| Workload | Container hygiene, deps scan, signing |
| Data | Encryption at rest + transit, KMS |
| Audit | CloudTrail, GuardDuty, SIEM |
| Process | Review quarterly, game day annually |

Each layer should be sufficient on its own. Then layer them.

Next: [8.4 Cost Optimization](./04-cost-optimization.md).
