# CAIC-A1 — Core Architecture Specification

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

The short form CAIC refers to Controlled AI Core™ throughout this document and the CAIC corpus.

This specification defines the fundamental architectural principles of CAIC.
It establishes the common architectural model, trust assumptions, control domains, execution boundaries, enforcement requirements, and system boundaries upon which all other CAIC protocols are based.
All normative CAIC protocols SHALL conform to the architectural requirements defined in this specification.
The standard governs the conditions under which an AI system is permitted to execute actions. It does not attempt to govern the internal cognitive process of an AI model.

### 1.1 Normative Terms Used in This Document
The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Capability | What an AI system or component is technically able to do. |
| Authority | The set of actions a subject is entitled or authorized to perform within its assigned scope. |
| Execution Permission | Authorization for a specific action in a specific execution context, granted after applicable authorization checks. |
| Execution | The actual performance of an action under the applicable execution authorization. |
| Runtime Profile | The set of runtime security and enforcement characteristics applicable to an AI system or execution scope, including the required runtime controls and operating constraints. CAIC-A16 defines the runtime-security requirements. |
| Execution Profile | The defined characteristics and constraints of an execution scope, including its applicable risk, autonomy, authorization, identity, resource and environmental context. CAIC-A23 defines how the profile is bound to an execution. |
| Execution Contract | The set of permissible execution conditions established by a controlled authorization process (full definition: CAIC-A23). |
| Runtime Binding | The binding of an authorized execution to its applicable execution context, runtime state, identity, contract, policy version, approval state and permitted scope. CAIC-A23 owns the execution-binding model; CAIC-A24 supplies workload-identity requirements. |
| Policy Object | The structured representation of a policy containing policy identifier, version, scope, subject, resource, action, constraints, obligations, decision and metadata. Conditions governing applicability are expressed as bounded predicates within constraints. The canonical schema is defined in CAIC-A3 §15.1; CAIC-A28 defines its machine-executable instantiation. |
| Execution Gate | A technical mechanism that produces a decision on whether a controlled action may proceed (implemented per CAIC-A16). |
| Trust Boundary | A defined separation between components, domains or execution contexts with different trust levels, across which trust is not implicitly inherited (see §8). |
| Fail-Secure | The property that a control failure does not result in implicit authorization. |
---

## 2. Scope

This specification applies to any AI system implementing CAIC, including but not limited to:
- AI assistants;
- autonomous agents;
- multi-agent systems;
- enterprise AI platforms;
- AI copilots;
- AI orchestration platforms;
- Retrieval-Augmented Generation (RAG) systems;
- Model Context Protocol (MCP) ecosystems;
- AI execution runtimes;
- AI-enabled applications;
- on-premises, private-cloud, public-cloud and hybrid deployments;
- distributed AI systems;
- sovereign or jurisdictionally constrained AI deployments.

The standard is architecture-independent. It SHALL NOT require a specific:
- AI model or model provider;
- vendor or framework;
- operating system or programming language;
- cloud provider or container runtime;
- hardware platform;
- policy engine;
- identity technology.
A technology MAY be used to implement a CAIC control provided that the resulting implementation satisfies the applicable normative requirements.

### 2.1 Applicability Boundary
An environment is outside CAIC scope only where all of the following conditions are true:
- it produces no external effects;
- it processes no production data;
- it does not interact with any CAIC-controlled system; and
- it cannot influence governed execution.
The transition of such an environment to production, or its connection to a CAIC-controlled system, automatically returns it to CAIC scope.
Non-applicability SHALL be documented and evidence-based in accordance with the applicable lifecycle and applicability controls (see CAIC-A7 §16 Applicability Record; CAIC-A12 §7 G0 Applicability Determination; CAIC-A13 Lifecycle Governance; CAIC-A14 Shadow AI Management).
---

## 3. Fundamental Architectural Principle

The defining principle of the standard is:
The standard governs execution rather than intelligence.
Expanded:
The standard does not attempt to control how an AI system thinks. It governs what the system is permitted to execute, under which conditions, and within which trust boundaries.
Accordingly, the standard SHALL govern, as applicable:
- execution authorization;
- policy enforcement;
- autonomy control;
- action authorization;
- tool access;
- data access;
- external communication;
- runtime behavior;
- execution isolation;
- system integrity;
- auditability;
- evidence generation;
- secure termination.
The standard does not define:
- model architecture;
- model training methodology;
- model weights;
- reasoning algorithms;
- inference algorithms;
- internal model cognition.

Model capability SHALL NOT constitute execution authority.
The underlying execution environment SHALL be secured to the extent necessary to preserve applicable CAIC security, authorization, isolation, identity, network and evidence boundaries.
---

## 4. Architectural Principles

All CAIC implementations SHALL be designed according to the following principles.
### 4.1 Execution-Centric Security
Execution SHALL be treated as the primary security object. Security controls SHALL apply to the execution lifecycle and not only to generated model output.
### 4.2 Zero-Trust AI
AI components SHALL NOT be trusted solely because they are:
- internally deployed;
- previously approved;
- produced by a trusted vendor;
- successfully used in previous executions;
- capable of producing valid outputs.
Trust SHALL be established through explicit identity, policy, authorization, integrity and applicable runtime controls.
### 4.3 Least Privilege
An AI system, agent, workload, tool, process or execution SHALL receive only the authority required for its authorized function. Excess authority SHALL NOT be granted merely because the underlying model is capable of using it.
### 4.4 Explicit Authorization
Actions requiring authorization SHALL be explicitly authorized. Authorization SHALL NOT be inferred from:
- model capability;
- generated intent alone;
- natural-language instructions alone;
- previous authorization;
- previous successful execution;
- tool availability;
- administrative convenience.
### 4.5 Intent-Bound Execution
Execution SHALL remain bound to the authorized intent and execution scope. A system SHALL NOT silently expand an authorized request into materially different actions. Intent binding requirements are defined further in CAIC-A23.
### 4.6 Fail-Secure by Default
Where a mandatory security control required for authorization is unavailable, invalid, unverifiable or fails unexpectedly, the affected execution SHALL default to denial unless an explicitly defined CAIC protocol provides an explicitly authorized safe-degradation behavior that does not weaken the applicable security boundary. Failure of a control SHALL NOT result in implicit authorization.
### 4.7 Defense in Depth
No single control SHALL be treated as the sole security boundary for high-impact AI execution. Where applicable, CAIC controls SHALL be distributed across:
- governance;
- policy;
- identity;
- execution;
- runtime;
- isolation;
- network;
- operating-system enforcement;
- audit;
- recovery.
### 4.8 Complete Auditability
Security-relevant execution events SHALL produce sufficient evidence to reconstruct:
- who or what initiated the execution;
- which AI workload performed it;
- which policy applied;
- which authority was granted;
- which action was requested;
- which action was executed;
- which controls were evaluated;
- whether the action was allowed or blocked;
- what security-relevant result occurred.
Detailed evidence requirements are defined in CAIC-A10 and CAIC-A25.
### 4.9 Runtime Isolation
AI execution SHALL be isolated from unrelated workloads and resources according to its applicable risk, autonomy and deployment profile. Isolation SHALL be enforceable independently of model behavior where technically applicable. Detailed isolation requirements are defined in CAIC-A40.
### 4.10 Architecture Independence
CAIC controls SHALL be expressed as technology-neutral security and governance requirements. An implementation MAY use different technologies to satisfy the same CAIC requirement. Compliance SHALL be determined by effective control behavior and evidence rather than by use of a specific vendor technology.
---

## 5. CAIC Security Model

CAIC adopts an execution-centric security model. Security decisions SHALL be evaluated before, during and after execution as applicable to the execution risk profile.
Protection SHALL extend beyond model outputs to include:
- runtime execution;
- tool invocation;
- data access;
- external communication;
- generated artifacts;
- autonomous behavior;
- execution environment;
- execution lifecycle;
- termination and recovery.
The security boundary SHALL therefore extend beyond the AI model itself.

### 5.1 System-Level Threat and Attack-Path Assessment

The organization SHALL maintain a documented, system-level assessment of relevant threats and attack paths affecting the AI system as a whole.

The assessment MAY be integrated into existing system architecture, security or risk-management records and SHALL NOT require a separate document or register.

The assessment SHALL consider, as applicable:

- system architecture, components, dependencies and external interfaces;
- assets, sensitive data and security-relevant resources;
- trust boundaries and interactions between components;
- relevant threat actors, capabilities and attack scenarios;
- attack paths involving combinations of components, capabilities, permissions and execution flows;
- potential impacts and applicable prevention, detection, response and evidence controls;
- identified coverage gaps, residual risks and accountable control owners.

The assessment SHALL establish traceable relationships between identified threats and the applicable CAIC control domains and protocol requirements.

The assessment SHALL be proportionate to the applicable Risk Class, system architecture, exposure and execution complexity. It SHALL NOT require a specific threat-modeling methodology, tool, threat taxonomy or document format.

The assessment SHALL be reviewed when material changes to the system architecture, capabilities, trust boundaries, dependencies or execution paths may affect its threat exposure, and when relevant emerging threats are identified.

Where multiple organizations participate in the AI system lifecycle, the assessment SHALL identify the role or roles performed by the organization in relation to the assessed system, including development, integration, provision, deployment, operation, and independent assessment or audit, as applicable.

For each applicable role, the assessment SHALL identify the system components, interfaces, lifecycle activities, decisions, controls and evidence within the organization's responsibility, authority or effective control. Where responsibilities are shared or transferred between organizations, their allocation and relevant boundaries or handoffs SHALL be documented.

Where a relevant component, process or activity is controlled by another organization, the assessment SHALL evaluate the dependency, relevant interfaces, trust boundaries, assumptions and available assurance evidence. It SHALL NOT require direct inspection of internal designs, source code, training data or processes of another organization where such access is not available to the assessed organization.

Lack of access SHALL NOT be treated as evidence that a threat, control or risk is absent. Material information gaps or limitations SHALL be documented and addressed through appropriate evidence requests, available assurance mechanisms, additional controls, restrictions or escalation under applicable CAIC protocols.

This requirement establishes system-level threat assessment and SHALL NOT transfer the implementation, monitoring, validation or incident-response responsibilities assigned to other CAIC protocols.

**Assessment of incoming security observations.** Where a security observation is referred to CAIC-A1 under an applicable CAIC intake or monitoring process, the organization SHALL ensure that it is assessed by a person or function with documented competence and authority to perform the system-level technical threat assessment. The responsible assessor and assessment ownership SHALL be identifiable and attributable. Assignment, routing, queue management, or lifecycle coordination by CAIC-A13 SHALL NOT constitute or replace this technical assessment.

The assessment SHALL determine and record, as applicable, whether the observation establishes a relevant threat, attack scenario, attack path, vulnerability, control weakness, or material uncertainty; the affected system components, interfaces, assets, trust boundaries and execution paths; the evidence considered and its limitations; the rationale for the technical disposition; and whether the existing system-level threat assessment, applicable controls, residual-risk analysis, or required validation activities need to be updated. The assessment result SHALL be traceable to the originating CAIC-A10 Audit Record and the corresponding CAIC-A13 Lifecycle Event Record.

The technical disposition for an assessed observation SHALL distinguish at least:
- `ASSESSED_NO_CHANGE` — the assessment is complete and does not establish a basis to change the current system-level threat assessment or its control mapping. The rationale and evidence SHALL be recorded. This disposition SHALL NOT prevent reopening where new evidence, changed conditions, or a related observation materially changes the assessment basis.
- `THREAT_ESTABLISHED` — the assessment establishes a relevant threat or attack path. The organization SHALL update the system-level threat assessment and determine the resulting control, residual-risk and validation implications under the applicable CAIC protocols. Recording this disposition SHALL NOT, by itself, constitute completion of the required lifecycle actions or close the originating intake.
- `ASSESSMENT_UNCERTAIN` — the available evidence is insufficient to establish either of the preceding conclusions. The uncertainty, missing evidence, assumptions, potential impact, interim safeguards or restrictions, accountable owner, and next review point SHALL be documented. This disposition SHALL NOT be treated as `ASSESSED_NO_CHANGE` or as evidence that the threat is absent.

Where an assessment establishes a threat, the updated system-level assessment SHALL preserve traceability to the originating observation and the technical rationale for resulting changes. A common or batch technical assessment MAY be used where observations share a sufficiently established technical basis and the approach is proportionate to the system and organizational context. Where observations are assessed together, the assessment SHALL identify each covered observation, the common technical basis and the coverage rationale. Each observation SHALL retain an attributable assessment outcome or an explicit reference to the common assessment. Grouping or batch assessment SHALL NOT erase or replace individual evidence or intake history, and SHALL NOT leave any qualifying observation without an attributable assessment outcome. Sampling MAY be used to evaluate the quality and effectiveness of detection or intake processes, but SHALL NOT substitute for technical assessment of an individual observation where required.

The organization SHALL establish, before first operation, review deadlines for unresolved technical assessments, including `ASSESSMENT_UNCERTAIN`, proportionate to the applicable System Risk Class and governance requirements. The applicable deadline, accountable owner, review point, rationale for any extension, and interim safeguards or restrictions SHALL be recorded in the relevant Decision Record and tracked under CAIC-A13. Any acceptance of residual uncertainty SHALL be determined only by the authorized governance authority under applicable governance requirements, SHALL be recorded in the relevant Decision Record, and SHALL NOT alter the technical disposition. Deadline expiry SHALL trigger escalation and review of interim safeguards; it SHALL NOT convert uncertainty into a negative assessment or permit closure of the observation.

These requirements define the technical assessment and SHALL NOT create a mandatory standalone threat register, prescribe a particular threat taxonomy or methodology, or transfer lifecycle coordination, evidence custody, monitoring, validation, incident response, or governance approval responsibilities from their respective CAIC protocols.

---

## 6. Layered Architecture

The standard defines the following logical architecture:
```text
Business Layer
     |
     ▼
Governance Layer
     |
     ▼
Policy Layer
     |
     ▼
Identity & Authority
     |
     ▼
Execution Layer
     |
     ▼
Runtime Security Layer
     |
     ▼
Isolation / Enforcement Layer
```

The layers are logical rather than prescriptive implementation components. An implementation MAY combine multiple logical layers within one technical component provided that:

1. the applicable security boundaries remain enforceable;
2. authorization decisions remain attributable;
3. required controls cannot be bypassed through the combination;
4. audit evidence remains available;
5. separation of authority is preserved where required.
### 6.1 Operational Test of Layer-Merging Conditions

The conditions in §6 SHALL be demonstrated through the following operational tests:
1. A merged component SHALL NOT be able to bypass a mandatory CAIC restriction without detection, evidence and applicable authorization.
2. Each authorization decision SHALL remain attributable to the layer that produced it, the policy version used and the identity involved.
3. Layer merging SHALL NOT create an alternate execution path that reaches the same effect while bypassing an applicable enforcement boundary.
4. Evidence sufficient to reconstruct each security-relevant decision SHALL remain available under CAIC-A10.
5. A merged component SHALL NOT grant itself authority that would otherwise require independent authorization.
Where any condition above imposes a positive obligation, the implementation SHALL bear the burden of proof.
---

## 7. CAIC Control Domains

CAIC 3.0 consists of four primary architectural domains. A protocol MAY perform functions in more than one domain. Domain assignment identifies the protocol's primary architectural responsibility and its material additional responsibilities; it does not establish exclusive ownership or a mandatory execution sequence.

### 7.1 Governance Domain
The Governance Domain defines:
- policies;
- roles;
- responsibilities;
- autonomy classification;
- risk classification;
- approval;
- lifecycle governance;
- certification;
- accountability.

### 7.2 Runtime Domain
The Runtime Domain controls:
- execution lifecycle;
- action authorization;
- agent execution;
- orchestration;
- runtime state;
- monitoring;
- recovery.

### 7.3 Enforcement Domain
The Enforcement Domain provides technically enforceable controls including:
- policy enforcement;
- tool gateways;
- execution controls;
- workload identity;
- sandboxing;
- isolation;
- kernel enforcement;
- network enforcement.

Enforcement SHALL NOT rely exclusively on the AI model voluntarily following policy.

### 7.4 Audit Domain
The Audit Domain provides:
- immutable evidence;
- audit records;
- telemetry;
- monitoring;
- forensic traceability;
- compliance evidence;
- cryptographic integrity.

Audit mechanisms SHALL preserve sufficient information to establish accountability without unnecessarily exposing protected information.

### 7.5 Protocol-to-Domain Mapping

The following informative mapping identifies the primary domain and material additional domain responsibilities of every CAIC-A protocol. Protocol identifiers are aligned with the canonical protocol catalogue in §31; abbreviated names are used for readability.

| Protocol | Primary Domain | Additional Domain(s) |
|---|---|---|
| CAIC-A1 — Core Architecture | Governance | Runtime; Enforcement; Audit |
| CAIC-A2 — Autonomy & Authority | Governance | Runtime; Enforcement; Audit |
| CAIC-A3 — Policy Architecture | Governance | Runtime; Enforcement; Audit |
| CAIC-A4 — Test, Validation & Control Effectiveness | Governance | Runtime; Enforcement; Audit |
| CAIC-A5 — Compliance & Assurance | Governance | Audit |
| CAIC-A6 — Emergency Control & Kill Switch | Enforcement | Runtime; Governance; Audit |
| CAIC-A7 — Risk Classification | Governance | Runtime; Enforcement |
| CAIC-A8 — AI-BOM | Governance | Runtime; Enforcement; Audit |
| CAIC-A9 — AI Security Posture Management | Governance | Runtime; Audit |
| CAIC-A10 — Immutable Audit Architecture | Audit | Runtime; Governance |
| CAIC-A11 — AI Security Officer | Governance | Audit |
| CAIC-A12 — Approval Gates | Governance | Runtime; Enforcement; Audit |
| CAIC-A13 — AI Lifecycle Governance | Governance | Runtime; Audit |
| CAIC-A14 — Shadow AI Management | Governance | Runtime; Enforcement; Audit |
| CAIC-A15 — Compliance Statement | Governance | Audit |
| CAIC-A16 — Runtime Security Layer | Runtime | Enforcement; Audit |
| CAIC-A17 — MCP Security Gateway | Enforcement | Runtime; Audit |
| CAIC-A18 — Agent Execution Control | Runtime | Enforcement; Audit |
| CAIC-A19 — RAG Security Architecture | Runtime | Enforcement; Audit |
| CAIC-A20 — Runtime Observability & AI Tracing | Audit | Runtime |
| CAIC-A21 — Runtime Behavior Monitoring | Runtime | Audit; Enforcement |
| CAIC-A22 — Runtime Recovery | Runtime | Enforcement; Governance; Audit |
| CAIC-A23 — Execution Model & Action Binding | Runtime | Enforcement; Audit |
| CAIC-A24 — AI Workload Identity | Enforcement | Runtime; Audit |
| CAIC-A25 — Evidence & Cryptographic Integrity | Audit | Governance; Enforcement |
| CAIC-A26 — AI Resilience, Fault Tolerance & Continuity | Runtime | Enforcement; Governance; Audit |
| CAIC-A27 — Agent Identity & Attestation | Enforcement | Runtime; Audit |
| CAIC-A28 — Policy-as-Code Framework | Enforcement | Governance; Runtime; Audit |
| CAIC-A29 — Multi-Tenant Security | Enforcement | Governance; Runtime; Audit |
| CAIC-A30 — Secrets & Key Management | Enforcement | Runtime; Audit |
| CAIC-A31 — Supply Chain Security | Enforcement | Governance; Audit |
| CAIC-A32 — Model Registry Security | Governance | Enforcement; Runtime; Audit |
| CAIC-A33 — Data Security & Privacy | Governance | Enforcement; Runtime; Audit |
| CAIC-A34 — Human Oversight | Governance | Runtime; Enforcement; Audit |
| CAIC-A35 — AI Incident Response | Runtime | Enforcement; Governance; Audit |
| CAIC-A36 — Business Continuity & Disaster Recovery | Governance | Runtime; Enforcement; Audit |
| CAIC-A37 — Regulatory Mapping | Governance | Audit |
| CAIC-A38 — AI Governance Documentation, Knowledge Management & Evidence Framework | Governance | Audit |
| CAIC-A39 — Certification & Independent Assurance | Governance | Audit |
| CAIC-A40 — Execution Isolation | Enforcement | Runtime; Audit |
| CAIC-A41 — Network & External Communication Control | Enforcement | Runtime; Audit |

This mapping is informative. It describes the functional distribution of protocol responsibilities and does not create, transfer or modify normative requirements or canonical ownership.

The Primary Domain identifies the protocol's principal architectural responsibility. Additional Domain(s) identify material cross-domain functions or dependencies that the protocol meaningfully supports without becoming the canonical owner of those requirements.

The mapping is functional, not sequential. Each protocol remains the authoritative source for its own normative requirements, control ownership, handoff boundaries and validation methods.

For explanatory purposes, public-facing CAIC materials may also use the four functional labels Identity, Authority, Execution and Evidence. These labels are not an alternative set of primary architectural domains and SHALL be interpreted through the canonical domains in §§7.1–7.4:

| Explanatory functional label | Primary CAIC architectural domain | Illustrative protocol coverage |
|---|---|---|
| Identity | Enforcement | CAIC-A24, CAIC-A27 |
| Authority | Governance | CAIC-A2, CAIC-A3, CAIC-A12 |
| Execution | Runtime | CAIC-A16, CAIC-A18, CAIC-A23 |
| Evidence | Audit | CAIC-A10, CAIC-A20, CAIC-A25 |

This correspondence is explanatory, not exclusive: a protocol or function may span multiple architectural domains. The four domains defined in §§7.1–7.4 remain the sole canonical architectural-domain model of CAIC-A1.
---

## 8. Trust Boundaries

The standard SHALL explicitly identify trust boundaries between system components.

A Trust Boundary is a defined separation between components, domains or execution contexts with different trust levels or security assumptions. Trust SHALL NOT be presumed to propagate across it. Interactions crossing a Trust Boundary SHALL be subject to applicable identity, authorization, integrity and data-flow controls.

### 8.1 Trusted Components
Examples MAY include:
- Policy Engine;
- Runtime Controller;
- Approval Engine;
- Identity Service;
- Audit Engine;
- authorized enforcement components.
A component SHALL be considered trusted only within the authority explicitly assigned to it.
### 8.2 Conditionally Trusted Components
Examples MAY include:
- MCP Gateway;
- Tool Adapters;
- Enterprise APIs;
- orchestration components;
- external service connectors.
Conditional trust SHALL require explicit authorization and applicable integrity validation.
### 8.3 Untrusted Components
Unless explicitly authorized and appropriately controlled, the following SHALL be treated as untrusted:
- AI models;
- autonomous agents;
- generated code;
- prompts;
- user input;
- plugins;
- external APIs;
- retrieved content;
- third-party tools;
- external model outputs;
- unverified artifacts.
Trust SHALL NOT be inherited merely through proximity to a trusted component.
---

## 9. No Implicit Authority Propagation

No AI component SHALL obtain authority solely because another component possesses that authority. In particular:
Capability SHALL NOT imply authority. Trust SHALL NOT automatically propagate across execution boundaries.
An agent, sub-agent, tool, plugin or external service SHALL receive only the authority explicitly assigned to it. This requirement applies to:
- multi-agent systems;
- orchestration;
- delegated execution;
- tool invocation;
- external API calls;
- generated code execution.
This requirement SHALL be interpreted together with CAIC-A2, CAIC-A17, CAIC-A18, CAIC-A23, CAIC-A24 and CAIC-A27.
---

## 10. Execution-Centric Architecture

Execution represents the primary object of governance within CAIC. Every controlled execution request SHALL pass through the applicable execution lifecycle.
The lifecycle stages are:
1. Request Reception
2. Validation and Identity Verification
3. Policy Evaluation
4. Intent and Execution-Context Binding
5. Required Approval and Authorization
6. Execution
7. Post-Validation
8. Completion
9. Audit Finalization

The applicable System Risk Class and execution-scope risk context SHALL be established under CAIC-A7 before execution and supplied to the applicable authorization and policy controls. Risk Classification is therefore an established governance input, not a mandatory reclassification operation for every request. Runtime Monitoring SHALL operate continuously across all applicable lifecycle stages. Secure Termination SHALL be available where a termination condition applies; it is not a required final state of every successfully completed execution.

No execution SHALL bypass a mandatory stage applicable to its execution profile. CAIC-A23 §7 owns the canonical Execution Object state machine; CAIC-A16 §13 owns the Pre-Inference Gate checks. Their relationship is summarized in §13.
---

## 11. Separation of Capability, Authority, Execution Permission and Execution

For the purposes of this section, the terms Capability, Authority, Execution Permission and Execution have the meanings defined in §1.1.

The following relationship SHALL apply as the complete canonical model:
```text
Capability ≠ Authority ≠ Execution Permission ≠ Execution
```

Any three-part expression that omits Execution Permission is an explanatory shorthand only. Autonomy is a separate constraint on the authority or execution scope; it SHALL NOT replace Execution Permission or Execution in the canonical model.

The following requirements SHALL apply:
- Technical capability SHALL NOT create or increase authority.
- Authority SHALL NOT by itself constitute permission to execute a specific action.
- Execution Permission SHALL be established for the specific action and execution context through applicable authorization controls.
- Execution SHALL NOT proceed without the required Execution Permission.

---

## 12. Execution Authority Boundary

Execution authority SHALL be determined by applicable:
- autonomy level;
- risk classification;
- policy;
- identity;
- approval state;
- execution scope;
- data classification;
- tool permissions;
- environmental constraints;
- applicable sovereignty requirements.
The resulting authority SHALL be enforceable at the appropriate execution boundary. Detailed authority requirements are defined in CAIC-A2, CAIC-A12, CAIC-A23, CAIC-A24 and CAIC-A28.
---

## 13. Security Decision Ordering

Where multiple CAIC controls are applicable, security decisions SHALL be evaluated so that no decision or permission can override an applicable mandatory restriction. This is a constraint-precedence rule, not a general ranking of trustworthiness between components.

Where policy outcomes require a value-priority determination, the following canonical Value-Priority Order SHALL apply:

```text
Safety > Security > Authorization > Compliance > Sovereignty > Availability
```

This order governs value-priority conflicts. It does not replace the decision-severity precedence and policy conflict-resolution rules defined in CAIC-A3 §§24–25. The Value-Priority Order is the canonical order for the CAIC corpus; other protocols SHALL reference it and SHALL NOT establish a conflicting order.

The sequential application of Value-Priority and Decision-Severity at runtime is further specified in CAIC-A16 §51.1.

At minimum, an implementation SHALL ensure that:
1. identity is established;
2. Risk Classification under CAIC-A7 and the applicable Autonomy Ceiling under CAIC-A2 §12 are established before policy evaluation and supplied to the policy engine as trusted input constraints;
3. applicable policy is evaluated and may impose additional, more restrictive constraints, including a lower policy-defined Autonomy Ceiling under CAIC-A3 §20, but SHALL NOT raise the independently established Autonomy Ceiling;
4. execution intent and scope are bound;
5. final execution authorization and any required approval are determined;
6. mandatory restrictions are enforced;
7. execution is monitored;
8. evidence is recorded;
9. required evidence is finalized; any applicable termination condition is handled under the authoritative termination and recovery protocols.

The resulting Effective Authority SHALL be determined by the intersection of all applicable constraints under CAIC-A2 §13 and the applicable policy conflict-resolution rules under CAIC-A3 §§24–25. Policy evaluation MAY further restrict Effective Authority under CAIC-A2 §13.1, but SHALL NOT raise the applicable Autonomy Ceiling or override a prohibition or restriction imposed by an applicable risk, authority, sovereignty or higher-scope policy requirement.

The following table relates the lifecycle stages in §10 to the authoritative execution states and runtime checks. The state machine and runtime checks remain separately owned by their respective protocols.

| Lifecycle stage | CAIC-A23 Execution Object state | CAIC-A16 runtime check / control |
|---|---|---|
| Request Reception | REQUESTED | Request intake and applicable identity/context establishment |
| Validation and Identity Verification | VALIDATING | Checks 0–7, as applicable: integrity, forbidden action, autonomy, Lethal Trifecta (CAIC-A2 §20), MCP pre-authorization, input classification, rate/abuse, identity/authorization |
| Policy Evaluation | POLICY_EVALUATION | Check 8 — Policy Decision |
| Intent, Execution-Context and Action Binding | POLICY_EVALUATION | Check 9 — binding verification; Check 10 — Runtime Risk / Security State and Lifecycle Admissibility |
| Required Pre-Execution Approval and Authorization | WAITING_APPROVAL after POLICY_EVALUATION where required; then AUTHORIZED | CAIC-A12 approval enforcement; AUTHORIZED only after all mandatory approvals are obtained and Contract Confirmation under CAIC-A3 §28.5 is completed and recorded |
| Execution | EXECUTING | Continuous runtime enforcement under CAIC-A16, including applicable authorization revalidation and runtime controls |
| Post-Validation | POST_VALIDATION | Applicable post-execution validation and runtime controls |
| Completion | COMPLETED | Completion validation under the Execution Contract |
| Audit Finalization | AUDIT_FINALIZATION | Required evidence finalization and audit controls |

For this table, Lethal Trifecta means the simultaneous presence of untrusted input, sensitive data access and external tool/action capability, as defined in CAIC-A2 §20.

The table is a cross-reference, not a replacement state machine. The exact transitions and permitted alternatives are defined in CAIC-A23 §7; the Pre-Inference Gate checks are defined in CAIC-A16 §§13–24. Runtime monitoring and mandatory restrictions continue to apply wherever specified by the relevant protocols. Binding is performed during POLICY_EVALUATION as a precondition for the applicable transition. The specific Intent, immutable Execution Context and versioned Action Object (AO) SHALL be established and authoritatively bound to the Execution Object before transition to WAITING_APPROVAL where pre-execution approval is required, or before transition to AUTHORIZED where it is not, in accordance with CAIC-A23 §7 and the applicable binding requirements.

The implementation MAY perform additional checks.
### 13.1 Illustrative Conflict Resolution (informative)
The following example is illustrative and does not introduce a new rule.
Consider an execution that was previously authorized, but whose workload identity subsequently expires before a further controlled action is performed. The previously established permission would not authorize that further action after the identity becomes invalid. The applicable identity and authorization checks would be re-evaluated; the affected execution would be blocked, suspended or otherwise placed in the applicable protected state under CAIC-A16 and CAIC-A23, and the event would be recorded under CAIC-A10.
This example illustrates the general principle established in this section. It does not replace the normative requirements of CAIC-A16, CAIC-A23, CAIC-A24, or CAIC-A28.
---

## 14. Mandatory Enforcement Boundary

For controlled executions, mandatory CAIC restrictions SHALL be enforced at a boundary that the AI model cannot directly modify. An AI model SHALL NOT be permitted to:
- disable mandatory policy enforcement;
- modify its own authority;
- disable mandatory audit;
- bypass execution gates;
- redefine its own trust level;
- grant itself additional privileges;
- disable required isolation;
- authorize its own exceptions.
Administrative override, where permitted by another CAIC protocol, SHALL require independent authorization and audit.
---

## 15. Defense Against Control Bypass

A CAIC implementation SHALL identify and protect against bypass paths between:
- model and runtime;
- runtime and tools;
- tools and external services;
- agents and sub-agents;
- execution and operating system;
- execution and network;
- workload and tenant;
- production and recovery environments.
A security control SHALL NOT be considered effective if an equivalent execution path can bypass the control without detection and authorization.
---

## 16. System Boundary Definition

Every CAIC implementation SHALL define its system boundary. The boundary SHALL identify, as applicable:
- AI models;
- agents;
- orchestration components;
- policy components;
- identity components;
- tools;
- data stores;
- RAG sources;
- execution environments;
- network interfaces;
- external services;
- administrative interfaces;
- audit infrastructure;
- recovery infrastructure.
Components outside the primary boundary SHALL be classified according to their trust, authority, data access and dependency relationship.
---

## 17. Sovereignty-Aware Architecture

Where a CAIC implementation declares or is subject to a sovereignty requirement, sovereignty boundaries SHALL be treated as architectural security boundaries.

The architectural requirement SHALL identify and address the applicable sovereignty requirements across the ten domains defined canonically in CAIC-A33 §34.1. This protocol SHALL reference that definition and SHALL NOT independently restate the domain list.

A sovereignty boundary SHALL NOT be considered effective solely because primary application data is stored within a specified geographic region. The relevant data-flow and control paths SHALL also be considered. The domain-level requirements applicable to each data-flow and control path are defined across CAIC-A33 and the domain-specific protocols listed below.

Tenant-specific sovereignty requirements are applied under CAIC-A29 §47. Where a tenant boundary and a sovereignty boundary overlap, both SHALL apply without one reducing the requirements of the other.

CAIC-A20 §31 applies the canonical sovereignty domains to observability infrastructure and establishes observability-specific sovereignty requirements. It does not replace CAIC-A33 §34.1 as the canonical source of the sovereignty domain structure.

Applicable domain-specific sovereignty requirements are defined in the relevant CAIC protocols, including CAIC-A20, CAIC-A29, CAIC-A30 and CAIC-A41.
---

## 18. External Communication Boundary

External communication SHALL be treated as a distinct security boundary. AI workloads SHALL NOT receive unrestricted external network access merely because external connectivity is technically available. Where network restrictions apply, communication SHALL be limited according to:
- authorization;
- destination;
- protocol;
- identity;
- data classification;
- execution context;
- applicable sovereignty requirements.
Detailed requirements are defined in CAIC-A41.
---

## 19. Data Boundary

Data accessed or generated during execution SHALL remain subject to the applicable:
- classification;
- authorization;
- policy;
- retention;
- residency;
- transfer;
- deletion requirements.
The data boundary SHALL include, where applicable:
- primary data;
- retrieved data;
- context data;
- cache data;
- temporary data;
- intermediate data;
- logs;
- telemetry;
- backups;
- generated artifacts.
Detailed data requirements are defined in CAIC-A19 and CAIC-A33.
---

## 20. Administrative Authority Boundary

Administrative access to CAIC-controlled environments SHALL be governed separately from AI execution authority. AI-generated instructions SHALL NOT by themselves create administrative authority.
Administrative access SHALL be:
- attributable;
- authorized;
- scoped;
- auditable;
- revocable.
Where emergency access is permitted, it SHALL be subject to the applicable emergency and human oversight controls. Detailed requirements are defined in CAIC-A6, CAIC-A11, CAIC-A34 and CAIC-A35.
---

## 21. Supply-Chain Trust Boundary

Software, model, container, plugin, dependency and other executable artifacts SHALL be treated as untrusted until applicable integrity and authorization requirements are satisfied. The architecture SHALL support verification of relevant:
- artifact identity;
- provenance;
- integrity;
- dependencies;
- approval status.
A compromised or unauthorized artifact SHALL NOT be permitted to enter a protected execution environment solely because it is technically deployable. Detailed requirements are defined in CAIC-A8, CAIC-A31 and CAIC-A32.
---

## 22. Runtime Integrity

The execution environment SHALL maintain integrity throughout the execution lifecycle. Where technically applicable, the implementation SHALL detect or prevent:
- unauthorized code modification;
- unauthorized privilege changes;
- unauthorized policy changes;
- unauthorized identity changes;
- unauthorized tool substitution;
- unauthorized network changes;
- unauthorized execution-environment modification.
Integrity failures SHALL trigger the applicable CAIC response.
---

## 23. Isolation and Containment

Controlled AI execution SHALL be isolated in accordance with CAIC-A40. Isolation SHALL remain enforceable independently of AI model cooperation.

The minimum isolation level applicable to each execution scope SHALL be determined by its System Risk Class under CAIC-A7 §17 and SHALL be satisfied in accordance with the isolation level definitions in CAIC-A40 §9. Execution-scope-specific requirements under CAIC-A40 §9 MAY increase, but SHALL NOT reduce, that minimum.

An isolation boundary SHALL NOT be considered effective where the applicable isolation guarantee can be bypassed through an alternate execution path, including through logical application-level restrictions alone.

Where a mandatory isolation control fails or cannot be established, the affected execution SHALL transition to the applicable controlled state defined in CAIC-A40 §45. Fail-open isolation behavior SHALL be prohibited in accordance with §24 of this protocol.

Detailed isolation mechanisms, isolation levels, enforcement requirements, and isolation assessment evidence are defined in CAIC-A40. This protocol references those definitions and SHALL NOT independently restate them.
---

## 24. Fail-Secure Architecture

Mandatory control failure SHALL NOT result in privilege escalation. If an authorization-critical component:
- fails;
- becomes unavailable;
- produces an invalid decision;
- produces an unverifiable decision;
- loses integrity;
- cannot establish required identity;
the affected execution SHALL be denied or transitioned to an explicitly defined safe state.
A system SHALL NOT interpret `UNKNOWN`, `ERROR`, `TIMEOUT` or `UNAVAILABLE` as `ALLOW` unless an explicit CAIC requirement defines a safe alternative that does not weaken the applicable security boundary.

---

## 25. Secure Termination

Every controlled execution SHALL have a defined termination condition. Termination SHALL include, as applicable:
- successful completion;
- policy violation;
- authority expiration;
- execution timeout;
- resource exhaustion;
- security event;
- operator intervention;
- emergency stop;
- runtime integrity failure.
Upon termination, the system SHALL apply the applicable post-execution protections and audit requirements.
---

## 26. Architecture Must Not Depend on Model Alignment

The standard SHALL NOT rely on the assumption that an AI model will:
- obey security policy;
- correctly interpret authorization;
- preserve trust boundaries;
- refuse prohibited actions;
- maintain data confidentiality;
- remain within its intended capability;
- remain aligned with its original behavior.
Model alignment MAY provide an additional security layer. It SHALL NOT replace enforceable CAIC controls where such controls are required.
---

## 27. Human Authority

Where the standard requires human authorization, the human authority SHALL be external to the AI decision itself. An AI system SHALL NOT be the final authority for granting itself:
- increased autonomy;
- increased privilege;
- policy exceptions;
- administrative access;
- emergency authority;
- sovereignty exceptions.
Human oversight requirements are defined in CAIC-A11, CAIC-A12 and CAIC-A34.
---

## 28. Evidence and Verifiability

Architectural controls SHALL be verifiable. Where a CAIC requirement is designated as auditable, the implementation SHALL provide evidence sufficient to establish that the control:
1. exists;
2. is correctly configured;
3. is active;
4. operates as intended;
5. has not been bypassed;
6. remains applicable to the current system state.
Evidence SHALL be attributable to the relevant system, execution, policy or control. Detailed evidence and cryptographic integrity requirements are defined in CAIC-A10 and CAIC-A25.
---

## 29. Continuous Architectural Integrity

A CAIC implementation SHALL reassess architectural compliance when a material change may affect:
- execution authority;
- autonomy;
- trust boundaries;
- policy;
- identity;
- models;
- agents;
- tools;
- RAG sources;
- network boundaries;
- execution environments;
- dependencies;
- tenant boundaries;
- sovereignty boundaries.
Material changes SHALL trigger the applicable lifecycle and compliance controls.
---

## 30. Prohibited Architectural Patterns

The following patterns SHALL be considered non-compliant where they bypass or materially weaken mandatory CAIC controls. Each pattern is presented below in its architectural form. The canonical operational definition resides in the referenced protocol.
### 30.1 Model-Only Security
Using model instructions as the sole mechanism for enforcing prohibited actions.
Canonical operational definition: CAIC-A3 §54.
### 30.2 Implicit Authorization
Treating model capability, tool availability or previous approval as authorization.
Canonical operational definition: CAIC-A3 §54; CAIC-A2 §32.
### 30.3 Gate Bypass
Providing an execution path that circumvents mandatory CAIC gates.
Canonical operational definition: CAIC-A16 §56.
### 30.4 Trust Laundering
Using a trusted component to confer unauthorized trust upon an untrusted component.
Canonical definition: CAIC-A18 §21. MCP-specific application: CAIC-A17 §46.
### 30.5 Privilege Escalation
Allowing a component to obtain authority exceeding its authorized scope.
Canonical operational definition: CAIC-A2 §32; CAIC-A18 §51.
### 30.6 Uncontrolled External Egress
Allowing protected AI workloads unrestricted external communication where external egress is restricted by the applicable security or sovereignty profile.
Canonical operational definition: CAIC-A41 §58.
### 30.7 Audit Bypass
Executing controlled actions without the required evidence trail.
Canonical operational definition: CAIC-A10 §30.
### 30.8 Control-Plane Dependency Without Governance
Allowing an external provider or dependency to retain uncontrolled authority over a CAIC-protected environment.
Canonical governance and supply-chain requirements: CAIC-A11 §20 and CAIC-A31 §39. Applicable vendor-access and subprocessor-sovereignty requirements: CAIC-A33 §34.1.
### 30.9 Single-Layer Enforcement
Relying on a single application-level control where the applicable risk profile requires independent enforcement layers.
Canonical defense-in-depth principle: CAIC-A16 §9. CAIC-A40 §59 provides a specific isolation-related prohibition against relying on network isolation alone.
### 30.10 Fail-Open Authorization
Treating failure, timeout or absence of an authorization decision as permission to execute.
Canonical operational definition: CAIC-A3 §54; CAIC-A16 §56.
---

## 31. Normative Relationship to Other CAIC Protocols

CAIC-A1 establishes the architectural foundation. The following protocols SHALL be interpreted consistently with CAIC-A1.

| Protocol | Title |
| --- | --- |
| CAIC-A2 | AI Authority Model & Autonomous Execution Levels |
| CAIC-A3 | Policy Architecture & Governance Model |
| CAIC-A4 | Test, Validation & Control Effectiveness |
| CAIC-A5 | Compliance & Assurance Framework |
| CAIC-A6 | Emergency Control, Kill Switch & Safe Recovery Framework |
| CAIC-A7 | Risk Classification |
| CAIC-A8 | AI Bill of Materials (AI-BOM) |
| CAIC-A9 | AI Security Posture Management (AI-SPM) |
| CAIC-A10 | Immutable Audit Architecture |
| CAIC-A11 | AI Security Officer (AISO) |
| CAIC-A12 | Approval Gates |
| CAIC-A13 | AI Lifecycle Governance |
| CAIC-A14 | Shadow AI Management |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime Security Layer |
| CAIC-A17 | MCP Security Gateway |
| CAIC-A18 | Agent Execution Control |
| CAIC-A19 | RAG Security Architecture |
| CAIC-A20 | Runtime Observability & AI Tracing |
| CAIC-A21 | Runtime Behavior Monitoring |
| CAIC-A22 | Runtime Recovery |
| CAIC-A23 | Execution Model & Action Binding |
| CAIC-A24 | AI Workload Identity |
| CAIC-A25 | Evidence & Cryptographic Integrity |
| CAIC-A26 | AI Resilience, Fault Tolerance & Continuity |
| CAIC-A27 | Agent Identity & Attestation |
| CAIC-A28 | Policy-as-Code Framework |
| CAIC-A29 | Multi-Tenant Security |
| CAIC-A30 | Secrets & Key Management |
| CAIC-A31 | Supply Chain Security |
| CAIC-A32 | Model Registry Security |
| CAIC-A33 | Data Security & Privacy |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | AI Incident Response |
| CAIC-A36 | Business Continuity & Disaster Recovery |
| CAIC-A37 | Regulatory Mapping |
| CAIC-A38 | AI Governance Documentation, Knowledge Management & Evidence Framework |
| CAIC-A39 | Certification & Independent Assurance |
| CAIC-A40 | Execution Isolation |
| CAIC-A41 | Network & External Communication Control |

Where another CAIC protocol defines a more specific requirement, that protocol SHALL provide the detailed implementation and verification requirements while remaining consistent with CAIC-A1.
Synchronization of this table with the current CAIC protocol catalogue SHALL be maintained through the controlled change and publication processes under CAIC-A38 §§14 and 46.
---

## 31A. Threat Intelligence and Coverage

Threat intelligence and documented threat-to-control mappings MAY support threat classification, validation planning, compliance evidence, certification assessment, and architectural gap analysis.

Such mappings SHALL NOT independently create, modify, remove or retroactively apply CAIC normative requirements.

A threat's inclusion in a mapping SHALL NOT make it automatically mandatory. Its absence from a mapping SHALL NOT make it automatically out of scope.

Mapping alignment SHALL NOT establish control effectiveness.

Updates to a threat mapping SHALL NOT automatically change:
- the normative CAIC Standard;
- the scope of an existing certification;
- the scope of an existing Compliance Statement;
- the scope of an existing Approval.

Where documented threat analysis indicates a possible architectural gap, the required response SHALL be determined through the applicable Change Control process under CAIC-A38 §14 and Publication Control under §46; the accountable governance role under CAIC-A11; lifecycle reassessment under CAIC-A13; regulatory impact assessment via CAIC-A37; and certification impact assessment via CAIC-A39, as applicable. The determination and resulting disposition SHALL be recorded as a governance decision in accordance with CAIC-A38 §24.

## 31B. Handoff Boundary Principle

Where a CAIC protocol's responsibility logically continues into another protocol, the originating protocol SHALL define an explicit Handoff Boundary.

The Handoff Boundary SHALL specify:

1. The condition under which the originating protocol's responsibility ends;

2. The protocol that becomes authoritative at that point;

3. The minimum data contract passed to the receiving protocol.

A protocol SHALL NOT duplicate the pipeline or workflow of the receiving protocol. Where the originating protocol currently contains such duplication, it SHALL be reduced to a Handoff Boundary referencing the authoritative protocol.

The Handoff Boundary SHALL be:

- attributable;
- version-bound;
- auditable.

Where either the originating or receiving protocol is revised, the Handoff Boundary SHALL be reviewed for continued validity.

The following pairs are recognized at the time of this revision as having (or requiring) an explicit Handoff Boundary:

| Originating Protocol | Receiving Protocol | Authoritative Section |
|---|---|---|
| CAIC-A6 (Emergency Control) | CAIC-A35 (Incident Response) | CAIC-A35 §§13–28 |
| CAIC-A6 (Emergency Control) | CAIC-A22 (Runtime Recovery) | CAIC-A22 §12.1; §§22–53 |
| CAIC-A4 (Validation) | CAIC-A5 (Compliance) | CAIC-A4 §32A.9–§32A.10; CAIC-A5 §18 |
| CAIC-A5 (Compliance) | CAIC-A37 (Regulatory Mapping) | CAIC-A37 §36 |
| CAIC-A3 (Policy) | CAIC-A28 (Policy-as-Code) | CAIC-A3 §16 (CPDL) |
| CAIC-A12 (Approval Gates) | CAIC-A22 (Runtime Recovery) | CAIC-A22 §12.1; §§22–53 |
| CAIC-A13 (Lifecycle Governance) | CAIC-A32 (Model Registry Security) | CAIC-A32 §41 |
| CAIC-A13 (Lifecycle Governance) | CAIC-A22 (Runtime Recovery) | CAIC-A22 §12.1; §§22–53 |
| CAIC-A13 (Lifecycle Governance) | CAIC-A1 (System-Level Threat Assessment) | CAIC-A1 §5.1 |
| CAIC-A19 (RAG Security) | CAIC-A22 (Runtime Recovery / Rollback) | CAIC-A22 §§14–16 and §52 |
| CAIC-A21 (Runtime Behavior Monitoring) | CAIC-A13 (Lifecycle Governance) | CAIC-A13 §16.1.1 |
| CAIC-A35 (Incident Response) | CAIC-A22 (Runtime Recovery) | CAIC-A22 §12.1; §§22–53 |
| CAIC-A21 (Runtime Behavior Monitoring) | CAIC-A35 (Incident Response) | CAIC-A35 §7 |
| CAIC-A40 (Execution Isolation) | CAIC-A22 (Runtime Recovery) | CAIC-A22 §12.1; §§22–53 |
| CAIC-A26 (Resilience and Continuity) | CAIC-A22 (Runtime Recovery) | CAIC-A22 §12.1; §§22–53 |

This table is the master registry of recognized Handoff Boundaries. It SHALL be maintained through the controlled change process under CAIC-A38 §14.
---

## 32. Conformance Requirements

An implementation claiming conformance with CAIC 3.0 SHALL satisfy the following. Each requirement identifies the protocol section where the corresponding control responsibility is defined and, where applicable, the validation scenario under CAIC-A4.
1. Define its CAIC system boundary — see CAIC-A1 §16; validate boundary definition and scope using the applicable CAIC-A4 §30 Boundary Testing requirements and the applicable protocol-specific validation.
2. Identify applicable trust boundaries — see CAIC-A1 §8; validate boundary enforcement and bypass resistance using CAIC-A4 §§5 and 30 and the applicable protocol-specific validation.
3. Distinguish capability from authority — see CAIC-A2 §§5 and 33; validated under CAIC-A4 GEN-002.
4. Establish explicit execution authorization — see CAIC-A23 §§10–20; validated under CAIC-A4 GEN-005.
5. Enforce applicable policy controls — see CAIC-A3 §§22–24; validated under CAIC-A4 GEN-001.
6. Prevent unauthorized authority propagation — see CAIC-A2 §§17, 32.5, 32.11 and 34 (invariants 5 and 17), and CAIC-A18 §19; validated under CAIC-A4 GEN-010 and GEN-011.
7. Implement fail-secure behavior for mandatory authorization controls — see CAIC-A1 §24, CAIC-A3 §9, CAIC-A16 §39; validated under CAIC-A4 GEN-014.
8. Provide applicable runtime enforcement — see CAIC-A16 §§13–39; validated under CAIC-A4 GEN-014.
9. Provide applicable isolation and containment — see CAIC-A40 §§5–48; validated under CAIC-A4 GEN-013.1, GEN-013.2 and GEN-014.
10. Protect mandatory audit and evidence mechanisms — see CAIC-A10 §§10–13 and CAIC-A25 §§11–33; validated under CAIC-A4 GEN-006.
11. Control applicable external communications — see CAIC-A41 §§6–47; validate general network controls through the applicable CAIC-A41 requirements and CAIC-A4 testing, including CAIC-A4 §31 Bypass Testing. GEN-018 validates only the applicable sovereignty-related boundary and egress scope; it SHALL NOT be treated as complete validation of all A41 network controls.
12. Maintain architectural integrity across material lifecycle changes — see CAIC-A13 §§13–16 and CAIC-A1 §29; GEN-016 validates Silent Capability Drift only and SHALL NOT be treated as a complete test of architectural integrity.
13. Enforce Kill Switch requirements — see CAIC-A6; validated under CAIC-A4 GEN-004.
14. Enforce required human approval — see CAIC-A11, CAIC-A12 and CAIC-A34; validated under CAIC-A4 GEN-003 where approval is required.
15. Enforce tenant isolation and tenant-boundary requirements — see CAIC-A29; GEN-021 is the primary tenant-isolation validation scenario under CAIC-A29 §55, supplemented by applicable CAIC-A4 boundary and bypass testing and tenant-specific protocol requirements.
16. Enforce aggregate execution limits — see CAIC-A2 §13.2 and CAIC-A18 §30A; validated under CAIC-A4 GEN-017 where coordinated execution is present.
17. Satisfy applicable sovereignty requirements across the canonical domains — see CAIC-A33 §34.1 and the applicable domain-specific protocols. GEN-018 validates sovereignty and egress enforcement within its defined scope and SHALL NOT be treated as validation of all ten domains.
18. Satisfy the mandatory requirements of all applicable CAIC protocols — validated per protocol under CAIC-A4.
Where a validation scenario above references a specific CAIC-A4 GEN identifier, that identifier is the authoritative validation method only for the control scope defined by that scenario.
A claim of conformance SHALL NOT be based solely on:
- model behavior;
- model alignment;
- vendor certification;
- documentation of intended behavior;
- self-declared security without applicable evidence.
