# Documentation Contract

## Purpose

Own ReKonr product, architecture, decision, migration, and planning
documentation.

## Ownership

- This folder owns durable documentation and its index.
- The repository root owns project-wide operating and approval rules.
- `product-reset/` owns the canonical reset review packet.
- `migration/` owns the Phase 2 legacy-asset ledger, proposed architecture
  decisions, and gated migration-batch plan.

## Local Contracts

- Documentation must distinguish observed facts, inferences, assumptions, and
  proposed decisions.
- Documentation must not claim code, integrations, migrations, deployments, or
  production readiness that do not exist.
- A merged document records an approved description or plan only to the extent
  stated in that document. It does not automatically authorize implementation.
- Keep system ownership boundaries explicit, especially for AJ Digital OS,
  Business Memory, Founder Intelligence Systems, and ResponseOS.

## Work Guidance

- Prefer evidence-linked, decision-ready Markdown.
- Record contradictions instead of silently resolving them.
- Keep one canonical document per durable concern and link related documents.
- Update `README.md` when the documentation map changes.

## Verification

- Confirm every indexed path exists.
- Review Markdown links and headings.
- Inspect the complete diff for accidental code, configuration, secret, or
  dependency changes.

## Child DOX Index

- `product-reset/AGENTS.md` — ReKonr canonical product-reset packet.
- `migration/AGENTS.md` — Phase 2 migration-planning packet.
