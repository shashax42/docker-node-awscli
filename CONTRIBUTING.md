# Contributing to docker-node-awscli

## Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/warnerbros/docker-node-awscli.git
   cd docker-node-awscli
   ```

2. **Install dependencies**
   ```bash
   cd src/envars_filter
   npm install
   ```

3. **Run tests**
   ```bash
   npm test
   ```

4. **Run linting**
   ```bash
   npm run lint
   ```

## CI/CD Pipeline

This project includes a complete CI/CD pipeline using GitHub Actions:

### Automated Checks
- **Testing**: Unit tests run on Node.js 12.x, 14.x, 16.x
- **Linting**: Code quality checks using ESLint
- **Security Scanning**: Vulnerability checks via npm audit and Snyk
- **Docker Builds**: Multi-architecture (AMD64, ARM64) build support

### Security Scanning
- **Trivy**: Docker image vulnerability scanning
- **SARIF Upload**: Results uploaded to GitHub Security tab

### Automated Releases
- **Semantic Release**: Automatic version management based on commit messages
- **CHANGELOG**: Automatic changelog generation
- **Docker Hub**: Automated image deployment

## Pull Request Guidelines

1. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Commit message conventions**
   - `feat:` - New feature
   - `fix:` - Bug fix
   - `docs:` - Documentation changes
   - `style:` - Code style changes
   - `refactor:` - Code refactoring
   - `test:` - Adding/modifying tests
   - `chore:` - Build process or tool changes

3. **Pre-PR checklist**
   - [ ] Tests pass: `npm test`
   - [ ] Linting passes: `npm run lint`
   - [ ] Docker build tests complete
   - [ ] Commit messages follow conventions

## Local Testing

### Node.js Tests
```bash
cd src/envars_filter
npm test
npm run test:coverage
```

### Docker Build Testing
```bash
# Build Alpine image
docker build -f docker/12/alpine/Dockerfile -t test:alpine .

# Build Ubuntu image
docker build -f docker/12/ubuntu/Dockerfile -t test:ubuntu .

# Build Terraform image
docker build -f docker/terraform/Dockerfile -t test:terraform .
```

## Required Secrets

For GitHub Actions to work properly, the following secrets are required:

- `DOCKER_USERNAME`: Docker Hub username
- `DOCKER_PASSWORD`: Docker Hub password or token
- `GITHUB_TOKEN`: Automatically provided (no additional setup needed)
