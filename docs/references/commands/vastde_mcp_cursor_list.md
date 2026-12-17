---
title: vastde mcp cursor list
description: Show Cursor MCP servers
---

# vastde mcp cursor list

Show Cursor MCP servers

## Synopsis

Show all MCP servers configured in Cursor

## Usage

```
vastde mcp cursor list [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to Cursor config file |  |
| `--workspace` | bool | List from workspace settings (.cursor/mcp.json) instead of user settings |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp cursor](vastde_mcp_cursor.md) - Manage Cursor MCP servers

