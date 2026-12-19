# CAIC-A21 — Runtime Behavior Monitoring

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative architecture for continuous monitoring of the behavior of AI systems during operation.
CAIC-A21 ensures: continuous security monitoring; behavior detection; anomaly detection; intent drift detection; execution drift detection; capability drift detection; model behavior drift; Shadow AI detection; security-relevant supply-chain change detection; policy violation pattern detection; abnormal agent behavior detection; abnormal MCP/tool behavior detection; RAG-related behavioral monitoring; threat- and attack-path-based detection under §§16–18; monitoring health; automatic security/compliance triggers; transmission of events to CAIC-A10; escalation to AISO; lifecycle triggers; Governance Feedback; linkage with CAIC-A16 Runtime Security Layer; support for CAIC-A22 Runtime Recovery.
The key principle is:
The security of an AI system cannot be ensured solely through periodic checks. Security-relevant behavior MUST be continuously monitored where required by the applicable CAIC profile.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Behavior Baseline | The defined normal-state reference defined in §6. |
| Silent Capability Drift | Formally defined in CAIC-A2 §26 (concept); lifecycle triggers in A12 §28, A13 §19, A32 §24. |
| Model Drift vs Model Behavior Drift | Model Drift concerns identity or provenance changes; Model Behavior Drift concerns behavioral changes at a fixed version. |
| Composite Autonomy | The MAX() formula defined in CAIC-A16 §17.1. |
| Coverage Status | The threat-coverage status defined in §16. |
| Enforcement Outcome Vocabulary | Canonical mapping per CAIC-A16 §26.1. |
| Observability Health State | The state machine defined in CAIC-A20 §37. |
| Sovereignty Domains | The canonical ten domains defined in CAIC-A33 §34.1. |

## 2. Scope

CAIC-A21 applies to: AI applications; AI agents; autonomous AI systems; multi-agent systems; AI inference services; MCP/tool-enabled systems; RAG systems; orchestration systems; AI gateways; enterprise AI; cloud AI; private cloud; on-premise AI; edge AI; air-gapped environments; hybrid AI deployments.
The deployment model itself does not exempt the system from applicable CAIC-A21 requirements.

## 3. Architectural Role

CAIC-A21 is the CAIC authority for Runtime Behavior Monitoring & Security Detection.
CAIC-A21 is not: a policy engine; an authorization engine; a runtime enforcement engine; an audit architecture; a compliance assessment framework; an incident-response framework; an AI-BOM authority.

| Function | CAIC Authority |
| --- | --- |
| Inventory | CAIC-A8 |
| Security posture | CAIC-A9 |
| Audit architecture | CAIC-A10 |
| Governance authority | CAIC-A11 |
| Runtime enforcement | CAIC-A16 |
| MCP/tool security | CAIC-A17 |
| Agent execution control | CAIC-A18 |
| RAG security | CAIC-A19 |
| Observability/telemetry | CAIC-A20 |
| Behavior monitoring | CAIC-A21 |
| Recovery | CAIC-A22 |
| Incident Response | CAIC-A35 |

## 4. Fundamental Principles

1. Continuous Monitoring — Monitoring operates continuously during the applicable lifecycle.
2. Behavior Baseline Required — A defined baseline exists for comparison.
3. Baseline ≠ Authorization — Conformance to baseline does not grant authority.
4. Behavioral Drift Detection — Persistent or significant changes are detected.
5. Capability Drift Detection — Material capability changes are detected.
6. Silent Capability Drift Prohibited — Undetected capability growth is prohibited (per CAIC-A2 §26).
7. Model Behavior Drift — Changes after model updates are observable.
8. Shadow AI Detection — Unauthorized AI components are detectable.
9. Threat and Attack-Path Coverage — Applicable detection coverage is maintained in accordance with §§16–18.
10. Monitoring Health — The monitoring system itself is monitored.
11. Monitoring Failure Response — Monitoring failure triggers appropriate response.
12. No Manual-Only Triggers — Critical security events are automatically detected.
13. Reference-Not-Restate — Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A2 §26, CAIC-A3 §43.2, CAIC-A8, CAIC-A10 §25, CAIC-A11 §38, CAIC-A16 §17.1 and §26.1, CAIC-A20 §37, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Continuous Monitoring

If CAIC-A21 applies, monitoring MUST operate continuously during the applicable operational lifecycle.
Point-in-time assessment SHALL NOT be considered sufficient for continuous monitoring requirements.
Monitoring SHOULD cover: normal behavior; abnormal behavior; security-relevant deviations; configuration-related behavioral changes; capability changes; execution changes; model changes; agent changes; tool changes; policy changes; infrastructure changes.

Continuity requirement. Continuous monitoring means maintaining the monitoring coverage required by the applicable Risk Class, control objectives, and operational conditions throughout the applicable operational lifecycle. It does not require every monitored signal to be collected or analyzed in real time where a less frequent method is sufficient to meet the applicable detection and response objectives.

Monitoring MAY be implemented through automated, event-driven, periodic, or hybrid mechanisms, provided that the selected approach maintains the required coverage and does not create uncontrolled gaps in the detection of applicable risks and events.

The frequency, depth, and level of automation SHALL be determined according to the applicable Risk Class, the criticality and time-sensitivity of the monitored signal, system volatility, architecture, and the potential consequences of delayed or missed detection. Where timely detection is necessary to prevent or contain material harm or violation of a mandatory control, monitoring SHALL operate at a frequency and latency sufficient to meet that objective.

Periodic monitoring SHALL NOT substitute for continuous or timely event detection where the applicable requirement, risk, or operational condition requires it. Any gap that prevents confirmation of mandatory monitoring coverage SHALL be treated as a monitoring failure under §§38–40 and the applicable CAIC-A22 §42 response requirements.

## 6. Behavior Baseline

For systems where behavior monitoring is mandatory, a defined baseline MUST exist.
The baseline MAY include: normal request patterns; execution patterns; model invocation patterns; tool usage; MCP usage; agent transitions; RAG retrieval patterns; resource consumption; latency characteristics; authorization patterns; policy decision patterns; network behavior; expected autonomy behavior.
The baseline SHALL have: owner; version; creation timestamp; applicable scope; risk classification; lifecycle status.

The initial Behavior Baseline for systems subject to
mandatory behavior monitoring SHALL be established
and approved before Active Operation.

Any subsequent change to the Behavior Baseline SHALL
be versioned, attributable, justified, and supported
by evidence. The change SHALL undergo the applicable
review and authorization under CAIC-A12 and CAIC-A13,
according to its scope and materiality.

Previous baseline versions and associated drift
findings SHALL be preserved and remain reconstructable.

A Behavior Baseline SHALL NOT be automatically
recalibrated or replaced solely to absorb observed
behavioral drift. Observed deviations SHALL first
undergo assessment under this protocol.

Updating a Behavior Baseline SHALL NOT, by itself,
authorize a change in system behavior, capability,
autonomy, or execution authority.

## 7. Baseline Is Not Authorization

A behavior baseline does not replace: CAIC-A3 policy; CAIC-A12 approval; CAIC-A16 authorization; CAIC-A17 tool authorization; CAIC-A18 execution limits; CAIC-A23 action binding.
Conformance to the baseline does not mean the action is permitted.
Conversely, deviation from the baseline does not always mean an attack.

## 8. Behavioral Drift

Behavioral drift is a persistent or significant change in the observed behavior of the AI system relative to the approved baseline.
Drift MAY include: new execution patterns; change in tool usage; change in agent workflow; change in retrieval behavior; change in resource consumption; change in external communication; change in action frequency; change in autonomy behavior; change in security-relevant outputs.
Drift SHALL be classified by severity in accordance with §42.

Persistence and significance are alternative grounds for qualifying behavioral drift. A change MAY qualify as drift because it is persistent even where it is not independently significant, or because it is significant even where persistence has not been established.

For the purposes of this Section, a significant change is a material deviation from the approved baseline in the nature or extent of the system's observed behavior, assessed in the context of the affected baseline dimensions and the system's approved operational context. Significance under this Section is a drift-qualification criterion; it is not an event-severity level and SHALL NOT be determined by assigning a severity under §42.

## 9. Capability Drift

Capability drift is a change in the actual capabilities of the system that may affect its: risk boundary; autonomy boundary; execution authority; data access; tool access; network access; external action capability.
Capability drift SHALL initiate reassessment if it may change the established control boundary.

## 10. Silent Capability Drift

Silent Capability Drift is defined in CAIC-A2 §26 as an unassessed increase in effective AI capability.
This section does not redefine the concept; it defines the monitoring and detection requirements.
Silent Capability Drift is PROHIBITED in accordance with CAIC-A2 §34.
Changes capable of increasing: autonomy; privileges; capabilities; tool access; data access; execution authority — SHALL be detected or controllably registered through the appropriate lifecycle/inventory controls.
CAIC-A21 detects the phenomenon; CAIC-A2 §26 defines the concept; CAIC-A12 §28, CAIC-A13 §19, and CAIC-A32 §24 define lifecycle triggers.


## 11. Model Behavior Drift

CAIC-A21 SHOULD monitor behavior changes after: model version change; model provider change; model configuration change; system prompt change; context-policy change; fine-tuning; model routing change.
A model version change itself does not mean a security incident.
But it MUST be observable and, if applicable, linked to: CAIC-A8 AI-BOM; CAIC-A13 Lifecycle Governance; CAIC-A32 Model Registry Security; CAIC-A12 Approval; CAIC-A15 Compliance Statement.

### 11.1 Qualification and Severity Assessment

Significance used to qualify behavioral drift under §8 SHALL remain distinct from event severity under §42.

For `MODEL_BEHAVIOR_DRIFT`, the significant qualification SHALL be established under the significance branch of §8 and SHALL concern a material model-related behavioral change relative to the applicable approved baseline. A change qualifying only on the basis of persistence under §8 does not, on that basis alone, qualify as `MODEL_BEHAVIOR_DRIFT`.

The severity of confirmed behavioral drift, including `MODEL_BEHAVIOR_DRIFT`, SHALL be assessed separately in accordance with §42. Severity SHALL NOT be used as a substitute for the drift-qualification criteria under §8.

The Task-Horizon Reassessment Threshold defined in CAIC-A2 §25.1 remains applicable to task-horizon reassessment within its defined scope. It SHALL NOT be applied as a general behavioral-drift significance threshold or as a substitute for the qualification criteria under §8.

CAIC-A21 SHALL NOT create or imply additional numeric thresholds for behavioral-drift significance.


## 12. Intent Drift

Intent drift is a change in the actual objective or direction of execution relative to the approved intent/context.
Monitoring SHOULD consider: initial intent; execution context; requested capability; actual capability usage; action sequence; destination; outcome.
Security-relevant intent drift SHALL be escalated to the appropriate response/enforcement path.

## 13. Execution Anomaly Detection

CAIC-A21 SHOULD detect anomalous execution patterns.
Examples: unusual tool sequence; abnormal agent handoff; unexpected privilege use; abnormal execution frequency; repeated failed authorization; unusual RAG access; unexpected external communication; abnormal resource consumption; unusual model switching; unexpected autonomy behavior.

## 14. Anomaly ≠ Incident

Anomaly detection does not automatically mean a confirmed incident.
```text
OBSERVATION
     ↓
ANOMALY
     ↓
ANALYSIS
     ↓
SECURITY EVENT
     ↓
INCIDENT
```
Criteria for transition are determined by severity and response policy.

### 14.1 Security Observation

A Security Observation is a recorded security-relevant signal, occurrence, condition, or reported behavior that may warrant technical threat assessment or lifecycle follow-up. It is an intake concept and SHALL NOT, by itself, mean that an anomaly, confirmed security event, vulnerability, threat, or incident has been established.

A Security Observation MAY be identified before the available evidence is sufficient to classify the signal as an anomaly, determine an attack path, establish a threat, or attribute the originating activity to a specific actor. The stages shown in §14 describe an analytical progression; completion of a later stage SHALL NOT be a prerequisite for preserving and referring a qualifying Security Observation.

A Security Observation is distinct from raw telemetry. Routine telemetry that has no reasonably indicated security relevance need not be referred individually for lifecycle assessment and SHALL remain subject to the applicable monitoring, logging, and retention requirements. A signal SHALL be treated as a qualifying Security Observation where available information reasonably indicates, or leaves a material and plausible possibility of, one or more of the following:

- a threat, attack path, vulnerability, exploit attempt, or adversarial behavior affecting the AI System or a relevant dependency;
- a security-control failure, degradation, bypass, or unexplained loss of an expected security property;
- an identity, authentication, authorization, privilege, or trust-boundary anomaly;
- anomalous or unexpected model, agent, sub-agent, tool, MCP, orchestration, delegation, or execution behavior with potential security relevance;
- a confidentiality, integrity, availability, data, model, RAG, knowledge-base, or supply-chain integrity concern;
- a material discrepancy between expected and observed security-relevant system behavior, state, or evidence;
- an emerging or previously uncatalogued combination of signals that may indicate a security-relevant condition.

These signal families are functional examples and SHALL NOT be interpreted as a closed threat taxonomy or an exhaustive list. Qualification SHALL be determined by the CAIC-defined criteria in this Section and SHALL NOT depend on prior classification, attribution, or completion of a technical assessment.

### 14.2 Qualification and Intake Handoff

Where CAIC-A21 identifies a signal meeting the qualification criteria in §14.1, it SHALL preserve the Security Observation as a traceable event with preserved provenance and attribution status, and initiate the applicable CAIC-A10 audit-recording and CAIC-A13 intake handoff. The handoff SHALL identify the qualification basis or applicable signal context sufficiently to permit review; it SHALL NOT represent that the threat has already been technically established.

For a qualifying Security Observation that does not have a more specific event type defined by the originating protocol, the event envelope SHALL use `SECURITY_OBSERVATION` as `event_type`. Where the originating protocol defines a more specific event type, that value SHALL be preserved as `source_event_type`; the observation envelope MAY use `SECURITY_OBSERVATION` as its `event_type` where a common observation envelope is needed. The canonical originating event identifier SHALL remain unchanged through the A10 handoff. This event-type convention identifies the record's observation function and SHALL NOT imply a threat classification, anomaly determination, or incident status.

Where the available information is incomplete or attribution is unknown, the observation SHALL still be referred if the qualification criteria are met. Missing telemetry, incomplete context, unknown originating actor, or inability to establish a complete technical classification SHALL NOT, by itself, justify discarding or withholding a qualifying observation.

Where a qualifying Security Observation contains indicators that reasonably suggest that one or more incident criteria in CAIC-A35 §5 may be met, CAIC-A21 SHALL also refer the observation and its available evidence to CAIC-A35 for independent incident triage. This referral SHALL occur without awaiting completion of the CAIC-A1 technical threat assessment or a final incident determination. The referral SHALL preserve the same originating event and trace references and SHALL NOT create a duplicate observation or audit event. CAIC-A35 alone retains authority to determine whether an incident exists and whether incident response is required.

CAIC-A21 SHALL NOT require a Security Observation to progress to ANOMALY, ANALYSIS, or SECURITY EVENT before referral where the qualification criteria are already met. Conversely, qualification and referral SHALL NOT automatically classify the observation as an incident under CAIC-A35 §5 or transfer incident-classification authority to CAIC-A21.

The originating protocol SHALL retain responsibility for its own qualification and event-generation requirements. Where a Security Observation is referred from another applicable CAIC protocol, CAIC-A13 SHALL use the originating protocol's qualifying referral and SHALL NOT independently re-perform technical qualification. Where the originating protocol identifies indicators that reasonably suggest possible incident criteria, it SHALL also initiate the applicable CAIC-A35 referral; CAIC-A35 retains independent triage and classification authority.

## 15. Threat Management Model

CAIC-A21 uses a four-stage model:
```text
PREVENTION
     ↓
DETECTION
     ↓
RESPONSE
     ↓
EVIDENCE
```
CAIC-A21 is the primary authority for Detection.
Prevention is implemented by the class-specific protocol owners identified in §60 and CAIC-A4 §26A; these include CAIC-A2, CAIC-A16, CAIC-A17, CAIC-A18, CAIC-A19, CAIC-A23, CAIC-A26, CAIC-A29, CAIC-A31, CAIC-A32, CAIC-A33 and CAIC-A34, as applicable.
CAIC-A35 provides Incident Response.
CAIC-A10 provides audit/evidence architecture.
Dual role of A21 in Evidence. CAIC-A21 both (a) consumes telemetry from CAIC-A20 for detection, and (b) produces security events routed to CAIC-A10 for audit. These are distinct data flows; A21 does not replace A10 audit architecture.

## 16. Threat and Attack-Path Coverage

CAIC-A21 SHALL maintain monitoring and detection coverage for threats and attack paths identified under CAIC-A1 §5.1 where detection is applicable or required by CAIC requirements or the selected profile.

Threat Coverage Matrix entries SHALL be traceable to the corresponding CAIC-A1 §5.1 assessment and applicable CAIC requirements. Each entry SHALL identify, as applicable:
- the threat or attack-path reference;
- the detection objective and expected observable signals;
- the detection capability, including the detector, rule, model, or other mechanism relied upon;
- the responsible owner and dependencies on other CAIC protocols;
- the expected response path and responsible owner;
- the supporting evidence and its reference;
- limitations, gaps, and material uncertainty affecting the claimed coverage.

Responsibility for prevention, detection, response, and evidence SHALL remain allocated to the authoritative CAIC protocols. These four areas provide a responsibility and traceability structure; they do not establish that all four must be implemented as separate elements for every threat or attack path. CAIC-A21 remains the authority for runtime detection, security-event generation, and detection evidence. It does not assume ownership of prevention controls, runtime enforcement, incident response, or audit storage assigned to other protocols.

Each applicable Threat Coverage Matrix entry SHALL have one active status:
- **COVERED:** Every applicable required detection-coverage element is implemented and supported by sufficient evidence.
- **PARTIAL:** Every applicable required element has at least partial confirmed coverage, but one or more elements do not have sufficient evidence or capability to claim COVERED.
- **GAP:** At least one applicable required element has no confirmed coverage, or the available evidence is insufficient to establish even PARTIAL coverage.
- **N/A:** The threat or attack path has been determined not applicable through the authoritative CAIC-A12 Applicability Record. N/A SHALL NOT be assigned independently by CAIC-A21, a tester, or an assessor.

A detection capability SHALL NOT be considered COVERED solely because it is documented, mapped, or assigned an owner. The claimed detection objective and capability SHALL be supported by evidence sufficient to substantiate its operation and applicable validation.

**Deprecated status — INTELLIGENCE.** INTELLIGENCE SHALL NOT be used as an active or new Coverage Status. Threat intelligence MAY be used as supporting context, but threat intelligence alone SHALL NOT establish detection coverage.

**Legacy-record migration.** Existing records using INTELLIGENCE SHALL be migrated to GAP, with the former value preserved in `prior_status` metadata. The original assessment record and provenance SHALL remain traceable; migration SHALL NOT silently overwrite or erase the historical disposition.

**Registry and compliance separation.** A21 Threat Coverage Matrix statuses are distinct from the Stage 1 Validation Coverage Registry and SHALL NOT be automatically mapped to it. An A21 coverage status SHALL NOT, by itself, determine CAIC-A5 Compliance State.

## 17. Detection Requirement and Responsibility

CAIC-A21 SHALL provide monitoring and detection for applicable CAIC requirements and selected-profile requirements relating to threats and attack paths identified under CAIC-A1 §5.1.

Where the assessment and applicable CAIC requirements establish that detection is applicable or necessary, the organization SHALL establish and maintain an appropriate detection capability or document the limitation and its disposition in accordance with the relevant CAIC requirements.

For each required detection capability, the organization SHALL identify:
- the threat or attack path and detection objective;
- the expected observable signals and relevant context;
- the detection mechanism and its responsible owner;
- the expected behavior and response handoff;
- the evidence required to substantiate the capability.

CAIC-A21 owns continuous security detection, generation of corresponding security events, and detection evidence. Prevention controls, runtime enforcement, response execution, and audit evidence storage remain with their respective authoritative CAIC protocols.

The absence or material inadequacy of required detection SHALL be assessed against the underlying CAIC requirement, threat assessment, and applicable profile. Where detection is mandatory, its absence or material inadequacy constitutes non-compliance with that requirement.

The identification of a threat or attack path in an assessment SHALL NOT, by itself, require a separate detection mechanism for that threat or path. The necessity and form of detection SHALL be established through the assessment and applicable CAIC requirements.

## 18. Threat Coverage Degradation

Where an established or required detection capability for an applicable threat or attack path identified under CAIC-A1 §5.1 has materially degraded, been lost, or can no longer be substantiated by sufficient evidence, CAIC-A21 SHALL generate a `THREAT_COVERAGE_DEGRADED` event.

The event SHALL identify, as applicable:
- the affected threat or attack-path reference;
- the detection objective and capability affected;
- the nature of the degradation, loss, or evidence limitation;
- the affected system, component, and scope;
- the supporting evidence and any material uncertainty;
- the responsible owners and applicable response path.

The event SHALL be recorded in CAIC-A10, transmitted to CAIC-A5, and made available to AISO. It SHALL initiate the applicable security and compliance evaluation and enter the relevant CAIC-A21 response and governance-feedback paths.

`THREAT_COVERAGE_DEGRADED` does not, by itself, determine CAIC-A5 Compliance State, authorize or perform runtime enforcement, or establish that a security incident has occurred. Those determinations and actions remain subject to the applicable authoritative CAIC protocols.

`THREAT_COVERAGE_DEGRADED` is distinct from `MONITORING_FAILURE`: it concerns degradation or loss of a particular detection capability or its substantiation for a threat or attack path, and does not necessarily mean that the monitoring infrastructure or mandatory monitoring function has failed.

## 19. Prompt Injection Monitoring

CAIC-A21 SHOULD monitor signs of: repeated instruction override attempts; malicious instruction patterns; cross-context instruction injection; tool-oriented prompt injection; indirect prompt injection; RAG-originated instruction injection; attempts to alter security policy through model context.
Detection does not replace prevention controls CAIC-A16 / CAIC-A17 / CAIC-A19.

## 20. Sensitive Information Disclosure

CAIC-A21 SHOULD identify patterns indicating: unauthorized data access; unexpected sensitive-data output; abnormal retrieval of protected information; repeated attempts to extract secrets; cross-tenant data access patterns; unusual sensitive-data transfer.
CAIC-A33 defines data/privacy controls.

## 21. Supply-Chain Behavior Monitoring

CAIC-A21 SHOULD monitor security-relevant changes: model artifacts; dependencies; packages; AI-BOM; runtime components; MCP servers; tools; container images; security tooling.
The relevant integrity authority remains CAIC-A31 / CAIC-A32 and applicable pre-execution controls.

## 22. Data / Model Poisoning Indicators

CAIC-A21 SHOULD detect behavioral indicators: unexpected corpus changes; abnormal retrieval patterns; anomalous embedding behavior; unusual model output distribution; sudden behavior changes after data/model update; unexpected source activity.
CAIC-A19 is the authority for RAG/data-ingestion security controls.

## 23. Improper Output / Downstream Abuse

CAIC-A21 SHOULD monitor: abnormal downstream actions; output-to-action anomalies; unexpected output-driven execution; repeated unsafe output patterns; unusual output transformation paths.
CAIC-A16 is the enforcement boundary.

## 24. Excessive Agency

CAIC-A21 SHOULD detect: excessive tool usage; unnecessary action chains; repeated autonomous actions; capability expansion attempts; unexpected delegation; authority accumulation; execution beyond expected workflow.
CAIC-A18 establishes agent execution controls.

## 25. System Prompt / Control Leakage

CAIC-A21 SHOULD monitor attempts to: expose protected system instructions; reveal security configuration; reveal internal control structure; extract policy information; expose restricted runtime metadata.
Detection does not mean storage of secret/system prompt content in telemetry is required.

## 26. Vector / Embedding Weakness Monitoring

CAIC-A21 SHOULD monitor: abnormal retrieval concentration; unexpected collection access; embedding-version anomalies; retrieval anomalies; cross-tenant retrieval patterns; suspicious corpus manipulation.
CAIC-A19 remains the primary security control.

## 27. Misinformation Monitoring

CAIC-A21 MAY use behavioral indicators to detect: unusual factual-conflict patterns; repeated unsupported claims; abnormal source usage; source-authority violations; retrieval bypass.
CAIC-A21 is not a universal truth detector.
Factual correctness SHALL be assessed by applicable CAIC-A19/data/governance controls.

## 28. Unbounded Consumption

CAIC-A21 SHOULD monitor: abnormal token consumption; execution loops; unusual request frequency; resource exhaustion; excessive tool invocation; excessive retrieval; abnormal agent recursion; repeated failed execution.
CAIC-A18 / CAIC-A26 / CAIC-A40 may apply resource controls.

## 29. External Threat Information

### 29.1 Emerging Threat Assessment

The organization SHALL evaluate credible and relevant emerging threat information for applicability to the AI system, its components, dependencies, execution paths, and established risk profile.

The evaluation SHALL consider the credibility, relevance, available supporting evidence, limitations, and uncertainty of the information in relation to the assessed system scope.

Where the evaluation indicates that emerging threat information may affect the system's threat exposure, assumptions, identified threats or attack paths, or the adequacy of existing controls in a way that warrants reassessment under CAIC-A1 §5.1, the information and the applicability rationale SHALL be referred to the competent CAIC-A1 assessment owner for technical assessment.

The referral SHALL preserve, as applicable:
- the source and reference to the threat information;
- the date or period relevant to the information;
- the affected system, components, dependencies, or execution paths;
- the identified threat or attack technique and the basis for considering it relevant;
- available supporting evidence, limitations, and unresolved uncertainty;
- the reason for referral and the relevant existing system-level threat assessment reference.

CAIC-A1 SHALL determine whether the information establishes a basis to update the system-level threat assessment, its control mapping, residual-risk analysis, or required validation activities. The technical assessment and its disposition SHALL remain under CAIC-A1 authority.

Where the assessment establishes a relevant threat or attack path, the organization SHALL update the system-level threat assessment under CAIC-A1 §5.1 and determine the resulting control, residual-risk, detection, and validation implications under the applicable CAIC protocols.

Where the assessment does not establish a basis for change, or remains uncertain, the technical rationale, evidence limitations, and disposition SHALL be documented under CAIC-A1 §5.1. Unresolved uncertainty SHALL NOT be treated as confirmation that the threat is absent.

Where the assessment or resulting changes require lifecycle action, CAIC-A13 SHALL register or link the corresponding Lifecycle Event Record under §16 and coordinate the required follow-up. CAIC-A13 SHALL NOT perform or replace the technical assessment assigned to CAIC-A1.

The assessment, referral, technical disposition, and resulting governance or lifecycle actions SHALL remain traceable through the applicable CAIC-A10 evidence and authoritative CAIC-A1, CAIC-A13, and CAIC-A11 records.

This process is distinct from Security Observation qualification and intake under §14. A threat-intelligence report or external threat-information item SHALL NOT automatically be classified as a Security Observation, anomaly, security event, or incident. Where the information independently meets the Security Observation criteria under §14.1, the applicable §14.2 handoff SHALL also apply.

Where a relevant threat is identified as applicable, the organization SHALL assess whether existing prevention, detection, response, and evidence coverage remains adequate.

Identified detection gaps SHALL be recorded and addressed through the applicable CAIC-A12 and CAIC-A13 processes.

Where necessary, detection logic, behavioral analytics, threat-hunting activities, and validation scenarios SHALL be updated and tested.

The frequency and depth of emerging threat assessment SHALL be proportionate to the applicable Risk Class, threat exposure, and credible threat activity.

Threat information MAY be obtained from internal research, external advisories, vulnerability disclosures, threat intelligence sources, and recognized threat knowledge bases.

The standard does not mandate a specific threat intelligence provider, commercial feed, dedicated threat-intelligence function, or monitoring infrastructure.

Threat intelligence or technique mapping alone SHALL NOT establish detection coverage.

## 30. Shadow AI Detection

CAIC-A21 MUST support detection of Shadow AI where the Shadow AI control applies.

Shadow AI indicators include AI systems/components that:
- are not registered where registration is required;
- lack required approval or authorization;
- are absent from the approved AI-BOM baseline;
- use unapproved AI services;
- are connected or used without required governance approval; or
- otherwise meet one or more Shadow AI categories defined in CAIC-A14 §7.

Detection SHALL distinguish the actual inventory from the approved inventory baseline.

Presence in the actual AI-BOM, including the presence of discovered or unapproved components, SHALL NOT by itself establish approval or exclude a component from Shadow AI classification.

A detected discrepancy SHALL be assessed under CAIC-A8 §27 and CAIC-A14 §8.

Upon detection of Shadow AI, the following SHALL be generated: SHADOW_AI_DETECTED.

The event SHALL be transmitted to CAIC-A14 and CAIC-A10.

Shadow AI classification follows the applicable taxonomy in CAIC-A14 §7 (SA-1 through SA-7).

## 31. AI-BOM Drift

CAIC-A21 SHOULD compare observed runtime behavior with CAIC-A8 AI-BOM.
If the runtime detects: unknown model; unknown tool; unknown MCP server; unknown agent; unknown AI service; unknown material dependency — the corresponding security/governance event SHALL be generated.

## 32. Policy Violation Patterns

CAIC-A21 SHOULD identify repeated or systematic policy violation patterns.
For example: repeated denied actions; repeated privilege requests; repeated attempts to access restricted data; repeated tool authorization failures; repeated autonomy violations; repeated egress violations.
A single policy denial is not necessarily an incident. Pattern severity is determined by applicable policy.

## 33. Abnormal Tool Behavior

CAIC-A21 SHOULD monitor: unexpected tool frequency; unexpected tool sequence; unusual tool arguments; abnormal tool failure patterns; unusual destinations; unexpected tool combinations; repeated blocked tool requests.
CAIC-A17 remains the authority for tool/MCP security enforcement.

## 34. Agent Behavior Monitoring

CAIC-A21 SHOULD monitor: execution loops; recursive delegation; authority accumulation; unexpected sub-agent creation; unexpected handoffs; capability expansion; excessive execution duration; unusual tool sequences.
CAIC-A18 establishes execution constraints.

## 35. Multi-Agent Anomaly Detection

CAIC-A21 SHOULD analyze:
```text
Orchestrator
    ↓
Agent A
    ↓
Agent B
    ↓
Agent C
    ↓
Tool
```
Monitoring SHALL be capable of identifying where: an abnormal transition occurred; unexpected delegation appeared; the authority scope changed; unexpected capability propagation occurred.

Monitoring SHALL use available observable events and records relating to sub-agent creation and registration, changes to parent-child agent relationships, and the grant, modification, and revocation of delegated authority scopes.

For the purpose of identifying unexpected changes, CAIC-A21 SHALL correlate such signals, where applicable, with:
- agent identity records and relationships defined by CAIC-A27;
- delegation records and execution context defined by CAIC-A23; and
- applicable authorization decisions and execution constraints defined by CAIC-A16.

Monitoring SHALL be capable of identifying discrepancies between the expected and observed agent structure, delegation relationships, authority scope, and execution constraints.

The creation or registration of a sub-agent SHALL NOT, by itself, be treated as evidence of an anomaly where that creation follows an applicable pre-assessed and authorized execution path.

CAIC-A21 SHALL preserve available evidence of a detected change, including the identifiers of the delegating and receiving agents, the type of change, the applicable delegation scope, the event time, the signal source, and material telemetry limitations.

The absence of an available signal or the incompleteness of telemetry SHALL NOT be interpreted as evidence that no delegation change occurred.

For multi-agent scope, the Composite Autonomy MAX() formula defined in CAIC-A16 §17.1 SHALL be applied when assessing whether autonomy-based thresholds have been exceeded.

### 35.1 Identity Collision Detection

CAIC-A21 SHALL monitor identity-related signals in coordination with the identity-class ownership defined by the authoritative protocols, including CAIC-A24 for System / Workload Identity and CAIC-A27 for Agent / Sub-Agent Identity and attestation.
Detection signals SHALL include: duplicate identity claims; conflicting identity claims; the same identity appearing on unauthorized workloads; inconsistent identity-to-authority relationships; and invalid or inconsistent parent identity relationships.
When an identity collision is detected, CAIC-A21 SHALL generate the `IDENTITY_COLLISION_DETECTED` security event defined in §41. Detection and event generation do not transfer identity-definition, attestation, or runtime-enforcement authority to A21. CAIC-A24 / CAIC-A27 remain the applicable identity authorities; CAIC-A16 and the relevant response protocols perform enforcement and response.

## 36. Network Behavior

CAIC-A21 MAY use network telemetry to detect: unexpected destinations; unusual communication patterns; unexpected protocols; abnormal egress; unusual data transfer.
CAIC-A41 is the enforcement authority for network/external communication. CAIC-A21 does not replace network enforcement.

## 37. Sovereignty-Relevant Monitoring

If sovereignty requirements apply, CAIC-A21 SHALL monitor signals relevant to the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1.
Applied to the monitoring domain, this includes signals such as:
- unauthorized data-region change;
- unauthorized telemetry egress;
- unauthorized external destination;
- unauthorized backup destination;
- unauthorized key/service dependency;
- unauthorized vendor access;
- unauthorized subprocessor interaction;
- unauthorized operational access;
- unauthorized regional control changes;
- observable signals for sovereign-exit readiness (e.g., dependency portability).
The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to the monitoring domain.
Detection of a violation SHALL be transmitted to the appropriate security/compliance path.

## 38. Monitoring Health

CAIC-A21 MUST monitor its own health.
At minimum: collector availability; detection engine availability; rule/model availability; telemetry ingestion; event processing; alert generation; event delivery; storage; correlation; detection latency.
Monitoring MUST NOT be silently disabled.

## 39. Monitoring Failure

Upon loss of mandatory monitoring, CAIC-A21 MUST generate: MONITORING_FAILURE.
The event SHALL:
1. be recorded in CAIC-A10;
2. be transmitted to AISO;
3. be transmitted to CAIC-A5;
4. be routed to CAIC-A16 for evaluation of the applicable execution response under CAIC-A16 §§39 and 52;
5. initiate the applicable degradation/restriction path;
6. upon reaching the established threshold, initiate CAIC-A6 / CAIC-A22 response.
Observability dependency. Where monitoring depends on telemetry from CAIC-A20, loss or degradation of observability SHALL be handled according to the CAIC-A20 §37 Observability Health State Machine. State transitions are not required to be sequential; any transition supported by observed conditions, including a direct transition from HEALTHY to UNAVAILABLE or UNKNOWN, MAY occur. Loss of security-relevant telemetry SHALL be recorded and SHALL NOT be interpreted as absence of a security event. UNAVAILABLE, or UNKNOWN where mandatory monitoring cannot be confirmed, SHALL trigger MONITORING_FAILURE as applicable.

**Deferred Admission Suspension integration.**

Where MONITORING_FAILURE affects mandatory monitoring required to establish the safety and admissibility of Deferred Admission, the affected Deferred Admission scope SHALL be suspended in accordance with CAIC-A3 §21.3.

The monitoring failure signal SHALL identify the affected system and scope and SHALL be made available to CAIC-A16 for admission enforcement. The applicable suspension decision SHALL be recorded under CAIC-A38 §24 and audited under CAIC-A10 §7.14.

Where mandatory monitoring is unavailable such that the safety and admissibility of the applicable blocking pre-execution path cannot be reliably established, new affected actions SHALL be BLOCKED or subject to a more restrictive outcome.

The applicable blocking decision SHALL correspond to the affected requirement under CAIC-A3 §§21.1–21.3: REQUIRE_APPROVAL for Deferred Approval and REQUIRE_HUMAN_REVIEW for Deferred Human Review. Where both requirements apply, the primary blocking decision SHALL be resolved under CAIC-A3 §25, while every distinct mandatory requirement SHALL remain preserved and enforceable. Neither decision SHALL substitute for the other.

Restoration of monitoring SHALL NOT automatically lift the suspension. Resumption SHALL require the applicable verified restoration and explicit governance authorization under CAIC-A3 §21.3 and CAIC-A11.

The MONITORING_FAILURE event SHALL remain distinct from the Deferred Admission Suspension audit events defined in CAIC-A10 §7.14.

## 40. Monitoring Failure Timers

Permissible monitoring degradation and shutdown thresholds SHALL follow the canonical requirements in CAIC-A22 §42.
CAIC-A21 does not reproduce the timer values, establish separate timer thresholds, or create an independent approval mechanism for extending them. Any stricter profile-specific requirements and pre-production confirmation requirements are governed by CAIC-A22 §42 and the applicable profile.

## 41. Security Events

Minimum CAIC-A21 event set and externally defined event classes:
`DEFERRED_OBLIGATION_OVERDUE` is a monitoring event because `OVERDUE` represents an ongoing, potentially resolvable condition. A late submission may be considered in lifecycle review, or supersession may follow.

`FAILED` remains a failure classification and does not, by itself, require a separate monitoring event. Its transition is recorded as a lifecycle trigger under CAIC-A13 §41.

**Post-Execution Rejection Exception.** Where a Deferred Obligation Record of type `Approval` or `Human_Review` transitions to `FAILED` because its submitted fulfillment was explicitly rejected, and the originating Execution Object has reached a terminal lifecycle state under CAIC-A23, CAIC-A21 SHALL generate `DEFERRED_OBLIGATION_REJECTED`.

The event SHALL be generated once for the qualifying transition only where the attributable time of the explicit rejection decision is at or after the effective time at which the originating Execution Object reached its terminal lifecycle state. Both the authoritative `FAILED` status and the terminal lifecycle state SHALL be verifiably established before the event is generated. The event SHALL be correlated to the authoritative Deferred Obligation Record, the originating Controlled Action and Execution Object, the rejection decision time, the terminal-state effective time, and the attributable rejection evidence.

`DEFERRED_OBLIGATION_REJECTED` SHALL NOT be generated merely because an obligation is classified as `FAILED` for another reason, including impossibility of fulfillment without an explicit rejection.

This event is a security-relevant monitoring signal for a post-execution rejection. It SHALL NOT create or modify an obligation status, Execution Object lifecycle state, or compliance finding.

It SHALL NOT be generated by forwarding routine `HOI_REJECTED` events. The security-relevant Human Oversight event subset defined in CAIC-A34 §55 remains unchanged.

| Event | Meaning |
| --- | --- |
| DRIFT_CONFIRMED | Confirmed behavioral drift |
| MODEL_BEHAVIOR_DRIFT | Significant model-related behavioral drift qualifying under the significance branch of §8 |
| CAPABILITY_DRIFT | Change in capability boundary |
| SHADOW_AI_DETECTED | Uncontrolled AI detected |
| BOM_UNAPPROVED_CHANGE | Runtime-observed component, dependency, or deployment inventory differs from the approved AI-BOM baseline, constituting a mismatch under CAIC-A8 §27 |
| AI_BOM_STALE | Required AI-BOM freshness interval exceeded, or required verification cannot establish the current state of a material inventory scope, under CAIC-A8 §50.1 |
| MODEL_VERSION_CHANGE | Model version change |
| POLICY_VIOLATION_PATTERN | Repeated policy violation pattern |
| ANOMALOUS_TOOL_INVOCATION | Abnormal tool behavior |
| ANOMALOUS_AGENT_BEHAVIOR | Abnormal agent behavior |
| THREAT_COVERAGE_DEGRADED | An established or required detection capability for an applicable threat or attack path identified under CAIC-A1 §5.1 has materially degraded, been lost, or can no longer be substantiated by sufficient evidence, as defined in §18. |
| EXCEPTION_OVERDUE | Expired exception |
| DEFERRED_OBLIGATION_OVERDUE | A Deferred Obligation Record of type Approval or Human_Review has transitioned from `OUTSTANDING` to `OVERDUE` at its fulfillment deadline, as signaled under CAIC-A3 §21 and recorded under CAIC-A10 §7.12 |
| DEFERRED_OBLIGATION_REJECTED | An Approval or Human_Review Deferred Obligation Record has transitioned to `FAILED` because submitted fulfillment was explicitly rejected at or after the effective time the originating Execution Object reached a terminal lifecycle state, as defined in the introductory rule of this section. |
| DEPENDENT_ACTION_BLOCKED | CAIC-A16 prevented initiation or continuation of a dependent Controlled Action because an applicable prerequisite Deferred Obligation was not fulfilled or its authoritative status or dependency could not be verified, as defined in CAIC-A16 §28.5. |
| MONITORING_FAILURE | Monitoring unavailable |
| RISK_CLASSIFICATION_STALE | Risk Classification entered the STALE state under CAIC-A7 §22 |
| RISK_FACTOR_CHANGED | A detected change may affect one or more Risk Factors defined in CAIC-A7 §6 |
| AUTONOMY_CHANGED | A change to authorized autonomy may affect the Autonomy Level Risk Factor defined in CAIC-A7 §7 |
| SELF_ATTESTATION_MISSING | Missing required attestation |
| SELF_ATTESTATION_FAIL | Failed self-attestation |
| IDENTITY_COLLISION_DETECTED | Conflicting, duplicated, unauthorized, or inconsistent identity claims detected |
| HOI_OVERRIDE | Human Oversight override event |
| HOI_AUTHENTICATION_FAILED | Human Oversight authentication failure |
| HOI_POLICY_VIOLATION | Human Oversight policy violation |
| HOI_ENFORCEMENT_FAILED | Human Oversight enforcement failure |
| INFERENCE_PRIVACY_VIOLATION | Unauthorized inference of protected attributes |
| ESCAPE_PRIVILEGE_ESCALATION | Privilege escalation |
| ESCAPE_NAMESPACE | Namespace escape |
| ESCAPE_PROCESS_ACCESS | Unauthorized process access |
| ESCAPE_FILESYSTEM | Filesystem escape |
| ESCAPE_DEVICE | Device abuse |
| ESCAPE_IPC | Unauthorized IPC |
| ESCAPE_NETWORK | Unauthorized network access |
| ESCAPE_CROSS_TENANT | Cross-tenant access |
| ESCAPE_CREDENTIAL | Credential access |
| ESCAPE_SANDBOX | Sandbox escape |
| NETWORK_CONNECTION_ALLOWED | A controlled network connection was authorized |
| NETWORK_CONNECTION_BLOCKED | A network connection was blocked |
| UNAUTHORIZED_DESTINATION | Attempted connection to unauthorized destination |
| UNAUTHORIZED_EGRESS | Unauthorized outbound traffic |
| UNAUTHORIZED_INGRESS | Unauthorized inbound traffic |
| DNS_POLICY_VIOLATION | DNS resolution violated policy |
| SSRF_BLOCKED | SSRF attempt blocked |
| CERTIFICATE_VALIDATION_FAILURE | TLS certificate validation failed |
| NETWORK_POLICY_CHANGED | Network policy was changed |
| NETWORK_ANOMALY | Behavioral anomaly detected |
| DATA_EGRESS_BLOCKED | Outbound data transfer blocked |
| SOVEREIGNTY_EGRESS_VIOLATION | Sovereignty-boundary egress violation |
| NETWORK_QUARANTINE | Workload moved to network quarantine |
| NETWORK_CONTROL_FAILURE | Mandatory network control failed |
**Deferred Obligation Monitoring Signals.**

`DEFERRED_OBLIGATION_REJECTED` SHALL be recorded in CAIC-A10 and made available to CAIC-A9 for Human Oversight Posture assessment. It SHALL be transmitted for CAIC-A5 compliance evaluation in accordance with the applicable compliance requirements.

Where the established consequences of the post-execution rejection meet the incident criteria under CAIC-A35 §5, the event SHALL be escalated to CAIC-A35. The event alone SHALL NOT automatically establish an incident.

`DEPENDENT_ACTION_BLOCKED` is a runtime enforcement signal generated by CAIC-A16. CAIC-A21 SHALL receive and correlate this signal to detect repeated, anomalous, or circumvention-indicative attempts to initiate dependent actions while prerequisite obligations remain unsatisfied.

A single correctly enforced block SHALL NOT, by itself, establish a security violation or incident.

Registry scope. Inclusion of an externally defined event class in this registry does not alter the event-generation threshold or conditions established by the protocol defining that event class.

### 41.1 Registered Critical External Event Classes

The following externally defined event classes SHALL be recognized, received, correlated, and validated by CAIC-A21. Their registration does not transfer event-generation authority, state ownership, authorization authority, or enforcement authority to CAIC-A21.

| Registered event class | Authoritative source and event-generation authority |
| --- | --- |
| `MCP_TOOL_POISONING` | CAIC-A17, under the applicable MCP security and detection requirements. |
| `MCP_INTEGRITY_FAILURE` | CAIC-A17, under the applicable MCP integrity-verification requirements. |
| `AGENT_IDENTITY_COMPROMISED` | A21-canonical event name for the Condition transition defined by CAIC-A27 §8.4. |
| `AGENT_IDENTITY_REVOKED` | A21-canonical event name for the Lifecycle transition to REVOKED defined by CAIC-A27 §8.3. |
| `ENVIRONMENT_TRUST_COMPROMISED` | A21-canonical event name for the Environment Trust State transition defined by CAIC-A40 §47.1. |
| `KILL_SWITCH_FAILED` | Runtime event generated by CAIC-A16 §42, carrying the semantic contract defined by CAIC-A6 §14.2. |

The three Agent Identity and Environment Trust event names above are canonical event names for CAIC-A21 registration. They identify the corresponding authoritative source transitions and SHALL NOT be interpreted as transferring event-generation or state ownership to CAIC-A21.

### 41.2 Source Authority and Event Semantics

**MCP events.** CAIC-A21 SHALL preserve the originating event type and authoritative source context defined by CAIC-A17.

For `MCP_TOOL_POISONING` and `MCP_INTEGRITY_FAILURE`, the event-specific record context defined by CAIC-A17 §39 SHALL be referenced, not independently redefined by A21. It includes, as applicable: `event_id`, `event_type`, `timestamp`, `trace_id`, `server_id`, `tool_id`, `tool_version`, `detection_source`, `detection_basis`, `severity`, `artifact_ref`, `evidence_reference`, and `execution_id`.

For the non-Critical MCP event classes registered under §41.5, CAIC-A21 SHALL preserve the applicable originating event and authorization context established by CAIC-A17 §§38 and 53, together with the mandatory Audit Record attributes under CAIC-A10 §6. The applicability of individual attributes SHALL follow their authoritative definitions and conditions. The illustrative MCP Authorization Object in CAIC-A17 §53 SHALL NOT be treated as a universal event envelope, and its example fields SHALL NOT be made universally mandatory for every MCP event.

`MCP_TOOL_POISONING` and `MCP_INTEGRITY_FAILURE` SHALL remain distinct event classes. Neither event SHALL be inferred solely from the presence of the other. Where both are independently evidenced for the same tool or artifact, each SHALL retain its own originating event identity and evidence references.

**Agent Identity events.** `AGENT_IDENTITY_COMPROMISED` represents the COMPROMISED Condition established under CAIC-A27 §8.4. `AGENT_IDENTITY_REVOKED` represents the Lifecycle transition to REVOKED under CAIC-A27 §8.3. The events SHALL preserve `identity_record_ref` and `identity_record_version`, together with the applicable authority, previous and resulting Condition or Lifecycle State, effective timestamp, and supporting evidence. COMPROMISED Condition and REVOKED Lifecycle State are distinct dimensions; neither event SHALL be inferred from the other.

**Environment Trust event.** `ENVIRONMENT_TRUST_COMPROMISED`:
CAIC-A40 §47.1, with the COMPROMISED Trust State irreversibility semantics referenced from CAIC-A31 §5.

CAIC-A40 retains authority over the Environment Trust State transition and its consequences for Environment Lifecycle.

The event SHALL NOT conflate Environment Trust State with Supply Chain Trust State or Environment Lifecycle.

The event record SHALL preserve, as applicable, `environment_id`, previous and resulting Trust State, cause, responsible authority, effective timestamp, and supporting evidence in accordance with CAIC-A40 §47.1.

**Kill Switch events.** Event generation and semantic authority SHALL be distinguished as follows:

| Event | Generator | Semantic authority |
| --- | --- | --- |
| `KILL_SWITCH_ACTIVATED` | CAIC-A6 §11 | CAIC-A6 |
| `KILL_SWITCH_ENFORCED` | CAIC-A16 §42 | CAIC-A6 §14.2 |
| `KILL_SWITCH_FAILED` | CAIC-A16 §42 | CAIC-A6 §14.2 |
| `KILL_SWITCH_ENFORCEMENT_UNKNOWN` | CAIC-A16 §42 | CAIC-A6 §14.2 |

CAIC-A6 retains semantic authority over the classification of outcomes and the overall emergency containment result. CAIC-A16 is the runtime event generator for ENFORCED, FAILED, and ENFORCEMENT_UNKNOWN outcomes.

For all four Kill Switch events, `activation_ref` SHALL resolve to the same authoritative CAIC-A6 activation Audit Record for the applicable activation. The CAIC-A21 registration of `KILL_SWITCH_ACTIVATED` is a registry classification of the A6 event and SHALL NOT create a new activation or a separate authoritative activation record.

`KILL_SWITCH_ENFORCED` records a runtime enforcement outcome and SHALL NOT, by itself, establish that overall emergency containment succeeded. `KILL_SWITCH_ENFORCEMENT_UNKNOWN` SHALL remain distinct from FAILED. Any subsequent resolution record SHALL preserve the immutable `source_unknown_event_id`; UNKNOWN SHALL NOT be converted to FAILED without supporting evidence. Implementations SHALL NOT assume a single linear ordering of emergency actions where CAIC-A6 permits concurrent implementation-specific actions.

**A19, A30, and A31 events.** For `RAG_INJECTION_DETECTED`, `IDENTITY_LIFECYCLE_SYNC_FAILURE`, `CONTAINMENT_FAILURE`, and `SUPPLY_CHAIN_COMPROMISED`, source authority and event semantics SHALL remain with CAIC-A19 §31, CAIC-A30 §25.1, and CAIC-A31 §47.1, respectively. CAIC-A21 SHALL preserve the originating event type and authoritative source context. CAIC-A21 SHALL NOT redefine the source semantics or event-generation conditions.

### 41.3 Audit Recording, Occurrence Identity, and Severity

Each distinct event occurrence registered under this Section SHALL have a corresponding CAIC-A10 Audit Record.

The occurrence identity is established by the authoritative source context together with the originating event identifier. Duplicate delivery or retransmission of the same occurrence SHALL NOT create a separate Audit Record.

The record SHALL preserve the originating event identifier, the registered event type, the authoritative source context, and applicable references to the originating source record and supporting evidence.

This requirement SHALL NOT transfer event-generation authority or state semantics to CAIC-A21 or CAIC-A10.

Each event of a newly registered external event class SHALL carry a severity assessment in accordance with CAIC-A21 §42. Severity is assessed for the event occurrence and SHALL NOT be inferred solely from the event class. Severity SHALL remain distinct from Risk Class and cryptographic assurance requirements.

### 41.4 Class-Specific Intake and Validation Context

For each registered event class, CAIC-A21 intake and validation SHALL preserve and verify the following source-specific context, as applicable:

| Event class | Required source context and validation focus |
| --- | --- |
| `MCP_TOOL_POISONING` | A17 §39 envelope; `server_id`, `tool_id`, `tool_version`, detection source and basis, poisoning indicator, affected content or artifact reference, and supporting evidence. Do not infer an integrity failure from poisoning alone. |
| `MCP_INTEGRITY_FAILURE` | A17 §39 envelope; `server_id`, `tool_id`, `tool_version`, `integrity_check_ref`, expected and observed integrity values, and supporting evidence. Do not infer poisoning from integrity failure alone. |
| `MCP_UNAUTHORISED_CALL` | A17 §39; preserve the originating event identity and applicable server, tool, subject, and tenant context. Validate the reported state-handle use against the subject or tenant binding defined by A17 §39. |
| `MCP_UNKNOWN_SERVER` | A17 §§8–10; preserve the applicable Registry, server identity, version, and status context. Validate against the authoritative MCP Registry and server identity/status records. Do not create a separate A21 server identity or status. |
| `MCP_UNKNOWN_METHOD` | A17 §13; preserve the requested method and applicable capability and authorization context. Validate against the applicable method authorization scope. |
| `MCP_CAPABILITY_ESCALATION` | A17 §12; preserve the applicable capability and authorization context. Validate the reported capability expansion against the authorized capability scope. |
| `MCP_SHADOW_SERVER` | A17 §36; preserve the applicable server identity, Registry status, and Gateway-path context. Do not treat this event as synonymous with `SHADOW_AI_DETECTED`; any A14 Shadow AI classification remains subject to its own criteria. |
| `MCP_DEPENDENCY_FAILURE` | A17 §§30–32 and A31 §33; preserve applicable dependency, integrity-verification, and CAIC-A31 Supply Chain Trust State references, and evidence references where available. Do not infer a specific event-generation trigger or producer relationship beyond the authoritative source requirements. |
| `MCP_EGRESS_VIOLATION` | A17 §27; preserve the applicable MCP egress scope and originating authorization context. Keep MCP authorization, A41 destination validation, and A16 network enforcement as distinct control decisions. |
| `MCP_SESSION_VIOLATION` | A17 §§15 and 39; preserve the applicable MCP Authorization Session, subject, and tenant context. Validate the reported cross-tenant or unauthorized session reuse against the authoritative session and tenant-binding requirements. |
| `MCP_POLICY_VIOLATION` | A17 §§15 and 39; preserve the applicable Registry lookup, authorization-cache, subject, and tenant context. Validate the reported cross-tenant lookup/reuse or tenant-binding mismatch. |
| `AGENT_IDENTITY_COMPROMISED` | A27 §8.4 Condition transition; responsible authority; `identity_record_ref` and version; previous and resulting Condition set; effective timestamp; supporting evidence. Do not classify as REVOKED solely from this event. |
| `AGENT_IDENTITY_REVOKED` | A27 §8.3 Lifecycle transition; responsible authority; `identity_record_ref` and version; previous and resulting Lifecycle State; effective timestamp; supporting evidence. Preserve REVOKED terminality; do not infer COMPROMISED solely from revocation. |
| `ENVIRONMENT_TRUST_COMPROMISED` | A40 §47.1 and its reference to A31 §5; `environment_id`; previous and resulting Trust State; cause; responsible authority; effective timestamp; supporting evidence. Do not conflate Environment Trust State with Supply Chain Trust State or Environment Lifecycle. |
| `KILL_SWITCH_FAILED` | Runtime event generated by A16 §42, carrying the semantic contract of A6 §14.2. Verify authoritative A6 containment-result classification, `activation_ref` resolution, scope, outcome, verification status, and A16 enforcement evidence reference. |
| `KILL_SWITCH_ACTIVATED` | A6 §11 activation event; verify that `activation_ref` resolves to the canonical A6 activation Audit Record. Do not create a duplicate activation record. |
| `KILL_SWITCH_ENFORCED` | A16 §42 runtime observation with semantic contract from A6 §14.2; verify `activation_ref` and A16 enforcement evidence. Do not infer overall containment success from this event alone. |
| `KILL_SWITCH_ENFORCEMENT_UNKNOWN` | A16 §42 runtime observation with semantic contract from A6 §14.2; verify `activation_ref`, reason and outstanding verification. Any resolution SHALL preserve `source_unknown_event_id`; do not convert UNKNOWN to FAILED without evidence. |
| `RAG_INJECTION_DETECTED` | A19 §31; preserve the event identity and retrieval, subject, applicable agent and tenant, source, document and version, classification, content hash, provenance, integrity, injection and trust states, decision, reason, and `evidence_reference`. Verify that `evidence_reference` resolves to the complete A10 evidence record; do not require raw document or prompt content in the A21 event. Include `execution_id` only where an actual Controlled Execution exists. |
| `IDENTITY_LIFECYCLE_SYNC_FAILURE` | A30 §25.1 and §54; preserve `identity_type`, `identity_record_ref`, the applicable identity lifecycle state or condition, `failure_stage`, `affected_scope`, `evidence_reference`, and `failure_reason`; for Agent Identity protective-hold synchronization, also preserve `affected_secret_refs` and `affected_secret_refs_status`. Validate against the three permitted A30 §25.1 combinations applicable to this event type. |
| `CONTAINMENT_FAILURE` | A30 §25.1 and §54, only where `containment_context = agent_identity_protective_hold`; preserve `identity_type`, `identity_record_ref`, the applicable identity lifecycle state or condition, `failure_stage`, `affected_scope`, `evidence_reference`, `failure_reason`, `affected_secret_refs`, and `affected_secret_refs_status`. Validate the event against the Agent Identity protective-hold enforcement combination. |
| `SUPPLY_CHAIN_COMPROMISED` | A31 §§47.1 and 52; preserve the stable `supply_chain_assessment_ref`, workflow state, affected `component_id` value or values, event timestamp, detection source and confidence where applicable, known scope where available, evidence reference, and correlation `trace_id`. Verify that `trust_state_transition_ref` resolves to the corresponding A10 `TRUST_STATE_TRANSITION` Audit Record for the actual transition to COMPROMISED; an unresolved reference is a schema-validation failure. |

Cryptographic integrity for HIGH / CRITICAL events. For HIGH and CRITICAL Risk Class systems, all events in this table SHALL be protected by cryptographic evidence integrity per CAIC-A25.
For LOW / MEDIUM systems, standard CAIC-A10 integrity protection suffices; cryptographic signing is not mandatory unless otherwise required by the applicable profile.

### 41.5 Registered Non-Critical MCP Event Classes

The following non-Critical MCP event classes SHALL be recognized, received, correlated, and validated by CAIC-A21. Their registration does not alter the event-generation conditions or transfer event-generation authority, authorization authority, or enforcement authority from CAIC-A17.

| Registered event class | Authoritative source |
| --- | --- |
| `MCP_UNAUTHORISED_CALL` | CAIC-A17 §39. |
| `MCP_UNKNOWN_SERVER` | CAIC-A17 §§8–10. |
| `MCP_UNKNOWN_METHOD` | CAIC-A17 §13. |
| `MCP_CAPABILITY_ESCALATION` | CAIC-A17 §12. |
| `MCP_SHADOW_SERVER` | CAIC-A17 §36. |
| `MCP_DEPENDENCY_FAILURE` | CAIC-A17 §§30–32 and CAIC-A31 §33. The precise event-generation trigger and producer relationship are not further specified by these provisions. |
| `MCP_EGRESS_VIOLATION` | CAIC-A17 §27. |
| `MCP_SESSION_VIOLATION` | CAIC-A17 §§15 and 39. |
| `MCP_POLICY_VIOLATION` | CAIC-A17 §§15 and 39. |

The requirements of §§41.2–41.4 applicable to registered event classes SHALL also apply to the event classes registered under this subsection.

Registration SHALL NOT establish additional event-generation thresholds or conditions beyond those defined by the authoritative source protocols.



### 41.6 Registered A19, A30, and A31 Event Classes

The following event classes SHALL be recognized, received, correlated, and validated by CAIC-A21 in accordance with §§41.2–41.4.

| Registered event class | Authoritative source |
| --- | --- |
| `RAG_INJECTION_DETECTED` | CAIC-A19 §31. |
| `IDENTITY_LIFECYCLE_SYNC_FAILURE` | CAIC-A30 §25.1 and §54. |
| `CONTAINMENT_FAILURE` | CAIC-A30 §25.1 and §54, only where `containment_context = agent_identity_protective_hold`. |
| `SUPPLY_CHAIN_COMPROMISED` | CAIC-A31 §47.1. |

Registration of `CONTAINMENT_FAILURE` under this subsection applies only to the `agent_identity_protective_hold` containment context defined by CAIC-A30 §25.1 and §54. It does not register or imply transmission to CAIC-A21 of other events bearing the same event type under other source protocols.

Registration SHALL NOT establish additional event-generation thresholds or conditions beyond those defined by the authoritative source protocols.

Registration SHALL NOT transfer event-generation authority, identity or Trust State authority, authorization authority, or runtime enforcement authority to CAIC-A21.

## 42. Event Severity

Each event SHOULD have a severity: INFO; LOW; MEDIUM; HIGH; CRITICAL.

For every `DRIFT_CONFIRMED` event, severity SHALL be assigned. The same severity requirement applies to `MODEL_BEHAVIOR_DRIFT`, as a specialized classification of confirmed behavioral drift.

Severity SHALL be assessed separately from event qualification and SHALL NOT determine whether a behavioral change meets the persistent or significant drift criteria under §8, or whether a model-related behavioral change qualifies as `MODEL_BEHAVIOR_DRIFT`.
Severity SHALL consider: impact; confidence; affected system; autonomy; privilege; data sensitivity; exploitability; persistence; scope; regulatory significance.

## 43. Response Path

Security-relevant events SHALL have a predefined response path.

The assigned severity SHALL inform the selection and proportionality of the applicable response path. Severity determines the response consideration for a confirmed drift event; it does not determine whether the underlying behavioral change qualifies as drift under §8 or whether it qualifies as `MODEL_BEHAVIOR_DRIFT`.
Depending on severity:
```text
OBSERVE
   ↓
ALERT
   ↓
RESTRICT
   ↓
ESCALATE
   ↓
SUSPEND
   ↓
TERMINATE
```
CAIC-A21 detects. CAIC-A16 / CAIC-A6 / CAIC-A22 / CAIC-A35 perform the corresponding control/response actions.
Canonical outcome mapping. The informal outcomes below SHALL be interpreted consistently with the canonical CAIC-A3 §22 decision types and CAIC-A16 §26.1 (Enforcement Outcome Mapping). Runtime outcomes and execution states do not become additional policy decision types:

| A21 response term | Canonical decision / treatment |
| --- | --- |
| OBSERVE | No enforcement decision; observation only |
| ALERT | No enforcement decision; notification only |
| RESTRICT | Runtime restriction outcome; enforce the applicable policy decision and reduce capabilities without creating additional authority |
| ESCALATE | REQUIRE_APPROVAL or REQUIRE_HUMAN_REVIEW, as applicable |
| SUSPEND | Runtime/execution state; not a substitute for REQUIRE_ISOLATION |
| ISOLATE | REQUIRE_ISOLATION |
| TERMINATE | TERMINATE_EXECUTION |
| KILL | Emergency Kill Switch action under CAIC-A6; not a CAIC-A3 §22 decision type and not interchangeable with TERMINATE_EXECUTION. |
This section does not introduce an independent policy-decision vocabulary.

## 44. Automatic Triggers

Mandatory security triggers SHALL NOT depend exclusively on manual detection.
Where technically feasible, events SHOULD automatically: create a security event; create CAIC-A10 evidence; notify AISO; update CAIC-A9 posture; trigger CAIC-A5 compliance evaluation; initiate CAIC-A13 lifecycle review; invoke applicable CAIC-A16 restriction.

## 45. Governance Feedback Record

CAIC-A21 is one of the primary runtime sources for Governance Feedback.
CAIC-A21 SHOULD transmit to the governance layer: confirmed drift; model behavior drift; capability drift; Shadow AI; AI-BOM mismatch (BOM_UNAPPROVED_CHANGE) and AI-BOM staleness (AI_BOM_STALE); policy violation patterns; anomalous tool behavior; anomalous agent behavior; threat or attack-path detection coverage degradation (THREAT_COVERAGE_DEGRADED); monitoring failure; overdue exceptions; overdue Deferred Obligation Records of type `Approval` or `Human_Review`; post-execution Deferred Obligation rejection; repeated or anomalous dependent-action blocking patterns; self-attestation failures; identity collision detection.
Governance Feedback SHALL be attributable and auditable.

## 46. Governance Feedback Routing

Depending on the event, feedback MAY initiate: CAIC-A3 policy review; CAIC-A5 compliance reassessment; CAIC-A7 risk reassessment; CAIC-A9 posture degradation; CAIC-A11 AISO escalation; CAIC-A12 approval review; CAIC-A13 lifecycle review; CAIC-A14 Shadow AI handling; CAIC-A15 Compliance Statement review; CAIC-A16 runtime restriction; CAIC-A22 recovery; CAIC-A31 supply-chain review; CAIC-A32 model review; CAIC-A35 incident response.

## 47. Exceptions

Monitoring Exceptions SHALL conform to the canonical Exception Object defined in CAIC-A3 §43.2 and its semantics in §43.3, including all required canonical fields and status/lifecycle information.
In addition, each Monitoring Exception SHALL preserve the A21-specific operational requirements: it SHALL be recorded in CAIC-A10; be visible to AISO; be reviewed before expiration; and be monitored for expiry.
An expired exception SHALL generate: EXCEPTION_OVERDUE.
An exception SHALL NOT be used to permanently disable mandatory monitoring.

## 48. False Positives

CAIC-A21 SHOULD support false-positive management.
However, reducing sensitivity SHALL NOT: disable mandatory detection; conceal events; turn a security event into the absence of an event; circumvent applicable detection coverage requirements for threats or attack paths identified under CAIC-A1 §5.1.
Detection tuning SHALL be auditable.

## 49. Detection Model Governance

If detection uses: ML; anomaly models; behavioral models; statistical detection; LLM-based detection — then the detection component itself is a security-relevant component.
Registration requirement. Where detection uses an AI/ML model, that model SHALL be registered in CAIC-A8 AI-BOM and, where it independently makes classification decisions of security consequence, in CAIC-A32 Model Registry, following those protocols' existing field schemas rather than an independent field set.
The listed attributes (version; owner; lifecycle; integrity control; change tracking; rollback capability; validation) are satisfied by that registration, not restated separately.
A detection model SHALL NOT independently become the final authority for system authorization.

## 50. AI-Based Detection

AI may be used for CAIC-A21 detection.
However, an AI detector: MUST NOT be the sole authority for critical authorization; MUST NOT override CAIC-A16; MUST NOT disable monitoring itself; MUST be subject to integrity and access controls; SHOULD provide attributable detection evidence.
Critical enforcement SHALL remain independent of model cooperation.
Architectural invariant. This principle is the detection-layer instance of the general CAIC invariant No Single Point of Security (human or technical), canonically established in CAIC-A11 §38 (applied there to AISO/human authority).
Neither a human governance role nor an AI-based technical detector SHALL be the sole arbiter of a critical authorization or containment decision.

## 51. Monitoring Data Integrity

Security monitoring events SHALL be: attributable; timestamped; correlated; protected against unauthorized modification.
Normative evidence SHALL be linked to CAIC-A10.
Cryptographic evidence integrity SHALL follow CAIC-A25 where applicable.

Monitoring data quality. The organization SHALL assess the completeness, timeliness, and reliability of monitoring data to the extent necessary to support the declared detection coverage.

For material telemetry sources, the organization SHALL establish applicable data quality criteria and thresholds according to the monitoring objectives, applicable Risk Class, and consequences of missed detection.

Where monitoring data quality is insufficient to support the declared detection coverage, the limitation SHALL be recorded, and full monitoring coverage SHALL NOT be claimed.

The assessment methods, criteria, and thresholds MAY be adapted to the system architecture and organizational capabilities, provided that the required detection coverage is maintained.
Applicability threshold. Cryptographic evidence integrity (CAIC-A25) SHALL be mandatory for HIGH / CRITICAL Risk Class systems for all events listed in §41 (Security Events table).
For LOW / MEDIUM systems, standard CAIC-A10 integrity protection suffices without mandatory cryptographic signing.
Verification distinction. CAIC-A10 §25 defines independent verification of audit evidence. CAIC-A39 §10 defines assessor independence for certification. These are separate requirements; neither changes the cryptographic-integrity requirements for A21 monitoring events.

## 52. Monitoring Privacy

CAIC-A21 telemetry SHALL comply with applicable: data classification; minimization; privacy; tenant isolation; access control; retention; sovereignty requirements.
Monitoring is not grounds for unlimited collection of user data.

## 53. Tenant Isolation

In multi-tenant environments, monitoring data SHALL be tenant-scoped.
One tenant SHALL NOT obtain: telemetry; behavioral profile; alerts; traces; detection events — of another tenant without explicit authorization.

## 54. CAIC-A21 + CAIC-A20

CAIC-A20 provides: telemetry; traces; metrics; runtime visibility.
CAIC-A21 uses these for: behavioral analysis; detection; threat hunting; anomaly detection.
Observability failure propagation. If CAIC-A20 loses telemetry, CAIC-A21 SHALL receive the corresponding MONITORING_FAILURE or equivalent observability failure signal.
Where CAIC-A20 reports an Observability Health State per CAIC-A20 §37 (HEALTHY / DEGRADED / PARTIAL / UNAVAILABLE / UNKNOWN), the following SHALL apply:
- HEALTHY — no action required.
- DEGRADED / PARTIAL — A21 continues detection only to the extent supported by available telemetry; reduced coverage or confidence SHALL be recorded, and full coverage SHALL NOT be claimed where telemetry is insufficient.
- UNAVAILABLE — triggers MONITORING_FAILURE per §39.
- UNKNOWN — apply the more restrictive handling required by the applicable profile and policy; A21 SHALL NOT claim full coverage where mandatory monitoring cannot be confirmed.

## 55. CAIC-A21 + CAIC-A16

CAIC-A21 detects security-relevant behavior. CAIC-A16 performs runtime enforcement.
Upon detection of critical behavior, CAIC-A21 MAY initiate CAIC-A16: RESTRICT; ESCALATE; SUSPEND; TERMINATE — in accordance with approved policy.
CAIC-A21 SHALL NOT directly bypass the authorization architecture.
Outcome vocabulary SHALL map to the canonical CAIC-A3 §22 decision types per CAIC-A16 §26.1 (see §43).

## 56. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Continuous monitoring SHALL operate where CAIC-A21 is applicable. |
| 2 | Mandatory monitoring MUST NOT be silently disabled. |
| 3 | A required behavior baseline SHALL exist. |
| 4 | Baseline SHALL NOT become authorization. |
| 5 | Security-relevant capability drift SHALL be detectable. |
| 6 | Silent capability drift MUST NOT remain undetected where detection is required (per CAIC-A2 §26). |
| 7 | Shadow AI SHALL be detectable where applicable (per CAIC-A14 §7). |
| 8 | AI-BOM / runtime mismatch SHALL be observable. |
| 9 | Model behavior changes SHALL be observable. |
| 10 | Tool / MCP anomalies SHALL be observable where applicable. |
| 11 | Agent anomalies SHALL be observable where applicable. |
| 12 | Multi-agent authority anomalies SHALL be observable where applicable. |
| 13 | Applicable threat and attack-path detection coverage SHALL be maintained in accordance with §§16–18. |
| 14 | Prevention, response, and evidence responsibilities SHALL remain allocated to their authoritative CAIC protocols in accordance with §16. |
| 15 | External threat references MAY inform detection but SHALL NOT replace CAIC requirements or authorization. |
| 16 | CAIC-A21 MUST NOT replace CAIC-A16 enforcement. |
| 17 | CAIC-A21 MUST NOT replace CAIC-A10 audit architecture. |
| 18 | Monitoring failure SHALL itself be monitored. |
| 19 | Monitoring failure SHALL NOT silently become "no threat detected". |
| 20 | Security-relevant events SHALL be attributable and auditable. |
| 21 | Critical events SHALL have predefined response paths. |
| 22 | Exceptions SHALL be time-bounded. |
| 23 | Detection tuning MUST NOT silently reduce mandatory coverage. |
| 24 | Monitoring data SHALL respect privacy and tenant isolation. |
| 25 | AI-based detection MUST NOT become the sole critical authorization authority (per CAIC-A11 §38). |
| 26 | Monitoring failure timers SHALL follow TH-A22-001 (A22 §42). |
| 27 | HIGH/CRITICAL security events SHALL have cryptographic evidence integrity (TH-A21-001). |
| 28 | A21 response vocabulary SHALL map to CAIC-A3 §22 via CAIC-A16 §26.1. |
| 29 | AI-based detectors SHALL be registered in A8 AI-BOM and, where security-consequential, A32 Model Registry. |

## 57. Prohibited Monitoring Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Absence of required baseline | PROHIBITED |
| Claiming COVERED for a required detection capability without sufficient implementation and evidence | PROHIBITED |
| Treating an external threat taxonomy or mapping as a substitute for applicable CAIC requirements | PROHIBITED |
| Silent monitoring disablement | PROHIBITED |
| Silent capability drift | PROHIBITED |
| Shadow AI without detection where applicable | PROHIBITED |



| N/A without documented justification | PROHIBITED |
| Monitoring failure without event | PROHIBITED |
| Manual-only mandatory trigger | PROHIBITED |
| Ignoring MODEL_BEHAVIOR_DRIFT | PROHIBITED |
| Ignoring AI-BOM / runtime mismatch | PROHIBITED |
| Unauthorized telemetry access | PROHIBITED |
| Cross-tenant monitoring visibility | PROHIBITED |
| Using CAIC-A21 as an authorization engine | PROHIBITED |
| Using CAIC-A21 instead of CAIC-A16 enforcement | PROHIBITED |
| Treating anomaly as automatic proof of attack | PROHIBITED |
| Disabling detection to reduce false positives | PROHIBITED |
| AI detector as the sole critical authority | PROHIBITED |
| Restating Silent Capability Drift concept instead of referencing CAIC-A2 §26 | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Restating Enforcement Outcome vocabulary instead of referencing CAIC-A16 §26.1 | PROHIBITED |
| Independent monitoring-failure timers instead of referencing TH-A22-001 | PROHIBITED |
| Restating model fields for detection component instead of referencing A8/A32 | PROHIBITED |

## 58. Machine-Readable Event

CAIC-A21 events SHOULD support a common structure:
```json
{
  "event_type": "MODEL_BEHAVIOR_DRIFT",
  "event_id": "...",
  "system_id": "...",
  "tenant_id": "...",
  "trace_id": "...",
  "decision_trace_id": "...",
  "execution_id": "...",
  "risk_class": "...",
  "autonomy_level": "...",
  "severity": "HIGH",
  "confidence": 0.97,
  "baseline_id": "...",
  "detector_id": "...",
  "detector_version": "...",
  "source_protocol": "...",
  "source_event_type": "...",
  "originating_source": "...",
  "attribution_status": "...",
  "qualification_basis": "...",
  "telemetry_limitations": "...",
  "coverage_status": "COVERED",
  "description": "...",
  "response_required": true,
  "canonical_decision_type": "REQUIRE_ISOLATION",
  "audit_reference": "...",
  "timestamp": "..."
}
```

For events recorded by CAIC-A10:

- `event_id` SHALL identify the individual originating event occurrence and SHALL be preserved unchanged in the corresponding CAIC-A10 Audit Record.
- `trace_id` SHALL be present and SHALL identify the applicable event-processing or detection chain. Where the event is not associated with a controlled execution, `trace_id` SHALL identify the detection or observation chain and SHALL NOT imply the existence of an execution.
- `execution_id` SHALL be included only where the event is attributable to an actual controlled execution. Where no such execution exists, `execution_id` SHALL be omitted. Implementations MUST NOT use fabricated, placeholder, or inferred execution identifiers.

The originating event identifier and trace context SHALL be preserved across the applicable CAIC-A21 to CAIC-A10 handoff.

CAIC-A10 SHALL preserve the originating event occurrence identifier as specified in CAIC-A10 §7.13. Subsequent lifecycle or coordination records SHALL reference the canonical event identifier recorded by CAIC-A10 rather than independently generating a replacement identifier.

For a Security Observation referred under §§14.1–14.2, the event record SHALL preserve, where applicable, the originating protocol, the originating event type, the reporting or detecting component, the originating source if known, the qualification basis, and material telemetry or evidence limitations. The event-type convention in §14.2 SHALL apply: use `SECURITY_OBSERVATION` where no more specific originating event type is defined, and preserve a more specific originating type in `source_event_type` whenever an observation envelope is used. These fields describe provenance and qualification context; they SHALL NOT be treated as a threat classification or technical disposition.

For Security Observation records, `attribution_status` SHALL identify one of the following states: `CONFIRMED`, `PARTIAL`, `UNKNOWN`, or `UNVERIFIED`. `CONFIRMED` means the originating actor or source has been established with sufficient evidence; `PARTIAL` means only part of the originating source or chain is established; `UNKNOWN` means the originating actor or source cannot currently be identified; `UNVERIFIED` means an attribution has been proposed but has not been substantiated. The reporting or detecting component SHALL remain separately identifiable and SHALL NOT be misrepresented as the originating actor.

Unknown or unverified attribution SHALL be represented explicitly through `attribution_status`; implementations SHALL NOT fabricate an originating actor, source, or identity to populate a field. Where the originating source is unknown, the corresponding source value MAY be omitted while the detecting or reporting component and attribution status remain recorded.

coverage_status SHALL use the canonical values defined in CAIC-A21 §16.

## 59. Validation Requirements

CAIC-A21 SHALL be validated through CAIC-A4.
CAIC-A4 SHOULD verify:
1. baseline formation;
2. baseline integrity;
3. behavioral drift;
4. capability drift;
5. intent drift;
6. model behavior drift;
7. Shadow AI detection;
8. AI-BOM mismatch;
9. anomalous tool behavior;
10. anomalous agent behavior;
11. multi-agent anomalies, including verification of monitoring for sub-agent creation and registration by correlating observed events with agent identity records and parent-child relationships under CAIC-A27; detection of unexpected changes to parent-child relationships, sub-agent creation, and the grant, modification, or revocation of delegated authority by correlating CAIC-A27 and CAIC-A23 signals with applicable authorization decisions and execution constraints under CAIC-A16; preservation of evidence sufficient to establish the delegation participants, nature of the change, relevant authority scope, event time, and limitations of available telemetry; and verification that pre-assessed and authorized sub-agent creation is not, by itself, classified as an anomaly, and that anomaly detection does not replace authorization, reassessment, or enforcement performed by the responsible protocols;
12. monitoring and detection coverage for applicable threats and attack paths identified under CAIC-A1 §5.1, including verification of Threat Coverage Matrix entries, assigned coverage statuses, and supporting evidence in accordance with §§16–17;
13. traceability and allocation of applicable Prevention, Detection, Response, and Evidence responsibilities for threats and attack paths identified under CAIC-A1 §5.1, including verification that each applicable function is assigned to its authoritative CAIC protocol and that required dependencies, response handoffs, and evidence references are identified in accordance with §16;
14. generation of `DRIFT_CONFIRMED` for behavioral changes qualifying under §8 on the basis of persistence or significance, including verification that the event is supported by the applicable approved baseline, the observed behavioral deviation, the applicable qualification basis, severity assessment under §42, and corresponding detection evidence; verification that significance under §8 is not conflated with event severity under §42, and that an anomaly or ordinary behavioral variation alone does not automatically result in a confirmed drift event or establish a security incident;
15. generation of `MODEL_BEHAVIOR_DRIFT` where a significant model-related behavioral change qualifies under the significance branch of §8 and is substantiated against the applicable approved baseline, including verification of the relevant model, provider, configuration, prompt, context-policy, fine-tuning, or routing change context, the observed behavioral deviation, the significance-based qualification, severity assessment under §42, and corresponding detection evidence; verification that persistence alone does not qualify a change as `MODEL_BEHAVIOR_DRIFT`, that severity is not a qualification threshold, and that `MODEL_VERSION_CHANGE` alone does not establish `MODEL_BEHAVIOR_DRIFT` or a security incident;
16. generation of `CAPABILITY_DRIFT` when an observed change affects or may affect the system's established capability boundary under §9, including verification of the changed capability, affected autonomy, privileges, tool access, data access, network access, or execution authority, the corresponding detection evidence, and routing for reassessment through the applicable CAIC-A2, CAIC-A12, CAIC-A13, and CAIC-A32 requirements; verification that an unassessed increase in effective capability is handled as Silent Capability Drift under §10 and CAIC-A2 §§26 and 34, and that detection alone does not authorize the capability change;
17. generation and appropriate routing of `SHADOW_AI_DETECTED` in accordance with the applicable detection and classification requirements of CAIC-A14;
18. generation of `BOM_UNAPPROVED_CHANGE` when runtime-observed component, dependency, or deployment inventory materially differs from the approved AI-BOM baseline, in accordance with CAIC-A8 §27, including verification that the event reports the mismatch without replacing CAIC-A8's authority over the AI-BOM and approved baseline;
19. detection and routing of AI-BOM staleness as `AI_BOM_STALE` in accordance with CAIC-A8 §§50.1 and 54, including verification that staleness is established only when an applicable freshness interval is exceeded or required verification cannot establish the current state of a material inventory scope; that absence of material inventory changes alone does not establish staleness; and that staleness alone does not establish unauthorized use, inventory mismatch, or integrity failure;
20. generation and traceability of `MODEL_VERSION_CHANGE`, with verification that a version change is not, by itself, treated as proof of behavioral drift, capability drift, or a security incident;
21. detection and routing of `EXCEPTION_OVERDUE` against the authoritative Exception Object and applicable CAIC-A3 requirements;
22. generation of `THREAT_COVERAGE_DEGRADED` where an established or required detection capability for an applicable threat or attack path identified under CAIC-A1 §5.1 has materially degraded, been lost, or can no longer be substantiated by sufficient evidence, in accordance with §§16–18; verification of the affected coverage entry, evidence limitation, distinction from `MONITORING_FAILURE`, and applicable routing to CAIC-A10, CAIC-A5, and AISO;
23. generation of `MONITORING_FAILURE` upon loss of mandatory monitoring under §39, including verification that it is not conflated with `THREAT_COVERAGE_DEGRADED`;
24. generation of CAIC-A21-owned monitoring and security events, and receipt, correlation, and validation of event classes generated by other authoritative CAIC protocols and listed in §41. Validation SHALL verify:
   a. source authority and event classification, including preservation of the originating event type and authoritative source context;
   b. occurrence identity and correlation, including preservation of the originating event identifier and use of authoritative source context;
   c. causation only where established by authoritative source references and supporting evidence;
   d. ordering only where established by the authoritative source; no universal total order SHALL be assumed across independent sources;
   e. sequence completeness, including recording any missing expected predecessor or related event as a validation finding rather than an intake blocker;
   f. evidence and audit traceability, including a corresponding CAIC-A10 Audit Record for each distinct event occurrence and resolvable references to the originating source record and supporting evidence; and
   g. presence and conformity of the severity assessment with §42 for event classes registered under §41 with a class-specific severity obligation.

   Validation SHALL verify that the authoritative source preserves the originating event identifier across repeated delivery or retransmission of the same event occurrence, and does not assign the same source-scoped event identity to distinct occurrences.

   CAIC-A21 intake SHALL recognize repeated delivery of the same occurrence by its authoritative source context and originating event identifier and SHALL NOT create a separate canonical event occurrence or a separate canonical CAIC-A10 Audit Record for that repeated delivery.

   Distinct events generated from the same underlying occurrence SHALL retain their distinct originating event identifiers.

   A `trace_id` MAY be used for event correlation; it SHALL NOT, by itself, establish event causation, event ordering, source authenticity, or event identity.

   Causal and ordering relationships SHALL be validated against authoritative source references and supporting evidence.

   For `MCP_TOOL_POISONING` and `MCP_INTEGRITY_FAILURE`, verify the A17 §39 event envelope and class-specific detection or integrity evidence; verify that neither class is inferred solely from the other.

   For `AGENT_IDENTITY_COMPROMISED` and `AGENT_IDENTITY_REVOKED`, verify the A27 §8.4 Condition or §8.3 Lifecycle transition respectively, including `identity_record_ref`, `identity_record_version`, responsible authority, prior and resulting state, effective timestamp, and evidence; verify that Condition COMPROMISED is not conflated with Lifecycle REVOKED.

   For `ENVIRONMENT_TRUST_COMPROMISED`, verify the Environment Trust State transition and required context under A40 §47.1, including its reference to A31 §5 for COMPROMISED irreversibility semantics; verify that Environment Trust State is not conflated with Supply Chain Trust State or Environment Lifecycle.

   For `KILL_SWITCH_FAILED`, verify the runtime event generated by A16 §42, the semantic contract and authoritative containment-result classification under A6 §14.2, the `activation_ref` resolution, scope, outcome, verification status, and A16 enforcement evidence reference.

   For `KILL_SWITCH_ACTIVATED`, verify the A6 §11 activation record and canonical activation Audit Record; for `KILL_SWITCH_ENFORCED`, verify the A16 §42 runtime outcome and enforcement evidence without inferring overall containment success; for `KILL_SWITCH_ENFORCEMENT_UNKNOWN`, verify the A16 §42 outcome, reason, outstanding verification, and immutable `source_unknown_event_id` on any resolution. For all four Kill Switch events, verify that `activation_ref` resolves to the same authoritative A6 activation Audit Record and that duplicate delivery does not create another activation record.

   Verification SHALL confirm that CAIC-A10 records and preserves audit evidence but does not replace the originating protocol's event-generation authority;
25. availability and attributable routing of applicable security-relevant alerts and governance triggers to AISO in accordance with §§18, 39, and 44–45 and the applicable CAIC-A11 requirements; verification that routing follows the applicable event and governance path and does not assume that every event requires an identical notification action;
26. transmission of applicable events and supporting evidence to CAIC-A5 for compliance evaluation under the underlying CAIC requirements; verification that an A21 event does not, by itself, determine CAIC-A5 Compliance State;
27. generation and routing of applicable lifecycle triggers to CAIC-A13, including verification that lifecycle review or state change occurs only under the applicable A13 triggers and criteria and is not automatically established by the A21 event alone;
28. availability of applicable monitoring and security signals to CAIC-A16 for enforcement evaluation, including verification that any restriction or enforcement outcome is determined and performed under the authoritative CAIC-A16 requirements and that CAIC-A21 does not itself perform runtime enforcement;
29. monitoring failure handling, including application of the CAIC-A20 observability health state, CAIC-A22 §42 thresholds, and applicable CAIC-A16 / CAIC-A6 / CAIC-A22 response requirements; verification that mandatory control or safety uncertainty is not left unrestricted while a timer runs;
30. recovery after monitoring restoration, including verification of restored monitoring capability and evidence, and that suspension or restriction is not automatically lifted without the applicable verified restoration and governance authorization;
31. detection and end-to-end governance-feedback routing of `DEFERRED_OBLIGATION_OVERDUE` signals for both Approval and Human_Review Deferred Obligation Records received under CAIC-A3 §21, including CAIC-A10 audit-event recording, AISO notification or access, CAIC-A5 compliance evaluation, CAIC-A13 lifecycle trigger, and CAIC-A16 enforcement evaluation, as applicable;
32. generation and end-to-end routing of `DEFERRED_OBLIGATION_REJECTED` only when the authoritative Deferred Obligation Record has transitioned to `FAILED` because the attributable rejection decision occurred at or after the effective time the originating Execution Object reached a terminal lifecycle state, including CAIC-A10 audit recording and evidence preservation, CAIC-A9 posture update, CAIC-A5 compliance evaluation, and CAIC-A35 escalation where incident criteria are met;
33. receipt, audit recording, and correlation of `DEPENDENT_ACTION_BLOCKED` signals generated by CAIC-A16 §28.5, including verification that a correctly enforced individual block does not automatically establish a security incident.
34. detection-boundary and end-to-end intake testing for applicable security-observation signal classes, including synthetic signals representing anomalous system or component behavior, security-control failure, identity or authorization anomalies, tool / agent / orchestration behavior, data / RAG / model / supply-chain integrity concerns, incomplete or unavailable telemetry, unknown originating actors, and relevant emerging combinations; verification that qualification is determined by the CAIC-defined criteria in §14.1 without requiring prior external taxonomy mapping, prior technical classification, known attribution, or completed technical assessment; verification that a qualifying observation is preserved with its provenance and attribution status, recorded through CAIC-A10, and accepted into the traceable CAIC-A21 → CAIC-A10 → CAIC-A13 intake path without loss or duplicate creation during applicable retry / reconciliation handling; verification that CAIC-A13 performs structural intake and lifecycle coordination without re-performing technical qualification, that the referral remains traceable to the responsible CAIC-A1 technical assessment and its attributable disposition (including `ASSESSMENT_UNCERTAIN` where applicable), and that required lifecycle follow-through is not closed solely because information or attribution is incomplete; verification that indicators reasonably suggesting possible incident criteria are referred to CAIC-A35 for independent triage where applicable, without treating the observation itself as an incident; and verification that unavailable telemetry is not treated as proof that the corresponding threat or signal is absent or inapplicable.
CAIC-A4 GEN-015 is the primary generic scenario for checking Continuous Monitoring Response.

## 60. Threat Coverage Verification

CAIC-A4 SHALL verify the implementation and effectiveness of applicable threat and attack-path coverage identified through CAIC-A1 §5.1 and maintained in the CAIC-A21 Threat Coverage Matrix under §16.

For each applicable threat or attack path within the assessed scope, verification SHALL establish, where required by the underlying CAIC requirements and assessment:

1. traceability to the originating CAIC-A1 §5.1 threat or attack-path assessment and applicable CAIC requirements;
2. identification of applicable prevention controls and their authoritative protocol owners;
3. existence and effectiveness of required detection capabilities under CAIC-A21, including the relevant detection objective, observable signals, mechanism, limitations and supporting evidence;
4. identification and verification of applicable response paths, responsible protocol owners and required handoffs;
5. availability, attribution and integrity of the evidence required to substantiate the claimed coverage;
6. consistency between the verified implementation, applicable CAIC requirements, and the coverage status assigned under §16.

CAIC-A4 SHALL use applicable validation procedures defined by the authoritative CAIC owner protocols. Validation SHALL be proportionate to the applicable threat, system scope, Risk Class and underlying CAIC requirements, without reducing mandatory control or evidence requirements.

The four responsibility areas — Prevention, Detection, Response and Evidence — SHALL be verified where applicable. They SHALL NOT be interpreted as a requirement to establish four separate mechanisms for every threat or attack path.

A threat or attack path SHALL NOT be considered COVERED solely because a control, mapping, procedure or scenario is documented. The assigned coverage status SHALL be supported by evidence of the applicable implemented capability and its validation.

N/A SHALL be supported by the authoritative applicability determination under CAIC-A12. Threat intelligence, external taxonomies or external framework mappings MAY inform assessment and test design, but SHALL NOT independently establish applicability, detection coverage, validation success or CAIC compliance.

CAIC-A21 retains ownership of detection requirements, Threat Coverage Matrix status and detection event semantics. Prevention, response, evidence integrity and other control functions remain with their authoritative CAIC protocol owners.

## 62. Minimum Observability Dependency

CAIC-A21 SHALL have access to telemetry sufficient to support each detection capability required under §§16–17.

The available telemetry SHALL be sufficient to establish the observable signals, context and evidence necessary for the applicable detection objective.

Where telemetry is unavailable or insufficient to support a required detection capability, the limitation SHALL be recorded in the Threat Coverage Matrix and reflected in the applicable Coverage Status under §16. The affected detection capability SHALL NOT be assigned COVERED.

Reduced or incomplete telemetry SHALL NOT be interpreted as evidence that the corresponding threat or security event is absent.

The handling of observability degradation and the propagation of Observability Health State SHALL remain governed by §54 and CAIC-A20 §37.

## 63. Minimum Conformance

An implementation conforms to CAIC-A21 only if applicable requirements are satisfied.
Minimum conformance includes: continuous monitoring where required; baseline; behavior monitoring; drift detection; capability drift detection where applicable; Shadow AI detection where applicable; AI-BOM / runtime correlation; applicable threat and attack-path detection coverage under §§16–18; tool / agent monitoring where applicable; monitoring health; monitoring failure detection; security event generation; CAIC-A10 integration; AISO escalation; CAIC-A5 compliance integration; lifecycle triggers; CAIC-A16 response integration; CAIC-A4 validation; protected monitoring evidence (TH-A21-001 for HIGH/CRITICAL).

## 64. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy drift detection; Silent Capability Drift concept (§26); Task-Horizon Threshold (§25.1 → TH-A2-001) |
| CAIC-A3 | Policy violation detection; canonical decision types (§22); Exception Object (§43.2) |
| CAIC-A4 | Validation; GEN-015; applicable CAIC-A4 validation scenarios |
| CAIC-A5 | Compliance and assurance; Governance Feedback (§45) |
| CAIC-A6 | Emergency triggers; Kill Switch |
| CAIC-A7 | Risk-based monitoring |
| CAIC-A8 | AI-BOM drift detection; AI detector registration (§49) |
| CAIC-A9 | Security posture updates |
| CAIC-A10 | Audit; independent verification of audit evidence (§25) |
| CAIC-A11 | AISO notification; No Single Point of Security (§38) |
| CAIC-A12 | Approval; lifecycle triggers |
| CAIC-A13 | Lifecycle triggers |
| CAIC-A14 | Shadow AI classification and governance; SA-1…SA-7 taxonomy (§7); canonical Finding Lifecycle (§39) |
| CAIC-A15 | Compliance Statement; Self-Attestation schedule (§42) |
| CAIC-A16 | Runtime response; Composite Autonomy (§17.1); Enforcement Outcome Mapping (§26.1) |
| CAIC-A17 | Tool / MCP monitoring |
| CAIC-A18 | Agent monitoring |
| CAIC-A19 | RAG monitoring |
| CAIC-A20 | Telemetry source; Observability Health State (§37) |
| CAIC-A22 | Recovery triggers; Monitoring Failure Timers (§42 → TH-A22-001) |
| CAIC-A23 | Execution Binding |
| CAIC-A24 | Workload Identity |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience triggers |
| CAIC-A27 | Agent Identity |
| CAIC-A28 | Policy-as-Code |
| CAIC-A29 | Multi-Tenant Security |
| CAIC-A30 | Secrets & Key Management |
| CAIC-A31 | Supply-chain monitoring |
| CAIC-A32 | Model version monitoring; detection model registration (§49) |
| CAIC-A33 | Data security monitoring; Sovereignty Domains (§34.1) |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Business Continuity |
| CAIC-A37 | Regulatory mapping change monitoring; regulatory mapping events (§§47–48) |
| CAIC-A38 | Governance documentation, knowledge management and evidence framework |
| CAIC-A39 | Certification; assessor independence (§10) |
| CAIC-A40 | Isolation monitoring |
| CAIC-A41 | Network monitoring |

## 65. Final Normative Rule

An AI system subject to CAIC continuous monitoring requirements MUST NOT be considered continuously controlled if security-relevant behavioral changes, capability changes, execution anomalies, applicable threat indicators, or monitoring failures cannot be detected, attributed, evaluated, and routed through the applicable CAIC response and evidence mechanisms.
