# CLI Reference

This document provides detailed information about using the DataDog Monitor Deployer command-line interface.

## Command Overview

The `dd-monitor` command provides several operations for managing DataDog monitors:

```bash
dd-monitor [command] [options] [arguments]
```

## Global Options

| Option      | Description                      |
| ----------- | -------------------------------- |
| `--version` | Show version information         |
| `--help`    | Show help message                |
| `--debug`   | Enable debug logging             |
| `--quiet`   | Suppress output except errors    |
| `--format`  | Output format (json, yaml, text) |

## Commands

### deploy

Deploy monitors from configuration file(s).

```bash
dd-monitor deploy [options] <config-file>...
```

#### Options

| Option       | Description                    |
| ------------ | ------------------------------ |
| `--dry-run`  | Validate without deploying     |
| `--force`    | Force update existing monitors |
| `--parallel` | Number of parallel deployments |
| `--timeout`  | Deployment timeout in seconds  |

#### Examples

```bash
# Deploy single configuration
dd-monitor deploy monitors/cpu.yaml

# Deploy multiple configurations
dd-monitor deploy monitors/*.yaml

# Dry run deployment
dd-monitor deploy --dry-run monitors/cpu.yaml

# Force update
dd-monitor deploy --force monitors/cpu.yaml
```

### validate

Validate monitor configuration file(s).

```bash
dd-monitor validate [options] <config-file>...
```

#### Options

| Option          | Description              |
| --------------- | ------------------------ |
| `--schema-only` | Only validate schema     |
| `--query-only`  | Only validate queries    |
| `--strict`      | Enable strict validation |

#### Examples

```bash
# Validate single configuration
dd-monitor validate monitors/cpu.yaml

# Validate multiple configurations
dd-monitor validate monitors/*.yaml

# Schema-only validation
dd-monitor validate --schema-only monitors/cpu.yaml
```

### list

List existing monitors.

```bash
dd-monitor list [options]
```

#### Options

| Option     | Description                       |
| ---------- | --------------------------------- |
| `--name`   | Filter by name                    |
| `--tag`    | Filter by tag (multiple allowed)  |
| `--type`   | Filter by monitor type            |
| `--format` | Output format (table, json, yaml) |

#### Examples

```bash
# List all monitors
dd-monitor list

# Filter by name
dd-monitor list --name "CPU"

# Filter by tags
dd-monitor list --tag "env:production" --tag "service:web"

# JSON output
dd-monitor list --format json
```

### delete

Delete monitor(s) by ID.

```bash
dd-monitor delete [options] <monitor-id>...
```

#### Options

| Option      | Description                |
| ----------- | -------------------------- |
| `--force`   | Skip confirmation          |
| `--dry-run` | Show what would be deleted |

#### Examples

```bash
# Delete single monitor
dd-monitor delete 12345

# Delete multiple monitors
dd-monitor delete 12345 67890

# Force delete without confirmation
dd-monitor delete --force 12345
```

### export

Export existing monitors to configuration file.

```bash
dd-monitor export [options] [monitor-id]
```

#### Options

| Option               | Description                |
| -------------------- | -------------------------- |
| `--output`           | Output file path           |
| `--format`           | Output format (yaml, json) |
| `--include-defaults` | Include default values     |

#### Examples

```bash
# Export all monitors
dd-monitor export --output monitors.yaml

# Export specific monitor
dd-monitor export 12345 --output cpu.yaml

# Export as JSON
dd-monitor export --format json --output monitors.json
```

### diff

Show differences between configuration and deployed monitors.

```bash
dd-monitor diff [options] <config-file>
```

#### Options

| Option             | Description                    |
| ------------------ | ------------------------------ |
| `--format`         | Diff format (unified, context) |
| `--color`          | Enable color output            |
| `--ignore-options` | Ignore option differences      |

#### Examples

```bash
# Show differences
dd-monitor diff monitors/cpu.yaml

# Colored unified diff
dd-monitor diff --format unified --color monitors/cpu.yaml
```

## Environment Variables

The CLI respects the following environment variables:

| Variable     | Description                          |
| ------------ | ------------------------------------ |
| `DD_API_KEY` | DataDog API key                      |
| `DD_APP_KEY` | DataDog application key              |
| `DD_SITE`    | DataDog site (e.g., "datadoghq.com") |
| `DD_ENV`     | Default environment tag              |

## Configuration File

The CLI can be configured using a configuration file at `~/.dd-monitor.yaml`:

```yaml
default_options:
  parallel: 4
  timeout: 30
  format: yaml

environments:
  production:
    api_key: ${PROD_DD_API_KEY}
    app_key: ${PROD_DD_APP_KEY}
  staging:
    api_key: ${STAGING_DD_API_KEY}
    app_key: ${STAGING_DD_APP_KEY}
```

## Exit Codes

| Code | Description          |
| ---- | -------------------- |
| 0    | Success              |
| 1    | General error        |
| 2    | Configuration error  |
| 3    | Validation error     |
| 4    | API error            |
| 5    | Authentication error |

## Examples

### Common Workflows

#### Initial Deployment

```bash
# Validate configuration
dd-monitor validate monitors/*.yaml

# Dry run deployment
dd-monitor deploy --dry-run monitors/*.yaml

# Deploy monitors
dd-monitor deploy monitors/*.yaml
```

#### Update Existing Monitors

```bash
# Show changes
dd-monitor diff monitors/cpu.yaml

# Deploy updates
dd-monitor deploy --force monitors/cpu.yaml
```

#### Monitor Management

```bash
# List monitors with specific tag
dd-monitor list --tag "service:web"

# Export those monitors
dd-monitor export --tag "service:web" --output web-monitors.yaml

# Delete specific monitor
dd-monitor delete 12345
```

## Additional Resources

- [Configuration Guide](Configuration-Guide)
- [Monitor Examples](Monitor-Examples)
- [Best Practices](Best-Practices)
- [Troubleshooting](Troubleshooting)
