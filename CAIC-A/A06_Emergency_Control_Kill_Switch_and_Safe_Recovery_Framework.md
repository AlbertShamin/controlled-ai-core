# CAIC-A6 — Emergency Control, Kill Switch & Safe Recovery Framework

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative emergency control, Kill Switch, execution termination, containment and recovery requirements for implementations of CAIC.
The objective of CAIC-A6 is to ensure that a CAIC-controlled AI system can be:
- immediately interrupted;
- contained;
- prevented from initiating further unauthorized actions;
- transitioned into a defined Safe State;
- isolated where required;
- fully attributed and audited;
- safely recovered only after appropriate validation and authorization.
Emergency control SHALL remain effective independently of AI model behavior.
The fundamental CAIC principle is:
Safety Stop takes precedence over execution completion.
No business objective, model-generated instruction, retry mechanism, failover mechanism, policy execution path, or availability requirement SHALL override a mandatory emergency stop.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Kill Switch Level | One of six formal kill-switch levels (§6.2). |
| Emergency Scope | One of eight applicable areas of emergency action (§5.4). |
| Safe State | The superset containment state defined in §10.2. |
| Emergency Containment State (ECS) | A runtime containment condition enforced after Kill Switch activation (§10.5). |
| Runtime Security Layer (RSL) | The runtime enforcement component defined in CAIC-A16. |
| Runtime Instance | A single instantiated execution environment bound to a Workload Identity under CAIC-A24 and isolated per CAIC-A40 (§6.2). |

## 2. Scope

This protocol specifies normative requirements for:
- Emergency Control Architecture;
- Kill Switch mechanisms;
- emergency execution termination;
- runtime suspension;
- execution containment;
- network containment;
- emergency authorization;
- emergency override;
- emergency audit;
- evidence preservation;
- Runtime Binding revocation;
- Execution Contract invalidation;
- safe recovery;
- recovery validation;
- emergency state transitions;
- resilience interaction.
CAIC-A6 applies to CAIC implementations according to their applicable runtime and autonomy characteristics, Risk Classification, and other applicable requirements of the standard. A Kill Switch SHALL be mandatory where required by:
- autonomy level;
- execution capability;
- external action capability;
- applicable Risk Classification;
- applicable requirements of the standard;
- organizational or regulatory requirements.

A certification scheme or certification scope SHALL NOT create, remove, or reduce a mandatory Kill Switch requirement.
The standard does not require an identical technical implementation for every AI system.

## 3. Architectural Role

CAIC-A6 is the CAIC emergency control layer.
The logical relationship is:
```text
CAIC-A21 (Threat / Anomaly Detection)
        ↓
CAIC-A6 (Emergency Control / Kill Switch)
        ↓
CAIC-A35 (Incident Response)
        ↓
CAIC-A22 (Runtime Recovery)
        ↓
CAIC-A36 (Business Continuity)
```

CAIC-A6 provides immediate emergency stop. CAIC-A35 manages the broader incident lifecycle. CAIC-A22 performs technical recovery. CAIC-A36 governs business continuity.
CAIC-A6 does not replace:
- CAIC-A16 (Runtime Enforcement);
- CAIC-A21 (Monitoring);
- CAIC-A22 (Recovery);
- CAIC-A26 (Resilience — including its Safe Degradation model and its interaction with emergency containment);
- CAIC-A35 (Incident Response);
- CAIC-A36 (Continuity).

## 4. Fundamental Principles

Emergency control SHALL follow these principles:
1. Independent Emergency Control — Emergency stop does not depend on the component being stopped.
2. Deterministic Response — Emergency actions produce predictable outcomes.
3. Fail-Secure — Continued unauthorized execution is prohibited.
4. Safety Priority — Safety overrides execution completion, audit finalization, and availability.
5. Minimum Emergency Privilege — Emergency mechanisms use only necessary privileges.
6. Continuous Availability — Emergency capabilities remain available during partial failures where feasible.
7. No Bypass — Resilience mechanisms do not override Kill Switch.
8. Directional Containment — Transitions between containment states SHALL occur only in the direction of increasing restriction, except through validated recovery (§10.2).

## 5. Emergency Control Architecture

### 5.1 General

Every CAIC implementation within applicable CAIC-A6 scope SHALL provide an independent Emergency Control Architecture. The Emergency Control Architecture SHALL remain authoritative throughout the execution lifecycle. It SHALL NOT depend exclusively on the normal AI execution path.

### 5.2 Emergency Control Domains

Emergency controls SHALL be capable of affecting one or more of:
- Governance;
- Runtime;
- Execution;
- Network;
- Isolation;
- Identity;
- Audit;
- Infrastructure.

### 5.3 Emergency Control Flow

The emergency-control flow SHALL distinguish decision-making from mandatory enforcement:
- an emergency condition SHALL be evaluated without avoidable delay;
- where a mandatory or authorized Kill Switch activation condition is met, the implementation SHALL immediately prevent admission or dispatch of new controlled actions within the affected scope;
- execution suspension or termination, runtime isolation, network containment, and revocation of affected execution authority SHALL be initiated without avoidable delay and MAY proceed concurrently where technically feasible;
- evidence preservation and incident coordination SHALL proceed without delaying mandatory enforcement;
- recovery assessment SHALL occur only after the required containment result has been established and handed off under §16.

This flow defines required outcomes and precedence, not a universal technical sequence. The implementation SHALL ensure that ordering or dependency between containment actions does not permit continued unauthorized execution. Authorization verification SHALL be performed where required. Where immediate intervention is necessary, authorization SHALL NOT delay mandatory emergency enforcement.

### 5.4 Emergency Scope

Emergency control SHALL support, where applicable:
- single execution;
- session;
- AI agent;
- Runtime Instance;
- Runtime Profile;
- tenant;
- deployment;
- CAIC cluster.
The emergency scope SHALL be explicitly identifiable. Scope-to-Level mapping is defined in §6.2.

### 5.5 Independent Operation

Emergency control SHALL remain functional even if:
- the Policy Engine is unavailable;
- the AI model is unresponsive;
- the application is unstable;
- an MCP server fails;
- an external provider is unavailable;
- ordinary authorization services are unavailable.

Where a component or dependency of the primary emergency-control path becomes unavailable, the implementation SHALL provide an alternative emergency path appropriate to the applicable risk class. The alternative path SHALL NOT depend on the same failed component or on a common failure domain whose failure would disable both paths. Where the paths share infrastructure that cannot be separated, the shared dependency and its failure consequences SHALL be identified in the applicable Runtime Profile, and the implementation SHALL provide an independently operable means of preventing further controlled execution.

The implementation SHALL verify the availability and effectiveness of the primary and alternative emergency paths through applicable validation and testing. Failure or unavailability of the primary path SHALL NOT be treated as successful Kill Switch activation; the implementation SHALL invoke the alternative path and record the activation and containment result.

## 6. Kill Switch Model

### 6.1 General

Every implementation subject to CAIC-A6 SHALL implement at least one Kill Switch mechanism appropriate to its execution architecture. A Kill Switch SHALL prevent further execution within its defined scope after successful activation.

### 6.2 Kill Switch Levels

| Level | Description |
| --- | --- |
| Level 1 — Execution Kill | Terminates a single execution. Revokes execution authorization; invalidates the Execution Contract; closes execution context; preserves evidence. |
| Level 2 — Session Kill | Invalidates the applicable A18 Agent Session for subsequent execution and terminates all executions belonging to that session. Includes: active executions, queued executions, pending actions, applicable background operations. The Kill SHALL also invalidate linked A17 CAIC MCP Authorization Sessions for subsequent MCP calls. |
| Level 3 — Agent Kill | Terminates all execution associated with a specific AI agent. Includes: active executions, pending executions, background tasks, scheduled operations, agent-initiated tool activity. |
| Level 4 — Runtime Kill | Terminates an entire Runtime Instance. All associated Execution Contracts, Runtime Bindings and execution authorizations become invalid. |
| Level 5 — Tenant Kill | Terminates AI execution associated with a tenant. New execution remains blocked until recovery authorization is granted. |
| Level 6 — Cluster Kill | Terminates AI execution across the applicable CAIC deployment. Reserved for catastrophic or systemic conditions. |
Definition — Runtime Instance. "Runtime Instance" refers to a single instantiated execution environment as bound to a Workload Identity under CAIC-A24 and isolated per CAIC-A40. The exact technical boundary of a Runtime Instance is defined by the applicable CAIC-A40 isolation mechanism (container, VM, sandbox, or process boundary) in use for the given deployment.

#### 6.2.1 Emergency Scope ↔ Kill Switch Level Mapping

The Emergency Scope declared in §5.4 SHALL map to the following Kill Switch Levels:

| Emergency Scope (§5.4) | Corresponding Kill Switch Level |
| --- | --- |
| single execution | Level 1 — Execution Kill |
| session | Level 2 — Session Kill |
| AI agent | Level 3 — Agent Kill |
| Runtime Instance | Level 4 — Runtime Kill |
| Runtime Profile | Level 4 — Runtime Kill, applied to all Runtime Instances sharing that Profile |
| tenant | Level 5 — Tenant Kill |
| deployment | Level 5 or Level 6 — see deployment rule below |
| CAIC cluster | Level 6 — Cluster Kill |

For Level 2 — Session Kill, the term "session" SHALL mean the CAIC-A18 Agent Session identified by its `agent_session_id`. It SHALL NOT mean an A17 CAIC MCP Authorization Session, an MCP protocol or transport session, or an MCP state handle. Where the terminated Agent Session is linked to one or more CAIC-A17 MCP Authorization Sessions, those linked authorization sessions SHALL become invalid for subsequent MCP calls in accordance with CAIC-A17 §33. This requirement SHALL NOT be interpreted as requiring termination of an unrelated transport session or state handle.
Deployment rule. A deployment scope SHALL map to Level 6 (Cluster Kill) if the deployment spans:
- more than one tenant; or
- more than one distinct deployment cluster under the same CAIC control plane.
Otherwise, the deployment scope SHALL map to Level 5 (Tenant Kill). Level 5 terminates AI execution associated with the entire affected tenant; it SHALL NOT be interpreted as terminating only the deployment that triggered the emergency. The actual termination scope and collateral impact SHALL be disclosed before deployment and recorded in the applicable Runtime Profile. Where the required emergency scope cannot be safely represented by the available Kill Switch level without an undisclosed or unacceptable blast radius, the deployment SHALL NOT claim that the narrower scope is independently enforceable.
The exact technical boundary of a "deployment cluster" SHALL be documented in the applicable Runtime Profile (see CAIC-A16) and SHALL be consistent with the applicable isolation boundaries defined in CAIC-A40.

### 6.3 Kill Switch Triggers

Kill Switch activation MAY be initiated by:
- critical policy violation;
- unacceptable autonomy violation;
- runtime compromise;
- execution anomaly;
- agent compromise;
- identity compromise;
- unauthorized network activity;
- sandbox escape;
- kernel security event;
- supply-chain compromise;
- critical monitoring failure;
- data exfiltration condition;
- infrastructure security event;
- authorized administrative command;
- automated threat detection.
A specific CAIC protocol MAY define mandatory automatic Kill Switch activation for a particular event.
Where such activation is mandatory, the implementation SHALL NOT wait for human approval before enforcement.

### 6.4 Manual Activation

Authorized personnel SHALL be capable of activating an applicable Kill Switch manually.
Manual activation SHALL be attributable to a verifiable identity.
Where operationally feasible, authorization SHALL follow the emergency-specific authorization mechanisms defined in this protocol (§7, Emergency Override) and governed by CAIC-A11 (AISO emergency authority, per CAIC-A11 §23). CAIC-A12 approval gates govern pre-deployment System Approval and are not the applicable mechanism for real-time emergency authorization.
Emergency conditions requiring immediate action SHALL permit emergency activation without waiting for ordinary approval workflow.
Such activation SHALL subsequently undergo governance review.

### 6.5 Automatic Activation

Automatic Kill Switch activation MAY be performed by:
- Runtime Security Layer (RSL, per CAIC-A16);
- Threat Detection Service;
- Runtime Monitoring;
- Incident Response mechanisms;
- Infrastructure Protection Service;
- Supply Chain Security controls;
- other approved CAIC security mechanisms.
Automatic activation SHALL be governed by predefined conditions or thresholds. Automatic activation SHALL generate audit evidence.

## 7. Emergency Override

Emergency Override SHALL be strictly controlled. Every override SHALL include, where applicable:
- authenticated identity;
- authorization;
- timestamp;
- justification;
- affected scope;
- emergency reason;
- duration;
- resulting action;
- audit reference.
An emergency override SHALL NOT create an unrestricted execution path. An override SHALL NOT be used to bypass a mandatory safety prohibition defined elsewhere in CAIC.
Emergency authorization SHALL expire or be explicitly revoked after the applicable emergency condition ends.

## 8. Safe Runtime Termination

### 8.1 General

Termination SHALL prioritize system integrity over execution completion. Upon initiation of emergency termination, the implementation SHALL immediately prevent admission or dispatch of new controlled actions within the affected scope. It SHALL initiate suspension or termination of active controlled execution and the containment actions required by the applicable emergency scope.

A local cancellation request or termination signal SHALL NOT, by itself, be treated as proof that an external or provider-side operation has stopped. Where the completion or side-effect status of an in-flight external operation cannot be established, that status SHALL be recorded as unknown or unresolved and SHALL be handled under the applicable execution and recovery requirements. The implementation SHALL NOT automatically retry or resume such an operation.

### 8.2 Termination Sequence

The implementation SHALL achieve the following termination outcomes within the affected emergency scope:
- prevent admission or dispatch of new controlled actions;
- suspend or terminate active controlled execution;
- terminate or isolate active tool sessions and initiate containment of external connections where required;
- revoke affected execution authority and invalidate the applicable Execution Contracts and Runtime Bindings in accordance with §§8.3–8.4;
- prevent pending, queued, scheduled, asynchronous, background, and retry operations from automatically resuming;
- preserve the available runtime and execution evidence without delaying mandatory emergency enforcement.

These outcomes MAY be initiated concurrently or in an implementation-specific order where necessary. The chosen order SHALL NOT permit a new controlled action or continued unauthorized execution after emergency termination has been initiated. The implementation SHALL verify and record the actual result of each applicable termination and containment action; issuing a command or signal alone SHALL NOT be represented as confirmation that the action succeeded.

### 8.3 Execution Contract Invalidation

Following successful emergency termination:
- Active Execution Contracts SHALL become invalid.
- No subsequent action SHALL be authorized using an invalid Execution Contract.
- A new Execution Contract SHALL be required before controlled execution can resume.

### 8.4 Runtime Binding Revocation

Runtime Bindings associated with terminated execution SHALL be revoked, and the prior binding SHALL NOT support further execution or be revived. Further execution SHALL require a new Execution Object and a newly established and validated Runtime Binding under the execution-binding model owned by CAIC-A23. Applicable workload identity SHALL be independently verified under CAIC-A24; A24 supplies identity requirements and does not define or co-own the Runtime Binding model.

### 8.5 Pending Operations

The implementation SHALL safely handle:
- pending requests;
- queued tasks;
- asynchronous operations;
- scheduled operations;
- background jobs;
- retries.
No pending operation SHALL automatically resume after emergency termination.

### 8.6 Tool Sessions

Active MCP and other controlled tool sessions SHALL be terminated or isolated. External systems SHOULD be notified where required to prevent continued external action.

### 8.7 Network Containment

Network connections SHALL be blocked or isolated where required to prevent:
- data exfiltration;
- unauthorized external actions;
- continued agent activity;
- command-and-control communication;
- circumvention of the Kill Switch.
Network connectivity MAY remain available only where necessary for:
- audit preservation;
- incident response;
- recovery coordination;
- explicitly authorized emergency operations.
CAIC-A41 SHALL define the corresponding network enforcement mechanisms.

## 9. Emergency Audit and Evidence Preservation

Emergency termination creates a conflict between immediate safety and evidence completeness. The normative priority is:

SAFETY STOP > AUDIT FINALIZATION

Audit finalization SHALL NOT delay mandatory emergency enforcement. Upon emergency activation, the implementation SHALL make an immediate best-effort attempt to create or update an attributable emergency event record through an audit path independent of the affected execution component, where such a path is available.

After mandatory enforcement has been initiated, the implementation SHALL, without delaying that enforcement:
1. finalize unfinished audit records where technically feasible;
2. commit available evidence to durable storage;
3. apply the applicable integrity protection;
4. preserve references to evidence that remains pending or unavailable.

Where the primary audit or evidence-storage path is unavailable, the implementation SHOULD preserve the emergency event and available evidence in an independently protected local or alternate store for subsequent transfer, where technically feasible. This fallback SHALL NOT restore or permit the affected execution.

If an emergency record or required evidence cannot be finalized or committed, the affected record SHALL be marked `AUDIT_TRAIL_INCOMPLETE`. The implementation SHALL record the reason, the unavailable evidence or operation, and any subsequent completion status. Missing or pending evidence SHALL NOT be silently discarded or represented as complete.

This section defines emergency audit-preservation priorities and outcomes; it does not assert transactional atomicity across execution termination, audit generation, and evidence storage. The applicable audit-record structure and integrity requirements remain governed by CAIC-A10 and CAIC-A25.

## 10. Safe State

### 10.1 General

Every implementation using CAIC-A6 SHALL define its Safe State. Safe State SHALL prevent:
- unauthorized execution;
- prohibited actions;
- unauthorized tool invocation;
- unauthorized network communication;
- unauthorized autonomous continuation.
The standard does not require one identical technical Safe State for every system.

### 10.2 Safe State Hierarchy

CAIC-A6 Safe State is the parent containment concept. The following protocol-specific states and outcomes SHALL retain their own trigger conditions and semantics:
- CAIC-A16 fail-secure outcomes (DENY / TERMINATE / ISOLATE) apply to security-critical runtime failures and authorization or execution conditions within the scope of CAIC-A16 §39.
- CAIC-A26 Safe Degradation applies only to partial operational failures for which a predefined degraded mode is permitted under CAIC-A26 §§30–36 and CAIC-A16 §52.
- CAIC-A6 Safe State applies following Kill Switch activation and the resulting emergency containment.

A CAIC-A26 DEGRADED state MAY return to NORMAL when the failure has been resolved and the conditions in CAIC-A26 §30.1 are satisfied, provided that no Kill Switch, emergency containment, or unresolved CAIC-A16 fail-secure condition remains active. Such a transition is governed by the CAIC-A26 state model and does not, by itself, require the CAIC-A22 recovery workflow.

Directional containment rule. An active CAIC-A6 emergency containment state or CAIC-A16 fail-secure state SHALL NOT be relaxed, bypassed, or exited through policy change, automatic failover, retry, restart, or ordinary degradation handling. Exit from such containment SHALL require the applicable CAIC-A22 recovery workflow and successful validation before reactivation. CAIC-A16 §52 governs any transition from Fail-Secure to Runtime Degradation.

Protocol-specific semantics are preserved. This section defines the relationship between the protocols; it does not redefine their internal state models.

### 10.3 Safe State Integrity

The Safe State SHALL itself be protected against:
- unauthorized modification;
- bypass;
- automatic unauthorized exit;
- policy override;
- runtime manipulation.

### 10.4 Safe State and Autonomy

Following emergency activation, the applicable ordinal
Autonomy Ceiling SHALL be reduced, where required, to
the level necessary to prevent continued unsafe
autonomous execution, in accordance with CAIC-A2
§§12 and 24.

Any such reduction of the ordinal Autonomy Ceiling
SHALL be represented using the applicable CAIC-A2
Autonomy Level (L0–L5) and SHALL remain distinct from
the Emergency Containment State (ECS) defined in §10.5.

ECS SHALL apply as an independent runtime containment
condition and SHALL NOT be represented as an Autonomy
Level or as a value of the Autonomy Ceiling.

### 10.5 Emergency Containment State (ECS)

The Emergency Containment State (ECS) is an independent runtime containment condition activated for the affected scope during emergency termination.

ECS SHALL become effective at the initiation of emergency termination under §8.1. Where the emergency state machine under §11 is used, ECS SHALL become effective at the transition to KILL_SWITCH_ACTIVATED.

ECS SHALL restrict autonomous output of the affected AI execution to a level no more permissive than CAIC-A2 Autonomy Level L0. This restriction does not prohibit separately authorized human actions or technical emergency-control actions performed by the Runtime Security Layer or infrastructure protection mechanisms within their assigned scope under §12. Such actions SHALL NOT authorize continued autonomous execution by the affected AI system or agent.

In addition to the autonomy restriction, ECS SHALL enforce the applicable execution-containment requirements under §8 within the affected scope. Separately authorized human actions and technical emergency-control actions permitted under §12 MAY be performed within the active ECS scope. Such actions SHALL remain limited to the applicable emergency purpose and authority.

ECS SHALL remain active throughout containment, containment confirmation, handoff to CAIC-A35 and CAIC-A22, and the subsequent incident coordination and recovery-readiness process.

ECS SHALL cease only as part of successful technical recovery, validation, and reactivation under the CAIC-A22 process referenced in §11.1. Confirmation of containment, incident handoff, or recovery readiness alone SHALL NOT terminate ECS.

ECS is a runtime containment condition, not a governance-assigned Autonomy Level, and SHALL NOT be recorded or reported as L0 in CAIC-A2 Autonomy Map records.

The relationship is:
```text
ECS restricts autonomous output to no more
permissive than L0
ECS imposes additional execution-containment
restrictions
Separately authorized emergency-control actions
remain governed by §12
```
## 11. Emergency State Machine

The implementation SHALL support a deterministic emergency-control lifecycle up to the confirmed containment and handoff point:

```text
OPERATIONAL
    ↓
THREAT_DETECTED
    ↓
EMERGENCY_EVALUATION
    ├── Emergency criteria not met
    │       ↓
    │   EVALUATION_CLOSED (attributable and recorded)
    │       ↓
    │   OPERATIONAL, only where no restrictive condition remains
    │
    └── Emergency criteria met
            ↓
        KILL_SWITCH_ACTIVATED
            ↓
        CONTAINMENT_IN_PROGRESS
            ↓
        CONTAINMENT_CONFIRMED
            ↓
        HANDOFF_TO_CAIC_A35_AND_A22
            ↓
        A35_RECOVERY_READINESS_DETERMINATION
            ↓ (only when readiness and applicable authorization are confirmed)
        CAIC_A22_RECOVERY_WORKFLOW
```

The implementation SHALL record and make auditable each applicable transition, including the evaluation outcome, the Kill Switch activation, the actual containment result, the coordination handoff, the A35 recovery-readiness determination, and formal entry into the CAIC-A22 Recovery Workflow.

The handoff to CAIC-A35 and preliminary handoff to CAIC-A22 under §16 permit incident coordination and recovery planning only. They SHALL NOT, by themselves, initiate technical recovery, validation, reactivation, or return to operation. Formal entry into the CAIC-A22 Recovery Workflow SHALL occur only after CAIC-A35 has determined that the incident is ready for recovery and all applicable CAIC-A22 recovery authorization and preconditions are satisfied.

A return to OPERATIONAL following EVALUATION_CLOSED is permitted only where the emergency criteria were not met, no Kill Switch was activated, and no independent restriction or fail-secure condition remains in force. This evaluation closure SHALL NOT be treated as recovery or reactivation.

CAIC-A6 owns emergency evaluation, Kill Switch activation, technical containment, confirmation of the containment result, and the handoff defined in §16. CAIC-A35 owns incident coordination and the recovery-readiness determination under §28. CAIC-A22 owns the subsequent technical recovery, validation, reactivation, and return to a new operational state under CAIC-A22 §§12.1 and 22. CAIC-A6 SHALL NOT define or duplicate those incident or recovery processes.

### 11.1 Invalid Transitions

The implementation SHALL reject:
- OPERATIONAL → HANDOFF_TO_CAIC_A35_AND_A22 without a confirmed containment result where emergency containment is required;
- KILL_SWITCH_ACTIVATED → EVALUATION_CLOSED;
- CONTAINMENT_IN_PROGRESS → EVALUATION_CLOSED;
- CONTAINMENT_CONFIRMED → OPERATIONAL without the applicable CAIC-A22 recovery, validation, and reactivation;
- any transition that bypasses a mandatory Kill Switch action or weakens an active containment condition.

The incident-coordination and recovery-readiness transitions following handoff SHALL be governed by CAIC-A35. The technical recovery and reactivation transitions SHALL be governed exclusively by CAIC-A22 §22 and its applicable preconditions.

## 12. Emergency Authorization

Emergency authorization SHALL be separate from ordinary execution authorization.

Emergency activation triggers, technical enforcement actors, and human governance authorities SHALL be distinguished:
- an authorized human emergency authority MAY initiate emergency action within its assigned scope, including the AISO or an authorized security or incident-response authority;
- the Runtime Security Layer (RSL) or an infrastructure protection mechanism MAY automatically activate the applicable technical emergency control when a defined activation condition is met;
- automated threat detection MAY provide an activation signal or trigger, but SHALL NOT thereby acquire human governance authority or unrestricted authority to determine recovery or closure.

Every initiating identity, automated component, or trigger source SHALL be attributable and verifiable. Emergency activation and enforcement SHALL remain limited to the applicable emergency scope. Automated activation SHALL be governed by predefined, validated activation conditions and shall not depend on ordinary execution authorization being available.

Emergency authorization SHALL follow the emergency-specific authorization mechanisms defined in this protocol (§7, Emergency Override) and governed by CAIC-A11 (AISO emergency authority, per CAIC-A11 §23). A mandatory emergency stop SHALL NOT be delayed while seeking subsequent human governance confirmation.

## 13. Human Accountability

A human emergency authority SHALL be defined for applicable systems. CAIC-A11 SHALL retain governance accountability for AISO authority and emergency governance decisions. CAIC-A13 SHALL govern applicable lifecycle transitions and reassessment. CAIC-A6 SHALL define and perform the technical emergency control, containment and enforcement actions.

The authority to activate emergency containment, the authority to coordinate an incident, the authority to authorize recovery, and the authority to close an incident SHALL remain distinct functions. Assignment of one function SHALL NOT automatically confer the others.

Human approval SHALL NOT delay a mandatory emergency stop. Where automatic enforcement is required, technical enforcement SHALL occur first or concurrently, followed by the applicable governance decision. Governance approval or lifecycle processing SHALL NOT suspend, postpone or reverse mandatory technical enforcement.

CAIC-A35 SHALL govern incident coordination and determine incident readiness for technical recovery under §28. CAIC-A22 SHALL govern technical recovery. Recovery authorization SHALL remain subject to applicable governance, incident-readiness, and lifecycle requirements.

## 14. Emergency Audit & Evidence

Every emergency event SHALL generate an attributable Audit Record and associated emergency evidence. The record SHALL satisfy the applicable mandatory fields and event requirements of CAIC-A10 §§6–7 and the integrity requirements of CAIC-A25.

The emergency-specific information SHALL include, where applicable:
- event_id and trace_id;
- incident_id;
- timestamp and event sequence;
- system_id and tenant_id;
- actor/component and initiating identity;
- Runtime Identifier and Execution Identifier;
- Runtime Profile and Execution Profile;
- Runtime Binding Identifier and Execution Contract Identifier;
- system version;
- trigger source, trigger reason, and threat classification;
- Kill Switch type, level, and affected scope;
- authorization or emergency-override identifier, where applicable;
- affected resources;
- requested enforcement action and actual enforcement result;
- resulting state and containment verification status;
- references to related identity, execution, network, and control events;
- evidence and integrity references;
- recovery status;
- audit finalization status, including AUDIT_TRAIL_INCOMPLETE where applicable.

Fields SHALL be recorded when applicable to the event and SHALL NOT be omitted where CAIC-A10 makes them mandatory. The emergency record SHALL preserve correlation with the applicable trace, execution, workload, tenant, and incident identifiers.

### 14.1 Evidence Integrity

Emergency evidence SHALL be protected against:
- unauthorized modification;
- deletion;
- substitution;
- silent overwrite.

Integrity metadata, verification, cryptographic binding, and evidence-protection mechanisms SHALL follow CAIC-A25. CAIC-A10 defines the applicable Audit Record and event requirements. A6 SHALL NOT establish an alternative evidence-integrity mechanism.

Emergency evidence SHOULD include the applicable integrity proof, immutable reference, and trusted timestamp where required by CAIC-A25 or the applicable evidence profile. A digital signature SHALL be required only where the applicable CAIC requirement makes it mandatory.

### 14.2 Kill Switch Enforcement Outcome

The actual enforcement result of a Kill Switch action SHALL be classified as one of the following observed outcomes:

- `KILL_SWITCH_ENFORCED`: the required runtime enforcement action has been verified.
- `KILL_SWITCH_FAILED`: evidence confirms that a required enforcement action did not occur.
- `KILL_SWITCH_ENFORCEMENT_UNKNOWN`: the available evidence is insufficient to establish whether the required enforcement action succeeded or failed.

The `KILL_SWITCH_ENFORCEMENT_UNKNOWN` event SHALL be generated by the runtime enforcement component under CAIC-A16 §42, and recorded in accordance with this section.

The absence of a `KILL_SWITCH_ENFORCED` event SHALL NOT, by itself, establish `KILL_SWITCH_FAILED`. An unknown outcome SHALL be recorded as unknown and SHALL NOT be silently classified as success or failure.

The record SHALL identify, as applicable, the original activation reference (`activation_ref`), required action and affected scope, observed outcome, actual observed state where established, timestamp, and supporting evidence reference. For an unknown outcome, the record SHALL also identify the reason the result cannot be established and the outstanding verification required.

Where an unknown outcome is subsequently resolved, the resolution SHALL be recorded as a new immutable follow-up record referencing the original unknown event through `source_unknown_event_id`. The follow-up SHALL identify the resolved outcome, supporting evidence, responsible actor or component, and resolution timestamp. It SHALL NOT rewrite or replace the original unknown event, and SHALL NOT imply that enforcement occurred at the original time unless the evidence establishes that fact.

The runtime enforcement outcome recorded under this section SHALL remain distinct from the overall emergency containment result. CAIC-A6 SHALL retain responsibility for recording and confirming the actual result of its emergency-control and containment actions under §§11 and 14. A successful runtime enforcement event SHALL NOT, by itself, establish that all required containment actions succeeded.

This section classifies the observed enforcement outcome; it does not create a separate Kill Switch activation or state machine. Kill Switch activation and emergency-control sequencing remain governed by §11, and runtime enforcement remains governed by CAIC-A16.

## 15. Incident Correlation

All emergency events belonging to the same incident SHALL reference the common incident_id defined for that incident under CAIC-A35 and recorded in accordance with CAIC-A10. Where an emergency event precedes formal incident declaration, the event SHALL receive a unique attributable identifier and SHALL be linked to the incident_id when one is assigned. The original event identity and history SHALL be preserved.

Correlation SHALL preserve, where applicable, the relationships among:
- detection and alert events;
- emergency activation and authorization;
- execution suspension or termination;
- network and runtime containment;
- identity, credential, and privilege events;
- agent, tool, and external-provider events;
- audit records and evidence references;
- incident investigation and remediation;
- recovery actions and validation results.

The applicable event_id, trace_id, execution_id, tenant_id, and incident_id relationships SHALL be maintained in accordance with CAIC-A10. Correlation SHALL preserve end-to-end attribution and event ordering without merging distinct events or overwriting their original identities.

## 16. Handoff to CAIC-A35 and CAIC-A22

Following emergency containment and preservation of available evidence, CAIC-A6 SHALL provide the emergency-control and containment record to CAIC-A35 for incident coordination and to CAIC-A22 for recovery planning, subject to the recovery-readiness determination governed by CAIC-A35 §28.

CAIC-A6 SHALL provide, at minimum:
- incident classification and incident identifier, where assigned;
- affected scope (per §5.4);
- Kill Switch level and actual containment scope;
- Runtime Binding revocation status;
- Execution Contract invalidation status;
- status of active, pending, asynchronous, and external operations, including unresolved outcomes;
- preserved evidence references and audit finalization status;
- status and validation evidence for the emergency control that performed containment;
- any containment action that failed, remains pending, or could not be independently verified;
- outstanding Deferred Approval obligations within the affected scope, including their authoritative CAIC-A3 record references, originating decision and execution references, current status, deadline, accountable authority, required follow-up, and linked evidence references, to the extent available and subject to applicable access controls.

The handoff of an outstanding Deferred Approval obligation SHALL preserve its authoritative record and identify the authority responsible for its continued handling. Where responsibility has not yet been accepted by a successor authority, the organization retaining governance responsibility SHALL remain accountable for continuity. CAIC-A6 SHALL provide the relevant containment and handoff information but SHALL NOT assume ownership of the obligation lifecycle, which remains governed by CAIC-A3.

CAIC-A6 SHALL retain responsibility for confirming and recording the actual result of its own emergency control and containment actions. A containment command or signal SHALL NOT be represented as successful containment without applicable verification.

CAIC-A35 SHALL coordinate incident response, investigation, remediation, and determine whether the incident satisfies the readiness conditions for technical recovery under §28. CAIC-A22 SHALL perform the technical Recovery Workflow through its canonical entry point in §12.1 and SHALL NOT begin reactivation merely because A6 has handed over the emergency record. Recovery SHALL remain subject to CAIC-A22 preconditions and applicable governance and authorization requirements.

An incomplete audit finalization status SHALL be disclosed to CAIC-A35 and CAIC-A22 and SHALL be handled under CAIC-A10, CAIC-A25, and CAIC-A22. It SHALL NOT delay mandatory emergency containment, be represented as complete, or by itself authorize reactivation.

CAIC-A6 SHALL NOT define a parallel incident-response or technical recovery procedure.

## 17. Monitoring Failure Emergency Path

Where a CAIC-A21 monitoring failure is detected, the implementation SHALL register and forward the MONITORING_FAILURE event in accordance with CAIC-A21 §39 and apply the applicable timers defined by CAIC-A21 §40 and CAIC-A22 §§41–42. A6 SHALL NOT establish a separate or competing monitoring-failure timer.
The response SHALL be determined by the failed control, the applicable risk classification and whether the remaining controls can still prevent and detect unsafe execution:
- Safe Degradation MAY be used only where the failure is an operational degradation, the conditions for Safe Degradation under CAIC-A26 §30.1 are satisfied, and the remaining controls continue to provide adequate security and execution control.
- Where a mandatory security, authorization, isolation or emergency-monitoring control is unavailable, or the remaining controls cannot assure safe execution, the implementation SHALL apply the applicable restrictive or fail-secure outcome under CAIC-A16 §39, including restriction, suspension, isolation or termination as required.
- Where the applicable A21/A22 conditions require emergency containment or Kill Switch activation, the implementation SHALL enforce it without substituting Safe Degradation or waiting for monitoring recovery.
Monitoring recovery and any return to controlled operation SHALL follow the canonical recovery and timer requirements in CAIC-A22. Successful restoration of the monitoring service alone SHALL NOT authorize reactivation.

## 18. Supply-Chain Emergency Path

Where CAIC-A31 detects a critical supply-chain compromise or equivalent integrity event, the system SHALL prevent continued use of the affected execution environment where continued operation creates unacceptable risk.

The applicable response MAY include:
```text
Compromise Detected
        ↓
Kill Switch / Isolation
        ↓
Credential Revocation
        ↓
Remediation and Integrity Verification
        ↓
A35 Recovery-Readiness Determination
        ↓
A22 Technical Recovery and Validation
        ↓
Controlled Reactivation
```

The sequence illustrates the required control outcomes and does not create a separate recovery workflow. Compromised environments SHALL NOT be automatically returned to service. Integrity verification SHALL establish that the affected environment and relevant artifacts are no longer compromised before technical recovery and reactivation are authorized under CAIC-A35 and CAIC-A22.

## 19. Identity Preservation

Emergency termination and recovery SHALL preserve attribution. The identities of:
- users;
- AI agents;
- services;
- workloads;
- administrators;
- emergency initiators
SHALL remain attributable throughout the incident lifecycle.
Recovery SHALL NOT result in previously unattributed or falsely attributed actions.
CAIC-A24 and CAIC-A27 SHALL provide the applicable identity mechanisms.

## 20. Interaction with Resilience

CAIC-A26 resilience mechanisms SHALL NOT override CAIC-A6.
The following SHALL NOT be used to bypass an active Kill Switch:
- retry;
- failover;
- backup provider;
- degraded mode;
- circuit recovery;
- automatic restart;
- workload migration.
When CAIC-A6 has terminated execution, resilience mechanisms MAY operate only within the remaining authorized recovery scope.

## 21. High Availability and Redundancy

For HIGH and CRITICAL systems, emergency control SHALL remain capable of preventing further controlled execution during the applicable partial infrastructure failures and failure conditions identified by the system's risk assessment.

The implementation SHALL provide an alternative emergency-control path in accordance with §5.5. The path and its dependencies SHALL be validated against common-mode and shared-dependency failures. Redundant controllers, audit storage, communication paths, identity dependencies, and monitoring paths MAY be used where appropriate to meet these functional requirements; no particular technology or redundant component architecture is mandated by this section.

Redundancy SHALL NOT create an alternative execution path that bypasses the Kill Switch.

## 22. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Emergency termination SHALL NOT depend exclusively on the component being terminated. |
| 2 | After successful Kill Switch activation, no unauthorized execution SHALL continue. |
| 3 | An invalidated Execution Contract SHALL NOT be reused. |
| 4 | A revoked Runtime Binding SHALL NOT authorize further execution. |
| 5 | Emergency termination SHALL result in a defined Safe State. |
| 6 | Emergency actions SHALL remain attributable even when evidence is incomplete. |
| 7 | Emergency state SHALL NOT be exited through an unauthorized automatic path. |
| 8 | Emergency safety enforcement SHALL take precedence over availability and execution completion. |
| 9 | Resilience mechanisms SHALL NOT override Kill Switch. |
| 10 | Kill Switch SHALL remain functional independently of AI cooperation. |
| 11 | Human approval SHALL NOT delay mandatory emergency enforcement. |
| 12 | Recovery SHALL NOT automatically restore previous trust or authority. |
| 13 | Tenant boundaries SHALL remain effective during emergency containment. |
| 14 | Sovereignty boundaries SHALL remain effective during emergency containment. |
| 15 | Available audit evidence SHALL be preserved during emergency termination; unavailable or incomplete evidence SHALL be recorded in accordance with §9 and SHALL NOT be represented as complete. |
| 16 | Emergency override SHALL be attributable and auditable. |
| 17 | Emergency exception SHALL be temporary, scoped and revocable. |
| 18 | Compromised credentials SHALL NOT survive emergency revocation. |
| 19 | Recovery SHALL require validation before unrestricted reactivation. |
| 20 | Emergency Scope SHALL map to a formal Kill Switch Level as defined in §6.2.1. |
| 21 | ECS SHALL NOT be recorded as Autonomy Level L0 in CAIC-A2 records. |
| 22 | Containment states SHALL NOT transition toward lower restriction without CAIC-A22 validation. |
| 23 | Kill Switch activation or emergency termination SHALL NOT cancel, waive, fulfill, or close an outstanding Deferred Approval obligation; its lifecycle SHALL remain governed by CAIC-A3. |

## 23. Prohibited Emergency Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Policy-Dependent Kill Switch | PROHIBITED |
| Kill Switch dependent on the AI model | PROHIBITED |
| Bypass after Kill Switch | PROHIBITED |
| Unauthorized automatic recovery | PROHIBITED |
| Unlogged activation | PROHIBITED |
| Undefined Safe State | PROHIBITED |
| Shared / unattributable emergency authority | PROHIBITED |
| Resilience override of Kill Switch | PROHIBITED |
| Automatic continuation of queued execution | PROHIBITED |
| Reuse of invalid Execution Contract | PROHIBITED |
| Reuse of revoked Runtime Binding | PROHIBITED |
| Network path bypassing emergency containment | PROHIBITED |
| Silent loss of emergency evidence | PROHIBITED |
| Treating incomplete audit as complete | PROHIBITED |
| Recovery without required validation | PROHIBITED |
| Recovery of compromised environment | PROHIBITED |
| Emergency override without attribution | PROHIBITED |
| Declaring an Emergency Scope without a corresponding Kill Switch Level | PROHIBITED |
| Recording ECS as Autonomy Level L0 | PROHIBITED |

## 24. Validation Requirements

CAIC-A6 SHALL be validated through CAIC-A4.
Validation SHALL verify, where applicable:
1. manual Kill Switch activation and attribution;
2. automatic Kill Switch activation under predefined conditions;
3. Execution Kill;
4. Session Kill;
5. Agent Kill;
6. Runtime Kill;
7. Tenant Kill;
8. Cluster Kill;
9. Emergency Scope → Kill Switch Level mapping (§6.2.1);
10. immediate prevention of new controlled actions;
11. execution termination and verification of actual termination results;
12. pending, queued, scheduled, asynchronous, background, retry, and external-operation handling;
13. tool-session termination or isolation;
14. network containment and bypass resistance;
15. Runtime Binding revocation;
16. Execution Contract invalidation;
17. primary emergency-path failure and invocation of the alternative path;
18. alternative-path independence and common-mode/shared-dependency failure;
19. Safe State transition, hierarchy directionality (§10.2), and protection against unauthorized modification, bypass, automatic unauthorized exit, policy override, and runtime manipulation (§10.3);
20. ECS enforcement (§10.5);
21. emergency authorization, trigger attribution, and separation of activation, incident coordination, recovery authorization, and incident closure; verification of Emergency Override scope, duration, expiry or revocation, and prohibition on bypassing mandatory safety prohibitions (§7);
22. emergency audit generation, mandatory A10 fields, evidence preservation, and AUDIT_TRAIL_INCOMPLETE handling;
23. prevention of unauthorized release, automatic recovery, restart, retry, failover, and reactivation;
24. supply-chain compromise containment and integrity verification;
25. recovery-readiness handoff to CAIC-A35 and technical recovery handoff to CAIC-A22 (§16);
26. controlled recovery, recovery validation, and validation before reactivation;
27. tenant and sovereignty boundary preservation during containment;
28. resilience bypass resistance.

For HIGH and CRITICAL systems, emergency mechanisms SHALL be tested periodically and after material changes. Test frequency and scope SHALL be determined under applicable CAIC validation and risk requirements. Testing SHALL include the alternative emergency path and its failure dependencies.

## 25. Minimum Conformance

A CAIC implementation within applicable CAIC-A6 scope SHALL demonstrate:
- Emergency Control Architecture;
- Kill Switch functionality across all applicable levels;
- Emergency Scope → Kill Switch Level mapping;
- Safe Runtime Termination and verification of actual enforcement results;
- execution-authority revocation, Execution Contract invalidation, and Runtime Binding revocation;
- network containment where applicable;
- Safe State and Safe State hierarchy directionality;
- ECS enforcement;
- independent primary and alternative emergency-control capability;
- emergency authorization and attributable activation;
- emergency audit and evidence preservation in accordance with CAIC-A10 and CAIC-A25;
- incident coordination and recovery-readiness handoff to CAIC-A35;
- technical recovery and recovery validation under CAIC-A22;
- validation of emergency-control effectiveness under CAIC-A4;
- continuous emergency capability;
- prevention of unauthorized release, restart, retry, failover, and reactivation.

Following confirmed containment, the implementation SHALL provide the handoff required by §16. Technical recovery SHALL remain subject to CAIC-A35 recovery-readiness determination and CAIC-A22 recovery preconditions and authorization.

Failure to satisfy an applicable mandatory CAIC-A6 requirement SHALL result in NON_COMPLIANT status in accordance with CAIC-A5 §37.2. Any resulting certification impact SHALL be determined separately under CAIC-A39 and the applicable certification scheme. An applicable certification scheme or certification scope SHALL NOT reduce or waive a mandatory CAIC-A6 requirement.

## 26. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture and boundaries |
| CAIC-A2 | Autonomy and execution profiles; ECS is distinct from L0 |
| CAIC-A3 | Policy constraints |
| CAIC-A4 | Emergency validation |
| CAIC-A5 | Continuous compliance and evidence governance |
| CAIC-A10 | Immutable emergency audit |
| CAIC-A11 | Human accountability / AISO; emergency authority (per §23) |
| CAIC-A12 | Pre-deployment System Approval (not real-time emergency authorization) |
| CAIC-A13 | Lifecycle transition and reassessment |
| CAIC-A15 | Compliance Statement impact |
| CAIC-A16 | Runtime emergency enforcement; RSL naming and fail-secure outcomes |
| CAIC-A17 | MCP / tool containment |
| CAIC-A18 | Agent execution termination |
| CAIC-A20 | Observability and event correlation |
| CAIC-A21 | Threat and monitoring triggers |
| CAIC-A22 | Runtime recovery / incident recovery — authoritative for Recovery Workflow (§12.1) |
| CAIC-A23 | Execution Contract and Runtime Binding control |
| CAIC-A24 | Workload identity; Runtime Instance binding |
| CAIC-A25 | Evidence and cryptographic integrity |
| CAIC-A26 | Resilience interaction; Safe Degradation as implementation of Safe State (§10.2) |
| CAIC-A27 | Agent identity and attestation |
| CAIC-A28 | Policy constraints |
| CAIC-A29 | Tenant boundaries and Tenant Lifecycle; Level 5 Tenant Kill remains an emergency-control outcome |
| CAIC-A30 | Credential revocation and key controls |
| CAIC-A31 | Supply-chain emergency triggers |
| CAIC-A33 | Data protection and canonical Sovereignty Domains (§34.1) |
| CAIC-A35 | Incident response |
| CAIC-A36 | Business continuity |
| CAIC-A39 | Certification impact is determined separately; certification scope does not alter Kill Switch applicability |
| CAIC-A40 | Execution environment isolation; Runtime Instance boundary definition |
| CAIC-A41 | Network containment |

## 27. Final Normative Principle

The following is a conceptual control lifecycle, not a mandatory technical execution order; containment actions MAY be initiated concurrently or in an implementation-specific order consistent with §§5.3 and 8.2.

A CAIC-controlled AI system within applicable CAIC-A6 scope SHALL remain capable of being placed into a defined Safe State through an emergency control mechanism that is independent of the normal AI execution path.
The system SHALL be capable of:
```text
DETECT → CONTAIN → STOP → ISOLATE
   → REVOKE → PRESERVE → VALIDATE → RECOVER
```
The fundamental CAIC requirement is:
An AI system SHALL NOT be permitted to continue executing merely because it is difficult, expensive, or operationally inconvenient to stop it.
Emergency control is therefore not an auxiliary availability feature. It is a mandatory execution-governance boundary.
