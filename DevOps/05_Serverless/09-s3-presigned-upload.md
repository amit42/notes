# 5.9 — S3 Presigned Upload

> The pattern: instead of streaming a file upload through Lambda + API Gateway, have the browser upload **directly to S3** using a short-lived **presigned URL** generated server-side. Lambda's role shrinks from "data pipe" to "issuer of permission." The result: lower latency, no Lambda payload limits, dramatic cost savings, and a cleaner separation between auth/authorisation and bytes-on-the-wire.

## Why not just upload through Lambda?

The naive design: the browser POSTs a multipart file to API Gateway → Lambda receives it → Lambda writes to S3. It works for tiny files. It breaks for everything else:

| Concern | Through Lambda | Direct to S3 (presigned) |
|---|---|---|
| Max payload | 6 MB (API GW) / 10 MB (Lambda invoke) | 5 TB (single PUT for ≤5 GB; multipart for larger) |
| Cost per upload | Lambda runtime + API GW request + egress | S3 PUT (~$0.005 per 1000 requests) |
| Latency | RT plus Lambda warm/cold | Single TCP round-trip to S3 edge |
| Streaming | Awkward — base64, buffering | Native — S3 accepts byte streams |
| Cold-start risk | Yes | No (S3 doesn't have cold starts) |
| Code surface | Lambda has to parse multipart | Lambda just signs a URL |

The presigned-URL pattern is the right default for any user-uploadable file larger than "a few KB."

## How presigned URLs work

A presigned URL is a normal HTTPS URL with query-string parameters that encode:

- The S3 bucket and object key.
- The HTTP method (`PUT`, `POST`, or `GET`).
- The expiry timestamp.
- Optional conditions (content-type, content-length-range).
- A cryptographic signature created with the issuer's AWS credentials.

S3 verifies the signature on receipt. If the signature is valid and the request matches the encoded conditions, the upload (or download) proceeds. No IAM evaluation against the client — S3 trusts the signature itself as a temporary, narrow grant.

## End-to-end worked example

A user uploads a profile picture from the browser. We want:

- Per-user authorisation (only authenticated users get URLs).
- Type restricted to JPEG/PNG.
- Size capped at 5 MB.
- 10-minute TTL on the URL.
- The final object stored at `profile-pics/<userId>/<uuid>.<ext>`.

### Step 1 — Lambda generates the presigned URL

```javascript
// generate-upload-url.js
const aws = require('aws-sdk');
const { randomUUID } = require('crypto');
const s3 = new aws.S3({ signatureVersion: 'v4' });

const ALLOWED_TYPES = {
  'image/jpeg': 'jpg',
  'image/png':  'png',
};
const MAX_BYTES = 5 * 1024 * 1024;     // 5 MB

exports.handler = async (event) => {
  const userId = event.requestContext.authorizer.userId;  // from JWT/Cognito
  const contentType = event.queryStringParameters?.contentType;

  const ext = ALLOWED_TYPES[contentType];
  if (!ext) return { statusCode: 400, body: 'unsupported content-type' };

  const key = `profile-pics/${userId}/${randomUUID()}.${ext}`;

  // Use POST policy for richer conditions (content-length-range).
  const params = s3.createPresignedPost({
    Bucket: process.env.UPLOAD_BUCKET,
    Fields: { key, 'Content-Type': contentType },
    Conditions: [
      ['content-length-range', 1, MAX_BYTES],
      ['eq', '$Content-Type', contentType],
    ],
    Expires: 600,           // 10 minutes
  });

  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ url: params.url, fields: params.fields, key }),
  };
};
```

Two presigned-URL variants exist; pick deliberately:

- **`getSignedUrl('putObject', ...)`** — a single signed URL. The client does `PUT <url>` with the file body. Simpler, but you can't enforce content-length or other field-level conditions.
- **`createPresignedPost(...)`** — a URL plus a set of form fields the client must include in a multipart POST. Lets you enforce **content-length-range** and other policy conditions. **Preferred** for browser uploads with size limits.

### Step 2 — Browser uploads directly to S3

```javascript
// browser side
async function uploadProfilePic(file) {
  // 1. Ask our backend for a presigned upload.
  const res = await fetch(`/api/profile-pic/upload-url?contentType=${file.type}`, {
    headers: { Authorization: `Bearer ${jwt}` },
  });
  const { url, fields, key } = await res.json();

  // 2. Build a FormData with the policy fields, then the file LAST.
  const form = new FormData();
  Object.entries(fields).forEach(([k, v]) => form.append(k, v));
  form.append('file', file);

  // 3. POST directly to S3.
  const upload = await fetch(url, { method: 'POST', body: form });
  if (!upload.ok) throw new Error(`S3 rejected upload: ${upload.status}`);

  // 4. Tell our backend the upload finished. Optionally trust an S3 event.
  await fetch('/api/profile-pic/commit', {
    method: 'POST',
    headers: { Authorization: `Bearer ${jwt}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ key }),
  });
}
```

S3 enforces the conditions (size, content-type). If the file is too big or the wrong type, S3 rejects with a 400 — the file never touches your Lambda.

### Step 3 — Process the upload (optional)

Two patterns for "what happens after the upload":

1. **Explicit commit call.** The browser POSTs to a `/commit` endpoint with the key. Pro: clear handoff. Con: relies on the client.
2. **S3 event notification.** Configure the bucket to fire an `ObjectCreated` event into SQS or Lambda. Pro: server-side guarantee. Con: extra plumbing; the user might leave before the notification fires.

Production systems usually use **both** — the commit call updates the user-facing state immediately; the S3 event reconciles in the background and is the source of truth.

### Step 4 — Read it back

For private files, generate a *download* presigned URL when the user requests the resource:

```javascript
const url = s3.getSignedUrl('getObject', {
  Bucket: process.env.UPLOAD_BUCKET,
  Key:    key,
  Expires: 600,
});
```

For public files (a public gallery), upload with ACL `public-read` and serve via CloudFront — no signed URLs needed for reads.

## Security considerations

A presigned URL is a **bearer token**. Anyone holding it can use it within the TTL. Plan accordingly.

| Concern | Mitigation |
|---|---|
| URL leakage in logs | Don't log the URL. The query string contains the signature. |
| Replay within TTL | Keep TTL short. 10 min is generous; 1-5 min is safer. |
| Path traversal | Compose the key server-side. Never use `event.queryStringParameters.key` directly. |
| Wrong-user upload | Generate the URL under an authenticated session. Encode the userId into the key. |
| Oversize uploads | Use `createPresignedPost` with `content-length-range`. |
| Wrong content-type | Same — add `['eq', '$Content-Type', contentType]` condition. |
| Public bucket | Default to **block all public access** on the bucket; rely on presigned URLs for reads too. |
| IP restriction (optional) | Add `IpAddress` condition in the policy. Useful for internal tools. Don't use behind a CDN. |
| Anti-virus / content scanning | Trigger a Lambda on S3 event; quarantine the object until clean. |
| Credentials expiry | Lambda runs under short-lived role credentials (10-20 min). A signed URL outlasting them becomes invalid. For long-TTL URLs (e.g. 24h), generate them via a dedicated IAM user with long-lived keys, or refresh the URL on the read side. |

The last point is subtle and easy to miss: even though `Expires: 86400` is allowed, the signature inherits the validity of the credentials used. Test this — don't assume.

## CORS

The browser will refuse to POST cross-origin without CORS on the bucket:

```json
[{
  "AllowedOrigins": ["https://yourapp.com"],
  "AllowedMethods": ["POST", "PUT", "GET"],
  "AllowedHeaders": ["*"],
  "ExposeHeaders":  ["ETag"],
  "MaxAgeSeconds":  3000
}]
```

Set this on the bucket via CloudFormation / Terraform. The #1 reason "my presigned upload doesn't work in the browser" is missing CORS.

## Multipart uploads for very large files

For files over a few hundred MB, switch to multipart. The browser uploads chunks in parallel; the server stitches them together. AWS's `@aws-sdk/lib-storage` (v3) or `s3-upload-stream` libraries handle this transparently. The flow becomes:

1. `CreateMultipartUpload` server-side → returns `UploadId`.
2. For each chunk, server signs a `UploadPart` URL.
3. Browser uploads chunks (often in parallel).
4. Browser tells server "done."
5. Server calls `CompleteMultipartUpload` with the part ETags.

This is more code but unavoidable for video uploads, large datasets, etc.

## When direct-to-S3 isn't right

- **You must inspect the bytes before they're stored** (DLP, malware scan, transformation). You can still do this *after* upload via an S3-event Lambda — usually fine. If it must be inline, route through Lambda or a proxy.
- **You don't control the client.** Server-to-server callers can hit S3 directly with IAM, no signed URLs needed.
- **Tiny files only.** If everything is under 10 KB and you have low volume, the extra round-trip to fetch a URL outweighs the savings.

## Pitfalls

- **Forgetting `signatureVersion: 'v4'`.** SDK defaults vary; v2 is deprecated and rejected in newer regions.
- **CORS not configured.** See above.
- **`createPresignedPost` field order.** The `file` field must be last in the FormData — S3's policy parser is positional.
- **TTL too long.** 24h URLs leak into logs and screenshots. Use the shortest TTL the UX allows.
- **Relying on the browser to call `/commit`.** Always have an S3 event as a backstop.
- **Key collisions.** Use `randomUUID()` not `Date.now()` — two simultaneous uploads from the same user otherwise overwrite each other.
- **Trusting client-reported content-type.** Encode it into the policy condition so S3 enforces it server-side.

## Cross-references

- **The broader Lambda pattern this lives inside:** [§5.8 — Hexagonal Lambda](./08-hexagonal-lambda.md) — the URL-signing logic is a perfect "core + S3 adapter" example.
- **Event-driven follow-up processing:** [§5.5 — Event-Driven Patterns](./05-event-driven-patterns.md).
- **Storage choices:** [§4.3 — Storage (S3, EBS, EFS, Glacier)](../04_AWS_Deep_Dive/03-storage.md).
- **CDN in front of public reads:** [§7.4 — CDN and the Edge](../07_Deployment_and_DNS/04-cdn-and-edge.md).

S3 presigned uploads are one of those AWS patterns that looks like a workaround and is in fact the *intended* design. Reach for it any time a client uploads anything larger than a JSON body — it's a faster, cheaper, more reliable system than running bytes through Lambda.

Next: [§6 — CI/CD and GitOps](../06_CICD_and_GitOps/01-cicd-mental-model.md) for the deploy-pipeline side of serverless.
