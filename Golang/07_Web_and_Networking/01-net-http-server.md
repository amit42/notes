# 7.1 — `net/http` Servers

> Go's standard library ships a production-grade HTTP server. No framework required for most CRUD APIs. The standard library is the default — reach for Gin/Echo/Fiber only when you outgrow it.

## The smallest possible server

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "hello world")
    })
    http.ListenAndServe(":8080", nil)
}
```

Four lines of meaningful code. `go run` and curl it on `:8080`.

What's happening:

- `http.HandleFunc(path, fn)` registers `fn` as the handler for `path` on the **default** ServeMux.
- `http.ListenAndServe(addr, handler)` binds the port and serves. `nil` means "use the default mux."
- A `http.Handler` is anything with `ServeHTTP(ResponseWriter, *Request)`. `http.HandlerFunc` is the function adapter.

```
client ──── TCP ────▶ Listener ──▶ Server ──▶ ServeMux ──▶ Handler
                                                 │
                                       picks handler by path
```

## ResponseWriter and Request

`*http.Request` is the inbound message. The fields you'll use 95% of the time:

| Field / method | What it is |
|---|---|
| `r.Method` | "GET", "POST", ... |
| `r.URL.Path` | path part of URL |
| `r.URL.Query()` | parsed query string — `url.Values` (a `map[string][]string`) |
| `r.Header` | request headers, `http.Header` (a map) |
| `r.Body` | `io.ReadCloser` — read once, close yourself if not consumed |
| `r.PathValue("id")` | Go 1.22+ path parameters from patterns |
| `r.FormValue("k")` | combined form + query lookup |
| `r.Context()` | per-request `context.Context` — cancelled on client disconnect |

`http.ResponseWriter` is the outbound message:

```go
w.Header().Set("Content-Type", "application/json")  // set BEFORE WriteHeader
w.WriteHeader(http.StatusCreated)                    // optional; defaults to 200
w.Write([]byte(`{"ok":true}`))                       // body
```

Critical ordering: **headers → status → body**. Once you `Write`, headers are flushed; later `Header().Set` is silently ignored.

## ServeMux — routing

The default mux is a global. In real apps, create your own:

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", getUser)   // Go 1.22+ method + wildcard
mux.HandleFunc("POST /users", createUser)
http.ListenAndServe(":8080", mux)
```

Before Go 1.22 the stdlib mux was famously primitive — no method filtering, no path parameters. The 1.22 enhancements ([accepted proposal](https://go.dev/blog/routing-enhancements)) make it usable for most APIs.

```go
func getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    // ...
}
```

For wildcards: `/files/{path...}` matches everything after `/files/`.

## Handlers

A handler is any type implementing `http.Handler`:

```go
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

Functions adapt via `http.HandlerFunc`:

```go
type HandlerFunc func(ResponseWriter, *Request)
func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) { f(w, r) }
```

For real apps, a struct handler with dependencies is idiomatic:

```go
type UserHandler struct {
    db *sql.DB
    log *slog.Logger
}

func (h *UserHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    switch r.Method {
    case "GET":  h.get(w, r)
    case "POST": h.create(w, r)
    default:     http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
    }
}
```

## Middleware — the decorator pattern

Middleware in Go is just a function: `func(http.Handler) http.Handler`. Wrap.

```go
func logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        slog.Info("req", "method", r.Method, "path", r.URL.Path,
            "dur", time.Since(start))
    })
}

func recoverer(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                slog.Error("panic", "err", err)
                http.Error(w, "internal", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

Compose:

```go
handler := logger(recoverer(mux))
http.ListenAndServe(":8080", handler)
```

Middleware order matters. `recoverer` should be **outer** (so it catches panics in logger), or innermost if you want panics logged before recovery — that's a design choice.

## Routing libraries — when stdlib isn't enough

The stdlib mux is fine for small APIs. Reach for a library when you need:

- Subrouters with shared middleware.
- Route groups (`/v1/...`).
- More flexible path matching.

| Library | Notes |
|---|---|
| **chi** | Tiny, idiomatic, `net/http`-compatible. The default modern pick. |
| **gorilla/mux** | Was the default for years. Project archived 2022, [revived 2023](https://github.com/gorilla). Still works. |
| **httprouter** | Fast, used inside Gin. Limited API. |

Example with chi:

```go
r := chi.NewRouter()
r.Use(middleware.Logger, middleware.Recoverer)

r.Route("/api/v1", func(r chi.Router) {
    r.Get("/users", listUsers)
    r.Post("/users", createUser)
    r.Get("/users/{id}", getUser)
})

http.ListenAndServe(":8080", r)
```

chi handlers are `http.Handler` — fully interoperable with stdlib middleware and any other `net/http` code.

## Production-grade server

`http.ListenAndServe` uses `http.DefaultServer` with no timeouts. That's a footgun — a slow-loris client can hold a goroutine forever. In production:

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       120 * time.Second,
    MaxHeaderBytes:    1 << 20, // 1 MB
}
```

### Graceful shutdown

On SIGINT/SIGTERM, stop accepting new connections, drain in-flight requests, then exit:

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

go func() {
    if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
        log.Fatal(err)
    }
}()

<-ctx.Done()
slog.Info("shutting down")

shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
srv.Shutdown(shutdownCtx)
```

Without `Shutdown`, in-flight requests get TCP RST. With it, they finish (up to the grace timeout).

### TLS

```go
srv.ListenAndServeTLS("cert.pem", "key.pem")
```

In production: terminate TLS at the load balancer / reverse proxy (nginx, Caddy, an L7 cloud LB). The Go server runs plain HTTP behind it. Simpler cert management, easier observability.

For TLS in-process, [autocert](https://pkg.go.dev/golang.org/x/crypto/acme/autocert) does Let's Encrypt automatically.

## When NOT to roll your own

The framework debate is mostly noise — `net/http` + chi gets you 90% of what Gin/Echo/Fiber give you. Reach for a full framework when:

- **Gin / Echo** — you want JSON-bind helpers, validator integration, OpenAPI generation, opinionated middleware stack. Productivity bump for CRUD-heavy APIs.
- **Fiber** — you genuinely need raw throughput and don't mind a non-`net/http` API (built on fasthttp; can't use stdlib middleware).
- **Huma / oapi-codegen** — you want OpenAPI as the source of truth.

When NOT to use a framework:

- Small services with 5-10 endpoints — `net/http` + chi is shorter, faster to read, and won't require a migration when the framework changes its API.
- Library or SDK that exposes an HTTP handler — using your library shouldn't pin the consumer to a framework.

## Summary

| Concern | Default |
|---|---|
| Routing | `net/http` ServeMux (Go 1.22+) or chi |
| Middleware | Function wrappers, composed manually |
| Timeouts | Always set them. Never run `ListenAndServe` directly in prod. |
| Shutdown | `srv.Shutdown(ctx)` on SIGTERM |
| TLS | Terminate at LB; or autocert in-process |
| Framework | Skip until you outgrow stdlib |

Next: templating for server-side HTML.
