---
title: vastde agents run
description: Run a built VAST DataEngine agent as a local container
---

# vastde agents run

Run a built VAST DataEngine agent as a local container

## Synopsis

Run a built agent container locally using Docker for testing and development.

This command starts an agent container on your local machine, allowing you to test agent
behavior before deploying to DataEngine. The agent runs in Docker and exposes its handler
endpoints on the specified port.

Prerequisites:
- Docker must be installed and running
- Agent image must be built using 'agents build'

Runtime configuration:
- --port: Local port to expose (default: 8080)
- --config: Path to config.yaml with environment variables and secrets
- --loglevel: Agent log level (DEBUG|INFO|WARNING|ERROR|CRITICAL)
- --image-tag: Image tag to run (default: latest)
- --detach: Run in background mode

The config.yaml file can define:
- envs: Environment variables passed to the agent
- secrets: Secret data mounted as files in /secrets directory
- configmaps: ConfigMap data mounted as files in /configmaps directory

In foreground mode, logs appear in real-time. Press Ctrl+C to stop the agent.
In detached mode (--detach), the container runs in the background.

Local testing workflow:
1. Build agent: vastde agents build my-agent --handler agent.py
2. Run locally: vastde agents run my-agent
3. Test endpoints at http://localhost:8080
4. Iterate on code and rebuild as needed

## Usage

```
vastde agents run <name> [options]
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-c`, `--config` | string | Path to config.yaml file |  |
| `-d`, `--detach` | bool | Run the container in detached mode |  |
| `-T`, `--image-tag` | string | Image tag to run | `latest` |
| `-l`, `--loglevel` | string | Log level (defaults to INFO) | `INFO` |
| `-p`, `--port` | int | Local port to bind to the container | `8080` |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

