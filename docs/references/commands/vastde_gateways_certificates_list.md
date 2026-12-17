---
title: vastde gateways certificates list
description: List certificates for a gateway
---

# vastde gateways certificates list

List certificates for a gateway

## Synopsis

List certificates for a gateway

## Usage

```
vastde gateways certificates list <GUID>|<name>
```

## Examples

```bash
  # List certificates by gateway name
  vastde gateways certificates list my-gateway

  # List certificates by gateway GUID
  vastde gateways certificates list a1b2c3d4-e5f6-7890-abcd-ef1234567890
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

