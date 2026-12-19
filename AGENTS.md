# Repository guide

## Go skill

Before planning, implementing, testing, or reviewing Go changes, every agent must load and apply the `golang-pro` skill in its own session.

For technical decisions or edits, every role, including architecture and technical reviewers, must follow the shared Framework documentation and skill evidence rule in its own session. This repository pins the legacy monolithic `github.com/webdevelop-pro/go-common` module. For changes involving it, inspect the imported package source at the exact version selected by this repository's `go.mod`; use a package README from that pinned module if present. Do not treat current `github.com/global-torque/go-common/<component>/v2` or `/v3` APIs as its contract or migrate package paths under this guidance.

## Ownership

This service discovers, orders, executes, and records database migrations, including version and hash checks. It does not design application schemas, own migration content, or implement business rules.

## Source map and contracts

`cmd/server/main.go` is the process entry point; `internal/` implements migration discovery and execution, `pkg/` contains reusable runner APIs, and `tests/` covers runner behavior. `migration-service` owns migration files. Preserve deterministic path ordering and stored version/hash semantics.

## Verification

The assigned check role is `golang-check`. `make.sh` offers `test` modes for unit, integration, and combined packages; inspect the script and choose only an existing mode whose database and targets are confirmed disposable. Its `lint` target runs golangci-lint without `--fix`; the setup path can download golangci-lint and is not authorized. Do not run setup or tests that can reach shared or production databases.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility | Agent source |
| --- | --- |
| Primary-owned steps and decisions | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout` |
| Approved review remediation | `fixer` |
| Specialist review (optional) | `review` |
| Independent report synthesis | `review-consensus` |
| Repository verifications | `golang-check` |
| Execute required checks | `golang-check` |
| Review-fix verification only | `verify` |
| Test-value review | `test-value-review` |
