---
title: vastde mcp vscode disable
description: Remove server from VSCode config
---

# vastde mcp vscode disable

Remove server from VSCode config

## Synopsis

Remove this application from VSCode MCP servers

## Usage

```
vastde mcp vscode disable [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to VSCode config file |  |
| `--server-name` | string | Name of the MCP server to remove (default: derived from executable name) |  |
| `--workspace` | bool | Remove from workspace settings (.vscode/mcp.json) instead of user settings |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp vscode](vastde_mcp_vscode.md) - Manage VSCode MCP servers

