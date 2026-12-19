# CAIC-A20 — Runtime Observability & AI Tracing

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory architecture for Runtime Observability and AI Tracing for AI systems subject to CAIC.
CAIC-A20 ensures: runtime visibility; distributed tracing; Decision Trace; execution tracing; agent tracing; orchestration handoff tracing; tool/MCP invocation visibility; RAG/retrieval visibility; policy-decision visibility; autonomy-decision visibility; linkage of runtime traces with CAIC-A10 Audit Architecture; provision of evidence for investigations; observability health; detection of loss of visibility as an operational/compliance condition; support for CAIC-A21 Continuous Security Monitoring; support for CAIC-A4 Security Validation; support for CAIC-A5 Compliance & Assurance; support for AISO and incident investigation.
CAIC-A20 is not an authorization mechanism, security detection, or policy enforcement mechanism.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Decision Trace | The structured evidence record defined in §9. |
| decision_trace_id | The linkage identifier defined in §11. |
| Observability Health State | The state machine defined in §37. |
| Observable Surface | The telemetry data that A20 determines exists and is preserved (§41.1). |
| Interpretive Layer | The pattern analysis that A21 performs on the observable surface (§41.1). |
| PESB | Pre-Execution Security Boundary, defined in CAIC-A31 §48. |
| Composite Autonomy | The MAX() formula defined in CAIC-A16 §17.1. |
| Enforcement Outcome Vocabulary | The canonical mapping defined in CAIC-A16 §26.1. |
| Sovereignty Domains Checklist | The canonical checklist defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A20 applies to: AI applications; AI agents; multi-agent systems; AI orchestration; model gateways; inference services; MCP/tool-enabled systems; RAG systems; AI APIs; autonomous execution environments; enterprise AI; sovereign AI; private cloud; on-premise deployments; edge deployments; air-gapped environments; hybrid environments.
The deployment technology does not exempt the system from the requirements of CAIC-A20.

## 3. Architectural Role

CAIC-A20 is the CAIC observability and tracing layer.

Functional responsibility map:
- CAIC-A20 — produces runtime telemetry, execution traces, and Decision Trace evidence.
- CAIC-A10 — maintains the normative audit record and links to relevant trace evidence.
- CAIC-A21 — analyzes observable telemetry for behavioral and security-relevant signals.
- CAIC-A25 — provides cross-cutting cryptographic integrity protection for evidence where required.
- CAIC-A5 — consumes applicable evidence for compliance assessment.
- Governance, incident response, and certification functions consume the outputs within their respective mandates.
CAIC-A20 provides detailed execution context. CAIC-A10 stores normative audit records. CAIC-A21 analyzes telemetry and behavioral/security signals.
CAIC-A20 does not replace CAIC-A10 or CAIC-A21.

## 4. Fundamental Principles

1. Observability ≠ Audit ≠ Security Monitoring — These are distinct functions.
2. Controlled Execution MUST Be Observable — Security-relevant actions must be reconstructable.
3. Decision Trace Required — L3 and above systems must maintain Decision Traces.
4. Trace Correlation — All traces must be correlatable through common identifiers.
5. Trace Integrity — Traces must be protected against unauthorized modification.
6. Trace Access Control — Access to traces must be authorized and auditable.
7. Secret Protection — Secrets must not appear in traces.
8. Data Minimization — Only necessary data should be captured (per CAIC-A33 §16).
9. Tenant Isolation — Cross-tenant trace access is prohibited.
10. Sovereignty Awareness — Telemetry must respect sovereign boundaries (per CAIC-A33 §34.1).
11. Observability Health — The observability system itself must be monitored.
12. Fail-Secure — Observability loss must not result in unrestricted execution.
13. Reference-Not-Restate — Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A16 §26.1, CAIC-A16 §17.1, CAIC-A31 §48, CAIC-A33 §16, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Observability ≠ Audit ≠ Security Monitoring

| Protocol | Primary Function |
| --- | --- |
| CAIC-A10 | Immutable audit/evidence record |
| CAIC-A20 | Runtime observability and trace evidence |
| CAIC-A21 | Continuous security monitoring and detection |
CAIC-A20 provides detailed execution context. CAIC-A10 stores normatively significant audit records. CAIC-A21 analyzes telemetry and behavioral/security signals.
CAIC-A20 does not replace CAIC-A10 or CAIC-A21.

## 6. Mandatory Applicability

Observability MUST be implemented:
1. for L3 and above systems;
2. for systems with controlled tool invocations;
3. for agent systems;
4. for multi-agent systems;
5. for systems where a Decision Trace is required;
6. for execution paths defined by CAIC-A16;
7. for systems subject to HIGH or CRITICAL risk requirements;
8. in other cases established by CAIC-A3, CAIC-A5, CAIC-A7, CAIC-A12, or the applicable Compliance Profile.
For L0–L2 systems, a separate Full Decision Trace is not automatically required solely by the Autonomy Level. Full Decision Trace SHALL be required where mandated by the applicable Risk Class requirements, Compliance Profile, or other applicable CAIC-A requirement.

The absence of a Full Decision Trace requirement SHALL NOT exempt the system from mandatory observability, security-relevant policy evaluation traceability, or the collection, preservation, and availability of Audit Evidence required by applicable CAIC-A protocols. Such evidence SHALL remain sufficient to support the applicable audit, compliance, and incident-investigation requirements.
However, mandatory telemetry for security/compliance controls MUST still be preserved, and retention SHALL follow §23.

## 7. Distributed Trace Model

Each controlled execution request SHOULD have:
trace_id
trace_id SHALL be preserved throughout the applicable execution path:
```text
Request
   ↓
Identity
   ↓
CAIC-A16
   ↓
Policy
   ↓
Model
   ↓
CAIC-A17 / CAIC-A18 / CAIC-A19
   ↓
Tool / Agent / RAG
   ↓
Post-Execution
   ↓
Response
```
In distributed execution, the trace context MUST be transferred between controlled components.

## 8. Trace Context

Trace context SHOULD include, where applicable: trace_id; parent_span_id; span_id; decision_trace_id; execution_id; transaction_id; `config_transaction_id`; system_id; tenant_id; workload identity; agent identity; tool identity; model identity; `policy_set_id`; `policy_set_version`; exact evaluated Policy Object references (`policy_id` and `policy_version`); Policy Decision Reference (`decision_id`); risk class; autonomy level; execution state. `config_transaction_id` SHALL carry the configuration transaction value represented by the Policy Configuration Binding under CAIC-A3 §15.3 and SHALL NOT be conflated with the trace/request `transaction_id`.
Excessive personal or secret data SHALL NOT be included unnecessarily.

## 9. Decision Trace

For L3 and above systems, a Decision Trace SHALL exist.

The Decision Trace is a structured evidence record of controlling decisions.

Each mandatory Decision Trace SHALL satisfy the mandatory evidence and traceability requirements established by §§10–11, §20, and all other applicable mandatory requirements of this protocol and referenced CAIC control protocols.

The SHOULD requirements in this section concern additional diagnostic detail only. They SHALL NOT qualify, weaken, or replace any applicable SHALL or MUST requirement established elsewhere.

Additional diagnostic detail SHOULD be captured, where applicable and permitted by data-minimization and confidentiality requirements, including:

- detailed autonomy checks and state transitions;
- human approval and intervention details;
- tool invocation details;
- agent transitions and handoffs;
- RAG retrieval details;
- additional security-relevant runtime state;
- escalation details and diagnostic context.

This section SHALL NOT require a full Decision Trace where such a trace is not otherwise required by the applicable Risk Class or Compliance Profile.

## 10. Decision Trace Is Not Chain-of-Thought

The standard does not require storage of the model's internal chain-of-thought.
The Decision Trace SHALL describe: what happened, which controlling decisions were made, and which enforcement boundaries were applied.
It is not required to disclose: hidden internal model reasoning; private chain-of-thought; internal latent representations; other internal reasoning mechanisms, unless they are necessary controlled evidence.


## 11. Decision Trace ID

Each mandatory Decision Trace SHALL have:
decision_trace_id
decision_trace_id SHALL be linked to: trace_id; execution_id.

Each mandatory Decision Trace SHALL preserve resolvable references to:

- `execution_context_ref` — the exact immutable Execution Context applicable to the execution, as defined by CAIC-A23 §51;
- `authorization_decision_ref` — the specific authoritative Runtime Authorization Decision applicable to the same execution, as defined by CAIC-A16 §27.

Both references SHALL resolve to the authoritative records and SHALL correspond to the same `execution_id` as the Decision Trace.

The `policy_decision_ref` field SHALL NOT substitute for `authorization_decision_ref`.

If an audit event exists, it SHALL also have a link to CAIC-A10.
Absence of required linkage is NON-COMPLIANCE.

## 12. Trace Spans

The observability implementation SHOULD use structured spans for significant execution stages.
Minimum recommended spans: request; authentication; authorization; policy evaluation; model invocation; agent execution; tool invocation; MCP interaction; RAG retrieval; context assembly; human approval; post-validation; response; termination; error; emergency action.
The implementation MUST preserve semantically equivalent visibility even when using technology other than OpenTelemetry.

## 13. OpenTelemetry

OpenTelemetry SHOULD be used as the preferred vendor-neutral telemetry standard.
The standard does not require a specific telemetry vendor.
Permitted: OpenTelemetry; compatible tracing systems; enterprise observability platforms; sovereign/local observability stacks; custom implementations while preserving the required CAIC visibility.
Vendor lock-in SHALL NOT be a mandatory condition for CAIC-A20 conformance.

## 14. AI-Specific Telemetry

AI observability SHOULD include, where applicable: model identifier; model version; provider identifier; request type; inference latency; token usage; tool usage; agent activity; retrieval activity; policy decisions; blocked executions; escalations; retries; failures; execution state transitions.
Telemetry SHALL be sufficient to reconstruct the security-relevant execution path.

## 15. Model Invocation Trace

For controlled model invocation, the following SHOULD be recorded: model_id; model_version; provider; invocation start; invocation end; latency; execution context reference; policy context; authorization result; result status; trace identifiers.
Raw sensitive prompt storage. Raw sensitive prompts SHOULD NOT be stored in full unless required by the applicable profile.
Raw sensitive prompt storage SHALL follow the Data Minimization principle of CAIC-A33 §16, applied specifically to model invocation telemetry.

## 16. Tool Invocation Trace

For controlled tools, visibility MUST be provided: tool identifier; tool/server identifier; requester; agent identity; invocation start/end; authorization decision; execution result; error state; related trace_id; related decision_trace_id.
CAIC-A20 provides visibility. CAIC-A17 provides MCP/tool authorization.

## 17. Agent Trace

For agent systems, tracing MUST be provided: agent execution; agent identity; parent agent; child agent; execution transitions; capability requests; tool calls; termination; escalation; failures.
Agent tracing MUST allow determination of which agent initiated or continued the controlled action.

## 18. Multi-Agent Handoff Trace

For multi-agent systems, each security-relevant handoff SHALL be linked to: source_agent; destination_agent; trace_id; parent_execution; child_execution; execution_context.
Trace SHALL allow reconstruction of:
```text
Orchestrator
      ↓
Agent A
      ↓
Agent B
      ↓
Tool
      ↓
External Action
```

Trace Break is PROHIBITED.

### Trace Break Detection

A Trace Break SHALL be considered confirmed only where a required security-relevant handoff relationship under this section cannot be established from attributable and integrity-protected records after the applicable telemetry delivery window.

The applicable Compliance Profile or operational policy SHALL define or reference a bounded delivery window before the multi-agent execution subject to this section begins. This requirement SHALL NOT establish a universal delivery interval. If no such window is defined or referenced, the implementation is NON-COMPLIANT with this requirement; elapsed time alone SHALL NOT be used to confirm an absence- or loss-based Trace Break. Contradictory or invalid linkage remains subject to evaluation under this section.

Expiry of the delivery window SHALL trigger evaluation of the handoff relationship but SHALL NOT, by itself, establish a Trace Break.

A missing required handoff record or parent/child execution record SHALL NOT be classified as a Trace Break while the record remains durably preserved, pending delivery, or otherwise recoverable in accordance with §37.1.

A Trace Break SHALL be confirmed where, after the applicable delivery window, the required handoff linkage cannot be established and any of the following applies:

- a required handoff or parent/child execution record is classified as LOSS_CONFIRMED under §37.1 and the linkage cannot be reconstructed from other attributable records;
- a required handoff or parent/child execution record is absent, with no durable preservation, pending delivery, or recoverable copy, and the linkage cannot be reconstructed from other attributable records;
- authoritative records are available but the required parent/child linkage is invalid, contradictory, or cannot be resolved to the corresponding executions after applying applicable access controls. Legitimate access denial alone SHALL NOT establish that a record is absent, invalid, or contradictory.

The absence of an optional span omitted under an authorized sampling policy SHALL NOT, by itself, constitute a Trace Break, provided that all mandatory handoff linkage required by this section remains preserved. A span that itself constitutes required handoff linkage under this section SHALL NOT be treated as an optional span for this exception. Sampling SHALL NOT be used to omit mandatory security-relevant handoff linkage.

A change of trace_id, including a trace restart or creation of a new trace at a trust boundary, SHALL NOT, by itself, constitute a Trace Break where the applicable trust-boundary controls permit that transition and the causal relationship between the applicable parent_execution and child_execution remains explicitly attributable and resolvable. Such causal linkage MAY be represented through an explicit cross-trace reference or equivalent integrity-protected relationship; it SHALL NOT be inferred from timestamps or matching identifiers alone.

Each confirmed Trace Break SHALL be recorded through an attributable Audit Record with event_type `trace_break`, in accordance with CAIC-A10 §§6–7.13. Where multiple confirmed Trace Breaks arise from the same operational cause, a single attributable `trace_break` event MAY aggregate them, provided that each affected handoff is individually identifiable within the event record and remains resolvable to its own execution records. The event SHALL preserve the identifiers and references available from authoritative records for each affected handoff, including source_agent, destination_agent, trace_id, parent_execution, child_execution, and execution_context. Any required identifier that was not generated or cannot be resolved SHALL be explicitly identified as absent or unresolvable; it SHALL NOT be fabricated. The event SHALL also identify the reason and detection basis, applicable delivery and recovery state, event occurrence time, and responsible component or actor, where determinable.

Where a confirmed Trace Break renders incomplete or unresolvable a Decision Trace referenced by a CAIC-A10 Audit Record, both the `trace_break` event and the applicable CAIC-A10 §6.1 evidence-incompleteness record SHALL be generated; they describe distinct conditions and SHALL NOT substitute for one another.

For this section, a security-critical Controlled Action means a Controlled Action whose unauthorized execution or misclassification would materially affect a CAIC-assured security property identified by the applicable Compliance Profile.

A confirmed Trace Break affecting a security-critical Controlled Action or crossing an agent trust boundary SHALL be reported to CAIC-A21 for security analysis. Other confirmed Trace Breaks SHALL remain subject to the applicable CAIC-A10 evidence and operational handling requirements.

Detection of a Trace Break SHALL NOT, by itself, establish a security incident. Security-event classification and incident determination remain governed by CAIC-A21 §§13–15.

CAIC-A20 provides visibility. CAIC-A8 §8.6 (Orchestration Map) defines orchestration governance.

## 19. RAG Observability

For security-relevant RAG execution, the following SHOULD be recorded: retrieval request; collection/source identifier; authorization result; classification; provenance reference; retrieval result status; embedding/version reference; context assembly; filtering; blocked retrieval; related trace_id.
CAIC-A19 is the authority for RAG security controls. CAIC-A20 does not replace CAIC-A19.

## 20. Policy Decision Visibility

Security-relevant policy evaluations SHALL be traceable.
At minimum, the following SHALL be available in the corresponding trace evidence: `policy_set_id`; `policy_set_version`; exact evaluated Policy Object references (`policy_id` and `policy_version`); Policy Configuration Binding reference; `config_transaction_id`; Policy Decision Reference (`decision_id`); decision; decision timestamp; evaluation context reference; policy engine identity; related execution; related trace.
The required visibility under this section does not require a full Decision Trace where such a trace is not otherwise required by the applicable Risk Class or Compliance Profile.

It is not required to store full confidential policy content if not necessary.

## 21. Autonomy Visibility

For L2–L5 execution, the following SHOULD be recorded: allowed_autonomy; effective_autonomy; requested_capability; authorized_capability.
Multi-agent execution. For multi-agent execution, effective_autonomy SHALL follow the Composite Autonomy MAX() formula defined in CAIC-A16 §17.1 (MAX across orchestrator and sub-agents). Averaging is PROHIBITED.
When the autonomy state changes, the trace SHALL allow establishment of: original autonomy state; change; reason; authorization; resulting state.
CAIC-A20 provides evidence. CAIC-A2 / CAIC-A3 / CAIC-A16 / CAIC-A18 define the corresponding governance and enforcement controls.

## 22. Human Oversight Trace

If human approval or intervention applies, the trace SHOULD record: approval/intervention event; human authority reference; decision; timestamp; execution context; scope; resulting action.
Human identity SHALL be attributable according to the applicable IAM model.

### 22.1 Deferred Human Oversight Obligation Trace

This subsection applies to Deferred Obligation Records of both types: `Approval` and `Human_Review`, as defined under CAIC-A3 §21.

Where a Deferred Approval or Deferred Human Review obligation applies, the applicable runtime trace evidence SHALL preserve the traceable lifecycle of that obligation in relation to the controlled execution.

The trace evidence SHALL capture, as applicable:

- obligation creation and its originating Policy Decision Reference (`decision_id`);
- the obligation identifier and reference to its authoritative workflow/task record;
- the associated `execution_id` and `trace_id`;
- obligation status transitions, including `OUTSTANDING`, `FULFILLED`, `OVERDUE`, `FAILED`, and `SUPERSEDED`;
- fulfillment submissions, validation outcomes, rejection events, and fulfillment evidence references;
- event timestamps and the responsible human authority or system component;
- the resulting execution or workflow consequence, where applicable.

The trace evidence SHALL preserve sufficient correlation to reconstruct the relationship between the originating policy decision, the obligation, its lifecycle events, the associated execution, and the resulting human oversight outcome.

Where corresponding CAIC-A10 audit events exist, the trace SHALL preserve resolvable references to those events.

CAIC-A20 provides runtime traceability and observability. The authoritative obligation status SHALL remain maintained under CAIC-A3 §21, audit event history SHALL remain governed by CAIC-A10 §7.12, and runtime enforcement SHALL remain governed by CAIC-A16 §28.5. Trace evidence SHALL NOT replace or redefine those authoritative records or controls.

## 23. Trace Storage and Retention

Decision traces SHALL: be stored separately from the base CAIC-A10 audit record or logically separated from it; have a decision_trace_id; preserve integrity properties; be protected against unauthorized modification; have controlled access; be preserved according to retention requirements.

### 23.1 Retention Synchronization with CAIC-A10

Decision Trace is Audit Evidence and SHALL be retained in accordance with CAIC-A10 §14 and the applicable Risk Class, regardless of whether a CAIC-A10 Audit Record references it.

Where a Decision Trace is retained, the resolvability requirements of CAIC-A10 §6.1 SHALL apply for the duration of the Decision Trace's retention to both:

- the Execution Context referenced by `execution_context_ref`; and
- the Runtime Authorization Decision referenced by `authorization_decision_ref`.

Tool monitoring records that constitute Audit Evidence, including tool invocation evidence required by CAIC-A10 §8, SHALL be retained in accordance with CAIC-A10 §14 and the applicable Risk Class.

Tool telemetry that does not constitute Audit Evidence SHALL be retained in accordance with the applicable Compliance Profile and operational retention policy. This subsection establishes no separate baseline retention period for such telemetry.

For L0–L2 telemetry required by the applicable Compliance Profile (other than Decision Trace), where it constitutes Audit Evidence under applicable CAIC-A10 evidence requirements, including §8 where applicable, retention SHALL comply with CAIC-A10 §14 and the applicable Risk Class. Where such telemetry does not constitute Audit Evidence, retention SHALL be determined by the applicable Compliance Profile and operational retention policy.

Where a retained record is referenced by one or more CAIC-A10 Audit Records, its retention SHALL NOT be shorter than the longest applicable retention period among those Audit Records. This requirement reflects the resolvability requirements of CAIC-A10 §6.1 and the retention requirements of CAIC-A10 §14, and does not establish a separate retention mechanism.

A stricter Compliance Profile MAY establish a longer period.

## 24. Trace Retention

Trace retention SHALL consider: risk class; autonomy; legal requirements; compliance profile; incident status; investigation requirements; audit retention; sovereignty requirements.
An active investigation MAY require preservation beyond ordinary retention.
A trace that is part of incident evidence SHALL NOT be deleted until the applicable preservation period has ended.

## 25. Trace Integrity

Decision traces SHOULD be protected against: deletion; silent modification; substitution; unauthorized insertion; unauthorized access.
Integrity SHALL be compatible with: CAIC-A10; CAIC-A22; CAIC-A25.
For evidence of normative significance, cryptographic proof of integrity SHALL be provided according to CAIC-A25.

## 26. Trace Access Control

Access to traces SHALL be provided only to authorized subjects.
Minimum requirements: least privilege; role-based or attribute-based authorization; tenant isolation; purpose limitation; privileged access control; access logging.
Viewing or exporting a security-relevant trace is a security-relevant action.
Such access SHALL be auditable through CAIC-A10.

## 27. Trace Data Protection

Traces may contain: user input; model output; tool input; tool output; retrieved data; execution metadata; identifiers; security context.
Therefore, trace storage SHALL comply with applicable: CAIC-A3 data policies; CAIC-A30 secrets/key controls; CAIC-A33 data security/privacy; access controls; applicable legal requirements.

## 28. Secret Protection

Secret values SHALL NOT be included in traces, whether in plaintext or encrypted form.

These include, but are not limited to: API keys; access tokens; passwords; private keys; session secrets; authentication credentials; signing and HMAC material.

A reference to a secret MAY appear in a trace only within protected internal execution metadata that is not accessible to the model or agent, as defined by CAIC-A30 §41. A reference SHALL NOT appear in any trace portion accessible to the model or agent.

Masking and redaction SHALL comply with CAIC-A30 §40.

## 29. Data Minimization

CAIC-A20 SHOULD retain the minimum necessary set of data for: observability; security investigation; compliance; operational troubleshooting; forensic reconstruction.
Full copying of input/output SHALL NOT be considered a mandatory requirement by itself.
If metadata or hashed references are sufficient, preference SHOULD be given to them.
Data minimization SHALL follow the general principle defined in CAIC-A33 §16 (Data Minimization). This section adds observability-specific application notes.

## 30. Tenant Isolation

In multi-tenant deployments, trace data SHALL be tenant-aware.
A tenant SHALL NOT be able to obtain traces from another tenant.
Cross-tenant trace access without explicit authorization is PROHIBITED.
Trace identifiers SHALL NOT by themselves grant access to data.

## 31. Sovereign Observability

For sovereign deployments, the observability infrastructure SHALL comply with the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to the observability domain.
The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to observability infrastructure.
If observability data leaves the sovereign boundary, such egress SHALL be: explicitly permitted; policy-controlled; attributable; auditable.
The need to use an external observability vendor SHALL NOT automatically be considered permission for cross-border or sovereignty-boundary egress.

## 32. Local / On-Premise / Air-Gapped Observability

Local or air-gapped deployment does not exempt the system from CAIC-A20.
In such environments, observability MAY use: local collector; local trace storage; local metrics backend; local logging stack; offline export; controlled evidence transfer.
If external telemetry is unavailable, the implementation MUST preserve the required local visibility.

## 33. External Observability

External observability MAY be used only if applicable requirements are satisfied: CAIC-A3 policies; CAIC-A25 API controls; CAIC-A29 tenant controls; CAIC-A30 key controls; CAIC-A33 privacy controls; sovereignty requirements; vendor/subprocessor controls.
Telemetry export SHALL be an explicit policy decision, not an implicit behavior of the SDK or vendor integration.

## 34. Observability Metrics

CAIC-A20 MUST provide applicable operational metrics.
At minimum, the following SHOULD be supported: request volume; execution latency; model invocation rate; tool invocation frequency; agent execution activity; RAG retrieval activity; error rate; timeout rate; blocked execution events; escalation events; trace availability; trace ingestion health; trace storage health.
CAIC-A20 does not establish security thresholds. Thresholds and security detection are defined by CAIC-A3 / CAIC-A21.

## 35. Trace Health

The observability infrastructure itself SHALL have a health state.

At minimum, the following eleven parameters SHALL be monitored:

1. trace capture availability;
2. trace storage availability;
3. collector availability;
4. event pipeline health;
5. trace-to-CAIC-A10 linkage;
6. telemetry ingestion;
7. clock/timestamp health;
8. export health;
9. query/retrieval availability;
10. PESB / integrity verification status (per CAIC-A31 §48 — Pre-Execution Security Boundary), where applicable to the deployment profile;
11. telemetry delivery durability and capacity, including durable-buffer or persistent-storage availability, pending delivery and retry state, available capacity, overflow conditions, and availability of a recoverable sender-side copy.

The PESB parameter (parameter 10) reports the observable status of the PESB check. The PESB check itself is defined in CAIC-A31 §48; A16 §10 and A17 §32 are the primary consumers.

Health status SHOULD have a machine-readable form. The per-parameter detail is defined in §53.

## 36. Observability Failure

If mandatory observability infrastructure is unavailable or degraded, the system SHALL determine the required execution response separately from the Observability Health State, based on risk class, autonomy, compliance profile, applicable policy, and the affected mandatory control.
The execution response MAY be SAFE DEGRADATION, RESTRICT, or BLOCK, as permitted by the applicable profile and policy and consistent with CAIC-A16.
For L3 and above, continued controlled execution without mandatory Decision Trace infrastructure SHALL NOT be considered CAIC-compliant.
If the applicable profile or policy requires BLOCK, execution SHALL be stopped through CAIC-A16.

## 37. Partial Observability — Health State Machine

Partial loss of telemetry SHALL be distinguishable from complete loss of observability.
The Observability Health State Machine SHALL use the following states:
- HEALTHY
- DEGRADED
- PARTIAL
- UNAVAILABLE
- UNKNOWN
These states describe observability health only. They are not execution outcomes and do not prescribe a mandatory sequential progression. A failure or loss of telemetry MAY cause a direct transition from any state to any other state supported by the observed conditions, including directly from HEALTHY to UNAVAILABLE or UNKNOWN.
State meanings:
- HEALTHY — all mandatory parameters healthy.
- DEGRADED — one or more mandatory parameters degraded.
- PARTIAL — one or more mandatory parameters unavailable and telemetry is incomplete.
- UNAVAILABLE — observability infrastructure is not operational.
- UNKNOWN — health cannot be determined; apply the more restrictive handling required by the applicable profile and policy.
Loss of security-relevant telemetry SHALL be explicitly recorded. Telemetry loss SHALL NOT automatically be interpreted as absence of a security event.
Execution response SHALL be determined separately under §36 and §48; an observability health state does not, by itself, prescribe a specific execution outcome.

## 37.1 Delivery Durability and Loss Classification

Mandatory telemetry SHALL be protected against silent loss during collection, buffering, transfer, and ingestion.

The implementation SHALL provide delivery durability controls appropriate to the applicable workload, risk profile, and Compliance Profile. Such controls SHALL include, where applicable, durable buffering or persistent storage, retry, capacity management, and detection of delivery failures.

This section does not prescribe a universal buffer size, retry count, retry interval, recovery point objective, or storage technology.

Delivery durability SHALL distinguish the following per-record conditions:

- DURABLY_PRESERVED — the telemetry record is retained in a durable buffer or persistent storage and remains available for delivery or subsequent recovery.
- DEGRADED — the only retained copy is in volatile or in-memory storage, or delivery capacity is materially impaired. The record is not yet classified as lost while a retained or recoverable copy still exists.
- LOSS_CONFIRMED — no retained or recoverable copy of the mandatory telemetry record remains, and restoration or recovery of that record is no longer possible.

A record awaiting retry or delivery SHALL NOT be classified as lost while a durable or otherwise recoverable copy remains available.

A record rejected at intake SHALL NOT be classified as lost where the sender retains a recoverable copy and can retry delivery.

Temporary unavailability, delayed ingestion, retry exhaustion, or an initial inability to verify delivery SHALL NOT, by itself, establish telemetry loss.

Telemetry loss SHALL be classified as confirmed only when no retained or recoverable copy remains and the record cannot be restored or recovered.

Examples of conditions resulting in confirmed loss include:

- buffer overflow or intake rejection where no recoverable copy is retained by the sender or another applicable preservation mechanism;
- retry termination after the record has left durable storage, where no other recoverable copy remains;
- loss of an in-memory-only record following restart or failure, where the record cannot be recovered from another source.

Where only an in-memory copy remains, delivery durability SHALL be classified as DEGRADED until the record is either durably preserved or its loss is confirmed.

For an overflow condition, the presence of a recoverable sender-side copy SHALL result in DEGRADED rather than LOSS_CONFIRMED, provided that no other condition has made the record irrecoverable. The absence of a sender-side copy SHALL result in LOSS_CONFIRMED only where no other retained or recoverable copy exists.

Overflow or other capacity-related failure SHALL NOT result in silent loss. It SHALL be reflected in the applicable delivery-durability health parameter and SHALL trigger the applicable Observability Health State transition under §37, as determined by the observable conditions under §37 and not by this subsection. Such a transition SHALL NOT, by itself, prescribe an execution outcome; execution response remains governed by §§36 and 48.

A confirmed telemetry loss SHALL be recorded through one attributable audit event of event type `telemetry_loss` for the corresponding incident, batch, or defined time window. The event SHALL contain a complete structured enumeration of the affected records, using their original `event_id` values or resolvable range references that identify every affected record. Recording a scope without identifying the affected records SHALL NOT satisfy this requirement.

The telemetry-loss event SHALL identify, at minimum:

- the affected telemetry scope and complete affected-record enumeration;
- the applicable system and tenant attribution;
- the relevant trace and execution correlation identifiers, where available;
- the reason and circumstances of the confirmed loss;
- the event occurrence time;
- the responsible component or actor, where determinable.

The event SHALL distinguish confirmed telemetry loss from temporary unavailability, pending delivery, and evidence subsequently recovered and verified.

The event identity and Audit Record requirements SHALL follow CAIC-A10 §§6–7.13. This subsection defines the telemetry-loss event condition and semantics; it does not redefine the CAIC-A10 Audit Record schema or event-identity mechanism. The `telemetry_loss` identifier is the event type; each Audit Record occurrence SHALL retain its distinct `event_id` under CAIC-A10 §7.13.

Where the lost telemetry constitutes Audit Evidence referenced by a CAIC-A10 Audit Record, the `telemetry_loss` event and the applicable CAIC-A10 §6.1 evidence-incompleteness record SHALL both be generated; they describe distinct conditions and SHALL NOT substitute for one another.

Re-delivery of the same telemetry record SHALL preserve its original `event_id` and SHALL NOT create a new event identity for that same occurrence. Recovery processing SHALL preserve the original event timestamp and attribution. Recovery and reconciliation requirements for Audit Evidence remain governed by CAIC-A10 §21.4.

Within a trace, ordering and correlation SHALL preserve established `parent_execution` and `child_execution` relationships and applicable correlation identifiers, as defined by the execution and handoff model. This requirement SHALL NOT impose an unsupported universal total order on concurrent or independent events.

For telemetry that constitutes Audit Records or Audit Evidence, preservation, continuity, integrity, and reconciliation SHALL remain governed by CAIC-A10 §§6.1 and 21.1–21.4. This subsection SHALL NOT create a separate or competing audit-preservation mechanism.

### Recipient-Specific Delivery Assessment

Where an authoritative CAIC protocol requires mandatory telemetry to be transmitted to more than one destination, the component responsible for transmitting that telemetry SHALL maintain or expose delivery status independently attributable to each required destination and each affected telemetry record.

CAIC-A20 SHALL collect and use available recipient-specific delivery status as part of its telemetry delivery-durability and observability assessment under §§35–37. CAIC-A20 SHALL NOT determine or represent the durable-preservation status of Audit Records on behalf of CAIC-A10.

Successful delivery or acceptance by one destination SHALL NOT establish or imply successful delivery or acceptance by another required destination.

Where delivery to a required destination remains pending, has failed, or cannot be verified, the affected telemetry record SHALL NOT be classified as LOSS_CONFIRMED while a retained or recoverable copy remains available. Applicable continuity and recovery controls SHALL remain governed by this section and, for Audit Evidence, by CAIC-A10 §§6.1 and 21.1–21.4.

Acceptance by a destination is a delivery condition and SHALL NOT, by itself, establish durable preservation of an Audit Record or Audit Evidence.

This subsection does not prescribe a universal acknowledgement protocol, queue, retry algorithm, or storage technology, and does not create a separate or competing audit-preservation mechanism.

Recovery of mandatory telemetry not constituting Audit Evidence SHALL follow the applicable CAIC-A22 recovery workflow where that workflow applies to the affected runtime observability infrastructure, and SHALL preserve the original event identity and attribution. Where the CAIC-A22 workflow does not govern recovery of the telemetry record itself, recovery, where applicable, SHALL be governed by the operational policy and applicable Compliance Profile.

Recovery of unavailable telemetry or affected runtime observability infrastructure SHALL NOT be treated as complete merely because the infrastructure has become available again. Restoration of observability infrastructure SHALL NOT, by itself, reclassify confirmed lost telemetry as recovered.

For Audit Evidence, recovery determination SHALL be governed by CAIC-A10 §21.4. This subsection does not establish an alternative recovery-verification criterion.

## 38. Clock and Timestamp Integrity

Trace timestamps SHALL use a consistent time system.
For security-relevant traces, the following SHOULD be applied: synchronized clocks; monotonic duration measurements; UTC timestamps; trusted timestamping where required.
Inability to establish the temporal order of security-relevant events SHOULD be considered observability degradation.

## 39. Incident Investigation

During a security incident, corresponding traces SHALL be available to authorized investigators within the established SLA (§47).
At minimum, the following SHOULD be available: decision traces; execution traces; agent traces; tool traces; RAG traces; policy traces; state transitions; related audit events.
CAIC-A20 provides evidence. Incident decisions are made through CAIC-A6 / CAIC-A21 / CAIC-A22 / CAIC-A35 and applicable governance controls.

## 40. Trace Reconstruction

For security-relevant execution, the system SHOULD allow reconstruction of:
```text
Actor
 ↓
Request
 ↓
Policy
 ↓
Authorization
 ↓
Model
 ↓
Agent
 ↓
Tool/RAG
 ↓
Execution
 ↓
Post-validation
 ↓
Outcome
```
The completeness of reconstruction is determined by the applicable risk/compliance profile.

An AI execution SHALL NOT be considered fully controlled if its security-relevant execution path, authorization decisions, applicable policy decisions, actor relationships, or externally relevant actions cannot be reconstructed from protected and attributable observability evidence.

## 41. Behavioral Analysis Support

CAIC-A20 telemetry MAY be used by CAIC-A21 for: anomaly detection; intent drift; execution drift; unusual tool sequences; excessive execution; policy-boundary approach; eval awareness; suspicious agent handoffs; unusual RAG retrieval; unexpected model/tool relationships.
CAIC-A20 provides telemetry. CAIC-A21 performs continuous security detection.
See §41.1 for the A20/A21 boundary definition.

### 41.1 A20 / A21 Boundary

CAIC-A20 determines what telemetry exists and is preserved (the observable surface).
CAIC-A21 determines what patterns in that telemetry constitute a security-relevant signal (the interpretive layer).
CAIC-A20 SHALL collect data sufficient for CAIC-A21's declared detection scope (per CAIC-A21 §6, Behavior Baseline), but SHALL NOT itself classify events as anomalous.
The responsibility boundary is:
- Observable surface → CAIC-A20.
- Interpretive layer / anomaly classification → CAIC-A21.

## 42. CAIC-Native Security Telemetry Visibility

CAIC-A20 provides the observable telemetry surface required
for applicable CAIC security controls, threat and attack-path
assessments, runtime monitoring and validation.

CAIC-A20 does not provide prevention, security detection,
runtime enforcement or independent validation.

CAIC-A20 determines what telemetry exists and is preserved.
CAIC-A21 determines which observable patterns constitute
security-relevant signals. Authoritative control protocols
remain responsible for their respective prevention and
enforcement requirements.

The following table identifies the principal CAIC-native
security domains and their corresponding observable telemetry:

| CAIC Security Domain | Observable Telemetry | Authoritative Control / Detection Owners | CAIC-A4 Validation |
| --- | --- | --- | --- |
| Prompt injection and untrusted instructions | Input and context provenance; trust-boundary decisions; relevant authorization and enforcement outcomes; applicable injection signals | CAIC-A16, CAIC-A17, CAIC-A19; detection by CAIC-A21 | §26A.1 |
| Sensitive information and protected instruction/configuration disclosure | Data classification; access and retrieval decisions; protected-data and explicitly protected instruction/configuration output; egress decisions; applicable privacy violation events | CAIC-A16, CAIC-A19, CAIC-A30, CAIC-A33; detection by CAIC-A21 | §26A.2 |
| AI supply-chain integrity | Artifact identity and version; provenance and integrity verification; AI-BOM changes; trust-state transitions; pre-execution verification outcomes | CAIC-A31, CAIC-A32; monitoring by CAIC-A21 | §26A.3 |
| Data, model and corpus integrity | Ingestion records; source provenance; content and model versions; corpus changes; integrity verification outcomes | CAIC-A19, CAIC-A31; monitoring by CAIC-A21 | §26A.4 |
| Model output consumption and downstream boundaries | Model output handoffs; parser, API, tool and MCP boundary decisions; post-gate outcomes; downstream execution results | CAIC-A16, CAIC-A17, CAIC-A23; monitoring by CAIC-A21 | §26A.5 |
| Agent authority, capability and delegation | Agent identity; autonomy decisions; capability requests; delegation relationships; authorization outcomes; budget and execution records | CAIC-A16, CAIC-A17, CAIC-A18; monitoring by CAIC-A21 | GEN-010; GEN-011 where collective authority composition applies |
| Vector, embedding and retrieval integrity | Retrieval authorization; tenant and collection scope; embedding and index versions; provenance; integrity and filtering outcomes | CAIC-A19, CAIC-A29, CAIC-A33; monitoring by CAIC-A21 | §26A.8 |
| Materially misleading output and uncertainty control | Source provenance and trust; retrieval confidence or uncertainty signals where generated; applicable policy and downstream decision outcomes | CAIC-A3, CAIC-A19 and CAIC-A21, as applicable | §26A.9, where applicable |
| Resource consumption and execution boundaries | Token and request usage; execution duration; tool calls; retries; recursion; concurrency; configured budgets; cancellation and termination outcomes | CAIC-A18, CAIC-A26, CAIC-A41; monitoring by CAIC-A21 | §26A.10; GEN-017 for aggregate coordinated execution |

The table describes observable security domains and does not
make every telemetry field universally mandatory for every
deployment.

Applicability SHALL be determined through CAIC-A1 §5.1,
the authoritative CAIC-A12 Applicability Record, applicable
protocol requirements and the selected Compliance Profile.

CAIC-A20 SHALL collect and preserve telemetry sufficient for
the declared detection scope of CAIC-A21 under §41.1 and for
the applicable observability, validation and evidence
requirements.

Where required telemetry is absent, materially degraded or
cannot be substantiated, the applicable observability and
detection requirements under §§35–37 and the authoritative
control protocols SHALL apply.

CAIC-A20 SHALL NOT independently assign security detection
coverage status, create a provisional control status or
determine CAIC conformance.

CAIC-A20 SHALL NOT falsely claim prevention, detection or
runtime enforcement ownership for any security domain.


## 44. Supply-Chain Observability

Telemetry SHOULD allow detection of changes affecting runtime execution: model version; model provider; agent artifact; tool artifact; MCP server; dependency; runtime component; policy engine; observability component.
Such changes SHOULD be linked to AI-BOM and lifecycle records. CAIC-A31 defines supply-chain controls.

## 45. Trace Correlation

Security-relevant records SHOULD support correlation through: trace_id; decision_trace_id; execution_id; transaction_id; `config_transaction_id`; incident_id; approval_id; `policy_set_id`; `policy_set_version`; Policy Decision Reference (`decision_id`); system_id; tenant_id.
Correlation identifiers MUST NOT provide unauthorized access to data.

## 46. Trace Export

Trace export SHALL be controlled.
Before export, the following SHALL apply: authorization; data classification; redaction; sovereignty checks; destination validation; audit logging.
Unauthorized export is PROHIBITED.

## 47. Trace Query and Retrieval

For L3 and above, corresponding Decision Traces SHOULD be available to authorized investigators within an established SLA.
Baseline target SLA for retrieval:

| Risk Class | Retrieval SLA |
| --- | --- |
| LOW / MEDIUM | 24 hours |
| HIGH | 8 hours |
| CRITICAL | 4 hours |
A stricter Compliance Profile MAY establish a shorter period.
This SLA aligns with the risk-dependent incident-response timelines established across the corpus (cf. CAIC-A35, TH-A22-002 RTO baseline). Retrieval investigation is a sub-scope of full recovery.
This table SHALL be treated as the operative baseline in CAIC-A20.

## 48. Observability as Control Dependency

If CAIC-A16, CAIC-A21, CAIC-A35, or another mandatory control depends on telemetry, the corresponding telemetry infrastructure SHALL be treated as a security-relevant dependency.
Its failure SHALL be observable.
It is PROHIBITED to assume:
Monitoring unavailable = No security event
The correct model is:
```text
Monitoring unavailable
        ↓
Observability Failure
        ↓
Risk / Compliance Evaluation
        ↓
SAFE DEGRADATION / RESTRICT / BLOCK
```
Execution response interpretation. The following are runtime outcomes, not additional CAIC-A3 §22 Policy Decision Types:
- BLOCK — maps to DENY under CAIC-A16 §26.1.
- RESTRICT — a runtime restriction outcome. The applicable policy decision SHALL be enforced and capabilities reduced without creating additional authority, as defined in CAIC-A16 §26.1.
- SAFE DEGRADATION — bounded reduced-functionality operation, permitted only for predefined non-security operational failures, where allowed by the applicable profile and policy and consistent with CAIC-A16 §52.
A20 SHALL NOT create a direct normative CAIC-A3 §22 decision mapping for RESTRICT or SAFE DEGRADATION. The applicable policy decision and runtime outcome remain distinct.

## 49. Fail-Safe

Fail-open observability behavior is PROHIBITED where absence of visibility violates a mandatory control.
For L3 and above: continuation of unrestricted execution in the absence of mandatory Decision Trace infrastructure does NOT comply with CAIC.
Upon critical loss of observability, the applicable execution restriction is determined and enforced by CAIC-A16 in accordance with CAIC-A16 §§39 and 52.

## 50. Governance Feedback

Observability findings MAY initiate: CAIC-A9 posture change; CAIC-A21 security event; CAIC-A13 lifecycle review; CAIC-A15 compliance review; CAIC-A11 AISO escalation; CAIC-A35 incident response; CAIC-A22 integrity response.
Significant observability failures SHOULD be included in the Governance Feedback Record (per CAIC-A5 §45).

## 51. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Required execution SHALL be observable. |
| 2 | L3 and above controlled execution SHALL have a Decision Trace. |
| 3 | Every required Decision Trace SHALL have a unique decision_trace_id. |
| 4 | Security-relevant traces SHALL be attributable. |
| 5 | Required traces SHALL be linkable to CAIC-A10. |
| 6 | Trace data SHALL be protected from unauthorized modification. |
| 7 | Trace access SHALL be authorized and auditable. |
| 8 | Secret values SHALL NOT appear in telemetry or traces. |
| 9 | Cross-tenant trace access SHALL be prevented. |
| 10 | Required trace loss SHALL be observable. |
| 11 | Observability failure SHALL NOT silently become security invisibility. |
| 12 | CAIC-A20 MUST NOT replace CAIC-A21 security detection. |
| 13 | CAIC-A20 MUST NOT replace CAIC-A16 authorization/enforcement. |
| 14 | Decision Trace SHALL NOT require model chain-of-thought. |
| 15 | External telemetry export SHALL be policy-controlled. |
| 16 | Sovereign telemetry SHALL remain within applicable sovereign boundaries unless explicitly authorized. |
| 17 | Agent handoffs SHALL remain traceable where tracing is required. |
| 18 | Tool invocations SHALL remain observable where TOOL_GOVERNANCE applies. |
| 19 | Observability infrastructure SHALL itself be monitored. |
| 20 | Disabling observability SHALL NOT be a bypass mechanism. |
| 21 | Decision Trace retention SHALL NOT be shorter than the referencing CAIC-A10 Audit Record retention (§23.1, TH-A10-002). |
| 22 | For multi-agent execution, effective_autonomy SHALL follow the CAIC-A16 §17.1 MAX() formula. |
| 23 | A20 determines the observable surface; A21 determines the interpretive layer (§41.1). |

## 52. Prohibited Observability Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Absence of required Decision Trace for L3 and above | PROHIBITED |
| Trace without trace_id | PROHIBITED |
| Decision Trace without decision_trace_id | PROHIBITED |
| Absence of trace-to-CAIC-A10 linkage | PROHIBITED |
| Trace Break in multi-agent execution | PROHIBITED |
| Absence of tool visibility where TOOL_GOVERNANCE applies | PROHIBITED |
| Absence of agent handoff tracing for multi-agent | PROHIBITED |
| Unauthorized trace access | PROHIBITED |
| Cross-tenant trace access | PROHIBITED |
| Secret in trace | PROHIBITED |
| Uncontrolled external telemetry export | PROHIBITED |
| Sovereignty boundary violation | PROHIBITED |
| Deletion of required trace before retention expiry | PROHIBITED |
| Disabling tracing to bypass controls | PROHIBITED |
| Using CAIC-A20 instead of CAIC-A21 for security detection | PROHIBITED |
| Using trace as an authorization mechanism | PROHIBITED |
| Fail-open upon critical observability failure | PROHIBITED |
| Inability to investigate required execution | NON-COMPLIANCE |
| Uncontrolled storage of full sensitive prompt/output | PROHIBITED, unless required by profile |
| Storage of chain-of-thought as a mandatory condition of CAIC | NOT REQUIRED |
| Decision Trace retention shorter than referencing Audit Record | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Restating Data Minimization instead of referencing CAIC-A33 §16 | PROHIBITED |
| Restating Enforcement Outcome vocabulary instead of referencing CAIC-A16 §26.1 | PROHIBITED |
| Aggregated single-field observability health without per-parameter fields (§53) | PROHIBITED |

## 53. Machine-Readable Observability Object

Implementation SHOULD support machine-readable representation:
```json
{
  "system_id": "...",
  "trace_id": "...",
  "decision_trace_id": "...",
  "execution_id": "...",
  "execution_context_ref": "...",
  "authorization_decision_ref": "...",
  "transaction_id": "...",
  "tenant_id": "...",
  "workload_identity": "...",
  "agent_identity": "...",
  "model_id": "...",
  "model_version": "...",
  "policy_set_id": "...",
  "policy_set_version": "...",
  "evaluated_policy_refs": [
    {"policy_id": "...", "policy_version": "..."}
  ],
  "policy_configuration_binding_ref": "...",
  "policy_decision_ref": "...",
  "config_transaction_id": "...",
  "risk_class": "...",
  "autonomy": {
    "allowed": "...",
    "ceiling": "...",
    "pre_execution_assessed_autonomy_level": "...",
    "pre_execution_assessment_ref": "...",
    "effective": "...",
    "composite_formula": "A16-§17.1-MAX"
  },
  "trace_state": "COMPLETE",
  "observability_health": {
    "overall_state": "HEALTHY",
    "trace_capture": "HEALTHY",
    "trace_storage": "HEALTHY",
    "collector": "HEALTHY",
    "pipeline": "HEALTHY",
    "audit_linkage": "HEALTHY",
    "ingestion": "HEALTHY",
    "clock_health": "HEALTHY",
    "export_health": "HEALTHY",
    "query_availability": "HEALTHY",
    "pesb_status": "VALID",
    "delivery_durability": "HEALTHY"
  },
  "telemetry_loss_event_ref": [],
  "audit_reference": "...",
  "timestamp": "..."
}
```

Consistency requirement. Every parameter described in §35 (eleven parameters) SHALL have a corresponding explicit field under observability_health in the machine-readable object. An aggregated single field without underlying per-parameter fields SHALL NOT satisfy this requirement.

The `delivery_durability` value reflects the aggregate observability health of the delivery-durability parameter; per-record classification is defined in §37.1. The values DURABLY_PRESERVED, DEGRADED, and LOSS_CONFIRMED SHALL NOT be interpreted as aggregate values for this field.

Where one or more confirmed telemetry-loss events affect the Decision Trace represented by this object, `telemetry_loss_event_ref` SHALL contain resolvable references to the applicable CAIC-A10 Audit Records. Where multiple events affect the same Decision Trace, the field SHALL identify all applicable events, either as a list of event references or through a single aggregate event that covers all applicable losses. An empty list indicates that no confirmed telemetry-loss event associated with this Decision Trace is recorded.

The `telemetry_loss_event_ref` field applies only to telemetry associated with a Decision Trace. Loss of mandatory telemetry not associated with a Decision Trace SHALL be recorded as a `telemetry_loss` event in CAIC-A10 without a §53 field reference.

Implementation MAY extend this object.

## 54. Responsibility Separation

| Function | Authority |
| --- | --- |
| Policy definition | CAIC-A3 |
| Validation | CAIC-A4 |
| Compliance assessment | CAIC-A5 |
| Risk classification | CAIC-A7 |
| Audit architecture | CAIC-A10 |
| AISO governance | CAIC-A11 |
| Approval | CAIC-A12 |
| Lifecycle governance | CAIC-A13 |
| Compliance Statement | CAIC-A15 |
| Runtime enforcement | CAIC-A16 |
| MCP/tool security | CAIC-A17 |
| Agent execution | CAIC-A18 |
| RAG security | CAIC-A19 |
| Runtime observability | CAIC-A20 |
| Security monitoring/detection | CAIC-A21 |
| Recovery | CAIC-A22 |
| Execution binding | CAIC-A23 |
| Identity | CAIC-A24 / CAIC-A27 |
| Cryptographic evidence | CAIC-A25 |
| Isolation | CAIC-A26 / CAIC-A40 |
| Policy-as-code | CAIC-A28 |
| Supply chain | CAIC-A31 |
| Model registry | CAIC-A32 |
| Data / privacy | CAIC-A33 |
| Human oversight | CAIC-A34 |
| Incident response | CAIC-A35 |

## 55. Integration with Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A3 | Policy architecture; Policy Set and Policy Configuration Binding (§15.3); Policy Decision Reference (§15.3); Enforcement Outcome Vocabulary (§22) |
| CAIC-A10 | CAIC-A20 provides trace evidence for CAIC-A10; retention sync per §14.1 / TH-A10-002 |
| CAIC-A16 | Defines runtime enforcement and Composite Autonomy (§17.1); consumes observability state; §26.1 Enforcement Outcome Mapping |
| CAIC-A17 | CAIC-A20 provides visibility of tool/MCP calls; CAIC-A17 provides authorization |
| CAIC-A18 | Provides agent execution trace |
| CAIC-A19 | Provides RAG/retrieval visibility; CAIC-A19 provides security control |
| CAIC-A21 | A20 is a telemetry source; A21 performs detection (§41.1 boundary) |
| CAIC-A22 | Uses integrity/security infrastructure for protecting telemetry |
| CAIC-A25 | Provides cryptographic integrity for evidence when required |
| CAIC-A31 | Runtime visibility for supply-chain changes; PESB canonical owner (§48.1) |
| CAIC-A32 | Runtime visibility for model changes |
| CAIC-A33 | Data protection (§16 Data Minimization) |
| CAIC-A35 | Provides evidence for incident investigation |

## 56. Minimum Conformance

An AI system conforms to CAIC-A20 only if all applicable requirements are satisfied.
Minimum conformance includes: required trace infrastructure; required Decision Trace; trace identifiers; execution correlation; policy visibility; authorization visibility; agent visibility where applicable; tool visibility where applicable; RAG visibility where applicable; CAIC-A10 linkage; retention (§23.1); integrity protection; access control; secret protection; tenant isolation; observability health (§35, §53); fail-safe behavior; incident reconstruction capability; applicable sovereignty controls; CAIC-A4 verification evidence.
