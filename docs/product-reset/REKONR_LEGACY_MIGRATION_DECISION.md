# ReKonr Legacy Migration Decision

**Status:** Proposed decision; no migration or archive action authorized

## Decision

Treat `aj-rekonr` as a **selective migration source**, then archive it only after migration reconciliation is complete.

- Do not make `aj-rekonr` the canonical repository.
- Do not keep it as a permanent adapter.
- Do not merge its Git history into `rekonr-os`.

## Strongest competing views

### Option A — Keep `aj-rekonr` canonical

Argument:

- It already contains TypeScript, schema, provider integrations, and documentation.
- Reusing the existing repository minimizes immediate setup.

Why not recommended:

- The product contract is explicitly SEO/AEO-first.
- Its tenant/client/project/campaign schema competes with AJ Digital OS ownership.
- Its open spec deepens the wrong product center.
- Renaming and correcting it would preserve ambiguity about whether the old assumptions remain load-bearing.

### Option B — Make `aj-rekonr` a permanent adapter

Argument:

- It could become the SEO/AEO adapter feeding a broader ReKonr product.
- Existing provider work maps naturally to acquisition signals.

Why not recommended:

- The repository contains platform/schema/config concerns beyond an adapter boundary.
- A permanent sibling service creates extra deployment, secret, schema, and maintenance surfaces.
- The useful adapter code is small enough to migrate deliberately into the canonical architecture.

### Option C — Archive `aj-rekonr` immediately

Argument:

- Prevents further work on the obsolete thesis.
- Removes repository ambiguity quickly.

Why not recommended yet:

- Useful assets and provenance have not been migrated or rejected.
- Immediate archival could hide open work before a migration ledger exists.
- Archival is a distinct irreversible governance action requiring explicit approval.

### Option D — Selective migration source, then archive

Advantages:

- Preserves useful technical assets without preserving the obsolete product model.
- Forces explicit provenance and ownership decisions.
- Keeps the canonical repository clean.
- Provides a reversible review period before archive.

Tradeoff:

- Requires a migration ledger and targeted reimplementation instead of a fast history merge.

**Recommendation:** Option D.

## Asset disposition

| Asset | Proposed disposition | Reason |
| --- | --- | --- |
| Strict TypeScript/ESM setup | Migrate/adapt | Sound internal tooling baseline |
| Zod env contract | Migrate/adapt | Useful fail-fast and secret-safe pattern |
| Neon/Drizzle client | Reference pending hosting decision | Database choice is not yet approved |
| Tenant/client/workspace/project tables | Reject as canonical ReKonr model | AJ Digital OS owns operational truth |
| API usage logging | Migrate/adapt | Needed for provider cost and reliability |
| Provider smoke scripts | Migrate selectively | Useful adapter verification, but SEO providers are optional |
| Google OAuth helper | Security review, then selective migration | Useful but secret-bearing workflow requires careful review |
| Generated migration | Reference only | Represents obsolete schema ownership |
| Current PRD/design/roadmap | Preserve as historical source | Documents the foundation and contradictions |
| Draft SEO audit spec | Preserve as historical source; do not merge | Useful adapter/report ideas, obsolete product thesis |
| Partial-failure design | Migrate concept | Strong reliability pattern |
| Markdown/report writer plan | Defer | Presentation follows kernel proof |
| PDF/@react-pdf/Gamma plan | Reject from early phases | Not core diagnostic value |
| Secret-scanning PR | Recreate in canonical repo | Security control is useful; old PR state is unstable |
| CI runtime PR #4 | Close later as superseded | Merged PR #5 already covers the change |

## Migration method

Create a provenance ledger with one row per candidate asset:

- Source repository.
- Source path.
- Source commit.
- License/provenance.
- Security review status.
- Domain-ownership review.
- Decision: migrate, adapt, reference, reject.
- Target path or replacement contract.
- Validation.
- Reviewer and approval.

Preferred implementation:

- Recreate or copy scoped files into a new canonical branch.
- Preserve source commit references in the migration ledger.
- Rewrite domain-dependent code against the approved model.
- Do not cherry-pick broad commits that introduce legacy schema or product assumptions.
- Do not merge unrelated repository histories.

## Open PR disposition

No PR action was taken.

Proposed later actions:

### `rekonr-os`

- PR #1: close as superseded after the canonical docs-only reset PR is merged. Do not merge it.

### `aj-rekonr`

- PR #1: close as superseded by the canonical reset; preserve its URL in the migration ledger.
- PR #3: do not merge in place; recreate approved secret scanning in `rekonr-os`.
- PR #4: close as superseded by merged PR #5.

Closing PRs requires separate explicit authorization.

## Archive readiness gate

`aj-rekonr` may be archived only when all are true:

- Canonical docs PR is merged.
- Migration ledger is approved.
- Every reusable asset is migrated, referenced, or rejected.
- Canonical README points to the legacy repository and ledger.
- Legacy README points to the canonical repository.
- Open PRs have approved dispositions.
- Secret and data review is complete.
- Audio explicitly approves repository archival.

## Rollback

Before archival:

- The decision can be reversed by amending the docs and migration ledger.
- No code or history has moved automatically.

After archival:

- GitHub archival is reversible by a repository administrator.
- Local clones and history remain.
- The canonical repo must not depend on runtime imports or deployment assets from the archived repo.

## Current non-action

The source reconciliation and this docs-only canonicalization did not:

- copy legacy application, configuration, schema, migration, or secret files;
- change remotes;
- create implementation branches;
- close or merge PRs;
- archive repositories;
- rename folders;
- delete worktrees;
- read secret values;
- begin implementation.
