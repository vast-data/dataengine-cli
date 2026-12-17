---
title: vastde mcp start
description: Start the MCP server
---

# vastde mcp start

Start the MCP server

## Synopsis

Start stdio server to expose CLI commands to AI assistants

## Usage

```
vastde mcp start [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--log-level` | string | Log level (debug, info, warn, error) |  |
| `--read-only` | bool | Expose only read-only tools (get/list/inspect/view/version/status/describe/names). Also set via VASTDE_MCP_READ_ONLY=true |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde mcp](vastde_mcp.md) - MCP server management

