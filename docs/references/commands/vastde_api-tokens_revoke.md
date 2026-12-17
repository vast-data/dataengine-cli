---
title: vastde api-tokens revoke
description: Revoke a VMS API token
---

# vastde api-tokens revoke

Revoke a VMS API token

## Synopsis

Revoke a VMS API token by ID.

VMS does not support deleting API tokens. Revocation marks the token as
revoked and sets revocation_time. The token can no longer authenticate and
cannot be modified afterward.

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde api-tokens revoke <id>
```

## Examples

```bash
  # Revoke an API token by ID
  vastde api-tokens revoke AbCdEfGh

  # Dry-run
  vastde api-tokens revoke AbCdEfGh --dry-run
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

- [vastde api-tokens](vastde_api-tokens.md) - Manage VMS API tokens

