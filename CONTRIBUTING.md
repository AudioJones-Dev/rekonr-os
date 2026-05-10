# Contributing to REKONR

Thank you for taking the time to contribute to REKONR. This document explains how to get started, what we expect from contributors, and how the development workflow operates.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Branch Strategy](#branch-strategy)
4. [Pull Request Process](#pull-request-process)
5. [Commit Message Convention](#commit-message-convention)
6. [Development Standards](#development-standards)
7. [Reporting Bugs](#reporting-bugs)
8. [Suggesting Features](#suggesting-features)

---

## Code of Conduct

All contributors are expected to maintain a professional, respectful environment. Harassment, discrimination, or disruptive behavior of any kind will not be tolerated.

---

## Getting Started

1. **Fork** the repository (external contributors) or **clone** it directly (team members).
2. Copy `.env.example` to `.env` and configure your local environment.
3. Install dependencies per the [GitHub Setup Guide](docs/setup/GITHUB_SETUP.md).
4. Create a new branch following the [Branch Strategy](#branch-strategy) below.

---

## Branch Strategy

| Branch prefix | Purpose |
|---|---|
| `main` | Production — protected, requires PR + review |
| `develop` | Integration branch |
| `feature/<short-name>` | New features |
| `fix/<short-name>` | Bug fixes |
| `release/<version>` | Release candidates |
| `chore/<short-name>` | Maintenance, deps, config |

Always branch off `develop` unless targeting a hotfix on `main`.

---

## Pull Request Process

1. Ensure your branch is up to date with `develop` before opening a PR.
2. Fill out the [PR template](.github/pull_request_template.md) completely.
3. All CI checks must pass before a PR can be merged.
4. At least **one approving review** is required for merges into `develop` or `main`.
5. Squash merge is preferred to keep history clean.
6. Delete the source branch after merging.

---

## Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`

**Examples:**

```
feat(auth): add JWT refresh token support
fix(signals): correct AEO score calculation
docs(setup): update environment variable descriptions
chore(deps): upgrade node to 20.x
```

---

## Development Standards

- **No hardcoded secrets, client names, domains, or locations** — the platform must remain tenant-agnostic.
- All environment-specific values must use `.env` via the documented variables in [docs/setup/ENVIRONMENT_VARIABLES.md](docs/setup/ENVIRONMENT_VARIABLES.md).
- Write tests for all new features and bug fixes.
- Keep PRs small and focused — one concern per PR.
- Document public APIs and non-obvious logic with inline comments.

---

## Reporting Bugs

Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) issue template on GitHub.

Include:
- Steps to reproduce
- Expected vs. actual behavior
- Environment details (OS, runtime version, etc.)
- Relevant logs (sanitized — no secrets)

---

## Suggesting Features

Use the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) issue template on GitHub.

Consider:
- Does this align with the platform-agnostic, multi-tenant vision?
- Is this internal-only or SaaS-extensible?
- What problem does it solve?
