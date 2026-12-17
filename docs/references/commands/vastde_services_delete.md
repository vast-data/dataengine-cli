---
title: vastde services delete
description: Delete a VAST DataEngine service
---

# vastde services delete

Delete a VAST DataEngine service

## Synopsis

Delete a service from VAST DataEngine.

This command removes a service identified by its GUID or name from DataEngine. After deletion,
the service can no longer be deployed or used.

Important considerations:
- Any active deployments of this service will be affected
- All service revisions will be removed
- The service's container image in the registry is not affected by deletion

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde services delete <GUID>|<name>
```

## Examples

```bash
  # Delete service by name
  vastde services delete old-service

  # Delete service by GUID
  vastde services delete a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Dry-run deletion to preview the operation
  vastde services delete test-service --dry-run
```

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

