---
name: go-best-practices
description: Go best practices for idiomatic code, error handling, concurrency, interfaces, testing, performance, project layout, security, and database access. Use when writing, reviewing, or refactoring Go code, choosing between language features or standard-library APIs, designing packages and interfaces, debugging concurrency or performance issues, or modernizing a Go codebase. Triggers on `go.mod`, `*_test.go`, goroutines, channels, `context.Context`, `database/sql`, and Go version upgrades.
license: MIT
metadata:
  version: "1.0.0"
---

# Go Best Practices

Idiomatic, production-oriented Go guidance. Repository conventions, the `go` directive in `go.mod`, and configured linters take precedence.

## When to Apply

- Writing or modifying `.go` files
- Reviewing a Go diff or designing a package API
- Choosing between channels, mutexes, atomics, or `errgroup`
- Handling errors, cancellation, timeouts, or graceful shutdown
- Writing tests, benchmarks, or fuzz targets
- Structuring a new Go project or module
- Modernizing code for a newer Go version
- Investigating allocations, latency, leaks, or races

## Core Rules

1. **Clear is better than clever.** Prefer the obvious implementation. Optimize only after measurement.
2. **Handle errors explicitly.** Return them, wrap them with `%w`, and handle each one once. See [error handling](references/error-handling.md).
3. **Every goroutine needs an owner and an exit.** Pass `context.Context`, select on `ctx.Done()`, and wait with `WaitGroup` or `errgroup`. See [concurrency](references/concurrency.md).
4. **Accept interfaces, return concrete types.** Define interfaces where they are consumed, not where they are implemented. See [structs and interfaces](references/structs-interfaces.md).
5. **Make the zero value useful.** Design types that work without a constructor; initialize maps and slices before use. See [safety](references/safety.md).
6. **Keep packages small and named for what they provide.** Avoid `util`, `common`, `helpers`, and stuttering names such as `http.HTTPClient`. See [naming](references/naming.md).
7. **Use the standard library first.** Reach for `slices`, `maps`, `cmp`, `errors`, `log/slog`, `context`, and `net/http` before adding a dependency.
8. **Pass `context.Context` first.** Do not store it in a struct; propagate it through API boundaries. See [context](references/context.md).
9. **Prefer table-driven tests with named subtests.** Test observable behaviour, not implementation details. See [testing](references/testing.md).
10. **Measure before optimizing.** Use `go test -bench`, `pprof`, and `benchstat`; reduce allocations before micro-tuning CPU. See [performance](references/performance.md).
11. **Treat inputs as hostile at trust boundaries.** Use parameterized SQL, avoid command injection, validate paths, and never log secrets. See [security](references/security.md).
12. **Keep `main` thin.** Parse flags, wire dependencies, and call `Run()`; put business logic in `internal/`. See [project layout](references/project-layout.md).

## Reference Routing

Read only the reference for the task's primary topic.

| Topic | Reference |
| --- | --- |
| Formatting, control flow, function and file organization | [code-style.md](references/code-style.md) |
| Packages, identifiers, receivers, booleans, errors, enums | [naming.md](references/naming.md) |
| Error creation, wrapping, `errors.Is`/`As`/`Join`, panic, logging | [error-handling.md](references/error-handling.md) |
| Goroutines, channels, `select`, mutexes, atomics, `errgroup`, worker pools | [concurrency.md](references/concurrency.md) |
| `context.Context` propagation, cancellation, deadlines, request values | [context.md](references/context.md) |
| Interfaces, embedding, receivers, type assertions, generics | [structs-interfaces.md](references/structs-interfaces.md) |
| Slices, maps, arrays, `container/*`, `strings.Builder`, copy semantics | [data-structures.md](references/data-structures.md) |
| Nil safety, aliasing, numeric overflow, resource cleanup, defensive copies | [safety.md](references/safety.md) |
| Table-driven tests, subtests, parallel tests, fuzzing, coverage, integration tests | [testing.md](references/testing.md) |
| Allocation reduction, CPU, GC, pooling, caching, benchmarks | [performance.md](references/performance.md) |
| `cmd/`, `internal/`, `pkg/`, modules, workspaces, config files | [project-layout.md](references/project-layout.md) |
| Injection, cryptography, SSRF, path traversal, headers, secrets, threat modelling | [security.md](references/security.md) |
| Parameterized SQL, scanning, transactions, isolation, connection pools, migrations | [database.md](references/database.md) |
| Functional options, constructors, enums, lifecycle, shutdown, retries, architecture | [design-patterns.md](references/design-patterns.md) |
| Newer language and standard-library features, deprecated APIs, `go fix` | [modernize.md](references/modernize.md) |
| `golangci-lint`, `go vet`, `staticcheck`, `nolint`, linter selection | [lint.md](references/lint.md) |
| Godoc comments, README, CHANGELOG, examples, API docs | [documentation.md](references/documentation.md) |

For performance measurement methodology, see [performance.md](references/performance.md). For diagnosing a specific hang, crash, or race, start with the concurrency checklist and `go test -race`; load [concurrency.md](references/concurrency.md) and [safety.md](references/safety.md).

## How to Use

1. Inspect the repository's `go.mod`, existing package layout, and lint configuration.
2. Let explicit repository conventions and the target Go version win over these defaults.
3. Read only the reference for the topic at hand.
4. Apply the rules that fit the code; do not restructure unrelated code while working on a focused task.
5. When a rule is intentionally ignored, add a short comment explaining why.
6. Prefer automated enforcement: `gofmt`, `go vet`, `staticcheck`, `golangci-lint`, and `go test -race`.

## Boundaries

- Do not introduce a dependency to satisfy a style preference.
- Do not add concurrency without a measured need and a clear exit path.
- Do not apply an optimization without a benchmark or profile.
- Do not rewrite a working codebase to match this guide during an unrelated change.
- Treat these conventions as defaults when the repository is silent.
