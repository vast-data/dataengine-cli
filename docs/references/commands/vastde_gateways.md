---
title: vastde gateways
description: Manage VAST DataEngine gateways
---

# vastde gateways

Manage VAST DataEngine gateways

## Synopsis

Manage VAST DataEngine gateways for external access to deployed services.

Gateways are Kubernetes-based network entry points that provide external access
to deployed services via TLS-terminated routing. Each gateway is associated with
a Kubernetes cluster and namespace, and can be configured with custom ports and
IP addresses.

## Subcommands

- [certificates](vastde_gateways_certificates.md) - Manage TLS certificates for a gateway
- [create](vastde_gateways_create.md) - Create a VAST DataEngine gateway
- [delete](vastde_gateways_delete.md) - Delete a VAST DataEngine gateway
- [get](vastde_gateways_get.md) - Get a VAST DataEngine gateway details
- [list](vastde_gateways_list.md) - List VAST DataEngine gateways
- [update](vastde_gateways_update.md) - Update a VAST DataEngine gateway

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

