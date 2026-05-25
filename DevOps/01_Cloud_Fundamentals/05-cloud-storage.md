# 1.5 — Storage on the Cloud: Object, Block, File

> Three storage primitives, three completely different use cases. Pick the wrong one and you'll pay 10x more and get terrible performance. Pick the right one and you barely think about storage again.

## The three primitives

| Type | Mental model | Access | Examples | What it's for |
|---|---|---|---|---|
| **Object** | A massive key-value store of files | HTTP API | S3, GCS, Azure Blob | Blobs: images, videos, backups, logs, static sites, data lake |
| **Block** | A raw disk you attach to a VM | Block device | EBS, GCE PD, Azure Disk | OS disks, databases, anything you'd put on a hard drive |
| **File** | A network file system (NFS) | POSIX FS | EFS, FSx, Filestore, Azure Files | Shared file system for multiple VMs |

The right choice is almost always object storage. Block when you need a disk for a VM. File only when you genuinely need shared POSIX semantics.

## Object storage (S3 and friends)

**The mental model:** an enormous distributed hash table of (key → blob). You PUT a blob with a key, you GET it back later. No directories (just key prefixes that look like paths). No partial writes. Massive scale and durability — S3 claims 11 nines of durability.

```
   ┌──────────────────────────────────────────────────────────┐
   │  Bucket: my-app-photos                                   │
   │                                                          │
   │  users/123/avatar.jpg     ──▶ [binary blob]              │
   │  users/123/cover.jpg      ──▶ [binary blob]              │
   │  users/456/avatar.jpg     ──▶ [binary blob]              │
   │  backups/2026/05/db.sql   ──▶ [binary blob]              │
   │  reports/2026/q1.pdf      ──▶ [binary blob]              │
   └──────────────────────────────────────────────────────────┘
```

### What it's good for

- **User-uploaded content** — images, videos, documents.
- **Static website assets** — JS bundles, CSS, fonts.
- **Logs** — structured logs from many apps, queried later.
- **Backups** — DB dumps, EBS snapshots.
- **Data lake** — petabytes of raw data for analytics.
- **Software artifacts** — Docker images (through ECR which is S3-backed), package archives.

### What it's bad for

- **Anything that needs partial updates.** Object storage is write-whole-object. To change one byte you rewrite the whole object.
- **Low-latency random access.** A single GET is 50-100ms (vs ~1ms for a fast database).
- **Filesystem semantics.** You can't `seek()` into the middle of a 1 GB file and modify 100 bytes.
- **Transactional consistency across multiple objects.** Each object is atomic; multi-object atomic operations don't exist.

### Pricing model

S3 (and equivalents) charges on three axes:

1. **Storage per GB-month** — cheap, ~$0.023/GB for S3 Standard.
2. **Requests** — $0.005 per 1,000 PUTs, $0.0004 per 1,000 GETs (S3 Standard).
3. **Egress** — $0.09/GB out to the internet, much cheaper to same region.

That third one is the trap. A bucket serving 1 PB of egress per month is ~$90,000. CDN in front saves you 90% of that.

### Storage classes

S3 has tiers — "less accessed → cheaper storage, slower retrieval":

| Class | Use case | Cost (relative) |
|---|---|---|
| S3 Standard | Hot data, frequent access | 1x |
| S3 Intelligent-Tiering | Mixed access patterns | ~1x (auto-moves) |
| S3 Standard-IA | Infrequent access | ~0.5x storage, retrieval fees |
| S3 Glacier Instant | Archive, instant retrieval | ~0.2x |
| S3 Glacier Flexible | Archive, minutes-hours retrieval | ~0.1x |
| S3 Glacier Deep Archive | Long-term archive, 12-hour retrieval | ~0.04x |

Lifecycle policies move objects between tiers automatically. Set them up on day one.

## Block storage (EBS and friends)

**The mental model:** a raw, networked hard drive. You attach it to a VM; the OS sees it as `/dev/xvdf` or similar; you format it (ext4, xfs) and mount it. From the VM's perspective, it's indistinguishable from a physical disk except you can't pull it out.

```
   ┌──────────────┐         ┌──────────────────┐
   │  EC2 instance │──────▶ │  EBS volume      │
   │  /dev/xvdf    │ iSCSI- │  100 GB, gp3     │
   │  mounted at   │ ish    │  3000 IOPS       │
   │  /data        │        │  125 MB/s        │
   └──────────────┘         └──────────────────┘
```

### What it's good for

- **OS root disks** (always have one — that's where Linux boots from).
- **Database storage** — Postgres, MySQL, MongoDB data files.
- **Filesystem caches** — temp files, build artifacts.
- **Anything POSIX from a single VM.**

### What it's bad for

- **Sharing between VMs.** EBS volumes attach to exactly one EC2 instance at a time (with rare multi-attach exceptions). For shared storage use EFS or S3.
- **Massive throughput.** Block storage tops out per volume; for many-GB/s aggregate you need many volumes or a different storage system.
- **Cheap archival.** Block is the most expensive per-GB.

### EBS volume types (AWS)

| Type | What | When |
|---|---|---|
| **gp3** (general purpose) | Default. 3,000 IOPS / 125 MB/s baseline, scalable | Most workloads. Replace gp2 with gp3. |
| **io2** | Provisioned IOPS, 99.999% durability | High-I/O databases. |
| **st1** | Throughput-optimized HDD | Big sequential workloads (logs, ETL). |
| **sc1** | Cold HDD | Rarely accessed, throughput-bound. |

A practical default: gp3 with 3 IOPS per GB and adequate throughput.

### EBS snapshots

Block-level point-in-time copy to S3 (internally). Cheap, incremental, fast to take, slower to restore. Use for backups; combine with lifecycle policies.

## File storage (EFS and friends)

**The mental model:** an NFS server you don't have to run. Multiple VMs mount the same file system; standard POSIX semantics; size grows automatically.

```
   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
   │  EC2 inst.   │  │  EC2 inst.   │  │  EC2 inst.   │
   │  mount /efs  │  │  mount /efs  │  │  mount /efs  │
   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                  ┌─────────▼─────────┐
                  │      EFS          │
                  │  shared NFS-style │
                  │  file system      │
                  └───────────────────┘
```

### What it's good for

- **Legacy apps that need shared POSIX FS** (PHP apps writing to `/var/www/uploads`).
- **Container workloads needing a shared volume** across pods.
- **Build farms** sharing a workspace.
- **Home directories** for an internal cluster.

### What it's bad for

- **High-IOPS databases.** EFS latency (~ms) is worse than EBS (~µs - ms).
- **Massive throughput at low cost.** S3 is cheaper at scale.
- **New cloud-native apps.** Usually a sign of legacy assumptions; use S3 or a managed DB.

### EFS modes

- **Standard** vs **Infrequent Access** — like S3 storage classes.
- **General Purpose** vs **Max I/O** — performance modes.
- **Bursting** vs **Provisioned** throughput — pricing.

For most use cases: General Purpose + Standard + Bursting.

## Picking the right storage

A practical decision tree:

```
   1. Is it a blob (image, video, document, log, backup)?
        ──▶ Object (S3)

   2. Does a single VM need a disk (OS, DB)?
        ──▶ Block (EBS gp3)

   3. Do multiple VMs need to share files with POSIX semantics?
        ──▶ File (EFS)

   4. Is it a structured record (row of a table)?
        ──▶ Not storage at all — a database (next chapter).
```

90% of the time, the answer is S3.

## Cross-cutting: durability vs availability

Two related but distinct properties:

- **Durability.** How likely are you to *lose* the data? S3 claims 11 nines (99.999999999%). Probability of losing an object per year is microscopic.
- **Availability.** How likely is the storage *reachable*? S3 Standard claims 99.99% (52 minutes/year). Storage tiers like Glacier have lower availability — they're meant to be unreachable for hours after a retrieval request.

For backups, durability is what matters. For live websites, availability matters too.

## Common pitfalls

- **EBS volume orphans.** Terminating an EC2 instance leaves the volume by default (or deletes it depending on the `DeleteOnTermination` flag) — orphaned volumes cost real money.
- **Open S3 buckets.** A bucket misconfigured `public` leaks data. The largest cloud-leak events of the last decade have been open S3 buckets. Block Public Access at the account level.
- **Forgotten snapshots.** EBS snapshot cost compounds. Use lifecycle policies.
- **Egress, again.** Object storage is cheap; *reading* it across regions or out to the internet at scale is not.
- **EFS over S3 for greenfield.** EFS is often a legacy carryover. New apps usually want S3.
- **Wrong storage class for cold data.** Keeping multi-year logs in S3 Standard is a waste — Glacier costs 4% as much.

## Summary

| Type | Latency | Cost | Use |
|---|---|---|---|
| **Object (S3)** | ~50ms | $0.023/GB-mo | Blobs, defaults |
| **Block (EBS)** | ~1ms | $0.08/GB-mo (gp3) | VM disks, DB data |
| **File (EFS)** | ~ms | $0.30/GB-mo | Shared POSIX FS |
| **Archive (Glacier)** | minutes-hours | $0.004/GB-mo | Long-term backups |

Next: [1.6 Cost Mental Model and Pricing Gotchas](./06-cost-mental-model.md).
