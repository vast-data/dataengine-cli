---
title: vastde services run
description: Run a built VAST DataEngine service as a local container
---

# vastde services run

Run a built VAST DataEngine service as a local container

## Synopsis

Run a built service container locally using Docker for testing and development.

This command starts a service container on your local machine, allowing you to test service
behavior before deploying to DataEngine. The service runs in Docker and exposes its handler
endpoints on the specified port.

Prerequisites:
- Docker must be installed and running
- Service image must be built using 'services build'

Runtime configuration:
- --port: Local port to expose (default: 8080)
- --config: Path to config.yaml with environment variables and secrets
- --loglevel: Service log level (DEBUG|INFO|WARNING|ERROR|CRITICAL)
- --image-tag: Image tag to run (default: latest)
- --detach: Run in background mode

The config.yaml file can define:
- envs: Environment variables passed to the service
- secrets: Secret data mounted as files in /secrets directory
- configmaps: ConfigMap data mounted as files in /configmaps directory

In foreground mode, logs appear in real-time. Press Ctrl+C to stop the service.
In detached mode (--detach), the container runs in the background.

Local testing workflow:
1. Build service: vastde services build my-service --handler app.py
2. Run locally: vastde services run my-service
3. Test endpoints at http://localhost:8080
4. Iterate on code and rebuild as needed

## Usage

```
vastde services run <name> [options]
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

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

