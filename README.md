# scafctl-plugin-env

Environment variable provider plugin for scafctl. Supports reading (`get`), prefix-scoped listing (`list`), setting (`set`), and removing (`unset`) environment variables within scafctl solutions.

## Installation

~~~bash
# Install from catalog
scafctl plugins install env

# Build from source using scafctl actions.yaml
scafctl run action build
scafctl build plugin --force --name env --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-env$(go env GOEXE)"

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-env
~~~

## Usage

Declare the `env` plugin in `bundle.plugins` and reference the **env** provider in resolvers (see [examples/solution.yaml](examples/solution.yaml) for a complete runnable example):

~~~yaml
bundle:
  plugins:
    - name: env
      kind: provider
      version: ">=0.1.0"

spec:
  resolvers:
    appEnv:
      resolve:
        with:
          - provider: env
            inputs:
              operation: get
              name: APP_ENV
              default: development
~~~

Validate and run the bundled example solution:

~~~bash
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Operations

| Operation | Required Inputs | Optional Inputs | Description |
|-----------|-----------------|-----------------|-------------|
| `get` | `name` | `default`, `raw` | Read an environment variable, optionally returning `default` when unset or a bare string when `raw: true` |
| `list` | `prefix` | -- | List environment variables matching a non-empty `prefix` |
| `set` | `name`, `value` | -- | Set an environment variable in the current plugin process |
| `unset` | `name` | -- | Remove an environment variable from the current plugin process |

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests
scafctl run action test

# Run tests with coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Run linter with auto-fix
scafctl run action lint-fix

# Build plugin binary
scafctl run action build

# Run benchmarks
scafctl run action bench

# Remove build and coverage artifacts
scafctl run action clean

# Full local CI pipeline
scafctl run action ci
~~~

## Release

Pushing a signed `vX.Y.Z` tag triggers [.github/workflows/release.yaml](.github/workflows/release.yaml), which invokes the shared `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` workflow using the built-in `GITHUB_TOKEN`: it runs `-race` tests, builds multi-platform GoReleaser archives with keyless Cosign checksum signing, publishes and signs the OCI catalog artifact, and refreshes and verifies the catalog index.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
