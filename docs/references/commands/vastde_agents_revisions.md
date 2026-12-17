---
title: vastde agents revisions
description: Manage VAST DataEngine agent revisions
---

# vastde agents revisions

Manage VAST DataEngine agent revisions

## Synopsis

Manage revisions of a VAST DataEngine agent.

An agent revision captures the container artifact (artifact source, image tag and registry)
for a specific version of an agent. Creating a revision is the mechanism for changing an
agent's image or registry after the agent has been created.

## Subcommands

- [create](vastde_agents_revisions_create.md) - Create a new revision of a VAST DataEngine agent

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

