---
title: vastde traces get
description: Get VAST DataEngine trace details
---

# vastde traces get

Get VAST DataEngine trace details

## Synopsis

Get VAST DataEngine trace details

## Usage

```
vastde traces get <trace-id> [options]
```

## Examples

```bash
  # Get trace details by trace ID
  vastde traces get abc123-def456-789xyz

  # Get trace details as JSON
  vastde traces get abc123-def456-789xyz --output json

  # Get trace details as YAML
  vastde traces get abc123-def456-789xyz --output yaml

  # Narrow the trace to spans of a given service and span type (JSON or YAML output)
  vastde traces get abc123-def456-789xyz --services my-service --span-type api -o json

  # Narrow the trace to spans of a given agent and span type (JSON or YAML output)
  vastde traces get abc123-def456-789xyz --agents my-agent --span-type api,function -o json
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--agents` | stringSlice | Only include spans from these agent names (comma-separated or repeated; requires -o json or yaml) |  |
| `--services` | stringSlice | Only include spans from these service names (comma-separated or repeated; requires -o json or yaml) |  |
| `--span-type` | stringSlice | Only include spans of these types, e.g. api, function (comma-separated or repeated; requires -o json or yaml) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde traces](vastde_traces.md) - View VAST DataEngine traces

