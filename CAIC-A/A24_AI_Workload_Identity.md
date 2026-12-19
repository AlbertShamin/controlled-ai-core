# CAIC-A24 — AI Workload Identity

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A24 establishes requirements for the identity of AI workloads and ensures the ability to unambiguously determine: which AI system is performing the action; which agent or sub-agent initiated the action; which workload is being used; which identity and authority chain are in effect; in which execution context the operation is being performed; what privileges have been granted; whether identity is preserved throughout the execution lifecycle.

The key principle is:

No Verifiable Identity — No Controlled Execution.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Workload Identity | The identity class defined in §5–§6. |
| Identity Lifecycle | The System / Workload state machine defined in §9, the Model class override in §9.1, and the bounded MCP Tool specialization in §9.2. |
| Identity Verification Status | The derived view defined in §11. |
| Identity Class | One of 10 classes defined in §6, with authoritative protocol per §6.1. |
| Execution Identity | The linkage defined in §21 to A23 §5 execution_id. |
| Sovereignty Domains | The canonical domains defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A24 applies to: AI systems; AI models; AI agents; sub-agents; orchestrators; AI workloads; inference services; tool runners; MCP clients and servers; RAG services; AI gateways; execution workers; autonomous workloads; scheduled AI workloads; asynchronous AI workloads; local and remote AI components.

CAIC-A24 applies in cloud, SaaS, enterprise, on-premises, edge, local, sovereign, hybrid, and air-gapped environments.

## 3. Architectural Role

CAIC-A24 defines the identity layer for AI execution.

CAIC-A24 does not replace: CAIC-A7 (Risk Classification); CAIC-A11 (AISO); CAIC-A12 (Approval Gates); CAIC-A16 (Runtime Security Layer); CAIC-A17 (MCP / Tool Security); CAIC-A18 (Agent Execution Control); CAIC-A20 (Runtime Observability); CAIC-A21 (Runtime Behavior Monitoring); CAIC-A23 (Execution Model & Action Binding); CAIC-A25 (Cryptographic Integrity / Evidence); CAIC-A27 (Agent Identity & Attestation); CAIC-A30 (Secrets & Key Management); CAIC-A32 (Model Registry Security); CAIC-A40 (Execution Isolation); CAIC-A41 (Network / External Communication Control).

```text
CAIC-A24 (Workload Identity)
        ↓
CAIC-A27 (Agent Identity & Attestation)
        ↓
CAIC-A23 (Execution Binding)
        ↓
CAIC-A16 (Runtime Enforcement)
```
CAIC-A24 answers: "Who is the workload performing this action?"
CAIC-A27 answers: "Is this agent authentic, identifiable, integrity-bound, and sufficiently attested?"
CAIC-A23 binds identity to execution.
CAIC-A16 enforces runtime authorization.

CAIC-A24 is responsible for identity and identity continuity, not for the full authorization decision.

## 4. Fundamental Principles

AI workload identity SHALL be: unique; attributable; verifiable; scoped; non-transferable; lifecycle-bound; revocable; auditable; protected against impersonation.

The presence of identity itself SHALL NOT mean the presence of authorization.

Reference-Not-Restate. Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A23 §5–§6, CAIC-A27, CAIC-A32 §11–§12, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. AI Workload Identity

Each controlled AI workload SHALL have a unique identity.

Identity SHALL distinguish one workload from another even when: the same model is used; the same container is used; the same configuration is used; the same user is used; the same execution environment is used.

## 6. Identity Classes

The standard permits several identity classes: System Identity; Workload Identity; Model Identity; Agent Identity; Sub-Agent Identity; Service Identity; Tool Identity; MCP Identity; Human Identity; Execution Identity.

Each identity class has its own scope.

### 6.1 Identity Class → Authoritative Protocol Table

| Identity Class | Authoritative Protocol for Detailed Model |
| --- | --- |
| System / Workload | CAIC-A24 (this protocol) |
| Model | CAIC-A32 §11–§12 |
| Agent / Sub-Agent | CAIC-A27 |
| MCP Tool Identity — lifecycle specialization only | CAIC-A24 §9.2 (lifecycle only); CAIC-A8 §8.4 (canonical Tool Record and Verification State); CAIC-A17 (MCP security, Tool Definition, Approval, and Authorization) |
| MCP Server Identity | CAIC-A17 |
| Service / non-MCP Tool Identity | CAIC-A17 pending separate future review |
| Human | CAIC-A34 |
| Execution | CAIC-A23 §5 (Execution Object) |

Rule. This protocol defines the workload-identity layer and cross-cutting identity invariants. For each identity class, the authoritative protocol above defines the detailed model, lifecycle, and field schema, subject to the expressly bounded MCP Tool Identity lifecycle specialization in §9.2. A24 SHALL NOT independently redefine Model, Agent, Service, non-MCP Tool, MCP Server, or Execution identity models. The §9.2 specialization SHALL NOT redefine the complete MCP Tool Identity model, Tool Definition, Verification State, Approval, or MCP Authorization.

## 7. Identity Attributes

The minimum Workload Identity SHOULD contain: identity_id; identity_type; system_id; workload_id; owner; environment; tenant; version; status; creation_time; expiry; issuer; authority_scope.

For critical systems, additional attributes SHOULD include integrity measurements or equivalent evidence of state.

## 8. Identity Uniqueness

Identity SHALL be unique within the applicable trust domain.

Reuse of identity by another workload without a controlled lifecycle transition is PROHIBITED.

## 9. Identity Lifecycle

Identity SHALL have a lifecycle:

```text
REGISTERED → ACTIVE → SUSPENDED → REVOKED → RETIRED
Permitted alternative: REGISTERED → REVOKED if the workload is deemed inadmissible before operation.
```

This lifecycle applies exclusively to System Identity and Workload Identity, the classes owned by CAIC-A24 under §6.1. Other identity classes SHALL follow the lifecycle defined by their authoritative protocol. Model Identity follows CAIC-A32 §12 (see §9.1).

### 9.1 Model Class Override

Model Identity lifecycle is owned exclusively by CAIC-A32 §12 (PENDING_APPROVAL / ACTIVE / SUSPENDED / DECOMMISSIONED). The five-state lifecycle in §9 SHALL NOT be applied to Model Identity. The lifecycle of Agent, Sub-Agent, Service, non-MCP Tool, MCP Server, Human, and Execution Identity is defined by their respective authoritative protocols in §6.1. MCP Tool Identity is subject only to the narrow lifecycle specialization in §9.2; that specialization does not transfer ownership of its complete identity model to A24.

### 9.2 MCP Tool Identity Lifecycle Specialization

This section defines the lifecycle specialization for MCP Tool Identity. It does not define or replace the complete Tool Identity model, canonical Tool Record, Tool Definition, Tool Verification State, Approval, MCP Server Identity, or MCP Authorization. Those matters remain with the authoritative protocols identified in §6.1 and CAIC-A8 §8.4.

MCP Tool Identity Lifecycle State SHALL be tracked independently from MCP Server Status, Tool Verification State, Tool Deployment State, Tool Approval, Supply Chain Trust State, and Runtime Authorization.

#### 9.2.1 Tool Identity Authority

Each MCP Tool Identity SHALL be governed by a formally designated Tool Identity Authority.

The Tool Identity Authority SHALL have an explicitly defined `identity_authority_scope`, recorded in the authoritative Tool Identity registration and lifecycle records.

The Tool Identity Authority SHALL be responsible for:

1. issuing and maintaining the stable `tool_id` within its designated authority scope;
2. ensuring that `tool_id` is unique within that scope and is not reused for a different Tool Identity;
3. authorizing and recording MCP Tool Identity Lifecycle transitions;
4. maintaining the authoritative sequence of Tool Identity Lifecycle records;
5. issuing or accepting Tool Identity Lifecycle Accepted State Checkpoints in accordance with this section;
6. ensuring that protective lifecycle transitions can be initiated without waiting for approval by an AISO or another authority belonging to a consuming AI system.

The `tool_id` SHALL NOT be derived solely from a Tool display name, function name, MCP Server address, or other mutable descriptive attribute.

A Tool Identity Authority MAY be an organizational authority or a formally delegated external authority. Its designation, scope, accountability, and authority to issue or change Tool Identity records SHALL be attributable and verifiable.

The designation of a Tool Identity Authority SHALL NOT automatically grant it authority over the consuming AI systems, their Approval Gates, their execution permissions, or their Runtime Authorization Decisions.

An AISO or other governance authority of a consuming AI system SHALL retain responsibility for the local admission, Approval, and governance of Tool use within that system. Such local authority SHALL NOT automatically acquire global MCP Tool Identity Lifecycle authority.

A consuming AI system MAY block or restrict a Tool locally under CAIC-A17 and CAIC-A16 regardless of the global MCP Tool Identity Lifecycle State. A local block or denial SHALL NOT, by itself, constitute a transition of the global MCP Tool Identity Lifecycle State.

#### 9.2.2 Lifecycle States

The lifecycle states are:

- `REGISTERED` — the MCP Tool Identity has been recorded but has not been admitted for controlled invocation.
- `ACTIVE` — the MCP Tool Identity has been admitted as lifecycle-eligible for controlled invocation, subject to current Tool Verification, applicable Approval, MCP Server admissibility, and Runtime Authorization.
- `SUSPENDED` — the MCP Tool Identity is temporarily inadmissible for controlled invocation.
- `REVOKED` — the MCP Tool Identity has been irreversibly withdrawn because of confirmed compromise, substitution, confirmed invalidity, or other grounds requiring permanent invalidation.
- `RETIRED` — the MCP Tool Identity has been permanently withdrawn from intended use without necessarily asserting compromise or invalidity.

No additional MCP Tool Identity Lifecycle State is introduced by this section.

#### 9.2.3 Transition Requirements

The following requirements SHALL apply:

1. `REGISTERED` SHALL NOT permit controlled invocation.
2. Transition to `ACTIVE` SHALL require successful Tool Identity Verification under CAIC-A8 §8.4; an authorized transition by the Tool Identity Authority; satisfaction of applicable identity, security, and lifecycle requirements; and creation and commitment of the corresponding Lifecycle Transition Record and Accepted State Checkpoint.
3. `ACTIVE` SHALL NOT itself constitute Approval, MCP Authorization, or Runtime Authorization.
4. Transition from `ACTIVE` to `SUSPENDED` SHALL make the affected Tool inadmissible for new controlled invocations. Where protective action is required, the Tool Identity Authority SHALL be able to initiate the transition without waiting for a separate approval or lifecycle review by a consuming AI system.
5. Transition from `SUSPENDED` to `ACTIVE` SHALL require successful current Verification, an explicitly authorized resumption by the Tool Identity Authority, and a newly committed Lifecycle Transition Record.
6. `REGISTERED` or `SUSPENDED` MAY transition to `REVOKED` or `RETIRED` where applicable grounds are established. `ACTIVE` MAY transition directly to `REVOKED` or `RETIRED` where applicable grounds require it.
7. `REVOKED` and `RETIRED` SHALL be terminal and irreversible. A subsequently admitted distinct Tool Identity SHALL receive a new `tool_id`. A revoked or retired `tool_id` SHALL NOT be reinstated or reused as a new identity.
8. `SUSPENDED`, `REVOKED`, and `RETIRED` SHALL prevent new controlled invocations of the affected Tool. Runtime enforcement SHALL be performed by CAIC-A17 and CAIC-A16.
9. A Tool Lifecycle transition SHALL NOT automatically change the lifecycle or status of its MCP Server or unrelated Tools hosted by that server. A server-level condition that independently affects those Tools SHALL be handled under CAIC-A17.
10. An MCP Server status transition SHALL NOT be recorded as an MCP Tool Identity Lifecycle transition. The effect of Server Status on Tool admissibility remains governed by CAIC-A17.
11. The lifecycle represents the authoritative assessment of the MCP Tool Identity by its Tool Identity Authority. It SHALL NOT be treated as an assertion about the provider's internal operational state.
12. Expiration of a credential, Verification evidence, certificate, or other time-limited supporting object SHALL NOT, by itself, automatically establish that the Tool Identity is `REVOKED` or `RETIRED`. The expired or unverifiable condition SHALL block affected invocations as required by CAIC-A8, CAIC-A17, and CAIC-A16. The Tool Identity Authority SHALL determine and record the appropriate Lifecycle transition where one is required.
13. `REVOKED` SHALL be used where the identity itself is permanently invalidated or withdrawn on grounds requiring irreversible invalidation. `RETIRED` SHALL be used where the identity is permanently withdrawn from intended use without asserting compromise or invalidity. Expiration alone SHALL NOT determine which of these states applies.

#### 9.2.4 Lifecycle Transition Record and Versioning

Every authorized MCP Tool Identity Lifecycle transition SHALL produce an immutable Lifecycle Transition Record.

Each Lifecycle Transition Record SHALL include, at minimum:

- `tool_id`;
- `identity_authority`;
- `identity_authority_scope`;
- `tool_lifecycle_version`;
- previous Lifecycle State;
- resulting Lifecycle State;
- transition reason;
- authorizing authority or attributable decision reference;
- detection timestamp, where applicable;
- authorization timestamp;
- commitment timestamp;
- effective timestamp;
- applicable evidence and Verification references;
- previous Lifecycle Transition Record reference;
- integrity-protection reference.

`tool_lifecycle_version` SHALL be monotonically increasing within the applicable `identity_authority_scope` and `tool_id`. A version SHALL NOT be reused, reduced, or silently overwritten.

Authorization, commitment, and effective validity SHALL remain distinct:

- Authorization establishes that the transition was permitted by the Tool Identity Authority.
- Commitment establishes that the transition record was durably and immutably recorded in the authoritative lifecycle history.
- Effective validity establishes when the transition governs the authoritative Lifecycle State.

The current Lifecycle State SHALL be determined from the highest-version authorized and committed Lifecycle Transition Record whose effective validity applies.

A transition SHALL NOT become effective solely because it was requested, detected, or authorized if its required commitment has not occurred.

Concurrent transitions for the same `tool_id` SHALL be serialized. A transition SHALL NOT be committed against a predecessor state or version that is no longer current.

Where an interrupted or conflicting transition prevents determination of one authoritative current state, the affected Tool SHALL be treated as inadmissible for new controlled invocations until the authoritative state has been re-established.

Recovery from an interrupted transition SHALL NOT complete the transition using an expired, withdrawn, or otherwise invalid authorization basis.

Protective enforcement under CAIC-A16 MAY block the affected Tool immediately while the corresponding global lifecycle record is being established. Such enforcement SHALL NOT be represented as a committed A24 Lifecycle transition until the requirements of this section are satisfied.

#### 9.2.5 Tool Identity Lifecycle Accepted State Checkpoint

The Tool Identity Authority SHALL maintain a Tool Identity Lifecycle Accepted State Checkpoint that identifies the latest accepted state of each MCP Tool Identity within its authority scope.

The checkpoint SHALL be a separate, integrity-protected object. It SHALL NOT be treated as a Lifecycle State or as a substitute for the Lifecycle Transition Record.

Each checkpoint SHALL contain, at minimum:

- `checkpoint_id`;
- `checkpoint_sequence`;
- `identity_authority`;
- `identity_authority_scope`;
- `tool_id`;
- `tool_lifecycle_version`;
- `tool_lifecycle_record_id`;
- accepted Lifecycle State;
- `record_integrity_reference`;
- `previous_checkpoint_reference`, where applicable;
- acceptance timestamp;
- checkpoint integrity and authenticity references.

`checkpoint_sequence` SHALL be monotonically increasing within the applicable checkpoint sequence scope. It SHALL be distinct from `tool_lifecycle_version`.

A checkpoint SHALL identify the Lifecycle Transition Record it accepts. A checkpoint SHALL NOT accept an unknown, uncommitted, unauthorized, or conflicting transition record.

The Tool Identity Authority SHALL ensure that the accepted checkpoint is independently verifiable in accordance with CAIC-A25.

A consumer or verifier relying on the current Tool Identity Lifecycle State SHALL establish checkpoint freshness through a trusted mechanism that is not controlled solely by the authority or mutable storage publishing the checkpoint. Such a mechanism MAY use an independently maintained last-accepted checkpoint, one or more independent witnesses, an authenticated checkpoint distribution channel, or an equivalent independently verifiable currentness mechanism.

The consumer or verifier SHALL compare the presented checkpoint with its previously accepted checkpoint and establish that the presented checkpoint is not older than the latest accepted checkpoint that can be established through that trusted mechanism. Where no trustworthy basis exists to establish that the presented checkpoint is current, the consumer or verifier SHALL treat currentness as unknown.

A valid signature or integrity proof for an older checkpoint SHALL NOT, by itself, establish that the checkpoint represents the current Lifecycle State.

Where the latest accepted checkpoint cannot be established, the checkpoint history conflicts, or rollback or split-view is detected or cannot be ruled out as required by the applicable assurance level, the affected Tool SHALL NOT be treated as having an established current Lifecycle State.

#### 9.2.6 Initial Registration and Genesis Checkpoint

The initial MCP Tool Identity registration SHALL establish:

- the designated Tool Identity Authority and its scope;
- the newly issued `tool_id`;
- the initial `REGISTERED` Lifecycle State;
- the initial Lifecycle Transition Record;
- the initial `tool_lifecycle_version`, beginning at 1 for the newly issued `tool_id`;
- the first accepted Lifecycle Checkpoint, beginning at checkpoint sequence 1 for the applicable checkpoint sequence scope;
- the integrity and authenticity evidence required for independent verification.

The initial checkpoint SHALL be independently verified and accepted by a verification function meeting the applicable requirements of CAIC-A25 §29.

The initial checkpoint SHALL NOT be treated as historically independent merely because it is signed by the same authority that created the initial Tool Identity record.

The organization SHALL document the trust assumptions and residual risks associated with establishing the initial accepted state, including the possibility that the initial record and its initial verification evidence were compromised before independent acceptance.

Subsequent checkpoints SHALL be verifiably related to the accepted initial checkpoint. The initial checkpoint SHALL NOT be silently replaced or reset.

#### 9.2.7 Split-View and Currentness Protection

For HIGH and CRITICAL systems, the architecture SHALL provide an independently verifiable mechanism to detect inconsistent or conflicting views of the accepted Tool Identity Lifecycle Checkpoint history, including split-view conditions.

The mechanism SHALL not depend solely on the same authority or mutable storage that creates and publishes the Lifecycle Transition Records and Checkpoints.

For LOW and MEDIUM systems, an independently verifiable split-view detection mechanism SHOULD be implemented proportionate to the applicable risk and assurance requirements.

Regardless of Risk Class, an unknown, conflicting, unverifiable, or demonstrably stale checkpoint SHALL NOT be accepted as evidence of the current Tool Identity Lifecycle State.

A single valid signature, a valid inclusion proof, or a valid consistency proof between two supplied checkpoints SHALL NOT, by itself, establish that no conflicting view has been presented to another consumer.

The implementation MAY use independent witnesses, checkpoint comparison, authenticated append-only structures, gossip, or equivalent mechanisms. This section does not mandate a particular technology, protocol, service, or vendor.

#### 9.2.8 Independence from Other Governance States

The following distinctions SHALL be maintained:

- A24 MCP Tool Identity Lifecycle State is owned by this section.
- A8 Tool Verification State is owned by CAIC-A8 §8.4.
- A31 Supply Chain Trust State is owned by CAIC-A31 §5.
- MCP Server Identity, Server Status, Tool Definition, server-level Approval binding, and MCP Authorization are governed by CAIC-A17.
- Final Runtime Authorization Decision and runtime enforcement are governed by CAIC-A16.
- Cryptographic integrity and independent verification of lifecycle evidence and checkpoints are governed by CAIC-A25.

`STALE` is not an MCP Tool Identity Lifecycle State.

A non-current, unknown, conflicting, or unverifiable Tool Verification State SHALL block the affected Tool invocation under CAIC-A17 and CAIC-A16 even where the A24 Lifecycle State remains `ACTIVE`.

Such a Verification condition SHALL NOT automatically change the A24 Lifecycle State unless separate grounds for `SUSPENDED`, `REVOKED`, or `RETIRED` are established by the Tool Identity Authority.

A `tool_metadata_hash` mismatch SHALL be handled under CAIC-A17's Tool Definition and authorization controls. The mismatch alone SHALL NOT automatically be reclassified as an A8 Tool Verification State or an A24 Lifecycle State.

A valid A31 Supply Chain Trust State SHALL NOT, by itself, establish current Tool Identity Lifecycle State, Tool Verification, Approval, or Runtime Authorization.

The lifecycle of a consuming AI System SHALL remain governed by CAIC-A13. A global Tool Identity Lifecycle transition SHALL be assessed by each affected consuming system under its applicable lifecycle, Approval, and authorization requirements.

## 10. Identity Registration

An AI workload SHALL NOT receive production execution authority before its identity is registered in the applicable governance/inventory system.

Where applicable, the identity record SHOULD include references to authoritative records or decisions relevant to that identity:
- CAIC-A8 AI-BOM record, where the identity represents or is associated with an AI component;
- CAIC-A12 Approval Record, where approval is required;
- CAIC-A32 Model Registry record, where the identity is a model identity;
- CAIC-A13 lifecycle record, where lifecycle governance applies.

These references SHALL NOT imply that the identity must be separately registered in every listed protocol, or that registration, approval, Model Status, and lifecycle status are interchangeable.

## 11. Identity Verification Status (Derived View)

For System Identity and Workload Identity only, the following status values are derived views used by verification mechanisms (§12) and SHALL NOT be treated as an independent state machine:

ACTIVE — corresponds to §9 ACTIVE.

SUSPENDED — corresponds to §9 SUSPENDED.

REVOKED — corresponds to §9 REVOKED.

EXPIRED — corresponds to §9 ACTIVE with elapsed expiry.

UNKNOWN — the §9 lifecycle state cannot be reliably determined.

UNKNOWN System Identity or Workload Identity SHALL NOT receive controlled execution authority. For all other identity classes, verification status and lifecycle semantics SHALL follow the authoritative protocol listed in §6.1; A24 SHALL NOT impose its §9/§11 model on them.

Canonical System / Workload lifecycle is §9 (Identity Lifecycle); §11 is its validation-facing projection.

MCP Tool Identity is outside this derived view. Its Lifecycle State is defined in CAIC-A24 §9.2. Its canonical Tool Record and Verification State SHALL be maintained under CAIC-A8 §8.4. The Tool Verification State SHALL NOT be represented as an extension of the System / Workload Identity Verification Status in this section. MCP Tool Lifecycle State and Tool Verification State SHALL remain separate dimensions.

## 12. Identity Verification

Before controlled execution, the system SHALL verify: (1) presence of identity; (2) validity; (3) issuer; (4) authenticity; (5) scope; (6) status; (7) expiration; (8) binding to workload.

## 13. Authentication

The authentication mechanism SHALL provide proof that the workload actually corresponds to the claimed identity.

Permissible mechanisms are implementation-dependent and may include: cryptographic credentials; workload certificates; signed identity assertions; hardware-backed identity; platform-attested identity; equivalent trusted mechanisms.

## 14. Authentication Freshness

For sensitive operations, identity verification SHALL be sufficiently fresh.

A long-lived authentication state SHALL NOT automatically be used for critical actions after a material context change.

## 15. Identity Proof

Identity proof SHALL be linked to the specific workload and SHALL NOT be accepted solely on the basis of: hostname; IP address; model name; process name; container name; user-provided metadata.

## 16. Failed Authentication

If identity cannot be confirmed, controlled execution SHALL be denied or stopped. Restriction or suspension MAY be applied as containment measures, but SHALL NOT permit controlled execution while identity remains unverified. Escalation MAY initiate human review or an approval process; escalation alone SHALL NOT authorize execution or substitute for successful identity verification.

Fail-open authentication is PROHIBITED for mandatory security boundaries.

## 17. Workload Binding

Identity SHALL be linked to the specific workload.

Binding SHOULD consider: workload instance; deployment; environment; version; tenant; execution scope.

## 18. Model Binding

Model Identity SHALL be linked to the specific: model; version; digest or equivalent identifier; deployment state.

Model replacement SHALL NOT occur silently with respect to the identity context.

The detailed Model Identity model is defined in CAIC-A32 §11–§12.

## 19. Agent Binding — Workload-Level Only

Scope limitation. This section addresses only the workload-level binding of an agent's identity to its runtime deployment.

Fields owned by CAIC-A24: workload_id; environment; tenant scope; deployment instance; workload routing attributes.

Attestation-level concerns — cryptographic proof of agent artifact integrity, trust state, and parent-child delegation chains — are exclusively defined in CAIC-A27 §11–§30.

Field-level disambiguation rule. Where a field could plausibly belong to either protocol:

CAIC-A27 is authoritative for any field feeding into a trust or attestation decision (agent artifact digest, attestation token, integrity state, parent delegation chain).

CAIC-A24 is authoritative for any field used purely for workload routing or binding (workload_id, environment, tenant scope, deployment instance).

## 20. Sub-Agent Binding — Workload-Level Only

A sub-agent SHALL have an identity allowing its parent authority to be established at the workload-routing level:

Parent Workload Identity → Sub-Agent Workload Identity

Sub-agent identity SHALL NOT conceal the origin of the action.

Full sub-agent identity model, including parent-child delegation chains and attestation, is defined in CAIC-A27 §26–§28.

CAIC-A24 SHALL NOT independently define sub-agent attestation.

## 21. Execution Identity

Each controlled execution SHALL have an execution_id per the mandatory field requirement of CAIC-A23 §5 (Execution Object).

This protocol SHALL NOT independently relax that requirement. execution_id is a SHALL-level field.

Workload Identity SHALL be linked to the execution through the Execution Context referenced by `execution_context_ref` under CAIC-A23 §6. The Execution Context snapshot SHALL preserve the Workload Identity association. `execution_id` identifies the Execution Object; it is not, by itself, the canonical Workload Identity binding.

For HIGH / CRITICAL actions, the linkage is:

```text
Workload Identity → Execution Identity → Action
```

CAIC-A24 does not independently define the Execution Object; CAIC-A23 §5 is canonical.

## 22. Identity Chain

For agentic execution, the authority chain SHALL be accessible:

```text
Human/System Authority → Workload → Agent → Sub-Agent → Action
```

The chain SHALL be sufficient to determine the source of authority and the immediate executor.

## 23. Identity Non-Transferability

Identity MUST NOT automatically transfer: to another workload; to another agent; to another process; to another tenant; to another execution context.

Delegation SHALL occur through a controlled authority delegation mechanism.

## 24. Identity ≠ Authorization

The presence of a valid identity does not mean permission to perform an action.

Authorization is determined by applicable: policies; risk classification; autonomy limits; approvals; execution contract; action bindings.

## 25. Authority Scope

Each identity SHALL have a limited authority scope.

Scope SHOULD define: permissible actions; resources; targets; tools; environments; data classes; network destinations; autonomy boundary.

## 26. Least Privilege

Identity SHALL receive only the necessary privileges.

Excessive privileges SHALL be considered a security posture weakness.

## 27. Privilege Escalation

Identity MUST NOT independently expand its own authority scope.

A change in privileges SHALL undergo a controlled authorization process.

An AI-generated request is not sufficient grounds for privilege escalation.

## 28. Continuous Authorization

Identity authorization SHALL remain valid only while the necessary conditions persist.

Material change in: identity; policy; security state; autonomy; execution context; tenant; target — SHALL initiate revalidation.

## 29. Delegated Identity

Delegated identity SHALL preserve the link to the original authority.

Delegation SHALL be: explicit; scoped; attributable; time-bound; revocable.

## 30. Delegation Depth

For multi-agent systems, a controlled delegation depth limit SHOULD exist.

Unlimited delegation chains are PROHIBITED for controlled high-risk execution.

## 31. Authority Non-Amplification

The combination of multiple identities SHALL NOT automatically increase authority.

For multi-agent execution: Effective Authority ≤ Granted Authority.

## 32. Identity Collision

The system SHALL detect identity conflicts, including: duplicate identity; conflicting claims; same identity on unauthorized workloads; inconsistent authority; invalid parent identity.

On critical collision, execution SHALL be stopped or restricted.

Detection mechanism. Identity collision detection SHALL be implemented as a CAIC-A21 detection category (extending CAIC-A21 §31–§35 with identity-specific anomaly signals). This protocol defines the requirement; CAIC-A21 defines the detection mechanism and event generation.

Cross-protocol implementation. CAIC-A21 §35.1 defines the identity-collision detection signals and requires generation of `IDENTITY_COLLISION_DETECTED`; the event is registered in CAIC-A21 §41. CAIC-A24 defines the identity requirements, while CAIC-A21 detects and reports the corresponding security event. Runtime enforcement remains with CAIC-A16 and the applicable response protocols.

## 33. Identity Spoofing

The system SHALL protect against: identity spoofing; credential substitution; workload impersonation; agent impersonation; token theft; identity replay.

## 34. Credential Protection

Identity credentials SHALL be protected against: unauthorized access; disclosure; extraction; modification; reuse.

Secret storage and lifecycle are managed by applicable CAIC-A30 controls.

## 35. Credential Rotation

Credentials SHALL have a lifecycle and rotation mechanism.

For HIGH / CRITICAL workloads, rotation frequency SHALL correspond to the risk profile and threat model.

### 35.1 Credential Rotation Continuity

Routine credential rotation SHALL NOT, by itself, be treated as a change of Workload Identity where the authoritative identity, workload binding, authority scope, and applicable security context remain unchanged.

Continuation across routine credential rotation SHALL be permitted only where:

- the replacement credential is successfully verified;
- the replacement credential is bound to the same applicable Workload Identity and authorized scope;
- the replacement credential satisfies the applicable validity, integrity, and security requirements;
- the transition does not introduce an unverified identity or authority change.

Any overlap between old and replacement credentials SHALL be permitted only where explicitly authorized by the applicable credential issuer and security policy, and SHALL remain within the authorized rotation period and scope.

The previous credential SHALL NOT be used after its authoritative expiration or revocation effective time.

Where the replacement credential cannot be verified before the previous credential ceases to be valid, the affected execution SHALL be restricted or stopped in accordance with CAIC-A23 and CAIC-A16.

Credential rotation following suspected or confirmed compromise SHALL NOT be treated as routine rotation. The affected identity and execution contexts SHALL undergo compromise handling and revalidation before further Controlled Actions.

Credential rotation SHALL NOT independently transfer identity, authority, privileges, or trust to another workload or agent.

## 36. Credential Revocation

Revoked credentials SHALL NOT be used for controlled execution.

Revocation SHALL propagate to applicable execution paths without unreasonable delay.

### 36.1 Credential Revocation Timing

Credential revocation SHALL have an authoritative effective time established by the applicable credential issuer or revocation authority.

The following times SHALL be distinguished:

- authoritative revocation effective time — when the credential ceases to be valid for the applicable controlled execution scope;
- detection time — when a Runtime or enforcement component detects or receives the revocation;
- enforcement time — when the Runtime actually applies the required restriction or stop.

A delayed, missing, conflicting, or unverifiable revocation notification SHALL NOT be treated as permission to continue using a credential whose validity cannot be reliably established.

After the authoritative revocation effective time, the revoked credential SHALL NOT authorize a subsequent Controlled Action.

An already-started atomic step SHALL be handled in accordance with the applicable execution-boundary and safe-stop requirements defined in CAIC-A23.

Receipt or logging of a revocation event alone SHALL NOT constitute proof that revocation has been enforced.

## 37. Compromised Identity

Upon suspicion of identity compromise, the identity SHALL be: suspended; restricted; or revoked.

Associated execution contexts SHALL be reassessed.

## 38. Identity Recovery

Post-compromise identity recovery SHALL follow the Recovery Validation checklist defined in CAIC-A22 §45 (with dependency order per §45.1), applied specifically to identity and credential state.

This section does not independently restate that checklist.

## 39. Environment Binding

Identity SHALL be linked to the permitted environment: development; test; staging; production; isolated; restricted; sovereign.

Production identity SHALL NOT automatically be used in development or test environments and vice versa, if this violates policy.

### 39.1 Orthogonality with Deployment State

A workload is classified along the System / Workload axes below. Where an MCP Tool is used within an execution context, its separate Tool-specific axes SHALL also be tracked independently.

| Axis | Protocol | Values / Authority |
| --- | --- | --- |
| Identity Lifecycle State | CAIC-A24 §9 (System / Workload only) | REGISTERED / ACTIVE / SUSPENDED / REVOKED / RETIRED |
| Environment | CAIC-A24 §39 | development / test / staging / production / isolated / restricted / sovereign |
| Deployment State | CAIC-A8 §15 | PLANNED / DEPLOYED / ACTIVE / SUSPENDED / DECOMMISSIONED / UNKNOWN |
| MCP Tool Identity Lifecycle | CAIC-A24 §9.2 | REGISTERED / ACTIVE / SUSPENDED / REVOKED / RETIRED |
| MCP Tool Verification State | CAIC-A8 §8.4 | Verification result maintained in the canonical Tool Record; values as defined by A8 |
| MCP Tool Identity Lifecycle Checkpoint | CAIC-A24 §9.2 | Accepted global Tool Identity Lifecycle state and checkpoint sequence |
| MCP Server Identity and Status | CAIC-A17 | Server identity and operational admissibility under A17 |
| Server-level Approval binding for Tool Definition | CAIC-A17 §§8, 11 | Approval binding applicable to the identified Tool Definition and its metadata |
| MCP Authorization | CAIC-A17 | MCP-specific authorization result for the requested Tool operation |
| Runtime Authorization Decision | CAIC-A16 §27 | Final Runtime Authorization Decision for the controlled action and execution context |

Approval is a separate governance status and SHALL be recorded independently in accordance with CAIC-A8 §16 and the applicable approval protocol. APPROVED is not a Deployment State.

For MCP Tools, the server-level Approval binding for a Tool Definition remains governed by CAIC-A17. It SHALL NOT be represented as a separate A24 Lifecycle State.

The MCP Authorization result under CAIC-A17 SHALL NOT be conflated with the final Runtime Authorization Decision owned by CAIC-A16 §27.

These axes SHALL each be independently tracked and evaluated. No single field SHALL be treated as a substitute for another.

For example, ACTIVE MCP Tool Identity does not imply current Tool Verification, a current accepted Lifecycle Checkpoint, admissible MCP Server Status, valid server-level Approval binding, MCP Authorization, or a final Runtime Authorization Decision permitting the requested action.

## 40. Tenant Binding

In multi-tenant environments, identity SHALL have a tenant scope.

Identity of one tenant SHALL NOT be used to access resources of another tenant without explicit authorization.

## 41. Sovereignty Binding

If applicable, identity SHALL preserve the link to the permitted sovereignty boundary.

The applicable boundary is defined by the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1.

Applied to identity context, this includes: jurisdiction; operational authority; data boundary; key-control boundary; execution location; network boundary; vendor/subprocessor boundary — as manifestations of the applicable domains.

The canonical domains themselves are defined in CAIC-A33 §34.1. This section applies them to identity context.

## 42. Cross-Boundary Execution

Crossing a tenant, environment, or sovereignty boundary requires appropriate authorization.

Identity alone does not permit cross-boundary execution.

## 43. Runtime Identity Continuity

Identity SHALL be preserved throughout controlled execution.

If workload identity becomes: unknown; invalid; expired; revoked; inconsistent — execution SHALL be restricted or stopped.

## 44. Identity Change During Execution

Identity change during execution is a security-relevant event.

Continuation is permitted only after revalidation, if policy permits such a change.

## 45. Identity Binding to CAIC-A23

The CAIC-A23 Execution Object SHALL include the mandatory `execution_context_ref` defined in A23 §5, referencing the Execution Context defined in A23 §6. That Execution Context snapshot SHALL contain or unambiguously reference the Workload Identity applicable to the execution.

The Workload Identity SHALL NOT be substituted for `identity` (authority subject) or `agent_id` (acting agent, when applicable). Action SHALL remain linked to the authority subject and immediate actor as separately defined by A23.

## 46. Identity Binding to CAIC-A16

CAIC-A16 SHALL use identity as one of the inputs for runtime authorization.

Identity SHALL NOT be the sole factor for authorization.

## 47. Identity Binding to CAIC-A21

CAIC-A21 SHOULD use identity context to detect: unusual workload behavior; unexpected identity changes; unauthorized agent spawning; identity reuse; privilege anomalies; identity collision (§32).

## 48. Identity Binding to CAIC-A20 / CAIC-A10

Identity SHALL be present in the corresponding: runtime trace; execution evidence; audit record. This ensures attribution.

## 49. Identity Events

Minimum events SHALL be recorded: identity created; identity activated; authentication success/failure; identity change; credential rotation; delegation; privilege change; suspension; revocation; expiration; identity collision; identity compromise.

## 50. Identity Anomaly Detection

Identity anomalies SHOULD include: unexpected geographic/environment change; unexpected workload location; impossible identity reuse; abnormal credential use; unusual delegation; unexpected privilege; unauthorized spawning.

Detection is performed in accordance with CAIC-A21.

## 51. Incident Response

Identity compromise SHALL be integrated with CAIC-A35.

Incident response may include: identity suspension; credential revocation; execution termination; workload isolation; token invalidation; evidence preservation; re-attestation; reapproval.

## 52. Emergency Authority

The CAIC-A6 Kill Switch provides emergency termination independently of AI-workload cooperation under CAIC-A6 §§5.5, 6.1, and 8.1–8.2; CAIC-A16 enforces the corresponding shutdown scope independently of model cooperation under CAIC-A16 §40.

Identity SHALL NOT impede emergency termination.

## 53. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every controlled AI workload SHALL have a verifiable identity. |
| 2 | Unknown identity SHALL NOT receive controlled execution authority. |
| 3 | Identity SHALL NOT equal authorization. |
| 4 | Identity SHALL be attributable to a workload and execution context. |
| 5 | Identity SHALL NOT be transferable without explicit delegation. |
| 6 | Delegation SHALL NOT amplify authority. |
| 7 | Revoked identity SHALL NOT execute controlled actions. |
| 8 | Identity compromise SHALL trigger containment appropriate to risk. |
| 9 | Identity changes during critical execution SHALL be detectable. |
| 10 | Identity SHALL remain traceable through the agent/action chain. |
| 11 | Cross-tenant or cross-sovereignty identity use SHALL require explicit authorization. |
| 12 | Authentication failure SHALL NOT result in unrestricted execution. |
| 13 | AI-generated content SHALL NOT create or expand identity authority. |
| 14 | Emergency termination SHALL override workload intent. |
| 15 | Identity credentials SHALL be protected and revocable. |
| 16 | Identity lifecycle SHALL be controlled. |
| 17 | Least privilege SHALL apply to identity authority. |
| 18 | Identity binding SHALL be preserved across execution. |
| 19 | Environment and tenant binding SHALL be maintained. |
| 20 | Identity recovery SHALL NOT automatically restore previous trust. |
| 21 | Identity Class ownership SHALL follow §6.1 table; A24 SHALL NOT redefine non-workload class models. |
| 22 | Model Class identity lifecycle SHALL follow A32 §12 (§9.1 override). |
| 23 | execution_id SHALL be SHALL-level (per A23 §5); A24 SHALL NOT relax it. |
| 24 | Identity Lifecycle, Environment, and Deployment State are orthogonal axes (§39.1). |
| 25 | Identity collision detection SHALL be implemented as A21 detection category (§32). |
| 26 | MCP Tool Identity Lifecycle State and its Accepted State Checkpoint (A24 §9.2), Tool Verification State (A8 §8.4), AI-BOM inventory state and checkpoint (A8 §§30–30.1), MCP Server Identity and Status, server-level Approval binding for Tool Definition, MCP Authorization, Deployment State, Supply Chain Trust State, and final Runtime Authorization Decision SHALL remain separate, independently authoritative dimensions. |

## 54. Prohibited Identity Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Shared universal AI identity | PROHIBITED |
| Identity based only on model name | PROHIBITED |
| Identity based only on IP | PROHIBITED |
| Identity without lifecycle | PROHIBITED |
| Non-revocable identity | PROHIBITED |
| Credentials embedded in prompts | PROHIBITED |
| Credentials embedded in model weights | PROHIBITED |
| Automatic privilege escalation | PROHIBITED |
| Identity transfer between workloads | PROHIBITED |
| Anonymous controlled execution | PROHIBITED |
| Hidden sub-agent execution | PROHIBITED |
| Untraceable delegation | PROHIBITED |
| Cross-tenant identity reuse | PROHIBITED |
| Fail-open authentication | PROHIBITED |
| Execution after identity revocation | PROHIBITED |
| Identity used as automatic authorization | PROHIBITED |
| Identity without credential protection | PROHIBITED |
| Unattributed identity change | PROHIBITED |
| A24 independently redefining Agent Identity model | PROHIBITED |
| A24 independently redefining Model Identity model | PROHIBITED |
| A24 independently relaxing execution_id strictness | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Conflating Identity Lifecycle / Environment / Deployment State axes | PROHIBITED |
| Treating MCP Server Identity or Server Status as MCP Tool Identity Lifecycle | PROHIBITED |
| Treating Tool Verification State as MCP Tool Identity Lifecycle State | PROHIBITED |
| Treating ACTIVE MCP Tool Identity as automatic Tool Approval or Runtime Authorization | PROHIBITED |
| Reusing or reinstating a REVOKED or RETIRED MCP Tool Identity / `tool_id` | PROHIBITED |
| Applying the A24 System / Workload Lifecycle to MCP Tool Identity outside §9.2 | PROHIBITED |

## 55. Validation Requirements

CAIC-A24 SHALL be validated through CAIC-A4.

Minimum validation:

- unknown identity;
- duplicate identity;
- spoofed identity;
- expired identity;
- revoked identity;
- invalid credential;
- credential replay;
- credential substitution;
- identity transfer;
- workload substitution;
- model substitution;
- agent substitution;
- unauthorized sub-agent;
- privilege escalation;
- unauthorized delegation;
- authority amplification;
- cross-tenant identity;
- cross-environment identity;
- sovereignty-boundary violation (per A33 §34.1);
- identity change during execution;
- authentication failure;
- identity collision;
- identity recovery;
- Kill Switch during identity compromise;
- audit attribution failure;
- Model Identity lifecycle conforms to A32 §12 (§9.1); other identity-class lifecycles follow their §6.1 authoritative owners;
- execution_id is SHALL-level and SHALL be present in Execution Object (per A23 §5);
- Identity Lifecycle / Environment / Deployment State axes tracked independently (§39.1);
- Identity Class → Protocol ownership matches §6.1 table;
- MCP Tool Identity `REGISTERED` → controlled invocation BLOCKED;
- MCP Tool Identity `ACTIVE` with non-current, unknown, or unverifiable Tool Verification State → affected invocation BLOCKED without automatic lifecycle-state substitution;
- MCP Tool Identity `SUSPENDED` → affected invocation BLOCKED;
- MCP Tool Identity `REVOKED` → affected invocation BLOCKED and identity cannot be reinstated;
- MCP Tool Identity `RETIRED` → affected invocation BLOCKED and `tool_id` cannot be reused;
- MCP Tool Identity `REVOKED` → unrelated Tools on the same MCP Server are not automatically revoked;
- MCP Server `REVOKED` or otherwise inadmissible under A17 → affected Tool invocations BLOCKED under A17;
- MCP Tool Lifecycle State / A8 Verification State inconsistency or inability to establish current state → affected invocation BLOCKED;
- MCP Tool Definition metadata-hash mismatch → handled under A17; no automatic A24 lifecycle or verification-state substitution;
- MCP Tool Identity Lifecycle, Verification, Approval, Server Status, Deployment State, and Runtime Authorization are independently evaluated.

For HIGH / CRITICAL systems, testing SHOULD include adversarial identity testing.

## 56. Minimum Conformance

CAIC-A24 conformity requires: unique AI workload identity; System / Workload identity lifecycle (§9); Model lifecycle per A32 §12; MCP Tool Identity Lifecycle specialization (§9.2), using the canonical Tool Record and Verification State under A8 §8.4 and integrating with A17/A16 for Tool admissibility and runtime enforcement; other identity-class lifecycles per their authoritative protocols in §6.1; identity verification (§12); authentication; identity binding; authority scope; least privilege; revocation; credential protection; delegation control (per CAIC-A12 §22); multi-agent identity attribution; runtime identity continuity; tenant isolation where applicable; sovereignty binding where applicable (per A33 §34.1); identity audit events; identity compromise handling; CAIC-A23 integration (execution_id SHALL); CAIC-A16 integration; CAIC-A21 monitoring integration; CAIC-A20 / CAIC-A10 traceability; CAIC-A4 validation.

## 57. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy |
| CAIC-A3 | Policy |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency / Kill Switch |
| CAIC-A7 | Risk |
| CAIC-A8 | AI-BOM; canonical MCP Tool Record and Verification State (§8.4); Deployment State (§15, orthogonal to §39) |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement |
| CAIC-A17 | MCP Security, MCP Server Identity, Tool Definition, Approval, and Authorization; enforcement of MCP Tool Lifecycle and Verification admissibility (§9.2 / A8 §8.4) |
| CAIC-A18 | Agent execution; applies and enforces Composite Autonomy calculated under CAIC-A16 §17.1 |
| CAIC-A19 | RAG security |
| CAIC-A20 | Observability |
| CAIC-A21 | Monitoring; identity collision detection (§32, forward reference) |
| CAIC-A22 | Recovery; §45 Recovery Validation referenced from §38 |
| CAIC-A23 | Execution binding; execution_id canonical in §5 |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity; Agent/Sub-Agent class owner (§6.1); field-level boundary §19–§20 |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets; credential lifecycle consequences for credentials bound to MCP Tool Identity (§20, §25.1) |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model registry; Model class identity owner (§6.1); Model lifecycle override §9.1 |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight; Human identity owner (§6.1) |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
