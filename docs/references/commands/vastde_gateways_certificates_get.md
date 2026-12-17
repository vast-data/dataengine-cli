---
title: vastde gateways certificates get
description: Get certificate details from a gateway
---

# vastde gateways certificates get

Get certificate details from a gateway

## Synopsis

Get certificate details from a gateway

## Usage

```
vastde gateways certificates get <GUID>|<name> <cert-id>
```

## Examples

```bash
  # Get certificate details
  vastde gateways certificates get my-gateway abc123

  # Get certificate with JSON output
  vastde gateways certificates get my-gateway abc123 --output json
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

