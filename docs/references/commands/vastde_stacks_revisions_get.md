---
title: vastde stacks revisions get
description: Get a stack revision by index
---

# vastde stacks revisions get

Get a stack revision by index

## Synopsis

Get a stack revision by index

## Usage

```
vastde stacks revisions get <GUID>|<name> <rev>
```

## Examples

```bash
  # Get revision by stack name
  vastde stacks revisions get my-stack 2

  # Get revision by stack GUID
  vastde stacks revisions get a1b2c3d4-e5f6-7890-abcd-ef1234567890 2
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

