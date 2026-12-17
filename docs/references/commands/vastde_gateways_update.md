---
title: vastde gateways update
description: Update a VAST DataEngine gateway
---

# vastde gateways update

Update a VAST DataEngine gateway

## Synopsis

Update configuration of an existing gateway.

This command modifies gateway properties identified by GUID or name using a PATCH request.
You can update:

- Port (--port): Gateway listen port
- IP addresses (--ip-addresses): Requested IP addresses
- Description (--description)
- Tags (--tags)

Note: Gateway name cannot be changed after creation.

Updates can be specified via command-line flags or a YAML configuration file (--from-file).
When using a file, command-line flags take precedence over file values.

Create-only fields in that file (kubernetes_cluster, namespace) are ignored.

## Usage

```
vastde gateways update <GUID>|<name> [options]
```

## Examples

```bash
  # Update gateway port
  vastde gateways update my-gateway --port 8443

  # Update gateway IP addresses
  vastde gateways update my-gateway --ip-addresses "10.0.0.1,10.0.0.2"

  # Update gateway description
  vastde gateways update my-gateway \
    --description "Updated production gateway"

  # Update multiple properties at once
  vastde gateways update my-gateway \
    --description "Production-ready gateway" \
    --tags "production,critical" \
    --port 8443

  # Update from YAML configuration file
  vastde gateways update my-gateway --from-file updated-config.yaml

  # Dry-run to preview changes without applying
  vastde gateways update my-gateway \
    --description "New description" \
    --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to gateway config file (yaml|json) |  |
| `--ip-addresses` | stringSlice | Requested IP addresses (comma-separated) |  |
| `--port` | int32 | Gateway listen port (1-65535) | `0` |
| `--tags` | stringSlice | Custom tags to apply. (optional) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde gateways](vastde_gateways.md) - Manage VAST DataEngine gateways

