---
title: vastde api-tokens update
description: Update a VMS API token
---

# vastde api-tokens update

Update a VMS API token

## Synopsis

Update name and/or expiry of an existing VMS API token.

At least one of --name or --expiry must be set. Revoked tokens cannot be
modified; the API returns a 400 error in that case.

## Usage

```
vastde api-tokens update <id> [options]
```

## Examples

```bash
  # Rename an API token
  vastde api-tokens update AbCdEfGh --name new-name

  # Change expiry
  vastde api-tokens update AbCdEfGh --expiry 7d

  # Dry-run
  vastde api-tokens update AbCdEfGh --name new-name --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--expiry` | string | Relative expiry duration (e.g. 30d, 1w, 12h) |  |
| `-n`, `--name` | string | New token name |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde api-tokens](vastde_api-tokens.md) - Manage VMS API tokens

