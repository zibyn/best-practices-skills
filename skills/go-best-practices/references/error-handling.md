# Go Error Handling

Errors are values. Handle them explicitly, give them context at the boundary where they cross, and decide once whether to log or return.

## Rules

1. Check every returned error. Do not discard it with `_` unless the operation truly cannot fail or its failure is irrelevant and documented.
2. Wrap with context using `fmt.Errorf("doing x: %w", err)`. The `%w` verb preserves the chain for `errors.Is` and `errors.As`.
3. Error strings are lowercase, without trailing punctuation. They describe what happened, not what the caller should do.
4. Use `errors.Is` for sentinel matching and `errors.As` for typed inspection. Prefer `errors.AsType[T](err)` on Go 1.26+ when `T` implements `error`.
5. Use `errors.Join` (Go 1.20+) when several independent errors should be reported together.
6. Handle each error once: log it **or** return it, never both. Logging and returning produces duplicate noise at every layer.
7. Use sentinel errors for expected conditions callers need to match. Use custom error types when the error carries structured data.
8. Do not `panic` for expected failures. Reserve panic for unrecoverable programmer errors during initialisation, and recover only at a process or request boundary.
9. Do not expose internal error text to users. Log the technical cause and return a stable, user-facing message.
10. Use `log/slog` (Go 1.21+) for structured logging. Keep message templates stable and attach IDs, paths, and counts as attributes.

## Creating Errors

```go
// Sentinel: a stable, comparable condition.
var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
)

// Custom type: carries data the caller may inspect.
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on %s: %s", e.Field, e.Message)
}

// Wrapped: adds context while preserving the chain.
func LoadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("read config %q: %w", path, err)
    }

    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        return nil, fmt.Errorf("parse config %q: %w", path, err)
    }
    return &cfg, nil
}
```

## Inspecting Errors

```go
if errors.Is(err, sql.ErrNoRows) {
    return nil, ErrNotFound
}

var validationErr *ValidationError
if errors.As(err, &validationErr) {
    return fmt.Errorf("field %s: %w", validationErr.Field, err)
}

// Go 1.26+
if validationErr, ok := errors.AsType[*ValidationError](err); ok {
    return fmt.Errorf("field %s: %w", validationErr.Field, err)
}
```

Use `%v` instead of `%w` when the caller must not see the underlying chain, such as at a public API boundary.

## Joining Independent Errors

```go
func validateAll(fields map[string]string) error {
    var errs []error
    for name, value := range fields {
        if value == "" {
            errs = append(errs, fmt.Errorf("%s: must not be empty", name))
        }
    }
    return errors.Join(errs...)
}
```

`errors.Join` returns `nil` when every argument is `nil`, so callers can use `if err != nil` normally.

## Panic and Recover

`panic` unwinds the stack and, unless recovered, terminates the process. It is appropriate for impossible states during startup, such as a missing compiled-in template. It is not appropriate for validation failures, missing rows, timeouts, or other expected conditions.

Recover only at a boundary that can turn the panic into a response and keep serving:

```go
func recoverMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if v := recover(); v != nil {
                slog.Error("panic recovered", "value", v, "path", r.URL.Path)
                http.Error(w, "internal server error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

## Logging Errors

```go
// Good: log once, at the point that owns the failure.
if err := process(ctx, id); err != nil {
    slog.Error("process failed", "id", id, "err", err)
    return fmt.Errorf("process %s: %w", id, err)
}

// Bad: log and return at every layer.
if err != nil {
    log.Printf("process failed: %v", err)
    return err
}
```

Prefer `slog.LogAttrs` in hot paths to avoid allocations when the level is disabled.

```go
slog.LogAttrs(ctx, slog.LevelError, "request failed",
    slog.String("method", r.Method),
    slog.String("path", r.URL.Path),
    slog.Int("status", status),
    slog.Duration("duration", time.Since(start)),
    slog.Any("err", err),
)
```

## HTTP Request Logging

Log one structured line per request at the middleware boundary: method, route, status, duration, and a request ID. Do not log request bodies or credentials by default.

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| `result, _ := doSomething()` | Check the error, or document why it is safe to ignore. |
| `return err` without context | Wrap with `fmt.Errorf("operation: %w", err)`. |
| `log.Println(err)` and `return err` | Pick one. Log at the boundary that owns the failure. |
| Comparing errors with `==` | Use `errors.Is`; wrapping changes identity. |
| Type assertion without `errors.As` | Use `errors.As` so wrapped errors are found. |
| `panic` for a missing row or invalid input | Return a sentinel or typed error. |
| Exposing `sql` or filesystem errors to users | Map to a stable public message; log the cause. |
| High-cardinality data in the log message | Keep the message stable; attach IDs as attributes. |
