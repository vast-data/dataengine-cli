---
title: vastde stacks delete
description: Delete a VAST DataEngine stack
---

# vastde stacks delete

Delete a VAST DataEngine stack

## Synopsis

Delete a VAST DataEngine stack

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde stacks delete <GUID>|<name>
```

## Examples

```bash
  # Delete stack by name
  vastde stacks delete my-stack

  # Delete stack by GUID
  vastde stacks delete a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Dry-run deletion to preview the operation
  vastde stacks delete old-stack --dry-run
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

- [vastde stacks](vastde_stacks.md) - Manage VAST DataEngine stacks

