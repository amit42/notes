# 4.3 — Storage: S3, EBS, EFS, Glacier

> Three primitives — object (S3), block (EBS), file (EFS) — plus archival tiers (Glacier). Pick by access pattern, not by familiarity. S3 is the workhorse; EBS is for VM disks; EFS is rarely the right answer for new apps.

## S3 — Simple Storage Service

The defining AWS service. An infinitely scalable object store. Eleven nines of durability. The single most important AWS service to master.

### Mental model

```
   ┌──────────────────────────────────────────────┐
   │  Bucket: my-app-data    (globally unique)    │
   │                                              │
   │  Keys (look like paths but are flat strings):│
   │    users/123/avatar.jpg                      │
   │    users/123/cover.jpg                       │
   │    backups/2026/05/db.sql.gz                 │
   │    reports/daily/2026-05-25.pdf              │
   │                                              │
   │  Each key → an object (blob + metadata)      │
   └──────────────────────────────────────────────┘
```

Buckets are global; bucket names must be unique across all of AWS. Inside, keys are flat strings (no real directories, just prefixes).

### Storage classes

Choose the right tier or set a lifecycle policy to move automatically.

| Class | Use | Cost per GB-mo (us-east-1, rough) |
|---|---|---|
| **S3 Standard** | Hot data, frequent access | $0.023 |
| **S3 Intelligent-Tiering** | Unknown access patterns; auto-tiers | $0.023 + tiny fee |
| **S3 Standard-IA** | Infrequent access (>30 days between) | $0.0125 + retrieval fee |
| **S3 One Zone-IA** | Reproducible IA data in one AZ | $0.01 |
| **S3 Glacier Instant Retrieval** | Quarterly access, ms retrieval | $0.004 |
| **S3 Glacier Flexible Retrieval** | Minutes-hours retrieval | $0.0036 |
| **S3 Glacier Deep Archive** | 12-hour retrieval; archive | $0.00099 |

Practical lifecycle policy:

```
   Day 0:    Standard
   Day 30:   IA
   Day 90:   Glacier Instant
   Day 365:  Glacier Deep Archive (long-term retention)
```

For logs and backups, this is huge — going from Standard ($0.023) to Deep Archive ($0.001) is a 23x cost reduction.

### Pricing axes

1. **Storage** — $/GB-month. Cheap.
2. **Requests** — $0.005 / 1k PUTs, $0.0004 / 1k GETs (Standard).
3. **Data transfer out** — $0.09 / GB to internet. **This is the trap.**
4. **Cross-region replication** — egress on the source bucket.

For high egress, **always put CloudFront in front of public buckets** — much cheaper egress, plus caching.

### Buckets vs prefixes

A single bucket scales horizontally — millions of requests per second. The old advice to "randomize key prefixes" is obsolete; S3 auto-partitions.

Pattern:

- **One bucket per logical use case** (user-uploads, internal-backups, logs, ...).
- **Prefixes for organization** (`uploads/2026/05/25/...`).
- Some teams: bucket per environment (`my-app-prod-uploads` vs `my-app-staging-uploads`).

### Permissions

S3 permissions are a notorious source of leaks. Three layers:

- **Bucket policy** — JSON attached to the bucket.
- **Object ACLs** — per-object (legacy; disable via Bucket Owner Enforced).
- **IAM policies** — attached to users/roles, granting S3 actions.

Combine to either Allow or Deny; explicit Deny wins.

**Block public access at the account level:**

```bash
   aws s3control put-public-access-block \
     --account-id 1234567890 \
     --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

This prevents *anyone* in the account from accidentally creating public buckets. The biggest cloud data leaks in history were open S3 buckets.

For genuinely public content (e.g., a website), use **CloudFront with an Origin Access Identity / Origin Access Control** — bucket stays private; CloudFront fetches and serves.

### Encryption

- **SSE-S3 (default since 2023):** AWS manages keys. Free.
- **SSE-KMS:** KMS-managed keys, fine-grained policies. Small per-request cost.
- **SSE-C:** customer-supplied keys (rare).
- **Client-side encryption:** encrypt before upload.

Default to SSE-KMS for sensitive data with a customer-managed KMS key (CMK). Audit access via CloudTrail.

### Versioning

```bash
aws s3api put-bucket-versioning --bucket my-bucket \
  --versioning-configuration Status=Enabled
```

Each object update creates a new version; old versions retained. Combined with MFA Delete for "you can't accidentally lose data."

Use for: production buckets, anything irreplaceable. Cost: pay for old versions until lifecycle expires them.

### Cross-region replication (CRR)

```yaml
ReplicationConfiguration:
  Role: arn:aws:iam::...:role/replication-role
  Rules:
  - Status: Enabled
    Destination:
      Bucket: arn:aws:s3:::my-bucket-replica
      StorageClass: STANDARD_IA
```

Async copy to another region. For DR and global low-latency reads.

Cost: 2x storage + egress on first copy. Not free.

### Static website hosting

S3 + CloudFront is **the** static site setup.

```
   user ──▶ CloudFront ──▶ S3 (private bucket via OAC)
            (caching, TLS, custom domain)
```

For a SPA, static site, JS/CSS/image assets — this is unbeatable.

### Common pitfalls

- **Public buckets by accident.** Block Public Access at the account level.
- **Egress costs blowing up.** CDN + caching essential.
- **Forgetting lifecycle policies.** Tons of cold data on Standard pricing.
- **No versioning on critical data.** A bad `rm` is unrecoverable.
- **Using S3 as a database.** Single-object atomic, but no multi-object transactions or query.

## EBS — Elastic Block Store

Network-attached block storage for EC2 instances.

### Volume types

| Type | When | Notes |
|---|---|---|
| **gp3** | Default | 3,000 IOPS / 125 MB/s baseline; scalable to 16k IOPS, 1 GB/s. Replaces gp2. |
| **io2** | Database-grade | Up to 256k IOPS; 99.999% durability; multi-attach available. |
| **st1** | Throughput HDD | Big sequential workloads. Cheap per GB but slow random. |
| **sc1** | Cold HDD | Rarely accessed. |

**Default: gp3.** It's almost always the right choice — same baseline IOPS as gp2's "3 IOPS per GB," but cheaper and scalable independently.

### Pricing

- gp3: $0.08/GB-month + $0.005/provisioned IOPS-month over 3,000 + $0.04/MB/s over 125.
- Snapshots: incremental, stored in S3; $0.05/GB-month.

EBS feels expensive vs S3 ($0.023/GB) because it's actually attached storage with sub-ms latency, not object storage.

### Snapshots

```bash
aws ec2 create-snapshot --volume-id vol-0abc...
```

Point-in-time, incremental, stored in S3 internally. Use for:

- Backups before risky operations.
- Cloning environments (snapshot → new volume).
- Cross-region copy for DR.

Automate via **Data Lifecycle Manager (DLM)** — schedule + retention.

### Volume + instance constraints

- EBS lives in one AZ; attaches to EC2 in the same AZ.
- Most types are single-attach. io2 supports multi-attach (rare; for shared FS clusters).
- Encrypted by default in modern accounts (configure at account level).

### Common pitfalls

- **gp2 still default in old setups.** Migrate to gp3 — cheaper for the same performance.
- **Snapshot sprawl.** Cleanup policy missing → terabytes of old snapshots.
- **Volume orphans.** EC2 terminated, volume kept by `DeleteOnTermination=false`. Pay forever for nothing.
- **No backup of root EBS.** Lose the instance → lose its data.

## EFS — Elastic File System

A managed NFS. Multiple EC2 instances (or Fargate / Lambda) mount the same file system.

### When EFS is right

- Legacy apps that need a shared POSIX filesystem.
- Container workloads needing a shared volume (e.g., `/var/www/uploads`).
- Build farms / CI workspaces.
- ML training shared datasets.

### When EFS is wrong

- High-IOPS databases (much slower than EBS).
- Pure object storage — S3 is cheaper and faster for blobs.
- New cloud-native apps — usually a sign of legacy assumptions.

### Performance modes

- **General Purpose** (default): lower latency.
- **Max I/O**: higher concurrency, higher latency.

### Throughput modes

- **Bursting** (default): scales with size + bursts.
- **Provisioned**: pay for guaranteed throughput.
- **Elastic** (2023+): pay-per-use throughput. Often the best choice now.

### Storage classes

- **EFS Standard** — frequent access.
- **EFS Infrequent Access (IA)** — auto-tier old files; cheaper.

### Cost

EFS Standard is $0.30/GB-month — 13x S3 Standard. Use sparingly.

## FSx — managed file systems

For specific filesystem types:

- **FSx for Windows File Server** — SMB protocol, AD integration.
- **FSx for Lustre** — HPC, ML training. Cheap petabyte-scale.
- **FSx for NetApp ONTAP** — enterprise NetApp features.
- **FSx for OpenZFS** — ZFS in the cloud.

Niche; use only if you specifically need those features.

## Glacier — archival

(Now sub-tiers of S3, not a separate service.)

- **S3 Glacier Instant Retrieval** — ms latency, $0.004/GB-mo.
- **S3 Glacier Flexible Retrieval** — minutes-hours, $0.0036/GB-mo.
- **S3 Glacier Deep Archive** — 12-hour retrieval, $0.001/GB-mo.

For long-term retention (logs, compliance, backups). Combined with S3 lifecycle, you tier automatically.

**Retrieval costs.** Retrieving a TB from Deep Archive is meaningful ($20+). Use only for data you truly rarely access.

## Snowball / Snowmobile / Storage Gateway

For getting massive data in/out of AWS:

- **Snowball / Snowcone** — physical device shipped to you; load data; ship back.
- **Snowmobile** — literal truck for exabyte transfers.
- **Storage Gateway** — on-prem appliance bridging local file/block storage to AWS S3/Glacier.

Niche but useful for migrations and edge sites.

## Picking storage — a decision tree

```
   Blob (image, video, document, log, backup)?
      └─▶ S3 (with appropriate storage class)

   VM disk (OS, DB)?
      └─▶ EBS (gp3 default; io2 for high-IOPS DB)

   Shared POSIX FS across multiple instances?
      └─▶ EFS (or FSx for specialty)

   Long-term archival?
      └─▶ S3 + lifecycle to Glacier

   Structured records?
      └─▶ Not storage. A database (next chapter).
```

90% of the time the answer is S3.

## Common pitfalls

- **EBS volume orphans.** Run a cleanup periodically.
- **S3 buckets without lifecycle.** Years of logs on Standard pricing.
- **EFS for greenfield apps.** Almost always S3 or a DB instead.
- **Cross-region replication without cost analysis.** Egress + 2x storage adds up.
- **No backups for EBS-backed databases.** Snapshots are not automatic.
- **Versioning enabled without lifecycle for old versions.** Old versions pile up.

## Summary

| Service | Latency | Cost (GB-mo) | Use |
|---|---|---|---|
| **S3 Standard** | ~50ms | $0.023 | Blobs, default |
| **S3 Glacier Deep Archive** | 12 hours | $0.001 | Long-term archive |
| **EBS gp3** | sub-ms | $0.08 | VM disks |
| **EBS io2** | sub-ms | $0.125 + IOPS | High-IOPS DBs |
| **EFS Standard** | ~ms | $0.30 | Shared POSIX |
| **FSx** | varies | varies | Specialty FS |

Next: [4.4 Databases — RDS, Aurora, DynamoDB, ElastiCache](./04-databases.md).
