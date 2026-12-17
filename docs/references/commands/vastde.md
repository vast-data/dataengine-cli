---
title: vastde
description: VAST DataEngine CLI
---

# vastde

VAST DataEngine CLI

## Synopsis

The VAST DataEngine CLI (vastde) is a command-line interface for managing and interacting with VAST DataEngine resources.

VAST DataEngine is a serverless computing platform that enables you to build and deploy event-driven applications
using functions, pipelines, and triggers. The CLI provides comprehensive management capabilities for all DataEngine
entities including functions, pipelines, triggers, compute clusters, container registries, and more.

The CLI supports multiple output formats (human-readable, JSON, YAML) and includes features like dry-run mode
for safe operation testing, verbose logging for debugging, and integrated telemetry access for monitoring.

## Subcommands

- [agents](vastde_agents.md) - Manage VAST DataEngine agents
- [api-tokens](vastde_api-tokens.md) - Manage VMS API tokens
- [buckets](vastde_buckets.md) - Manage VAST DataEngine buckets
- [builders](vastde_builders.md) - View and select VAST DataEngine builder images
- [completion](vastde_completion.md) - Generate the autocompletion script for the specified shell
- [compute-clusters](vastde_compute-clusters.md) - Manage VAST DataEngine compute clusters
- [config](vastde_config.md) - Manage CLI configuration
- [container-registries](vastde_container-registries.md) - Manage VAST DataEngine container registries
- [doc](vastde_doc.md) - Generate CLI documentation
- [functions](vastde_functions.md) - Manage VAST DataEngine functions
- [gateways](vastde_gateways.md) - Manage VAST DataEngine gateways
- [install](vastde_install.md) - Install DataEngine on a Kubernetes cluster
- [jwt-providers](vastde_jwt-providers.md) - Manage VAST DataEngine JWT providers
- [logs](vastde_logs.md) - View VAST DataEngine logs
- [mcp](vastde_mcp.md) - MCP server management
- [metrics](vastde_metrics.md) - View VAST DataEngine metrics
- [pipelines](vastde_pipelines.md) - Manage VAST DataEngine pipelines
- [services](vastde_services.md) - Manage VAST DataEngine services
- [setup-dataengine](vastde_setup-dataengine.md) - Setup VAST DataEngine provisioning
- [stacks](vastde_stacks.md) - Manage VAST DataEngine stacks
- [status](vastde_status.md) - Get the status of a DataEngine release
- [topics](vastde_topics.md) - Manage VAST DataEngine topics
- [traces](vastde_traces.md) - View VAST DataEngine traces
- [triggers](vastde_triggers.md) - Manage VAST DataEngine triggers
- [uninstall](vastde_uninstall.md) - Uninstall DataEngine from a Kubernetes cluster
- [upgrade](vastde_upgrade.md) - Upgrade DataEngine on a Kubernetes cluster
- [version](vastde_version.md) - CLI version

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

