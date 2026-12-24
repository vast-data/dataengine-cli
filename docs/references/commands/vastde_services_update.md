---
title: vastde services update
description: Update a VAST DataEngine service
---

# vastde services update

Update a VAST DataEngine service

## Synopsis

Update configuration of an existing service.

Service-level properties are updated in place via a PATCH request. You can update:

- Description (--description)
- Tags (--tags)
- Capabilities (--capability: MCP, REST)
- Default revision number (--default-revision-number)

Note: Service name cannot be changed after creation. To deploy a new image, use
'vastde services revisions create'.

Updates can be specified via command-line flags or a YAML/JSON configuration file (--from-file).
When using a file, command-line flags take precedence over file values.

## Usage

```
vastde services update <GUID>|<name> [options]
```

## Examples

```bash
  # Update service description
  vastde services update my-service \
    --description "Updated data processing service"

  # Update service tags
  vastde services update my-service \
    --tags "production,api,v2"

  # Update service capabilities
  vastde services update my-service \
    --capability MCP --capability REST

  # Change the default revision a service serves
  vastde services update my-service \
    --default-revision-number 3

  # Update from YAML configuration file
  vastde services update my-service --from-file updated-config.yaml

  # Dry-run to preview changes without applying
  vastde services update my-service \
    --description "New description" \
    --dry-run

  # Deploy a new image (creates a new service revision)
  vastde services revisions create my-service --image-tag v2.0.0
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--capability` | stringArray | Service capability (repeat for multiple, e.g. --capability MCP --capability REST) |  |
| `--default-revision-number` | int32 | Default revision number | `0` |
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to service config file (yaml|json) |  |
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

