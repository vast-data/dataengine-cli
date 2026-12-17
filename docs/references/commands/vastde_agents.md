---
title: vastde agents
description: Manage VAST DataEngine agents
---

# vastde agents

Manage VAST DataEngine agents

## Synopsis

Manage VAST DataEngine agents for AI-powered processing.

Agents are specialized applications that leverage AI capabilities to process data
and handle complex tasks. They expose handler endpoints similar to services but
are configured with agent-specific runtime support.

## Subcommands

- [build](vastde_agents_build.md) - Build a VAST DataEngine agent locally
- [create](vastde_agents_create.md) - Create a VAST DataEngine agent
- [delete](vastde_agents_delete.md) - Delete a VAST DataEngine agent
- [get](vastde_agents_get.md) - Get a VAST DataEngine agent details
- [init](vastde_agents_init.md) - Generate a VAST DataEngine agent scaffold
- [list](vastde_agents_list.md) - List VAST DataEngine agents
- [revisions](vastde_agents_revisions.md) - Manage VAST DataEngine agent revisions
- [run](vastde_agents_run.md) - Run a built VAST DataEngine agent as a local container
- [update](vastde_agents_update.md) - Update a VAST DataEngine agent

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde](vastde.md) - VAST DataEngine CLI

