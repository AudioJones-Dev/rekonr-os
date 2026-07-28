# ReKonr Phased Implementation Plan

**Status:** Proposed sequence; implementation not authorized

**Default strategy:** Docs and decision locks first, one diagnostic pilot before platform work

## Sequencing rule

Do not proceed to a phase because its document exists. Each phase requires:

- approved entry criteria;
- a scoped task spec;
- explicit **proceed** authorization;
- its own validation evidence;
- a separate commit/PR/deploy gate.

## Phase 0 — Canonical reset decision

### Outcome

Audio approves the product thesis, repository choice, system boundaries, legacy disposition, and first pilot domain.

### Work

- Review the six reset documents.
- Resolve the open product questions.
- Record the decision and any amendments.
- Confirm which Founder Intelligence methodology version governs the pilot.
- Confirm approved data classes.

### Exit criteria

- `rekonr-os` is explicitly approved or rejected as canonical.
- ReKonr’s diagnostic role is unambiguous.
- AJ Digital OS, Business Memory, ResponseOS, and Founder Intelligence ownership boundaries are accepted.
- First pilot flow is named.

### Prohibited

- Code migration.
- Closing or merging PRs.
- Repository archival.
- Schema work.
- Adapter development.

## Phase 1 — Docs-only canonicalization

### Outcome

`rekonr-os` contains the approved source-of-truth product reset and no implied implementation.

### Proposed PR

Branch:

`docs/canonical-product-reset`

Title:

`docs: establish canonical ReKonr product reset`

Contents:

- The six approved reset documents under `docs/product-reset/`.
- Short README orientation and current-status statement.
- Decision record for canonical repository and legacy disposition.
- Documentation index.
- Repository-local agent guidance aligned with the approved read/build gates.

Validation:

- Markdown link check.
- Contradiction review against all six documents.
- Confirm no source, migration, dependency, CI, or environment changes.
- Confirm no secret values.

### Exit criteria

- Docs-only PR approved and merged by a human.
- Open legacy PRs have a documented disposition but are not yet changed unless separately authorized.

## Phase 2 — Migration ledger and technical spike

### Outcome

Every `aj-rekonr` asset is assigned `migrate`, `adapt`, `reference`, or `reject` before code is copied.

### Candidate asset review

- TypeScript and package conventions.
- Zod env loader.
- Neon/Drizzle client.
- Schema and migration patterns.
- Provider smoke scripts.
- Google OAuth helper.
- API-usage metering.
- Secret scanning.
- Partial-failure orchestration design.

### Required decisions

- Will ReKonr be a bounded module in AJ Digital OS or a separate service?
- Where do methodology versions live?
- Where do evidence payloads live?
- What event transport is approved?
- Which source adapter supports the pilot?

### Validation

- Migration ledger cites source path and commit.
- No git-history merge between repositories.
- Security review of OAuth and env handling.
- Duplicate object ownership check against AJ Digital OS.

### Exit criteria

- Approved migration ledger.
- Approved target architecture decision.
- Rejected assets recorded with rationale.

## Phase 3 — Fixture-driven diagnostic kernel

### Outcome

A local, deterministic kernel can turn a fixed evidence bundle into metrics, leak findings, constraint hypotheses, prioritization, and a validation plan.

### Scope

- Logical entities from the domain model.
- One approved methodology version.
- Evidence lineage.
- Deterministic metric calculations.
- Finding/evidence links.
- Constraint hypothesis with disconfirmation test.
- Visible prioritization components.
- JSON and Markdown derived artifacts.
- Fixture-based tests.

### Out of scope

- Live APIs.
- Web UI.
- Autonomous intervention.
- Client portal.
- PDF/Gamma.
- SaaS tenancy.
- Production database migration.

### Validation

- Reproducible output from fixed fixtures.
- Contradicting evidence test.
- Missing-evidence/partial-run test.
- Exposure-range and assumption test.
- Methodology immutability test.
- Secret/PII fixture scan.

### Exit criteria

- Audio reviews one complete decision packet.
- Findings are understandable without inspecting code.
- No domain ownership duplication is introduced.

## Phase 4 — One read-only source adapter

### Outcome

The kernel can acquire one real approved signal domain without modifying the source system.

### Recommended selection

Choose based on the approved pilot:

- ResponseOS event/ROI export for lead-response leakage; or
- a structured CRM/pipeline export for conversion leakage; or
- GSC/GA4/DataForSEO for acquisition visibility if SEO is the approved pilot.

Do not build all adapters in parallel.

### Scope

- Read-only adapter.
- Acquisition run and data-quality reporting.
- Source record references/hashes.
- Usage/cost logging.
- Retry and partial-failure semantics.
- Sanitized fixture capture where permitted.

### Validation

- No source writes.
- No secret values in logs.
- Data-minimization review.
- Deterministic transformation tests.
- Adapter failure leaves a complete audit trail.

## Phase 5 — AJ Digital OS integration

### Outcome

AJ Digital OS can request an assessment, authorize it, receive a decision-ready projection, route approved work, and return outcome references.

### Scope

- Versioned event/API contract.
- External tenant/client/engagement references.
- Idempotency.
- Approval references.
- Intervention-request event.
- Outcome/verification event.
- Deliverable artifact references.

### Prohibited

- Direct cross-database writes.
- Shared mutable tables.
- ReKonr-owned CRM/project records.
- Silent intervention execution.

### Validation

- Contract tests.
- Duplicate/idempotent event tests.
- Tenant isolation tests.
- Approval-required negative tests.
- Audit correlation from request through outcome.

## Phase 6 — Controlled internal pilot

### Outcome

One real AJ Digital engagement produces a decision, an intervention, and a measured outcome.

### Pilot acceptance criteria

- Approved scope and data classification.
- Evidence completeness report.
- At least one material leak with traceable evidence.
- At least one leading constraint hypothesis with a disconfirmation test.
- Exposure range and assumptions reviewed by a human.
- Intervention explicitly approved and routed.
- Before/after metric observed.
- Confounders and prediction error recorded.
- Candidate learning reviewed under Business Memory rules.

### Stop conditions

- Data authority is unclear.
- Findings cannot be traced to evidence.
- ReKonr duplicates AJ Digital OS truth.
- The recommendation cannot be measured.
- The pilot requires production automation to show value.

## Phase 7 — Repeatability and productization decision

### Outcome

Audio decides whether repeated internal evidence justifies hardening or SaaS work.

### Evidence required

- At least three completed assessments across more than one business flow.
- Time-to-decision improvement.
- Evidence of reduced rediscovery or better prioritization.
- Measured intervention outcomes.
- Operator burden and maintenance cost.
- Data/security incidents or near misses.
- Clear buyer/use-case pattern.

### Possible decision

- Continue as internal diagnostic engine.
- Productize a narrow diagnostic offer.
- Embed fully in AJ Digital OS.
- Pause or retire ReKonr.

No SaaS architecture, billing, portal, or white labeling should precede this decision.

## Proposed pull-request sequence

1. `docs: establish canonical ReKonr product reset`
2. `docs: add legacy migration ledger`
3. `feat: add fixture-driven diagnostic kernel`
4. `feat: add first read-only signal adapter`
5. `feat: add AJ Digital OS assessment contracts`
6. `feat: add controlled pilot workflow`

Each line is a future human gate, not a queued action.

## Human/operator step

Audio reviews the docs-only pull request and chooses one of:

- approve the proposed product reset and merge;
- request amendments;
- `stop`

## Actionable AI Assistant Task

This branch prepares only the Phase 1 documentation pull request. Codex may
address review comments within that docs-only boundary. It must not migrate
code, close old PRs, archive a repository, or begin Phase 2 without a new
explicit authorization.
