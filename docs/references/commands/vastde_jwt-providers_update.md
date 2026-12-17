---
title: vastde jwt-providers update
description: Update a VAST DataEngine JWT provider
---

# vastde jwt-providers update

Update a VAST DataEngine JWT provider

## Synopsis

Update configuration of an existing JWT provider.

This command modifies JWT provider properties identified by GUID or name using a PATCH
request. You can update issuer, JWKS URI, description, tags, and principal claim.

Note: Provider name cannot be changed after creation. The default VMS provider (name=vms)
cannot have its issuer or jwks_uri changed.

Updates can be specified via command-line flags or a YAML configuration file (--from-file).
When using a file, command-line flags take precedence over file values.

## Usage

```
vastde jwt-providers update <GUID>|<name> [options]
```

## Examples

```bash
  # Update JWT provider issuer
  vastde jwt-providers update my-oidc --issuer https://auth.example.com/

  # Update JWKS URI
  vastde jwt-providers update my-oidc \
    --jwks-uri https://auth.example.com/.well-known/jwks.json

  # Update from YAML configuration file
  vastde jwt-providers update my-oidc --from-file updated-config.yaml

  # Update principal claim used for end-user identity
  vastde jwt-providers update my-oidc --principal-claim email

  # Reset principal claim to the provider default
  vastde jwt-providers update my-oidc --principal-claim ""

  # Dry-run to preview changes
  vastde jwt-providers update my-oidc --description "Updated provider" --dry-run
```

## Options

### Command-specific options

| Flag | Type | Description | Default |
|------|------|-------------|----------|
| `--description` | string | A description of the resource (optional) |  |
| `-f`, `--from-file` | string | Path to JWT provider config file (yaml|json) |  |
| `--issuer` | string | JWT issuer |  |
| `--jwks-uri` | string | URI for the JSON Web Key Set |  |
| `--principal-claim` | string | JWT claim used as the end-user identity; pass "" to reset to the default |  |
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

