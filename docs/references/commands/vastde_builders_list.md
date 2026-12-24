---
title: vastde builders list
description: List available vast-builder images from Docker Hub
---

# vastde builders list

List available vast-builder images from Docker Hub

## Synopsis

List available vast-builder image tags from Docker Hub.

This command fetches the latest available builder image tags from the
vastdataorg/vast-builder repository on Docker Hub, including metadata
such as image size and last updated date.

Only release tags are shown by default. Use --dev to also include dev,
release-candidate, and legacy tags.

## Usage

```
vastde builders list [options]
```

## Examples

```bash
  # List the latest 25 release builder images
  vastde builders list

  # List the latest 50 release builder images
  vastde builders list --page-size 50

  # List all builder images, including dev, rc, and legacy tags
  vastde builders list --dev

  # List release builder images in JSON format
  vastde builders list --output json

  # List release builder images in YAML format
  vastde builders list -o yaml
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dev` | bool | Include dev, rc, and legacy builder tags |  |
| `--page-size` | int | Number of tags to display (counted after filtering if applied) | `25` |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde builders](vastde_builders.md) - View and select VAST DataEngine builder images

