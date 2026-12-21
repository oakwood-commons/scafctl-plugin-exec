# scafctl-plugin-exec

Exec provider plugin for scafctl -- executes shell commands using an embedded cross-platform POSIX shell interpreter (`mvdan.cc/sh`) with optional external shell support (`bash`, `pwsh`, `cmd`).

## Capabilities

- `from` -- resolve values from shell command output
- `transform` -- transform data using shell pipelines
- `action` -- run build, test, lint, or operational tasks with real-time output streaming by default

## Installation

~~~bash
# Install from catalog
scafctl plugins install exec

# Build and install locally from source
scafctl run action build
scafctl build plugin --force --name exec --kind provider --version 0.1.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-exec$(go env GOEXE)"

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-exec
~~~

## Usage

Declare the `exec` plugin in `bundle.plugins` and reference the `exec` provider in your solutions (see [examples/solution.yaml](examples/solution.yaml) for a complete runnable example).

### Resolver (`from`)

`failOnError` defaults to `true` across all capabilities, so non-zero exit codes fail fast (and advance `resolve.with` fallback chains) instead of returning blank strings:

~~~yaml
bundle:
  plugins:
    - name: exec
      kind: provider
      version: ">=0.1.0"

spec:
  resolvers:
    git_sha:
      resolve:
        with:
          - provider: exec
            inputs:
              command: git rev-parse --short HEAD
              raw: true
          - provider: static
            inputs:
              value: dev
~~~

### Exit-code inspection (`failOnError: false`)

Set `failOnError: false` without `raw: true` when you want to inspect non-zero exit codes in the structured output map (`stdout`, `stderr`, `exitCode`, `success`, `command`, `shell`):

~~~yaml
spec:
  resolvers:
    check_tool:
      resolve:
        with:
          - provider: exec
            inputs:
              command: which jq
              failOnError: false
~~~

Note: `raw: true` cannot be combined with `failOnError: false` in `from` or `transform` mode because `raw: true` returns only the trimmed `stdout` string and discards `exitCode` from `Output.Data`.

### Workflow action (`action`)

Actions stream `stdout` and `stderr` in real-time by default while still capturing both in action results (`__actions.<name>.results.stdout` and `-o json` / `-o yaml`). Set `passthrough: false` on an action if you want to buffer output instead:

~~~yaml
spec:
  workflow:
    actions:
      test:
        provider: exec
        inputs:
          command: go test -race ./...
          echo: true
~~~

## Inputs

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `command` | `string` | *(required)* | POSIX shell command to execute |
| `args` | `array` | `[]` | Additional arguments (automatically shell-quoted) |
| `stdin` | `string` | `""` | Standard input passed to the command |
| `workingDir` | `string` | context / CWD | Working directory for command execution |
| `env` | `object` | `{}` | Environment variables merged with parent environment (`NO_COLOR=1` and `TERM=dumb` injected unless overridden) |
| `timeout` | `integer` | `0` | Timeout in seconds (`0` for no timeout) |
| `shell` | `string` | `"auto"` | Shell interpreter: `auto`, `sh`, `bash`, `pwsh`, `cmd` |
| `raw` | `boolean` | `false` | Return trimmed `stdout` string instead of full map (`from`/`transform` only) |
| `passthrough` | `boolean` | `true` (`action`), `false` (`from`/`transform`) | Stream `stdout` and `stderr` in real-time while keeping both captured in results |
| `echo` | `boolean` | `false` | Print the resolved command to `stderr` before executing |
| `failOnError` | `boolean` | `true` | Return an error when the command exits with a non-zero exit code |

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
scafctl run action test          # Run unit tests with -race
scafctl run action test-cover    # Run tests with atomic coverage
scafctl run action format-check  # Check gofmt -s formatting
scafctl run action lint          # Run golangci-lint
scafctl run action lint-fix      # Run golangci-lint with auto-fix
scafctl run action build         # Build dist/scafctl-plugin-exec
scafctl run action bench         # Run benchmarks
scafctl run action clean         # Remove build and coverage artifacts
scafctl run action ci            # Full local CI pipeline (format-check, lint, test, build)
~~~

Validate and run the bundled example solution against a locally built binary:

~~~bash
scafctl run action build
scafctl build plugin --force --name exec --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-exec$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Release

Pushing a signed `vX.Y.Z` tag triggers [.github/workflows/release.yaml](.github/workflows/release.yaml), which invokes the shared `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` workflow using the built-in `GITHUB_TOKEN` (no static PAT required): it runs `-race` tests, builds multi-platform GoReleaser archives with keyless Cosign checksum signing, publishes and signs the OCI catalog artifact, and refreshes and verifies the catalog index.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
