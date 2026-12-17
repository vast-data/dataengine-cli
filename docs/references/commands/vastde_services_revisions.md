---
title: vastde services revisions
description: Manage VAST DataEngine service revisions
---

# vastde services revisions

Manage VAST DataEngine service revisions

## Synopsis

Manage revisions of a VAST DataEngine service.

A service revision captures the container artifact (artifact source, image tag and registry)
for a specific version of a service. Creating a revision is the mechanism for changing a
service's image or registry after the service has been created.

## Subcommands

- [create](vastde_services_revisions_create.md) - Create a new revision of a VAST DataEngine service

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

