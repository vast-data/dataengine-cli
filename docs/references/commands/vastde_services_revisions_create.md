---
title: vastde services revisions create
description: Create a new revision of a VAST DataEngine service
---

# vastde services revisions create

Create a new revision of a VAST DataEngine service

## Synopsis

Create a new revision of an existing service.

This is the CLI path for changing a service's container image or registry after creation.
Fields not provided are inherited from the service's latest revision, so bumping just the
image tag with --image-tag preserves the existing artifact source and registry.

Revision fields can be specified via command-line flags or a YAML/JSON configuration file
(--from-file). Command-line flags take precedence over file values.

## Usage

```
vastde services revisions create <GUID>|<name> [options]
```

## Examples

```bash
  # Bump the image tag, keeping the existing artifact source and registry
  vastde services revisions create my-service --image-tag v2.0.0

  # Point the service at a different image
  vastde services revisions create my-service \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/my-service \
    --image-tag v2.0.0

  # Create a revision from a YAML configuration file
  vastde services revisions create my-service --from-file revision.yaml

  # Dry-run to preview the API request without creating
  vastde services revisions create my-service --image-tag v2.0.0 --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--artifact-source` | string | Artifact source (URL). Inherited from the latest revision if omitted. |  |
| `--container-registry` | string | Container registry name or VRN. Inherited from the latest revision if omitted. |  |
| `-f`, `--from-file` | string | Path to service revision config file (yaml|json) |  |
| `--image-tag` | string | Image tag. Inherited from the latest revision if omitted. |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde services revisions](vastde_services_revisions.md) - Manage VAST DataEngine service revisions

