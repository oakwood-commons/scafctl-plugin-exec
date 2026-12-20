# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-exec`, a scafctl provider plugin exposing the `exec` provider for cross-platform shell command execution (`mvdan.cc/sh` embedded POSIX interpreter by default, with optional `bash`, `pwsh`, and `cmd` external shells).

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-exec (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name exec --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-exec$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Package Layout

- `cmd/scafctl-plugin-exec/main.go`: Plugin entrypoint calling `sdkplugin.Serve(execprovider.NewPlugin())`.
- `internal/exec/provider.go`: `exec.Plugin` implementation of `ProviderPlugin`, input/output schemas, live streaming (`ExecuteProviderStream`), dry-run, and `DescribeWhatIf`.
- `internal/exec/provider_test.go`, `internal/exec/provider_benchmark_test.go`: Unit tests and benchmarks for `exec.Plugin`.
- `internal/shellexec/shellexec.go`, `internal/shellexec/mockexec.go`, `internal/shellexec/shellexec_test.go`: Embedded POSIX shell (`mvdan.cc/sh` plus Go-native coreutils on Windows) and external shell (`bash`, `pwsh`, `cmd`) runner with context-injected test mocking.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `exec` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.
- `.github/workflows/benchmark.yaml`: Pull-request `Benchmark Comparison` workflow.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"exec"`), input schema, and capabilities (`CapabilityAction`, `CapabilityFrom`, `CapabilityTransform`). Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Streaming, exit-code handling, and race safety**: `CapabilityAction` streams `stdout` and `stderr` live by default while capturing full output under mutex synchronization; `failOnError` defaults to `true` across all capabilities (`raw: true` cannot be combined with `failOnError: false` in `from` or `transform` mode).
- **Dry-run and WhatIf safety**: Dry-run mode and `DescribeWhatIf` must remain side-effect-free without executing commands or exposing secrets.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
