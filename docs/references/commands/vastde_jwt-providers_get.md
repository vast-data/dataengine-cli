---
title: vastde jwt-providers get
description: Get a VAST DataEngine JWT provider details
---

# vastde jwt-providers get

Get a VAST DataEngine JWT provider details

## Synopsis

Get detailed information about a specific JWT provider.

This command retrieves comprehensive details about a single JWT provider identified by
either its GUID or name, including issuer, JWKS URI, VRN, and timestamps.

The VRN is used when configuring gateway security policies with jwt authentication.

## Usage

```
vastde jwt-providers get <GUID>|<name>
```

## Examples

```bash
  # Get JWT provider details by name
  vastde jwt-providers get my-oidc

  # Get JWT provider details by GUID
  vastde jwt-providers get a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Get JWT provider details as JSON
  vastde jwt-providers get my-oidc --output json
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

- [vastde jwt-providers](vastde_jwt-providers.md) - Manage VAST DataEngine JWT providers

