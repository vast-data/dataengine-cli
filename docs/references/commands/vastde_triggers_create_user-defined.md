---
title: vastde triggers create user-defined
description: Create a new user-defined trigger
---

# vastde triggers create user-defined

Create a new user-defined trigger

## Synopsis

Create a new VAST DataEngine user-defined trigger. User-defined triggers are invoked explicitly rather than by object or schedule events.

## Usage

```
vastde triggers create user-defined [options]
```

## Examples

```bash
  # Create a user-defined trigger
  vastde triggers create user-defined --name my-ud-trigger

  # Create a user-defined trigger from a YAML configuration file
  vastde triggers create user-defined --from-file trigger-config.yaml

  # Create a user-defined trigger routed to a topic on a broker
  vastde triggers create user-defined \
    --name kafka-ud-trigger \
    --topic-name my-topic \
    --broker-type Internal \
    --broker-name my-view
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-m`, `--broker-name` | string | The broker name for the trigger |  |
| `-b`, `--broker-type` | string | The broker type for the trigger |  |
| `-u`, `--broker-url` | string | The broker URL for the trigger |  |
| `--custom-extension` | stringArray | Custom extension as key=value or @file (repeatable, only flat key-value pairs allowed) |  |
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to trigger config file (yaml|json) |  |
| `-n`, `--name` | string | A name for the resource |  |
| `--tags` | stringSlice | Custom tags to apply. (optional, comma-separated or repeated) |  |
| `-t`, `--topic-name` | string | The name of the topic in the broker |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde triggers create](vastde_triggers_create.md) - Create a VAST DataEngine trigger

