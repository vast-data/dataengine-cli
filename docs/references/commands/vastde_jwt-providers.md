---
title: vastde jwt-providers
description: Manage VAST DataEngine JWT providers
---

# vastde jwt-providers

Manage VAST DataEngine JWT providers

## Synopsis

Manage external OIDC JWT providers for gateway security policies.

JWT providers define the issuer and JWKS URI used to validate JWT tokens on gateways
configured with authentication_method=jwt. Use the provider VRN in gateway security
policies (security_policies[].jwt_provider).

The default VMS provider (name=vms) is seeded per tenant and is listable but cannot be
deleted or have its issuer/jwks_uri changed. User-created external providers support
full create, update, and delete lifecycle.

## Subcommands

- [create](vastde_jwt-providers_create.md) - Create a VAST DataEngine JWT provider
- [delete](vastde_jwt-providers_delete.md) - Delete a VAST DataEngine JWT provider
- [get](vastde_jwt-providers_get.md) - Get a VAST DataEngine JWT provider details
- [list](vastde_jwt-providers_list.md) - List VAST DataEngine JWT providers
- [update](vastde_jwt-providers_update.md) - Update a VAST DataEngine JWT provider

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

