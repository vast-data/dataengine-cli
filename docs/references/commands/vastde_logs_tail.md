---
title: vastde logs tail
description: Tail logs for a VAST DataEngine pipeline, service, agent, or deployment
---

# vastde logs tail

Tail logs for a VAST DataEngine pipeline, service, agent, or deployment

## Synopsis

Stream live logs from a pipeline, service, agent, or deployment in real-time.

This command continuously streams new log entries as they are generated.
Similar to 'tail -f' for files. A bare positional name or GUID is a pipeline.
Use TYPE/NAME positional or flags for other resources. Do not combine a positional
with --pipeline, --service, --agent, --service-deployment, --agent-deployment, or their
--*-vrn variants. Each --X-vrn flag is mutually exclusive with --X.
--stack/--stack-vrn may be combined with a non-stack positional; --function may be combined with a pipeline positional.

The command polls the telemetry system at regular intervals (default: 5 seconds) and displays
new log entries. Filtering options are the same as 'logs get'.

Press Ctrl+C to stop streaming.

## Usage

```
vastde logs tail [pipeline|TYPE/NAME|TYPE/GUID] [options]
```

## Examples

```bash
  # Tail logs in real-time for a pipeline
  vastde logs tail data-processing-pipeline

  # Tail logs for a service in a stack
  vastde logs tail service/my-service --stack my-stack

  # Tail logs for a service deployment
  vastde logs tail service-deployment/my-deploy --stack my-stack

  # Tail logs using flags
  vastde logs tail --stack my-stack --service my-service

  # Tail logs filtered by stack VRN
  vastde logs tail --stack-vrn vast:dataengine:stacks:my-stack --service my-service

  # Tail logs for a specific function
  vastde logs tail --pipeline my-pipeline --function image-processor

  # Tail only error logs
  vastde logs tail my-pipeline --severity ERROR

  # Tail logs with custom polling interval (10 seconds)
  vastde logs tail my-pipeline --interval 10s

  # Tail logs starting from a specific time
  vastde logs tail my-pipeline --start "2024-01-01T12:00:00Z"

  # Tail logs filtered by trace ID
  vastde logs tail my-pipeline --trace-id abc123-def456

  # Tail logs with limit on entries per poll
  vastde logs tail my-pipeline --limit 50 --interval 5s
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--agent` | string | Filter logs by agent name or GUID |  |
| `--agent-deployment` | string | Filter logs by agent deployment name or GUID |  |
| `--agent-deployment-vrn` | string | Filter logs by agent deployment VRN |  |
| `--agent-vrn` | string | Filter logs by agent VRN |  |
| `-e`, `--end` | string | Filter logs until this end time (e.g. '-5m', '2025-04-21T12:00:00Z') |  |
| `-f`, `--function` | string | Filter logs by function name or GUID |  |
| `-i`, `--interval` | duration | Polling interval for new logs (default 5s) | `5s` |
| `-l`, `--limit` | int32 | Maximum number of log records to return per poll | `100` |
| `--message` | string | Filter logs by message content |  |
| `--min-severity` | string | Filter logs by minimum severity (DEBUG, INFO, WARN, ERROR, CRITICAL) |  |
| `--pipeline` | string | Filter logs by pipeline name or GUID |  |
| `--scope` | string | Filter logs by scope (user, runtime) | `user` |
| `--service` | string | Filter logs by service name or GUID |  |
| `--service-deployment` | string | Filter logs by service deployment name or GUID |  |
| `--service-deployment-vrn` | string | Filter logs by service deployment VRN |  |
| `--service-vrn` | string | Filter logs by service VRN |  |
| `--severity` | string | Filter logs by severity (TRACE, DEBUG, INFO, WARN, ERROR, CRITICAL; comma-separated for multiple) |  |
| `-s`, `--since` | string | Filter logs since this time ago (e.g. '10m', '2h', '2025-04-21T10:00:00Z') | `0s` |
| `--span-id` | string | Filter logs by span ID |  |
| `--stack` | string | Filter logs by stack name or GUID |  |
| `--stack-vrn` | string | Filter logs by stack VRN |  |
| `--trace-id` | string | Filter logs by trace ID |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde logs](vastde_logs.md) - View VAST DataEngine logs

