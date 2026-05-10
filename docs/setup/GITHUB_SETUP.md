# GitHub Repository Setup Guide

> REKONR — Multi-tenant SaaS SEO/AEO Signal Intelligence Platform

This document explains how the REKONR GitHub repository is structured, how the CI/CD pipeline works, and how to configure your local development environment to work with it.

---

## Repository Overview

| Field | Value |
|---|---|
| Organization | `AudioJones-Dev` |
| Repository | `rekonr-os` |
| Default Branch | `main` |
| Visibility | Private (internal-first) |

---

## Initial Setup (New Developer)

### 1. Clone the Repository

```bash
git clone https://github.com/AudioJones-Dev/rekonr-os.git
cd rekonr-os
```

### 2. Configure Your Environment

```bash
cp .env.example .env
# Open .env and fill in real values for your local environment
# Never commit .env — it is git-ignored
```

See [ENVIRONMENT_VARIABLES.md](ENVIRONMENT_VARIABLES.md) for full documentation on each variable.

### 3. Install Dependencies

```bash
# Node.js projects
npm install

# Python projects
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 4. Verify Setup

```bash
npm run dev        # or: uvicorn main:app --reload
```

---

## Branch Strategy

| Branch | Purpose | Protected |
|---|---|---|
| `main` | Production-ready code | ✅ Yes |
| `develop` | Integration / staging | ✅ Yes |
| `feature/<name>` | New features | No |
| `fix/<name>` | Bug fixes | No |
| `release/<version>` | Release candidates | No |
| `chore/<name>` | Maintenance | No |

**Rules:**
- Never push directly to `main` or `develop`
- All changes go through pull requests
- At least one approving review required
- All CI checks must pass before merge

---

## CI/CD Pipeline

The CI workflow runs on every push and pull request to `main` and `develop`.

### Jobs

| Job | What it does |
|---|---|
| `lint` | ESLint / Ruff / code style checks |
| `typecheck` | TypeScript / mypy type validation |
| `test` | Unit and integration tests (with PostgreSQL + Redis) |
| `secret-scan` | Gitleaks scan to detect accidental credential commits |
| `build` | Production build (runs after all checks pass) |

### Viewing CI Results

Go to: **GitHub → Repository → Actions tab**

Click on any workflow run to see job-by-job logs.

---

## Pull Requests

All PRs should use the [PR template](.github/pull_request_template.md), which is pre-filled automatically.

**PR Checklist Summary:**
- Branch up to date with `develop`
- Conventional commit messages
- Tests written and passing
- No hardcoded secrets or client-specific data
- Documentation updated if applicable

---

## Issue Templates

| Template | Use for |
|---|---|
| Bug Report | Reproducible bugs or unexpected behavior |
| Feature Request | New features or platform enhancements |

Access via: **GitHub → Issues → New Issue**

---

## Secret Management

See [../security/SECRET_HANDLING.md](../security/SECRET_HANDLING.md) for the full secret management policy.

**Short version:**
- Secrets go in `.env` only
- `.env` is git-ignored — never committed
- Use GitHub Secrets for CI/CD credentials
- Run `gitleaks` locally before pushing sensitive branches

---

## Recommended GitHub Settings

Apply these settings in **GitHub → Settings** after initial setup:

### Branch Protection (main & develop)

- [x] Require pull request before merging
- [x] Require approvals: 1
- [x] Require status checks to pass: `lint`, `typecheck`, `test`, `secret-scan`, `build`
- [x] Require branches to be up to date before merging
- [x] Restrict direct pushes

### Repository Settings

- [x] Automatically delete head branches after merge
- [x] Allow squash merging only
- [x] Disable force pushes
