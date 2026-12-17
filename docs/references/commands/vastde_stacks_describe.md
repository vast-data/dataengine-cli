---
title: vastde stacks describe
description: Describe a stack and its components
---

# vastde stacks describe

Describe a stack and its components

## Synopsis

Describe a stack and its components

## Usage

```
vastde stacks describe <GUID>|<name>
```

## Examples

```bash
  # Describe stack by name
  vastde stacks describe my-stack

  # Describe stack by GUID
  vastde stacks describe a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # JSON output
  vastde stacks describe my-stack --output json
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

