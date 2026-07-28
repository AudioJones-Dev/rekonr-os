# ReKonr Decisions

## ADR-0001 — Canonical product reset review

**Status:** Proposed

**Date:** 2026-07-28

### Context

Two ReKonr repositories encode conflicting legacy directions:

- `rekonr-os` has an effectively empty `main` branch and an unmerged generic
  SaaS-foundation pull request.
- `aj-rekonr` contains reusable TypeScript, configuration, schema, and provider
  foundations but defines ReKonr as an SEO/AEO research and audit product.

Current AJ Digital architecture assigns canonical tenant, client, CRM,
workflow, deliverable, approval, audit, attribution, and business-memory
responsibilities outside ReKonr.

### Proposed decision

- Use `rekonr-os` as the canonical repository.
- Define ReKonr as an evidence-driven revenue-leak and operating-constraint
  reconnaissance engine.
- Treat `aj-rekonr` as a selective migration source and consider archival only
  after an approved migration ledger is complete.
- Keep AJ Digital OS as the operational control plane.
- Keep Business Memory, Founder Intelligence Systems, and ResponseOS as
  separate bounded systems with explicit integration contracts.

### Consequences

- The current pull request is documentation-only.
- No legacy code or Git history is merged.
- No schema, dependency, integration, runtime, or deployment is introduced.
- Human review of this PR is the product-reset decision gate.
- Every later phase requires a separate task spec and explicit authorization.

### Supersession

If the proposed decision changes during review, amend the six-document packet
and this ADR before merge. Do not silently preserve contradictory language.
