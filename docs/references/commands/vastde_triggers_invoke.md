---
title: vastde triggers invoke
description: Invoke a Ready UserDefined trigger
---

# vastde triggers invoke

Invoke a Ready UserDefined trigger

## Synopsis

Invoke a Ready UserDefined trigger

## Usage

```
vastde triggers invoke <GUID>|<name> [options]
```

## Examples

```bash
  # Invoke a UserDefined trigger by name
  vastde triggers invoke my-ud-trigger

  # Invoke by GUID with inline JSON payload
  vastde triggers invoke a1b2c3d4-e5f6-7890-abcd-ef1234567890 \
    --payload '{"hello":"world"}'

  # Invoke with payload from a file
  vastde triggers invoke my-ud-trigger --payload-file ./payload.json

  # Same using the -f shorthand
  vastde triggers invoke my-ud-trigger -f ./payload.json

  # Invoke with conditional trigger labels for pipeline routing
  vastde triggers invoke my-ud-trigger \
    --payload '{"job_id":42}' \
    --trigger-label env=prod \
    --trigger-label level=debug

  # Dry-run to preview the request
  vastde triggers invoke my-ud-trigger --payload '{"x":1}' --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-p`, `--payload` | string | JSON object for custom_payload (optional) |  |
| `-f`, `--payload-file` | string | Path to JSON/YAML file for custom_payload (optional) |  |
| `-l`, `--trigger-label` | stringArray | Conditional trigger label as key=value (optional, repeatable) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde triggers](vastde_triggers.md) - Manage VAST DataEngine triggers

