---
title: vastde mcp cursor disable
description: Remove server from Cursor config
---

# vastde mcp cursor disable

Remove server from Cursor config

## Synopsis

Remove this application from Cursor MCP servers

## Usage

```
vastde mcp cursor disable [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to Cursor config file |  |
| `--server-name` | string | Name of the MCP server to remove (default: derived from executable name) |  |
| `--workspace` | bool | Remove from workspace settings (.cursor/mcp.json) instead of user settings |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp cursor](vastde_mcp_cursor.md) - Manage Cursor MCP servers

