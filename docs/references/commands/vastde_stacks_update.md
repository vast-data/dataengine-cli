---
title: vastde stacks update
description: Update a VAST DataEngine stack
---

# vastde stacks update

Update a VAST DataEngine stack

## Synopsis

Update a VAST DataEngine stack

## Usage

```
vastde stacks update <GUID>|<name> [options]
```

## Examples

```bash
  # Update stack from a YAML or JSON file
  vastde stacks update my-stack --from-file updated-stack.yaml

  # Update stack by GUID
  vastde stacks update a1b2c3d4-e5f6-7890-abcd-ef1234567890 --from-file updated-stack.yaml

  # Update and immediately deploy the stack
  vastde stacks update my-stack --from-file updated-stack.yaml --deploy

  # Dry-run to preview changes
  vastde stacks update my-stack --from-file updated-stack.yaml --dry-run

  # Output as JSON
  vastde stacks update my-stack --from-file updated-stack.yaml --output json
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--deploy` | bool | Deploy the stack after update |  |
| `--description` | string | Stack description (overrides config) |  |
| `-f`, `--from-file` | string | Stack config as JSON string or @path/to/file.yaml|json |  |
| `--kubernetes-cluster-vrn` | string | Kubernetes cluster VRN (overrides config) |  |
| `--namespace` | string | Stack namespace (overrides config) |  |
| `--tags` | stringSlice | Stack tags (overrides config) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde stacks](vastde_stacks.md) - Manage VAST DataEngine stacks

