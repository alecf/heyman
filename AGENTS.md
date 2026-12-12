# Agent instructions

This is the one home for rules for coding agents working in this repository. `CLAUDE.md` only imports this file; put new rules here, not there.

See `README.md` for what heyman does and `docs/architecture.md` for how it is built. `evals/README.md` covers the evaluation harness.

## Before you push

Run what CI runs (`.github/workflows/ci.yml`):

- `gofmt -l .` prints nothing (`gofmt -w .` fixes it)
- `go vet ./...`
- `go build ./cmd/heyman ./cmd/heyman-eval`
- `go run ./cmd/heyman-eval --self-test`
- `go test -race ./...`

Unit tests use fakes for models and man pages, so none of these need API keys. `make eval` and `make eval-quick` call real models and cost money: run them only when asked.

## Code review before every pull request

Before you open a pull request, and again before you push changes to an open one, run `/code-review` on the change in a fresh subagent: one that starts with no context from the session that wrote the code. Fix what it finds, or say in the pull request description why a finding does not apply.
