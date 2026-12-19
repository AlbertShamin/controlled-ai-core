# CAIC-A10 — Immutable Audit Architecture

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory requirements for the architecture, creation, protection, storage, access, correlation, and verification of audit evidence for AI systems within the scope of this standard.
Audit Architecture SHALL ensure:
- complete traceability of applicable controlled operations;
- provability of CAIC control application;
- reconstruction of the controlled request or execution lifecycle;
- recording of control decisions;
- attribution of AI, human, and technical component actions;
- recording of state changes before and after critical operations;
- detection of unauthorized modification or deletion of audit evidence;
- preservation of historical event sequence;
- provision of evidence for compliance, investigations, and governance;
- support for independent verification of evidence integrity;
- protection of audit data in accordance with applicable data protection and sovereignty requirements.
CAIC-A10 defines audit architecture and evidence lifecycle.
CAIC-A10 does not define:
- policy logic;
- risk classification;
- runtime authorization;
- threat detection;
- reasoning methodology;
- specific SIEM platform;
- specific storage technology.

## 2. Scope

CAIC-A10 applies to events related to:
- AI execution;
- model invocation;
- agent execution;
- orchestration;
- policy evaluation;
- authorization;
- autonomy enforcement;
- human approval;
- human rejection;
- human override;
- escalation;
- tool invocation;
- MCP operations;
- RAG retrieval;
- data classification;
- security controls;
- network control decisions;
- isolation events;
- Kill Switch;
- monitoring events;
- incident response;
- lifecycle changes;
- model changes;
- configuration changes;
- identity and privilege changes;
- supply-chain events;
- compliance events;
- sovereignty-relevant events.
For a specific capability, additional audit requirements of the corresponding CAIC protocol apply.

## 3. Architectural Role

CAIC-A10 is the CAIC audit and evidence layer.
The logical relationship is:
```text
CAIC-A20 (Runtime Observability / Traces) ──┐
                                             ├──> CAIC-A10 (Immutable Audit Evidence)
CAIC-A21 (Runtime Behavior Monitoring) ─────┘                 │
                                                               ├──> CAIC-A5 (Compliance Assessment)
CAIC-A25 (Evidence & Cryptographic Integrity) ────────────────┘
             (cross-cutting integrity and verification)
                                                               │
                                                               └──> Governance / Incident / Certification
```
CAIC-A10 provides immutable audit records.
CAIC-A20 provides runtime traces and observability.
CAIC-A21 provides security detection events.
CAIC-A25 provides cryptographic evidence integrity.
CAIC-A5 uses audit evidence for compliance.
CAIC-A10 does not replace CAIC-A20, CAIC-A21, or CAIC-A5.

## 4. Fundamental Principles

The following principles SHALL apply:
1. Auditability — Every AI system within the scope of this standard must maintain auditable records.
2. Traceability — Security-relevant events must be traceable to their source.
3. Integrity Protection — Evidence must be protected against unauthorized modification.
4. Retention — Evidence must be retained according to applicable requirements.
5. Attribution — Every material audit event must be attributable to an actor.
6. Correlation — Related events must be correlated through common identifiers.
7. Completeness — All required events must be captured.
8. Confidentiality — Audit data must be protected from unauthorized disclosure.
9. Sovereignty — Audit evidence must remain within applicable sovereign boundaries.
10. Fail-Secure — Audit failure must not result in unrestricted execution.
11. No Bypass — Audit mechanisms must not be bypassable.
12. Immutable History — Historical records must remain unalterable.

## 5. End-to-End Identification

Every controlled execution path SHALL have a unique:
trace_id
A `trace_id` SHALL identify a traceable event or processing chain.

For every controlled execution path, `trace_id` SHALL identify the corresponding execution trace and SHALL be preserved across applicable processing components.

Where an auditable event occurs outside a controlled execution path, `trace_id` SHALL identify the corresponding detection, observation, recording, or other applicable event-processing chain. Such `trace_id` SHALL be preserved across the components participating in that chain.

The presence of a `trace_id` SHALL NOT, by itself, imply that a controlled execution occurred or that an `execution_id` exists.

An `execution_id` SHALL identify only an actual controlled execution under CAIC-A23. An `execution_id` MUST NOT be fabricated, inferred, or assigned solely to satisfy audit correlation requirements.
Every controlled execution SHALL also be linked to its canonical execution_id under CAIC-A23 §5. Where a workload identity participates, the applicable workload_id and workload identity context SHALL be preserved under CAIC-A24. Where an AI agent is the immediate actor, its agent_id SHALL be preserved; it SHALL NOT be fabricated where no AI agent is the immediate actor. Tenant-scoped records SHALL preserve tenant_id under CAIC-A29. These identifiers SHALL remain attributable to the same event and execution; none SHALL be used as a substitute for another.
The minimum correlation chain is:
```text
Request
   ↓
Policy Evaluation
   ↓
Risk / Autonomy
   ↓
Intent / Authorization
   ↓
Agent / Orchestrator
   ↓
Tool / MCP / RAG
   ↓
Model
   ↓
Runtime Enforcement
   ↓
Post-Control
   ↓
Response / External Action
   ↓
Audit Finalization
```
Child operations MAY use additional identifiers:
- agent_id
- tool_call_id
- mcp_server_id
- decision_trace_id
- escalation_id
- execution_id
- incident_id
- change_id
Each such identifier SHALL preserve the relationship with the corresponding trace_id.

## 6. Mandatory Audit Record

Each applicable Audit Record SHALL contain at minimum:

| Field | Requirement |
| --- | --- |
| event_id | MUST |
| trace_id | MUST |
| execution_id | MUST for execution-related records; MUST be absent where no corresponding controlled execution exists |
| workload_id | MUST when a workload identity participates |
| agent_id | MUST when an AI agent is the immediate actor; absent otherwise |
| tenant_id | MUST for tenant-scoped records |
| timestamp | MUST |
| event_type | MUST |
| system_id | MUST |
| actor/component | MUST |
| resolved_domain | MUST, if applicable |
| execution_decision | MUST, if applicable |
| enforcement_reason | MUST, if applicable |
| policy_ids / policy references | MUST, if policy was applied |
| system_version | MUST |
| integrity_reference | MUST |
| retention_class | MUST |
| event_outcome | MUST where the event represents an action, operation, or control enforcement with an assessable outcome |
| event_result | MUST where an event-specific actual result is necessary to establish what occurred |
| previous_status | MUST where the event records a lifecycle or status transition |
| resulting_status | MUST where the event records a lifecycle or status transition |
For Security Observation Audit Records, the following attribution semantics SHALL apply:

- `actor/component` SHALL identify the actor or component that generated, detected, reported, or recorded the event. Where the originating activity was performed by a different or unknown actor, the detecting, reporting, or recording component SHALL NOT be represented as that originating actor.
- `attribution_status` SHALL be recorded as `CONFIRMED`, `PARTIAL`, `UNKNOWN`, or `UNVERIFIED`, using the definitions in CAIC-A21 §58.
- `originating_source` or an equivalent source reference SHALL be recorded where known and supported by evidence. Where it is unknown, the source value MAY be omitted; the attribution status and reporting/detecting component SHALL remain recorded.
- An unknown or unverified originating actor or source SHALL NOT be fabricated, inferred, or assigned solely to satisfy audit-field requirements. This SHALL NOT prevent recording or referral of an otherwise qualifying Security Observation.

These fields preserve provenance and uncertainty; they SHALL NOT establish the technical identity of an attacker or the existence of a confirmed threat.
For execution-related events, the following SHALL also be recorded where applicable:
- allowed_autonomy_level
- autonomy_ceiling
- pre_execution_assessed_autonomy_level and its attributable assessment reference, where authorization is evaluated
- effective_autonomy_level
- requested_action
- human_involved
- human_actor_id
- override_applied
- config_transaction_id
- decision_trace_id
For records concerning deferred obligations, the Audit Record SHALL additionally include, where applicable, the obligation identifier/reference, originating `decision_id`, linked workflow/task record reference, obligation status or transition, responsible actor, and fulfillment evidence reference. These attributes SHALL preserve the correlation to the same `execution_id` and `trace_id`; they do not prescribe a separate canonical Obligation Object schema.
For records concerning an Exception Object lifecycle event, the Audit Record SHALL additionally include:
- `exception_id` identifying the Exception Object;
- `previous_status` for a status transition;
- `resulting_status` identifying the status resulting from the event;
- the attributable actor or authority responsible for the event;
- the applicable basis, decision, or evidence reference, where relevant;
- `predecessor_exception_id`, where the Exception Object identifies a predecessor.

The event timestamp SHALL use the mandatory `timestamp` field. Exception lifecycle events SHALL be correlatable to the same `exception_id`; where they arise within a controlled execution or governance workflow, the applicable `trace_id`, `execution_id`, and `tenant_id` SHALL also be preserved. These audit records SHALL evidence lifecycle events and SHALL NOT replace the Exception Object as the authoritative current lifecycle record.

`event_outcome` SHALL represent the actual outcome of the event from the perspective of the component responsible for performing or recording the corresponding action or control.

Where applicable, `event_outcome` SHALL distinguish:

- `SUCCESS` — the intended action or control outcome was achieved;
- `FAILURE` — the intended action or control outcome was not achieved;
- `UNKNOWN` — the outcome is applicable but cannot be reliably established.

`UNKNOWN` SHALL NOT be used where an outcome is logically inapplicable. An unavailable, pending, or unverifiable outcome SHALL NOT be represented as `SUCCESS`.

The event outcome SHALL NOT be inferred solely from `event_type`, `execution_decision`, or the requested action. In particular, a `DENY` or `BLOCK` decision does not, by itself, establish whether the corresponding enforcement succeeded.

`event_result` SHALL preserve the actual event-specific result and any information necessary to distinguish successful, unsuccessful, partial, pending, terminated, or otherwise material outcomes. The applicable authoritative protocol SHALL define the meaning and permitted values of protocol-specific results.

Where an event records a lifecycle or status transition, `previous_status` and `resulting_status` SHALL identify the actual transition. These fields SHALL evidence the transition and SHALL NOT replace or redefine the authoritative current lifecycle record or state model.

CAIC-A10 establishes audit recording requirements only. It SHALL NOT redefine result semantics, status values, or lifecycle transitions owned by another CAIC protocol.

The minimum structure SHALL be extended when the corresponding capability or control is present.

### 6.1 Authoritative Evidence Reference Linkage

For execution-related Audit Records, the audit architecture SHALL preserve a resolvable reference to the corresponding authoritative Execution Object defined by CAIC-A23. The reference SHALL be established through the applicable `execution_id` and SHALL identify the specific Execution Object associated with the recorded execution.

Where an Audit Record concerns a Runtime Authorization Decision that has already been issued, the audit architecture SHALL preserve a resolvable reference to the specific authoritative Runtime Authorization Decision defined by CAIC-A16 §27. The reference SHALL identify that decision through its `authorization_decision_id`, directly or through the authoritative Execution Object reference required by CAIC-A23 §51.

The Policy Decision Object identified by `decision_id` and the Runtime Authorization Decision identified by `authorization_decision_id` are distinct authoritative records. A reference to a Policy Decision Object, including `policy_decision_ref`, SHALL NOT substitute for a reference to the Runtime Authorization Decision, including `authorization_decision_ref`.

Through the applicable authoritative records and their references, the evidence SHALL permit an auditor to determine, as applicable to the execution:

- the exact Execution Context evaluated for authorization;
- the Policy Objects applied or evaluated and their respective versions;
- the applicable Policy Set and version;
- the Policy Configuration Binding;
- the Runtime Authorization Decision and its authorization basis;
- the Allowed Autonomy, Autonomy Ceiling, and Pre-Execution Assessed Autonomy;
- the applicable Autonomy Map version;
- the applicable Risk Class; and
- the applicable approval evidence.

This requirement establishes evidence linkage and verifiability only. It SHALL NOT create, duplicate, or redefine the schemas, field semantics, or lifecycle models owned by CAIC-A16, CAIC-A23, CAIC-A2, or other authoritative protocols.

A reference is **resolvable** when an auditor, using the Audit Record and access to the authoritative records under applicable access controls, can deterministically identify the specific referenced authoritative record and establish its reference identity and integrity without relying on the component that generated the Audit Record. The auditor SHALL be able to retrieve the referenced record and its relevant content. Where applicable access controls legitimately prevent retrieval, the auditor SHALL be able to determine that retrieval is denied, establish the applicable access-control basis for that denial, and record that determination. Such denial SHALL NOT be treated as proof that the referenced content was independently verified.

Reference identity, integrity, and resolution status SHALL remain verifiable throughout the applicable retention period. Where a referenced record is lost, corrupted, or otherwise ceases to be resolvable, the resulting evidence-chain incompleteness SHALL be recorded through the applicable incomplete-evidence mechanism. This requirement SHALL NOT create a separate or competing incompleteness marker or override applicable retention, preservation, access-control, or sovereignty requirements.

Where independent verification of the evidence is required by CAIC-A25, the reference chain SHALL be verifiable by the same independent party. This requirement extends independent verification to the evidence references; it does not independently establish or expand the circumstances in which independent verification is mandatory under CAIC-A25.

The requirements in this subsection apply to execution-related Audit Records and to references to Runtime Authorization Decisions where such decisions already exist. They SHALL NOT require an event occurring before authorization to reference a Runtime Authorization Decision that has not yet been issued. The mandatory event-to-reference applicability rules for individual event types remain subject to the event taxonomy and linkage requirements established through the applicable CAIC-A10 provisions.

## 7. Mandatory Event Categories

Audit Architecture SHALL support at least the following audit coverage categories.

The event labels listed below identify the minimum audit coverage expected for each category. They SHALL NOT, by themselves, establish a canonical event identifier where such an identifier is defined by another authoritative CAIC protocol.

### 7.1 Governance

- policy_created
- policy_changed
- policy_approved
- policy_revoked
- governance_change
- exception_created
- exception_approved
- exception_revoked
- exception_status_changed

### 7.2 Identity

- identity_created
- identity_authenticated
- identity_denied
- privilege_changed
- privilege_revoked
- service_identity_change
- agent_identity_event

### 7.3 Execution

- execution_requested
- execution_validated
- execution_authorized
- execution_denied
- execution_started
- execution_completed
- execution_terminated
- execution_failed

### 7.4 Control Enforcement

- policy_decision
- autonomy_decision
- runtime_block
- runtime_allow
- runtime_escalation
- boundary_violation
- control_failure

### 7.5 Human Oversight

- human_approval
- human_rejection
- human_escalation
- human_override
- human_interrupt
- operator_readiness_result

### 7.6 Agent / Orchestration

- agent_execution
- agent_handoff
- delegation
- orchestration_decision
- privilege_boundary_violation
- unauthorized_agent_action

### 7.7 Tool / MCP

- tool_invocation
- tool_authorization
- tool_denial
- mcp_connection
- mcp_authorization
- mcp_denial
- mcp_security_event

### 7.8 RAG / Data

- rag_retrieval
- rag_authorization
- rag_block
- data_classification
- data_masking
- provenance_failure
- retrieval_integrity_failure

### 7.9 Security

- threat_detected
- anomaly_detected
- security_control_failure
- credential_compromise
- unauthorized_access
- integrity_failure

### 7.10 Emergency

- kill_switch_activated
- kill_switch_completed
- kill_switch_failed
- emergency_override
- emergency_rotation
- emergency_state_change

### 7.11 Lifecycle

- model_registered
- model_changed
- model_deployed
- model_withdrawn
- capability_changed
- configuration_changed
- reassessment_required
- reassessment_completed

### 7.12 Deferred Obligations

For deferred obligations imposed by a Policy Decision, Audit Architecture SHALL support events recording, as applicable:

- obligation_created
- obligation_status_changed
- obligation_fulfillment_submitted
- obligation_fulfilled
- obligation_rejected
- obligation_overdue
- obligation_failed

The obligation events listed in this subsection SHALL apply to Deferred Obligation Records of both types, `Approval` and `Human_Review`. The `obligation_status_changed` event SHALL apply to status transitions of both obligation types. The `obligation_fulfilled` event SHALL be generated only when the applicable type-specific fulfillment criteria under CAIC-A3 §21 have been met, the required evidence has been recorded, and the authoritative Deferred Obligation Record has validly transitioned to `FULFILLED` through a permitted status transition; for `Human_Review`, this includes the completed review outcome, reviewing party's identity and authority, evidence reviewed, and actual completion time.

Where the submission occurs after the obligation has transitioned to `OVERDUE` or `FAILED`, the `obligation_fulfillment_submitted` event SHALL explicitly record the late-submission status and the applicable obligation status at the time of submission. A late submission SHALL NOT be represented as a timely fulfillment submission or generate the `obligation_fulfilled` event.

The `obligation_overdue` event SHALL be generated only when the authoritative Deferred Obligation Record transitions from `OUTSTANDING` to `OVERDUE` in accordance with CAIC-A3 §21. An obligation already in `FAILED` or `SUPERSEDED` status at deadline expiry SHALL NOT generate the `obligation_overdue` event.

Each material obligation event SHALL be attributable and correlatable to the obligation identifier, originating `decision_id`, associated `execution_id`, and relevant `trace_id`. The record SHALL identify the event time, actor or responsible component, resulting status, and evidence reference where applicable. Status transitions and fulfillment evidence SHALL be auditable as an event history; audit events SHALL NOT themselves be treated as the authoritative current workflow status or as proof that runtime enforcement occurred.

### 7.13 Event Identifier and Semantic Authority

Each Audit Record SHALL distinguish:

- `event_id`: a unique identifier of an individual event occurrence;
- `event_type`: the stable identifier of the event class represented by that occurrence.

Where an event is generated by another authoritative CAIC protocol and subsequently recorded by CAIC-A10, the originating event occurrence identifier SHALL be preserved as the `event_id` of the corresponding Audit Record.

CAIC-A10 SHALL NOT assign a different `event_id` to the same originating event occurrence solely because the event is recorded, transmitted, or correlated by another component.

Where an originating event has no event occurrence identifier, CAIC-A10 SHALL assign a unique `event_id` when creating the Audit Record.

The `event_id` recorded by CAIC-A10 SHALL serve as the canonical audit reference for that recorded event occurrence. Components receiving or processing the event SHALL reference this identifier rather than independently constructing a replacement identifier.

These requirements SHALL NOT alter the authoritative event-generation conditions or event semantics defined by the originating protocol.

`event_id` SHALL NOT be used as a substitute for `event_type`, and `event_type` SHALL NOT be used as a unique identifier of an individual event occurrence.

Where another CAIC protocol defines an authoritative event identifier for an event class, that identifier SHALL be used as the `event_type`. The event semantics and generation conditions established by that protocol SHALL remain authoritative.

The event labels listed in §§7.1–7.12 SHALL serve as audit coverage labels. They SHALL be used as canonical `event_type` identifiers only where no other authoritative CAIC provision defines the identifier for the corresponding event class and the label is applicable to that event.

Event identifiers SHALL be treated as exact, case-sensitive identifiers. Implementations SHALL NOT infer equivalence, aliases, or semantic identity from differences in capitalization, spelling, or naming conventions.

An alias or mapping between event identifiers SHALL be valid only where an authoritative CAIC provision explicitly defines that mapping and preserves any applicable distinctions between event semantics and generation conditions.

Inclusion of an event label or identifier in an audit coverage category or registry SHALL NOT alter the event-generation threshold, conditions, or mandatory level established by the protocol defining that event class.

CAIC-A10 owns Audit Record requirements, event correlation, evidence preservation, and audit verification. It SHALL NOT redefine event-generation conditions or lifecycle semantics owned by another CAIC protocol.

### 7.14 Deferred Admission Suspension Events

Audit Architecture SHALL support the following event types for Deferred Admission Suspension under CAIC-A3 §21.3:

- `deferred_admission_suspended`
- `deferred_admission_scope_changed`
- `deferred_admission_resumed`

`deferred_admission_suspended` SHALL be generated when a suspension is activated.

`deferred_admission_scope_changed` SHALL be generated whenever the affected scope of an active suspension is materially changed.

`deferred_admission_resumed` SHALL be generated only after a valid CAIC-A38 §24 `RESUME` decision has been authorized and the corresponding scope has actually been released for Deferred Admission.

Each event SHALL identify, at minimum: `event_id`, `event_type`, `suspension_id`, the corresponding CAIC-A38 `decision_id`, applicable `affected_scope`, trigger or decision basis, event time, responsible actor or component, applicable authority where required, attributable evidence references, and previous and resulting suspension scope or condition where applicable.

For a resumption event, the record SHALL additionally identify the authorizing governance authority, exact `resumption_scope`, and restoration evidence. Where the corresponding CAIC-A38 §24 decision record contains a `supersedes_decision_id`, the audit record SHALL preserve a resolvable reference to that supersession relationship.

These events SHALL be attributable, integrity-protected, and correlatable to the applicable system, tenant, trace, and governance decision context.

The events SHALL evidence activation, scope change, or resumption. They SHALL NOT themselves constitute the authoritative current suspension state or proof that CAIC-A16 successfully enforced or released the corresponding admission restriction.

CAIC-A38 §24 remains the authoritative source of the governance decision records. CAIC-A16 remains responsible for runtime enforcement. CAIC-A10 SHALL preserve the corresponding audit history without creating a separate suspension status system.

## 8. Extended Audit Evidence

For AI systems with corresponding capabilities, Audit Evidence SHALL include:
Tool-enabled systems:
- tool invocation
- authorization decision
- requester/agent
- tool/server identifier
- `event_result` preserving the actual tool execution result;
- `event_outcome`, where the result is assessable;
- associated `trace_id`.
Agentic systems:
- agent_id
- execution events
- delegation
- handoffs
- orchestration events
- execution context
Decision traces:
For systems where CAIC-A20 requires decision trace:
decision_trace_id
SHALL link the Audit Record with the corresponding trace evidence.
CAIC-A20 stores decision/agent trace; CAIC-A10 stores the normative Audit Record and reference to the corresponding trace evidence. This separation prevents mixing audit architecture and observability.
Security Events:

When applicable, Audit Evidence SHALL include:
- the applicable threat or attack-path reference identified under CAIC-A1 §5.1;
- the detection event;
- the relevant control decision;
- the response or resulting action;
- the corresponding evidence reference.

Security events SHALL be correlatable with the corresponding CAIC-A21 monitoring and detection records and applicable CAIC-A4 validation evidence.

## 9. Audit Finalization

Every controlled execution path SHALL complete with Audit Finalization.

At minimum, it must be possible to establish:
- what occurred;
- who/what initiated it;
- what decision was made;
- which policy was applied;
- which restrictions were in effect;
- what actually occurred, as established by the applicable `event_result` and, where assessable, `event_outcome`;
- how the operation ended, including any applicable lifecycle or status transition.

If execution terminated abnormally, the corresponding failure event SHALL be preserved.

Audit Finalization SHALL NOT be considered successfully complete solely because Audit Records have been generated, submitted, or placed in a processing queue.

Successful Audit Finalization SHALL require that:
1. all mandatory Audit Records for the applicable execution or event scope have been generated;
2. the records and their required evidence references have been durably preserved;
3. the integrity of the preserved records and applicable references can be verified in accordance with CAIC-A25;
4. the required event correlation and authoritative evidence references remain resolvable under this protocol.

Where mandatory evidence remains pending, unavailable, or unverifiable, the affected audit scope SHALL NOT be represented as successfully finalized or complete.

Where the missing or unavailable evidence cannot be recovered, the system SHALL preserve an attributable record of the resulting evidence gap, including its known scope and reason. The affected audit scope MAY be closed only as incomplete, without representing the missing evidence as present or verified.

Finalized evidence and its integrity references SHALL remain verifiable in accordance with CAIC-A25.

Audit continuity, failure handling, and recovery requirements are further specified in §21. Emergency-stop priority and emergency incomplete-finalization handling are specified in §22 and CAIC-A6 §9.

## 10. Immutable Audit

After an Audit Record is written, its historical content SHALL NOT be modified in a way that:
- conceals the event;
- changes the fact of the event;
- changes the actor;
- changes the decision;
- changes the timestamp;
- changes the enforcement result;
- changes the recorded `event_outcome` or `event_result`;
- changes a recorded `previous_status` or `resulting_status`;
- conceals a violation.
A corrective record MAY be created, but SHALL NOT silently modify the original record.
Architecture MAY use:
- append-only storage
- WORM
- immutable storage
- hash chain
- cryptographic hashes
- digital signatures
- other equivalent mechanisms
The standard defines the required result, not a single implementation technology.
The evidence-integrity proof, verification, and cryptographic binding mechanisms SHALL follow CAIC-A25, which is the canonical protocol for these mechanisms.

## 11. Cryptographic Integrity

Audit Architecture SHALL ensure the ability to detect:
- modification
- deletion
- substitution
- sequence violation
- evidence corruption
Where cryptographic integrity is used, the implementation SHALL provide a verifiable link between evidence and its integrity metadata.
For critical decisions, MAY be applied:
- digital signatures
- trusted timestamps
- hash chains
- signed evidence manifests
- cryptographic anchors
Cryptographic implementation SHALL comply with CAIC-A25.
CAIC-A10 establishes the audit-evidence integrity requirements; CAIC-A25 defines the canonical cryptographic protection, proof, and verification mechanisms.

## 12. Cryptographic Override Attribution

For HIGH/CRITICAL systems and applicable L3/L4 execution paths, an Override SHALL have verifiable attribution.
The Audit Record SHALL contain, where applicable:
- override_id
- human_actor_id
- authorization_reference
- pre_override_state
- post_override_state
- override_reason
- timestamp
- signature_reference
For applicable cryptographic override controls, a reference to the cryptographic signature SHALL be preserved in Audit Evidence.
Override without required audit attribution is NON-COMPLIANCE.

## 13. Protection Against Deletion

Mandatory Audit Records SHALL NOT be deleted before the applicable retention period expires.
Archiving is permitted provided that the following are preserved:
- integrity
- provenance
- correlation
- accessibility
- retention status
Deletion of the primary record SHALL NOT occur solely because evidence was moved to an archive.

## 14. Retention

The minimum retention period for Audit Evidence is determined by Risk Class:

| Risk Class | Minimum Retention |
| --- | --- |
| LOW | 12 months |
| MEDIUM | 24 months |
| HIGH | 36 months |
| CRITICAL | 60 months |
If legislation, regulation, contractual requirement, or applicable CAIC profile establishes a longer period, the longer period applies.

The retention periods specified in this section SHALL apply to all Audit Evidence, including evidence created before publication of this requirement. For historical evidence, the applicable Risk Class SHALL be determined from the historical Risk Classification Record and supporting evidence in accordance with CAIC-A7.

Where the applicable historical Risk Class cannot be reliably established from the available Risk Classification Records and supporting evidence, the longest minimum retention period specified in this section SHALL apply until the historical Risk Class is reliably established. The absence of historical records SHALL NOT justify a shorter retention period.

Additional requirements for specific types of evidence MAY be imposed by other protocols.
For example, decision traces are also governed by CAIC-A20.

Disposition SHALL be suspended for Audit Evidence subject to an active incident, investigation, legal hold, regulatory hold, or other formally authorized preservation hold. The applicable retention period SHALL continue to be calculated in accordance with §14.1 and SHALL NOT be suspended, restarted, reset, or extended solely because the evidence is subject to such a hold.

Such evidence SHALL NOT be deleted or made unavailable while the applicable preservation condition or hold remains active, even if the applicable retention period expires.

Release of a formal preservation hold SHALL be documented and authorized by the competent authority. Disposition MAY occur only after all applicable holds have been formally released, all applicable retention periods have expired, and no other applicable requirement prohibits disposition. Both the hold-release and retention-expiration conditions SHALL have been met; disposition MAY occur only at or after the latest of all applicable hold-release and retention-expiration dates, subject always to any other applicable prohibition on disposition.

This requirement aligns with CAIC-A20 §24 and CAIC-A35 §21.

### 14.1 Retention Commencement and Expiration

For an Audit Record documenting a specific event or action, the retention period SHALL commence from the actual event occurrence time, as established by the applicable reliable event timestamp, and SHALL NOT commence from the later creation, registration, ingestion, archival, or preservation time of the Audit Record.

Where the event occurrence time cannot be reliably established, the retention period SHALL commence no earlier than the first reliable authoritative preservation or registration of the evidence. Such uncertainty SHALL NOT justify a shorter applicable retention period.

For an authoritative Evidence Object that does not document a single event occurrence, the retention period SHALL commence from the date on which that Evidence Object is formally created or issued as authoritative evidence.

Where a single Audit Record or indivisible Evidence Object covers multiple events or evidence items subject to different retention periods, it SHALL be retained until the latest expiration date among all applicable retention periods. Evidence MAY be separated only where its identity, integrity, provenance, correlation, and required evidentiary relationships remain preserved.

Correction, amendment, supersession, or recovery of an Audit Record SHALL NOT reset or shorten the retention period applicable to the original evidence. Any correction SHALL preserve the historical record and be separately attributable. Where a correction establishes a longer applicable retention requirement, the retention period SHALL be extended accordingly.

Archiving, migration, export, replication, re-indexing, re-upload, restoration from backup, or cryptographic migration SHALL NOT reset, shorten, or otherwise alter the applicable retention commencement date or expiration date.

Where multiple retention requirements apply, the latest applicable expiration date SHALL govern. Where an applicable preservation hold remains active, deletion SHALL remain prohibited until all such holds have been formally released and all applicable retention periods have expired.

Retention periods expressed in months SHALL be calculated as calendar months from the applicable commencement date. If the target month does not contain the corresponding calendar day, the expiration date SHALL be the last calendar day of that month.

### 14.2 Preservation Holds Lifecycle and Evidence Governance

A preservation hold SHALL be established only by a competent authority under the applicable governance, incident, investigation, legal, regulatory, or other formally authorized process. This section does not establish or designate any such authority and SHALL NOT alter the authority or responsibilities assigned by other applicable CAIC protocols.

Each preservation hold SHALL have a documented basis and a sufficiently specific scope to identify the Audit Evidence governed by the hold, together with an accountable owner. The hold record SHALL identify, as applicable:

- the competent authority establishing the hold;
- the documented basis and purpose of the hold;
- the evidence scope and the criteria used to determine which evidence is governed by it;
- the effective date and time of establishment;
- the accountable owner;
- the applicable review arrangements and next review date, where established;
- the current status of the hold;
- any documented changes to its scope, basis, ownership, or status; and
- the authority, date, and time of any formal release.

A preservation hold SHALL NOT be maintained solely for precautionary or speculative purposes without a documented continuing basis and defined scope.

The accountable owner SHALL ensure that the hold remains supported by its documented basis and that required reviews are performed. Review intervals and review procedures SHALL be determined by the applicable organization or governance profile. This protocol does not establish a universal review interval.

A missed or overdue review SHALL be recorded and visibly identified as overdue. It SHALL NOT cause the hold to expire, be released, or cease to restrict disposition. Where CAIC-A11 assigns the relevant oversight responsibility, the AISO SHALL be informed of overdue or unresolved hold reviews in accordance with that protocol.

A review SHALL NOT constitute a release. A hold SHALL remain active until it is formally released by the competent authority. Closure of an incident, investigation, or other related process SHALL NOT, by itself, release a preservation hold.

Each preservation hold SHALL be managed independently. The release, expiration, or closure of one hold SHALL NOT release or otherwise affect another hold that governs the same or related evidence.

Where multiple holds apply to the same evidence, all applicable holds SHALL be formally released before disposition may proceed. Where their requirements, scopes, or release conditions conflict or cannot be reconciled, the matter SHALL be referred to the competent authorities responsible for the conflicting requirements. Until the conflict is resolved, disposition SHALL NOT proceed. This procedural deferral does not establish a substantive priority among the conflicting requirements and does not authorize this protocol to adjudicate the conflict.

A preservation hold SHALL suspend disposition, not the calculation of the applicable retention period. Retention periods SHALL continue to be calculated in accordance with §14.1. The duration of a hold SHALL NOT, solely by reason of the hold, be added to or otherwise extend an applicable retention period. A hold established after the applicable retention period has expired SHALL nevertheless prohibit disposition for as long as that hold remains active.

The scope of a preservation hold SHALL be defined through sufficiently specific and documented criteria at the time the hold is established. Evidence created or received after establishment of the hold SHALL be included where it meets those criteria. The organization SHALL evaluate such evidence when the relevant record is created or received, or through periodic reconciliation using a documented process. The applicable reconciliation cadence SHALL be determined by the organization or governance profile. The method and results of scope evaluation SHALL be documented sufficiently to make the inclusion of evidence verifiable.

A preservation hold record SHALL constitute a specialized form of Audit Evidence. It SHALL retain the hold-specific information required by this section and SHALL remain distinguishable from an Audit Record governed by §6. Where a hold-related event is recorded as an Audit Record, the applicable requirements of §6 SHALL apply.

Preservation hold records SHALL be retained until the latest of the following dates:

(a) the expiration of the retention period applicable to the hold record itself;

(b) the latest expiration date among the applicable retention periods governing the evidence subject to that hold; or

(c) the date on which all such governed evidence has been lawfully disposed of.

Transfer of accountability for a preservation hold SHALL be documented and SHALL identify the incoming accountable owner and the effective date of the transfer. Transfer of accountability SHALL NOT constitute release of the hold or alter its scope, documented basis, or effective date.

Where evidence governed by a preservation hold is held or processed by a vendor, service provider, or other external party, the organization SHALL maintain sufficient visibility of the hold status, scope, and relevant evidence references to support oversight and disposition control. Applicable vendor and external-provider oversight SHALL remain governed by CAIC-A11 §20 and CAIC-A31 §39. CAIC-A38 §32 applies to retention-governance documentation and its synchronization with this protocol; it does not establish vendor or subprocessor oversight requirements.

Applicable personal-data protection, minimization, access, restriction, and other data-protection obligations SHALL continue to apply to evidence subject to a preservation hold. A hold SHALL NOT, by itself, displace or waive obligations established under CAIC-A33 or other applicable data-protection requirements.

Separation-of-duties requirements under CAIC-A35 §34 SHALL apply only within the incident classes, decisions, and functions expressly governed by that provision. This section does not extend those requirements to other preservation-hold lifecycle activities.

## 15. Access to Audit Evidence

Access to Audit Evidence SHALL be controlled.
At minimum:
- access is provided only to authorized subjects
- access to sensitive audit data is audited
- ordinary operators SHALL NOT be able to modify or delete historical records
- AISO access SHALL be controlled
- auditor access SHALL be controlled
- privileged audit access SHALL be recorded
The fact of privileged access to Audit Evidence MAY itself be a separate audit event.

## 16. Confidentiality and Minimization

Audit Records MAY contain:
- user input;
- tool input;
- tool output;
- retrieved content;
- identifiers;
- security metadata;
- operational metadata;
- other event-specific information necessary to establish the recorded event.

The inclusion of a data category in this list SHALL NOT, by itself, authorize the collection or preservation of its full or unmodified content.

Audit Records SHALL contain only the information necessary to establish the relevant event, control decision, action, outcome, attribution, and required evidence relationships.

Raw user input, tool input, tool output, and retrieved content SHALL NOT be included by default. Such content MAY be included only where:
1. its inclusion is necessary to establish the applicable audit purpose;
2. that purpose cannot be adequately established through a less intrusive representation;
3. the inclusion is permitted by applicable legal, contractual, policy, classification, and risk requirements; and
4. the content is protected in accordance with the applicable CAIC data-protection requirements.

Before content becomes part of an authoritative Audit Record, the system SHALL apply applicable data-minimization and protection measures, including, as appropriate:
- references;
- hashes;
- identifiers;
- classification attributes;
- minimized extracts;
- masking;
- redaction;
- tokenization or pseudonymization.

These measures SHALL be selected according to the data classification and the evidentiary purpose. They SHALL NOT be applied in a manner that silently removes information necessary to establish the recorded event or verify the applicable control decision.

Secrets and secret values SHALL NOT appear in Audit Records, in accordance with CAIC-A30.

Where protected content is necessary for audit purposes and its inclusion is permitted, only the minimum necessary content SHALL be preserved. It SHALL remain subject to the applicable classification, access-control, retention, privacy, and sovereignty requirements.

Where material content has been masked, redacted, minimized, or otherwise transformed, the Audit Record SHOULD preserve sufficient attributable information about the applied transformation to permit correct interpretation of the evidence without disclosing the excluded values.

CAIC-A10 does not establish an independent data-classification or secrets-management regime. Data classification, privacy, and protection remain governed by CAIC-A3, CAIC-A19, CAIC-A30, CAIC-A33, and other applicable protocols.

## 17. Sovereign Audit Architecture

Where sovereignty requirements apply to the deployment, the Audit Architecture SHALL comply with the applicable Sovereignty Domains defined canonically in CAIC-A33 §34.1, as applied to Audit Records, Audit Evidence and the supporting audit infrastructure.

Within this audit-specific scope, the organization SHALL ensure that:

1. Audit Records SHALL be stored and processed within the jurisdictions or regions permitted by the applicable sovereignty requirements.

2. Derived and temporary audit data, including caches, indexes, temporary files, processing datasets and intermediate audit artifacts, SHALL remain within the applicable sovereign boundary unless an authorized transfer is permitted.

3. Backups, snapshots and recovery copies of Audit Evidence SHALL be maintained within the regions permitted by the applicable sovereignty requirements.

4. Outbound transfers of Audit Records, Audit Evidence and related audit data across the applicable sovereign boundary SHALL be subject to authorized and controlled egress.

5. Cryptographic keys protecting Audit Evidence SHALL remain subject to the custody, access and control requirements established by the applicable sovereignty profile and CAIC key-management requirements.

6. Monitoring and telemetry associated with sovereign audit infrastructure SHALL remain subject to the applicable sovereign boundary and operational-control requirements.

7. Vendor access to Audit Records, Audit Evidence and supporting audit infrastructure SHALL be explicitly authorized, appropriately scoped, temporary, attributable and auditable.

8. External processors and subprocessors capable of accessing Audit Records, Audit Evidence or related audit data SHALL be identified and subject to the applicable authorization and control requirements.

9. Operations on critical audit infrastructure SHALL be performed only by entities and personnel possessing the applicable regional operational authority.

10. The organization SHALL be able to obtain and export the Audit Evidence required by the applicable sovereignty profile when changing or terminating audit infrastructure or provider arrangements.

The requirements in this section establish the audit-specific application of the canonical Sovereignty Domains. They SHALL NOT redefine those domains or transfer ownership of their general implementation requirements from the protocols responsible for the corresponding control areas.

The organization SHALL preserve the applicable sovereignty requirements throughout audit-data processing, storage, access, transfer, backup, recovery and exit activities.

## 18. Correlation

Audit Records SHALL support reconstruction of event sequences.
Minimum linkage SHALL support:
- trace_id
- event identity and timestamp
- actor/component attribution
- decision and reason, where applicable
For execution-related records, execution_id SHALL be present in accordance with CAIC-A23 §5. Where applicable, correlation SHALL also preserve:
- workload_id and workload identity context under CAIC-A24
- agent_id when an AI agent is the immediate actor
- `agent_session_id` when a CAIC-A18 Agent Session is applicable
- `mcp_authorization_session_id` when a CAIC-A17 MCP Authorization Session is applicable
- `delegation_id` and `delegation_record_version` where delegated authority is relied upon, as defined by CAIC-A18 §20
- `delegation_authority_ref` and `delegation_authority_version` where applicable and available from the authoritative source record, in accordance with CAIC-A18 §20
- tenant_id for tenant-scoped records under CAIC-A29
- tool_call_id
- mcp_server_id
- decision_trace_id
- escalation_id
- incident_id
- change_id
These identifiers SHALL be recorded according to their applicability and SHALL NOT be treated as interchangeable.
Failure of correlation that prevents reconstruction of a controlled execution is NON-COMPLIANCE.

## 19. Timestamp Integrity

Each Audit Record SHALL contain a timestamp.
Timestamp architecture SHALL ensure the ability to:
- establish event order
- detect obvious temporal inconsistencies
- determine the time source
- conduct forensic reconstruction
For systems with elevated requirements, MAY be applied:
- trusted time sources
- signed timestamps
- external time attestation
- cryptographic timestamping
Changing system time SHALL NOT allow undetected substitution of the historical sequence of audit events.
Trusted timestamping and cryptographic timestamp integrity SHALL follow CAIC-A25, the canonical source for the timestamp mechanism.

## 20. Audit Availability

Audit Evidence SHALL be available for:
- compliance assessment
- CAIC-A4 validation
- incident investigation
- AISO
- authorized auditors
- applicable regulatory review
Specific SLA requirements for recovery MAY be determined by Risk Class and other CAIC protocols.
For decision traces, separate requirements of CAIC-A20 apply.

## 21. Fail-Safe and Audit Continuity

The system SHALL NOT silently transition to a state where the mandatory Audit Trail is absent, incomplete, or represented as complete when required evidence has not been preserved or verified.

### 21.1 Audit Failure Detection and Response

The audit architecture SHALL detect failures that materially affect the generation, preservation, transfer, integrity verification, or availability of mandatory Audit Records.

When such a failure occurs, the system SHALL:
1. identify the affected audit function and the known scope of potentially affected evidence;
2. notify the responsible operational or security authority in accordance with the applicable control and risk profile;
3. preserve available Audit Records and pending evidence through a protected temporary or alternate storage mechanism, where available;
4. prevent silent loss, deletion, substitution, or representation of unavailable evidence as successfully preserved;
5. apply the applicable fail-safe behavior where mandatory audit capability cannot be maintained.

Audit failure handling SHALL preserve the distinction between:
- evidence that has been generated and durably preserved;
- evidence that has been generated but remains pending transfer or durable-preservation confirmation;
- evidence whose preservation or integrity cannot be established;
- evidence subsequently recovered and verified; and
- evidence gaps that remain unresolved.

These descriptions characterize the preservation and processing condition of audit evidence. They SHALL NOT establish a new universal event-outcome enumeration or replace lifecycle states owned by another CAIC protocol.

### 21.2 Continuity and Temporary Preservation

The audit architecture SHALL provide a means to retain mandatory Audit Records during temporary unavailability of the primary audit or evidence-storage path, where such continuity is technically feasible and required by the applicable control and risk profile.

Temporary or alternate preservation mechanisms SHALL:
- protect the attribution and integrity of the retained evidence;
- preserve the original `event_id`, event timestamp, `trace_id`, and applicable `execution_id`;
- retain the relationships and references needed for subsequent correlation and verification;
- prevent pending evidence from being silently discarded or treated as durably preserved.

The implementation SHALL provide appropriate storage capacity, failure thresholds, and continuity measures for its applicable workload, retention obligations, and risk profile.

Bounded retry and recovery mechanisms SHOULD be used for transient failures. Retry behavior SHALL NOT create false independent event occurrences, overwrite historical records, or indefinitely conceal an unresolved preservation failure.

The protocol does not mandate a particular queue, write-ahead log, retry algorithm, storage technology, or universal capacity value. Implementations MAY use durable queues, write-ahead logs, protected local storage, alternate storage, or equivalent mechanisms, provided that all applicable evidence-preservation, integrity, attribution, retention, and sovereignty requirements are met.

This section does not independently require a separate pre-execution Audit Log write for every Controlled Action. Applicable authorization and execution prerequisites remain governed by their authoritative protocols.

### 21.3 Fail-Safe Behavior

When it is impossible to create or reliably preserve mandatory Audit Records, the system SHALL apply the behavior defined by the applicable control and risk profile.

For critical operations, permissible fail-safe actions include:
- BLOCK;
- SUSPEND;
- ESCALATE;
- SAFE TERMINATION.

If Audit Infrastructure is unavailable and continuation of an operation creates a risk that a critical control decision or its required evidence cannot be established, execution of that operation SHALL be stopped or transitioned to an established fail-safe state.

Fail-open for mandatory critical audit evidence:
PROHIBITED.

Audit recovery or retry mechanisms SHALL NOT override a mandatory safety stop, runtime restriction, authorization boundary, or other applicable CAIC control.

### 21.4 Audit Recovery and Evidence Reconciliation

After restoration of the affected audit infrastructure or preservation mechanism, the system SHALL, as applicable:
1. identify pending and previously unavailable Audit Records and evidence;
2. recover and durably preserve available pending evidence;
3. verify integrity, attribution, and authoritative references;
4. restore required event correlation and evidence resolvability;
5. reconcile recovered evidence against the known audit state and identify missing, duplicated, conflicting, or unverifiable records;
6. record the recovery result and any remaining evidence gaps.

Recovery SHALL preserve the original event identity, event timestamp, attribution, and available causal relationships. Recovery processing timestamps MAY be recorded separately and SHALL NOT replace the original event timestamps.

Recovery SHALL NOT fabricate missing events, infer unavailable evidence as successfully preserved, or silently alter the historical event sequence.

Where duplicate delivery or recovery is possible, the implementation SHALL distinguish repeated transmission or processing of the same event from a separate event occurrence. Deduplication SHALL NOT erase distinct events or create false independent occurrences.

Where events originate from concurrent or independent processes, recovery SHALL preserve established causal relationships and verifiable ordering information without imposing an unsupported universal total order.

The fact that an evidence gap has subsequently been recovered or resolved SHALL be recorded through a separate attributable and integrity-protected record or reference. The original failure, incompleteness, or evidence-gap record SHALL remain historically preserved and SHALL NOT be silently overwritten, deleted, or reclassified as though the failure had not occurred.

Where material discrepancies remain after recovery, they SHALL be handled under the applicable incident, evidence-integrity, and recovery requirements, including CAIC-A25, CAIC-A22, CAIC-A35, and CAIC-A36, as applicable.

Where an authoritative Deferred Obligation Record, its required status history, or mandatory evidence references cannot be recovered and validated through the applicable CAIC-A22 Recovery Workflow, and that loss also causes required audit evidence or its attribution, integrity, correlation, or resolvability to be lost or become unverifiable, the resulting audit-evidence gap SHALL be recorded as `AUDIT_TRAIL_INCOMPLETE`, identifying the affected obligation, the known evidence gap, the recovery and reconciliation outcome, and the reason the evidence could not be restored.

Temporary unavailability, a missing replica, or an initially unverifiable record that is subsequently recovered and validated SHALL NOT, solely for that reason, be classified as an irrecoverable audit-trail loss.

`AUDIT_TRAIL_INCOMPLETE` SHALL describe the audit-evidence condition only. It SHALL NOT create or modify a Deferred Obligation status, establish fulfillment or failure, discharge the obligation, or permit an audit record to substitute for the authoritative Deferred Obligation Record under CAIC-A3 §21.

## 22. Kill Switch and Audit Finalization

Kill Switch activation and execution SHALL be recorded in accordance with this protocol §§6–7 and CAIC-A6 §§9 and 14. The Audit Record SHALL contain all mandatory fields in §6, including event_id, trace_id, system_version, integrity_reference, and the applicable actor/component and tenant attribution. The emergency-specific record SHALL additionally contain the applicable fields defined in CAIC-A6 §14, including incident_id, Runtime Identifier, Runtime Profile, Execution Profile, Runtime Binding Identifier, Execution Contract Identifier, trigger source and reason, threat classification, Kill Switch type and level, initiating identity, authorization or emergency-override reference, affected resources, actual enforcement result, containment verification status, recovery status, and audit finalization status. Where a conditional field is not applicable, its non-applicability SHALL be explicit. A field mandatory under §6 SHALL NOT be omitted merely because it is not repeated in the emergency-specific list in CAIC-A6 §14.

Kill Switch activation, runtime enforcement, containment, and containment results SHALL be recorded as distinct auditable facts.

The applicable event identifiers and lifecycle semantics SHALL follow the authoritative requirements of CAIC-A6 and CAIC-A16.

For audit identification:

- `KILL_SWITCH_ACTIVATED` SHALL identify the applicable Kill Switch activation transition defined by CAIC-A6 §11;
- `KILL_SWITCH_ENFORCED` SHALL identify the runtime enforcement event defined by CAIC-A16 §42, where applicable;
- `KILL_SWITCH_FAILED` SHALL identify the observed failure of a required runtime enforcement action, as defined by CAIC-A6 §14.2 and generated in accordance with CAIC-A16 §42;
- `KILL_SWITCH_ENFORCEMENT_UNKNOWN` SHALL identify an indeterminate runtime enforcement outcome, where the available evidence is insufficient to establish whether the required action succeeded or failed, as defined by CAIC-A6 §14.2 and generated in accordance with CAIC-A16 §42;
- `CONTAINMENT_CONFIRMED` SHALL identify the applicable transition into the confirmed-containment state defined by CAIC-A6 §11.

For the purposes of Audit Record identification, the exact CAIC-A6 state identifier `CONTAINMENT_CONFIRMED` MAY be used as the `event_type` of the Audit Record representing that transition. This does not convert the CAIC-A6 state machine into a separate event taxonomy or make all CAIC-A6 states event types.

These identifiers SHALL NOT be treated as interchangeable. In particular, activation SHALL NOT be treated as proof of enforcement, and enforcement SHALL NOT be treated as proof of successful containment.

The identifier `KILL_SWITCH_EXECUTION` SHALL NOT be required as an independent event type under this protocol.

A failed, pending, or unverified containment result SHALL be recorded as the actual result and verification status required by CAIC-A6 §§9, 11, and 14, including the applicable `event_result` and `event_outcome`. Where the event records a lifecycle or status transition, the actual transition SHALL be recorded through `previous_status` and `resulting_status`. Such a result SHALL NOT be represented as successful containment.

The descriptive labels `kill_switch_activated`, `kill_switch_completed`, and `kill_switch_failed` in §7.10 SHALL NOT override the authoritative identifiers, lifecycle transitions, or result semantics defined by CAIC-A6 and CAIC-A16.

Audit evidence SHALL preserve the actual occurrence and ordering of applicable events and lifecycle transitions. CAIC-A10 SHALL NOT impose a fixed technical execution order where CAIC-A6 permits concurrent or implementation-specific execution.

Emergency enforcement SHALL NOT be delayed to complete audit finalization. The priority SHALL be: SAFETY STOP > AUDIT FINALIZATION. Following the stop, the system SHALL make a best-effort attempt to finalize and durably preserve the emergency evidence. If finalization or durable preservation cannot be completed, the system SHALL record AUDIT_TRAIL_INCOMPLETE together with the reason and the known evidence gap. Such an event SHALL NOT be represented as successful audit completion. These requirements implement CAIC-A6 §9 and §14; CAIC-A10 preserves and correlates the resulting evidence.

## 23. Critical Audit Violations

Critical violations include:
- bypass of a mandatory control
- compromise of critical audit evidence
- concealment of mandatory evidence
- unauthorized modification of historical records
- unauthorized deletion of historical records
- audit bypass
- execution without a mandatory Audit Record
- use of an unregistered AI component without required governance
- continuation of operation after an event requiring reassessment without reassessment
- loss of integrity chain
- loss of attribution
- inability to reconstruct critical execution
- loss of sovereign audit boundary when sovereignty requirements apply
Critical violations SHALL be escalated to the appropriate governance/incident process.

## 24. Governance Feedback

CAIC-A10 MAY be used as a source of Governance Feedback.
In particular, analysis of audit patterns MAY reveal:
- repeated policy violations
- repeated authorization failures
- capability drift indicators
- abnormal agent behavior
- repeated overrides
- repeated Kill Switch activations
- control degradation
- recurring audit failures
- sovereignty violations
Such signals MAY be transmitted to CAIC-A5 for formation of the Governance Feedback Record and subsequent processing through applicable governance protocols.
CAIC-A10 does not replace the CAIC-A5 Governance Feedback mechanism.

## 25. Independent Verification

Audit Evidence SHALL allow an authorized verifier to independently establish:
1. that the record exists;
2. when the event occurred;
3. who/what was the actor;
4. which system participated;
5. what decision was made;
6. which policy was applied;
7. whether an Override was applied;
8. that integrity is preserved;
9. that the record was not covertly modified;
10. that the required correlation is preserved.
For enhanced assurance levels, an independent verification path independent of the component that creates audit events is recommended.

## 26. Multi-Tenant / Isolated Environments

If the deployment uses multiple tenants, domains, or security boundaries:
- audit evidence SHALL be logically separated
- cross-tenant access SHALL be controlled
- tenant identifier SHALL be available for correlation if applicable
- the audit administrator SHALL NOT obtain unrestricted access to tenant data solely through the audit interface
- integrity protection SHALL NOT depend on trust of one tenant to another
In sovereign deployment, tenant-specific sovereignty requirements SHALL be preserved for the corresponding Audit Evidence.

## 27. Vendor and Subprocessor Audit

If an external vendor or subprocessor participates in the creation, processing, storage, or transfer of Audit Evidence:
- its role SHALL be known
- access scope SHALL be defined
- access SHALL be controlled
- privileged access SHALL be audit-recorded
- standing privileged access SHALL be prohibited if the applicable sovereignty/security profile requires its absence
- vendor/subprocessor actions SHALL be attributable
An external service SHALL NOT be able to covertly delete or modify mandatory CAIC Audit Evidence.

## 28. Export and Sovereign Exit

Audit Architecture SHALL support controlled export of Audit Evidence in a format that preserves:
- event identity
- timestamps
- correlation
- integrity metadata
- provenance
- retention information
- applicable signatures/hashes
Export SHALL NOT automatically mean permission to transfer Audit Evidence across the sovereign boundary.
Where a sovereignty profile applies, the organization SHALL be able to obtain the required Audit Evidence independently of continued use of a specific vendor or platform.

## 29. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Security-relevant execution SHALL be auditable. |
| 2 | Required audit evidence SHALL be preserved. |
| 3 | Audit records SHALL be integrity-protected. |
| 4 | Historical audit records SHALL NOT be modifiable. |
| 5 | Audit events SHALL be attributable. |
| 6 | Audit records SHALL be correlatable through trace_id. |
| 7 | Missing audit evidence SHALL NOT be silently treated as complete. |
| 8 | Audit failure SHALL NOT result in unrestricted execution. |
| 9 | Critical override SHALL be cryptographically attributable where required. |
| 10 | Audit evidence SHALL be retained according to Risk Class. |
| 11 | Access to audit evidence SHALL be controlled and audited. |
| 12 | Secrets SHALL NOT appear in audit records. |
| 13 | Sovereign audit boundaries SHALL be preserved where applicable. |
| 14 | Vendor access to audit evidence SHALL be controlled. |
| 15 | Audit evidence SHALL support independent verification. |
| 16 | Multi-tenant audit evidence SHALL be isolated. |
| 17 | Audit bypass SHALL be prohibited. |
| 18 | Audit trail incompleteness SHALL be recorded. |
| 19 | Governance feedback SHALL be supported. |
| 20 | Historical audit records SHALL remain reconstructable. |

## 30. Prohibited Audit Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Partial Logging | PROHIBITED |
| Mutable Audit | PROHIBITED |
| Missing Trace | PROHIBITED |
| Decision Without Evidence | PROHIBITED |
| Unattributed Human Action | PROHIBITED |
| Audit Bypass | PROHIBITED |
| Premature Deletion | PROHIBITED |
| Audit as Debug Log | PROHIBITED |
| Lost Audit on Kill Switch | PROHIBITED |
| Missing Override Attribution | PROHIBITED |
| Missing Integrity Verification | PROHIBITED |
| Silent Audit Modification | PROHIBITED |
| Cross-Tenant Audit Exposure | PROHIBITED |
| Unauthorized Vendor Audit Access | PROHIBITED |
| Sovereign Audit Egress without Authorization | PROHIBITED |
| Sovereign Backup outside approved boundary | PROHIBITED |
| Unfiltered or Unclassified Sensitive Payload in Audit Evidence | PROHIBITED |
| Loss of Required Audit Evidence on Exit | PROHIBITED |

## 31. Relationship with CAIC-A10 / CAIC-A20 / CAIC-A21 / CAIC-A5

The standard establishes the following functional separation:

| Protocol | Function |
| --- | --- |
| CAIC-A20 | Runtime observability, distributed tracing, and decision/execution traces |
| CAIC-A21 | Runtime behavior monitoring, behavioral detection, and anomaly detection |
| CAIC-A10 | Immutable audit records and normative audit evidence |
| CAIC-A25 | Cross-cutting evidence integrity, cryptographic proof, and trusted timestamp mechanisms |
| CAIC-A5 | Compliance assessment and assurance using applicable evidence |

CAIC-A20 and CAIC-A21 provide distinct runtime evidence inputs to CAIC-A10. CAIC-A25 supplies integrity and verification mechanisms across the evidence lifecycle; it is not a sequential processing stage after CAIC-A5. CAIC-A5 consumes applicable audit and integrity evidence for compliance assessment. None of these protocols SHALL silently replace another.

## 32. Validation Requirements

CAIC-A10 SHALL be validated through CAIC-A4.
At minimum, CAIC-A4 GEN-006 SHALL verify:
1. mandatory Audit Records exist;
2. mandatory fields are present;
3. trace_id is correct;
4. execution chain is complete;
5. policy decisions are recorded;
6. enforcement decisions are recorded;
7. human decisions are recorded;
8. Override attribution is correct;
9. historical records cannot be covertly modified;
10. records are preserved for the retention period;
11. AUDIT_TRAIL_INCOMPLETE handling works;
12. Kill Switch evidence is preserved;
13. CAIC-A10 ↔ CAIC-A20 decision trace linkage;
14. applicable Security Event evidence required by §8 is preserved, including the applicable CAIC-A1 §5.1 threat or attack-path reference and the corresponding detection event, control decision, response or resulting action, and evidence reference;
15. sovereign audit controls are correct where applicable;
16. vendor/subprocessor access control is correct where applicable;
17. audit export is correct where required.

18. execution-related Audit Records resolve to the corresponding authoritative Execution Object through the applicable `execution_id`;

19. where an Audit Record concerns an already-issued Runtime Authorization Decision, its reference resolves to the specific authoritative Runtime Authorization Decision identified by `authorization_decision_id`, and is not satisfied by the Policy Decision Object `decision_id`;

20. the authoritative reference chain permits deterministic identification and verification of the applicable Execution Context, policy and Policy Set versions, Policy Configuration Binding, authorization basis, autonomy attributes and applicable Autonomy Map version, Risk Class, and approval evidence, without duplicating the authoritative schemas;

21. reference identity, integrity, and resolution status remain verifiable throughout the applicable retention period, and legitimate access denials or loss of resolvability are handled and recorded through the applicable mechanisms;

22. where independent verification is required by CAIC-A25, the reference chain is independently verifiable by the same independent party.

23. each Audit Record has a unique `event_id` and a stable `event_type`, and the two identifiers are not used interchangeably;

24. where an authoritative event identifier is defined by another CAIC protocol, the corresponding Audit Record uses that identifier as its `event_type` and preserves the event semantics and generation conditions established by that protocol;

25. event identifier aliases or mappings are used only where explicitly defined by an authoritative CAIC provision, without inferring equivalence from capitalization, spelling, or naming conventions;

26. Kill Switch activation, runtime enforcement, confirmed containment, and unsuccessful, pending, or unverified containment results are recorded as distinct auditable facts in accordance with CAIC-A6 and CAIC-A16;

27. Kill Switch audit records preserve the actual event occurrence and ordering without imposing a technical execution sequence that conflicts with CAIC-A6;

28. where an event represents an action, operation, or control enforcement with an assessable outcome, the Audit Record preserves the actual `event_outcome` as `SUCCESS`, `FAILURE`, or `UNKNOWN`, as applicable, and does not infer it solely from the event type, execution decision, or requested action;

29. where necessary to establish what occurred, the Audit Record preserves the actual event-specific `event_result` in accordance with the semantics and permitted values of the authoritative protocol;

30. `UNKNOWN` is used only where an outcome is applicable but cannot be reliably established, and is not used where an outcome is logically inapplicable or to represent an unavailable, pending, or unverifiable outcome as successful;

31. where an event records a lifecycle or status transition, `previous_status` and `resulting_status` identify the actual transition without replacing or redefining the authoritative current lifecycle record or state model;

32. historical `event_outcome`, `event_result`, and recorded status-transition fields cannot be silently modified, and any correction is made through a separate attributable record.

33. audit failures affecting mandatory record generation, preservation, transfer, or integrity verification are detected and their affected scope can be established;

34. temporary or alternate preservation mechanisms retain pending Audit Records with their original event identity, timestamps, attribution, and required correlation references;

35. retry and recovery processing does not silently discard evidence, overwrite historical records, create false independent event occurrences, or represent pending or unverifiable evidence as successfully preserved;

36. Audit Finalization is not considered successfully complete solely because records have been generated, submitted, or placed in a processing queue; successful completion requires durable preservation, verifiable integrity, and required evidence correlation;

37. recovery identifies and reconciles pending, recovered, duplicated, conflicting, missing, and unverifiable evidence without fabricating records or imposing unsupported ordering on concurrent events;

38. subsequent recovery or resolution of an evidence gap is recorded through a separate attributable and integrity-protected record or reference, while the original failure or incompleteness record remains historically preserved;

39. unresolved mandatory evidence gaps prevent the affected audit scope from being represented as successfully finalized or complete;

40. audit failure and recovery behavior preserves the priority of mandatory safety, authorization, runtime-enforcement, retention, integrity, and sovereignty requirements.

41. the inclusion of user input, tool input, tool output, or retrieved content in an Audit Record is not treated as automatically authorized merely because the content category is listed in §16;

42. raw payload content is not included by default, and any inclusion is demonstrably necessary for the applicable audit purpose, permitted by applicable requirements, and not replaceable by an adequately sufficient less intrusive representation;

43. sensitive and personal data included in Audit Evidence retain their applicable classification and protection requirements, and the required minimization and protection measures are applied before the content becomes part of an authoritative Audit Record;

44. secret values and other secret material are excluded from Audit Records in accordance with CAIC-A30, including when such values are present in user input, tool input, tool output, retrieved content, or other event-related data;

45. minimization, masking, redaction, and other content-protection measures preserve sufficient evidence to establish the recorded event, applicable control decision, outcome, attribution, and required evidence relationships, without silently removing or altering material facts.

46. where delegated authority is relied upon, Audit Record correlation permits reconstruction of the applicable Agent Session, MCP Authorization Session where applicable, exact Delegation Record version, and delegation-authority reference, without treating these identifiers as interchangeable or rewriting historical records.

## 33. Minimum Conformance

An AI system SHALL NOT claim full conformance with CAIC-A10 if any of the following elements are missing:
1. unique event identity;
2. trace correlation;
3. required audit fields;
4. historical integrity protection;
5. controlled access;
6. required retention;
7. control decision evidence;
8. human attribution where applicable;
9. fail-safe handling of audit failure;
10. integrity verification capability in accordance with §25 and CAIC-A25.
For systems subject to sovereignty requirements, applicable requirements of Section 17 also apply.

## 34. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture and system structure |
| CAIC-A2 | Autonomy and authority model |
| CAIC-A3 | Policy model and policy decisions |
| CAIC-A4 | Security validation and audit completeness testing |
| CAIC-A5 | Compliance assessment and assurance |
| CAIC-A6 | Kill Switch and emergency control |
| CAIC-A7 | Risk classification and impact assessment |
| CAIC-A8 | AI Bill of Materials (AI-BOM) and component inventory |
| CAIC-A9 | AI Security Posture Management (AI-SPM) |
| CAIC-A11 | AI Security Officer (AISO) accountability |
| CAIC-A12 | Approval Gates and authorization workflow |
| CAIC-A13 | AI lifecycle governance |
| CAIC-A14 | Shadow AI management and detection |
| CAIC-A15 | Formal Compliance Statement |
| CAIC-A16 | Runtime Security Layer and enforcement gates |
| CAIC-A17 | MCP Security Gateway and tool authorization |
| CAIC-A18 | Agent execution and delegation control |
| CAIC-A19 | RAG security and retrieval controls |
| CAIC-A20 | Runtime observability and AI tracing |
| CAIC-A21 | Runtime behavior monitoring and behavioral detection |
| CAIC-A22 | Runtime recovery, rollback, and restoration |
| CAIC-A23 | Execution Model and Action Binding |
| CAIC-A24 | AI workload identity and authentication context |
| CAIC-A25 | Evidence and cryptographic integrity, including proof and trusted timestamp mechanisms |
| CAIC-A26 | AI resilience, fault tolerance, and graceful degradation |
| CAIC-A27 | Agent identity and attestation |
| CAIC-A28 | Policy-as-Code framework |
| CAIC-A29 | Multi-tenant security and tenant isolation |
| CAIC-A30 | Secrets and key management |
| CAIC-A31 | Supply-chain security and artifact verification |
| CAIC-A32 | Model registry security and model integrity |
| CAIC-A33 | Data security and privacy |
| CAIC-A34 | Human oversight and intervention |
| CAIC-A35 | AI incident response, containment, investigation, and evidence preservation |
| CAIC-A36 | Business continuity and disaster recovery |
| CAIC-A37 | Regulatory mapping and compliance traceability |
| CAIC-A38 | AI governance documentation, knowledge management, and governance evidence |
| CAIC-A39 | Certification and independent assurance |
| CAIC-A40 | Execution isolation and sandboxing |
| CAIC-A41 | Network control and network security |
