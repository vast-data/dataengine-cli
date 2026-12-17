---
title: vastde stacks create
description: Create a VAST DataEngine stack
---

# vastde stacks create

Create a VAST DataEngine stack

## Synopsis

Create a VAST DataEngine stack

## Usage

```
vastde stacks create [options]
```

## Examples

```bash
  # Create stack from a YAML or JSON file
  vastde stacks create --from-file stack-config.yaml

  # Create stack using individual flags (no file needed)
  vastde stacks create --name my-stack --namespace default \
    --kubernetes-cluster-vrn vast:dataengine:kubernetes-clusters:my-cluster

  # Override a field from the config file
  vastde stacks create --from-file stack-config.yaml --namespace staging

  # Create and immediately deploy the stack
  vastde stacks create --from-file stack-config.yaml --deploy

  # Dry-run to preview the API request
  vastde stacks create --from-file stack-config.yaml --dry-run

  # Output as JSON
  vastde stacks create --from-file stack-config.yaml --output json
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--deploy` | bool | Deploy the stack after creation |  |
| `--description` | string | Stack description (overrides config) |  |
| `-f`, `--from-file` | string | Path to YAML/JSON config file, raw JSON string, or @path/to/file |  |
| `--kubernetes-cluster-vrn` | string | Kubernetes cluster VRN (overrides config) |  |
| `-n`, `--name` | string | Stack name (overrides config) |  |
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

