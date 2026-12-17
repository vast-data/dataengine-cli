---
title: vastde jwt-providers list
description: List VAST DataEngine JWT providers
---

# vastde jwt-providers list

List VAST DataEngine JWT providers

## Synopsis

List all JWT providers available in your VAST DataEngine environment.

This command displays registered JWT providers including the default VMS provider and
any user-created external OIDC providers. Each entry shows the provider name, issuer,
JWKS URI, GUID, and last updated time.

You can filter results by name (--name), GUID (--guid), or VRN (--vrn), and control
pagination with --limit and --cursor.

## Usage

```
vastde jwt-providers list [options]
```

## Examples

```bash
  # List all JWT providers
  vastde jwt-providers list

  # List a provider by name
  vastde jwt-providers list --name my-oidc

  # List with JSON output
  vastde jwt-providers list --output json
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--cursor` | string | Pagination cursor for the next page of results |  |
| `--guid` | string | Filter by JWT provider GUID |  |
| `-l`, `--limit` | int32 | Maximum number of items to display (0 = no limit) | `0` |
| `-n`, `--name` | string | Filter by JWT provider name |  |
| `--vrn` | string | Filter by JWT provider VRN |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde jwt-providers](vastde_jwt-providers.md) - Manage VAST DataEngine JWT providers

