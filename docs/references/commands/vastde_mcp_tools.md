---
title: vastde mcp tools
description: Export tools as JSON
---

# vastde mcp tools

Export tools as JSON

## Synopsis

Export available MCP tools to mcp-tools.json for inspection

## Usage

```
vastde mcp tools [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--log-level` | string | Log level (debug, info, warn, error) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp](vastde_mcp.md) - MCP server management

