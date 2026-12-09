# Security Policy

## Supported Versions

We actively support the following template versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **security@rasimaghayev.com**

### What to Include

- Type of issue (e.g., injection, webhook forgery, rate limit bypass, PII exposure)
- Affected stack(s): Go, Java, Python, Node.js, Rust, or core template
- Full paths of source file(s) related to the manifestation of the issue
- Location of the affected source code (tag/branch/commit or direct URL)
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue
- Suggested fix or mitigation (if any)

### Response Timeline

- **Initial response**: Within 48 hours
- **Status update**: Within 5 business days
- **Fix timeline**: Typically within 30 days for critical issues

## Template Security Considerations

### Security Features

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft)
- Dependency scanning (Dependabot, OWASP Dependency Check)
- SBOM generation (Syft)
- Secret detection (GitGuardian, TruffleHog)
- Webhook signature verification
- Rate limiting and abuse prevention
- PII masking in logs

## Compliance

This template aims to help generated projects align with:

- GDPR data protection principles
- TCPA (SMS compliance)
- CAN-SPAM (Email compliance)
- SOC 2 Type II controls