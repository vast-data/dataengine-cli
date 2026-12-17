---
title: vastde gateways list
description: List VAST DataEngine gateways
---

# vastde gateways list

List VAST DataEngine gateways

## Synopsis

List all gateways available in your VAST DataEngine environment.

This command displays all registered gateways. Each entry shows the gateway name,
namespace, port, status, GUID, and last updated time.

You can filter results by gateway name (--name), GUID (--guid), namespace (--namespace),
and control pagination (--limit). The output can be formatted as human-readable tables,
JSON, or YAML for integration with automation tools or further processing.

## Usage

```
vastde gateways list [options]
```

## Examples

```bash
  # List all gateways in your environment
  vastde gateways list

  # List gateways with a specific name
  vastde gateways list --name my-gateway

  # List a gateway by GUID
  vastde gateways list --guid a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # List gateways in a specific namespace
  vastde gateways list --namespace production

  # List gateways with pagination (first 10 results)
  vastde gateways list --limit 10

  # List gateways with JSON output for scripting
  vastde gateways list --output json

  # List gateways with YAML output
  vastde gateways list --output yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--cursor` | string | Pagination cursor for the next page of results |  |
| `--guid` | string | Filter by gateway GUID |  |
| `-l`, `--limit` | int32 | Maximum number of items to display (0 = no limit) | `0` |
| `-n`, `--name` | string | Filter by gateway name |  |
| `--namespace` | string | Filter by namespace |  |
| `--vrn` | string | Filter by gateway VRN |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde gateways](vastde_gateways.md) - Manage VAST DataEngine gateways

