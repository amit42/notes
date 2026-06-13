# 2.3 — HTTP and HTTPS

> HTTP is the protocol the web speaks. Request/response, text-based (mostly), application layer. HTTPS is HTTP wrapped in TLS encryption. Knowing the message format, the methods, the status codes, and the major versions (1.1, 2, 3) is foundational for any backend work.

## What HTTP is

Hypertext Transfer Protocol — an application-layer protocol where a **client** sends a request and a **server** sends a response. Built on top of TCP (HTTP/1.1, 2) or QUIC/UDP (HTTP/3).

A web page is an **object** built from other objects (HTML + CSS + JS + images + ...). Each object has a URL. The browser fetches them one at a time via HTTP.

## URL anatomy

A URL is the address of an object:

```
  https://www.example.com:443/courses/intro-to-ml?lang=en#chapter-3
  └─┬─┘   └──────┬───────┘└┬┘└──────────┬──────────┘└──┬──┘└───┬────┘
   scheme    hostname    port      path             query   fragment
```

- **scheme** — the protocol (`http`, `https`, `ftp`, `mailto`, …)
- **hostname** — the server's domain name (DNS resolves it to an IP)
- **port** — TCP port (defaults: 80 for http, 443 for https)
- **path** — resource path on the server
- **query** — `key=value&...` parameters
- **fragment** — client-side anchor, not sent to the server

## HTTP requires reliable transport

HTTP doesn't handle packet loss or ordering. It needs the layer below to do that:

- HTTP/1.1 and HTTP/2 → over **TCP**.
- HTTP/3 → over **QUIC** (which itself provides reliability over UDP).

Either way, by the time HTTP messages arrive, they're complete and in order.

## Request format

An HTTP/1.1 request is plain ASCII text:

```http
GET /path/to/file/index.html HTTP/1.1
Host: www.example.com
Connection: close
User-agent: Mozilla/5.0
Accept-language: en
Accept: text/html
```

Lines end with `\r\n` (carriage return + line feed). The last header is followed by a blank line, then optionally a body.

Three parts:

1. **Request line**: METHOD URL HTTP/VERSION
2. **Headers**: zero or more `Header-Name: value` lines
3. **Body** (optional): for POST/PUT/PATCH

### HTTP methods

The methods you'll see daily:

| Method | Purpose | Safe? | Idempotent? | Has body? |
|---|---|---|---|---|
| **GET** | Retrieve a resource | ✅ | ✅ | No (URL params instead) |
| **HEAD** | Like GET but headers only | ✅ | ✅ | No |
| **POST** | Submit data, often creates | ❌ | ❌ | ✅ |
| **PUT** | Replace a resource | ❌ | ✅ | ✅ |
| **PATCH** | Partial update | ❌ | Often ✅ | ✅ |
| **DELETE** | Remove a resource | ❌ | ✅ | Usually no |
| **OPTIONS** | Discover allowed methods (used for CORS) | ✅ | ✅ | No |

"Safe" = no server-state change. "Idempotent" = N invocations have same effect as 1.

### Common request headers

| Header | Purpose |
|---|---|
| `Host` | Which virtual host (required in HTTP/1.1) |
| `User-Agent` | The client's identification |
| `Accept` | Acceptable content types |
| `Accept-Language` | Preferred languages |
| `Accept-Encoding` | Acceptable compression (gzip, br) |
| `Authorization` | Credentials (Bearer token, Basic auth) |
| `Cookie` | Session/state info from prior responses |
| `Content-Type` | Body's content type (for POST/PUT) |
| `Content-Length` | Body's byte length |
| `Connection` | `keep-alive` or `close` (persistent connection control) |
| `Cache-Control` | How the client wants caching to work |
| `Referer` | The page that linked here (yes, misspelled in the original RFC) |

## Response format

```http
HTTP/1.1 200 OK
Connection: close
Date: Tue, 18 Aug 2025 15:44:04 GMT
Server: nginx/1.18.0
Last-Modified: Tue, 18 Aug 2025 15:11:03 GMT
Content-Length: 6821
Content-Type: text/html

[the actual HTML body]
```

Three parts:

1. **Status line**: HTTP/VERSION STATUS_CODE REASON
2. **Headers**
3. **Body** — the requested object (HTML, JSON, image bytes, etc.)

### Status code categories

The first digit categorizes:

| Range | Meaning | Examples |
|---|---|---|
| **1xx** | Informational | 100 Continue |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content, 206 Partial Content |
| **3xx** | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified, 307 Temp Redirect |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Too Many Requests |
| **5xx** | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

The "reason phrase" (OK, Not Found, etc.) is human-readable — the actual semantics are in the status code number.

## Non-persistent vs persistent HTTP

In the early HTTP/1.0 days, every request opened a fresh TCP connection. To fetch a page with 50 images, you opened 51 TCP connections. Each connection cost a 3-way handshake (3 RTTs) — slow.

**HTTP/1.1 introduced persistent connections by default**: one TCP connection serves many HTTP requests in sequence (`Connection: keep-alive`).

Followed by **pipelining** (multiple requests sent without waiting for replies — though not widely deployed) and eventually **HTTP/2 multiplexing** (concurrent requests on one TCP connection).

## HTTP versions — what's actually different

A high-level comparison:

| Version | Year | Transport | Key change |
|---|---|---|---|
| **HTTP/1.0** | 1996 | TCP | Basics; one request per connection |
| **HTTP/1.1** | 1997 | TCP | Persistent connections, virtual hosts (Host:), chunked encoding |
| **HTTP/2** | 2015 | TCP | Binary protocol, multiplexed streams, header compression, server push |
| **HTTP/3** | 2022 | UDP / QUIC | Solves TCP head-of-line blocking, faster handshakes |

### HTTP/2 highlights

- **Multiplexing**: many requests/responses interleaved on one TCP connection.
- **Header compression** (HPACK): dramatically smaller header overhead.
- **Binary** instead of text on the wire.
- **Server push** (mostly removed from browser support).

### HTTP/3 highlights

- Runs over **QUIC** (a transport protocol built on UDP).
- **No head-of-line blocking**: independent streams don't wait for each other.
- **Faster handshakes**: 0-RTT or 1-RTT to start sending data.
- **Connection migration**: survives network changes (Wi-Fi → cellular without disconnecting).

You usually don't pick the version explicitly — your web server and client negotiate the best they both support. As a backend engineer, enable HTTP/2 and HTTP/3 in your server config and move on.

## HTTPS — adding TLS

HTTPS is **HTTP over TLS (Transport Layer Security)**. The HTTP semantics are identical; the bytes on the wire are encrypted.

### What TLS provides

1. **Confidentiality** — the data can't be read by intermediaries.
2. **Integrity** — the data can't be tampered with in transit.
3. **Authentication** — you know which server you're talking to (via certificates).

### The TLS handshake (simplified)

```
Client                                                   Server
  │                                                          │
  │ ── ClientHello (TLS versions, cipher suites) ─────────▶  │
  │                                                          │
  │ ◀─ ServerHello + Certificate + KeyExchange ────────────  │
  │                                                          │
  │ ── ClientKeyExchange + Finished ──────────────────────▶  │
  │                                                          │
  │ ◀─ Finished ─────────────────────────────────────────    │
  │                                                          │
  │ ────── encrypted application data flows both ways ────── │
```

TLS 1.3 (2018) simplified this to a 1-RTT handshake (or 0-RTT on resumption). Earlier versions (1.0, 1.1) are deprecated; 1.2 is widely supported; 1.3 is the modern default.

### Certificates and PKI

Servers prove their identity using **certificates** issued by a trusted **Certificate Authority** (CA). Your browser ships with a list of trusted CAs (Let's Encrypt, DigiCert, GlobalSign, etc.).

When you visit `https://example.com`:
1. Server sends its cert (signed by a trusted CA, contains the public key).
2. Browser verifies the cert chains to a trusted CA.
3. Browser uses the cert's public key to negotiate session keys.
4. Conversation proceeds encrypted with those session keys.

Free certs from Let's Encrypt (and ACME automation) made HTTPS the default everywhere. There's no excuse to serve a public site over plain HTTP.

### HSTS — HTTP Strict Transport Security

A response header that tells the browser: "always use HTTPS for my domain, even if the user types http://".

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Once set, the browser refuses HTTP for that domain for `max-age` seconds. Defends against downgrade attacks.

## Cookies — making HTTP stateful

HTTP is stateless. But web apps need state — "I'm logged in", "this is my shopping cart". The way HTTP carries state across requests is **cookies**.

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict
```

On subsequent requests to the same domain, the browser sends:

```http
GET /dashboard HTTP/1.1
Cookie: session_id=abc123
```

Cookie attributes that matter:

| Attribute | Effect |
|---|---|
| `HttpOnly` | JavaScript can't read it (defends against XSS) |
| `Secure` | Only sent over HTTPS |
| `SameSite=Strict` | Not sent on cross-site requests (defends against CSRF) |
| `SameSite=Lax` | Sent on top-level GETs from other sites only |
| `Domain=...` | Scope to a specific domain |
| `Path=...` | Scope to a path prefix |
| `Expires` / `Max-Age` | When the cookie expires |

For session cookies, always use `HttpOnly + Secure + SameSite`. Chapter 5 covers cookie security in detail.

## What you'll do with HTTP daily

A backend engineer's HTTP-shaped life:

- Define routes that map HTTP method + URL → handler functions.
- Read request bodies (often JSON).
- Build response objects with the right status code and headers.
- Handle errors as appropriate HTTP status codes.
- Set caching headers (Cache-Control, ETag, Last-Modified).
- Handle CORS for cross-origin requests.
- Authenticate via Authorization header (Bearer JWT) or cookies.

Frameworks abstract most of this, but knowing what's happening underneath turns a bug like "the API returns 200 but the client treats it as failure" from a mystery into a five-minute fix.

Next: DNS — how names turn into addresses.
