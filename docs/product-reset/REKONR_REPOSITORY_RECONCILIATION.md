# ReKonr Repository Reconciliation

**Status:** Draft for Audio approval

**Review date:** 2026-07-28

**Mode:** Source reconciliation was read-only; this canonicalization changes documentation only

**Repositories in scope:** `C:\dev\rekonr-os`, `C:\dev\AJ-REKONR`

## Executive finding

Both requested repositories exist locally, but neither contains an implemented ReKonr product.

- `rekonr-os` is the better canonical destination because its `main` branch is effectively empty and its repository name matches the intended product.
- `aj-rekonr` contains the useful technical foundation: typed environment configuration, a Drizzle/Neon schema, provider smoke scripts, Google OAuth support, API-usage metering, and substantial documentation.
- `aj-rekonr` is also structurally bound to an obsolete SEO/AEO-only thesis and duplicates client, tenant, workspace, project, and campaign ownership that now belongs in AJ Digital OS.
- The unmerged `rekonr-os` foundation is generic SaaS scaffolding, not a validated product architecture. It should not be merged as the reset foundation.
- Recommended disposition: make `rekonr-os` canonical; treat `aj-rekonr` as a selective migration source and later archive it after an approved migration ledger is complete.

This recommendation is a proposed decision, not authorization to change either repository.

## Evidence boundary

The review distinguished four states:

1. Local committed state.
2. Local uncommitted state.
3. Current GitHub state, queried read-only without fetching into either local clone.
4. Planned or unmerged work.

No `.env.local` values were read or printed. No live integration smoke tests were run.

## Facts, inferences, and assumptions

### Facts

- Both named repositories exist at the paths above.
- The recorded branches, SHAs, file trees, worktrees, and PR states were observed on 2026-07-28.
- `aj-rekonr` contains foundation code but no implemented assessment pipeline.
- AJ Digital OS documentation assigns operational and client truth to AJ Digital OS.

### Inferences

- Merging either open legacy product PR would deepen a product direction that conflicts with the current ecosystem boundary.
- Selective migration carries less architectural ambiguity than retaining `aj-rekonr` as the product repository.

### Assumptions requiring Audio approval

- ReKonr should expand from channel audit to cross-system leak and constraint diagnosis.
- Founder Intelligence Systems should remain the methodology/commercial umbrella.
- Internal proof should precede SaaS productization.

## Repository inventory

### `C:\dev\rekonr-os`

| Item | Observed state |
| --- | --- |
| Local branch | `main` |
| Local HEAD | `d08403dfc1adcec22a41beed9debd028bb872871` |
| Local tracked product files | One file: `README.md`, 11 bytes |
| Local uncommitted state | Untracked `AGENTS.md`; otherwise no changes |
| Remote | `AudioJones-Dev/rekonr-os` |
| Remote `main` | Same SHA as local |
| Open work | Draft PR #1, `copilot/setup-github-repository` → `main` |
| PR #1 state | Open, draft, merge state reported clean; last updated 2026-05-10 |

Draft PR #1 adds 14 files and approximately 1,385 lines:

- Generic CI and contribution templates.
- Secret-handling and environment documentation.
- A generic multi-tenant SaaS architecture.
- A broad placeholder `.env.example`.
- No application source, package manifest, lockfile, database schema, test suite, or executable product.

The proposed CI calls `npm ci`, but the branch tree has no `package.json` or lockfile. The architecture chooses frontend, API, worker, Redis, storage, JWT, and schema-per-tenant concepts before the diagnostic product contract is settled.

Classification:

- **Committed code:** none.
- **Committed documentation:** only the 11-byte README on `main`.
- **Unmerged work:** generic repository/SaaS foundation in draft PR #1.
- **Planned features:** multi-tenant SEO/AEO signal platform, web app, API, workers, reporting, notifications, and admin.

### `C:\dev\AJ-REKONR`

| Item | Observed state |
| --- | --- |
| Local branch | `docs/v0.1-spec-2026-05-11` |
| Local HEAD | `5ce1d72004a6b2a08a3fbb7ba29e67862f965b5a` |
| Local status | Untracked `AGENTS.md`; otherwise clean |
| Local tracked files | 30 at local HEAD |
| Remote | `AudioJones-Dev/aj-rekonr` |
| Locally cached `origin/main` | `fb336dd` — stale |
| Current GitHub `main` | `ddef6860a2afbf3130bb0e0b48efe86d40f78a97` |
| Current GitHub `main` date | 2026-06-08 |

Current committed foundation:

- Strict TypeScript/ESM with `tsx`.
- Zod environment contract.
- Neon serverless Postgres and Drizzle.
- Tables for tenants, users, memberships, workspaces, clients, projects, campaigns, and API usage.
- Generated initial migration.
- Smoke scripts for Neon, OpenAI, Anthropic, DataForSEO, Google services, and Sanity.
- Google OAuth helper.
- Typecheck CI.
- Current remote documentation set: PRD, design, roadmap, decisions, deployment, security, changelog, and agent guidance.

What is not implemented:

- No canonical ReKonr CLI.
- No evidence acquisition pipeline beyond provider smoke calls.
- No assessment orchestrator.
- No leak model.
- No constraint model.
- No causal or confidence model.
- No recommendation/validation lifecycle.
- No report generation.
- No production runtime.

Local linked worktrees were clean:

- `clever-carson-d0e17e` at `1128bd1`.
- `happy-jackson-99a224` at `3e1ea89`.
- `objective-nobel-ae6fcf` at `7d615c4`.

Current GitHub pull requests:

| PR | State | Classification |
| --- | --- | --- |
| #1 — SEO operator-console v0.1 spec | Open draft, clean | Documentation; obsolete product thesis |
| #3 — Gitleaks scanning | Open draft, unstable | Reusable security work, but should be rebased/recreated in the canonical repo |
| #4 — Actions runtime v6 | Open draft, clean | Superseded in substance by merged PR #5 |
| #5 — Actions Node 24 runtime | Merged | Current remote-main CI state |

Classification:

- **Committed code:** foundation/config/schema/smoke scripts only.
- **Committed documentation:** current remote docs define internal CLI-only SEO/AEO research.
- **Unmerged work:** SEO/AEO audit spec, secret scanning, and a redundant CI update.
- **Planned features:** fixed-section SEO/AEO audits, branded Markdown/PDF/Gamma output, future SaaS and portal.

## Other local ReKonr-named material

The filesystem also contains:

- `C:\dev\AJ DIGITAL REKONR\DESIGN.md`
- `C:\dev\AJ DIGITAL REKONR\AJ-REKONR\`

The nested folder is not a Git repository and contains an ignored `.env.local`. It was not read. This material was not treated as a third repository or used as canonical evidence. If Audio later expands scope, it should receive a separate secret-safe inventory.

## Reusable assets

### Reuse with minimal conceptual change

- Strict TypeScript/ESM conventions.
- Zod environment validation and presence-only secret checks.
- Provider adapter smoke-test patterns.
- Google OAuth helper, after a security and scope review.
- Drizzle/Neon client and migration workflow patterns.
- Per-call provider usage, duration, status, token, and cost metering.
- Partial-failure and `Promise.allSettled` orchestration concept from the draft spec.
- Secret-scanning intent and secret-handling documentation.
- Internal-first, evidence-before-SaaS sequencing.

### Reuse only after redesign

- Tenant/workspace references: replace canonical ownership with AJ Digital OS identifiers or projections.
- Client/project concepts: convert to external subject/engagement references; do not create competing CRM truth.
- Audit/run concept: redesign as assessment cases, assessment runs, evidence, findings, constraints, and verification.
- Report pipeline: make it a derived presentation layer, not the core product.
- SEO/DataForSEO/Google integrations: retain as optional signal-source adapters.
- API-usage logs: link calls directly to assessment runs and source acquisitions.

### Do not carry forward as canonical

- “REKONR is an SEO + AEO research tool.”
- “Multi-tenant branded audit delivery is the differentiator.”
- A single LLM-judged 0–100 AEO score.
- Seven fixed SEO report sections as the product domain.
- Gamma or PDF generation as product value.
- Generic SaaS-first API/UI/worker architecture.
- Schema-per-tenant as an unvalidated default.
- Duplicate canonical tenants, clients, workspaces, projects, campaigns, CRM, or deliverable ownership.
- Filesystem reports as the only durable assessment truth.

## Outdated assumptions and contradictions

1. The SEO/AEO thesis is narrower than AJ Digital’s current revenue-leak, constraint, attribution, and operating-intelligence position.
2. `aj-rekonr` says its multi-tenant schema is load-bearing, while current AJ Digital architecture assigns canonical tenant/client/operational truth to AJ Digital OS.
3. The draft audit spec promotes PDF and Gamma output while the merged PRD explicitly excludes white-label PDF from v0.1.
4. The draft audit spec says implementation is unblocked after PR #1, but the canonical product reset is not approved.
5. `rekonr-os` draft PR #1 assumes a full SaaS stack before confirming the product’s diagnostic kernel.
6. Both legacy directions treat SEO/AEO acquisition signals as the center. In the reset, SEO is one possible evidence source among sales, response, conversion, delivery, retention, attribution, and operational signals.

## Canonical repository recommendation

Choose `AudioJones-Dev/rekonr-os`.

Reasons:

- Correct durable name.
- Near-zero committed migration burden.
- Clean place to ratify the new product contract before code.
- Avoids implicitly blessing `aj-rekonr`’s SEO-only domain model.
- Allows selective, provenance-recorded migration rather than a history merge that carries contradictory architecture.

`aj-rekonr` should become a **migration source**, not an adapter and not an immediate archive. Archive only after selected assets are migrated or explicitly rejected and the canonical repository points back to a migration ledger.

## Proposed docs-only PR plan

Target: `rekonr-os`, new branch from current `main`.

Proposed PR title:

`docs: establish canonical ReKonr product reset`

Proposed content:

1. Add these six reset documents under `docs/product-reset/`.
2. Replace the placeholder README with a short status page that says:
   - product reset is proposed;
   - no implementation is authorized;
   - `docs/product-reset/` is the review packet.
3. Add a decision record stating that `rekonr-os` is canonical only if Audio approves.
4. Mark open PR #1 as superseded after the docs PR is approved; do not merge it.
5. Do not copy application code in this PR.

Separate later PRs, each requiring a new approval:

- Migration ledger and code-asset selection.
- Diagnostic kernel.
- Source adapters.
- AJ Digital OS integration.
- Pilot/reporting.

## Decision required

Audio must approve or reject:

1. `rekonr-os` as canonical.
2. The cross-system leak-and-constraint thesis.
3. `aj-rekonr` as a migration source with later archive intent.
4. A docs-only reset PR before any code migration or implementation.
