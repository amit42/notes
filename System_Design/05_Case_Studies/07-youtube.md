# 5.7 — YouTube / Netflix

> Upload, transcode, deliver video at petabyte scale. The interesting bits aren't storage; they're the **encoding pipeline**, **thumbnail strategy**, **adaptive bitrate streaming**, and the **CDN absorbing 95%+ of traffic**.

## Requirements

**Functional**:
- Upload, watch, search, like, comment on videos.
- Track stats (views, likes, dislikes).
- Resume from any offset; play/pause.

**Non-functional**:
- 100% reliable storage (uploaded videos can't be lost).
- Highly available reads (consistency can lag).
- Real-time playback (no buffering).

**Out of scope**: recommendations, channels, monetisation.

## Estimation

- 1.5 B users; 800 M DAU; 5 videos/user/day → 4 B views/day → 46K views/s avg, ~150K peak.
- Upload:view = 1:200 → 230 uploads/s.
- 500 hours of video uploaded per minute (YouTube's real number).
  - At 50 MB per minute of video × multiple encodings → ~1.5 GB per minute of upload → 25 GB/s ingress.
  - Egress at 200× → ~1 TB/s peak globally (mostly served from CDN).

This is fundamentally a **storage + network bandwidth** problem.

## High-level architecture

```
                                                            ┌── CDN ──► viewers
[Uploader] ─► [Upload Service] ─► [Object Storage] ◄────────┤    (90%+ of views)
                                       │                    │
                                       ▼                    │
                                  [Processing Queue]        │
                                       │                    │
                          ┌────────────┼─────────────┐      │
                          ▼            ▼             ▼      │
                    [Encoder]   [Thumbnailer]   [Metadata DB]
                                                     │
                                                     ▼
                                              [Search Index]
```

## Upload flow

```
1. Client requests upload URL from API.
2. Client uploads raw video to object storage (direct, signed URL).
   - Resumable: chunked upload protocol (tus, S3 multipart).
3. Upload service writes metadata row to DB (state = "uploading").
4. On upload complete, publishes "new video" event to queue.
5. Encoder workers consume; transcode to multiple resolutions/codecs.
6. Thumbnailer workers extract frames; generate 5+ thumbnails.
7. Encoded videos written back to object storage; metadata updated.
8. Search index updated.
9. Notification to uploader that video is ready.
```

Total processing time: minutes for a typical video; hours for 4K/long-form.

## Video encoding

The expensive part. A 4K source video gets encoded to (typical):

- 4K (2160p), 1080p, 720p, 480p, 360p, 240p, 144p.
- Each in H.264 and VP9/AV1 (newer codecs save 30% bandwidth).
- Each split into ~10-second segments for adaptive bitrate streaming.

So one uploaded video becomes ~50+ encoded files. Disk explosion.

Encoding is CPU/GPU-intensive: 1 minute of 4K → 10-30 minutes on a single CPU. Use dedicated GPU encoders, distributed across many machines.

**Queue-based**: each encoding task is a queue message; auto-scaling workers process them.

## Adaptive bitrate streaming (ABR)

The client doesn't download the whole video at one resolution. It downloads ~10-second **segments**, choosing resolution per segment based on current network speed.

Protocols:

- **HLS** (HTTP Live Streaming, Apple) — .m3u8 manifest + .ts segments.
- **DASH** (Dynamic Adaptive Streaming over HTTP) — open standard.

Both work over plain HTTP, cache great on CDN.

The manifest file lists all available resolutions. Client picks the highest one it can sustain. If bandwidth drops, next segment is fetched at a lower bitrate.

## Storage

- **Source video**: kept for re-encoding if you add new codecs. Cold storage.
- **Encoded versions**: multi-resolution / codec; pushed to **CDN** (the hot path).

Tools:
- **GFS / Bigtable / HDFS** (Google, Facebook).
- **S3** + **Glacier** for cold.
- **Custom blob storage** at hyperscale.

## Metadata

```
Video:
  video_id, title, description, uploader_id, duration,
  uploaded_at, status, thumbnail_urls[], encoded_urls{resolution → url},
  view_count, like_count, dislike_count

Comment:
  comment_id, video_id, user_id, text, ts

User:
  user_id, name, ...
```

Choice: MySQL/Postgres for low-billion-scale; Cassandra for huge.

## Sharding metadata

By video_id (with embedded time), same trick as Twitter.

For users' "my videos" view, shard by user_id alternatively → hot user problem (channels with 100M subscribers). Hybrid is again the answer.

## Search

Separate inverted index (Elasticsearch). Pushed when new video metadata published. Searching by title, description, tags.

Ranking by: relevance, recency, view count, channel reputation, user history (personalised).

## Thumbnail strategy

Thumbnails are accessed **far more** than videos. Browsing the home page shows 20+ thumbnails; clicking through to one is rare.

For 4 B views/day × 20 thumbnail views per click-through, that's ~80 B thumbnail views/day. Massive.

Storage:
- Many small files (5-50 KB).
- Storing on disk is slow due to seek time per file.
- **BigTable / similar wide-column** stores many small files in one block → efficient.

Cache aggressively at CDN (years TTL) and in Redis.

## CDN

The 90%+ of traffic. Without CDN, no video service can survive.

Setup:
- Push popular videos to CDN edges.
- Less popular: pull-through (cache on first request).
- Geo-routing: nearest edge.

YouTube + Netflix both have **custom edge networks** (Open Connect for Netflix; Google's CDN). Smaller services use Cloudflare, Akamai, CloudFront.

## Failure modes

- **Encoding queue backlog**: videos wait hours to be ready. Auto-scale encoder workers.
- **CDN miss on viral video**: origin crushed. Push popular videos proactively; rate limit at origin.
- **Bandwidth spike** (live event): pre-warm CDN; multi-CDN load-spreading.
- **Metadata DB shard down**: that video unavailable; not catastrophic since it's mostly the latest videos.

## Live streaming (Netflix-style on-demand vs YouTube-style live)

Live introduces:
- Latency target: a few seconds end-to-end (vs minutes for upload).
- Continuous transcoding as the stream comes in.
- Different protocols: WebRTC, low-latency HLS.
- Real-time analytics.

Different problem; brief mention in interview unless asked.

## Deduplication

YouTube famously has duplicate / near-duplicate videos. Perceptual hashing on the video itself (Block Matching, Phase Correlation algorithms) identifies near-duplicates; system flags for manual review or auto-action (copyright matches).

For dedup of identical bytes: hash on upload; if same hash exists, reference the existing storage (saves PB of redundant copies).

## What to deep-dive

- **Encoding pipeline** — queue-based, multi-bitrate, scaling workers.
- **CDN + ABR streaming** — manifest-based, segment delivery.
- **Thumbnail storage** — small file problem; BigTable.
- **Sharding** of metadata + video by ID with embedded time.
- **Deduplication** — both byte-identical and perceptual.

## Pitfalls

- **Serving video bytes through your app servers.** CDN does this; you don't.
- **Storing encoded video in your metadata DB.** Wrong tool.
- **Encoding synchronously.** Holds the upload connection for minutes. Async with queue.
- **One resolution only.** Doesn't adapt to network; users see buffering or low quality.
- **No CDN.** You'll never scale.
- **No thumbnail strategy.** Disk thrashing serving thumbnails.

## Summary

| Decision | Choice |
|---|---|
| Video storage | Object / blob store |
| Encoding | Queue-based, GPU workers, multiple resolutions |
| Delivery | HLS / DASH adaptive streaming |
| CDN | Always; ~90%+ of traffic |
| Thumbnails | Wide-column (BigTable-style); cache hard |
| Metadata | Sharded SQL / Cassandra |
| Search | Elasticsearch with separate index |
| Dedup | Hash on bytes; perceptual hash for content |

YouTube is the canonical "video at scale" problem. **The senior signal is recognising that the storage and the delivery problems are different**: object storage for the bytes, CDN for the delivery, encoding pipeline as the glue. The interview should spend most time on the encoding queue and CDN strategy.

Next: typeahead suggestion.
