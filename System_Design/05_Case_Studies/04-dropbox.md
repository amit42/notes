# 5.4 — Dropbox

> Cloud file storage with multi-device sync. The interesting bits aren't storage — that's "put bytes in S3" — they're **chunking**, **deduplication**, **sync protocol**, and **conflict resolution**. The pattern recurs in any cross-device collaboration system.

## Requirements

**Functional**:
- Upload, download, sync files across devices.
- Share files with other users.
- Offline edits sync when reconnected.
- Versioning (rollback to previous versions).
- Files up to multi-GB.

**Non-functional**:
- ACID-like guarantees for individual file operations.
- Strong consistency within a user's view (your devices show the same state).
- 100% durability.

## Estimation

- 500 M users, 100 M DAU.
- 3 devices per user average.
- 200 files per user average → 100 B total files.
- Average file: 100 KB → ~10 PB total raw.
- With dedup (40-60% saving in practice) and 3× replication → ~10-15 PB after dedup, ~30-45 PB with replication.
- 1 M active sync connections per minute.

Storage-heavy more than QPS-heavy.

## Architecture overview

```
                                  Sync protocol (long-poll/WebSocket)
                                            ▲
                                            │
[Client App]  ──upload/download chunks──►  ┌──────────────┐
       (Watcher / Chunker / Indexer)       │ Block Servers │ ───► Object Storage (chunks)
                                           └──────────────┘            │
                                                                       │
                                                                    [Cache]
                                            ┌──────────────┐
                                  ──────►   │ Sync Service │ ───► Metadata DB
                                            │ + Msg Queue  │       (chunks, files,
                                            └──────────────┘        versions, users)
```

## The big idea: chunking + dedup

Files are split into **fixed-size chunks** (e.g., 4 MB). Each chunk:

- Has a hash (SHA-256).
- Is stored once in object storage, keyed by its hash.
- Multiple files / users referencing the same chunk share storage.

Why:

- **Resumable uploads**: only re-send the chunks that failed.
- **Bandwidth-efficient updates**: changing one byte of a 1 GB file re-sends one 4 MB chunk, not the whole file.
- **Deduplication**: identical chunks stored once. Two users with the same PDF: one copy on the server.
- **Parallel uploads**: send multiple chunks in parallel.

### Chunk size trade-off

Smaller chunks:
- Better dedup (more chance of shared chunks).
- Better resumability.
- More metadata overhead per file.

Larger chunks:
- Less metadata.
- Lower hash-computation cost.
- Coarser dedup.

4 MB is the typical sweet spot. Some systems use **content-defined chunking** (variable size, boundaries determined by data content via rolling hash) for better dedup of insertions; rsync, restic do this.

### Inline vs post-process dedup

- **Inline (online)**: hash before upload; if hash already exists, skip the upload. Saves bandwidth.
- **Post-process**: upload everything; dedup in background.

Default: inline for client uploads (save bandwidth); post-process for server-side optimisation.

## Data model

```
User:    user_id, name, ...

File:    file_id, user_id, path, size, mtime, latest_version_id

FileVersion: version_id, file_id, parent_version_id, created_at, chunks: [chunk_ids]

Chunk:   chunk_hash (PK), size, storage_url, ref_count

ShareACL: file_id, user_id, permission
```

The metadata DB is queried frequently; the chunks are stored once in object storage.

## Client architecture

The Dropbox client (from the case study) splits into four modules:

1. **Watcher** — monitors the sync folder for changes.
2. **Chunker** — splits files into chunks; computes hashes.
3. **Indexer** — maintains local metadata DB; talks to remote sync service.
4. **Internal metadata DB** — local SQLite of file states.

Workflow when user saves a file:

```
1. Watcher notices change.
2. Chunker splits new content; identifies changed chunks (diff against last sync).
3. Indexer uploads changed chunks (skipping ones whose hash already exists remotely).
4. Indexer updates remote metadata (new version_id, chunk list).
5. Sync service notifies other devices.
```

## Sync protocol

Devices need to know when something changed. Three options:

- **Polling**: every 30 s; wasteful but always works.
- **Long-polling**: client GET that hangs until update; better.
- **WebSocket**: persistent connection for push; best for active sessions; battery-expensive for mobile.

Default for mobile: long-poll while app is foreground; APNs/FCM push when background.

## Conflict resolution

Both client A and B edited the same file while one was offline. Conflict.

Approaches:

1. **Last-write-wins**: take the later edit; the earlier is lost. Not acceptable for collaborative editing.
2. **Conflict copy**: keep both versions as separate files (`document.txt` and `document (Conflict 2026-05-25 from A).txt`). What Dropbox does.
3. **Auto-merge**: for structured formats (text), attempt a merge. Hard in the general case.

Dropbox's "conflict copy" is the pragmatic answer: never silently lose user data; let the user reconcile.

## Versioning

Every change creates a new version row:

```
FileVersion:
  v1: chunks [a, b, c]
  v2: chunks [a, b, c, d]  (appended d)
  v3: chunks [a, e, c, d]  (replaced b with e)
```

To restore v2, just point file.latest_version_id to v2.

Old chunks (b) are retained until no version references them; then GC'd.

For storage:
- Keep all versions for N days (e.g., 30) by default.
- Premium tiers extend retention.

## Sharding the metadata DB

100 B files of metadata = a few hundred TB of metadata in a DB. Shard.

- Shard by **user_id**: a user's files all on one shard. Reads of "show me my files" go to one shard. Hot users somewhat possible but most users don't generate huge load.
- **Vertical partition** complementary: User tables on one cluster, File tables on another, Chunk tables on a third.

The Chunk table is by far the largest — billions of unique chunk hashes. Shard by chunk_hash.

## Cloud / block storage

The chunks themselves go to:

- **Object storage** (S3, GCS): cheap, durable, scalable. Each chunk is one object keyed by its hash.
- Or a **bespoke block store** for cost optimisation at extreme scale (Dropbox's "Magic Pocket").

Reference counting tracks how many file-versions point to each chunk; GC removes zero-ref chunks.

## Caching

- **Metadata cache**: hot user's file list, recent file versions. Redis.
- **Chunk cache**: small chunks accessed in last day; helps with the "open the file you just edited" path. ~144 GB Redis can hold ~36K chunks (case study figure).

## Message queue

Async work goes through a queue (Kafka, RabbitMQ, SQS):

- **Request queue** (global): client uploads pushed in; sync service picks up; processes; updates metadata.
- **Response queues** (per-device): updates broadcasted to interested devices.

Per-device response queues are necessary because messages are deleted on consumption — each device needs its own copy.

## Failure modes

- **Network drop mid-upload**: chunks are atomic; resume from the last completed chunk.
- **Concurrent edits**: conflict-copy resolution.
- **Storage failure**: 3× replication in object storage; durability is essentially infinite.
- **Metadata DB shard down**: only users on that shard affected; eventual catch-up.
- **Client crash mid-sync**: local state safe in SQLite; resumes on restart.

## Mobile considerations

Mobile clients **sync on demand** rather than continuously:

- Foreground: actively syncs.
- Background: subscribes to APNs/FCM for "you have updates" pings; minimal data transferred.
- WiFi-only setting respected.

## What to deep-dive

Pick one:

- **Chunking & dedup** — content-defined vs fixed; inline vs post-process; ref counting.
- **Sync protocol** — long-poll vs WebSocket vs push notification; offline conflicts.
- **Sharding** — user_id vs chunk_hash; cross-shard queries.
- **Versioning & GC** — when do old chunks get deleted? Tombstoning?
- **Multi-device coherence** — what does "consistent view across devices" mean?

## When this pattern applies

The chunked dedup-sync pattern shows up in:

- Dropbox / Google Drive / OneDrive (verbatim).
- Git (with rolling-hash chunking, "packfiles").
- Backup software (Restic, Borg, Time Machine).
- BitTorrent (chunked, hash-addressable, dedup on the swarm).
- Most CDN origins for large files.

## Common pitfalls

- **Not chunking**: re-uploading a 1 GB file because one byte changed.
- **No dedup**: 1000 users uploading the same PDF = 1000× the storage.
- **Naive conflict resolution**: silent LWW loses user data.
- **Polling for sync**: wasteful on battery and bandwidth.
- **No reference counting**: deleting a file deletes chunks shared by another file.
- **No bounded retention**: storage grows forever as users delete-and-restore.

## Summary

| Decision | Choice |
|---|---|
| File split | 4 MB chunks (fixed or content-defined) |
| Dedup | Inline + post-process; ref-counted |
| Storage | S3 for chunks; SQL/NoSQL for metadata |
| Sync | Long-poll / WebSocket; APNs/FCM for mobile push |
| Conflicts | Conflict-copy (don't auto-merge) |
| Versioning | Per-file version chain; retain N days |
| Sharding | user_id (metadata); chunk_hash (chunks) |
| Mobile | Sync on demand; respect battery / data caps |

Dropbox introduces chunking, dedup, and offline sync — patterns that show up far beyond file storage. The interview gold is in **explaining what the chunker / indexer / sync-service split buys you**, and how conflict resolution avoids data loss.

Next: Facebook Messenger — real-time chat at scale.
