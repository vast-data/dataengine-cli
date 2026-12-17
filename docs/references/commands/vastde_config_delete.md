---
title: vastde config delete
description: Delete a configuration profile
---

# vastde config delete

Delete a configuration profile

## Synopsis

Delete a configuration profile

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde config delete <profile>
```

## Examples

```bash
  # Delete the staging profile
  vastde config delete staging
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

- [vastde config](vastde_config.md) - Manage CLI configuration

