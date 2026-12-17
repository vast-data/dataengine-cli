---
title: vastde mcp cursor enable
description: Add server to Cursor config
---

# vastde mcp cursor enable

Add server to Cursor config

## Synopsis

Add this application as an MCP server in Cursor

## Usage

```
vastde mcp cursor enable [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to Cursor config file |  |
| `-e`, `--env` | stringToString | Environment variables (e.g., --env KEY1=value1 --env KEY2=value2) |  |
| `--log-level` | string | Log level (debug, info, warn, error) |  |
| `--server-name` | string | Name for the MCP server (default: derived from executable name) |  |
| `--workspace` | bool | Add to workspace settings (.cursor/mcp.json) instead of user settings |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp cursor](vastde_mcp_cursor.md) - Manage Cursor MCP servers

