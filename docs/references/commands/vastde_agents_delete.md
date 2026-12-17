---
title: vastde agents delete
description: Delete a VAST DataEngine agent
---

# vastde agents delete

Delete a VAST DataEngine agent

## Synopsis

Delete an agent from VAST DataEngine.

This command removes an agent identified by its GUID or name from DataEngine. After deletion,
the agent can no longer be deployed or used.

Important considerations:
- Any active deployments of this agent will be affected
- All agent revisions will be removed
- The agent's container image in the registry is not affected by deletion

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde agents delete <GUID>|<name>
```

## Examples

```bash
  # Delete agent by name
  vastde agents delete old-agent

  # Delete agent by GUID
  vastde agents delete a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Dry-run deletion to preview the operation
  vastde agents delete test-agent --dry-run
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

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

