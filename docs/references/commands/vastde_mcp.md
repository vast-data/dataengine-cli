---
title: vastde mcp
description: MCP server management
---

# vastde mcp

MCP server management

## Synopsis

Manage MCP servers for AI assistants and code editors

## Subcommands

- [claude](vastde_mcp_claude.md) - Manage Claude Desktop MCP servers
- [cursor](vastde_mcp_cursor.md) - Manage Cursor MCP servers
- [start](vastde_mcp_start.md) - Start the MCP server
- [stream](vastde_mcp_stream.md) - Stream the MCP server over HTTP
- [tools](vastde_mcp_tools.md) - Export tools as JSON
- [vscode](vastde_mcp_vscode.md) - Manage VSCode MCP servers

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde](vastde.md) - VAST DataEngine CLI

