---
title: vastde services list
description: List VAST DataEngine services
---

# vastde services list

List VAST DataEngine services

## Synopsis

List all services available in your VAST DataEngine environment.

This command displays all registered services. Each entry shows the service name, GUID,
capabilities, and key configuration details.

You can filter results by service name (--name) and control pagination (--limit).
The output can be formatted as human-readable tables, JSON, or YAML for integration with
automation tools or further processing.

## Usage

```
vastde services list [options]
```

## Examples

```bash
  # List all services in your environment
  vastde services list

  # List services with a specific name
  vastde services list --name my-service

  # List services with pagination (first 10 results)
  vastde services list --limit 10

  # List services with JSON output for scripting
  vastde services list --output json

  # List services with YAML output
  vastde services list --output yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--created-after` | int64 | Filter services created after this timestamp (microseconds since epoch) | `0` |
| `--created-before` | int64 | Filter services created before this timestamp (microseconds since epoch) | `0` |
| `--cursor` | string | Pagination cursor for the next page of results |  |
| `--guid` | string | Filter by service GUID |  |
| `-l`, `--limit` | int32 | Maximum number of items to display (0 = no limit) | `0` |
| `-n`, `--name` | string | Filter by service name |  |
| `--vrn` | string | Filter by service VRN |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

