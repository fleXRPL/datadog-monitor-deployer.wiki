# Installation Guide

This guide covers the installation process for the DataDog Monitor Deployer tool.

## Prerequisites

- Python 3.9 or higher
- pip (Python package installer)
- DataDog account with API and Application keys
- Git (optional, for development)

## Installation Methods

### 1. Using pip (Recommended)

```bash
pip install datadog-monitor-deployer
```

### 2. From Source

```bash
git clone https://github.com/fleXRPL/datadog-monitor-deployer.git
cd datadog-monitor-deployer
pip install -e .
```

### 3. Development Installation

```bash
git clone https://github.com/fleXRPL/datadog-monitor-deployer.git
cd datadog-monitor-deployer
pip install -r requirements-dev.txt
```

## Configuration

### 1. Environment Variables

Set up your DataDog credentials using environment variables:

```bash
# Linux/macOS
export DD_API_KEY='your-api-key'
export DD_APP_KEY='your-app-key'

# Windows (PowerShell)
$env:DD_API_KEY='your-api-key'
$env:DD_APP_KEY='your-app-key'
```

### 2. Using .env File

Create a `.env` file in your project directory:

```ini
DD_API_KEY=your-api-key
DD_APP_KEY=your-app-key
```

## Verify Installation

Verify the installation by running:

```bash
dd-monitor --version
```

## Platform-Specific Instructions

### Linux

Most Linux distributions come with Python pre-installed. If needed:

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install python3 python3-pip

# CentOS/RHEL
sudo yum install python3 python3-pip
```

### macOS

Using Homebrew:

```bash
brew install python3
```

### Windows

1. Download Python from [python.org](https://www.python.org/downloads/)
2. During installation:
   - Check "Add Python to PATH"
   - Check "pip package installer"

## Docker Installation

```bash
docker pull flexrpl/datadog-monitor-deployer
```

Usage with Docker:

```bash
docker run -e DD_API_KEY='your-api-key' \
           -e DD_APP_KEY='your-app-key' \
           -v $(pwd):/app \
           flexrpl/datadog-monitor-deployer \
           deploy monitor.yaml
```

## Common Installation Issues

### SSL Certificate Errors

If you encounter SSL certificate errors:

```bash
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org datadog-monitor-deployer
```

### Permission Errors

If you encounter permission errors:

```bash
# Linux/macOS
pip install --user datadog-monitor-deployer

# Windows (run as administrator)
pip install datadog-monitor-deployer
```

### Dependency Conflicts

If you encounter dependency conflicts:

```bash
pip install --upgrade pip
pip install -r requirements.txt --no-cache-dir
```

## Next Steps

- Read the [Getting Started Guide](Getting-Started)
- Create your [First Monitor](First-Monitor)
- Review [Best Practices](Best-Practices)

## Additional Resources

- [Python Installation Guide](https://docs.python.org/3/using/index.html)
- [pip Documentation](https://pip.pypa.io/en/stable/)
- [Virtual Environments Guide](https://docs.python.org/3/tutorial/venv.html)
- [DataDog API Keys](https://docs.datadoghq.com/account_management/api-app-keys/)
