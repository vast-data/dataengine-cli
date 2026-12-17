---
title: vastde jwt-providers delete
description: Delete a VAST DataEngine JWT provider
---

# vastde jwt-providers delete

Delete a VAST DataEngine JWT provider

## Synopsis

Delete a JWT provider from VAST DataEngine.

This command removes a JWT provider identified by its GUID or name. The default VMS
provider (name=vms) cannot be deleted. Deletion is also blocked if any security policy
references the provider.

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde jwt-providers delete <GUID>|<name>
```

## Examples

```bash
  # Delete JWT provider by name
  vastde jwt-providers delete my-oidc

  # Delete JWT provider by GUID
  vastde jwt-providers delete a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Dry-run deletion to preview the operation
  vastde jwt-providers delete my-oidc --dry-run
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

- [vastde jwt-providers](vastde_jwt-providers.md) - Manage VAST DataEngine JWT providers

