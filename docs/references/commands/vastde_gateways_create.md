---
title: vastde gateways create
description: Create a VAST DataEngine gateway
---

# vastde gateways create

Create a VAST DataEngine gateway

## Synopsis

Create a new gateway in VAST DataEngine.

This command creates a gateway that provides external access to deployed services
via TLS-terminated routing. Creating a gateway requires:

1. Gateway name (--name): DNS-1123 compliant identifier
2. Kubernetes cluster (--kubernetes-cluster): Cluster name or VRN
3. Namespace (--namespace): Kubernetes namespace

Optional configuration:
- --port: Listen port (default: 443, range: 1-65535)
- --ip-addresses: Requested IP addresses (comma-separated)
- --description: Human-readable description
- --tags: Custom labels for organization

Gateways can also be configured from a YAML file using --from-file, which supports all the
same options as command-line flags. Command-line flags take precedence over file values.

## Usage

```
vastde gateways create [options]
```

## Examples

```bash
  # Create a gateway with minimal required flags
  vastde gateways create --name my-gateway \
    --kubernetes-cluster my-cluster \
    --namespace default

  # Create gateway with custom port and IP addresses
  vastde gateways create --name api-gateway \
    --kubernetes-cluster my-cluster \
    --namespace production \
    --port 8443 \
    --ip-addresses "10.0.0.1,10.0.0.2"

  # Create gateway with description and tags
  vastde gateways create --name web-gateway \
    --kubernetes-cluster my-cluster \
    --namespace web \
    --description "Web traffic gateway" \
    --tags "production,web"

  # Create gateway from YAML configuration file
  vastde gateways create --from-file gateway-config.yaml

  # Dry-run to preview the API request without creating
  vastde gateways create --name test-gateway \
    --kubernetes-cluster my-cluster \
    --namespace default \
    --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to gateway config file (yaml|json) |  |
| `--ip-addresses` | stringSlice | Requested IP addresses (comma-separated) |  |
| `--kubernetes-cluster` | string | Kubernetes cluster name or VRN |  |
| `-n`, `--name` | string | Gateway name (DNS-1123 compliant) |  |
| `--namespace` | string | Kubernetes namespace |  |
| `--port` | int32 | Gateway listen port (1-65535, default: 443) | `0` |
| `--tags` | stringSlice | Custom tags to apply. (optional) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde gateways](vastde_gateways.md) - Manage VAST DataEngine gateways

