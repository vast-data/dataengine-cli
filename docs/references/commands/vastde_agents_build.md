---
title: vastde agents build
description: Build a VAST DataEngine agent locally
---

# vastde agents build

Build a VAST DataEngine agent locally

## Synopsis

Build a DataEngine agent container image locally using Docker.

This command packages your agent code into a container image using the VAST DataEngine
builder. Agents are similar to services but are configured with agent-specific runtime
support for AI-powered processing.

The --handler flag is required and specifies handler files (repeat for multiple).
The build process sets BUILD_TYPE=agent and APP_HANDLERS environment variables for the
buildpack to configure the agent runtime.

Ignore Files:
Place a .vastignore file in your project directory to exclude files and folders from the build
artifact. It follows gitignore pattern syntax (blank lines and lines starting with # are ignored).
As a convenience, .dockerignore is also accepted when .vastignore is absent. If both files are
present, .vastignore takes precedence. Using .vastignore is recommended.

## Usage

```
vastde agents build <name> [options]
```

## Examples

```bash
  # Build an agent with handler file
  vastde agents build my-agent --handler agent_handler.py --target ./my-agent

  # Build with specific image tag
  vastde agents build my-agent --handler agent.py --image-tag v1.0.0

  # Build and push to registry
  vastde agents build my-registry/my-agent --handler agent.py --image-tag v1.0.0 --push
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--clear-cache` | bool | Clear build cache (automatically done when version changes) |  |
| `-e`, `--env` | stringArray | Build-time env var in KEY=VALUE format (repeatable; last value wins for duplicate keys) |  |
| `--env-file` | stringArray | Path to a dotenv-style file of build-time env vars (repeatable; --env overrides file values for the same key) |  |
| `-H`, `--handler` | stringArray | Handler file (can be repeated) |  |
| `-T`, `--image-tag` | string | Image tag to apply | `latest` |
| `-I`, `--insecure-registries` | stringArray | insecure registries to skip tls verification when building agent images |  |
| `-P`, `--pull-policy` | string | Builder image pull policy (never|always|ifnotpresent) | `ifnotpresent` |
| `--push` | bool | Push the built image to the container registry |  |
| `--save-build-log` | bool | Build with build log (default is false) |  |
| `-t`, `--target` | string | Target folder (default is current directory) |  |
| `-V`, `--version` | string | Language version (e.g., Python: 3.12.*, 3.11.*) | `3.12.*` |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

