---
title: vastde agents update
description: Update a VAST DataEngine agent
---

# vastde agents update

Update a VAST DataEngine agent

## Synopsis

Update configuration of an existing agent.

This command modifies agent-level properties identified by GUID or name using a PATCH request.
You can update:

- Description (--description)
- Tags (--tags)
- Default revision number (--default-revision-number)

Note: Agent name cannot be changed after creation.

Note: Revision-level fields (artifact_source, image_tag, container_registry_vrn) cannot
be updated via this command. To deploy a new image, use 'vastde agents revisions create'.

Updates can be specified via command-line flags or a YAML configuration file (--from-file).
When using a file, command-line flags take precedence over file values.

## Usage

```
vastde agents update <GUID>|<name> [options]
```

## Examples

```bash
  # Update agent description
  vastde agents update my-agent \
    --description "Updated AI processing agent"

  # Update agent tags
  vastde agents update my-agent \
    --tags "production,ai,v2"

  # Change the default revision an agent serves
  vastde agents update my-agent \
    --default-revision-number 3

  # Update multiple properties at once
  vastde agents update my-agent \
    --description "Production-ready agent" \
    --tags "production,critical" \
    --default-revision-number 2

  # Update from YAML configuration file
  vastde agents update my-agent --from-file updated-config.yaml

  # Deploy a new image (creates a new agent revision)
  vastde agents revisions create my-agent --image-tag v2.0.0

  # Dry-run to preview changes without applying
  vastde agents update my-agent \
    --description "New description" \
    --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--default-revision-number` | int32 | Default revision number | `0` |
| `--description` | string | A description of the resource. (optional) |  |
| `-f`, `--from-file` | string | Path to agent config file (yaml|json) |  |
| `--tags` | stringSlice | Custom tags to apply. (optional) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

