---
title: vastde mcp vscode list
description: Show VSCode MCP servers
---

# vastde mcp vscode list

Show VSCode MCP servers

## Synopsis

Show all MCP servers configured in VSCode

## Usage

```
vastde mcp vscode list [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to VSCode config file |  |
| `--workspace` | bool | List from workspace settings (.vscode/mcp.json) instead of user settings |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp vscode](vastde_mcp_vscode.md) - Manage VSCode MCP servers

