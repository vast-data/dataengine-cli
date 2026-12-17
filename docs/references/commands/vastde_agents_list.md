---
title: vastde agents list
description: List VAST DataEngine agents
---

# vastde agents list

List VAST DataEngine agents

## Synopsis

List all agents available in your VAST DataEngine environment.

This command displays all registered agents. Each entry shows the agent name, GUID,
last revision number, and key configuration details.

You can filter results by agent name (--name) and control pagination (--limit).
The output can be formatted as human-readable tables, JSON, or YAML for integration with
automation tools or further processing.

## Usage

```
vastde agents list [options]
```

## Examples

```bash
  # List all agents in your environment
  vastde agents list

  # List agents with a specific name
  vastde agents list --name my-agent

  # List agents with pagination (first 10 results)
  vastde agents list --limit 10

  # List agents with JSON output for scripting
  vastde agents list --output json

  # List agents with YAML output
  vastde agents list --output yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--created-after` | int64 | Filter agents created after this timestamp (microseconds since epoch) | `0` |
| `--created-before` | int64 | Filter agents created before this timestamp (microseconds since epoch) | `0` |
| `--cursor` | string | Pagination cursor for the next page of results |  |
| `--guid` | string | Filter by agent GUID |  |
| `-l`, `--limit` | int32 | Maximum number of items to display (0 = no limit) | `0` |
| `-n`, `--name` | string | Filter by agent name |  |
| `--vrn` | string | Filter by agent VRN |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

