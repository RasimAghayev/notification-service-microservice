# Notification Service Microservice Template

A production-ready notification service template for rapid project initialization. This template provides a solid foundation for building scalable, multi-channel notification services with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Channels**: Email, SMS, Push, In-App, Webhook, Slack, Discord, WhatsApp
- **Providers**: SendGrid, Mailgun, Postmark, SES, Twilio, Vonage, Plivo, Firebase, APNs, OneSignal
- **Features**: Templates, Scheduling, Retry, Deduplication, Preferences, Analytics
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, delivery tracking
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-notifications` - Go with multiple provider SDKs
   - `java-notifications` - Java 21 with Spring Boot 3
   - `python-notifications` - Python 3.11 with FastAPI
   - `node-notifications` - Node.js 20 with Fastify
   - `rust-notifications` - Rust with Axum
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/notification-service-microservice.git my-notification-service
cd my-notification-service

# Choose your stack (example: Go)
cp -r templates/go-notifications/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
notification-service-microservice/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-notifications/   # Go template
│   ├── java-notifications/ # Java/Spring Boot template
│   ├── python-notifications/# Python/FastAPI template
│   ├── node-notifications/ # Node.js/Fastify template
│   └── rust-notifications/ # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Providers | Status |
|-------|----------|-----------|-----------|--------|
| Go | Go 1.22+ | Chi | SendGrid, Twilio, Firebase, Slack | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | JavaMail, Twilio, Firebase, Webhooks | ✅ Stable |
| Python | Python 3.11+ | FastAPI | SendGrid, Twilio, Firebase, aiosmtplib | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | Nodemailer, Twilio, Firebase, Webhooks | ✅ Stable |
| Rust | Rust 1.75+ | Axum | Lettre, Twilio, Firebase, reqwest | 🚧 Beta |

Each stack includes:
- Multi-channel notification sending (Email, SMS, Push, In-App, Webhook)
- Template engine with variables and localization
- Provider abstraction with failover
- Scheduling and delayed delivery
- Retry with exponential backoff
- Deduplication and idempotency
- User preferences and opt-out management
- Delivery tracking and analytics
- Webhook callbacks for status updates
- Rate limiting per channel/provider
- Comprehensive audit logging
- OpenAPI/Swagger documentation
- Complete test suite

## Notification Features

### Channels
- **Email**: HTML/Text, attachments, inline images, tracking
- **SMS**: GSM 7-bit / Unicode, concatenation, opt-out
- **Push**: FCM/APNs, topics, data/payload, rich notifications
- **In-App**: Real-time, persistence, read receipts
- **Webhook**: HTTP callbacks, signature verification, retry
- **Chat**: Slack, Discord, Teams, WhatsApp Business

### Provider Management
- **Multi-provider**: Primary + fallback per channel
- **Load balancing**: Round-robin, weighted, latency-based
- **Circuit breaker**: Automatic failover on errors
- **Rate limiting**: Per-provider, per-channel, global

### Templates
- **Engine**: Handlebars/Jinja2/Go templates
- **Variables**: User data, custom fields, localization
- **Versioning**: Template versions, A/B testing
- **Preview**: Render preview before sending

### Scheduling & Delivery
- **Immediate**: Fire-and-forget
- **Scheduled**: Cron, one-time, recurring
- **Batching**: Group notifications for efficiency
- **Priority**: High/normal/low queues
- **Retry**: Exponential backoff, max attempts, dead letter

### User Preferences
- **Channel opt-in/out**: Per channel, per category
- **Frequency**: Digest, immediate, daily, weekly
- **Quiet hours**: Timezone-aware suppression
- **Unsubscribe**: Global and per-category

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- Provider test accounts (SendGrid, Twilio, Firebase, etc.)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, contract, load tests
3. **Build** - Multi-arch Docker images with SBOM
4. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

Each stack uses a consistent configuration pattern:

```bash
# Application
SERVICE_NAME=notification-service
ENVIRONMENT=development
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/notifications_db
DATABASE_POOL_SIZE=20

# Redis (queues, cache, rate limiting)
REDIS_URL=redis://localhost:6379/0

# Email Providers
SENDGRID_API_KEY=SG.xxx
MAILGUN_API_KEY=xxx
MAILGUN_DOMAIN=xxx
POSTMARK_SERVER_TOKEN=xxx
SES_ACCESS_KEY=xxx
SES_SECRET_KEY=xxx
SES_REGION=us-east-1

# SMS Providers
TWILIO_ACCOUNT_SID=ACxxx
TWILIO_AUTH_TOKEN=xxx
TWILIO_MESSAGING_SERVICE_SID=MGxxx
VONAGE_API_KEY=xxx
VONAGE_API_SECRET=xxx
PLIVO_AUTH_ID=xxx
PLIVO_AUTH_TOKEN=xxx

# Push Providers
FIREBASE_CREDENTIALS_PATH=./firebase.json
APNS_KEY_ID=xxx
APNS_TEAM_ID=xxx
APNS_KEY_PATH=./apns.p8
ONESIGNAL_APP_ID=xxx
ONESIGNAL_REST_API_KEY=xxx

# Webhooks
WEBHOOK_SECRET=xxx
WEBHOOK_RETRY_MAX=5
WEBHOOK_RETRY_DELAY=60

# Rate Limiting
RATE_LIMIT_EMAIL=100/min
RATE_LIMIT_SMS=30/min
RATE_LIMIT_PUSH=1000/min
RATE_LIMIT_WEBHOOK=500/min

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Features
ENABLE_DEDUPLICATION=true
ENABLE_SCHEDULING=true
ENABLE_PREFERENCES=true
ENABLE_ANALYTICS=true
```

## Deployment

### Docker Compose (Local)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f notification-service

# Stop services
docker-compose down
```

### Kubernetes

```bash
# Deploy to development
kubectl apply -k kubernetes/overlays/dev

# Deploy to production
kubectl apply -k kubernetes/overlays/prod

# Check status
kubectl get pods -n notifications
```

### Helm

```bash
# Install chart
helm install notification-service ./kubernetes/helm/notification-service \
  --namespace notifications \
  --create-namespace \
  --values ./kubernetes/helm/notification-service/values-dev.yaml

# Upgrade
helm upgrade notification-service ./kubernetes/helm/notification-service \
  --namespace notifications \
  --values ./kubernetes/helm/notification-service/values-prod.yaml
```

## Observability

### Metrics

- Prometheus metrics at `/metrics`
- Delivery metrics (sent, delivered, failed, bounced)
- Channel/provider breakdown
- Latency histograms
- Queue depth
- Retry rates

### Logging

- Structured JSON logging
- Correlation IDs for request tracing
- Log levels: debug, info, warn, error
- Delivery audit logging
- PII masking in logs

### Tracing

- OpenTelemetry instrumentation
- Distributed tracing with Jaeger/Tempo
- Custom spans for notification operations

### Health Checks

- Liveness probe at `/health/live`
- Readiness probe at `/health/ready`
- Startup probe at `/health/startup`
- Dependency health checks (DB, Redis, providers)

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning (Dependabot, Trivy, Grype)
- SBOM generation (Syft)
- Policy enforcement (OPA/Gatekeeper)
- Secret detection (GitGuardian, TruffleHog)
- Webhook signature verification
- Rate limiting and abuse prevention

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Notification Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/notifications` | Send notification |
| POST | `/api/v1/notifications/batch` | Send batch notifications |
| GET | `/api/v1/notifications/{id}` | Get notification status |
| GET | `/api/v1/notifications` | List notifications (paginated) |
| POST | `/api/v1/notifications/{id}/retry` | Retry failed notification |
| POST | `/api/v1/notifications/{id}/cancel` | Cancel scheduled notification |

### Template Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/templates` | Create template |
| GET | `/api/v1/templates` | List templates |
| GET | `/api/v1/templates/{id}` | Get template |
| PATCH | `/api/v1/templates/{id}` | Update template |
| DELETE | `/api/v1/templates/{id}` | Delete template |
| POST | `/api/v1/templates/{id}/render` | Render template preview |

### Preference Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/users/{id}/preferences` | Get user preferences |
| PATCH | `/api/v1/users/{id}/preferences` | Update preferences |
| POST | `/api/v1/users/{id}/preferences/opt-out` | Opt out of channel/category |

### Webhook Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/webhooks/delivery` | Delivery status callbacks |
| POST | `/api/v1/webhooks/engagement` | Open/click tracking callbacks |

## Testing

```bash
# Unit tests
make test-unit

# Integration tests
make test-integration

# Contract tests (Pact)
make test-contract

# Load tests (k6)
make test-load

# All tests
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`

Generate docs:
```bash
make docs
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.