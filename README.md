# docker-node-awscli

[![CI/CD Pipeline](https://github.com/warnerbros/docker-node-awscli/workflows/CI/CD%20Pipeline/badge.svg)](https://github.com/warnerbros/docker-node-awscli/actions)
[![Security Scan](https://github.com/warnerbros/docker-node-awscli/workflows/Security%20Scan/badge.svg)](https://github.com/warnerbros/docker-node-awscli/security)
[![Docker Pulls](https://img.shields.io/docker/pulls/warnerbros/node-awscli)](https://hub.docker.com/r/warnerbros/node-awscli)

Node.js + AWS CLI Docker images for building and deploying Node.js applications to AWS with enhanced CI/CD capabilities.

## Features

- **Multi-architecture support**: AMD64 and ARM64 builds
- **Multiple Node.js versions**: 8.x, 10.x, 12.x support
- **AWS CLI integration**: Pre-installed and configured AWS CLI
- **Terraform support**: Dedicated image with Terraform tools
- **Security scanning**: Automated vulnerability detection
- **Environment variable filtering**: Built-in credential protection

## Available Images

| Image Tag | Base OS | Node.js Version | Special Features |
|-----------|---------|-----------------|------------------|
| `warnerbros/node-awscli:12-alpine` | Alpine Linux | 12.x | Lightweight, production-ready |
| `warnerbros/node-awscli:12-ubuntu` | Ubuntu 18.04 | 12.x | Full development environment |
| `warnerbros/node-awscli:terraform-alpine` | Alpine Linux | 12.x | Terraform 0.11.14 & 0.12.24 |

## Quick Start

### Basic Usage
```bash
# Pull the image
docker pull warnerbros/node-awscli:12-alpine

# Run with AWS credentials
docker run -it \
  -e AWS_ACCESS_KEY_ID=your_key \
  -e AWS_SECRET_ACCESS_KEY=your_secret \
  -e AWS_DEFAULT_REGION=us-east-1 \
  warnerbros/node-awscli:12-alpine
```

### CI/CD Pipeline Usage
```yaml
# Example GitHub Actions workflow
jobs:
  deploy:
    runs-on: ubuntu-latest
    container: warnerbros/node-awscli:12-alpine
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
      - run: aws s3 sync ./dist s3://your-bucket
```

## Built-in Tools

### Environment Variable Filter
Protects sensitive credentials from appearing in logs:
```bash
# Usage
echo "DB_PASSWORD=secret123" | envars_filter
# Output: DB_PASSWORD=[redacted]
```

### Secrets Loader
Loads secrets from AWS Systems Manager or JSON files:
```bash
# Load from SSM
secrets_loader --ssm /app/config/

# Load from JSON
secrets_loader --json secrets.json
```

### JSON to Exports
Converts JSON configuration to environment variables:
```bash
# Convert JSON to shell exports
cat config.json | json_to_exports
```

## Development

### Local Development Setup
```bash
# Clone repository
git clone https://github.com/warnerbros/docker-node-awscli.git
cd docker-node-awscli

# Install dependencies
cd src/envars_filter
npm install

# Run tests
npm test

# Run linting
npm run lint
```

### Building Images Locally
```bash
# Build all images
make build_all

# Build specific variants
make build_alpine    # Alpine-based image
make build_ubuntu    # Ubuntu-based image
make build_terraform # Terraform-enabled image

# Upload to registry
make upload
```

## CI/CD Pipeline

This project uses GitHub Actions for automated:
- **Testing**: Multi-version Node.js testing
- **Security Scanning**: Vulnerability detection with Trivy
- **Multi-arch Builds**: AMD64 and ARM64 support
- **Automated Releases**: Semantic versioning and changelog generation

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed development guidelines.

## Security

- **Vulnerability Scanning**: Automated security scans on every build
- **Credential Protection**: Built-in environment variable filtering
- **Multi-stage Builds**: Minimal attack surface in production images
- **Regular Updates**: Automated dependency updates

## License

This project is licensed under the terms specified in the repository.
