# ReKonr Canonical Product Thesis

**Status:** Proposed canonical reset; decision required

**Implementation authority:** None

## Product thesis

**ReKonr is AJ Digital’s evidence-driven revenue-leak and operating-constraint reconnaissance engine. It turns fragmented business signals into ranked, explainable findings, quantified exposure ranges, and testable intervention plans.**

ReKonr is the diagnostic front door to Founder Intelligence Systems. It identifies where value is leaking, what constraint is most likely limiting throughput, what evidence supports that conclusion, what remains uncertain, and how to verify improvement.

It does not own execution, CRM, project delivery, business memory governance, or specialized recovery workflows.

## Problem

Founder-led service businesses typically have data in multiple disconnected systems but cannot reliably answer:

- Where is revenue leaking?
- Which visible problems are symptoms and which constraint is limiting the system?
- What is the likely economic exposure?
- Which intervention should happen first?
- What evidence supports the recommendation?
- Did the intervention improve the business?

Existing audits usually produce channel-specific scores, generic recommendations, or polished reports. They do not create a durable evidence-to-intervention-to-outcome loop.

## Desired outcome

An AJ Digital strategist can scope a business system, ingest approved signals, create an evidence-backed assessment, rank leaks and constraint hypotheses, route an approved intervention, and later verify the measured result.

The client-facing value is measurable clarity:

1. A defensible picture of current operating reality.
2. A prioritized constraint and leak map.
3. A bounded economic exposure estimate.
4. A practical intervention and validation plan.
5. A feedback loop that distinguishes claimed improvement from measured improvement.

## Primary users

- AJ Digital strategist diagnosing founder-led service businesses.
- AJ Digital operator reviewing evidence, assumptions, recommendations, and outcomes.
- Founder/client decision-maker consuming approved findings and deciding what to address.

Future external self-service users are not assumed. SaaS productization is conditional on repeated internal value.

## Jobs to be done

1. Define the system and period being assessed.
2. Connect or import approved evidence without exposing secrets.
3. Normalize signals across acquisition, response, conversion, delivery, retention, and attribution.
4. Identify observed leaks.
5. distinguish symptoms, causes, constraints, and unknowns.
6. Rank findings by evidence strength, likely impact, controllability, and urgency.
7. Generate an intervention and measurement plan.
8. Route approved work to the correct execution system.
9. Re-measure outcomes and update confidence.
10. Produce candidate learnings for governed Business Memory review.

## Success criteria

The reset is successful when:

- Every material finding cites evidence, a measurement window, and a confidence statement.
- Revenue exposure is shown as a range with assumptions, never as unsupported precision.
- Every recommended intervention names an owner system and a verification metric.
- ReKonr can represent non-SEO problems without changing its core domain.
- SEO/AEO can be added as an adapter, not as the product ontology.
- AJ Digital OS remains canonical for tenant, CRM, project, workflow, deliverable, approval, audit, and operational attribution truth.
- Business Memory receives only reviewable candidate evidence or learnings; ReKonr cannot ratify doctrine.
- ResponseOS remains a specialized recovery execution system, not a ReKonr module.
- A pilot can show at least one measured before/after result with traceable evidence.

## Scope

### In scope for the diagnostic kernel

- Assessment scoping and methodology versioning.
- Signal-source registration and acquisition records.
- Evidence normalization and provenance.
- Metric baselines and observations.
- Leak findings.
- Constraint hypotheses and relationships.
- Confidence, assumptions, contradictions, and unknowns.
- Prioritization.
- Intervention options and validation plans.
- Outcome measurements.
- Derived assessment reports.
- Integration contracts with AJ Digital OS, ResponseOS, and Business Memory review.

### Initial signal domains

- Demand acquisition.
- Lead response.
- Qualification and conversion.
- Booking and quoting.
- Follow-up.
- Delivery capacity and handoffs.
- Retention/reactivation.
- Attribution and reporting integrity.

SEO/AEO is an optional acquisition/visibility signal domain, not the root model.

## Out of scope

- CRM or contact management.
- Project management.
- Workflow execution.
- Autonomous changes to client systems.
- A general agent runtime.
- Canonical business memory.
- Public website lead capture.
- ResponseOS telephony or follow-up execution.
- Billing, self-service signup, white labeling, or client portal.
- Gamma/PDF generation as a product milestone.
- A universal “business health” score.
- Production deployment before pilot and security gates.

## Product principles

1. **Evidence before diagnosis.** A finding without provenance is an opinion.
2. **Constraints before activity.** More recommendations are not better if the limiting constraint is unknown.
3. **Ranges before false precision.** Exposure estimates carry assumptions and uncertainty.
4. **Specialized execution.** ReKonr diagnoses and routes; owning systems execute.
5. **One canonical owner per object.** References and events replace duplicated operational databases.
6. **Human approval at consequential gates.** No automated intervention is implied.
7. **Outcome feedback closes the loop.** A recommendation is incomplete until its result can be measured.
8. **Internal proof before SaaS.** Productization follows repeated internal utility.

## Ecosystem relationship

| System | Canonical role | ReKonr relationship |
| --- | --- | --- |
| Founder Intelligence Systems | Commercial and methodology umbrella for installed operating intelligence | ReKonr is its evidence and diagnostic engine; consumes versioned methodology and produces assessment outputs |
| FIVR / Founder Intelligence methodology | Diagnostic semantics, dimensions, scoring contracts, interpretation, and offer routing | ReKonr executes approved methodology versions; it does not invent or silently change them |
| AJ Digital OS | Operational control plane and source of tenant/client/workflow/deliverable truth | Supplies subject references and approved context; receives approved findings, intervention requests, and outcome events |
| Business Memory | Governed lifecycle for reusable knowledge, decisions, principles, and learnings | Receives candidate evidence/learning packets; promotion remains governed and Audio-controlled |
| ResponseOS | Specialized revenue-recovery execution system | May receive approved recovery interventions; returns evidence-linked outcome events |
| `audiojones-clean` | Public marketing, diagnostics, lead capture, conversion and handoff events | May originate assessment intake or a diagnostic snapshot; does not own ReKonr’s operational cases |
| SEO/AEO providers | Signal sources | Plug-in adapters for acquisition/visibility evidence |

## Positioning

Recommended internal category:

> Revenue Leak and Constraint Intelligence

Recommended one-line explanation:

> ReKonr shows founder-led businesses where value is leaking, what is constraining growth, what the evidence supports, and what to test next.

Avoid:

- “SEO/AEO audit platform.”
- “AI business score.”
- “All-in-one business OS.”
- “Automated consulting.”
- “Another dashboard.”

## Constraints

- Local-first and internal-first until the pilot proves repeatable value.
- No secret values in reports, logs, prompts, or committed fixtures.
- No direct writes into AJ Digital OS or ResponseOS databases.
- No shared database as an integration shortcut.
- No client-private data in Business Memory without explicit approval.
- Methodology versions must be immutable once used by an assessment run.
- Findings must preserve source time, scope, and evidence lineage.

## Existing assets to reuse

- `aj-rekonr` TypeScript/config/database/provider foundations.
- AJ Digital OS Applied Intelligence System archetypes and deterministic reasoning interfaces, consumed by contract rather than copied blindly.
- AJ Digital OS ownership, approval, audit, attribution, and event doctrines.
- Founder Intelligence methodology contracts.
- ResponseOS leak and recovered-revenue measurements.
- Business Memory lifecycle and promotion gates.

## Risks

| Risk | Consequence | Mitigation |
| --- | --- | --- |
| ReKonr becomes a duplicate AJ Digital OS | Conflicting truth and maintenance | Reference AJ Digital OS IDs; own only diagnostic entities |
| LLM output is treated as evidence | Unreliable findings | Separate evidence, inference, hypothesis, and recommendation |
| Economic estimates look exact | Trust and pricing risk | Require ranges, assumptions, and confidence |
| Too many adapters precede a usable kernel | Integration churn | Prove the kernel with fixtures/manual import first |
| ReKonr and Founder Intelligence overlap | Brand/product confusion | Keep methodology/offer ownership explicit |
| Reports become the goal | Polished output without operating value | Pilot on measured decisions and outcomes |

## Open questions for Audio

1. Is “Revenue Leak and Constraint Intelligence” the approved category?
2. Is ReKonr the diagnostic engine inside Founder Intelligence Systems, or a separately sold diagnostic product that feeds it?
3. Which first pilot system should be scoped: lead response, sales conversion, delivery capacity, or attribution?
4. Which methodology artifact is authoritative for leak dimensions and offer routing?
5. What client data classes are approved for the first pilot?

## Proposed plan

1. Approve or revise this thesis.
2. Land the six reset documents in a docs-only PR to `rekonr-os`.
3. Create a migration ledger before copying code.
4. Build a fixture-driven diagnostic kernel with no live writes.
5. Add one pilot adapter and one outcome feedback path.
6. Decide whether productization is warranted from measured pilot evidence.

## Approval gate

No implementation, repository migration, PR closure, or archive action is authorized until Audio explicitly says **proceed** for the named action.
