# Product Reset Documentation Contract

## Purpose

Own the six-document decision packet that reconciles legacy repositories and
defines the proposed ReKonr product reset.

## Ownership

- This folder owns repository reconciliation, product thesis, diagnostic
  architecture, domain model, phased plan, and legacy migration disposition.
- `docs/AGENTS.md` owns documentation-wide rules.
- The repository root owns approval and implementation gates.

## Local Contracts

- Treat all six documents as one review packet.
- The product thesis and repository recommendation remain proposed until the
  human review/merge gate records acceptance.
- No document in this folder authorizes implementation, code migration, PR
  closure, repository archival, or deployment.
- Preserve the distinction between leak, symptom, contributing condition,
  constraint hypothesis, supported constraint, intervention, and outcome.
- Preserve AJ Digital OS as the proposed operational control-plane owner.
- Treat `aj-rekonr` as a proposed selective migration source, not a runtime
  dependency.

## Work Guidance

- Update affected documents together when a decision changes shared language.
- Keep derived artifacts subordinate to evidence and diagnostic records.
- Avoid SEO/AEO-only framing; SEO/AEO is an optional signal domain.
- Keep uncertainty, contradictions, assumptions, and disconfirmation tests
  visible.

## Verification

- Confirm exactly six canonical reset documents are indexed in `../README.md`.
- Search for contradictory canonical-repository and legacy-disposition claims.
- Confirm no implementation language is presented as completed work.

## Child DOX Index

- None.
