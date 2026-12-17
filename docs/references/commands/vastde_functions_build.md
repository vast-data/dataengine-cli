---
title: vastde functions build
description: Build a VAST DataEngine function locally
---

# vastde functions build

Build a VAST DataEngine function locally

## Synopsis

Build a DataEngine function container image locally using Docker.

This command packages your function code into a container image using the VAST DataEngine
builder. The build process:

1. Detects the programming language (Python, Go, Node.js) from project files
2. Validates the handler file based on language requirements
3. Validates the runtime version (e.g., Python version)
4. Packages dependencies (requirements.txt, go.mod, package.json), ignoring files matching patterns from the ignore file
5. Creates a container image with the function runtime
6. Tags the image with the specified tag

Language Detection:
The CLI automatically detects your function's language:
- Python: detected by presence of requirements.txt
- Go: detected by presence of go.mod (coming soon)
- Node.js: detected by presence of package.json (coming soon)

Prerequisites:
- Docker must be installed and running
- Builder image URL must be configured (use 'builders set')
- Function code must have valid handler file for the detected language

Python Functions:
- Handler file must contain init(ctx) and handler(ctx, event) functions
- Use --version to specify exact version (e.g., 3.12.11) or pattern (e.g., 3.12.*)
- Available versions are validated against the configured builder image

Build Output:
The build process creates a build.log file in the target directory with detailed build output.
This log is useful for debugging build failures or understanding the build process.

Cache Behavior:
The build process automatically caches runtime installations and dependencies for faster builds.
For Python functions, when you change the Python version, the cache is automatically cleared.
You can manually clear the cache using --clear-cache if you encounter issues.

Build-time Environment Variables:
Use --env KEY=VALUE (repeatable) to inject variables into the build environment, e.g. to point
the pip resolver at a private package index or toggle build-time feature flags.
Use --env-file <path> to load variables from a dotenv-style file (blank lines and lines starting
with # are ignored; "export KEY=VALUE" lines are also supported).

Precedence when the same key appears more than once:
  1. Variables from --env-file files are applied in argument order; later lines win within a file.
  2. --env pairs are applied after all files and override any file-sourced values.
  3. CLI-controlled keys (APP_HANDLER, APP_HANDLERS, BUILD_TYPE, BP_CPYTHON_VERSION, PYTHON_VERSION)
     always override user-supplied values and cannot be changed via --env or --env-file.

Note: --env is not a recommended channel for secrets. Use a secrets manager or mount secrets
as build-time volumes through a custom build pipeline for production credentials. The CLI
never writes env var values to logs or console output — only key names are recorded.

Insecure Registries:
Use --insecure-registries when the builder must pull from a registry that uses HTTP or a
self-signed/untrusted TLS certificate (for example, a local dev registry at localhost:5000).
Repeat the flag for each host. Values are registry hostnames (with optional port), not full
image URLs.

Ignore Files:
Place a .vastignore file in your project directory to exclude files and folders from the build
artifact. It follows gitignore pattern syntax (blank lines and lines starting with # are ignored).
As a convenience, .dockerignore is also accepted when .vastignore is absent. If both files are
present, .vastignore takes precedence. Using .vastignore is recommended.

After building, you can:
- Test locally using 'functions run'
- Push to a container registry (if --push was not set)
- Deploy to DataEngine using 'functions create'

## Usage

```
vastde functions build <name> [options]
```

## Examples

```bash
  # Build function with default settings (uses current directory)
  vastde functions build my-function

  # Build function from specific directory
  vastde functions build my-function --target ./my-function-code

  # Build with custom handler file name
  vastde functions build my-function \
    --target ./src \
    --handler handler.py

  # Build with specific image tag
  vastde functions build image-processor --image-tag v1.2.3

  # Build with always pull policy for builder image
  vastde functions build my-function --pull-policy always

  # Allow pulling from a registry with a self-signed or untrusted TLS certificate
  vastde functions build my-function --insecure-registries registry.local:5000

  # Allow multiple insecure registries (repeat --insecure-registries or use -I)
  vastde functions build my-function \
    --insecure-registries registry.local:5000 \
    -I 192.168.1.100:8080

  # Build, push to an insecure registry, and skip TLS verification for that host
  vastde functions build registry.local:5000/my-function \
    --image-tag v1.0.0 \
    --insecure-registries registry.local:5000 \
    --push

  # Build Python function with specific version
  vastde functions build my-function --version 3.11.*

  # Build and verify output in build.log
  vastde functions build data-transformer --target ./transformer

  # Build for production with specific tag and Python version
  vastde functions build ml-model \
    --target ./ml-service \
    --image-tag production-v2.0.0 \
    --version 3.12.*

  # Build and push the image to the container registry
  vastde functions build my-registry/my-function --image-tag v1.0.0 --push

  # Pass a single build-time env var (short flag -e)
  vastde functions build my-function -e PIP_INDEX_URL=https://pypi.example.com/simple

  # Pass multiple build-time env vars (repeat --env / -e for each one; last value wins for duplicates)
  vastde functions build my-function \
    -e PIP_INDEX_URL=https://pypi.example.com/simple \
    -e PIP_EXTRA_INDEX_URL=https://corp.example.com/simple \
    -e MY_BUILD_FLAG=1

  # Load build-time env vars from a dotenv file
  vastde functions build my-function --env-file ./build.env

  # Combine a file with per-invocation overrides (--env takes precedence over file values)
  vastde functions build my-function \
    --env-file ./build.env \
    -e PIP_INDEX_URL=https://override.example.com/simple
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--clear-cache` | bool | Clear build cache (automatically done when version changes) |  |
| `-e`, `--env` | stringArray | Build-time env var in KEY=VALUE format (repeatable; last value wins for duplicate keys) |  |
| `--env-file` | stringArray | Path to a dotenv-style file of build-time env vars (repeatable; --env overrides file values for the same key) |  |
| `-H`, `--handler` | stringArray | Handler file (can be repeated) | `[main.py]` |
| `-T`, `--image-tag` | string | Image tag to apply | `latest` |
| `-I`, `--insecure-registries` | stringArray | insecure registries to skip tls verification when building function images |  |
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

- [vastde functions](vastde_functions.md) - Manage VAST DataEngine functions

