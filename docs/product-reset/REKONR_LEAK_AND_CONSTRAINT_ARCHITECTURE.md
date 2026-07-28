# ReKonr Leak and Constraint Architecture

**Status:** Proposed architecture

**Purpose:** Define the diagnostic reasoning flow without selecting implementation details

## Core distinction

A **leak** is an observed or strongly evidenced loss of value across a business flow.

A **constraint** is the system condition that limits throughput or prevents the system from converting inputs into desired outcomes.

They are not interchangeable:

- A missed-call rate may be a leak.
- Insufficient response capacity may be a constraint.
- Poor CRM hygiene may be a contributing condition.
- Low booked revenue may be a symptom.
- A vendor outage may be a temporary cause, not the enduring constraint.

ReKonr must preserve these distinctions instead of collapsing them into a generic score.

## Diagnostic ontology

| Concept | Definition |
| --- | --- |
| Signal | A raw or normalized observation from an approved source |
| Evidence | A signal with provenance, time window, scope, and integrity metadata |
| Metric | A defined calculation with units, denominator, window, and exclusions |
| Baseline | The comparison state before an intervention |
| Symptom | An observed outcome that indicates a problem but does not explain it |
| Leak | Measurable or estimable value loss in a defined flow |
| Contributing condition | A factor that may increase or sustain a leak |
| Constraint hypothesis | A testable claim about the limiting condition |
| Constraint | A hypothesis supported strongly enough for the current decision context |
| Contradiction | Evidence that materially weakens a finding or hypothesis |
| Unknown | Missing information that could change the decision |
| Intervention option | A bounded change proposed to address a leak or constraint |
| Validation plan | The measurement design used to test an intervention |
| Outcome | Post-intervention measurement with provenance |
| Learning candidate | A review packet that may be promoted through Business Memory governance |

## End-to-end reasoning loop

```mermaid
flowchart LR
    A[Approved intake and scope] --> B[Signal-source adapters]
    B --> C[Evidence normalization and provenance]
    C --> D[Metric and baseline calculation]
    D --> E[Leak detection]
    E --> F[Constraint hypotheses]
    F --> G[Contradiction and unknown review]
    G --> H[Prioritization]
    H --> I[Human decision]
    I --> J[AJ Digital OS or specialist execution]
    J --> K[Outcome evidence]
    K --> L[Verification and prediction error]
    L --> M[Candidate learning packet]
    M --> N[Business Memory governance]
    L --> F
```

## Architecture layers

### 1. Scope and authority

Defines:

- Subject and AJ Digital OS references.
- Assessment purpose.
- Included business flow.
- Time window.
- Approved data classes and source systems.
- Methodology version.
- Human decision owner.
- Explicit exclusions.

No acquisition begins without a recorded scope.

### 2. Signal acquisition

Adapters may read from:

- CRM and pipeline exports.
- Call and messaging event ledgers.
- Calendar/booking systems.
- Website/lead-capture events.
- Advertising and analytics.
- Accounting or outcome summaries.
- Support/delivery systems.
- Search, SEO, AEO, and local visibility providers.
- Structured interview or manual evidence.

An adapter produces source records and acquisition metadata. It does not produce a final diagnosis.

### 3. Evidence normalization

Every normalized evidence item must carry:

- Source system and source record reference.
- Observed-at and acquired-at timestamps.
- Tenant/client/engagement reference.
- Data classification.
- Raw artifact hash or immutable source reference when available.
- Transformation version.
- Completeness and integrity notes.
- Consent or authority reference where required.

### 4. Metrics and baselines

A metric definition must name:

- Formula.
- Unit.
- Numerator.
- Denominator.
- Time window.
- Comparison window.
- Inclusion and exclusion rules.
- Source dependencies.

Examples:

- Missed-call recovery rate.
- Median first-response time.
- Qualified-to-booked conversion.
- Quote-to-close conversion.
- Unworked-lead aging.
- Delivery-cycle time.
- Reactivation yield.
- Attributed revenue coverage.

### 5. Leak detection

Each leak finding records:

- Flow stage.
- Observed state.
- Expected or comparator state.
- Gap.
- Estimated exposure range.
- Currency and time basis, if financial.
- Assumptions.
- Supporting and contradicting evidence.
- Confidence.
- Whether the leak is recurring, episodic, or unknown.

Leak domains:

1. Acquisition and discoverability.
2. Response and contact.
3. Qualification and routing.
4. Booking and quoting.
5. Conversion and close.
6. Delivery and capacity.
7. Retention and reactivation.
8. Attribution and measurement.

### 6. Constraint reasoning

Constraint analysis asks:

- What system objective is being limited?
- Where does work or demand accumulate?
- What resource, policy, information gap, handoff, or feedback delay limits flow?
- Which leak would remain even if another symptom were fixed?
- What evidence would disconfirm the leading hypothesis?

ReKonr may consume AJ Digital OS Applied Intelligence System archetypes:

- bottleneck constraint;
- transformation failure;
- signal degradation;
- feedback delay;
- incentive misalignment;
- capacity mismatch;
- coordination breakdown;
- compounding decay.

These archetypes help organize hypotheses. They are not evidence and cannot replace validation.

### 7. Prioritization

Do not create a universal opaque health score.

Rank findings using visible components:

- Evidence strength.
- Exposure range.
- Strategic relevance.
- Controllability.
- Time sensitivity.
- Effort and dependency.
- Reversibility.
- Measurement feasibility.

Recommended output:

- Priority band: `critical`, `high`, `medium`, `watch`.
- Rationale with component values.
- Confidence band.
- Sensitivity note showing which assumption most changes the rank.

### 8. Intervention design

Each intervention option includes:

- Finding or constraint addressed.
- Owner system.
- Human owner.
- Proposed action.
- Expected mechanism.
- Expected metric movement and range.
- Dependencies.
- Risk and reversibility.
- Approval requirement.
- Validation plan.

ReKonr does not execute the intervention.

### 9. Outcome verification

Verification compares:

- Baseline.
- Predicted range.
- Actual outcome.
- Time elapsed.
- Confounders.
- Prediction error.
- Confidence change.
- Decision: continue, adapt, stop, or investigate.

This closes the diagnostic loop and prevents recommendations from being treated as success.

### 10. Learning handoff

ReKonr may produce a candidate packet containing:

- Evidence references.
- Original hypothesis.
- Intervention.
- Predicted and actual outcomes.
- Contradictions.
- Proposed reusable learning.
- Scope limits.

Business Memory governance decides whether it becomes reviewed, candidate-canonical, or ratified. ReKonr cannot promote it automatically.

## System boundaries

### AJ Digital OS

AJ Digital OS owns:

- tenant/client identity;
- CRM;
- projects, missions, workflows, and tasks;
- approvals;
- deliverables and storage references;
- operational audit and attribution;
- execution state.

ReKonr owns:

- assessment scope;
- evidence lineage;
- diagnostic metrics;
- leak findings;
- constraint hypotheses;
- confidence/contradictions;
- intervention options;
- validation and outcome comparison.

Integration uses versioned events or APIs, not shared table writes.

### ResponseOS

ResponseOS supplies:

- demand and response events;
- qualified lead and booking events;
- recovery workflow events;
- estimated and verified recovered-revenue evidence.

ReKonr supplies:

- approved recovery-related finding;
- constraint hypothesis;
- baseline and target metrics;
- validation window;
- intervention request reference.

ResponseOS remains the execution and revenue-recovery system.

### Founder Intelligence Systems

Founder Intelligence owns the client-facing system narrative and methodology. ReKonr operationalizes the evidence and diagnosis portion through explicit methodology versions.

### Business Memory

Business Memory is downstream of measured learning, not a runtime dependency for every assessment. Draft memory or AI memory never overrides source evidence.

## Failure handling

- A source failure produces an explicit missing-evidence state.
- Partial evidence cannot silently become full confidence.
- Conflicting sources are preserved and surfaced.
- LLM-generated content is labeled inference or recommendation.
- A run may complete as `complete`, `partial`, `blocked`, or `invalid`.
- `partial` is not equivalent to failed; `invalid` means the methodology or evidence integrity was not satisfied.
- Re-running must preserve prior runs and methodology versions.

## Security and privacy constraints

- Read-only adapters by default.
- Secret presence checks only; never include values in assessment artifacts.
- Data minimization by assessment scope.
- Field-level classification and retention policy.
- Client-private evidence never enters public repos or Business Memory by default.
- Immutable evidence references preferred over copied raw data.
- Human approval before exporting client-facing artifacts.

## Initial pilot architecture

The first pilot should use:

- Manual or fixture-backed import.
- One business flow.
- One methodology version.
- A small set of deterministic metrics.
- Human-authored constraint review.
- One approved intervention owner.
- One before/after validation window.

Do not begin with a web UI, autonomous crawler, generalized connector platform, or branded report renderer.
