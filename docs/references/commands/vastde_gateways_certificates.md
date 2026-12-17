---
title: vastde gateways certificates
description: Manage TLS certificates for a gateway
---

# vastde gateways certificates

Manage TLS certificates for a gateway

## Synopsis

Manage TLS certificates attached to a gateway.

Certificates are used for HTTPS termination on gateway routes. Each gateway can
have multiple certificates for different hostname patterns.

## Subcommands

- [delete](vastde_gateways_certificates_delete.md) - Delete a certificate from a gateway
- [get](vastde_gateways_certificates_get.md) - Get certificate details from a gateway
- [list](vastde_gateways_certificates_list.md) - List certificates for a gateway
- [upload](vastde_gateways_certificates_upload.md) - Upload a TLS certificate to a gateway

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde gateways](vastde_gateways.md) - Manage VAST DataEngine gateways

