---
title: vastde services create
description: Create a VAST DataEngine service
---

# vastde services create

Create a VAST DataEngine service

## Synopsis

Create a new service in VAST DataEngine from a container image.

This command registers a service with DataEngine, making it available for deployment.
Creating a service requires:

1. Service name (--name): Unique identifier for the service
2. Container registry (--container-registry): Registry containing the service image
3. Artifact source (--artifact-source): Image name in the registry

Optional configuration:
- --image-tag: Specific version of the image to use
- --description: Human-readable description
- --tags: Custom labels for organization
- --capability: Service capabilities (MCP, REST)

Services can also be configured from a YAML file using --from-file, which supports all the
same options as command-line flags. Command-line flags take precedence over file values.

## Usage

```
vastde services create [options]
```

## Examples

```bash
  # Create a service with minimal required flags
  vastde services create --name my-service \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/my-service \
    --image-tag v1.0.0

  # Create service with description and tags
  vastde services create --name data-processor \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/processor \
    --image-tag v2.1.0 \
    --description "Data processing service" \
    --tags "production,data"

  # Create service with specific capabilities
  vastde services create --name mcp-service \
    --container-registry my-ecr-registry \
    --artifact-source vastdata/mcp-handler \
    --image-tag v1.0.0 \
    --capability MCP

  # Create service from YAML configuration file
  vastde services create --from-file service-config.yaml

  # Dry-run to preview the API request without creating
  vastde services create --name test-service \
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
| `--capability` | stringArray | Service capability (repeat for multiple, e.g. --capability MCP --capability REST) |  |
| `--container-registry` | string | Container registry name or VRN |  |
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to service config file (yaml|json) |  |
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

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

