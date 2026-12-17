---
title: vastde api-tokens list
description: List VMS API tokens
---

# vastde api-tokens list

List VMS API tokens

## Synopsis

List VMS API tokens visible to the authenticated user.

With no filters, the API returns both active and revoked tokens for everyone
the caller is allowed to see. App users see only their own tokens; admins with
security view permission see tokens in their scope.

Optional flags:
  --archived / --archived=false   Filter by revoked status (omit for both)
  --manager-username <username>   Filter by manager__username
  --manager-id <id>               Filter by manager__id
  --limit <n>                     Maximum number of tokens (omit or 0 for all)

Pages are followed until next is empty.

## Usage

```
vastde api-tokens list [options]
```

## Examples

```bash
  # List all tokens visible to the caller
  vastde api-tokens list

  # List only active tokens
  vastde api-tokens list --archived=false

  # List tokens owned by a specific manager username
  vastde api-tokens list --manager-username alice

  # List tokens owned by a specific manager ID
  vastde api-tokens list --manager-id 7

  # List as JSON
  vastde api-tokens list --output json

  # Stop after 10 tokens
  vastde api-tokens list --limit 10
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--archived` | bool | Filter by revoked status (omit for both; use --archived=false for active only) |  |
| `-l`, `--limit` | int32 | Maximum number of tokens to display (0 = no limit) | `0` |
| `--manager-id` | int32 | Filter by manager ID (manager__id) | `0` |
| `--manager-username` | string | Filter by manager username (manager__username) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde api-tokens](vastde_api-tokens.md) - Manage VMS API tokens

