---
title: vastde agents revisions create
description: Create a new revision of a VAST DataEngine agent
---

# vastde agents revisions create

Create a new revision of a VAST DataEngine agent

## Synopsis

Create a new revision of an existing agent.

This is the CLI path for changing an agent's container image or registry after creation.
Fields not provided are inherited from the agent's latest revision, so bumping just the
image tag with --image-tag preserves the existing artifact source and registry.

Revision fields can be specified via command-line flags or a YAML/JSON configuration file
(--from-file). Command-line flags take precedence over file values.

## Usage

```
vastde agents revisions create <GUID>|<name> [options]
```

## Examples

```bash
  # Bump the image tag, keeping the existing artifact source and registry
  vastde agents revisions create my-agent --image-tag v2.0.0

  # Point the agent at a different image
  vastde agents revisions create my-agent \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/my-agent \
    --image-tag v2.0.0

  # Create a revision from a YAML configuration file
  vastde agents revisions create my-agent --from-file revision.yaml

  # Dry-run to preview the API request without creating
  vastde agents revisions create my-agent --image-tag v2.0.0 --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--artifact-source` | string | Artifact source (URL). Inherited from the latest revision if omitted. |  |
| `--container-registry` | string | Container registry name or VRN. Inherited from the latest revision if omitted. |  |
| `-f`, `--from-file` | string | Path to agent revision config file (yaml|json) |  |
| `--image-tag` | string | Image tag. Inherited from the latest revision if omitted. |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents revisions](vastde_agents_revisions.md) - Manage VAST DataEngine agent revisions

