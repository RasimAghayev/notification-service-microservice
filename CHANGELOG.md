# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack notification support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with notification feature overview

### Changed
- Enhanced documentation structure

### Security
- Added SECURITY.md with vulnerability reporting process

## [1.0.0] - 2024-01-15

### Added
- Go notification template (Email, SMS, Push, Webhook, Slack)
- Java notification template (Spring Boot 3, JavaMail, Twilio, Firebase)
- Python notification template (FastAPI, SendGrid, Twilio, Firebase)
- Node.js notification template (Fastify, Nodemailer, Twilio, Webhooks)
- Rust notification template (Axum, Lettre, Twilio) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks
- Developer guide
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Multi-channel delivery with provider failover
- Template engine with localization
- Scheduling and delayed delivery
- Retry with exponential backoff
- Deduplication and idempotency
- User preferences and opt-out management
- Delivery tracking and analytics
- Webhook callbacks for status updates
- Rate limiting per channel/provider

### Security
- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- SBOM generation
- OPA policy examples
- Secret detection

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes

#### Stack Updates
- Go: changes
- Java: changes
- Python: changes
- Node.js: changes
- Rust: changes