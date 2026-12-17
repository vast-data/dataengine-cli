---
title: vastde stacks list
description: List VAST DataEngine stacks
---

# vastde stacks list

List VAST DataEngine stacks

## Synopsis

List VAST DataEngine stacks

## Usage

```
vastde stacks list [options]
```

## Examples

```bash
  # List all stacks
  vastde stacks list

  # Filter by name, GUID, namespace, status, or cluster
  vastde stacks list --name my-stack
  vastde stacks list --guid a1b2c3d4-e5f6-7890-abcd-ef1234567890
  vastde stacks list --namespace production
  vastde stacks list --status deployed
  vastde stacks list --kubernetes-cluster-vrn vast:dataengine:kubernetes-clusters:my-cluster

  # Paginate results
  vastde stacks list --limit 10

  # Output as JSON or YAML
  vastde stacks list --output json
  vastde stacks list --output yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--cursor` | string | Pagination cursor for the next page of results |  |
| `--guid` | string | Filter stacks by GUID |  |
| `--kubernetes-cluster-vrn` | string | Filter stacks by Kubernetes cluster VRN |  |
| `-l`, `--limit` | int32 | Maximum number of items to display (0 = no limit) | `0` |
| `-n`, `--name` | string | Filter stacks by name |  |
| `--namespace` | string | Filter stacks by namespace |  |
| `--status` | string | Filter stacks by status |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde stacks](vastde_stacks.md) - Manage VAST DataEngine stacks

