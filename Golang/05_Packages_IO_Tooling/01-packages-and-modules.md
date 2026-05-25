# 5.1 — Packages and Modules

> A **package** is Go's unit of code organization — a directory of `.go` files sharing a namespace. A **module** is a collection of packages with a versioned dependency graph, declared in `go.mod`. Modern Go is module-based; understand both.

## Package basics

Every `.go` file declares its package:

```go
package main      // for executables
package mypkg     // for libraries
```

A directory can have only one package — all files in `/path/to/foo/` declare `package foo`.

### Importing

```go
import "fmt"
import "net/http"

// Or grouped
import (
    "fmt"
    "net/http"
    "github.com/me/mylib"
)
```

The string is the **import path**. For stdlib: short (`fmt`, `net/http`). For third-party: URL-style (`github.com/...`).

### Using imported names

```go
import "fmt"
fmt.Println("hello")          // package-qualified
```

You always qualify with the package name (the last segment of the import path, unless aliased).

### Aliasing imports

```go
import (
    "fmt"
    
    f "fmt"                              // alias
    mylog "github.com/me/logging"        // different name from package
    _ "github.com/lib/pq"                // import for side-effects only
    . "math"                              // dot import — bring names into local scope; avoid
)
```

- **Alias**: when two packages have the same name; rename one.
- **Underscore**: side-effect import (init() runs); used for database drivers, image format support.
- **Dot import**: brings names into local scope without qualification. Avoid except in tests.

## Visibility

Identifiers are exported (visible from other packages) if their first letter is uppercase:

```go
package mypkg

var Exported int      // visible from other packages
var private int       // package-only

func Public() {}      // exported
func internal() {}    // package-only

type User struct {    // exported
    Name string       // exported field
    age  int          // package-private field
}
```

This applies to types, variables, constants, functions, methods, and struct fields.

## Documentation

Comments immediately preceding an identifier are its **doc comment**:

```go
// User represents a registered user of the system.
// It includes profile and authentication data.
type User struct {
    ID   int
    Name string
}

// NewUser creates a new User with the given name.
// The ID is auto-generated.
func NewUser(name string) *User {
    return &User{Name: name}
}
```

Tools:
- `go doc User` shows the doc comment.
- `pkg.go.dev` displays these for public packages.

Idiomatic doc comments start with the identifier's name, use complete sentences.

## Package conventions

### Directory structure

```
github.com/me/myproject/
├── go.mod
├── go.sum
├── main.go              package main
├── internal/
│   └── auth/
│       └── auth.go      package auth (only importable from this module)
├── pkg/
│   └── utils/
│       └── utils.go     package utils (intended for external use)
├── cmd/
│   └── server/
│       └── main.go      package main — a binary
└── api/
    └── handler.go       package api
```

### `internal/` convention

Packages under `internal/` are only importable from within the same module:

```
myproject/internal/auth     ← can only be imported by myproject/...
```

Useful for hiding implementation details from external consumers of your library.

### `cmd/` for binaries

Multi-binary projects put each binary under `cmd/<name>/main.go`:

```
cmd/
├── server/main.go
├── worker/main.go
└── cli/main.go
```

Each is its own `package main` and produces a separate executable.

## Modules

A **module** is a versioned bundle of packages. Defined by `go.mod`:

```
module github.com/me/myproject

go 1.22

require (
    github.com/gorilla/mux v1.8.0
    github.com/lib/pq v1.10.7
)
```

The first line is the **module path** — the import prefix for packages in this module.

### Creating a module

```bash
mkdir myproject && cd myproject
go mod init github.com/me/myproject
```

Creates `go.mod`. Now any subdirectory can be a package importable as `github.com/me/myproject/subdir`.

### Adding a dependency

```bash
go get github.com/gorilla/mux
go get github.com/gorilla/mux@v1.8.0   # specific version
```

Updates `go.mod` and `go.sum` (cryptographic checksums of dependencies).

Or just `import` it in your code and run `go mod tidy` — Go fetches missing deps and removes unused ones.

### Updating dependencies

```bash
go get -u                 # update all to latest minor/patch
go get -u ./...           # all in module
go get github.com/x/y@v2.0.0  # specific version
go mod tidy               # clean up; remove unused
```

### Vendoring (optional)

```bash
go mod vendor
```

Copies all dependencies into a `vendor/` directory. Builds use these instead of the module cache. Useful for reproducible builds, working offline, or systems without internet.

## Versioning

Go modules follow **semantic versioning**: `vMAJOR.MINOR.PATCH`.

- `v0.x.x`: pre-release; API may change.
- `v1.x.x`: stable; breaking changes only on major bump.
- `v2.x.x` and above: must change the import path (`github.com/me/lib/v2`).

```go
import "github.com/me/lib/v2"
```

The `/v2` suffix is mandatory for major version 2+.

### Special version forms

- `v1.0.0-rc.1` — release candidate.
- `v0.0.0-20240515123456-abc123def456` — pseudo-version for commits without tags.
- `latest` — most recent tagged release.
- `master` — current state of master branch.

## Go workspaces

For working with multiple modules together:

```bash
go work init
go work use ./mymodule1 ./mymodule2
```

Creates `go.work` listing local modules. When building, Go uses local copies instead of fetching from registry.

Useful when you're developing a library and an application that uses it simultaneously.

## Build tags

For conditional compilation:

```go
//go:build linux
package mypkg

// This file only compiles on Linux
```

Or for specific use:

```go
//go:build integration
// This file only included if you run `go test -tags=integration`
```

## Useful go commands

```bash
go build              # compile current package
go install            # compile and install binary to $GOPATH/bin
go run main.go        # compile + run, no binary saved
go test ./...         # test all packages recursively
go test -v ./pkg      # verbose test of one package
go test -race ./...   # with race detector
go fmt ./...          # format all Go files
go vet ./...          # static analysis
go doc fmt.Println    # show docs
go list -m all        # list all module dependencies
go mod tidy           # clean up dependencies
go mod why pkg        # explain why pkg is in go.mod
```

## Third-party tools worth knowing

- `golangci-lint` — multi-linter, used in most production codebases.
- `gopls` — language server, powers IDE features.
- `go test -coverprofile=cover.out` then `go tool cover -html=cover.out` — visualize test coverage.
- `dlv` (Delve) — debugger.

## Common dependency-management gotchas

### `replace` directive

Override a dependency for local development:

```
replace github.com/me/lib => ../lib
```

Now imports of `github.com/me/lib` use your local checkout. Used for cross-module development.

### `go.sum` integrity

The `go.sum` file contains cryptographic hashes of every dependency. Don't manually edit. `go mod tidy` keeps it in sync.

### Major version bumps

Going from v1 to v2 is **not transparent**. You change the import path (`github.com/x/y/v2`). All consumers must update.

## Quick reference

```bash
# Start a module
go mod init github.com/me/proj

# Add deps
go get github.com/x/y
go mod tidy

# Use in code
import "github.com/x/y"

# Build / run
go build
go run .
go test ./...
```

Idioms:
- One package per directory.
- Lowercase package name; matches the directory name.
- `internal/` for module-private packages.
- `cmd/` for binaries.
- Doc comments on every exported identifier.

Next: IO and files.
