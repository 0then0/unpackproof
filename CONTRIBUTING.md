# Contributing to UnpackProof

UnpackProof tests TAR extraction commands on deterministic synthetic fixtures in disposable Linux Docker containers. Read the [README](README.md) for the contract, supported policies and limitations before proposing changes.

## Issues and scope

Use the [issue forms](https://github.com/0then0/unpackproof/issues/new/choose) for reproducible bugs and feature proposals. For potential vulnerabilities, follow [SECURITY.md](SECURITY.md). Project participation follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Keep changes focused. Discuss changes to report schemas, policies, supported formats, dependencies or execution isolation in an issue before implementing them. Do not weaken expectations to make an extractor pass. Differences may come from invocation errors, documented extractor behavior or the selected contract; explain which applies.

## Development environment

Use Go 1.27.1 or newer, Docker running Linux containers, and Python 3 on the host for the integration test harness. Use a checkout of `main` for development; the README's release installation instructions are for users.

Keep the existing dependency versions and lockfiles unless the change requires an update. Format Go with `gofmt`. Follow `.editorconfig` for other files. Avoid unrelated formatting and generated artifacts in a patch. Keep GitHub Actions pinned to full commit SHAs with comments identifying their release lines.

## Local checks

Run from the repository root:

```sh
go test ./...
go test -race ./...
go vet ./...
sh scripts/install-smoke.sh
```

The installation smoke test installs both commands from a temporary module using a local `replace`, then runs the installed host CLI. It checks local module resolution outside the checkout, not publication of a tag or Linux guest cross-compilation.

## Docker integration tests

Choose the Docker engine's architecture, which may differ from the host architecture. Use `amd64` instead of `arm64` below when appropriate:

```sh
docker_arch=arm64
go build -o bin/unpackproof ./cmd/unpackproof
GOOS=linux GOARCH="$docker_arch" CGO_ENABLED=0 go build -o "bin/unpackproof-guest-linux-$docker_arch" ./cmd/unpackproof-guest
docker build -t unpackproof/python-tarfile:0.1 examples/python-tarfile
docker build -t unpackproof/node-tar:0.1 examples/node-tar
export UNPACKPROOF_GUEST="$PWD/bin/unpackproof-guest-linux-$docker_arch"
export UNPACKPROOF_CLI="$PWD/bin/unpackproof"
export UNPACKPROOF_REPORT_ROOT="$PWD/reports/integration"
go test -tags=integration ./internal/up -count=1 -timeout=8m
```

The suite includes adapter and direct GNU tar/Python CLI compatibility checks, expected failures, observation errors, runtime limits, interruption, report persistence, isolation and cleanup ownership. To run only direct CLI compatibility checks with the same environment variables:

```sh
go test -tags=integration ./internal/up -run '^TestIntegrationCompatibilityCLIs$' -count=1 -timeout=2m
```

Use only disposable fixtures and resources owned by the run. Do not use shared or production data, global Docker pruning, or untrusted archives. Keep reports until the result is understood; redact local paths, captured output and other sensitive data before sharing them.

## Pull requests

Describe the problem, resulting behavior and relevant contract decisions. Add regression tests for meaningful behavior changes and report the exact checks run, including failures or skipped checks. Include tool versions and image identities when they affect the result. Documentation-only changes need link, path and example checks rather than a full Docker run.

Keep JSON schema identifiers and existing fields compatible where possible; document additions and migration requirements. Preserve the distinction between target violations, infrastructure failures and insufficient evidence. Reports must be saved before destructive fixture cleanup.

Use English Conventional Commit subjects, such as `fix: distinguish missing roots`, with types `feat`, `fix`, `refactor`, `chore`, `docs` or `test`. Update [CHANGELOG.md](CHANGELOG.md) under `Unreleased` for user-visible changes. Do not create or move release tags as part of a pull request.

GitHub Actions runs formatting, unit tests, the race detector, vet, installation smoke, builds and Docker integration tests on Linux amd64. Reports are uploaded even when assertions fail. A passing corpus run is not proof of full TAR conformance or extractor safety.
