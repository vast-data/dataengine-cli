---
title: vastde services
description: Manage VAST DataEngine services
---

# vastde services

Manage VAST DataEngine services

## Synopsis

Manage VAST DataEngine services for long-running server applications.

Services are containerized applications that run continuously and handle multiple requests.
Unlike functions which are invoked per-event, services expose one or more handler endpoints
and remain running to serve traffic.

## Subcommands

- [build](vastde_services_build.md) - Build a VAST DataEngine service locally
- [create](vastde_services_create.md) - Create a VAST DataEngine service
- [delete](vastde_services_delete.md) - Delete a VAST DataEngine service
- [get](vastde_services_get.md) - Get a VAST DataEngine service details
- [init](vastde_services_init.md) - Generate a VAST DataEngine service scaffold
- [list](vastde_services_list.md) - List VAST DataEngine services
- [revisions](vastde_services_revisions.md) - Manage VAST DataEngine service revisions
- [run](vastde_services_run.md) - Run a built VAST DataEngine service as a local container
- [update](vastde_services_update.md) - Update a VAST DataEngine service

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

