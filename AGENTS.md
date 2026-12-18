# Repository guide

## Go skill

Before planning, implementing, testing, or reviewing Go changes, every agent must load and apply the `golang-pro` skill in its own session. For shared `go-common` helper work, read applicable module docs and verify APIs against versions pinned in the consuming `go.mod`.

## Ownership

This service discovers, orders, executes, and records database migrations, including version and hash checks. It does not design application schemas, own migration content, or implement business rules.

## Source map and contracts

`cmd/server/main.go` is the process entry point; `internal/` implements migration discovery and execution, `pkg/` contains reusable runner APIs, and `tests/` covers runner behavior. `migration-service` owns migration files. Preserve deterministic path ordering and stored version/hash semantics.

## Verification

The assigned check role is `golang-check`. `make.sh` offers `test` modes for unit, integration, and combined packages; inspect the script and choose only an existing mode whose database and targets are confirmed disposable. Its `lint` target runs golangci-lint without `--fix`; the setup path can download golangci-lint and is not authorized. Do not run setup or tests that can reach shared or production databases.
