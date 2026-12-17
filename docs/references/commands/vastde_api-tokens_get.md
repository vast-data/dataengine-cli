---
title: vastde api-tokens get
description: Get a VMS API token
---

# vastde api-tokens get

Get a VMS API token

## Synopsis

Get detailed information about a single VMS API token by ID.

The raw token secret is never returned by this command; it is available only
at create time.

## Usage

```
vastde api-tokens get <id>
```

## Examples

```bash
  # Get API token details by ID
  vastde api-tokens get AbCdEfGh

  # Get as JSON
  vastde api-tokens get AbCdEfGh --output json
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

