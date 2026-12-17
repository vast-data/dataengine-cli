---
title: vastde gateways delete
description: Delete a VAST DataEngine gateway
---

# vastde gateways delete

Delete a VAST DataEngine gateway

## Synopsis

Delete a gateway from VAST DataEngine.

This command removes a gateway identified by its GUID or name from DataEngine. After deletion,
the gateway can no longer be used for routing traffic.

Important considerations:
- Any active routes through this gateway will be affected
- TLS certificates associated with this gateway will be removed


DESTRUCTIVE: this command deletes, unlinks, or revokes resources.

## Usage

```
vastde gateways delete <GUID>|<name>
```

## Examples

```bash
  # Delete gateway by name
  vastde gateways delete old-gateway

  # Delete gateway by GUID
  vastde gateways delete a1b2c3d4-e5f6-7890-abcd-ef1234567890

  # Dry-run deletion to preview the operation
  vastde gateways delete test-gateway --dry-run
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

