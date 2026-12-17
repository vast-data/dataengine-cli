---
title: vastde logs get
description: Show logs for a VAST DataEngine pipeline, service, agent, or deployment
---

# vastde logs get

Show logs for a VAST DataEngine pipeline, service, agent, or deployment

## Synopsis

Retrieve historical logs for pipelines, services, agents, or deployments.

This command queries the DataEngine telemetry system. A bare positional name or GUID is a
pipeline (backward compatible). Use TYPE/NAME positional or flags for other resources:

- vastde logs get my-pipeline
- vastde logs get service/my-service --stack my-stack
- vastde logs get service-deployment/my-deploy --stack my-stack
- vastde logs get agent-deployment/my-deploy --stack my-stack
- vastde logs get function/image-processor
- vastde logs get stack/my-stack
- vastde logs get --stack my-stack --service my-service

Do not combine a positional with --pipeline, --service, --agent, --service-deployment, --agent-deployment,
or their --*-vrn variants. Each --X-vrn flag is mutually exclusive with --X.
--stack/--stack-vrn may be combined with a non-stack positional; --function may be combined with a pipeline positional.

Filtering options:
- --stack/--service/--agent/--pipeline/--service-deployment/--agent-deployment/--function: Resource filters (name or GUID)
- --stack-vrn/--service-vrn/--agent-vrn/--service-deployment-vrn/--agent-deployment-vrn: Resource filters (VRN)
- --since: Start time for log range (default: 5m ago)
- --end: End time for log range
- --severity: Filter by log level (TRACE, DEBUG, INFO, WARN, ERROR, CRITICAL)
- --min-severity: Filter by minimum log level
- --message: Filter by message content
- --scope: Filter by scope (user, runtime)
- --trace-id/--span-id: Filter by distributed trace identifiers
- --limit: Maximum number of log entries (default: 100)
- --order-by: Sort order (asc, desc)

Time formats support relative durations (5m, 2h, 1d) or absolute timestamps.

## Usage

```
vastde logs get [pipeline|TYPE/NAME|TYPE/GUID] [options]
```

## Examples

```bash
  # Get logs for a pipeline
  vastde logs get data-processing-pipeline

  # Get logs for a service in a stack (kubectl-style)
  vastde logs get service/my-service --stack my-stack

  # Get logs for a service deployment
  vastde logs get service-deployment/my-deploy --stack my-stack

  # Get logs for an agent in a stack
  vastde logs get agent/my-agent --stack my-stack

  # Same query using flags
  vastde logs get --stack my-stack --service my-service

  # Filter by stack VRN
  vastde logs get --stack-vrn vast:dataengine:stacks:my-stack --service my-service

  # Get logs filtered by severity level
  vastde logs get my-pipeline --severity ERROR

  # Get logs for a specific function in the pipeline
  vastde logs get --pipeline my-pipeline --function image-processor

  # Get logs within a time range
  vastde logs get my-pipeline \
    --start "2024-01-01T00:00:00Z" \
    --end "2024-01-02T00:00:00Z"

  # Get logs with pagination
  vastde logs get my-pipeline --limit 100

  # Get logs filtered by trace ID for debugging
  vastde logs get my-pipeline --trace-id abc123-def456

  # Get logs as JSON for processing
  vastde logs get my-pipeline --output json

  # Get recent error logs sorted by time
  vastde logs get production-pipeline \
    --severity ERROR \
    --order-by timestamp \
    --limit 50
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--agent` | string | Filter logs by agent name or GUID |  |
| `--agent-deployment` | string | Filter logs by agent deployment name or GUID |  |
| `--agent-deployment-vrn` | string | Filter logs by agent deployment VRN |  |
| `--agent-vrn` | string | Filter logs by agent VRN |  |
| `-e`, `--end` | string | Filter logs until this end time (e.g. '5m', '2025-04-21T12:00:00Z') |  |
| `-f`, `--function` | string | Filter logs by function name or GUID |  |
| `-l`, `--limit` | int32 | Maximum number of log records to return | `100` |
| `--message` | string | Filter logs by message content |  |
| `--min-severity` | string | Filter logs by minimum severity (DEBUG, INFO, WARN, ERROR, CRITICAL) |  |
| `--order-by` | string | Sort order for logs (asc, desc) |  |
| `--pipeline` | string | Filter logs by pipeline name or GUID |  |
| `--scope` | string | Filter logs by scope (user, runtime) |  |
| `--service` | string | Filter logs by service name or GUID |  |
| `--service-deployment` | string | Filter logs by service deployment name or GUID |  |
| `--service-deployment-vrn` | string | Filter logs by service deployment VRN |  |
| `--service-vrn` | string | Filter logs by service VRN |  |
| `--severity` | string | Filter logs by severity (TRACE, DEBUG, INFO, WARN, ERROR, CRITICAL; comma-separated for multiple) |  |
| `-s`, `--since` | string | Filter logs since this time ago (e.g. '10m', '2h', '2025-04-21T10:00:00Z'). Default is 5m. | `5m` |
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

