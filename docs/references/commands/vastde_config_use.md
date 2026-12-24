---
title: vastde config use
description: Set the active configuration profile
---

# vastde config use

Set the active configuration profile

## Synopsis

Set the persisted active profile in ~/.vast/config.toml.

This updates active_profile for later CLI invocations. For a single process without
rewriting the file, set VAST_PROFILE instead. Field env vars (VAST_TENANT, etc.) still
override values within the selected profile; precedence is field env vars, then
VAST_PROFILE, then active_profile in the file.

## Usage

```
vastde config use <profile>
```

## Examples

```bash
  # Switch to the staging profile
  vastde config use staging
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

- [vastde config](vastde_config.md) - Manage CLI configuration

