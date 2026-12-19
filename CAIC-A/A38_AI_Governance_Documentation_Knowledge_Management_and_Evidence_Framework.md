# CAIC-A38 — AI Governance Documentation, Knowledge Management & Evidence Framework

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
CAIC-A38 defines the normative requirements for creation, management, preservation, versioning, integrity, accessibility, traceability, and lifecycle governance of documentation, knowledge, and governance records associated with AI systems.

CAIC-A38 ensures that material AI governance decisions and operational states remain reconstructable and auditable throughout the AI lifecycle.

### 1.1. Normative Terms Used in This Document
The terms used in this protocol are interpreted according to the definitions in the applicable CAIC-A protocols and the local definitions below.

| Term | Working definition |
| --- | --- |
| Authoritative Governance Record | The single authoritative copy of a material governance object, defined in §5. |
| Documentation Lifecycle | The state machine defined in §11. |
| Documentation ≠ Evidence | The core non-equivalence defined in §21. |
| Knowledge Drift | The staleness phenomenon defined in §44, referencing the general Staleness pattern. |
| Exception Object | The canonical schema defined in CAIC-A3 §43.2; CAIC-A5 §33 defines its compliance-assessment use, referenced in §26. |
| Trusted Last-Known State | The evidence-domain principle defined in CAIC-A25 §46, referenced in §5. |
| Enforcement Outcome Vocabulary | The canonical mapping in CAIC-A16 §26.1 between runtime terminology and CAIC-A3 §22 policy decision types, referenced in §41. |
| Sovereignty Domains | The canonical ten-domain list defined in CAIC-A33 §34.1, referenced in §38. |

## 2. Scope
CAIC-A38 applies to documentation and records concerning: AI governance; AI risk; AI architecture; AI policies; approval decisions; AI-BOM; model governance; agent governance; runtime controls; security; privacy; human oversight; incidents; continuity; compliance; certification; regulatory mappings; exceptions; evidence; operational procedures.

CAIC-A38 applies to cloud, hybrid, on-premise, edge, local, air-gapped, and sovereign environments.

## 3. Architectural Role
CAIC-A38 is the authoritative documentation and governance-knowledge layer.

```text
AI System / Governance Activity
          ↓
Documentation & Knowledge Capture
          ↓
Governed Repository
          ↓
Version / Integrity / Access Control
          ↓
Traceability & Evidence
          ↓
Audit / Compliance / Certification
          ↓
Continuous Governance
```

CAIC-A38 does not replace CAIC-A10 audit architecture or CAIC-A25 evidence integrity.

CAIC-A38 governs the documentary and knowledge-management layer in which governance records are maintained.

## 4. Fundamental Principles
Documentation SHALL be:

- Attributable
- Version-controlled
- Integrity-protected
- Access-controlled
- Traceable
- Reconstructable
- Lifecycle-managed
- Appropriately retained
- Protected against unauthorized modification
- Usable for audit and assurance
- Reference-Not-Restate — Where a term, schema, or taxonomy is authoritatively defined in another CAIC protocol (CAIC-A3 §43.2, CAIC-A16 §26.1, CAIC-A25 §46, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Authoritative Governance Record
For each material governance object, the organization SHALL identify an authoritative record.

Examples include: approved policy; risk classification; approval package; model approval; exception; Compliance Statement; incident decision; recovery authorization; regulatory mapping.

Copies, caches, exports, and derived representations SHALL NOT silently replace the authoritative record.

### 5.1. Cross-Domain Relationship to CAIC-A25 §46
This is the documentation-domain instance of the general «single trusted source of truth» principle applied to evidence in CAIC-A25 §46 (Evidence Compromise — Trusted Last-Known State).

Both protocols address the same underlying risk — multiple copies creating ambiguity about authority — for different object types:

- CAIC-A25 §46 governs trust in evidence during evidence-domain reconstruction;
- CAIC-A38 §5 governs authority of governance records during documentation retrieval.

This section does not independently define a new trust-establishment principle; it applies the existing one to governance documentation.

## 6. Documentation Classes
CAIC-A38 SHALL support at least: governance documentation; architecture documentation; technical documentation; operational documentation; security documentation; compliance documentation; regulatory mapping; evidence records; decision records; incident records; lifecycle records.

## 7. Governance Documentation
Material governance documentation SHOULD include: organizational AI governance; roles and responsibilities; authority boundaries; risk methodology; autonomy governance; approval procedures; exception procedures; incident procedures; continuity procedures; human oversight; compliance processes.

## 8. Architecture Documentation
Material AI architecture SHALL be documented sufficiently to identify: components; dependencies; trust boundaries; data flows; model flows; agent relationships; tool/MCP relationships; RAG architecture; runtime enforcement; network boundaries; isolation; identity; policy enforcement.

Architecture documentation SHALL remain consistent with the deployed system to the extent required by risk.

## 9. AI System Record
Each governed AI system SHOULD have a system record containing:

```yaml
ai_system:
  system_id:
  name:
  version:
  owner:
  risk_class:
  autonomy_level:
  deployment_state:
  architecture_reference:
  ai_bom_reference:
  model_registry_reference:
  policy_reference:
  approval_reference:
  compliance_reference:
  sovereignty_profile:
  lifecycle_state:
```

## 10. Documentation Ownership
Every material governance document SHALL have: owner; responsible authority; lifecycle status; version; effective date; review date where applicable.

Ownership SHALL NOT be ambiguous for material governance records.

## 11. Documentation Lifecycle
Governed documents SHALL follow a controlled lifecycle:

```text
DRAFT
  ↓
REVIEW
  ↓
APPROVED
  ↓
ACTIVE
  ↓
SUPERSEDED
  ↓
ARCHIVED
```

Invalid or unauthorized transitions SHALL be prevented.


### 11.1 State Semantics

- DRAFT — a document is being created or materially revised and is not an approved governing document.
- REVIEW — a defined version is undergoing required review and has not yet been approved for activation.
- APPROVED — a defined version has received required approval but has not necessarily become effective.
- ACTIVE — the approved version is in force for its defined scope and may be relied upon as the current governing document.
- SUPERSEDED — the document version has been replaced by a successor and SHALL NOT be used as the current basis for new decisions within the superseded scope.
- ARCHIVED — the document is retained as a historical record and is no longer operationally active.

A document's state SHALL be interpreted together with its version, scope, approval, effective date, and applicable successor or predecessor references.

### 11.2 Permitted Transitions

- DRAFT → REVIEW
- REVIEW → DRAFT, APPROVED
- APPROVED → DRAFT, ACTIVE
- ACTIVE → SUPERSEDED
- SUPERSEDED → ARCHIVED
- ARCHIVED → None

A transition SHALL NOT be inferred solely from a document's publication, storage location, filename, version number, or presence in a repository.

A transition not listed above SHALL be prohibited unless an applicable formally approved governance rule explicitly defines the exceptional transition and its authority, scope, conditions, and evidence.

### 11.3 Transition Conditions and Authority

Each transition SHALL be authorized by the competent document owner or governance authority within its formally assigned scope.

The document record SHALL preserve, as applicable:
- document identifier and version;
- previous and resulting state;
- transition authority and authority scope;
- transition decision and rationale;
- effective time;
- review and approval references;
- predecessor/successor relationship;
- evidence and integrity references.

Approval and activation SHALL remain distinct. An APPROVED document SHALL NOT be treated as ACTIVE until its activation conditions and effective time are satisfied.

An AISO SHALL NOT automatically become the Documentation Lifecycle Authority by virtue of the AISO appointment. Authority SHALL be assigned through the applicable governance arrangements under CAIC-A11 and recorded for the relevant document scope.

Where a documentation artifact is associated with a Policy Version, CAIC-A3 §14 remains the exclusive authority for that Policy Version's lifecycle_stage, operational status, permitted transitions, and runtime authorization eligibility.

The Documentation Lifecycle in CAIC-A38 governs the controlled documentation artifact and its document-control history only. It SHALL NOT map its states onto the Policy Version lifecycle stages or operational statuses, create a competing Policy Lifecycle, or determine whether a Policy Version is eligible for runtime authorization.

Where both records are maintained, the documentation artifact SHALL reference the canonical policy_id and policy_version and MAY record the corresponding A3 lifecycle/status as read-only referenced attributes. Such references SHALL NOT be treated as an independent state, projection, or authority. In particular, A38 ACTIVE, SUPERSEDED, or ARCHIVED SHALL NOT be used as a substitute for the corresponding A3 Policy Version lifecycle/status.

### 11.4 Rollback and Rework

A document in REVIEW MAY return to DRAFT for rework. A document in APPROVED MAY return to DRAFT only where the approval is withdrawn or the approved version is materially changed before activation, with an attributable decision.

An ACTIVE document SHALL NOT be silently rolled back or overwritten. A material correction or replacement SHALL be issued as a controlled new version, with the prior version's history preserved. Where an urgent protective withdrawal is required, the competent authority SHALL record the withdrawal decision, scope, effective time, interim governing basis, and required replacement or remediation process.

A rollback or rework SHALL NOT erase the fact that a prior review, approval, activation, or withdrawal occurred.

### 11.5 Supersession and Archival

A document SHALL become SUPERSEDED when an authorized successor version or replacement is made effective for the relevant scope, or when the competent authority formally withdraws the document from current use.

A SUPERSEDED document SHALL NOT be used as the current governing basis for new decisions within the superseded scope. It MAY be retained and consulted to reconstruct historical decisions made while it was effective.

A document SHALL become ARCHIVED only after the applicable retention, evidence, and reconstruction requirements have been addressed. ARCHIVED is terminal. An archived document SHALL NOT be reactivated. If its content is required again, it SHALL be issued through a new controlled version and lifecycle.

The following seven invariants SHALL govern interpretation and implementation of §11:

1. ACTIVE means approved and in force: ACTIVE identifies the approved version effective for its defined scope; approval alone does not establish activation.
2. SUPERSEDED is not a current decision basis: a superseded version is not used for new decisions within the superseded scope, but remains available for historical reconstruction.
3. ARCHIVED is terminal: an archived document cannot be reactivated; reuse requires a new controlled version.
4. Approval is not activation: APPROVED and ACTIVE are distinct states with distinct transition conditions.
5. No silent rewriting of history: state transitions, approvals, effective periods, and prior decision bases remain reconstructable; no version or historical basis is silently overwritten.
6. Authority is assigned, not presumed: the document authority is appointed through governance arrangements under CAIC-A11; an AISO role alone does not automatically confer this authority.
7. Policy Version authority remains with A3: CAIC-A3 §14 exclusively governs the Policy Version lifecycle and operational status. A38 governs only the documentation artifact and its document-control history; references to A3 attributes are read-only and do not create a state mapping.


## 12. Version Control
Material documentation SHALL be version-controlled.

A new version SHALL NOT silently overwrite the historical basis of: an approval; a risk assessment; a compliance determination; an incident decision; a certification assessment.

Historical versions SHALL remain reconstructable where retention requirements apply.

## 13. Effective Version
At any point in time, the implementation SHOULD be able to determine which version of a material document was effective.

This SHALL support temporal reconstruction of governance decisions.

## 14. Change Control
Material documentation changes SHALL be subject to controlled change management.

Material changes MAY include: governance requirements; policies; risk methodology; architecture; autonomy rules; security controls; compliance mappings; operational procedures.

A material change to a CAIC normative document SHALL undergo identification, impact assessment, review, approval, publication, distribution, and audit recording.

Where a documentation change affects system authority or control effectiveness, the relevant CAIC reassessment SHALL be triggered.

## 15. Configuration and Documentation Consistency
Where documentation represents a controlled configuration, the implementation SHOULD reconcile documented state with actual state.

A discrepancy MAY indicate: configuration drift; undocumented change; stale documentation; unauthorized modification.

Material discrepancies SHALL be investigated.

## 16. Knowledge Management
Organizational AI governance knowledge SHALL be managed so that critical knowledge is: identifiable; attributable; retrievable; versioned; protected; reviewable.

Knowledge management SHALL NOT rely exclusively on individual personnel memory.

## 17. Knowledge Sources
Governance knowledge MAY originate from: policies; standards; procedures; architecture; incidents; assessments; audits; operational experience; regulatory requirements; threat intelligence; testing; lessons learned.

Each material source SHOULD retain provenance.

## 18. Knowledge Provenance
Material governance knowledge SHALL identify its source where practical.

Derived knowledge SHOULD maintain a relationship to: source document; source version; author; creation date; transformation; approval status.

AI-generated summaries SHALL NOT silently replace authoritative source records.

## 19. AI-Generated Documentation
AI MAY assist with: drafting; summarization; classification; indexing; cross-referencing; consistency analysis.

AI-generated governance documentation SHALL remain subject to human or otherwise authorized review where required.

AI SHALL NOT independently establish binding governance authority merely by generating a document.

### 19.1. Cross-Domain Relationship to the AI-Generated ≠ Authority Invariant
This is the documentation-domain instance of the general CAIC invariant «AI-generated content / decision SHALL NOT independently create authority», already established for:

- autonomy (CAIC-A2 §29);
- inventory (CAIC-A8 §16);
- policy (CAIC-A28 §43);
- agent trust (CAIC-A27 §35);
- certification decision (CAIC-A39 §50).

This section does not independently define a new principle; it applies the existing one to governance documentation specifically.

## 20. AI-Generated Knowledge
AI-generated knowledge MAY be retained as an analytical artifact.

It SHALL NOT automatically become: approved policy; risk classification; authorization; compliance determination; certification decision; governance instruction.

Authority SHALL derive from the applicable CAIC governance process (per §19.1).

## 21. Evidence Relationship
Documentation and evidence SHALL remain distinguishable.

A document describing that a control exists is not, by itself, proof that the control operated correctly.

Evidence SHALL be referenced where a claim requires operational substantiation.

Documentation ≠ Evidence.

## 22. Evidence References
Material governance records SHOULD contain references to relevant evidence, including: test results; audit events; runtime traces; configuration evidence; approval records; incident records; cryptographic proofs.

CAIC-A25 governs evidence integrity.

## 23. Audit Relationship
CAIC-A10 provides the authoritative audit architecture.

CAIC-A38 SHALL allow governance documents and records to be correlated with relevant audit evidence.

Audit records SHALL NOT be modified merely to conform to later documentation.

## 24. Decision Records
Material governance decisions SHALL be documented.

Decision records SHALL identify: decision ID; decision maker; authority; decision; scope; rationale; affected system; effective period; evidence references.

Where a material governance decision determines the applicability or non-applicability of an identified threat, threat scenario, or relevant attacker capability, the decision record SHALL identify:

- the threat, threat scenario, or attacker capability assessed, and its source (applicable threat model, documented threat-to-control mapping, incident review, or other documented governance source);
- the affected system, execution scope, and relevant boundary;
- the applicability determination and its rationale;
- the assumptions, conditions, or evidence supporting the determination;
- the resulting control or isolation implications, where applicable;
- the responsible authority for the determination.

A non-applicability determination SHALL NOT be based solely on the absence of observed exploitation or the absence of available threat intelligence.

Where the decision supports an isolation assessment under CAIC-A40 §9.6, the field format and approval requirements defined in CAIC-A40 §9.6 SHALL apply.

Where the decision supports protocol or control applicability under CAIC-A12 §7, the Applicability Record format and approval requirements defined in CAIC-A12 §7 SHALL apply.

Where neither §9.6 nor §7 applies, the decision record SHALL include the fields listed in this section, and approval SHALL follow the applicable governance process.

Reassessment of the determination SHALL follow the applicable reassessment requirements and canonical triggers defined by the protocol governing the relevant assessment, including:

- CAIC-A7 §33 for risk-classification reassessment events;
- CAIC-A40 §9.7 for isolation reassessment events;
- the applicable incident, threat-mapping, or other governance reassessment requirements where the determination belongs to those processes.

Where applicable, CAIC-A11, CAIC-A12, and CAIC-A34 requirements SHALL apply.

**Deferred Admission Suspension Decisions.**

A governance decision record concerning Deferred Admission Suspension under CAIC-A3 §21.3 SHALL additionally contain:

- `suspension_id` — a unique identifier of one suspension instance;
- `decision_id` — a unique identifier of this governance decision;
- `decision_sequence` — a positive integer establishing the authoritative causal order of decisions within the same `suspension_id`;
- `decision_type` — exactly one of `ACTIVATE`, `SCOPE_CHANGE`, or `RESUME`;
- `affected_scope` — the explicit, machine-resolvable scope to which the decision applies;
- `trigger_basis` — the applicable suspension trigger and its attributable source;
- `effective_time` — the time from which the decision takes effect;
- `evidence_refs` — resolvable references supporting the trigger, scope, restoration, or other decision basis;
- `supersedes_decision_id` — where a decision corrects or replaces an earlier decision record without erasing the historical record;
- `resumption_scope` — mandatory for `RESUME`, identifying the exact scope for which resumption is authorized.

**Canonical Scope Representation.**

An `affected_scope` or `resumption_scope` SHALL consist of one or more scope selectors. Selectors within one scope SHALL be combined by OR. Each selector SHALL contain exactly these five dimensions:

- `tenant_id` — one exact, authoritative tenant identifier; it SHALL NOT be omitted, null, empty, or `ALL`;
- `ai_system_id` — one exact AI System identifier, `ALL`, or `STANDALONE`;
- `capability` — either a non-empty set of exact, valid capability values or `ALL`;
- `obligation_class` — either a non-empty set of exact, valid obligation-class values or `ALL`;
- `approver_pool` — either a non-empty set of exact, valid approver-pool identifiers or `ALL`.

A selector SHALL match an action context only when every one of its five dimensions matches. Thus, dimensions within a selector are combined by AND; values within an explicit set are combined by OR. A scope containing multiple selectors matches when at least one selector matches.

The `tenant_id` SHALL identify exactly one tenant. An AI System identifier SHALL be verified as belonging to that tenant. A scope spanning multiple tenants SHALL use separate selectors, each with its own exact `tenant_id`.

For `ai_system_id`, an exact identifier matches only that AI System; `ALL` matches all AI Systems belonging to the specified tenant and SHALL NOT include standalone agents; `STANDALONE` matches only actions performed in the explicit standalone-agent context within that tenant. `STANDALONE` SHALL NOT be treated as a missing value, null, or `ALL`.

For `capability`, `obligation_class`, and `approver_pool`, `ALL` SHALL match every valid value in the applicable authoritative registry or configuration within the selector's other dimensions. `ALL` is dynamic and SHALL include subsequently registered or validly configured values while the selector remains active. An explicit set SHALL match only its listed values.

Missing fields, null values, empty sets, unknown identifiers, invalid values, or unresolved tenant/AI System relationships SHALL NOT be interpreted as `ALL` or as a non-match. They SHALL make the affected scope indeterminate; Deferred Admission SHALL remain unavailable wherever that indeterminacy could affect the evaluated action.

The evaluated action context SHALL use the authoritative tenant identifier and either the exact AI System identifier or `STANDALONE`, together with the applicable capability, obligation class, and approver pool. A required context value that cannot be authoritatively established SHALL produce an indeterminate scope comparison and fail-secure enforcement.

**Decision Ordering and Suspension Instance.**

Each suspension instance SHALL retain its `suspension_id` throughout activation, scope changes, and any partial or complete resumption. Exactly one `ACTIVATE` decision SHALL establish an instance and SHALL have `decision_sequence = 1`. Each subsequent decision for that instance SHALL have the next consecutive positive integer. Duplicate, missing, conflicting, out-of-order, or unverifiable sequence values SHALL make that suspension instance indeterminate; Deferred Admission SHALL remain unavailable for any potentially affected scope.

`decision_sequence` SHALL establish causal decision order and SHALL NOT be inferred solely from `effective_time`, wall-clock timestamps, or record arrival order. `effective_time` SHALL continue to determine when a valid decision takes effect. A contradiction between the authoritative sequence and effective-time ordering that prevents deterministic evaluation SHALL be treated as indeterminate.

An `ACTIVATE` decision SHALL establish the suspension for its stated scope. It MAY be generated automatically by the responsible control component when a mandatory trigger under CAIC-A3 §21.3 is detected. Such activation SHALL NOT require prior discretionary approval by the AISO. The responsible component and the applicable protocol-defined control authority SHALL be attributable in the record.

A `SCOPE_CHANGE` decision SHALL only add affected scope to the same suspension instance. It SHALL NOT reduce, release, or otherwise narrow any previously suspended scope. It SHALL NOT reintroduce any scope, or any part of a scope, previously released by a valid `RESUME` decision for that same `suspension_id`. Any reduction or release SHALL require a valid `RESUME` decision. A later independent trigger affecting a previously resumed scope SHALL create a new `suspension_id`.

**RESUME Authorization and Scope Validation.**

A `RESUME` decision SHALL require explicit authorization by the responsible governance authority determined under CAIC-A11 §§2, 9, 22, and 30, as applicable.

The decision record SHALL identify the authorizing person, the capacity in which that person acts, the source and scope of the person's authority, and the accountable appointed AISO where delegation is relied upon.

Where delegated authority is relied upon, the record SHALL reference the applicable delegation and establish that it was valid, effective, and applicable to the exact resumption scope at the time of authorization.

A technical control component that detects restoration or verifies technical conditions SHALL NOT be identified as the governance decision maker or authorizing authority for RESUME. It MAY provide attributable evidence supporting the decision.

Where the required governance authority or the validity and scope of delegated authority cannot be established, the RESUME decision SHALL be invalid for runtime admission purposes and the affected suspension SHALL remain active.

A `RESUME` decision SHALL identify the exact `suspension_id`, the exact `resumption_scope`, rationale, effective time, and supporting evidence, and SHALL establish that all applicable restoration conditions have been verified. At its `decision_sequence`, the `resumption_scope` SHALL be a subset of the active scope of that same suspension instance immediately before the RESUME decision. If it is not wholly a subset, the RESUME decision SHALL be invalid in its entirety; the implementation SHALL NOT silently clip or reinterpret the requested scope.

**Scope Algebra and Independent Suspensions.**

For each `suspension_id`, the active scope at a given decision sequence SHALL be the union of the scope established by its `ACTIVATE` decision and all valid additive `SCOPE_CHANGE` decisions effective by that point, less the union of all valid and authorized `resumption_scope` values from `RESUME` decisions for that same instance effective by that point. These operations SHALL be evaluated as set operations over the action contexts defined by the canonical scope representation above, not as textual or identifier-string operations.

A valid `SCOPE_CHANGE` SHALL NOT overlap any scope previously released by a valid `RESUME` decision for that same `suspension_id`. A valid `RESUME` SHALL release only the scope expressly identified in its `resumption_scope`. No decision for one `suspension_id` SHALL release, narrow, or override any scope belonging to another `suspension_id`.

The effective suspension for an evaluated action context SHALL be the union of all active scopes from all applicable suspension instances. If any valid active suspension matches the action context, Deferred Admission SHALL be unavailable for that action context.

A `supersedes_decision_id` reference SHALL preserve decision lineage and SHALL NOT, by itself, remove, release, narrow, or reorder any active suspension scope.

Where applicable decision records are missing, conflicting, unverifiable, out of sequence, or cannot be deterministically resolved for the evaluated scope, Deferred Admission SHALL remain unavailable for every scope that may be affected until the ambiguity is resolved.

The decision records SHALL preserve the complete history of activation, scope changes, and resumption. Resumption SHALL NOT delete, rewrite, or invalidate the historical activation or its evidence.

## 25. Approval Records
Approval records SHALL remain linked to the exact object being approved.

Examples include: system; model; policy; architecture; autonomy level; exception; recovery state.

An approval SHALL NOT silently transfer to a materially different object.

## 26. Exception Records
### 26.1. Consolidation with the Unified Exception Object
Exception records SHALL conform to the unified Exception Object schema canonically defined in CAIC-A3 §43.2 (and referenced by CAIC-A5 §33, CAIC-A9 §52, CAIC-A13 §45, CAIC-A15 §45).

The Exception Object schema is defined only by CAIC-A3 §43.2. CAIC-A5, CAIC-A9, CAIC-A13 and CAIC-A15 define protocol-specific use of the Exception Object within their respective mandates; they do not define alternative schemas.

CAIC-A38 SHALL NOT independently enumerate the Exception Object field list; it references CAIC-A3 §43.2.

### 26.2. Explicit Authority Attribution
As with Compliance Records (§28) and Regulatory Records (§27), this section explicitly identifies its authority:

- CAIC-A3 §43.2 remains the canonical owner of the Exception Object schema;
- CAIC-A5 §33 remains the compliance-assessment authority for the compliance consequences and assessment of exception status;
- CAIC-A38 governs only the documentary record of exceptions already defined and approved elsewhere.

### 26.3. Expiry
Expired exceptions SHALL NOT remain active.

## 27. Regulatory Records
CAIC-A38 SHALL maintain records necessary to support applicable regulatory and standards mapping.

CAIC-A37 governs the mapping itself.

CAIC-A38 governs the associated documentary record.

## 28. Compliance Records
Compliance-related records SHOULD include: assessments; findings; corrective actions; evidence; applicability decisions; Compliance Statements; review records.

CAIC-A5 remains the compliance-assessment authority.

CAIC-A15 remains the Compliance Statement authority.

## 29. Certification Records
Certification-related records SHALL be maintained according to applicable certification requirements.

CAIC-A38 SHALL preserve documentary traceability but SHALL NOT itself issue certification.

CAIC-A39 remains the certification and assurance authority.

## 30. Incident Records
Incident documentation SHALL preserve the lifecycle of material incidents, including: detection; classification; containment; investigation; remediation; recovery; closure.

CAIC-A35 remains the incident-response authority.

## 31. Recovery Records
Material recovery operations SHOULD preserve: recovery trigger; recovery source; recovered components; validation results; authorization; residual risk; reactivation decision.

CAIC-A22 and CAIC-A36 remain authoritative for technical recovery and continuity.

## 32. Retention
Material governance documentation SHALL be retained for the period necessary to satisfy: legal requirements; regulatory requirements; contractual requirements; organizational requirements; CAIC assurance requirements.

Retention SHALL be risk-appropriate.

Retention synchronization. Where a governance record must align with a referencing CAIC-A10 audit record, the synchronization rule in CAIC-A10 §14 applies.

## 33. Retention Protection
Retention systems SHALL protect records against: unauthorized modification; premature deletion; unauthorized disclosure; loss; corruption.

Where immutable retention is required, appropriate mechanisms SHALL be used.

## 34. Archival
Archived governance records SHALL remain: identifiable; retrievable where required; integrity-verifiable; associated with their historical context.

Archival SHALL NOT silently remove the historical basis of a governance decision.

## 35. Documentation Access
Access SHALL be controlled according to: role; authority; data classification; tenant; jurisdiction; purpose.

Sensitive governance records SHALL NOT be broadly accessible merely because they are documentation.

## 36. Confidentiality
Documentation SHALL protect: secrets; credentials; personal data; security-sensitive information; confidential business information; restricted regulatory information.

CAIC-A30 and CAIC-A33 remain applicable.

## 37. Tenant Separation
Multi-tenant governance repositories SHALL preserve tenant separation.

Tenant-specific documentation SHALL NOT become visible to another tenant without authorization.

Cross-tenant administrative access SHALL be attributable.

## 38. Sovereignty
Where sovereignty requirements apply, documentation and knowledge repositories SHALL preserve the applicable controls defined by the ten Sovereignty Domains in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to the documentation domain.

Applied domains include: residency; jurisdiction; administrative authority; access restrictions; encryption/key control; backup location; external transfer restrictions.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to documentation and knowledge repositories; it does not restate the canonical list independently.

Derived copies SHALL be subject to the same applicable requirements.

## 39. Repository Integrity
Governance repositories SHALL protect material records against unauthorized modification.

Integrity mechanisms MAY include: immutable storage; append-only storage; cryptographic hashing; digital signatures; version control; access logging.

CAIC-A25 governs cryptographic integrity requirements. Where a consuming protocol mandates cryptographic integrity as SHALL (e.g., CAIC-A10 §25, CAIC-A21 §41/§51), the mechanism SHALL apply with the strictness escalation per CAIC-A25 §13.1.

## 40. Repository Availability
Critical governance documentation SHALL remain available for: operations; incident response; audit; compliance; recovery; certification.

Availability requirements SHALL be proportionate to system criticality.

## 41. Repository Failure
Loss of access to governance documentation SHALL NOT automatically authorize unrestricted AI operation.

Where required governance records cannot be established, the affected system SHALL enter an appropriate controlled state.

### 41.1. Canonical Outcome Mapping
CAIC-A16 §26.1 is the canonical source for mapping runtime terminology to the policy decision types defined in CAIC-A3 §22. CAIC-A38 SHALL NOT define a separate mapping between its documentation-availability conditions (Restricted, Degraded, or Suspended) and policy decision types. The response to unavailable governance records SHALL be determined by the applicable risk, policy, and execution context.

Where a predefined degraded mode is appropriate, it SHALL follow the Safe Degradation state model in CAIC-A26 §30.1. A runtime transition to SUSPEND SHALL remain distinct from REQUIRE_ISOLATION; these terms SHALL NOT be treated as synonyms.

This section does not introduce an independent enforcement vocabulary or alter the canonical policy decision model.

## 42. Search and Retrieval
Governance repositories SHOULD support reliable retrieval by: document ID; version; system; date; owner; control; incident; evidence; regulatory requirement.

Search results SHALL preserve source identity and version.

## 43. Documentation Consistency Checks
### 43.1. Frequency and Risk-Based Strictness
Organizations SHALL periodically evaluate consistency between: documentation; AI-BOM; model registry; policy registry; runtime configuration; audit records; compliance records.

Strictness by Risk Class.

| Risk Class | Consistency-check requirement |
| --- | --- |
| HIGH / CRITICAL | SHALL be performed at a defined cadence (per applicable Compliance Profile) |
| MEDIUM | SHALL be performed at a defined cadence. A reduction to SHOULD is permitted only as a documented exception. |
| LOW | SHOULD be performed at a defined cadence |

A MEDIUM-class reduction from SHALL to SHOULD SHALL require a documented risk assessment and rationale, identification of scope and any compensating controls, approval by the accountable governance authority, and a specified review date. The exception SHALL be reviewed by that date and earlier if a material change affects the assessed risk. This exception mechanism SHALL NOT be used to reduce HIGH / CRITICAL requirements.

For HIGH / CRITICAL systems, this is consistent with the independence/verification strictness pattern already established across the corpus (CAIC-A10 §25, CAIC-A25 §13.1, CAIC-A39 §10).

### 43.2. Material Inconsistency Handling
Material inconsistencies SHALL generate governance review or remediation.

## 44. Knowledge Drift
Governance knowledge MAY become stale because of: regulatory changes; architecture changes; model changes; policy changes; incidents; organizational changes.

Material stale knowledge SHALL be identified and reviewed.

### 44.1. Relationship to the General Staleness Pattern
Knowledge Drift is the documentation-domain instance of the general Staleness pattern already established for:

- Risk Classification (CAIC-A7 §22, STALE state);
- Evidence Freshness (per CAIC-A9, CAIC-A15, CAIC-A20);
- Model Behavior Drift (CAIC-A21 §11);
- Silent Capability Drift (CAIC-A2 §26).

This section does not independently define drift detection; it applies the existing staleness-detection principle to governance knowledge specifically.

Consequence. Material stale knowledge SHALL trigger the same reassessment-required consequence as other Staleness instances (per CAIC-A7 §22 STALE → UNDER_REASSESSMENT).

## 45. Governance Feedback
Lessons from: incidents; audits; testing; regulatory changes; operational failures; model behavior; security events — SHALL feed back into relevant governance documentation.

This creates:

```text
Operational Evidence
        ↓
Analysis
        ↓
Governance Update
        ↓
Approval
        ↓
Controlled Publication
        ↓
Operational Use
```

## 46. Publication Control
Only approved documentation SHALL be treated as authoritative governance documentation.

Drafts, comments, AI-generated proposals, and obsolete versions SHALL be clearly distinguished from active requirements.

## 47. Document Integrity and Attribution
Material documents SHALL be attributable to their: author; approver; owner; version; effective period.

Where appropriate, digital signatures or equivalent integrity mechanisms SHALL be used per CAIC-A25 with §13.1 strictness escalation.

## 48. Core Invariants
| # | Invariant |
| --- | --- |
| 1 | Purpose |
| 2 | Scope |
| 3 | Architectural Role |
| 4 | Fundamental Principles |
| 5 | Authoritative Governance Record |
| 6 | Documentation Classes |
| 7 | Governance Documentation |
| 8 | Architecture Documentation |
| 9 | AI System Record |
| 10 | Documentation Ownership |
| 11 | Documentation Lifecycle |
| 12 | Version Control |
| 13 | Effective Version |
| 14 | Change Control |
| 15 | Configuration and Documentation Consistency |
| 16 | Knowledge Management |
| 17 | Knowledge Sources |
| 18 | Knowledge Provenance |
| 19 | AI-Generated Documentation |
| 20 | AI-Generated Knowledge |
| 21 | Evidence Relationship |
| 22 | Evidence References |
| 23 | Audit Relationship |
| 24 | Decision Records |

## 49. Prohibited Documentation Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| Using undocumented governance decisions as authoritative | PROHIBITED |
| Silently overwriting historical governance records | PROHIBITED |
| Treating AI-generated text as automatically approved policy | PROHIBITED |
| Treating documentation as proof of operational effectiveness without evidence | PROHIBITED |
| Maintaining obsolete documentation as if it were current | PROHIBITED |
| Removing historical versions required for reconstruction | PROHIBITED |
| Allowing unauthorized modification of authoritative records | PROHIBITED |
| Mixing tenant governance records without authorization | PROHIBITED |
| Ignoring sovereignty requirements for documentation repositories | PROHIBITED |
| Storing secrets in governance documentation without appropriate protection | PROHIBITED |
| Allowing repository failure to create unrestricted AI authority | PROHIBITED |
| Allowing an AI system to independently establish governance authority through generated documentation | PROHIBITED |
| Claiming regulatory or certification status solely from documentation | PROHIBITED |
| Allowing undocumented material changes to remain operational indefinitely | PROHIBITED |
| Restating Exception Object schema instead of referencing CAIC-A3 §43.2 (§26.1) | PROHIBITED |
| Independent Repository Failure outcome mapping that conflicts with CAIC-A16 §26.1 (§41.1) | PROHIBITED |
| Independent drift detection instead of the general Staleness pattern (§44.1) | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 (§38) | PROHIBITED |
| Treating documentation consistency as SHOULD for HIGH / CRITICAL systems (§43.1) | PROHIBITED |

## 50. Validation Requirements
CAIC-A38 SHALL be validated through CAIC-A4.

CAIC-A4 SHALL validate:

- documentation completeness;
- version correctness;
- traceability;
- repository integrity;
- consistency;
- evidence references;
- lifecycle controls;
- governance reconstruction;
- authoritative-record identification (§5, §5.1);
- Exception Records conform to CAIC-A3 §43.2 (§26.1);
- Repository Failure handling consistent with CAIC-A16 §26.1 (§41.1);
- Documentation Consistency Checks SHALL for HIGH / CRITICAL (§43.1);
- Knowledge Drift triggers reassessment per Staleness pattern (§44.1);
- AI-Generated Documentation ≠ authority (§19.1);
- Documentation Lifecycle state transitions (§11).

CAIC-A38 documentation SHALL provide sufficient information for applicable assurance activities.

## 51. Minimum Conformance
An implementation claiming CAIC-A38 conformance SHALL provide: authoritative governance records (§5); document ownership (§10); lifecycle management (§11); version control (§12); effective-version identification (§13); access control (§35); integrity protection (§39); retention (§32–§34); archival (§34); evidence references (§22); decision records (§24); approval records (§25); exception records conforming to CAIC-A3 §43.2 (§26); compliance records (§28); regulatory records (§27); incident records (§30); recovery records where applicable (§31); tenant protection (§37); sovereignty protection where applicable (§38); governance knowledge management (§16); consistency review per §43.1; auditability; canonical outcome mapping per §41.1.

