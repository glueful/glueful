# Glueful for Go: Founding Design

**Status:** Accepted. Founding design for this repository.
**Date:** 2026-12-03

A Go version of Glueful is worth exploring as a Go-native sibling with a deliberately smaller initial scope. Glueful already contains substantial framework design knowledge that can carry across: API contracts, validation behavior, authentication boundaries, extension lifecycle, and developer tooling.

The case for building it is strategic: a Go version gives Glueful a second, modern cloud backend language, with a single static binary, small containers, low memory use, and high concurrency. The strongest opportunity is **bringing Glueful's integrated API development experience to Go**. Go's performance advantage is a given; the coherent developer experience is what makes it a product.

## Guiding principle: Glueful's product, Go's architecture

The Go version should treat Glueful as the **product specification** (what building an API should feel like), not as the **architecture specification**. Much of Glueful's internal design exists because of how PHP works. Porting that design would bring PHP's constraints into a language that does not have them.

The PHP codebase is therefore a reference for behavior, not structure. For each feature, carry over the **contract**: response envelope shape, validation semantics, authentication rules, pagination format, and OpenAPI output. Redesign the **mechanism** from scratch. Keeping the contracts identical also lets both frameworks serve the same API shapes, which keeps the PHP-versus-Go comparison fair.

To decide which category a feature belongs in, ask: *would Glueful need this if PHP booted once, had generics, and had a compiler?*

### Shaped by PHP: leave behind

| Glueful mechanism | Why PHP needed it | Why Go does not |
|---|---|---|
| Container and service providers | Lazy wiring on every request; no compile-time dependency checks | The application is assembled once at startup, and the compiler checks dependencies |
| Route cache, config cache, command manifest, boot optimizations | PHP-FPM rebuilds the application on every request | The process starts once |
| Request-lifecycle resets | Long-running PHP workers leak state between requests | Per-request state lives in `context.Context` from the outset |
| Attributes and reflection to carry types | No generics, so types travel as metadata | Generics: `func(ctx, In) (Out, error)` is the type information |
| Active Record ORM | PHP's dynamic features make it pleasant | Go practice is SQL-first; Active Record works against the language |
| String event names, array configuration, helpers and global state | Dynamic typing | Typed structs and typed events |
| Composer discovery | Runtime class loading | One compiled binary |

### The product: keep

These are what make Glueful easy to build with, and the Go version must deliver all of them:

- One consistent response envelope and error format across the API.
- Typed input with validation and an automatic 422, without hand-written checks.
- OpenAPI generated from code, never written by hand.
- Authentication, permissions, and scopes as one connected system.
- Field selection, pagination, and filtering conventions.
- Migrations, queues, and a scheduler included.
- A CLI that scaffolds projects and resources.
- Reusable domain modules (users, tenancy, commerce), so applications start well ahead.
- Secure defaults: rate limiting, trusted-proxy handling, hardened JWT verification.

## Why Go fits

- **API servers and workers:** Go's concurrency model suits handling requests and background work.
- **Typed API contracts:** Glueful's existing [request DTO design](https://github.com/glueful/framework/blob/main/docs/REQUEST_DTOS.md) provides a strong foundation for typed handlers, validation, and OpenAPI generation.
- **Shared infrastructure:** Go's `sql.DB` already manages a connection pool and supports concurrent use, reducing some infrastructure the framework would need to build. See [Managing connections](https://go.dev/doc/database/manage-connections).

## Architectural direction

Go's own guidance emphasizes that effective Go programs follow the language's idioms rather than translating another language's architecture. See [Effective Go](https://go.dev/doc/effective_go). Applying the guiding principle gives five design directions.

### 1. Organize the framework around typed operations, not a container

In PHP Glueful, the framework boot is the center. In Go, the center is one typed declaration per endpoint:

```go
glueful.Post(api, "/orders", createOrder,
    glueful.Scope("orders:write"),
    glueful.Summary("Create an order"))

func createOrder(ctx context.Context, in CreateOrderInput) (*OrderOutput, error)
```

From that declaration the framework derives routing, binding, validation, the authorization check, the OpenAPI operation, the response envelope, and error mapping. This delivers Glueful's DTO and attribute experience through generics rather than reflection over attributes.

### 2. Make data access SQL-first

Pair a query builder for the dynamic parts (filters, sorting, pagination, field selection) with typed queries for everything else, in the style of sqlc: developers write SQL and get typed Go functions. This matches Go practice and is faster and more explicit than an ORM. A custom ORM is out of scope.

### 3. Use code generation where PHP used runtime magic

`glueful make resource orders` generates the handler, input and output types, migration, queries, and a test. Go developers accept generated code they can read; they resist runtime behavior they cannot see.

### 4. Ship a toolkit with an opinionated starter, not a closed framework

Each package (`glueful/api`, `glueful/auth`, `glueful/db`, `glueful/queue`) works on its own with plain `net/http`. The `glueful new` starter and the CLI provide the batteries-included experience. Go developers are wary of frameworks they cannot adopt partially, and this lowers that barrier.

### 5. Define "easy" in Go's terms

In PHP, easy means conventions that act on the developer's behalf. In Go, easy means few concepts, a readable `main`, mistakes caught at compile time, and fast tests. The goal is unchanged — from idea to a working, documented, secure API in very little time — but it is reached with tools Go developers trust.

### Adopted patterns

These patterns are established in Go backend projects and are adopted here.

| Pattern | How it works | Use in Glueful Go |
|---|---|---|
| Standalone tool packages | Router, hooks, cron, store, mailer, filesystem, and security utilities are separate packages, each usable alone | The toolkit direction: every package works without the rest |
| Thin router over `http.ServeMux` | A few hundred lines add route groups and middleware on top of the standard mux | The routing layer |
| One generic hook type | A single `Hook[T]` with an `e.Next()` chain, priorities, and handler ids | Lifecycle hooks and domain events (see [Extension model](#extension-model)) |
| Extensions as a `Register` function | A package exposes `Register(app, Config)` and `MustRegister`, called from `main` | The extension model |
| Transaction-scoped handle | The transaction callback receives a handle, and every call on it runs in the transaction | `db.Tx(ctx, func(tx DB) error)`, so the transaction is visible in the code |
| One API error type | Handlers return `error`; one type carries status, message, and data | Handlers return `error`, mapped in one place to Glueful's error envelope |
| Table-driven API scenarios | A scenario declares method, URL, body, expected status, expected content, and which hooks fired | The Go runner for the conformance fixtures |
| Realtime over server-sent events | A small subscriptions broker pushes updates over plain HTTP, with no WebSocket dependency | An optional realtime package |
| The binary is the CLI | Starting the application runs its root command (`serve`, `migrate`, and others) | `./app serve`, `./app migrate up` |
| Framework-owned cron | A cron expression parser and runner written against the standard library only | No cron dependency |
| Panic-safe goroutines | Helpers recover from panics in background goroutines | A helper for background work |
| `encoding/json/v2` | The current standard library JSON package | Used from the start |

Typed operations remain the default. A lower-level handler that receives the request and response is the escape hatch for file streaming and server-sent events.

## Request isolation

The biggest technical change would be request isolation. The current request lifecycle hooks in [`src/Framework.php`](https://github.com/glueful/framework/blob/main/src/Framework.php) reset authentication and request caches between requests. A Go server handling overlapping requests needs those values owned by each request from the outset.

Application services can be shared where safe; current-user state and request caches need explicit isolation.

## Extension model

In Go, extending a framework means adding a package that the application imports and wires up in `main`. The framework does not discover extensions at runtime.

### A `Register` function and lifecycle hooks

An extension is a Go package with a `Register` function. `Register` receives the application and the extension's typed configuration, binds handlers to the application's lifecycle hooks, and returns a value that other extensions can depend on.

```go
package users

//go:embed migrations/*.sql
var migrations embed.FS

func Register(app *glueful.App, cfg Config) (*Users, error) {
    u := &Users{db: app.DB(), cfg: cfg}

    app.Migrations().Add("users", migrations)
    app.Commands().Add(u.commands()...)

    app.OnServe().BindFunc(func(e *glueful.ServeEvent) error {
        u.routes(e.Router)
        return e.Next()
    })

    return u, nil
}
```

The application exposes a small set of lifecycle hooks:

| Hook | Fires | Typical use |
|---|---|---|
| `OnBootstrap()` | After configuration and the database are ready | Validate configuration, warm caches |
| `OnServe()` | Before the HTTP server starts, with the router | Register routes and middleware |
| `OnTerminate()` | On shutdown | Flush and release resources |

Queue jobs and scheduled tasks are registered on the application in the same way and run in the same binary. The names in these examples are illustrative.

Every hook is one generic type:

```go
type Hook[T Event] struct { /* ... */ }

func (h *Hook[T]) BindFunc(fn func(e T) error) string // returns an id for Unbind
func (h *Hook[T]) Bind(handler *Handler[T]) string    // explicit Id and Priority
func (h *Hook[T]) Unbind(ids ...string)
func (h *Hook[T]) Trigger(e T) error
```

A handler calls `e.Next()` to continue the chain. Code before that call runs before later handlers, code after it runs after them, and returning an error without calling `Next` stops the chain. One primitive therefore covers "before", "after", and "abort". Extensions expose their own domain events as hooks of the same type.

`App` stays small: the lifecycle hooks, the registries for migrations, commands, jobs, and schedules, and shared infrastructure such as the database and logger. It is not a service locator. Dependencies between extensions are passed as values.

### Explicit wiring, with dependencies passed as values

```go
func main() {
    app := glueful.New(config.MustLoad())

    u := users.MustRegister(app, users.Config{ /* ... */ })
    t := tenancy.MustRegister(app, tenancy.Config{Users: u})
    commerce.MustRegister(app, commerce.Config{Tenancy: t})

    if err := app.Start(); err != nil {
        log.Fatal(err)
    }
}
```

`app.Start()` runs the application's command line, so the compiled binary is also the CLI (`./app serve`, `./app migrate up`).

- **No container.** An extension's dependencies are fields of its `Config`, so a missing dependency is a compile error rather than a boot-time failure.
- **No priority constants.** An extension cannot be registered before the extensions it depends on, because it needs the values they return. Registration order sets migration and hook order. A handler can set an explicit `Priority` in the rare case that needs it.
- **Failures are explicit.** `Register` and every hook handler return an `error`, so the application fails clearly at startup rather than silently skipping later extensions.

### Conventions

- **Contracts in a separate, stable module.** Shared interfaces such as `auth.UserProvider`, `mail.Sender`, `storage.Disk` and `queue.Dispatcher` live in a small module that rarely changes, as `glueful/contracts` does today. Extensions depend on contracts, not on each other's concrete types.
- **Standard Go types at the boundaries.** Middleware is `func(http.Handler) http.Handler`, handlers adapt to `http.Handler`, database access uses `*sql.DB` or a pgx pool, logging uses `*slog.Logger`, and lifecycle uses `context.Context`. Third-party Go libraries then work without adapters. Background workers run under `golang.org/x/sync/errgroup`, so one failing worker shuts the application down cleanly.
- **Typed configuration per module.** Each module takes its own `Config` struct or functional options, not keys read from a global configuration. Disabling a module means not registering it, which replaces the `capabilities.php` switchboard.
- **Typed events.** An extension exposes each event as a `Hook[T]` (for example `shop.OnOrderPaid().BindFunc(func(e *commerce.OrderPaidEvent) error { ...; return e.Next() })`, where `shop` is the value `commerce.Register` returned). Listeners are type-checked, so renaming an event is a compile error rather than a silent no-op.
- **Go module versioning.** Extensions are ordinary Go modules with semver tags. A breaking change uses a `/v2` import path, so major versions can coexist during upgrades.
- **Avoid `init()` self-registration** (the `import _ "github.com/lib/pq"` pattern) except for database drivers. It hides configuration and ordering. Migrations are registered inside `Register`, not from `init()`.

### Installing extensions

A Go application is a single compiled binary, and the `plugin` package is not practical to rely on, so extensions cannot be installed into a running application. The in-admin installer has no direct equivalent. The closest Go precedents generate the wiring and rebuild:

- **xcaddy** builds a custom Caddy binary from `--with <module>` flags.
- **The OpenTelemetry Collector Builder** reads a manifest of components, generates `components.go`, and builds.

For Glueful, a `glueful add <module>` command would run `go get`, regenerate a checked-in `modules_gen.go` that holds the explicit `Register(...)` calls, and rebuild. The wiring stays visible and reviewable, and installation remains a single command.

### Mapping from Glueful PHP

| Glueful PHP | Go |
|---|---|
| `ServiceProvider::services()` | The extension's `Register(app, Config)` function and the value it returns |
| `boot()` | A handler bound to `app.OnBootstrap()` |
| `loadRoutesFrom()` | A handler bound to `app.OnServe()`, which receives the router |
| `extra.glueful.migrations` | `app.Migrations().Add(...)` with an `embed.FS` |
| Console commands | `app.Commands().Add(...)`; the application binary is the CLI |
| Queue workers and scheduler | Jobs and schedules registered on the application, run in the same binary under errgroup |
| Events and listeners | Typed `Hook[T]` values exposed by the extension that owns the event |
| `glueful/contracts` | A separate Go module of small interfaces |
| Composer discovery and `capabilities.php` | Explicit `Register` calls in `main`, or a generated `modules_gen.go` |
| In-admin installer | `glueful add`: `go get`, regenerate wiring, rebuild |

## Libraries

Go's standard library covers the core of a framework like Glueful: HTTP, routing, JSON, structured logging, cryptographic primitives, the SQL interface, and testing. It does not include database drivers, Redis, JWT, or S3 clients. The realistic target is **the standard library, `golang.org/x` packages, and about 8–10 selected dependencies**, several of which are needed only for particular backends.

The target is Go 1.27 or later, for method and path-variable routing in `ServeMux`, `log/slog`, `os.Root`, `crypto/hkdf`, `testing/synctest`, and `encoding/json/v2`.

| Glueful area | Standard library | Additional package |
|---|---|---|
| HTTP and routing | `net/http`: `ServeMux` patterns such as `GET /users/{id}` with `r.PathValue("id")`; middleware as `func(http.Handler) http.Handler`; `http.Server.Shutdown` with `os/signal` for graceful shutdown | None. The framework adds a thin layer for route groups, named routes, and middleware stacks. |
| Request/response DTOs and serialization | `encoding/json/v2`, generics for typed handlers (`func(ctx, In) (Out, error)`), `reflect` for binding | None |
| Validation | `reflect` with struct tags for a framework-owned rules engine | Optional: `go-playground/validator/v10`. A framework-owned engine keeps rule names consistent with Glueful. |
| OpenAPI | `reflect` over handler input and output types | None if the generator is framework-owned. Optional: `getkin/kin-openapi` for spec types and validation. |
| Database and query builder | `database/sql` (pooling, transactions, `context` cancellation) | Drivers: `jackc/pgx/v5`, `go-sql-driver/mysql`, `modernc.org/sqlite` (pure Go, no cgo). The query builder is framework-owned. |
| Migrations and schema builder | `database/sql`, `embed` to bundle `.sql` files into the binary | None if the schema builder is ported. Optional: `pressly/goose`. |
| Authentication | `crypto/hmac`, `crypto/sha256`, `crypto/ed25519`, `crypto/subtle`, `crypto/rand` | Password hashing: `golang.org/x/crypto/argon2` or `bcrypt`. JWT: `golang-jwt/jwt/v5`. |
| Encryption | `crypto/aes` and `crypto/cipher` (GCM), `crypto/hkdf` | None |
| Permissions and entitlements | Plain Go | None |
| Cache | `sync`, `sync.Map` for in-process caching | Redis: `redis/go-redis/v9` |
| Locks | `sync.Mutex` within one process | Distributed: Postgres advisory locks through `database/sql`, or Redis |
| Queue and tasks | Goroutines, channels, and `context` for worker pools | Postgres backend: `riverqueue/river` or a framework-owned `SELECT … FOR UPDATE SKIP LOCKED` queue. Redis backend: go-redis. |
| Scheduler | `time.Ticker` and a framework-owned cron expression parser | None |
| Events | Plain Go: a generic `Hook[T]` with `sync` | None |
| Logging | `log/slog` | None. Rotation belongs to the platform, or use `natefinch/lumberjack`. |
| Observability | `runtime/metrics`, `net/http/pprof`, `expvar` | Tracing and metrics: `go.opentelemetry.io/otel`; optionally the Prometheus client |
| Notifications (email) | `net/smtp` exists but is frozen and limited | `wneessen/go-mail` |
| Storage and uploads | `os`, `io`, `os.Root` (prevents path escapes), `mime/multipart` | S3: `aws-sdk-go-v2` or `minio-go` |
| Rate limiting and security | `net/netip` for trusted-proxy and client-IP handling | `golang.org/x/time/rate` |
| Configuration | `os.Getenv` and typed configuration structs | None. Add `gopkg.in/yaml.v3` only for file-based configuration. |
| Console and CLI | `flag`, `text/template` for scaffolding. The application binary is the CLI. | Optional: `spf13/cobra` for subcommands and help output |
| Testing | `testing`, `net/http/httptest`, `testing/synctest` (fake time for queue and scheduler tests), and table-driven API scenarios | Optional: `testify` |
| UUIDs | Version 4 needs only `crypto/rand` | `google/uuid` for version 7 |
| Container and service providers | Not needed: explicit constructors and an `App` struct assembled in `main` | None. Avoid dependency-injection frameworks. |

A first milestone targeting Postgres needs only:

```
github.com/jackc/pgx/v5
github.com/golang-jwt/jwt/v5
golang.org/x/crypto           // argon2
golang.org/x/time             // rate
```

Everything else can use the standard library initially. Completing the first application adds an S3 client, a mail library, and push delivery to FCM and APNs, both of which are HTTP APIs. Redis and OpenTelemetry are added when a project needs them. That is a considerably smaller dependency tree than the current Composer stack.

## Maintenance and performance considerations

Offering Glueful in a second, modern cloud backend language is a sufficient strategic reason to build a Go version, and the guiding principle settles how to build it.

The Go version is built first as a tool for its author's own projects, in the same way Glueful was, and is published as open source from the start. Adoption by other developers is welcome but is not a success criterion, so it does not gate the work. What remains is keeping the cost of two frameworks in proportion to their use.

### Performance is not an open question

For API workloads, Go will handle more requests per server than PHP under any PHP runtime. PHP-FPM, FrankenPHP, and RoadRunner each serve one request per worker at a time, so a worker waiting on the database serves nobody else. Go parks a waiting goroutine and reuses the thread for other requests, so one process holds thousands of requests in flight with a small amount of memory each. Swoole-style coroutine runtimes narrow this gap, but they require the whole codebase and its dependencies to be coroutine-safe.

Two limits still apply in either language: a database-bound request takes as long as its queries do, and the database connection pool caps throughput. Benchmarks therefore quantify the gain, for capacity planning and for publishing numbers. They do not decide whether to build.

### Resolved by the architectural direction

- **Go developers' wariness of frameworks.** A toolkit with an opinionated starter, whose packages each work with plain `net/http`, addresses this directly.
- **Request isolation.** Per-request state lives in `context.Context` from the outset, so the problem does not arise.
- **Inheriting PHP's constraints.** Porting the PHP architecture would have carried them over; the guiding principle rules that out.
- **The in-admin extension installer.** Its absence is an accepted trade-off, replaced by `glueful add` and a rebuild.

### Partly addressed

- **Differentiation from existing Go libraries.** The direction names Glueful's edge: one integrated system of authentication, permissions, response envelope, pagination, migrations, queues, CLI, and domain modules. Typed operations and SQL-first data access alone overlap substantially with existing libraries such as Huma and sqlc. The advantage comes from the integration and the domain modules. Because adoption is not a goal of the first version, the test is practical: the framework should make the author's own Go projects faster to build than assembling those libraries by hand.

### Managed by scope

- **Maintaining two frameworks.** Because every mechanism is redesigned, no code carries over, only contracts and design knowledge. Glueful already spans authentication, databases, queues, storage, permissions, notifications, extensions, and considerable CLI tooling, and feature parity would be a substantial second commitment. Three things keep the cost in proportion:
  - **Scope follows need.** There is no parity goal. A feature or extension (users, tenancy, commerce, payvia) gets a Go version when a real project needs it.
  - **AI-assisted development** lowers the cost of writing, porting, and testing code in both languages. It does not remove the author's own time for design decisions, review, releases, and security fixes that must land in two places.
  - **The conformance suite** keeps the shared contracts aligned without manual comparison.

### Introduced by the architectural direction

- **Contract drift.** If contracts are the only thing the two frameworks share, they will diverge unless something enforces them. The remedy is a **language-neutral conformance suite**: HTTP fixtures covering response envelope shape, validation errors, authentication failures, pagination, and OpenAPI output, run by both frameworks in CI. The suite also guarantees that the PHP and Go implementations used for performance comparison serve identical APIs.
- **Design time.** Designing each mechanism from scratch is slower than porting it. The first milestone's schedule should account for this.

## First milestone

The first application is a real one: an existing application with a mobile client, currently served by a Glueful PHP API. It was chosen for four reasons:

- **Size.** It is small enough to port in stages, and it uses a handful of Glueful extensions rather than the whole ecosystem.
- **Workloads that suit Go.** It fans out notifications to many recipients and moves media through the application. These are the cases where goroutines and in-process workers help most.
- **Existing tests.** Its API test suite seeds the conformance fixtures.
- **A real consumer.** Its mobile client exercises the Go version from the start.

Applications that depend on the larger extensions (commerce, tenancy, subscriptions, payments) come later, once those extensions have Go versions.

The application needs more of the framework than a minimal example would, so the milestone is delivered in two stages.

### Stage 1: core and a working slice

1. Configuration, startup, and graceful shutdown.
2. Routing and middleware compatible with standard Go HTTP handlers.
3. Typed input/output, validation, consistent errors, and OpenAPI.
4. JWT authentication with email one-time codes, on Postgres.
5. Cursor pagination, the application's core read and write endpoints, and blob upload to S3-compatible storage.
6. A small CLI that scaffolds an application and runs migrations.
7. A language-neutral conformance suite for the endpoints in this stage: HTTP fixtures covering response envelope shape, validation errors, authentication failures, pagination, and OpenAPI output. PHP Glueful is the reference implementation, so the fixtures are captured from its current behavior and the Go application is built to pass them. Both run the suite in CI.

### Stage 2: the rest of the application

1. A queue and scheduler in the same binary, with notification fan-out moved to background workers.
2. Push notifications (FCM and APNs) and email.
3. Rate limits and idempotency keys.
4. Roles and permissions for the admin routes.
5. Image variants and ranged media downloads.
6. The remaining endpoints, with conformance fixtures for each.

Use the application to evaluate development effort and deployment, and to quantify memory use, throughput, and tail latency against the PHP application. The conformance suite guarantees that both serve the same API contract, so the numbers are comparable.

## Recommendation

Build it. The first milestone is the first deliverable, not a test of whether to continue, and it is a real application rather than a synthetic example. After that, the framework grows by need: each feature and extension is added when a project calls for it.

Publish it as open source from the start, so anyone who finds it useful can adopt it and contribute.

The existing framework design is a substantial head start. Its contracts carry over through the conformance suite, and its mechanisms are redesigned for Go.
