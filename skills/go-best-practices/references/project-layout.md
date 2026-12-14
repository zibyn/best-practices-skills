# Go Project Layout

## Architecture Decision: Ask First

When starting a new project, **ask the developer** what software architecture they prefer (clean architecture, hexagonal, DDD, flat structure, etc.). Avoid over-structuring small projects — a 100-line CLI tool does not need layers of abstractions or dependency injection.

→ See [design-patterns](design-patterns.md) for detailed architecture guides with file trees and code examples.

## Dependency Injection: Ask Next

After settling on the architecture, ask which dependency-injection approach the project uses: manual constructor injection, a DI library, or none. Match the existing codebase; do not add a container for a small service.

## 12-Factor App

For applications (services, APIs, workers), follow [12-Factor App](https://12factor.net/) conventions: config via environment variables, logs to stdout, stateless processes, graceful shutdown, backing services as attached resources, and admin tasks as one-off commands (e.g., `cmd/migrate/`).

## Quick Start: Choose Your Project Type

| Project Type | Use When | Key Directories |
| --- | --- | --- |
| **CLI Tool** | Building a command-line application | `cmd/{name}/`, `internal/`, optional `pkg/` |
| **Library** | Creating reusable code for others | `pkg/{name}/`, `internal/` for private code |
| **Service** | HTTP API, microservice, or web app | `cmd/{service}/`, `internal/`, `api/`, `web/` |
| **Monorepo** | Multiple related packages/modules | `go.work`, separate modules per package |
| **Workspace** | Developing multiple local modules | `go.work`, replace directives |

## Module Naming Conventions

### Module Name (go.mod)

Your module path in `go.mod` should:

- **MUST match your repository URL**: `github.com/username/project-name`
- **Use lowercase only**: `github.com/you/my-app` (not `MyApp`)
- **Use hyphens for multi-word**: `user-auth` not `user_auth` or `userAuth`
- **Be semantic**: Name should clearly express purpose

**Examples:**

```go
// ✅ Good
module github.com/jdoe/payment-processor
module github.com/company/cli-tool

// ❌ Bad
module myproject
module github.com/jdoe/MyProject
module utils
```

### Package Naming

Packages MUST be lowercase, singular, and match their directory name. → See [naming](naming.md) for complete package naming conventions and examples.

## Directory Layout

All `main` packages must reside in `cmd/` with minimal logic — parse flags, wire dependencies, call `Run()`. Business logic belongs in `internal/` or `pkg/`. Use `internal/` for non-exported packages, `pkg/` only when code is useful to external consumers.

Right-size the layout to the project: a small CLI can stay flat, a library usually needs only `pkg/` and `internal/`, and a service adds `cmd/`, `internal/`, and `api/`.

## Essential Configuration Files

Every Go project should include at the root:

- **Makefile** — targets for build, test, lint, and generate
- **.gitignore** — ignore build outputs, `/vendor/`, and local environment files
- **.golangci.yml** — linter config. See the [lint](lint.md) for the recommended configuration

Keep configuration explicit: flags and environment variables at the edge, a typed config struct passed inward.

## Tests, Benchmarks, and Examples

Co-locate `_test.go` files with the code they test. Use `testdata/` for fixtures. Name test files after the source file and keep them in the same package directory.

## Go Workspaces

Use `go.work` when developing multiple related modules in a monorepo. Use `go work init` and `go work use ./module` to wire local modules together.

## Initialization Checklist

When starting a new Go project:

- [ ] Confirm preferred software architecture (clean, hexagonal, DDD, flat, etc.)
- [ ] Confirm preferred DI approach (manual constructors, a DI library, or none)
- [ ] Decide project type (CLI, library, service, monorepo)
- [ ] Right-size the structure to the project scope
- [ ] Choose module name (matches repo URL, lowercase, hyphens)
- [ ] Run `go version` to detect the current go version
- [ ] Run `go mod init github.com/user/project-name`
- [ ] Create `cmd/{name}/main.go` for entry point
- [ ] Create `internal/` for private code
- [ ] Create `pkg/` only if you have public libraries
- [ ] For monorepos: Initialize `go work` and add modules
- [ ] Run `gofmt -s -w .` to ensure formatting
- [ ] Add `.gitignore` with `/vendor/` and binary patterns
