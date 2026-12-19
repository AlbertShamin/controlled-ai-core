# CAIC-A35 — AI Incident Response

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A35 defines the normative requirements for detection, classification, containment, investigation, remediation, recovery coordination, and closure of incidents affecting AI systems.

CAIC-A35 ensures that material AI incidents are handled in a controlled, attributable, evidence-preserving, and fail-secure manner.

### 1.1 Normative Terms Used in This Document

For self-contained reading of CAIC-A35, the following terms are used with the meaning defined below.

| Term | Working definition |
| --- | --- |
| Incident | The condition defined in §5. |
| Incident State Machine | The state machine defined in §12. |
| Event / Alert / Incident | The three-tier incident-response model in §6; maps to the five-stage detection progression in CAIC-A21 §14. |
| Recovery Coordination | The A35↔A22 boundary defined in §28 / §28.1. |
| Threat / Attack-Path Characterization | CAIC-native investigation characterization defined in §24. |
| No Single Point of Security | The invariant defined in CAIC-A11 §38, applied in §42. |
| Governance Feedback Record | The record defined in CAIC-A5 §45, referenced in §44. |
| Sovereignty Domains | The canonical domains defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A35 applies to incidents involving: AI models; AI workloads; agents and sub-agents; orchestration; MCP services and tools; RAG and knowledge systems; data; identities and credentials; policies; execution environments; networks; supply-chain components; external AI services; human oversight; audit and evidence infrastructure.

CAIC-A35 applies to cloud, hybrid, on-premise, local, edge, air-gapped, and sovereign deployments.

## 3. Architectural Role

CAIC-A35 is the CAIC authority for incident-response management.

CAIC-A35 does not replace: CAIC-A6 (Emergency Control); CAIC-A16 (Runtime Security Layer); CAIC-A21 (Runtime Behavior Monitoring); CAIC-A22 (Runtime Recovery); CAIC-A25 (Evidence & Cryptographic Integrity); CAIC-A26 (Resilience); CAIC-A34 (Human Oversight); CAIC-A36 (Business Continuity).

```text
CAIC-A21 Detection
      ↓
CAIC-A35 Incident Response
      ↓
CAIC-A6 Emergency Control — where required
      ↓
Containment / Investigation / Remediation
      ↓
CAIC-A22 Recovery
      ↓
CAIC-A4 Re-validation
      ↓
Governance / Compliance Restoration
```

## 4. Fundamental Principles

- Risk-Based Response — Incident response is proportionate to risk.

- Attributable — Incident actions are attributable.

- Evidence-Preserving — Evidence is preserved.

- Independently Enforceable — Response does not depend on AI cooperation.

- Fail-Secure — Uncontrolled execution is stopped.

- Resistant to AI Manipulation — AI cannot manipulate incident response.

- Auditable — Incident lifecycle is auditable.

- Integrated with Governance — Incidents feed into governance (per CAIC-A5 §45).

- Reference-Not-Restate — Where a state machine, invariant, or mechanism is authoritatively defined in another CAIC protocol (CAIC-A5 §45, CAIC-A11 §38, CAIC-A16 §49, CAIC-A21 §14–§15 / §§16–§18 / §60, CAIC-A22 §22 / §12.1, CAIC-A30 §34, CAIC-A31 §5, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49). Threat and attack-path investigation SHALL use the CAIC-native characterization defined in §24; external taxonomies remain supplementary under that section.

Safety and security SHALL take priority over uninterrupted availability.

## 5. Incident Definition

An AI Incident is an event or confirmed condition that: violates a mandatory CAIC control; creates unauthorized capability or execution; compromises confidentiality, integrity, or availability; compromises identity or authorization; causes or threatens material safety impact; causes material privacy or data exposure; compromises a model, agent, tool, or supply-chain component; creates material policy or sovereignty violation; compromises evidence integrity; materially undermines AI governance.

## 6. Event, Alert, and Incident

The implementation SHALL distinguish:

| Term | Description |
| --- | --- |
| Event | An observable occurrence. |
| Alert | A security or operational signal requiring evaluation. |
| Incident | A confirmed or sufficiently probable condition requiring coordinated response. |

### 6.1 Mapping to CAIC-A21 Five-Stage Detection Progression

This three-tier model is the incident-response-facing simplification of the five-stage detection progression defined in CAIC-A21 §14:

| A35 term (this section) | CAIC-A21 §14 detection stage(s) |
| --- | --- |
| Event | OBSERVATION + ANOMALY |
| Alert | ANALYSIS + SECURITY EVENT |
| Incident | INCIDENT |

This protocol does not introduce an independent severity hierarchy. CAIC-A21 §14 remains the canonical owner of the five-stage detection progression. CAIC-A21 §15 separately defines the four-stage threat-management lifecycle: PREVENTION → DETECTION → RESPONSE → EVIDENCE.

CAIC-A21 may generate detection signals. CAIC-A35 manages the incident lifecycle.

An AI model SHALL NOT independently determine that a material event is harmless where independent assessment is required.

## 7. Incident Detection

Incident signals MAY originate from: CAIC-A21; CAIC-A16; CAIC-A17; CAIC-A18; CAIC-A19; CAIC-A20; CAIC-A22; CAIC-A24; CAIC-A25; CAIC-A30; CAIC-A31; CAIC-A32; CAIC-A33; CAIC-A34; CAIC-A40; CAIC-A41; human reports; external notifications; security testing; threat intelligence.

Where a Security Observation referred under CAIC-A21 §14.2, or a qualifying security observation referred by another applicable CAIC protocol, contains indicators that reasonably suggest that one or more criteria in §5 may be met, it SHALL be submitted to CAIC-A35 for independent incident triage. The referral SHALL NOT depend on a prior CAIC-A1 technical threat disposition and SHALL NOT itself establish that an incident exists. CAIC-A35 SHALL assess the available information under this protocol's incident identification and classification requirements and record its triage outcome. Where the criteria in §5 are not met, the observation remains subject to its separate CAIC-A13 lifecycle intake and any other applicable security assessment.

The referring protocol SHALL preserve the originating event and trace references and provide available evidence and known limitations. Where a CAIC-A13 Intake Record exists, the resulting Incident Record SHALL be linked to its `intake_record_id` under §8. The incident triage and response process SHALL NOT replace, merge, or close the originating Audit Record or Lifecycle Intake Record.

A CAIC-A22 Security-Relevant Recovery Failure Handoff SHALL be submitted to CAIC-A35 for incident triage in accordance with §§13 and 39. Receipt of a handoff SHALL NOT itself establish that an Incident exists.

Each handoff SHALL be triaged independently of whether an Incident has already been declared. Where the handoff relates to an existing Incident, CAIC-A35 SHALL associate it with that Incident rather than create a duplicate Incident solely because a new recovery failure has been reported.

The handoff's `routing_risk_class` and `risk_class_unavailable` values SHALL be preserved in the triage record. An unavailable risk classification SHALL NOT be treated as grounds to reduce triage priority.

Critical incident detection SHALL NOT depend solely on AI self-reporting.

## 8. Incident Identification

Every material incident SHALL receive a unique incident_id.

Where available, the incident SHALL be linked to: event_id; trace_id; decision_trace_id; execution_id; transaction_id; affected workload identity; affected model/version; affected agent; affected tenant.

Where an incident is associated with a CAIC-A13 security observation intake, the Incident Record SHALL reference the corresponding `intake_record_id` value or values. The relationship between Incident Records and Lifecycle Event Records MAY be one-to-many or many-to-one. Such linkage SHALL NOT merge, replace, or alter either authoritative record.

An Incident Record associated with one or more CAIC-A22 recovery failure handoffs SHALL reference the corresponding `recovery_handoff_id` value or values and the associated `RECOVERY_FAILURE_HANDOFF_TRIAGE` Audit Record `event_id` value or values.

Where multiple recovery failure handoffs relate to the same Incident, they SHALL be associated with the existing Incident Record. A new Incident SHALL NOT be created solely to represent an additional handoff relating to that Incident.

The association between a Recovery Object and an Incident declared after the Recovery Object was created SHALL be established through the applicable CAIC-A35 `RECOVERY_FAILURE_HANDOFF_TRIAGE` Audit Record. This association does not require modification of the original CAIC-A22 handoff Audit Record.

## 9. Incident Classification

Incidents SHALL be classified according to applicable categories, including: SECURITY; SAFETY; PRIVACY; DATA; IDENTITY; AUTHORIZATION; POLICY; MODEL; AGENT; MCP/TOOL; RAG; SUPPLY_CHAIN; NETWORK; SOVEREIGNTY; AVAILABILITY; INTEGRITY; HUMAN_OVERSIGHT; COMPLIANCE.

Multiple categories MAY apply.

## 10. Incident Severity

The standard SHALL support at least: LOW; MEDIUM; HIGH; CRITICAL.

Severity SHALL consider: actual and potential impact; autonomy level; affected data; affected tenants; external effects; reversibility; persistence; safety implications; security implications; regulatory impact; sovereignty impact; evidence integrity; cascading impact.

## 11. Critical Incident Conditions

An incident SHOULD be treated as CRITICAL where it involves, for example: uncontrolled high-impact execution; critical security-control bypass; critical identity compromise; unauthorized autonomous external effects; material safety violation; significant protected-data exfiltration; critical supply-chain compromise; integrity failure affecting authorization; compromise of emergency controls; material compromise of core audit/evidence integrity.

## 12. Incident State Machine

CAIC-A35 SHALL support a controlled lifecycle:

```text
DETECTED
   ↓
TRIAGED
   ↓
CONFIRMED
   ↓
CONTAINING
   ↓
CONTAINED
   ↓
INVESTIGATING
   ↓
REMEDIATING
   ↓
RECOVERY_PENDING
   ↓
RECOVERED
   ↓
VALIDATED
   ↓
CLOSED
```

The implementation MAY additionally support: FALSE_POSITIVE; DUPLICATE; ESCALATED; REOPENED.

Unauthorized state transitions SHALL be prevented.

Intersection with CAIC-A22 Recovery State. The RECOVERY_PENDING → RECOVERED transition (this section) SHALL be understood as encompassing the applicable CAIC-A22 §22 technical recovery sequence through REACTIVATION and return to OPERATIONAL (new). A35 SHALL enter RECOVERED only after that technical sequence has completed. A35's single transition is a coarse-grained view of that finer-grained process; it does not define an independent recovery mechanism.

## 13. Initial Triage

Triage SHALL determine, where possible: affected systems; affected components; incident category; severity; scope; current execution state; affected data; affected identity; external effects; containment urgency; evidence status.

Each CAIC-A22 recovery failure handoff SHALL receive a triage record with `triage_status` set to `PENDING` or `COMPLETED`.

A `PENDING` triage record SHALL NOT contain a `triage_outcome`. A `COMPLETED` triage record SHALL contain exactly one of the following outcomes:

- `INCIDENT_DECLARED` — a new Incident is declared and its `incident_id` is recorded;
- `ASSOCIATED_WITH_EXISTING_INCIDENT` — the handoff is associated with an already declared Incident and its `incident_id` is recorded;
- `NO_INCIDENT` — the available information does not establish that an Incident exists; `incident_id` SHALL be null.

The `incident_id` field SHALL be present and nullable in every triage record. It SHALL be null while triage is PENDING and where the completed outcome is `NO_INCIDENT`. It SHALL contain the applicable Incident identifier for either `INCIDENT_DECLARED` or `ASSOCIATED_WITH_EXISTING_INCIDENT`.

Triage SHALL be completed within the maximum time limit established for the applicable `routing_risk_class` in the organization's documented incident response requirements. Where the organization has not established a documented maximum triage interval for the applicable Risk Class, CAIC-A35 SHALL apply the following conservative defaults:

- HIGH or CRITICAL `routing_risk_class`: maximum triage interval not exceeding 1 hour from recorded receipt;
- MEDIUM: not exceeding 8 hours;
- LOW: not exceeding 24 hours.

An organization MAY establish stricter intervals. It SHALL NOT establish intervals longer than the conservative defaults above without documented rationale approved by the applicable governance authority and preserved in audit evidence. Any such approval SHALL identify the specific maximum interval and an expiry or mandatory review date; an indefinite exception SHALL NOT be permitted.

The maximum triage interval SHALL be measured from the moment CAIC-A35 receives the originating CAIC-A22 handoff. The receipt timestamp SHALL represent the actual time of receipt, not the later time when the triage record is created or triage activity begins. Any delay between receipt and creation of the triage record SHALL count toward the maximum triage interval.

The deadline, its governing policy reference, and any deadline exception or escalation SHALL be recorded.

Where `risk_class_unavailable` is true, triage SHALL NOT assign a lower priority on that basis. The conservative `routing_risk_class` supplied by CAIC-A22 SHALL be used for deadline and escalation purposes.

An overdue PENDING triage SHALL be escalated in accordance with the documented escalation path. Escalation SHALL NOT silently convert PENDING into a completed outcome.

A completed triage decision SHALL NOT be changed by modifying its Audit Record. Any subsequent revision SHALL be recorded as a new immutable triage Audit Record linked to the preceding decision through `parent_triage_event_id`. The new record supersedes the preceding decision for purposes of determining the current triage outcome; the preceding record remains preserved as historical evidence.

For the initial PENDING record, `parent_triage_event_id` SHALL be null. A subsequent record completing or revising triage SHALL identify the immediately preceding triage event through `parent_triage_event_id`. The reference SHALL resolve to an existing triage Audit Record for the same `recovery_handoff_id`.

For a given `recovery_handoff_id`, the triage record chain SHALL be linear. `parent_triage_event_id` SHALL reference the unique immediately preceding record in that chain.

A triage record whose `parent_triage_event_id` does not resolve to a record with matching `recovery_handoff_id` SHALL be treated as a schema-validation failure.

Two distinct triage records for the same `recovery_handoff_id` referencing the same `parent_triage_event_id` SHALL be treated as a branching violation and a data-integrity failure.

A `NO_INCIDENT` outcome SHALL NOT resolve the reported recovery failure, establish that recovery prerequisites are satisfied, authorize recovery, or permit resumption of Active Operation. Recovery readiness and technical recovery remain subject to the applicable requirements of this protocol and CAIC-A22.

The determination not to declare an Incident (`NO_INCIDENT`) is an incident determination for purposes of the separation of duties requirements in §34. Those existing requirements apply without creating an additional authority role.

## 14. Immediate Containment

Where continued execution presents unacceptable risk, containment SHALL begin without unnecessary delay.

Containment MAY include: blocking new requests; restricting autonomy; blocking actions; terminating agents; isolating workloads; blocking network communication; revoking identities; rotating credentials; suspending models; quarantining data; disabling tools/MCP; activating CAIC-A6.

## 15. Emergency Response

CAIC-A6 SHALL take priority where immediate termination is required.

Incident-response procedures SHALL NOT delay emergency shutdown where delay could increase material harm.

Emergency containment SHALL remain independently enforceable from model cooperation.

## 16. Runtime Containment

CAIC-A16 SHALL enforce applicable containment decisions.

CAIC-A35 SHALL NOT rely on: model instructions; prompts; natural-language requests; agent cooperation — as the sole mechanism for stopping compromised execution.

## 17. Execution Authorization Invalidation

Where an incident invalidates the conditions under which execution was authorized: affected Execution Contracts SHALL be invalidated; Runtime Bindings MAY be revoked; pending actions SHALL be blocked or reassessed; further execution SHALL require new valid authorization.

CAIC-A23 governs execution binding.

## 18. Component-Specific Containment

Where applicable, containment in the following domains SHALL follow the indicated authoritative protocol:

| Domain | Authority |
| --- | --- |
| Identity | CAIC-A24 / CAIC-A27 SHALL govern identity restriction, revocation, and re-attestation. |
| Credentials | CAIC-A30 §34 (Compromised Credentials workflow) SHALL govern credential revocation and rotation. |
| Model | CAIC-A32 §§15 and 43 SHALL govern model suspension and reactivation/revalidation; material model version changes SHALL follow the canonical workflow in CAIC-A32 §41. |
| Agent | CAIC-A18 / CAIC-A27 SHALL govern agent restriction and trust revocation. |
| MCP/Tool | CAIC-A17 SHALL govern tool and MCP containment. |
| RAG/Data | CAIC-A19 / CAIC-A33 SHALL govern source, retrieval, index, and data containment. |
| Supply Chain | CAIC-A31 §5 (Trust State) SHALL govern artifact and dependency trust revocation; trust state transitions to REVOKED or COMPROMISED are irreversible under the same artifact identity. |
| Network | CAIC-A41 SHALL govern network and egress containment. |
| Isolation | CAIC-A40 SHALL provide applicable execution isolation; isolation-environment COMPROMISED state is irreversible under the same environment identity (per CAIC-A40 §47.1). |

Canonical-source note. The A30 §34 and A31 §5 references are the canonical workflows for their respective domains. CAIC-A35 does not restate them; it delegates containment execution to those canonical sources.

## 19. Tenant Containment

For multi-tenant systems: affected tenant scope SHALL be identified; tenant boundaries SHALL remain effective; containment SHALL be scoped as narrowly as safely possible; cross-tenant investigation access SHALL require authorization; tenant-specific evidence SHALL remain separated.

CAIC-A29 SHALL govern tenant isolation.

## 20. Sovereignty Containment

Where an incident affects sovereignty requirements, containment SHALL preserve the applicable controls defined by the ten Sovereignty Domains in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to incident-containment context.

Applied domains include:

- data residency;
- processing location;
- administrative authority;
- key-control boundaries;
- network boundaries;
- external-provider restrictions.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to incident containment.

Containment SHALL NOT create a second sovereignty violation.

## 21. Evidence Preservation

Relevant evidence SHALL be preserved.

Evidence MAY include: runtime events; policy decisions; execution contracts; identities; model versions; agent activity; tool/MCP calls; RAG retrievals; network events; security alerts; configuration; human decisions; cryptographic proofs.

CAIC-A10 provides audit architecture and CAIC-A25 provides evidence integrity.

## 22. Evidence Integrity

Original incident evidence SHALL remain protected against unauthorized modification or deletion.

If evidence is transformed for analysis, the original SHALL remain preserved where technically and legally possible.

If integrity cannot be established, evidence SHALL be marked UNVERIFIED.

Unverified evidence SHALL NOT silently be treated as trustworthy evidence.

Cross-domain reference. This is the incident-domain instance of the Trusted Last-Known State principle defined in CAIC-A25 §46 (Evidence Compromise). Both apply the same underlying rule — evidence that cannot be verified is not trusted — to different lifecycle stages.

## 23. Investigation

Investigation SHALL establish, where possible: what occurred; when it occurred; which component was affected; which identity acted; which policy applied; which model/version was involved; which agent/tool/MCP/RAG components were involved; what external effects occurred; what data was affected; what controls failed; how containment was achieved.

## 24. AI-Specific Attack Analysis

Investigation of an AI-related security incident SHALL characterize the relevant threat, attack path, or adversarial behavior in CAIC-native terms, to the extent supported by available evidence.

The characterization SHALL consider, where applicable and reasonably ascertainable:

- affected AI System, components, models, agents, tools, MCP services, RAG components, data, and dependencies;
- entry point, attack vector, relevant trust boundaries, and affected execution or interaction paths;
- observed adversarial inputs, actions, behavior, and sequence of events;
- exploited or potentially exploited weaknesses, assumptions, and control failures;
- intended or reasonably inferred attacker objective and capability;
- actual or potential effects, including unauthorized access, disclosure, modification, execution, delegation, or other security-relevant consequences;
- applicable prevention, detection, response, and evidence functions and their control owners;
- uncertainty, evidence limitations, and unresolved aspects of the attack analysis.

Where the threat or attack path has been assessed under CAIC-A1 §5.1, the investigation SHALL reference the relevant assessment identifier and version, where available. Incident investigation SHALL NOT replace or independently amend the authoritative system-level threat assessment owned by CAIC-A1.

Investigation completeness and incident characterization SHALL be based on available evidence and the CAIC-native threat and attack-path characterization defined in this section. No external taxonomy, catalogue, identifier, or classification is required.

Threat characterization SHALL support investigation and control improvement and SHALL NOT replace CAIC authorization logic or the authoritative responsibilities of the applicable CAIC protocols.

## 25. Root Cause Analysis

HIGH and CRITICAL incidents SHALL undergo documented Root Cause Analysis.

The analysis SHOULD distinguish: initiating cause; enabling conditions; control failure; detection failure; containment failure; governance failure; human-factor contribution; architectural weakness; residual risk.

The investigation SHALL NOT automatically attribute an incident solely to the AI model when the underlying cause is architectural, procedural, or infrastructural.

## 26. Containment Verification

An incident SHALL NOT be considered CONTAINED solely because an operator believes the threat has stopped.

Containment SHALL be verified against the relevant attack or failure path.

Where required, verification SHALL demonstrate that the affected path can no longer produce the prohibited effect.

## 27. Eradication and Remediation

Remediation SHALL address the underlying cause and material enabling conditions.

Actions MAY include: patching; configuration correction; policy correction; credential rotation; identity revocation; model replacement; agent replacement; dependency replacement; data/index restoration; network restriction; isolation strengthening; additional security controls.

Automatic remediation SHALL NOT bypass applicable verification or approval requirements.

## 28. Recovery Coordination

CAIC-A35 determines whether the incident is ready for recovery.

CAIC-A22 performs the technical recovery process.

CAIC-A35 SHALL NOT duplicate CAIC-A22 recovery procedures.

Formal entry into the CAIC-A22 Recovery Workflow SHALL NOT occur until incident containment is confirmed and maintained; required evidence preservation and audit continuity are established; immediate containment and remediation actions necessary to make recovery safe have been completed; and the applicable recovery-readiness determination and authorization are recorded.

Identity, policy, model, runtime, supply-chain, isolation, network, observability, and monitoring integrity SHALL be verified at their applicable stages in the CAIC-A22 §45.1 dependency order. These conditions SHALL be satisfied before the dependent component is trusted, activated, or permitted to communicate, and before Controlled Reactivation. CAIC-A35 readiness SHALL NOT be interpreted as a waiver of those technical stage gates.

### 28.1 Recovery Transition Mapping

The RECOVERY_PENDING → RECOVERED transition in A35 §12 SHALL be understood as encompassing the CAIC-A22 §22 technical recovery sequence through successful reactivation:

| A35 §12 transition (coarse view) | CAIC-A22 §22 sequence (fine view) |
| --- | --- |
| RECOVERY_PENDING | RECOVERY |
| RECOVERY_PENDING → RECOVERED | RECOVERY → VALIDATION → REACTIVATION → OPERATIONAL (new) |
| RECOVERED → VALIDATED | Separate CAIC-A4 formal revalidation; not an A22 state transition |

The canonical technical Recovery Workflow is defined in CAIC-A22 §12.1 (entry point) / §22–§45 (operational). A35's coarse-grained lifecycle is an organizational-coordination view of that workflow; it does not define an independent recovery mechanism.

## 29. Recovery Authorization

Recovery SHALL NOT automatically restore the authority that existed before the incident.

Where required, recovery SHALL establish: new trust state; new Runtime Binding; new authorization; updated policy; new or revalidated Execution Contract; reduced autonomy where appropriate.

Autonomy restoration SHALL follow CAIC-A22 §48 (Autonomy After Recovery).

## 30. Revalidation

Affected controls SHALL be revalidated after remediation.

Validation SHALL include, where applicable: original failed control; attack path; containment; remediation; recovery; regression cases; related controls.

CAIC-A4 SHALL provide formal validation.

## 31. Recovery Validation

Recovery SHALL be considered successful only when: affected components are verified; mandatory security controls are operational; identity is valid; policy is valid; monitoring is operational; evidence is preserved; required approvals are present; residual risk is within the approved threshold.

## 32. Human Oversight

CAIC-A34 SHALL remain applicable during incident response.

Human decision-making SHALL be used where required for: escalation; high-impact containment; exception handling; recovery; residual-risk acceptance; governance decisions.

Emergency termination under CAIC-A6 SHALL NOT be delayed by ordinary human approval workflows.

## 33. Incident Authority

For HIGH and CRITICAL incidents, an appropriately authorized incident authority or incident commander SHALL be designated.

The incident authority coordinates: containment; investigation; communications; remediation; recovery; evidence; governance.

The authority SHALL operate within its defined scope.

## 34. Separation of Duties

### 34.1 HIGH and CRITICAL Incidents — SHALL

For HIGH and CRITICAL incidents, organizations SHALL (not merely SHOULD) separate:

- incident declaration;

- recovery authorization;

- final closure.

The same individual SHALL NOT perform more than one of these three functions for the same HIGH / CRITICAL incident.

### 34.2 LOW and MEDIUM Incidents — SHOULD

For LOW and MEDIUM incidents, organizations SHOULD separate the three functions where practical.

### 34.3 Structural Rationale

The SHALL-level requirement for HIGH / CRITICAL incidents is consistent with the independence requirements established elsewhere in the corpus for HIGH / CRITICAL systems — most notably:

- CAIC-A10 §25 (Audit Evidence verifiability requirements);

- CAIC-A25 §29.1 (independent verification SHALL for A39-bound evidence);

- CAIC-A39 §10.1 (no self-certification at HIGH_ASSURANCE / MISSION_CRITICAL);

- CAIC-A38 §43.1 (consistency checks SHALL for HIGH / CRITICAL);

- CAIC-A36 §38 (recovery drills SHALL for HIGH / CRITICAL).

This is the formal application of that corpus-wide pattern to the incident-response separation-of-duties domain.

### 34.4 No Authority Amplification

The same individual SHALL NOT gain authority merely by performing multiple incident-response functions.

## 35. Incident Communications

Incident communications SHALL: remain attributable; distinguish facts from assumptions; protect sensitive information; use authorized recipients; preserve evidence; comply with CAIC-A33 data-protection requirements.

## 36. External Notification

Where required, notifications SHALL follow applicable: law; regulation; contracts; organizational policy.

Potential recipients MAY include: affected customers; affected parties; regulators; partners; service providers; emergency or law-enforcement authorities.

CAIC-A35 does not independently define jurisdiction-specific notification deadlines. Regulatory mapping is governed by CAIC-A37.

## 37. Emergency Exceptions

Emergency procedures MAY temporarily differ from ordinary operational procedures where immediate action is required.

Every emergency exception SHALL be: authorized; scoped; attributable; time-limited; auditable; reviewed afterwards. Emergency exceptions SHALL conform to the Emergency Override structure defined in CAIC-A6 §7 and, where a formal exception (rather than an active emergency) is appropriate, to the Exception Object schema defined in CAIC-A3 §43.2.

Emergency response SHALL NOT become a permanent undocumented bypass.

## 38. Incident Monitoring

CAIC-A21 SHALL continue monitoring during incident response where technically possible.

Loss of mandatory monitoring SHALL itself become a security-relevant condition. Monitoring-failure responses SHALL follow CAIC-A22 §42 (Monitoring Failure Timers) and the CAIC-A20 §37 (Observability Health State Machine).

Monitoring failure SHALL NOT be interpreted as absence of incidents.

## 39. Evidence and Audit Record

Every material incident SHALL maintain an Incident Record containing, as applicable: incident_id; category; severity; detection source; affected system; affected tenant; affected model; affected agent; affected data; timeline; containment; investigation; root cause; remediation; recovery; human decisions; evidence references; residual risk; closure authority.

Each CAIC-A22 recovery failure handoff triage SHALL be recorded as a separate A35-owned CAIC-A10 Audit Record with event_type `RECOVERY_FAILURE_HANDOFF_TRIAGE`.

This event type is an A35-owned Audit Record event. It is not a CAIC-A21 Security Event, SHALL NOT be added to the CAIC-A21 §41 Security Event Registry, and SHALL NOT create a validation obligation under CAIC-A21 §59. The record SHALL use the existing CAIC-A10 Audit Record and event-type mechanisms under CAIC-A10 §§6 and 7.13. No amendment to CAIC-A10 is required.

Each `RECOVERY_FAILURE_HANDOFF_TRIAGE` record SHALL contain, as applicable:

- `event_id`;
- `event_type`;
- `source_handoff_event_id` — the event_id of the originating CAIC-A22 handoff Audit Record;
- `recovery_handoff_id`;
- `recovery_id`;
- `triage_status`;
- `triage_outcome`, present only when `triage_status` is `COMPLETED`;
- `incident_id`, as a required nullable field;
- `parent_triage_event_id`;
- `routing_risk_class`;
- `risk_class_unavailable`;
- `handoff_received_at`, recording the actual receipt time by CAIC-A35;
- triage rationale;
- responsible triage authority;
- triage timestamp;
- triage deadline and governing deadline policy reference;
- escalation details, where escalation occurred;
- applicable evidence references.

In addition to these A35-specific fields, each record SHALL contain all mandatory fields required by CAIC-A10 §6.

The `source_handoff_event_id` SHALL resolve to the originating CAIC-A22 handoff Audit Record. The `recovery_handoff_id` and `recovery_id` SHALL identify the same recovery handoff and Recovery Object as that source record.

The initial PENDING record and each subsequent COMPLETED or revised record SHALL be immutable. A subsequent record SHALL reference its immediately preceding triage record through `parent_triage_event_id`. The chain of records SHALL preserve the complete triage history and permit identification of the current applicable outcome without modifying earlier records.

For each handoff, there SHALL be no more than one current completed triage outcome. A later valid revision SHALL supersede the preceding completed outcome through the immutable record chain; it SHALL NOT erase or modify the historical record.

For a given `recovery_handoff_id`, the triage record chain SHALL be linear. `parent_triage_event_id` SHALL reference the unique immediately preceding record in that chain. A parent reference that does not resolve to a record with the same `recovery_handoff_id` SHALL be a schema-validation failure. Two distinct records for the same `recovery_handoff_id` that reference the same `parent_triage_event_id` SHALL constitute a branching violation and data-integrity failure.

The Incident Record, where an Incident is declared or an existing Incident is associated, SHALL reference the relevant `recovery_handoff_id` and triage Audit Record `event_id`.

## 40. Incident Timeline

The incident timeline SHOULD preserve: event ordering; timestamps; state transitions; containment actions; human actions; automated actions; recovery actions.

Where timestamp integrity is uncertain, the uncertainty SHALL be recorded.

## 41. Incident Closure

An incident MAY be closed only when: containment is verified; remediation is complete or formally accepted; recovery is validated where applicable; required evidence is preserved; required notifications are completed; residual risk is documented; closure authority is satisfied.

Incident closure SHALL NOT automatically close or reopen a related CAIC-A13 intake record. The CAIC-A13 intake lifecycle SHALL remain independently managed. Where incident outcomes require further system-level threat assessment, lifecycle review, or other governance actions, CAIC-A13 SHALL track the resulting actions under §16.1.1.

## 42. Closure Authority

HIGH and CRITICAL incidents SHALL require closure by an appropriately authorized security or governance authority.

The affected AI system SHALL NOT independently close its own material incident.

### 42.1 Corpus-Wide Invariant — No Single Point of Security

This is the incident-closure instance of the general CAIC invariant No Single Point of Security (human or technical), canonically established in CAIC-A11 §38 and registered in CAIC-A11 §38 (Architectural Invariants).

An AI system closing its own material incident would violate this invariant regardless of the specific incident-response context.

The same invariant is applied in:

- CAIC-A21 §50 (AI-based detection cannot be the sole critical authority);

- CAIC-A27 §17.1 (attestation authority must be verifiable);

- CAIC-A39 §50 (AI cannot independently make the final certification decision).

## 43. Reopening

A closed incident SHALL be reopened when: compromise recurs; containment fails; recovery validation fails; material new evidence appears; the root cause remains unresolved; residual risk becomes unacceptable.

Reopening an incident SHALL NOT automatically reopen a related CAIC-A13 intake record. CAIC-A13 SHALL determine and coordinate any required intake or lifecycle follow-through independently under §16.1.1.

## 44. Governance Feedback

Material incidents SHALL feed into the CAIC governance cycle.

### 44.1 Submission to the Governance Feedback Record

Incident-driven governance feedback SHALL be submitted to the Governance Feedback Record defined in CAIC-A5 §45, using that structure's existing trigger categories.

This section does not independently define a parallel feedback mechanism.

### 44.2 Trigger Categories (by reference)

Incident findings submitted to the Governance Feedback Record MAY include:

- risk reassessment (per CAIC-A7);

- autonomy reduction (per CAIC-A2);

- policy changes (per CAIC-A3);

- model suspension (per CAIC-A32);

- architecture changes (per CAIC-A13);

- additional validation (per CAIC-A4);

- human-oversight changes (per CAIC-A34);

- compliance reassessment (per CAIC-A5);

- lifecycle review (per CAIC-A13);

- certification review (per CAIC-A39).

Relevant governance mechanisms include CAIC-A5, CAIC-A7, CAIC-A9, CAIC-A11, CAIC-A12, CAIC-A13, and CAIC-A15.

## 45. Threat and Control Feedback

Confirmed attack techniques and control failures SHALL feed into: CAIC-A4 validation; CAIC-A21 detection; CAIC-A28 policy; CAIC-A31 supply-chain controls; CAIC-A32 model governance; security baselines; threat hunting.

The resulting cycle SHALL support continuous improvement:

```text
Incident
   ↓
Analysis
   ↓
Control Improvement
   ↓
Validation
   ↓
Monitoring
   ↓
Future Detection
```

## 46. Incident Metrics

Organizations SHOULD measure: mean time to detect; mean time to contain; mean time to recover; recurrence; false positives; containment effectiveness; recovery validation failures; incidents by severity; incidents by attack category; incidents by affected component.

Metrics SHALL supplement, not replace, evidence.

## 47. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Material incidents SHALL have a controlled response lifecycle. |
| 2 | Critical incidents SHALL NOT depend on AI cooperation for containment. |
| 3 | Safety and security SHALL take priority over availability. |
| 4 | Containment SHALL be enforceable. |
| 5 | CAIC-A6 SHALL retain emergency priority. |
| 6 | Compromised identity SHALL NOT retain unrestricted authority. |
| 7 | Compromised credentials SHALL NOT be silently reused (per A30 §34). |
| 8 | Compromised models and agents SHALL NOT remain trusted without revalidation (per A32 §§15 and 43; material model version changes follow CAIC-A32 §41). |
| 9 | Compromised tools/MCP services SHALL be restricted according to severity. |
| 10 | Supply-chain compromise SHALL affect applicable trust state (per A31 §5). |
| 11 | Evidence SHALL remain attributable and integrity-protected. |
| 12 | Unverified evidence SHALL NOT silently become trusted evidence (§22.1). |
| 13 | Recovery SHALL require validation. |
| 14 | Recovery SHALL NOT automatically restore unrestricted authority (per A22 §48). |
| 15 | Mandatory monitoring failure SHALL be visible as a security condition (per A22 §42 / A20 §37). |
| 16 | Incident closure SHALL require defined prerequisites. |
| 17 | AI SHALL NOT independently suppress, downgrade, or close a material incident (§42.1). |
| 18 | Incident response SHALL preserve tenant and sovereignty boundaries (per CAIC-A33 §34.1). |
| 19 | Emergency exceptions SHALL be temporary, scoped, and auditable (per A6 §7 / A3 §43.2). |
| 20 | Material incident findings SHALL feed back into CAIC governance (per A5 §45). |
| 21 | RECOVERY_PENDING → RECOVERED SHALL encompass the full A22 §22 sequence (§28.1). |
| 22 | Event / Alert / Incident SHALL map to the five-stage detection progression in CAIC-A21 §14 (§6.1). |
| 23 | AI-specific threat and attack-path investigation SHALL use the CAIC-native characterization required by §24; external taxonomy mapping SHALL remain supplementary. |
| 24 | Separation of duties SHALL be SHALL-level for HIGH / CRITICAL incidents (§34.1). |
| 25 | Incident closure SHALL respect the No Single Point of Security invariant (§42.1, A11 §38). |

## 48. Prohibited Incident Response Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Continuing critical execution after confirmed compromise | PROHIBITED |
| Relying on the AI model to stop itself | PROHIBITED |
| Treating an alert as resolved without investigation where incident criteria are met | PROHIBITED |
| Closing an incident without verified containment | PROHIBITED |
| Restoring unrestricted authority automatically after recovery | PROHIBITED |
| Reusing compromised identities or credentials without revalidation | PROHIBITED |
| Continuing to trust a compromised model or agent | PROHIBITED |
| Allowing compromised tools or MCP services unrestricted execution | PROHIBITED |
| Ignoring supply-chain compromise | PROHIBITED |
| Destroying or modifying original evidence | PROHIBITED |
| Treating unverifiable evidence as valid | PROHIBITED |
| Using monitoring failure as evidence of absence of incidents | PROHIBITED |
| Allowing emergency exceptions to become permanent bypasses | PROHIBITED |
| Allowing an AI system to lower severity or close its own material incident | PROHIBITED |
| Bypassing tenant or sovereignty boundaries during investigation or containment | PROHIBITED |
| Treating availability requirements as justification for bypassing mandatory security controls | PROHIBITED |
| Making external taxonomy identifiers or mappings a prerequisite for incident investigation, classification, or CAIC conformance (§24) | PROHIBITED |
| Same individual performing declaration + recovery authorization + closure for the same HIGH/CRITICAL incident (§34.1) | PROHIBITED |
| Independent Event/Alert/Incident severity hierarchy diverging from the five-stage detection progression in A21 §14 (§6.1) | PROHIBITED |
| Independent governance feedback mechanism instead of A5 §45 Governance Feedback Record (§44.1) | PROHIBITED |
| Independent recovery workflow instead of A22 §12.1 / §22–§45 (§28.1) | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 (§20) | PROHIBITED |
| Restating credential-compromise workflow instead of referencing A30 §34 (§18) | PROHIBITED |

## 49. Incident Testing

CAIC-A4 SHALL validate the incident-response capability.

Testing SHALL cover, where applicable:

- detection;

- classification;

- severity;

- escalation;

- containment;

- runtime blocking;

- emergency termination;

- identity revocation;

- credential response (per A30 §34);

- model suspension and reactivation (per A32 §§15 and 43);

- agent containment;

- MCP/tool containment;

- RAG/data containment;

- supply-chain containment (per A31 §5);

- network containment;

- tenant containment;

- sovereignty containment (per CAIC-A33 §34.1);

- evidence preservation;

- investigation;

- recovery authorization;

- recovery validation (per A22 §45 / §45.1);

- incident reopening;

- incident closure;

- human oversight;

- fail-secure behavior;

- A35 §12 → A22 §22 transition mapping (§28.1);

- Event / Alert / Incident mapping to the five-stage detection progression in A21 §14 (§6.1);

- CAIC-native threat and attack-path characterization under §24, including verification that investigation remains possible where no external taxonomy identifier exists;

- Separation-of-duties SHALL for HIGH / CRITICAL (§34.1);

- No Single Point of Security at closure (§42.1);

- Governance Feedback Record submission per A5 §45 (§44.1).

## 50. Fail-Secure

Where mandatory incident-response authority or containment cannot be established, the affected execution path SHALL transition to the safest applicable state: BLOCKED; RESTRICTED; ISOLATED; SUSPENDED; TERMINATED.

Fail-open incident response for mandatory controls is PROHIBITED.

Outcome vocabulary SHALL be interpreted in accordance with the mapping in CAIC-A16 §26.1 to the canonical CAIC-A3 §22 decision types.

## 51. Minimum Conformance

A CAIC implementation claiming CAIC-A35 conformance SHALL provide, as applicable: incident detection; incident identification; classification; severity; triage; containment (§18 component-specific delegation); escalation; evidence preservation; investigation and CAIC-native threat / attack-path characterization (§24); remediation; recovery coordination (§28.1 A22 mapping); recovery validation; closure (§42.1 No Single Point of Security); reopening; human escalation; emergency integration; auditability; governance feedback (§44.1 A5 §45 submission); fail-secure behavior.

HIGH and CRITICAL implementations SHALL:

- demonstrate effective incident containment and validated recovery through CAIC-A4;

- demonstrate separation of duties per §34.1;

- demonstrate closure by independent authority per §42.
