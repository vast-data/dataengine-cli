---
title: vastde mcp claude list
description: Show Claude MCP servers
---

# vastde mcp claude list

Show Claude MCP servers

## Synopsis

Show all MCP servers configured in Claude Desktop

## Usage

```
vastde mcp claude list [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--config-path` | string | Path to Claude config file |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp claude](vastde_mcp_claude.md) - Manage Claude Desktop MCP servers

