# ReKonr Decisions

## ADR-0001 — Canonical product reset review

**Status:** Accepted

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

### Decision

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

This decision was accepted through the merged documentation-only canonical
reset. Any later change must use a superseding ADR; do not silently preserve
contradictory language.

## ADR-0002 — Phase 2 is migration-ledger planning only

**Status:** Accepted

**Date:** 2026-07-29

### Context

The canonical reset assigns `AJ-REKONR` the role of selective migration source.
Before any code is copied, Phase 2 requires an evidence-linked asset ledger,
explicit target-architecture decisions, security and ownership review, and
human approval of proposed dispositions.

Live repository inspection also found unmerged work in both repositories. An
open pull request or locally present worktree is evidence to review, not
authority to merge, close, copy, or implement it.

### Decision

- This change unit may add or amend Markdown planning documents only.
- Inventory committed assets and open pull-request deltas without reading
  ignored secret-bearing files.
- Classify assets as `migrate`, `adapt`, `reference`, or `reject`.
- Keep every asset disposition and unresolved architecture choice explicitly
  proposed for human review.
- Do not copy code, add dependencies, create schemas, run credentialed smoke
  scripts, close legacy pull requests, archive a repository, or begin runtime
  implementation.

### Consequences

- Merging the Phase 2 planning pull request records an approved ledger and
  decisions only.
- Each executable migration batch requires its own minimum PRD, safety review,
  validation criteria, and explicit `proceed`.
- Repository archival remains a separate post-migration decision.
