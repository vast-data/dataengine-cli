---
title: vastde agents init python-pip
description: Generate a Python pip scaffold for a VAST DataEngine agent
---

# vastde agents init python-pip

Generate a Python pip scaffold for a VAST DataEngine agent

## Synopsis

Generate a Python pip scaffold for a VAST DataEngine agent

## Usage

```
vastde agents init python-pip <name>
```

## Options

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-H`, `--handler` | string | Name of the handler file (default is agent_handler.py) | `agent_handler.py` |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-t`, `--target` | string | The agent target folder (default is current directory) |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents init](vastde_agents_init.md) - Generate a VAST DataEngine agent scaffold

