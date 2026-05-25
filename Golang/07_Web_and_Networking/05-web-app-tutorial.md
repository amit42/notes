# 7.5 — End-to-End Web App: A Pattern Walkthrough

> One worked example tying together the chapter: a URL shortener with HTTP handlers, a storage layer, JSON config, structured logging, and graceful shutdown. The point isn't to ship a real shortener — it's to show the **project layout** and **wiring** that every non-trivial Go service uses.

## Project layout

The convention you'll see in most production Go repos ([golang-standards/project-layout](https://github.com/golang-standards/project-layout) codifies it, though it isn't official):

```
goto/
├── cmd/
│   └── goto/
│       └── main.go              ── thin entry point
├── internal/                    ── private to this module
│   ├── server/
│   │   ├── server.go            ── HTTP wiring, routes, middleware
│   │   └── handlers.go          ── request handlers
│   ├── store/
│   │   ├── store.go             ── interface
│   │   └── memory.go            ── in-memory impl
│   └── config/
│       └── config.go            ── env + file loading
├── pkg/                         ── public reusable packages (optional, often empty)
├── go.mod
├── go.sum
└── Dockerfile
```

Rules:

- **`cmd/<binary>/main.go`** does almost nothing. Parse flags, build dependencies, call into `internal`. Keep it ≤ 50 lines.
- **`internal/...`** is enforced by the Go toolchain — packages here cannot be imported by other modules. Good fences.
- **`pkg/...`** is for code you genuinely want to expose to other modules. Many repos skip it entirely.
- One module per repo is the default. Multi-module repos are advanced territory.

For very small services, flatten: `main.go` + `handlers.go` + `store.go` in the repo root is fine. Don't impose `cmd/internal` ceremony on a 200-line program.

## The domain

A URL shortener: take a long URL, return a short key. Visit the short key, get redirected.

```go
// internal/store/store.go
package store

type Store interface {
    Put(long string) (key string, err error)
    Get(key string) (long string, ok bool)
}
```

Interface first. Lets you swap memory for Postgres without touching handlers.

## In-memory store

```go
// internal/store/memory.go
package store

import (
    "math/rand"
    "sync"
)

type Memory struct {
    mu   sync.RWMutex
    data map[string]string
}

func NewMemory() *Memory {
    return &Memory{data: make(map[string]string)}
}

func (m *Memory) Put(long string) (string, error) {
    m.mu.Lock()
    defer m.mu.Unlock()
    
    key := genKey(6)
    m.data[key] = long
    return key, nil
}

func (m *Memory) Get(key string) (string, bool) {
    m.mu.RLock()
    defer m.mu.RUnlock()
    
    long, ok := m.data[key]
    return long, ok
}

func genKey(n int) string {
    const chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
    b := make([]byte, n)
    for i := range b { b[i] = chars[rand.Intn(len(chars))] }
    return string(b)
}
```

`sync.RWMutex` because reads vastly outnumber writes. For higher concurrency, [`sync.Map`](https://pkg.go.dev/sync#Map) or a sharded map. For real persistence, swap this struct for a DB-backed one — same interface, no other changes.

## Server and handlers

```go
// internal/server/server.go
package server

import (
    "log/slog"
    "net/http"

    "example.com/goto/internal/store"
)

type Server struct {
    store  store.Store
    log    *slog.Logger
    mux    *http.ServeMux
}

func New(s store.Store, log *slog.Logger) *Server {
    srv := &Server{store: s, log: log, mux: http.NewServeMux()}
    srv.routes()
    return srv
}

func (s *Server) routes() {
    s.mux.HandleFunc("POST /shorten", s.handleShorten)
    s.mux.HandleFunc("GET /{key}", s.handleRedirect)
    s.mux.HandleFunc("GET /healthz", s.handleHealth)
}

func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    s.mux.ServeHTTP(w, r)
}
```

`Server` is itself a `http.Handler` (it embeds the mux's behaviour via `ServeHTTP`). That lets you wrap the whole server in middleware later.

```go
// internal/server/handlers.go
package server

import (
    "encoding/json"
    "net/http"
)

func (s *Server) handleShorten(w http.ResponseWriter, r *http.Request) {
    var req struct{ URL string `json:"url"` }
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "bad json", http.StatusBadRequest)
        return
    }
    if req.URL == "" {
        http.Error(w, "url required", http.StatusBadRequest)
        return
    }

    key, err := s.store.Put(req.URL)
    if err != nil {
        s.log.Error("put failed", "err", err)
        http.Error(w, "internal", http.StatusInternalServerError)
        return
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"key": key})
}

func (s *Server) handleRedirect(w http.ResponseWriter, r *http.Request) {
    key := r.PathValue("key")
    long, ok := s.store.Get(key)
    if !ok {
        http.NotFound(w, r)
        return
    }
    http.Redirect(w, r, long, http.StatusFound)
}

func (s *Server) handleHealth(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("ok"))
}
```

Handlers are methods on `Server` — they get the store, logger, and any other dependencies via `s`. That's **dependency injection in Go** in its idiomatic form: a struct holds dependencies, methods on it use them. No magic, no annotations, no DI containers.

## Config

```go
// internal/config/config.go
package config

import (
    "os"
    "strconv"
)

type Config struct {
    Addr     string
    LogLevel string
}

func Load() Config {
    return Config{
        Addr:     envDefault("ADDR", ":8080"),
        LogLevel: envDefault("LOG_LEVEL", "info"),
    }
}

func envDefault(key, def string) string {
    if v, ok := os.LookupEnv(key); ok { return v }
    return def
}

func envIntDefault(key string, def int) int {
    if v, ok := os.LookupEnv(key); ok {
        if n, err := strconv.Atoi(v); err == nil { return n }
    }
    return def
}
```

Env vars are the [twelve-factor](https://12factor.net/config) default. For richer config use [Viper](https://github.com/spf13/viper) (YAML + env + flags) or [koanf](https://github.com/knadh/koanf) (lighter). Avoid YAML or TOML files for things that should be env-injected (secrets, hostnames) — env vars compose better with Kubernetes and Docker.

## Main: wiring

```go
// cmd/goto/main.go
package main

import (
    "context"
    "errors"
    "log/slog"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    "example.com/goto/internal/config"
    "example.com/goto/internal/server"
    "example.com/goto/internal/store"
)

func main() {
    cfg := config.Load()
    log := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))

    s := server.New(store.NewMemory(), log)

    httpSrv := &http.Server{
        Addr:              cfg.Addr,
        Handler:           withMiddleware(s, log),
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout:       10 * time.Second,
        WriteTimeout:      30 * time.Second,
        IdleTimeout:       120 * time.Second,
    }

    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()

    go func() {
        log.Info("listening", "addr", cfg.Addr)
        if err := httpSrv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            log.Error("server failed", "err", err)
            os.Exit(1)
        }
    }()

    <-ctx.Done()
    log.Info("shutting down")

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    if err := httpSrv.Shutdown(shutdownCtx); err != nil {
        log.Error("shutdown failed", "err", err)
    }
}

func withMiddleware(h http.Handler, log *slog.Logger) http.Handler {
    return logging(log)(recovering(log)(h))
}
```

Three things this captures that matter in production:

1. **Graceful shutdown** — SIGTERM (sent by Kubernetes, Docker, systemd) flips the context, in-flight requests drain, then exit. No abrupt connection drops.
2. **Configured timeouts** — see chapter 7.1 for why.
3. **Structured logging** via `log/slog` (Go 1.21+) — JSON output for log aggregators (Loki, ELK, Datadog).

## Middleware

```go
// internal/server/middleware.go
package server

import (
    "log/slog"
    "net/http"
    "time"
)

func logging(log *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
            rec := &statusRecorder{ResponseWriter: w, status: 200}
            next.ServeHTTP(rec, r)
            log.Info("request",
                "method", r.Method,
                "path", r.URL.Path,
                "status", rec.status,
                "dur_ms", time.Since(start).Milliseconds())
        })
    }
}

type statusRecorder struct {
    http.ResponseWriter
    status int
}

func (r *statusRecorder) WriteHeader(code int) {
    r.status = code
    r.ResponseWriter.WriteHeader(code)
}
```

`recovering` is similar — wraps in `defer recover()` and 500s on panic.

## Observability

Three pillars: logs, metrics, traces.

| Pillar | Stdlib / community |
|---|---|
| **Logs** | `log/slog` — structured, leveled, JSON-able, in stdlib since 1.21. |
| **Metrics** | [`prometheus/client_golang`](https://github.com/prometheus/client_golang) — counters, histograms, expose `/metrics`. |
| **Traces** | [OpenTelemetry-Go](https://opentelemetry.io/docs/instrumentation/go/) — spans, propagation, exporters for Jaeger/Tempo. |

A real service has all three. Add them via middleware so handlers stay clean.

## Dependency injection in Go

Go's culture is **constructor-based DI**:

```go
func New(store store.Store, log *slog.Logger) *Server { ... }
```

The handler struct holds what it needs. Wire everything in `main`. No DI framework required — and most Go authors actively oppose them.

When the dependency graph gets large, [google/wire](https://github.com/google/wire) generates the wiring code at build time. It's not a runtime container — just code-gen. Use sparingly; most services don't need it.

Anti-patterns to avoid:

- **Package-level globals** (`var db *sql.DB`) — tightly couples everything, kills testability.
- **`init()` for setup** — runs at import time, no error handling, untestable.
- **Service locators** — `Get[T]()` style. Hides dependencies.

## Testing

Because dependencies are injected, handlers are unit-testable:

```go
func TestRedirect(t *testing.T) {
    s := server.New(store.NewMemory(), slog.Default())

    key, _ := s.Store().Put("https://example.com")    // expose for test or seed via API
    req := httptest.NewRequest("GET", "/"+key, nil)
    req.SetPathValue("key", key)
    rec := httptest.NewRecorder()

    s.ServeHTTP(rec, req)

    if rec.Code != http.StatusFound {
        t.Fatalf("got %d", rec.Code)
    }
    if rec.Header().Get("Location") != "https://example.com" {
        t.Fatalf("bad location: %q", rec.Header().Get("Location"))
    }
}
```

`net/http/httptest` is built-in: in-memory request/response without binding a real socket.

For integration tests, [`testcontainers-go`](https://golang.testcontainers.org) spins up real Postgres/Redis/etc. in Docker.

## Putting it together

```
              ┌───────────────────────────────────────────┐
              │ cmd/goto/main.go                          │
              │   • load config                           │
              │   • build logger                          │
              │   • new store                             │
              │   • new server (store, log)               │
              │   • wrap with middleware                  │
              │   • http.Server with timeouts             │
              │   • graceful shutdown on SIGTERM          │
              └───────────────────────────────────────────┘
                              │
                              ▼
              ┌────────────────────────┐    ┌────────────────────────┐
              │ internal/server        │───▶│ internal/store         │
              │ • routes               │    │ • Store interface      │
              │ • handlers (methods)   │    │ • Memory implementation│
              │ • middleware           │    │ • (Postgres later)     │
              └────────────────────────┘    └────────────────────────┘
```

That layout — interface in `store`, methods on a struct in `server`, thin `main` — scales from a 500-line side project to a 50k-line monolith. The pieces don't change; you just add more handlers and switch the store.

## Summary

| Topic | Default |
|---|---|
| Layout | `cmd/<binary>/main.go`, `internal/...`. Flatten for tiny apps. |
| Config | Env vars; Viper/koanf if rich |
| Routing | `net/http` mux (1.22+) or chi |
| Logging | `log/slog`, JSON in prod |
| Metrics | Prometheus client + middleware |
| Tracing | OpenTelemetry-Go |
| DI | Constructor injection; no framework |
| Shutdown | SIGTERM + `srv.Shutdown(ctx)` |
| Tests | `httptest`, testcontainers for integration |

This is the recipe for ~95% of Go HTTP services. Cross-reference:

- HTTP server details: [`./01-net-http-server.md`](./01-net-http-server.md)
- Templates (if HTML rendering): [`./02-templates.md`](./02-templates.md)
- Backend architecture context: [`../../Backend/03_Architecture_Scalability/02-scalability-fundamentals.md`](../../Backend/03_Architecture_Scalability/02-scalability-fundamentals.md)
- Microservice patterns: [`../../Backend/04_Microservices/01-microservices-overview.md`](../../Backend/04_Microservices/01-microservices-overview.md)
