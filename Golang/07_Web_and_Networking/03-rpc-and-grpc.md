# 7.3 — RPC and gRPC

> Go has a built-in `net/rpc` package — rarely used today. The modern default for service-to-service communication is **gRPC**: HTTP/2 + Protocol Buffers, with streaming, deadlines, and code generation across 10+ languages.

## The old way: `net/rpc`

The stdlib `net/rpc` package exposes Go methods over the network using the `gob` encoding (Go-specific binary format):

```go
// server
type Args struct{ A, B int }
type Calculator struct{}

func (c *Calculator) Multiply(args *Args, reply *int) error {
    *reply = args.A * args.B
    return nil
}

func main() {
    rpc.Register(new(Calculator))
    rpc.HandleHTTP()
    l, _ := net.Listen("tcp", ":3001")
    http.Serve(l, nil)
}

// client
client, _ := rpc.DialHTTP("tcp", "localhost:3001")
args := &Args{7, 8}
var reply int
client.Call("Calculator.Multiply", args, &reply)   // reply = 56
```

It works. It's also:

- **Go-to-Go only** (gob is not portable).
- No streaming.
- No deadlines / cancellation.
- No middleware story.
- Not really maintained — frozen by the Go team.

Use it for toy code or quick Go-to-Go pipes inside a single binary's tests. For anything else, gRPC.

There's also `net/rpc/jsonrpc` which uses JSON over the same machinery — interoperable but ancient. Use [JSON-RPC 2.0](https://www.jsonrpc.org/specification) over HTTP via [`gorilla/rpc`](https://github.com/gorilla/rpc) if you specifically need JSON-RPC.

## The modern default: gRPC

gRPC = HTTP/2 transport + Protocol Buffers (protobuf) schema + code generation. Built by Google, used everywhere from Kubernetes internals to fintech backends.

```
                    ┌───────────────────────────────────┐
                    │  .proto file (schema, language-   │
                    │   neutral)                        │
                    └────────────┬──────────────────────┘
                                 │  protoc + plugins
                  ┌──────────────┴──────────────┐
                  ▼                             ▼
         ┌────────────────┐            ┌────────────────┐
         │  Go server stub │           │  Go client stub │
         │  (generated)    │           │   (generated)   │
         └────────────────┘            └────────────────┘
                 ▲                              │
                 │      HTTP/2 + protobuf       │
                 └──────────────────────────────┘
```

### Define the service in `.proto`

```protobuf
syntax = "proto3";

package calc.v1;
option go_package = "example.com/calc/v1;calcv1";

service Calculator {
  rpc Multiply(MultiplyRequest) returns (MultiplyResponse);
  rpc Stream(StreamRequest) returns (stream Update);   // server streaming
}

message MultiplyRequest { int64 a = 1; int64 b = 2; }
message MultiplyResponse { int64 result = 1; }
message StreamRequest { string topic = 1; }
message Update { string payload = 1; int64 seq = 2; }
```

Each field has a **tag number** (`= 1`, `= 2`). Tags are wire-format identifiers; renaming a field is safe, renumbering is not.

### Generate Go code

```bash
protoc --go_out=. --go_opt=paths=source_relative \
       --go-grpc_out=. --go-grpc_opt=paths=source_relative \
       calc/v1/calc.proto
```

This produces `calc.pb.go` (messages) and `calc_grpc.pb.go` (service stubs).

Modern projects use [Buf](https://buf.build) instead of raw `protoc`:

```yaml
# buf.gen.yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/go
  - remote: buf.build/grpc/go
```

Then `buf generate`. Buf also lints schemas and detects breaking changes in CI.

### Implement the server

```go
type calcServer struct {
    calcv1.UnimplementedCalculatorServer   // embed for forward compat
}

func (s *calcServer) Multiply(ctx context.Context, req *calcv1.MultiplyRequest) (*calcv1.MultiplyResponse, error) {
    return &calcv1.MultiplyResponse{Result: req.A * req.B}, nil
}

func main() {
    l, _ := net.Listen("tcp", ":50051")
    s := grpc.NewServer()
    calcv1.RegisterCalculatorServer(s, &calcServer{})
    s.Serve(l)
}
```

### Implement the client

```go
conn, _ := grpc.NewClient("localhost:50051",
    grpc.WithTransportCredentials(insecure.NewCredentials()))
defer conn.Close()

c := calcv1.NewCalculatorClient(conn)

ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

resp, err := c.Multiply(ctx, &calcv1.MultiplyRequest{A: 7, B: 8})
// resp.Result == 56
```

Every gRPC call takes a `context.Context` — built-in deadlines, cancellation, and metadata propagation. Compare to `net/rpc` where you'd have to roll all of that yourself.

## HTTP/2 and streaming

gRPC rides HTTP/2, which gives you:

- **Multiplexed streams** over one TCP connection — no head-of-line blocking like HTTP/1.
- **Bidirectional streaming** — both sides can send messages at any time.
- **Header compression** (HPACK).

Four call patterns:

| Pattern | `.proto` syntax | Use case |
|---|---|---|
| Unary | `rpc M(Req) returns (Resp)` | Normal request/response |
| Server streaming | `rpc M(Req) returns (stream Resp)` | Live feeds, paged results |
| Client streaming | `rpc M(stream Req) returns (Resp)` | File upload, batch ingest |
| Bidirectional | `rpc M(stream Req) returns (stream Resp)` | Chat, real-time sync |

Streaming example (server-side):

```go
func (s *calcServer) Stream(req *calcv1.StreamRequest, stream calcv1.Calculator_StreamServer) error {
    for i := 0; i < 10; i++ {
        if err := stream.Send(&calcv1.Update{Seq: int64(i), Payload: "tick"}); err != nil {
            return err
        }
        time.Sleep(time.Second)
    }
    return nil
}
```

Client consumes via `Recv()` in a loop until `io.EOF`.

## Interceptors — gRPC middleware

```go
func logUnary(ctx context.Context, req any, info *grpc.UnaryServerInfo, h grpc.UnaryHandler) (any, error) {
    start := time.Now()
    resp, err := h(ctx, req)
    slog.Info("rpc", "method", info.FullMethod, "dur", time.Since(start), "err", err)
    return resp, err
}

s := grpc.NewServer(grpc.UnaryInterceptor(logUnary))
```

Chains: [go-grpc-middleware](https://github.com/grpc-ecosystem/go-grpc-middleware) provides recovery, auth, retry, prometheus metrics, OpenTelemetry tracing.

## Connect — the modern alternative

[Connect-Go](https://connectrpc.com) (from Buf) speaks gRPC's wire format but also serves the same handlers over plain HTTP/1.1 + JSON. Big wins:

- Browsers can call your services without grpc-web proxy.
- `curl` works.
- Same `.proto`, same generated code shape, fewer infra dependencies.

For new services in 2026, Connect is often the better pick than vanilla gRPC unless you specifically need gRPC's wire compatibility.

## REST vs gRPC vs GraphQL

The eternal question.

| Style | Wire | Schema | Best for |
|---|---|---|---|
| **REST** | HTTP/1 or 2, JSON | Loose (OpenAPI optional) | Public APIs, browsers, third-party integrations |
| **gRPC** | HTTP/2, protobuf | Strict (`.proto`) | Internal service-to-service, polyglot backend |
| **GraphQL** | HTTP, JSON | Strict (SDL) | Aggregating APIs, mobile clients with varying needs |

Rules of thumb:

- **External API for arbitrary consumers** → REST (JSON, OpenAPI). Easy to debug, easy to cache via CDN, every client supports it.
- **Internal microservice calls** → gRPC or Connect. Typed, fast, streaming, deadlines.
- **Mobile/web frontend pulling data from many backend services** → GraphQL or BFF (backend-for-frontend) over REST. GraphQL solves the over-fetching / under-fetching problem.
- **Real-time pub/sub** → not RPC at all. Use Kafka, NATS, or WebSockets.

You can absolutely mix: gRPC internally, REST or GraphQL at the edge, gateway translates.

## When NOT to use RPC at all

RPC is **synchronous request/response**. If your call doesn't fit that shape, RPC is the wrong tool:

- **Fire-and-forget** → message queue (Kafka, RabbitMQ, NATS).
- **Long-running jobs** → enqueue, return job ID, poll or webhook.
- **Broadcast** → pub/sub.
- **Cross-cutting events** (X happened, anyone interested can react) → event bus.

A common newbie mistake: every interaction is RPC. Then a downstream is slow and your upstream falls over. Async + queues decouple.

## Summary

| Tool | When |
|---|---|
| `net/rpc` | Almost never. Go-to-Go toys. |
| gRPC | Default for internal service-to-service. |
| Connect | gRPC's developer experience + HTTP/JSON compatibility. Prefer for new services. |
| REST | Public APIs, browser clients, debuggability. |
| GraphQL | Aggregation, frontend-driven queries. |
| Message queues | Async, decoupled, broadcast. |

Generate code, don't write it. Set deadlines on every call. Treat protobuf field numbers as forever.

Next: the HTTP client side.
