---
title: vastde mcp claude disable
description: Remove server from Claude config
---

# vastde mcp claude disable

Remove server from Claude config

## Synopsis

Remove this application from Claude Desktop MCP servers

## Usage

```
vastde mcp claude disable [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to Claude config file |  |
| `--server-name` | string | Name of the MCP server to remove (default: derived from executable name) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp claude](vastde_mcp_claude.md) - Manage Claude Desktop MCP servers

