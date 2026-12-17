---
title: vastde gateways certificates upload
description: Upload a TLS certificate to a gateway
---

# vastde gateways certificates upload

Upload a TLS certificate to a gateway

## Synopsis

Upload a TLS certificate to a gateway for HTTPS termination.

The certificate and private key must be PEM-encoded files. An optional CA
certificate can be provided for chain verification.

## Usage

```
vastde gateways certificates upload <GUID>|<name> [options]
```

## Examples

```bash
  # Upload certificate and key
  vastde gateways certificates upload my-gateway \
    --tls-cert cert.pem \
    --tls-key key.pem

  # Upload with CA certificate
  vastde gateways certificates upload my-gateway \
    --tls-cert cert.pem \
    --tls-key key.pem \
    --ca-cert ca.pem
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--ca-cert` | string | Path to PEM-encoded CA certificate file (optional) |  |
| `--tls-cert` | string | Path to PEM-encoded TLS certificate file |  |
| `--tls-key` | string | Path to PEM-encoded private key file |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde gateways certificates](vastde_gateways_certificates.md) - Manage TLS certificates for a gateway

