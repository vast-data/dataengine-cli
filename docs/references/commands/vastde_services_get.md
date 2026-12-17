---
title: vastde services get
description: Get a VAST DataEngine service details
---

# vastde services get

Get a VAST DataEngine service details

## Synopsis

Get detailed information about a specific service.

This command retrieves comprehensive details about a single service identified by either its
GUID or name. The service details include:

- Service name and GUID
- Container image source and registry
- Capabilities (MCP, REST)
- Last revision number
- Associated tags and metadata
- Creation and modification timestamps

Use --with-revisions to include detailed revision history, showing all versions of the service
and their configurations.

## Usage

```
vastde services get <GUID>|<name> [options]
```

## Examples

```bash
  # Get service details by name
  vastde services get my-service

  # Get service details by GUID
  vastde services get a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Get service with revision history
  vastde services get my-service --with-revisions

  # Get service details as JSON
  vastde services get my-service --output json

  # Get service with revisions as YAML
  vastde services get my-service --with-revisions --output yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-r`, `--with-revisions` | bool | Include revision information |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

