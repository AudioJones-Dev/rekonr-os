# ReKonr Migration Execution Plan

## 1. Purpose

This is a gated plan for turning approved ledger dispositions into future
change units. It is not an implementation task and contains no authorization to
copy code.

## 2. Entry criteria

No executable batch may begin until:

1. Audio approves or amends the asset ledger.
2. D-001 through D-007 have recorded decisions.
3. The selected batch has a minimum PRD covering problem, outcome, success
   criteria, scope, exclusions, constraints, assets, plan, risks, and open
   questions.
4. The source revision and target revision are revalidated immediately before
   edits.
5. Audio gives a new explicit `proceed` for that named batch.

## 3. Planned change units

### Batch M0 — Security, provenance, and quality baseline

**Candidate ledger items:** AJM-002, AJM-003, AJM-013, AJP-002, AJP-003,
ROP-004, ROP-005, ROP-006, ROP-010, ROP-012.

**Planned outcome:** A current threat model, secret classification, minimal CI
policy, secret-scanning test, provenance rule, and review checklist.

**Must not include:** provider credentials, production data, runtime code,
database setup, or broad `.env.example` allowlists.

**Proof required:** seeded-secret detection, least-privilege workflow review,
Markdown/code scope audit, and rollback by reverting one isolated PR.

### Batch M1 — Minimal TypeScript toolchain

**Candidate ledger items:** AJM-018, AJM-019, AJM-038.

**Planned outcome:** The smallest approved TypeScript/ESM package baseline,
using the reviewed strict compiler settings and a newly generated lockfile.

**Must not include:** Neon, Drizzle, provider SDKs, server framework, deployment
configuration, or legacy application scripts.

**Proof required:** clean install, typecheck, unit-test harness, dependency
audit, and exact manifest review.

### Batch M2 — Configuration boundary

**Candidate ledger items:** AJM-001, AJM-020, ROP-001, ROP-013.

**Planned outcome:** A typed, capability-scoped configuration contract with
documented precedence and redacted validation failures.

**Must not include:** secret values, automatic writes to local secret files,
obsolete SEO/reporting flags, or unselected provider configuration.

**Proof required:** precedence matrix, missing/invalid/redaction tests, example
file scan, and Windows/local-run instructions.

### Batch M3 — Deterministic diagnostic core specification

**Candidate inputs:** accepted product-reset domain model, D-002, D-003, D-004,
and sanitized fixtures. No legacy domain table is a migration candidate.

**Planned outcome:** An implementation-ready PRD and contract fixtures for one
assessment, evidence, finding, leak/constraint, confidence, and recommendation
slice.

**Must not include:** live adapters, persistence provider selection, generative
doctrine changes, AJ Digital OS mutations, or client-private data.

**Proof required before implementation authorization:** deterministic expected
outputs, methodology version/hash, evidence lineage, redaction classification,
failure cases, and golden fixtures.

### Batch M4 — Diagnostic-run usage evidence

**Candidate ledger item:** AJM-022.

**Planned outcome:** A canonical `RunUsageRecord` design for provider/model,
units, cost basis, latency, success/failure, and assessment/acquisition
correlation without tenant/client table ownership.

**Must not include:** a database table until D-006 and a persistence PRD are
approved.

**Proof required:** units and currency precision, retry accounting, partial
failure behavior, privacy review, and deterministic cost fixtures.

### Batch M5 — First evidence adapter

**Candidate inputs:** D-004, D-005, sanitized ResponseOS fixtures, and only the
provider patterns explicitly selected from AJM-031 through AJM-037.

**Planned outcome:** A separately approved adapter PRD and contract-test plan.

**Must not include:** production credentials, live client export, shared
database access, OAuth token persistence, or provider identifier logging.

**Proof required before live integration:** authorization scope, consent and
retention rules, idempotency/replay behavior, partial-failure contract,
redacted logs, rate/quota controls, and revocation/rollback runbook.

## 4. Sequence and stopping rules

The proposed order is M0, M1, M2, M3, M4, then M5. M3 is the first product
slice; M0 through M2 only create the controlled foundation it needs.

Stop the active batch if:

- the source revision or approved disposition no longer matches;
- a new dependency, integration, schema, provider, or ownership boundary is
  needed but absent from the task spec;
- secret-bearing or client-private data appears;
- a test requires live credentials not explicitly authorized;
- work would modify AJ Digital OS, ResponseOS, or `AJ-REKONR`;
- the batch would close a pull request, archive a repository, or deploy.

## 5. Rollback and review model

Each batch should be one isolated branch and one reviewable pull request.
Rollback is a normal Git revert of that isolated merge. Database, external
system, or credential changes require their own provider-specific rollback
plan and cannot be smuggled into a migration batch.

## 6. Phase 2 exit statement

This plan is complete when the ledger and D-001 through D-007 are approved or
amended. Completion of Phase 2 does not mean any code has migrated. The next
safe task is the PRD for Batch M0, followed by a separate implementation gate.
