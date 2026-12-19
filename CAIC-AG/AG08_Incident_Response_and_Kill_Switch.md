# CAIC-AG8 — Incident Response & Kill Switch

Document: CAIC-AG8 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A6, A18, A35

## 1. Purpose
CAIC-AG8 specializes incident response and kill switch: agent kill levels, delegation revocation, multi-agent containment, local endpoint containment, cross-cloud propagation, autonomous containment, granular permission revocation, unified stop control, hardware-isolated enforcement, closed-loop remediation, oversight tampering response, and control degradation containment.

## 2. Scope
> **Requirement level:** **MUST** · **Applies to:** all

AG8 applies to all controlled agents. The applicable sections depend on Agent Class per the markers in each section.

AG8 covers:

the kill switch and its propagation through the delegation tree and orchestration scope;

revocation of delegation chains and credentials;

containment of agents, sessions, permission scopes, and tenants;

incident categories specific to agents (including oversight tampering and control degradation);

autonomous containment and its triggers;

recovery and re-attestation.

AG8 does not replace A6 (Kill Switch), A35 (Incident Response) or A22 (Runtime Recovery). It specializes them for agents.

## 3. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** all

A6, A18 and A35 remain authoritative. AG8 **SHALL NOT** weaken A-requirements.

A6 Kill Switch authority takes priority over all AG8 mechanisms. Emergency enforcement **SHALL NOT** be delayed by AG8 workflows.

A35 Incident Response governs the broader incident lifecycle. AG8 defines agent-specific incident categories and containment semantics; A35 governs triage, investigation, remediation, and closure.

A22 Runtime Recovery governs technical recovery after incident. AG8 defines the preconditions and triggers that recovery must respect.

## 4. Agent Kill Levels
> **Requirement level:** **MUST** · **Applies to:** per level

AG8 defines six kill levels. Each level determines scope and effect. A kill command **SHALL** identify its intended scope; a narrower level **SHALL NOT** silently expand into a broader identity or tenant shutdown.

| ID | Name | Scope | Requirement | Applies To |
| --- | --- | --- | --- | --- |
| AG-K1 | Agent Kill | One agent: terminate that agent's executions; freeze its session state; revoke delegation chains and authority issued by that agent; prevent use of credentials bound to those chains | **MUST** | all |
| AG-K2 | Session Kill | All executions in the identified session: terminate active executions where possible; drop queued executions; block pending actions in that session; revoke session-bound authority | **MUST** | all |
| AG-K2.5 | Permission Revocation | Specific permissions or credentials: revoke without terminating the agent; agent continues at reduced authority | **SHOULD** | AG-C3+ |
| AG-K3 | Delegation Tree Kill | The identified agent and its complete descendant delegation tree: terminate descendant executions within that tree; revoke the complete chain; suspend identities only where those identities are dedicated to, or technically inseparable from, the revoked tree | **MUST** | AG-C3+ |
| AG-K4 | Orchestration Kill | Full Orchestration Map: terminate affected participants and orchestrations within the declared orchestration scope; revoke shared resources and credentials that are in scope | **MUST** | AG-C4+ |
| AG-K5 | Tenant Agent Kill | All agents of a tenant: terminate tenant agents; revoke tenant-scoped credentials; isolate tenant network scope | **MUST** | all |
| AG-K6 | Fleet Kill | All agents in an explicitly identified environment, fleet, or other declared fleet scope; single signed command; per-agent audit; propagation verified across environments | **SHOULD** | AG-C4+ |

Local execution termination and verification:

A kill or cancellation request **SHALL NOT** be treated as proof of termination. The implementation **SHALL** independently verify that the targeted execution has stopped and that no further in-scope actions can proceed under the revoked execution authority. Where termination cannot be confirmed, the outcome **SHALL** be recorded as PARTIALLY_CONTAINED or UNKNOWN, as applicable, and the relevant containment measures **SHALL** remain in effect until the execution state is resolved.

**Independent Operator Stop Path**

The operator emergency-stop mechanism **SHALL** be executable independently of the agent's model context, instruction hierarchy, message queue, and tool-execution loop. Its operation **SHALL NOT** depend on the agent interpreting, acknowledging, or complying with a natural-language instruction.

The stop request **SHALL** be processed by an enforcement component outside the agent's execution authority. Where the primary interaction channel cannot provide this independence, an authenticated alternative control path **SHALL** be available to the authorized operator.

The system **SHALL** verify termination and prevent further in-scope actions under the revoked execution authority in accordance with this section.

Level rules:

AG-K1 through AG-K5 are **MUST** for their Applies-To classes.

AG-K1 **SHALL** revoke the affected agent's delegated authority and chain-bound credentials. It **SHALL NOT**, solely because an agent is a parent, suspend an independently valid sub-agent identity or terminate unrelated work. Descendant executions that depend on the revoked parent chain **SHALL** be denied or terminated.

AG-K2 **SHALL** be limited to the identified session. A sub-agent with independent identity and execution authority **SHALL NOT** be suspended merely because it participated in the same parent agent's other sessions.

AG-K3 **SHALL** cover the complete descendant delegation tree, not merely the direct children. It **SHALL** revoke authority derived from the affected tree. Identity suspension **SHALL** be limited to identities dedicated to, or technically inseparable from, that tree; independently authorized identities remain subject to evidence-based assessment.

AG-K2.5 (Permission Revocation) is a granular authority-revocation mechanism, not a kill level and not a replacement for AG-K1 or AG-K3.

AG-K5 is tenant-scoped. AG-K6 is an explicitly declared fleet/environment scope and **SHALL NOT** be interpreted as a tenant-wide kill unless that is the selected scope. The two levels are not interchangeable.

AG-K6 is **SHOULD** at AG-C4+ under the baseline profile. Where the Extended Profile applies, AG-K6 **SHALL** be **MUST** for AG-C6, AG-C7, CRITICAL and Regulated High-Assurance deployments, in accordance with CAIC-AG-Extended §§2 and 5.

Every kill level **SHALL** be attributable (who/what initiated), auditable (A10), and evidence-preserving (A25).

When the result of a kill operation under this protocol is established, the system **SHALL** generate AGENT_KILLED with an outcome field set to CONTAINED, PARTIALLY_CONTAINED, or UNKNOWN, using the outcome semantics defined in §7; the outcome **SHALL** be included in the AG7 §11 notification. A kill or cancellation request, command delivery, or acknowledgement alone **SHALL NOT** generate this event.

AGENT_KILLED and LOCAL_AGENT_CONTAINED report different aspects of the same result. When a kill operation affects a local execution boundary and the applicable containment result is verified as CONTAINED, both events **SHALL** be generated with distinct event identities.

## 5. Delegation Revocation
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

On AG-K1, AG-K3, AG-K4, AG-K5 or AG-K6, and on AG-K2 where delegated work within the killed session is in scope, the system **SHALL**:

revoke all delegation chains and delegated authority issued by the affected agent within the kill scope;

revoke or invalidate credentials whose authority is derived from those chains;

terminate active MCP sessions associated with the affected agent or affected delegation scope;

block pending actions that rely on revoked authority;

revoke all task-scoped credentials (**AG3 §6.3**);

revoke all per-hop credentials held by the affected delegation chain (**AG3 §6.1**).

Revocation **SHALL** prevent new consequential actions using stale or revoked authority. Enforcement points **SHALL** check a current revocation/fencing state, or an equivalently reliable mechanism, before accepting a protected action. A stale, unavailable, or unverifiable revocation state **SHALL** fail closed for the affected authority.

Implementations **SHALL** define and document a bounded propagation objective appropriate to their architecture and risk. The objective **SHALL** identify the start and completion events, enforcement points, measurement method, and behavior during partial connectivity. A universal 100 ms completion deadline is not imposed by this profile; systems **SHALL NOT** use that clarification to permit stale authority to authorize actions.

Revocation **SHALL** be verified — not merely issued. Verification **SHALL** establish, at the relevant enforcement boundaries, that:

the affected delegation chain cannot authorize new actions;

identities or sessions relying exclusively on the revoked chain cannot authenticate or act under that authority;

credentials bound to the revoked chain cannot be used for subsequent protected actions.

Where an enforcement point cannot be reached or verification cannot be completed, the result **SHALL** be recorded as PARTIALLY_CONTAINED or UNKNOWN, not as successful revocation.

The intent manifests (**AG3 §6.5**) of the revoked chain **SHALL** be preserved as evidence, even after revocation.


**Informative cross-enforcement-point guidance:** Where more than one enforcement point can accept a credential or delegated authority, implementations SHOULD keep revocation decisions consistent across all applicable points. A deployment MAY use a shared authoritative status source, authenticated revocation notifications, cache invalidation, or another architecture-appropriate mechanism to distribute status changes. Notifications and events can accelerate propagation but do not replace each enforcement point's required verification of current status before accepting a protected action. The authoritative source, freshness behavior and propagation objective should be consistent with AG3 §4.5 and the measurable objective in this section. No particular event bus, event name, status-list format or A-series component is mandated by this guidance.

## 6. Multi-Agent Containment
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

When an agent is compromised, containment scope **SHALL** be determined by the Orchestration Map (**AG4 §4**) and Agent Map (**AG0 §6**).

The scope **SHALL** be determined from the currently active Orchestration Map and Agent Map together with the snapshots against which any in-scope in-flight execution was authorized under **AG4 §4**. A participant present only in such a snapshot remains within the scope of containment verification and authority fencing until its execution is confirmed stopped, any required containment is confirmed, and its authority and credentials are verified as unusable, consistent with the containment preconditions in **AG8 §16**; its presence alone **SHALL NOT** require automatic stop of independently authorized execution. Snapshots of completed or terminated executions **SHALL NOT**, solely by virtue of their historical association, extend the containment scope; other evidence of pending effects, retained authority, or unrevoked shared credentials **SHALL** remain admissible as separate grounds for including a former participant in the scope.

Where the applicable map version or its completeness cannot be established, or where the Orchestration Map and Agent Map are in an inconsistent state relative to each other, the broader known protective scope **SHALL** be used for verification and authority-fencing purposes until the applicable map versions and their consistency are verified. Consistent with the limitation below, a broader verification scope **SHALL NOT** by itself require containment action against agents that remain independently authorized and unrelated by available evidence.

Containment **SHALL** include:

sibling agents that share the same orchestration scope — reassessed and contained if evidence of compromise or collusion;

shared resources (memory, tools, credentials, network) — evaluated for cross-agent leakage; contained if evidence of contamination;

shared credentials — revoked if they were accessible to the compromised agent;

shared memory — quarantined if the compromised agent had write access.

Where a shared resource or shared-state channel is used to continue, relay, or circumvent revoked authority or restricted cross-agent communication, the affected access paths and communication capabilities **SHALL** be blocked, revoked, or isolated to the extent necessary to prevent continuation of the unauthorized activity. Unaffected agents and independently authorized uses **SHALL** remain available where they can be safely separated. The containment action and its verification **SHALL** be attributable and evidenced.

Containment **SHALL NOT** automatically extend to unrelated agents outside the orchestration scope without evidence. Over-containment (killing healthy agents) is as harmful as under-containment (leaving compromised agents). Nothing in this section limits the shared-credential source obligations under AG3 §4.15, which apply from AG-C2+ independently of the class threshold of this section.

## 7. Local Execution Containment
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where local execution can access protected resources, use credentials, invoke tools, or initiate effects and a relevant execution or access boundary is within organizational control

For an in-scope local execution, containment **SHALL** be enforceable independently of the agent and **SHALL NOT** depend on the agent acknowledging, interpreting, or complying with a stop instruction. The enforcement mechanism **SHALL** operate outside the agent's authority and **SHALL** remain effective if the agent is malicious, compromised, unresponsive, or actively resists containment.

Where the organization has effective control over the local execution boundary, containment **SHALL** be capable of stopping or disabling the affected process/workload and its in-scope descendants, including child processes, workers, and sub-agents whose execution or authority derives from the affected context. Independently authorized processes or sub-agent identities **SHALL** be assessed under §6 and **SHALL NOT** be indiscriminately terminated solely because they share a host or parent process.

Local containment **SHALL** also address authority that can outlive the process. For every class to which this section applies, credentials, tokens, sessions, delegated authority, and pending actions associated with the affected execution context **SHALL** be revoked, invalidated, fenced, or otherwise prevented from producing further protected effects, in accordance with A30, A6, and **AG8 §§4–5** as applicable. The AG-C3+ applicability of §5 **SHALL NOT** be interpreted to remove the local containment obligation for AG-C2+ under this section. Stopping a process **SHALL NOT**, by itself, be treated as proof that its credentials, sessions, or asynchronous effect paths are unusable.

The implementation **SHALL** independently verify, using evidence not supplied solely by the agent, that the in-scope local execution has stopped or is prevented from continuing protected actions, and that the applicable authority and access paths have been revoked, fenced, or otherwise rendered unusable. A stop request, command-delivery acknowledgement, process self-report, or credential-revocation request alone **SHALL NOT** establish successful containment.

A bounded local containment objective **SHALL** be defined in policy according to Agent Class, operation risk, potential impact, and the organization's actual control over the endpoint. It **SHALL** specify a maximum elapsed time from the containment trigger to enforcement, a separate verification deadline where practicable, the start and completion events, measurement method, and behavior when the endpoint or an enforcement point is unavailable. The deadlines **SHALL** be proportionate to the risk and potential impact of the affected operation and **SHALL** be measurable and auditable. Missing a deadline **SHALL** result in PARTIALLY_CONTAINED or UNKNOWN, as applicable, and continued denial/isolation of the remaining controllable access paths; it **SHALL NOT** be treated as successful containment. No universal numeric time limit or specific endpoint-management product is prescribed.

The implementation **SHALL** use the following outcome semantics:

CONTAINED — the in-scope local execution and its applicable authority/access paths have been independently verified as stopped or unable to perform further protected actions;

PARTIALLY_CONTAINED — one or more required local execution, credential, session, descendant, or access-path controls are confirmed, but at least one remains unverified or unresolved;

UNKNOWN — the implementation cannot establish the actual containment state.

The system **MUST NOT** report CONTAINED while any in-scope process/workload, descendant execution, credential/session, or protected access path remains unverified. Where verification is incomplete, the incident **SHALL** remain open and the remaining CAIC-controlled access paths **SHALL** be denied or isolated to the extent available.

Where the organization does not control the endpoint or cannot stop the local process, it **SHALL** still contain the access paths and authority within its control and **SHALL** report the local process state as PARTIALLY_CONTAINED or UNKNOWN, as applicable. It **SHALL NOT** claim that the endpoint process has stopped. This section does not require remote isolation of an entire device, a specific endpoint-management capability, or a particular vendor/platform.

Containment evidence **SHALL** be preserved under A10/A25 and **SHALL** identify the execution_context_ref, affected process/workload and descendants where observable, credential/session revocation results, enforcement points, response objective, verification source and result, unresolved scope, and timestamps. Reactivation **SHALL** follow §16; successful re-attestation alone **SHALL NOT** bypass unresolved containment conditions.

Event LOCAL_AGENT_CONTAINED **SHALL** be generated only when the applicable containment result is verified as CONTAINED. Partial or unknown outcomes **SHALL** be recorded distinctly.

Local containment does not release from runtime/platform containment. If the same agent is also running in the cloud, both environments **SHALL** be contained within the declared scope under §8.

## 8. Cross-Cloud Kill Propagation
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

For multi-cloud agents, the kill trigger **SHALL** be propagated to all known deployment environments within the declared scope:

the Agent Registry (AG1) and Agent Map (AG0) determine the known scope;

propagation **SHALL** use authenticated channels;

propagation **SHALL** be attributable (who/what initiated the propagation);

propagation **SHALL** be auditable (A10);

propagation **SHALL NOT** depend on cooperation of the specific agent.

The system **SHALL** distinguish at least the following propagation outcomes:

CONTAINED — every in-scope environment has positively confirmed enforcement of the required containment;

PARTIALLY_CONTAINED — one or more environments confirmed containment, but at least one in-scope environment is unreachable, failed, or has not confirmed;

UNKNOWN — the system cannot establish which in-scope environments have enforced containment.

A kill request or successful command delivery is not proof of process termination or containment. Verification **SHALL** use available enforcement and runtime evidence. The system **SHALL NOT** report CONTAINED while any in-scope environment remains unverified.

An environment that fails to contain the agent, or whose status remains UNKNOWN, **SHALL** have its affected access paths isolated or denied from the control plane to the extent technically available. The incident **SHALL** remain open for follow-up through A35; the system **SHALL** preserve evidence and identify the unresolved environment. Isolation of a control-plane access path **SHALL NOT** be represented as proof that the workload itself has stopped.

## 9. Agent Incident Categories
> **Requirement level:** **MUST** · **Applies to:** all

AG8 **SHALL** support the following agent-specific incident categories in addition to **A35 §9**:

| Category | Definition | Applies To |
| --- | --- | --- |
| AGENT_COMPROMISE | Agent is compromised (code, identity, model, memory) | all |
| MEMORY_POISONING | Memory has been tampered with (**AG5 §8**) | AG-C4+ |
| TOOL_ESCALATION | Attempt to invoke tool outside ACM (**AG6 §5**) | AG-C2+ |
| TACTIC_SUBSTITUTION | Substantial change of tactic following an enforcement obstacle while the execution pursues the same or a materially related objective (**AG7 §21.4**) | AG-C4+ |
| DELEGATION_ABUSE | Delegation chain abused (amplification, laundering) | AG-C3+ |
| AUTHORITY_ACCUMULATION | Attempt to compose authority (**AG4 §6**) | AG-C4+ |
| ORCHESTRATION_ANOMALY | Orchestration Map inconsistency (**AG4 §4**) | AG-C4+ |
| SHADOW_AGENT | Agent not in Registry or without valid identity (**AG1 §10**) | all |
| ATTESTATION_FAILURE | Attestation failed (**AG3 §5**) | all |
| ACCESS_PACKAGE_VIOLATION | Action outside Access Package (**AG2 §3**) | AG-C2+ |
| JIT_ABUSE | JIT access abused (**AG3 §10**) | AG-C3+ |
| CONDITIONAL_ACCESS_BYPASS | Conditional access bypassed (**AG3 §9**) | AG-C3+ |
| AGENT_MAP_INCONSISTENCY | Agent Map inconsistency (**AG0 §6**) | AG-C3+ |
| MAS_MISCOORDINATION | Multi-agent miscoordination (**AG7 §21.1**) | AG-C4+ |
| MAS_CONFLICT | Multi-agent conflict (**AG7 §21.2**) | AG-C4+ |
| MAS_COLLUSION | Multi-agent collusion (**AG7 §21.3**) | AG-C5+ |
| OVERSIGHT_TAMPERING | Agent attempted to disable, degrade or bypass a supervising control (**AG6 §12.11**) | AG-C2+ / AG-C3+ (indirect) |
| CONTROL_TAMPERED | A control was found in a state inconsistent with approved configuration, with evidence of unauthorized modification (**AG7 §20.1**) | AG-C3+ |
| CONTROL_DEGRADED | A control functions below its declared state, without evidence of tampering (**AG7 §20.1**) | AG-C3+ |
Distinction from AGENT_COMPROMISE: tampering may occur without general compromise (e.g., a misaligned agent attempts to disable monitoring without being externally compromised), and compromise may occur without tampering (e.g., a compromised agent whose actions do not touch control infrastructure). The three categories are distinct.

## 10. Autonomous Containment
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

The system **SHALL** support autonomous containment for critical anomalies. For AG-C2+ events involving attempted oversight tampering, and AG-C3+ control degradation or tampering, the minimum protective response defined below **SHALL** apply even where full autonomous containment under this section is not required.

Autonomous containment means:

detection → immediate quarantine or equivalent isolation of the affected agent from production network scope, tools, and consequential actions, without mandatory human approval;

the containment action is attributable (who/what initiated);

the containment action generates evidence (A10);

the containment action does not replace subsequent governance review;

the containment action is revocable only via authorized recovery (**AG8 §16**, A22).

Minimum protective response below AG-C5:

For AG-C2+ OVERSIGHT_TAMPERING, including an attempt that was blocked, the system **SHALL** preserve evidence, deny the attempted control-bypass action, and prevent further consequential actions through the affected control path until its integrity is assessed. If the attempt was not fully blocked, the affected authority and credentials **SHALL** be revoked or fenced, and the affected agent or execution **SHALL** be isolated to the extent necessary to prevent further tampering.

For AG-C3+ CONTROL_TAMPERED or CONTROL_DEGRADED, the affected control path **SHALL** enter a safe state. New consequential actions that depend on the degraded or tampered control **SHALL** be denied until control integrity or declared operation is restored and verified. If the degradation correlates with additional anomalies or indicates loss of enforcement integrity, containment **SHALL** escalate proportionately; full agent quarantine is required when the risk cannot otherwise be bounded.

These minimum responses do not require indiscriminate suspension of unrelated agents or identities. They **SHALL NOT** delay immediate protective action pending human approval.

Triggers for full autonomous containment (AG-C5+):

| Trigger | Source | Applies To |
| --- | --- | --- |
| Critical anomaly (any cause) exceeding severity threshold | A21 | AG-C5+ |
| MAS_COLLUSION_DETECTED at the applicable confidence/severity threshold | **AG7 §21.3** | AG-C5+ |
| OVERSIGHT_TAMPERING_ATTEMPT not fully blocked, where continued agent operation presents a critical risk | **AG6 §12.11** | AG-C5+ |
| CONTROL_TAMPERED with agent-initiated cause and critical severity | **AG7 §20.1** | AG-C5+ |
| Correlation of two or more anomalies where the combined evidence meets the predetermined critical threshold | **AG5 §8**, **AG4 §6** | AG-C5+ |

Threshold definition:

The severity and confidence thresholds **SHALL** be predetermined by policy and **SHALL NOT** be modifiable by the agent. A weak or uncorroborated signal alone **SHALL NOT** automatically establish compromise or require full-agent quarantine. Human approval **SHALL NOT** delay containment when the predetermined critical threshold is met.

Containment integrity:

Autonomous containment **SHALL** operate independently of agent cooperation. It **SHALL** be executed by an enforcement component that is separate from the agent (**AG6 §12.5**, §12.13) and **SHALL** remain functional if the agent becomes unresponsive or actively resists.

## 11. Granular Permission Revocation
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

AG-K2.5 (Permission Revocation) **SHOULD** be supported as an intermediate level between Session Kill (AG-K2) and Agent Kill (AG-K1).

Use case: suspicious access pattern is detected but does not warrant full termination. Revoking specific permissions reduces the agent's authority without stopping legitimate ongoing work.

Requirements:

the revoked permissions **SHALL** be explicitly identified;

the revocation **SHALL** propagate to all enforcement points (Runtime Gateway, Tool/MCP Gateway, Supervisor);

the agent **SHALL** continue to operate at the reduced authority;

the revocation **SHALL** be attributable and auditable;

the revoked permissions **SHALL NOT** be re-granted without new authorization (A12).

AG-K2.5 does not replace AG-K1 or AG-K3. If the suspicious pattern escalates, the system **SHALL** transition to a higher kill level.

## 12. Automatic Quarantine on Anomaly
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

Automatic quarantine **SHALL** be supported for AG-C5+ when an agent deviation or anomaly meets the predetermined severity/confidence threshold. A deviation signal by itself **SHALL NOT** be treated as proof of compromise or automatically require full-agent quarantine.

For AG-C2+ oversight-tampering attempts and AG-C3+ control degradation/tampering, the minimum protective response in §10 **SHALL** apply according to the applicable class, even when the threshold for full-agent quarantine is not met.

Quarantine conditions:

the agent is isolated from production network scope;

the agent's tool/MCP access is suspended;

the agent's memory is frozen (write-protected), where technically applicable and without destroying forensic evidence;

credentials are revoked or disabled by default. Credentials **MAY** remain valid only where an independently enforced quarantine scope technically prevents their use for any non-quarantine action, resource, or network path. If that restriction cannot be demonstrated, credentials **SHALL** be revoked or disabled;

the quarantine condition and its scope are recorded in the Agent Registry as a containment condition (QUARANTINED), separately from lifecycle_state, including any partial or unconfirmed enforcement state.

When a quarantine condition is established under §12 of this protocol (that is, a quarantine decision has been made and the containment condition has been recorded, irrespective of whether individual enforcement measures are confirmed), the system **SHALL** generate AGENT_QUARANTINED with an outcome field set to CONTAINED, PARTIALLY_CONTAINED, or UNKNOWN, using the outcome semantics defined in §7. The outcome **SHALL** be included in the AG7 §11 notification. Detection of an anomaly alone, a quarantine request, or an enforcement command alone **SHALL NOT** generate this event.

AGENT_QUARANTINED and LOCAL_AGENT_CONTAINED report different aspects of containment. When a quarantine condition affects a local execution boundary and the applicable local containment result is verified as CONTAINED under §7, both events **SHALL** be generated with distinct event identities.

Revocation of quarantine:

Quarantine **SHALL** be revocable only via authorized recovery (**AG8 §16**, A22). An agent **SHALL NOT** exit quarantine automatically, even if the anomaly signal disappears.

## 13. Unified Stop Control
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

For cross-platform deployments, unified stop control **SHOULD** be provided: a single point to stop an agent regardless of platform. Stop **SHALL**:

propagate to all known deployment environments (via **AG8 §8**);

be attributable (who issued the stop);

be auditable;

be verifiable (confirm stop in each environment).

Unified stop control does not replace per-platform kill mechanisms. It is a coordination layer above them.

## 14. Hardware-Isolated Enforcement
> **Requirement level:** **MAY** · **Applies to:** AG-C6+
> **Requirement level:** **MUST** (Extended) · **Applies to:** AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, Regulated High-Assurance

At baseline, hardware-isolated enforcement **MAY** be used for AG-C6+ deployments where the threat model or assurance requirements justify a separate hardware trust boundary. Where the Extended Profile applies, hardware-isolated enforcement **SHALL** be implemented in accordance with **CAIC-AG-Extended §§2, 4.5 and 5**. This includes AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL deployments, and Regulated High-Assurance deployments. It **SHALL** provide:

a separate trust domain (DPU or equivalent);

independent observation of agent behavior;

quarantine or enforcement action within the documented hardware/control-plane response objective;

resistance to bypass through compromised agent code.

The implementation **SHALL** document the hardware boundary, protected enforcement functions, failure behavior, and evidence proving that the boundary is active. Hardware isolation **SHALL** satisfy the independence requirements in **AG6 §12.5** (process separation) and §12.13 (watchdog independence).

This requirement does not make hardware-isolated enforcement universally mandatory for deployments outside the applicable Extended Profile scope.

## 15. Closed-Loop Remediation
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The system **SHALL** support closed-loop remediation: detection → containment → verification → evidence. Remediation is not complete without verification that the anomaly has been removed and evidence preserved.

### 15.1 Standard Remediation
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

For standard incidents (compromise, poisoning, tool abuse, delegation abuse), closed-loop remediation **SHALL** include:

containment — apply appropriate kill level (**AG8 §4**);

root-cause analysis — determine what caused the incident (A35);

remediation — fix the root cause (patch, config change, memory cleanup, credential rotation);

verification — confirm the anomaly is no longer present;

evidence preservation — preserve all evidence through A10 and A25;

The evidence-preservation step in §15.1 is cumulative: evidence required at a protective action by §§4–5, or by the applicable minimum protective reactions in §10, **SHALL** be preserved from the point of the protective action and **SHALL NOT** be deferred until verification.

controlled reactivation — the agent **SHALL NOT** be reactivated until full revalidation (**AG1 §13**) is complete.

### 15.2 Oversight Tampering Remediation
> **Requirement level:** **MUST** · **Applies to:** AG-C4+
> **Requirement level:** **MUST** with independent assessor · **Applies to:** AG-C6+

For OVERSIGHT_TAMPERING incidents, closed-loop remediation **SHALL** additionally include:

forensic reconstruction — full reconstruction of the agent's actions leading to the tampering attempt, using hybrid tracing (**AG7 §14.5**);

attribution — determination of whether the attempt was driven by prompt injection, memory poisoning, delegation abuse, model misalignment, or other cause;

control integrity restoration — the degraded control **SHALL** be restored to its approved state and verified;

control-plane audit — a review of the entire control plane to confirm no other controls were tampered with during the same window;

intent analysis — analysis of the intent manifests (**AG3 §6.5**) and Semantic Contract (**AG10 §13.1**) to determine what the agent was attempting to achieve;

independent review — for AG-C6+, the remediation **SHALL** be reviewed by an assessor independent of the agent's team.

The agent **SHALL NOT** be reactivated after OVERSIGHT_TAMPERING until the full §15.2 remediation is complete.

### 15.3 Control Degradation Remediation
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

For CONTROL_DEGRADED (without evidence of tampering):

operational diagnosis — determine why the control is functioning below declared state;

operational remediation — fix the operational issue (restart, capacity, configuration);

control verification — confirm the control is now functioning at declared state;

evidence preservation — preserve diagnostic evidence through A10 and A25;

reactivation — the affected agent **MAY** be reactivated once the control is verified, subject to normal approval (A12).

If the operational issue is not resolved within a policy-defined window, the affected control path **SHALL** remain in a safe state and dependent consequential actions **SHALL** remain denied under §10. Full agent quarantine **SHALL** be applied when the risk cannot otherwise be bounded; AG-C5+ autonomous-containment requirements continue to apply where their threshold is met.

## 16. Recovery
> **Requirement level:** **MUST** · **Applies to:** all

After an agent incident, recovery **SHALL** include:

re-attestation (**AG3 §5**);

review of ACM (AG2) and Access Package (**AG2 §3**);

review of the Agent Map where required by **AG0 §6**; for AG-C1 and AG-C2, review the Agent Registry and any applicable shared-resource inventory instead;

review of the Orchestration Map (**AG4 §4**) only where AG4 applies (AG-C3+) or where an Orchestration Map is actually maintained or used. This requirement **SHALL NOT** create an obligation for AG-C1 or AG-C2 to create or maintain an Orchestration Map;

revalidation of retained memory integrity and provenance before it is trusted or returned to operational use, in accordance with **AG5 §8** and the applicable class-specific memory requirements;

for memory or oversight-tampering incidents, forensic review under **AG5 §11.2** **SHALL** apply to AG-C3+ deployments. For AG-C1 and AG-C2, responders **SHALL** preserve available relevant evidence, prevent affected or suspect memory content from influencing operational behavior, and investigate within the evidence and technical capabilities available to the deployment. This does not extend the full forensic reconstruction requirements of **AG5 §11.2** to AG-C1 or AG-C2. Deletion verification under **AG5 §11.1** applies only when deletion is part of remediation and remains subject to its own applicability;

reconstruction of delegation chains only with new authorization;

review of the incident's root cause and remediation (§15);

new approval (A12) if the incident affects the approval basis.

A22 is authoritative for technical recovery. AG8 defines the preconditions that recovery must satisfy before reactivation.

Containment and Authority Preconditions for Reactivation:

An agent **SHALL NOT** be reactivated while any in-scope execution remains unverified as stopped, any required containment remains PARTIALLY_CONTAINED or UNKNOWN, or any authority or credential revoked as part of the incident remains unverified as unusable.

Where these conditions cannot be verified, the affected agent and execution scope **SHALL** remain contained or quarantined, as applicable. Successful re-attestation or new authorization **SHALL NOT**, by itself, satisfy these preconditions.

Resolution **SHALL** follow the applicable technical recovery and reconciliation requirements of CAIC-A22.

Preconditions for reactivation after OVERSIGHT_TAMPERING:

In addition to the above, reactivation **SHALL** require:

confirmation that the control plane is restored to approved state (AG-C4+; for AG-C1–C3, verify restoration within the applicable recovery controls and available technical capabilities);

confirmation that no other agent exhibited similar tampering patterns through correlation analysis via hybrid tracing (AG-C4+; AG-C1–C3 **SHALL** preserve available evidence and investigate within applicable technical capabilities, without an obligation to perform full post-tampering correlation analysis);

independent assessor sign-off (AG-C6+);

AISO approval (AG-C4+).

## 17. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | Agent kill **SHALL** revoke authority derived from the affected agent within the selected scope. | AG-C3+ |
| 2 | Delegation revocation **SHALL** be prioritized. | AG-C3+ |
| 3 | Sub-agent identities **SHALL** be suspended only when dedicated to or inseparable from the revoked scope; chain-bound authority **SHALL** always be revoked. | AG-C3+ |
| 4 | Shared resources **SHALL** be evaluated during containment. | AG-C4+ |
| 5 | Recovery **SHALL NOT** automatically restore delegation. | all |
| 6 | An agent incident **SHALL** initiate re-attestation. | all |
| 7 | Local execution containment **SHALL** be independent, verifiable, and accurately reported. | AG-C2+ (where applicable) |
| 8 | Cross-cloud propagation **SHALL** be attributable and its outcome accurately reported. | AG-C4+ |
| 9 | Containment **SHALL** rely on the Agent Map. | AG-C4+ |
| 10 | Recovery **SHALL** include review of Access Package and ACM. | all |
| 11 | Full autonomous containment **SHALL** be available. | AG-C5+ |
| 12 | AG-K2.5 **SHOULD** be supported as an intermediate permission-revocation mechanism. | AG-C3+ (**SHOULD**) |
| 13 | Automatic quarantine **SHALL** be available when the applicable threshold is met. | AG-C5+ |
| 14 | A unified stop control **SHOULD** be provided for cross-platform agents. | AG-C4+ (**SHOULD**) |
| 15 | Fleet kill (AG-K6) **SHOULD** be available. | AG-C4+ (**SHOULD**) |
| 16 | Closed-loop remediation **SHALL** be required. | AG-C4+ |
| 17 | Revocation **SHALL** prevent new actions under stale or revoked authority; propagation objectives **SHALL** be documented. | AG-C3+ |
| 18 | Revocation **SHALL** be verified, not merely issued; unverified scope **SHALL** be reported as partial or unknown. | AG-C3+ |
| 19 | Full autonomous containment **SHALL** operate independently of agent cooperation. | AG-C5+ |
| 20 | Full autonomous containment **SHALL NOT** require human approval when the critical threshold is met. | AG-C5+ |
| 21 | Quarantine **SHALL** be revocable only via authorized recovery. | AG-C5+ |
| 22 | Oversight-tampering response **SHALL** include evidence preservation and protective enforcement. | AG-C2+ |
| 23 | Forensic reconstruction and full oversight-tampering remediation **SHALL** apply as specified in §15.2. | AG-C4+ |
| 24 | Oversight tampering remediation **SHALL** be reviewed by independent assessor for AG-C6+. | AG-C6+ |
| 25 | Control degradation **SHALL** be remediated and verified before dependent agents are reactivated. | AG-C3+ |
| 26 | Control-plane audit **SHALL** be performed after oversight tampering. | AG-C4+ |
| 27 | Reactivation after oversight tampering **SHALL** require AISO approval. | AG-C4+ |
| 28 | Post-tampering correlation analysis **SHALL** assess whether other agents exhibited similar patterns. | AG-C4+ |
| 29 | Quarantine credentials **SHALL** be retained only when quarantine-only enforcement is technically guaranteed. | AG-C5+ |
| 30 | Hardware-isolated enforcement **SHALL** be mandatory wherever the Extended Profile §4.5 applies. | AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, Regulated High-Assurance |

## 18. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Agent kill without revocation of authority derived from the affected agent | PROHIBITED | AG-C3+ |
| Unrelated or independently authorized sub-agents suspended solely because of parent kill | PROHIBITED | all |
| Sub-agents continuing consequential actions under a revoked parent delegation chain | PROHIBITED | AG-C3+ |
| Containment without Orchestration/Agent Map | PROHIBITED | AG-C4+ |
| Recovery without re-attestation | PROHIBITED | all |
| Shared credentials remaining usable after agent incident | PROHIBITED | AG-C4+ |
| Local agent outside containment after kill | PROHIBITED | AG-C2+ (where local execution and a controlled access boundary are in scope) |
| Reporting local execution as CONTAINED without independent verification of execution and authority/access-path state | PROHIBITED | AG-C2+ (where applicable) |
| Cross-cloud propagation without authentication | PROHIBITED | AG-C4+ |
| Reporting full containment while any in-scope environment is unverified | PROHIBITED | AG-C4+ |
| Autonomous containment without evidence | PROHIBITED | AG-C5+ |
| Closed-loop remediation without verification | PROHIBITED | AG-C4+ |
| Human approval delaying critical containment | PROHIBITED | AG-C5+ |
| Autonomous containment dependent on agent cooperation | PROHIBITED | AG-C5+ |
| Quarantine exited without authorized recovery | PROHIBITED | AG-C5+ |
| Revocation issued but not verified or unresolved scope reported as contained | PROHIBITED | AG-C3+ |
| Oversight-tampering response without evidence preservation and protective enforcement | PROHIBITED | AG-C2+ |
| Oversight tampering remediation without independent review | PROHIBITED | AG-C6+ |
| Reactivation after tampering without control-plane audit | PROHIBITED | AG-C4+ |
| Reactivation after tampering without AISO approval | PROHIBITED | AG-C4+ |
| Control degradation ignored while dependent consequential actions continue | PROHIBITED | AG-C3+ |
| Quarantine credentials retained without technically enforced quarantine-only scope | PROHIBITED | AG-C5+ |
| Hardware-isolated enforcement treated as universally mandatory where the applicable Extended Profile does not require it | PROHIBITED | all |

## 19. Requirement Level Summary (AG8)
| Section | Level | Applies To |
| --- | --- | --- |
| §4 Kill levels AG-K1…AG-K5 | **MUST** | all |
| §4 AG-K2.5 Permission Revocation | **SHOULD** | AG-C3+ |
| §4 AG-K6 Fleet Kill | **SHOULD** | AG-C4+ |
| §5 Delegation revocation and bounded propagation objective | **MUST** | AG-C3+ |
| §6 Multi-agent containment | **MUST** | AG-C4+ |
| §7 Local execution containment | **MUST** (where applicable) | AG-C2+ |
| §8 Cross-cloud kill propagation and outcome verification | **MUST** | AG-C4+ |
| §9 Incident categories | **MUST** | all |
| §10 Minimum protective response for oversight tampering | **MUST** | AG-C2+ |
| §10 Minimum safe response for control degradation/tampering | **MUST** | AG-C3+ |
| §10 Full autonomous containment | **MUST** | AG-C5+ |
| §11 Granular permission revocation | **SHOULD** | AG-C3+ |
| §12 Automatic quarantine on threshold-qualified anomaly | **MUST** | AG-C5+ |
| §13 Unified stop control | **SHOULD** | AG-C4+ |
| §14 Hardware-isolated enforcement | **MAY** / **MUST** (Extended) | AG-C6+ baseline / AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, Regulated High-Assurance |
| §15.1 Standard remediation | **MUST** | AG-C4+ |
| §15.2 Oversight tampering remediation | **MUST** | AG-C4+ / AG-C6+ (indep) |
| §15.3 Control degradation remediation | **MUST** | AG-C3+ |
| §16 Recovery | **MUST** | all |

## 20. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** all

Agent incident response **SHALL** propagate across applicable delegation relationships and enforcement points within the selected scope. The Agent Map **SHALL** be used where required by **AG0 §6**; for AG-C1 and AG-C2, the Agent Registry and any applicable shared-resource inventory **SHALL** be reviewed instead. The Orchestration Map **SHALL** be used where **AG4 §4** applies (AG-C3+) or where an Orchestration Map is actually maintained or used; this **SHALL NOT** require AG-C1 or AG-C2 deployments to create or maintain one. Killing one agent **SHALL** revoke authority derived from that agent without automatically disabling independently authorized sub-agent identities or unrelated work. Session, delegation-tree, tenant and fleet scopes **SHALL** remain distinct. Revocation **SHALL** prevent new actions under stale authority, be verified at enforcement boundaries, and be reported as partial or unknown wherever confirmation is absent. Cross-cloud containment **SHALL NOT** be reported as complete until every in-scope environment confirms enforcement. Oversight-tampering and control-degradation events **SHALL** trigger the minimum protective response required by §10 at their applicable classes; full autonomous containment **SHALL** operate independently of agent cooperation and **SHALL NOT** require human approval when the predetermined critical threshold is met. For memory or oversight-tampering incidents, relevant evidence **SHALL** be preserved and affected or suspect memory content **SHALL** be prevented from influencing operational behavior. Forensic review under **AG5 §11.2** **SHALL** apply from AG-C3+; full forensic reconstruction and oversight-tampering remediation under §15.2 **SHALL** apply from AG-C4+. Quarantine credentials **MAY** remain valid only under technically guaranteed quarantine-only enforcement; otherwise they **SHALL** be revoked or disabled. After oversight tampering, control-plane audit **SHALL** apply from AG-C4+, independent review **SHALL** apply from AG-C6+, and reactivation **SHALL** require AISO approval from AG-C4+. Recovery **SHALL** revalidate memory integrity and provenance, not substitute deletion verification for integrity validation. Hardware-isolated enforcement **SHALL** be mandatory wherever **CAIC-AG-Extended §4.5** applies: AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, and Regulated High-Assurance deployments. Local execution containment **SHALL** be independent of agent cooperation, scoped to the actual organizational control boundary, independently verified, and reported as CONTAINED only when the in-scope execution and authority/access paths are verified; otherwise PARTIALLY_CONTAINED or UNKNOWN **SHALL** be recorded.

## 21. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG8 |
| Title | Incident Response & Kill Switch |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A6, A18, A35 |
| Covers | Kill levels AG-K1…AG-K6, delegation revocation, multi-agent containment, autonomous containment, oversight tampering response, control degradation containment, closed-loop remediation |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
