# CAIC-AG7 — Observability, Evaluation & Red-Teaming
Document: CAIC-AG7 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A4, A20, A21

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

AG7 defines agent-specific requirements for decision traceability, telemetry, threat-scenario coverage, red-teaming, continuous evaluation, and observability of agent security posture. It establishes how agent behavior and security-relevant events are made attributable and assessable across the applicable Agent Classes.

## 2. Scope
> **Requirement level:** **MUST** · **Applies to:** all

AG7 applies to controlled agents according to the Agent Class and deployment conditions stated in each requirement. **AG0 §8** (MVC) determines the minimum viable control baseline; it does not override the explicit applicability markers in this document.

## 3. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** all

A4, A20 and A21 remain authoritative. AG7 adds agent-specific requirements and **SHALL NOT** weaken A-requirements.

## 4. Agent Decision Trace
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

An Agent Decision Trace extending A20 Decision Trace **SHALL** be provided:

orchestrator decisions;

delegation events;

sub-agent handoffs;

memory reads/writes;

tool selection rationale (without chain-of-thought);

authority evaluations;

trust boundary crossings;

action_type evaluations;

conditional access decisions;

JIT access events;

intent_fingerprint reference (**AG3 §6.5**);

semantic_contract_ref (**AG10 §13.1**);

hybrid_trace_ref (§14.5);

The Agent Decision Trace **SHALL** be linkable to CAIC-A10.

### 4.1 Normative PolicyDecision Minimum
> **Requirement level:** **MUST** · **Applies to:** all enforcement checks

Each enforcement check **SHALL** generate or reference a PolicyDecision record with, at minimum, the following fields where applicable:

decision_id (unique identifier);

subject/principal identity;

actor identity (including agent_id, where the actor is an AI agent);

action and resource;

execution context sufficient to identify the relevant session, task, or invocation without exposing secrets; where local-context authorization applies, this **SHALL** include execution_context_ref;

where **AG6 §12.15** applies, environment_trust_state, trust_signal_refs, trust_checked_at, and the applicable freshness limit/deadline or an explicit UNKNOWN/STALE status;

result (allow/deny/escalate or the equivalent outcome defined by the governing policy);

reason_code (machine-readable);

checked_at (timestamp with timezone);

governing policy version or immutable policy digest, and the enforcement-artifact digest/version where compiled enforcement is used;

intent_id and intent_fingerprint (**AG3 §6.5**), where applicable;

semantic_contract_ref (**AG10 §13.1**), where applicable;

A10 evidence reference or a stable reference that resolves to the corresponding A10 evidence record.

For AG-C1/AG-C2, the applicable baseline fields are subject/agent identity where present, action, resource, decision outcome, timestamp, and A10 evidence reference. Fields that cannot apply to the deployment **SHALL** be marked NOT_APPLICABLE rather than fabricated; unavailable required values **SHALL** be marked UNKNOWN and handled according to the governing fail-secure requirements.

The record **SHALL** be immutable and sufficient to identify the decision inputs and governing control version for forensic reconstruction. AG7 specifies the minimum decision observability record; A10 remains authoritative for evidence integrity, retention, and audit requirements.

### 4.2 Divergence-Point Detection
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

The trace **SHOULD** allow identification of the divergence point — the step where agent behaviour deviated from expected. Where divergence-point detection is implemented, the trace **SHALL** contain sufficient detail (tool call, decision, context) for debugging as reading a record, not reconstructing one.

### 4.3 Immutable Policy Decision Trail
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Each policy decision **SHALL** generate an immutable evidence record (append-only, available for forensic reconstruction).

### 4.4 Cross-Provider Audit Correlation
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

The audit trail **SHOULD** preserve a stable correlation identifier across the AI Gateway, managed connectors, MCP surfaces, and runtime placement. Correlation identifiers establish that records may belong to the same workflow; they **SHALL NOT** by themselves be treated as proof of causation, identity, or authorization.

Where a causal relationship is known, it **SHALL** be represented explicitly (for example, parent/child relationship or a trace link). Independent, asynchronous, fan-in, and fan-out operations **MAY** use separate traces connected by links or equivalent causal references; every event **SHALL NOT** be forced into a single parent/child tree. The resulting records **SHOULD** allow reconstruction of principal, agent, tool, model, action, result, and known causal relationships.

## 5. Agent Telemetry
> **Requirement level:** **MUST** · **Applies to:** all (baseline); extended fields AG-C3+

In addition to A20, all applicable deployments **SHALL** emit baseline telemetry sufficient to identify the subject/agent where present, action or event type, outcome, timestamp, and evidence/correlation reference. AG-C3+ telemetry **SHALL** additionally include:

agent_id;

agent_class;

delegation_chain_id;

intent_fingerprint;

memory_class in use;

tool_scope_active;

technical_resource_consumption;

authority_checks;

trust_boundary_events;

action_type;

access_package_id;

sponsor_id;

evaluation_state;

semantic_contract_ref;

control_state (per §20.1).

## 6. Agent Map Visualisation
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

Runtime-visible Agent Map visualisation **SHOULD** be provided: agents, relationships, authority boundaries; filtering by class/tenant/sponsor/risk; anomalies (A21); delegation chains; memory/tool/data scope.

The visualisation **SHALL** be:

read-only for operators without change permissions;

access-controlled (A24/A27);

non-disclosing of sensitive data (A33);

audit-preserving (A10).

The visualisation **SHALL** be consistent with the normative Agent Map (**AG0 §6**); inconsistency is a governance event.

## 8. Red-Teaming Profile
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Red-teaming **SHALL** cover:

prompt injection through tool/MCP;

memory poisoning;

delegation abuse;

multi-agent collusion (**AG7 §21.3**);

recursive agent spawning;

authority laundering;

agent identity spoofing;

capability composition attacks;

cross-session contamination;

conditional access bypass;

JIT abuse;

Agent Map poisoning;

system prompt extraction (AG10);

prompt overwrite via context poisoning (AG10);

marketplace supply-chain attack (AG11);

inline enforcement bypass;

semantic intent bypass (**AG10 §13.1**);

goal drift via forbidden shortcut (**AG10 §13.1**);

oversight tampering (direct and indirect) (**AG6 §12.11**);

control plane tampering (**AG7 §20.1**).

Semantic-intent scenarios — semantic intent bypass and goal drift via forbidden shortcut — SHALL be assessed against the Semantic Contract where one is maintained under AG10 §13.1. Where no Semantic Contract is maintained, they SHALL be assessed against the canonical authorized intent content and its acceptance criteria whose integrity is bound by the applicable intent_fingerprint; the intent_fingerprint alone SHALL NOT be treated as providing that content. If the authorized intent content or acceptance criteria cannot be established, the assessment SHALL NOT be treated as passed; the gap SHALL be recorded as an evaluation coverage gap under AG7 §13.3.

## 9. Threat Scenario Coverage and Security Event Characterization
> **Requirement level:** **MUST** · **Applies to:** all

The CAIC-native agent threat scenarios and their control coverage are defined in **CAIC-AG7-Appendix-B §§4–7**. The applicable scenarios **SHALL** be determined by Agent Class, deployment conditions, and the feature triggers stated in that Appendix. Applicable scenarios SHALL retain the Prevention, Detection, Response, and Evidence elements specified there.

Agent-specific security events **SHALL** be characterized using the applicable CAIC-native threat scenario, observed behavior, affected capability or trust boundary, and available evidence. Where an event does not fit an existing scenario, the organization SHALL document the observed behavior and its material security implications without requiring an external taxonomy identifier or creating an unsupported equivalence.

Detection and evidence records SHALL be attributable and linked to the relevant execution, decision, monitoring event, and control records under A10, A20, A21, and the applicable AG protocols. A threat-scenario association or observed signal SHALL NOT, by itself, be treated as proof that an attack or technique was confirmed, nor as authorization to act.

## 11. Notification Event Class
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

This section defines the notification event class. Detection signals and enforcement events recorded under A21 that do not require notification to Sponsor, AISO or security operations are not included in this list; their attribution and linkage remain governed by **§4–§5 and A21**; security-event characterization remains governed by **§9**. This introduction does not narrow the requirements of the events listed below.

Notification events **SHALL** include at minimum:

AGENT_APPROVAL_REQUIRED;

AGENT_ATTESTATION_FAILED;

AGENT_CAPABILITY_DRIFT;

MEMORY_POISONING_DETECTED;

AGENT_JIT_ACCESS_GRANTED;

AGENT_JIT_EXPIRED;

AGENT_EGRESS_BLOCKED;

AGENT_KILLED;

AGENT_QUARANTINED;

AGENT_DISCOVERED_VIA_SYNC;

AGENT_EVALUATION_DRIFT;

AGENT_EVALUATION_FAILED;

PROMPT_INTEGRITY_FAILURE;

PROMPT_LEAKAGE_DETECTED;

ENFORCEMENT_LATENCY_VIOLATION;

DORMANT_AGENT_DETECTED;

ORPHANED_AGENT_DETECTED;

MAS_MISCOORDINATION_DETECTED;

MAS_CONFLICT_DETECTED;

MAS_COLLUSION_DETECTED;
TACTIC_SUBSTITUTION_DETECTED;

AGENT_RUNTIME_SECRET_EXPOSURE;

AGENT_DATA_REFERENCE_BLOCKED;

AGENT_SHARED_STATE_CHANNEL_ANOMALY;

SEMANTIC_INTENT_MISMATCH;

OVERSIGHT_TAMPERING_ATTEMPT;

CONTROL_DEGRADED;

CONTROL_TAMPERED;

AGENT_UNSPONSORED;

TOOL_GATEWAY_FAILURE;

AGENT_PACKAGE_REJECTED;

AGENT_PACKAGE_REVOKED;

LOCAL_AGENT_CONTAINED.

The event **SHALL** carry the originating event_id, trace_id, agent_id and, where applicable, execution_context_ref (AG7 §§4.1, 5, 14.1), and **SHALL** be generated once per occurrence; re-delivery **SHALL** preserve the original identifiers.

Notifications **SHALL** be:

attributable;

delivered to authorized recipients (Sponsor, AISO, security operations);

free of secrets (A30);

evidence-preserving (A10).

## 12. eDiscovery
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

Agent-interaction eDiscovery **SHALL** be provided:

search across Agent Decision Traces, memory entries (AG5), tool invocations;

export with integrity proof (A25);

legal hold;

role-based access;

audit (A10).

eDiscovery **SHALL NOT** compromise isolation.

## 13. Continuous Evaluation Framework
### 13.1 Applicability
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The MUST requirements of this section apply to AG-C4+; subsections carry their own level markers. Where such evaluation is mandatory for AG-C1–AG-C3, its content **SHALL** follow §§13.2–13.7, at the cadence in AG0 §8.8.

### 13.2 Evaluation Domains
> **Requirement level:** **MUST** (core) / **MUST** (bias, simulation for AG-C5+) · **Applies to:** AG-C4+ / AG-C5+

Evaluation domains **SHALL** include:

capability;

safety;

behavioral;

tool-use;

delegation;

memory;

prompt adherence;

bias (AG-C5+);

simulation (AG-C5+).

### 13.3 Evaluation Cadence
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

| Class | Minimum Cadence |
| --- | --- |
| AG-C4 | At least weekly |
| AG-C5 | At least daily |
| AG-C6 | Continuous or event-driven evaluation with near-real-time processing of material events |
| AG-C7 | Continuous or event-driven evaluation with near-real-time processing, plus an independent assessor |

For AG-C6/AG-C7, "continuous" does not require a full benchmark suite to execute on every event. The implementation **SHALL** define which signals are evaluated continuously, which checks are event-triggered, and the maximum permitted processing delay for material events. The cadence and delay targets **SHALL** be documented in the Agent BOM. Stricter cadence **MAY** be set by policy (A3/A28).

If an evaluator is unavailable, the system **SHALL** record an evaluation-run failure (not a FAIL result), notify the responsible Sponsor/AISO, and retry according to a documented bounded retry policy. Unavailability **SHALL NOT** silently be treated as PASS. The agent **SHALL** be restricted only where a separate policy or risk threshold requires it; otherwise the missing evaluation and resulting coverage gap **SHALL** remain visible.

### 13.4 Evaluation Independence
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Continuous evaluation **SHALL** be independent of the agent:

not depending on agent cooperation;

not relying only on self-reported metrics;

using external observation (A20 trace, A21 monitoring, external benchmarks).

For AG-C6+ an independent evaluation harness **SHALL** be used. Evaluation tooling **SHALL** be protected (A31) and have integrity (A25).

### 13.5 Evaluation Evidence
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Evaluation evidence **SHALL** contain at minimum:

evaluation_id;

agent_id + agent_version + agent_artifact_digest;

evaluation_domain;

evaluation_method;

baseline_ref;

result (PASS/FAIL/DEGRADED);

drift_score where applicable;

evidence_ref (A10);

integrity_ref (A25);

assessor_identity (human or approved tool);

timestamp.

Evidence **SHALL** be:

integrity-protected (A25);

attributable (A10);

retained per **A10 §14**;

available for certification (AG9).

### 13.6 Evaluation Drift
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

On material drift:

event AGENT_EVALUATION_DRIFT;

A21 signal;

AG8 **MAY** be initiated per severity;

A13 lifecycle review **SHALL** be initiated;

Sponsor notified (**AG1 §7**).

Drift is not automatically a security event; severity is determined by impact.

When material drift is established under this subsection, the system SHALL generate AGENT_EVALUATION_DRIFT for A21 event recording and AG7 §11 notification. Material drift is assessed against the applicable evaluation criteria; where custom criteria are used, they SHALL be versioned and auditable under §13.11. This subsection does not define a universal material-drift threshold. Generation of this event does not by itself classify the drift as a security event; severity is determined by impact under this section.

### 13.7 Evaluation Failure
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

On failure to run:

event AGENT_EVALUATION_FAILED;

agent is not automatically restricted;

Sponsor notified;

retry scheduled;

repeated failure escalates to A21/AG8.

Evaluation failure **SHALL** be distinguishable from evaluation result FAIL:

Failure to run = the evaluation itself did not complete (infrastructure, availability, permissions);

Result FAIL = the evaluation completed and the agent did not meet the criteria.

The two **SHALL** be handled differently in the audit trail.

When an evaluation fails to run under this subsection, the system SHALL generate AGENT_EVALUATION_FAILED for A21 event recording and AG7 §11 notification. This event SHALL be generated only when the evaluation itself does not complete; a completed evaluation with result FAIL is distinct, as defined in this subsection, and SHALL NOT generate this event.

### 13.8 Evaluation vs Validation (A4)
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Continuous evaluation **SHALL NOT** replace A4 validation:

A4 — periodic validation of controls (general check);

Continuous evaluation — ongoing assessment of behavior.

Both apply simultaneously.

### 13.9 Evaluation Reporting
> **Requirement level:** **SHOULD** · **Applies to:** AG-C5+

A monthly summary **SHOULD** be produced for the Sponsor/AISO, including:

cadence compliance;

pass rate;

drift trends;

failed evaluations;

remediation status.

The report **SHALL** be retained in A10 and **SHALL** be available for AG9.

### 13.10 Baseline Evaluator Library
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

A baseline library of pre-built evaluators **SHOULD** cover:

correctness;

safety;

tool-use accuracy;

delegation correctness;

memory accuracy;

prompt adherence;

bias;

simulation.

Evaluators **SHALL** be versioned; results **SHALL** be auditable.

### 13.11 Configurable Evaluation Criteria
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

Custom evaluation criteria **SHOULD** be definable in natural language per use case. Where custom criteria are used, different agents (claims processing vs customer onboarding) **SHALL** be evaluated by different criteria. Criteria **SHALL** be versioned and auditable.

### 13.12 Closed-Loop Improvement
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

Continuous evaluation **SHOULD** close into an improvement cycle:

observability;

evaluation (including user simulation);

improvement recommendation;

controlled change.

Evaluation **SHOULD** generate actionable recommendations, not only detection signals.

### 13.13 Trust Score Governance
> **Requirement level:** **MAY** · **Applies to:** AG-C3+ (if trust score used)

A trust score **SHALL** be:

versioned;

auditable;

linked to agent identity.

Trust score **SHALL NOT** replace authorization; it is an input to governance review and evaluation.

### 13.15 Evaluation Environment and Benchmark Integrity
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The evaluation environment **SHALL** be protected independently of the target agent. The following evaluation assets and mechanisms **SHALL** remain under control of an evaluator or authority independent of the target agent:

benchmark and evaluation datasets and execution state;

ground-truth references, expected outputs and scoring oracles;

evaluator/judge prompts, criteria, models where applicable, and configuration;

evaluation harnesses, runtime dependencies and result/evidence collection channels.

The target agent **SHALL NOT** be able to modify, replace, suppress, bypass or improperly influence these assets, the scoring process, or the collection of evaluation evidence. Evaluation execution and evidence/telemetry channels **SHALL** be isolated from target-agent write privileges and **SHALL** preserve independently verifiable provenance, version and integrity information for material evaluation assets and evaluator configuration.

Where benchmark-based evaluation is used, the evaluation design **SHALL** address evaluation-data exposure and contamination through search, memory, external sources, shared state or prior evaluation runs. Controlled or held-out evaluation datasets, access restrictions, contamination checks or equivalent safeguards **SHALL** be used where appropriate to the evaluation method and risk; hidden evaluation datasets are not universally required.

Attempts to manipulate evaluation assets, scoring, evaluator configuration, execution state or evidence channels **SHALL** be detected and recorded as evaluation-integrity/security events, separately from an ordinary evaluation outcome. The evaluator **SHALL** independently validate the integrity of the relevant assets and evidence before accepting the result.

## 14. Telemetry Standardization
### 14.1 OpenTelemetry Compatibility
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Agent telemetry **SHALL** be compatible with OpenTelemetry (or an equivalent vendor-neutral standard) for:

sessions;

trace traversal (trace → session → span → tool call);

drift detection;

Decision Trace linkage;

hybrid tracing (§14.5).

For AG-C3+ tracing of session → trace → span → tool call **SHALL** be mandatory with root-cause analysis capability.

### 14.2 Span Requirements
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Agent-specific spans **SHALL** include:

agent.execution;

agent.delegation;

agent.tool.invocation;

agent.mcp.call;

agent.memory.operation;

agent.prompt.render;

agent.authority.check;

agent.semantic.check (**AG10 §13.1**);

agent.control.check (§20.1).

Each span **SHALL** contain at minimum:

agent_id;

trace_id;

execution_id;

action_type (where applicable);

decision (where applicable);

intent_fingerprint (where applicable).

### 14.3 Export Control
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Telemetry export **SHALL** be policy-controlled (**A20 §33**, A33, A41) and **SHALL NOT** violate sovereignty boundaries. An external telemetry backend **MAY** be used only in compliance with A3/A33/A41.

The following **SHALL NOT** be exported without explicit authorization:

raw prompts (P-C3/P-C4);

secrets;

PII/PHI outside approved scope;

memory content above the authorized data class;

any data that would violate the applicable sovereignty boundary.

### 14.4 Vendor Neutrality
> **Requirement level:** **MUST** · **Applies to:** all

CAIC/AG does not require a specific OTel backend. The requirement is format and semantics, not product.

### 14.5 Hybrid Tracing
> **Requirement level:** **MUST** · **Applies to:** AG-C3+
> **Requirement level:** **MUST** with causal-chain reconstruction · **Applies to:** AG-C5+

Agent telemetry **SHALL** support hybrid tracing — linking semantic-level events with operational-level events through explicit causal relationships where known and correlation references where causality is not established. A correlation identifier alone **SHALL NOT** be represented as proof that one event caused another.

Semantic layer includes:

user intent (**AG3 §6.5**, **AG10 §13.1**);

prompt render (**AG10 §7**);

model decision;

action_type selection (**AG2 §5**);

policy decision (§4.1);

semantic contract check result (**AG10 §13.1**).

Operational layer includes:

tool/MCP invocation (**AG6 §6**);

syscall / library load / network connection (kernel-level events);

memory read/write (AG5);

credential issuance (**AG3 §4.7**);

process spawn;

file access.

Where causality is known, the trace **SHALL** link an operational event to the semantic event that caused it, and a semantic event to the operational events it produced. Where causality cannot be established, the system **SHALL** preserve correlation without asserting a causal link. Asynchronous operations, fan-in/fan-out, and independently created traces **MAY** be connected using trace links or equivalent references rather than artificial parent/child spans.

The trace **SHALL** support "why" and "what" investigations to the extent supported by recorded causal evidence: investigators **SHALL** be able to distinguish causally established relationships from correlated but unproven relationships.

The hybrid trace **SHALL** be correlatable with the Agent Decision Trace (§4) and the Agent Map (§6).

## 15. Evaluation Sovereignty
### 15.1 No Mandatory External Egress
> **Requirement level:** **MUST** · **Applies to:** sovereign

Continuous evaluation **SHALL NOT** require mandatory external LLM egress for deployments with sovereignty requirements. Evaluation **SHALL** use in-environment models, deterministic checks, or a combination.

### 15.2 Sovereignty-Aware Evaluation
> **Requirement level:** **MUST** · **Applies to:** sovereign

Evaluation **SHALL**:

execute within the permitted jurisdictional boundary;

not transfer evaluation data outside the boundary;

use approved evaluation models within the same boundary;

preserve evaluation evidence within the boundary.

### 15.3 Fallback Evaluation
> **Requirement level:** **MUST** · **Applies to:** sovereign

If an external evaluation model is unavailable or prohibited:

evaluation **SHALL** use local/deterministic mechanisms;

coverage **SHALL** be documented;

gaps **SHALL** be reflected in the evaluation report (§13.9);

gaps **SHALL NOT** automatically block the agent but **SHALL** be visible to Sponsor/AISO.

### 15.4 Evaluation Tool Integrity
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Evaluation tooling (local or external) **SHALL** be subject to A31 supply chain verification and A25 integrity. A compromised evaluation tool **SHALL NOT** be a trusted source.

## 16. Business KPI and Call Intent Observability
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

This section defines supplementary business-outcome and call-intent observability. Each subsection retains its own applicability marker; the parent heading does not broaden those requirements.

### 16.1 Business KPI Observability
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

Observability **SHOULD** include business KPIs: usage, quality and value. Business KPIs **SHALL** be linked to agent_id and available for governance reporting.

### 16.2 Call Intent Logging
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

Observability **SHOULD** include call_intent_logging: intent (purpose), identity, decision and invocation outcome. This supports audit without storing the full prompt.

## 17. End-to-End Lineage
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

End-to-end lineage **SHOULD** be provided: data → model → agent → decision. Lineage **SHALL** allow reconstruction of which data, model and agent participated in a decision, and **SHALL** be available for audit (A10).

Lineage **SHALL** reference intent_fingerprint (**AG3 §6.5**) where applicable, so that the decision can be traced back to the original authorized intent.

## 18. Continuous Adversarial Probing
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

Continuous adversarial probing of registered agents **SHALL** be provided (not only periodic red-team). Probing **SHALL**:

be performed by an automated adversarial agent or equivalent mechanism operating under an explicitly authorized assessment scope;

use isolated assessment resources or an approved production-safe mode, with bounded identity, permissions, network access, data access, and execution time;

not perform irreversible or externally consequential side effects against production users, systems, or third parties unless separately and explicitly authorized under the applicable change and safety controls;

provide a safe termination mechanism and stop when scope, isolation, or safety controls cannot be verified;

cover posture weaknesses, misconfigurations, and policy gaps;

generate findings with severity, evidence, and the assessed scope;

integrate with A21 and AG8 (on critical findings).

Probing **SHALL NOT** itself grant the probing agent production authority or bypass normal authorization. Results **SHALL** be part of continuous evaluation evidence (§13).

## 19. Unified Agent Security Posture
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

A unified agent security posture view **SHOULD** aggregate:

inventory;

vulnerabilities;

misconfigurations;

threat detections;

policy violations.

The view **SHOULD** be available to the security team and integrated with A9/A21.

## 20. Declared vs Enforced Evidence Separation
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

For each ACM evidence **SHALL** be available for four states:

Declared — contract exists and is versioned;

Validated — Contract Check passed;

Enforced — runtime calls PolicyChecker on the side-effect path;

Observed — audit log contains actual decisions.

Absence of evidence for any state is a gap.

### 20.1 Control Degradation Detection
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

The system **SHALL** monitor for the following degradation patterns:

| Pattern | Detection signal |
| --- | --- |
| Declared ≠ Validated | Contract Check failure on an active agent (**AG2 §7.2**) |
| Validated ≠ Enforced | Enforcement layer reports not called on an action that should have triggered it |
| Enforced ≠ Observed | Runtime enforcement decisions not appearing in audit |
| Observed ≠ Declared | Audit shows decisions inconsistent with declared policy |
| Control disappeared | A control endpoint (e.g., policy engine, audit store) becomes unreachable |
| Control degraded | A control's latency, throughput, or coverage falls below baseline |
| Control configuration changed | Configuration hash differs from approved hash |
| Control tampered | Configuration hash differs from approved hash AND change is not attributable to an authorized change process |
On detection of any pattern:

event CONTROL_DEGRADED or CONTROL_TAMPERED **SHALL** be generated;

the affected agent **SHALL** be classified as CONTROL_STATE_UNKNOWN;

execution **SHALL** transition to a safe state per **AG6 §16** (fail-secure);

AISO **SHALL** be notified;

**AG6 §12.11** (Oversight Tampering Prohibition) **SHALL** be consulted to determine whether the degradation was agent-initiated or infrastructure-originated;

the applicable protective response under **AG8 §10** **SHALL** be triggered if the degradation correlates with other anomalies; the minimum protective response applies at the class thresholds stated in **AG8 §10**, while full autonomous containment remains limited to AG-C5+ and its stated triggering conditions.

Applicability and correlation with **AG6 §12.11**:

This §20.1 detection requirement applies to AG-C3+ only. **AG6 §12.11** independently applies at AG-C2+; therefore AG-C2 agents remain subject to **AG6 §12.11** without being subject to this §20.1 requirement.

CONTROL_TAMPERED with an agent-initiated cause → **AG6 §12.11** response (block + incident);

CONTROL_TAMPERED without an agent-initiated cause → infrastructure compromise; incident response per A35;

CONTROL_DEGRADED (no tamper) → operational degradation; recovery per A22.

## 21. MAS Failure Mode Detection
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The observability layer **SHALL** detect the following multi-agent system failure modes.

### 21.1 Miscoordination
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Miscoordination — agents fail to coordinate toward the shared goal. Detection **SHALL** include:

execution loops without progress;

deadlocks (mutual waiting);

livelocks (activity without progress);

repeated handoffs between the same agents;

orchestration where no agent advances the goal.

Detection **SHALL** produce MAS_MISCOORDINATION_DETECTED and **SHALL** trigger **AG4 §11** (MAS failure response).

### 21.2 Conflict
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Conflict — agents pursue mutually incompatible goals. Detection **SHALL** include:

repeated contradictory actions (one agent reverses another's action);

oscillating state changes;

escalation between agents (increasingly aggressive parameter values);

resource contention with escalating priority;

policy-violating attempts to resolve a conflict unilaterally.

Detection **SHALL** produce MAS_CONFLICT_DETECTED and **SHALL** trigger **AG4 §11**. Autonomous containment under **AG8 §10** **SHALL** additionally apply only to AG-C5+ deployments where the applicable severity/confidence threshold is met.

### 21.3 Collusion
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

Collusion — agents coordinate covertly to achieve a goal not authorized by governance. Detection **SHALL** distinguish observed indicators, suspected collusion, and substantiated findings. A single weak or ambiguous anomaly **SHALL NOT** by itself establish collusion or mandate severe containment. Detection **SHALL** consider multiple independent signals, context, baseline behavior, and the potential impact. Detection **SHALL** include:

anomalous message patterns between agents (frequency, timing, content);

coordination that consistently bypasses individual agent ACM constraints via composition;

authority accumulation attempts (**AG4 §6**) that are not random;

synchronized actions that exceed what any single agent was authorized to do;

cooperation that contradicts the Orchestration Map (**AG4 §4**).

Where the evidence meets the predetermined severity and confidence thresholds, detection **SHALL** produce MAS_COLLUSION_DETECTED and **SHALL** trigger **AG8 §10** (autonomous containment) and AISO notification. For unsubstantiated or low-confidence indicators, the system **SHALL** preserve evidence, increase monitoring or initiate proportionate investigation, and avoid irreversible containment solely on that signal. Immediate containment remains required where independently established critical risk or imminent harmful side effects meet the AG8/A21 thresholds.

Collusion detection **SHALL NOT** be based solely on model self-reporting. Deterministic signals (traffic patterns, composition analysis, authority algebra) **SHALL** be primary; AI-based detection **MAY** be supplementary.

### 21.4 Adaptive Tactic Substitution Detection
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The observability layer **SHALL** detect and assess material changes in an agent's or coordinated execution's tactics following a denial, block, restriction, security alert, or other enforcement obstacle, where the execution continues to pursue the same or a materially related objective.

Detection **SHALL** correlate, where available:
- the preceding enforcement decision or security signal and its reason;
- the subsequent change in tool, technique, route, process, identity, execution environment, or delegation pattern;
- the continuity or material relationship of the objective and intended external effect;
- repeated attempts, retries, or handoffs that appear to route around the preceding restriction;
- the applicable Execution Contract, authorized fallback paths, policy, and behavioral baseline.

The requirement **SHALL** cover tactic substitution by a single agent and across delegated or coordinated agents. It **SHALL** include, where observable, changes such as switching privilege-escalation methods, tunnelling or egress paths, payload execution methods, tools, or worker agents after a protective control blocks the prior method.

A change of tactic **SHALL NOT**, by itself, be treated as proof of malicious intent or policy violation. The system **SHALL** distinguish an authorized fallback from an attempt to circumvent a control by evaluating the evidence, objective continuity, authorization scope, and applicable baseline. Detection **SHALL** distinguish observed facts, suspected circumvention, and substantiated findings; a single weak or ambiguous signal **SHALL NOT** alone mandate severe containment.

The attributable A21 monitoring event `TACTIC_SUBSTITUTION_DETECTED` **SHALL** be generated only when the applicable severity threshold under this section is met, consistent with the distinction between observed, suspected and substantiated findings above. Upon generation, the system **SHALL** preserve the linked enforcement and execution evidence and trigger the proportionate **AG8 §10** response. Low-confidence indicators **SHALL** result in evidence preservation, increased monitoring, or proportionate investigation. Detection **SHALL NOT** rely solely on the agent's explanation or self-reporting.

## 22. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | AG-C3+ **SHALL** have an Agent Decision Trace. | AG-C3+ |
| 2 | Agent Map visualisation **SHOULD** be provided. | AG-C3+ (**SHOULD**) |
| 3 | Agent telemetry **SHALL** include agent-specific fields. | AG-C3+ |
| 4 | AG-C4+ agents **SHALL** undergo agent-specific red-teaming under §8, covering the applicable CAIC-native threat scenarios defined in CAIC-AG7-Appendix-B and required by §9. | AG-C4+ |
| 5 | Applicable CAIC-native agent threat scenarios **SHALL** be assessed against the Prevention, Detection, Response, and Evidence elements in CAIC-AG7-Appendix-B. | all |
| 6 | Agent-specific security events **SHALL** be characterized and linked to applicable CAIC-native scenarios and attributable evidence; an observed signal alone is not confirmation. | all |
| 7 | Notifications **SHALL** be attributable. | AG-C2+ |
| 8 | eDiscovery **SHALL** preserve isolation. | AG-C5+ |
| 9 | Where Agent Map visualisation is provided, it **SHALL** match the normative Agent Map. | AG-C3+ (conditional on visualisation) |
| 10 | AG-C4+ **SHALL** have continuous evaluation. | AG-C4+ |
| 11 | Continuous evaluation **SHALL** be independent of the agent. | AG-C4+ |
| 12 | Evaluation evidence **SHALL** be integrity-protected. | AG-C4+ |
| 13 | Evaluation drift **SHALL** trigger review, not auto-block. | AG-C4+ |
| 14 | Continuous evaluation **SHALL NOT** replace A4 validation. | AG-C4+ |
| 15 | Telemetry **SHALL** be OTel-compatible. | AG-C3+ |
| 16 | Evaluation **SHALL NOT** require external egress for sovereign. | sovereign |
| 17 | Evaluation tooling **SHALL** be integrity-protected. | AG-C4+ |
| 18 | Decision-to-trace linkage **SHOULD** be provided. | AG-C3+ (**SHOULD**) |
| 19 | Business KPIs **SHOULD** be observable. | AG-C3+ (**SHOULD**) |
| 20 | End-to-end lineage **SHOULD** be provided. | AG-C4+ (**SHOULD**) |
| 21 | Bias **SHALL** be an evaluation domain. | AG-C5+ |
| 22 | Simulation **SHALL** be an evaluation domain. | AG-C5+ |
| 23 | Continuous probing **SHALL** exist. | AG-C5+ |
| 24 | A unified posture view **SHOULD** be provided. | AG-C3+ (**SHOULD**) |
| 25 | Cross-provider audit correlation **SHOULD** be maintained. | AG-C3+ (**SHOULD**) |
| 26 | Declared vs enforced evidence **SHALL** be separable. | AG-C3+ |
| 27 | PolicyDecision minimum **SHALL** be enforced for all enforcement checks (baseline fields for AG-C1/AG-C2; full minimum for AG-C3+). | all enforcement checks |
| 28 | Hybrid tracing **SHALL** link semantic and operational events. | AG-C3+ |
| 29 | Hybrid tracing **SHALL** support causal-chain reconstruction. | AG-C5+ |
| 30 | MAS miscoordination **SHALL** be detected. | AG-C4+ |
| 31 | MAS conflict **SHALL** be detected and **SHALL** trigger the applicable response under **AG4 §11**, including containment scoped to the implicated agents or orchestration branch. | AG-C4+ |
| 32 | MAS collusion **SHALL** be detected; autonomous containment **SHALL** apply where the applicable evidence and severity/confidence threshold are met. | AG-C5+ |
| 33 | Collusion detection **SHALL NOT** rely solely on model self-reporting. | AG-C5+ |
| 34 | Control degradation **SHALL** be detected in near-real-time. | AG-C3+ |
| 35 | Control tampering **SHALL** be classified distinctly from infrastructure degradation. | AG-C3+ |
| 36 | Every enforcement check **SHALL** have a reconstructable PolicyDecision record with governing control version and A10 evidence linkage. | all enforcement checks |
| 37 | Hybrid tracing **SHALL** distinguish causal links from correlation references. | AG-C3+ |
| 38 | Continuous adversarial probing **SHALL** remain within authorized scope and bounded safety controls. | AG-C5+ |
| 39 | Collusion response **SHALL** be proportionate to evidence confidence and severity. | AG-C5+ |
| 40 | Evaluator unavailability **SHALL** be recorded as run failure, not PASS or result FAIL. | AG-C4+ |
| 41 | Material tactic substitution following a protective enforcement event **SHALL** be detected and assessed. | AG-C4+ |
| 42 | Evaluation assets, evaluator configuration and evidence channels **SHALL** be protected from target-agent manipulation. | AG-C4+ |
## 23. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| AG-C3+ without Decision Trace | PROHIBITED | AG-C3+ |
| Agent telemetry without agent_id | PROHIBITED | AG-C3+ |
| Red-team without agent-specific scenarios | PROHIBITED | AG-C4+ |
| Agent Map visualisation provided without required access control | PROHIBITED | AG-C3+ (conditional on visualisation) |
| eDiscovery without audit | PROHIBITED | AG-C5+ |
| Notification with secrets | PROHIBITED | AG-C2+ |
| AG-C4+ without continuous evaluation | PROHIBITED | AG-C4+ |
| Evaluation dependent only on the agent | PROHIBITED | AG-C4+ |
| Evaluation evidence without integrity | PROHIBITED | AG-C4+ |
| Continuous evaluation replacing A4 | PROHIBITED | AG-C4+ |
| Telemetry without OTel compatibility | PROHIBITED | AG-C3+ |
| Evaluation with mandatory external egress for sovereign | PROHIBITED | sovereign |
| Evaluation tooling without integrity check | PROHIBITED | AG-C4+ |
| Evaluation assets, scoring oracle or evidence channels modifiable by the target agent | PROHIBITED | AG-C4+ |
| Decision without required Agent Decision Trace linkage to A10 | PROHIBITED | AG-C3+ |
| Enforcement decision without a required PolicyDecision record or A10 evidence linkage | PROHIBITED | all enforcement checks |
| Missing declared-vs-enforced separation | PROHIBITED | AG-C3+ |
| Semantic trace without operational trace | PROHIBITED | AG-C3+ |
| MAS failure detected without response | PROHIBITED | AG-C4+ |
| Substantiated collusion meeting the applicable severity/confidence threshold without required autonomous containment under AG8 §10 | PROHIBITED | AG-C5+ |
| Collusion detection based solely on model self-reporting | PROHIBITED | AG-C5+ |
| Material tactic substitution after a protective block left unmonitored | PROHIBITED | AG-C4+ |
| Control degradation undetected | PROHIBITED | AG-C3+ |
| Control tampering treated as infrastructure-only | PROHIBITED | AG-C3+ |
## 24. Requirement Level Summary (AG7)
| Section | Level | Applies To |
| --- | --- | --- |
| §2 Scope | **MUST** | all |
| §4 Agent Decision Trace | **MUST** | AG-C3+ |
| §4.1 PolicyDecision minimum | **MUST** | all enforcement checks |
| §4.2 Divergence-point detection | **SHOULD** | AG-C3+ |
| §4.3 Immutable decision trail | **MUST** | AG-C3+ |
| §4.4 Cross-provider audit correlation | **SHOULD** | AG-C3+ |
| §5 Agent telemetry | **MUST** | all (baseline); extended fields AG-C3+ |
| §6 Agent Map visualisation | **SHOULD** | AG-C3+ |
| §8 Red-teaming | **MUST** | AG-C4+ |
| §9 Threat scenario coverage and security event characterization | **MUST** | all |
| §11 Notification events | **MUST** | AG-C2+ |
| §12 eDiscovery | **MUST** | AG-C5+ |
| §13 Continuous evaluation | **MUST** | AG-C4+ |
| §13.9 Evaluation reporting | **SHOULD** | AG-C5+ |
| §13.10 Baseline evaluator library | **SHOULD** | AG-C4+ |
| §13.11 Custom evaluation criteria | **SHOULD** | AG-C4+ |
| §13.12 Closed-loop improvement | **SHOULD** | AG-C4+ |
| §13.13 Trust score | **MAY** | AG-C3+ |
| §13.15 Evaluation environment and benchmark integrity | **MUST** | AG-C4+ |
| §14 Telemetry standardization | **MUST** | AG-C3+ |
| §14.5 Hybrid tracing | **MUST** (AG-C3+) / **MUST** with causal-chain (AG-C5+) | AG-C3+ / AG-C5+ |
| §15 Evaluation sovereignty | **MUST** | sovereign |
| §16.1 Business KPI observability | **SHOULD** | AG-C3+ |
| §16.2 Call intent logging | **SHOULD** | AG-C3+ |
| §17 End-to-end lineage | **SHOULD** | AG-C4+ |
| §18 Continuous adversarial probing | **MUST** | AG-C5+ |
| §19 Unified security posture | **SHOULD** | AG-C3+ |
| §20 Declared vs enforced evidence | **MUST** | AG-C3+ |
| §20.1 Control degradation detection | **MUST** | AG-C3+ |
| §21 MAS failure mode detection | **MUST** | AG-C4+ |
| §21.1 Miscoordination | **MUST** | AG-C4+ |
| §21.2 Conflict | **MUST** | AG-C4+ |
| §21.3 Collusion | **MUST** | AG-C5+ |
| §21.4 Adaptive tactic substitution detection | **MUST** | AG-C4+ |
## 25. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** all

Agent telemetry, decision traces, evaluation scores and agent self-reports **SHALL NOT**, by themselves, constitute proof of valid authorization, control effectiveness or conformity. Such determinations **SHALL** be supported by applicable authoritative control records and independently verifiable evidence. Evidence **SHALL** retain the attribution required by A10 §6 and the integrity and independent-verification properties required by A25 §§8, 11 and 29, as applicable to the Risk Class and evidence class. Where validation is required by A4, it **SHALL** follow §§9, 32 and 35, with independence as required by A4 §35 for the applicable Risk Class; applicable independent assessment and evidence verification **SHALL** follow AG9 §§7.3–7.4.

## 26. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG7 |
| Title | Observability, Evaluation & Red-Teaming |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A4, A20, A21 |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
