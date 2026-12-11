# Glueful for Go

A toolkit for building APIs in Go, with typed operations, authentication, migrations, queues, and OpenAPI generated from code.

> **Status: early development.** Nothing here is usable yet. The design is in [docs/DESIGN.md](docs/DESIGN.md).

## What this is

Glueful for Go brings the developer experience of [Glueful](https://github.com/glueful/framework), the PHP API framework, to Go.

It keeps Glueful's contracts: the response envelope, validation behavior, authentication rules, pagination format, and OpenAPI output. It redesigns every mechanism for Go rather than porting the PHP architecture.

- **Typed operations.** One declaration per endpoint drives routing, input binding, validation, authorization, and the OpenAPI entry.
- **SQL-first data access.** A query builder for dynamic filters and pagination, and typed queries for everything else.
- **Standard library first.** Built on `net/http`, compatible with standard middleware, with few dependencies.
- **Explicit extensions.** An extension is a Go package registered in `main`. Nothing is discovered at runtime.
- **One binary.** The HTTP server, queue workers, scheduler, and command line ship as a single executable.

## Requirements

Go 1.27 or later.

## License

MIT. See [LICENSE](LICENSE).
