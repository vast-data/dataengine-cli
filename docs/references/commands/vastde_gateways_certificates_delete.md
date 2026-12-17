---
title: vastde gateways certificates delete
description: Delete a certificate from a gateway
---

# vastde gateways certificates delete

Delete a certificate from a gateway

## Synopsis

Delete a certificate from a gateway

DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde gateways certificates delete <GUID>|<name> <cert-id>
```

## Examples

```bash
  # Delete certificate by gateway name and cert ID
  vastde gateways certificates delete my-gateway abc123

  # Dry-run deletion
  vastde gateways certificates delete my-gateway abc123 --dry-run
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

- [vastde gateways certificates](vastde_gateways_certificates.md) - Manage TLS certificates for a gateway

