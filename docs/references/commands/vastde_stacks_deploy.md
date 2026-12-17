---
title: vastde stacks deploy
description: Deploy a stack revision
---

# vastde stacks deploy

Deploy a stack revision

## Synopsis

Deploy a stack revision

## Usage

```
vastde stacks deploy <GUID>|<name> [options]
```

## Examples

```bash
  # Deploy the latest revision of a stack
  vastde stacks deploy my-stack

  # Deploy a specific revision number
  vastde stacks deploy my-stack --rev 3

  # Deploy by GUID
  vastde stacks deploy a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Dry-run to preview the operation
  vastde stacks deploy my-stack --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--rev` | string | Revision number to deploy (optional; default is latest) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde stacks](vastde_stacks.md) - Manage VAST DataEngine stacks

