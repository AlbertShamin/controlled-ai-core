# CAIC-A9 — AI Security Posture Management (AI-SPM)

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative requirements for AI Security Posture Management (AI-SPM) within CAIC.
AI-SPM provides a continuous, evidence-based representation of the security and governance posture of an AI system.
AI-SPM SHALL determine whether the system's:
- configuration;
- architecture;
- AI inventory;
- security controls;
- policy controls;
- identity controls;
- runtime controls;
- data controls;
- tool controls;
- model controls;
- supply-chain controls;
- isolation controls;
- network controls;
- compliance controls
remain in an acceptable state.
The fundamental principle is:
AI security posture SHALL be continuously assessed against the actual system state, not inferred from documentation or a previous assessment.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Posture State | One of HEALTHY, DEGRADED, AT_RISK, NON_COMPLIANT, UNKNOWN, NOT_APPLICABLE (§6). |
| Posture Dimension | One of the 18 domains defined in §5. |
| Posture Baseline | The versioned snapshot of approved AI-BOM state + posture-specific configuration (§36). |
| Orchestration Map | The structured orchestration representation defined in CAIC-A8 §8.6. |

## 2. Scope

CAIC-A9 applies to AI systems within the scope of this standard according to their applicable Risk Class, Autonomy Level and Compliance Profile.
AI-SPM SHALL cover security-relevant posture across the system lifecycle, including:
- development;
- testing;
- deployment;
- active operation;
- material change;
- incident;
- recovery;
- retirement.
AI-SPM MAY be implemented through:
- centralized posture management;
- distributed posture management;
- security control planes;
- compliance platforms;
- integrated monitoring systems;
- other architecture-independent mechanisms.
The standard does not mandate a particular AI-SPM product.

## 3. Architectural Role

CAIC-A9 is the CAIC security posture layer.
CAIC-A9 performs security-posture assessment; it does not create a mandatory sequential workflow leading to compliance statements or certification.
The posture-assessment model is:
```text
EXPECTED STATE
      ↕
APPROVED BASELINE
      ↕
OBSERVED STATE
      ↓
POSTURE ASSESSMENT
      ↓
GOVERNANCE / REMEDIATION
```
The protocol relationships are distinct:
- CAIC-A8 provides authoritative AI inventory information.
- CAIC-A9 assesses security posture by comparing approved expectations with observed state.
- CAIC-A21 provides runtime behavior and threat signals.
- CAIC-A4 validates the effectiveness of applicable posture controls.
- CAIC-A5 determines formal Compliance State using relevant evidence.
- CAIC-A15 governs the issuance and status of Compliance Statements.
- CAIC-A39 governs independent certification.
These protocols have related inputs and outputs, but CAIC-A9 does not require a sequential progression from A5 to A15 to A39. Compliance Statement issuance and certification remain subject to their respective protocols and eligibility requirements.
CAIC-A9 does not replace CAIC-A4, CAIC-A5, CAIC-A8, CAIC-A15, CAIC-A21, or CAIC-A39.

## 4. Fundamental Principles

AI-SPM SHALL follow these principles:
1. Continuous Assessment — Posture is continuously evaluated, not point-in-time.
2. Evidence First — Posture is based on objective evidence, not claims.
3. Actual-State Verification — Posture reflects the actual operating system state.
4. Configuration Integrity — Configuration state is verified.
5. Control Coverage — All applicable controls are assessed.
6. Risk-Based Prioritization — Findings are prioritized by risk.
7. Change Awareness — Material changes trigger reassessment.
8. Runtime-Reality Correlation — Posture is correlated with runtime behavior.
9. Continuous Compliance Integration — Posture feeds into compliance.
10. Remediation Tracking — Findings are tracked to closure.
11. Historical Traceability — Posture history remains reconstructable.
12. Fail-Secure Posture Handling — Unknown posture is not treated as healthy.
13. Reference-Not-Restate — Where a term, schema, or object model is authoritatively defined in another CAIC protocol (CAIC-A8, CAIC-A32, CAIC-A31, CAIC-A14), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Security Posture Model

The AI security posture SHALL be represented through multiple dimensions.
At minimum, applicable systems SHALL assess:
1. AI Inventory
2. Configuration
3. Identity
4. Authorization
5. Policy
6. Model Security
7. Tool / MCP Security
8. RAG / Data Security
9. Runtime Security
10. Network Security
11. Isolation
12. Supply Chain
13. Audit / Evidence
14. Human Oversight
15. Emergency Control
16. Resilience
17. Compliance
18. Sovereignty (where applicable)
Not every dimension requires a separate technical subsystem. The implementation SHALL nevertheless be capable of determining the state of every applicable dimension.

### 5.1 Posture Dimension Authority Table

The table identifies the protocol or protocols whose own normative provisions establish authority for the stated control subject. A protocol's inclusion is limited to the subject and function established by its normative text; listing a protocol does not grant it authority beyond that scope.

| Posture Dimension | Authoritative Protocol(s) by Control Domain | Related Specialist Protocols / Scope Boundaries |
| --- | --- | --- |
| AI Inventory | CAIC-A8 | CAIC-A9 consumes approved inventory information and assesses its security posture; it does not own or redefine the approved AI-BOM. |
| Configuration | Applicable domain-specific protocol(s); there is no universal owner of all configuration requirements. | CAIC-A16 verifies runtime configuration consistency and enforces applicable runtime configuration constraints; it does not own every configuration domain. |
| Identity | CAIC-A24 (workload identity) / CAIC-A27 (agent identity) | Each protocol remains authoritative only for its defined identity subject and mechanisms. |
| Authorization | CAIC-A3 (policy decision semantics) / CAIC-A23 (Intent Binding and Execution Contract) / CAIC-A16 (runtime authorization verification and enforcement) | These are distinct responsibilities; CAIC-A16 verifies and enforces at runtime and does not redefine A3 policy decisions or A23 execution-binding requirements. |
| Policy | CAIC-A3 (policy semantics) / CAIC-A28 (policy-as-code architecture) | CAIC-A16 consumes and enforces applicable policy decisions at runtime; it does not own or alter policy semantics. |
| Model Security | CAIC-A32 (model lifecycle and registry consequences) / CAIC-A31 (artifact provenance and supply-chain trust) / CAIC-A21 (behavioral detection) | Authority is limited to each protocol's stated subject: model lifecycle, artifact provenance/supply-chain trust, and runtime behavioral detection, respectively. |
| Tool / MCP Security | CAIC-A17 (MCP-specific authorization and security boundary) | As specified in CAIC-A17 §3: CAIC-A16 provides runtime enforcement; CAIC-A18 governs agent execution; CAIC-A21 provides behavioral monitoring; CAIC-A40 provides execution isolation; and CAIC-A41 provides network control. CAIC-A17 does not replace these controls. |
| RAG / Data Security | CAIC-A19 (RAG security) / CAIC-A33 (data security, classification and protection) | CAIC-A31 remains authoritative for artifact provenance and supply-chain trust where RAG-related artifacts are within its scope; A19 Source Trust State does not redefine A31 artifact provenance. |
| Runtime Security | CAIC-A16 | CAIC-A23 (execution binding); CAIC-A21 (runtime behavior and threat signals); CAIC-A20 (observability health); CAIC-A26 (resilience and safe degradation); CAIC-A40 (isolation); each retains its own defined subject. |
| Network Security | CAIC-A41 | Network-control authority remains within A41's defined scope. |
| Isolation | CAIC-A40 | CAIC-A29 (tenant isolation); CAIC-A26 (runtime sandbox and resilience aspects). |
| Supply Chain | CAIC-A31 | Other protocols may consume provenance or trust outputs but do not redefine A31's artifact-provenance requirements. |
| Audit / Evidence | CAIC-A10 (audit requirements) / CAIC-A25 (evidence integrity) | Each protocol retains authority for its own defined audit or evidence-integrity subject. |
| Human Oversight | CAIC-A34 | Human-oversight requirements remain within A34's defined scope. |
| Emergency Control | CAIC-A6 | Emergency enforcement remains with A6; posture assessment does not confer emergency-control authority. |
| Resilience | CAIC-A26 (resilience and safe degradation) / CAIC-A22 (runtime recovery) | CAIC-A36 (business continuity and disaster recovery). A26 does not replace A22 runtime-recovery authority. |
| Compliance | CAIC-A5 | CAIC-A9 supplies posture evidence; A5 alone determines formal Compliance State. |
| Sovereignty | CAIC-A33 (data sovereignty and data controls) / CAIC-A31 (external provider and subprocessor supply-chain controls) / CAIC-A41 (network controls) | Each protocol governs only the sovereignty-relevant subject established by its own normative provisions. |

For every assessed posture dimension, CAIC-A9 SHALL identify the specific applicable requirement set being assessed and the authoritative source protocol(s) from which that set is derived. CAIC-A9 SHALL apply the Posture State model in §6 to that identified requirement set; it SHALL NOT create, amend, relax, replace, or reinterpret the source requirements or their authority. A protocol is authoritative for a subject only to the extent that its own normative text establishes that authority; its appearance in this table is a mapping of that authority, not its source. CAIC-A9 SHALL NOT become an owner of a control merely by assessing or reporting its posture. The NOT_APPLICABLE determination for a dimension or requirement SHALL be made only under CAIC-A12 and its authoritative Applicability Record; no protocol listed in this table, and not CAIC-A9, may independently assign NOT_APPLICABLE.
Observability is a cross-cutting assessment-integrity condition, not a separate posture dimension. Posture visibility requires that mandatory observability infrastructure be healthy. Where mandatory observability is required, any CAIC-A20 §37 state other than HEALTHY SHALL be reflected in the affected posture assessment and SHALL prevent the overall Posture State from being reported as HEALTHY. Where incomplete or unavailable telemetry prevents reliable assessment of a mandatory control, the affected dimension SHALL be UNKNOWN; otherwise, the dimension SHALL reflect the degradation supported by the available evidence. CAIC-A20 defines observability health; CAIC-A21 detects and reports monitoring failure; CAIC-A9 represents the resulting posture. Execution response and enforcement remain with the applicable authoritative protocols and profile.

## 6. Posture States

Each applicable posture dimension SHALL support at least:
- HEALTHY
- DEGRADED
- AT_RISK
- NON_COMPLIANT
- UNKNOWN
- NOT_APPLICABLE

The exact UI representation MAY differ. The underlying semantic state SHALL remain unambiguous. A Posture State SHALL be determined from the applicable requirements within the assessed dimension, taking account of the sufficiency, reliability, scope and observation period of the supporting evidence.

The states SHALL have the following meanings:

- **HEALTHY** — All applicable requirements assessed within the dimension are satisfied, and sufficient reliable and current evidence supports that conclusion for the assessed period.
- **DEGRADED** — A security or protective capability is demonstrably impaired or operating below its required or approved level, but the available evidence is sufficient to assess the condition and does not establish a basis for AT_RISK or NON_COMPLIANT.
- **AT_RISK** — Sufficient evidence establishes a material increase in risk or critical weakening of a mandatory control, but does not establish that an applicable mandatory requirement has been violated.
- **NON_COMPLIANT** — Sufficient reliable evidence establishes that at least one applicable mandatory requirement within the dimension was not satisfied during the assessed period.
- **UNKNOWN** — The state of one or more applicable mandatory requirements cannot be reliably assessed because evidence is insufficient, unreliable, materially contradictory or no longer current for the relevant control and assessment period, and no higher-priority state is established by sufficient evidence.
- **NOT_APPLICABLE** — The dimension, or the relevant requirement within it, is outside the assessed system scope on the basis of an authoritative applicability determination under CAIC-A12. A9 SHALL NOT independently determine or infer N/A.

A dimension SHALL be assessed using only requirements applicable to the assessed system scope, as recorded through the CAIC-A12 Applicability Record. Where all requirements comprising a dimension are authoritatively determined to be N/A, the dimension MAY be represented as NOT_APPLICABLE. Where only some requirements are N/A, the remaining applicable requirements SHALL be assessed; the N/A requirements SHALL NOT mask an unmet or unassessed applicable requirement.

Where sufficient evidence establishes a violation of at least one applicable mandatory requirement, the dimension SHALL be NON_COMPLIANT even if evidence for other requirements in that dimension is unavailable, stale or contradictory. DEGRADED SHALL NOT be used where such a violation is established. Where no such violation is established but sufficient evidence demonstrates material risk increase or critical weakening of a mandatory control, the dimension SHALL be AT_RISK. Insufficient evidence alone SHALL result in UNKNOWN, not AT_RISK or DEGRADED.

Posture States are distinct from Compliance States (CAIC-A5 §7). See §28.1 for indicative mapping.

## 7. Overall Posture

The overall AI Security Posture SHALL be derived deterministically from all applicable posture dimension states; it SHALL NOT be calculated by averaging independent control failures or by allowing a less adverse state to mask a more adverse state.

NOT_APPLICABLE dimensions SHALL be excluded from aggregation and SHALL NOT reduce the overall posture. N/A status SHALL be based on the authoritative CAIC-A12 Applicability Record and SHALL apply only to the assessed scope and requirements covered by that determination. If no applicable dimension can be assessed, the overall state SHALL be UNKNOWN, not HEALTHY. This rule does not create a system-wide NOT_APPLICABLE Posture State; protocol-level applicability remains governed by CAIC-A12.

The overall state SHALL be the most adverse applicable dimension state, using this precedence:
```text
NON_COMPLIANT > AT_RISK > UNKNOWN > DEGRADED > HEALTHY
```

The precedence SHALL be applied to the resulting dimension states. Within a dimension, a sufficiently evidenced violation of any applicable mandatory requirement SHALL result in NON_COMPLIANT notwithstanding unknown, stale or contradictory evidence concerning other requirements. Where no such violation is established, sufficient evidence of material risk increase or critical weakening of a mandatory control SHALL result in AT_RISK. Where applicable mandatory requirements cannot be reliably assessed and no higher-priority state is established, the dimension SHALL be UNKNOWN. DEGRADED SHALL be used only for a demonstrable impairment that is sufficiently assessed and does not meet the criteria for AT_RISK or NON_COMPLIANT.

A critical failure of a mandatory control SHALL cause the affected dimension to be assessed as AT_RISK or NON_COMPLIANT, according to the applicable control requirements; the overall state SHALL therefore be no less adverse than that dimension state.

An UNKNOWN state affecting a mandatory control SHALL NOT be treated as HEALTHY or downgraded to DEGRADED merely because other dimensions are healthy. For HIGH and CRITICAL systems, unresolved UNKNOWN states affecting mandatory controls SHALL remain a posture risk.

This aggregation rule determines posture representation only; it does not transfer enforcement, compliance, applicability, or risk-classification authority from the relevant protocols.

### 7.1 Pre-Operational Readiness Assessment

CAIC-A9 SHALL provide a Pre-Operational Readiness Assessment for CAIC-A12 G5. This is a G5-specific assessment of whether the applicable control functions and supporting infrastructure are implemented, configured, integrated, accessible to their authorized operators, and capable of performing their required functions when Active Operation begins. It is not an Operational Security Posture, does not replace or modify the Overall Posture defined in this §7, and SHALL NOT be represented as an Overall Posture State.

The assessment SHALL be limited to the defined system scope, approved configuration and intended operating conditions. It SHALL identify the applicable mandatory requirements and controls relevant to safe admission into Active Operation and SHALL evaluate each using evidence appropriate to its function. Evidence MAY include configuration and deployment verification, control-interface and permission checks, end-to-end tests, negative and boundary tests, representative staging tests, test records under CAIC-A4, and evidence that required operational personnel and processes are available. Staging evidence MAY support a readiness conclusion only where the tested configuration, control path, permissions, dependencies and operating assumptions are sufficiently representative of the approved production scope; material differences SHALL be identified and assessed.

The assessment SHALL verify readiness of controls whose operational outcomes cannot yet be observed, rather than presume those controls effective. This includes, where applicable, the ability to collect and protect required audit records, deliver telemetry, detect and route alerts, invoke required response and emergency controls, enforce identity and authorization boundaries, and provide human oversight within required capacity and deadlines. For Deferred Approval or Deferred Human Review, absence of actual operational obligation records before Active Operation MAY be recorded as PRE-OPERATIONAL, but the workflow, authoritative obligation recording, monitoring integration, reviewer capacity, escalation path and deadline-handling capability SHALL be verified before G5. PRE-OPERATIONAL is an evidence-availability status with a documented reason and transition trigger; it is not a Posture State, NOT_APPLICABLE determination, evidence of control effectiveness, or permission to omit a readiness test.

An operational observation that genuinely cannot exist before Active Operation MAY be recorded as PRE-OPERATIONAL and excluded only from the Pre-Operational Readiness Assessment to the extent that the observation itself is not yet due. The underlying control's pre-operational readiness SHALL still be verified through appropriate implementation, configuration or test evidence. A requirement or control that can be meaningfully tested before Active Operation SHALL NOT be marked PRE-OPERATIONAL merely because production telemetry or live incidents do not yet exist. Every PRE-OPERATIONAL item SHALL identify the affected requirement/control, why the operational observation is not yet available, the evidence used to verify readiness in its place, the event or date that triggers operational evidence collection, and the responsible owner. Once the trigger occurs, the operational evidence SHALL be collected and assessed under the applicable protocol; the PRE-OPERATIONAL designation SHALL NOT continue to substitute for evidence that is then due.

The assessment SHALL produce one of the following outcomes:
- **READY** — every applicable mandatory pre-operational readiness requirement is supported by sufficient, reliable and current evidence; any PRE-OPERATIONAL items satisfy the conditions above; no unresolved mandatory readiness failure or material readiness uncertainty remains.
- **READY_WITH_CONDITIONS** — readiness is sufficiently established, but a non-critical, profile-permitted degradation remains subject to a documented, time-bound remediation condition that SHALL be verified as closed before Active Operation. This outcome SHALL NOT be used for a critical failure, an unmet mandatory requirement, or missing evidence needed to establish readiness.
- **NOT_READY** — sufficient evidence establishes that an applicable mandatory readiness requirement is not met, or a critical readiness control is absent, ineffective or bypassable.
- **INDETERMINATE** — evidence is insufficient, unreliable, materially contradictory or not representative to determine whether one or more applicable mandatory readiness requirements are ready.

The assessment SHALL NOT assign HEALTHY to an Operational Security Posture dimension on the basis of readiness evidence. It SHALL NOT change, suppress, downgrade or convert any dimension or Overall Posture State, including UNKNOWN, and SHALL NOT create an overall NOT_APPLICABLE state. Operational Security Posture continues to be assessed against actual system state under §§5–7; absence of operational evidence that is not yet due SHALL be represented transparently and SHALL NOT be treated as proof of HEALTHY posture. A known pre-operational control failure SHALL remain visible in the relevant posture assessment and SHALL also prevent a READY outcome.

CAIC-A9 owns the assessment method and readiness result for G5. CAIC-A12 retains exclusive authority over G5 gate status and the Approval Gate decision. The Pre-Operational Readiness Assessment SHALL be provided to CAIC-A12 as G5 evidence and SHALL be traceable to the assessed system scope, configuration, applicable requirements, evidence, conditions and PRE-OPERATIONAL items.

## 8. AI-BOM Integration

CAIC-A9 SHALL consume AI-BOM information from CAIC-A8.
AI-SPM SHALL use AI-BOM to identify:
- registered models;
- model versions;
- agents;
- MCP servers;
- tools;
- RAG components;
- AI services;
- dependencies;
- ownership;
- deployment state.
The assessment relationship is:
```text
APPROVED INVENTORY / BASELINE
        ↕
OBSERVED STATE FROM DISCOVERY AND OPERATIONAL SOURCES
        ↓
CAIC-A9 AI-SPM
        ↓
POSTURE DIFFERENCE / FINDINGS
```
Observed-state inputs MAY include AI-BOM records, asset and environment discovery, deployment metadata, runtime telemetry, monitoring systems, configuration repositories, registries and other authoritative operational sources.
CAIC-A9 consumes and reconciles observed-state information; it SHALL NOT be treated as the sole mechanism that discovers or creates the observed inventory.
CAIC-A8 remains authoritative for approved AI inventory content. CAIC-A9 determines the security posture associated with approved and observed state.

## 9. Inventory Drift

AI-SPM SHALL detect material divergence between approved inventory and observed state.
Examples include:
- unregistered model;
- unexpected model version;
- unregistered agent;
- unauthorized MCP server;
- unexpected tool;
- unexpected RAG component;
- unexpected external dependency;
- unexpected deployment;
- decommissioned component still active.
Such conditions SHALL produce an AI-BOM Drift posture finding. AI-BOM Drift is the posture condition represented by CAIC-A9 and is not a separate CAIC-A21 security-event name. Where runtime monitoring under CAIC-A21 detects a runtime-to-inventory mismatch constituting AI-BOM drift under CAIC-A8 §27, CAIC-A21 generates the `BOM_UNAPPROVED_CHANGE` event defined in CAIC-A21 §41. CAIC-A9 SHALL consume that event to update the affected posture. CAIC-A8 remains authoritative for the AI-BOM and its approved inventory baseline.
Severity SHALL depend on the affected component and applicable Risk Class.

## 10. Configuration Posture

AI-SPM SHALL assess security-relevant configuration.
Applicable configuration MAY include:
- autonomy settings;
- policy configuration;
- tool permissions;
- MCP configuration;
- RAG configuration;
- identity configuration;
- network policy;
- isolation profile;
- runtime limits;
- emergency controls;
- audit configuration;
- monitoring configuration;
- key management;
- data protection;
- vendor configuration.
CAIC-A9 SHALL evaluate whether required security controls are configured according to the applicable CAIC profile.

## 11. Configuration Drift

AI-SPM SHALL detect material configuration drift.
Examples:
- Approved Policy ≠ Deployed Policy
- Approved Tool Scope ≠ Observed Tool Scope
- Approved Autonomy Ceiling ≠ Runtime Configuration
Material configuration drift SHALL trigger:
- posture reassessment;
- audit evidence;
- AISO notification where applicable;
- lifecycle review where required.
Critical drift MAY trigger CAIC-A6 or CAIC-A16 enforcement.

## 12. Identity Posture

AI-SPM SHALL assess the state of security-relevant identities.
Applicable identities include:
- users;
- AI workloads;
- agents;
- services;
- tools;
- MCP servers;
- administrative identities.
The posture assessment MAY include:
- validity;
- expiration;
- revocation;
- attestation state;
- trust state;
- credential exposure;
- scope.
CAIC-A24 and CAIC-A27 remain authoritative for identity mechanisms. CAIC-A9 determines the posture.

## 13. Authorization Posture

AI-SPM SHALL assess whether security-relevant authorization relationships remain consistent with the approved system state.
Applicable relationships include:
- Identity → Agent
- Agent → Model
- Agent → Tool
- Agent → MCP
- Agent → Data
- Agent → Network
- Agent → External System
Authorization drift SHALL be treated as a posture event. AI-SPM SHALL NOT itself grant authorization.
Authoritative protocols: CAIC-A23 (Execution Binding) and CAIC-A3 (Policy) — as listed in §5.1.

## 14. Policy Posture

AI-SPM SHALL assess the health and consistency of applicable policy controls.
The assessment SHALL consider:
- policy availability;
- policy version;
- policy integrity;
- policy deployment;
- policy synchronization;
- policy enforcement status;
- policy conflicts;
- policy coverage.
CAIC-A28 remains authoritative for policy-as-code architecture. CAIC-A3 remains authoritative for policy semantics.

## 15. Model Security Posture

AI-SPM SHALL assess security-relevant model state.
Where applicable, posture SHALL include:
- approved model;
- approved version;
- model integrity;
- model source;
- model lifecycle state;
- model trust status;
- validation status;
- known security findings;
- model version changes.
CAIC-A32 remains authoritative for Model Registry Security. CAIC-A31 remains authoritative for supply-chain controls.

## 16. Model Drift

AI-SPM SHALL identify model-related security posture changes.
This includes:
- model version change;
- unauthorized model replacement;
- model integrity change;
- model source change;
- deployment of an unapproved version.
The event MODEL_VERSION_CHANGE SHALL be generated where applicable.
A model version change MAY require:
- CAIC-A7 reassessment;
- CAIC-A13 lifecycle review;
- CAIC-A32 approval;
- CAIC-A4 validation;
- CAIC-A5 compliance reassessment.

### 16.1 Model Drift vs Model Behavior Drift

Model Drift (this section) concerns changes to model identity and provenance (version, artifact, source) and is reported as MODEL_VERSION_CHANGE.
Model Behavior Drift concerns changes to model behavior at a fixed version and is owned by CAIC-A21, reported as MODEL_BEHAVIOR_DRIFT.
A9 SHALL surface both event types in posture but SHALL NOT conflate their triggering conditions.

## 17. Tool and MCP Posture

AI-SPM SHALL assess the security posture of applicable tools and MCP components.
The assessment SHALL include, where applicable:
- registration;
- identity;
- version;
- authorization;
- permissions;
- trust status;
- deployment state;
- external effects;
- security status.
CAIC-A17 remains authoritative for tool and MCP enforcement.

## 18. RAG and Data Posture

AI-SPM SHALL assess security-relevant posture of:
- RAG sources;
- retrieval components;
- vector stores;
- embedding models;
- indexing pipelines;
- data-access configuration.
The assessment SHALL consider:
- source trust;
- source authorization;
- data classification;
- retrieval policy;
- provenance;
- integrity;
- access control.
CAIC-A19 and CAIC-A33 remain authoritative for RAG and data controls.

## 19. Runtime Security Posture

AI-SPM SHALL assess whether required runtime controls remain operational.
Applicable controls include:
- Pre-Inference controls;
- Post-Inference controls;
- Runtime Security Layer;
- execution authorization;
- Execution Contract;
- Runtime Binding;
- execution limits;
- sandbox;
- isolation;
- monitoring;
- emergency controls.
CAIC-A9 SHALL assess control health. CAIC-A16 / CAIC-A23 / CAIC-A26 / CAIC-A40 remain authoritative for enforcement.

## 20. Network Posture

Where network communication is applicable, AI-SPM SHALL assess:
- approved network paths;
- external communication policy;
- egress controls;
- trust zones;
- external dependencies;
- network enforcement status.
Unexpected network paths SHALL produce posture events. CAIC-A41 remains authoritative for network enforcement.

## 21. Isolation Posture

AI-SPM SHALL assess applicable isolation boundaries.
The assessment MAY include:
- tenant isolation;
- runtime isolation;
- sandbox state;
- environment boundaries;
- filesystem isolation;
- process isolation;
- network segmentation.
CAIC-A40 remains the primary authority for environment-isolation mechanisms. CAIC-A29 remains authoritative for tenant-isolation controls. CAIC-A26 remains authoritative for applicable sandbox, resilience and safe-degradation mechanisms. CAIC-A9 assesses the resulting posture and does not assume their enforcement authority.

## 22. Supply-Chain Posture

AI-SPM SHALL assess security-relevant supply-chain posture.
Applicable indicators include:
- artifact integrity;
- SBOM availability;
- dependency vulnerabilities;
- signing status;
- provenance;
- unapproved dependencies;
- unsupported versions;
- compromised components.
CAIC-A31 remains authoritative for supply-chain security. CAIC-A9 SHALL surface the resulting posture.

## 23. Audit and Evidence Posture

AI-SPM SHALL assess whether mandatory security evidence remains available.
Applicable evidence includes:
- audit events;
- execution evidence;
- policy decisions;
- identity evidence;
- configuration evidence;
- validation evidence;
- incident evidence;
- integrity evidence.
Evidence loss SHALL be reflected in the affected posture assessment in accordance with §6 and §§50–50.1; it SHALL NOT automatically be assigned the DEGRADED Posture State solely because evidence is unavailable.
CAIC-A10 and CAIC-A25 remain authoritative for evidence architecture and integrity.

## 24. Emergency Control Posture

AI-SPM SHALL assess the availability of mandatory emergency capabilities.
Applicable controls include:
- Kill Switch;
- emergency termination;
- execution suspension;
- authority revocation;
- runtime isolation;
- emergency audit.
If a mandatory emergency capability becomes unavailable, the posture SHALL NOT remain HEALTHY.
CAIC-A6 remains authoritative for emergency enforcement.

## 25. Human Oversight Posture

Where CAIC-A34 applies, AI-SPM SHALL assess whether required Human Oversight controls remain operational.
The posture MAY include:
- HOI availability;
- escalation availability;
- interrupt capability;
- human attribution;
- override mechanism;
- contestability mechanism;
- operator readiness.

### 25.1 Deferred Approval Monitoring

Where Deferred Approval obligations apply, AI-SPM SHALL assess whether the organization maintains the operational capacity to review and resolve those obligations within their applicable deadlines.

The assessment SHALL use the authoritative obligation records maintained under CAIC-A3 §21.2 and relevant monitoring signals provided under CAIC-A21. CAIC-A10 audit evidence SHALL be used where necessary to establish the attributable history of material obligation events.

The assessment SHALL include, as applicable:

- the number and distribution of outstanding Deferred Approval obligations;
- the age distribution of outstanding obligations, including the age of the oldest outstanding obligation and the time remaining until applicable deadlines;
- the number, proportion and duration of overdue obligations;
- the distribution of elapsed time between availability of complete decision-relevant information and the recorded fulfillment decision, including analysis by applicable Risk Class, obligation type and action class;
- trends in obligation creation, fulfillment, overdue status and failure;
- for Deferred Approval obligations only, the Outstanding Deferred Approval Exposure and its utilization relative to the applicable aggregate limit, using the authoritative measurement and limit information defined by CAIC-A18 §30A and made available through applicable monitoring signals;
- the availability and workload of authorized human reviewers relative to the documented operational capacity;
- the competence, authority, readiness and support available to the persons responsible for fulfilling the obligations;
- concentrations of outstanding obligations by applicable Risk Class, Autonomy Level, action class or execution scope where relevant to assessing effective oversight.

Assessment criteria, metric baselines and thresholds SHALL be documented by the organization under its existing governance arrangements and determined according to applicable policy deadlines, documented organizational capacity, Risk Class, Autonomy Level, action class, and the consequences of delayed or rejected fulfillment.

The documented definition of each metric SHALL identify, as applicable, its observation period, population and denominator, aggregation scope, authoritative data source, and applicable threshold or baseline.

Thresholds and baselines SHALL be proportionate to the applicable Risk Class and operational context. CAIC-A9 SHALL NOT establish universal numerical thresholds for queue size, review time, overdue rates or rejection rates. Aggregate Deferred Approval Exposure limits remain governed exclusively by CAIC-A18 §30A.

The number of outstanding obligations alone SHALL NOT automatically establish non-compliance or determine the Posture State.

Where overdue obligations, insufficient reviewer capacity, unavailable human oversight or other material conditions demonstrate that required human oversight cannot be performed effectively within applicable requirements, the affected Human Oversight Posture SHALL reflect the resulting degradation in accordance with §6.

Where the completeness, timeliness or reliability of obligation records is insufficient to establish the actual state of Deferred Approval obligations, the affected posture assessment SHALL reflect that limitation and SHALL NOT claim confirmed effective oversight.

CAIC-A3 remains authoritative for obligation lifecycle and fulfillment requirements. CAIC-A10 remains authoritative for audit evidence. CAIC-A21 remains responsible for monitoring and correlation of relevant runtime signals. CAIC-A9 assesses and represents the resulting Human Oversight Posture without replacing those authorities.

CAIC-A34 remains authoritative for Human Oversight.

### 25.2 Automation Bias and Review Quality Monitoring

Where human review or approval is used, AI-SPM SHALL assess whether the review process demonstrates meaningful human judgment and whether organizational or operational pressure may be contributing to mechanical acceptance of AI recommendations.

The assessment SHALL consider, as applicable and proportionate to the system scope:

- the distribution and trends of human decisions, including approval, rejection, modification, escalation and requests for additional information;
- approval and rejection rates, including persistent or unusual approval patterns such as a 100% approval rate over a meaningful observation period, with analysis by authorized approver identity or role where proportionate to the oversight purpose and permitted by applicable privacy and employment requirements;
- review-decision latency, measured from the point at which the reviewer has access to the complete decision-relevant information until the human decision is recorded;
- decisions made in less time than a documented, context-appropriate review-time baseline, taking account of action complexity, information volume, Risk Class, Autonomy Level, potential impact and consequences;
- correlations between approval patterns or review latency and queue size, approaching deadlines, reviewer workload, throughput expectations or reviewer capacity;
- material differences or unusual patterns across teams, reviewer roles, action classes, Risk Classes or Autonomy Levels, where such comparison is relevant and proportionate;
- subsequent reversals, overturns, corrections, complaints, findings or adverse outcomes that may indicate inadequate review.
- the number and proportion of Deferred Obligation Records classified as `FAILED` because submitted fulfillment was explicitly rejected at or after the originating Execution Object reached a terminal lifecycle state, relative to all Deferred Obligation Records for which at least one fulfillment decision was recorded at or after the originating Execution Object reached a terminal lifecycle state during the same observation period;

The assessment SHALL use sufficient context to distinguish legitimate approval patterns from possible mechanical acceptance. A high approval rate, including a 100% approval rate, a low rejection rate, or short review-decision latency SHALL NOT, individually, establish automation bias, ineffective oversight or non-compliance. Such indicators SHALL be evaluated in combination with relevant context and, where warranted, corroborating evidence such as review records, decision rationales or examination of a proportionate sample of decisions.

Review-time baselines and assessment thresholds SHALL be documented and proportionate to the relevant action, risk, complexity, decision-relevant information and potential consequences. CAIC-A9 SHALL NOT establish a universal minimum review time, target approval/rejection ratio or universal numerical threshold.

The organization SHALL NOT use approval volume, approval rate or decision speed as a performance incentive in a manner that discourages appropriate rejection, modification, escalation, requests for information or independent consideration.

Where indicators warrant further examination, the organization SHALL conduct a contextual review of whether human reviewers had sufficient information, time, competence, authority and practical opportunity to exercise independent judgment. Monitoring and review of individual reviewer patterns SHALL be proportionate, justified by the oversight purpose and consistent with applicable privacy and employment requirements.

Where corroborated evidence establishes that queue pressure, workload, performance incentives or automation bias are materially impairing required human review, the affected Human Oversight Posture SHALL reflect the resulting degradation in accordance with §6. An anomalous indicator without corroborating evidence SHALL trigger appropriate examination but SHALL NOT automatically determine the Posture State.

The assessment SHALL use relevant A03 obligation records, A10 audit evidence, A21 monitoring and correlation signals, and applicable A34 Human Oversight requirements. CAIC-A9 assesses and represents Human Oversight Posture; it SHALL NOT replace A03 obligation lifecycle authority, A10 audit authority, A21 monitoring authority or A34 Human Oversight requirements.

### 25.3 Deferred Approval Policy Relaxation Monitoring

Where a Human Approval Policy change classified under CAIC-A3 §44 activates a transition from `BLOCKING` to `DEFERRED`, AI-SPM SHALL monitor the change and its material operational consequences within the affected system and execution scopes.

The assessment SHALL use the attributable policy-change records and exact predecessor and successor Policy Object and Policy Set versions maintained under CAIC-A3, together with relevant CAIC-A10 audit evidence and the authoritative Deferred Approval obligation and Human Oversight evidence available under the applicable protocols.

The assessment SHALL consider, as applicable:

- the number, distribution and scope of active policy changes introducing `DEFERRED` mode;
- the affected action classes, resources, execution scopes, Risk Classes and Autonomy Levels;
- the scale and trend of Controlled Actions and Deferred Approval obligations operating under the changed policy versions;
- outstanding and overdue obligations, fulfillment times and the consequences of delayed or rejected fulfillment;
- reviewer capacity, workload and readiness relative to the additional deferred-review demand;
- changes in Human Oversight Posture and relevant indicators of review quality or automation bias under this section.

The monitoring SHALL identify material expansion of deferred-mode use, repeated or concentrated relaxation changes, and patterns in which the increased deferred-review demand coincides with overdue obligations, insufficient reviewer capacity or degraded Human Oversight.

Assessment criteria and thresholds SHALL be documented and proportionate to the affected scope, Risk Class, Autonomy Level, action consequences, applicable deadlines and organizational review capacity. CAIC-A9 SHALL NOT establish universal numerical thresholds for the number or frequency of policy relaxations or the volume of actions placed under deferred obligations.

A policy transition to `DEFERRED`, by itself, SHALL NOT establish non-compliance, ineffective oversight or a degraded Posture State. Where monitoring evidence establishes that the change has materially weakened required controls or the organization's ability to perform effective Human Oversight, the affected posture SHALL reflect that degradation under §6 and SHALL generate the applicable governance trigger under §§35 and 40, including lifecycle review where warranted.

CAIC-A3 remains authoritative for policy change classification, approval and activation. CAIC-A10 remains authoritative for audit history. CAIC-A13 remains authoritative for lifecycle review. CAIC-A9 SHALL assess and represent the resulting posture and SHALL NOT create a separate policy change-management process or replace those authorities.

## 26. Resilience Posture

AI-SPM SHALL assess whether mandatory resilience and recovery controls remain available.
Applicable areas include:
- recovery readiness;
- backup readiness;
- failover state;
- disaster recovery;
- emergency recovery dependencies.
CAIC-A26 remains authoritative for resilience and safe-degradation controls. CAIC-A36 remains authoritative for business continuity and disaster recovery. CAIC-A9 SHALL assess and identify degradation across these related domains without taking over their operational authority.

## 27. Sovereignty Posture

Where sovereignty requirements apply, AI-SPM SHALL assess applicable sovereignty controls.
The posture MAY include:
- data residency;
- derived / temporary data residency;
- backup residency;
- sovereign egress;
- key control;
- sovereign monitoring;
- vendor access;
- subprocessor transparency;
- regional operational authority;
- sovereign exit.

The sovereignty posture SHALL identify, where applicable:
- COMPLIANT
- DEGRADED
- AT_RISK
- NON_COMPLIANT
- UNKNOWN

For this section, COMPLIANT is a local result indicating that the applicable sovereignty requirements assessed for the defined scope are satisfied. It is not a CAIC-A5 Compliance State, does not establish formal compliance with the standard, and SHALL NOT be represented or consumed as a substitute for the formal Compliance State determined by CAIC-A5.

Canonical checklist. The ten sovereignty domains are defined canonically in CAIC-A33 §34.1. This section does not restate them independently; it applies them to the posture assessment of the applicable AI system.

CAIC-A9 SHALL provide visibility into sovereignty posture. The actual controls remain distributed across the applicable CAIC protocols.

## 28. Compliance Posture

AI-SPM SHALL integrate with CAIC-A5.
The posture SHALL consider:
- current Compliance State;
- open findings;
- overdue remediation;
- expired evidence;
- stale assessments;
- failed validation;
- control degradation;
- applicable exceptions.
AI-SPM SHALL NOT replace CAIC-A5 compliance determination. CAIC-A5 remains authoritative for formal compliance status.

### 28.1 Posture State ↔ Compliance State Mapping (indicative)

The following mapping is indicative for governance routing only. CAIC-A5 retains sole authority over the final Compliance State. "Consistent with" identifies a possible evidentiary relationship, not equivalence or an automatic state transition.

| A9 Posture State | Indicative A5 Compliance State |
| --- | --- |
| HEALTHY | May be consistent with COMPLIANT, subject to A5 assessment |
| DEGRADED | May be consistent with CONDITIONALLY_COMPLIANT, subject to A5 assessment |
| AT_RISK | Triggers UNDER_ASSESSMENT review |
| NON_COMPLIANT | Indicates evidence requiring A5 assessment for NON_COMPLIANT |
| UNKNOWN | Triggers UNDER_ASSESSMENT; SHALL NOT auto-map to COMPLIANT |
| NOT_APPLICABLE | No mapping |

Authority. This mapping SHALL NOT override CAIC-A5 §7 (Compliance State) or CAIC-A5 §49 (Reference-Not-Restate). Where posture evidence indicates a change in compliance posture, A9 SHALL notify A5, which determines the resulting Compliance State.

**Mapping limitation and decision authority.**

The mapping in this section SHALL be used solely to indicate potential consistency or governance-review implications between the A9 Posture State and the A5 Compliance State.

An A9 Posture State SHALL NOT, by itself, establish, assign, change, or automatically determine an A5 Compliance State. In particular, HEALTHY SHALL NOT establish COMPLIANT, and DEGRADED SHALL NOT establish CONDITIONALLY_COMPLIANT. A9 sovereignty-posture COMPLIANT under §27 is likewise a local sovereignty assessment result and SHALL NOT be treated as an A5 Compliance State.

Any indicated review or reassessment SHALL be evaluated by CAIC-A5 against the applicable requirements, Compliance Profile, assessment scope, current evidence, findings and permitted state transitions under §8.

The mapping SHALL NOT restrict or replace any Compliance State transition required by CAIC-A5, including a transition to SUSPENDED where its applicable conditions are met.

NOT_APPLICABLE as an A9 Posture State SHALL NOT determine or imply an A12 requirement-level applicability disposition.

## 29. Vulnerability Posture

Where vulnerability management is applicable, AI-SPM SHALL support visibility into:
- vulnerable components;
- severity;
- affected environments;
- remediation status;
- remediation deadlines;
- unresolved critical vulnerabilities.

### 29.1 Prioritization Model

Vulnerability prioritization SHALL use Severity, Exploitability, Exposure, and System Criticality as qualifying sub-factors evaluated against the applicable Risk Class baseline (CAIC-A7).
Risk Class itself SHALL NOT be additively combined with these sub-factors.
The applicable System Risk Class SHALL establish the minimum vulnerability assessment tier for the system and its material components. Component-specific vulnerability characteristics MAY raise the assessment above that baseline but SHALL NOT create a separate component-level System Risk Class or reduce the assessment below the applicable System Risk Class baseline. Component observations SHALL inform the associated AI System risk assessment where the association is established, consistent with CAIC-A7 and CAIC-A14 §47. Mitigating factors (including compensating controls and limited exposure) MAY reduce urgency within the applicable System Risk Class tier but SHALL NOT reduce the assessment below that baseline. Escalating factors MAY raise the assessment above that baseline.
```text
Applicable Risk Class → minimum assessment tier
Mitigating factors → may reduce urgency within that tier, but not below it
Escalating factors → may raise the assessment above the baseline
```
AI-SPM SHALL NOT rely solely on vulnerability count.
Scope. §29.1 applies specifically to vulnerability prioritization. It does not define the general prioritization model for every posture finding.

## 30. Posture Scoring

Implementations MAY use a numerical posture score.
A numerical score SHALL NOT replace normative control states.
For example:
```text
POSTURE SCORE = 92
```
does not permit:
```text
CRITICAL CONTROL FAILURE → HEALTHY
```
A critical mandatory control failure SHALL remain visible independently of aggregate scoring.

## 31. Risk-Based Prioritization

AI-SPM SHOULD prioritize findings according to:
1. criticality;
2. exploitability;
3. exposure;
4. affected autonomy;
5. affected data;
6. external effect;
7. regulatory impact;
8. sovereignty impact;
9. control criticality.

This general model applies to posture findings across security domains, including but not limited to vulnerabilities. For vulnerability findings, §29.1 supplies the vulnerability-specific sub-factors and ceiling-tier rule. Where both models apply, §29.1 determines vulnerability urgency within the Risk Class ceiling, while this section considers broader system consequence and control context. Neither model may reduce the applicable Risk Class or conceal a mandatory critical-control failure by averaging.

Finding Severity SHALL be considered as an input to prioritization, retaining its authoritative source and original scale under §32.1. Remediation status, applicable remediation deadline, overdue condition, accountable ownership and active risk disposition SHALL also be considered where relevant. These inputs SHALL inform prioritization but SHALL NOT replace the risk-based model, alter the applicable Risk Class ceiling, or override Posture State semantics in §§6–7. An overdue condition MAY increase operational priority but SHALL NOT automatically change severity or Posture State.

## 32. Posture Findings

Each material posture finding SHALL be recorded as a traceable finding with, at minimum: finding ID; affected system, component and control or requirement; applicable requirement set and authoritative source protocol(s) under §5.1; applicability basis under CAIC-A12; severity with source and original scale where defined; Risk Class; detection time and assessed period; supporting evidence; expected and observed state; identified deviation; accountable owner where assigned; remediation plan and deadlines; remediation status; risk disposition; finding validity disposition; relevant Exception Object reference; and status and disposition history.

### 32.1 Severity and Posture State

Finding Severity and Posture State are separate attributes and SHALL NOT be treated as interchangeable. Finding Severity SHALL retain its source and scale: CAIC-A4 Effective Severity where the finding originates from A4 validation; applicable CAIC-A5 severity transformation where represented as a compliance finding; CAIC-A14's own severity scale for Shadow AI findings, subject to the separate lifecycle in A14 §39; or another source-defined scale where applicable.

CAIC-A21 Event Severity SHALL remain distinct from Finding Severity and SHALL NOT automatically be copied as Finding Severity without an applicable assessment establishing that relationship.

Severity SHALL inform prioritization under §31. It SHALL NOT determine, replace or override Posture State semantics in §§6–7. A finding supported by evidence of an unmet applicable mandatory requirement SHALL result in the relevant dimension being NON_COMPLIANT under §6, irrespective of its severity.

Where the applicable source does not define severity, or relevant severity sources materially conflict, CAIC-A9 SHALL NOT invent, infer or apply a default severity scale. The finding SHALL record the missing or conflicting information as an assessment limitation, identify relevant sources where available, and reflect the limitation in prioritization. This limitation SHALL NOT, by itself, change Posture State. CAIC-A9 SHALL NOT redefine another protocol's severity scale or assignment authority.

### 32.2 Independent Lifecycle Attributes

A posture finding SHALL maintain three separate attributes: **Remediation Status** (progress of investigation, remediation, mitigation and verification); **Risk Disposition** (governance disposition of associated risk); and **Finding Validity Disposition** (whether the finding remains substantiated and applicable to the assessed scope). These attributes SHALL NOT be collapsed into one status enumeration. A finding MAY be IN_REMEDIATION while a separately documented risk acceptance remains ACTIVE.

### 32.3 Remediation Status

Remediation status SHALL use:
- **OPEN** — identified and recorded, but not yet acknowledged by its assigned owner or placed into an approved remediation process.
- **ACKNOWLEDGED** — the assigned owner has acknowledged the finding and responsibility for handling it.
- **IN_REMEDIATION** — remediation activities have started under an identified plan.
- **MITIGATED** — evidence demonstrates reduced risk or exposure, but the underlying cause or unmet requirement has not been verified as resolved.
- **RESOLVED** — sufficient evidence confirms that the underlying cause or unmet requirement has been remedied and verified under §33.

The normal progression is OPEN → ACKNOWLEDGED → IN_REMEDIATION → MITIGATED → RESOLVED. The transitions in §33.1 are the exhaustive set of permitted remediation-status transitions. A transition not expressly listed SHALL NOT be permitted. Each transition SHALL satisfy the destination status's preconditions and evidence requirements. No implied or generic skip-transition rule is permitted.

### 32.4 Risk Disposition and Exception Object

Risk acceptance SHALL remain separate from remediation status and SHALL follow applicable governance requirements. CAIC-A9 SHALL recognize risk acceptance as canonical only where documented through an applicable Exception Object conforming to CAIC-A3 §43.2 and approved by the authority required under applicable governance requirements.

CAIC-A9 SHALL record the Exception Object reference. It SHALL NOT determine who has authority to accept risk, create an alternative acceptance mechanism, or replace CAIC-A3, A5 or A12 governance requirements. An assertion unsupported by the required Exception Object SHALL NOT be represented as canonical risk acceptance.

Risk disposition SHALL reflect the authoritative Exception Object status under CAIC-A3 §§43.2–43.3 and SHALL use:
- **NONE** — no valid, currently active risk acceptance is recorded.
- **ACTIVE** — a valid Exception Object authorizes acceptance within its approved scope and validity period.
- **EXPIRED** — the referenced Exception Object has authoritatively entered EXPIRED status under A3 §43.3.
- **REVOKED** — the referenced Exception Object has authoritatively entered REVOKED status under A3 §43.3.

Only an ACTIVE Exception Object MAY be relied upon. CAIC-A9 SHALL NOT independently change, extend, renew, revoke or close an Exception Object.

Review date, review-overdue condition and Exception Object status SHALL be represented separately. An overdue review that has not resulted in an authoritative Exception Object status transition SHALL NOT cause CAIC-A9 to redefine that status. Where applicable governance requirements make a missed review grounds for expiry or revocation, the competent authority SHALL record the transition under A3 §43.3. CAIC-A9 SHALL reflect that transition. A review-overdue condition SHALL NOT silently extend validity.

A finding SHALL NOT have remediation status RESOLVED while risk disposition remains ACTIVE for the same underlying deviation. Before RESOLVED, the associated Exception Object SHALL no longer grant active authority for that deviation. The competent authority SHALL update its status under A3 §43.3; CAIC-A9 SHALL NOT do so.

Risk acceptance SHALL have a defined validity period and periodic review at intervals required by applicable governance requirements and the Exception Object. CAIC-A9 SHALL record the applicable review date and expose overdue or missing reviews. EXPIRED or REVOKED acceptance SHALL NOT close or delete the finding.

### 32.5 Finding Validity Disposition

Finding validity disposition SHALL be independent of remediation status and risk disposition and SHALL use:
- **VALID** — the finding remains substantiated and relates to an applicable requirement within scope.
- **INVALIDATED** — sufficient documented evidence establishes that the finding was erroneous, based on false-positive detection, or otherwise did not represent an actual deviation.
- **SUPERSEDED_BY_APPLICABILITY** — an authoritative CAIC-A12 Applicability Record establishes that the requirement is no longer applicable to the relevant scope.

INVALIDATED SHALL NOT be used merely because risk was accepted, risk was reduced, the finding is inconvenient to track, or evidence became stale or unavailable. SUPERSEDED_BY_APPLICABILITY SHALL NOT be treated as INVALIDATED, RESOLVED or evidence that remediation occurred.

When validity changes from VALID to INVALIDATED or SUPERSEDED_BY_APPLICABILITY, the last remediation status SHALL be retained as historical information and SHALL NOT be rewritten as RESOLVED. The validity change SHALL NOT be represented as a remediation-status transition.

When a finding becomes SUPERSEDED_BY_APPLICABILITY, CAIC-A9 SHALL retain its ID, original evidence, original applicability basis, status history and new A12 Applicability Record reference. From the effective time of the authoritative applicability determination, the finding SHALL cease to be an active finding against a currently applicable requirement for that scope; remediation tracking and the applicable remediation SLA SHALL be suspended for that scope. Previously accrued overdue information SHALL remain historical and SHALL NOT continue accruing solely because the requirement is no longer applicable. The applicability change SHALL NOT erase or retroactively invalidate a violation established for an earlier period when the requirement applied.

If A12 subsequently establishes applicability again and reassessment confirms the same deviation, the finding MAY be reinstated under its existing ID with validity VALID and remediation status OPEN. The new applicability record, evidence and transition SHALL be recorded; a new applicable remediation deadline SHALL be determined under §34. Prior history SHALL be preserved.

If subsequent evidence establishes that an INVALIDATED finding was valid, validity MAY be restored to VALID and remediation status SHALL return to OPEN for reassessment under §33.1. The reinstatement evidence and history SHALL be preserved.

### 32.6 Relationship to Applicability, Requirement Ownership and Posture State

A posture finding SHALL relate to an applicable requirement within the identified requirement set and authoritative source protocol(s) under §5.1. A finding SHALL NOT be created for a requirement authoritatively determined NOT_APPLICABLE under A12. CAIC-A9 SHALL NOT independently determine applicability.

Finding existence or any of its three lifecycle attributes SHALL NOT independently assign or override Posture State. Where a finding establishes that an applicable mandatory requirement was not satisfied, the relevant dimension SHALL be NON_COMPLIANT under §6 irrespective of severity, ACTIVE risk disposition, mitigation or administrative status.

CAIC-A9 SHALL NOT create a competing Shadow AI Finding lifecycle under A14. Lifecycle-review triggers under A13 §16 and the applicable lifecycle authority under A14 §39 remain in effect.

## 33. Remediation Tracking

AI-SPM SHALL support traceable remediation tracking for material posture findings from detection through verified resolution or another applicable governance disposition. Identification, remediation, mitigation, verification, risk acceptance, invalidation and applicability determination SHALL remain distinct. A remediation claim, risk acceptance, mitigation measure or administrative closure SHALL NOT by itself establish RESOLVED.

### 33.1 Normative Remediation Transition Table

The following table is the exhaustive set of permitted remediation-status transitions.

| Current status | Permitted next status | Preconditions and required evidence |
| --- | --- | --- |
| OPEN | ACKNOWLEDGED | Assigned owner acknowledges the finding and responsibility; acknowledgement and owner are recorded. |
| OPEN | IN_REMEDIATION | Remediation plan and responsible owner are recorded, and remediation activities demonstrably started. |
| ACKNOWLEDGED | IN_REMEDIATION | Plan, owner and applicable deadline are recorded, and remediation activities started. |
| ACKNOWLEDGED | OPEN | Assignment or acknowledgement is withdrawn or found invalid; reason and follow-up are recorded. |
| IN_REMEDIATION | MITIGATED | Evidence demonstrates reduced risk or exposure but not verified elimination of the underlying cause or unmet requirement. |
| IN_REMEDIATION | RESOLVED | Sufficient verification evidence establishes that the underlying cause or unmet requirement has been remedied. |
| IN_REMEDIATION | OPEN or ACKNOWLEDGED | Plan is abandoned, rejected or no longer applicable; reason, remaining exposure and follow-up are recorded. |
| MITIGATED | IN_REMEDIATION | Further remediation is required, mitigation proves insufficient, or remediation resumes. |
| MITIGATED | RESOLVED | Verification evidence establishes that the underlying cause or unmet requirement has been remedied. |
| MITIGATED | OPEN or ACKNOWLEDGED | Mitigation is withdrawn or no longer effective and remediation is not continuing; reason and remaining exposure are recorded. |
| RESOLVED | OPEN, ACKNOWLEDGED or IN_REMEDIATION | New evidence establishes recurrence, persistence or failure of claimed remediation; reason and evidence are recorded. |
| RESOLVED | MITIGATED | New evidence establishes partial regression while effective mitigation remains and demonstrably reduces associated risk or exposure. Evidence and renewed remediation need are recorded. |

RESOLVED SHALL require verification that the underlying cause or unmet requirement has been remedied for the relevant scope and assessed period. Risk reduction without that verification SHALL support MITIGATED, not RESOLVED. A finding SHALL NOT be RESOLVED while ACTIVE risk disposition remains for the same underlying deviation. A transition not listed in this table SHALL NOT be permitted. Previous RESOLVED status and verification evidence SHALL remain in history after reopening or regression.

### 33.2 Finding Validity Disposition Transitions

| Current validity | Permitted next validity | Preconditions and required evidence |
| --- | --- | --- |
| VALID | INVALIDATED | Evidence establishes an erroneous or false-positive finding; rationale, evidence and attributable decision are recorded. |
| VALID | SUPERSEDED_BY_APPLICABILITY | Authoritative A12 Applicability Record establishes non-applicability for the scope; record and effective time are referenced. |
| INVALIDATED | VALID | New evidence establishes the finding was valid; rationale and evidence are recorded; remediation status returns to OPEN. |
| SUPERSEDED_BY_APPLICABILITY | VALID | New authoritative A12 Applicability Record and reassessment establish applicability and substantiate the finding; remediation status returns to OPEN. |

No other validity transition SHALL be inferred. The complete validity history SHALL remain reconstructable. A change from VALID to INVALIDATED or SUPERSEDED_BY_APPLICABILITY retains the last remediation status as historical information, not as a remediation transition. Restoring VALID records OPEN as renewed handling, linked to the validity transition.

### 33.3 Evidence and Decision Traceability

For each material transition, the implementation SHALL retain, as applicable: previous and resulting status or disposition; transition timestamp and effective time; responsible person, role or process; reason; supporting evidence references; remediation plan or verification record; Exception Object reference; A12 Applicability Record reference; and applicable governance or approval record. Evidence SHALL be appropriate to the affected requirement, control and scope. An unsubstantiated assertion SHALL NOT support a status change.

### 33.4 Authority and Separation of Responsibilities

CAIC-A9 defines the information and evidence needed to represent finding lifecycle transitions; it SHALL NOT grant new approval, remediation, risk-acceptance or verification powers. Assignment, remediation approval, risk acceptance, exception approval and independent verification SHALL be performed by persons, roles or processes authorized under applicable CAIC protocols and governance requirements. Finding ownership alone SHALL NOT confer authority to accept risk or independently verify remediation. Applicable separation-of-duties requirements SHALL be followed.

### 33.5 Risk Disposition and Remediation Interaction

ACTIVE risk disposition MAY coexist with OPEN, ACKNOWLEDGED, IN_REMEDIATION or MITIGATED, but SHALL NOT establish RESOLVED. A RESOLVED finding SHALL NOT have ACTIVE risk disposition for the same underlying deviation. If its Exception Object remains ACTIVE, the implementation SHALL identify the inconsistency and SHALL NOT represent the finding as fully RESOLVED until the Exception Object no longer grants authority for that deviation.

EXPIRED or REVOKED risk disposition SHALL trigger reassessment but SHALL NOT automatically set the finding to RESOLVED or INVALIDATED. A finding with validity INVALIDATED or SUPERSEDED_BY_APPLICABILITY SHALL NOT be represented as an active remediation obligation for the affected scope. The three lifecycle attributes and their histories SHALL remain independently reconstructable.

## 34. Remediation SLA and Overdue Findings

For findings to which remediation SLAs apply, deadlines SHALL be determined according to source-defined severity and scale, Risk Class, Compliance Profile, regulatory, contractual and governance requirements. CAIC-A9 SHALL NOT introduce a universal severity scale or remediation deadline where these are defined by applicable sources.

The implementation SHALL record the applicable remediation deadline, its governing basis and authorized changes. Where applicable governance requirements establish an assignment or acknowledgement deadline, it SHALL be recorded and monitored separately. An unassigned finding past that deadline SHALL expose an overdue ownership condition, but SHALL NOT be classified as REMEDIATION_OVERDUE unless its remediation deadline has also elapsed.

A finding is overdue for remediation when its applicable remediation deadline has passed without verified resolution or another expressly authorized disposition.

REMEDIATION_OVERDUE is a CAIC-A9 posture event indicating that an applicable remediation deadline has passed without verified resolution or another expressly authorized disposition. It is an event associated with a finding, not a Finding, remediation status, risk disposition or validity disposition.

REMEDIATION_OVERDUE SHALL remain distinct from EXCEPTION_OVERDUE under §52, which concerns an expired Exception Object. These events SHALL NOT be substituted for one another.

A finding whose validity is INVALIDATED or SUPERSEDED_BY_APPLICABILITY SHALL NOT continue accruing remediation overdue time for the affected scope while that disposition remains in effect. Historical overdue information SHALL be retained. An active Exception Object SHALL affect a finding only within its approved scope and conditions and SHALL NOT silently erase an overdue remediation obligation unless applicable governance expressly provides for that treatment.

Overdue critical findings SHALL generate a posture event, which MAY be identified as REMEDIATION_OVERDUE. The implementation SHALL provide visibility into overdue findings, including severity and source, Risk Class, remediation status, owner, deadline, elapsed time, risk disposition and relevant Exception Object. Overdue findings and expired risk acceptance SHALL be reflected in posture under §§6–7. CAIC-A9 SHALL NOT independently determine enforcement actions or transfer authority from applicable protocols.

## 35. Continuous Assessment

AI-SPM SHALL not be limited to periodic assessment.
The system SHALL reassess posture when material changes occur.
Examples:
- model change;
- policy change;
- tool change;
- MCP change;
- RAG change;
- configuration change;
- identity change;
- network change;
- infrastructure change;
- dependency change;
- compliance change;
- sovereignty requirement change.
For HIGH and CRITICAL systems, continuous or near-real-time assessment SHOULD be implemented where technically feasible.

## 36. Posture Baseline

An approved baseline SHALL exist for systems where CAIC-A9 applies.

### 36.1 Baseline Composition

The Posture Baseline SHALL be derived as a versioned snapshot of the approved CAIC-A8 AI-BOM state at baseline-creation time, augmented with posture-specific approved configuration not covered by AI-BOM.
The Baseline SHALL contain, as applicable:
- approved components (from AI-BOM);
- approved versions (from AI-BOM);
- approved configuration (from AI-BOM + posture-specific);
- approved policies (from CAIC-A3);
- approved permissions;
- approved network state (posture-specific);
- approved runtime controls (posture-specific);
- approved security controls (posture-specific);
- applicable compliance requirements.
The inventory portion of the Baseline SHALL remain consistent with the approved AI-BOM snapshot. A change to approved inventory content SHALL be reconciled through CAIC-A8; an inventory mismatch SHALL be handled as a governance event under CAIC-A8 §27 (AI-BOM Drift).
Posture-specific configuration is governed by its applicable authoritative protocol and SHALL be updated through an authorized, attributable and versioned Baseline change. A change to posture-specific configuration SHALL NOT, by itself, require an AI-BOM update unless it also changes inventory content.
The Baseline SHALL be versioned.

### 36.2 Ownership

- AI-BOM snapshot: CAIC-A8 remains authoritative for inventory content.
- Posture-specific augmentation: CAIC-A9 owns.
- Baseline versioning: CAIC-A9 owns.

## 37. Baseline Integrity

The posture baseline SHALL be protected against unauthorized modification.
Changes SHALL be:
- attributable;
- versioned;
- auditable;
- authorized.
A changed baseline SHALL NOT silently redefine the expected security posture to hide a deviation.

## 38. Baseline Reconciliation

AI-SPM SHALL periodically or continuously compare:
```text
Baseline
     ↕
Configuration
     ↕
Deployment
     ↕
Runtime Observation
```
Material discrepancies SHALL generate findings.

## 39. Change Detection

AI-SPM SHALL detect security-relevant changes.
Minimum recommended change-signal classes include:
- MODEL_VERSION_CHANGE
- AI_BOM_CHANGE (approved inventory-change signal sourced from CAIC-A8; not a CAIC-A21 security-event name)
- CONFIGURATION_CHANGE
- POLICY_CHANGE
- TOOL_SCOPE_CHANGE
- MCP_CHANGE
- RAG_SOURCE_CHANGE
- IDENTITY_CHANGE
- NETWORK_POLICY_CHANGE
- ISOLATION_CHANGE
- CONTROL_DEGRADATION
- COMPLIANCE_CHANGE
- SOVEREIGNTY_POSTURE_CHANGE

## 40. Governance Triggers

AI-SPM SHALL generate governance triggers where posture changes require governance action.
Potential triggers include:
- RISK_REASSESSMENT_REQUIRED
- LIFECYCLE_REVIEW_REQUIRED
- COMPLIANCE_REASSESSMENT_REQUIRED
- AISO_REVIEW_REQUIRED
- VALIDATION_REQUIRED
- EMERGENCY_CONTROL_REQUIRED
CAIC-A13 governs lifecycle review. CAIC-A7 governs Risk Classification. CAIC-A5 governs compliance assessment, Compliance State determination and the resulting compliance consequences.

## 41. Integration with CAIC-A21

CAIC-A9 SHALL support receipt and consumption of behavioral and security events made available through CAIC-A21 where they materially affect posture.

Examples include:
- confirmed behavioral drift (`DRIFT_CONFIRMED`) and significant model-related behavioral drift (`MODEL_BEHAVIOR_DRIFT`);
- anomalous tool invocation (`ANOMALOUS_TOOL_INVOCATION`) and anomalous agent behavior (`ANOMALOUS_AGENT_BEHAVIOR`);
- detected Shadow AI (`SHADOW_AI_DETECTED`), subject to CAIC-A14 classification;
- monitoring failure (`MONITORING_FAILURE`);
- degradation or loss of a detection capability or coverage relied upon for an applicable threat or attack path identified under CAIC-A1 §5.1 (`THREAT_COVERAGE_DEGRADED`);
- AI-BOM mismatch (`BOM_UNAPPROVED_CHANGE`) and AI-BOM staleness (`AI_BOM_STALE`);
- supply-chain compromise (`SUPPLY_CHAIN_COMPROMISED`), as defined by CAIC-A31 and registered under CAIC-A21 §41.5.
The relationship SHALL be:
```text
CAIC-A21 Behavior / Threat Detection
        ↓
CAIC-A9 Posture Update
        ↓
CAIC-A5 / CAIC-A13 / CAIC-A7 / CAIC-A6 Governance Response
```

## 42. System-Level Threat Posture

CAIC-A9 SHALL consume the documented system-level threat and attack-path assessment required by CAIC-A1 §5.1 as an input to the assessment of relevant existing Posture Dimensions.

CAIC-A9 SHALL reflect, within the applicable Posture Dimensions, the security-posture implications of:

- threats and attack paths identified as relevant to the assessed AI system;
- applicable CAIC control domains and protocol requirements linked to those threats;
- the implementation and effectiveness status of applicable controls, based on evidence from their authoritative source protocols;
- identified coverage gaps, residual risks and accountable control owners;
- material changes and findings requiring reassessment.

Where the documented assessment identifies detection as applicable or necessary for a threat or attack path, CAIC-A9 SHALL reflect the relevant detection posture using authoritative CAIC-A21 signals and evidence.

CAIC-A9 SHALL NOT require a separate threat register, assessment document, threat taxonomy or external-framework mapping. The assessment MAY remain integrated into existing system architecture, security or risk-management records as permitted by CAIC-A1 §5.1.

CAIC-A9 SHALL NOT independently determine threat applicability, create or alter control requirements, transfer control ownership, or determine risk acceptance. These matters remain governed by CAIC-A12, the applicable authoritative control protocols and CAIC-A3, respectively.

CAIC-A21 remains responsible for continuous threat detection and monitoring. CAIC-A4 remains responsible for validation. CAIC-A5 remains responsible for formal compliance determination.

## 43. External Threat References

Organizations SHOULD consider relevant external threat intelligence, security guidance and threat catalogues when maintaining the system-level assessment required by CAIC-A1 §5.1.

Such sources MAY include relevant industry, sector-specific, organization-developed, or other appropriate threat-intelligence and adversarial-knowledge sources.

These references MAY inform threat identification, threat modeling, detection engineering, threat hunting, red-team validation and incident investigation.

External references SHALL NOT:

- establish or replace CAIC normative requirements;
- determine CAIC applicability or authorization;
- impose mandatory threat-to-technique or threat-to-control mappings;
- establish mandatory coverage counts or percentages;
- determine CAIC conformance or compliance status.

No specific external taxonomy, edition, version or mapping format SHALL be required by this protocol.

The organization remains responsible for assessing threats relevant to its own system architecture, selecting applicable CAIC controls and requirements based on that assessment and the applicable CAIC protocols, and maintaining evidence of control implementation and effectiveness in accordance with their authoritative requirements.

## 44. Shadow AI Posture

AI-SPM SHALL consume Shadow AI findings from CAIC-A14 and / or runtime discovery.
Shadow AI classification SHALL follow the taxonomy defined in CAIC-A14 §7 (SA-1 through SA-7).
Shadow AI SHALL affect the security posture according to:
- component capability;
- access;
- data;
- external effect;
- Risk Class.

AI-SPM SHALL reflect the current lifecycle state and disposition of each applicable Shadow AI Finding as maintained under CAIC-A14 §39.

A Finding returned from VERIFIED to ASSESSED or REMEDIATION following failed verification SHALL remain reflected as an open Finding. A Finding SHALL be treated as closed for posture purposes only when its current CAIC-A14 state is CLOSED.

CAIC-A9 SHALL consume the authoritative Finding state and SHALL NOT independently create, modify, or replace the CAIC-A14 Finding Lifecycle.

An unknown AI component SHALL NOT be automatically treated as harmless.

## 45. Monitoring Health

AI-SPM SHALL include the posture of mandatory monitoring and observability controls.
The Observability Health State defined in CAIC-A20 §37 SHALL be consumed as an input to posture assessment. Where mandatory observability is required, any state other than HEALTHY SHALL prevent the affected posture assessment and overall posture from being reported as HEALTHY. DEGRADED observability SHALL be represented as posture degradation. PARTIAL, UNAVAILABLE, or UNKNOWN observability SHALL result in UNKNOWN for an affected mandatory dimension where incomplete or unavailable telemetry prevents reliable assessment; otherwise, the posture SHALL reflect the degradation established by available evidence. The specific posture state SHALL NOT be inferred solely from the observability label where the evidence supports a more adverse state.
Where loss or degradation of mandatory monitoring meets the CAIC-A21 §39 criteria, CAIC-A21 generates MONITORING_FAILURE and performs its defined detection and response functions, as established by CAIC-A21 §39. The relationship is:
```text
CAIC-A20 Observability Health
        ↓
CAIC-A9 Posture Representation
        ↕
CAIC-A21 MONITORING_FAILURE Detection / Response
        ↓
CAIC-A26 Safe Degradation
        ↓
CAIC-A6 Kill Switch where required
```
CAIC-A9 records the resulting posture. CAIC-A20 remains authoritative for observability health; CAIC-A21 remains responsible for monitoring-health detection; execution response and enforcement remain with the applicable authoritative protocols and profile.

## 46. Posture Trends

AI-SPM SHOULD retain historical posture data sufficient to identify trends.
Trend analysis SHOULD support:
- improving posture;
- degrading posture;
- recurring findings;
- unresolved risks;
- remediation effectiveness;
- control degradation;
- repeated incidents;
- recurring configuration drift.
A single current score SHALL NOT replace historical analysis.

### 46.1 Governance Feedback Routing

Posture Trends SHALL feed into the CAIC-A5 §45 Governance Feedback Record as a supporting input, consistent with the routing already defined in §64 (Governance Feedback) of this document.
This ensures that analytical outputs of A9 have a defined governance consumer rather than remaining an autonomous analytical function.

## 47. Comparative Posture

Where multiple environments or deployments exist, AI-SPM MAY compare posture across:
- environments;
- versions;
- regions;
- tenants;
- deployments;
- risk classes;
- compliance profiles.
Comparisons SHALL respect tenant and confidentiality boundaries.
Comparative outputs SHALL be routed through the same Governance Feedback path as §46.1 where they materially affect governance.

## 48. Environment Discovery

AI-SPM SHOULD support automated discovery of relevant AI environments and components where technically feasible.
Discovery MAY consume:
- Kubernetes;
- cloud infrastructure;
- container registries;
- model registries;
- AI-BOM;
- SBOM;
- runtime telemetry;
- configuration repositories;
- MCP registries;
- network inventory.
Discovered assets SHALL be reconciled against the approved inventory.

## 49. Posture Evidence

Every material posture finding SHALL be supported by evidence where technically possible.
Evidence MAY include:
- configuration snapshots;
- deployment metadata;
- AI-BOM records;
- runtime observations;
- policy versions;
- identity state;
- vulnerability records;
- validation results;
- audit events;
- network state;
- integrity records.
Evidence SHALL be protected according to CAIC-A10 / CAIC-A25.

## 50. Evidence Freshness

Posture evidence SHALL have an identifiable observation time and SHALL be evaluated against the period and scope for which it is intended to provide assurance.

For controls where freshness matters, stale evidence SHALL NOT be treated as current evidence or used to support HEALTHY for a period it does not reliably cover. The applicable freshness requirement SHALL be determined according to:
- Risk Class;
- Compliance Profile;
- control type;
- operational environment.

Evidence that is stale, materially contradictory, incomplete or otherwise unreliable SHALL be treated as insufficient for the conclusions it cannot support. Such evidence SHALL NOT, by itself, establish NON_COMPLIANT or AT_RISK. Where no sufficient evidence establishes a more adverse state and an applicable mandatory requirement cannot be reliably assessed, the affected dimension SHALL be UNKNOWN.

A NON_COMPLIANT state SHALL require sufficient reliable evidence that an applicable mandatory requirement was not satisfied during the assessed period. Evidence need not remain current at the time of assessment if it reliably establishes the condition during that assessed period and has not been invalidated by stronger evidence. Evidence of a past violation SHALL NOT, without further assessment, be treated as proof that the violation remains present after a verified remediation or other material state change.

Where evidence sources materially conflict, the implementation SHALL assess their authority, integrity, scope, observation time and relevance to the assessed period. If the conflict cannot be resolved sufficiently to support a reliable conclusion, the affected applicable requirement SHALL be treated as UNKNOWN.

Evidence freshness is an assessment property, not a separate Posture State. This protocol does not introduce a STALE Posture State.

Sections 50.1 and 50.2 address two distinct matters. Section 50.1 establishes the operational requirements for evidence freshness and reassessment. Section 50.2 establishes the boundary between internal posture assessment and independent assessment required by other CAIC protocols.

The authority and separation-of-responsibilities requirements governing Finding lifecycle decisions remain addressed by §33.4. The interaction between risk disposition and remediation, including reassessment following an EXPIRED or REVOKED risk disposition, remains governed by §33.5. Neither subsection transfers or modifies the authority established by those provisions or by the applicable CAIC protocols.

### 50.1 Evidence Freshness Model

Evidence freshness SHALL be evaluated in relation to the applicable requirement, control, evidence type, assessed scope and assessed period. A single universal freshness interval SHALL NOT be imposed across all evidence types or controls.

The applicable freshness limit SHALL be determined by considering all applicable requirements established by the Risk Class, Compliance Profile, control type, operational environment and other binding governance requirements. Where multiple applicable freshness limits exist, the most stringent applicable limit SHALL govern. Limits SHALL NOT be averaged, combined or relaxed by applying a less stringent source. In particular, a stricter Compliance Profile requirement SHALL prevail over a less stringent Risk Class limit.

Evidence SHALL be considered current only where its observation period and scope reliably support the conclusion for the assessed period. Receipt of evidence by the assessment system SHALL NOT, by itself, make previously observed evidence current or extend its freshness period.

A change to an evidence source, control, system state or assessment context SHALL trigger reassessment where it materially affects the reliability, scope or temporal applicability of evidence supporting an existing posture conclusion. Event-based invalidation SHALL use the change-signal classes defined in §39 and the reassessment requirements in §35; it SHALL NOT create a parallel change-event taxonomy. A change to an approved Posture Baseline under §§36–38 SHALL require reassessment of the conclusions affected by that change.

Event-based invalidation SHALL be limited to evidence and conclusions materially affected by the relevant change. It SHALL NOT automatically invalidate unrelated evidence, erase historical assessment results or require the repeated execution of every assessment or test. Continuous Assessment SHALL remain risk- and impact-based.

For material evidence types, evidence records SHALL distinguish, where applicable:

- observation_time — when the relevant condition was observed or measured;
- receipt_time — when the evidence was received by the assessment system;
- assessment_time — when the assessment conclusion was produced.

Where one or more of these distinctions do not apply to a particular evidence type, the implementation MAY use the applicable timestamp or equivalent temporal metadata. The temporal applicability of evidence to an assessed period SHALL remain determinable.

The observation time SHALL determine the period in which the observed condition is evidenced. Receipt time SHALL NOT refresh or replace observation time. Assessment time SHALL identify the time of the assessment conclusion and SHALL NOT be treated as the observation time of the underlying evidence.

Evidence received after the period it concerns MAY support or revise an assessment of that historical period where its provenance, integrity, scope and observation period are sufficiently established. Such retrospective evidence SHALL NOT, by itself, refresh evidence or establish the current state for a later period.

Observability Health, as defined by CAIC-A20 §37, SHALL be considered when determining whether monitoring-derived evidence is sufficiently current and reliable. Where Observability Health is not HEALTHY and telemetry does not reliably cover the relevant period, monitoring-derived evidence SHALL NOT be treated as current for the affected assessment conclusions. The resulting posture treatment SHALL remain consistent with §§5.1, 45 and 50 and the applicable Posture State semantics.

Where the authoritative status of an Exception Object changes to EXPIRED or REVOKED under CAIC-A3 §§43.2–43.3, the corresponding A09 risk disposition SHALL be updated in accordance with §32.4. Evidence of the underlying requirement violation SHALL remain valid for the historical period it reliably establishes, unless independently invalidated. Evidence that supported the previously ACTIVE risk acceptance SHALL no longer support representing that acceptance as current. The change in risk disposition SHALL trigger the reassessment required by §33.5; it SHALL NOT erase or retroactively invalidate evidence of the underlying violation.

Stale, incomplete, materially contradictory or otherwise unreliable evidence SHALL NOT support HEALTHY for a period it does not reliably cover. Staleness of an individual evidence item SHALL NOT, by itself, require UNKNOWN where other sufficient, reliable and current evidence supports assessment of the applicable requirement. Staleness alone SHALL NOT establish NON_COMPLIANT or AT_RISK. Where the applicable mandatory requirement cannot otherwise be reliably assessed and no higher-priority state is established, the affected dimension SHALL be UNKNOWN in accordance with §6.

Evidence freshness is an assessment property, not a separate Posture State. This section does not introduce a STALE Posture State or a universal evidence time-to-live.

### 50.2 Independent Assessment Boundary

The internal posture assessment performed under CAIC-A9, including automated monitoring, SHALL NOT be represented as satisfying, and SHALL NOT be considered to satisfy, independent-assessment requirements established by CAIC-A4 §35, CAIC-A5 §47.1, or CAIC-A39 §10, where those requirements apply.

Automated execution, continuous monitoring, automated evidence collection or automated analysis SHALL NOT, by themselves, establish assessor independence. Internal posture assessment remains an A09 activity and SHALL NOT be treated as independent assessment solely because it is automated, continuous, technically separate from the assessed component or performed by a different software service.

This section is a limiting provision only. It SHALL NOT redefine, expand, narrow or replace the independence requirements, criteria, applicability conditions or decision authority established by CAIC-A4 §35, CAIC-A5 §47.1 or CAIC-A39 §10. It SHALL NOT establish a general requirement for an external assessor for every Risk Class or create an additional independent-assessment obligation beyond those applicable provisions.

Independent verification of evidence integrity under CAIC-A25 §29, independent assessment under CAIC-A4 §35 and CAIC-A5 §47.1, and independent certification under CAIC-A39 §10 are distinct concepts. They SHALL NOT be treated as interchangeable. Cryptographic or technical verifiability of evidence SHALL NOT, by itself, establish assessor independence; independent assessment SHALL NOT, by itself, replace evidence-integrity requirements; and internal posture assessment SHALL NOT constitute independent certification.

This section concerns the independence status of posture assessment. The authority and separation-of-responsibilities requirements governing Finding assignment, remediation approval, risk acceptance, exception approval and verification remain governed by §33.4 and the applicable CAIC protocols. The interaction between risk disposition and remediation, including reassessment following an EXPIRED or REVOKED risk disposition, remains governed by §33.5. Those provisions SHALL NOT be interpreted as establishing the independence status of a posture assessment; this section SHALL NOT transfer or alter any authority or separation-of-responsibilities requirement applicable to Finding lifecycle decisions.

## 51. Unknown State

Where one or more applicable mandatory requirements within a posture dimension cannot be determined reliably, and no higher-priority state is established by sufficient evidence, the implementation SHALL represent the affected dimension as:
UNKNOWN
rather than:
HEALTHY or DEGRADED.

Insufficient, unavailable, stale or materially contradictory evidence SHALL NOT, by itself, be interpreted as proof that a control has failed or that risk has materially increased. It SHALL result in UNKNOWN where it prevents reliable assessment of an applicable mandatory requirement.

Where sufficient evidence establishes that at least one applicable mandatory requirement was not satisfied during the assessed period, the affected dimension SHALL remain NON_COMPLIANT notwithstanding unknown or unavailable evidence concerning other requirements in that dimension. Where sufficient evidence establishes material risk increase or critical weakening of a mandatory control, but does not establish a requirement violation, the affected dimension SHALL be AT_RISK.

For HIGH and CRITICAL systems, an UNKNOWN state affecting a mandatory critical control SHALL require investigation and MAY require restriction or suspension. The applicable authority and enforcement protocol retain responsibility for determining and applying any restriction or suspension.

## 52. Exception Handling

Exceptions to posture requirements SHALL conform to the Exception Object schema defined in CAIC-A3 §43.2.
Protocol-specific additional fields, if any, are listed below.
Exceptions SHALL:
- be documented;
- have a defined scope;
- identify affected controls;
- identify risk;
- define compensating controls where applicable;
- have an owner;
- have an expiration date;
- be approved by the required authority.
Expired exceptions SHALL generate: EXCEPTION_OVERDUE.
A permanent exception SHALL NOT be created merely by repeatedly extending temporary exceptions without governance review.

## 53. Sovereignty Exceptions

Where sovereignty requirements apply, sovereignty exceptions SHALL be separately identifiable.
They SHALL include:
- affected sovereignty control;
- jurisdiction;
- reason;
- risk;
- compensating controls where applicable;
- approving authority;
- expiration;
- review date.
Where regional authority is mandatory, approval SHALL follow the applicable regional governance requirements.

## 54. AISO Integration

AI-SPM SHALL provide the AISO with visibility into:
- critical posture findings;
- degraded controls;
- unresolved risks;
- overdue remediation;
- configuration drift;
- inventory drift;
- compliance degradation;
- sovereignty posture;
- monitoring failure;
- recurring security events.
AISO SHALL remain governed by CAIC-A11. CAIC-A9 does not transfer organizational accountability to the AI-SPM system.

## 55. Compliance Integration

CAIC-A9 SHALL provide posture evidence to CAIC-A5.
CAIC-A5 determines formal compliance, as established by CAIC-A5 §7 and §8.
The relationship is:
```text
CAIC-A9 Security Posture
        ↓
CAIC-A5 Compliance Determination
        ↓
Compliance State
```
CAIC-A9 SHALL NOT independently issue a CAIC Compliance Statement.

## 56. Incident Integration

CAIC-A35 MAY consume AI-SPM posture information to determine:
- affected systems;
- affected components;
- exposed controls;
- dependency paths;
- current security state;
- remediation status.
An incident MAY change AI-SPM posture. Posture changes resulting from an incident SHALL remain traceable to the incident.

## 57. Emergency Integration

Where AI-SPM identifies a critical posture failure capable of causing immediate unacceptable risk, CAIC-A6 MAY be invoked.
The relationship SHALL be:
```text
Critical Posture Failure
        ↓
Risk Evaluation
        ↓
Emergency Condition?
        ↓
CAIC-A6
```
CAIC-A9 detects and represents posture degradation. CAIC-A6 performs emergency enforcement.

## 58. AI-SPM API / Machine-Readable Representation

AI-SPM SHOULD expose machine-readable posture information.
A posture object SHOULD contain:
- posture_id;
- system_id;
- environment_id;
- timestamp;
- risk_class;
- risk_classification_id;
- model_record_ids (list, where applicable);
- ai_bom_version;
- baseline_version;
- overall_state;
- dimension_states;
- critical_findings;
- open_findings;
- overdue_findings;
- compliance_state;
- sovereignty_state;
- monitoring_state;
- last_assessment;
- next_assessment.

Each machine-readable finding record SHOULD expose separate fields for finding_id; severity_value, severity_source and source_scale where defined; remediation_status; risk_disposition; finding_validity_disposition; applicable_requirement_ref; authoritative_source_protocol_refs; applicability_record_ref; exception_object_ref where applicable; remediation_deadline and assignment_deadline where applicable; review_date and review_overdue indicator where applicable; evidence references; and status and disposition history.

The implementation SHALL NOT encode remediation status, risk disposition and finding validity disposition in a single status field. REMEDIATION_OVERDUE and EXCEPTION_OVERDUE SHALL remain distinct events and SHALL NOT be represented as finding lifecycle statuses. Exception Object status and authority SHALL derive from the canonical object under CAIC-A3 §§43.2–43.3. Each machine-readable evidence record SHOULD expose the following temporal metadata, where applicable:

- observation_time;
- receipt_time;
- assessment_time.

The evidence record SHOULD also expose sufficient information to determine the assessed period and the applicable freshness basis or limit, where such information is relevant to the evidence type and assessment.

Where a material change invalidates the current relevance of evidence for an assessment conclusion, the machine-readable representation SHOULD provide a reference to the relevant change signal or reassessment record under §§35 and 39, where applicable.

These additions SHALL NOT require duplicate timestamp fields at the Posture Object level or create a separate STALE state or independent-assessment state. The exact API format is implementation-specific.

## 59. Continuous Compliance

CAIC-A9 SHALL integrate with CAIC-A5 Continuous Compliance.
Posture changes MAY produce:
- COMPLIANCE_DEGRADATION
- COMPLIANCE_REASSESSMENT_REQUIRED
The final compliance state SHALL remain under CAIC-A5.

## 60. Prohibited Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Static security assessment only | PROHIBITED where continuous assessment is mandatory |
| Posture based solely on documentation | PROHIBITED |
| Treating unknown state as healthy | PROHIBITED |
| Silent configuration drift | PROHIBITED |
| Silent AI-BOM drift | PROHIBITED |
| Ignoring unapproved components | PROHIBITED |
| Aggregate score hiding critical failure | PROHIBITED |
| Stale evidence treated as current | PROHIBITED |
| AI-SPM granting authorization | PROHIBITED |
| AI-SPM replacing CAIC-A21 | PROHIBITED |
| AI-SPM replacing CAIC-A5 | PROHIBITED |
| AI-SPM replacing CAIC-A4 validation | PROHIBITED |
| Untracked remediation | PROHIBITED |
| Permanent undocumented exception | PROHIBITED |
| Silent sovereignty degradation | PROHIBITED |
| Ignoring monitoring failure | PROHIBITED |
| Ignoring model version change | PROHIBITED |
| Ignoring security-relevant dependencies | PROHIBITED |
| Restating posture dimension ownership instead of referencing §5.1 | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Independent posture baseline diverging from AI-BOM without corresponding AI-BOM update | PROHIBITED |

## 61. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Where CAIC-A9 applies, security posture SHALL be continuously or appropriately reassessed according to the applicable profile. |
| 2 | Posture SHALL reflect the actual system state. |
| 3 | Material posture findings SHALL be evidence-based. |
| 4 | Material configuration or inventory drift SHALL NOT remain undetected without governance handling. |
| 5 | Unknown security state SHALL NOT silently become Healthy. |
| 6 | Aggregate posture scoring SHALL NOT conceal critical control failure. |
| 7 | AI-SPM SHALL assess posture but SHALL NOT independently grant execution authorization. |
| 8 | AI-SPM SHALL complement, not replace, runtime behavior monitoring. |
| 9 | AI-SPM SHALL provide evidence to CAIC-A5 but SHALL NOT replace formal compliance determination. |
| 10 | AI-SPM SHALL not replace CAIC-A4 security validation. |
| 11 | Material posture changes SHALL be capable of triggering risk, compliance or lifecycle review. |
| 12 | Material posture states and findings SHALL remain reconstructable. |
| 13 | Material findings SHALL have attributable remediation ownership. |
| 14 | Where sovereignty requirements apply, their posture SHALL be observable and auditable. |
| 15 | Monitoring failure SHALL be reflected in posture. |
| 16 | Model version changes SHALL be reflected in posture. |
| 17 | Shadow AI SHALL be reflected in posture. |
| 18 | Expired exceptions SHALL be reflected in posture. |
| 19 | Posture baseline SHALL be versioned and integrity-protected. |
| 20 | Posture findings SHALL be prioritized by risk. |
| 21 | Model Drift ≠ Model Behavior Drift. |
| 22 | Risk Class SHALL be treated as a ceiling tier in derived metrics. |
| 23 | Posture State ↔ Compliance State mapping is indicative only; CAIC-A5 remains authoritative. |

## 62. Validation Requirements

CAIC-A9 SHALL be validated through CAIC-A4.

Validation SHALL verify, where applicable:
1. AI-SPM baseline exists;
2. baseline integrity is protected;
3. AI-BOM integration works;
4. configuration drift is detected;
5. inventory drift is detected;
6. unauthorized component detection works;
7. model version changes are detected;
8. tool / MCP changes are detected;
9. RAG changes are detected;
10. identity posture is assessed;
11. policy posture is assessed;
12. runtime control posture is assessed;
13. network posture is assessed;
14. isolation posture is assessed;
15. supply-chain posture is assessed;
16. emergency-control posture is assessed;
17. Human Oversight posture is assessed where applicable;
18. sovereignty posture is assessed where applicable;
19. UNKNOWN states are not silently treated as healthy;
20. critical failures cannot be hidden by aggregate scoring;
21. remediation status is tracked;
22. overdue findings are detected;
23. CAIC-A21 events can update posture;
24. CAIC-A5 receives posture evidence;
25. CAIC-A13 receives lifecycle triggers where required;
26. Posture Dimension Ownership Table (§5.1) matches authoritative protocols;
27. Posture State ↔ Compliance State mapping (§28.1) is indicative only;
28. Vulnerability Posture prioritization model (§29.1) is ceiling-tier consistent;
29. Baseline is derived from AI-BOM (§36.1);
30. remediation status, risk disposition and finding validity disposition are represented as separate attributes;
31. only remediation transitions listed in §33.1 are permitted;
32. finding validity disposition transitions are handled according to §33.2;
33. INVALIDATED and SUPERSEDED_BY_APPLICABILITY preserve historical remediation status and evidence;
34. reinstatement of INVALIDATED or SUPERSEDED_BY_APPLICABILITY restores validity to VALID and starts renewed remediation handling with status OPEN;
35. a RESOLVED finding cannot simultaneously have risk disposition ACTIVE for the same underlying deviation;
36. risk disposition accurately reflects the authoritative Exception Object status under CAIC-A3 §43.3;
37. overdue Exception review is not silently treated as an Exception Object status transition;
38. assignment overdue is distinguishable from remediation overdue;
39. REMEDIATION_OVERDUE and EXCEPTION_OVERDUE are distinct events and are not Finding statuses;
40. machine-readable finding records expose the three independent lifecycle attributes;
41. severity source and scale are preserved, and Event Severity is not automatically substituted for Finding Severity;
42. changes in CAIC-A12 applicability are reflected in existing findings without erasing historical violations or overdue information.

43. Applicable evidence freshness limits are identified for the relevant evidence types and controls, and the most stringent applicable limit is enforced where multiple limits apply.
44. Stale, incomplete, materially contradictory or otherwise unreliable evidence is not used to support HEALTHY for a period it does not reliably cover; staleness alone does not automatically establish NON_COMPLIANT or AT_RISK or require UNKNOWN where other sufficient reliable evidence supports the assessment.
45. Event-based evidence invalidation uses the change-signal classes defined in §39 and reassessment requirements in §35, without creating a parallel event taxonomy or invalidating evidence and conclusions unaffected by the relevant change.
46. Material evidence records distinguish observation time, receipt time and assessment time where applicable, and the temporal applicability of evidence to the assessed period remains determinable.
47. Retrospectively received evidence may support an assessment of the historical period it reliably establishes but does not, by receipt alone, refresh evidence or establish the current state for a later period.
48. CAIC-A20 §37 Observability Health is considered when determining whether monitoring-derived evidence reliably covers the assessed period; monitoring-derived evidence is not treated as current where telemetry cannot reliably establish the relevant condition.
49. Where an Exception Object status changes to EXPIRED or REVOKED under CAIC-A3 §§43.2–43.3, the corresponding A09 risk disposition is updated under §32.4 and reassessment is triggered under §33.5; evidence of the underlying violation remains available for its historical period, while evidence supporting the previously ACTIVE risk acceptance is no longer treated as supporting current acceptance.
50. Internal CAIC-A9 posture assessment, including automated monitoring, is not represented or treated as satisfying independent-assessment requirements under CAIC-A4 §35, CAIC-A5 §47.1 or CAIC-A39 §10 where those requirements apply.
51. Independent verification of evidence integrity under CAIC-A25 §29, independent assessment under CAIC-A4 §35 and CAIC-A5 §47.1, and independent certification under CAIC-A39 §10 are not treated as interchangeable.
52. Finding lifecycle authority and separation of responsibilities remain consistent with §33.4, and risk-disposition/remediation interaction and reassessment remain consistent with §33.5; §50.2 does not create or transfer authority or establish a separate independent-assessment regime.

The primary validation objective SHALL be:
AI-SPM accurately represents the security posture of the actual system state.

## 63. Continuous Assessment Requirements

For L2 and above, continuous security monitoring under CAIC-A21 SHALL remain mandatory according to the applicable requirements of the standard.
CAIC-A9 SHALL consume sufficient continuous evidence to maintain a current security posture.
For L0 / L1 systems, applicability SHALL be determined by the applicable Risk Class and Compliance Profile.

## 64. Governance Feedback

Material posture changes SHALL participate in the CAIC Governance Feedback Loop.
The relationship SHALL be:
```text
Observed State
        ↓
AI-SPM
        ↓
Posture Change
        ↓
Risk / Compliance Trigger
        ↓
CAIC-A7 / CAIC-A5 / CAIC-A11 / CAIC-A13
        ↓
Governance Decision
        ↓
Control Change
        ↓
New Posture
```
This closes the governance loop.

## 65. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Architecture baseline |
| CAIC-A2 | Autonomy posture |
| CAIC-A3 | Policy posture |
| CAIC-A4 | AI-SPM validation |
| CAIC-A5 | Compliance determination; receives posture evidence and governance inputs (§28.1, §46.1, §55) |
| CAIC-A6 | Emergency response |
| CAIC-A7 | Risk reassessment; Risk Class as ceiling tier (§29.1) |
| CAIC-A8 | AI-BOM; authoritative approved inventory (§8, §36.1) |
| CAIC-A10 | Evidence and audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle governance |
| CAIC-A14 | Shadow AI classification (§7) |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime Security |
| CAIC-A17 | MCP Security |
| CAIC-A18 | Agent Execution |
| CAIC-A19 | RAG Security |
| CAIC-A20 | Runtime Observability; cross-cutting posture-integrity condition (§5.1) |
| CAIC-A21 | Runtime Behavior Monitoring (§16.1, §41, §42) |
| CAIC-A22 | Runtime Recovery |
| CAIC-A23 | Execution Model / Binding |
| CAIC-A24 | Workload Identity |
| CAIC-A25 | Evidence Integrity |
| CAIC-A26 | Resilience, sandbox and safe degradation (§21, §26) |
| CAIC-A27 | Agent Identity |
| CAIC-A28 | Policy-as-Code |
| CAIC-A29 | Multi-Tenant Security and tenant isolation (§21) |
| CAIC-A30 | Secrets / Key Management |
| CAIC-A31 | Supply Chain |
| CAIC-A32 | Model Registry |
| CAIC-A33 | Data Security |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident Response |
| CAIC-A36 | Business Continuity and Disaster Recovery (§26) |
| CAIC-A37 | Regulatory Mapping |
| CAIC-A38 | Governance Documentation, Knowledge Management and Evidence Framework |
| CAIC-A39 | Independent Certification; separate certification authority, not a mandatory downstream A9 stage (§3) |
| CAIC-A40 | Environment Isolation (§21) |
| CAIC-A41 | Network Security |

## 66. Minimum Conformance

An implementation claiming conformance with CAIC-A9 SHALL:
1. maintain an AI-SPM baseline;
2. protect baseline integrity;
3. integrate with AI-BOM;
4. detect configuration drift;
5. detect inventory drift;
6. detect unauthorized components;
7. assess model posture;
8. assess tool / MCP posture;
9. assess RAG / data posture;
10. assess runtime posture;
11. assess network posture;
12. assess isolation posture;
13. assess supply-chain posture;
14. assess emergency-control posture;
15. assess Human Oversight posture where applicable;
16. assess sovereignty posture where applicable;
17. track remediation;
18. detect overdue findings;
19. consume CAIC-A21 events;
20. provide evidence to CAIC-A5;
21. trigger governance review where required;
22. maintain Posture Dimension Ownership Table (§5.1);
23. enforce indicative-only Posture ↔ Compliance mapping (§28.1);
24. enforce Risk Class as ceiling tier in Vulnerability Posture (§29.1);
25. derive Baseline from AI-BOM snapshot (§36.1);
26. route Posture Trends through Governance Feedback (§46.1);
27. pass applicable CAIC-A4 validation scenarios.
