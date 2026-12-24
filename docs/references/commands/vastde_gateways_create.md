---
title: vastde gateways create
description: Create a VAST DataEngine gateway
---

# vastde gateways create

Create a VAST DataEngine gateway

## Synopsis

Create a new gateway in VAST DataEngine.

This command creates a gateway that provides external access to deployed services.
The default is HTTPS (https_enabled=true, http_enabled=false).

Required:
1. Gateway name (--name): DNS-1123 compliant identifier
2. Kubernetes cluster (--kubernetes-cluster): Cluster name or VRN
3. Namespace (--namespace): Kubernetes namespace

Certificates depend on the cluster:

Internal cluster (VAST-managed):
- Allowed: create with no certificate. The platform issues TLS for the gateway.
- Allowed: supply your own certificate with --tls-cert and --tls-key, or in --from-file.

External cluster:
- HTTPS, the default, requires a certificate. Pass --tls-cert and --tls-key, or put
  certificates (tls_crt and tls_key) in --from-file.
- Not allowed: an HTTPS gateway with no certificate. The API rejects it.
- HTTP-only: pass --http-only (sets http_enabled=true, https_enabled=false). No
  certificate is required. The API also requires the global config
  'provisioning.gateway.http_enabled' to be true.

Optional configuration:
- --port: Listen port (default: 443, range: 1-65535)
- --ip-addresses: Requested IP addresses (comma-separated)
- --http-only: Create an HTTP-only gateway (disables HTTPS)
- --tls-cert / --tls-key: PEM files for one TLS certificate. Both are required together.
  --ca-cert is optional. Use these flags or certificates in --from-file, not both.
- --description: Human-readable description
- --tags: Custom labels for organization

Gateways can also be configured from a YAML file using --from-file, which supports the
same fields as the API, including certificates. Command-line flags take precedence over
file values, except certificates, which must come from either the flags or the file.

## Usage

```
vastde gateways create [options]
```

## Examples

```bash
  # External cluster: HTTPS is the default and requires a certificate
  vastde gateways create --name my-gateway \
    --kubernetes-cluster my-cluster \
    --namespace default \
    --tls-cert cert.pem \
    --tls-key key.pem

  # Internal cluster: a certificate is optional; the platform issues TLS
  vastde gateways create --name my-gateway \
    --kubernetes-cluster my-cluster \
    --namespace default

  # External cluster: HTTP-only (no certificate; requires global HTTP config)
  vastde gateways create --name my-gateway \
    --kubernetes-cluster my-cluster \
    --namespace default \
    --http-only

  # Create gateway with custom port and IP addresses
  vastde gateways create --name api-gateway \
    --kubernetes-cluster my-cluster \
    --namespace production \
    --port 8443 \
    --ip-addresses 10.0.0.1 \
    --tls-cert cert.pem \
    --tls-key key.pem

  # Create gateway from YAML (certificates may be inlined as tls_crt and tls_key)
  vastde gateways create --from-file gateway-config.yaml

  # Dry-run to preview the API request without creating
  vastde gateways create --name test-gateway \
    --kubernetes-cluster my-cluster \
    --namespace default \
    --tls-cert cert.pem \
    --tls-key key.pem \
    --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--ca-cert` | string | Path to PEM-encoded CA certificate file (optional) |  |
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to gateway config file (yaml|json) |  |
| `--http-only` | bool | Create an HTTP-only gateway (http_enabled=true, https_enabled=false) |  |
| `--ip-addresses` | stringSlice | Requested IP addresses (comma-separated) |  |
| `--kubernetes-cluster` | string | Kubernetes cluster name or VRN |  |
| `-n`, `--name` | string | Gateway name (DNS-1123 compliant) |  |
| `--namespace` | string | Kubernetes namespace |  |
| `--port` | int32 | Gateway listen port (1-65535, default: 443) | `0` |
| `--tags` | stringSlice | Custom tags to apply. (optional) |  |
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

- [vastde gateways](vastde_gateways.md) - Manage VAST DataEngine gateways

