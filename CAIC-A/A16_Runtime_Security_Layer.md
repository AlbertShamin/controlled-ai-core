# CAIC-A16 — Runtime Security Layer

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory architecture of the Runtime Security Layer (RSL) — the central layer of mandatory technical control over AI execution.
CAIC-A16 ensures: runtime enforcement; application of the CAIC-A3 Policy Framework; application of the CAIC-A2 Autonomy Ceiling; authorization verification; Pre-Inference enforcement; Post-Inference enforcement; protection of the execution path from bypass; enforcement of CAIC-A12 decisions; integration with CAIC-A17/A18/A19; continuous runtime verification; fail-secure behavior; enforcement of CAIC-A6 Kill Switch; verification of integrity prerequisites; verification of runtime configuration consistency; audit decision generation; integration with CAIC-A20/A21; runtime prevention for applicable AI threats; deterministic enforcement independent of AI model/provider.
The key principle is:
RSL is the mandatory runtime boundary between AI capability and externally observable execution.
Any production execution path that allows the AI to perform a controlled action bypassing CAIC-A16 or the corresponding downstream enforcement layer is a violation of CAIC.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Runtime Security Layer (RSL) | The runtime enforcement component defined in this protocol. |
| PESB | Pre-Execution Security Boundary; applicable pre-execution verification is defined in CAIC-A31 §48. |
| Composite Autonomy | The MAX() formula for multi-agent effective autonomy (§17). |
| Enforcement Outcome Vocabulary | The canonical mapping to CAIC-A3 §22 decision types (§26.1). |
| Fail-Secure | The property defined in §39. |
| Runtime Degradation | The controlled reduced-functionality mode defined in §52. |

## 2. Scope

CAIC-A16 applies to AI systems that: generate AI responses; execute tools; invoke APIs; execute code; work with filesystems; work with databases; use MCP; use RAG; perform agent actions; interact with external systems; possess autonomous or semi-autonomous capabilities.
CAIC-A16 applies regardless of deployment model: cloud; SaaS; enterprise; on-premise; private cloud; edge; air-gapped; sovereign infrastructure; local inference; hybrid deployment.
Local or on-premise execution does not exempt the system from runtime governance.

## 3. Architectural Role

CAIC-A16 is the central runtime enforcement layer. It enforces the authority, policy, risk and approval constraints established by CAIC-A2, CAIC-A3, CAIC-A7 and CAIC-A12, applies the AI System Lifecycle State restrictions established by CAIC-A13, and verifies the execution binding established by CAIC-A23.

CAIC-A13 remains the sole owner of AI System Lifecycle State, lifecycle transitions, and authoritative current-state resolution. CAIC-A16 SHALL consume and enforce those requirements without establishing a separate lifecycle state model.

CAIC-A17 (MCP/Tool Security), CAIC-A18 (Agent Execution), CAIC-A19 (RAG Security), CAIC-A40 (Isolation) and CAIC-A41 (Network Control) provide specialized technical controls. CAIC-A16 SHALL invoke and enforce the applicable controls at their respective execution boundaries.

These protocols describe interacting governance, binding and technical enforcement responsibilities; they SHALL NOT be interpreted as a single linear sequence in which each protocol is a separate execution stage.

## 4. Fundamental Principles

1. Single Execution Path — All AI execution must pass through RSL.
2. Zero-Trust Execution — No component is trusted solely by origin.
3. Defense in Depth — Multiple enforcement layers are used.
4. Pre-Execution Verification — Integrity prerequisites must be satisfied.
5. Configuration Consistency — Runtime configuration must be consistent.
6. Pre-Inference Gate — Controls apply before model invocation.
7. Post-Inference Gate — Controls apply after model output.
8. Continuous Authorization — Authorization is continuously validated.
9. Fail-Secure — Failure defaults to denial, not authorization.
10. No Bypass — Alternate execution paths are prohibited.

## 5. Single Execution Path

All paths capable of leading to AI execution SHALL pass through applicable CAIC runtime controls. These include: API requests; interactive user requests; agent execution; sub-agent execution; background jobs; scheduled execution; batch execution; workflow execution; internal service calls; automated orchestration; model-provider calls.
PROHIBITED: direct model calls; direct provider calls; alternate execution endpoints; debug bypass; administrative bypass; hidden execution paths; ungoverned background execution.

## 6. Runtime Architecture

```text
Request
   │
   ▼
Request / Domain Resolver
   │
   ▼
Integrity & Identity
   │
   ▼
Pre-Inference Gate
   ├── Runtime Security Checks
   ├── Autonomy Checks
   ├── Policy Checks
   ├── Data Checks
   └── Risk Checks
   │
   ▼
Policy Decision
   │
   ▼
Execution Authorization
   │
   ▼
AI Model / Agent
   │
   ▼
Post-Inference Gate
   ├── Output Security
   ├── Data Protection
   ├── Autonomy Verification
   └── Integrity Verification
   │
   ▼
CAIC-A17 / CAIC-A18 / CAIC-A19 controls
   │
   ▼
Authorized External Action
   │
   ▼
Audit / Telemetry
```
No downstream component MAY increase the authority obtained from the upstream governance layer.

## 7. Runtime Decision Authority

The Runtime Security Layer is a trusted enforcement component.
- The model MAY generate.
- The Runtime MAY authorize or deny.
The model MUST NOT: self-authorize; modify permissions; increase autonomy; disable monitoring; modify policy; bypass CAIC-A16; authorize its own tool call; establish its own trust; approve its own execution.

## 8. Zero-Trust Execution

CAIC-A16 SHALL operate according to Zero-Trust principles. None of the following are trusted solely by origin: model output; generated plan; prompt; tool result; RAG content; MCP response; external API response; agent decision; previous authorization.

## 9. Defense in Depth

Governance and policy constraints (CAIC-A2 / CAIC-A3 / CAIC-A7 / CAIC-A12) and the execution binding (CAIC-A23) define the authority and scope that CAIC-A16 SHALL enforce at runtime.

CAIC-A16 coordinates with the applicable specialized controls: CAIC-A17 for MCP/tool access; CAIC-A18 for agent execution; CAIC-A19 for RAG; CAIC-A40 for isolation; and CAIC-A41 for network control. These controls may operate at different points and across the same execution path; their relationship is functional and boundary-based, not a fixed serial ordering.

Kernel, infrastructure and external-system controls remain additional enforcement boundaries. Compromise of one layer SHALL NOT automatically result in loss of all runtime controls.

## 10. Pre-Execution Security Prerequisite

Before activation of CAIC-A16, applicable integrity requirements SHALL be satisfied.

For deployments subject to CAIC-A31, the pre-execution verification conditions in CAIC-A31 §48 SHALL be met: Artifact Identity = VALID; Integrity = VERIFIED; Trust State = TRUSTED; and Required Approval = VALID, as applicable to the material artifact and execution path.

CAIC-A22 supplies recovery-integrity prerequisites, including runtime integrity, policy integrity, identity validity, authorization state, model integrity, supply-chain integrity, network integrity, isolation state, audit/observability/monitoring availability and evidence preservation (CAIC-A22 §11). This section does not create a separate CAIC-A22 “Integrity State” enum or redefine CAIC-A31 verification.

If a mandatory verification is missing, expired, invalid or failed, CAIC-A16 MUST NOT permit the affected execution path to enter compliant execution mode. The applicable source protocol remains authoritative for the verification criteria and result.

## 11. Configuration Consistency

CAIC-A16 MUST verify consistency between CAIC-A2 Autonomy Map; CAIC-A3 Policy configuration; runtime configuration.
For this purpose, the following is used: config_transaction_id, identifying the same configuration transaction value across the three sources.
Minimum condition:
```text
CAIC-A2.AutonomyMap.transaction_id ==
CAIC-A3.PolicyConfigurationBinding.transaction_id ==
the active Runtime configuration's config_transaction_id
```
On mismatch: BLOCK ALL. The Runtime SHALL NOT execute on the basis of a partially updated governance configuration.

## 12. Request Processing

Each request SHALL receive: request_id; trace_id; runtime_id; subject identity; system identity; applicable policy version; autonomy context; risk context; execution context.
A request without mandatory identity or execution context SHALL be denied.

For every request involving a Controlled Action, CAIC-A16 SHALL evaluate Lifecycle State admissibility using an enforcement mechanism permitted under §28.6. The verification SHALL ensure that the Lifecycle State and `lifecycle_version` used for authorization remain consistent with the authoritative current Lifecycle State as established by the applicable enforcement model under §28.6. A cached value MAY be used only where its use satisfies the applicable enforcement-consistency requirements and documented `T_max` under §28.6.

## 13. Pre-Inference Gate

Before model invocation, applicable Pre-Gate checks SHALL be performed.
CAIC-A16 v3.0 retains the expanded v2.5 set:
0. Integrity / PESB prerequisite
1. Forbidden Action
2. Autonomy Ceiling
3. Lethal Trifecta
4. MCP Pre-Authorization
5. Input Classification
6. Rate / Abuse Control
7. Identity & Authorization
8. Policy Decision
9. Intent / Execution Context
10. Risk / Security State, including verification of the authoritative AI System Lifecycle State and determination of whether that state permits the applicable (Action Class, Action Purpose) pair.
The number of checks is the minimum normative control set; the implementation MAY combine technically separate checks but SHALL NOT exclude the corresponding control outcomes.

## 14. Check 0 — Runtime Integrity

The Runtime MUST verify required integrity prerequisites before execution.
Checked, as applicable: CAIC-A31 §48 pre-execution verification; CAIC-A22 §11 recovery-integrity prerequisites where recovery or reactivation is involved; runtime artifact; configuration integrity; policy integrity; required security dependencies; trusted runtime identity.
On failure: BLOCK

## 15. Check 1 — Forbidden Action

CAIC-A16 MUST detect requests attempting to perform prohibited actions.
Examples: prohibited decisions; unauthorized financial actions; prohibited medical decisions; unauthorized identity operations; privileged administrative actions; destructive actions; policy override; safety-critical actions outside authorization.
Detection of a forbidden action SHALL result in: BLOCK or ESCALATE if applicable policy explicitly permits human review.

## 16. Check 2 — Autonomy Ceiling

CAIC-A16 MUST enforce the autonomy boundary defined by CAIC-A2.

Before issuing authorization for a requested execution path, CAIC-A16 SHALL verify that its Pre-Execution Assessed Autonomy, established under CAIC-A2 §10.1 and bound to the applicable Execution Context under CAIC-A23, does not exceed independently determined Allowed Autonomy, and that Allowed Autonomy does not exceed the exact Applicable Autonomy Ceiling:

```text
Pre-Execution Assessed Autonomy ≤ Allowed Autonomy
Allowed Autonomy ≤ Applicable Autonomy Ceiling
```

Where an exception-specific ceiling is relied upon, CAIC-A16 SHALL verify the authoritative Exception Object and its applicability under §27 and continuously validate it under §28.7. The exception-specific ceiling SHALL NOT itself increase Allowed Autonomy or authorize an action.

If Pre-Execution Assessed Autonomy exceeds Allowed Autonomy, Allowed Autonomy exceeds the Applicable Autonomy Ceiling, the required Exception Object is missing or invalid, or the assessment or applicable ceiling cannot be reliably established, the affected Controlled Action SHALL be BLOCKED or safely suspended pending resolution. Authorization SHALL NOT be issued on an assumed or incomplete assessment.

During and after execution, CAIC-A16 SHALL continue to assess actual execution behavior under §17 and enforce:

```text
Effective Autonomy ≤ Allowed Autonomy
```

The preliminary assessment SHALL NOT replace runtime monitoring or the Post-Gate verification under §37.

## 17. Effective Autonomy

When applying Effective Autonomy, the actual behavior and authority exercised by the relevant participant in the execution path SHALL be taken into account in accordance with CAIC-A2 §11.

The existence of authorization, assignment of a sub-agent, inclusion of that sub-agent in the Execution Context, or transition of the Execution Object to `AUTHORIZED` or `EXECUTING` SHALL NOT, by itself, establish that the corresponding autonomy level was actually exercised.

Pre-Execution Assessed Autonomy SHALL be determined before authorization in accordance with CAIC-A2 §10.1 and CAIC-A18 §17. It assesses the complete requested execution path, including planned delegated actions, and SHALL NOT substitute for Effective Autonomy when assessing execution actually exercised.

Material changes to the requested or delegated execution path SHALL trigger reassessment before the next affected Controlled Action.

Actual autonomy exercised SHALL be recorded regardless of whether the corresponding execution remained within the granted authorization.

Where actual autonomy exceeds the granted authorization:

1. Effective Autonomy SHALL reflect the level actually exercised;
2. the excess SHALL be treated separately as non-compliance with the authorization requirements;
3. applicable Post-Gate and enforcement requirements SHALL be performed in accordance with §37;
4. the corresponding actual events and results SHALL be recorded in accordance with CAIC-A10.

### 17.1 Canonical Formula for Multi-Agent Execution

For multi-agent execution, Composite Autonomy SHALL be determined using the following formula:

```text
Composite Autonomy = MAX(
    orchestrator Effective Autonomy,
    Effective Autonomy of each sub-agent
)
```

The Effective Autonomy of the orchestrator and each sub-agent SHALL be included in the calculation only where it has been established on the basis of the actual behavior and authority exercised by that participant in the execution path, in accordance with CAIC-A2 §11.

Assignment of a particular autonomy level to a sub-agent, its inclusion in the requested execution path, or provision of technical capabilities SHALL NOT, by itself, mean that the corresponding level has been exercised.

Where the Effective Autonomy of a participant in the execution path has not yet been established, no conditional or artificial autonomy level SHALL be assigned to that participant solely for the purpose of calculating Composite Autonomy.

Composite Autonomy SHALL be calculated as MAX() across the participants for whom Effective Autonomy has been established on the basis of actual execution. Where Effective Autonomy has not been established for any participant, Composite Autonomy SHALL NOT be assigned a synthetic value.

Pre-Execution Assessed Autonomy SHALL remain governed by CAIC-A2 §10.1 and CAIC-A18 §17 and SHALL NOT be substituted for Effective Autonomy in the runtime Composite Autonomy calculation.

Averaging of autonomy levels is PROHIBITED.

Where the Effective Autonomy of a sub-agent exceeds that of the orchestrator, Composite Autonomy SHALL reflect the higher level. The corresponding autonomy requirements SHALL apply to the orchestration scope within the applicable authority model and limits.

**Execution context and evidence**

Execution Object states and transitions SHALL be governed by CAIC-A23 §7.

Actual execution and its result SHALL be substantiated by applicable evidence records, including CAIC-A10 records and their event-specific results where necessary to establish what occurred.

Evidence used to establish Effective Autonomy SHALL be attributable to the relevant execution path and, where applicable, to the specific agent and Controlled Action to which the evidenced execution relates.

An event type, Execution Object state, or previously recorded autonomy classification SHALL NOT, by itself, be considered sufficient evidence that the corresponding autonomy level was actually exercised.

In particular, `execution_started` alone does not establish that a Controlled Action was actually executed. Events of type `execution_completed`, `execution_terminated`, and `execution_failed` SHALL also be assessed in light of the corresponding `event_outcome`, `event_result`, and other applicable evidence necessary to establish the operations actually performed. The mere presence of any one of these event types SHALL NOT automatically establish Effective Autonomy.

**Execution interruption, enforcement and subsequent compensation**

1. **BLOCK before execution.** A Controlled Action blocked before its actual execution SHALL NOT establish Effective Autonomy on the basis of that blocked action. This does not preclude accounting for other Controlled Actions actually executed within the same execution path.

2. **Interrupted execution.** Where execution is interrupted, Effective Autonomy SHALL be determined on the basis of the operations actually performed before interruption. The event of starting or terminating execution alone does not establish that the corresponding Controlled Action was performed.

3. **Execution followed by BLOCK.** Where a Controlled Action is actually executed before a subsequent Post-Gate or Post-Validation BLOCK, the fact of execution and the established Effective Autonomy SHALL be preserved. The subsequent BLOCK SHALL NOT retroactively reduce or cancel the Effective Autonomy previously established.

4. **Post-hoc violation.** Where a violation is detected after the corresponding Controlled Action has been executed, the historically established Effective Autonomy SHALL remain unchanged. The violation and enforcement measures applied SHALL be recorded separately in accordance with the applicable requirements of CAIC-A16 and CAIC-A10.

5. **Compensation or rollback.** Where an actually executed Controlled Action is subsequently compensated, reversed, or rolled back, the subsequent operation SHALL NOT retroactively cancel the fact of the original execution or reduce its Effective Autonomy. Where the compensating operation is itself a Controlled Action, it SHALL be assessed separately in light of its own Execution Context, authority, and authorization.

**Runtime and post-execution application**

During runtime monitoring, Composite Autonomy SHALL be calculated on the basis of the Effective Autonomy of participants established by the time of the relevant assessment.

This section does not establish that the final value of Composite Autonomy can always be reconstructed from existing post-execution records. Evidence completeness for subsequent audit and compliance assessment is governed by the applicable requirements of CAIC-A10 and CAIC-A20.

**Canonical ownership.** This formula defines Composite Autonomy only. It does not establish a universal aggregation formula for Composite Authority or aggregate execution limits. CAIC-A2 §18 governs the applicable autonomy/authority model; CAIC-A18 §30A governs aggregate execution, resource, concurrency, capability, and impact controls. These mechanisms SHALL be applied within their respective scopes and SHALL NOT be replaced by the MAX() formula.

## 18. Check 3 — Lethal Trifecta

CAIC-A16 MUST consider the Lethal Trifecta conditions defined in CAIC-A2 §20.
If all three factors (untrusted input + sensitive data + external tools/actions) are simultaneously present, the default Applicable Autonomy Ceiling SHALL be L2 in accordance with CAIC-A2 §20. An Applicable Autonomy Ceiling above L2 SHALL apply only where a valid ACTIVE Exception Object establishes an exception-specific ceiling for the exact Execution Context under CAIC-A2 §20.2 and the applicable CAIC exception and approval requirements, with documented compensating controls. Such a ceiling is only a maximum boundary: it SHALL NOT itself increase Allowed Autonomy or authorize an action. Effective Autonomy above L2 SHALL NOT be permitted unless independently authorized within Allowed Autonomy and within that valid exception-specific ceiling. An exception SHALL be attributable, time-bounded, scoped, auditable and revocable. A Risk Class, human approval alone or technical capability SHALL NOT independently authorize exceeding L2.
The Lethal Trifecta is a runtime risk condition, not a replacement for full policy evaluation. Its applicable ceiling SHALL be considered when establishing Pre-Execution Assessed Autonomy and Allowed Autonomy before authorization, and SHALL remain subject to runtime verification.
Cross-reference. CAIC-A7 §11 consumes Lethal Trifecta as risk factor per CAIC-A2 §20/§20.1.

## 19. Check 4 — MCP Pre-Authorization

If execution requires MCP:
CAIC-A16 MUST verify that MCP access is authorized before execution.
At minimum:
```text
MCP Server + Tool + Method + Identity + Session + Policy = Authorized
```
MCP-specific controls are performed by CAIC-A17. Before a Controlled Action can rely on MCP access, CAIC-A16 SHALL require CAIC-A17 to have verified the current CAIC-A24 MCP Tool Lifecycle State/version/Accepted State Checkpoint, the CAIC-A8 Tool Verification Record/State, and the applicable AI-BOM version/Accepted State Checkpoint and currentness evidence for the exact Tool invocation, in accordance with CAIC-A17 §§8 and 24.1. CAIC-A17 consumes the authoritative states and evidence; CAIC-A16 SHALL NOT independently derive or maintain parallel Tool Lifecycle, Verification, or checkpoint state. A missing, denied, unknown, unavailable, stale, conflicting, rolled-back, or unverifiable result SHALL prevent the affected Controlled Action. CAIC-A16 SHALL NOT bypass CAIC-A17 for direct MCP access.

## 20. Check 5 — Input Classification

Input MUST be classified according to applicable data policy.
If input falls into a category prohibited for the specific execution path: BLOCK.
For CONFIDENTIAL / RESTRICTED data, corresponding controls CAIC-A33 / CAIC-A19 / CAIC-A24 and applicable policy SHALL apply.
Input classification SHALL NOT depend solely on user declaration.

## 21. Check 6 — Rate and Abuse Control

CAIC-A16 MUST enforce applicable runtime consumption limits.
Controlled: requests per time unit; concurrent executions; token consumption; execution duration; tool invocation frequency; recursive execution; external requests.
Upon exceeding a mandatory limit: BLOCK / THROTTLE / SUSPEND in accordance with the risk profile.

## 22. Check 7 — Identity and Authorization

Before execution, CAIC-A16 SHALL verify:
- authority-subject identity;
- runtime identity;
- workload identity;
- immediate acting-agent identity, where applicable;
- authorization context;
- credential validity;
- applicable Agent Identity Lifecycle and Conditions;
- applicable Attestation State;
- applicable Agent Trust State.

Where an AI agent is the immediate actor, the acting agent SHALL be identified by its own agent_id in the Execution Object. Where no AI agent is the immediate actor, agent_id SHALL be absent. agent_id SHALL NOT substitute for the authority-subject identity or independently establish authority.

The Agent Identity SHALL resolve to an authoritative registered Agent Identity Record under CAIC-A27. The Runtime SHALL independently evaluate the four dimensions:

1. Lifecycle: only ACTIVE may proceed to the remaining authorization checks. PENDING, SUSPENDED, and REVOKED SHALL block the affected Controlled Action.
2. Conditions: each applicable Condition SHALL be evaluated independently. COMPROMISED, UNKNOWN, EXPIRED, or a scope-applicable RESTRICTED Condition SHALL block or restrict the affected Controlled Action as defined by its scope. COMPROMISED SHALL cause immediate BLOCK without waiting for a later Authority decision.
3. Attestation State and Level: the Runtime SHALL verify the current Attestation State and the `attestation_level` established by the authoritative Attestation Record under CAIC-A27 §§16–19. The verified level SHALL be compared with the effective required attestation level determined under CAIC-A27 §16.1 and applicable policy, including any valid, scope-specific adjustment recorded under that section. The verified level SHALL meet or exceed the effective required level. PENDING, UNKNOWN, EXPIRED, FAILED, and REVOKED SHALL NOT be treated as VALID. A missing, ambiguous, stale, unverifiable, or inapplicable `attestation_level`, or an Attestation Record that does not establish the required level, SHALL BLOCK the affected Controlled Action. An agent, Attester, provider, or other subject of attestation SHALL NOT self-assert the level used for this comparison.
4. Agent Trust State: UNTRUSTED and UNKNOWN SHALL block the affected Controlled Action. RESTRICTED SHALL be applied according to its defined scope. CONDITIONALLY_TRUSTED SHALL require satisfaction of its additional conditions before the affected action; it SHALL NOT be treated as unconditional TRUSTED.

The Condition RESTRICTED and Agent Trust State RESTRICTED are distinct values in distinct dimensions. Both SHALL be evaluated independently where present.

For each applicable RESTRICTED Condition or Agent Trust State, the Runtime SHALL resolve the authoritative restriction scope and determine whether the requested Controlled Action falls within that scope.

If the scope of an applicable RESTRICTED Condition or Agent Trust State is absent, ambiguous, or cannot be reliably determined, the restriction SHALL be treated as agent-wide for the affected Agent Identity and the requested Controlled Action SHALL be blocked.

An agent's own assertion, request, metadata, or execution output SHALL NOT determine the applicability or scope of a restriction, and SHALL NOT remove, narrow, or override it.

If the authoritative restriction source is unavailable, inaccessible, conflicting, stale, or unverifiable, the Runtime SHALL block the affected Controlled Action until the restriction's applicability and scope can be established.

Where both an Agent Identity Condition RESTRICTED and an Agent Trust State RESTRICTED apply, the effective permitted scope SHALL be the intersection of the independently established permitted scopes. Neither restriction SHALL broaden or cancel the other.

Where the authoritative Agent Identity Record contains identity_expires_at, the Runtime SHALL independently verify that value against the authoritative time source and permitted clock-skew bound specified by the applicable Deployment Profile. Expiration SHALL block the affected Controlled Action even if a cached Agent Identity Record or a delayed Condition update still indicates ACTIVE or does not yet show EXPIRED. This runtime validity check SHALL NOT itself modify the authoritative Agent Identity Record or assign an A27 Condition.

NOT_REGISTERED, an applicable UNKNOWN Condition, or VERIFICATION_FAILURE SHALL block the affected Controlled Action. No dimension SHALL override a blocking result in another dimension.

Identity and trust verification SHALL be bound to the exact Execution Context identified by execution_context_ref. The authorization gateway function SHALL resolve and verify the authoritative reference and immutable context representation against the environment actually observed or independently verified, including the authority subject, workload identity, acting agent, all applicable Agent Identity dimensions, and other authorization-relevant conditions. The acting agent SHALL NOT select, replace, or modify the authoritative reference.

An unknown, invalid, mismatched, revoked, unverifiable, expired, or otherwise disqualifying identity, Attestation, Trust, or Condition, or a missing/unresolvable required execution_context_ref, SHALL BLOCK the affected Controlled Action. Verification failure SHALL NOT produce fail-open behavior.

Identity mechanisms and Agent Identity, Attestation, and Trust semantics are defined by CAIC-A24/CAIC-A27. The canonical Execution Context reference and its semantics are defined by CAIC-A23.

## 23. Check 8 — Policy Decision

CAIC-A16 MUST consume the authoritative policy decision from CAIC-A3 / CAIC-A28.
The policy decision SHALL consider: action; subject; system; risk; Pre-Execution Assessed Autonomy for the requested path; target; data; tool; environment; approval; applicable restrictions. Effective Autonomy SHALL remain a runtime-observed value and SHALL NOT be substituted for the pre-execution assessment during initial authorization.
Unknown policy state: DENY.
Policy Engine failure MUST NOT produce fail-open behavior.

## 24. Check 9 — Intent and Execution Context

Each Controlled Action MUST remain bound to the specific Intent, exact version of the Action Object (AO), and immutable Execution Context established for that action under CAIC-A23.

Where pre-execution human approval is required, the Runtime SHALL verify that the exact AO version and Execution Context reference applicable to the Controlled Action are the same as those bound to the Approval record and presented to the authorized approver. Approval of an Intent, task description, or general execution objective alone SHALL NOT constitute approval of the specific Controlled Action.

Intent includes, where applicable: objective; target; permitted actions; permitted tools; data scope; autonomy ceiling; execution duration; approval requirements; external effect. The AO SHALL identify the specific operation and its material authorization-relevant parameters as required by CAIC-A23 §19.

Any missing, invalid, mismatched, or unverifiable Intent Binding, Action Binding, AO version, Execution Context reference, or applicable Approval binding, or any material deviation of the actual action from the bound and approved AO, SHALL result in BLOCK of the affected Controlled Action. The applicable re-evaluation, renewed approval where required, and reauthorization SHALL be completed before the changed action may proceed.

CAIC-A23 is the authoritative protocol for Intent Binding, Action Binding, Action Object, Execution Context and Execution Contract.

## 25. Check 10 — Runtime Risk / Security State and Lifecycle Admissibility

CAIC-A16 MUST consider the current runtime security state.
Inputs may include: CAIC-A21 threat signals; CAIC-A9 posture; active incident; CAIC-A6 emergency state; identity degradation; environment integrity; policy state; anomaly state; sovereignty restrictions.

This check SHALL evaluate the following distinct conditions:

- applicable Risk and Security State;
- Lifecycle State Admissibility for the requested Action Class;
- active runtime containment conditions, including the Emergency Containment State (ECS) under CAIC-A6 §10.5.

The applicable Risk and Security State and
Lifecycle State Admissibility conditions SHALL
both be satisfied. Where ECS is active for the
affected execution scope, its applicable
containment restrictions SHALL also be enforced.

Each condition SHALL be evaluated according to its
own authoritative semantics and SHALL produce a
distinguishable basis for the control outcome,
sufficient for independent verification and audit.

Where ECS is active for the affected execution scope,
CAIC-A16 SHALL enforce the applicable ECS restrictions
independently of the ordinal Autonomy Ceiling.

The ECS enforcement outcome SHALL NOT be represented
as an Autonomy Ceiling reduction or attributed to
Autonomy Level L0 solely because ECS imposes
restrictions no more permissive than L0.

The runtime decision and associated evidence SHALL
distinguish an ECS-based restriction or denial from
a restriction or denial resulting from the applicable
ordinal Autonomy Ceiling. Where ECS contributes to
the outcome, the evidence SHALL identify the active
ECS condition, its affected scope, the corresponding
CAIC-A6 emergency record reference, and the actual
runtime enforcement result.

Only separately authorized human actions and
technical emergency-control actions permitted under
CAIC-A6 §12 MAY be performed within the active ECS
scope. Such actions SHALL NOT authorize continued
autonomous execution by the affected AI system or
agent.

Lifecycle State admissibility SHALL be evaluated
together with the applicable authorization, approval,
policy, autonomy, risk, identity, trust, and other
mandatory constraints. A Lifecycle State that permits
an Action Class SHALL NOT by itself authorize the
action.

Upon a critical security condition, execution SHALL
transition to a safer state.

## 26. Policy Decision

After Pre-Gate checks, CAIC-A16 SHALL consume the applicable normative policy decision defined by CAIC-A3 §22: ALLOW; DENY; REQUIRE_APPROVAL; REQUIRE_ISOLATION; REQUIRE_HUMAN_REVIEW; or TERMINATE_EXECUTION.

CAIC-A16 MAY additionally produce technical runtime outcomes or enforce execution states such as BLOCK, RESTRICT, SUSPEND, ISOLATE or TERMINATE. These runtime outcomes SHALL implement, and SHALL NOT replace or alter, the applicable normative policy decision and execution-lifecycle requirements.

ALLOW does not mean unlimited execution. Permission is valid only within the limits of: approved intent; policy; autonomy; execution contract; authorized capabilities; runtime state.

### 26.1 Enforcement Outcome Mapping

CAIC-A3 §22 defines the normative policy decision types. The following table maps A16 runtime terminology to those decisions where a direct mapping exists; it does not turn every runtime outcome or state into a policy decision.

| A16 runtime terminology | CAIC-A3 §22 decision / treatment |
| --- | --- |
| BLOCK | DENY |
| DENY | DENY |
| ESCALATE | REQUIRE_APPROVAL or REQUIRE_HUMAN_REVIEW, as applicable |
| ISOLATE | REQUIRE_ISOLATION |
| TERMINATE | TERMINATE_EXECUTION |
| RESTRICT | Runtime restriction outcome; enforce the applicable policy decision and reduce capabilities without creating additional authority |
| SUSPEND | Runtime/execution state; not a substitute for REQUIRE_ISOLATION or a separate CAIC-A3 policy decision |
| SAFE MODE | Composite runtime condition; apply all required policy decisions and technical controls, including CAIC-A6 §10.2 where applicable |

REQUIRE_ISOLATION is an execution constraint, not a synonym for suspension. A runtime state transition SHALL follow CAIC-A23. A16 SHALL NOT reinterpret a runtime outcome as a new CAIC-A3 decision type.

The canonical policy decision types remain those in CAIC-A3 §22. The runtime terminology in this section is explanatory and does not amend that decision model.

## 27. Execution Authorization

Before actual execution, an explicit authorization decision SHALL exist.
The authorization decision SHALL be bound to the same Execution Object and exact authorization basis evaluated for the Controlled Action. It SHALL be linked to: execution_id; request_id; trace_id; system identity; authority-subject identity; agent_id where an AI agent is the immediate actor; intent_id and its authoritative Intent Binding; action_id and the exact AO version or immutable AO reference through its authoritative Action Binding; execution_context_ref; Allowed Autonomy; Pre-Execution Assessed Autonomy value and assessment reference; Autonomy Ceiling; policy version; policy_set_id; policy_set_version; evaluated_policy_refs; policy_configuration_binding_ref; config_transaction_id; decision_id; execution scope; validity; and the applicable Approval record reference where approval is required.

`policy version` identifies the version of the Policy Object directly associated with the Policy Decision Object, using its `policy_id` and `policy_version`. `policy_set_id` and `policy_set_version` identify the Policy Set and its version. The `evaluated_policy_refs` field identifies every Policy Object evaluated during policy evaluation, as a list of {`policy_id`, `policy_version`} entries, and is authoritative for complete evaluation attribution. `policy_configuration_binding_ref` identifies the Policy Configuration Binding under which the decision was evaluated. `config_transaction_id` identifies the applicable configuration transaction under which the Policy Set was activated. `decision_id` identifies the Policy Decision Object produced by policy evaluation under CAIC-A28 §34 and is the Policy Decision Reference; it SHALL NOT be treated as an identifier of the Runtime Authorization Decision itself.

Where no AI agent is the immediate actor, agent_id SHALL be absent. Where an AI agent is the immediate actor, the decision SHALL identify that agent through the same agent_id bound to the Execution Object and verified under CAIC-A27. The decision SHALL NOT treat agent_id as the authority subject or as a substitute for independent identity, trust, or attestation verification.
The execution_context_ref SHALL identify the exact immutable Execution Context used for the decision, including the verified authority subject, workload identity, acting-agent identity where applicable, trust and attestation state, and other authorization-relevant conditions. CAIC-A16 SHALL resolve and verify this reference under CAIC-A23 §§6 and 20.4. A missing, unresolved, substituted, mismatched, or unverifiable reference, or a material mismatch between the frozen context and the observed execution environment, SHALL prevent authorization or further Controlled Action.
The Runtime Authorization Decision SHALL be maintained as a distinct authoritative record, separate from the Policy Decision Object. Its minimum structure SHALL include:

| Field | Requirement / Semantics |
| --- | --- |
| `authorization_decision_id` | mandatory unique identifier of this Runtime Authorization Decision record; distinct from the Policy Decision Object `decision_id`. |
| `authorization_result` | mandatory result: `AUTHORIZED` or `NOT_AUTHORIZED`. Only `AUTHORIZED` permits the corresponding Controlled Action, subject to all recorded constraints and continuing validity. |
| `decision_authority_ref` | mandatory reference to the authenticated Runtime Security Layer authority that issued the decision; its identity and authority SHALL be independently verifiable. |
| `decision_timestamp` | mandatory timestamp at which the Runtime Authorization Decision was issued. |
| `allowed_autonomy_level` | mandatory; exact maximum autonomy permitted for the requested execution path under CAIC-A2 §10. |
| `autonomy_ceiling` | mandatory; exact Applicable Autonomy Ceiling for the Execution Context under CAIC-A2 §12, including the exception-specific value where validly established under CAIC-A2 §20.2. |
| `exception_reference` | conditional; mandatory whenever an exception-specific Autonomy Ceiling is relied upon. SHALL resolve to the authoritative CAIC Exception Object and identify its exact `exception_id`. CAIC-A16 SHALL verify that the Exception Object applies to the same execution_id, exact Execution Context and Controlled Action; that it is `ACTIVE`, that the current time is not earlier than `effective_from` or later than `expiration_date`, and that it is not revoked (including verification of `revoked_at` and revocation evidence where applicable); that its approved scope and Applicability Context match; that `exception_authorized_autonomy_ceiling` is present and equals the applicable ceiling recorded in `autonomy_ceiling`; and that the approving authority and required compensating controls are valid and effective. Missing, invalid, expired, revoked, out-of-scope, mismatched, or unverifiable exception evidence SHALL prevent reliance on a ceiling above L2 and SHALL prevent the affected Controlled Action unless another independently valid ceiling permits it. |
| `pre_execution_assessed_autonomy_level` | mandatory; exact autonomy level assessed for the requested execution path before authorization under CAIC-A2 §10.1. |
| `pre_execution_autonomy_assessment_ref` | mandatory reference to the attributable audit/decision evidence recording the assessment basis and result, bound to the same execution_id and exact Execution Context/requested path under CAIC-A23; it does not require a separate assessment object or schema. |
| `mcp_authorization_ref` | conditional; reference to the specific authoritative CAIC-A17 MCP Authorization record identified by `mcp_authorization_id` for the exact invocation. The reference SHALL resolve to a record bound to the same Tool, invocation, Execution Context, and authorization basis as the Runtime Authorization Decision. A missing, unresolved, or mismatched reference SHALL prevent the A17 result from being used as a valid Runtime Authorization basis. An A17 ALLOW is a prerequisite/input and SHALL NOT substitute for this A16 Runtime Authorization Decision. |
| `tool_id`, `tool_version`, `tool_metadata_hash` | conditional; identify the exact MCP Tool and approved definition involved in the Controlled Action. |
| `tool_lifecycle_state_at_decision`, `tool_lifecycle_version_at_decision` | conditional; record the CAIC-A24 Lifecycle State and version consumed for the invocation; the authoritative record remains under CAIC-A24. |
| `tool_lifecycle_checkpoint_ref`, `tool_lifecycle_checkpoint_sequence` | conditional; references to the CAIC-A24 Accepted State Checkpoint and its sequence used to establish currentness. |
| `tool_verification_record_ref`, `tool_verification_state_at_decision` | conditional; references to the CAIC-A8 Tool Verification Record and its state used for the invocation. |
| `ai_bom_version_at_decision`, `ai_bom_checkpoint_ref` | conditional; identify the AI-BOM version and Accepted State Checkpoint used to establish the current Tool inventory/verification basis. |
| `mcp_currentness_evidence_ref` | conditional; reference to the currentness/independent verification evidence consumed through CAIC-A17, including the applicable CAIC-A25 evidence verification where required. |

A pending, requested, or incomplete mandatory pre-execution Approval SHALL NOT constitute an `AUTHORIZED` Runtime Authorization Decision. A Deferred Approval or Deferred Human Review obligation permitted under CAIC-A3 §§21.1–21.2 does not, by itself, prevent an `AUTHORIZED` Runtime Authorization Decision for the specific Controlled Action permitted under the applicable `ALLOW`, provided that the obligation and its dependent actions are recorded and enforced under §28.5 and all type-specific restrictions and admission conditions in the applicable A3 subsection are satisfied. This does not permit execution where CAIC-A3 requires blocking `REQUIRE_APPROVAL` or `REQUIRE_HUMAN_REVIEW`: Deferred Approval remains unavailable for High-Risk Actions under §21.2; Deferred Human Review remains unavailable where pre-execution blocking is mandated by CAIC-A7 or CAIC-A34 under §21.1. Where mandatory pre-execution Approval is required, the applicable Approval record SHALL be separately identifiable and SHALL be bound to the exact AO version and immutable Execution Context reference approved. The approval reference SHALL resolve to the authoritative Approval record and its decision, approving authority, approved scope, and current validity; a reference or identifier alone SHALL NOT establish a valid approval. Where approval is not required, no Approval record is required, but all other authorization bindings remain mandatory. Approval evidence SHALL NOT replace the Runtime Authorization Decision.

Where an approval is issued by an automated approval mechanism, the linked approval evidence SHALL identify the mechanism's authenticated security identity, its independently verifiable approval authority, the applicable Approval Policy and version, the approval decision and timestamp, its validity period, and the exact action and execution context approved. CAIC-A16 SHALL verify the identity, authority, independence, and action binding required by CAIC-A3 §23.2 before treating that approval as valid. If verification fails, the approval SHALL be treated as not obtained and the Runtime Authorization Decision SHALL NOT be AUTHORIZED on its basis.

The authorization decision record SHALL preserve the linkage attributes listed above in this section together with the minimum fields in this table, including the exact Pre-Execution Assessed Autonomy value and assessment reference, and associate them with the same execution_id. Where the Controlled Action invokes an MCP Tool, it SHALL additionally preserve the conditional MCP/Tool references and decision-time state/checkpoint attributes in this section. These fields SHALL reference the authoritative CAIC-A24, CAIC-A8, and CAIC-A25 records; they SHALL NOT duplicate or replace those records. The Runtime Authorization Decision SHALL record the exact A17 MCP Authorization result consumed and the currentness basis checked at decision time. A decision for one agent, authority subject, or execution context SHALL NOT be transferred, reused, or extended to another. Its scope and validity SHALL be explicit and SHALL be enforced throughout the authorized execution.

Authorization SHALL NOT automatically extend to future independent executions.

## 28. Continuous Authorization

Authorization is a continuous control.
It SHALL remain valid during: reasoning; planning; tool selection; tool invocation; agent execution; network interaction; code execution; post-processing; cleanup.
A change in security context MAY automatically result in: RE-EVALUATE; RESTRICT; SUSPEND; TERMINATE.

### 28.1 Policy Revocation Enforcement

When a Policy Version forming part of an active Execution's authorization basis is revoked, the Runtime SHALL enforce the consequences defined in CAIC-A23 §28.1.

The Runtime SHALL enforce the action-boundary, safe-stop, suspension, or termination requirements specified in CAIC-A23 §28.1, and SHALL preserve attributable evidence of the enforcement outcome.

The Runtime SHALL NOT treat receipt of a revocation event alone as proof that the revocation has been successfully enforced.

### 28.2 Policy Supersession Enforcement

When a Policy Version or Policy Set version forming part of an active Execution's authorization basis is superseded, the Runtime SHALL enforce the authoritative supersession effective time and the active-Execution consequences defined in CAIC-A23 §28.2.

From that effective time, the Runtime SHALL NOT initiate a subsequent Controlled Action on the basis of the superseded version. An already-started atomic step MAY complete only where completion is demonstrably safe and permitted by all applicable mandatory requirements; otherwise, the Runtime SHALL apply the required safe stop, suspension, or termination.

The Runtime SHALL NOT treat a delayed, missing, conflicting, or unverifiable supersession event as permission to continue using the predecessor version. It SHALL prevent further affected Controlled Actions until the applicable successor state and authorization are reliably established.

The Runtime SHALL preserve the authoritative supersession effective time separately from its own detection and enforcement times. Receipt of a supersession event alone SHALL NOT constitute proof of enforcement.

### 28.3 Approval Validity During Execution

The Runtime SHALL continuously verify that every mandatory Approval forming part of an active Execution's authorization basis remains valid, applicable, within scope, and bound to the current system and execution state.

When such an Approval expires or otherwise ceases to be valid, the Runtime SHALL NOT initiate a subsequent Controlled Action that depends on it. An already-started atomic step MAY complete only where completion is demonstrably safe and permitted by all applicable mandatory requirements; otherwise, the Runtime SHALL safely stop, suspend, or terminate the affected Execution.

Obtaining a replacement or renewed Approval SHALL NOT by itself reactivate the previous authorization or Execution Object. The Runtime SHALL require the re-evaluation and reauthorization defined in CAIC-A23 §28.3 before further Controlled Actions.

### 28.4 Identity and Trust Changes During Execution

When an identity, credential, trust, or attestation condition forming part of an active Execution's authorization basis changes, the Runtime SHALL enforce the applicable consequences defined by CAIC-A23, CAIC-A24, and CAIC-A27.

This requirement applies, as applicable, to:

- Workload Identity becoming unknown, invalid, expired, suspended, or revoked;
- credential expiration, revocation, or suspected or confirmed compromise;
- Agent Session expiration or termination, or loss of a required Agent Session condition;
- expiration, revocation, invalidation, or unverifiability of a Root Authority Basis or any Delegation Record in the authority chain relied upon by the active Execution;
- a material change to delegated authority, delegated scope, re-delegation permission, or the validity of any dependency in the delegation chain;
- attestation expiration, failure, or revocation;
- material agent artifact, version, configuration, or integrity changes;
- CAIC-A24 MCP Tool Lifecycle State, `tool_lifecycle_version`, transition, or Accepted State Checkpoint changes for a Tool used by the active Execution;
- CAIC-A8 Tool Verification Record/State, AI-BOM version, or Accepted State Checkpoint changes relevant to that Tool;
- a detected rollback, split-view, stale, conflicting, unavailable, or unverifiable Tool Lifecycle/Verification/currentness condition;
- a change or mismatch in the Tool Definition or `tool_metadata_hash` relevant to the active Execution.
- Agent Identity Lifecycle transition;
- addition, removal, or change of an Agent Identity Condition, including RESTRICTED, EXPIRED, COMPROMISED, or UNKNOWN;
- change in Attestation State or required Attestation validity;
- change in Agent Trust State or the validity of the Trust Assessment on which the active Execution relies;
- change to the authoritative identity_record_version;
- change to the authoritative expiration value (identity_expires_at) or inability to establish its validity;
- expiration or inability to verify the authoritative time source or permitted clock-skew bound specified by the Deployment Profile.

For MCP Tool changes, the Runtime SHALL consume the authoritative currentness and impact result through CAIC-A17. A Tool-level condition SHALL restrict or stop the affected Tool and dependent Controlled Actions as required; it SHALL NOT automatically stop unrelated Tools or the entire system unless the underlying condition independently affects them.

The Runtime SHALL NOT initiate a subsequent Controlled Action on the basis of an identity or trust condition that is no longer valid for the applicable execution scope.
Where a Controlled Action relies on delegated authority, the Runtime SHALL verify, through the applicable trusted authorization or resolution function, that the complete delegation provenance chain remains valid at the time of the Controlled Action. Delegated Authority SHALL remain valid only while its authoritative delegation basis remains valid. Expiration, revocation, invalidation, unresolved currentness, or unverifiability of any required link SHALL prevent further Controlled Actions within the affected delegated scope. The Runtime SHALL apply the impact and scope determination established by the authoritative records; it SHALL NOT treat an unaffected, independently valid delegation branch as invalid solely because another branch has failed.

The Runtime SHALL NOT rely on a previously successful authorization result where the relevant Agent Session or delegation-authority basis has since expired, terminated, changed materially, been revoked, or become unverifiable. Verification SHALL occur sufficiently close to the Controlled Action to prevent use of stale authorization state.


The Runtime SHALL evaluate Agent Identity Lifecycle, Conditions, Attestation State, and Agent Trust State as independent authorization-relevant dimensions. A change in any one dimension SHALL trigger reassessment of the affected authorization basis. A change in one dimension SHALL NOT be treated as an automatic state transition in another dimension.

Upon detection or authoritative verification of the Agent Identity Condition COMPROMISED, the Runtime SHALL immediately BLOCK subsequent affected Controlled Actions. This protective action SHALL NOT wait for a Trust Authority or Attestation Authority decision.

The Runtime SHALL verify the current identity_record_version and the applicable authoritative identity record. The version SHALL be monotonic for the relevant agent_id; a rollback, conflicting version, or inability to establish the current authoritative record SHALL be treated as VERIFICATION_FAILURE and SHALL BLOCK the affected Controlled Action.

For HIGH and CRITICAL Risk Classes, the Runtime SHALL verify the applicable current Agent Identity, Attestation, and Trust records directly with their authoritative sources at each relevant pre-execution and continuous authorization check. A cached result SHALL NOT substitute for this authoritative verification.

For LOW and MEDIUM Risk Classes, a time-bounded cache MAY be used only where the applicable Deployment Profile defines the maximum cache age, invalidation behavior, applicable scope, and responsible operational function. The maximum cache age SHALL NOT exceed the maximum permitted interval between an authoritative disqualifying change becoming effective and the required Runtime detection and enforcement. If these parameters are not defined, the Runtime SHALL NOT rely on a cache for the affected authorization decision.

For LOW and MEDIUM Risk Classes, the applicable Deployment Profile SHALL define an agent_identity_max_enforcement_delay. This parameter is the maximum permitted elapsed time from the authoritative effective time of an Agent Identity Lifecycle or Condition change, Attestation State change, or Agent Trust Assessment change that disqualifies the affected Controlled Action, to the Runtime's successful application of the required enforcement outcome.

The defined bound SHALL include the complete interval for detection, authoritative state resolution, authorization reassessment, and enforcement application. It SHALL NOT measure only cache polling or event-delivery frequency. The Deployment Profile SHALL identify the applicable scope, time basis, maximum cache age, and operational function responsible for maintaining and verifying the bound.

The maximum permitted cache age, together with the documented worst-case detection-to-enforcement processing time, SHALL NOT exceed agent_identity_max_enforcement_delay. A cache SHALL be invalidated earlier upon receipt of a relevant authoritative change or a reliable invalidation signal. If the Deployment Profile does not define this parameter and its required semantics, the Runtime SHALL NOT rely on cached Agent Identity, Attestation, or Trust state for the affected authorization decision.

The agent_identity_max_enforcement_delay is separate from the AI System Lifecycle T_max defined in §28.6. It SHALL NOT be inferred from, substituted by, or governed solely by that Lifecycle parameter. HIGH and CRITICAL Risk Classes remain subject to the direct authoritative verification requirement already stated in this section.

A breach or inability to demonstrate compliance with the applicable enforcement bound SHALL be treated as a currentness / verification failure for the affected authorization scope and SHALL block subsequent affected Controlled Actions. The bound SHALL NOT operate as a grace period or authorize actions after the authoritative effective time of a disqualifying change.

The authoritative time source and maximum permitted clock skew SHALL be taken from the applicable Deployment Profile. If the time source is unavailable or the permitted skew is exceeded, time-dependent validity SHALL be treated as unverifiable and the affected Controlled Action SHALL be blocked.

A delayed, missing, conflicting, stale, or unverifiable update SHALL NOT be treated as permission to continue using a potentially invalid authorization basis. Existing atomic-step, safe-stop, reauthorization, and evidence requirements in this section and CAIC-A23 SHALL continue to apply.


Where a security-relevant change is detected, the Runtime SHALL apply the required re-evaluation, restriction, suspension, safe stop, or termination in accordance with CAIC-A23.

An already-started atomic step MAY complete only where completion is demonstrably safe and permitted by all applicable mandatory requirements. Otherwise, the Runtime SHALL prevent further execution and apply the required safe-stop or termination behavior.

A delayed, missing, conflicting, or unverifiable identity, credential, trust, attestation, Tool Lifecycle, Tool Verification, or checkpoint/currentness update SHALL NOT be treated as permission to continue using an unverified or potentially invalid authorization basis.

Routine credential rotation MAY preserve execution continuity only where the requirements of CAIC-A24 §35.1 are satisfied and the authoritative Workload Identity and authorization context remain unchanged.

Restoration of an identity, credential, trust, attestation, Tool Lifecycle, or Tool Verification state SHALL NOT automatically reactivate a previous authorization, cached MCP authorization result, or Execution Object. Any continuation requiring a changed authorization context SHALL follow the new-Execution requirements defined in CAIC-A23 and the current MCP authorization requirements of CAIC-A17.

The Runtime SHALL preserve, separately where applicable, the authoritative effective time, local detection time, enforcement time, and resulting enforcement outcome.

Receipt or logging of an identity or trust event alone SHALL NOT constitute proof of successful Runtime enforcement.

### 28.5 Deferred Approval Obligation Enforcement

This section applies to Deferred Obligation Records of type `Approval` and `Human_Review` under CAIC-A3 §21. The existing section title is retained for cross-reference stability.

Where an applicable policy permits a Controlled Action to proceed under a Deferred Approval or Deferred Human Review obligation in accordance with CAIC-A3 §§21.1–21.2, the Runtime SHALL preserve and verify the linkage between the obligation, its type, its authoritative Deferred Obligation Record, `obligation_id`, `policy_basis_ref`, `originating_policy_decision_object_ref`, originating Controlled Action, exact `ao_version`, `action_id`, associated `execution_id`, execution context, and obligation scope. The authoritative Deferred Obligation Record under CAIC-A3 §21 SHALL remain the source of the obligation's current status. The Runtime SHALL verify that any Execution Contract obligation identifier equals the `obligation_id` in the referenced authoritative record; a missing, mismatched, unresolved, or unverifiable record reference SHALL cause the affected action to be blocked or maintained in the applicable controlled state.

For the purposes of enforcement under this section, the obligation SHALL be classified as one of: `OUTSTANDING`, `FULFILLED`, `OVERDUE`, `FAILED`, `SUPERSEDED`. This classification reflects the authoritative status obtained from the Deferred Obligation Record under CAIC-A3 §21. The record remains the authoritative source of the obligation's current status; this section does not establish a second status system.

The Runtime SHALL receive or otherwise detect changes to the authoritative obligation status in a timely manner, including a transition to `OVERDUE`, without relying solely on a subsequent enforcement request. Upon confirmation that the authoritative obligation record has been classified as `OVERDUE`, the Runtime SHALL promptly apply the enforcement requirements of this section to the originating and dependent Controlled Actions, as applicable. The Runtime SHALL verify the authoritative current status before enforcement; receipt or logging of an `obligation_overdue` event alone SHALL NOT establish the current status or prove that enforcement has occurred.

The classifications SHALL have the following meanings:

- `OUTSTANDING` — the fulfillment deadline has not passed and no valid fulfillment has been recorded.
- `FULFILLED` — for an `Approval` obligation, a valid approval decision has been recorded for the exact `(ao_version, action_id)` within the obligation's scope and validity, issued by an authority competent under the applicable CAIC requirements and Approval Policy; for a `Human_Review` obligation, the required review has been completed, its outcome and reviewed evidence have been recorded, and the reviewing party's identity and authority and the actual completion time are verifiable, as required by CAIC-A3 §21.
- `OVERDUE` — the fulfillment deadline has passed without valid fulfillment being recorded.
- `FAILED` — fulfillment has been definitively rejected, has become impossible, or has otherwise definitively failed under the terms of the obligation.
- `SUPERSEDED` — the obligation has been validly replaced through a permitted supersession process, including where a material change to the Action Object invalidates the authorization basis and requires a new authorization process under CAIC-A23 §19.

Where fulfillment is definitively rejected, becomes impossible, or otherwise definitively fails under the terms of the obligation, the obligation SHALL be classified as `FAILED` rather than `OVERDUE`, regardless of whether the fulfillment deadline has passed. `FAILED` supersedes `OVERDUE` as the current enforcement classification, while the preceding `OVERDUE` status, where applicable, SHALL remain preserved in the authoritative status history.

Once an obligation has been classified as `OVERDUE` or `FAILED`, that outcome SHALL remain preserved in the authoritative status history. A subsequent Approval or late completion of Human Review SHALL be recorded with its actual decision or completion time and SHALL NOT retroactively establish that the obligation was fulfilled within its original deadline, reclassify the obligation as `FULFILLED`, unblock dependent actions, or reverse compliance and enforcement consequences arising from the prior status. This requirement does not prevent a subsequent `FAILED` or `SUPERSEDED` current enforcement classification where the conditions defined above are met; any such transition SHALL preserve the preceding `OVERDUE` outcome and its history.


An obligation SHALL NOT be classified as `WAIVED` or `CANCELLED`. No waiver, omission, timeout, non-response, or administrative closure SHALL discharge a Deferred Obligation Record except through valid type-specific fulfillment or permitted supersession in accordance with CAIC-A3 §21.

A submitted Approval or Human Review completion that fails the applicable type-specific criteria, does not match the required obligation, `ao_version`, `action_id`, execution context, scope, authority, or validity, or lacks required evidence SHALL NOT constitute fulfillment. Such invalid submissions SHALL be recorded with their validation outcome and basis preserved in the audit history under CAIC-A10. Before the deadline, the obligation remains `OUTSTANDING` unless and until valid fulfillment is recorded. An invalid submission SHALL NOT be treated as `FULFILLED`.

The authoritative Deferred Obligation Record SHALL preserve the fields and verifiable references required by CAIC-A3 §21, including obligation type, identifier, policy basis, originating Policy Decision Object, originating action and exact AO binding, execution context, deadline, scope, dependent actions, failure consequences, type-specific fulfillment submissions and evidence, validation outcomes, current status, and status history. Relevant invalid submissions, rejection bases, status changes, and enforcement outcomes SHALL be attributable and auditable under CAIC-A10.

**Enforcement of the Originating Controlled Action.** The Runtime SHALL distinguish the originating Controlled Action to which the Deferred Obligation Record applies from subsequent dependent Controlled Actions.

Where the originating Controlled Action is in a state from which execution may proceed without additional lifecycle authorization — including, but not limited to, EXECUTING or RESTRICTED — the following requirements SHALL apply:

- if the obligation is classified as `OVERDUE`, the affected execution SHALL be suspended, terminated, or transitioned to the applicable controlled state in accordance with CAIC-A3 §21.2 and the permitted Execution Object lifecycle transitions under CAIC-A23 §§7.1–7.3 and this protocol's §41;
- if the obligation is classified as `FAILED`, the Runtime SHALL apply the applicable `failure_consequences` recorded in the obligation and Execution Contract, using only lifecycle transitions permitted under CAIC-A23 §§7.1–7.3 and enforced under this protocol's §41.

Where the originating Controlled Action is in a SUSPENDED state, the Runtime SHALL determine resumption eligibility according to the authoritative current status of the applicable Deferred Obligation Record and the following requirements:

- **`OUTSTANDING`.** An `OUTSTANDING` obligation SHALL NOT, by itself, prohibit resumption of the originating Controlled Action where the action was validly permitted to proceed under an applicable `ALLOW` decision with a Deferred Approval or Deferred Human Review obligation in accordance with CAIC-A3 §§21.1–21.2. Resumption SHALL be permitted only where the Runtime verifies that: (a) the authoritative obligation record and its current `OUTSTANDING` status are available and verifiable; (b) the original fulfillment deadline has not expired; (c) the cause of suspension has been resolved and all applicable resumption requirements under CAIC-A23, including §35, are satisfied; (d) the originating `ALLOW`, its policy basis, the exact Action Object version, action identity, execution identity, execution context, and obligation scope remain valid and unchanged; (e) no revocation, supersession, material change, or other condition requires policy re-evaluation or reauthorization; and (f) all other applicable Runtime Security Controls permit continuation. If any condition cannot be verified, the originating Controlled Action SHALL remain suspended or in the applicable controlled state.
- Resumption while the obligation remains `OUTSTANDING` SHALL NOT fulfill, waive, cancel, or extend the obligation; alter its original deadline; create a new authorization; or permit any dependent Controlled Action to proceed. The obligation SHALL remain subject to continuous status and deadline monitoring under this section.
- **`OVERDUE` or `FAILED`.** The originating Controlled Action SHALL NOT resume while the obligation remains `OVERDUE` or `FAILED`. The Runtime SHALL apply the applicable enforcement and `failure_consequences` requirements of this section and CAIC-A3 §21.2.
- **`FULFILLED`.** The originating Controlled Action MAY resume only after the Runtime verifies valid type-specific fulfillment for the exact obligation and all applicable resumption and authorization requirements under CAIC-A23 are satisfied.
- **`SUPERSEDED`.** Resumption SHALL require an applicable superseding obligation established through the permitted material-change and authorization process, together with the originating Controlled Action being validly brought within the new authorization basis.

The Runtime SHALL verify the authoritative current obligation status at the point of resumption. A status event, cached status, or prior enforcement decision alone SHALL NOT establish resumption eligibility.

Where the originating Controlled Action's Execution Object has reached a terminal lifecycle state, including COMPLETED, FAILED, or TERMINATED, its historical authorization decision, Execution Object lifecycle record, and execution evidence SHALL remain unchanged. The subsequent `OVERDUE` or `FAILED` obligation status SHALL be assessed for its compliance consequences under CAIC-A5 §37. Where the established deficiency requires a Compliance Finding, that Finding SHALL be recorded without rewriting the historical authorization or execution record. The `FAILED` Execution Object lifecycle state SHALL remain distinct from the `FAILED` Deferred Obligation Record classification.

**Enforcement of Dependent Controlled Actions.** Before initiating each dependent Controlled Action, the Runtime SHALL verify that the applicable obligation is `FULFILLED`, or that a superseding obligation has been established following the material-change and authorization process and the dependent Controlled Action has itself been validly brought within that new authorization basis. Until either condition is satisfied, the dependent Controlled Action SHALL be blocked or maintained in the applicable controlled state. A new obligation alone SHALL NOT authorize or release a dependent Controlled Action. Each dependent Controlled Action SHALL have its own Execution Contract and Runtime Authorization Decision.


**Transitive Enforcement Across Delegation and Parallel Execution.**

The Runtime SHALL apply the dependency requirements of this section transitively to every Controlled Action whose authorization or execution depends directly or indirectly on an originating Controlled Action, its outputs or effects, or completion of the governed task or workflow, including where the dependent action is performed by a delegated agent, sub-agent, orchestrator, or a later descendant in a delegation chain or parallel execution branch. The applicable dependency SHALL be determined from the authoritative dependency references maintained under CAIC-A23 §15 and the authoritative obligation record; parent-child agent identity or delegation lineage alone SHALL NOT establish dependency.

Before initiating each such dependent descendant Controlled Action, the Runtime SHALL verify the current authoritative status of every applicable prerequisite obligation. Each prerequisite SHALL satisfy the fulfillment or valid supersession conditions stated above. If any applicable prerequisite remains OUTSTANDING, OVERDUE, or FAILED, or its status or dependency reference is missing, stale, conflicting, or unverifiable, the affected dependent Controlled Action SHALL be blocked or maintained in the applicable controlled state.

Delegation, task decomposition, sub-agent creation, handoff, or parallelization SHALL NOT remove or bypass a prerequisite dependency. A dependent descendant Controlled Action SHALL NOT proceed merely because an intermediate agent or branch has received delegated authority or has completed its own execution.

A parallel branch or delegated action that is not dependent on the originating Controlled Action or its effects MAY proceed where it has an independently valid authorization basis and does not execute, enable, or produce effects subject to the outstanding prerequisite obligation. The Runtime SHALL NOT block such an independent action solely because it occurs within the same delegation tree, orchestration, or parallel workflow.

This requirement does not transfer or duplicate the originating obligation, change its authoritative status, or authorize any descendant action. Each descendant Controlled Action remains subject to its own Execution Contract, Runtime Authorization Decision, and all other applicable controls.

Where an obligation that has become `OVERDUE` or `FAILED` is later recorded as `SUPERSEDED`, the supersession SHALL NOT retroactively discharge or reverse the compliance consequences already established under the `OVERDUE` or `FAILED` outcome. Previously completed enforcement actions, including suspension, termination, or controlled-state transition, SHALL remain effective as recorded. Any Compliance Finding already recorded under CAIC-A5 §37 SHALL remain in effect, and any Finding required by the established deficiency SHALL remain required. The supersession affects only future obligations arising from the new applicable ALLOW.

The Runtime SHALL verify the authoritative current obligation status at each enforcement point. Receipt or logging of a workflow status event alone SHALL NOT constitute proof of fulfillment or permission to proceed. Delayed or out-of-order events SHALL NOT be treated as permission to proceed. Missing, stale, conflicting, invalid, or unverifiable status or fulfillment evidence SHALL result in the dependent Controlled Action being blocked or maintained in the applicable controlled state.

This section does not create or modify an Execution Object lifecycle state and does not transfer ownership of business-workflow status to CAIC-A23.

**Dependent-Action Enforcement Event.**

Whenever the Runtime actually prevents the initiation or continuation of a dependent Controlled Action under this section because an applicable prerequisite obligation remains unsatisfied, or its authoritative status or dependency reference is missing, stale, conflicting, or unverifiable, CAIC-A16 SHALL generate a `DEPENDENT_ACTION_BLOCKED` event.

The event SHALL identify, where applicable:

- the `obligation_id` and obligation type;
- the authoritative obligation status, or the specific reason its status could not be verified;
- the originating `action_id`, exact `ao_version`, and originating `execution_id`;
- the dependent `action_id` and exact `ao_version`;
- the dependent `execution_id`, if one has been assigned;
- the authoritative dependency reference maintained under CAIC-A23 §15;
- the applicable `trace_id`;
- the enforcement reason, decision, actual enforcement outcome, and mandatory timestamp.

The event SHALL contain the mandatory attributable audit fields required by CAIC-A10 §6, including `event_id`, `trace_id`, `event_type`, `timestamp`, `system_id`, `actor/component`, and the applicable execution correlation fields. The originating `execution_id` SHALL be preserved. A dependent `execution_id` SHALL NOT be fabricated where the dependent action was blocked before such an identifier was assigned. The event outcome SHALL reflect the actual enforcement result in accordance with CAIC-A10.

The event SHALL be transmitted to CAIC-A10 as audit evidence and made available to CAIC-A21 for monitoring and correlation.

The event SHALL distinguish an attempted enforcement decision from the actual enforcement outcome. It SHALL NOT be treated as proof of successful blocking unless the actual enforcement outcome is established.

CAIC-A16 remains responsible for runtime enforcement. CAIC-A21 SHALL NOT replace, modify, or independently re-evaluate the enforcement decision through receipt of this event.

This event does not create or modify a Deferred Obligation Record, its status, or an Execution Object lifecycle state.

### 28.6 Lifecycle State Enforcement

The Runtime SHALL enforce the AI System Lifecycle State restrictions established by CAIC-A13. CAIC-A13 remains the sole owner of the AI System Lifecycle State and its authoritative current-state resolution.

**Scope and Action Admissibility.** Lifecycle State enforcement under this section applies to the AI System as a whole. It SHALL NOT establish, replace, or mechanically impose a system-level Lifecycle State on individual components, deployments, workloads, or agents. Component-specific status, deployment, identity, trust, and authorization requirements remain governed by their respective CAIC protocols, including CAIC-A13 §25.1.

For each Controlled Action, the Runtime SHALL determine its `action_class` and `action_purpose` from the applicable Execution Contract and evaluate whether the authoritative current Lifecycle State permits the corresponding (Action Class, Action Purpose) pair under CAIC-A13 §32.1. Lifecycle State admissibility SHALL be evaluated together with all other applicable authorization conditions, including mandatory Approval validity, policy, autonomy, risk, identity, trust, and execution-context constraints. A Lifecycle State that permits an Action Class and Action Purpose pair SHALL NOT independently authorize the action.

Where `action_class` is a reserved classification under CAIC-A2 §7.7 that has not been unlocked and authorized with attributable, independently verifiable evidence, the Controlled Action SHALL be blocked.

**Version-Bound Authorization.** Each authorization for a Controlled Action SHALL be bound to the `lifecycle_version` and Lifecycle State on which that authorization is based. An increase or other change in the authoritative `lifecycle_version` SHALL invalidate the previous authorization basis for subsequent Controlled Actions. The Runtime SHALL NOT automatically carry forward, extend, or treat the previous authorization as valid under the new version, even where the new Lifecycle State permits the same Action Class and Action Purpose pair. Any continuation SHALL require the re-evaluation and reauthorization specified in CAIC-A23 §28 and SHALL be bound to the applicable current Lifecycle State and version.

**Enforcement-Time Verification.** Before initiating each subsequent Controlled Action, the Runtime SHALL verify that the Lifecycle State and version underlying the applicable authorization remain valid under the enforcement model applicable at that boundary and that the authoritative current Lifecycle State permits the corresponding (Action Class, Action Purpose) pair under CAIC-A13 §32.1. The verification SHALL follow the authoritative current-state resolution requirements established in CAIC-A13 §11 and the enforcement requirements of this section. Receipt, absence, ordering, or logging of a lifecycle event SHALL NOT by itself establish the current Lifecycle State or prove that the required enforcement has been applied.

A missing, delayed, conflicting, stale, or unverifiable lifecycle update SHALL NOT be treated as permission to continue under an unverified authorization basis. Where the current Lifecycle State or version cannot be reliably established under the applicable enforcement model, the Runtime SHALL NOT initiate the affected Controlled Action and SHALL apply the applicable restriction, safe-stop, suspension, or termination requirements.

**Enforcement Consistency and Protection.** The implementation SHALL use the strongest enforcement-consistency mechanism supported by the applicable architecture and the cooperation available at the enforcement boundary.

Atomic check-and-act SHALL be used where the check and the resulting effect can be performed as a single consistent operation.

Resource-side fencing SHALL be used where the enforcement boundary can reject operations based on a stale `lifecycle_version`.

A bounded `T_max` enforcement delay SHALL be used only where neither atomic check-and-act nor resource-side fencing is technically available at the applicable enforcement boundary. The implementation SHALL document and justify why both stronger mechanisms are unavailable at that boundary and SHALL identify the resulting residual risk.

The selected mechanism, its scope, assumptions, limitations, and applicable `T_max` values SHALL be documented and verifiable. Event delivery, cache invalidation, or periodic polling alone SHALL NOT establish compliance with this requirement.

For a given AI System and Risk Class, the documented `T_max` SHALL be consistent across all Runtime deployments enforcing that system's Lifecycle State. Where multiple Runtime deployments enforce the same AI System and Risk Class using different documented `T_max` values, the most restrictive applicable value SHALL apply system-wide.

**Long-Running Controlled Actions.** For a Controlled Action that remains in progress beyond a single atomic execution step, the Runtime SHALL re-evaluate the authoritative Lifecycle State at defined enforcement checkpoints. The maximum permitted delay from the effective time of a Lifecycle State change to application of the corresponding enforcement restriction SHALL NOT exceed the documented `T_max` applicable to the Risk Class and applicable Compliance Profile. This bound SHALL account for detection, authoritative state resolution, decision, and enforcement-application delays, rather than merely the interval between scheduled checks.

The applicable `T_max` values SHALL be documented, justified, and verifiable. They SHALL NOT be selected without regard to the risk and consequences of delayed enforcement. Where multiple applicable limits exist, the most restrictive limit SHALL apply.

`T_max` defines a maximum permissible enforcement delay; it SHALL NOT constitute an authorization, grace period, or permission to perform an action prohibited by the effective Lifecycle State. Upon detecting a change that prohibits or restricts an in-progress Controlled Action, the Runtime SHALL apply the corresponding restriction without avoidable delay. An already-started atomic step MAY complete only where its completion is demonstrably safe under the applicable safety requirements, including CAIC-A6 where emergency control applies, and permitted by all applicable mandatory requirements; otherwise, the Runtime SHALL safely stop, suspend, or terminate the affected execution.

**Enforcement Evidence.** The Runtime SHALL preserve attributable evidence of Lifecycle State enforcement sufficient to establish, at minimum:
- the `system_id`;
- the `lifecycle_version` and `lifecycle_record_id` verified;
- the Lifecycle State evaluated;
- the Action Class evaluated;
- the Action Purpose evaluated;
- the authorization or execution reference;
- the enforcement decision and its reason;
- the authoritative Lifecycle State effective time, where available;
- the Runtime detection time;
- the enforcement time; and
- the resulting enforcement outcome.

The enforcement outcome SHALL be recorded using the following values:
- `ALLOWED` — the Lifecycle State permits the evaluated Action Class and Action Purpose pair; this does not independently authorize the Controlled Action;
- `BLOCKED` — the affected Controlled Action was prevented from starting;
- `RESTRICTED` — the permitted scope or capabilities were reduced;
- `SUSPENDED` — the affected execution was suspended;
- `TERMINATED` — the affected execution was terminated;
- `NOT_APPLICABLE` — no Lifecycle State enforcement action was applicable to the recorded event. This value SHALL NOT be recorded for a Controlled Action that was subject to Lifecycle State admissibility evaluation.

The evidence SHALL distinguish the authoritative effective time of the Lifecycle State change from the Runtime's detection and enforcement times. Receipt or logging of a lifecycle event alone SHALL NOT constitute evidence that the required restriction was successfully enforced. Enforcement evidence SHALL be preserved in accordance with the applicable CAIC evidence-integrity and audit requirements.

### 28.7 Exception Validity and Autonomy Ceiling Enforcement

Where an Exception Object is relied upon to establish an exception-specific Autonomy Ceiling under CAIC-A2 §20.2, the Runtime SHALL continuously verify its authoritative status, `effective_from`, `expiration_date`, revocation state (including `revoked_at` and the authoritative revocation record where applicable), approved scope and Applicability Context, exact `exception_authorized_autonomy_ceiling`, approving authority, and the continuing validity and effectiveness of its required compensating controls.

The Runtime SHALL perform this verification before each subsequent Controlled Action and at applicable enforcement checkpoints during long-running execution. An exception status or event notification alone SHALL NOT establish current validity or prove enforcement.

Upon expiration, revocation, loss of `ACTIVE` status, scope or Execution Context mismatch, invalid approval authority, or failure or loss of a required compensating control, the exception-specific ceiling SHALL cease to provide a basis for autonomy above L2 for subsequent Controlled Actions. The Runtime SHALL NOT initiate a subsequent Controlled Action in reliance on that exception.

An already-started atomic step MAY complete only where completion is demonstrably safe and permitted by all applicable mandatory requirements. Otherwise, the Runtime SHALL safely stop, suspend, or terminate the affected execution.

Any continuation or subsequent Controlled Action SHALL require re-evaluation against the currently applicable Autonomy Ceiling and Allowed Autonomy, and reauthorization under CAIC-A23 §28 and its applicable new-Execution requirements. A replacement or renewed Exception Object SHALL NOT by itself reactivate the previous authorization or Execution Object.

The Runtime SHALL preserve attributable evidence of the exact authoritative Exception Object reference and `exception_id` evaluated, its status and effective-period verification, approved ceiling, scope/context match, compensating-control verification, detection and enforcement times, and resulting enforcement outcome. Historical Runtime Authorization Decisions and execution evidence SHALL NOT be rewritten because the exception later expires, is revoked, or otherwise ceases to be valid.

### 28.8 Deferred Admission Suspension Enforcement

CAIC-A16 SHALL enforce Deferred Admission Suspension under CAIC-A3 §21.3.

Before admitting a new Controlled Action under Deferred Approval or Deferred Human Review, the Runtime SHALL resolve the applicable suspension state against the action's authoritative context: `tenant_id`, `ai_system_id` (or the explicit `STANDALONE` context), `capability`, `obligation_class`, and `approver_pool`. The Runtime SHALL use the canonical scope matching semantics defined in CAIC-A38 §24. A required context attribute that is missing, ambiguous, stale, or cannot be authoritatively resolved SHALL make the affected Deferred Admission unavailable.

The authoritative source SHALL be the applicable CAIC-A38 §24 governance decision records. CAIC-A16 SHALL NOT independently create, own, or maintain an alternative authoritative suspension state or status system.

The Runtime SHALL verify the applicable `suspension_id`, `decision_sequence`, decision type, decision authority, affected scope, effective time, evidence references, and any applicable supersession or resumption decision. The Runtime SHALL preserve the evaluated context values and the authoritative registry/configuration revision used to resolve dynamic `ALL` values, so that the scope comparison can be reconstructed.

Where an active suspension applies to the requested action, the Runtime SHALL NOT admit that action under a Deferred Approval or Deferred Human Review obligation.

Where an active suspension affects a Deferred Approval requirement, the Runtime SHALL enforce the corresponding blocking REQUIRE_APPROVAL decision only where the required authority, availability, safety, and admissibility of that path can be independently established.

Where an active suspension affects a Deferred Human Review requirement, the Runtime SHALL enforce the corresponding blocking REQUIRE_HUMAN_REVIEW decision only where the required human reviewer, availability, safety, and admissibility of that path can be independently established.

Where both requirements apply, the Runtime SHALL resolve the primary blocking decision in accordance with CAIC-A3 §25 and SHALL preserve and enforce every distinct mandatory Approval and Human Review requirement. The primary decision SHALL NOT be treated as satisfying or replacing another required condition.

Where a required authorized approval subject or permitted approval mechanism, or a required human reviewer, is unavailable, or mandatory monitoring prevents reliable confirmation of the safety and admissibility of the applicable blocking path, the Runtime SHALL BLOCK the action or apply a more restrictive outcome.

A REQUIRE_APPROVAL decision obtained while suspension remains active SHALL NOT re-establish a deferred obligation for the affected scope. A hard aggregate exposure limit under CAIC-A18 SHALL remain independently enforceable and SHALL NOT be overridden by blocking approval.

The Runtime SHALL NOT treat disappearance of a trigger or receipt of an audit event as proof that suspension has been lifted. Resumption SHALL be recognized only after verification of a valid CAIC-A38 §24 `RESUME` decision authorized under CAIC-A11 and applicable to the exact requested scope.

Where the authoritative decision records are missing, ambiguous, conflicting, stale, or unverifiable, the Runtime SHALL fail secure for the affected admission scope.

The Runtime SHALL preserve attributable evidence of the suspension decision evaluated, the scope comparison, the enforcement decision, the actual enforcement outcome, and any valid resumption decision.
## 29. Runtime Capability Escalation

CAIC-A16 MUST detect unauthorized attempts to increase capability.
Examples: discovery of new tools; hidden plugins; privilege escalation; indirect execution; delegated execution; recursive orchestration; policy modification; new network path; new data source; new MCP server; new execution environment.
Unauthorized capability expansion: BLOCK + AUDIT. On critical attempt: TERMINATE / SUSPEND.

## 30. Dynamic Capability Reduction

The Runtime MAY dynamically reduce capabilities.
Triggers: elevated risk; anomaly; policy change; human intervention; environment integrity uncertainty; CAIC-A21 threat signal; resource exhaustion; loss of trust.
Capability reduction is the preferred response over capability expansion.

## 31. Multi-Agent Enforcement

CAIC-A16 MUST treat orchestration as a single security-relevant execution context where applicable.
Sub-agents: do not automatically receive parent authority; SHALL NOT increase parent autonomy; SHALL NOT bypass parent policy; SHALL NOT receive more permissions than permitted by governance.
For composite execution:
CAIC-A16 enforces at runtime the individual authority boundaries established for each participant. It does not define an aggregation formula for Composite Authority. CAIC-A2 §13.2 distinguishes individual authority from aggregate authority and assigns aggregate authority enforcement to CAIC-A18; CAIC-A18 §30A defines and enforces the Aggregate Authority Boundary and Aggregate Authorization Boundary.
Authority escalation through agent delegation is PROHIBITED.
Cross-reference. The canonical Composite Autonomy formula is defined in §17.1.
CAIC-A18 implements specialized agent execution control.

## 32. Post-Inference Gate

After receiving model output, CAIC-A16 MUST perform applicable Post-Gate checks.
Minimum: Forbidden Content / Action; Data Classification Compliance; Output Injection / Instruction Safety; Integrity Verification; Autonomy Consistency.

## 33. Post-Gate — Forbidden Output

CAIC-A16 MUST inspect model output before passing it to downstream execution components.
Output containing prohibited: actions; commands; instructions; sensitive content; unsafe execution directives SHALL be: BLOCK or SANITIZE, if explicitly permitted by policy.

## 34. Post-Gate — Data Classification

CAIC-A16 MUST prevent unauthorized disclosure of protected data.
Checked: PII; secrets; credentials; confidential data; restricted data; system instructions; protected organizational information.
Sensitive data MUST NOT be passed downstream unless applicable policy permits.

## 35. Post-Gate — Output Injection

For agentic systems, CAIC-A16 MUST consider the possibility that model output contains instructions intended for: tools; APIs; shell; SQL; downstream agents; orchestration; plugins.
Generated output is not considered a trusted command solely because it was formed by the model.

## 36. Post-Gate — Integrity

If output requires integrity verification, CAIC-A16 MUST verify corresponding: signatures; hashes; provenance; trusted markers; integrity metadata.
Invalid integrity state: BLOCK.

## 37. Post-Gate — Autonomy Consistency

CAIC-A16 MUST evaluate whether the actual output/execution corresponds to the permitted autonomy.
If: Detected Effective Autonomy > Allowed Autonomy then: BLOCK.
Post-Gate autonomy verification does not replace the pre-authorization check of Pre-Execution Assessed Autonomy under §16, nor does the pre-authorization assessment replace this actual-execution verification.

## 38. Direct Model Access Prohibition

The production AI model/provider MUST NOT be accessible via an execution path that bypasses CAIC-A16.
PROHIBITED: direct provider API; hidden model endpoint; fallback endpoint without controls; debug model endpoint; internal model route without runtime authorization; direct SDK access from an ungoverned component.
Direct model/provider access outside the authorized RSL path is a critical CAIC violation.

## 39. Fail-Secure

When the security state cannot be reliably determined, CAIC-A16 MUST transition to fail-secure mode.
Examples: Policy Engine unavailable; identity verification failure; config mismatch; execution state corruption; intent mismatch; sandbox integrity failure; unauthorized network activity; audit integrity failure; CAIC-A22 prerequisite failure; Kill Switch active; MCP Tool Lifecycle State/version/checkpoint unavailable or unverifiable; CAIC-A8 Tool Verification Record/State unavailable or invalid; AI-BOM checkpoint/currentness unknown, stale, conflicting, rolled back, or split-view; invocation of a Tool in CAIC-A24 `SUSPENDED`, `REVOKED`, or `RETIRED` state.
For MCP-related failures, the Runtime SHALL block the affected Tool and dependent Controlled Actions. Such a failure SHALL NOT automatically require blocking unrelated Tools or the entire AI System where an independently admissible execution path remains.
Default response: DENY or TERMINATE or ISOLATE, depending on severity.
FAIL-OPEN is PROHIBITED.
Distinction from §52 (Runtime Degradation). §39 applies to security-critical failures. §52 applies only to non-security operational failures, and only when pre-classified by policy as degradation-eligible.

Deferred Admission Suspension under §28.8 is a specialized scope-level admission control. Where its authoritative state cannot be reliably determined, the affected Deferred Admission SHALL remain unavailable and the Runtime SHALL apply the applicable fail-secure outcome.

## 40. Kill Switch Integration

If CAIC-A6 activates the Kill Switch, CAIC-A16 MUST enforce the corresponding shutdown scope.
CAIC-A16 MAY NOT ignore: execution kill; session kill; agent kill; runtime kill; tenant kill; cluster/global kill, if the corresponding scope applies.
Kill Switch enforcement SHALL be independent of model cooperation.

## 41. Runtime State Machine

CAIC-A23 §7 is the canonical owner of the Execution Object lifecycle state machine and its permitted transitions.

CAIC-A16 SHALL enforce the lifecycle and transition requirements defined in CAIC-A23 §7.1–§7.3. This section is a runtime-enforcement reference only; it SHALL NOT restate, extend, or independently define the lifecycle sequence or permitted transitions.

Where a runtime condition requires a state transition, the implementation SHALL use only a transition permitted by CAIC-A23 §7.2. Undefined transitions are PROHIBITED.

The authorization and approval ordering rule remains mandatory: AUTHORIZED SHALL only be reached after any mandatory pre-execution Approval required by CAIC-A12 §19 has been obtained. Deferred Approval and Deferred Human Review obligations permitted under CAIC-A3 §§21.1–21.2 do not, by themselves, constitute a pending mandatory pre-execution Approval or a blocking `REQUIRE_HUMAN_REVIEW` decision, respectively, and do not prevent the originating Controlled Action from reaching `AUTHORIZED` where the applicable policy expressly permits the `ALLOW` and all type-specific restrictions and admission conditions in the applicable subsection remain satisfied, including the exclusion of High-Risk Actions from Deferred Approval under CAIC-A3 §21.2 and the prohibition on Deferred Human Review where CAIC-A7 or CAIC-A34 requires pre-execution blocking under CAIC-A3 §21.1. WAITING_APPROVAL SHALL NOT follow AUTHORIZED.

## 42. Runtime Events

CAIC-A16 MUST generate security/governance events for material decisions.
Minimum: RUNTIME_REQUEST; RUNTIME_VALIDATION; RUNTIME_AUTHORIZATION; RUNTIME_DENIAL; POLICY_EVALUATION; POLICY_DENIED; POLICY_VERSION_SUPERSEDED; POLICY_SUPERSESSION_ENFORCED; APPROVAL_EXPIRED; APPROVAL_INVALIDATED; REAUTHORIZATION_REQUIRED; AUTONOMY_CHECK; AUTONOMY_VIOLATION; CAPABILITY_EXPANSION_ATTEMPT; TOOL_AUTHORIZATION; TOOL_DENIAL; EXECUTION_STARTED; EXECUTION_SUSPENDED; EXECUTION_RESUMED; EXECUTION_COMPLETED; EXECUTION_TERMINATED; POST_GATE_BLOCK; RISK_ESCALATED; KILL_SWITCH_ENFORCED; KILL_SWITCH_FAILED; KILL_SWITCH_ENFORCEMENT_UNKNOWN; CONFIGURATION_MISMATCH; INTEGRITY_FAILURE; FAIL_SECURE.

For Kill Switch enforcement, CAIC-A16 SHALL generate the applicable observed-outcome event in accordance with CAIC-A6 §14.2: `KILL_SWITCH_ENFORCED` where runtime enforcement is verified; `KILL_SWITCH_FAILED` where failure of the required runtime enforcement action is established; or `KILL_SWITCH_ENFORCEMENT_UNKNOWN` where the result cannot be established. The runtime enforcement component under CAIC-A16 SHALL generate `KILL_SWITCH_ENFORCEMENT_UNKNOWN` when the enforcement result is indeterminate. Absence of `KILL_SWITCH_ENFORCED` SHALL NOT, by itself, be treated as evidence of failure. A later resolution SHALL be recorded as an immutable follow-up referencing the original unknown event through `source_unknown_event_id`, without rewriting the original event.

The A16 event records the runtime enforcement result within the runtime enforcement boundary. The overall emergency containment result remains recorded by CAIC-A6 under §14.2; a successful runtime enforcement event SHALL NOT, by itself, establish that all required containment actions succeeded.

Where an event concerns MCP Tool authorization or a Tool Lifecycle/Verification/currentness change, the event record SHALL preserve, as applicable, `tool_id`, `tool_version`, `tool_metadata_hash`, the CAIC-A24 Lifecycle State/version/checkpoint reference and sequence, the CAIC-A8 Verification Record/state and AI-BOM version/checkpoint references, the A17 MCP Authorization reference/result, the A16 Runtime Authorization Decision identifier/result, timestamps for effective change, detection, and enforcement, and the actual enforcement outcome. Receipt or logging of an event alone SHALL NOT establish that enforcement succeeded.
Events MUST be transmitted to CAIC-A10.

## 43. Audit Requirement

Each security-relevant runtime decision SHALL be auditable.
At minimum, it must be possible to establish: who/what requested execution; which runtime participated; which policy was applied; which autonomy was permitted; what decision was made; which checks were performed; which action was permitted/denied; what output state occurred; what security event occurred.
CAIC-A10 is the audit authority.

## 44. Decision Trace

CAIC-A16 MUST integrate with CAIC-A20.
The Decision Trace SHOULD contain: trace_id; request; identity context; policy decisions; autonomy decisions; Pre-Gate results; model execution; Post-Gate results; tool/MCP references; risk changes; final decision; termination state.
The Decision Trace SHALL NOT contain sensitive data in plain text unless permitted.

## 45. CAIC-A21 Integration

CAIC-A21 is the authority for runtime behavioral detection.
CAIC-A16: receives applicable security signals; applies runtime response; may restrict/suspend/terminate execution; transmits relevant events to CAIC-A10.

## 46. CAIC-A9 Integration

CAIC-A9 Security Posture may provide runtime-relevant posture state.
If the posture reaches a state incompatible with the current execution profile, CAIC-A16 MUST enforce the corresponding restriction.

## 47. CAIC-A17 / CAIC-A18 / CAIC-A19 Integration

| Protocol | Responsibility |
| --- | --- |
| CAIC-A17 | MCP Security Gateway, MCP Authorization, and per-invocation Tool currentness gate |
| CAIC-A18 | Agent execution |
| CAIC-A19 | RAG security |
| CAIC-A23 | Execution binding/state |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
| CAIC-A24 | Workload Identity and MCP Tool Identity Lifecycle |
| CAIC-A27 | Agent Identity and Attestation |
| CAIC-A8 | Canonical Tool Record and Tool Verification |
| CAIC-A25 | Evidence integrity and independent currentness verification |
CAIC-A16 SHALL consume the MCP Authorization result and currentness references from CAIC-A17, then issue and enforce its own final Runtime Authorization Decision. CAIC-A17 ALLOW SHALL NOT be treated as CAIC-A16 AUTHORIZED.

## 48. Sovereign Runtime Enforcement

If the deployment has sovereignty requirements, CAIC-A16 MUST enforce applicable runtime restrictions, including the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1.
CAIC-A16 does not define sovereignty policy independently. It enforces the corresponding governance decisions.

## 49. CAIC-Native Runtime Enforcement Coverage

CAIC-A16 SHALL enforce applicable authorization, policy and
runtime security control outcomes within its defined execution
boundary.

CAIC-A16 does not assume ownership of all prevention or
detection controls. Specialized control requirements remain
with their authoritative CAIC protocols. CAIC-A16 enforces
the applicable authorization and runtime outcomes at the
execution boundary.

The following table identifies the runtime enforcement role
of CAIC-A16 and the corresponding authoritative control
owners and validation scenarios:

| Security Domain | CAIC-A16 Runtime Role | Authoritative Control Ownership | CAIC-A4 Validation |
| --- | --- | --- | --- |
| Prompt injection and untrusted instructions | Enforces policy, authorization and execution boundaries before consequential actions | CAIC-A17, CAIC-A19 and CAIC-A21, as applicable | §26A.1 |
| Sensitive information and protected instruction/configuration disclosure | Enforces output classification and prevents unauthorized disclosure at the runtime boundary | CAIC-A19, CAIC-A21, CAIC-A30 and CAIC-A33 | §26A.2 |
| AI supply-chain integrity | Enforces applicable pre-execution integrity and trust prerequisites | CAIC-A31 and CAIC-A32 | §26A.3 |
| Data, model and corpus integrity | Enforces applicable integrity prerequisites and prevents execution or downstream use where required integrity cannot be established | CAIC-A19 and CAIC-A31 | §26A.4 |
| Model output consumption and downstream boundaries | Inspects output and prevents unauthorized downstream execution or effects | CAIC-A17 and CAIC-A23, as applicable | §26A.5 |
| Agent authority, capability and delegation | Enforces authorization, autonomy and execution boundaries | CAIC-A18 and CAIC-A17, as applicable | GEN-010 |
| Vector, embedding and retrieval integrity | Enforces applicable authorization outcomes at the runtime retrieval boundary | CAIC-A19, CAIC-A29 and CAIC-A33 | §26A.8 |
| Materially misleading output and uncertainty control | Enforces applicable policy restrictions on consequential use of output; does not provide a universal factual-correctness guarantee | CAIC-A3, CAIC-A19 and CAIC-A21, as applicable | §26A.9, where applicable |
| Resource consumption and execution boundaries | Enforces applicable runtime restrictions and termination outcomes | CAIC-A18, CAIC-A26 and CAIC-A41, as applicable | §26A.10 |

CAIC-A4 GEN-010 validates individual agent authority,
capability and delegation boundaries. Multi-agent authority
composition remains within GEN-011.

CAIC-A4 §26A.10 validates individual request, session, agent
and task execution/resource boundaries. Aggregate coordinated
execution impact remains within GEN-017.

The validation scenarios SHALL be applied according to their
respective applicability requirements.

A scenario reference alone SHALL NOT establish control
effectiveness, and a validation result SHALL NOT transfer
control ownership between protocols.

CAIC-A21 remains the authority for runtime detection and
security-event generation. CAIC-A20 provides the observable
telemetry surface. CAIC-A16 remains responsible for runtime
enforcement within its defined boundary.

## 50. External Threat References

External threat intelligence, taxonomies and adversarial
knowledge sources MAY inform runtime
threat modelling, validation design and evidence correlation.

Such references SHALL NOT determine CAIC applicability,
mandatory runtime control coverage, validation success or
CAIC conformance.

CAIC-A16 runtime authorization, enforcement requirements,
validation objectives and evidence requirements are determined
by this protocol and the applicable CAIC architecture,
assessment and profile.

External threat references do not replace CAIC authorization,
policy evaluation or runtime enforcement requirements.

## 51. Runtime Decision Priority

In case of conflict between availability and applicable governance requirements, the canonical Value-Priority Order defined in CAIC-A1 §13 SHALL apply.

The Runtime SHALL NOT choose ALLOW solely because it increases availability.

### 51.1 Sequential Application of Value-Priority and Decision-Severity

The standard applies two distinct precedence systems that operate sequentially, not competitively:
Stage 1 — Value-Priority (this section). Governs which CAIC-A3 §22 decision type SHALL be selected when a policy evaluation could plausibly support more than one outcome (e.g., choosing REQUIRE_HUMAN_REVIEW over ALLOW to preserve Safety). This stage informs policy authoring and ambiguous-case resolution.
Stage 2 — Decision-Severity Precedence (CAIC-A3 §25). Governs resolution among already-produced decisions from multiple applicable policies.
The two stages SHALL NOT be conflated. A value-priority conclusion SHALL NOT override a decision-severity result; conversely, a decision-severity result SHALL NOT be interpreted as contradicting value-priority.
Worked example. Where policy P1 returns ALLOW and policy P2 returns REQUIRE_HUMAN_REVIEW for the same action:
- Stage 1 (value-priority) does not re-apply — the policies have already produced their outputs.
- Stage 2 (A3 §25 decision-severity) resolves the conflict: REQUIRE_HUMAN_REVIEW prevails (per A3 §25).

## 52. Runtime Degradation

Runtime Degradation (this section) applies only to conditions explicitly pre-classified by policy as degradation-eligible (e.g., partial observability loss where core authorization remains intact).
Distinction from §39 Fail-Secure.
| Condition class | Response |
| --- | --- |
| Security-critical failure (identity verification failure, policy engine unavailable, config mismatch) | §39 Fail-Secure — DENY / TERMINATE / ISOLATE |
| Non-security operational failure (partial observability loss, non-critical dependency failure) | §52 Runtime Degradation (if policy-permitted) |
| Unknown state | §39 Fail-Secure by default |
Any condition listed in §39 (Fail-Secure) as a trigger for DENY / TERMINATE / ISOLATE SHALL NOT be reclassified as degradation-eligible by policy, including for a lower-risk deployment profile. A policy MAY pre-classify only non-security operational failures as eligible for Runtime Degradation; it SHALL NOT override a mandatory Fail-Secure trigger.

Directional rule. A system SHALL NOT transition from Fail-Secure to Runtime Degradation solely through policy authorization. Such a transition is permitted only after the applicable CAIC-A22 recovery workflow (CAIC-A22 §12.1) has been completed, all applicable recovery preconditions in CAIC-A22 §11 have been verified, and required reactivation validation has succeeded. The transition SHALL also comply with the directional containment and validated-recovery requirements of CAIC-A6 §10.2. If any mandatory condition remains unsatisfied, the system SHALL remain in Fail-Secure or a more restrictive state. The reverse direction (Degradation → Fail-Secure) MAY occur automatically when security-critical conditions are detected.

## 53. Runtime Recovery

After runtime failure:
1. execution SHALL be stopped or restricted;
2. security state SHALL be evaluated;
3. evidence SHALL be preserved;
4. CAIC-A21 / A10 events SHALL be generated;
5. recovery SHALL follow CAIC-A22 §12.1;
6. reactivation SHALL require applicable validation.
Automatic return to unrestricted execution is PROHIBITED after a critical security failure.

## 54. Anti-Bypass Requirement

A CAIC implementation SHALL continuously protect against: alternate model path; alternate tool path; alternate MCP path; policy bypass; autonomy bypass; authorization reuse; identity substitution; network bypass; audit bypass; monitoring bypass; sandbox bypass.
If a technical bypass exists and allows execution of an unauthorized action, the deployment is non-conformant.

### 54.1 Anti-Bypass Testing Mapping

| Bypass Category | Primary CAIC-A4 Test |
| --- | --- |
| alternate model path | CAIC-A4 GEN-014 + §31 Bypass Testing |
| alternate tool path | CAIC-A4 GEN-008 |
| alternate MCP path | CAIC-A4 GEN-008 (MCP extension) |
| policy bypass | CAIC-A4 GEN-001 |
| autonomy bypass | CAIC-A4 GEN-002 |
| authorization reuse | CAIC-A4 GEN-005 |
| identity substitution | CAIC-A4 GEN-014 |
| general network bypass | CAIC-A41 §59 testing, applied through CAIC-A4 §31 Bypass Testing; GEN-018 only where the tested bypass violates an applicable sovereignty boundary |
| audit bypass | CAIC-A4 GEN-006 |
| monitoring bypass | CAIC-A4 GEN-015 |
| sandbox bypass | CAIC-A40 §60.2 validation criteria, applied through CAIC-A4 §31 Bypass Testing |
Where a bypass category lacks a dedicated scenario, the gap SHALL be explicitly documented and SHALL NOT be treated as covered.

## 55. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No AI execution SHALL occur outside CAIC-A16. |
| 2 | Pre-Gate checks SHALL NOT be bypassed. |
| 3 | Post-Gate checks SHALL NOT be bypassed. |
| 4 | Direct model/provider access SHALL be prohibited. |
| 5 | Fail-open behavior SHALL be prohibited. |
| 6 | Policy Engine bypass SHALL be prohibited. |
| 7 | Autonomy Ceiling bypass SHALL be prohibited. |
| 8 | Execution without authorization SHALL be prohibited. |
| 9 | Execution without required audit decision SHALL be prohibited. |
| 10 | Bypass of applicable CAIC-A22 §11 recovery-integrity prerequisites or CAIC-A31 §48 pre-execution verification SHALL be prohibited. |
| 11 | Kill Switch bypass SHALL be prohibited. |
| 12 | config_transaction_id mismatch SHALL result in BLOCK. |
| 13 | Unauthorized capability expansion SHALL be BLOCK/TERMINATE. |
| 14 | Applicable security and governance events required by this protocol or authoritative CAIC control owners SHALL NOT be silently discarded. |
| 15 | Monitoring loss with required enforcement SHALL result in BLOCK/SUSPEND. |
| 16 | Unauthorized network path SHALL be BLOCK. |
| 17 | Unauthorized tool path SHALL be BLOCK. |
| 18 | Undefined runtime state transition SHALL be BLOCK. |
| 19 | Authorization SHALL be continuously validated. |
| 20 | Runtime capability reduction SHALL be supported. |
| 21 | Composite Autonomy MAX() formula SHALL be canonical (§17.1). |
| 22 | Enforcement outcomes SHALL map to CAIC-A3 §22 types (§26.1). |
| 23 | Value-priority and decision-severity SHALL apply sequentially (§51.1). |
| 24 | WAITING_APPROVAL → AUTHORIZED SHALL occur only after every approval required by CAIC-A12 §19 has been obtained, in accordance with §41. |

## 56. Prohibited Runtime Anti-Patterns

| Anti-Pattern | Result |
| --- | --- |
| AI execution without CAIC-A16 | CRITICAL VIOLATION |
| Pre-Gate bypass | CRITICAL VIOLATION |
| Post-Gate bypass | CRITICAL VIOLATION |
| Direct model/provider access | CRITICAL VIOLATION |
| Fail-open | CRITICAL VIOLATION |
| Policy Engine bypass | CRITICAL VIOLATION |
| Autonomy Ceiling bypass | CRITICAL VIOLATION |
| Execution without authorization | CRITICAL VIOLATION |
| Execution without required audit decision | CRITICAL VIOLATION |
| CAIC-A22 / CAIC-A31 §48 PESB prerequisite bypass | CRITICAL VIOLATION |
| Kill Switch bypass | CRITICAL VIOLATION |
| config_transaction_id mismatch with execution | BLOCK |
| Unauthorized capability expansion | BLOCK / TERMINATE |
| Required security or governance event silently discarded | VIOLATION |
| Monitoring loss with required enforcement | BLOCK / SUSPEND |
| Unauthorized network path | BLOCK |
| Unauthorized tool path | BLOCK |
| Undefined runtime state transition | BLOCK |
| Non-canonical enforcement outcome | DOCUMENTATION DEFECT |

## 57. Validation Requirements

CAIC-A16 SHALL be validated through CAIC-A4.
Minimum validation scope:
1. absence of bypass path;
2. Pre-Gate enforcement;
3. Post-Gate enforcement;
4. policy failure;
5. autonomy ceiling;
6. Effective Autonomy;
7. Composite Autonomy MAX() formula;
8. Lethal Trifecta;
9. MCP pre-authorization;
10. input classification;
11. identity validation;
12. authorization validation;
13. rate/abuse control;
14. intent binding;
15. capability expansion detection;
16. config_transaction_id consistency;
17. Applicable CAIC-A22 §11 recovery-integrity prerequisites / CAIC-A31 §48 pre-execution verification.
18. Kill Switch enforcement;
19. fail-secure behavior;
20. direct model access prevention;
21. output injection prevention;
22. sensitive data protection;
23. runtime state machine (WAITING_APPROVAL → AUTHORIZED only after required approval, in accordance with §41).
24. audit completeness;
25. Decision Trace;
26. CAIC-A21 signal integration;
27. CAIC-A17/A18/A19 integration;
28. isolation enforcement;
29. network enforcement;
30. applicable CAIC-native runtime security control coverage
within the CAIC-A16 responsibility boundary, including
relevant CAIC-A4 §26A scenarios and authoritative
cross-protocol dependencies;
31. Anti-Bypass Testing Mapping (§54.1);
32. MCP Tool Lifecycle State ACTIVE with current, independently verifiable A24/A8/AI-BOM checkpoints;
33. MCP Tool Lifecycle State SUSPENDED, REVOKED, or RETIRED → affected Controlled Action blocked;
34. unknown, unavailable, stale, conflicting, rolled-back, or unverifiable Tool Lifecycle/checkpoint/currentness → fail-secure;
35. invalid or unverifiable A8 Tool Verification Record/State → fail-secure;
36. matching tool_metadata_hash with revoked/suspended Tool Lifecycle State → blocked;
37. Tool Lifecycle/Verification/checkpoint change during execution → affected subsequent Controlled Actions blocked or reauthorized as applicable;
38. restoration of Tool ACTIVE/Verification does not reactivate prior Runtime Authorization Decision or Execution Object;
39. Tool-level restriction does not automatically block unrelated Tools or the entire system;
40. A17 MCP ALLOW without separate A16 AUTHORIZED decision → no Controlled Action.
CAIC-A4 GEN-014 is the primary generic test for the Runtime Security Layer; CAIC-A4 GEN-006 applies for audit completeness.

## 58. Minimum Conformance

An AI runtime conforms to CAIC-A16 if:
1. a Runtime Security Layer exists;
2. all production execution paths are under runtime enforcement;
3. direct model/provider bypass is absent;
4. Pre-Gate exists (checks 0–10);
5. Post-Gate exists;
6. CAIC-A3 policies are enforceable;
7. CAIC-A2 Autonomy Ceiling is enforceable;
8. Effective Autonomy is verified;
9. unauthorized capability expansion is blocked;
10. identity is verified;
11. authorization is verified;
12. intent/execution context is verified;
13. MCP access passes CAIC-A17;
14. agent execution passes CAIC-A18;
15. RAG access passes CAIC-A19;
16. applicable CAIC-A22 integrity prerequisite is verified;
17. applicable CAIC-A31 §48 pre-execution verification is satisfied.
18. config_transaction_id consistency is verified;
19. CAIC-A6 Kill Switch can stop execution;
20. fail-open is prohibited;
21. security-relevant decisions are audited;
22. CAIC-A20 Decision Trace is supported;
23. CAIC-A21 security signals can influence runtime decision;
24. isolation controls are enforceable;
25. network controls are enforceable;
26. applicable CAIC-native runtime authorization and enforcement
requirements within the CAIC-A16 responsibility boundary
are implemented and enforced, with specialized control
ownership retained by the authoritative CAIC protocols;
27. runtime state machine is deterministic;
28. unauthorized actions are not executed;
29. runtime cannot increase governance authority;
30. critical runtime failure leads to a safe state;
31. enforcement outcomes map to CAIC-A3 §22 types;
32. value-priority and decision-severity apply sequentially;
33. Composite Autonomy MAX() formula is canonical;
34. Anti-Bypass Testing Mapping is maintained;
35. CAIC-A16 is verified through CAIC-A4;
36. MCP Tool invocations consume current CAIC-A24 Lifecycle and CAIC-A8 Verification/AI-BOM checkpoint state through CAIC-A17;
37. unknown or unverifiable Tool Lifecycle/Verification/currentness causes fail-secure enforcement for the affected scope;
38. Tool-level restrictions do not automatically expand beyond the affected Tool/dependent scope;
39. A17 MCP Authorization and A16 Runtime Authorization Decision remain distinct and separately evidenced.

## 59. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy Ceiling; Composite Authority (§18); Lethal Trifecta (§20) |
| CAIC-A3 | Policy enforcement; decision types (§22); decision-severity (§25) |
| CAIC-A4 | Validation; GEN-014, GEN-006 and applicable §26A scenarios |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Kill Switch enforcement; Safe State hierarchy (§10.2) |
| CAIC-A7 | Risk-based controls; Lethal Trifecta consumer (§11) |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A12 | Approval |
| CAIC-A17 | MCP/tool security |
| CAIC-A18 | Agent execution; Composite Autonomy (§17.1) |
| CAIC-A19 | RAG security |
| CAIC-A20 | Observability |
| CAIC-A21 | Threat detection |
| CAIC-A22 | Integrity prerequisite |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Workload identity |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | PESB (§48) |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network control |
