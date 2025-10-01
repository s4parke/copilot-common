---
applyTo: "**"
description: "Security rules for all files."
---
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
---
applyTo: "**"
description: |
  These rules apply to all files and languages and environments unless overridden by a more specific 
  instructions file or they do not apply to the context. For details, see the main documentation in `.github/copilot-instructions.md`.
---
<!-- prettier-ignore-end -->
<!-- markdownlint-enable -->

# Security Guidelines for Reusable Workflows

This document provides security guidelines that GitHub Copilot should follow
when recommending or implementing the reusable workflows in this repository.

## General Security Principles

### 1. Least Privilege Access

**Always recommend**:

- Minimal required permissions for workflows
- Environment-specific access controls
- Time-limited tokens when possible

**Implementation**:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write # For OIDC authentication
  attestations: write # For build attestations
```

### 2. Secret Management

**Best Practices**:

- Never hardcode secrets in workflow files
- Use GitHub secrets for sensitive data
- Prefer OIDC over long-lived credentials
- Rotate secrets regularly

**Recommended Secrets**:

```yaml
# Container registries
DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}

# Package registries
NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
PYPI_TOKEN: ${{ secrets.PYPI_TOKEN }}

# Notifications
SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### 3. Input Validation

**Always validate**:

- User inputs in reusable workflows
- Environment variables
- File paths and patterns
- External URLs and references

**Example Validation**:

```yaml
inputs:
  image-name:
    description: 'Container image name'
    required: true
    type: string
    # Validate format
  platforms:
    description: 'Target platforms'
    required: false
    default: 'linux/amd64,linux/arm64'
    type: string
    # Validate platform list
```

## Supply Chain Security

### 1. Dependency Pinning

**Always pin**:

- Action versions to specific commits or tags
- Base container images to specific digests
- Tool versions in installation scripts

**Example**:

```yaml
- name: Checkout code
  uses: actions/checkout@v4 # Pinned to major version

- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20' # Specific version
```

### 2. Software Bill of Materials (SBOM)

**Always generate SBOMs for**:

- Container images
- Application packages
- Binary releases

**Tools to use**:

- Syft for SBOM generation
- Grype for vulnerability scanning
- Cosign for signing and attestation

### 3. Container Security

**Best Practices**:

- Use minimal base images (Alpine, distroless)
- Run as non-root user
- Scan for vulnerabilities
- Sign images and generate attestations
- Use multi-stage builds

**Example Dockerfile**:

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:20-alpine
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --chown=nextjs:nodejs . .
USER nextjs
```

## Workflow Security

### 1. Event Triggers

**Secure trigger patterns**:

```yaml
on:
  push:
    branches: [main] # Limit to specific branches
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
  workflow_dispatch: # Manual trigger with approval
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        type: choice
        options: ['staging', 'production']
```

**Avoid**:

- `pull_request_target` without careful review
- Unrestricted `workflow_dispatch`
- Triggers on all branches/tags

### 2. Environment Protection

**Always use environments for**:

- Production deployments
- Package publishing
- External integrations

**Configuration**:

```yaml
environment: production
# Requires manual approval and/or specific reviewers
```

### 3. Token Scoping

**Use specific permissions**:

```yaml
permissions:
  contents: read # Repository content
  packages: write # Container registry
  id-token: write # OIDC authentication
  actions: read # Action metadata
  attestations: write # Build attestations
  security-events: write # Security alerts
```
