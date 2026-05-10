# Secret Handling Policy

> REKONR — Multi-tenant SaaS SEO/AEO Signal Intelligence Platform

This document defines how secrets, credentials, and sensitive configuration values must be managed across all environments. Every contributor and operator must follow these rules.

---

## The Golden Rule

**Secrets never appear in source code, commit history, logs, or documentation.**

If you discover a secret that has been committed, treat it as compromised immediately. Rotate the credential and follow the [Incident Response](#incident-response) process below.

---

## What Counts as a Secret?

| Category | Examples |
|---|---|
| API keys | `OPENAI_API_KEY`, `GOOGLE_SEARCH_API_KEY`, `SERP_API_KEY` |
| Database credentials | `DATABASE_URL` (when it contains username/password) |
| JWT / session secrets | `JWT_SECRET`, `APP_SECRET` |
| Cloud storage credentials | `S3_ACCESS_KEY`, `S3_SECRET_KEY` |
| SMTP credentials | `SMTP_USER`, `SMTP_PASSWORD` |
| OAuth client secrets | Any `_CLIENT_SECRET` variable |
| Encryption keys | Any key used to encrypt/decrypt data at rest |
| Sentry DSN | Contains project token |

---

## Rules for All Environments

### 1. Use `.env` Locally — Never Commit It

- Copy `.env.example` to `.env` for local development
- `.env` is included in `.gitignore` and must never be committed
- Verify with: `git status` — `.env` should never appear as a tracked file

### 2. Use GitHub Secrets for CI/CD

All secrets required by the CI pipeline must be stored as **GitHub Actions Secrets**:

- Go to: **GitHub → Repository → Settings → Secrets and variables → Actions**
- Reference in workflows as: `${{ secrets.SECRET_NAME }}`
- Never echo or print secret values in workflow steps

### 3. Use a Secrets Manager in Production

For staging and production environments, use a dedicated secrets manager:

| Provider | Tool |
|---|---|
| AWS | AWS Secrets Manager or Parameter Store |
| GCP | Google Secret Manager |
| Azure | Azure Key Vault |
| Self-hosted | HashiCorp Vault |

The application should read secrets from the environment at startup — not from files or hardcoded values.

### 4. Never Log Secrets

- Application logs must not contain secret values
- Sanitize error messages that might include connection strings or headers
- Use structured logging and redact sensitive fields before output

### 5. Rotate Secrets Regularly

- API keys: every 90 days (or immediately on suspected compromise)
- JWT secrets: every 6 months (coordinate with session expiry)
- Database passwords: every 90 days
- CI/CD secrets: on team member offboarding

---

## Detecting Leaked Secrets

### Gitleaks (Automated — CI)

The CI pipeline runs [Gitleaks](https://github.com/gitleaks/gitleaks) on every push to detect accidentally committed secrets. If Gitleaks fails, the pipeline will block the merge.

### Gitleaks (Local — Pre-push)

Run Gitleaks locally before pushing:

```bash
# Install (macOS)
brew install gitleaks

# Install (Linux)
# See https://github.com/gitleaks/gitleaks#installing

# Run on current repo
gitleaks detect --source . --verbose
```

### GitHub Secret Scanning

GitHub's built-in secret scanning is enabled on this repository. You will receive an alert if a known credential pattern is detected in any push.

---

## Incident Response

If a secret is accidentally committed:

1. **Do not panic — act immediately.**
2. **Revoke / rotate the credential** with the provider right away. Do not wait.
3. **Remove the secret from git history:**

```bash
# Using git-filter-repo (recommended)
pip install git-filter-repo
git filter-repo --path <file-with-secret> --invert-paths

# Then force-push (coordinate with the team first)
git push --force-with-lease
```

4. **Notify the security contact** at security@ajdigital.example.com (or the internal team channel).
5. **Document the incident**: what was leaked, when, what was rotated, and what changed.

> Note: Force-pushing to `main` or `develop` requires temporary branch protection bypass. Coordinate with the repository admin.

---

## `.env.example` Policy

The `.env.example` file is the **only** file in the repository that references environment variable names:

- All values in `.env.example` must be obvious placeholders (e.g., `CHANGE_ME`, `your-key-here`)
- Never put real values — even non-sensitive defaults that could mislead — in `.env.example`
- Add a comment for every variable explaining its purpose

See [../setup/ENVIRONMENT_VARIABLES.md](../setup/ENVIRONMENT_VARIABLES.md) for the full variable reference.

---

## Related Docs

- [Environment Variables](../setup/ENVIRONMENT_VARIABLES.md)
- [GitHub Setup](../setup/GITHUB_SETUP.md)
- [Security Policy](../../SECURITY.md)
