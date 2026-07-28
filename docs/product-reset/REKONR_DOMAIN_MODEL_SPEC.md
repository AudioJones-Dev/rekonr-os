# ReKonr Domain Model Specification

**Status:** Proposed logical model; no schema migration authorized

## Modeling objective

Represent the full chain from scoped business reality to evidence, finding, constraint, intervention, outcome, and learning without duplicating AJ Digital OS operational truth.

## Ownership rule

ReKonr stores references to external operational objects. It does not become the canonical owner of tenants, clients, contacts, projects, opportunities, workflows, tasks, deliverables, or approvals.

The existing `aj-rekonr` hierarchy:

`tenants → workspaces → clients → projects → campaigns`

must not be copied as ReKonr’s new core. Where standalone operation requires local resolution, use immutable external references plus a minimal cached display snapshot.

## Aggregate model

```mermaid
erDiagram
    SUBJECT_REFERENCE ||--o{ ASSESSMENT_CASE : scopes
    ASSESSMENT_CASE ||--o{ ASSESSMENT_RUN : executes
    METHODOLOGY_VERSION ||--o{ ASSESSMENT_RUN : governs
    ASSESSMENT_RUN ||--o{ ACQUISITION_RUN : collects
    ACQUISITION_RUN ||--o{ EVIDENCE_ITEM : produces
    ASSESSMENT_RUN ||--o{ METRIC_OBSERVATION : calculates
    ASSESSMENT_RUN ||--o{ FINDING : identifies
    FINDING ||--o{ FINDING_EVIDENCE : supported_by
    EVIDENCE_ITEM ||--o{ FINDING_EVIDENCE : links
    FINDING ||--o{ CONSTRAINT_HYPOTHESIS : informs
    CONSTRAINT_HYPOTHESIS ||--o{ HYPOTHESIS_EVIDENCE : evaluated_by
    CONSTRAINT_HYPOTHESIS ||--o{ INTERVENTION_OPTION : addressed_by
    INTERVENTION_OPTION ||--o{ VALIDATION_PLAN : tested_by
    VALIDATION_PLAN ||--o{ OUTCOME_MEASUREMENT : measures
    ASSESSMENT_CASE ||--o{ ARTIFACT_REFERENCE : presents
    ASSESSMENT_CASE ||--o{ INTEGRATION_EVENT : exchanges
```

## Core entities

### `subject_reference`

Minimal pointer to the business scope being assessed.

Required fields:

- `id`
- `source_system`
- `external_tenant_id`
- `external_client_id`
- optional `external_engagement_id`
- `display_name_snapshot`
- `reference_version`
- `created_at`

Invariant: this is a reference, not canonical CRM truth.

### `assessment_case`

Long-lived diagnostic case.

Required fields:

- `id`
- `subject_reference_id`
- `title`
- `objective`
- `business_flow_scope`
- `scope_start_at`
- `scope_end_at`
- `decision_owner_ref`
- `status`
- `data_classification`
- `authority_reference`
- `created_at`
- `closed_at`

Statuses:

- `draft`
- `approved`
- `collecting`
- `analyzing`
- `decision_ready`
- `intervention_routed`
- `verifying`
- `closed`
- `cancelled`

### `methodology_version`

Immutable diagnostic contract.

Required fields:

- `id`
- `methodology_key`
- `version`
- `status`
- `dimension_definitions`
- `metric_definition_refs`
- `ranking_contract`
- `interpretation_contract`
- `approved_by`
- `approved_at`
- `content_hash`

Statuses: `draft`, `approved`, `deprecated`, `superseded`.

Invariant: an assessment run points to one immutable approved version.

### `assessment_run`

One execution of a methodology against an assessment case.

Required fields:

- `id`
- `assessment_case_id`
- `methodology_version_id`
- `run_type`
- `status`
- `started_at`
- `completed_at`
- `evidence_cutoff_at`
- `completeness_summary`
- `error_summary`
- `created_by_ref`

Run types: `baseline`, `refresh`, `verification`, `reanalysis`.

Statuses: `queued`, `running`, `complete`, `partial`, `blocked`, `invalid`.

### `signal_source`

Registered type of evidence source.

Required fields:

- `id`
- `source_key`
- `source_category`
- `adapter_version`
- `read_only`
- `data_classes`
- `retention_policy_ref`

Examples: ResponseOS ledger, CRM export, calendar export, manual interview, GSC, GA4, DataForSEO.

### `acquisition_run`

One attempt to collect evidence from a source.

Required fields:

- `id`
- `assessment_run_id`
- `signal_source_id`
- `source_scope`
- `started_at`
- `completed_at`
- `status`
- `records_seen`
- `records_accepted`
- `records_rejected`
- `integrity_notes`
- `usage_record_ref`

### `evidence_item`

Normalized evidence with provenance.

Required fields:

- `id`
- `assessment_run_id`
- `acquisition_run_id`
- `evidence_type`
- `source_record_ref`
- `observed_at`
- `acquired_at`
- `subject_scope`
- `payload`
- `unit`
- `data_classification`
- `source_hash`
- `transformation_version`
- `integrity_status`
- `retention_expires_at`

Integrity statuses: `verified`, `source_backed`, `self_reported`, `incomplete`, `disputed`, `invalid`.

### `metric_definition`

Versioned calculation contract.

Required fields:

- `id`
- `metric_key`
- `name`
- `formula`
- `unit`
- `numerator_definition`
- `denominator_definition`
- `window_definition`
- `inclusions`
- `exclusions`
- `version`
- `content_hash`

### `metric_observation`

Metric value for a defined scope/window.

Required fields:

- `id`
- `assessment_run_id`
- `metric_definition_id`
- `period_start`
- `period_end`
- `value`
- optional `lower_bound`
- optional `upper_bound`
- `sample_size`
- `evidence_item_ids`
- `quality_status`

### `finding`

Observed symptom, leak, condition, or measurement gap.

Required fields:

- `id`
- `assessment_run_id`
- `finding_type`
- `flow_stage`
- `title`
- `statement`
- `observed_state`
- `comparator_state`
- `gap`
- optional `exposure_lower`
- optional `exposure_upper`
- optional `currency`
- `time_basis`
- `confidence`
- `confidence_rationale`
- `assumptions`
- `contradictions`
- `priority_band`
- `status`

Finding types: `symptom`, `leak`, `contributing_condition`, `measurement_gap`.

### `finding_evidence`

Many-to-many evidence linkage.

Required fields:

- `finding_id`
- `evidence_item_id`
- `relationship`
- `weight`
- `rationale`

Relationships: `supports`, `contradicts`, `contextualizes`, `limits`.

### `constraint_hypothesis`

Testable claim about a limiting condition.

Required fields:

- `id`
- `assessment_run_id`
- `primary_finding_id`
- `statement`
- `constraint_type`
- optional `archetype_key`
- `mechanism`
- `disconfirmation_test`
- `confidence`
- `confidence_rationale`
- `status`

Statuses: `candidate`, `leading`, `supported`, `rejected`, `unresolved`.

Invariant: “supported” means sufficient for the current decision context, not universal truth.

### `hypothesis_evidence`

Many-to-many evidence linkage for a constraint hypothesis.

Required fields:

- `constraint_hypothesis_id`
- `evidence_item_id`
- `relationship`
- `weight`
- `rationale`

Relationships: `supports`, `contradicts`, `limits`, `disconfirms`.

### `finding_relation`

Directed relationship between findings or hypotheses.

Fields:

- `from_entity_type`
- `from_entity_id`
- `relation_type`
- `to_entity_type`
- `to_entity_id`
- `confidence`
- `evidence_refs`

Relation types: `causes`, `contributes_to`, `amplifies`, `masks`, `precedes`, `correlates_with`, `contradicts`.

### `intervention_option`

Bounded proposed change.

Required fields:

- `id`
- `constraint_hypothesis_id`
- `title`
- `mechanism`
- `owner_system`
- `human_owner_ref`
- `action_scope`
- `expected_metric_effects`
- `effort_band`
- `risk_band`
- `reversibility`
- `dependencies`
- `approval_status`

Approval statuses: `proposed`, `approved`, `rejected`, `deferred`, `cancelled`.

### `validation_plan`

Defines how an approved intervention will be evaluated.

Required fields:

- `id`
- `intervention_option_id`
- `baseline_metric_observation_ids`
- `target_metric_definitions`
- `expected_ranges`
- `measurement_start_at`
- `measurement_end_at`
- `minimum_sample`
- `confounders`
- `decision_rule`
- `status`

### `outcome_measurement`

Post-intervention observed result.

Required fields:

- `id`
- `validation_plan_id`
- `metric_observation_id`
- `predicted_lower`
- `predicted_upper`
- `actual_value`
- `prediction_error`
- `confounder_notes`
- `confidence_change`
- `disposition`

Dispositions: `continue`, `adapt`, `stop`, `investigate`.

### `decision_record`

Reference to the human decision governing the case or intervention.

Required fields:

- `id`
- `external_decision_ref`
- `decision_type`
- `decision`
- `decided_by_ref`
- `decided_at`
- `scope_hash`

ReKonr may cache the reference and summary. AJ Digital OS or an approved governance store remains canonical.

### `artifact_reference`

Derived representation, not canonical diagnostic truth.

Required fields:

- `id`
- `assessment_case_id`
- optional `assessment_run_id`
- `artifact_type`
- `storage_owner`
- `storage_ref`
- `content_hash`
- `generated_at`
- `approval_status`

Examples: Markdown, JSON, PDF, dashboard projection.

### `integration_event`

Versioned cross-system message.

Required fields:

- `id`
- `event_type`
- `schema_version`
- `assessment_case_id`
- `source_system`
- `target_system`
- `external_correlation_id`
- `idempotency_key`
- `payload`
- `status`
- `occurred_at`

### `provider_usage_record`

Adaptation of `aj-rekonr.api_usage_logs`.

Required changes:

- Link directly to `assessment_run_id` and optional `acquisition_run_id`.
- Preserve provider, endpoint, model, tokens, cost, duration, status, and error class.
- Do not store secret-bearing request or response bodies.

## Integration events

Proposed event names:

- `rekonr.assessment_requested`
- `rekonr.assessment_approved`
- `rekonr.evidence_collected`
- `rekonr.assessment_decision_ready`
- `rekonr.intervention_approved`
- `rekonr.intervention_requested`
- `rekonr.verification_requested`
- `rekonr.outcome_verified`
- `rekonr.learning_candidate_created`

Expected consumers:

- AJ Digital OS for case, approval, workflow, deliverable, audit, and attribution projections.
- ResponseOS for approved recovery interventions and outcome references.
- Business Memory review workflow for candidate learnings.

## Legacy-to-canonical mapping

| `aj-rekonr` concept | Canonical treatment |
| --- | --- |
| `tenants` | External AJ Digital OS tenant reference |
| `users`, `tenant_memberships` | AJ Digital OS identity/authorization reference; not ReKonr-owned |
| `workspaces` | External operational scope reference |
| `clients` | External client reference with minimal display snapshot |
| `projects` | Assessment case or external engagement reference, depending on meaning |
| `campaigns` | Do not migrate generically; map evidence source scope or intervention only when justified |
| `api_usage_logs` | Migrate pattern into provider usage records linked to runs |
| SEO settings JSON | Split into source-adapter configuration and assessment scope |
| Proposed `audits` | Replace with assessment cases/runs, findings, evidence, and artifacts |
| Markdown/PDF/Gamma | Derived artifact references |

## Domain invariants

1. Every finding belongs to an assessment run.
2. Every assessment run uses one immutable methodology version.
3. Every evidence-backed claim links to one or more evidence items.
4. Every exposure estimate has units, time basis, range, and assumptions.
5. LLM output cannot have integrity status `verified`.
6. Contradicting evidence is retained.
7. A constraint hypothesis must name a disconfirmation test.
8. An approved intervention must have an owner system and validation plan.
9. ReKonr cannot mark a learning ratified.
10. Operational object references cannot be promoted into ReKonr-owned CRM truth.
11. Artifacts are derived and reproducible from versioned run data where practical.
12. Secret values are never stored in domain payloads.

## Deferred schema decisions

- Physical database and deployment location.
- Row-level security implementation.
- Whether methodology definitions live in Git, Postgres, or an approved registry.
- Evidence payload storage versus object references.
- Retention windows by data class.
- Whether AJ Digital OS hosts ReKonr tables or ReKonr runs as a separate bounded service.
- Exact event transport.

These decisions should be made only after the product thesis and first pilot scope are approved.
