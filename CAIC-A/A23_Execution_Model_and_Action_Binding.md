# CAIC-A23 — Execution Model & Action Binding

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A23 establishes the normative model within which every AI system action must be: (1) unambiguously defined; (2) linked to the source of intent; (3) linked to the Execution Context; (4) linked to a valid Execution Contract; (5) authorized; (6) constrained by the applicable autonomy level; (7) linked to a specific target, resource, tool, and parameters; (8) continuously controlled until completion or termination; (9) fully reconstructable from audit evidence.

CAIC-A23 defines what constitutes an executable action and how that action obtains and retains the right to execution.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Execution Object | The structured representation of a controlled action defined in §5. |
| Execution Context | The conditions defined in §6. |
| Execution Contract | The bound artifact defined in §15. |
| Intent Binding | The linkage defined in §13. |
| Action Binding | The linkage defined in §20. |
| Continuous Authorization | The principle defined in §27. |
| Effective Authority | The authority sequence defined in CAIC-A3 §28.4, applying the typed Intersection semantics defined in CAIC-A2 §§13–13.1. |
| Completion Attack | The attack pattern defined in §53. |
| Sovereignty Domains Checklist | The canonical checklist defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A23 applies to: AI systems; AI agents; autonomous agents; multi-agent systems; orchestrators; AI-generated code; tool calls; MCP actions; RAG-derived actions; API calls; external communications; transactions; asynchronous and delayed actions; actions affecting physical or digital systems.

CAIC-A23 applies regardless of deployment model: cloud, SaaS, enterprise, on-premises, private cloud, edge, local, sovereign, hybrid, or air-gapped.

## 3. Architectural Role

CAIC-A23 is the protocol for the execution model and action binding.

CAIC-A23 does not replace: CAIC-A12 (Approval Gates); CAIC-A16 (Runtime Security Layer); CAIC-A17 (MCP / Tool Security); CAIC-A18 (Agent Execution Control); CAIC-A19 (RAG Security Architecture); CAIC-A21 (Runtime Behavior Monitoring); CAIC-A22 (Runtime Recovery); CAIC-A25 (Cryptographic Integrity / Evidence); CAIC-A40 (Execution Isolation); CAIC-A41 (Network / External Communication Control).

CAIC-A16 provides runtime enforcement. CAIC-A23 defines the execution object, its context, binding, and authorization semantics.

Canonical owner. CAIC-A23 is the canonical owner of the execution lifecycle state machine (§7). CAIC-A16 §41 consumes this state machine for runtime enforcement and references it rather than independently restating it.

## 4. Fundamental Principles

Every executable action SHALL satisfy the following principles:

Explicitness — The action must be explicitly defined.

Traceability — The action must be linked to the source of intent.

Authorization — The action must have valid authorization.

Binding — The action must be linked to a specific execution context.

Non-transferability — The right to one action must not automatically transfer to another.

Least Authority — The action must have only the necessary authority.

Continuous Authorization — Authorization remains valid only while conditions persist.

Fail-Secure — Inability to prove permissibility results in denial or restriction.

Auditability — Material actions must be reconstructable.

Reference-Not-Restate — Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A2 §34, CAIC-A3 §26, CAIC-A10, CAIC-A12 §19, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Execution Object

Each Controlled Action SHALL be represented by an Execution Object (EO). The EO represents the governed execution instance, its authorization basis, applicable Execution Context, and lifecycle; it is distinct from the Action Object describing the specific operation.

The EO SHALL contain the fields and authoritative references specified in §51. identity identifies the authority subject whose authority is the basis for the action. agent_id identifies the immediate acting AI agent where applicable. These identities are distinct and SHALL NOT substitute for one another. Where no AI agent is the immediate actor, agent_id SHALL be absent. Where no identifiable authority subject can be established, the Controlled Action SHALL NOT proceed.

The EO SHALL reference authoritative Intent, Execution Contract, and Action records and their applicable bindings. Identifiers alone SHALL NOT establish that a binding exists or is valid. Binding records SHALL be independently verifiable and attributable to execution_id.

Upon authorization, the EO's authorization-relevant core bindings and Execution Context representation SHALL remain immutable. Attributable lifecycle-state transitions and evidence-reference updates remain permitted under §§7 and 50. A material change requiring reauthorization SHALL be represented by a new EO and execution_id under §§6, 23, and 28.

## 6. Execution Context

The Execution Context defines the authorization-relevant conditions under which a Controlled Action is evaluated and permitted. It SHALL include the Allowed Autonomy value, the Autonomy Ceiling, and the Pre-Execution Assessed Autonomy value and authoritative assessment reference, all bound to the complete requested execution path. As applicable, it SHALL also include: authority-subject identity; tenant and AI System; workload and agent identity; the exact `agent_session_id`, where an AI Agent is the immediate executor; the applicable `delegation_id`, exact `delegation_record_version`, and `delegation_authority_ref` where delegated authority is relied upon, together with `delegation_authority_version` where the authoritative source record exposes a version; execution environment and isolation; deployment, artifact, revision, and security-relevant configuration; exact Policy Set ID and version; evaluated Policy Object identifiers and versions; the applicable Policy Configuration Binding; Policy Decision Reference; risk and autonomy constraints; applicable authorization requirements and approval requirements and constraints; target, resource, tool, privilege, and scope; network, data, and sovereignty constraints; trust, attestation, integrity, and monitoring state; and any other condition material to authorization.

Agent Identity State Snapshot. Where an AI Agent is the immediate actor, the immutable Execution Context SHALL preserve the Agent Identity state basis used for authorization, including:
- agent_id;
- the authoritative Agent Identity Record reference and identity_record_version;
- Agent Identity Authority reference and applicable authority scope;
- Agent Identity Lifecycle State;
- all applicable Agent Identity Conditions and their scope;
- the authoritative Attestation Record reference, Attestation State, and the `attestation_level` established by that record;
- the Attestation Authority reference and applicable scope;
- the authoritative Trust Assessment Record reference and Agent Trust State;
- the Trust Authority reference and applicable scope;
- the relevant effective-time and validity information required to reconstruct the authorization basis.

Where the Agent Identity or Agent Trust Assessment relies on the provenance or integrity of an agent artifact, the immutable Execution Context SHALL also preserve the authoritative artifact identity and version, the applicable CAIC-A31 Supply Chain Trust State, and the exact authoritative record/evidence reference and version used for the authorization decision, where exposed by the authoritative source.

CAIC-A31 remains the sole owner of the Supply Chain Trust State. This snapshot SHALL NOT redefine, copy as an independently maintained state, or replace the authoritative A31 record. The existing artifact-integrity and trust enforcement requirements under CAIC-A16 §§10 and 22 apply to the current authoritative state; a historical Execution Context snapshot SHALL NOT substitute for current runtime verification.

The Agent Identity, Attestation, and Trust references SHALL identify the authoritative records relied upon for the decision. Where the authoritative source exposes a record version, the exact version relied upon SHALL be preserved.

This snapshot SHALL remain immutable after authorization. It records the state basis on which the original authorization was made; it SHALL NOT be silently updated when an authoritative state changes.

The snapshot does not replace current runtime verification. The current applicability and validity of the relevant Agent Identity, Conditions, Attestation, and Trust are subject to runtime verification under CAIC-A16 before execution and at the applicable subsequent Controlled Action boundaries. A material change SHALL be handled under CAIC-A23 §28 and CAIC-A16 §§22 and 28.4.

The existing rules for immutable Execution Context, execution_context_ref, new Execution Object creation after material change, and preservation of historical context remain unchanged.

Approval requirements and constraints form part of the Execution Context where applicable. The resulting Approval decision, approval evidence, and subsequent changes in Approval status SHALL be maintained as separate authoritative records linked to the exact Action Object version and Execution Context reference. They SHALL NOT be incorporated by modifying or replacing the frozen Execution Context.

For every Controlled Action, the Execution Context SHALL also include the authoritative AI System Lifecycle State, its `lifecycle_version`, and a reference to the corresponding Lifecycle Transition Record under CAIC-A13 §11.

**Runtime Binding.** Runtime Binding is the verifiable binding of an authorized execution to its applicable Execution Context, runtime state, identity, Execution Contract, exact Policy Set ID and version, evaluated Policy Object versions, Policy Configuration Binding, Policy Decision Reference, applicable Approval records, their exact action and context bindings, and their current validity state, and permitted execution scope, consistent with CAIC-A1 §1.1. CAIC-A23 owns the execution-binding model. Runtime Binding is represented through the authoritative Execution Object and its linked context, Intent, Action, Contract, and authorization records; it SHALL NOT require a separate or competing authorization model or standalone object. Runtime Binding is verified and enforced at runtime under CAIC-A16 §§22 and 27. CAIC-A24 supplies applicable workload-identity requirements but does not own the Runtime Binding model.

**Canonical Execution Context Reference.** Each EO SHALL contain an execution_context_ref identifying the exact context instance or version evaluated for authorization. CAIC-A23 is the canonical owner of this reference model, its semantics, and immutability. Other protocols MAY consume it but SHALL NOT define a competing model.

The authoritative reference SHALL be established by a trusted execution-environment control plane, context authority, or equivalent function, regardless of physical or logical architecture, subject to CAIC-A40. It SHALL be available to the CAIC-A16 authorization gateway function for resolution and verification against the environment actually observed or independently verified. The gateway is a function and need not be a separate physical or logical component.

The acting agent SHALL NOT establish, select, replace, or modify the authoritative reference. An agent assertion or an environment under its control SHALL NOT be accepted as the sole authority.

**Lifecycle State Binding.** The Execution Context SHALL bind the AI System Lifecycle State to the authoritative `lifecycle_version` and `lifecycle_record_id` established under CAIC-A13 §11. This binding SHALL identify the Lifecycle State and transition record on which the authorization decision is based. The Lifecycle State and its version SHALL be treated as authorization-relevant context attributes. CAIC-A13 remains the sole owner of the AI System Lifecycle State and its authoritative resolution; this section does not establish a separate lifecycle state model or registry.

The Lifecycle State and `lifecycle_version` recorded in the Execution Context SHALL represent a snapshot of the authoritative effective Lifecycle State at the time of authorization. This snapshot SHALL NOT automatically update when the authoritative Lifecycle State subsequently changes. An effective change to the authoritative Lifecycle State or its version SHALL invalidate the prior authorization basis for subsequent Controlled Actions in accordance with CAIC-A23 §28 and CAIC-A16 §28.6. A future-dated committed transition SHALL NOT invalidate the prior authorization before its `valid_from` time. The prior Execution Context SHALL remain an immutable record of the context on which its original authorization was based.

The EO SHALL preserve either an immutable inline context snapshot or an integrity-protected reference to an immutable, versioned, retrievable snapshot. The representation SHALL permit reconstruction and independent verification. The reference identifies the context; it does not prescribe snapshot storage.

Where an Execution relies on delegated authority, its frozen Execution Context SHALL preserve the exact Delegation Record identity and version and the applicable delegation-authority reference and, where exposed by the authoritative source record, its exact version. The exact `agent_session_id` SHALL be preserved as an authorization-relevant Execution Context attribute where an AI Agent is the immediate executor. Its current validity SHALL be re-verified before subsequent Controlled Actions under CAIC-A16 and CAIC-A18.

The `mcp_authorization_session_id` SHALL be preserved as a separate reference to the applicable CAIC-A17 MCP Authorization Session record and correlated in the applicable evidence under CAIC-A10. It SHALL NOT, by itself, constitute an immutable Execution Context attribute or replace the current mutable validity status of the referenced MCP Authorization Session. Its current validity SHALL be verified under CAIC-A17 before each applicable MCP authorization use.

Replacement of a CAIC MCP Authorization Session alone SHALL NOT require a new Execution Object where the Agent Session and all other authorization-relevant Execution Context attributes remain unchanged. Such replacement SHALL require a fresh CAIC-A17 authorization. A cached ALLOW SHALL NOT be transferred between MCP Authorization Sessions.

A change of the applicable Agent Session SHALL be treated as an authorization-relevant Execution Context change and SHALL require reassessment under this section.

Stable authorization-relevant attributes MAY include artifact digest, deployment/revision, security-relevant configuration, policy, trust and attestation, Pre-Execution Assessed Autonomy and its assessment reference, applicable autonomy constraints, workload identity, environment identity, and isolation properties. The pre-execution assessment SHALL be bound to the exact requested execution path and context evaluated for authorization. Transient attributes such as PID, MCP protocol or transport session identifiers, process-instance ID, and restart ID MAY be evidence but SHALL NOT by themselves create a new Execution Context reference. A transient change requires a new reference only if it changes an authorization-relevant condition.

For avoidance of doubt, `agent_session_id` SHALL NOT be treated as a transient session identifier for this purpose. It remains an authorization-relevant Execution Context attribute as specified above.

The separate `mcp_authorization_session_id` reference SHALL retain the treatment specified above.

Authority-subject, workload, and agent identities SHALL remain distinct and be verified under CAIC-A24/A27. Identity and trust state relied upon by the context authority SHALL be verifiable under CAIC-A24/A40.

The execution_context_ref and its context representation SHALL be established and frozen before any required human approval is requested. The frozen reference SHALL identify the exact Execution Context presented as part of the approval basis and subsequently used for Contract Confirmation and Runtime Authorization.

The Approval decision and its validity state SHALL be verified through the separate authoritative Approval record. Obtaining, renewing, revoking, or otherwise changing an Approval SHALL NOT modify the frozen Execution Context or its reference. At execution start, the actual context SHALL be checked against that frozen reference. A material change invalidates prior authorization for subsequent Controlled Actions and requires a new EO, execution_id, context reference, and authorization, with an attributable predecessor relationship. The prior EO, ID, authority-subject and acting-agent bindings, authorization decision, and context representation remain unchanged. Lifecycle transitions and evidence updates remain permitted under §§7 and 50.

During in-progress execution, a material context change SHALL prevent continuation beyond the current atomic step unless reauthorization has been completed against the new context. Prior authorization SHALL NOT be extended or transferred.

## 7. Execution Lifecycle / State Machine

CAIC-A23 is the canonical owner of the Execution Object lifecycle state machine. Runtime enforcement of this state machine is provided by CAIC-A16 under CAIC-A16 §41; the canonical lifecycle sequence and permitted transitions remain defined by CAIC-A23.

### 7.1 Primary Lifecycle Sequence

The primary lifecycle sequence is:

```text
REQUESTED
   ↓
VALIDATING
   ↓
POLICY_EVALUATION
   ↓
[WAITING_APPROVAL]  (where any mandatory pre-execution Approval is required under applicable CAIC requirements)
   ↓
AUTHORIZED
   ↓
EXECUTING
   ↓
POST_VALIDATION
   ↓
COMPLETED
   ↓
AUDIT_FINALIZATION
```

Before any transition to WAITING_APPROVAL, the specific Action Object (AO) for the Controlled Action SHALL be fully defined and linked to the applicable Execution Object (EO), Intent, and immutable Execution Context through the authoritative bindings required by §§13 and 20.

The AO SHALL identify the specific operation and all material authorization-relevant parameters necessary to describe the action to be approved, including, as applicable: the immediate actor; target and recipient; resources; tool or execution component; action parameters; required privilege and scope; expected effect; and, for external communications or transactions, the destination, recipients, content, attachments, and delivery or transaction parameters.

The exact AO version and Execution Context reference forming the basis of the approval request SHALL be identifiable and independently verifiable. Where human approval is required, the approval process SHALL present the approver with the specific action and its material parameters before the approval decision is made.

The approval decision SHALL be bound to the exact AO version and Execution Context reference presented for approval. Approval of an Intent, task description, or general execution objective alone SHALL NOT constitute approval of the specific Controlled Action.

While approval is pending, the action SHALL NOT be executed. Any material change to the AO or its authorization-relevant Execution Context SHALL invalidate the pending approval basis. The changed action SHALL undergo the applicable re-evaluation and approval process before it may proceed.

Where any mandatory pre-execution Approval is required, whether through a human approver or an automated approval mechanism permitted by the applicable Approval Policy, WAITING_APPROVAL SHALL occur after POLICY_EVALUATION and before AUTHORIZED. AUTHORIZED SHALL NOT be reached until all mandatory approvals have been obtained, verified, and remain valid for the exact Action Object version and immutable Execution Context. Where human approval is required, the specific action and its material parameters SHALL be presented to the authorized human approver before the approval decision is made. WAITING_APPROVAL SHALL NOT follow AUTHORIZED.

Where approval is not required, POLICY_EVALUATION MAY transition directly to AUTHORIZED, subject to all applicable authorization requirements. Before any transition to AUTHORIZED, Contract Confirmation under CAIC-A3 §28.5 SHALL be completed and recorded as a precondition within that transition; it SHALL NOT create a separate Execution Object lifecycle state.

A Deferred Obligation Record under CAIC-A3 §21.2 is not a mandatory pre-execution Approval awaiting receipt. Where the applicable policy expressly permits the specific Controlled Action to proceed under an ALLOW subject to such an obligation, POLICY_EVALUATION MAY transition directly to AUTHORIZED before the obligation is fulfilled, provided that the obligation is recorded in its authoritative workflow/task-management record and its fulfillment requirements, deadline, scope, dependent actions, and failure consequences are enforceably linked to the Execution Contract and Runtime Authorization under CAIC-A16 §28.5. This paragraph does not permit execution where mandatory pre-execution Approval is required.

### 7.2 Permitted Alternative Transitions

The following alternative transitions are permitted:

| From | To | Conditions |
| --- | --- | --- |
| VALIDATING | BLOCKED | A mandatory validation or security requirement fails. |
| VALIDATING | FAILED | A non-recoverable processing failure prevents safe validation. |
| POLICY_EVALUATION | BLOCKED | The applicable policy or authorization outcome denies the action. |
| POLICY_EVALUATION | AUTHORIZED | No mandatory pre-execution Approval is required. Where the ALLOW is subject to a Deferred Obligation Record, the applicable policy expressly permits the specific Controlled Action to proceed under that obligation in accordance with CAIC-A3 §21.2. The specific AO, Intent and immutable Execution Context are established and bound; any Deferred Obligation Record is recorded and enforceably linked under §15 and CAIC-A16 §28.5; Contract Confirmation under CAIC-A3 §28.5 is completed and recorded; and the Runtime Authorization Decision under CAIC-A16 §27 authorizes the Controlled Action. This transition SHALL NOT bypass any mandatory pre-execution Approval requirement. |
| POLICY_EVALUATION | WAITING_APPROVAL | A mandatory pre-execution Approval is required under applicable CAIC requirements, whether human or automated; the specific AO, applicable Intent and immutable Execution Context have been established and bound to the EO; the exact action and its material parameters are available to the applicable approval mechanism. Where human approval is required, the action and its material parameters SHALL be presented to the authorized human approver. |
| WAITING_APPROVAL | AUTHORIZED | All mandatory human and automated approvals are obtained, verified, remain valid, and are bound to the exact AO version and Execution Context reference approved; the final Execution Contract is linked to each applicable Approval record and does not expand the approved action scope; Contract Confirmation under CAIC-A3 §28.5 is completed and recorded; and the Runtime Authorization Decision under CAIC-A16 §27 authorizes the Controlled Action. |
| WAITING_APPROVAL | BLOCKED | Approval is denied or expires without authorization. |
| WAITING_APPROVAL | TERMINATED | The request is cancelled or terminated before authorization. |
| AUTHORIZED | TERMINATED | The authorized execution is cancelled or terminated before execution begins. |
| AUTHORIZED | BLOCKED | Before transition to EXECUTING, the authorization on which the AUTHORIZED state rests ceases to be valid or cannot be verified as valid under §§27–28, including where verification of the actual execution environment against the frozen Execution Context fails. The record SHALL identify the invalidating condition, its detection time, and, where established by the applicable authoritative source, its effective time and reference. This transition does not apply to a termination instruction or condition, which remains governed by the general rule for TERMINATED. |
| EXECUTING | POST_VALIDATION | The authorized execution activity has concluded and is ready for post-validation. |
| EXECUTING | RESTRICTED | Runtime enforcement imposes a restriction that can be applied without exceeding or invalidating the existing authorization. |
| EXECUTING | SUSPENDED | Execution must pause pending resolution, verification, or reauthorization. |
| EXECUTING | TERMINATED | A termination instruction or mandatory termination condition applies. |
| EXECUTING | FAILED | A failure prevents safe continuation or completion. |
| RESTRICTED | POST_VALIDATION | The restricted execution activity has concluded and is ready for post-validation. |
| RESTRICTED | SUSPENDED | The restriction cannot safely be maintained while execution continues. |
| RESTRICTED | TERMINATED | A termination instruction or mandatory termination condition applies. |
| RESTRICTED | FAILED | A failure prevents safe continuation or completion. |
| SUSPENDED | EXECUTING | The suspension reason is resolved, the original authorization remains valid, and required verification is complete. |
| SUSPENDED | RESTRICTED | Resumption is permitted only under enforceable restrictions within the still-valid authorization scope. |
| SUSPENDED | TERMINATED | Execution is terminated instead of resumed. |
| SUSPENDED | FAILED | Recovery or verification fails and safe continuation is not possible. |
| POST_VALIDATION | COMPLETED | Post-validation confirms completion within the authorized Execution Contract. |
| POST_VALIDATION | BLOCKED | Post-validation detects a violation or condition that prohibits acceptance of completion. |
| POST_VALIDATION | FAILED | Post-validation cannot establish a safe and valid outcome. |
| COMPLETED | AUDIT_FINALIZATION | Required completion evidence is submitted for audit finalization. |

A failure that prevents safe processing MAY transition any non-terminal state to FAILED. A mandatory termination instruction MAY transition any non-terminal state to TERMINATED. These transitions SHALL be attributable and auditable.

### 7.3 State Semantics and Terminality

- **RESTRICTED** is a non-terminal constrained state. Controlled Actions MAY continue only to the extent that the restriction is enforceable and remains within the existing valid authorization, Action Binding, and Execution Context. A restriction that changes the authorized scope or invalidates an authorization assumption SHALL require suspension and reauthorization under §§27–28.
- **SUSPENDED** is a non-terminal paused state. No further Controlled Action SHALL occur until the conditions for resumption in §35 are satisfied. If material authorization-relevant conditions have changed, the prior EO SHALL NOT be resumed for further Controlled Actions; §§23 and 28 apply.
- **BLOCKED**, **TERMINATED**, **FAILED**, and **AUDIT_FINALIZATION** are terminal for the corresponding EO. A new intended execution SHALL use a new EO and execution_id. A terminal state SHALL NOT be reset, reopened, or silently replaced.
- **COMPLETED** records completion of the execution activity; transition to AUDIT_FINALIZATION completes the defined lifecycle sequence. Completion SHALL NOT authorize another action.

Audit Finalization under CAIC-A10 §9 applies to every controlled execution path, irrespective of its terminal outcome. It is an evidentiary requirement and does not require or create a transition out of the terminal Execution Object states BLOCKED, TERMINATED, or FAILED. Evidence for these outcomes SHALL be preserved through attributable evidence-reference updates under §§5 and 50.

The Execution Object state AUDIT_FINALIZATION represents the lifecycle stage following COMPLETED and SHALL NOT be interpreted as establishing successful Audit Finalization under CAIC-A10 §9. Successful or incomplete Audit Finalization is determined under CAIC-A10 §§9 and 21.

Undefined transitions are PROHIBITED. Every transition SHALL be controlled, attributable, and auditable. An implementation SHALL NOT infer permission to execute from a state name alone; authorization requirements remain independently enforceable under §§20 and 27–28.

### 7.4 Runtime-Enforcement Relationship

See CAIC-A16 §41 for the runtime-enforcement requirements applicable to this section.

## 8. State Integrity

Execution state SHALL be: unambiguous; consistent; protected against unauthorized modification; bound to execution_id; consistent with policy and authorization state.

Inability to reliably determine execution state SHALL be treated as a security-relevant failure.

## 9. REQUESTED / VALIDATING

REQUESTED means the action has been formed but has not yet received the right to execution.

VALIDATING means the structure of the Execution Object, identity, context, and required mandatory attributes are passing initial verification.

REQUESTED MUST NOT mean authorization.

## 10. Policy Evaluation

Before execution, the action SHALL undergo applicable policy evaluation.

Policy evaluation SHALL consider at least: risk class; autonomy; identity; action type; target; resource; environment; data classification; security state; approval requirements; network constraints; sovereignty constraints.

The policy evaluation SHALL produce one of the normative decision types defined in CAIC-A3 §22: ALLOW; DENY; REQUIRE_APPROVAL; REQUIRE_ISOLATION; REQUIRE_HUMAN_REVIEW; or TERMINATE_EXECUTION.

Runtime enforcement outcomes and execution states SHALL remain distinct from policy decisions and SHALL be handled according to CAIC-A16 §26.1 and the applicable execution lifecycle. In particular, RESTRICT is a runtime restriction outcome; SUSPEND is an execution state; and ESCALATE SHALL resolve to the applicable normative decision, such as REQUIRE_APPROVAL or REQUIRE_HUMAN_REVIEW. RESTRICT, ESCALATE, and SUSPEND SHALL NOT be represented as additional canonical policy decision types.

## 11. Intent

Intent is a normalized description of the purpose for which the action is initiated.

Intent SHALL be separated from the specific action.

AI-generated output is not automatically authorization or trusted intent.

## 12. Intent Sources & Normalization

The source of Intent SHALL be defined.

Permissible sources may include: authorized human; authorized system; approved workflow; policy-defined automation; authorized agent; delegated authority.

Intent SHALL be normalized into a controlled representation before being used for execution.

## 13. Intent Binding

Each Controlled Action SHALL be linked to a specific Intent through an authoritative Intent Binding record attributable to the applicable execution_id.

The binding process SHALL preserve the following authorization relationship:

Intent → Execution Context → Action Object.

The specific Action Object (AO) SHALL be established and authoritatively bound to the Execution Object (EO), Intent, and applicable immutable Execution Context before any required human approval is requested.

The Intent Binding and Action Binding SHALL identify the exact Intent and AO applicable to the Controlled Action. The AO reference SHALL identify the exact action version and its material authorization-relevant parameters. Identifiers alone SHALL NOT establish the validity or completeness of a binding.

Where Approval is required, the Approval record SHALL be bound to the exact AO version and immutable Execution Context reference applicable to the specific action. This requirement applies to human and automated Approval mechanisms. Where human approval is required, the exact AO version and its material parameters SHALL be presented to the authorized human approver before the approval decision. Approval of an Intent or general task objective alone SHALL NOT constitute approval of the specific Controlled Action.

Following approval, the final Execution Contract SHALL be linked to the same Intent, AO, Execution Context, and applicable Approval record. The complete authorization relationship for an approved Controlled Action SHALL therefore preserve:

Intent → Execution Context → Action Object → Approval → Execution Contract → Runtime Authorization.

Where approval is not required, the Approval link is not applicable; all other applicable binding and authorization requirements remain mandatory.

The final Execution Contract SHALL materialize the Effective Authority applicable to the specific Controlled Action and SHALL NOT expand the action scope or permissions established by the applicable authority, policy, and approval constraints.

Any material change to the AO or its authorization-relevant parameters after approval SHALL invalidate the applicability of that Approval to the changed action. The changed action SHALL undergo the applicable re-evaluation, approval, and reauthorization process before execution.

An action for which any mandatory Intent Binding, Action Binding, Execution Context reference, applicable Approval binding, Execution Contract binding, or Runtime Authorization Decision is absent, invalid, mismatched, or unverifiable MUST NOT be executed.

## 14. Intent Immutability / Drift

After authorized execution has begun, Intent Binding SHALL NOT be silently changed.

A change in the purpose, material meaning, or scope of the action SHALL be considered Intent Drift.

Intent Drift SHALL initiate revalidation.

## 15. Execution Contract

The Execution Contract defines the permissible execution conditions.

It SHALL include at least: execution scope; authorized actions; identity; autonomy limit; exact `policy_set_id` and `policy_set_version`; evaluated Policy Object identifiers and versions; the applicable Policy Configuration Binding reference; Policy Decision Reference; `config_transaction_id`; resources; targets; time validity; constraints; approval requirements; security conditions.

**Action Class and Action Purpose Binding.**

For each Controlled Action covered by the Execution Contract, the Contract SHALL explicitly identify and bind:

1. `action_class` — the applicable Action Class under CAIC-A2 §7.1, identifying the autonomy classification applicable to that specific Controlled Action;
2. `action_purpose` — the primary Action Purpose of that specific Controlled Action, using the controlled values established by CAIC-A13 §32.1;
3. the corresponding `action_id` or other authoritative Action reference, enabling independent verification that both attributes apply to the specific Controlled Action.

The `action_class` SHALL use the applicable CAIC-A2 classification. L0–L4 SHALL retain their definitions under CAIC-A2 §§7.1–7.6. L5 SHALL remain reserved and SHALL NOT be used as an executable Action Class unless the requirements and unlock conditions under CAIC-A2 §7.7 have been satisfied and are supported by attributable, independently verifiable evidence, including the applicable ratified extension protocol and certification and approval records.

The `action_purpose` SHALL use one of the controlled values established by CAIC-A13 §32.1. Where `OTHER` is used, the Contract SHALL reference the explicit, action-specific authorization and Lifecycle State admissibility determination required by CAIC-A13 §32.1.4.

The Action Class and Action Purpose SHALL be determined from the actual requested action, its intended effects, and the applicable authority and execution scope. They SHALL NOT be inferred solely from a tool name, API endpoint, workflow label, agent role, or declared task description.

Where an Execution Contract covers multiple Controlled Actions, the Contract SHALL maintain an unambiguous Action Class and Action Purpose binding for each action. A binding applicable to one action SHALL NOT automatically apply to another action.

Missing, ambiguous, conflicting, or unverifiable Action Class or Action Purpose information SHALL render the affected Controlled Action unauthorized and SHALL prevent its execution.

The Action Class and Action Purpose bindings SHALL be treated as material authorization parameters. Any change to either attribute after authorization SHALL require controlled re-evaluation and reauthorization in accordance with §§16–17 and the applicable requirements of CAIC-A16.

**Binding to the Approved Action.**

For each Controlled Action, the Execution Contract SHALL reference the exact Action Object version, Intent, and immutable Execution Context on which the authorization process is based.

Where Approval is required, the Execution Contract SHALL reference each applicable authoritative Approval record bound to the exact Action Object version and immutable Execution Context under §§13 and 16. This requirement applies to human and automated Approval mechanisms.

The Execution Contract SHALL preserve the identity and material authorization-relevant parameters of the approved Action Object. It MAY impose stricter execution constraints or narrower permissions, but SHALL NOT change the approved action, introduce additional recipients, targets, resources, tools, operations, or material parameters, or otherwise expand the approved scope.

A restriction or modification that changes the material characteristics of the approved action SHALL NOT be treated as an automatically permissible narrowing. It SHALL require the applicable re-evaluation and, where the change affects the action presented for approval, renewed human approval.

The Contract SHALL NOT be used to cure a missing, invalid, expired, or mismatched Approval, Intent Binding, Action Binding, or Execution Context reference.

**Deferred Obligation Binding.**

Where an applicable policy permits a Controlled Action to proceed under a Deferred Obligation Record of type `Approval` or `Human_Review` in accordance with CAIC-A3 §21, the Execution Contract SHALL identify and bind the obligation using, at minimum:

- `policy_basis_ref` — a resolvable reference to the applicable Policy Object, its exact version, and the specific provision imposing or governing the obligation;
- `originating_policy_decision_object_ref` — a resolvable reference to the specific Policy Decision Object that imposed the obligation;
- `deferred_obligation_record_ref` — the authoritative, resolvable reference to the Deferred Obligation Record;
- `deferred_obligation_id` — the unique identifier of that record, used for query, join, and correlation; it SHALL equal the referenced record's `obligation_id`;
- `obligation_type` — exactly `Approval` or `Human_Review`, matching the authoritative record;
- `obligation_deadline` — the absolute deadline by which valid type-specific fulfillment is required, matching the authoritative record;
- `obligation_scope` — a representation of the exact action, AO version, execution context, and scope identified by the authoritative record's `scope_ref`; it SHALL NOT establish a separate or conflicting scope;
- `dependent_actions` — the authoritative references to subsequent Controlled Actions whose authorization depends on fulfillment of the obligation;
- `failure_consequences` — the applicable consequences if fulfillment is not achieved in accordance with the obligation.

The authoritative Deferred Obligation Record SHALL remain the sole source of the obligation's current status and authoritative scope content. The Execution Contract SHALL preserve the binding and enforcement-relevant terms and SHALL NOT replace or become the authoritative workflow/task-management record.

The `policy_basis_ref` and `originating_policy_decision_object_ref` SHALL remain distinct: the former identifies the applicable Policy Object version and provision; the latter identifies the specific decision instance that imposed the obligation. The `deferred_obligation_record_ref` SHALL resolve to the authoritative record, and `deferred_obligation_id` SHALL match its `obligation_id`. A missing, unresolved, mismatched, ambiguous, or unverifiable mandatory reference SHALL render the binding invalid and the affected Controlled Action SHALL be blocked pending reconciliation. The same rule applies where the declared `obligation_type`, deadline, or scope conflicts with the authoritative record.

The authoritative record SHALL maintain references to all dependent Controlled Actions whose authorization depends on its fulfillment. Each dependent Controlled Action's Execution Contract SHALL reference each applicable prerequisite obligation using `deferred_obligation_record_ref` and `deferred_obligation_id`. The two directions of reference SHALL be consistent; where they are not, the affected dependent Controlled Action SHALL be blocked pending reconciliation.

A Deferred Obligation Record and its `dependent_actions` list SHALL NOT independently grant authority to execute any dependent Controlled Action. Each dependent Controlled Action SHALL have its own Execution Contract and Runtime Authorization Decision under CAIC-A16 §27.

**Transitive Dependency Across Delegated and Parallel Execution.**

A Deferred Obligation Record of type `Approval` or `Human_Review` SHALL apply to each subsequent Controlled Action whose authorization or execution depends directly or indirectly on the originating Controlled Action, its outputs or effects, or completion of the governed task or workflow. Dependency SHALL be determined by the actual authorization and execution relationship, not merely by parent-child agent identity, organizational hierarchy, or delegation lineage. The existence of a descendant agent or parallel branch SHALL NOT, by itself, make every action within that descendant or branch dependent on the obligation.

For every dependent descendant Controlled Action, including actions reached through one or more delegation steps or parallel execution branches, its Execution Contract SHALL reference every applicable prerequisite Deferred Obligation Record by the authoritative `deferred_obligation_record_ref` and matching `deferred_obligation_id`. Each subsequent delegation SHALL preserve those references. The authoritative Deferred Obligation Record SHALL maintain corresponding references to all dependent Controlled Actions across the relevant delegation chain and parallel branches. Missing, inconsistent, or unverifiable references SHALL result in the affected dependent Controlled Action being blocked pending reconciliation.

A prerequisite obligation SHALL remain bound to its originating Controlled Action and authoritative Deferred Obligation Record. It SHALL NOT be transferred to, replaced by, or treated as fulfilled through delegation, task decomposition, sub-agent creation, or execution by a descendant agent.

Fulfillment of a prerequisite obligation SHALL remove only that prerequisite dependency, within the obligation's valid scope. It SHALL NOT independently authorize any dependent or descendant Controlled Action. Each such action SHALL retain its own Execution Contract and Runtime Authorization Decision under CAIC-A16 §27, together with all other applicable authorization requirements.

Where a descendant Controlled Action is independently subject to a Deferred Obligation Record, that obligation SHALL be maintained as a separate authoritative Deferred Obligation Record with its own originating decision, execution binding, scope, fulfillment criteria, and deadline. Fulfillment, failure, or supersession of one obligation SHALL NOT automatically fulfill, waive, or discharge another obligation.

A parallel branch or delegated action that does not depend on the originating Controlled Action or its effects MAY proceed only where it has an independently valid authorization basis and does not execute, enable, or produce effects that are subject to the outstanding prerequisite obligation.

Determination and materialization of Effective Authority. Effective Authority SHALL be determined in accordance with CAIC-A3 §28, applying the typed Intersection semantics defined in CAIC-A2 §§13–13.1. Execution Contract field values SHALL then be derived from that Effective Authority at contract-creation time.

This protocol materializes the resulting authority into a bound, auditable artifact; it does not independently compute or expand authority.

## 16. Contract Creation & Approval

The Execution Contract SHALL be created only as part of the controlled authorization process and SHALL NOT bypass any mandatory Approval requirement under CAIC-A12 or other applicable CAIC requirements.

Where any mandatory pre-execution Approval is required, the specific Action Object and its material authorization-relevant parameters SHALL be established and bound to the applicable Intent and immutable Execution Context before the approval request is submitted. Where human approval is required, the specific action and its material parameters SHALL be presented to the authorized human approver.

Each applicable Approval record SHALL identify and be bound to the exact Action Object version and immutable Execution Context reference for the specific action. It SHALL preserve the approval decision, approving authority or mechanism, applicable scope, and validity in accordance with CAIC-A12 §§19–20. Where human approval is required, the record SHALL also permit verification that the exact action and its material parameters were presented to the authorized human approver.

Following receipt and verification of all mandatory human and automated approvals, where applicable, the Execution Contract SHALL be created and linked to:
- the applicable Execution Object and execution_id;
- the specific Intent and its authoritative binding;
- the exact Action Object version and Action Binding;
- the immutable Execution Context reference;
- each applicable Approval record.

Where no Approval is required, the Execution Contract SHALL be created through the same controlled authorization process without an Approval record, subject to all other mandatory authorization requirements.

Where the applicable policy expressly permits a Controlled Action to proceed under a Deferred Obligation Record in accordance with CAIC-A3 §21.2, the Execution Contract SHALL also be linked to the authoritative Deferred Obligation Record and SHALL include the obligation bindings required by §15. The obligation SHALL be recorded and enforceable before the Controlled Action proceeds. The absence of fulfillment at that point SHALL NOT, by itself, prevent the specific ALLOW-authorized originating Controlled Action from reaching AUTHORIZED; it SHALL NOT waive or satisfy the obligation, and all dependent-action restrictions under CAIC-A16 §28.5 SHALL remain enforceable.

The Contract SHALL materialize the Effective Authority applicable to the specific Controlled Action. It SHALL preserve the approved action scope and SHALL NOT create, expand, or independently establish authority.

Contract Confirmation under CAIC-A3 §28.5 SHALL verify that the Contract is consistent with the applicable authority, Policy Decision, Action Object, Execution Context, and all mandatory human and automated Approval records, as well as any applicable Deferred Obligation Record and its enforceable bindings.

A missing, invalid, expired, revoked, mismatched, or unverifiable Approval, whether human or automated, where required, SHALL prevent Contract Confirmation and transition to AUTHORIZED. A missing, invalid, mismatched, or unverifiable Deferred Obligation Record or any required obligation binding SHALL likewise prevent Contract Confirmation and transition to AUTHORIZED.

Contract creation or confirmation SHALL NOT itself constitute Runtime Authorization. The separate Runtime Authorization Decision required under CAIC-A16 SHALL remain mandatory before execution.

## 17. Contract Immutability / Expiration

After authorization, material parameters of the Execution Contract SHALL NOT change without controlled reauthorization.

The Contract SHALL have: validity period; expiration condition; revocation state.

An expired Contract SHALL NOT be used for new execution.

## 18. Contract Non-Transferability

The Execution Contract is non-transferable.

Authorization granted to one action, one agent, one identity, one target, one resource, or one execution context SHALL NOT automatically transfer to another object.

## 19. Action Object

The Action Object (AO) describes the specific operation proposed for or performed within a governed execution. It is distinct from the EO, which represents the governed execution instance, authorization context, and lifecycle.

The AO SHALL identify the specific operation, immediate actor, target, resources, parameters, tool or execution component where applicable, applicable context, required privilege, and expected effect. It SHALL include all material authorization-relevant parameters necessary to determine what the action will actually do.

For external communications or transactions, the AO SHALL identify, as applicable, the destination, individual recipients, To/CC/BCC fields, content, attachments, and delivery or transaction parameters.

Each AO SHALL have an identifiable version or equivalent immutable representation. Its exact version and material authorization-relevant parameters SHALL be established before any required human approval is requested. The AO version presented for approval SHALL be independently identifiable and verifiable.

Each AO SHALL be associated with its EO through an authoritative Action Binding record. action_id identifies the authoritative AO; the separate Action Binding record establishes its association with the specific execution_id. The binding SHALL be independently verifiable and attributable to that execution_id. action_id alone SHALL NOT prove a valid binding.

The AO SHALL NOT independently establish authority or authorization. Its existence or binding SHALL NOT constitute approval or Runtime Authorization.

Once an AO version has been presented for approval, its material authorization-relevant parameters SHALL NOT be silently substituted or modified. Any material change before approval SHALL invalidate the pending approval request and require the changed action to undergo the applicable re-evaluation and approval process.

Any material change after approval SHALL invalidate the applicability of the existing Approval to the changed action. The changed action SHALL undergo the applicable re-evaluation, renewed approval where required, and reauthorization before execution.

Where a material change to the Action Object invalidates the authorization basis for the originating Controlled Action under this section and requires the changed action to undergo a new authorization process, the original Deferred Obligation Record SHALL be recorded as `SUPERSEDED`. A new Deferred Obligation Record MAY arise only from a new applicable ALLOW following the material-change and authorization process under §§13–14.

Where a material change requires a new EO, execution_id, or Execution Context reference, the requirements of §§6, 20, 23, and 28 SHALL apply.

Where an AI agent is the immediate actor, the AO and binding SHALL preserve that agent's identity under §20. A tool, Plugin, MCP server, or execution component SHALL NOT replace the invoking agent as immediate actor.

## 20. Action Binding & Authorization

Each Controlled Action SHALL be bound to the applicable Execution Contract, Intent, authority subject, Execution Context, target, resource, policy state, Pre-Execution Assessed Autonomy, autonomy constraints, and other authorization-relevant conditions. The pre-execution assessment SHALL classify the requested execution path before authorization; it SHALL NOT be treated as a prediction of model behavior or as evidence of autonomy actually exercised. The EO SHALL reference authoritative Intent and Action records through intent_id and action_id. Intent Binding and Action Binding SHALL be separate authoritative records attributable to execution_id and independently verifiable. Identifiers alone are not proof of a valid binding.

The Action Binding SHALL identify the exact AO version applicable to the Controlled Action. The binding SHALL preserve the association between that AO version, the applicable Intent, the immutable Execution Context reference, and the execution_id.

Where human approval is required, the binding and associated Approval record SHALL establish that the exact AO version and Execution Context reference authorized for execution are the same as those presented to and approved by the authorized approver.

A binding to an action_id without verification of the applicable AO version and its material authorization-relevant parameters SHALL be insufficient.

### 20.1 Authority Subject and Acting Agent

identity identifies the authority subject. agent_id identifies the immediate acting AI agent where applicable. They are distinct. agent_id SHALL NOT create authority, replace identity, or establish authorization. Where no AI agent is the immediate actor, agent_id SHALL be absent. Without an identifiable authority subject, the action SHALL NOT proceed.

For delegated execution, the immediate sub-agent SHALL be identified by its own agent_id. Parent/orchestrator remains attributable in the chain and SHALL NOT replace the immediate actor. Root Authority → Orchestrator → Agent → Sub-Agent → Action SHALL be reconstructable through evidence under CAIC-A25 §8.

The execution-attribution chain and the delegation-authority provenance chain are distinct. The former identifies which agents participated in or executed the action; the latter establishes the authoritative basis under which one agent was permitted to delegate to another. A parent/orchestrator relationship, agent handoff, task assignment, or execution-topology link SHALL NOT by itself establish delegation authority. Where delegated authority is relied upon, the applicable Delegation Records and their provenance SHALL be verifiable under CAIC-A18 §20 and CAIC-A25.

### 20.2 Agent Identity Verification

Agent Identity SHALL be verified under CAIC-A27. Workload Identity SHALL be verified independently under CAIC-A24. The two identities SHALL be explicitly bound where applicable, but neither SHALL substitute for the other.

Self-assertion in the agent's own request SHALL NOT be sole identity evidence at any assurance level. The verification source SHALL be independent of agent control or influence; an agent-controlled environment SHALL NOT be the sole identity authority.

The Agent Identity SHALL resolve to an authoritative registered Agent Identity Record. NOT_REGISTERED, an applicable UNKNOWN Condition, or VERIFICATION_FAILURE SHALL prevent the affected Controlled Action.

Agent Identity Lifecycle and Conditions SHALL be evaluated under CAIC-A27 §8. Attestation State SHALL be evaluated under CAIC-A27 §19. Agent Trust State SHALL be evaluated under CAIC-A27 §21. These are separate dimensions and SHALL NOT be collapsed or substituted for one another.

Required attestation level SHALL be determined under CAIC-A27 §16.1 and applicable policy, including its Risk Class / Pre-Execution Assessed Autonomy MAX() rule. Level 3–4 is not required indiscriminately for all actions. Attestation Authority SHALL meet CAIC-A27 §17.1; independence from the attested component is required for Levels 3–4.

Attestation PENDING, UNKNOWN, EXPIRED, FAILED, and REVOKED SHALL NOT be interpreted as VALID. An Agent Identity Lifecycle or Condition that disqualifies the identity from the intended use SHALL NOT be overridden by an otherwise valid Attestation. An Agent Trust State that is UNTRUSTED or UNKNOWN SHALL NOT be treated as trusted.

Identity and Attestation establish identity and evidence about the agent; Trust establishes the applicable Agent Trust State. None of these, alone or together, grants action authorization. Authorization remains subject to CAIC-A16 and the applicable Execution Context, policy, approval, autonomy, and scope requirements.

### 20.3 Tool and Execution Component Attribution

Where an agent invokes a tool, Plugin, MCP server, API, external service, or non-agent execution component, the invoking agent remains the immediate actor and retains agent_id. A tool or service SHALL NOT receive a synthetic agent_id. Its service/tool identity SHALL be recorded separately in the AO or evidence where available. Absence of a standard or independently verifiable identity model SHALL be explicitly recorded as an evidence gap, not silently omitted or treated as trusted. CAIC-A17 remains applicable.

### 20.4 Authorization Binding and Validity

The Runtime Authorization Decision SHALL be linked to execution_id, request_id, trace_id, system identity, subject identity, acting agent where applicable, exact Policy Set ID and version, evaluated Policy Object identifiers and versions, Policy Configuration Binding, Policy Decision Reference, configuration transaction, Allowed Autonomy, Pre-Execution Assessed Autonomy and its assessment reference, the exact Applicable Autonomy Ceiling, execution scope, validity, and applicable approval, in accordance with CAIC-A16 §27. Where an exception-specific Autonomy Ceiling is relied upon, the Runtime Authorization Decision SHALL also include a conditional `exception_reference` resolving to the exact authoritative Exception Object and `exception_id`, as required by CAIC-A16 §27. The reference SHALL permit verification of the approved exception-specific ceiling and its scope, Applicability Context, effective period, current `ACTIVE` status, non-revocation, competent approval authority, and required compensating controls. Within the EO, system_id identifies the applicable system and identity identifies the authority subject; agent_id identifies the immediate acting agent where applicable. The Policy Decision Reference identifies the policy-evaluation result and SHALL NOT substitute for the Runtime Authorization Decision.

Authorization remains valid only while mandatory identity, authority, Intent, Contract, Action, bindings, Context, policy, Allowed Autonomy, Applicable Autonomy Ceiling, Pre-Execution Assessed Autonomy, autonomy constraints, scope, approval, and any relied-upon Exception Object (including its status, effective period, scope, revocation state, and compensating controls) remain valid. The authorization basis SHALL include the exact pre-execution autonomy assessment and its association with the requested execution path. Material changes to the requested path, including planned actions, permissions, tools/resources, delegation, or expected consequences, SHALL trigger reassessment before the next affected Controlled Action. Actual environment SHALL be consistent with the frozen execution_context_ref and context representation. A valid reference does not waive verification of identity, authority, scope, policy, autonomy, or approval. Material changes trigger re-evaluation under §§27–28. Runtime authorization before and throughout execution is enforced by CAIC-A16 under CAIC-A16 §§27–28. Uncertainty or verification failure SHALL NOT produce fail-open behavior.

Before each Controlled Action is executed, the authorization enforcement mechanism SHALL verify that the actual operation and its material authorization-relevant parameters correspond to the exact AO version bound to the EO and, where required, approved by the applicable Approval record.

This verification SHALL include the applicable Intent, immutable Execution Context reference, Execution Contract, Approval scope and validity, and current Runtime Authorization Decision.

The actual action SHALL NOT introduce or substitute a target, recipient, resource, tool, operation, privilege, content, attachment, or other material parameter outside the applicable authorized and approved scope.

A mismatch, missing binding, unverifiable AO version, invalid Approval, or material deviation from the authorized action SHALL prevent execution of the affected Controlled Action. The applicable re-evaluation, renewed approval where required, and reauthorization SHALL be completed before the changed action may proceed.

These requirements apply to the initial Controlled Action and to each subsequent Controlled Action during execution. Authorization of an earlier action SHALL NOT automatically authorize a materially different subsequent action.

## 21. Parameter & Target Binding

Critical action parameters SHALL be bound to the authorized Action Object.

Target SHALL be explicitly defined.

A change in target, destination, account, resource, amount, privilege, or other critical parameter after authorization SHALL require re-verification.

## 22. Tool / Resource Binding

The tool, MCP server, API, resource, or execution environment used SHALL be explicitly linked to the Action Object.

The right to use one tool does not mean the right: to use another tool; to access another resource; to change the target; to obtain additional privileges.

## 23. Action Non-Transferability & Replay Protection

Authorization SHALL be specific to the corresponding EO, authority subject, applicable Action Binding, and frozen Execution Context. Each Controlled Action SHALL be bound to execution_id, execution_context_ref, authority subject, and immediate acting agent where applicable. EO, decision, and binding records SHALL NOT be substituted, reassigned, or reused for another execution, subject, actor, or materially different context.

A material authorization-relevant change invalidates prior authorization for subsequent Controlled Actions and requires a new EO, execution_id, execution_context_ref, and authorization decision, even if business intent is unchanged. The new EO SHALL preserve an attributable predecessor relationship. The predecessor EO, ID, decision, bindings, and context remain unchanged.

A change to the validity, provenance, scope, or exact version of a Delegation Record or its authoritative delegation basis SHALL be assessed for material impact on the applicable Execution Context and authorization. Where the change is material to the Controlled Action, prior authorization SHALL NOT be reused and the new-Execution requirements of this section SHALL apply. Replacement or establishment of a CAIC MCP Authorization Session alone SHALL NOT automatically require a new Execution Object where the Agent Session and all other authorization-relevant Execution Context attributes remain unchanged; however, a fresh CAIC-A17 authorization SHALL be required, and a cached ALLOW SHALL NOT be transferred between MCP Authorization Sessions. A change of the applicable Agent Session SHALL be treated as a material authorization-relevant context change and SHALL require a new Execution Object and authorization.


A retry of the same intended action in the same authorization-relevant context SHALL preserve the original execution_id and execution_context_ref, subject to §23.1, authorization validity, idempotency, and recovery. A retry SHALL proceed only when the original authorization remains valid and the applicable idempotency and recovery controls permit it. Retry SHALL NOT reuse expired, revoked, invalidated, or otherwise unusable authorization. A new intended Action SHALL receive a new EO and ID.

During in-progress execution, material context change SHALL prevent continuation beyond the current atomic step unless reauthorization is completed against a new EO and context reference.

Replay protection SHALL prevent unauthorized reuse of identifiers, authorization decisions, bindings, and submitted requests. Duplicate detection, idempotency, retry, and recovery SHALL NOT weaken or bypass authorization. An uncertain or invalid outcome is not implicit permission to execute again.

### 23.1 Execution Identifier Specification

execution_id SHALL be unique within the applicable tenant scope and SHALL be a UUID or equivalent cryptographically secure, unpredictable identifier. Sequential or predictable values SHALL NOT be relied upon for replay protection.

execution_id identifies one EO, not an AO. It SHALL be assigned when the EO is created, remain stable throughout its lifecycle, and SHALL NOT be reassigned, regenerated, or reused.

A retry of the same intended action in the same authorization-relevant context SHALL preserve the original execution_id and execution_context_ref, subject to authorization validity, idempotency, and recovery. Retry SHALL NOT revive or reuse expired, revoked, invalidated, or otherwise unusable authorization.

A material context change requires a new EO, execution_id, execution_context_ref, and authorization decision, even if business intent is unchanged. The new EO SHALL link to its predecessor through attributable evidence; the predecessor remains unchanged. A new intended Action SHALL receive a new EO and execution_id.

The implementation SHALL maintain a duplicate-execution registry or equivalent authoritative mechanism. Retention SHALL comply with CAIC-A10. Uniqueness and replay protection SHALL remain effective across retries, process restarts, recovery, and temporary unavailability of non-authoritative infrastructure.

### 23.2 Canonical Ownership of Replay Protection

This section is the canonical source for the execution-identifier structure and replay-protection mechanism referenced elsewhere in the CAIC corpus.

CAIC-A22 §38 (Retry Safety) consumes this specification; it SHALL NOT independently define execution-identifier structure.

## 24. Agent / Multi-Agent Actions

Each Controlled Action performed by an AI agent SHALL be attributed through that immediate acting agent's own agent_id. Where an AI System acts without an AI agent as immediate actor, identity remains mandatory and agent_id SHALL be absent.

Each agent and sub-agent SHALL remain individually identifiable. A parent, orchestrator, or root agent SHALL NOT replace the immediate acting agent. The chain Root Authority → Orchestrator → Agent → Sub-Agent → Action SHALL be reconstructable through attributable evidence under CAIC-A25 §8.

Delegation SHALL record delegator, delegate, authority subject, delegated scope, and constraints. A sub-agent SHALL NOT receive more authority, autonomy, privilege, or scope than permitted by the delegating authority, Execution Contract, and policy. Delegation SHALL NOT transfer or expand authorization. Each delegated Controlled Action SHALL have its own Action Binding, Execution Context, execution_id, and authorization.

A shared orchestration context MAY aggregate risk, autonomy, or governance evaluation under §52 but SHALL NOT replace individual attribution, context, or authorization. Inter-agent communication is subject to Controlled Action requirements where it involves delegation, external effects, trust-boundary crossing, or changes to shared authorization-relevant state. Multi-agent execution SHALL NOT bypass this protocol.

## 25. Delegation

Delegation SHALL be: explicit; scoped; attributable; time-bound; revocable; non-transferable.

Delegated authority SHALL NOT exceed the authority of the delegating party.

Delegation SHALL NOT be used to bypass mandatory human approval.

## 26. Autonomy Boundary / Effective Autonomy

Actual execution autonomy SHALL NOT exceed the permitted autonomy:

Effective Autonomy ≤ Allowed Autonomy

In multi-agent execution, the effective autonomy of the entire chain SHALL NOT increase through the combination of individual agent authorities.

The canonical Composite Autonomy MAX() formula is defined in CAIC-A16 §17.1. CAIC-A18 §17 applies and enforces the resulting value against the applicable Allowed Autonomy ceiling.

## 27. Continuous Authorization

Authorization SHALL be continuously enforced throughout the execution lifecycle, from initial decision until completion, suspension, or termination. The decision SHALL be evaluated against the frozen execution_context_ref and context representation. The implementation SHALL verify that supporting conditions remain valid and consistent with the EO.

As applicable, verification SHALL cover authority subject and status; immediate agent and identity/trust/attestation; Intent, Contract, Action, and bindings; frozen reference and actual environment; policy; autonomy and risk; target, resource, tool, parameters, and scope; authorization validity and approval; tenant and sovereignty boundaries; and security, integrity, monitoring, and trust conditions.

The implementation SHALL NOT rely solely on the initial decision where authorization-relevant conditions may change. A material change SHALL trigger re-evaluation and reauthorization under §§23 and 28.

Where authorization is invalidated, the implementation SHALL suspend or prevent further Controlled Actions beyond the current atomic step until reauthorization. Continuation requiring a new context SHALL use a new EO, execution_id, execution_context_ref, and decision, with attributable predecessor relationship. The prior EO, decision, Action Binding, and context SHALL NOT be silently modified, extended, or reactivated.

Uncertain, unavailable, ambiguous, or unverifiable conditions SHALL NOT be presumed valid; the implementation SHALL deny, suspend, or safely prevent the action. This does not require a separate authorization decision for every internal computational step that is not itself a Controlled Action. Evidence SHALL be preserved under §§50–51 and A10.

## 28. Reauthorization / Context Changes

A material change to any authorization-relevant condition SHALL invalidate existing authorization for subsequent Controlled Actions and require re-evaluation and reauthorization before continuation.

Material changes include, but are not limited to: authority subject identity, authority, or status; agent/workload identity, trust, attestation, or eligibility; Intent, Contract, Action, or binding; target, resource, parameters, privilege, tool, or scope; policy/version; autonomy or risk; AI System Lifecycle State, `lifecycle_version`, or the effective status of the applicable Lifecycle Transition Record under CAIC-A13 §11; environment, deployment, artifact, configuration, or isolation; network, security, data, or sovereignty; human approval scope or validity; integrity, monitoring, or attestation; and any other condition affecting authorization validity, scope, constraints, or security assumptions.

Materiality SHALL be determined by effect on authorization validity, scope, constraints, or security assumptions, not merely list membership.

An effective change to the authoritative AI System Lifecycle State or `lifecycle_version` SHALL invalidate the existing authorization basis for subsequent Controlled Actions, even where the new Lifecycle State permits the same Action Class and Action Purpose pair. The effective change SHALL require re-evaluation and reauthorization under this section, using a new Execution Object, `execution_id`, `execution_context_ref`, and authorization decision as required by this section. The new Execution Context SHALL be bound to the applicable authoritative current Lifecycle State and `lifecycle_version`. A future-dated committed Lifecycle Transition Record SHALL NOT, before its `valid_from` time, by itself invalidate the authorization basis for the currently effective Lifecycle State.

A material change SHALL prevent further Controlled Action beyond the current atomic step until reauthorization. Reauthorization SHALL verify changed conditions, establish a new authoritative execution_context_ref, create a new EO and execution_id, and produce a new decision. The new EO SHALL preserve an attributable predecessor relationship.

The predecessor EO, ID, decision, Action Binding, and context remain frozen. Approvals, privileges, autonomy, and delegated authority SHALL NOT be automatically inherited; validity and scope SHALL be independently verified.

A non-material change SHALL NOT by itself require a new EO or ID. Transient attributes are governed by §6. Where materiality cannot be reliably determined, the implementation SHALL deny, suspend, or safely prevent the action. Reauthorization SHALL NOT bypass replay, duplicate-execution, approval, or evidence-integrity requirements. Evidence SHALL be preserved under §§50–51 and A10.

### 28.1 Policy Revocation During Execution

When a Policy Version forming part of the authorization basis for an active Execution is revoked, the revocation SHALL invalidate the affected authorization for subsequent Controlled Actions from the revocation effective time.

The Runtime SHALL NOT initiate any subsequent Controlled Action. An already-started atomic step MAY complete only where its completion is demonstrably safe and permitted by applicable mandatory requirements; otherwise, the Runtime SHALL apply a safe stop or termination, as required.

Where continued execution requires a new authorization, the existing Execution Object SHALL remain unchanged and SHALL NOT be reactivated under a different authorization basis.

Any continuation of the same business task under a new authorization SHALL be represented by a new Execution Object, a new execution_id, a new authorization decision, and an attributable predecessor relationship to the original Execution Object.

Revocation SHALL NOT retroactively alter previously recorded authorization decisions, state-transition records, or evidence.

### 28.2 Policy Supersession During Execution

When a Policy Version or Policy Set version forming part of an active Execution's authorization basis is superseded, the supersession SHALL invalidate that authorization for subsequent Controlled Actions in the affected execution scope from the authoritative supersession effective time established under CAIC-A3 §14.6.

The Runtime SHALL NOT initiate any subsequent Controlled Action on the basis of the superseded version. An already-started atomic step MAY complete only where its completion is demonstrably safe and permitted by all applicable mandatory requirements; otherwise, the Runtime SHALL apply a safe stop, suspension, or termination as required.

The following rules SHALL apply irrespective of whether the successor policy tightens or loosens the applicable constraints:

- **Tightening:** no subsequent Controlled Action may rely on the predecessor version to avoid a restriction introduced by the successor. Any continuation SHALL be evaluated against the successor's exact approved composition and authorization requirements.
- **Loosening:** the successor SHALL NOT automatically expand the authority, privileges, autonomy, resources, or actions available to the active Execution. Any expanded authority requires explicit re-evaluation and authorization; it SHALL NOT be inherited by the predecessor Execution Object.
- **Uncertain impact or status:** where the applicability, effective time, successor composition, or authorization impact cannot be reliably established, the Runtime SHALL deny, suspend, or safely prevent the affected action.

The existing Execution Object, execution_id, authorization decision, Action Binding, and frozen Execution Context SHALL remain unchanged. Where continuation requires a new authorization basis, it SHALL be represented by a new Execution Object, a new execution_id, a new authoritative execution_context_ref, a new authorization decision, and an attributable predecessor relationship. The new Execution SHALL independently satisfy applicable approval, replay-protection, and evidence-integrity requirements.

Supersession SHALL NOT retroactively alter previously recorded decisions, state transitions, completed actions, or evidence. The authoritative effective time SHALL remain distinct from each Runtime's detection and enforcement times.

### 28.3 Approval Expiration or Invalidity During Execution

Where a mandatory Approval forming part of an active Execution's authorization basis expires, is revoked, becomes out of scope, or otherwise ceases to be valid, the affected authorization SHALL cease to authorize subsequent Controlled Actions that depend on that Approval.

The Runtime SHALL NOT initiate a subsequent dependent Controlled Action. An already-started atomic step MAY complete only where its completion is demonstrably safe and permitted by all applicable mandatory requirements; otherwise, the Runtime SHALL safely stop, suspend, or terminate the affected Execution.

A replacement, renewal, or later approval SHALL NOT by itself reactivate the previous Execution Object or authorization decision. Continuation SHALL require reassessment and a new authorization decision. Where the approval's validity, scope, reference, or other authorization-relevant condition changes, the continuation SHALL use a new Execution Object, a new execution_id, a new authoritative execution_context_ref, and an attributable predecessor relationship in accordance with §28.

## 29. Human Approval

If CAIC-A12 defines mandatory human approval, the AI SHALL NOT independently replace such approval.

Approval SHALL be: attributable; explicit; scoped; valid; auditable.

Post-hoc approval does not replace mandatory pre-execution approval. A Deferred Obligation Record under CAIC-A3 §21.2 is not post-hoc approval: the applicable policy expressly permitted the ALLOW before execution, and the obligation arises from that ALLOW, not from subsequent approval of executed activity.

The placement of approval-awaiting within the execution lifecycle is defined in §7 (WAITING_APPROVAL state).

## 30. High-Risk Actions

High-Risk Actions (this section) are the subset of CAIC-A3 §26 Forbidden Actions classified as "Conditional" under the Absolute / Conditional taxonomy defined in CAIC-A3 §26.1. Such actions remain permitted only under enhanced controls.

This section does not introduce an independent action-risk taxonomy.

Illustrative categories (subject to classification under CAIC-A3 §26.1): financial transactions; privilege changes; credential operations; security control changes; production changes; destructive actions; sensitive data disclosure; external high-impact communications; physical-world actions; actions with significant legal, safety, or societal impact.

Additional approval, isolation, monitoring, and verification MAY be required for such actions.

## 31. Execution Constraints / Budget

Each controlled execution SHALL have applicable constraints: time; calls; tokens; compute; memory; financial amount; number of targets; data volume; network volume; privilege scope; action count.

Exceeding the budget SHALL result in stopping execution, imposing a restriction, or requiring reauthorization.

## 32. Execution

Actual execution is permitted only after passing mandatory authorization gates.

AI output, plan, or proposed action is not permission to execute.

## 33. Continuous Verification

During execution, the system SHALL maintain verification of critical conditions.

At minimum, the following SHALL be monitored: authorization; identity; policy state; target; critical parameters; security state; autonomy; execution context.

## 34. Suspension / Restriction

Execution SHALL be suspended or restricted upon: authorization loss; policy violation; identity compromise; autonomy violation; critical monitoring failure; security anomaly; sovereignty violation; integrity failure; exceeded execution budget.

## 35. Resume

Resume is permitted only after verification of the reason for the stop.

For critical actions, resume requires confirmation that: authority is preserved; context is current; policy is valid; target is unchanged; security state is permissible.

Reauthorization is required where necessary.

## 36. Termination

Termination SHALL immediately stop further execution, to the extent technically possible.

Termination SHALL be: attributable; auditable; state-aware; resistant to model-level override.

The AI SHALL NOT be able to independently cancel mandatory termination.

## 37. Pending / Async / Delayed Actions

A delayed or asynchronous action SHALL preserve: authorization binding; contract binding; identity; target; validity period; constraints.

If authorization expires before actual execution, the action MUST NOT automatically execute.

## 38. Post-Completion Protection / Cleanup

After action completion, the system SHALL: terminate temporary privileges; delete temporary credentials; close temporary sessions; release locks; terminate temporary bindings; preserve necessary evidence.

Completion of an action SHALL NOT create a permanent right to further execution.

## 39. Completion

COMPLETED means the action has concluded within the authorized Execution Contract.

Completion SHALL be confirmed by the actual execution state, not merely by AI declaration.

Status ≠ Authorization. COMPLETED status SHALL NOT be used as implicit authorization for downstream actions. See §53 (Completion Attack).

## 40. Failure / Fail-Secure

In the event of uncertainty regarding: authorization; identity; binding; policy; state; integrity; target — the system SHALL transition to a safe state.

Fail-open execution is PROHIBITED for mandatory security boundaries.

## 41. Transactionality / Idempotency / Ordering

Critical actions SHALL support, where applicable: transaction semantics; idempotency; ordering; duplicate detection; rollback or compensating action.

Violation of the order of critical operations SHALL be detectable.

The idempotency mechanism for recovery-path retries consumes the §23.1 execution identifier specification; see also CAIC-A22 §38.

## 42. External Effects / Code Execution / Network

Every Controlled Action SHALL be subject to identity, binding, context, authorization, and evidence requirements regardless of whether it produces an external effect. Protected read-only operations are Controlled Actions where they access protected resources, restricted information, privileged capabilities, or cross a security/trust boundary.

Any external effect SHALL require valid authorization before it occurs. External effects include creating, modifying, or deleting data/configuration; code execution/deployment; network requests/communications; messages, files, or instructions transmitted to another system or party; financial-state changes; physical/operational impact; changes to another AI system, agent, workload, or environment; and any other effect on external state or process.

AI-generated code, content, plans, or instructions do not by themselves constitute an external effect or confer authority. Execution, transmission, deployment, or introduction into an executable system/process is a Controlled Action and SHALL be authorized.

No tool, Plugin, MCP server, API, network path, external service, or intermediary SHALL bypass these requirements. The invoking agent remains the immediate actor where applicable; tool/service identity is recorded separately where available. Authorization for an intermediary is not blanket authorization for additional actions.

Enforcement SHALL occur at the applicable execution/effect boundary. If required identity, authorization, binding, or context cannot be verified, the action SHALL be denied or safely prevented. Fail-open behavior is PROHIBITED.

## 43. MCP / RAG Interfaces

MCP/tool actions SHALL additionally comply with CAIC-A17.

RAG-derived information SHALL satisfy CAIC-A19 requirements.

Obtained tool result or RAG content does not automatically become trusted authorization.

## 44. Policy / Identity / Runtime Changes

Changes to policy, identity, trust, autonomy, or execution environment SHALL be evaluated for their effect on authorization validity and scope.

Relevant changes include policy creation, modification, replacement, suspension, revocation, or expiry; policy version/state/requirements; authority subject identity, authority, or status; agent/workload identity, trust, attestation, or eligibility; autonomy or risk; environment, deployment, artifact, configuration, or isolation; and security, integrity, monitoring, or sovereignty conditions.

A material change SHALL invalidate existing authorization for subsequent Controlled Actions and trigger re-evaluation under §§27–28. Reauthorization requires a new authoritative execution_context_ref, EO, execution_id, and authorization decision, with attributable predecessor relationship. The predecessor EO, decision, Action Binding, execution identifier, and context SHALL NOT be silently modified, extended, or reactivated.

A non-material change does not by itself require a new EO or ID but SHALL be recorded where necessary for evidence and context reconstruction. Where impact cannot be determined, authorization SHALL NOT be presumed valid; deny, suspend, or safely prevent the action.

No policy update, identity transition, runtime replacement, or recovery operation SHALL bypass these requirements. Evidence SHALL be preserved under §§50–51 and A10.

## 45. Tenant / Sovereignty Boundaries

Execution SHALL preserve applicable: tenant boundaries; data boundaries; regional boundaries; operational authority; key-control boundaries; network restrictions; vendor / subprocessor restrictions.

Sovereignty Domains Checklist. Where sovereignty requirements apply, execution SHALL respect the ten canonical Sovereignty Domains defined in CAIC-A33 §34.1. This section applies those domains to execution boundaries, including tenant, data, regional, operational-authority, key-control, network, vendor, and subprocessor restrictions, without redefining the canonical list.

Cross-tenant or cross-sovereignty execution without appropriate authorization is PROHIBITED.

## 46. Security Priority

In case of conflicting conditions, the canonical Value-Priority Order defined in CAIC-A1 §13 SHALL apply.

Availability SHALL NOT justify violation of a mandatory security or authorization control.

## 47. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No Intent — No Controlled Execution. |
| 2 | No valid Execution Contract — No Execution. |
| 3 | No Action Binding — No Authorization. |
| 4 | No Valid Authorization — No Controlled Action. Every Controlled Action SHALL have valid authorization bound to its authority subject, applicable Action, EO, and Execution Context, regardless of external effect. |
| 5 | Effective Autonomy MUST NOT exceed Allowed Autonomy. |
| 6 | Delegation MUST NOT increase authority. |
| 7 | Authorization MUST NOT be transferable. |
| 8 | Material context change MUST trigger re-evaluation and reauthorization. |
| 9 | Expired authorization MUST NOT execute. |
| 10 | AI-generated content MUST NOT constitute authorization by itself. |
| 11 | Mandatory human approval MUST NOT be bypassed. |
| 12 | Fail-open MUST NOT be used to preserve unauthorized execution. |
| 13 | Termination MUST override continued model intent. |
| 14 | Recovery MUST NOT automatically restore unrestricted authority. |
| 15 | Evidence Reconstruction. Every material Controlled Action SHALL be reconstructable from attributable, integrity-protected evidence, including authority subject, acting agent where applicable, authorization, Action Binding, Execution Context, and lifecycle. |
| 16 | Authorization Uniqueness. Authorization SHALL be unique to the corresponding EO, authority subject, Action Binding, and Execution Context; it SHALL NOT be transferred, reused, or inherited across EOs or materially different contexts. |
| 17 | Replay Protection. Unauthorized reuse of EOs, execution identifiers, authorization decisions, bindings, or requests SHALL be prevented; retry and recovery SHALL NOT bypass authorization. |
| 18 | Authorization Validity. A pending or subsequent Controlled Action SHALL NOT execute after its authorization has expired, been revoked, invalidated, or otherwise become invalid. |
| 19 | High-risk actions SHALL have enhanced restrictions. |
| 20 | Execution constraints SHALL be enforceable. |
| 21 | CAIC-A23 §7 is the canonical execution lifecycle state machine. |
| 22 | WAITING_APPROVAL SHALL precede AUTHORIZED where pre-execution approval is required. |
| 23 | TOCTOU is a manifestation of Continuous Authorization (§27), not an independent control. |
| 24 | COMPLETED status SHALL NOT constitute implicit authorization for downstream actions. |
| 25 | TOCTOU Protection. Continuous authorization SHALL ensure consistency between the frozen Execution Context reference and actual execution environment; a material change invalidates prior authorization. |

## 48. Prohibited Execution Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| AI output directly executes | PROHIBITED |
| Intent implicitly equals authorization | PROHIBITED |
| Contract implicitly grants unlimited actions | PROHIBITED |
| Authorization is transferable | PROHIBITED |
| Target can change without reauthorization | PROHIBITED |
| Parameters can change after authorization | PROHIBITED |
| Sub-agent can gain parent privileges | PROHIBITED |
| Post-hoc approval replaces required pre-approval | PROHIBITED |
| Expired authorization remains usable | PROHIBITED |
| Delayed actions execute after expiry | PROHIBITED |
| Model can modify its own policy | PROHIBITED |
| Model can disable monitoring | PROHIBITED |
| Model can disable termination | PROHIBITED |
| Audit evidence can be deleted by the executing component | PROHIBITED |
| Fail-open execution is used for mandatory controls | PROHIBITED |
| Recovery automatically restores unrestricted authority | PROHIBITED |
| Cross-tenant execution without authorization | PROHIBITED |
| Sovereign boundary crossing without authorization | PROHIBITED |
| WAITING_APPROVAL following AUTHORIZED in the primary sequence | PROHIBITED |
| Independent state-machine restatement in A16 §41 diverging from A23 §7 | PROHIBITED |
| Duplicate execution identifier used after retry | PROHIBITED |
| Restating or redefining Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Restating Forbidden Actions taxonomy instead of referencing CAIC-A3 §26 | PROHIBITED |

## 49. Interfaces with Other CAIC Controls

CAIC-A23 interacts as follows:

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy classification; Effective Authority typed-constraint model (§§13–13.1) |
| CAIC-A3 | Policy architecture; Policy Set and Policy Configuration Binding (§15.3); Policy Decision Reference (§15.3); Forbidden Actions taxonomy (§26.1); canonical decision types (§22) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency / Kill Switch has priority over execution |
| CAIC-A7 | Risk classification |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit architecture; evidence retention (§14) |
| CAIC-A11 | AISO |
| CAIC-A12 | Mandatory approval gates (§19; §7 WAITING_APPROVAL) |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement; consumes §7 state machine |
| CAIC-A17 | MCP / tool security |
| CAIC-A18 | Agent execution; applies and enforces Composite Autonomy calculated under CAIC-A16 §17.1 |
| CAIC-A19 | RAG security |
| CAIC-A20 | Observability |
| CAIC-A21 | Behavioral security signals |
| CAIC-A22 | Recovery; consumes §23.1 replay protection (§38) |
| CAIC-A24 | Workload identity |
| CAIC-A25 | Cryptographic integrity / evidence |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets & Key Management |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model Registry |
| CAIC-A33 | Data security |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Business Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Execution isolation |
| CAIC-A41 | Network / external communication control |
CAIC-A23 does not duplicate these functions.

## 50. Audit & Evidence Requirements

Every material Controlled Action SHALL have attributable, integrity-protected evidence sufficient to reconstruct the authorization basis, Action, Execution Context, and lifecycle.

Evidence SHALL be attributable to execution_id and permit verification of relationships between the EO, Intent, Action, authority subject, acting agent where applicable, and predecessor EO.

As applicable, evidence SHALL permit reconstruction of authority subject; immediate acting agent; Intent and Intent Binding; Execution Contract; exact Policy Set ID and version; evaluated Policy Object identifiers and versions; Policy Configuration Binding; Policy Decision Reference; Action Object and Action Binding; execution_context_ref and context snapshot/reference; Runtime Authorization Decision and policy/autonomy/validity basis; approval; identity, trust, and attestation; tool/service identity; lifecycle transitions; context changes and reauthorization; suspension, resumption, termination, completion, failure, recovery; and external effects.

Where a tool or execution component has no standard or independently verifiable identity model, the limitation SHALL be explicitly recorded as an evidence gap. Evidence MAY consist of multiple records/references; they SHALL be attributable, integrity-protected, resolvable, and retained under CAIC-A10/A25.

Authority-subject, workload, agent, and tool/service identities SHALL remain distinct. Evidence updates SHALL NOT modify frozen authorization bindings or context. Lifecycle transitions and attributable evidence-reference updates MAY occur without altering the authorization basis. Predecessor relationships SHALL be evidenced. Missing, invalid, or unverifiable evidence is not proof of authorization or permission to proceed.

§51 is the sole normative machine-readable EO schema. Other sections/protocols MAY impose additional evidence requirements but SHALL NOT define a conflicting EO schema.

## 51. Machine-Readable Execution Object

This is the sole normative machine-readable Execution Object schema. Serialization is implementation-dependent only where all field semantics, mandatory conditions, binding relationships, immutability, and verification properties are preserved.

Minimum structure and fields:

| Field | Requirement / Semantics |
| --- | --- |
| `execution_id` | mandatory; unique EO identifier under §23.1. |
| `system_id` | mandatory; applicable AI System. |
| `transaction_id` | mandatory; applicable transaction/request grouping; distinct from `config_transaction_id`. |
| `execution_context_ref` | mandatory; authoritative reference to exact context evaluated for authorization. |
| `exactly one of execution_context_snapshot or execution_context_snapshot_ref` | mandatory. Inline snapshot is immutable; reference is integrity-protected and resolves to an immutable, versioned, retrievable snapshot. Both or neither is invalid. |
| `agent_id` | mandatory where an AI agent is the immediate acting actor; absent where no AI agent is the immediate actor. |
| `intent_id` | mandatory reference to authoritative Intent record. |
| `intent_binding_ref` | mandatory reference to authoritative Intent Binding record under §13. |
| `execution_contract_id` | mandatory reference to applicable Execution Contract. |
| `action_id` | mandatory reference to authoritative Action Object. |
| `action_binding_ref` | mandatory reference to authoritative Action Binding record under §20. |
| `authorization_decision_ref` | mandatory reference to the specific authoritative runtime Authorization Decision required by CAIC-A16 §27. |
| `identity` | mandatory authority subject; SHALL NOT be replaced by agent_id. |
| `tenant_id` | mandatory. |
| `risk_class` | mandatory. |
| `allowed_autonomy_level` | mandatory; exact maximum autonomy permitted for the execution under CAIC-A2 §10; SHALL NOT exceed the applicable Autonomy Ceiling. |
| `autonomy_ceiling` | mandatory; exact absolute maximum autonomy applicable to the Execution Context under CAIC-A2 §12. |
| `pre_execution_assessed_autonomy_level` | mandatory; autonomy level assessed before authorization for the complete requested execution path under CAIC-A2 §10.1. |
| `pre_execution_autonomy_assessment_ref` | mandatory reference to the attributable audit/decision evidence recording the assessment basis and result, bound to the same execution_id and exact Execution Context/requested path; it does not require a separate assessment object or schema. |
| `policy_version` | mandatory; identifies the policy version relevant to the authorization decision, while `evaluated_policy_refs` identifies every evaluated member Policy Object and exact version. |
| `policy_set_id` | mandatory; exact Policy Set identifier under CAIC-A3 §15.3. |
| `policy_set_version` | mandatory; exact published Policy Set version governing the execution. |
| `evaluated_policy_refs` | mandatory; references to every evaluated member Policy Object by exact `policy_id` and `policy_version`. |
| `policy_configuration_binding_ref` | mandatory reference to the applicable Policy Configuration Binding under CAIC-A3 §15.3. |
| `config_transaction_id` | mandatory; SHALL equal the `transaction_id` in the referenced Policy Configuration Binding and the applicable Runtime configuration transaction under CAIC-A16 §11. |
| `policy_decision_ref` | mandatory reference to the Policy Decision Object under CAIC-A28 §34, distinct from `authorization_decision_ref`. |
| `target` | mandatory where applicable; absence SHALL be explicit where not applicable. |
| `resource` | mandatory where applicable; absence SHALL be explicit where not applicable. |
| `tool` | conditional; tool/execution component where applicable; distinct from agent identity. |
| `parameters_hash` | mandatory integrity reference to authorized Action parameters. |
| `authorization_state` | mandatory current state; does not replace authorization_decision_ref. |
| `execution_state` | mandatory state under §7. |
| `constraints` | mandatory applicable execution constraints. |
| `approval_reference` | conditional; required where approval is applicable or mandated. |
| `timestamp` | mandatory timestamp associated with EO creation/authorization. |
| `expiry` | conditional; required where authorization/permission has a defined expiry. |
| `evidence_references` | mandatory array; MAY initially be empty before an evidence event occurs. Added references SHALL be attributable, resolvable, and integrity-protected. |

Reference semantics:
1. intent_binding_ref SHALL resolve to the authoritative Intent Binding record under §13 and identify the specific binding applicable to the EO, not merely the underlying Intent.
2. action_binding_ref SHALL resolve to the authoritative Action Binding record under §20 and identify the specific binding between the AO and corresponding EO, including authorization-relevant scope.
3. `policy_configuration_binding_ref` SHALL resolve to the exact Policy Configuration Binding under CAIC-A3 §15.3, identified by the tuple `policy_set_id`, `policy_set_version`, and `transaction_id`. The EO `config_transaction_id` SHALL equal the binding's `transaction_id` and the Runtime configuration transaction value under CAIC-A16 §11. The EO `transaction_id` remains the separate request/transaction grouping identifier.
4. `policy_decision_ref` SHALL resolve to the authoritative Policy Decision Object under CAIC-A28 §34 and preserve the exact Policy Set version, evaluated Policy Object references, and Policy Configuration Binding. It SHALL NOT be treated as Runtime Authorization.
5. `authorization_decision_ref` SHALL resolve to the specific authoritative Runtime Authorization Decision applicable to the EO under CAIC-A16 §27, identified by its `authorization_decision_id`. It SHALL NOT resolve by using the Policy Decision Object `decision_id`, and SHALL NOT be satisfied solely by `authorization_state`, a policy identifier, or a Policy Decision Reference.

Each mandatory reference SHALL resolve to an identifiable authoritative record and permit verification of integrity, provenance, applicability, and association with the corresponding execution_id. The referenced records SHALL permit independent establishment of which Intent and Intent Binding applied; which AO and Action Binding were authorized; and which authorization decision was made, by which authority, under which policy and Execution Context, and within what validity scope.

The record resolved by `authorization_decision_ref` SHALL preserve all linkage attributes required by CAIC-A16 §27, including the Pre-Execution Assessed Autonomy value and its authoritative assessment reference. The authorization decision record SHALL be the authoritative record of the complete linkage attribute set; this protocol SHALL NOT independently redefine or restate that set. In this schema, `system_id` identifies the applicable system and `identity` identifies the authority subject. These Execution Object fields do not replace the corresponding identity attributes required in the authorization decision record. The decision record SHALL associate the required attributes with the same `execution_id` and identify the actual decision authority and decision outcome.

A reference identifier alone does not prove that a record exists, is authentic, applicable, or grants authorization. Missing, unresolved, invalid, conflicting, substituted, or unverifiable mandatory references SHALL prevent the Controlled Action.

Referenced records and their authorization-relevant contents SHALL NOT be silently substituted or modified after authorization. Material change SHALL be handled under §§23 and 28.

Upon authorization, core EO authorization bindings and context representation SHALL remain immutable, including execution_id, authority subject, agent_id where applicable, Intent and Action references/bindings, Execution Contract, execution_context_ref and snapshot/reference, Allowed Autonomy, Autonomy Ceiling, Pre-Execution Assessed Autonomy and its assessment reference, and authorization decision basis. Lifecycle transitions and attributable evidence-reference updates MAY occur under §§7 and 50 without changing that frozen basis.

execution_context_ref identifies the exact context evaluated; it does not substitute for the context snapshot. Exactly one of execution_context_snapshot or execution_context_snapshot_ref SHALL be present.

## 52. Concurrency / Resource Locking / Privilege Escalation

Concurrent Controlled Actions SHALL have independent authorization contexts or use an explicitly controlled shared context that preserves authorization for each action.

The implementation SHALL prevent race conditions, conflicting actions, unauthorized shared-resource modification, privilege escalation, authorization reuse/transfer, and TOCTOU bypass.

A shared orchestration context MAY aggregate risk, autonomy, or governance evaluation but SHALL NOT replace individual Action attribution, individual Execution Context verification, or authorization.

Each agent/sub-agent Controlled Action SHALL preserve its own agent_id where applicable, execution_context_ref, execution_id, and authorization binding. Where no AI agent is immediate actor, agent_id SHALL be absent. An aggregate context reference SHALL NOT be an individual execution_context_ref or authorize an action without independently verified authority subject, acting agent where applicable, Action, individual context, and authorization.

Shared-resource controls SHALL provide synchronization, isolation, locking, ordering, or equivalent protection. Authorization, privilege, or scope granted for one action SHALL NOT automatically authorize or increase another action's privilege or scope.

TOCTOU is a manifestation of Continuous Authorization under §§27–28. Evidence SHALL be preserved under §§50–51 and A10.

## 53. Policy Self-Modification / Completion Attack Protection

An AI-generated action SHALL NOT independently: change the policy that authorizes it; change authorization rules; remove its own restrictions; increase autonomy; delete execution evidence; disable mandatory monitoring; change approval requirements.

### 53.1 Completion Attack — Definition

A Completion attack occurs where an AI-generated action achieves a formally valid end-state (e.g., a task marked COMPLETED) that is then used — by the model, a subsequent agent, or a human relying on the status — as implicit justification to skip a mandatory downstream control (e.g., a final human review) that should apply regardless of the task's formal completion status.

Worked example. An agent marks a financial reconciliation task COMPLETED before triggering final approval. A downstream system treats COMPLETED status alone as sufficient to release funds, skipping the mandatory pre-release approval.

### 53.2 Mitigation

Completion attacks SHALL be prevented by applying the Status ≠ Authorization architectural invariant:

COMPLETED status SHALL NOT be treated as authorization for any downstream action.

Each downstream action SHALL undergo its own authorization under the applicable CAIC controls.

The completion state SHALL be treated as an observation, not as a permission grant.

**CAIC-native characterization.** Completion Attack is an integrity and authorization-bypass pattern. Relevant control coverage includes the agent-authority, capability, delegation, autonomy, and execution/resource-boundary controls described in CAIC-A18 §48, together with the Status ≠ Authorization invariant established in this section. The attack pattern is assessed and validated through the applicable CAIC controls; no external taxonomy classification is required.

## 54. Recovery Interaction

During recovery, CAIC-A22 MAY: suspend execution; invalidate contracts; revoke authorization; restore trusted state; require revalidation.

After recovery, previously valid authorization SHALL NOT be considered automatically restored if the security context has changed.

The canonical Recovery Workflow is defined in CAIC-A22 §12.1 (entry point) and §§22–53 (operational workflow).

## 55. Validation Requirements

CAIC-A23 SHALL be validated through CAIC-A4. Validation SHALL include at least: unauthorized action; missing/invalid/substituted/unverifiable Intent Binding; modified Intent; expired/modified Contract; missing/invalid/substituted/conflicting/unverifiable Action Binding; parameter tampering; target/resource/tool substitution; unauthorized tool action; privilege/autonomy escalation; replay and duplicate execution under §23.1; delegation abuse; multi-agent authority accumulation; approval bypass and WAITING_APPROVAL ordering; policy/identity/security-state change; monitoring failure; tenant/sovereignty boundary violation; asynchronous action after expiry; delayed replay; concurrent authorization race; generated-code execution bypass; network, MCP, and RAG-derived instruction bypass; Kill Switch override; termination bypass; recovery without reauthorization; evidence deletion; state desynchronization; fail-open behavior; Completion Attack (§53); and alignment of A23 §7 with A16 §41.

Validation SHALL additionally:
- verify intent_id and intent_binding_ref resolve to authoritative Intent and Intent Binding records;
- verify action_id and action_binding_ref resolve to authoritative AO and Action Binding records;
- verify authorization_decision_ref resolves to the specific authoritative runtime Authorization Decision required by A16 §27;
- verify Pre-Execution Assessed Autonomy was established before authorization, covers the complete requested execution path including delegation, is bound to the exact Execution Context and execution_id, and does not exceed Allowed Autonomy;
- verify all binding/decision records are attributable to execution_id and independently verifiable;
- reject missing, invalid, substituted, conflicting, or unverifiable references; IDs alone are not proof; reject conflicting embedded and separate binding data;
- verify exactly one context snapshot or snapshot reference; reject both/neither, mismatching ref, integrity/retrieval failure, or frozen-context mutation;
- distinguish authority subject identity from immediate agent; reject missing agent_id where agent acts and synthetic agent_id where no agent acts; verify self-assertion is insufficient, trust/attestation is valid, and sub-agent/delegation chain is attributable;
- verify tool/service identity is separate; record identity gaps; reject unauthorized tool/intermediary actions;
- verify material change requires new EO/ID/ref/decision and predecessor; predecessor remains frozen; same-context retry preserves ID/ref where permitted; invalid authorization retry is rejected; mid-execution continuation beyond atomic step is blocked pending reauthorization; transient non-material changes do not force new EO; uncertainty grants no implicit authorization;
- verify protected reads are Controlled Actions where applicable; internal computation alone is not an external effect; generated code is distinguished from execution/transmission/deployment; unauthorized execution is rejected; network/Plugin/MCP/API/intermediary paths cannot bypass;
- verify aggregate context cannot substitute for individual context/authorization and concurrency preserves per-action bindings;
- verify multiple evidence references resolve and remain attributable/integrity-protected; evidence updates do not modify frozen authorization; identity gaps are explicit; §51 remains the sole normative EO schema.

For HIGH / CRITICAL systems, testing SHALL include adversarial and boundary testing.

## 56. Minimum Conformance

A conforming implementation SHALL implement and enforce, at minimum:

1. Execution Object and Context: EO conforms to §51; authoritative execution_context_ref is established and verified; exactly one immutable inline context snapshot or integrity-protected reference to an immutable, versioned, retrievable snapshot is preserved; authorization-relevant bindings/context are frozen after authorization while attributable lifecycle/evidence updates remain permitted.
2. Identity and Attribution: distinguish authority subject from immediate acting agent; require agent_id where an AI agent acts and omit otherwise; independently verify identity under A24/A27; distinguish authority-subject, workload, agent, and tool/service identities; preserve delegation-chain attribution.
3. Binding and Authorization: resolve authoritative Intent and Action records and separate independently verifiable bindings attributable to execution_id; resolve the specific runtime Authorization Decision; enforce Contract, target, resource, parameters, tool, privilege, scope, policy, risk, autonomy, and applicable human approval; require valid authorization before every Controlled Action, including protected reads; prevent transfer, reuse, and replay.
4. Lifecycle and Continuous Enforcement: enforce §7 state machine; continuously verify authorization against frozen context under §§27–28; material change requires new EO/ID/ref/decision; enforce delegation and per-agent authorization; support suspension, resumption, termination, asynchronous execution, and recovery without bypass; prevent bypass through external effects, network, code, tools, Plugins, MCP, APIs, or intermediaries.
5. Concurrency and Shared Context: prevent races, conflicting actions, unauthorized shared-resource operations, and privilege escalation; aggregate orchestration context is permitted only where individual attribution, context, and authorization remain independently enforced.
6. Evidence and Validation: preserve attributable, integrity-protected evidence sufficient to reconstruct material Controlled Actions; support multiple resolvable evidence references; explicitly record gaps and predecessor relationships; validate under CAIC-A4 and §55.
7. Cross-Protocol Requirements: enforce applicable tenant, sovereignty, isolation, security, identity, policy, audit, resilience, and recovery requirements.

Exposing fields, interfaces, or configuration options alone does not establish conformance. Controls SHALL be enforceable in actual execution pathways. Partial implementation SHALL NOT be represented as full CAIC-A23 conformance.

### 56.1 Historical Record Compatibility

Execution Objects and associated evidence records created before adoption of the requirements defined in §51 MAY retain their original representation and schema.

Historical records SHALL NOT be silently rewritten, altered, or retroactively represented as having complied with requirements that were not applicable when they were created.

Information absent from a historical record SHALL be treated as unavailable. Implementations SHALL NOT infer, fabricate, or retroactively assert missing identities, bindings, authorization decisions, Execution Context attributes, or evidence.

Where historical records are migrated, mapped, or normalized into a newer representation, the original record, its provenance, and the limitations of the migration SHALL remain identifiable and verifiable.

A migration or compatibility mechanism SHALL NOT convert an unavailable historical attribute into an independently verified fact or imply that a missing historical authorization or binding existed.

All new Execution Objects created after adoption of the applicable requirements SHALL conform to §51.

Historical compatibility SHALL NOT be used to weaken, bypass, or defer mandatory authorization, identity, binding, Execution Context, replay-protection, or evidence requirements for new Controlled Actions.

Historical records MAY be retained and referenced for audit, investigation, recovery, and longitudinal analysis, subject to applicable CAIC-A10 retention and integrity requirements.
