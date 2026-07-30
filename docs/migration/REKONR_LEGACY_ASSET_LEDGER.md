# ReKonr Legacy Asset Ledger

## 1. Purpose and authority

This is a planning ledger for Phase 2 of the canonical ReKonr reset. It records
what was observed, what may be reusable, and what must not be carried forward.
It contains no migrated code.

Every disposition below is **proposed**. Approval of this document approves the
classification and target direction only. It does not authorize copying code,
installing dependencies, creating schemas, running credentialed scripts,
closing pull requests, archiving repositories, or implementing integrations.

## 2. Evidence boundary

### Inspected repositories

| Repository | Evidence snapshot | Role |
|---|---|---|
| `AudioJones-Dev/aj-rekonr` | `ddef6860a2afbf3130bb0e0b48efe86d40f78a97` on `main` | Selective migration source |
| `AudioJones-Dev/aj-rekonr` PR #1 | `5ce1d72004a6b2a08a3fbb7ba29e67862f965b5a` | Unmerged documentation evidence |
| `AudioJones-Dev/aj-rekonr` PR #3 | `c2bcf1faadeb451849b3a7cda7a1c8b48c09e686` | Unmerged secret-scanning evidence |
| `AudioJones-Dev/aj-rekonr` PR #4 | `6faca55372c701865c6d49132ba53cd9fcfd5092` | Unmerged workflow-update evidence |
| `AudioJones-Dev/rekonr-os` PR #1 | `1de2be9d0e9402e273cea93d2559df4874325030` | Unmerged canonical-repo scaffold evidence |

The local `AJ-REKONR` worktree was on `docs/v0.1-spec-2026-05-11` at
`5ce1d72004a6b2a08a3fbb7ba29e67862f965b5a` with one untracked `AGENTS.md`.
That untracked file is local operator guidance, not a migration candidate.
Detached linked worktrees were inventoried by revision only and were not
modified.

### Explicit exclusions

- Ignored `.env.local` and other secret-bearing local files were not read.
- No credentialed smoke script was executed.
- No pull request was merged, closed, rebased, or edited.
- No file in either source repository was changed.
- `C:\dev\AJ DIGITAL REKONR` is outside the authorized two-repository boundary
  and was not inspected.

### Provenance and license rule

The `AJ-REKONR` source snapshot has no tracked `LICENSE`. The assets are treated
as same-owner AJ Digital internal provenance for planning, but external
distribution rights are not inferred. A license decision is required before
publishing migrated code outside the private/internal boundary. The unmerged
MIT license proposal in `rekonr-os` PR #1 is evidence, not an adopted license.

## 3. Disposition definitions

| Disposition | Meaning |
|---|---|
| `migrate` | Candidate for substantially direct reuse after a scoped code-review gate |
| `adapt` | Preserve a proven pattern or bounded capability, but redesign it for canonical ownership and security |
| `reference` | Retain as historical or design evidence; do not copy it into the canonical runtime |
| `reject` | Do not carry forward because it conflicts with the thesis, duplicates ownership, or creates unacceptable risk |

## 4. Committed `AJ-REKONR` asset ledger

All rows in this section use source revision
`ddef6860a2afbf3130bb0e0b48efe86d40f78a97`, internal/no-tracked-license
provenance, and status `proposed`.

| ID | Source path | Observed role and constraint | Ownership/security review | Proposed disposition | Proposed target or replacement | Acceptance gate |
|---|---|---|---|---|---|---|
| AJM-001 | `.env.example` | Broad example spanning runtime, SEO providers, reporting, and SaaS flags | Contains obsolete domains and no formal secret-class taxonomy | `adapt` | Minimal capability-scoped examples after D-003 | Security review; no values; only approved Phase 3 variables |
| AJM-002 | `.github/workflows/validate.yml` | Type-check/validation CI pattern | Workflow versions must be reviewed at implementation time | `adapt` | Canonical docs/code validation workflow | Current action versions, least privilege, pinned permissions |
| AJM-003 | `.gitignore` | Secret, credential, export, report, and tool-local exclusions | Useful hygiene; target paths will differ | `adapt` | Canonical ignore policy | Secret-path review and target-path confirmation |
| AJM-004 | `AGENTS.md` | Legacy repository operating instructions | Source-local governance must not override canonical DOX | `reference` | This ledger and canonical `AGENTS.md` hierarchy | No text copied without contradiction review |
| AJM-005 | `CLAUDE.md` | Legacy agent handoff context | Tool-specific and coupled to obsolete product thesis | `reference` | Historical evidence only | Confirm no still-valid rule is absent from canonical DOX |
| AJM-006 | `README.md` | Legacy SEO/AEO product framing | Contradicts canonical revenue-leak thesis | `reject` | Canonical product-reset documentation | None; retain in legacy Git history |
| AJM-007 | `docs/CHANGELOG.md` | Legacy change history | Historical evidence, not canonical roadmap | `reference` | Legacy Git history | No copy |
| AJM-008 | `docs/DECISIONS.md` | Legacy architectural decisions | Decisions were made for the SEO/AEO system | `reference` | New ADRs with explicit supersession where needed | Decision-by-decision review |
| AJM-009 | `docs/DEPLOYMENT.md` | Deployment assumptions for the legacy stack | Deployment target is unresolved and not Phase 2 scope | `reference` | Future deployment spec after architecture approval | D-001 and later deployment authorization |
| AJM-010 | `docs/DESIGN.md` | Legacy SEO/AEO system design | Mixes reusable provider ideas with obsolete domain ownership | `reference` | Canonical domain and adapter specs | Extract only evidence linked in a later task spec |
| AJM-011 | `docs/PRD.md` | SEO/AEO research/audit product requirements | Directly conflicts with accepted product thesis | `reject` | Canonical product thesis | None; retain in legacy Git history |
| AJM-012 | `docs/ROADMAP.md` | Legacy delivery sequence | Prioritizes obsolete features and integrations | `reject` | Canonical phased implementation plan | None; retain in legacy Git history |
| AJM-013 | `docs/SECURITY.md` | Security and secret-handling principles | Principles may be useful; controls need current threat review | `adapt` | Canonical security baseline | Threat model, data classification, credential lifecycle review |
| AJM-014 | `drizzle.config.ts` | Drizzle/Neon migration configuration | Prematurely selects persistence and legacy schema location | `reference` | Persistence adapter decision after D-001/D-003 | Explicit persistence PRD |
| AJM-015 | `drizzle/migrations/0000_flat_vision.sql` | Generated legacy multi-tenant schema migration | Duplicates AJ Digital OS ownership and encodes obsolete entities | `reject` | No replacement in Phase 2 | Never apply to any database |
| AJM-016 | `drizzle/migrations/meta/0000_snapshot.json` | Generated schema snapshot | Bound to rejected migration | `reject` | None | Never import |
| AJM-017 | `drizzle/migrations/meta/_journal.json` | Generated migration journal | Bound to rejected migration history | `reject` | None | Never import |
| AJM-018 | `package.json` | TypeScript/ESM/pnpm scripts and dependency evidence | Mixes useful toolchain conventions with premature providers/database | `adapt` | Minimal canonical manifest per approved batch | Dependency-by-dependency review; no blind copy |
| AJM-019 | `pnpm-lock.yaml` | Resolved legacy dependency graph | Carries obsolete and unapproved dependency surface | `reject` | Regenerate from an approved minimal manifest | Lockfile generated only during authorized implementation |
| AJM-020 | `src/config/env.ts` | Strict Zod validation plus custom `.env` loading | Loader overwrites process values and schema mixes obsolete concerns | `adapt` | Typed capability-scoped configuration boundary | Define precedence, secret classes, error redaction, test matrix |
| AJM-021 | `src/db/client.ts` | Eager Neon/Drizzle singleton | Import-time connection and rejected schema create coupling | `reference` | Injected persistence port if persistence is approved | D-001/D-003 and no import-time credential requirement |
| AJM-022 | `src/db/schema/api-usage.ts` | Provider usage, cost, duration, status evidence | Useful diagnostic-run economics but foreign keys target rejected owners | `adapt` | ReKonr `RunUsageRecord` linked to assessment/acquisition IDs | Canonical field map, units, privacy, and ownership review |
| AJM-023 | `src/db/schema/campaigns.ts` | Campaign/keyword/rank domain | SEO/AEO-only domain and duplicate system ownership | `reject` | Acquisition context arrives through adapter contracts | No canonical campaign table |
| AJM-024 | `src/db/schema/clients.ts` | Client ownership table | AJ Digital OS owns client identity | `reject` | External `clientRef` only | No duplicate client record |
| AJM-025 | `src/db/schema/index.ts` | Aggregate legacy schema export | Exports rejected ownership model | `reject` | Canonical domain exports built from approved spec | No copy |
| AJM-026 | `src/db/schema/memberships.ts` | Workspace membership/roles | AJ Digital OS owns access and tenant membership | `reject` | External authorization context | No duplicate RBAC |
| AJM-027 | `src/db/schema/projects.ts` | Project ownership table | Project boundary remains outside ReKonr and needs AJOS resolution | `reject` | Optional external `projectRef` | No project system of record |
| AJM-028 | `src/db/schema/tenants.ts` | Tenant system of record | AJ Digital OS owns tenancy | `reject` | External `tenantRef` | No duplicate tenant table |
| AJM-029 | `src/db/schema/users.ts` | User identity table | Identity belongs to AJ Digital OS/auth provider | `reject` | External `actorRef` | No duplicate user table |
| AJM-030 | `src/db/schema/workspaces.ts` | Workspace ownership table | AJ Digital OS owns workspace context | `reject` | External `workspaceRef` if contract requires it | No duplicate workspace table |
| AJM-031 | `src/scripts/google-oauth.ts` | One-shot local OAuth bootstrap | Broad scopes; fixed port; writes one refresh token to three env keys | `adapt` | Provider-specific authorization utility outside core | Scope minimization, encrypted destination, atomic write, revocation runbook |
| AJM-032 | `src/scripts/test-anthropic.ts` | Live credentialed provider smoke test | Logs generated content and usage; not an isolated unit test | `reference` | Provider contract test with redacted fixtures | No live credential in default test path |
| AJM-033 | `src/scripts/test-dataforseo.ts` | Live provider/account smoke test | Logs account/login metadata and uses broad Basic auth | `reject` | Sanitized adapter contract fixture if provider is selected | D-005; data minimization; no identifier logging |
| AJM-034 | `src/scripts/test-google.ts` | Live Google/PageSpeed checks | Network, quota, and credential side effects | `reference` | Mocked adapter tests; separately gated live canary | Explicit provider choice and canary authorization |
| AJM-035 | `src/scripts/test-neon.ts` | Live database smoke test | Logs database/user metadata and presumes Neon | `reject` | Persistence contract test after provider decision | No provider assumption in core |
| AJM-036 | `src/scripts/test-openai.ts` | Live credentialed provider smoke test | Logs generated content and usage | `reference` | Provider contract test with redacted fixtures | No live credential in default test path |
| AJM-037 | `src/scripts/test-sanity.ts` | Live Sanity project/dataset smoke test | Sanity has no approved canonical ownership role | `reject` | None unless a later content-boundary PRD selects it | New explicit decision required |
| AJM-038 | `tsconfig.json` | Strict NodeNext TypeScript baseline | General-purpose and not tied to legacy domain | `migrate` | Canonical TypeScript baseline | Line review, compatible runtime decision, typecheck proof |

## 5. Unmerged `AJ-REKONR` work ledger

Open pull requests remain unadopted. Their inclusion here does not authorize
merge or closure.

| ID | Source and path | Observed role and constraint | Provenance | Proposed disposition | Proposed target or replacement | Acceptance gate |
|---|---|---|---|---|---|---|
| AJP-001 | PR #1 `docs/v0.1-spec.md` at `5ce1d72004a6b2a08a3fbb7ba29e67862f965b5a` | Detailed legacy v0.1 SEO/AEO specification | Internal/no tracked license | `reference` | Historical requirements evidence | Review only if a later adapter traces a requirement to it |
| AJP-002 | PR #3 `.github/workflows/secret-scan.yml` at `c2bcf1faadeb451849b3a7cda7a1c8b48c09e686` | Gitleaks workflow pattern; PR currently has unstable merge state | Internal/no tracked license | `adapt` | Canonical secret-scanning workflow | Current actions, least privilege, full-history strategy, clean CI |
| AJP-003 | PR #3 `.gitleaks.toml` at `c2bcf1faadeb451849b3a7cda7a1c8b48c09e686` | Extends defaults but allowlists the entire `.env.example` path | Internal/no tracked license | `reject` | Narrow rule-level allowlist with test fixtures | Must still detect a seeded secret in `.env.example` |
| AJP-004 | PR #4 `.github/workflows/validate.yml` at `6faca55372c701865c6d49132ba53cd9fcfd5092` | Workflow action-version delta; overlaps current `main` history | Internal/no tracked license | `reference` | Review current action versions during AJM-002 adaptation | Do not merge solely to preserve the delta |

## 6. Unmerged `rekonr-os` scaffold ledger

PR #1 is dirty against canonical `main`; it is not part of the accepted reset.
All rows use revision `1de2be9d0e9402e273cea93d2559df4874325030`,
internal/unmerged-license provenance, and status `proposed`.

| ID | Source path | Observed role and constraint | Proposed disposition | Proposed target or replacement | Acceptance gate |
|---|---|---|---|---|---|
| ROP-001 | `.env.example` | Generic scaffold environment contract | `reject` | AJM-001-derived minimal contract after D-003 | No generic SaaS variables |
| ROP-002 | `.github/ISSUE_TEMPLATE/bug_report.md` | Structured bug-report template | `adapt` | Canonical issue template | Remove irrelevant runtime fields; add evidence/privacy prompts |
| ROP-003 | `.github/ISSUE_TEMPLATE/feature_request.md` | Structured feature request template | `adapt` | Canonical issue template | Require product-thesis and ownership alignment |
| ROP-004 | `.github/pull_request_template.md` | PR review checklist | `adapt` | Canonical PR template | Add scope gate, evidence class, security, and explicit non-authority checks |
| ROP-005 | `.github/workflows/ci.yml` | Generic CI scaffold | `adapt` | Combine with AJM-002 after toolchain decision | Current actions, least privilege, approved commands only |
| ROP-006 | `.gitignore` | Generic ignore policy | `adapt` | Reconcile with AJM-003 | Secret-path and build-output review |
| ROP-007 | `CONTRIBUTING.md` | Generic contribution guidance | `adapt` | Canonical contribution contract | Align to phased approvals and DOX hierarchy |
| ROP-008 | `LICENSE` | Proposed MIT license | `reference` | Explicit repository licensing decision | Audio/legal approval before adoption |
| ROP-009 | `README.md` | Generic pre-reset project scaffold | `reject` | Canonical README derived from accepted thesis | No contradictory product framing |
| ROP-010 | `SECURITY.md` | Generic vulnerability-reporting policy | `adapt` | Canonical security policy | Confirm private reporting channel and supported versions |
| ROP-011 | `docs/architecture/README.md` | Placeholder architecture index | `reject` | Canonical architecture index when implementation begins | No empty scaffold |
| ROP-012 | `docs/security/SECRET_HANDLING.md` | Secret-handling guidance | `adapt` | Canonical security baseline with AJM-013 | Threat model and operational ownership review |
| ROP-013 | `docs/setup/ENVIRONMENT_VARIABLES.md` | Generic environment setup | `adapt` | Documentation generated from approved config contract | D-003 and no secret values |
| ROP-014 | `docs/setup/GITHUB_SETUP.md` | Repository setup guidance | `reference` | Current repository settings runbook if needed | Verify against live settings before reuse |

## 7. Cross-system ownership reconciliation

### Observed facts

- AJ Digital OS already owns operational tenant, client, CRM, workflow,
  deliverable, approval, attribution, audit, and governed Business Memory
  concerns.
- The AJ Digital OS Applied Intelligence System describes an internal,
  extractable deterministic reasoning subsystem with stable interfaces.
- Business Memory is governed, promotion-based memory and excludes secrets and
  client-private data from uncontrolled capture.
- ResponseOS owns response execution and provides the strongest candidate
  evidence source for lead-response and recovered-revenue diagnostics.

### Proposed canonical boundary

- ReKonr owns diagnostic definitions, assessment runs, evidence references,
  findings, leak/constraint classifications, confidence, and recommendations.
- ReKonr references AJ Digital OS identifiers; it does not recreate AJ Digital
  OS systems of record.
- Founder Intelligence Systems provides approved diagnostic doctrine and offer
  framing; ReKonr stores version/hash references to the doctrine used for a run.
- ResponseOS is a source/consumer through a versioned adapter contract, never
  through direct shared-database writes.
- Business Memory receives explicitly promoted, redacted candidate learnings;
  raw evidence and client-private payloads do not become Business Memory by
  default.

These boundaries remain subject to the decision register.

## 8. Approval checklist

Audio must explicitly decide:

- Whether to approve, amend, or reject each proposed disposition.
- Whether the target architecture in D-001 is accepted.
- Where approved diagnostic methodology is versioned.
- Where raw and normalized evidence may be stored.
- Whether ResponseOS is the first adapter/pilot.
- Whether the internal-only provenance posture is sufficient for planned use.

Until those decisions are recorded, the ledger is review-ready but not
execution-ready.
