---
title: vastde stacks
description: Manage VAST DataEngine stacks
---

# vastde stacks

Manage VAST DataEngine stacks

## Synopsis

Manage VAST DataEngine stacks for orchestrating pipelines, services, and agents.

Stacks tie together pipeline deployments, service deployments, and agent deployments in a
Kubernetes namespace on a cluster. They are the core orchestration object that connects
services to gateways via external_access in the manifest.

Key concepts:
- Manifest: Declares pipeline, service, and agent deployments plus shared env, secrets, and configmaps
- Revisions: Each manifest change creates a new revision; deploy activates a revision
- Describe: Returns the stack plus resolved pipelines, service deployments, and agent deployments

Stacks are defined in YAML or JSON configuration files. Use create and update with --config,
then deploy to roll out a revision.

## Subcommands

- [create](vastde_stacks_create.md) - Create a VAST DataEngine stack
- [delete](vastde_stacks_delete.md) - Delete a VAST DataEngine stack
- [deploy](vastde_stacks_deploy.md) - Deploy a stack revision
- [describe](vastde_stacks_describe.md) - Describe a stack and its components
- [get](vastde_stacks_get.md) - Get a VAST DataEngine stack
- [list](vastde_stacks_list.md) - List VAST DataEngine stacks
- [revisions](vastde_stacks_revisions.md) - List or get stack revisions
- [update](vastde_stacks_update.md) - Update a VAST DataEngine stack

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

