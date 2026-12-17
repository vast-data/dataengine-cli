---
title: vastde stacks get
description: Get a VAST DataEngine stack
---

# vastde stacks get

Get a VAST DataEngine stack

## Synopsis

Get a VAST DataEngine stack

## Usage

```
vastde stacks get <GUID>|<name>
```

## Examples

```bash
  # Get stack details by name
  vastde stacks get my-stack

  # Get stack details by GUID
  vastde stacks get a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Get stack details with JSON output
  vastde stacks get my-stack --output json

  # Get stack as YAML
  vastde stacks get my-stack --output yaml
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

