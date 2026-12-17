---
title: vastde agents create
description: Create a VAST DataEngine agent
---

# vastde agents create

Create a VAST DataEngine agent

## Synopsis

Create a new agent in VAST DataEngine from a container image.

This command registers an agent with DataEngine, making it available for deployment.
Creating an agent requires:

1. Agent name (--name): Unique identifier for the agent
2. Container registry (--container-registry): Registry containing the agent image
3. Artifact source (--artifact-source): Image name in the registry

Optional configuration:
- --image-tag: Specific version of the image to use
- --description: Human-readable description
- --tags: Custom labels for organization

Agents can also be configured from a YAML file using --from-file, which supports all the
same options as command-line flags. Command-line flags take precedence over file values.

## Usage

```
vastde agents create [options]
```

## Examples

```bash
  # Create an agent with minimal required flags
  vastde agents create --name my-agent \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/my-agent \
    --image-tag v1.0.0

  # Create agent with description and tags
  vastde agents create --name ai-processor \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/ai-processor \
    --image-tag v2.1.0 \
    --description "AI data processing agent" \
    --tags "production,ai"

  # Create agent from YAML configuration file
  vastde agents create --from-file agent-config.yaml

  # Dry-run to preview the API request without creating
  vastde agents create --name test-agent \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/test \
    --image-tag dev \
    --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--artifact-source` | string | Artifact source (URL) |  |
| `--container-registry` | string | Container registry name or VRN |  |
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to agent config file (yaml|json) |  |
| `--image-tag` | string | Image tag (optional) |  |
| `-n`, `--name` | string | A name for the resource |  |
| `--tags` | stringSlice | Custom tags to apply. (optional) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

