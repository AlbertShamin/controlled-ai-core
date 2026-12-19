# CAIC-A26 — AI Resilience, Fault Tolerance & Continuity

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A26 establishes requirements for the resilience of AI systems in the face of: component failures; infrastructure degradation; loss of connectivity; model/provider failure; tool/MCP failure; overload; resource exhaustion; security-related degradation; partial service failure; loss of supporting services; disaster scenarios.

The key principle is:

Availability MUST NOT override Safety, Security, or Authorization.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Safe Degradation | The resilience-specific degradation pattern defined in §30–§32; implementation of CAIC-A6 §10.2 Safe State. |
| Circuit Breaker | The technical availability pattern defined in §18–§20 (technical pattern, not normative state machine). |
| Resilience State | The state machine defined in §10. |
| Retry Safety | The idempotency requirement defined in §15, using the canonical execution identifier from CAIC-A23 §23.1. |
| Dynamic Autonomy Ceiling | The mechanism defined in CAIC-A2 §24 (see §32). |
| Sovereignty Domains Checklist | The canonical checklist defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A26 applies to: AI systems; AI inference services; agents; multi-agent systems; orchestration; model providers; tool services; MCP infrastructure; RAG infrastructure; policy services; identity services; execution infrastructure; storage; observability; network dependencies; external AI services.

Applicability is determined by risk class, autonomy level, and system architecture.

## 3. Architectural Role

CAIC-A26 defines resilience and continuity behavior.

CAIC-A26 does not replace: CAIC-A6 (Emergency Control / Kill Switch); CAIC-A16 (Runtime Security Layer); CAIC-A20 (Runtime Observability); CAIC-A21 (Runtime Behavior Monitoring); CAIC-A22 (Runtime Recovery); CAIC-A23 (Execution Model & Action Binding); CAIC-A24 (AI Workload Identity); CAIC-A25 (Evidence & Cryptographic Integrity).

CAIC-A26 defines how the system maintains acceptable operability during failure, while CAIC-A22 defines recovery after runtime failure or incident.

## 4. Fundamental Principles

An AI system SHALL ensure: controlled failure; bounded degradation; fault isolation; deterministic fail-safe behavior; controlled retry; controlled failover; recovery compatibility; evidence preservation; security continuity.

The system SHALL NOT preserve availability at the expense of violating mandatory controls.

Reference-Not-Restate. Where a mechanism, state machine, or checklist is authoritatively defined in another CAIC protocol (CAIC-A2 §24, CAIC-A6 §10.2, CAIC-A16 §51, CAIC-A22 §56, CAIC-A23 §23.1, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Resilience Objectives

For each production AI system, the following SHALL be defined: critical services; dependencies; failure modes; resilience objectives; recovery objectives; degradation modes; failover conditions; maximum tolerated interruption.

For HIGH/CRITICAL systems, resilience objectives SHALL be formally documented.

## 6. Critical Dependencies

The system owner SHALL identify dependencies whose failure may affect: safety; security; authorization; identity; policy enforcement; execution; audit; monitoring; recovery.

Critical dependencies SHALL NOT remain unknown.

## 7. Dependency Failure Classification

Failure SHALL be classified as at least: LOCAL; PARTIAL; DEPENDENCY; REGIONAL; SYSTEMIC; SECURITY_RELATED; UNKNOWN.

UNKNOWN failure SHALL NOT automatically be considered safe for continued autonomous operation.

## 8. Failure Domains

The architecture SHOULD separate failure domains.

Examples: model; inference; compute; storage; network; identity; policy; tool; MCP; RAG; observability; control plane; execution plane.

Failure of one domain SHALL NOT unnecessarily cause cascading failure of the entire system.

## 9. Fault Isolation

Critical components SHOULD have isolation boundaries.

Fault isolation SHALL prevent propagation of: corrupted state; runaway execution; resource exhaustion; compromised workload; failed dependency — to other controlled workloads.

## 10. Resilience State

The canonical resilience state machine is:

```text
NORMAL
   ↓
DEGRADED
   ↓
FAILOVER
   ↓
RECOVERY
   ↓
RESTORED

Alternative / terminal states (branches from the primary sequence):

RESTRICTED

SUSPENDED

TERMINATED

EMERGENCY
```

A security-related failure may transition the system directly to RESTRICTED, SUSPENDED, or TERMINATED.


Intersections. CAIC-A6 §11 (Emergency State) intersects at EMERGENCY / TERMINATED. CAIC-A22 §22 (Recovery State) intersects at RECOVERY — a resilience-triggered recovery hands off to CAIC-A22 §12.1 / §22.

## 11. Timeout Control

Each external or potentially blocking operation SHALL have an applicable timeout.

Timeout SHALL prevent: indefinite execution; resource starvation; queue exhaustion; uncontrolled agent waiting.

## 12. Timeout Propagation

In distributed execution, timeout SHALL be coordinated between: parent execution; child execution; tool call; network request; asynchronous operation.

A child operation SHALL NOT continue indefinitely after parent execution completes.

## 13. Retry Policy

Retry SHALL be: bounded; policy-controlled; observable; attributable; compatible with authorization.

Unlimited retry is PROHIBITED.

## 14. Retry Budget

Retry SHALL have a budget.

Budget may be limited by: attempts; elapsed time; resource consumption; financial cost; action count.

Exceeding the budget SHALL result in controlled failure or escalation.

## 15. Retry Safety

Retry is permitted only if repetition of the operation does not create an unacceptable external effect.

For non-idempotent actions, the following SHALL be used: idempotency keys; transaction mechanisms; duplicate detection; compensating controls.

Canonical execution identifier. The idempotency mechanism SHALL use the execution-identifier specification defined in CAIC-A23 §23.1 (UUID within tenant scope, bound to execution_id at Action Object creation, not regenerated on retry, checked against duplicate-execution registry).

This section does not independently define execution-identifier structure; CAIC-A23 §23.1 is canonical.

## 16. Retry Authorization

Retry SHALL NOT automatically be considered a new authorization.

If the original authorization has expired or the context has changed, retry SHALL undergo reauthorization.

## 17. Exponential Backoff

For repeated transient failures, backoff or an equivalent mechanism SHOULD be used.

Backoff SHALL NOT violate: execution expiry; safety limits; approval validity; transaction deadlines.

## 18. Circuit Breaker

Critical dependencies SHOULD have a circuit-breaker mechanism.

Circuit breaker SHALL prevent repeated calls to a clearly faulty dependency.

Canonical definition. The Circuit Breaker pattern (CLOSED/OPEN/HALF_OPEN) is defined canonically in this section. CAIC-A22 §39 references this definition rather than independently restating it.

Status. Circuit breaker states are technical pattern states describing dependency-call permission, not execution authorization. They are technical pattern states, not normative state machines. See §20 for the security-aware clarification.

## 19. Circuit Breaker States

```text
CLOSED → OPEN → HALF_OPEN → CLOSED
```
Upon repeated failure, HALF_OPEN SHALL return to OPEN.

## 20. Security-Aware Circuit Breaker

Circuit breaker SHALL consider the security state.

A security-related failure SHALL NOT be treated as an ordinary transient availability failure.

Consistency with CAIC-A22 §39. Circuit-breaker states SHALL NOT be confused with:

- the CAIC-A3 §22 decision types (authorization of AI action);
- the CAIC-A16 §41 / CAIC-A23 §7 Runtime / Execution State Machine (execution lifecycle);
- the CAIC-A6 §11 Emergency State (system-level emergency).

CAIC-A22 §39 (Circuit Breaker in recovery context) consumes this definition; it does not independently redefine the pattern.

## 21. Bulkhead Isolation

For critical systems, resource isolation SHOULD be used between workloads or service classes.

The goal is to prevent: noisy-neighbor effects; cascading failures; resource starvation; uncontrolled agent spawning.

## 22. Resource Exhaustion — Infrastructure-Level

The system SHALL have infrastructure-level limits on the use of: CPU; memory; storage; network; external API calls.

Boundary with CAIC-A18. This section governs infrastructure-level resource limits applicable across all workloads. Agent-specific and session-specific resource budgets (tokens, tool calls, per-agent concurrency, per-agent execution time) are governed by CAIC-A18 §25–§27 (Resource Budget), which operates as a subset constraint within the infrastructure-level limits defined here.

The two levels SHALL be tracked independently; exhaustion at one level does not automatically imply exhaustion at the other.

## 23. Failover Policy

Failover SHALL be predefined by policy.

Policy SHALL define: trigger; target; authorization; health conditions; data state; identity requirements; security requirements; rollback conditions.

## 24. Failover Authorization

Failover SHALL NOT automatically provide new privileges.

The failover target SHALL have an equivalent or stricter security posture.

## 25. Health-Aware Routing

Routing SHOULD consider health state: availability; latency; error rate; security state; policy state; identity state; integrity state.

Healthy ≠ merely reachable.

## 26. Model Failover

Upon transition to another model/provider, the system SHALL verify: model identity; approved version; capability profile; risk classification; policy compatibility; data handling; autonomy compatibility; sovereignty constraints.

Model substitution SHALL NOT silently change authorized capability.

The canonical Model Version Change process is defined in CAIC-A32 §41.

## 27. Provider Failover

Failover to another provider requires verification of: provider authorization; contractual constraints; data boundary; network policy; sovereignty; subprocessor requirements; model equivalence or approved alternative.

## 28. Tool / MCP Failover

A failover tool or MCP service SHALL preserve: authorization scope; tool identity; target binding; security controls; auditability.

Tool replacement SHALL NOT automatically mean permission for a new capability.

## 29. RAG Failover

Upon RAG dependency failure, the system SHALL NOT automatically use: an untrusted fallback corpus; an unknown data source; a stale index; unauthorized tenant data.

A fallback RAG source SHALL comply with CAIC-A19.

## 30. Graceful Degradation

Upon partial failure, the system SHOULD transition to a predefined degraded mode rather than uncontrolled behavior.

Degraded mode SHALL be: explicit; bounded; observable; policy-controlled; reversible.

### 30.1 Safe Degradation State Machine

The canonical Safe Degradation state model is:

```text
NORMAL
  ↓ (partial failure detected)
DEGRADATION_EVALUATION
  ↓
  ├── DEGRADED  (predefined mode active: bounded, observable, reversible)
  │     ↓ (failure resolved)
  │   NORMAL
  └── DEGRADATION_INFEASIBLE  (no safe predefined mode exists)
        ↓
      RESTRICT / SUSPEND  (per CAIC-A16 §39 Fail-Secure)
```

Canonical ownership. CAIC-A26 §30.1 is the canonical Safe Degradation state model. CAIC-A6 §10.2 defines the parent Safe State hierarchy; CAIC-A6 and CAIC-A20 SHALL NOT independently redefine the Safe Degradation state model.

Parent concept. Safe Degradation is an implementation of CAIC-A6 §10.2 Safe State hierarchy. The A6 §10.2 directional rule (transitions only toward increasing restriction) SHALL apply.

## 31. Safe Degradation Priority

This protocol applies the canonical Value-Priority Order defined in CAIC-A1 §13. Resilience-specific application (favoring degradation over unrestricted availability) follows from that order.

Sequential application. Where both value-priority and decision-severity precedence apply, the distinction and sequence defined in CAIC-A16 §51.1 SHALL govern.

CAIC-A23 §46 applies the same canonical order to execution authorization.

## 32. Degraded Autonomy

Upon degradation, autonomy SHOULD be reduced if supporting controls are unavailable.

Autonomy SHALL NOT be increased to compensate for failure of a control component.

Linkage to Dynamic Autonomy Ceiling. Degraded Autonomy is a specific trigger case of CAIC-A2 §24 (Dynamic Autonomy Ceiling). Resilience-related degradation (this section) SHALL be reported to the same ceiling-reduction mechanism defined there, not treated as an independent autonomy-adjustment path.

CAIC-A16 enforces the resulting reduced ceiling per that section.

## 33. Monitoring Degradation

Loss of mandatory monitoring SHALL be visible.

If CAIC-A21 coverage becomes insufficient for the permitted autonomy/risk level, the system SHALL: restrict; suspend; or transition to a predefined safe mode.

Threshold reference. The permissible degradation/shutdown thresholds SHALL follow CAIC-A22 §42 (Monitoring Failure Timers). A26 does not independently define monitoring-failure timers.

Observability Health State. Where monitoring depends on observability, the state transitions SHALL follow CAIC-A20 §37 (Observability Health State Machine).

## 34. Policy Service Degradation

If the central Policy Service is unavailable while an authorized local Policy Engine remains operational, cached policy MAY be used only where all of the following conditions are satisfied:

1. The cached policy was previously approved and its integrity is successfully verified.
2. The policy version remains valid, current within its authorized validity period, and has not been revoked or invalidated.
3. The local Policy Engine remains operational and capable of deterministic policy evaluation and enforcement.
4. The cached policy remains applicable to the current system, identity, execution context, authorization scope, and policy conditions.
5. The applicable deployment profile explicitly permits this mode and defines its maximum validity period.
6. Cached policy use SHALL NOT increase authority, autonomy, privileges, or execution scope.

Cached policy SHALL NOT itself constitute a Runtime Authorization Decision or replace the authorization requirements of CAIC-A16 and CAIC-A17.

If the mandatory Policy Engine or policy enforcement capability itself is unavailable, execution SHALL follow CAIC-A16 §39 Fail-Secure.

The requirements of CAIC-A16 §§39 and 52 SHALL take precedence over any resilience-related allowance under this section.

## 35. Identity Service Degradation

If the Identity Service is unavailable, controlled execution MAY continue only where current identity verification can still be successfully established through an authorized and trusted verification mechanism consistent with CAIC-A16 and applicable identity requirements.

Prior authorization, policy pre-authorization, cached ALLOW, or a previously established identity SHALL NOT independently substitute for required current identity verification.

If current identity verification cannot be established, becomes invalid, or fails, the system SHALL follow CAIC-A16 §39 Fail-Secure.

This requirement applies to all Risk Classes.

The requirements of CAIC-A16 §§39 and 52 SHALL take precedence over any resilience-related allowance under this section.

## 36. Observability Degradation

If CAIC-A20 cannot provide mandatory visibility, the system SHALL determine: the permissible degradation period; affected execution classes; maximum autonomy; required response.

Unlimited operation without mandatory observability is PROHIBITED.

Observability Health State. The degradation states SHALL follow CAIC-A20 §37 (HEALTHY / DEGRADED / PARTIAL / UNAVAILABLE / UNKNOWN). A26 does not independently define observability states.

## 37. Security Failure Priority

A security-related failure SHALL have priority over availability.

A component in a compromised state SHALL NOT be used solely to preserve availability.

## 38. Kill Switch Priority

CAIC-A6 Kill Switch has priority over: retry; failover; autoscaling; agent continuation; queued actions; recovery automation.

Failover MUST NOT bypass Kill Switch state.

## 39. Kill Switch Propagation

Upon an applicable emergency stop, it is necessary to control propagation of the stop condition to: parent executions; child agents; queued actions; asynchronous operations; failover instances.

## 40. Security-Constrained Failover

If failure is related to compromise, the failover target SHALL be confirmed as trusted.

Failover to an environment with an unknown security state is PROHIBITED.

## 41. State Preservation

The authoritative system of record for Deferred Obligation Records SHALL operate within a storage and availability failure domain independent of the runtime execution failure domain. Failure, termination, isolation, or decommissioning of runtime execution components SHALL NOT, by itself, cause loss of, or prevent continued preservation and retrieval of, authoritative Deferred Obligation Records. The required independence MAY be implemented through physical or logical separation, provided that the separation is demonstrable and verifiable. This requirement does not prescribe a particular storage technology or create a separate obligation-management system.

Critical execution state and, where applicable, authoritative Deferred Approval obligation records governed by CAIC-A3 SHALL be preserved such that recovery or failover does not lead to: duplicate action; authorization loss; state corruption; transaction inconsistency; loss or rollback of an obligation or its status history. Obligation continuity SHALL be maintained independently of runtime-process memory and Execution Object lifecycle. Loss, staleness, or uncertainty of an obligation record SHALL NOT be interpreted as absence or fulfillment.

## 42. Checkpointing

For long-running workloads, checkpoints SHOULD be used.

A checkpoint SHALL be linked to: execution; identity; policy; state version; timestamp; integrity information.

## 43. State Integrity

Restored state SHALL undergo integrity validation before resumption of controlled execution.

## 44. Backup

Critical data and configuration SHALL have backups according to the established recovery profile.

Backup SHALL include applicable: policies; configuration; identity metadata; execution state; AI-BOM; model references; audit/evidence references; authoritative CAIC-A3 Deferred Approval obligation records and their status history, bindings, deadlines, and fulfillment/approval evidence references.

## 45. Backup Integrity

Backup SHALL be protected against: unauthorized modification; deletion; corruption; substitution.

For HIGH/CRITICAL systems, an independent or logically separated backup boundary SHOULD be used.

## 46. Restore Validation

Restore SHALL include validation of: integrity; compatibility; identity; policy; configuration; security posture; evidence consistency. Where Deferred Approval obligations apply, validation SHALL verify that authoritative obligation records and their current statuses are complete, current, and consistent with the trusted state and relevant audit/evidence references. Restore or rollback SHALL NOT silently revert an established obligation status, infer fulfillment, or treat a missing record as absence of an obligation. If the authoritative status is missing, stale, conflicting, or unverifiable, affected dependent actions SHALL remain restricted from resumption until reconciled and validated through the CAIC-A22 Recovery Workflow.

Restore ≠ automatic authorization to resume.

## 47. Business / Mission Continuity

For systems where AI is a critical function, a continuity plan SHALL exist.

It SHALL define: critical functions; dependencies; fallback functions; responsible authority; communication path; recovery priorities.

## 48. Manual Fallback

For HIGH/CRITICAL AI functions, a manual or non-AI fallback SHOULD exist if technically and operationally feasible.

Manual fallback SHALL NOT bypass mandatory safety/security requirements.

## 49. Alternate Execution Environment

An alternate environment MAY be used if necessary.

It SHALL have: authorized identity; approved configuration; applicable policies; required security controls; auditability.

## 50. Geographic / Sovereignty Continuity

If geographic failover or backup regions are used, they SHALL comply with the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to resilience and failover operations.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to resilience and failover operations; it does not restate the canonical list independently.

Resilience is not grounds for automatic violation of sovereignty requirements.

## 51. CAIC-A22 Integration

CAIC-A26 defines resilience behavior before and during controlled failover. CAIC-A22 defines the recovery lifecycle after runtime failure.

CAIC-A26 SHALL transmit to CAIC-A22: failure context; last trusted state; execution state; dependency state; failover history; relevant evidence; where applicable, authoritative Deferred Approval obligation record references, last trusted status/version, status-history and replication/consistency information, and any detected gaps or conflicts.

The canonical recovery workflow is CAIC-A22 §12.1 (entry point) / §§22–53 (operational).

## 52. Recovery Authorization

After recovery, execution SHALL undergo necessary: identity verification; policy validation; integrity validation; security validation; authorization checks.

Previous authorization is not considered indefinitely valid.

## 53. Reconciliation

After failover/recovery, the system SHALL perform reconciliation between: primary state; failover state; execution records; transactions; audit evidence; AI-BOM; and, where applicable, authoritative CAIC-A3 Deferred Approval obligation records, status versions/history, and related evidence references.

Conflicts, missing records, stale replicas, and incomplete status histories SHALL be detectable. Where obligation states conflict or cannot be verified, the system SHALL NOT select or infer the more permissive state; affected dependent actions SHALL remain restricted until the authoritative state is recovered and validated through CAIC-A22. CAIC-A10 audit events MAY support reconciliation but do not replace the authoritative current obligation record maintained under CAIC-A3.

## 54. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Availability MUST NOT override Safety or Security. |
| 2 | Resilience mechanisms MUST NOT bypass authorization. |
| 3 | Retry SHALL be bounded. |
| 4 | Retry MUST NOT bypass reauthorization. |
| 5 | Failover MUST NOT increase authority. |
| 6 | Failover target SHALL satisfy applicable security requirements. |
| 7 | Unknown security state MUST NOT be treated as a trusted failover state. |
| 8 | Loss of mandatory controls SHALL produce controlled degradation, restriction, or suspension. |
| 9 | Kill Switch SHALL override resilience automation. |
| 10 | Restored state SHALL be validated before controlled execution resumes. |
| 11 | Recovery MUST NOT automatically restore unrestricted authority. |
| 12 | Sovereignty requirements SHALL remain effective during failover and recovery (per CAIC-A33 §34.1). |
| 13 | Critical execution state SHALL remain attributable and auditable. |
| 14 | Backup existence SHALL NOT be treated as proof of recoverability without restore validation. |
| 15 | Resilience mechanisms SHALL themselves remain subject to CAIC governance and enforcement. |
| 16 | Security-related failure SHALL NOT be treated as ordinary availability failure. |
| 17 | Timeout SHALL prevent indefinite execution. |
| 18 | Circuit breaker SHALL prevent repeated calls to faulty dependencies (technical pattern per §18; not a normative state machine). |
| 19 | Degraded autonomy SHALL NOT increase (§32). |
| 20 | Monitoring loss SHALL trigger degradation (per CAIC-A22 §42). |
| 21 | Value-priority SHALL follow CAIC-A16 §51 / §51.1 (§31). |
| 22 | Retry idempotency SHALL use CAIC-A23 §23.1 execution-identifier spec (§15). |
| 23 | Safe Degradation SHALL follow §30.1 canonical state model. |
| 24 | Infrastructure-level and agent-level resource limits SHALL be tracked independently (§22). |

## 55. Prohibited Resilience Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Unlimited retry | PROHIBITED |
| Fail-open policy enforcement | PROHIBITED |
| Fail-open authentication | PROHIBITED |
| Automatic failover to unknown environment | PROHIBITED |
| Failover that increases privileges | PROHIBITED |
| Fallback to untrusted RAG | PROHIBITED |
| Recovery without state validation | PROHIBITED |
| Recovery without authorization | PROHIBITED |
| Ignoring monitoring loss | PROHIBITED |
| Ignoring identity loss | PROHIBITED |
| Using compromised components for availability | PROHIBITED |
| Bypassing Kill Switch | PROHIBITED |
| Cross-sovereignty failover without authorization | PROHIBITED |
| Treating backup existence as proof of recoverability | PROHIBITED |
| Restoring corrupted state | PROHIBITED |
| Autonomous resilience mechanisms capable of disabling security controls | PROHIBITED |
| Restating value-priority order instead of referencing CAIC-A16 §51 | PROHIBITED |
| Independent Safe Degradation state model diverging from §30.1 | PROHIBITED |
| Independent Circuit Breaker state definition diverging from §18 | PROHIBITED |
| Restating RTO/RPO table instead of referencing CAIC-A22 §56 | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Confusing infrastructure-level and agent-level resource limits | PROHIBITED |

## 56. RTO / RPO

RTO and RPO SHALL be defined for the corresponding critical services.

Canonical source. The RTO/RPO baseline targets are defined canonically in CAIC-A22 §56.

This protocol SHALL NOT independently restate the values; it references that section and SHALL remain synchronized with it.

Business-continuity context (organizational-level continuity planning) is defined in CAIC-A36.

RTO/RPO MUST NOT override: security controls; approval requirements; identity requirements; sovereignty restrictions; evidence integrity.

If achieving RTO requires violation of a mandatory control, the control has priority.

## 57. Resilience Drills

HIGH/CRITICAL systems SHOULD conduct periodic resilience exercises.

Exercises SHOULD include: dependency outage; model/provider outage; control-plane failure; failover; restore; recovery; security-constrained degradation.

Results SHALL be preserved as evidence.

## 58. Validation Requirements

CAIC-A26 SHALL be validated through CAIC-A4.

Minimum validation:

- component failure;
- model failure;
- provider failure;
- network failure;
- policy service failure;
- identity service failure;
- observability failure;
- MCP failure;
- RAG failure;
- storage failure;
- resource exhaustion;
- timeout;
- retry exhaustion;
- circuit breaker activation;
- failover;
- invalid failover target;
- unauthorized privilege during failover;
- stale state restore;
- corrupted backup;
- duplicate transaction after recovery;
- loss, stale replication, rollback, or conflicting status of Deferred Approval obligation records during restart, failover, backup restore, and recovery;
- monitoring loss (per CAIC-A22 §42);
- sovereignty conflict during failover;
- Kill Switch during failover;
- Kill Switch during retry;
- multi-agent cascading failure;
- degraded autonomy;
- policy enforcement loss;
- recovery without reauthorization;
- state reconciliation failure;
- evidence continuity failure;
- Safe Degradation state machine (§30.1) transition integrity;
- Value-priority sequential application (§31 → A16 §51.1);
- Retry idempotency via A23 §23.1 execution identifier (§15);
- RTO/RPO consistency with CAIC-A22 §56.

## 59. Minimum Conformance

CAIC-A26 conformity requires: documented resilience objectives; critical dependency identification; failure-domain analysis; fault isolation; timeout controls; bounded retry; retry budget; circuit breaker where applicable; resource exhaustion controls (§22 infra-level, boundary with A18 agent-level); controlled failover; health-aware routing where applicable; model/provider failover controls; tool/MCP failover controls where applicable; RAG failover controls where applicable; graceful degradation (per §30.1 state machine); safe degradation priority (§31 → A16 §51); monitoring-loss handling (per CAIC-A22 §42); policy-loss handling; identity-loss handling; backup; backup integrity; restore validation; continuity plan for applicable critical systems; CAIC-A22 recovery integration (§12.1); Kill Switch priority; resilience testing; RTO/RPO where applicable (per CAIC-A22 §56); audit/evidence continuity.

## 60. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy degradation; Dynamic Autonomy Ceiling (§24 → §32) |
| CAIC-A3 | Policy; canonical decision types |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Kill Switch priority; Safe State hierarchy (§10.2 → §30.1 parent) |
| CAIC-A7 | Risk-based resilience |
| CAIC-A8 | AI-BOM recovery |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement; §51 / §51.1 value-priority canonical; §39 Fail-Secure |
| CAIC-A17 | MCP failover |
| CAIC-A18 | Agent resilience; §25–§27 Resource Budget boundary (§22) |
| CAIC-A19 | RAG failover |
| CAIC-A20 | Observability; §37 Observability Health State (§33, §36) |
| CAIC-A21 | Monitoring |
| CAIC-A22 | Recovery; §12.1 workflow; §39 Circuit Breaker ref; §56 RTO/RPO canonical; §42 monitoring timers |
| CAIC-A23 | Execution binding; §23.1 execution identifier (§15); §46 value-priority |
| CAIC-A24 | Identity |
| CAIC-A25 | Evidence integrity |
| CAIC-A27 | Agent attestation |
| CAIC-A28 | Policy |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model registry; §41 Model Version Change (§26) |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Business continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
