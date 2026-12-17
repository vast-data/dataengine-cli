---
title: vastde services build
description: Build a VAST DataEngine service locally
---

# vastde services build

Build a VAST DataEngine service locally

## Synopsis

Build a DataEngine service container image locally using Docker.

This command packages your service code into a container image using the VAST DataEngine
builder. Services differ from functions in that they can expose multiple handler endpoints
and run as long-lived processes.

The --handler flag is required and specifies handler files (repeat for multiple).
The build process sets BUILD_TYPE=service and APP_HANDLERS environment variables for the
buildpack to configure the service runtime.

Ignore Files:
Place a .vastignore file in your project directory to exclude files and folders from the build
artifact. It follows gitignore pattern syntax (blank lines and lines starting with # are ignored).
As a convenience, .dockerignore is also accepted when .vastignore is absent. If both files are
present, .vastignore takes precedence. Using .vastignore is recommended.

## Usage

```
vastde services build <name> [options]
```

## Examples

```bash
  # Build a service with handler files
  vastde services build my-service --handler nums.py --handler words.py --target ./my-service

  # Build with specific image tag
  vastde services build my-service --handler app.py --image-tag v1.0.0

  # Build and push to registry
  vastde services build my-registry/my-service --handler app.py --image-tag v1.0.0 --push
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
| `-I`, `--insecure-registries` | stringArray | insecure registries to skip tls verification when building service images |  |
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

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

