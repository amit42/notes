# 7.4 — The HTTP Client

> Go's `net/http` package is also a client. The convenience functions (`http.Get`, `http.Post`) use a default client with **no timeout** — a production footgun. Always build your own client.

## The convenience functions

For one-off scripts:

```go
resp, err := http.Get("https://api.example.com/users/42")
if err != nil { return err }
defer resp.Body.Close()    // always

body, err := io.ReadAll(resp.Body)
```

Also: `http.Head(url)`, `http.Post(url, contentType, body)`, `http.PostForm(url, url.Values{...})`.

These all call `http.DefaultClient.Do(...)` under the hood — and `DefaultClient` has **no timeout**. A misbehaving server can hang your process forever. Don't use these in long-running programs.

## Always build your own client

```go
client := &http.Client{
    Timeout: 10 * time.Second,
}

resp, err := client.Get("https://api.example.com/users/42")
```

`Timeout` covers the **entire** call: connect + write + read + body close. Simple, brutal, effective.

For more granular control, configure the underlying transport:

```go
client := &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   5 * time.Second,        // TCP connect
            KeepAlive: 30 * time.Second,
        }).DialContext,
        TLSHandshakeTimeout:   5 * time.Second,
        ResponseHeaderTimeout: 5 * time.Second,
        IdleConnTimeout:       90 * time.Second,
        MaxIdleConns:          100,
        MaxIdleConnsPerHost:   10,
    },
}
```

### Why each timeout matters

| Timeout | What it covers |
|---|---|
| `Client.Timeout` | Overall ceiling — request issued → body fully read |
| `Dialer.Timeout` | TCP handshake (DNS + SYN/SYN-ACK/ACK) |
| `TLSHandshakeTimeout` | TLS handshake |
| `ResponseHeaderTimeout` | Time from sending request to receiving response headers |
| `IdleConnTimeout` | How long an idle keep-alive conn lives before being closed |

In real services, prefer `context.WithTimeout` per call — more flexible than a client-wide setting:

```go
req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
resp, err := client.Do(req)
```

## Building requests

For anything beyond `GET` and form-`POST`, build a `*http.Request` explicitly:

```go
body := strings.NewReader(`{"name":"Alice"}`)
req, _ := http.NewRequestWithContext(ctx, "POST", url, body)
req.Header.Set("Content-Type", "application/json")
req.Header.Set("Authorization", "Bearer "+token)

resp, err := client.Do(req)
if err != nil { return err }
defer resp.Body.Close()
```

Decode JSON via stream — don't `ReadAll` first if the response can be huge:

```go
var user User
if err := json.NewDecoder(resp.Body).Decode(&user); err != nil {
    return err
}
```

## Connection pooling — the hidden sharp edge

`http.Client` (via `http.Transport`) keeps a connection pool. Reusing the same client across calls means TCP/TLS handshakes happen once per host, then connections are reused. This is huge for latency.

**Antipattern**: a new `http.Client` per call. You lose the pool, pay the handshake every time, and (worse) leak file descriptors until GC catches up.

**Pattern**: one client per service or per program. Inject it.

```go
type UserService struct {
    http *http.Client
    base string
}

func New(c *http.Client, base string) *UserService { return &UserService{c, base} }
```

### Closing the body — every time

```go
resp, err := client.Do(req)
if err != nil { return err }
defer resp.Body.Close()
```

If you don't close, the connection won't return to the pool — you'll exhaust the pool's per-host limit and stall.

If you don't read the body (e.g., you only care about status), still drain and close:

```go
defer resp.Body.Close()
io.Copy(io.Discard, resp.Body)   // drain so conn is reusable
```

Skip the drain and the next request to that host may need a fresh connection.

## Timeouts via context

Per-call timeouts compose nicely with the request's `context.Context`:

```go
func fetchUser(ctx context.Context, c *http.Client, id string) (*User, error) {
    ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
    defer cancel()
    
    req, _ := http.NewRequestWithContext(ctx, "GET", "/users/"+id, nil)
    resp, err := c.Do(req)
    // ...
}
```

If the **parent** context is cancelled (caller's request was cancelled by their client), the downstream call cancels too. This is the right behaviour — don't keep working for a caller who left.

## Retries

The stdlib does not retry. Roll your own, or use a library.

Hand-rolled with exponential backoff + jitter:

```go
func doWithRetry(ctx context.Context, c *http.Client, req *http.Request) (*http.Response, error) {
    var lastErr error
    for attempt := 0; attempt < 3; attempt++ {
        if attempt > 0 {
            backoff := time.Duration(1<<attempt) * 100 * time.Millisecond
            jitter := time.Duration(rand.Int63n(int64(backoff)))
            select {
            case <-time.After(backoff + jitter):
            case <-ctx.Done():
                return nil, ctx.Err()
            }
        }

        // requests with a body need the body reset between retries
        resp, err := c.Do(req)
        if err != nil {
            lastErr = err
            continue
        }
        if resp.StatusCode >= 500 || resp.StatusCode == 429 {
            resp.Body.Close()
            lastErr = fmt.Errorf("status %d", resp.StatusCode)
            continue
        }
        return resp, nil
    }
    return nil, lastErr
}
```

**Retry rules:**

- Retry on network errors and 5xx / 429.
- Never retry 4xx (it's your bug, not theirs).
- Only retry **idempotent** methods (`GET`, `PUT`, `DELETE`, `HEAD`). `POST` retries can double-create.
- Respect `Retry-After` headers when present.
- Cap attempts. Use exponential backoff + jitter (jitter prevents thundering herd).

## Circuit breakers

When a downstream is failing, hammering it with retries makes things worse. A circuit breaker trips after N failures, returning errors immediately for a cool-down period, then probes for recovery.

[sony/gobreaker](https://github.com/sony/gobreaker) is the canonical Go implementation:

```go
import "github.com/sony/gobreaker"

cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "user-service",
    MaxRequests: 1,
    Timeout:     30 * time.Second,
    ReadyToTrip: func(c gobreaker.Counts) bool {
        return c.ConsecutiveFailures > 5
    },
})

resp, err := cb.Execute(func() (any, error) {
    return client.Do(req)
})
```

Combine with retries: retry transient errors, but break the circuit on sustained failure. See [`../../Backend/04_Microservices/07-resilience-patterns.md`](../../Backend/04_Microservices/07-resilience-patterns.md) for the broader pattern.

## Modern alternatives

The stdlib is enough for most production code. Reach for a library when you find yourself writing the same boilerplate:

| Library | What it adds |
|---|---|
| [**resty**](https://github.com/go-resty/resty) | Fluent API, automatic retries, marshalling, middleware. The most popular client wrapper. |
| [**req**](https://github.com/imroc/req) | Similar to resty; rich debugging output. |
| [**hashicorp/go-retryablehttp**](https://github.com/hashicorp/go-retryablehttp) | Just retries on top of `*http.Client`. Drop-in. |

resty example:

```go
client := resty.New().
    SetTimeout(10 * time.Second).
    SetRetryCount(3).
    SetHeader("Authorization", "Bearer "+token)

var user User
resp, err := client.R().
    SetContext(ctx).
    SetResult(&user).
    Get("/users/42")
```

## Observability

Wrap your transport to record metrics:

```go
type instrumentedTransport struct {
    inner http.RoundTripper
    hist  *prometheus.HistogramVec
}

func (t *instrumentedTransport) RoundTrip(r *http.Request) (*http.Response, error) {
    start := time.Now()
    resp, err := t.inner.RoundTrip(r)
    code := "error"
    if resp != nil { code = strconv.Itoa(resp.StatusCode) }
    t.hist.WithLabelValues(r.URL.Host, r.Method, code).Observe(time.Since(start).Seconds())
    return resp, err
}
```

Plug as `Transport` on your client. OpenTelemetry's `otelhttp.NewTransport` does this for tracing automatically.

## Summary

| Concern | Default |
|---|---|
| Timeout | Always set. Either `Client.Timeout` or `context.WithTimeout` per call. |
| Client lifetime | One per service, reused. Never per-call. |
| Body | `defer resp.Body.Close()`. Drain on discard. |
| Retries | Exponential backoff + jitter, idempotent methods only |
| Circuit breaker | gobreaker for any external dependency |
| Higher-level API | resty or req if you write a lot of HTTP code |

Next: an end-to-end web application tutorial that ties this chapter together.
