# REKONR — SEO/AEO Signal Intelligence Platform

> **Internal-first, SaaS-ready.** Built by AJ DIGITAL. Designed to grow into a licensed platform for consultants, agencies, and client teams.

---

## Overview

REKONR is a multi-tenant SaaS-capable **SEO and AEO (Answer Engine Optimization) Signal Intelligence Platform**. It surfaces organic search signals, content gap analysis, competitor intelligence, and AI-era answer-engine visibility data — all in one unified workspace.

The platform is **internal-first for AJ DIGITAL**, but is architected from day one for:

- Multi-tenancy (agencies, consultants, client teams)
- White-label capability
- Secure, environment-isolated deployments
- Long-term SaaS licensing

---

## Key Features (Roadmap)

| Feature | Status |
|---|---|
| SEO Signal Monitoring | 🔨 In Progress |
| AEO / Answer Engine Signals | 🔨 In Progress |
| Competitor Intelligence | 📋 Planned |
| Multi-Tenant Workspaces | 📋 Planned |
| White-Label Mode | 📋 Planned |
| API-First Architecture | 📋 Planned |
| Reporting & Exports | 📋 Planned |

---

## Getting Started

### Prerequisites

- Node.js ≥ 18 (or Python ≥ 3.11, depending on service)
- PostgreSQL ≥ 15
- Redis ≥ 7

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/AudioJones-Dev/rekonr-os.git
cd rekonr-os

# 2. Copy the example environment file
cp .env.example .env
# Edit .env with your real credentials (never commit .env)

# 3. Install dependencies
npm install       # or: pip install -r requirements.txt

# 4. Start the development server
npm run dev
```

See [docs/setup/GITHUB_SETUP.md](docs/setup/GITHUB_SETUP.md) for full environment setup instructions.

---

## Documentation

| Doc | Description |
|---|---|
| [Architecture Overview](docs/architecture/README.md) | System design and component relationships |
| [GitHub Setup](docs/setup/GITHUB_SETUP.md) | Repository, branch, and workflow setup |
| [Environment Variables](docs/setup/ENVIRONMENT_VARIABLES.md) | All configuration options explained |
| [Secret Handling](docs/security/SECRET_HANDLING.md) | How secrets are managed safely |
| [Contributing](CONTRIBUTING.md) | How to contribute to this project |
| [Security Policy](SECURITY.md) | Vulnerability reporting process |

---

## Repository Structure

```
rekonr-os/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Bug & feature request templates
│   └── pull_request_template.md
├── docs/
│   ├── architecture/       # System architecture docs
│   ├── setup/              # Setup & configuration guides
│   └── security/           # Security policies
├── .env.example            # Safe environment variable template
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

---

## Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready, protected |
| `develop` | Integration branch |
| `feature/*` | New features |
| `fix/*` | Bug fixes |
| `release/*` | Release candidates |

---

## License

[MIT](LICENSE) © AJ DIGITAL