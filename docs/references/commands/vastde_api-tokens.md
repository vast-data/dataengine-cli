---
title: vastde api-tokens
description: Manage VMS API tokens
---

# vastde api-tokens

Manage VMS API tokens

## Synopsis

Create, list, get, update, and revoke VMS API tokens.

App users manage only their own tokens. Tenant and cluster admins with security
permissions can also see and manage other users' tokens. Permission checks are
enforced by VMS; the CLI surfaces 403 and 404 errors as returned by the API.

The raw token secret is returned only once, at create time.

## Subcommands

- [create](vastde_api-tokens_create.md) - Create a VMS API token
- [get](vastde_api-tokens_get.md) - Get a VMS API token
- [list](vastde_api-tokens_list.md) - List VMS API tokens
- [revoke](vastde_api-tokens_revoke.md) - Revoke a VMS API token
- [update](vastde_api-tokens_update.md) - Update a VMS API token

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

