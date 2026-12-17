---
title: vastde triggers create
description: Create a VAST DataEngine trigger
---

# vastde triggers create

Create a VAST DataEngine trigger

## Synopsis

Create a VAST DataEngine trigger

## Usage

```
vastde triggers create [command] [options]
```

## Examples

```bash
  # Create Element trigger for object created events
  vastde triggers create \
    --name image-processor-trigger \
    --type Element \
    --event "ObjectCreated:*" \
    --source-bucket my-bucket

  # Create trigger from YAML configuration file
  vastde triggers create --from-file trigger-config.yaml

  # Create Element trigger with name prefix filter
  vastde triggers create \
    --name csv-processor-trigger \
    --type Element \
    --event "ObjectCreated:*" \
    --source-bucket data-bucket \
    --name-prefix "csv/"

  # Create trigger with multiple events (using repeated flag)
  vastde triggers create \
    --name multi-event-trigger \
    --type Element \
    --event "ObjectCreated:*" \
    --event "ObjectRemoved:*" \
    --source-bucket my-bucket

  # Create Schedule trigger for scheduled execution
  vastde triggers create \
    --name daily-report-trigger \
    --type Schedule \
    --cron-schedule "0 2 * * *"

  # Create UserDefined trigger routed to a topic
  vastde triggers create \
    --name my-ud-trigger \
    --type UserDefined \
    --topic-name my-topic \
    --broker-type Internal \
    --broker-name my-broker

  # Create trigger with custom extensions
  vastde triggers create \
    --name advanced-trigger \
    --type Element \
    --event "ObjectCreated:*" \
    --source-bucket my-bucket \
    --custom-extension "key1=value1" \
    --custom-extension "key2=value2"

  # Dry-run to preview the API request
  vastde triggers create \
    --name test-trigger \
    --type Element \
    --event "ObjectCreated:*" \
    --source-bucket test-bucket \
    --dry-run
```

## Subcommands

- [element](vastde_triggers_create_element.md) - Create a new element trigger
- [schedule](vastde_triggers_create_schedule.md) - Create a new schedule trigger
- [user-defined](vastde_triggers_create_user-defined.md) - Create a new user-defined trigger

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--broker-name` | string | Broker name for an external event broker or bucket (view) name for a VAST event broker on the VAST Cluster. If omitted, the DataEngine default broker is used. |  |
| `--broker-type` | string | Broker type (`external` or `internal` for a VAST event broker) |  |
| `--broker-url` | string | URL to the broker (for external brokers) |  |
| `--cron-schedule` | string | Cron schedule for schedule triggers (required for --type schedule) |  |
| `--custom-extension` | stringArray | Custom extension as key=value or @file (repeatable, only flat key-value pairs allowed) |  |
| `--description` | string | A description of the resource. (optional) |  |
| `--event` | stringSlice | List of events for element triggers (can be repeated). Allowed: ObjectCreated:*, ObjectRemoved:*, ObjectTagging:Put, ObjectTagging:Delete |  |
| `-f`, `--from-file` | string | Path to trigger config file (yaml|json) |  |
| `-n`, `--name` | string | A name for the resource |  |
| `--name-prefix` | string | Name filter prefix for element triggers |  |
| `--name-suffix` | string | Name filter suffix for element triggers |  |
| `--source-bucket` | string | The source bucket name (required for element triggers). Use 'vastde buckets list' to see available buckets |  |
| `--source-types` | stringSlice | The source types for the trigger (comma-separated or repeated) |  |
| `--tag-prefix` | string | Tag filter prefix for element triggers |  |
| `--tag-suffix` | string | Tag filter suffix for element triggers |  |
| `--tags` | stringSlice | Custom tags to apply. (optional) |  |
| `--topic-name` | string | The name of the topic in the broker |  |
| `-t`, `--type` | string | The trigger type (Element,Schedule,UserDefined) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde triggers](vastde_triggers.md) - Manage VAST DataEngine triggers

