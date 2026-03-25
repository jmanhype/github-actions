# github-actions

Reusable GitHub Actions workflows for Elixir CI/CD. Built for the Jido ecosystem but usable by any Elixir project.

> This repo is at `jmanhype/github-actions`. Intended destination: `agentjido/github-actions`. Update workflow references after transfer.

## Workflows

| File | Purpose | Runs on | Timeout |
|---|---|---|---|
| `elixir-lint.yml` | Format check, compile warnings, credo, dialyzer | ubuntu-24.04 | 10 min |
| `elixir-test.yml` | `mix test` with optional PostgreSQL service container | ubuntu-24.04 | configurable |
| `elixir-release.yml` | Automated release via `git_ops` | ubuntu-24.04 | configurable |

## Usage

### Basic CI (lint + test)

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    uses: jmanhype/github-actions/.github/workflows/elixir-lint.yml@v1
  test:
    uses: jmanhype/github-actions/.github/workflows/elixir-test.yml@v1
```

### With PostgreSQL

```yaml
jobs:
  test:
    uses: jmanhype/github-actions/.github/workflows/elixir-test.yml@v1
    with:
      postgres: true
```

### Release

```yaml
jobs:
  release:
    uses: jmanhype/github-actions/.github/workflows/elixir-release.yml@v1
    secrets: inherit
```

## Inputs

### elixir-lint.yml

| Input | Type | Default | Description |
|---|---|---|---|
| `otp_version` | string | -- | OTP version (used if no `.tool-versions`) |
| `elixir_version` | string | -- | Elixir version (used if no `.tool-versions`) |
| `version_file` | string | `.tool-versions` | Path to version file |
| `mix_env` | string | `test` | MIX_ENV for compilation |
| `lint_command` | string | `mix quality` | Lint command to execute |

### elixir-test.yml

| Input | Type | Default | Description |
|---|---|---|---|
| `otp_version` | string | -- | OTP version |
| `elixir_version` | string | -- | Elixir version |
| `version_file` | string | `.tool-versions` | Path to version file |
| `mix_env` | string | `test` | MIX_ENV |
| `test_command` | string | `mix test` | Test command |
| `postgres` | boolean | `false` | Start PostgreSQL service container |
| `postgres_image` | string | `postgres:16-alpine` | PostgreSQL image |

### elixir-release.yml

| Input | Type | Default | Description |
|---|---|---|---|
| `otp_version` | string | -- | OTP version |
| `elixir_version` | string | -- | Elixir version |
| `version_file` | string | `.tool-versions` | Path to version file |
| `mix_env` | string | `dev` | MIX_ENV |
| `release_command` | string | `mix git_ops.release --yes` | Release command |

## Caller prerequisites

Lint workflow expects a `mix quality` alias:

```elixir
defp aliases do
  [
    quality: [
      "format --check-formatted",
      "compile --warnings-as-errors",
      "credo --strict",
      "dialyzer"
    ]
  ]
end
```

Release workflow expects `git_ops` in deps:

```elixir
{:git_ops, "~> 2.9", only: :dev, runtime: false}
```

## Caching

Workflows cache `deps/`, `_build/`, `~/.mix`, `~/.hex`. Cache key includes OS, job name, `mix.lock` hash, and `.tool-versions` hash. Dialyzer PLT is cached separately.

## Version pinning

- `@v1` -- follows compatible updates (recommended)
- `@v1.0.0` -- exact version pin

## Consumer repos

These Jido ecosystem repos use (or are intended to use) these workflows:

| Repo | Purpose |
|---|---|
| [agentjido/jido](https://github.com/agentjido/jido) | Core framework |
| [agentjido/jido_action](https://github.com/agentjido/jido_action) | Action system |
| [agentjido/jido_signal](https://github.com/agentjido/jido_signal) | Signal processing |
| [agentjido/jido_workbench](https://github.com/agentjido/jido_workbench) | Development workbench |
| [agentjido/req_llm](https://github.com/agentjido/req_llm) | LLM integration |
| [agentjido/llm_db](https://github.com/agentjido/llm_db) | LLM database |

## License

MIT