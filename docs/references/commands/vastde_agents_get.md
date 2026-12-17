---
title: vastde agents get
description: Get a VAST DataEngine agent details
---

# vastde agents get

Get a VAST DataEngine agent details

## Synopsis

Get detailed information about a specific agent.

This command retrieves comprehensive details about a single agent identified by either its
GUID or name. The agent details include:

- Agent name and GUID
- Container image source and registry
- Last revision number
- Associated tags and metadata
- Creation and modification timestamps

Use --with-revisions to include detailed revision history, showing all versions of the agent
and their configurations.

## Usage

```
vastde agents get <GUID>|<name> [options]
```

## Examples

```bash
  # Get agent details by name
  vastde agents get my-agent

  # Get agent details by GUID
  vastde agents get a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Get agent with revision history
  vastde agents get my-agent --with-revisions

  # Get agent details as JSON
  vastde agents get my-agent --output json

  # Get agent with revisions as YAML
  vastde agents get my-agent --with-revisions --output yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-r`, `--with-revisions` | bool | Include revision information |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

