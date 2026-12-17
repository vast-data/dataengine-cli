---
title: vastde services init
description: Generate a VAST DataEngine service scaffold
---

# vastde services init

Generate a VAST DataEngine service scaffold

## Synopsis

Initialize a new VAST DataEngine service project with scaffolding and templates.

This command generates a basic service project structure with the specified service name.
The service name is used to create a project directory containing:
- Service handler template code with REST endpoints and MCP tools
- Configuration files (requirements.txt, Aptfile, customDeps)
- README.md with comprehensive development guide
- File .vastignore with file patterns to exclude from the build artifact (follows gitignore format, defaults to empty)

Services are long-running server applications that expose REST API endpoints and/or
MCP (Model Context Protocol) tools. Unlike functions which are invoked per-event,
services remain running to serve traffic continuously.

Currently supported language templates:
- python-pip: Python service with pip package management

After initialization, you can:
1. Navigate to the service directory (created with the service name)
2. Modify the handler code to add your endpoints and tools
3. Add dependencies to the requirements file
4. Optionally add file patterns to .vastignore to exclude files from the build artifact
5. Build the service image using 'services build'
6. Deploy the service to DataEngine using 'services create'

The --target flag specifies where to create the project directory (defaults to current directory).
The --handler flag specifies the name of the main handler file (defaults to main.py).

## Examples

```bash
  # Initialize Python service scaffold in current directory
  vastde services init python-pip my-service

  # Initialize service scaffold in specific directory
  vastde services init python-pip my-api --target ./my-services

  # Initialize with custom handler file name
  vastde services init python-pip my-api --handler app.py

  # Complete workflow: init, build, and deploy
  vastde services init python-pip my-api --target ./my-services
  cd ./my-services/my-api
  # Edit handler code...
  vastde services build my-api --handler main.py --target .
  vastde services create --name my-api --image-tag latest ...
```

## Subcommands

- [python-pip](vastde_services_init_python-pip.md) - Generate a Python pip scaffold for a VAST DataEngine service

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-H`, `--handler` | string | Name of the handler file (default is main.py) | `main.py` |
| `-t`, `--target` | string | The service target folder (default is current directory) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde services](vastde_services.md) - Manage VAST DataEngine services

