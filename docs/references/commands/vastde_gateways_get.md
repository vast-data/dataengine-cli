---
title: vastde gateways get
description: Get a VAST DataEngine gateway details
---

# vastde gateways get

Get a VAST DataEngine gateway details

## Synopsis

Get detailed information about a specific gateway.

This command retrieves comprehensive details about a single gateway identified by either its
GUID or name. The gateway details include:

- Gateway name, GUID, and VRN
- Kubernetes cluster and namespace
- Port and IP addresses
- Status (pending, deploying, ready, error)
- TLS certificates
- Assigned addresses
- Creation and modification timestamps

## Usage

```
vastde gateways get <GUID>|<name>
```

## Examples

```bash
  # Get gateway details by name
  vastde gateways get my-gateway

  # Get gateway details by GUID
  vastde gateways get a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Get gateway details as JSON
  vastde gateways get my-gateway --output json

  # Get gateway details as YAML
  vastde gateways get my-gateway --output yaml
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

- [vastde gateways](vastde_gateways.md) - Manage VAST DataEngine gateways

