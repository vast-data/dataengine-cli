---
title: vastde api-tokens create
description: Create a VMS API token
---

# vastde api-tokens create

Create a VMS API token

## Synopsis

Create a new VMS API token for the authenticated user.

The raw secret is printed once and cannot be retrieved again. Store it securely.
If VMS password-expiration policy requires an expiry, omit --expiry only when
that policy is disabled; otherwise the API returns a 400 error.

Not available as an MCP tool: create returns the raw token secret once, and that
must not enter an LLM tool transcript. Use the CLI directly to create tokens.

## Usage

```
vastde api-tokens create [options]
```

## Examples

```bash
  # Create an API token with a name and 30-day expiry
  vastde api-tokens create --name ci-bot --expiry 30d

  # Create with backend defaults (name and expiry policy)
  vastde api-tokens create

  # Dry-run to preview the API request
  vastde api-tokens create --name ci-bot --expiry 7d --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--expiry` | string | Relative expiry duration (e.g. 30d, 1w, 12h) |  |
| `-n`, `--name` | string | Token name (defaults to <username>_api_token) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde api-tokens](vastde_api-tokens.md) - Manage VMS API tokens

