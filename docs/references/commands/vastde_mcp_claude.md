---
title: vastde mcp claude
description: Manage Claude Desktop MCP servers
---

# vastde mcp claude

Manage Claude Desktop MCP servers

## Synopsis

Manage MCP server configuration for Claude Desktop

## Subcommands

- [disable](vastde_mcp_claude_disable.md) - Remove server from Claude config
- [enable](vastde_mcp_claude_enable.md) - Add server to Claude config
- [list](vastde_mcp_claude_list.md) - Show Claude MCP servers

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

