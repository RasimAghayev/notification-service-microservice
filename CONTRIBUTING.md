# Contributing to Notification Service Microservice Template

Thank you for your interest in contributing! This template aims to be the best starting point for notification services.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Adding a New Stack](#adding-a-new-stack)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Security Issues](#security-issues)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## Getting Started

### Prerequisites

- Git
- Make
- Docker & Docker Compose
- At least one stack toolchain (Go, Java, Python, Node.js, Rust)
- kubectl, helm (for Kubernetes work)
- Provider test accounts (SendGrid, Twilio, Firebase, etc.)

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/notification-service-microservice.git
   cd notification-service-microservice
   ```
3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/RasimAghayev/notification-service-microservice.git
   ```
4. Verify setup:
   ```bash
   make help
   ```

## Development Workflow

### Branch Naming Convention

- Stack addition: `stack/<language>-notifications`
- Feature: `feature/description`
- Bug fix: `fix/description`
- Documentation: `docs/description`
- Template improvement: `template/description`
- CI/CD: `ci/description`

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `template`

Scopes: `go`, `java`, `python`, `node`, `rust`, `k8s`, `docker`, `ci`, `docs`, `core`, `email`, `sms`, `push`, `webhook`

## Adding a New Stack

To add a new language/framework stack for notifications:

1. **Create stack directory**: `templates/<language>-notifications/`
2. **Required structure**: Source, tests, migrations, config, kubernetes, helm, docs
3. **Required features**: Multi-channel sending, templates, scheduling, retry, preferences, providers
4. **Security**: No hardcoded secrets, secure defaults, rate limiting, audit logging
5. **Update root Makefile** and documentation
6. **Test thoroughly** before submitting PR

## Coding Standards

Follow each language's official style guide. Use consistent project structure across stacks.

| Language | Style Guide | Linter | Formatter |
|----------|-------------|--------|-----------|
| Go | Effective Go | golangci-lint | gofmt |
| Java | Google Java Style | Checkstyle, SpotBugs | google-java-format |
| Python | PEP 8 | ruff, mypy | black, isort |
| Node.js | StandardJS | ESLint | Prettier |
| Rust | Rust API Guidelines | Clippy | rustfmt |

## Testing

### Test Categories

1. **Unit Tests** - Fast, isolated, no external dependencies
2. **Integration Tests** - Test interactions with databases, Redis, providers
3. **Contract Tests** - Consumer-driven contracts (Pact)
4. **E2E Tests** - Full notification flows
5. **Load Tests** - Performance benchmarks (k6)

### Coverage Targets

- Unit: ≥ 80%
- Integration: ≥ 60%
- Overall: ≥ 70%

## Documentation

Each stack must include: README.md, docs/architecture/, docs/api/openapi.yaml, docs/runbooks/, CHANGELOG.md

## Pull Request Process

### Before Submitting

- [ ] All tests pass (`make test-all`)
- [ ] Linting passes (`make lint-all`)
- [ ] Security scan passes (`make security-scan`)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Conventional commit messages

### PR Requirements

1. **Title**: Follow conventional commits format
2. **Description**: Clear description of changes and motivation
3. **Stack Affected**: List affected stacks
4. **Breaking Changes**: Clearly marked with migration guide

## Issue Reporting

Use the appropriate template: Bug Report, Feature Request, or Documentation Issue.

## Security Issues

**Do not create public issues for security vulnerabilities.**

Report security issues privately to: **security@rasimaghayev.com**

See [SECURITY.md](SECURITY.md) for our full security policy.