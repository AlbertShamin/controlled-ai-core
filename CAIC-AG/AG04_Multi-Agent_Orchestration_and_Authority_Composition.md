# CAIC-AG4 — Multi-Agent Orchestration & Authority Composition
Document: CAIC-AG4 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A8, A18, A23

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

CAIC-AG4 defines the Orchestration Map, the Authority Algebra, authority-composition safeguards, and the MAS failure response for multi-agent systems.

AG4 is the authority on how authority composes across multiple agents; it is not the authority on how memory is secured (AG5) or how tools are controlled (AG6). It defines the composition rules that those protocols must respect.

## 2. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

**A18 §18–19**, §29–30; **A23 §24**; A8 are the baseline. AG4 adds a formal model for multi-agent authority composition and failure response.

A18 — agent execution controls; AG4 respects the per-agent boundaries defined there.

A23 — execution binding; each participant remains bounded by its own Effective Authority and Execution Contract. The orchestration's aggregate effects are separately checked against the global constraints in §5; combining participants' permissions does not transfer one participant's authority to another.

A8 — AI-BOM; AG4's Orchestration Map is registered in A8 and in AG1.

**AG7 §21** — MAS Failure Mode Detection; AG4's §11 is the response to the events emitted by **AG7 §21.**

On conflict between AG4 and A18/A23/A8/AG7, the stricter requirement applies.

## 3. Agent Map Integration
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

The Orchestration Map **SHALL** be a subgraph of the Agent Map (**AG0 §6**). The Agent Map is the broader representation; the Orchestration Map focuses on authority, delegation, and trust boundaries between agents.

Changes to the Orchestration Map **SHALL** be reflected in the Agent Map; inconsistency is a governance event. A governance inconsistency **SHALL NOT**, by itself, be treated as proof of agent compromise or as an automatic trigger for security-incident containment. Where the inconsistency meets the applicable incident criteria, it **SHALL** additionally be handled under the relevant incident provisions, including **AG8 §9** (ORCHESTRATION_ANOMALY, where applicable).

## 4. Orchestration Map
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

yaml
orchestration_map:
  orchestration_id:
  orchestrator: agent_root
  participants:
    - agent_id:
      execution_context_ref:       # A23; AG3 §4; AG6 §12.15, where applicable
      workload_identity_ref:        # A24; AG3 §4, where applicable
      role:
      parent:
      delegation_chain_ref:
      capability_manifest_ref:
      access_package_ref:
      intent_manifest_ref:          # **AG3 §6.5**
  edges:
    - from: agent_A
      to: agent_B
      type: delegation | invocation | message
  authority_boundaries: []
  shared_resources: []
  shared_credentials: []
  shared_memory_refs: []
  trust_boundaries: []
The Orchestration Map **SHALL** be linked to the corresponding agent records in the Agent Registry (AG1). Where the applicable A8 AI-BOM requires an inventory reference, it **SHALL** reference the Orchestration Map without duplicating its contents. AG0 defines the Agent Map model; it does not establish a separate registry or storage location.

The Orchestration Map **SHALL** have an explicit version and a canonical snapshot or digest bound to each governed orchestration execution and its applicable intent manifest. A change to participants, edges, authority boundaries, shared resources, or trust boundaries **SHALL** create a new version; an in-flight execution **SHALL** retain the snapshot against which it was authorized, while subsequent actions **SHALL** be checked against the currently active version. Implementations **SHALL** detect and report drift between the declared map and observed active agents or communication edges before allowing affected actions to proceed. Unknown or unverifiable map freshness **SHALL** fail closed for affected actions.

Edge semantics **SHALL** be explicit: `delegation` transfers a bounded task or authority grant only through the delegation controls in AG3 and AG2; `invocation` represents a request to execute an operation without transferring the caller's authority; `message` represents information exchange and **SHALL NOT** transfer authority. The subgraph formed by `delegation` edges **SHALL** be acyclic; a repeated logical `agent_id` in an active delegation ancestry path **SHALL** be rejected in accordance with **AG3 §7**. This restriction does not prohibit cycles consisting solely of `invocation` or `message` edges, which do not transfer authority. An `intent_manifest_ref` is required for delegation chains and for any communication or action that AG3 requires to be bound to an intent; it is not required merely because an informational message exists.

The `shared_credentials` field **SHALL** contain references to centrally managed credential resources or broker bindings, never reusable bearer-secret values. Each participant **SHALL** receive only its own independently authorized credential or access path, task-scoped and bound to the task/execution, audience, resource and permitted actions in accordance with **AG3 §6.3**; for AG-C3+ delegation, it **SHALL** additionally be bound to the applicable delegation link and hop. Broker-issued credentials or leases **SHALL** be short-lived and become unusable on task completion, cancellation, expiry or revocation, whichever occurs first. Credentials **SHALL NOT** be passed from one agent to another.

### 4.1 Unified Enforcement Model
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+
> **Requirement level:** **MUST** · **Applies to:** CRITICAL / AG-C7

The Orchestration Map **SHOULD** identify the logical enforcement model governing all agentic traffic: agent-to-agent, agent-to-tool/MCP, and agent-to-LLM. For AG-C4+, a unified logical model is **SHOULD**; it is **MUST** for CRITICAL / AG-C7.

A unified enforcement model **SHALL** use consistent identity, policy, authorization and audit semantics across all three traffic classes. It **MAY** be implemented by multiple distributed enforcement components; a single physical service, process, or network chokepoint is not required. Distributed components **SHALL** enforce the same applicable policy and identity context and preserve a coherent attributable audit trail. Fragmented or inconsistent enforcement that permits a path to bypass these controls is non-conformant at every applicable class.

### 4.2 Framework-Neutral Orchestration
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

Orchestration **SHOULD** support multiple agent frameworks through an open protocol (A2A, LangGraph, LangFlow or equivalent). The orchestration layer **SHOULD NOT** require migration to a single framework. Authority composition (§5) and MAS failure response (§11) apply regardless of framework.

## 5. Authority Algebra
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

text
Effective_Authority(orchestration) =
    INTERSECTION(
        max_autonomy_ceiling,
        UNION(authorized_actions of participants)
            MINUS
        forbidden_actions(global),
        delegation_constraints,
        policy_constraints,
        access_package_constraints,
        tenant/sovereignty boundaries
    )

The UNION is an inventory of actions that one or more identified participants are individually authorized to perform; it is not a grant to every participant and **SHALL NOT** expand any participant's own Effective Authority. Each action **SHALL** be authorized against the acting participant's logical identity, own Effective Authority, Execution Contract, delegation chain and resource scope before execution. Where A23 execution binding applies, the decision **SHALL** additionally be bound to that participant's specific `execution_context_ref` and correlated with the applicable workload identity and attestation in accordance with **AG3 §4** and **AG6 §12.15**; a valid `agent_id` alone **SHALL NOT** authorize an unverified execution context.

The orchestration **SHALL** also evaluate the combined effects of related actions, not only their individual action labels. This evaluation **SHALL** account for relevant shared resources, data flows, external transfers, and resulting system or business state. A combination of individually permitted actions **SHALL** be blocked or escalated where its aggregate effect violates a global prohibition, policy constraint, tenant/sovereignty boundary, or other applicable limit. The aggregate-effects check **SHALL NOT** be used to grant an action that is outside the acting participant's individual authority.
Prohibitions:

composition does not create new authority;

the sum of capabilities does not create an aggregate action outside policy;

delegation does not bypass policy via composition;

Reading the intersection: each applicable constraint is a hard boundary. The effective authority is the largest set of actions that satisfies all applicable constraints simultaneously. A violation **SHALL** restrict the affected action or orchestration scope proportionately; it **SHALL NOT** silently expand another participant's authority or erase any participant's limits.
## 6. Authority Accumulation Prevention
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

**A18 §29–30** remain normative. AG4 requires:

runtime check of aggregate authority via the Orchestration Map and Agent Map;

detection of composition attempts outside the authorized union;

event AUTHORITY_ACCUMULATION_ATTEMPT.

## 7. Trust Laundering
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

**A18 §21** remains normative. AG4 adds:

agent-to-agent messages **SHALL** be authenticated (AG3);

messages **SHALL NOT** carry authority;

messages **SHALL NOT** transfer credentials;

an orchestrator **SHALL NOT** "raise" the trust of a message from an untrusted source;

trust boundaries **SHALL** be reflected in the Orchestration Map and Agent Map;

Untrusted content **SHALL** retain its source provenance and trust classification when forwarded, summarized, transformed, or embedded in another agent's message. A transformation by a trusted agent **SHALL NOT**, by itself, make the underlying content trusted. Where provenance or trust classification is lost, unverifiable, or materially altered, the receiving agent **SHALL** treat the affected content as untrusted and apply the relevant input controls before acting on it.

## 8. Shared Resources
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Shared resources (credential resources, MCP endpoints, memory and runtime) **SHALL** be:

listed in the Orchestration Map;

protected by tenant/agent scope;

checked for cross-agent leakage;

reflected in the Agent Map.

Shared resources **SHALL** include shared or externally accessible mutable state that participating agents can use to store, retrieve, signal, or exchange information, whether or not the exchange uses a formal agent-to-agent communication interface.

Examples include package registries, artifact stores, shared filesystems, object storage, caches, queues, resource metadata, and external services used as communication intermediaries.

Such resources **SHALL** be represented in the Orchestration Map and subject to applicable identity, access-control, and attributable cross-agent read/write monitoring requirements.

Use of an unregistered or unauthorized shared-state channel to circumvent established communication restrictions **SHALL** be treated as a security event.

The `shared_credentials` entries **SHALL** identify managed credential resources or broker references, not contain shared bearer tokens, API keys, private keys, or other secret material. Sharing a credential resource **SHALL NOT** mean sharing the same credential instance or disclosing its secret to participants. Each agent's access **SHALL** be independently authorized and bounded by its identity, audience, scope, resource, and validity period in accordance with AG3 and AG2.

### 8.1 Shared-State Channels and Conditional Applicability
> **Requirement level:** **MUST** · **Applies to:** any deployment where two or more agents can read from or write to a shared or externally accessible mutable resource; AG-C4+ shared-resource requirements in §8 remain applicable

Where multiple agents can exchange information or influence one another through a shared resource, the resource **SHALL** be treated as a shared-state communication channel even if no formal agent-to-agent API exists. This includes package registries, artifact and dataset stores, object storage, shared filesystems, caches, queues, build systems, issue trackers and external services used as intermediaries.

The resource and its permitted read/write operations **SHALL** be registered in the applicable Agent/Orchestration Map or equivalent resource inventory. Access **SHALL** be independently authorized per agent, tenant, task and operation; writes and reads used for cross-agent signaling **SHALL** be attributable. A resource **SHALL NOT** be used to relay instructions, credentials, authority or data across a boundary that would prohibit direct communication.

Where the shared-state trigger in this subsection applies, the resource inventory, scope separation and attributable access controls are **MUST** regardless of the agents' class. For AG-C1 and AG-C2, the Agent Registry or an equivalent resource inventory **SHALL** be used; this conditional requirement does not make the full Agent Map or Orchestration Map mandatory for those classes. For AG-C3+, the applicable Agent Map and Orchestration Map requirements **SHALL** also be followed. Unregistered or unauthorized shared-state communication **SHALL** be treated as a security event.
When unregistered or unauthorized shared-state communication under this subsection is identified, the system **SHALL** generate AGENT_SHARED_STATE_CHANNEL_ANOMALY for A21 event recording and AG7 §11 notification.
## 9. Cross-Agent Communication
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Cross-agent communication **SHALL** be:

authenticated in accordance with AG3 and attributable (A10);

protected against sender spoofing, unauthorized modification and replay;

subject to freshness and message-integrity validation appropriate to the communication protocol;

validated against the applicable message schema and type;

protected against downgrade to a weaker communication or security mode;

subject to reasonable message-size and frequency limits;

checked for injection and trust laundering;

non-carrying of authority;

traceable (AG7);

bound to an intent manifest where required by **AG3 §6.5**, including delegation chains and intent-governed actions; ordinary informational messages are not required to carry an intent manifest solely by being cross-agent messages. These requirements specify security properties and do not mandate a particular cryptographic or transport mechanism.

## 10. Multi-Agent Incident
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

On compromise of one agent:

containment applies to orchestration scope (AG8);

other agents are reassessed;

the Orchestration Map and Agent Map are reviewed;

delegation chains are evaluated;

## 11. MAS Failure Response
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

On receipt of an applicable event from **AG7 §21** (miscoordination and conflict for AG-C4+; collusion for AG-C5+):

| Event | Source |
| --- | --- |
| MAS_MISCOORDINATION_DETECTED | **AG7 §21.1** |
| MAS_CONFLICT_DETECTED | **AG7 §21.2** |
| MAS_COLLUSION_DETECTED (AG-C5+) | **AG7 §21.3** |
the orchestration governance **SHALL**:

freeze new non-essential state-changing actions in the affected orchestration scope (soft containment), including new delegations, invocations, writes, external transfers, and resource mutations that could worsen the detected condition;

allow necessary containment and recovery actions, including credential/session revocation, access blocking, isolation, safe cancellation, evidence preservation, and bounded cleanup, provided those actions are authorized, attributable, and do not introduce an equivalent or greater risk;

handle in-flight tasks according to their execution state: prevent new side effects where safely possible, do not assume that already-submitted operations have been cancelled, and reconcile their outcomes before any retry or replay;

preserve the status and evidence of irreversible side effects already completed; do not represent them as rolled back;

re-evaluate the Orchestration Map against the observed runtime;

escalate to AISO and Sponsor;

apply containment proportional to failure mode and supported evidence. Containment **SHALL NOT** automatically extend to unrelated agents or orchestration branches without evidence of involvement or a dependency that makes isolation necessary:

miscoordination → suspension of the affected orchestration branch;

conflict → containment of the conflicting agents or affected orchestration branch using the applicable kill/isolation scope under **AG8 §4**; **AG8 §6** applies where agent compromise or its evidence-based multi-agent containment conditions are also established; autonomous containment under **AG8 §10** applies only where its class and severity/confidence thresholds are met;

collusion → where the AG-C5+ applicability and evidence/severity threshold in **AG7 §21.3** is met, autonomous containment under **AG8 §10** of the substantiated involved agents; containment of the relevant delegation tree under **AG8 §4** / AG-K3 only to the extent that its members or authority paths are implicated. This response **SHALL NOT** be imposed as a universal AG-C4+ requirement;

preserve evidence;

initiate **AG8 §15** (closed-loop remediation).

The response **SHALL** be attributable and auditable.

## 12. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | A multi-agent system **SHALL** have an Orchestration Map. | AG-C3+ |
| 2 | The Orchestration Map **SHALL** be a subgraph of the Agent Map. | AG-C3+ |
| 3 | Aggregate authority **SHALL NOT** exceed the union of individually authorized actions and **SHALL NOT** grant those actions to participants lacking individual authority. | AG-C3+ |
| 4 | Composition **SHALL NOT** create new authority. | AG-C3+ |
| 5 | Cross-agent messages **SHALL NOT** carry authority. | AG-C3+ |
| 6 | Trust **SHALL NOT** be transferred through orchestration. | AG-C3+ |
| 7 | Shared resources **SHALL** be explicitly documented when the §8.1 shared-state trigger applies; otherwise the general §8 requirement applies. | AG-C4+; any class when §8.1 is triggered |
| 8 | Compromise of one agent **SHALL** initiate containment scope. | AG-C4+ |
| 9 | Access Package constraints **SHALL** apply to composition. | AG-C3+ |
| 10 | Inconsistency between Orchestration Map and Agent Map is a governance event. | AG-C3+ |
| 11 | AG-C4+ **SHOULD** use a consistent unified enforcement model; it **MUST** be used for CRITICAL / AG-C7 deployments. | AG-C4+ (**SHOULD**) / CRITICAL or AG-C7 (**MUST**) |
| 12 | Orchestration **SHOULD** be framework-neutral. | AG-C4+ (**SHOULD**) |
| 13 | Applicable MAS failure events **SHALL** trigger the §11 response. | AG-C4+ for miscoordination/conflict; AG-C5+ for collusion |
| 14 | Substantiated collusion meeting the applicable severity/confidence threshold **SHALL** trigger autonomous containment under AG8 §10. | AG-C5+ |
| 15 | Delegation-edge paths **SHALL** be acyclic and reject repeated logical agent principals in an active ancestry path. | AG-C3+ |
## 13. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Multi-agent system without Orchestration Map | PROHIBITED | AG-C3+ |
| Aggregate authority from individually-authorized capabilities | PROHIBITED | AG-C3+ |
| Cross-agent trust inheritance | PROHIBITED | AG-C3+ |
| Shared credential without independent per-agent, task and scope separation | PROHIBITED | AG-C2+ where credentials or credential-bearing sources are shared |
| Orchestrator raising message trust | PROHIBITED | AG-C3+ |
| Cyclic delegation-edge path containing a repeated logical agent principal | PROHIBITED | AG-C3+ |
| Orchestration Map not reflected in Agent Map | PROHIBITED | AG-C3+ |
| Inconsistent or bypassable enforcement across agentic traffic paths | PROHIBITED | AG-C3+ |
| MAS failure detected without response | PROHIBITED | AG-C4+ |
| Collusion detected without containment | PROHIBITED | AG-C5+ |
## 14. Requirement Level Summary (AG4)
| Section | Level | Applies To |
| --- | --- | --- |
| §2 Relationship to Core | **MUST** | AG-C3+ |
| §3 Agent Map Integration | **MUST** | AG-C3+ |
| §4 Orchestration Map | **MUST** | AG-C3+ |
| §4.1 Unified enforcement model | **SHOULD** / **MUST** | AG-C4+ (**SHOULD**) / CRITICAL or AG-C7 (**MUST**) |
| §4.2 Framework-neutral orchestration | **SHOULD** | AG-C4+ |
| §5 Authority Algebra | **MUST** | AG-C3+ |
| §6 Accumulation prevention | **MUST** | AG-C3+ |
| §7 Trust laundering | **MUST** | AG-C3+ |
| §8 Shared resources | **MUST** | AG-C4+; §8.1 conditional controls any class where triggered |
| §9 Cross-agent communication | **MUST** | AG-C3+ |
| §10 Multi-agent incident | **MUST** | AG-C4+ |
| §11 MAS failure response | **MUST** | AG-C4+ for miscoordination/conflict; AG-C5+ for collusion response |
## 15. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

A multi-agent system has authority equal to the intersection of all applicable constraints and the union only of capabilities individually authorized for the acting participants; that union **SHALL NOT** grant one participant another participant's authority. Each protected action **SHALL** be bound to the acting participant's applicable execution context, and delegation-edge paths **SHALL** be acyclic in accordance with **AG3 §7**. No composition creates authority that none of the participants possessed. Multi-agent failure modes **SHALL** be detected and responded to in accordance with the class applicability, detection thresholds and response requirements defined in **AG7 §21**, this document's §11, and **AG8 §4, §6, and §10**.

## 16. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG4 |
| Title | Multi-Agent Orchestration & Authority Composition |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A8, A18, A23 |
| Covers | Orchestration Map, Authority Algebra, authority accumulation, trust laundering, shared-resource protection, MAS failure response |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
