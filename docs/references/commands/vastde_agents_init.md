---
title: vastde agents init
description: Generate a VAST DataEngine agent scaffold
---

# vastde agents init

Generate a VAST DataEngine agent scaffold

## Synopsis

Initialize a new VAST DataEngine agent project with scaffolding and templates.

This command generates a basic agent project structure with the specified agent name.
The agent name is used to create a project directory containing:
- Agent handler template code with REST endpoints and framework-agnostic placeholders
- Configuration files (requirements.txt, Aptfile, customDeps)
- README.md with comprehensive development guide
- File .vastignore with file patterns to exclude from the build artifact (follows gitignore format, defaults to empty)

Agents are AI-powered applications that expose REST API endpoints and remain running to
serve traffic, similar to services, but configured with agent-specific runtime support so
you can bring your own agent framework (Agno, CrewAI, LangChain, Google ADK, OpenAI SDK, etc.).

Currently supported language templates:
- python-pip: Python agent with pip package management

After initialization, you can:
1. Navigate to the agent directory (created with the agent name)
2. Modify the handler code to add your agent logic and endpoints
3. Add dependencies to the requirements file
4. Optionally add file patterns to .vastignore to exclude files from the build artifact
5. Build the agent image using 'agents build'
6. Deploy the agent to DataEngine using 'agents create'

The --target flag specifies where to create the project directory (defaults to current directory).
The --handler flag specifies the name of the main handler file (defaults to agent_handler.py).

## Examples

```bash
  # Initialize Python agent scaffold in current directory
  vastde agents init python-pip my-agent

  # Initialize agent scaffold in specific directory
  vastde agents init python-pip my-agent --target ./my-agents

  # Initialize with custom handler file name
  vastde agents init python-pip my-agent --handler agent.py

  # Complete workflow: init, build, and deploy
  vastde agents init python-pip my-agent --target ./my-agents
  cd ./my-agents/my-agent
  # Edit agent code...
  vastde agents build my-agent --handler agent_handler.py --target .
  vastde agents create --name my-agent --image-tag latest ...
```

## Subcommands

- [python-pip](vastde_agents_init_python-pip.md) - Generate a Python pip scaffold for a VAST DataEngine agent

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `-H`, `--handler` | string | Name of the handler file (default is agent_handler.py) | `agent_handler.py` |
| `-t`, `--target` | string | The agent target folder (default is current directory) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde agents](vastde_agents.md) - Manage VAST DataEngine agents

