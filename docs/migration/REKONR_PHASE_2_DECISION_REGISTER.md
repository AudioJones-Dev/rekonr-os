# ReKonr Phase 2 Decision Register

## 1. Decision authority

This register converts the unresolved Phase 2 questions into explicit human
gates. The recommendations are planning proposals, not adopted architecture.
Audio is the decision owner.

Decision status values:

- `proposed` — recommendation is ready for human review.
- `accepted` — Audio approved the stated decision, but not implementation.
- `rejected` — the recommendation must not be used.
- `superseded` — a later recorded decision replaces it.

## 2. Decisions

### D-001 — Canonical deployment and module shape

**Status:** `proposed`

**Question:** Is ReKonr a bounded AJ Digital OS module or a separately deployed
service?

**Recommendation:** Keep `rekonr-os` as a separate bounded codebase and
versioned package with an initial local library/CLI execution surface. AJ
Digital OS remains the operational control plane. Do not create a separately
deployed service until workload isolation, independent scaling, or external
consumer requirements justify its operational cost.

**Strongest competing view:** Building ReKonr directly inside AJ Digital OS
reduces early integration work and repository overhead.

**Tradeoff:** A separate boundary adds contract and package-version discipline,
but prevents diagnostic logic from becoming inseparable from the control plane.
A service now would add authentication, hosting, observability, and
incident-response obligations before evidence of need.

**Approval does not authorize:** package creation, CLI implementation, service
deployment, or AJ Digital OS changes.

### D-002 — Diagnostic methodology location and versioning

**Status:** `proposed`

**Question:** Where does Founder Intelligence methodology live, and how does an
assessment prove which doctrine it used?

**Recommendation:** Founder Intelligence Systems remains the doctrine owner.
Each executable ReKonr methodology should be an immutable, versioned manifest
in a separately approved canonical location. An assessment records the
methodology identifier, semantic version, and content hash. ReKonr must not
silently invent or mutate doctrine during a run.

**Blocking uncertainty:** The authoritative Founder Intelligence artifact and
repository location have not been approved in this change unit.

**Tradeoff:** Hash-bound manifests add publishing discipline but make findings
reproducible and prevent unnoticed prompt/doctrine drift.

**Approval does not authorize:** creating manifests or moving Founder
Intelligence documentation.

### D-003 — Evidence storage and privacy boundary

**Status:** `proposed`

**Question:** Where do raw evidence, normalized evidence, and evidence
references live?

**Recommendation:** Keep raw client-private payloads and credentials outside
Git and outside Business Memory. ReKonr should operate on minimized normalized
evidence and store immutable references, hashes, source timestamps, collection
method, consent/authority context, and retention class. Only sanitized fixtures
belong in the repository. Business Memory receives only explicitly promoted,
redacted candidate learnings.

**Strongest competing view:** Persisting raw evidence beside assessments makes
replay and debugging easier.

**Tradeoff:** External raw-evidence storage complicates replay but reduces
breach impact, uncontrolled memory capture, and deletion/retention conflicts.

**Blocking uncertainty:** No persistence provider or retention schedule is
approved.

**Approval does not authorize:** database creation, evidence ingestion, client
data access, or retention-policy publication.

### D-004 — Integration and event transport

**Status:** `proposed`

**Question:** What contract connects ReKonr to AJ Digital OS, ResponseOS, and
other evidence sources?

**Recommendation:** Define a versioned event/command envelope with an
idempotency key, correlation ID, external owner references, occurred-at time,
schema version, evidence references, and redaction classification. Keep the
transport abstract in Phase 3. Do not use shared tables or direct
cross-system database writes. Select synchronous local calls, a queue, or HTTP
only when an authorized integration phase proves the need.

**Tradeoff:** Deferring transport avoids premature infrastructure, but contract
fixtures must be maintained before a live integration exists.

**Approval does not authorize:** API routes, webhooks, queues, database writes,
or cross-repository implementation.

### D-005 — First source adapter and pilot

**Status:** `proposed`

**Question:** Which evidence source should prove the first end-to-end diagnostic
slice?

**Recommendation:** Use a sanitized ResponseOS export/fixture to validate the
lead-response and recovered-revenue diagnostic slice. Phase 3 should operate on
fixtures or an explicitly prepared manual export. A live ResponseOS adapter
remains a later, separately approved phase.

**Strongest competing view:** A DataForSEO/Google adapter can reuse more
existing `AJ-REKONR` provider work.

**Tradeoff:** ResponseOS has less reusable legacy code but directly tests the
canonical revenue-leak thesis. Starting with SEO providers would optimize for
reuse while risking a return to the rejected SEO/AEO product definition.

**Approval does not authorize:** reading production ResponseOS data, exporting
client data, or implementing an adapter.

### D-006 — Persistence technology

**Status:** `proposed`

**Question:** Should the Neon/Drizzle stack from `AJ-REKONR` be adopted?

**Recommendation:** Make no persistence selection in Phase 2. First specify the
assessment aggregate, evidence-reference boundary, replay requirements,
retention classes, and expected workload. Evaluate an in-memory/file fixture
adapter for the first deterministic slice; choose a durable provider only when
those requirements demonstrate need.

**Tradeoff:** This delays reuse of working database scaffolding but avoids
adopting a rejected schema and premature operational dependency.

**Approval does not authorize:** installing Drizzle, provisioning Neon, or
creating migrations.

### D-007 — Code provenance and repository license

**Status:** `proposed`

**Question:** Under what license may migrated ReKonr code be distributed?

**Recommendation:** Treat both repositories as internal AJ Digital sources
while the canonical repository is private. Record same-owner provenance for
every migrated asset. Select and approve a repository license before any
external distribution; do not infer adoption from the unmerged MIT file in
`rekonr-os` PR #1.

**Tradeoff:** Deferring public licensing preserves optionality but blocks
external distribution and some third-party collaboration.

**Approval does not authorize:** publishing the repository or adopting a
license file.

## 3. Proposed decision packet

The recommended approval packet is:

| Decision | Recommended outcome |
|---|---|
| D-001 | Separate bounded codebase/package; local library/CLI first |
| D-002 | Founder Intelligence-owned, immutable version/hash-bound methodology |
| D-003 | Minimized normalized evidence; raw/private payloads outside Git and Business Memory |
| D-004 | Versioned transport-neutral contracts; no shared database |
| D-005 | Sanitized ResponseOS evidence slice first |
| D-006 | Defer persistence technology selection |
| D-007 | Internal provenance now; license before external distribution |

If Audio accepts this packet, update each decision status in a docs-only change.
That acceptance will make Phase 3 specification work unblocked, not Phase 3
implementation.
