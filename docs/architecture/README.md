# Architecture Overview

> REKONR — Multi-tenant SaaS SEO/AEO Signal Intelligence Platform

---

## Vision

REKONR is built as an **internal-first, SaaS-ready** platform. The architecture prioritizes:

- **Tenant isolation** — data, configuration, and usage are always scoped per tenant
- **API-first design** — all features are accessible via a well-defined API before any UI is built
- **Environment safety** — secrets, credentials, and tenant data never appear in source code
- **Modularity** — signal sources, AI providers, and storage backends are swappable

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        REKONR Platform                       │
│                                                              │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────────┐   │
│  │   Frontend  │   │   API Layer │   │  Worker / Queue │   │
│  │  (Web App)  │◄──►  (REST/GQL) │◄──►  (Background    │   │
│  └─────────────┘   └──────┬──────┘   │   Jobs)         │   │
│                           │          └─────────────────┘   │
│            ┌──────────────┼──────────────┐                  │
│            ▼              ▼              ▼                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  PostgreSQL  │  │    Redis    │  │  File Store  │        │
│  │  (Primary   │  │  (Cache /   │  │  (S3 / GCS / │        │
│  │   DB)        │  │   Queue)   │  │   Azure)     │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└──────────────────────────────────────────────────────────────┘
         ▲                    ▲
         │                    │
┌────────┴──────────┐  ┌──────┴──────────────────────────────┐
│  External Signal   │  │  AI / LLM Providers                 │
│  Sources           │  │  (OpenAI, Anthropic, Gemini, etc.)  │
│  (Google, Bing,    │  └─────────────────────────────────────┘
│   SERP APIs, etc.) │
└───────────────────┘
```

---

## Core Modules (Planned)

| Module | Responsibility |
|---|---|
| **Signal Collector** | Fetch and normalize SEO/AEO signals from external sources |
| **Analysis Engine** | Process signals, calculate scores, detect trends |
| **Tenant Manager** | Tenant provisioning, isolation, and billing hooks |
| **Auth Service** | Authentication (JWT), authorization (RBAC), SSO ready |
| **Reporting** | Scheduled and on-demand report generation |
| **Notification** | Email, webhook, and in-app notification delivery |
| **Admin Panel** | Internal platform management, tenant oversight |

---

## Multi-Tenancy Model

REKONR uses a **schema-based multi-tenancy** model by default (configurable via `TENANT_ISOLATION_MODE`):

| Mode | Description |
|---|---|
| `schema` | Each tenant has its own PostgreSQL schema (default) |
| `database` | Each tenant has its own database (enterprise) |
| `row` | All tenants share tables, filtered by `tenant_id` (lightweight) |

---

## API Design Principles

- RESTful endpoints for CRUD and integrations
- GraphQL for flexible querying (planned)
- All responses include a `tenant_id` scope guard
- Versioned routes (`/api/v1/...`) from day one
- Rate limiting enforced per tenant and per API key

---

## Security Model

- All secrets via environment variables — never in code
- Tenant data is isolated at the database layer
- RBAC: `owner`, `admin`, `analyst`, `viewer` roles per tenant
- API keys are hashed at rest; raw keys shown only once on creation
- All external API calls are proxied through the platform (no client-side key exposure)

See [../security/SECRET_HANDLING.md](../security/SECRET_HANDLING.md) for details.

---

## Technology Choices

> Technology stack is finalized during initial sprint planning. This document will be updated.

| Layer | Candidates |
|---|---|
| Backend | Node.js (TypeScript) / Python (FastAPI) |
| Frontend | Next.js / React |
| Database | PostgreSQL |
| Cache / Queue | Redis |
| Storage | S3-compatible |
| CI/CD | GitHub Actions |
| Container | Docker / Docker Compose |

---

## Related Docs

- [GitHub Setup](../setup/GITHUB_SETUP.md)
- [Environment Variables](../setup/ENVIRONMENT_VARIABLES.md)
- [Secret Handling](../security/SECRET_HANDLING.md)
