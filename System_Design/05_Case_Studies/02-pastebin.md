# 5.2 — Pastebin

> Users paste arbitrary text and get a short URL pointing to it. Shares much with TinyURL but adds the **metadata + blob storage split** that recurs across photo, video, and file systems. The key system-design idea: small structured data goes in a fast DB; large opaque content goes in object storage.

## Requirements

**Functional**:
- Paste text; receive a URL.
- Access the paste via the URL.
- Optional: custom URL, expiration.
- Size limit: up to 10 MB per paste.

**Non-functional**:
- High reliability — pastes should not be lost.
- Low-latency reads.
- Unguessable URLs.

**Out of scope**: rich text, syntax highlighting (could be client-side), collaboration.

## Estimation

Assumptions: 1 M new pastes/day, 5:1 read:write.

- **Write QPS**: 1M / 86,400 ≈ **12/s**.
- **Read QPS**: 5M / 86,400 ≈ **58/s**.
- **Storage**: ~10 KB average paste × 1M/day × 365 × 10 years ≈ **36 TB**.
- **Plus 1.5× headroom**: ~50 TB.
- **Cache (top 20% reads)**: 0.2 × 5M × 10 KB ≈ **10 GB**.

Much smaller scale than TinyURL — but more storage because the content itself is stored.

## API

```
POST /pastes
  body: { text, custom_url?, expire_date? }
  → { paste_url, paste_key }

GET /pastes/:key
  → paste contents (and metadata)

DELETE /pastes/:key
```

## Data model — the split

This is the key insight:

```
PasteMetadata (small, structured; lives in DB):
  paste_key: VARCHAR(8) PK
  content_url: TEXT  (pointer to blob storage)
  size: INT
  created_at: TIMESTAMP
  expires_at: TIMESTAMP
  creator_id: INT
  views: INT

PasteContent (large, opaque; lives in object storage):
  s3://pastebin-content/{paste_key}.txt
```

**Why the split?**

- The metadata DB is small (~ a few hundred bytes per paste) and benefits from fast key-lookup, indexes, transactions.
- The content blob is large and benefits from cheap, scalable object storage (S3) — durable, accessed-by-URL, free of database overhead.

If you stored 10 MB blobs in your DB, you'd:
- Bloat indexes.
- Slow up the cache (which fills with blob bytes instead of metadata).
- Pay more per GB for DB storage than object storage.

This pattern recurs in Instagram (photos), YouTube (videos), Dropbox (files), Messenger (media attachments).

## High-level architecture

```
[Client] ─► [CDN] ─► [LB] ─► [App Servers]
                                  │
            ┌─────────────────────┼─────────────────────┐
            ▼                     ▼                     ▼
       [Metadata DB]        [Object Storage]       [Redis cache]
        (small rows)            (S3 etc.)             (hot pastes)
            │
        [KGS for keys]
```

## Write flow

```
1. POST /pastes with text.
2. App generates a paste_key (KGS).
3. App uploads text to S3 at s3://pastebin-content/{key}.txt.
4. App writes metadata row to DB.
5. App returns the paste URL.
```

**Order matters**: write to blob storage first, then DB. If step 4 fails, the orphaned blob can be GC'd later. Reverse order would risk a DB row pointing to non-existent content (a 404 to users).

## Read flow

```
1. GET /pastes/:key.
2. App looks up metadata (DB or cache).
3. App returns:
   - Either the content directly (small pastes; ~100 KB).
   - Or a redirect to a signed S3 URL (large pastes); client downloads from S3 directly.
```

For large pastes, **don't proxy** the content through your app servers — let the client download from S3 with a signed URL. Saves bandwidth, reduces app load.

## Database choice

- Metadata: any reliable DB — Postgres, DynamoDB, Cassandra. ~50 GB total at 10-year scale; easily fits a single Postgres with replicas.
- Content: S3, GCS, MinIO. Object storage.

**Default**: Postgres for metadata + S3 for content. Simple and proven.

## Caching

- Cache metadata for hot pastes (10 GB → easily one Redis).
- For very hot pastes (viral on Reddit), CDN-cache the content itself with `Cache-Control: public, max-age=3600`.
- Signed S3 URLs limit cache-ability (each user gets a different URL); if you need public cacheability, serve via a public bucket through CloudFront.

## Sharding

At ~50 TB of metadata in 10 years, a single Postgres is fine. If you grew 10×, shard by `hash(paste_key)`.

For object storage: S3 handles sharding internally.

## Expiration / cleanup

- Lazy: on access, check expiry; if expired, delete row + content; return 404.
- Background: nightly job sweeps expired rows; deletes both DB row and S3 blob.
- Reuse the paste_key (push back to KGS) if you want.

## Security and abuse

- **Rate limit per IP and per API key**.
- **Scan for malicious content** (Pastebin is famous as a leak site): mid-process scanning for credentials, malware signatures.
- **Don't index content publicly** by default. Authentication for read could be optional (private pastes).
- **Encrypted at rest** in S3 (default with most providers).

## Failure modes

- **S3 unavailable**: write fails; client retries. Don't write metadata if blob upload failed.
- **DB down**: writes fail; metadata reads degrade to "service unavailable."
- **Cache down**: graceful degradation to DB.
- **Hot paste**: cache + CDN absorbs.

## What to deep-dive

Pick one:

- **Metadata vs blob split** — the canonical pattern.
- **Direct-to-S3 uploads** — pre-signed URLs so client uploads bypass the app server.
- **Expiration & GC** — lazy delete vs scheduled vs reference counting (with KGS reuse).
- **Multi-region** — DB replicated regionally, S3 with cross-region replication.

## When this pattern applies

The metadata-blob split is right whenever:

- The "object" you're storing is large and opaque (text > 1 KB, image, file, video).
- You need fast lookups, indexing, or relations on the small metadata.
- The blob doesn't need DB transactions on its contents.

Used in:

- **Instagram**: photo metadata in DB (Cassandra), photos in S3.
- **YouTube**: video metadata in MySQL, video files in distributed file storage.
- **Dropbox**: file metadata in DB, file chunks in block storage.
- **WhatsApp**: message metadata in DB, attachments in blob storage.

## Common pitfalls

- **Storing the blob in the DB.** Bloats everything; slow; expensive.
- **Proxying every download through your app servers.** Wastes bandwidth and CPU.
- **No expiry cleanup.** Storage fills with abandoned content.
- **No abuse handling.** Pastebin becomes a credential dumping ground.

## Summary

| Decision | Choice |
|---|---|
| Split | Metadata in DB, content in S3 |
| Metadata DB | Postgres (small scale) → Cassandra (large) |
| Blob storage | S3 |
| Keys | KGS, base62, 8 chars |
| Cache | Redis for metadata; CDN for viral content |
| Read flow | Metadata lookup → S3 redirect (large) or inline (small) |
| Write flow | Blob first, then metadata |
| Cleanup | Lazy + scheduled |

Pastebin teaches the metadata-blob split that recurs across every "users upload stuff" system. Master this pattern; you've mastered half of consumer system design.

Next: Instagram — the same split + sharding + news feed.
