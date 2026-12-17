---
title: vastde stacks revisions list
description: List revisions for a stack
---

# vastde stacks revisions list

List revisions for a stack

## Synopsis

List revisions for a stack

## Usage

```
vastde stacks revisions list <GUID>|<name>
```

## Examples

```bash
  # List revisions by stack name
  vastde stacks revisions list my-stack

  # List revisions by stack GUID
  vastde stacks revisions list a1b2c3d4-e5f6-7890-abcd-ef1234567890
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

- [vastde stacks revisions](vastde_stacks_revisions.md) - List or get stack revisions

