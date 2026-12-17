---
title: vastde mcp vscode
description: Manage VSCode MCP servers
---

# vastde mcp vscode

Manage VSCode MCP servers

## Synopsis

Manage MCP server configuration for Visual Studio Code

## Subcommands

- [disable](vastde_mcp_vscode_disable.md) - Remove server from VSCode config
- [enable](vastde_mcp_vscode_enable.md) - Add server to VSCode config
- [list](vastde_mcp_vscode_list.md) - Show VSCode MCP servers

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp](vastde_mcp.md) - MCP server management

