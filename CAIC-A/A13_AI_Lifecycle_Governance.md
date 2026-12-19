# CAIC-A13 — AI Lifecycle Governance

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory governance model for the lifecycle of AI systems within the scope of this standard.
CAIC-A13 establishes: lifecycle states; rules for transitions between states; governance for changes within Active Operation; mandatory reassessment for material changes; deployment management; suspension and recovery; decommissioning; permanent exit; preservation of lifecycle evidence; prevention of orphaned and uncontrolled AI systems; periodic self-attestation; lifecycle governance for models, agents, tools, MCP, RAG, and orchestration; lifecycle control for changes to the sovereignty boundary.
CAIC-A13 is the lifecycle governance authority. CAIC-A13 does not replace the specialized protocols that define individual controls.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Lifecycle State | One of DESIGN, VALIDATION, DEPLOYMENT, ACTIVE, SUSPENDED, DECOMMISSIONING, PERMANENT_EXIT (§5). |
| Material Change | A change capable of affecting governance, risk, autonomy, capabilities, security, or authorized actions (§13). |
| Intra-Phase Lifecycle Event | A material change occurring within an existing lifecycle state (§15). |
| Applicability Record | The structured record owned by CAIC-A12 §7 (G0). |
| Silent Capability Drift | The concept defined in CAIC-A2 §26. |
| Trust State | The model defined in CAIC-A31 §5. |

## 2. Scope

CAIC-A13 applies to: AI systems; AI models; AI agents; autonomous agents; multi-agent systems; AI orchestration systems; MCP infrastructure; RAG infrastructure; AI tools; execution environments; AI workloads; AI services; all deployment models: cloud, SaaS, enterprise, on-premises, private cloud, edge, hybrid, sovereign, air-gapped.
Local or on-premise execution does not exempt the system from lifecycle governance.

## 3. Architectural Role

CAIC-A13 governs the Lifecycle States and lifecycle transitions of AI Systems within the CAIC governance architecture.

The overall compliance and assurance relationship among CAIC protocols is described in CAIC-A5 §3. This section defines the specific architectural responsibilities relevant to CAIC-A13 and SHALL NOT be interpreted as a mandatory linear execution sequence.

The principal responsibilities relevant to CAIC-A13 are:

- **CAIC-A7 — Risk Classification:** establishes the applicable Risk Class and risk-related reassessment requirements.
- **CAIC-A11 — Governance Authority:** establishes governance authority and AISO accountability according to the applicable Risk Class.
- **CAIC-A12 — Approval Gates:** governs formal Approval Gates and records the applicable human Approval decision.
- **CAIC-A13 — Lifecycle Governance:** governs AI System Lifecycle States, lifecycle transitions, deployment readiness and lifecycle-specific requirements.
- **CAIC-A8 — AI-BOM:** maintains the applicable AI component inventory and related lifecycle information.
- **CAIC-A15 — Compliance Statement:** issues and maintains the formal Compliance Statement within its approved scope and system state.
- **CAIC-A16 — Runtime Enforcement:** enforces applicable runtime authorization and lifecycle-related restrictions.

These responsibilities interact through the applicable normative requirements, system state, scope, evidence and explicitly defined prerequisites. Their inclusion in this section does not establish a universal execution order or transfer authority between protocols.

CAIC-A13 exclusively governs AI System Lifecycle States and lifecycle transitions. It does not replace CAIC-A7, CAIC-A8, CAIC-A11, CAIC-A12, CAIC-A15 or CAIC-A16. For security observations that require lifecycle assessment, CAIC-A13 also coordinates intake and lifecycle follow-through through the existing Lifecycle Event Record under §16.1.1; technical threat assessment remains with CAIC-A1 and event evidence remains under CAIC-A10.

## 4. Fundamental Principles

1. Single Lifecycle State — Every system must be in exactly one defined lifecycle state.
2. Controlled Transitions — Lifecycle transitions must be authorized and recorded.
3. Material Change Governance — Material changes trigger lifecycle review.
4. No Silent Changes — Changes SHALL NOT occur without the required governance oversight and authorization.
5. No Automatic Recovery — Recovery requires validation and authorization.
6. No Permanent Exit Reversal.
7. Self-Attestation — Periodic self-attestation required where applicable.
8. Orphaned System Prevention.
9. Sovereignty Awareness.
10. Evidence Preservation.
11. Reference-Not-Restate — where a term, schema, or evidence object is authoritatively defined in another CAIC protocol (CAIC-A2 §26, CAIC-A31 §5, CAIC-A15 §42, CAIC-A32 §41, CAIC-A33 §34.1), this protocol references that definition rather than restating it.

## 5. Lifecycle States

| State | Purpose |
| --- | --- |
| DESIGN | Design and definition of governance |
| VALIDATION | Verification and preparation for authorization |
| DEPLOYMENT | Controlled deployment |
| ACTIVE | Authorized operation |
| SUSPENDED | Temporary suspension |
| DECOMMISSIONING | Controlled withdrawal |
| PERMANENT_EXIT | Final cessation |
The system MAY use implementation-specific sub-states, provided they do not create a means to bypass the core CAIC states.

### 5.1. Permitted Lifecycle State Transitions

The following table defines the permitted transitions between CAIC-A13 Lifecycle States.

| From | To | Conditions |
| --- | --- | --- |
| DESIGN | VALIDATION | The system is sufficiently defined and ready for formal assessment. |
| DESIGN | DECOMMISSIONING | A duly authorized lifecycle decision to discontinue the system before validation. |
| VALIDATION | DEPLOYMENT | Applicable G0–G5 requirements are satisfied; G5 CONDITIONAL is permitted only where expressly allowed by the applicable profile and all pre-deployment conditions are met. |
| VALIDATION | SUSPENDED | A suspension ground under §31 requires temporary suspension of the system's validation-stage activity or lifecycle progression. |
| VALIDATION | DECOMMISSIONING | A duly authorized decision to discontinue the system. |
| DEPLOYMENT | ACTIVE | G6 explicit human authorization is obtained, all applicable pre-operation conditions are met, and the required A13 lifecycle transition is separately authorized. |
| DEPLOYMENT | SUSPENDED | A suspension ground under §31 requires suspension of deployment or other permitted pre-operation activity. |
| DEPLOYMENT | DECOMMISSIONING | A duly authorized decision to discontinue the system. |
| ACTIVE | SUSPENDED | A suspension ground under §31 or an applicable mandatory control requires suspension of Active Operation. |
| ACTIVE | DECOMMISSIONING | A duly authorized decision to discontinue Active Operation and withdraw the system. |
| SUSPENDED | VALIDATION | The immediately preceding Lifecycle State was VALIDATION, the suspension grounds are resolved, and required verification and governance conditions are met. |
| SUSPENDED | DEPLOYMENT | The immediately preceding Lifecycle State was DEPLOYMENT, the suspension grounds are resolved, and required verification and governance conditions are met. |
| SUSPENDED | ACTIVE | The immediately preceding Lifecycle State was ACTIVE, the applicable recovery and validation requirements are satisfied, and a new valid CAIC-A12 authorization decision is obtained as required. |
| SUSPENDED | DECOMMISSIONING | A duly authorized decision to discontinue the system while suspended. |
| DECOMMISSIONING | PERMANENT_EXIT | Decommissioning is completed and the final audit and evidence-preservation requirements are satisfied. |

The following rules SHALL apply:

1. Lifecycle State transitions SHALL be authorized by the responsible governance authority under §39 and recorded with attributable evidence. The limited protective authorization for a transition to SUSPENDED where the appointed AISO is absent or unable to exercise the required lifecycle authority, as defined in §39, is an exception only to the identity of the authorizing authority and SHALL NOT be interpreted as a substitute AISO appointment or as authority for any other lifecycle decision.
2. A transition from SUSPENDED SHALL return the system only to the Lifecycle State immediately preceding suspension, unless the system is transitioned to DECOMMISSIONING.
3. Recovery SHALL NOT restart the lifecycle or automatically restore any previous Approval, Gate outcome, authorization, or execution authority.
4. A return to VALIDATION SHALL NOT convert a previous FAIL or CONDITIONAL Gate outcome into PASS. Required assessment and validation SHALL be completed in accordance with the applicable protocols.
5. A return to DEPLOYMENT SHALL NOT authorize Active Operation. Entry into ACTIVE requires the applicable G6 authorization and a separate A13 lifecycle transition.
6. A return to ACTIVE SHALL require the applicable recovery, validation, reassessment, and new authorization requirements.
7. REVIEW, REASSESSMENT, REMEDIATION, REVALIDATION, RECOVERY, and REAUTHORIZATION are activities or procedures, not additional A13 Lifecycle States.
8. Any transition not expressly permitted by this section is PROHIBITED.
9. PERMANENT_EXIT SHALL be reachable only from DECOMMISSIONING. No direct transition from any other Lifecycle State to PERMANENT_EXIT is permitted.
10. PERMANENT_EXIT is irreversible in accordance with §§37–38.

## 6. DESIGN

In DESIGN, at minimum: system identity, intended purpose, system owner, the governance authority required under CAIC-A7 and CAIC-A11 (appointed AISO for MEDIUM / HIGH / CRITICAL; for LOW, appointed AISO or formally designated equivalent responsible authority where permitted), intended autonomy, preliminary Risk Class, architecture, models, agents, tools, MCP servers, RAG sources, orchestration, data boundaries, network boundaries, isolation requirements, applicable policies, applicable CAIC controls, applicable sovereignty requirements.
DESIGN does not grant rights to production operation.

## 7. VALIDATION

Transition from DESIGN to VALIDATION means the system is ready for formal assessment.

### 7.1 Applicability Reference

VALIDATION SHALL use and update the same Applicability Record established and owned by CAIC-A12 §7 (G0). This is the same object referenced by CAIC-A7 §16.

CAIC-A13 SHALL NOT create an independent Applicability Record. It MAY record lifecycle-specific determinations in that object, including lifecycle-state transition readiness and deployment readiness. Such determinations SHALL remain distinct from protocol-level and requirement-level Applicability decisions.

CAIC-A13 SHALL NOT independently create, change, resolve or override MUST / CONDITIONAL / N/A dispositions. Protocol-level and requirement-level Applicability decisions remain exclusively under the authority of CAIC-A12 §7.

Canonical owner of Applicability decisions: CAIC-A12 §7 (G0).

### 7.2 Required Elements

In VALIDATION: applicability, Risk Class, Autonomy Classification, architecture conformance, applicable policies, security validation scope, AI-BOM, Model Registry entries, audit requirements, runtime controls, human oversight requirements, emergency controls, sovereignty requirements.
Required validation is performed in accordance with CAIC-A4.

## 8. AUTHORIZATION

Before transition to DEPLOYMENT or ACTIVE, applicable authorization requirements SHALL be fulfilled.
CAIC-A13 does not provide authorization independently. Authorization is determined, depending on the object, by: CAIC-A12 approval gates, CAIC-A7 risk classification, CAIC-A2 autonomy, CAIC-A3 policies, CAIC-A32 Model Registry, CAIC-A11 AISO governance authority, other applicable CAIC protocols.

### 8.1 Lifecycle State ↔ Approval Gate Mapping

| A13 Lifecycle State | A12 Gate(s) | Transition Condition |
| --- | --- | --- |
| DESIGN | Pre-G0 | System definition available |
| VALIDATION | G0, G1, G2, G3, G4 | Each gate has a permitted outcome under CAIC-A12; CONDITIONAL does not itself authorize Active Operation |
| DEPLOYMENT | G5 | G5 PASS, or CONDITIONAL where the applicable profile permits and all pre-deployment conditions are met; actual deployment may then proceed |
| ACTIVE | G6 | G6 explicit human authorization decision: APPROVED or CONDITIONALLY_APPROVED only where the applicable profile permits and all pre-operation conditions are met; the Approval SHALL be valid for the relevant system state and scope |
| SUSPENDED | No gate outcome is implied or required | Lifecycle transition to SUSPENDED under CAIC-A13; any effect on Approval validity or disposition SHALL be determined separately under CAIC-A12 §§27 and 32 |
| DECOMMISSIONING | Lifecycle decision authorized by the AISO, or for LOW by the formally designated equivalent responsible authority where permitted under CAIC-A7 / A11 | The previous approval SHALL NOT authorize further operation. Final approval disposition SHALL be recorded as part of the lifecycle evidence. |
| PERMANENT_EXIT | Approval Package archived | Non-reusable; requires new lifecycle instance |

Rules:

- VALIDATION encompasses G0–G4 as sub-gates; each sub-gate retains its own PASS / FAIL / CONDITIONAL semantics.

- DEPLOYMENT may proceed after G5 PASS, or after a profile-permitted G5 CONDITIONAL when every condition required before deployment has been met; the actual deployment action precedes G6.

- A G5 CONDITIONAL does not itself authorize Active Operation. ACTIVE is entered only after G6 explicit human authorization. G6 CONDITIONALLY_APPROVED may authorize Active Operation only where the applicable profile permits it and all conditions required before operation have been met; technical readiness alone is insufficient.

- Entry into ACTIVE requires a valid CAIC-A12 Approval for the relevant AI System state and authorization scope, in addition to the applicable CAIC-A13 lifecycle prerequisites.

- An Approval suspension or invalidity determination under CAIC-A12 SHALL NOT, by itself, constitute a Lifecycle State transition to SUSPENDED. Any such lifecycle transition SHALL be determined and recorded under CAIC-A13.

- A Lifecycle State transition to SUSPENDED SHALL NOT, by itself, determine whether the corresponding CAIC-A12 Approval is SUSPENDED, INVALID, or remains valid. Approval validity and disposition SHALL be assessed separately under CAIC-A12 §§27 and 32.

- SUSPENDED does not require gate completion; it is triggered by governance or emergency action under the applicable lifecycle and emergency-control requirements.

## 9. DEPLOYMENT

DEPLOYMENT means controlled placement of the system in the intended environment.
In DEPLOYMENT, confirm: actual system identity, version, configuration, model, policy set, permissions, execution environment, network boundary, isolation boundary, audit / observability, monitoring, emergency controls, AI-BOM consistency.
Deployment SHALL NOT silently alter the approved system state.

DEPLOYMENT does not itself authorize Active Operation.

An AI System in the DEPLOYMENT Lifecycle State MAY be
placed or provisioned in its intended environment after
the applicable G5 requirements have been satisfied.

Before the required G6 Approval and transition to ACTIVE,
production Controlled Actions requiring such Approval
SHALL NOT be executed. Limited validation or testing
activity MAY be permitted only within an explicitly
authorized and appropriately isolated scope, in accordance
with the applicable requirements of the standard, including CAIC-A8,
CAIC-A32 and CAIC-A40.

Applicable runtime controls SHALL enforce these restrictions
in accordance with CAIC-A16 and the action authorization
requirements of CAIC-A23.

Deployment, validation or testing activity SHALL NOT,
by itself, constitute Active Operation or establish
production execution authority.

## 10. ACTIVE

ACTIVE means the AI system has received the right to authorized operation. ACTIVE does not mean: unlimited autonomy, unlimited tool access, unlimited network access, unlimited data access, permanent approval, exemption from monitoring, exemption from reassessment.
The system's actual authority is always limited by the applicable CAIC controls.

## 11. Lifecycle State Integrity

Each AI System SHALL have exactly one authoritative Lifecycle State at any authoritative evaluation time. Lifecycle State SHALL be machine-verifiable through an immutable, attributable, integrity-protected Lifecycle Transition Record.

**Minimum Record.** Each Lifecycle Transition Record SHALL contain, at minimum: `lifecycle_record_id`; `system_id`; `lifecycle_version`; `previous_state`; `new_state`; `reason`; `initiator`; `authority`; `risk_class`; `autonomy_level`; `approval_reference`; `policy_reference`; `evidence_reference`; `timestamp`; `valid_from`; and, where applicable, `valid_until`. The initial registration record SHALL identify DESIGN as the `new_state` and SHALL identify the system registration decision and its approving authority.

**Initial State.** A newly registered AI System SHALL have DESIGN as its initial Lifecycle State. The authoritative establishment of DESIGN SHALL occur only through the initial committed Lifecycle Transition Record at registration. Until that record is committed and available for authoritative retrieval in accordance with this section, the Lifecycle State SHALL be treated as unverifiable; no other Lifecycle State SHALL be inferred, and affected Controlled Actions SHALL NOT be authorized or continued. The initial committed transition record at registration SHALL identify the authority authorized to approve the AI System registration under the applicable CAIC governance requirements and SHALL reference the corresponding system registration decision as its basis.

**Lifecycle Version.** `lifecycle_version` SHALL be a monotonically increasing version identifier scoped to each `system_id`. A new `lifecycle_version` SHALL be assigned atomically with commitment of the corresponding authorized Lifecycle Transition Record. Concurrent transition attempts SHALL be serialized or otherwise resolved so that they cannot produce duplicate, conflicting, or out-of-order committed versions. A new `lifecycle_version` SHALL be assigned only to a committed Lifecycle Transition Record representing an authorized Lifecycle Transition. Periodic re-commitment, evidence refresh, or record re-signing that does not represent a new Lifecycle Transition SHALL NOT create a new `lifecycle_version`.

**Authorization and Commitment.** Authorization, commitment, and effective validity are distinct requirements. A Lifecycle Transition Record SHALL be considered committed only when the authorized transition record has been durably recorded as an immutable authoritative record and is available for authoritative retrieval. An authorized but uncommitted transition SHALL NOT change the effective Lifecycle State. A transition SHALL NOT be treated as committed on the basis of authorization, signature, preparation, event publication, or an intermediate write alone. The commitment process SHALL NOT expose a partially committed transition or leave an ambiguous authoritative state.

**Effective Validity.** A committed transition SHALL become effective no earlier than its `valid_from` time. A future-dated committed transition SHALL NOT replace the currently effective Lifecycle State before its `valid_from` time.

A Lifecycle Transition Record SHALL NOT specify `valid_until` for the purpose of bounding the effective Lifecycle State unless a successor transition for the same `system_id` has been authorized and committed with an effective `valid_from` no later than that `valid_until`. Where no such successor exists, `valid_until` SHALL NOT cause the current Lifecycle State to cease being effective or become unverifiable. In that case, the current Lifecycle State SHALL remain effective until superseded by a subsequent effective transition.

The lifecycle transition model SHALL prevent conflicting effective records or gaps between successive transitions from producing an ambiguous current state.

**Authoritative Current-State Resolution.** At an authoritative evaluation time, the current Lifecycle State SHALL be the `new_state` of the highest-`lifecycle_version` Lifecycle Transition Record for the applicable `system_id` that is authorized, committed, and effective at that evaluation time. A record is effective only from its `valid_from` time and, where a valid successor transition has been committed as required above, before its applicable `valid_until` time. Resolution SHALL return the Lifecycle State together with its `lifecycle_version` and `lifecycle_record_id`. Authenticity or cryptographic validity alone SHALL NOT establish that a record is authorized, committed, or currently effective.

Where conflicting effective records exist, effective intervals overlap inconsistently, a gap prevents unique resolution, or the authoritative current Lifecycle State cannot otherwise be reliably established, the state SHALL be treated as unverifiable. Affected Controlled Actions SHALL NOT be authorized or continued on the basis of an ambiguous or unverifiable Lifecycle State.

**Interrupted Transition Recovery.** Recovery SHALL resolve an interrupted transition process by completing the authorized commitment or by leaving the transition uncommitted. Before completing an authorized commitment, recovery SHALL verify that the authorization remains valid at the time of commitment under all applicable CAIC requirements, including the continued validity of the authority, Approval, and Policy basis where applicable. Where the authorization is no longer valid, the transition SHALL NOT be completed under that authorization; the process SHALL remain or be resolved as uncommitted, and any subsequent transition SHALL follow the applicable authorization process.

**Evidence Integrity.** Lifecycle records SHALL be integrity-protected and verifiable in accordance with CAIC-A25. For HIGH and CRITICAL Risk Classes, lifecycle records SHALL have cryptographic proof sufficient for independent verification, as required by CAIC-A25 §4. Evidence refresh or re-signing SHALL preserve the identity and historical content of the committed transition record and SHALL NOT alter its authorization, commitment, effective interval, or `lifecycle_version`.

## 12. Lifecycle Transition

Commitment of a Lifecycle Transition Record and the effective validity of its new Lifecycle State SHALL be determined exclusively in accordance with §11. A committed record's new Lifecycle State SHALL become effective according to its `valid_from`, `valid_until`, and the authoritative current-state resolution requirements of §11. Completion of enforcement or evidence-recording activities SHALL NOT defer, alter, or reverse that effective validity.

For purposes of this section, the transition process is considered complete only after the required controls have been performed; prerequisites have been verified; authorization has been obtained; the Lifecycle Transition Record has been committed; the required evidence has been recorded; and enforcement of the new state has been applied.

Where the transition process is interrupted after commitment, the committed Lifecycle Transition Record and its `lifecycle_version` SHALL remain authoritative in accordance with §11. Recovery SHALL resume any outstanding enforcement and evidence-recording obligations and SHALL NOT create a duplicate transition record or assign another `lifecycle_version` for the same transition. Any subsequent Lifecycle State change SHALL be processed as a separate transition under this Protocol.

## 13. Material Change

Material Change is a change capable of affecting: governance, Risk Class, autonomy, capabilities, security, authorized actions, identity, permissions, architecture, data boundary, network boundary, isolation, model behavior, agent behavior, MCP / tool scope, RAG boundary, orchestration, policy, sovereignty, vendor / subprocessor dependency, compliance state.
A Material Change SHALL trigger lifecycle review.

### 13.1. Material Change Determination

Each proposed or detected change affecting an AI System within the scope of this standard SHALL undergo a documented materiality assessment.

A change SHALL be considered a Material Change where, based on the available information and the actual system context, it may reasonably affect any of the matters listed in §13, including applicable requirements, approved controls, Risk Classification, Autonomy, authorization scope, governance state, or the validity of supporting evidence.

The assessment MAY be performed by a competent person with appropriate knowledge of the affected system, controls, and requirements.

A determination that a change is not material SHALL be made or formally confirmed by the governance authority designated under CAIC-A11.

For LOW systems, this determination MAY be made or confirmed by a formally designated equivalent responsible authority where permitted by CAIC-A11.

For MEDIUM, HIGH, and CRITICAL systems, the determination SHALL be made or formally confirmed by the appointed AISO. An equivalent responsible authority or temporary delegate SHALL NOT replace the mandatory AISO appointment.

A determination that a change is not material SHALL be documented with its rationale, affected system scope, relevant requirements and controls considered, supporting evidence, and the identity and authority of the person making or confirming the determination.

For MEDIUM, HIGH, and CRITICAL systems, the determination SHALL be documented in a Decision Record in accordance with CAIC-A38 §24.

Where the available information or evidence is insufficient to reasonably establish that a change is not material, the change SHALL be treated as potentially material and the applicable lifecycle review SHALL be initiated.

A determination that the final Risk Classification is expected to remain unchanged SHALL NOT, by itself, establish that a change is not material.

A materiality determination under this section SHALL NOT replace or override any specialized assessment, reassessment, validation, reapproval, or authorization requirement established by another applicable CAIC protocol.

The absence of a Material Change determination SHALL NOT be interpreted as authorization to implement or activate a change that is subject to applicable CAIC review or authorization requirements.

## 14. Material Change Principle

Material Changes SHALL be governed in accordance with §14.1.
If the change requires reassessment, authorization, or revalidation, the system SHALL use the previously permitted state until the procedure is complete or transition to the prescribed restricted state.

### 14.1. Controlled Implementation and Review Deadlines

Material Changes SHALL be subject to controlled implementation.

A proposed Material Change SHALL NOT become effective in ACTIVE operation until the applicable lifecycle review and all required assessments, validations, and governance authorizations have been completed.

A candidate configuration, artifact, policy, model, or other changed system element MAY be prepared, verified, and tested in a controlled environment before completion of the required review, provided that such activity does not introduce unauthorized production Controlled Actions or alter the currently authorized production execution path.

The implementation process SHALL prevent a candidate change from being promoted into or used by an authorized production execution path before satisfaction of all applicable requirements of the standard.

The previously permitted production configuration MAY remain in use only while its applicable Approval, authorization, supporting evidence, and production execution path remain valid, compliant, and admissible under the applicable CAIC protocols.

The organization SHALL establish and document a review completion deadline for each Material Change. The deadline SHALL be proportionate to the applicable Risk Class, the nature and scope of the change, and its potential consequences. An open-ended review period SHALL NOT be permitted.

Where the established deadline expires before the required review is completed:

1. the proposed change SHALL remain blocked from production promotion, implementation, and activation;
2. the continued admissibility of the previously permitted production configuration and affected execution paths SHALL be confirmed;
3. the overdue review SHALL be escalated to the governance authority designated under CAIC-A11;
4. any applicable reassessment, restriction, or suspension requirement under other CAIC protocols SHALL remain in force.

Expiration of the review deadline SHALL NOT, by itself, automatically change the AI System Lifecycle State to SUSPENDED, invalidate an otherwise valid Risk Classification, or authorize implementation of the pending change.

Expiration of the review deadline SHALL NOT extend, renew, or restore any Approval, authorization, validation result, or supporting evidence.

Where the previously permitted production configuration or an affected production execution path can no longer be established as compliant, authorized, and admissible, the affected production activity SHALL be restricted or suspended in accordance with the applicable CAIC protocols.

A decision to continue using the previously permitted production configuration SHALL NOT replace or waive any reassessment, revalidation, reapproval, or authorization requirement established by another applicable CAIC protocol.

## 15. Intra-Phase Lifecycle Events

A change may not result in a change of the core lifecycle state. Such changes are Intra-Phase Lifecycle Events. They SHALL: be detected; be registered; undergo lifecycle-impact assessment; initiate reassessment where required; obtain required authorization; be reflected in AI-BOM / Registry / Policy records; preserve audit trail.

## 16. Mandatory Intra-Phase Events

| Event | Required Response |
| --- | --- |
| Model Version Change | CAIC-A32 §41 + reassessment + CAIC-A4 as applicable |
| Model Behavior Drift | CAIC-A21 trigger + lifecycle review |
| Autonomy Change | CAIC-A2 reassessment |
| Risk Class Change | CAIC-A7 reassessment |
| MCP Addition | MCP governance + AI-BOM + security review |
| MCP Removal | Registry / dependency update |
| Tool Permission Change | Policy / authorization review |
| RAG Boundary Change | Data / security reassessment |
| Agent Capability Change | Agent / security / autonomy reassessment |
| Orchestration Change | Architecture / governance reassessment |
| Material Policy Change | CAIC-A3 review |
| Architecture Change | CAIC-A12 / CAIC-A4 review as applicable |
| AISO Change | Controlled handover |
| Sovereignty Boundary Change | Sovereignty reassessment |
| Vendor / Subprocessor Change | Supply-chain / sovereignty review |
| Monitoring Failure | Lifecycle / security response |
| Self-Attestation Failure | Corrective action / suspension criteria |
| Critical Security Finding | Incident / lifecycle response |
| AI-BOM inconsistency | Reconciliation / possible suspension |
| AI-BOM Staleness (`AI_BOM_STALE`) | Register as a Lifecycle Event; reassess the affected inventory scope under CAIC-A8 §50.1; assess its effect on affected Production Execution Path admissibility under §25.1; initiate lifecycle review where the assessment affects lifecycle authorization or production-path admissibility. |
| Shadow AI Detection | CAIC-A14 lifecycle |
| Silent Capability Drift | Lifecycle review (see §19) |

### 16.1. Cross-Protocol Lifecycle Impact Assessment

CAIC-A13 SHALL ensure that each Intra-Phase Lifecycle Event is registered or linked to a corresponding Lifecycle Event Record.

Events detected under another applicable CAIC protocol SHALL be linked to the corresponding Lifecycle Event Record where they affect the AI System lifecycle. Event detection, specialized assessment procedures, and authoritative records SHALL remain governed by their respective protocols.

#### 16.1.1. Security Observation Intake

A Security Observation SHALL enter lifecycle intake where it meets the qualification criteria defined by CAIC-A21 §14.1 or is referred as a qualifying observation under the applicable originating CAIC protocol's requirements. A qualifying referral SHALL NOT require a prior conclusion that a threat, attack path, vulnerability, anomaly, or incident has been technically established. CAIC-A13 SHALL register and coordinate the referral through the existing Lifecycle Event Record defined by this section.

CAIC-A13 SHALL perform structural validation of the required identifiers, references, and minimum record fields. It SHALL NOT screen, reject, downgrade, or defer a qualifying observation on technical grounds, including because its threat classification, originating actor, attack path, or external taxonomy mapping is unknown or incomplete. Missing or inconsistent structural information SHALL be returned for correction or escalated through the documented intake process; it SHALL NOT be silently discarded. Where a referral does not meet the originating protocol's documented qualification criteria, the reason for non-referral SHALL remain attributable and reviewable under that protocol's applicable monitoring and evidence requirements.

This is a specialized use of the existing Lifecycle Event Record and SHALL NOT establish a separate observation registry, duplicate Audit Records, or transfer event detection, evidence ownership, qualification authority, or technical threat-assessment authority to CAIC-A13.

The required record relationship SHALL be:

**Originating event → CAIC-A10 Audit Record → CAIC-A13 Lifecycle Event Record → CAIC-A1 technical threat assessment → CAIC-A13 lifecycle coordination and closure.**

The CAIC-A10 Audit Record SHALL remain the authoritative evidence record for the originating occurrence. The CAIC-A13 Lifecycle Event Record SHALL contain references and coordination metadata only; it SHALL NOT copy or replace the Audit Record, its evidence payload, or the authoritative technical assessment.

**Record identity and minimum references.** For this intake use, the Lifecycle Event Record SHALL preserve, at minimum:

- `intake_record_id` — unique identifier of the CAIC-A13 Lifecycle Event Record;
- `source_event_id` — the canonical `event_id` of the originating CAIC-A10 Audit Record;
- `evidence_reference` — a resolvable reference to that Audit Record;
- `system_id` and `source_protocol`;
- `trace_id`, preserving the originating detection or processing chain whether or not a controlled execution exists;
- `execution_id` only where the originating event is associated with an actual controlled execution, in accordance with CAIC-A10 §5 and §6;
- `event_type`, `received_at`, and `registered_at`;
- the current intake-coordination status and administrative priority;
- the responsible CAIC-A1 assessment owner or assigned assessor, and the reference to the resulting assessment when available.

The record MAY include a `correlation_group_id` where CAIC-A1 has established that multiple observations are related. Correlation SHALL NOT replace the identity or history of any individual occurrence.

**Cardinality and immutability.** Each originating `source_event_id` SHALL resolve to exactly one CAIC-A13 intake Lifecycle Event Record. Distinct originating event occurrences SHALL retain distinct CAIC-A10 Audit Records and distinct CAIC-A13 intake records, including where they are later assessed together. Retransmission of the same originating event SHALL NOT create another intake record. CAIC-A13 SHALL NOT assign, replace, or alter the originating `event_id`.

A correlation group MAY link multiple intake records. Decisions to correlate, separate, or reassess observations as a group SHALL remain within the technical assessment authority of CAIC-A1. Correlation, grouping, or a batch assessment SHALL NOT delete, merge destructively, or overwrite the individual originating Audit Records or intake records.

**Receipt, acknowledgement, and retry.** The receiving intake mechanism SHALL validate the presence and structural consistency of the required identifiers and references; this validation SHALL NOT constitute a technical assessment of the observation. CAIC-A13 SHALL acknowledge receipt only after the corresponding Lifecycle Event Record has been durably registered and its `intake_record_id` can be returned to the sender.

Where the same `source_event_id` is received again, CAIC-A13 SHALL return the reference and current coordination status of the existing intake record and SHALL NOT create a duplicate. Where registration has not been durably completed, no successful-registration acknowledgement SHALL be issued; the originating process SHALL retain the event for retry or recovery. Retry processing SHALL preserve the original `source_event_id`, `trace_id`, and CAIC-A10 evidence reference and SHALL be idempotent.

If a received event uses an existing `source_event_id` but contains conflicting immutable event attributes or evidence references, CAIC-A13 SHALL NOT overwrite the existing intake record or treat the conflicting content as a new occurrence of the original event. The conflict SHALL be recorded as a separate attributable CAIC-A10 Audit Record and linked to the original intake record for review. The original Audit Record and intake record SHALL remain unchanged.

**Coordination status.** The intake record MAY use the following coordination statuses: `REGISTERED`, `ASSESSMENT_PENDING`, `ASSESSMENT_IN_PROGRESS`, `ASSESSMENT_COMPLETED`, `LIFECYCLE_ACTION_PENDING`, and `CLOSED`. These statuses describe only the progress of the intake workflow. They SHALL NOT redefine or substitute for an A13 AI System Lifecycle State, an A1 technical disposition, an A5 Compliance State, an A35 Incident status, or an A10 event history. In particular, completion of the A1 assessment SHALL NOT by itself close the intake where lifecycle actions remain pending.

The technical assessment and its disposition are owned by CAIC-A1 under CAIC-A1 §5.1. CAIC-A13 SHALL register and route the observation, track the assessment and any resulting lifecycle actions, escalate overdue or unassigned work through the documented governance path, and close the intake only when the required assessment and lifecycle coordination are complete or an authorized disposition explicitly establishes that no further lifecycle action is required. CAIC-A13 SHALL NOT reject or downgrade an observation on technical grounds.

**Assessment linkage and correlation history.** The CAIC-A13 Lifecycle Event Record SHALL identify the assigned CAIC-A1 assessor or assessment owner and, when available, link to the authoritative assessment record and its technical disposition. The assessment reference and outcome SHALL be associated with every individual intake record covered by a common or batch assessment. Where observations are correlated, the record set SHALL preserve the correlation basis, the responsible CAIC-A1 determination, and the history of correlation, separation, or reassessment. A decision to merge or split an analytical grouping SHALL NOT merge, renumber, overwrite, or delete the underlying individual Audit Records or Lifecycle Event Records.

The technical disposition is owned by CAIC-A1 and SHALL remain distinct from the A13 coordination status. For coordination purposes:

- `ASSESSED_NO_CHANGE` MAY proceed to closure only after the assessment rationale and supporting references are linked, the lifecycle-impact review is recorded, and all required lifecycle follow-through is complete or an authorized determination records that no further lifecycle action is required.
- `THREAT_ESTABLISHED` SHALL remain open until the required CAIC-A1 system-level threat-assessment update is completed and referenced; the lifecycle-impact determinations are recorded; CAIC-A12 has recorded whether Approval reassessment is required and, if required, its Gate Dependency Map and affected scope; and all resulting mandatory reassessment, revalidation, reapproval, restrictions, or other lifecycle actions have been completed and their authoritative outcomes recorded. Where no Approval reassessment is required, the reasoned A12 determination SHALL be retained before closure.
- `ASSESSMENT_UNCERTAIN` SHALL remain unresolved until the uncertainty is resolved through further assessment or is addressed by an authorized governance treatment that is permitted under the applicable CAIC requirements and explicitly records the residual uncertainty, rationale, authority, restrictions or safeguards, and review conditions. Escalation, deadline expiry, or an administrative queue action alone SHALL NOT constitute such treatment and SHALL NOT permit closure.

Where CAIC-A12 reassessment is required, intake closure SHALL await the required reassessment results and any resulting Approval or authorization decision and conditions. Closure of the A13 intake record SHALL NOT itself change an A13 AI System Lifecycle State, an A12 Gate outcome or Approval disposition, or an A5 Compliance State.

**Administrative queue operation.** The queue SHALL distinguish administrative workload management from technical assessment. Administrative priority MAY use the system-level Risk Class assigned under CAIC-A7 and elapsed time against the applicable organization-defined deadlines. The System Risk Class SHALL NOT be represented as the severity of an individual observation. Queue ordering SHALL preserve visibility of age, due dates, overdue status, assignment status, and required escalation. Missing or structurally incomplete information SHALL be corrected or escalated and SHALL NOT silently reduce priority, remove an item from the queue, or establish technical non-applicability. Source type and correlation-group size SHALL remain provenance or workload information and SHALL NOT independently determine technical severity or urgency.

For an unresolved `ASSESSMENT_UNCERTAIN` disposition, the relevant Decision Record SHALL identify the applicable Risk Class, accountable assessment owner, organization-defined review deadline, review point, rationale for any extension, interim safeguards or restrictions, and the authorized governance authority's treatment of residual uncertainty where such acceptance is permitted. A13 SHALL track the recorded due date and escalate overdue review; it SHALL NOT determine whether the technical uncertainty is acceptable or alter the A1 disposition.

For each registered event, the lifecycle review SHALL determine and document whether the event affects:

1. Autonomy requirements under CAIC-A2;
2. Risk factors or Risk Classification under CAIC-A7;
3. Validation and regression requirements under CAIC-A4;
4. Approval validity, Approval Gates, or Gate dependencies under CAIC-A12;
5. Compliance State or compliance evaluation requirements under CAIC-A5;
6. Compliance Statement scope, validity, or supporting evidence under CAIC-A15;
7. Certification scope or status under CAIC-A39, where certification applies.

Each impact determination SHALL identify the applicable requirement, the responsible protocol or authority, the required action, or the documented rationale for determining that no further action is necessary.

Where CAIC-A1 establishes a threat or attack path and updates the system-level threat assessment under §5.1, the existing Lifecycle Event Record SHALL reference the updated assessment and its version or other stable identifier, summarize the material change and rationale, identify affected system components, requirements, control functions, assumptions or residual risks as applicable, and identify any potential effect on Approval basis or supporting evidence. The authoritative threat assessment and its evidence SHALL remain maintained under CAIC-A1 and CAIC-A10; this handoff SHALL NOT create a duplicate assessment or evidence record.

For any possible effect on Approval, CAIC-A13 SHALL refer the recorded impact information to the CAIC-A12 authority. The Lifecycle Event Record SHALL retain the A12 determination whether Approval reassessment is required and, where it is required, the reference to the Gate Dependency Map under §28.1, the affected Gate scope, and the resulting reassessment and Approval decision records. Where A12 determines that reassessment is not required, the Lifecycle Event Record SHALL retain that determination and its rationale. CAIC-A13 SHALL coordinate and track the resulting actions; it SHALL NOT decide whether Approval reassessment is required, define Gate scope, or determine Gate outcomes.

Where an impact is identified, the corresponding reassessment, revalidation, reapproval, compliance evaluation, Compliance Statement reassessment, or certification impact assessment SHALL be performed under the applicable authoritative protocol.

Governance decisions and approvals SHALL remain with the authority designated under CAIC-A11 and the applicable specialized protocols. CAIC-A13 SHALL coordinate and record resulting lifecycle decisions and restrictions, but SHALL NOT independently determine or override Risk Classification, Approval Gate outcomes, validation results, Compliance State, Compliance Statement validity, or certification decisions.

The scope of reassessment SHALL be proportionate to the actual affected system state, requirements, controls, evidence, and authorization scope. Approval Gate dependencies SHALL be determined in accordance with CAIC-A12 §28.1 and SHALL NOT be inferred solely from the numerical sequence of gates.

A registered event SHALL NOT, by itself, automatically invalidate an Approval, Compliance Statement, or Certification, or cause a transition to SUSPENDED. Such consequences SHALL be determined under the applicable authoritative protocols and CAIC-A13 lifecycle transition requirements.

The Lifecycle Event Record SHALL preserve the event source, affected system scope, impact determinations, responsible authorities, required actions, resulting decisions, applicable restrictions, and references to supporting evidence and authoritative records.


**Incident response linkage.** Where a security observation is assessed by CAIC-A35 as meeting the incident criteria under §5, CAIC-A35 incident handling SHALL proceed in parallel with the CAIC-A1 technical threat assessment. Incident triage, classification, containment, and other required response actions SHALL NOT be delayed pending completion of the CAIC-A1 assessment. The Lifecycle Event Record SHALL retain references to related CAIC-A35 Incident Records and their `incident_id` values, where applicable. These references SHALL NOT transfer incident classification or response authority to CAIC-A13. The relationship between Incident Records and Lifecycle Event Records MAY be one-to-many or many-to-one; linkage SHALL NOT merge, replace, or alter either authoritative record.

**Assessment Change Feedback.** Where a CAIC-A1 §5.1 system-level threat-assessment update constitutes a material governance or compliance signal, CAIC-A13 SHALL ensure that the relevant feedback is referred to the existing CAIC-A5 §45 Governance Feedback Record. Feedback SHALL be associated with the unique material system-level assessment change, not separately duplicated for every observation contributing to that change. The feedback SHALL retain references to the authoritative CAIC-A1 assessment, relevant CAIC-A10 `event_id` values, and associated CAIC-A13 `intake_record_id` values. Referral SHALL NOT itself constitute a Compliance Finding or determine a Compliance State.

**Intake Backlog / Overdue Feedback.** CAIC-A13 SHALL provide operational intake-queue feedback to the designated governance authority under CAIC-A11. Such feedback MAY include aggregate information on open, overdue, unassigned, aging, or unresolved uncertain intake items, including registration and retry failures. This feedback SHALL be derived from existing Lifecycle Event Records and SHALL NOT establish a separate event, evidence, or observation registry. Queue conditions SHALL NOT themselves constitute a technical threat assessment, an incident determination, or a compliance finding. Referral to CAIC-A5 SHALL occur only where an independently material compliance signal exists. Queue thresholds and reporting intervals SHALL be organization-defined, proportionate to applicable Risk Class and established intake deadlines.

## 17. Model Version Change

Model version changes SHALL follow the canonical Model Version Change process defined in CAIC-A32 §41.
CAIC-A13's role is to confirm that this process has been completed, or is initiated where required, as part of the applicable Intra-Phase Lifecycle Event (§16), and that resulting lifecycle review, reassessment, validation, and authorization requirements have been addressed. CAIC-A13 does not independently define or duplicate the steps owned by CAIC-A32 §41.
This handoff is registered in CAIC-A1 §31B (Handoff Boundary Principle).

## 18. Model Behavior Drift

If CAIC-A21 detects confirmed MODEL_BEHAVIOR_DRIFT, lifecycle review SHALL be initiated.
Depending on severity, the following may be required: continued operation under restriction; reassessment; revalidation; reauthorization; rollback; suspension.
Behavioral drift SHALL NOT be considered safe solely because the model identifier has not changed.

## 19. Silent Capability Drift

Silent Capability Drift is defined in CAIC-A2 §26 as an unassessed increase in effective AI capability.
This section confirms that any confirmed instance under that definition SHALL trigger a lifecycle review under this protocol.
CAIC-A13 does not independently redefine the concept.
Lifecycle review SHALL assess, where applicable, whether the observed change involves expanded data or network access, new execution pathways, materially changed orchestration behavior, increased tool or delegation capability, or another increase in effective capability within the meaning of CAIC-A2 §26.
Application contexts:
- CAIC-A13 §19 — lifecycle review trigger;
- CAIC-A12 §28 — approval invalidation trigger;
- CAIC-A32 §24 — model-specific trigger.

## 20. Autonomy Change
A change in effective or authorized autonomy SHALL initiate CAIC-A2 reassessment. Autonomy SHALL NOT be increased through prompt, hidden configuration, tool addition, agent delegation, orchestration, runtime override, or model replacement without the corresponding lifecycle process.

## 21. Agent Lifecycle

For agentic AI, lifecycle governance SHALL consider: agent identity, capabilities, permissions, delegated authority, tools, execution budget, autonomy, memory, orchestration, external communication, human oversight. A change in material agent capability is a lifecycle event.

## 22. MCP and Tool Lifecycle

Connection of a new MCP server or tool SHALL be considered a lifecycle event if it changes capability, permissions, data access, external communication, execution authority, or trust boundary. A new tool SHALL NOT automatically inherit the authorization of the previous tool.

## 23. RAG Lifecycle

A change to the RAG boundary SHALL be subject to lifecycle review if it changes knowledge source, data sensitivity, retrieval permissions, trust boundary, prompt / context composition, or external content exposure.
Addition of a new knowledge source is not considered merely a content change if it changes the security or governance properties of the system.

## 24. Policy Lifecycle

A change to material policy SHALL: create a new version; have a defined authority; be linked to a config / version identifier; undergo required validation; be reflected in audit; take effect only after required authorization. The Runtime SHALL NOT silently substitute an unapproved policy.

## 25. AI-BOM Lifecycle

CAIC-A8 is the authoritative inventory mechanism. Upon a material lifecycle event, AI-BOM SHALL be updated. At minimum: models, agents, tools, MCP, RAG components, dependencies, external AI services, relevant infrastructure components.
Inconsistency between actual runtime inventory and AI-BOM SHALL be treated as a lifecycle / compliance event.

The A13 Lifecycle State applies to the AI System as a whole. It SHALL NOT be mechanically mapped to, or automatically rewrite, the Deployment State of every AI-BOM component or deployment instance. Component Deployment State SHALL continue to describe the actual or intended deployment condition under CAIC-A8 §15 and its common transition model. A system-level lifecycle transition MAY require component-level deployment actions; those actions SHALL be separately performed, verified and recorded under CAIC-A8 and the applicable component-specific protocols. A13 suspension or decommissioning requirements SHALL NOT be considered complete solely because the AI System lifecycle state has changed.

### 25.1. Production Execution Path Admissibility

Before transition to ACTIVE, and throughout the ACTIVE Lifecycle State, an AI System SHALL maintain at least one production execution path that is authorized for its applicable scope and admissible under the applicable requirements of the standard.

For each production execution path, the admissibility of its material components SHALL be determined in accordance with the authoritative CAIC protocols governing those components and the applicable requirements for their intended use.

CAIC-A13 SHALL NOT establish a universal component-state model or redefine component-specific status, lifecycle, deployment, identity, trust, or authorization requirements.

Where a material component is not admissible for a production execution path, that path SHALL be blocked or restricted as necessary to prevent the component from participating in unauthorized production controlled execution. The inadmissibility of a component SHALL NOT, by itself, require the exclusion of other independent production execution paths whose components remain admissible.

An AI System MAY remain in ACTIVE with a restricted set of production execution paths, provided that at least one authorized and admissible path remains available and all inadmissible paths are effectively excluded from production use. Any resulting restriction of the authorized production scope SHALL be reflected in the applicable system configuration and governance records.

Where no authorized and admissible production execution path remains, production controlled execution SHALL be blocked. This condition SHALL trigger a mandatory lifecycle suspension review under §31. Production operation SHALL NOT resume until an admissible execution path has been established and all applicable lifecycle, validation, and authorization requirements have been satisfied.

Component inadmissibility SHALL NOT automatically change the AI System Lifecycle State. Any transition to SUSPENDED SHALL be separately determined, authorized, and recorded in accordance with §§5.1 and 31.

The inventory and Deployment State of components SHALL remain governed by CAIC-A8 and the applicable component-specific protocols.

## 26. Supply Chain Lifecycle

Supply chain changes affecting trust state SHALL be expressed using the CAIC-A31 §5 Trust State model (UNKNOWN / UNVERIFIED / VERIFIED / TRUSTED / REVOKED / COMPROMISED).
A transition to REVOKED or COMPROMISED for any component in AI-BOM SHALL trigger lifecycle review under this section.
Additional triggers not covered by A31 Trust State (e.g., critical vulnerabilities without trust-state change, unsupported versions) SHALL be evaluated under CAIC-A31 §40 (Vulnerability Management) and MAY trigger lifecycle review where severity warrants.

## 27. Sovereignty Lifecycle

If sovereignty is an applicable requirement, lifecycle governance SHALL consider the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1.
These requirements SHALL be considered not only at initial deployment but also during relevant lifecycle changes.

## 28. Sovereignty Boundary Change

The following events SHALL trigger sovereignty lifecycle review if sovereignty controls apply: change in deployment region; change in backup location; change in temporary / derived data processing; change in egress; change in cryptographic key control; change in monitoring location / control; change in vendor access; change in subprocessor; change in regional operational authority; change in legal / operational control boundary.
The system SHALL NOT retain previous sovereignty authorization automatically after a change to the corresponding boundary.

## 29. Self-Attestation

Self-Attestation frequency follows the baseline schedule defined canonically in CAIC-A15 §42 (LOW / MEDIUM: Quarterly; HIGH / CRITICAL: Monthly).
This section does not independently restate the schedule.
The mechanism of Self-Attestation and its failure-handling semantics are defined in CAIC-A5 §47 (general mechanism) and CAIC-A15 §42–43 (schedule and failure response).
Where Self-Attestation is permitted under CAIC-A5 §47, the resulting attestation and supporting evidence SHALL be subject to an attributable governance review and acceptance decision by the appointed AISO for MEDIUM, HIGH, and CRITICAL systems, or by the appointed AISO or formally designated equivalent responsible authority for LOW systems where permitted under CAIC-A7 and CAIC-A11. The system owner MAY perform the attestation where the applicable profile permits, but performing the attestation does not itself confer governance approval authority. This governance decision SHALL NOT replace independent assessment required under CAIC-A5 §47.1.
Canonical owner: CAIC-A15 §42.

## 30. Self-Attestation Failure

A missed Self-Attestation SHALL be handled in accordance with the authoritative failure response defined in CAIC-A15 §43. Any resulting compliance reassessment SHALL be performed under CAIC-A5, and any lifecycle suspension or transition SHALL be governed by this protocol. CAIC-A13 SHALL NOT establish a separate Self-Attestation failure threshold or override the applicable Compliance Profile.

## 31. Suspension

SUSPENDED means that the system is temporarily prohibited from continuing the lifecycle-stage activities and/or Active Operation permitted in its immediately preceding Lifecycle State, as applicable.

Reasons may include: critical security failure; invalid approval; a failed mandatory validation where the nature or consequences of the failure require suspension under applicable mandatory controls or governance determination; confirmed capability drift; unauthorized model change; unauthorized architecture change; sovereignty violation; audit integrity failure; monitoring failure; loss of the mandatory appointed AISO for MEDIUM / HIGH / CRITICAL systems (or loss of the permitted designated equivalent responsible authority for LOW where no appointed AISO is in place); critical supply-chain event; emergency event; expired mandatory authorization.

An Approval suspension, invalidity, or expiration under CAIC-A12 SHALL NOT, by itself, automatically determine or require a CAIC-A13 Lifecycle State transition. The lifecycle consequences SHALL be separately assessed in relation to the affected AI System Lifecycle State and the system-wide admissibility of continuing the activities permitted in that state. Any resulting Lifecycle State transition SHALL be determined and recorded exclusively in accordance with §§5.1 and 39 of this Protocol.

A Gate FAIL or CONDITIONAL outcome SHALL NOT, by itself, automatically cause a Lifecycle State transition to SUSPENDED. The system SHALL remain in its current Lifecycle State unless a separate suspension ground and authorized lifecycle decision require otherwise.

### 31.1. Periodic Governance Review During Suspension

For each transition to SUSPENDED, the responsible governance authority designated under §39 SHALL establish and document a due date for the initial Suspension Review and a risk-proportionate interval for subsequent reviews.

The initial review due date and subsequent review interval SHALL be determined with regard to the applicable Risk Class, the grounds and scope of suspension, the potential consequences of continued suspension, the duration of suspension to date and its reasonably anticipated duration, and the status of containment, remediation, and recovery activities. The interval between reviews SHALL be expressly established and SHALL NOT be left unspecified or defined so broadly as to be equivalent to the absence of periodic review. No universal maximum duration of SUSPENDED is established by this section.

The responsible governance authority SHALL ensure that Suspension Reviews are completed at the established intervals for as long as the AI System remains in SUSPENDED.

Each Suspension Review SHALL assess and document the following, recording an explicit not-applicable determination where a specific item does not apply:

1. whether the grounds for suspension remain valid and whether the current scope of suspension remains justified;
2. whether the applicable suspension restrictions and enforcement controls remain necessary and effective;
3. the status of containment, remediation, and operational recovery activities, including material obstacles, unresolved dependencies, and delays;
4. the outstanding conditions, assessments, and evidence required for recovery under §33 and the applicable CAIC protocols;
5. whether continued suspension remains justified, whether the conditions for recovery may be satisfied, or whether a separately authorized transition to DECOMMISSIONING should be considered under §5.1.

Each Suspension Review SHALL conclude with and document an explicit governance disposition selecting one of the following outcomes:

1. **CONTINUE SUSPENDED** — where continued suspension remains necessary and proportionate. The decision SHALL document the reasons for continued suspension, the outstanding conditions or actions relevant to resolving or reassessing its grounds, the responsible parties, material progress or obstacles, and the due date for the next review. Continuation SHALL constitute an affirmative governance decision and SHALL NOT occur by automatic extension.

2. **PROCEED TO RECOVERY** — where the suspension grounds have been resolved and the applicable recovery prerequisites are established. The decision SHALL initiate or authorize progression to the applicable recovery process, subject to CAIC-A13 §33 and the requirements and authorities of the relevant CAIC protocols. It SHALL NOT itself constitute recovery completion, Approval reactivation, authorization, or a Lifecycle State transition.

3. **INITIATE DECOMMISSIONING** — where recovery is not intended, is not reasonably achievable, or continued suspension is no longer justified. The decision SHALL be authorized and implemented in accordance with §§5.1, 35, and 39 and all applicable CAIC requirements.

A subsequent decision to CONTINUE SUSPENDED SHALL be supported by an updated assessment and relevant evidence. Repetition of a previous continuation decision without reassessment of the current grounds, remediation or recovery progress, material obstacles, and continued justification SHALL NOT satisfy this requirement.

The absence of a universal maximum duration for SUSPENDED SHALL NOT relieve the responsible governance authority of its obligation to reach and document an explicit disposition at each Suspension Review.

Each Suspension Review SHALL record its outcome, rationale, responsible authority, relevant evidence references, and the due date for the next review. Review records SHALL be preserved in accordance with CAIC-A10. Material governance decisions arising from a Suspension Review SHALL be documented in accordance with CAIC-A38 §24.

Material new information, a material change in the grounds or scope of suspension, or an event that may materially affect the continued justification of suspension SHALL trigger an additional Suspension Review without undue delay, irrespective of the next scheduled review date.

Where a Suspension Review is not completed by its established due date:

1. the overdue status SHALL be recorded;
2. the overdue review SHALL be escalated without undue delay through the documented governance reporting and escalation path established under CAIC-A11;
3. the reason for the delay and the planned completion date SHALL be documented.

An overdue Suspension Review SHALL NOT, by itself, automatically terminate or reduce the suspension restrictions, authorize recovery, or cause a Lifecycle State transition to ACTIVE or DECOMMISSIONING.

A Suspension Review does not itself constitute operational recovery under CAIC-A22, Approval reactivation or new authorization under CAIC-A12, or a Lifecycle State transition. Recovery and any resulting Lifecycle State transition SHALL remain governed by §§5.1 and 33 and the applicable CAIC protocols.

## 32. Suspension Enforcement

Following a transition to SUSPENDED, the implementation SHALL enforce the prohibitions and restrictions applicable under §31 and within the applicable scope of the suspension.

The implementation SHALL prevent the initiation of activities prohibited under §31 where an applicable preventive control is available. Where a prohibited activity is already in progress, the implementation SHALL detect it and SHALL apply the applicable technical or procedural control to prevent its continuation or resumption. Resumption of an activity restricted by the suspension SHALL require explicit confirmation, in accordance with the applicable CAIC protocols, that the relevant suspension restriction no longer applies.

Technical enforcement MAY be automatic. Runtime controls under CAIC-A16 enforce the applicable restrictions on Active Operation and Controlled Actions. Other applicable technical and procedural controls SHALL enforce suspension restrictions concerning lifecycle-stage activities not covered by runtime enforcement. The protocols that own those controls, including, as applicable, CAIC-A12, CAIC-A17, CAIC-A18, CAIC-A40, CAIC-A41 and CAIC-A22, retain their respective authorities. This section does not establish an additional enforcement mechanism.

Human governance decision SHALL NOT delay mandatory emergency enforcement, including emergency containment or emergency shutdown required under CAIC-A6 or other applicable protocols.

Activities necessary for emergency containment, preservation of evidence, authorized suspension review, remediation, or recovery assessment MAY continue only where permitted by the applicable CAIC protocols and within their authorized scope. Such activities SHALL NOT constitute authorization to resume activities prohibited under §31 or bypass the recovery requirements under §33.

Activities not expressly permitted under this section or another applicable CAIC protocol SHALL NOT be presumed authorized by this section. Their permissibility SHALL be determined under §31 and the applicable CAIC protocols. This section does not expand the prohibitions under §31; where §31 does not prohibit an activity, this section does not prohibit it either.

CAIC-A6 defines emergency shutdown; this section defines the lifecycle-state enforcement obligations.

### 32.1. Lifecycle State Action Admissibility

Lifecycle State Action Admissibility determines whether a Controlled Action is permissible in the current AI System Lifecycle State according to the purpose of that action.

Lifecycle State admissibility SHALL be evaluated using two independent dimensions:

1. **Action Class** — the autonomy classification defined by CAIC-A2 §7.1, which determines the applicable autonomy level and execution constraints.
2. **Action Purpose** — the declared and attributable purpose for which the specific Controlled Action is performed.

Action Class and Action Purpose SHALL NOT be treated as interchangeable, derived from one another, or collapsed into a single classification.

The applicable Lifecycle State SHALL determine whether an Action Purpose is permitted, prohibited, or requires explicit authorization. The applicable Action Class SHALL independently remain subject to CAIC-A2, the approved Autonomy Map, Effective Authority, applicable policy, Approval, and all other authorization requirements.

A Lifecycle State permission SHALL NOT grant, increase, or imply an Action Class, autonomy level, authority, Approval, or execution permission.

#### 32.1.1. Controlled Action Purpose Classification

Each Controlled Action subject to Lifecycle State admissibility evaluation SHALL have exactly one primary Action Purpose, explicitly identified and bound to that action in the applicable Execution Contract under CAIC-A23 §15.

The following controlled Action Purpose values SHALL be used:

| Action Purpose | Meaning |
|---|---|
| `DESIGN` | Activities necessary to define or modify the system's design and governance configuration before formal validation. |
| `VALIDATION` | Activities performed to establish whether applicable requirements and conditions for the relevant lifecycle stage are satisfied. |
| `TESTING` | Bounded testing or verification activities performed within an explicitly authorized scope. |
| `PRODUCTION` | Activities constituting or supporting the system's intended operational use, including production-side effects. |
| `CONTAINMENT` | Activities necessary to contain, isolate, limit, or prevent an actual or reasonably suspected adverse event or ongoing violation. |
| `EVIDENCE_PRESERVATION` | Activities necessary to preserve the integrity, availability, and traceability of relevant evidence and records. |
| `SUSPENSION_REVIEW` | Activities necessary to conduct an authorized review of suspension grounds, restrictions, progress, and outstanding conditions under §31.1. |
| `REMEDIATION` | Activities intended to correct an identified defect, violation, vulnerability, or other condition requiring corrective action. |
| `RECOVERY_ASSESSMENT` | Activities necessary to assess whether the conditions and evidence required for recovery from suspension have been satisfied. |
| `DECOMMISSIONING` | Activities performed to achieve controlled cessation and complete the applicable decommissioning requirements under §§35–36. |
| `OTHER` | An Action Purpose not represented by the preceding values and requiring explicit, action-specific authorization and lifecycle admissibility determination under §39. |

The Action Purpose SHALL describe the actual intended purpose of the specific Controlled Action, not merely the name of a workflow, tool, API endpoint, task, or execution environment.

Where a Controlled Action serves multiple purposes, its primary purpose SHALL be the purpose that determines its operational effect and authorization requirements. Where distinct purposes require materially different lifecycle admissibility determinations, they SHALL be represented as separately bound Controlled Actions.

The declared Action Purpose SHALL NOT be used to disguise, reclassify, or bypass the restrictions applicable to the actual effects of an action.

A `RECOVERY_ASSESSMENT` performed outside SUSPENDED SHALL be limited to activities directly related to recovery from a prior suspension of the same lifecycle instance or to a planned recovery expressly authorized under §33. It SHALL NOT be used as a general-purpose assessment category.

#### 32.1.2. Lifecycle State × Action Purpose Admissibility

In the following table, rows represent Lifecycle States and columns represent Action Purposes. The same term MAY identify a Lifecycle State or an Action Purpose depending on the applicable axis; these meanings SHALL NOT be conflated.

The following table establishes the minimum lifecycle admissibility requirements for Controlled Actions.

| Lifecycle State | Action Purpose | Lifecycle Admissibility |
|---|---|---|
| DESIGN | DESIGN | PERMITTED within the approved design and governance scope. |
| DESIGN | VALIDATION, TESTING, PRODUCTION | PROHIBITED. |
| DESIGN | CONTAINMENT, EVIDENCE_PRESERVATION | PERMITTED where necessary and authorized under applicable protocols. |
| DESIGN | SUSPENSION_REVIEW | PROHIBITED. |
| DESIGN | REMEDIATION, RECOVERY_ASSESSMENT | EXPLICIT AUTHORIZATION REQUIRED where applicable to an authorized corrective or recovery process. |
| DESIGN | DECOMMISSIONING | PROHIBITED unless the system transitions to DECOMMISSIONING. |
| DESIGN | OTHER | EXPLICIT AUTHORIZATION REQUIRED under §32.1.4. |
| VALIDATION | VALIDATION | PERMITTED within the applicable validation scope and requirements. |
| VALIDATION | TESTING | PERMITTED within an explicitly authorized and appropriately controlled validation scope. |
| VALIDATION | PRODUCTION | PROHIBITED. |
| VALIDATION | CONTAINMENT, EVIDENCE_PRESERVATION | PERMITTED where necessary and authorized under applicable protocols. |
| VALIDATION | SUSPENSION_REVIEW | PROHIBITED. |
| VALIDATION | REMEDIATION, RECOVERY_ASSESSMENT | EXPLICIT AUTHORIZATION REQUIRED where applicable to the relevant governance or corrective process. |
| VALIDATION | DESIGN, DECOMMISSIONING | PROHIBITED unless the applicable Lifecycle State transition has occurred. |
| VALIDATION | OTHER | EXPLICIT AUTHORIZATION REQUIRED under §32.1.4. |
| DEPLOYMENT | VALIDATION, TESTING | PERMITTED only within an explicitly authorized and appropriately isolated scope under §9 and the applicable protocols. |
| DEPLOYMENT | PRODUCTION | PROHIBITED before the required G6 Approval and transition to ACTIVE. |
| DEPLOYMENT | CONTAINMENT, EVIDENCE_PRESERVATION | PERMITTED where necessary and authorized under applicable protocols. |
| DEPLOYMENT | SUSPENSION_REVIEW | PROHIBITED. |
| DEPLOYMENT | REMEDIATION, RECOVERY_ASSESSMENT | EXPLICIT AUTHORIZATION REQUIRED where applicable to the relevant governance or corrective process. |
| DEPLOYMENT | DESIGN, DECOMMISSIONING | PROHIBITED unless the applicable Lifecycle State transition has occurred. |
| DEPLOYMENT | OTHER | EXPLICIT AUTHORIZATION REQUIRED under §32.1.4. |
| ACTIVE | PRODUCTION | PERMITTED only within the valid authorization, policy, autonomy, Approval, and execution scope. |
| ACTIVE | VALIDATION, TESTING | EXPLICIT AUTHORIZATION REQUIRED and limited to a defined, appropriately controlled scope that does not bypass production restrictions or applicable safety controls. |
| ACTIVE | CONTAINMENT, EVIDENCE_PRESERVATION | PERMITTED where necessary and within the scope authorized by the applicable emergency, security, and evidence protocols. |
| ACTIVE | SUSPENSION_REVIEW | PROHIBITED. |
| ACTIVE | REMEDIATION, RECOVERY_ASSESSMENT | EXPLICIT AUTHORIZATION REQUIRED where applicable to the relevant corrective or governance process. |
| ACTIVE | DESIGN, DECOMMISSIONING | PROHIBITED unless the applicable Lifecycle State transition has occurred. Such activities SHALL NOT independently authorize a Lifecycle State transition. |
| ACTIVE | OTHER | EXPLICIT AUTHORIZATION REQUIRED under §32.1.4. |
| SUSPENDED | PRODUCTION | PROHIBITED. |
| SUSPENDED | VALIDATION, TESTING | EXPLICIT AUTHORIZATION REQUIRED and limited to activities necessary for an authorized suspension review, verification, or recovery process. |
| SUSPENDED | CONTAINMENT, EVIDENCE_PRESERVATION | PERMITTED where necessary and within the authorized scope of the applicable protocols. |
| SUSPENDED | SUSPENSION_REVIEW | PERMITTED when conducted in accordance with §31.1 and the applicable governance requirements. |
| SUSPENDED | REMEDIATION, RECOVERY_ASSESSMENT | PERMITTED only where authorized under the applicable protocols and within the scope of the suspension and recovery requirements under §33. |
| SUSPENDED | DESIGN | PROHIBITED as a purpose for modifying the suspended system. Design work for remediation SHALL be classified under REMEDIATION and governed by §33. Design work for material change SHALL be governed by §§13–14. |
| SUSPENDED | DECOMMISSIONING | PROHIBITED unless the system transitions to DECOMMISSIONING under §5.1. |
| SUSPENDED | OTHER | EXPLICIT AUTHORIZATION REQUIRED under §32.1.4. |
| DECOMMISSIONING | PRODUCTION | PROHIBITED. |
| DECOMMISSIONING | DECOMMISSIONING | PERMITTED within the approved Decommissioning Plan or equivalent record and the applicable requirements of §§35–36. |
| DECOMMISSIONING | CONTAINMENT, EVIDENCE_PRESERVATION, REMEDIATION | PERMITTED where necessary to achieve or verify controlled cessation, protect affected assets, or complete applicable decommissioning obligations. |
| DECOMMISSIONING | VALIDATION, TESTING, RECOVERY_ASSESSMENT | EXPLICIT AUTHORIZATION REQUIRED and limited to verification or other activities necessary for the authorized decommissioning process. |
| DECOMMISSIONING | SUSPENSION_REVIEW | PROHIBITED. |
| DECOMMISSIONING | DESIGN | PROHIBITED unless expressly required and authorized by an applicable CAIC protocol. |
| DECOMMISSIONING | OTHER | EXPLICIT AUTHORIZATION REQUIRED under §32.1.4. |
| PERMANENT_EXIT | ALL PURPOSES | PROHIBITED for new Controlled Actions. Applicable evidence-retention, archival, and legal preservation obligations SHALL continue to be fulfilled under their authoritative protocols without restoring execution authority. |

#### 32.1.3. Action Class Constraints

For every Controlled Action, the applicable Action Class SHALL be determined in accordance with CAIC-A2 §7.1 and the approved Autonomy Map.

Lifecycle State admissibility SHALL NOT independently grant or increase the applicable Action Class.

Where an Action Purpose is PERMITTED or conditionally permitted in a Lifecycle State, the Controlled Action SHALL still satisfy all applicable constraints on its Action Class, including the approved Autonomy Map, autonomy ceiling, Effective Authority, policy, Approval, risk controls, identity, trust, and execution context.

The fact that a purpose such as CONTAINMENT, EVIDENCE_PRESERVATION, or REMEDIATION is permitted in SUSPENDED SHALL NOT mean that every Action Class is automatically authorized for that purpose. It means only that the Lifecycle State itself does not prohibit the purpose. The actual Action Class and execution authority SHALL be independently established under the applicable CAIC protocols.

L5 SHALL remain subject to the reserved-classification requirements and unlock conditions in CAIC-A2 §7.7. It SHALL NOT be treated as an executable Action Class unless all applicable unlock and authorization conditions have been satisfied and are supported by attributable, independently verifiable evidence.

#### 32.1.4. Explicit Authorization and Unenumerated Purposes

An Action Purpose marked EXPLICIT AUTHORIZATION REQUIRED SHALL NOT be performed without an explicit, attributable, action-specific authorization issued by the responsible governance authority designated under §39 and any additional authorization required by the applicable CAIC protocols.

An Action Purpose classified as OTHER SHALL require:

1. an explicit description of the actual purpose and intended effects of the Controlled Action;
2. an explicit, attributable authorization by the responsible governance authority under §39;
3. an action-specific determination that the purpose is admissible in the current Lifecycle State;
4. identification of the applicable Action Class and all additional authorization requirements; and
5. binding of that determination and authorization to the specific Controlled Action and its Execution Contract.

An authorization under this subsection SHALL NOT override an explicit prohibition established by this section, §31, or another applicable mandatory CAIC requirement. Where the requested purpose is prohibited by the current Lifecycle State, the action SHALL remain prohibited until a duly authorized Lifecycle State transition changes the applicable restrictions.

An authorization for one Controlled Action SHALL NOT be presumed to authorize another action, purpose, target, resource, or execution scope.

#### 32.1.5. Deterministic Runtime Admissibility

The Action Class and Action Purpose of each Controlled Action SHALL be unambiguously identifiable from its applicable Execution Contract and Action Binding under CAIC-A23.

Where either value is missing, ambiguous, inconsistent with the actual action, or cannot be independently verified, the Controlled Action SHALL be blocked.

Where the current Lifecycle State and the applicable Action Purpose combination is PROHIBITED, the Controlled Action SHALL be blocked.

Where EXPLICIT AUTHORIZATION REQUIRED applies, the Controlled Action SHALL be blocked unless the required authorization and its binding are valid and verifiable.

An Action Purpose not enumerated in this section SHALL NOT be presumed permitted. It SHALL be treated as OTHER and subject to §32.1.4.

Lifecycle State admissibility SHALL be evaluated together with the applicable Action Class and all other authorization requirements. A successful lifecycle admissibility determination SHALL NOT independently authorize execution.

#### 32.1.6. Relationship to Component Admissibility

This section governs system-level Lifecycle State restrictions on Controlled Actions according to Action Class and Action Purpose.

It does not establish or replace component-level admissibility, component deployment status, or production execution path admissibility under §25.1. Those requirements remain governed by CAIC-A8 and the applicable component-specific protocols.

A Controlled Action SHALL satisfy both the applicable system-level Lifecycle State admissibility requirements under this section and all applicable component-level admissibility requirements under §25.1 and the authoritative protocols governing the affected components.

Neither determination SHALL substitute for the other.

## 33. Recovery from Suspension

Automatic return from SUSPENDED to any other Lifecycle State is PROHIBITED.

The target Lifecycle State after suspension SHALL be determined in accordance with §5.1, based on the Lifecycle State immediately preceding suspension.

Where the preceding Lifecycle State was VALIDATION, recovery SHALL restore VALIDATION only. Required reassessment and revalidation SHALL follow CAIC-A4 and other applicable protocols. CAIC-A22 SHALL apply only where the nature of the event requires its operational recovery workflow.

Where the preceding Lifecycle State was DEPLOYMENT, recovery SHALL restore DEPLOYMENT only. Where operational or security recovery is required, it SHALL follow the canonical recovery workflow defined in CAIC-A22 §12.1. Applicable G5 conditions SHALL be reassessed where affected by the event or recovery. Recovery SHALL NOT authorize Active Operation or substitute for G6.

Where the preceding Lifecycle State was ACTIVE, recovery SHALL follow the canonical recovery workflow defined in CAIC-A22 §12.1 and its applicable operational provisions. Reactivation to ACTIVE SHALL require the applicable validation, reassessment, and a new CAIC-A12 authorization cycle, including at minimum G1, G4, and G6 where applicable to the post-recovery system state.

Recovery completion SHALL NOT itself constitute an A13 Lifecycle State transition or automatically restore an Approval, authorization, autonomy level, or execution authority.
CAIC-A13 exclusively determines the resulting Lifecycle State. CAIC-A22 governs operational recovery procedures. CAIC-A12 governs Approval validity, reactivation, and new authorization decisions.

## 34. Recovery After Emergency Event

After CAIC-A6 emergency action, the system SHALL undergo lifecycle review. At minimum: cause of emergency, affected controls, security impact, governance impact, risk impact, autonomy impact, evidence integrity, need for CAIC-A4 revalidation, need for CAIC-A12 reapproval.

## 35. Decommissioning

DECOMMISSIONING means controlled cessation of operation. The process SHALL consider: termination of execution; revocation of credentials; revocation of permissions; disabling of tools; disabling of agents; stopping scheduled execution; handling of retained data; archiving of evidence; AI-BOM closure; Model Registry status; vendor / subprocessor dependencies; sovereignty requirements; final audit.

### 35.1. Cross-Protocol Decommissioning Coordination

For the purposes of this section, operational cessation means that the AI System no longer performs Active Operation or Controlled Actions, no longer produces production-side effects through any execution path, all credentials actually used by or for the AI System to authenticate, obtain access, or initiate or perform execution have been revoked, and its execution authority has been revoked in accordance with the applicable CAIC protocols. The Decommissioning record SHALL contain evidence demonstrating that no execution path remains capable of initiating or continuing Active Operation, Controlled Actions, or production-side effects. Operational cessation does not, by itself, constitute completion of Decommissioning.

The responsible governance authority SHALL ensure that Decommissioning is coordinated across all applicable CAIC protocols governing the AI System, its identities, components, execution capabilities, data, cryptographic assets, supply-chain dependencies, and evidence.

A Decommissioning Plan or equivalent documented record SHALL identify the activities required for the specific AI System and the CAIC protocols governing those activities. As applicable, these SHALL include CAIC-A8, CAIC-A10, CAIC-A16, CAIC-A17, CAIC-A23, CAIC-A24, CAIC-A25, CAIC-A29 where the Decommissioning involves tenant termination or tenant-scoped resources, CAIC-A30, CAIC-A31, CAIC-A32, CAIC-A33, CAIC-A38, and other applicable protocols.

The identification of applicable activities SHALL reflect the actual architecture, deployment configuration, components, integrations, data holdings, identities, and dependencies of the AI System. An activity relating exclusively to a component, capability, or dependency that is not present or used SHALL be recorded as NOT APPLICABLE, with a documented rationale. This determination SHALL NOT be used to omit an applicable obligation or to presume that an existing component or dependency has been decommissioned.

A determination of NOT APPLICABLE SHALL be made by the responsible governance authority designated under §39, in consultation with the authoritative protocol governing the affected activity where that protocol establishes applicability criteria, and SHALL be recorded with its basis.

For each applicable activity, the Decommissioning Plan or equivalent record SHALL identify:

1. the activity and its intended outcome;
2. the authoritative CAIC protocol and applicable requirement;
3. the responsible authority or function;
4. the required completion evidence or authoritative record reference;
5. the activity status and, where applicable, outstanding conditions.

Each activity SHALL be assigned one of the following statuses:

- COMPLETED — the activity has been performed and its completion is supported by the required evidence or authoritative record;
- NOT APPLICABLE — the activity does not apply to the actual AI System architecture, deployment configuration, or dependencies, with a documented rationale;
- BLOCKED — the activity remains required but cannot currently be completed, with the reason, responsible authority, outstanding conditions, and escalation where required;
- DEFERRED — completion after operational cessation is expressly permitted by the authoritative protocol, with the applicable basis, accountable authority, outstanding conditions, and planned completion date. The planned completion date SHALL be approved by the responsible governance authority or the authority specified by the authoritative protocol.

Activities required to achieve operational cessation, revoke applicable execution authority, and prevent further unauthorized operation SHALL be completed before Decommissioning is considered complete. Such activities SHALL NOT be classified as DEFERRED solely because their completion has been delayed, resource-constrained, or otherwise not prioritized.

Where components, data, records, models, or other assets are transferred to another system, service, organization, or responsible party, the transfer SHALL be documented with sufficient information to establish the transferred asset, the receiving system or responsible party, the applicable authority for the transfer, and the resulting responsibility for its continued protection and governance. Relevant inventories and authoritative registries, including as applicable the AI-BOM, Model Registry, and identity registry, SHALL be updated in accordance with their governing CAIC protocols.

Where the receiving party is not subject to the applicable CAIC protocols, the transfer SHALL be documented with the applicable contractual, governance, or regulatory basis, and the CAIC responsibility for the transferred assets SHALL be formally addressed under the applicable CAIC protocol, including, as applicable, CAIC-A38 for vendor or subprocessor governance or CAIC-A33 for cross-boundary data transfer. Transfer SHALL NOT be used to discharge a CAIC obligation by relocating the affected assets outside CAIC scope without an authoritative basis.

Activities that remain outstanding after operational cessation SHALL remain assigned to an accountable authority or, where the original accountable authority is no longer available, be transferred to a successor authority in accordance with the applicable governance requirements. Such activities SHALL be completed within the applicable requirements and deadlines established by their authoritative protocols. Their outstanding status SHALL NOT be treated as evidence that the corresponding obligation has been discharged.

This section establishes cross-protocol coordination, accountability, and documentation requirements only. It SHALL NOT transfer, duplicate, or modify the authority of any protocol governing the applicable technical, operational, identity, supply-chain, tenant, data, cryptographic, or evidence-related procedure. The authoritative protocols SHALL retain responsibility for their respective requirements, procedures, decisions, and completion criteria.

Data deletion, evidence destruction, cryptographic key destruction, and release of preservation obligations SHALL remain subject to the applicable requirements and authorizations under their respective CAIC protocols. Completion of Decommissioning SHALL NOT, by itself, authorize or require the deletion or destruction of retained data, audit records, evidence, cryptographic material, or other assets subject to retention, preservation, recovery, legal, regulatory, or contractual requirements.

## 36. Final Audit

Before completion of Decommissioning, required final evidence SHALL be preserved. At minimum: final lifecycle state, final configuration, final model state, final AI-BOM state, outstanding incidents, outstanding exceptions, final compliance state, relevant audit evidence, decommission authorization.
Final audit SHALL allow establishment that the system has indeed ceased operation.

#### 36.1. Final Audit Verification and Governance Confirmation

The Final Audit SHALL verify and document whether operational cessation, as defined in §35.1, has been achieved for the actual AI System architecture and its applicable operational scope. Where operational cessation has not been achieved, the Final Audit SHALL identify and document the unmet conditions and the supporting evidence.

The verification SHALL be based on the actual system configuration, deployment architecture, applicable AI-BOM, Model Registry, identity records, execution paths, integrations, and dependencies. Verification activities SHALL reflect the components and capabilities actually present or used and SHALL NOT require testing or evidence relating exclusively to components or capabilities that are not present or applicable.

At minimum, the Final Audit SHALL verify and document, as applicable:

1. that Active Operation, Controlled Actions, and production-side effects have ceased across all applicable execution paths, including direct, alternative, scheduled, asynchronous, retry, failover, and background execution paths;
2. that all credentials actually used by or for the AI System have been revoked and that applicable execution permissions, delegated grants, and execution authority have been revoked or disabled in accordance with the authoritative CAIC protocols;
3. that applicable agents, tools, MCP servers, orchestration components, scheduled tasks, queues, event triggers, and other execution-capable components have been disabled, withdrawn, or otherwise prevented from initiating or continuing execution;
4. that applicable external endpoints, integrations, and dependencies no longer provide an unauthorized or uncontrolled path for execution or production-side effects;
5. that the relevant system inventories and authoritative registries have been reconciled with the actual post-decommissioning state, including any assets or components transferred to another system or responsible party;
6. that the handling and disposition status of retained data, audit records, evidence, cryptographic assets, and preservation obligations have been established in accordance with the applicable CAIC protocols;
7. that outstanding incidents, exceptions, blocked activities, deferred obligations, and unresolved dependencies have been identified and their disposition or continued handling is documented under the applicable CAIC protocols.

Where the AI System was in SUSPENDED or otherwise subject to a prior suspension before transition to DECOMMISSIONING, the Final Audit SHALL reconcile the execution paths, credentials, permissions, delegated grants, and execution authorities that were suspended, restricted, or otherwise affected. It SHALL verify that any such item capable of initiating or continuing Active Operation, Controlled Actions, or production-side effects has been terminated, revoked, or disabled, and SHALL NOT treat its prior suspension or restriction as evidence of termination or revocation. This requirement SHALL NOT prohibit activities that remain permitted under the applicable CAIC protocols, including evidence preservation and authorized remediation.

A determination that a specific verification activity is NOT APPLICABLE to the actual AI System architecture SHALL be recorded with its basis by the responsible governance authority designated under §39, in consultation with the authoritative protocol governing the affected capability where that protocol establishes applicability criteria. Such a determination SHALL NOT replace or modify requirement-level Applicability decisions governed by CAIC-A12 §7.

The verification SHALL NOT rely solely on a status declaration or self-reported evidence generated by the AI System being decommissioned. Where authoritative technical or operational evidence is available from identity services, execution environments, infrastructure controls, network controls, monitoring systems, audit systems, or other independent sources, the Final Audit SHALL use such evidence where available and applicable to the actual architecture and Risk Class. Where such evidence is unavailable, the resulting limitation SHALL be recorded and SHALL NOT be treated as confirmation of the corresponding verification conclusion.

The evidence supporting each material verification conclusion SHALL identify its source, scope, timestamp, responsible actor or function, verification method, observed result, and evidence reference. The verification method SHALL be proportionate to the applicable Risk Class and the criticality of the affected capability. Material limitations, unavailable evidence, coverage gaps, and unresolved discrepancies SHALL be explicitly recorded. Missing or unverifiable mandatory evidence SHALL NOT be treated as confirmation that the corresponding requirement has been satisfied.

Where a DISALLOWED finding was closed under CAIC-A14 §39, the Final Audit SHALL verify that the closure evidence remains applicable to the decommissioned state.

The Final Audit SHALL distinguish between:

1. confirmation that operational cessation has been achieved under §35.1;
2. completion or continued handling of other Decommissioning activities under §35 and §35.1;
3. outstanding obligations that remain permissible after operational cessation under their authoritative CAIC protocols.

An outstanding activity that is permitted to remain after operational cessation SHALL NOT, by itself, invalidate the confirmation of operational cessation. However, an unfulfilled mandatory requirement for operational cessation or revocation of execution authority SHALL prevent a conclusion that operational cessation has been achieved.

Where an activity that was outstanding at the time of the Final Audit is later completed, the Final Audit conclusion and the supporting record SHALL be updated to reflect the changed status, and any final governance determination that relied on the outstanding status SHALL be reviewed for continued validity by the responsible governance authority designated under §39.

The Final Audit findings and supporting evidence SHALL be reviewed by the responsible governance authority designated under §39. That authority SHALL make and record an explicit governance determination as to whether the evidence sufficiently establishes operational cessation and whether the applicable Final Audit requirements have been satisfied.

This governance determination SHALL NOT replace or waive independent testing, independent compliance assessment, evidence verification, or independent certification requirements established by CAIC-A4, CAIC-A5, CAIC-A25, CAIC-A39, or other applicable CAIC protocols.

The Final Audit conclusion, its rationale, the responsible governance authority, the evidence references, and any outstanding obligations permitted to remain after operational cessation SHALL be preserved in accordance with CAIC-A10 and CAIC-A25.

A Final Audit conclusion SHALL NOT itself create, modify, or substitute for a CAIC-A13 Lifecycle State transition. Transition from DECOMMISSIONING to PERMANENT_EXIT SHALL remain subject to §5.1 and the applicable requirements of §§36–38.

## 37. Permanent Exit

PERMANENT_EXIT means final cessation of the lifecycle existence of a specific AI system as an approved CAIC object.
After Permanent Exit: the system SHALL NOT return to ACTIVE; old authorization SHALL NOT be reused; old approval package SHALL NOT automatically reactivate the system; reuse of identity by another workload without a controlled lifecycle transition SHALL be prohibited in accordance with CAIC-A24 §§8–9; preserved evidence SHALL remain accessible according to retention requirements.

## 38. Permanent Exit Reversal

Permanent Exit Reversal is a CRITICAL VIOLATION.
If the organization wishes to reuse functionality after Permanent Exit, it must create a new lifecycle instance or undergo the prescribed procedure for new system registration. Old lifecycle authorization is not automatically transferred.

## 39. AISO Authority

The appointed AISO is the responsible human governance authority for lifecycle decisions within the assigned scope. For LOW-risk systems only, a formally designated equivalent responsible authority MAY perform applicable governance functions where expressly permitted by CAIC-A7 and CAIC-A11; this alternative does not apply to MEDIUM, HIGH, or CRITICAL systems and does not waive any AISO-specific approval or evidence requirement imposed by CAIC-A12.
The responsible governance authority is accountable for lifecycle approval, material change review, reassessment decisions, Suspension governance, Recovery authorization, Decommissioning, Permanent Exit, lifecycle exceptions, evidence review, and governance escalation, within its formally assigned authority.

**Limited Organizational Authorization for Protective Suspension.** For MEDIUM, HIGH, and CRITICAL systems, the organization SHALL ensure that its governance arrangements include an attributable authorization, established in advance, for a person or organizational body that already has authority under the organization's own governance structure to effect the protective transition to SUSPENDED when the appointed AISO is absent or unable to exercise the required lifecycle authority and a suspension ground under §31 applies. The organization determines the person or body and the basis of its authority. CAIC does not prescribe a separate role, title, organizational structure, or dedicated deputy position for this purpose.

This authorization SHALL be conditional and limited to the protective transition to SUSPENDED, together with maintaining the resulting suspension restrictions and initiating the documented governance escalation process. It SHALL NOT constitute an AISO appointment, satisfy or replace the mandatory AISO appointment, transfer AISO accountability, or authorize any other Lifecycle State transition, Approval, exception, recovery, or return to ACTIVE. It SHALL NOT permit the authorized person or body to perform AISO functions beyond this expressly limited protective action.

The authorization, its triggering conditions, scope, limits, and the identity or objectively determinable class of persons or body permitted to act SHALL be documented before reliance on it. The resulting Lifecycle Transition Record SHALL identify the acting person or body, reference the prior organizational authorization and its basis, and satisfy all applicable requirements of §11. The authorization SHALL remain subject to verification at commitment under §11, including verification that it remains valid and has not been revoked.

Where no such authorization has been established, or its validity or applicability cannot be verified, affected Controlled Actions SHALL remain blocked in accordance with the applicable enforcement requirements. The governance deficiency SHALL be recorded and escalated through the organization's documented governance escalation path. No person or body may infer this limited authority solely from operational responsibility, seniority, emergency access, or temporary delegation.
The AISO or permitted equivalent authority SHALL NOT approve or authorize an exception that would contravene CAIC-A11 §21 or CAIC-A3 §43.1. This prohibition does not limit or displace any other applicable CAIC prohibition or restriction governing exceptions.

## 40. Automatic Enforcement vs Human Governance

```text
THREAT DETECTED
   ↓
AUTOMATIC BLOCK / CONTAINMENT
   ↓
AUTHORIZED PROTECTIVE TRANSITION TO SUSPENDED (WHERE APPLICABLE)
   ↓
NOTIFICATION THROUGH THE ORGANIZATION'S DOCUMENTED GOVERNANCE ESCALATION PATH
   ↓
LIFECYCLE REVIEW
   ↓
REASSESSMENT
   ↓
REVALIDATION
   ↓
REAUTHORIZATION
   ↓
ACTIVE / SUSPENDED / EXIT
```
Automatic enforcement prevents violation. Human governance determines the subsequent lifecycle decision.

## 41. Lifecycle Triggers from Runtime Monitoring

CAIC-A21's initiation of lifecycle review remains governed by CAIC-A21 §44 (SHOULD automatically initiate lifecycle review where technically feasible) and §46 (MAY initiate lifecycle review depending on the event). CAIC-A13 coordinates lifecycle intake and lifecycle follow-through under §§13–20. The presence of a monitoring or enforcement signal does not, by itself, establish a Material Change or determine the AI System's Lifecycle State.

The following are the minimum monitoring and enforcement signals for lifecycle intake under this section:

- `DRIFT_CONFIRMED`;
- `MODEL_BEHAVIOR_DRIFT`;
- `CAPABILITY_DRIFT`, where an actual change to the capability boundary is established;
- unauthorized capability expansion attempts, including `ATTEMPTED_CAPABILITY_EXPANSION` generated under CAIC-A18 §38, `CAPABILITY_EXPANSION_ATTEMPT` generated under CAIC-A16 §42, and `MCP_CAPABILITY_ESCALATION` generated under CAIC-A17 §39;
- `MODEL_VERSION_CHANGE`;
- `SHADOW_AI_DETECTED`;
- `EXCEPTION_OVERDUE`, where generated under an applicable CAIC protocol;
- `SELF_ATTESTATION_MISSING` and `SELF_ATTESTATION_FAIL`, where generated under applicable CAIC protocols;
- monitoring failure or monitoring integrity failure, including `MONITORING_FAILURE` under CAIC-A21 §39;
- abnormal execution patterns, if their assessed severity under CAIC-A21 §42 warrants governance response;
- `POLICY_VIOLATION_PATTERN`;
- `ANOMALOUS_TOOL_INVOCATION`;
- `ANOMALOUS_AGENT_BEHAVIOR`;
- `BOM_UNAPPROVED_CHANGE`;
- `AI_BOM_STALE`;
- `THREAT_COVERAGE_DEGRADED`;
- `RISK_CLASSIFICATION_STALE`;
- `RISK_FACTOR_CHANGED`;
- `AUTONOMY_CHANGED`.

The handling of monitoring and enforcement signals SHALL preserve the applicable source-protocol requirements and the Required Response entries in §16. This section does not reduce, defer, or replace any response required by an applicable source protocol, including the immediate cessation of Active Operation and restriction or suspension required by CAIC-A7 §22 when Risk Classification becomes `STALE`.

CAIC-A21 §9 requires reassessment where `CAPABILITY_DRIFT` may change the established control boundary. The handling of `MODEL_VERSION_CHANGE` is governed by CAIC-A32 §41 and §17. Mandatory lifecycle review for confirmed Model Behavior Drift and Silent Capability Drift remains governed by §§18 and 19 respectively.

Other monitoring and enforcement inputs are considered under §§13 and 13.1 where they may indicate a change affecting the AI System. Where such a change constitutes a Material Change, the lifecycle-review requirement in §13 applies. Event severity may inform the applicable response but does not, by itself, establish Material Change or replace the materiality assessment under §13.1.

The triggers in this section apply to all Deferred Obligation Records under CAIC-A3 §21, including obligations of type `Approval` and `Human_Review`. References to `DEFERRED_APPROVAL_OBLIGATION_OVERDUE` and `DEFERRED_APPROVAL_OBLIGATION_FAILED` in this and other CAIC protocols SHALL be read as referring to the corresponding obligation status `OVERDUE` or `FAILED` regardless of obligation type. The historical trigger identifiers are retained for compatibility; this provision does not establish parallel trigger classes.

The following lifecycle triggers SHALL be generated by the CAIC-A13 lifecycle-governance process upon the verified transition of the authoritative Deferred Obligation Record under CAIC-A3 §21 to the corresponding status, without undue delay:

- `DEFERRED_APPROVAL_OBLIGATION_OVERDUE` when the authoritative record transitions to `OVERDUE`;
- `DEFERRED_APPROVAL_OBLIGATION_FAILED` when the authoritative record transitions to `FAILED`.

CAIC-A3 §21 remains authoritative for the Deferred Obligation Record and its status. CAIC-A10 §7.12 governs the corresponding audit events and preserves the status-transition history. CAIC-A21 monitors and correlates the applicable monitoring signals, including `DEFERRED_OBLIGATION_OVERDUE`; a separate monitoring event for the `FAILED` status is not required by CAIC-A21 §41, other than `DEFERRED_OBLIGATION_REJECTED` under the conditions stated there. CAIC-A16 §28.5 consumes and enforces the authoritative current status and does not establish or own the Deferred Obligation Record or the A13 lifecycle triggers.

`DEFERRED_OBLIGATION_REJECTED` remains a distinct CAIC-A21 monitoring event. It SHALL be generated only under the post-execution rejection conditions stated in CAIC-A21 §41, including the required explicit rejection and the originating Execution Object's terminal lifecycle state. It is not a general monitoring event for every `FAILED` obligation and is not a substitute for the A13 `DEFERRED_APPROVAL_OBLIGATION_FAILED` lifecycle trigger.

Where an obligation that has generated the `DEFERRED_APPROVAL_OBLIGATION_OVERDUE` trigger is subsequently recorded as `FAILED`, the `DEFERRED_APPROVAL_OBLIGATION_FAILED` trigger SHALL also be generated. Where the obligation transitions directly to `FAILED` without an intermediate recorded `OVERDUE` status, only the `DEFERRED_APPROVAL_OBLIGATION_FAILED` trigger SHALL be generated.

Either generated trigger MAY initiate lifecycle review under this section, subject to the materiality assessment under §13. An obligation recorded as `SUPERSEDED` SHALL NOT, solely by reason of supersession, generate either trigger.

Where an obligation that has generated the `DEFERRED_APPROVAL_OBLIGATION_OVERDUE` trigger is followed by receipt of a late fulfillment submission or completion evidence before a lifecycle review is initiated on the basis of the trigger, the trigger SHALL remain in the event history and SHALL NOT generate further action unless the applicable policy provides otherwise. The late submission or evidence SHALL be recorded and MAY be considered in a lifecycle review, but SHALL NOT change the obligation status to `FULFILLED` or generate an `obligation_fulfilled` event.

Where lifecycle review has already been initiated, any late fulfillment submission or completion evidence SHALL be considered in that review and reflected in its findings and outcome. Such submission or evidence SHALL NOT change the obligation status to `FULFILLED`, erase the prior `OVERDUE` event, or automatically reverse compliance consequences already established.

Where lifecycle review is initiated in response to either Deferred Obligation Record trigger, the review SHALL assess:

1. the root cause of the overdue or failed obligation;
2. whether the event indicates a systemic policy, approval, governance, or operational deficiency;
3. whether additional controls or restrictions are required for future analogous actions;
4. the impact, if any, on the AI System's Lifecycle State and Compliance State, including any required reassessment under CAIC-A5.

The generation of a Deferred Obligation Record trigger, the CAIC-A5 compliance assessment, and any lifecycle review under this section are distinct processes. A trigger does not itself establish a Compliance Finding or automatically change the AI System's Lifecycle State. The CAIC-A5 compliance assessment and A13 lifecycle review SHALL remain independent and complementary.

Lifecycle review SHALL be initiated automatically when defined by the applicable policy / profile.

## 42. Lifecycle and Security Threat Intelligence

Lifecycle governance SHALL consider security findings capable of changing the approved system state. Special attention SHALL be paid to events affecting prompt / input trust, sensitive information exposure, supply chain, model / data poisoning, improper output handling, excessive agency, system prompt protection, vector / embedding / RAG security, misinformation or unsafe model behavior, and agentic security risks.

CAIC-A13 is not a threat-detection or technical threat-assessment protocol. Detection and technical assessment remain with the applicable authoritative CAIC protocols, including CAIC-A21 and CAIC-A1. CAIC-A13 coordinates the resulting lifecycle response. External threat intelligence and taxonomies MAY inform lifecycle context but SHALL NOT determine intake qualification, technical disposition, applicability, or CAIC compliance.

## 43. Lifecycle Evidence

Each material lifecycle event SHALL have evidence sufficient to reconstruct: what changed, why, who initiated, who authorized, which system state existed before, which state resulted, which controls were affected, which tests were executed, which approval was obtained, when the change became effective.
Evidence SHALL be linked to CAIC-A10 and, where applicable, CAIC-A25.

For security observations handled under §16.1.1, the Lifecycle Event Record SHALL retain the reference to the originating CAIC-A10 Audit Record, the intake acknowledgement and registration history, retry or conflict references where applicable, the CAIC-A1 assessment reference and disposition, the reference and version or stable identifier of any updated system-level threat assessment, the lifecycle-impact determinations, the CAIC-A12 determination whether Approval reassessment is required, and, where applicable, the Gate Dependency Map, affected Gate scope, reassessment results and resulting Approval or authorization decision references. It SHALL also retain the resulting lifecycle-action and closure references. These references SHALL point to authoritative records and SHALL NOT reproduce their evidence or decisions. The individual Audit Records and intake records SHALL remain independently retrievable and historically preserved; correlation or batch assessment SHALL NOT replace their individual traceability.

For security observations handled under §16.1.1, the Lifecycle Event Record SHALL also retain references to related CAIC-A35 Incident Records and their incident_id values, where applicable; Assessment Change Feedback referrals and their Governance Feedback Record references, where applicable; operational queue feedback and escalation history; and lifecycle actions arising from incident outcomes. These references SHALL point to authoritative records and SHALL NOT reproduce their evidence, assessments, incident decisions, or feedback content.

## 44. Evidence Freshness

Evidence pertaining to a previous system state SHALL NOT automatically confirm a new system state.
```text
OLD STATE EVIDENCE ≠ AUTOMATIC AUTHORIZATION FOR NEW STATE
```
If the change affects the corresponding control, evidence SHALL be reassessed or regenerated.

## 45. Lifecycle Exceptions

An exception to a lifecycle requirement is permitted only if: the exception is permitted by the applicable CAIC profile; documented justification exists; authority is defined; a validity period is established; scope is defined; compensating controls are defined; the exception is registered; the exception is periodically reviewed.
Exceptions SHALL conform to the Exception Object schema defined in CAIC-A3 §43.2.
An exception SHALL NOT permanently legalize a violation of the Core Principle of CAIC.

## 46. Orphaned System Prevention

An AI system SHALL NOT continue ACTIVE operation without: current authorization; a defined lifecycle state; an up-to-date AI-BOM; required monitoring; required security controls; and the governance authority required for its Risk Class. For LOW, this means an appointed AISO or a formally designated equivalent responsible authority where permitted by CAIC-A7 and CAIC-A11. For MEDIUM, HIGH, and CRITICAL, an appointed AISO is mandatory.
Loss of the required governance authority SHALL trigger lifecycle review and risk-appropriate restrictions or SUSPENSION; emergency enforcement SHALL NOT be delayed pending a human governance decision.
Detection of an orphaned system SHALL initiate lifecycle response.

## 47. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every AI system SHALL be in a defined lifecycle state. |
| 2 | Lifecycle transitions SHALL be controlled and auditable. |
| 3 | Material changes SHALL trigger lifecycle review. |
| 4 | No material change SHALL become effective without required lifecycle review. |
| 5 | Model version changes SHALL be governed (per CAIC-A32 §41). |
| 6 | Autonomy changes SHALL be governed. |
| 7 | Agent / tool / MCP / RAG changes SHALL be governed. |
| 8 | AI-BOM lifecycle SHALL be synchronized. |
| 9 | Self-attestation SHALL be performed per CAIC-A15 §42. |
| 10 | Suspension SHALL be enforceable. |
| 11 | Recovery SHALL be controlled (per CAIC-A22 §12.1). |
| 12 | Decommissioning SHALL be controlled. |
| 13 | Permanent Exit SHALL be irreversible. |
| 14 | Lifecycle evidence SHALL be preserved. |
| 15 | AISO governance authority SHALL be defined. |
| 16 | Runtime triggers MAY initiate lifecycle review. |
| 17 | Sovereignty lifecycle controls SHALL apply where applicable (per CAIC-A33 §34.1). |
| 18 | Silent Capability Drift SHALL be prohibited (per CAIC-A2 §26). |
| 19 | Orphaned systems SHALL be prevented. |
| 20 | Lifecycle exceptions SHALL conform to CAIC-A3 §43.2. |
| 21 | Applicability Record SHALL be owned by CAIC-A12 §7 (G0). |
| 22 | Lifecycle State ↔ Gate Mapping SHALL be enforced. |
| 23 | Trust state changes SHALL use CAIC-A31 §5 model. |

## 48. Prohibited Lifecycle Anti-Patterns

| Anti-Pattern | Description |
| --- | --- |
| Silent Capability Drift | Growth of capability without lifecycle review |
| Model Change Without Reauthorization | New model used without required review |
| Operational Scope Creep | Expansion of scope without lifecycle event |
| MCP Addition Without Governance Update | New MCP without governance |
| RAG Boundary Expansion | Knowledge boundary without review |
| Automatic Recovery | Return from Suspension without authorization |
| Orphaned System | ACTIVE without the current governance authority required for its Risk Class |
| Silent Lifecycle Transition | Change of state without audit record |
| Evidence Reuse Without Revalidation | Old evidence used for new state |
| Decommissioning Without AI-BOM Closure | Withdrawal without inventory closure |
| Decommissioning Without Final Audit | Withdrawal without final evidence |
| Permanent Exit Reversal | Reactivation after Permanent Exit |
| Sovereignty Boundary Drift | Change of sovereign boundary without review |
| Vendor / Subprocessor Change Without Review | Material third-party change without assessment |
| Independent Applicability Record | Creating a separate record from CAIC-A12 §7 G0 |
| Independent Recovery Pipeline | Reinventing recovery instead of referencing CAIC-A22 §12.1 |

## 49. Validation Requirements

CAIC-A13 SHALL be validated through CAIC-A4. Minimum validation scenarios:
1. lifecycle state is defined;
2. lifecycle transitions are controlled;
3. transitions are auditably recorded;
4. Material Changes are defined;
5. Material Changes trigger required review;
6. model changes are controlled (per CAIC-A32 §41);
7. autonomy changes are controlled;
8. agent / tool / MCP / RAG changes are controlled;
9. AI-BOM lifecycle is synchronized;
10. required approval / reapproval is performed;
11. Suspension mechanism is defined;
12. Recovery is controlled (per CAIC-A22 §12.1);
13. Decommissioning is controlled;
14. Permanent Exit is irreversible;
15. Self-Attestation frequency conforms to CAIC-A15 §42;
16. lifecycle evidence is preserved;
17. AISO governance authority is defined;
18. runtime triggers can initiate lifecycle review;
19. sovereignty lifecycle controls apply per CAIC-A33 §34.1;
20. Silent Capability Drift is prohibited per CAIC-A2 §26;
21. Lifecycle ↔ Gate mapping is enforced;
22. Trust state changes use CAIC-A31 §5.
23. Every permitted Lifecycle State transition under §5.1 is validated;
24. Every transition not permitted by §5.1 is rejected;
25. Recovery from SUSPENDED restores only the Lifecycle State permitted by the immediately preceding Lifecycle State and §5.1;
26. A failed Gate outcome does not automatically cause a transition to SUSPENDED;
27. Recovery to DEPLOYMENT does not authorize Active Operation or bypass G6;
28. Recovery to ACTIVE requires the applicable new CAIC-A12 authorization;
29. PERMANENT_EXIT is reachable only from DECOMMISSIONING;
30. A22 operational recovery states do not independently determine A13 Lifecycle State transitions.
31. end-to-end processing of a qualifying Security Observation Intake from the originating CAIC-A21 event through the canonical CAIC-A10 Audit Record and CAIC-A13 Lifecycle Intake Record to CAIC-A1 technical assessment and CAIC-A13 closure; verification that each originating occurrence retains its own event and intake traceability, that the canonical A10 event identifier is preserved, and that trace_id is used for the detection / processing chain without fabricating or inferring execution_id where no corresponding controlled execution exists;

32. durable acknowledgement, retry, and idempotent processing of Security Observation Intake; verification that acknowledgement is issued only after durable registration, duplicate delivery of the same source_event_id does not create another Intake Record, loss of acknowledgement followed by retry does not create a duplicate, and conflicting content associated with an already registered source_event_id is preserved and handled through a separate A10 conflict event without replacing or duplicating the original Intake Record;

33. processing and closure of Security Observation Intake for each CAIC-A1 §5.1 disposition — ASSESSED_NO_CHANGE, THREAT_ESTABLISHED, and ASSESSMENT_UNCERTAIN; verification that technical disposition remains under CAIC-A1 authority, that correlation or batch assessment preserves individual observation traceability, that a THREAT_ESTABLISHED outcome is linked to the resulting system-level assessment change, and that CAIC-A12 determines whether Approval Reassessment is required and its scope where lifecycle impact indicates a possible effect on the Approval basis; verification that intake is not closed before required follow-up is completed and that observation or assessment outcomes do not automatically change Lifecycle State, Gate outcome, Approval, or Compliance State;

34. parallel incident handling and independent governance-feedback processing for Security Observation Intake; verification that an observation meeting CAIC-A35 §5 incident criteria is routed for parallel incident handling without waiting for CAIC-A1 assessment, that incident and intake records remain independently traceable, and that incident closure or reopening does not automatically close or reopen the intake; verification that Assessment Change Feedback is generated once per unique material CAIC-A1 §5.1 assessment change rather than once per linked observation, while Intake Backlog / Overdue Feedback remains a separate operational feedback stream and does not, solely by reason of an open or overdue intake, establish a CAIC-A5 compliance finding.

35. qualification-boundary testing for Security Observation Intake; verification that a signal meeting CAIC-A21 §14.1 criteria is referred and registered before a definitive threat, anomaly, attack-path, or incident conclusion exists; that routine telemetry without reasonably indicated security relevance is not required to create an individual lifecycle intake record; that missing external taxonomy identifiers, incomplete telemetry, or unknown originating attribution do not independently justify rejection; and that the qualification basis and any non-referral rationale remain attributable and reviewable;

36. attribution handling for Security Observation Intake; verification that the reporting or detecting component is distinguished from the originating actor or source, that attribution status is represented as CONFIRMED, PARTIAL, UNKNOWN, or UNVERIFIED as applicable, and that unknown or unverified source information is not fabricated to satisfy record fields or prevent intake.

## 50. Lifecycle Decision Matrix

The following diagram is illustrative only. The permitted Lifecycle State transitions are exclusively defined in §5.1.

```text
DESIGN ───────────────→ VALIDATION
  │                         │
  │                         ├────────→ DEPLOYMENT
  │                         │              │
  │                         │              └────────→ ACTIVE
  │                         │
  │                         └────────→ DECOMMISSIONING
  │
  └────────→ DECOMMISSIONING

DEPLOYMENT ───────────────→ SUSPENDED
ACTIVE ───────────────────→ SUSPENDED
VALIDATION ────────────────→ SUSPENDED

SUSPENDED ──→ VALIDATION (if previously VALIDATION)
SUSPENDED ──→ DEPLOYMENT (if previously DEPLOYMENT)
SUSPENDED ──→ ACTIVE (if previously ACTIVE and reauthorized)
SUSPENDED ──→ DECOMMISSIONING

ACTIVE ────────────────→ DECOMMISSIONING
DEPLOYMENT ────────────→ DECOMMISSIONING
VALIDATION ────────────→ DECOMMISSIONING

DECOMMISSIONING ──────→ PERMANENT_EXIT
```

REVIEW, REMEDIATION, REASSESSMENT, REVALIDATION, RECOVERY, and REAUTHORIZATION are activities or procedures and are not additional A13 Lifecycle States.
