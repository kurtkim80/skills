---
name: effective-go
description: Apply official Effective Go idioms, formatting, naming, error handling, interface design, and concurrency conventions when writing, reviewing, or refactoring Go code. Use for any Go backend, CLI, or library task; do not trigger for non-Go projects.
---

# Effective Go

Write clear, idiomatic, maintainable Go aligned with `go.dev/doc/effective_go` and Go Code Review Comments.

## Inspect First

Before modifying Go code, inspect:

- `go.mod` (Go toolchain version and module dependencies)
- `.golangci.yml` or existing linter/CI scripts (`Makefile`, `.github/workflows/`)
- Package layout (`cmd/`, `internal/`, `pkg/`), error wrapping conventions, and context propagation patterns

## Core Principles & Workflow

1. **Formatting & Naming (`gofmt`):** Always format with `gofmt` / `goimports`. Use `MixedCaps` / `mixedCaps` (never `snake_case` identifiers), concise local variable names in tight scopes, and package names that read cleanly at call sites (`http.Server`, not `http.HTTPServer`).
2. **Explicit Error Handling:** Always inspect returned errors; wrap with context (`fmt.Errorf("load config %s: %w", path, err)`), handle errors early with guard returns, and reserve `panic` strictly for truly unrecoverable programmer bugs.
3. **Small Interfaces, Concrete Returns:** Keep interfaces minimal (1–3 methods, defined at the consumer side when possible). Follow _"accept interfaces, return concrete structs"_.
4. **Structured Concurrency & Contexts:** Pass `context.Context` as the first parameter (`ctx context.Context`) for cancellable I/O. Share memory by communicating over channels when coordinating ownership, prevent goroutine leaks by guaranteeing exit paths, and protect shared state cleanly with `sync.Mutex` / `sync/atomic` when simpler.
5. **Idiomatic Zero Values & Docs:** Design structs whose zero values are useful without mandatory init boilerplate, and start doc comments on exported symbols with the symbol's exact name.

## Verification Checklist

- [ ] `gofmt -l .` returns empty (all modified files formatted)
- [ ] `go vet ./...` and project linters (`golangci-lint run` if present) pass
- [ ] `go test -race ./...` passes without data races or leaked goroutines
- [ ] Exported functions/types have Go-doc comments and wrapped errors preserve `%w` where callers inspect them

## Reference

Adapted for this repository's standards with reference to the official Effective Go guide (`https://go.dev/doc/effective_go`) and `openshift/hypershift`.
