# Xentra

Infrastructure operations platform for diagnosing issues and coordinating reviewed remediation across Linux and container environments.

## Overview

- Infrastructure diagnostics and incident review
- Human-approved remediation and audit history
- Operator dashboard and service orchestration

## Technology stack

Go, Python, React, TypeScript and Docker Compose.

## Documentation and quality checks

- [Architecture and project documentation](docs/)
- [Automated CI workflow](.github/workflows/ci.yml)
- [Integration tests](tests/integration/)

## Status

MVP under development. Validate configuration, permissions and safeguards before deployment.

## Docker quick start

Production Compose is selected automatically from `.env` through `COMPOSE_FILE=docker-compose.prod.yml`.

```bash
cp .env.example .env
# Replace placeholder secrets/URLs in .env and provision the files under ./secrets.
docker compose up -d --build
docker compose ps
```

Core services use `restart: unless-stopped`, so after a Docker/host restart they come back automatically unless they were explicitly stopped.

For AWS SSM, production deployments should give the Xentra control plane an IAM role. Temporary `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` values in the local git-ignored `.env` are supported only as a self-hosted/development fallback.

See `docs/deployment/production-compose.md` and `docs/aws-ssm.md` for production prerequisites.
