# Environment Variables

> REKONR — Multi-tenant SaaS SEO/AEO Signal Intelligence Platform

This document describes every environment variable used by the REKONR platform, what it does, and how to configure it.

**Always use `.env.example` as your starting point.** Copy it to `.env` and fill in real values. Never commit `.env`.

---

## Application

| Variable | Required | Default | Description |
|---|---|---|---|
| `APP_ENV` | Yes | `development` | Runtime environment. One of: `development`, `staging`, `production` |
| `APP_PORT` | No | `3000` | Port the application server listens on |
| `APP_URL` | Yes | `http://localhost:3000` | Public-facing base URL of the application |
| `APP_SECRET` | Yes | — | Random secret used for session signing. Generate with: `openssl rand -hex 32` |

---

## Database

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | Full PostgreSQL connection string: `postgresql://user:password@host:port/dbname` |
| `DATABASE_POOL_MIN` | No | Minimum connection pool size (default: `2`) |
| `DATABASE_POOL_MAX` | No | Maximum connection pool size (default: `10`) |

---

## Redis / Cache

| Variable | Required | Description |
|---|---|---|
| `REDIS_URL` | Yes | Redis connection string: `redis://host:port` |

---

## Authentication / JWT

| Variable | Required | Description |
|---|---|---|
| `JWT_SECRET` | Yes | Secret key for signing JWT tokens. Generate with: `openssl rand -hex 32` |
| `JWT_EXPIRY` | No | Token expiry duration (default: `7d`). Supports ms, s, m, h, d units |

---

## Multi-Tenancy

| Variable | Required | Default | Description |
|---|---|---|---|
| `DEFAULT_TENANT_ID` | No | `default` | Tenant ID used when no tenant context is detected |
| `TENANT_ISOLATION_MODE` | No | `schema` | How tenant data is isolated. One of: `schema`, `database`, `row` |

---

## External API Keys

> These are **sensitive credentials**. Store only in `.env` or GitHub Secrets. Never hardcode in source.

| Variable | Provider | Description |
|---|---|---|
| `OPENAI_API_KEY` | OpenAI | API key for GPT models |
| `ANTHROPIC_API_KEY` | Anthropic | API key for Claude models |
| `GOOGLE_SEARCH_API_KEY` | Google | Custom Search JSON API key |
| `GOOGLE_SEARCH_ENGINE_ID` | Google | Programmable Search Engine ID |
| `BING_SEARCH_API_KEY` | Microsoft | Bing Web Search API key |
| `SERP_API_KEY` | SerpAPI / similar | Third-party SERP provider API key |

---

## Email

| Variable | Required | Description |
|---|---|---|
| `SMTP_HOST` | Yes (if email used) | SMTP server hostname |
| `SMTP_PORT` | No | SMTP port (default: `587`) |
| `SMTP_USER` | Yes (if email used) | SMTP authentication username |
| `SMTP_PASSWORD` | Yes (if email used) | SMTP authentication password |
| `EMAIL_FROM` | No | Default "from" address for outbound email |

---

## Storage

| Variable | Required | Default | Description |
|---|---|---|---|
| `STORAGE_PROVIDER` | No | `s3` | Backend storage provider: `s3`, `gcs`, `azure`, `local` |
| `S3_BUCKET` | Yes (if S3) | — | S3 bucket name |
| `S3_REGION` | Yes (if S3) | `us-east-1` | AWS region |
| `S3_ACCESS_KEY` | Yes (if S3) | — | AWS / S3-compatible access key ID |
| `S3_SECRET_KEY` | Yes (if S3) | — | AWS / S3-compatible secret access key |
| `S3_ENDPOINT` | No | — | Custom endpoint for S3-compatible services (MinIO, Cloudflare R2). Leave blank for AWS. |

---

## Observability & Logging

| Variable | Required | Default | Description |
|---|---|---|---|
| `LOG_LEVEL` | No | `info` | Logging verbosity: `debug`, `info`, `warn`, `error` |
| `SENTRY_DSN` | No | — | Sentry Data Source Name for error tracking |

---

## Feature Flags

| Variable | Default | Description |
|---|---|---|
| `FEATURE_MULTI_TENANT` | `true` | Enable multi-tenant workspace support |
| `FEATURE_AEO_SIGNALS` | `true` | Enable AEO / answer engine signal collection |
| `FEATURE_WHITE_LABEL` | `false` | Enable white-label branding per tenant |

---

## Generating Secure Secrets

For any `_SECRET` or `_KEY` variable:

```bash
# Generate a 32-byte hex secret
openssl rand -hex 32

# Generate a base64 secret
openssl rand -base64 32
```

---

## Related Docs

- [Secret Handling Policy](../security/SECRET_HANDLING.md)
- [GitHub Setup](GITHUB_SETUP.md)
