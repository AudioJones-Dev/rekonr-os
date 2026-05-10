# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| `main` (latest) | ✅ Active |
| Older releases | ❌ No active support |

---

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

If you discover a security vulnerability in REKONR, please report it privately so we can address it before any public disclosure.

### How to Report

1. Email **security@ajdigital.example.com** with the subject line: `[REKONR] Security Vulnerability Report`
2. Include:
   - A clear description of the vulnerability
   - Steps to reproduce (if applicable)
   - Potential impact and severity assessment
   - Any suggested mitigations (optional)
   - Your contact details for follow-up

> Replace the email above with your real security contact before making this repository public.

### What to Expect

| Step | Timeline |
|---|---|
| Acknowledgement of your report | Within **48 hours** |
| Initial assessment | Within **5 business days** |
| Patch release (if confirmed) | Within **30 days** of confirmation |
| Public disclosure | Coordinated with reporter |

We follow a **responsible disclosure** model. Reporters who follow this process in good faith will not face legal action.

---

## Scope

Vulnerabilities in scope include:

- Authentication and authorization bypasses
- Tenant isolation failures (multi-tenancy data leakage)
- Secret or credential exposure
- Remote code execution
- SQL injection, XSS, CSRF
- Insecure API endpoints
- Dependency vulnerabilities with exploitable attack paths

Out of scope:

- Denial of service (DoS) via brute force
- Social engineering of team members
- Issues in third-party services or APIs we depend on (report to them directly)

---

## Security Best Practices (For Contributors)

- Never commit secrets, credentials, or API keys. See [docs/security/SECRET_HANDLING.md](docs/security/SECRET_HANDLING.md).
- Use `.env` for all environment-specific values; `.env` is git-ignored.
- Validate all external input. Sanitize before storage or rendering.
- Follow the principle of least privilege for all service accounts and API keys.
- Review dependencies regularly with `npm audit` or `pip-audit`.
