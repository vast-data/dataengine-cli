---
title: vastde jwt-providers create
description: Create a VAST DataEngine JWT provider
---

# vastde jwt-providers create

Create a VAST DataEngine JWT provider

## Synopsis

Create a new external OIDC JWT provider in VAST DataEngine.

This command registers a JWT provider with an issuer and JWKS URI for use in gateway
security policies. Required fields:

1. Provider name (--name): DNS-1123 compliant identifier
2. JWKS URI (--jwks-uri): URL of the JSON Web Key Set endpoint

Optional fields include --issuer, --description, --tags, and --principal-claim.

The provider VRN returned on creation can be referenced in gateway security policies.
Kubernetes CRD deployment occurs when a security policy references the provider.

## Usage

```
vastde jwt-providers create [options]
```

## Examples

```bash
  # Create a JWT provider with required flags
  vastde jwt-providers create --name my-oidc \
    --jwks-uri https://auth.example.com/.well-known/jwks.json

  # Create with issuer and description
  vastde jwt-providers create --name my-oidc \
    --issuer https://auth.example.com/ \
    --jwks-uri https://auth.example.com/.well-known/jwks.json \
    --description "External OIDC provider"

  # Create from YAML configuration file
  vastde jwt-providers create --from-file jwt-provider.yaml

  # Dry-run to preview the API request
  vastde jwt-providers create --name my-oidc \
    --jwks-uri https://auth.example.com/.well-known/jwks.json \
    --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--description` | string | A description of the resource (optional) |  |
| `-f`, `--from-file` | string | Path to JWT provider config file (yaml|json) |  |
| `--issuer` | string | JWT issuer (optional) |  |
| `--jwks-uri` | string | URI for the JSON Web Key Set (required) |  |
| `-n`, `--name` | string | JWT provider name (DNS-1123 compliant) |  |
| `--principal-claim` | string | JWT claim used as the end-user identity (optional) |  |
| `--tags` | stringSlice | Custom tags to apply (optional) |  |

### Global options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--dry-run` | bool | Simulate the operation without making actual changes to the system |  |
| `-o`, `--output` | string | Output format: `json`, `yaml`, `human` | `human` |
| `--silent` | bool | Suppress UI outputs, such as spinner and success messages |  |
| `-v`, `--verbose` | int | Verbosity level (0-9): 0=standard, 1=verbose, 2=detailed, 3=extended, 4=debug, 5=trace | `0` |

## See Also

- [vastde jwt-providers](vastde_jwt-providers.md) - Manage VAST DataEngine JWT providers

