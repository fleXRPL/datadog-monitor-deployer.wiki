# DataDog Monitor Deployer

Welcome to the DataDog Monitor Deployer project! This tool enables automated deployment and management of DataDog monitors using configuration as code.

## Overview

DataDog Monitor Deployer is a Python package that allows you to define, version, and deploy DataDog monitors using YAML/JSON configuration files. It integrates seamlessly with CI/CD pipelines (particularly GitHub Actions) to automate monitor management in your DataDog environment.

## Key Features

- **Configuration as Code**: Define monitors using YAML/JSON configuration files
- **Automated Deployment**: Deploy monitors automatically via GitHub Actions
- **Version Control**: Track monitor changes through Git
- **Secure Credentials Management**: Handle DataDog API credentials securely
- **Templating Support**: Create dynamic monitor messages using templating
- **Extensible Architecture**: Easy to extend and customize

## Documentation

### Getting Started

- [Installation Guide](Installation)
- [Getting Started Guide](Getting-Started)
- [First Monitor](First-Monitor)
- [Configuration Guide](Configuration-Guide)

### Monitor Examples

- [Monitor Examples](Monitor-Examples)
- [Metric Monitors](Metric-Monitors)
- [Log Monitors](Log-Monitors)
- [APM Monitors](APM-Monitors)

### Advanced Topics

- [Templating Guide](Templating-Guide)
- [Best Practices](Best-Practices)
- [Architecture](Architecture)
- [Security](Security)

### Reference

- [CLI Reference](CLI-Reference)
- [API Reference](API-Reference)
- [Troubleshooting](Troubleshooting)

### Project Information

- [Contributing](Contributing)
- [Support](Support)
- [License](License)

### AI Assessment

- [AI Assessment](AI-Assessment)

## Quick Start

```bash
# Install the package
pip install datadog-monitor-deployer

# Set up credentials
export DD_API_KEY='your-api-key'
export DD_APP_KEY='your-app-key'

# Deploy your first monitor
dd-monitor deploy monitor.yaml
```

For more detailed instructions, visit our [Getting Started Guide](Getting-Started).

## Community and Support

- [GitHub Issues](https://github.com/fleXRPL/datadog-monitor-deployer/issues) - Bug reports and feature requests
- [GitHub Discussions](https://github.com/fleXRPL/datadog-monitor-deployer/discussions) - Community discussions and questions
- [Support](Support) - Additional support resources and contact information

## Project Status

[![PyPI version](https://img.shields.io/pypi/v/datadog-monitor-deployer.svg)](https://pypi.org/project/datadog-monitor-deployer/)
[![CI/CD Pipeline](https://github.com/fleXRPL/datadog-monitor-deployer/actions/workflows/workflow.yml/badge.svg)](https://github.com/fleXRPL/datadog-monitor-deployer/actions/workflows/workflow.yml)
[![Documentation Status](https://img.shields.io/badge/docs-latest-brightgreen.svg)](https://github.com/fleXRPL/datadog-monitor-deployer/wiki)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
