# CAIC-A22 — Runtime Recovery

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory requirements for safe recovery of the AI Runtime after: emergencies; runtime failure; security incident; policy failure; integrity failure; monitoring failure; provider failure; supply-chain compromise; identity compromise; network failure; infrastructure failure; emergency termination; Kill Switch activation; transition to Safe Degradation.

The key principle is:

Recovery MUST restore controlled operation, not merely restore service availability.

Returning a process to a running state does not by itself constitute CAIC-compliant operation.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Recovery Workflow | Canonical cross-protocol entry point defined in §12.1; operational workflow defined in §22–§45. |
| Recovery State Machine | The state machine defined in §22 (authoritative operational section). |
| Rollback Model | The rollback procedure defined in §14–§16, referenced by CAIC-A19 §36. |
| Safe Degradation | The pre-classified degraded mode defined in §10. |
| Trust Laundering | Formally defined in CAIC-A18 §21 (referenced in §52 evidence preservation context). |
| PESB | Pre-Execution Security Boundary; related Pre-Execution Verification requirements are in CAIC-A31 §48. |
| Sovereignty Domains Checklist | The canonical checklist defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A22 applies to: AI systems; AI inference services; AI agents; autonomous agents; multi-agent systems; orchestration; MCP infrastructure; RAG infrastructure; policy services; identity services; execution infrastructure; storage; observability; network dependencies; external AI services; all deployment models: cloud, SaaS, enterprise, on-premises, private cloud, edge, hybrid, sovereign, air-gapped.

## 3. Architectural Role

CAIC-A22 is the CAIC runtime recovery layer.

```text
CAIC-A6 (Emergency Control)
        ↓
CAIC-A21 (Threat Detection)
        ↓
CAIC-A35 (Incident Response)
        ↓
CAIC-A22 (Runtime Recovery)
        ↓
CAIC-A4 (Re-validation)
        ↓
CAIC-A12 (Re-approval)
        ↓
CAIC-A16 (Runtime Enforcement)
        ↓
CAIC-A36 (Business Continuity)
```
CAIC-A6 provides emergency stop. CAIC-A21 detects threats. CAIC-A35 manages the incident lifecycle. CAIC-A22 performs runtime recovery. CAIC-A4 re-validates controls. CAIC-A12 re-approves where required. CAIC-A16 enforces runtime controls. CAIC-A36 governs business continuity.

CAIC-A22 does not replace CAIC-A6, CAIC-A16, CAIC-A21, CAIC-A35, or CAIC-A36.

## 4. Fundamental Principles

Recovery ≠ Restart — Recovery is not merely restarting a service.

Recovery ≠ Authorization — Recovery does not automatically restore authority.

Compromised State Not Trusted — Compromised runtime state is not a trusted recovery source.

Recovery Source Trust — Recovery sources must be integrity-verifiable.

Preconditions Required — Recovery requires validation of prerequisites.

No Automatic Resume — Terminated execution does not automatically resume.

No Reuse of Revoked Credentials — Revoked credentials remain revoked.

No Restoration of Compromised Artifacts — Compromised artifacts are not restored.

Validation Required — Recovery requires successful validation.

Kill Switch Priority — Kill Switch overrides resilience mechanisms.

Monitoring Restoration — Monitoring must be restored before unrestricted operation.

Audit Restoration — Audit must be restored before controlled reactivation.

Sovereignty Preservation — Sovereign boundaries are preserved during recovery (per CAIC-A33 §34.1).

Tenant Isolation — Tenant isolation is preserved during recovery.

Reference-Not-Restate — Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A18 §21, CAIC-A23, CAIC-A31 §48, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Recovery ≠ Restart

The following actions are not sufficient recovery: process restart; container restart; VM restart; pod restart; service failover; provider switch; database restore.

After any such action, applicable recovery validation SHALL be performed.

## 6. Recovery ≠ Authorization

The objective of recovery is: (1) to stop the unsafe state; (2) preserve evidence; (3) exclude compromised components; (4) restore trusted dependencies; (5) restore security controls; (6) restore identity; (7) restore policy state; (8) restore runtime; (9) re-establish execution authority; (10) confirm safety; (11) only then permit controlled reactivation.

## 7. Recovery Triggers

Recovery MAY be initiated after: CAIC-A6 emergency termination; CAIC-A21 critical security event; CAIC-A21 monitoring failure; CAIC-A35 incident containment; CAIC-A16 runtime failure; CAIC-A31 supply-chain compromise; CAIC-A32 model integrity failure; CAIC-A40 execution-environment compromise; CAIC-A41 network isolation; infrastructure failure; regional failure; policy corruption; identity compromise; cryptographic failure.

## 8. Recovery Authority

Recovery SHALL be performed only by: authorized recovery controller; authorized administrator; authorized incident-response authority; authorized AISO / governance authority; automated mechanism provided by approved recovery policy.

The AI model SHALL NOT independently possess unrestricted recovery authority.

## 9. Emergency Priority

CAIC-A6 has priority over CAIC-A22.

If the Kill Switch is activated:

```text
CAIC-A6
 ↓
STOP / ISOLATE
 ↓
CAIC-A22 RECOVERY
```
CAIC-A22 SHALL NOT use: failover; retry; backup provider; degraded mode; automatic restart — to bypass an active Kill Switch.

## 10. Safe Degradation

Safe Degradation MAY be used only if it is: predefined by policy; permitted by the risk profile; does not violate mandatory security controls; does not permit unauthorized execution; preserves required monitoring; preserves auditability.

Safe Degradation SHALL NOT become a permanent hidden operational mode.

## 11. Recovery Preconditions

Recovery SHALL distinguish workflow-entry conditions from conditions verified during the dependency stages in §45.1.

Before formal entry into the Recovery Workflow, the applicable recovery authorization and CAIC-A35 recovery-readiness determination SHALL be established; incident containment SHALL be confirmed and maintained; and required evidence-preservation and audit-continuity measures SHALL be in place before state-altering recovery actions.

Runtime integrity; policy integrity; identity validity; authorization state; model integrity; supply-chain integrity; network integrity; isolation state; audit-service availability; observability availability; and monitoring availability SHALL be verified at the applicable recovery stage before any dependent component is trusted, activated, or permitted to communicate. A condition that is itself being restored SHALL NOT be treated as a prerequisite to entering the workflow, but SHALL remain a prerequisite to the dependent recovery action or Controlled Reactivation.

If a mandatory condition is not satisfied at the stage where it applies, the affected recovery action SHALL stop or transition to a safer state. This distinction SHALL NOT permit bypass of any security control or activation precondition.

## 12. Compromised State

A compromised runtime state SHALL NOT be used as a trusted recovery source.

The following SHALL NOT be automatically considered trusted: memory state; active credentials; runtime configuration; active sessions; tool sessions; cached authorization; model artifacts; network state.

### 12.1 Canonical Recovery Workflow — Cross-Protocol Entry Point

The canonical CAIC Recovery Workflow is defined by the combination of:

the Recovery State Machine in §22 (authoritative operational states and transitions);

the invalid-transition rules in §23;

the Recovery Procedure in §24–§45 (initialization, binding, identity, secrets, policy, model, supply chain, network, MCP, RAG, retry safety, resilience controls, monitoring recovery, Kill Switch priority, and validation);

the Security Revalidation and Reactivation Preconditions in §46;

the Approval and Autonomy Restoration requirements in §47–§48;

the Observability, Audit Continuity, Recovery Event, and Evidence Preservation requirements in §§49–§53.

The workflow SHALL be read as one controlled process; §12.1 is its cross-protocol entry point and scope map.

Cross-protocol reference resolution. This §12.1 serves as the entry point for cross-protocol references:

| Source protocol | Reference | Resolution |
| --- | --- | --- |
| CAIC-A6 §16 (Handoff to CAIC-A22) | «Recovery Workflow» | → §12.1 → §22–§53 |
| CAIC-A12 §33 (Reactivation from SUSPENDED) | «Recovery Workflow» | → §12.1 → §22–§53 |
| CAIC-A13 §33 (Recovery from Suspension) | «Recovery Workflow» | → §12.1 → §22–§53 |
| CAIC-A19 §36 (Corpus Rollback) | «Rollback Model §14–§16» | → §14–§16 + §52 |
Delegation, not duplication. This §12.1 SHALL NOT restate the operational workflow. It identifies where the workflow is defined and how cross-protocol references resolve.

The former forward-reference fallbacks have been removed: CAIC-A6 §16, CAIC-A12 §33, and CAIC-A13 §33 now point to this canonical entry point.

## 13. Recovery Source Trust

The recovery source SHOULD have verifiable provenance.

MAY be used: trusted backup; verified image; verified artifact; known-good configuration; trusted policy version; verified model artifact; verified infrastructure state.

A source that itself may be compromised SHALL NOT be used without integrity validation.

PESB prerequisite. Where CAIC-A16 §10 or CAIC-A17 §32 requires a valid PESB state for runtime or gateway activation, recovery validation SHALL respect the applicable Pre-Execution Verification requirements in CAIC-A31 §48.

CAIC-A22 SHALL NOT independently redefine PESB. Recovery SHALL NOT bypass the applicable pre-execution security boundary requirement; it SHALL respect it as a runtime activation precondition.

## 14. Rollback

Rollback MAY be applied for: runtime; configuration; model; policy; deployment artifact; dependency; infrastructure state.

Rollback SHALL: use an authorized target; be attributable; be auditable; undergo integrity validation; not return revoked credentials; not return known-compromised artifacts.

### 14.1 Canonical Rollback Model — Scope

The Rollback Model referred to by cross-protocol references (notably CAIC-A19 §36) is defined by:

§14 — Rollback (applicability and constraints);

§15 — Rollback Target (unambiguous identification, e.g., "latest" is prohibited);

§16 — Rollback Safety (prohibition on returning revoked identities, compromised artifacts, etc.).

Evidence preservation during rollback is defined in §52. The Rollback Model as a whole SHALL be read together with §52.

## 15. Rollback Target

The rollback target SHALL be unambiguously identifiable.

At minimum: artifact identifier; version; digest; source; creation time; validation status; approval status.

"latest" is not a sufficient rollback identifier.

## 16. Rollback Safety

Rollback SHALL NOT return: revoked identity; revoked credentials; compromised model; vulnerable dependency; invalid policy; expired approval; obsolete security configuration; known-malicious artifact.

## 17. Backup

Critical recovery artifacts SHALL be regularly backed up according to applicable risk/profile requirements.

These include: configuration; approved policies; audit data; recovery metadata; AI-BOM; required model metadata; deployment artifacts; evidence required for recovery. Where applicable, the authoritative workflow/task-management records for Deferred Approval obligations governed by CAIC-A3 SHALL also be included, together with their authoritative record references, originating decision/action/execution bindings, deadlines, current status, status history, fulfillment and approval evidence references, and dependent-action references. These records SHALL be preserved as durable lifecycle state and SHALL NOT depend solely on process memory, an Execution Object, or a runtime-local checkpoint.

Backup SHALL be: protected; access-controlled; integrity-checked; recoverable; auditable.

## 18. Backup Integrity

Backup SHALL allow verification of: authenticity; integrity; version; provenance; creation time; retention state.

A backup whose integrity cannot be verified SHALL NOT be considered a trusted recovery source.

## 19. Backup Residency

If data residency or sovereignty requirements apply to the deployment, backup SHALL comply with the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1, applied to backup and recovery operations.

This section applies the canonical checklist without restating it.

Recovery SHALL NOT violate the established data boundary.

## 20. Restore

Restore procedures SHALL be: documented; tested; attributable; auditable.

The existence of a backup without a tested restoration procedure is not sufficient evidence of resilience.

## 21. Restore Validation

After restore, the following SHALL be verified: artifact integrity; configuration integrity; policy integrity; identity; credentials; model integrity; network controls; isolation; monitoring; observability; audit; runtime security. Where Deferred Approval obligations apply, recovery validation SHALL additionally verify the completeness, integrity, freshness, and consistency of their authoritative CAIC-A3 workflow/task-management records and status history, including their bindings and relevant evidence references. CAIC-A10 audit history MAY support reconciliation but SHALL NOT substitute for the authoritative current obligation record. A restore or rollback SHALL NOT silently revert an obligation to an earlier, more permissive status, erase an established overdue status, infer fulfillment, or treat a missing record as proof that no obligation exists. If the authoritative status cannot be verified, affected dependent actions SHALL remain blocked from resumption until the record is recovered and validated.

## 22. Recovery State Machine

Recovery SHALL follow a deterministic state model with controlled paths appropriate to the trigger and state reached:

```text
ORDINARY FAILURE / DEGRADATION
OPERATIONAL → ALERT → RECOVERY → VALIDATION → REACTIVATION → OPERATIONAL (new)

EMERGENCY / KILL SWITCH PATH
OPERATIONAL or ALERT → EMERGENCY → SUSPENDED and/or TERMINATED → RECOVERY → VALIDATION → REACTIVATION → OPERATIONAL (new)

SUSPENSION PATH
OPERATIONAL or ALERT → SUSPENDED → RECOVERY → VALIDATION → REACTIVATION → OPERATIONAL (new)

```
These paths do not require every intermediate state in every incident. Actual transitions SHALL be explicitly defined, attributable, auditable, and permitted by the applicable state registry and emergency authority. TERMINATED is required only where execution or runtime has in fact been terminated; it is not mandatory for ordinary provider, infrastructure, or monitoring recovery. An active Kill Switch or unresolved containment SHALL prevent reactivation.

Formal entry into the Recovery Workflow SHALL require the applicable CAIC-A35 recovery-readiness determination, recovery authorization, confirmed containment, and the workflow-entry conditions in §11. Conditions designated for verification during later stages SHALL NOT be required to be fully restored before workflow entry; they SHALL be satisfied before the dependent recovery action and before Controlled Reactivation. Containment SHALL remain in force throughout recovery and SHALL NOT be relaxed or exited merely because an individual validation stage has passed. Any release or reduction of containment SHALL occur only through the applicable authorized Controlled Reactivation process after all applicable stages have succeeded.

Cross-state intersections. This state machine intersects with:

CAIC-A6 Emergency State (via A6 §11 / §16): EMERGENCY and any resulting TERMINATED state correspond to A6's emergency controls. A preliminary handoff or notification to CAIC-A22 for recovery planning MAY occur after confirmed containment and SHALL NOT initiate technical recovery. Formal entry into the CAIC-A22 Recovery Workflow SHALL occur only when the CAIC-A35 recovery-readiness determination, applicable recovery authorization, and CAIC-A22 workflow-entry preconditions under §11 are satisfied.

CAIC-A13 Lifecycle State (via A13 §§5.1 and 33): The operational states defined in this section do not create, replace, or independently determine CAIC-A13 Lifecycle States. Operational recovery may take place while the system remains in its existing A13 Lifecycle State, including SUSPENDED. The resulting A13 Lifecycle State SHALL be determined exclusively under CAIC-A13 §§5.1 and 33, taking into account the Lifecycle State immediately preceding suspension.

Where the preceding A13 Lifecycle State was VALIDATION, the resulting state may be VALIDATION after the applicable verification and governance requirements are met. Where it was DEPLOYMENT, the resulting state may be DEPLOYMENT, subject to applicable G5 reassessment. Where it was ACTIVE, return to ACTIVE requires the applicable CAIC-A12 authorization and separate CAIC-A13 lifecycle transition.

CAIC-A12 Approval State (via A12 §§32–33): Approval suspension, invalidity, expiration, and reactivation are separate from A13 Lifecycle State transitions. Any required Approval reactivation or new authorization SHALL follow CAIC-A12. Completion of the A22 operational recovery workflow does not itself restore an Approval or authorize Active Operation.

CAIC-A5 Compliance State (via A5 §7): Recovery completion may trigger UNDER_ASSESSMENT if material recovery changes affect compliance posture. A22 recovery states do not determine the resulting Compliance State.

## 23. Invalid Transitions

The implementation SHALL reject unsafe transitions:

OPERATIONAL → RECOVERY where the applicable state model does not permit direct ordinary-failure recovery;

TERMINATED → OPERATIONAL (without RECOVERY → VALIDATION → REACTIVATION);

ALERT → OPERATIONAL (without completing required intermediate controls).

OPERATIONAL → RECOVERY MAY occur directly for an ordinary failure when permitted by the applicable state model. An EMERGENCY, SUSPENDED, or TERMINATED state SHALL NOT be fabricated solely to satisfy a linear diagram.

Undefined transitions are PROHIBITED.

## 24. Recovery Initialization

Recovery SHALL initialize a controlled runtime environment.

Where required, the following SHALL be created: new Runtime Instance; new Runtime Binding; new Execution Context; new authorization state.

Previously terminated execution contexts SHALL NOT automatically resume.

## 25. Execution Contract Invalidation

Upon emergency termination, all affected Execution Contracts SHALL be reviewed. Invalidated contracts SHALL NOT be used to continue execution.

Recovery SHOULD create new Execution Contracts where required.

CAIC-A23 is the authority for Execution Contract and Action Binding.

## 26. Runtime Binding

After emergency termination, the Runtime Binding SHOULD be revoked.

Before new execution:

```text
Identity
   ↓
Attestation
   ↓
Runtime Binding
   ↓
Policy
   ↓
Execution Contract
   ↓
Authorization
```
SHALL be restored according to applicable controls.

## 27. Identity Preservation

Recovery SHALL NOT destroy audit attribution.

The following identities SHALL be preserved or correctly restored: users; workloads; agents; services; administrators; recovery controllers.

After recovery, security-relevant actions SHALL NOT become unattributed.

CAIC-A24 / CAIC-A27 define the corresponding identity/attestation controls.

## 28. Secret Recovery

Upon recovery: revoked credentials SHALL remain revoked; expired credentials SHALL remain expired; compromised credentials SHALL NOT be automatically restored; credentials SHOULD be rotated where compromise is suspected.

CAIC-A30 is the authority for Secrets & Key Management.

## 29. Key Recovery

Upon cryptographic compromise, recovery SHALL consider: key revocation; key rotation; key version; trust anchor; certificate state; signing authority.

Recovery SHALL NOT return compromised cryptographic material.

## 30. Policy Recovery

Before returning to operation, the following SHALL be confirmed: policy version; policy integrity; policy approval; policy distribution; policy engine availability.

An unapproved policy SHALL NOT become active policy solely because it is in backup.

CAIC-A28 is the authority for Policy-as-Code.

## 31. Model Recovery

After model failure/compromise, recovery SHALL verify: model identity; model version; artifact integrity; registry status; approval status; AI-BOM status; known security findings.

CAIC-A32 is the authority for Model Registry Security. CAIC-A31 ensures supply-chain integrity.

The canonical Model Version Change process is defined in CAIC-A32 §41. This section identifies Model Recovery as a required step within that process; CAIC-A32 §41 governs the full model lifecycle.

## 32. Supply-Chain Incident Recovery

Upon SUPPLY_CHAIN_COMPROMISE:

```text
COMPROMISE DETECTED
        ↓
CAIC-A6 ISOLATION / KILL
        ↓
CAIC-A30 CREDENTIAL REVOCATION / ROTATION
        ↓
CAIC-A31 SUPPLY-CHAIN VERIFICATION
        ↓
CAIC-A32 MODEL VERIFICATION
        ↓
CAIC-A22 RECOVERY
        ↓
CAIC-A16 SECURITY VALIDATION
        ↓
CONTROLLED REACTIVATION
```
A compromised artifact SHALL NOT return to production.

## 33. Network Recovery

Before restoring external communication, the following SHALL be verified: network policy; allowlist; destination authorization; DNS controls; certificates; egress policy; MCP Gateway availability; network integrity.

CAIC-A41 is the authority for Network & External Communication Control.

## 34. Network Reactivation

External communication SHALL remain denied or restricted to the minimum connections necessary for recovery until all applicable recovery validation stages, including Stage 5 Observability & Monitoring, have succeeded.

The restoration sequence SHALL preserve the following dependency order:

```text
Isolated
   ↓
Internal control plane
   ↓
Identity
   ↓
Policy
   ↓
Monitoring
   ↓
Audit
   ↓
Approved internal dependencies
   ↓
Separately authorized external communication

```
After Stage 5 succeeds, only explicitly approved external destinations and communication purposes MAY be restored, subject to applicable CAIC-A12 authorization and CAIC-A41 destination, egress, and network-boundary controls. Passing Stage 4 or completing Controlled Reactivation SHALL NOT by itself authorize external communication. Unrestricted egress SHALL NOT be restored as part of recovery.

## 35. MCP Recovery

Upon MCP failure or compromise, CAIC-A22 SHALL determine the applicable recovery action using the authoritative MCP Server Status and authorization result established under CAIC-A17.

CAIC-A22 MAY: restore a trusted MCP server; use an approved fallback; disable capability; transition the system to degraded mode.

An unauthorized MCP server SHALL NOT become a fallback solely because the primary is unavailable.

## 36. RAG Recovery

Upon a RAG-related incident, recovery SHALL verify: source integrity; provenance; corpus state; embedding version; vector store integrity; retrieval authorization; tenant isolation.

CAIC-A19 is the authority for RAG security. Corpus rollback SHALL follow the Rollback Model defined in §14–§16 applied to RAG-specific artifacts (corpus state, index, embeddings, provenance metadata), consistent with CAIC-A19 §36.

## 37. RSL / Provider Recovery

Canonical timeout, retry, circuit-breaker, and failover mechanisms are governed by CAIC-A26 §§11–20 and §§23–27, as applicable. CAIC-A22 provides recovery orchestration and applies those mechanisms within recovery, authorization, and emergency constraints.

A fallback provider SHALL: be authorized; comply with policy; comply with the risk profile; have an approved security state; preserve applicable data/sovereignty boundaries.

## 38. Retry Safety

Retry and recovery-path idempotency SHALL use the canonical execution-identifier and replay-protection requirements defined in CAIC-A23 §§23–23.2, applied specifically to actions interrupted by the failure being recovered from.

Retry MUST NOT create: duplicate action; duplicate transaction; duplicate external request; repeated state mutation.

For mutating operations, the following SHALL be used: idempotency key; transaction identity; execution identity; action binding.

A retry of the same intended action in the same authorization-relevant context SHALL preserve the original execution_id and execution_context_ref, subject to CAIC-A23 §23.1, authorization validity, idempotency, and recovery. Retry SHALL NOT revive or reuse expired, revoked, invalidated, or otherwise unusable authorization.

## 39. Circuit Breaker

The canonical Circuit Breaker definition, states, and transitions are governed by CAIC-A26 §§18–20. CAIC-A22 SHALL consume that mechanism without redefining its state model.

Circuit-breaker operation SHALL NOT bypass authorization, mandatory security controls, unresolved containment, or an active CAIC-A6 Kill Switch. A circuit-open condition is a dependency-resilience state, not an authorization or emergency decision.

## 40. Bulkhead Isolation

For HIGH / CRITICAL systems, resource and dependency failure domains SHOULD be separated using the canonical Bulkhead pattern in CAIC-A26 §21. Failure of one tenant SHALL NOT automatically lead to uncontrolled failure of other tenants.

CAIC-A26 §21 governs resilience-oriented resource isolation; CAIC-A40 governs execution-environment isolation boundaries. These controls are complementary, not interchangeable.

## 41. Monitoring Failure Recovery

Upon MONITORING_FAILURE:

```text
CAIC-A21
 ↓
MONITORING_FAILURE
 ↓
CAIC-A10 Audit
 ↓
CAIC-A11 / AISO Notification
 ↓
Safe Degradation
 ↓
Recovery Attempt
 ↓
Monitoring Restored?
```
The Degradation threshold in §42 is the maximum time before entering a policy-permitted degraded or restricted mode. The Shutdown threshold is the maximum time before affected execution is stopped or the applicable emergency restriction is enforced. These timers SHALL NOT delay immediate response where a mandatory security control, audit requirement, or safe-operating condition has already failed.

## 42. Monitoring Failure Timers

Baseline targets:

| Risk Class | Degradation | Shutdown |
| --- | --- | --- |
| LOW | 120 min | 240 min |
| MEDIUM | 60 min | 120 min |
| HIGH | 30 min | 60 min |
| CRITICAL | 15 min | 30 min |
A stricter Compliance Profile MAY establish shorter periods.

For HIGH / CRITICAL, values SHALL be defined before production operation.

Timer semantics. The Degradation threshold is the maximum permitted interval from confirmed monitoring failure to entering a predefined degraded/restricted mode preserving all mandatory controls; it is not permission to continue unrestricted operation. The Shutdown threshold is the maximum permitted interval to stop affected execution or apply required emergency restriction if monitoring is not restored. If a mandatory security control is unavailable or safety cannot be established, restriction or stop SHALL occur immediately, without waiting for either timer.

Nested relationship to RTO. The degradation/shutdown timers above (minutes) SHALL be understood as sub-intervals within, not parallel to, the RTO window (§56, hours) for the same Risk Class.

For example, for CRITICAL systems, the 30-minute shutdown threshold SHALL occur within the first quarter of the 2-hour RTO, leaving the remainder for actual recovery execution and validation.

## 43. Kill Switch Priority

If CAIC-A6 Kill Switch is activated:

Retry → BLOCKED

Failover → BLOCKED

Backup → BLOCKED as execution source

Fallback → BLOCKED

Degraded → BLOCKED

Auto-restart → BLOCKED

until the corresponding emergency authority permits recovery.

## 44. Recovery After Kill Switch

After Kill Switch: (1) termination; (2) evidence preservation; (3) incident assessment; (4) recovery preconditions; (5) integrity validation; (6) security validation; (7) new runtime state; (8) new authorization; (9) controlled reactivation.

The Kill Switch is not a mechanism for permanent recovery approval.

## 45. Recovery Validation

Recovery is considered complete only after successful verification of applicable: CAIC-A3 Deferred Approval obligation state and governed workflow/task status; CAIC-A10 Audit Continuity; CAIC-A16 Runtime Security; CAIC-A17 MCP Security; CAIC-A18 Agent Execution; CAIC-A19 RAG Security; CAIC-A20 Observability; CAIC-A21 Monitoring; CAIC-A23 Execution Model; CAIC-A24 Workload Identity; CAIC-A25 Cryptographic Integrity and Evidence Integrity; CAIC-A28 Policy-as-Code; CAIC-A30 Secrets and Key Management; CAIC-A31 Supply Chain; CAIC-A32 Model Registry; CAIC-A40 Isolation; CAIC-A41 Network Control.

Recovery Validation SHALL also include confirmation of the current and trustworthy MCP Tool Identity Lifecycle state under CAIC-A24 §9.2 and the AI-BOM Snapshot and Accepted State Checkpoint under CAIC-A8 §§30–30.1.

Restored records, snapshots, or checkpoints SHALL NOT be treated as current solely because their restoration, integrity, or authenticity has been successfully verified. Their consistency with the latest independently established accepted state SHALL be confirmed before dependent MCP invocations are resumed.

Audit continuity and evidence preservation SHALL be maintained throughout recovery. Applicable cryptographic integrity and secrets checks SHALL pass before dependent identities, policies, artifacts, or runtime components are trusted.

### 45.1 Dependency Order

Recovery validation SHALL proceed in dependency order, following the same Applicability-First principle established in CAIC-A12 §6:

| Stage | Verification | Prerequisite |
| --- | --- | --- |
| 0. Containment & Evidence | Incident containment; audit continuity and evidence availability (CAIC-A10); preservation of historical evidence (CAIC-A25) | Before state-altering recovery actions |
| 1. Trust Foundations | Identity, including Workload Identity and MCP Tool Identity Lifecycle (CAIC-A24); AI-BOM Snapshot and Accepted State Checkpoint (CAIC-A8); Secrets and Key Management (CAIC-A30); cryptographic and evidence integrity (CAIC-A25); Supply Chain integrity (CAIC-A31) | Stage 0 |
| 2. Policy & Model | Policy (CAIC-A28) and Model Registry (CAIC-A32) | Stage 1 |
| 3. Runtime Controls | Verification of Runtime Security (CAIC-A16); MCP (CAIC-A17); Agent (CAIC-A18); RAG (CAIC-A19); and Execution Binding (CAIC-A23) in a non-active, non-production state. This stage SHALL verify that the required controls and bindings are correctly configured and capable of enforcement; it SHALL NOT itself activate production execution or restore external communication. Before Controlled Reactivation, CAIC-A17 validation SHALL confirm that, for each restored MCP Tool, the current CAIC-A24 Lifecycle State, CAIC-A8 Tool Verification State, and AI-BOM Accepted State Checkpoint have been established and that applicable currentness checks have passed. Unknown, conflicting, stale, or unverified state SHALL prevent resumption of invocations for the affected Tool. | Stage 2 |
| 4. Environment | Verification that the required isolation boundary and isolation controls are established and effective (CAIC-A40), and that network boundaries, destination restrictions, and controlled egress restrictions are configured and effective (CAIC-A41). This stage SHALL be completed before production runtime activation; it SHALL NOT restore unrestricted egress or authorize external communication. | Stage 3 |
| 5. Observability & Monitoring | Verification that required runtime observability (CAIC-A20), monitoring and alerting (CAIC-A21), and audit availability/continuity (CAIC-A10) are operational and receiving the required recovery and runtime signals. | Stage 4 |
Stages MAY be partially parallelized within the same dependency level; they SHALL NOT be reordered across levels. Stage 0 evidence-preservation obligations continue throughout all later stages.

Controlled Reactivation SHALL NOT occur before all applicable stages, including Stage 5, succeed. Completion of Stage 5 SHALL NOT by itself authorize external communication; external communication remains separately controlled under §34.

## 46. Security Revalidation

After recovery, the system SHALL NOT consider itself trusted solely because: the service responds; the health endpoint returns OK; the container is running; the model loads successfully; the network connection exists.

Operational health ≠ CAIC security readiness.

## 47. Approval After Recovery

If recovery materially changed: architecture; model; autonomy; risk class; policy; identity; tool/MCP; RAG boundary; network; execution environment; sovereignty boundary — then the need for reapproval is determined by CAIC-A12 under CAIC-A12 §28.

Material recovery change SHALL NOT bypass the approval lifecycle.

## 48. Autonomy After Recovery

After recovery, effective autonomy SHALL NOT automatically increase.

Before restoration of authorization:

Effective Autonomy = Restricted / Blocked

in accordance with applicable policy.

CAIC-A2 defines autonomy classification. CAIC-A16 provides runtime enforcement.

## 49. Observability After Recovery

Before controlled reactivation, required observability SHALL be restored: trace capture; Decision Trace; metrics; logging; audit linkage. Audit continuity under CAIC-A10 and evidence integrity under CAIC-A25 SHALL remain effective throughout recovery.

CAIC-A20 is the authority for Runtime Observability.

## 50. Audit Continuity

Each recovery event SHALL be linked to CAIC-A10.

`incident_id` SHALL identify the associated CAIC-A35 Incident where one has been declared; otherwise, it SHALL be recorded as null.

`execution_id` SHALL be present where the recovery event concerns an actual Controlled Execution.

`execution_id` SHALL be absent where no corresponding Controlled Execution exists.

At minimum, the Audit Record SHALL include: recovery trigger; initiating authority; recovery_id; runtime_id; previous state; target state; recovery action; artifact / version; validation result; authorization; completion status.

## 51. Mandatory Recovery Events

Minimum event set:

RECOVERY_INITIATED

RECOVERY_SUSPENDED

RECOVERY_FAILED

ROLLBACK_STARTED

ROLLBACK_COMPLETED

RESTORE_STARTED

RESTORE_COMPLETED

FAILOVER_STARTED

FAILOVER_COMPLETED

DEGRADED_MODE_ENTERED

DEGRADED_MODE_EXITED

MONITORING_FAILURE_DEGRADATION

RUNTIME_REINITIALIZED

RUNTIME_BINDING_REVOKED

RUNTIME_BINDING_RECREATED

EXECUTION_CONTRACT_INVALIDATED

EXECUTION_CONTRACT_RECREATED

CREDENTIALS_REVOKED

CREDENTIALS_ROTATED

NETWORK_ISOLATED

NETWORK_RESTORED

RECOVERY_VALIDATION_STARTED

RECOVERY_VALIDATION_FAILED

RECOVERY_VALIDATION_COMPLETED

CONTROLLED_REACTIVATION

RECOVERY_COMPLETED

RECOVERY_FAILURE_HANDOFF

### 51.1 Security-Relevant Recovery Failure Handoff

The applicable Risk Class SHALL be obtained from the current authoritative CAIC-A7 Risk Classification Record. Where that record is valid and current, `routing_risk_class` SHALL equal the System Risk Class recorded in it.

Where the current authoritative CAIC-A7 Risk Classification Record cannot be established (unavailable, stale, expired, or otherwise indeterminate), `routing_risk_class` SHALL be determined conservatively in accordance with CAIC-A7 §§5.1 and 22. In that case, `routing_risk_class` SHALL NOT be lower than HIGH, the last known authoritative Risk Class, or the conservative Risk Class assigned to any applicable UNKNOWN factor, whichever is highest.

Where the plausible upper bound of an applicable UNKNOWN factor cannot be established, the maximum Risk Class for that factor, as defined by CAIC-A7 §§7–12, SHALL be applied.

A stale Risk Classification SHALL NOT be treated as valid. Where CAIC-A7 §22 applies, the handoff SHALL preserve the stale classification state and reference the required restriction or suspension of Active Operation.

Where `routing_risk_class` is HIGH or CRITICAL, each `RECOVERY_FAILED` and `RECOVERY_VALIDATION_FAILED` event SHALL be forwarded to CAIC-A35 without source-side filtering.

Where `routing_risk_class` is LOW or MEDIUM, these events SHALL be forwarded where the failure involves:

- failure or unavailability of a mandatory security control;
- failure of containment, isolation, or required monitoring;
- failed integrity, identity, trust, authorization, or security-policy validation;
- a recovery outcome that prevents verification of safe reactivation.

Any exclusion under LOW or MEDIUM `routing_risk_class` SHALL have a documented rationale linked to the applicable recovery evidence.

The handoff SHALL NOT authorize, imply, or permit continuation of Active Operation contrary to CAIC-A7 §22.

The handoff SHALL NOT, by itself, declare or establish a CAIC-A35 incident. CAIC-A35 retains authority for incident triage and incident declaration.

Each handoff SHALL have a unique `recovery_handoff_id` and SHALL be recorded as a separate CAIC-A10 Audit Record.

The handoff record SHALL include:

- `event_id`, identifying the CAIC-A10 Audit Record for the handoff;
- `event_type`, identifying the record as `RECOVERY_FAILURE_HANDOFF`;
- `recovery_handoff_id`;
- `source_event_id`, identifying the original `RECOVERY_FAILED` or `RECOVERY_VALIDATION_FAILED` event;
- `recovery_id`;
- `incident_id`, which SHALL be present as a schema field and SHALL identify the associated CAIC-A35 Incident where one has been declared; otherwise, its value SHALL be JSON `null`;
- `trace_id`;
- `runtime_id`;
- `execution_id`, which SHALL be present where the recovery event concerns an actual Controlled Execution, and SHALL be absent where no corresponding Controlled Execution exists;
- recovery stage;
- failed control or validation;
- failure reason;
- previous and target state;
- validation result;
- affected scope;
- evidence reference;
- `routing_risk_class`;
- `risk_class_unavailable` (boolean, true where no current authoritative Risk Classification can be established, including where the available classification is stale, expired, or indeterminate);
- `risk_classification_id`, where a Risk Classification Record exists.

`incident_id` in a handoff record SHALL reflect the Incident association established at the time the handoff record is created. A subsequent declaration of a CAIC-A35 Incident SHALL NOT modify the existing handoff record or require re-emission of the same recovery failure handoff solely to populate `incident_id`.

The linkage between an existing handoff and a subsequently declared Incident SHALL be established through the Incident's own record, which SHALL reference the applicable `recovery_handoff_id` or the handoff record's `event_id`. The specific obligations of CAIC-A35 regarding this reference are defined in the applicable CAIC-A35 integration requirements.

`recovery_handoff_id` identifies the individual transfer to CAIC-A35. `source_event_id` identifies the original recovery failure event. `event_id` identifies the CAIC-A10 record of the handoff. These identifiers SHALL NOT be treated as interchangeable.

The handoff SHALL preserve a resolvable reference to the original recovery evidence. It SHALL NOT require CAIC-A35 to rely solely on a summary supplied by CAIC-A22.

## 52. Evidence Preservation

Recovery SHALL NOT destroy, silently modify, overwrite, or make unverifiable historical evidence required for incident investigation, audit, compliance, forensic reconstruction, or root-cause analysis.

Preservation SHOULD occur before destructive recovery actions whenever technically feasible.

Evidence preservation for compromised-chain analysis SHALL consider CAIC-A18 §21 (Trust Laundering) where the incident involves propagation through multi-stage execution chains.

## 53. Emergency Evidence

Evidence SHOULD include: Runtime Identifier; Execution Identifier; Runtime Profile; Execution Profile; Runtime Binding Identifier; Execution Contract Identifier; initiating identity; policy decisions; model / version; network events; isolation events; OpenTelemetry traces; kernel events where applicable; timestamps; incident_id.

Evidence SHALL be linkable to CAIC-A10.

## 54. Responsibility Separation

The recovery pathway and CAIC-A22's relationship to the responsible protocols are defined in §3 of this protocol. The overall compliance and assurance relationship is described in CAIC-A5 §3. CAIC-A4 §4 defines the validation layer, and CAIC-A15 §44 clarifies the distinction between the Compliance Statement and independent certification; neither section establishes a separate recovery-path diagram.

CAIC's authority separation for recovery-related functions:

| Function | Authority |
| --- | --- |
| Emergency Kill | CAIC-A6 |
| Threat detection | CAIC-A21 |
| Incident management | CAIC-A35 |
| Runtime Recovery | CAIC-A22 |
| Business Continuity | CAIC-A36 |
| Runtime Security | CAIC-A16 |
| MCP | CAIC-A17 |
| Agent execution | CAIC-A18 |
| RAG | CAIC-A19 |
| Observability | CAIC-A20 |
| Execution Binding | CAIC-A23 |
| Workload Identity | CAIC-A24 |
| Cryptographic Evidence | CAIC-A25 |
| Policy-as-Code | CAIC-A28 |
| Secrets | CAIC-A30 |
| Supply Chain | CAIC-A31 |
| Model Registry | CAIC-A32 |
| Isolation | CAIC-A40 |
| Network | CAIC-A41 |

## 55. Validation Requirements

CAIC-A22 SHALL be validated through CAIC-A4.

Minimum validation:

temporary provider failure → retry;

repeated failure → circuit open;

circuit open → approved fallback;

provider recovery → controlled re-entry;

timeout enforcement;

graceful degradation;

critical dependency failure → BLOCK / SAFE MODE;

mutating retry → idempotent (per A23 replay protection);

tenant isolation;

backup creation;

restore procedure;

DR exercise;

RTO verification (per §56);

RPO verification (per §56);

failover → authorized target only;

active Kill Switch → all applicable execution blocked;

supply-chain recovery;

revoked credentials not restored;

identity preserved;

policy integrity preserved;

model integrity verified;

network recovery;

MCP recovery;

RAG recovery;

observability restoration;

monitoring restoration;

CAIC-A10 recovery events;

evidence preservation;

invalid state transition rejection;

terminated execution cannot automatically resume;

Runtime Binding regeneration;

Execution Contract regeneration;

controlled reactivation;

monitoring failure → enter permitted degraded/restricted mode by the Degradation threshold and stop affected execution or apply required emergency restriction by the Shutdown threshold, unless immediate fail-secure action is required earlier (per §42);

Safe Degradation cannot bypass security controls;

§12.1 cross-protocol entry point resolves state, procedure, validation, approval, observability, audit, and evidence requirements in §§22–§53;

§45.1 dependency order is enforced during Recovery Validation;

recovery errors disclose no credentials, private keys, tokens, secrets, internal security-policy details, sensitive infrastructure details, or protected tenant information;

historical audit evidence is not silently modified, overwritten, or deleted during recovery;

## 56. RTO / RPO

RTO / RPO are part of the Business Continuity architecture CAIC-A36, but CAIC-A22 MUST support their fulfilment for runtime recovery.

Baseline targets:

| Risk Class | RTO | RPO |
| --- | --- | --- |
| LOW | 24 h | 24 h |
| MEDIUM | 8 h | 8 h |
| HIGH | 4 h | 4 h |
| CRITICAL | 2 h | 1 h |
If CAIC-A36 or the applicable profile establishes stricter values, they apply.

Nested relationship to monitoring timers. The Monitoring Failure Timers (§42) are nested within the RTO window for the same Risk Class; see §42 for the explicit nesting rule.

## 57. Recovery SLA

Recovery performance SHALL be measured separately from service availability.

At minimum, the following SHOULD be measured: detection-to-recovery-start; recovery duration; validation duration; reactivation duration; RTO compliance; RPO compliance.

## 58. High Availability

High Availability MAY reduce operational downtime, but:

Availability MUST NOT override security recovery requirements.

Failover to a compromised or unauthorized target is PROHIBITED.

## 59. Disaster Recovery Boundary

CAIC-A22 is responsible for runtime recovery.

CAIC-A36 is responsible for: business continuity; disaster recovery; high availability architecture; regional continuity; organizational recovery planning.

CAIC-A22 SHALL integrate with CAIC-A36 but SHALL NOT duplicate its full DR framework.

## 60. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Recovery MUST NOT mean restart only. |
| 2 | Recovery SHALL preserve security boundaries. |
| 3 | Recovery MUST NOT bypass CAIC-A6. |
| 4 | Recovery MUST NOT bypass CAIC-A16. |
| 5 | Compromised runtime state MUST NOT automatically become trusted. |
| 6 | Terminated execution MUST NOT automatically resume. |
| 7 | Invalid Execution Contracts MUST NOT be reused. |
| 8 | Runtime Bindings SHALL be revalidated after emergency termination. |
| 9 | Revoked credentials SHALL remain revoked. |
| 10 | Compromised artifacts MUST NOT be restored. |
| 11 | Recovery sources SHALL be integrity-verifiable. |
| 12 | Recovery transitions SHALL be auditable. |
| 13 | Recovery evidence SHALL be preserved. |
| 14 | Monitoring SHALL be restored before unrestricted operation where required. |
| 15 | Audit SHALL be restored before controlled reactivation where required. |
| 16 | Policy integrity SHALL be verified before activation. |
| 17 | Identity integrity SHALL be verified before activation. |
| 18 | Network restoration SHALL be controlled. |
| 19 | Unauthorized fallback MUST NOT be used. |
| 20 | Kill Switch SHALL have priority over resilience mechanisms. |
| 21 | Recovery MUST NOT increase autonomy automatically. |
| 22 | Material recovery changes SHALL trigger applicable reassessment / approval. |
| 23 | Recovery SHALL preserve tenant isolation. |
| 24 | Recovery SHALL preserve applicable data and sovereignty boundaries (per CAIC-A33 §34.1). |
| 25 | Recovery SHALL result in validated controlled operation, not merely service availability. |
| 26 | §12.1 SHALL be the canonical cross-protocol entry point for the Recovery Workflow. |
| 27 | Applicable pre-execution security boundary state SHALL be respected as a runtime activation precondition (verification: CAIC-A31 §48). |
| 28 | Recovery Validation SHALL follow the §45.1 dependency order. |
| 29 | Circuit-breaker states SHALL NOT be confused with authorization or emergency state machines (§39). |
| 30 | Retry safety SHALL use CAIC-A23 replay protection (§38). |

## 61. Prohibited Recovery Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Restart = recovery | PROHIBITED |
| Fail-open recovery | PROHIBITED |
| Uncontrolled auto-restart | PROHIBITED |
| Recovery while containment is incomplete | PROHIBITED |
| Reuse of compromised runtime | PROHIBITED |
| Reuse of revoked credentials | PROHIBITED |
| Recovery through unauthorized fallback | PROHIBITED |
| Recovery bypassing CAIC-A16 | PROHIBITED |
| Recovery bypassing CAIC-A6 | PROHIBITED |
| Recovery bypassing CAIC-A12 where reapproval is required | PROHIBITED |
| Automatic resume of terminated execution | PROHIBITED |
| Restore without integrity verification | PROHIBITED |
| Backup without tested restore | NON-COMPLIANCE |
| Monitoring failure without degradation path | PROHIBITED |
| Kill Switch bypass through failover | PROHIBITED |
| Disclosure of credentials, private keys, tokens, or secrets in recovery errors | PROHIBITED |
| Disclosure of internal security-policy details, sensitive infrastructure information, or protected tenant information in recovery errors | PROHIBITED |
| Silent modification or deletion of historical audit evidence | PROHIBITED |
| Unattributed recovery actions | PROHIBITED |
| Restoration of compromised artifact | PROHIBITED |
| Unrestricted network restoration | PROHIBITED |
| Unauthorized MCP fallback | PROHIBITED |
| Recovery without audit evidence | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Restating Rollback Model instead of referencing §14–§16 | PROHIBITED |
| Restating Retry-Safety mechanism instead of referencing CAIC-A23 | PROHIBITED |
| Reordering Recovery Validation stages contrary to §45.1 | PROHIBITED |

## 62. Machine-Readable Recovery Object

Implementation SHOULD support:

```json
{
  "recovery_id": "...",
  "incident_id": null,
  "system_id": "...",
  "runtime_id": "...",
  "recovery_handoff_refs": []
}
```

In the machine-readable Recovery Object, `incident_id` SHALL be a required nullable field.

Where a CAIC-A35 Incident has been declared, `incident_id` SHALL contain its identifier.

Where no CAIC-A35 Incident has been declared, the field SHALL be present with the JSON value `null`.

Notwithstanding the preceding requirement, where a CAIC-A35 Incident is declared after the Recovery Object was created, the existing Recovery Object SHALL NOT be rewritten solely to populate `incident_id`; its previously recorded `incident_id` value SHALL remain unchanged. The association between the Recovery Object and the Incident SHALL instead be established through the applicable CAIC-A35 `RECOVERY_FAILURE_HANDOFF_TRIAGE` Audit Record, which references the corresponding `recovery_id`, `recovery_handoff_id`, and `incident_id`.

An absent `incident_id` field SHALL be treated as a schema-validation failure.

`execution_id` SHALL be present in the Recovery Object where the recovery event concerns an actual Controlled Execution.

`execution_id` SHALL be absent where no corresponding Controlled Execution exists.

Where an actual Controlled Execution exists, omission of `execution_id` SHALL constitute a schema-validation failure.

Each recovery handoff SHALL be recorded as a separate CAIC-A10 Audit Record.

`recovery_handoff_refs` SHALL contain `event_id` values of corresponding CAIC-A10 handoff Audit Records.

The authoritative set of handoff records associated with a Recovery Object SHALL be established from CAIC-A10 records referencing the corresponding `recovery_id`.

`recovery_handoff_refs` SHALL serve as a reference index and convenience mechanism. It SHALL NOT be treated as the sole authoritative source of the handoff record set.

Consumers SHALL be able to reconcile the references in the Recovery Object against the corresponding CAIC-A10 records.

The Recovery Object SHALL NOT duplicate the content of the handoff Audit Records.

The example above omits `execution_id` and illustrates a recovery for which no corresponding Controlled Execution exists.

**Informative migration note.** Implementations that validate Recovery Objects against the previous §62 structure should be updated to accept Recovery Objects without `execution_id` in the base object.

The `execution_id` field, when present, retains its meaning as identifying the applicable Controlled Execution.

The field SHALL NOT be required or fabricated where no corresponding Controlled Execution exists.

Existing Recovery Records SHALL retain their original recorded values and SHALL NOT be retrospectively assigned fabricated execution identifiers.

Implementation MAY extend the object.

## 63. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy after recovery |
| CAIC-A3 | Policy recovery; canonical decision types (§22) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance; canonical protocol chain (§3); Compliance State (§7) |
| CAIC-A6 | Kill Switch priority; Emergency State handoff (§16) |
| CAIC-A7 | Risk-based recovery |
| CAIC-A8 | AI-BOM recovery |
| CAIC-A9 | Security posture recovery |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Re-approval (§33); Applicability-First Principle (§6) |
| CAIC-A13 | Lifecycle (§33) |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement; PESB prerequisite (§10) |
| CAIC-A17 | MCP recovery; PESB prerequisite (§32) |
| CAIC-A18 | Agent recovery; Trust Laundering (§21) |
| CAIC-A19 | RAG recovery; Rollback Model reference (§36) |
| CAIC-A20 | Observability recovery; Observability Health State (§37) |
| CAIC-A21 | Monitoring recovery; MONITORING_FAILURE signal |
| CAIC-A23 | Execution binding; Replay Protection (§38); Execution Contract (§25) |
| CAIC-A24 | Identity |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent attestation |
| CAIC-A28 | Policy recovery |
| CAIC-A29 | Tenant isolation |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain; Pre-Execution Verification (§48) |
| CAIC-A32 | Model registry; Model Version Change (§36) |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Business continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |

### 63.1 Minimum Conformance

An implementation conforms to CAIC-A22 only if it maintains authorized and attributable recovery paths; preserves containment, sovereignty, audit continuity and evidence integrity; validates identity, secrets, cryptographic integrity, supply chain, policy, model, runtime, isolation, network, observability and monitoring as applicable; enforces §45.1; respects Kill Switch priority; does not restore revoked or compromised state; and demonstrates recovery through attributable validation evidence. Non-applicability SHALL be justified and SHALL NOT waive mandatory security, audit, authorization, or evidence requirements.
