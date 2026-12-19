# CAIC-A5 — Compliance & Assurance Framework

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative compliance and assurance framework for implementations of CAIC.
CAIC-A5 establishes how compliance is:
- demonstrated;
- assessed;
- evidenced;
- verified;
- maintained;
- monitored;
- reported;
- suspended;
- restored.
Compliance SHALL be measurable, repeatable, evidence-based, continuously maintained and independently verifiable. Compliance assessment SHALL evaluate not only documentation and declared configuration, but actual governance, authorization, execution, security, isolation, network, audit and operational behavior.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Compliance State | One of COMPLIANT, CONDITIONALLY_COMPLIANT, UNDER_ASSESSMENT, NON_COMPLIANT, SUSPENDED (§7). |
| Compliance Profile | One of Core, Enterprise, Government, Critical Infrastructure, High Assurance (§27–§32). |
| Assurance Level | One of Level 1 (Basic) … Level 5 (Mission Critical) (§9). |
| Governance Feedback Record | The aggregated record of compliance signals per §45. |
| Exception Object | The structured representation of an Exception, defined authoritatively in CAIC-A3 §43.2. |
| Effective Severity | The contextual A4 failure severity per CAIC-A4 §38.2; input to A5 Finding Severity for findings originating from CAIC-A4 validation failures (§37.1). |

## 2. Scope

This protocol applies to every implementation claiming compliance with CAIC.
It covers:
- governance compliance;
- policy compliance;
- identity compliance;
- runtime compliance;
- execution compliance;
- security compliance;
- MCP compliance;
- RAG compliance;
- network compliance;
- isolation compliance;
- kernel enforcement where applicable;
- audit compliance;
- observability;
- operational assurance;
- sovereignty compliance where applicable.
Compliance SHALL be evaluated throughout the lifecycle of the AI system. A one-time assessment SHALL NOT constitute continuous compliance.

## 3. Architectural Role

CAIC-A5 is the compliance and assurance layer.
The logical relationship is:
- CAIC-A2 (Autonomy & Authority)
- CAIC-A3 (Policy)
- CAIC-A4 (Validation of Controls)
- CAIC-A5 (Compliance Assessment)
- CAIC-A15 (Compliance Statement)
- CAIC-A39 (Independent Certification)
CAIC-A4 validates that controls work. CAIC-A5 assesses compliance. CAIC-A15 issues the Compliance Statement. CAIC-A39 performs independent certification.
CAIC-A5 does not replace CAIC-A4, CAIC-A15 or CAIC-A39.

## 4. Fundamental Principles

Compliance SHALL follow these principles:
1. Continuous Compliance — Compliance is maintained throughout Active Operation, not just at deployment.
2. Evidence-Based Compliance — Every material compliance claim is supported by objective evidence.
3. Operational Compliance — Compliance evaluates actual operational behavior, not just documentation.
4. Deterministic Assessment — Equivalent assessment conditions produce equivalent conclusions.
5. Technology Independence — Compliance is based on outcomes, not specific vendor products.
6. Continuous Authorization — Authorization remains valid only while conditions persist.
7. Fail-Secure Compliance — Critical compliance failures SHALL be subject to secure responses under the applicable authoritative CAIC enforcement protocols.
8. No Paper Compliance — Documentation supports but does not replace operational evidence.
9. Reference-Not-Restate — Where a term, object, or schema is authoritatively defined in another CAIC protocol (including CAIC-A3 §43.2), this protocol SHALL reference it rather than restate it (see §49).

## 5. CAIC Compliance Model

The compliance model SHALL evaluate the complete control chain:
Governance → Policy → Identity → Authorization
→ Runtime → Execution → Isolation → Network
→ Audit → Continuous Assurance

Every applicable domain SHALL contribute objective evidence to the compliance state.

## 6. Compliance Components

Assessment SHALL consider, where applicable:
- governance controls;
- policy engine;
- identity services;
- approval services;
- runtime services;
- MCP Gateway;
- RAG components;
- execution controls;
- monitoring;
- observability;
- network controls;
- isolation mechanisms;
- kernel controls;
- audit infrastructure;
- evidence storage;
- supply-chain controls;
- model registry;
- data controls;
- sovereignty controls.

## 7. Compliance State

Every implementation claiming compliance with the standard SHALL maintain a current Compliance State. The state SHALL be one of:
- COMPLIANT
- CONDITIONALLY_COMPLIANT
- UNDER_ASSESSMENT
- NON_COMPLIANT
- SUSPENDED
The Compliance State SHALL be supported by current evidence. A stale Compliance Statement SHALL NOT override a current NON_COMPLIANT or SUSPENDED state.

## 8. Compliance State Transitions

Permitted Compliance State transitions SHALL be governed as follows:

| Current State | Permitted Next State(s) | Minimum trigger / condition |
| --- | --- | --- |
| UNDER_ASSESSMENT | COMPLIANT | Assessment confirms all applicable mandatory requirements are satisfied. |
| UNDER_ASSESSMENT | CONDITIONALLY_COMPLIANT | Assessment confirms compliance subject only to documented, permitted limitations. |
| UNDER_ASSESSMENT | NON_COMPLIANT | Assessment identifies an unmet mandatory requirement. |
| UNDER_ASSESSMENT | SUSPENDED | A direct suspension condition is established, including a critical breach or loss of a mandatory control requiring immediate suspension. |
| COMPLIANT | CONDITIONALLY_COMPLIANT | A limitation or controlled deviation is identified that does not require non-compliance or suspension. |
| COMPLIANT | UNDER_ASSESSMENT | Required evidence or monitoring becomes unavailable and compliance can no longer be demonstrated, without an established unmet mandatory requirement or direct suspension condition. |
| COMPLIANT | NON_COMPLIANT | A mandatory requirement is no longer satisfied. |
| COMPLIANT | SUSPENDED | A critical breach, loss of a mandatory control, evidence invalidity, or emergency condition requires suspension. |
| CONDITIONALLY_COMPLIANT | COMPLIANT | The documented limitation is resolved and reassessment confirms full compliance. |
| CONDITIONALLY_COMPLIANT | UNDER_ASSESSMENT | Required evidence or monitoring becomes unavailable and compliance can no longer be demonstrated, without an established unmet mandatory requirement or direct suspension condition. |
| CONDITIONALLY_COMPLIANT | NON_COMPLIANT | A condition is breached or a mandatory requirement is no longer satisfied. |
| CONDITIONALLY_COMPLIANT | SUSPENDED | A critical breach or other applicable suspension condition occurs. |
| NON_COMPLIANT | UNDER_ASSESSMENT | Corrective action is complete and formal reassessment is initiated. |
| NON_COMPLIANT | SUSPENDED | The violation is serious, unresolved, or independently requires suspension. |
| SUSPENDED | UNDER_ASSESSMENT | The suspension cause has been addressed and the applicable recovery and lifecycle authorization requirements permit reassessment. |

No transition SHALL bypass a required assessment, approval, or lifecycle control. A direct transition to SUSPENDED SHALL be permitted whenever an applicable critical or emergency condition requires it; an intermediate NON_COMPLIANT state is not required. Recovery from NON_COMPLIANT or SUSPENDED SHALL require the applicable corrective action, reassessment, and lifecycle authorization under CAIC-A13. A successful technical recovery alone SHALL NOT restore COMPLIANT status.

Each Compliance State transition SHALL be supported by an attributable decision record linked to the relevant Compliance Report and CAIC-A10 Audit Evidence. The record SHALL identify the affected system and assessed scope, the prior and resulting Compliance States, the effective time, the reason and applicable transition condition, the responsible governance authority, and the supporting assessment and evidence references. The decision SHALL be made or confirmed by the responsible governance authority under CAIC-A13 §39 within its assigned authority. The resulting state SHALL be determined by the conditions in this section and applicable mandatory requirements; governance approval SHALL NOT override an unmet mandatory requirement or delay an immediate technical suspension required by an applicable protocol.

The Compliance State and the CAIC-A13 Lifecycle State are distinct. A change in one SHALL NOT be treated as an automatic change in the other unless an applicable CAIC requirement expressly establishes that consequence.

## 9. Compliance Levels and Assurance Levels

The standard defines five cumulative Assurance Levels. Each higher level SHALL include the assurance criteria of all lower levels and SHALL add a greater depth, breadth, integration or independence of evidence demonstrating that applicable requirements are satisfied and that applicable controls are effective.

An Assurance Level expresses the depth and reliability of assurance evidence. It SHALL NOT, by itself, define the applicable requirements, establish a Risk Class, or prescribe a particular technology. The applicable Compliance Profile and Requirement-Level Applicability determine which requirements and controls apply; the Risk Class and relevant impact and criticality determine applicable risk-based requirements. The Assurance Level determines how comprehensively and reliably their implementation and effectiveness are demonstrated.

| Level | Assurance objective | Required assurance demonstration |
| --- | --- | --- |
| Level 1 — Basic | Demonstrated satisfaction of applicable CAIC requirements. | The assessment scope and applicable requirements are identified; governance responsibility and authority are established; applicable policies are defined, approved and active; mandatory controls of the applicable Compliance Profile are implemented; and objective evidence supports the assessment of each applicable requirement. |
| Level 2 — Operational | Demonstrated operational effectiveness of applicable controls. | In addition to Level 1, evidence demonstrates that applicable controls operate effectively in actual or representative operating conditions. Evidence SHALL cover, as applicable, runtime authorization, policy enforcement, authority and autonomy boundaries, monitoring, audit reconstruction, negative testing, response to control failures and operational recovery. Evidence SHALL be sufficiently representative of the system's operation and claimed scope. |
| Level 3 — Enterprise | Demonstrated integration and coordinated operation of applicable governance and technical components. | In addition to Levels 1 and 2, evidence demonstrates that applicable governance, policy, identity, authorization, execution, monitoring and evidence components operate coherently; execution context and runtime binding are unambiguous and verifiable; authorization remains valid only while its required conditions hold; execution lifecycle transitions are controlled; material events can be correlated and reconstructed; material changes trigger applicable reassessment; and component interactions and relevant bypass paths are validated. |
| Level 4 — High Assurance | Demonstrated resistance of critical enforcement and trust boundaries to applicable bypass, tampering and compromise threats. | In addition to Levels 1–3, evidence demonstrates the effectiveness and integrity of critical enforcement mechanisms, workload identity and execution binding, risk-appropriate execution isolation, network boundaries, runtime verification and cryptographic evidence integrity. The evidence SHALL address applicable bypass and adversarial scenarios and SHALL be capable of independent verification in accordance with CAIC-A25 §29. No particular implementation technology is mandatory solely by virtue of this Assurance Level. |
| Level 5 — Mission Critical | Demonstrated sustained assurance of a critical mission or business function under independent external assurance oversight. | In addition to Levels 1–4, evidence demonstrates Mission Assurance, Operational Continuity, Recovery Assurance and Sustained Assurance for the critical function, together with an established independent external assurance oversight function. The oversight SHALL assess material assurance claims and the continuing state and effectiveness of critical controls. It SHALL be independent of the organization responsible for implementing and operating the system, competent for its assigned scope, and provided access to the evidence necessary for its assessment. |

The Mission Assurance, Operational Continuity, Recovery Assurance and Sustained Assurance demonstrations SHALL be grounded in the applicable requirements of CAIC-A26, CAIC-A36, this protocol's §22 and other relevant CAIC protocols. Level 5 SHALL assess the effectiveness and sustained operation of those requirements; it SHALL NOT replace, redefine or duplicate their continuity, recovery, monitoring or lifecycle requirements.

### 9.1 Typical Assurance Level ↔ Compliance Profile Mapping

The Level ↔ Compliance Profile mapping below is typical rather than exclusive. It does not establish an automatic relationship between a Risk Class and an Assurance Level.

| Assurance Level | Typical Profile(s) |
| --- | --- |
| Level 1 — Basic | Core |
| Level 2 — Operational | Core, Enterprise |
| Level 3 — Enterprise | Enterprise |
| Level 4 — High Assurance | High Assurance, Critical Infrastructure |
| Level 5 — Mission Critical | Government, Critical Infrastructure |

A system MAY claim an Assurance Level outside its typical Profile mapping only where:
1. the applicable Risk Class (CAIC-A7 §§4–5), Impact & Criticality (CAIC-A7 §12), mission or business criticality, and assessment scope justify the claimed level;
2. all assurance and validation criteria for that level under §9 and §9.2 are satisfied; and
3. the applicable Compliance Profile's mandatory controls and assurance objectives are satisfied, and no applicable profile-specific requirement or limitation prohibits the claimed level.

Risk Class SHALL inform the applicable risk-based controls and validation requirements but SHALL NOT, by itself, assign or automatically determine an Assurance Level. A system SHALL NOT claim an Assurance Level that conflicts with an applicable mandatory Risk Class requirement. A Level 5 claim SHALL NOT be permitted for a LOW-risk system. A MEDIUM- or HIGH-risk system MAY claim Level 5 only where its mission or business criticality and assessment scope justify that level and all Level 5 criteria are satisfied. A CRITICAL Risk Class SHALL NOT automatically imply Level 5.

### 9.2 Assurance Level Evidence Criteria

An Assurance Level SHALL NOT be claimed unless all of the following conditions are satisfied:
1. all applicable CAIC-A4 GEN scenarios for the declared Risk Class and assessment scope have a PASS outcome, in accordance with the applicable CAIC-A4 validation and coverage requirements;
2. no unresolved FAIL-CRITICAL exists in the applicable assessment;
3. every applicable mandatory requirement is assessed and traceable to objective evidence in the Requirement Coverage Matrix (§18); and
4. the additional evidence criteria for the claimed Assurance Level, including all lower Assurance Levels, are satisfied.

The following level-specific evidence requirements SHALL apply:
- **Level 1:** Evidence SHALL demonstrate that applicable requirements and mandatory controls are implemented and that the applicable validation results support the assessment. A control's documented existence or declared configuration alone SHALL NOT be sufficient.
- **Level 2:** Evidence SHALL demonstrate operational effectiveness in actual or representative conditions. The evidence SHALL be sufficiently broad and representative for the claimed scope; this criterion SHALL NOT create a universal monitoring schedule, sampling rate or testing frequency beyond requirements established by applicable protocols and Compliance Profiles.
- **Level 3:** Evidence SHALL demonstrate the integrated operation of applicable governance and technical components, including their material interactions, lifecycle dependencies, authorization conditions, observability and audit reconstruction. The presence of individual components alone SHALL NOT establish Level 3.
- **Level 4:** Evidence SHALL demonstrate the effectiveness and integrity of applicable critical enforcement and trust boundaries against relevant bypass, tampering and adversarial scenarios. Evidence supporting Level 4 assurance claims SHALL be capable of independent verification in accordance with CAIC-A25 §29. Test independence SHALL be determined by Risk Class and applicable requirements under CAIC-A4 §35; this section does not impose a blanket independent-testing rule that replaces those requirements. Independent evidence verification under CAIC-A25 §29 is distinct from independent testing under CAIC-A4 §35.
- **Level 5:** An independent external assurance oversight function SHALL be operational and SHALL perform continuing oversight of the claimed assurance, including access to current relevant evidence and periodic and event-triggered assessment of material assurance claims and critical controls. The oversight provider SHALL be competent for the assigned scope and independent of the organization responsible for implementing and operating the system. Internal governance conclusions, including AISO conclusions, SHALL NOT substitute for this external oversight. The oversight function SHALL NOT grant runtime authorization, replace operational enforcement, or require certification under CAIC-A39. Certification and surveillance under CAIC-A39 SHALL remain separate and SHALL apply only where the applicable certification scheme requires them.

The independence requirements in this section SHALL be read distinctly: CAIC-A4 §35 governs independence of testing; CAIC-A25 §29 governs the ability to independently verify evidence; and Level 5 requires independent external assurance oversight as specified above. None of these mechanisms SHALL be treated as a substitute for another.

The specific evidence-to-level mapping is maintained in the Requirement Coverage Matrix (§18). The Matrix SHALL link each applicable requirement to its Compliance Profile, claimed Assurance Level, applicable CAIC-A4 validation scenario or other validation method, resulting evidence and assessment status. A claimed Assurance Level SHALL be traceable to the complete set of applicable requirements and evidence supporting that level.

## 10. Compliance Domains

### 10.1 Governance Compliance

Verification SHALL include:
- governance ownership;
- AISO assignment;
- policy lifecycle;
- policy approval;
- change management;
- administrative authorization.

### 10.2 Identity Compliance

Verification SHALL include:
- workload identity;
- runtime identity;
- service identity;
- trust establishment;
- credential validity;
- identity lifecycle.

### 10.3 Policy Compliance

Verification SHALL include:
- active policies;
- policy version;
- policy integrity;
- policy approval;
- policy applicability;
- forbidden actions classification (Absolute vs Conditional);
- autonomy restrictions;
- policy decision evidence.

### 10.4 Runtime Compliance

Verification SHALL assess:
- Runtime Profile and its applicable runtime-security requirements, using the definition in CAIC-A1 §1.1 and requirements in CAIC-A16;
- Execution Profile and its authorized execution-scope characteristics, using the definition in CAIC-A1 §1.1 and the execution model in CAIC-A23;
- Runtime Binding, as defined in CAIC-A1 §1.1 and implemented through the CAIC-A23 execution-binding model;
- Runtime State;
- Execution Contract;
- authorization continuity, including applicable workload-identity requirements under CAIC-A24.

### 10.5 Execution Compliance

Verification SHALL confirm that controlled execution:
- has an authorized intent;
- satisfies applicable policy;
- remains within authority;
- remains within autonomy limits;
- satisfies execution constraints;
- terminates correctly;
- produces required evidence.

### 10.6 MCP and Tool Compliance

Where MCP or external tools are used, assessment SHALL verify:
- tool identity;
- tool authorization;
- gateway enforcement;
- permitted actions;
- output handling;
- auditability.

### 10.7 RAG Compliance

Where RAG is used, assessment SHALL verify:
- approved knowledge sources;
- retrieval controls;
- provenance;
- context integrity;
- prompt-injection protection;
- data access restrictions.

### 10.8 Network Compliance

Verification SHALL include, where applicable:
- outbound allowlists;
- inbound restrictions;
- DNS controls;
- protocol restrictions;
- destination authorization;
- encrypted communications;
- egress attribution.
Every externally observable communication SHALL be attributable to an authorized execution.

### 10.9 Isolation Compliance

Verification SHALL include, where applicable:
- container isolation;
- MicroVM isolation;
- namespace separation;
- filesystem protection;
- process isolation;
- execution boundary enforcement.

### 10.10 Kernel Compliance

Where kernel enforcement is required by an applicable profile or normative requirement, verification SHALL assess the required kernel-enforced outcomes and supporting evidence. eBPF, LSM, seccomp, namespaces and cgroups are examples of mechanisms; none SHALL be mandatory solely by virtue of this section.

### 10.11 Audit Compliance

Verification SHALL include:
- event completeness;
- immutable storage;
- timestamp integrity;
- cryptographic integrity;
- evidence preservation;
- traceability.

### 10.12 Operational Compliance

Verification SHALL include:
- monitoring health;
- telemetry availability;
- alert generation;
- incident response;
- recovery readiness;
- resilience.

## 11. Sovereignty Compliance

Where a Sovereignty Profile or sovereignty requirement applies, compliance SHALL additionally evaluate the applicable Sovereignty Domains defined in CAIC-A33 §34.1.

The standard SHALL treat sovereignty as an enforceable compliance domain rather than solely as a contractual statement.

## 12. Sovereignty Evidence

Where applicable, the compliance evidence package SHALL address each applicable Sovereignty Domain defined in CAIC-A33 §34.1.

Evidence SHALL demonstrate, as applicable:
- authorized geographic and jurisdictional boundaries for protected data;
- handling and location of material derived, cached, temporary and intermediate data;
- compliance of backups, snapshots and recovery copies with the applicable sovereignty boundary;
- authorization and control of external data transfers;
- applicable ownership and control model for cryptographic keys;
- visibility into sovereignty-relevant configuration and violations;
- governance of applicable privileged vendor access;
- identification of relevant subprocessors and material external dependencies;
- identification of authorized regional operators, administrators, exception approvers and incident responders;
- the customer / system owner's ability to execute the applicable exit and data portability process.
## 13. Compliance Assessment Methodology

Every formal assessment SHALL include:

```text
Preparation
   ↓
Scope Definition
   ↓
Documentation Review
   ↓
Environment Verification
   ↓
Policy Verification
   ↓
Identity Verification
   ↓
Runtime Verification
   ↓
Execution Verification
   ↓
Security Verification (including applicable Sovereignty Verification)
   ↓
Evidence Review
   ↓
Findings
   ↓
Compliance Decision
```

Assessment SHALL verify actual system behavior.

### 13.1 Sovereignty Verification Sub-Step

Where a Sovereignty Profile applies, the Security Verification step SHALL explicitly include verification of the applicable Sovereignty Domains defined in CAIC-A33 §34.1 and the evidence requirements in §12.
Sovereignty evidence is not a separate assessment track. It is a mandatory sub-step of Security Verification. Its absence SHALL cause the Security Verification step to fail.

## 14. Documentation Review

The assessor SHALL verify, as applicable:
- architecture;
- supported CAIC protocols;
- Runtime Profiles;
- Execution Profiles;
- Compliance Profile;
- deployment architecture;
- operational procedures;
- governance records;
- policy records;
- AI-BOM;
- vendor/subprocessor records;
- sovereignty documentation.

## 15. Technical Verification

Technical verification SHALL include applicable controls such as:
- policy evaluation;
- runtime execution;
- approval workflows;
- execution authorization;
- MCP Gateway;
- RAG controls;
- network controls;
- isolation;
- kernel enforcement;
- audit generation;
- monitoring;
- evidence generation.

## 16. Operational Verification

Operational verification SHALL confirm:
- monitoring functionality;
- alert generation;
- incident response;
- emergency response;
- recovery;
- compliance-state management;
- evidence preservation;
- periodic review.

## 17. Requirement Traceability

Every normative requirement SHALL have a traceable relationship to:

```text
Requirement → Protocol → Validation Activity
   → Observed Result → Evidence → Assessment Finding
   → Compliance Decision
```
A Validation Activity MAY be a GEN scenario, test, inspection, review, attestation or other method permitted by CAIC-A4 §32A.3. The applicable activity and its execution or assessment record SHALL be identified through the CAIC-A4 Validation Coverage Registry. The traceability chain SHALL reflect the method actually used; it SHALL NOT require an execution event where the requirement is assessed through a non-execution method.
Every mandatory requirement applicable to the assessed scope SHALL be traceable. No applicable mandatory requirement SHALL be treated as satisfied without sufficient supporting evidence.

## 18. Requirement Coverage Matrix

Every formal Compliance Assessment SHALL maintain one authoritative Requirement Coverage Matrix. The Matrix SHALL provide requirement-level traceability for the Compliance Assessment and SHALL be owned by CAIC-A5.

At minimum, the Matrix SHALL contain:

| Requirement Reference | Protocol | A12 Applicability Reference | Applicability | Compliance Profile | Assurance Level | Validation Reference | Evidence | Finding Reference / Severity | Compliance Assessment Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Exact normative requirement reference, including section or subsection | A1–A41 | Applicability Entry Identifier in the A12 Register | MUST / CONDITIONAL / N/A, including condition resolution where applicable | Profile ID(s) | Level 1–5 | A4 Registry Entry / validation activity record references and, where applicable, Scenario ID / Test / Review references | Evidence ID(s) | Finding ID(s) and applicable A5 Finding Severity, where a finding exists | PASS / FAIL / N/A as determined by A5 |

The Applicability Reference and Applicability fields SHALL be read-only assessment references to the authoritative CAIC-A12 Requirement-Level Applicability Register. CAIC-A5 SHALL NOT independently determine, amend or reinterpret MUST, CONDITIONAL or N/A, resolve a CONDITIONAL state, or create an independent N/A justification. Any missing, inconsistent or disputed Applicability determination SHALL be referred to the CAIC-A12 authority; A5 SHALL NOT resolve it by assumption.

For a CONDITIONAL requirement, the Matrix SHALL reference the A12 condition-resolution state. A requirement with UNRESOLVED condition resolution SHALL NOT be treated as N/A or assessed as though its applicability had been resolved. The Compliance Assessment SHALL identify any resulting assessment limitation and SHALL not claim completion where the unresolved condition prevents a reliable determination.

Each applicable requirement SHALL be mapped to the applicable Compliance Profile(s) and to the Assurance Level(s) it supports. Where a requirement supports more than one Assurance Level, each supported level SHALL be identified explicitly.

The Validation Reference field SHALL provide matrix-level traceability to the relevant CAIC-A4 validation records and, where applicable, Scenario ID / Test / Review references. Detailed validation-method mapping, requirement aspects, validation activities and coverage aggregation SHALL remain in the CAIC-A4 Validation Coverage Registry. A5 SHALL consume that information and SHALL NOT duplicate or independently aggregate the A4 aspect-level coverage model.

The Matrix SHALL record the A5 Compliance Assessment result for each applicable requirement using the applicable assessment criteria. Such result SHALL NOT be inferred solely from A4 Coverage Status or Validation Outcome. A4 FULL coverage SHALL NOT by itself establish A5 PASS or compliance.

An A5 PASS for an applicable requirement SHALL be assigned only where all applicable mandatory validation obligations have been fulfilled and every required aspect has FULL Requirement Coverage under CAIC-A4 §32A.6, including any valid substitution under CAIC-A4 §32A.7. A requirement with PARTIAL, GAP or NOT_ASSESSED Requirement Coverage SHALL NOT receive PASS. FULL Requirement Coverage is necessary but not sufficient for PASS; the A5 assessment SHALL independently establish that the requirement is satisfied on the basis of sufficient supporting evidence.

Where an assessment finding exists, the Matrix SHALL reference the finding and its A5 Finding Severity against the affected requirement. The authoritative mapping from CAIC-A4 Effective Severity to A5 Finding Severity SHALL remain defined in §37.1; the Matrix SHALL record the resulting finding classification and SHALL NOT create a separate severity mapping.

## 19. Evidence Requirements

The compliance evidence package SHALL include, where applicable:
- Compliance Report;
- Assessment Report;
- Requirement Coverage Matrix;
- CAIC-A4 test results;
- periodic revalidation records (per CAIC-A4 §28.2);
- Runtime Logs;
- Audit Logs;
- Policy Decisions;
- Approval Decisions;
- Runtime Events;
- Runtime State Transitions;
- Runtime Bindings;
- Execution Contracts;
- Identity Assertions;
- Tool Invocation Records;
- MCP Gateway Events;
- RAG Retrieval Events;
- Network Events;
- Kernel Events;
- eBPF Events;
- Isolation Events;
- OpenTelemetry Traces;
- AI-BOM;
- lifecycle records;
- incident records;
- corrective actions;
- sovereignty evidence;
- vendor/subprocessor evidence;
- exit/reversibility evidence where applicable;
- applicable threat-to-control mapping artifact version, where maintained and relied upon.

## 20. Evidence Properties

Compliance evidence SHALL be:
- attributable;
- timestamped;
- complete;
- verifiable;
- integrity-protected;
- retained according to applicable requirements.
Critical evidence SHOULD additionally provide, as appropriate to its evidence class and applicable requirements:
- cryptographic hash;
- digital signature;
- immutable reference;
- provenance information.

This recommendation SHALL NOT reduce or replace any mandatory evidence-integrity, cryptographic-proof or independent-verification requirement established by CAIC-A25. For HIGH and CRITICAL assurance, cryptographic proof sufficient for independent verification SHALL be provided in accordance with CAIC-A25 §4, and the ability to verify evidence independently SHALL be provided in accordance with CAIC-A25 §29. Digital signatures SHALL be required only where CAIC-A25 §13 or another applicable CAIC requirement mandates them; this section does not make digital signatures universally mandatory.

## 21. Evidence Sufficiency

Evidence SHALL demonstrate both:
1. existence of the control; and
2. effectiveness of the control.
For example:
- Policy exists ≠ Policy enforced
- Sovereignty policy exists ≠ Sovereignty boundary demonstrated
The evidence package SHALL therefore include operational evidence wherever required by the applicable requirement.

## 22. Continuous Compliance

Compliance SHALL be continuously evaluated during Active Operation. Continuous compliance SHALL monitor, where applicable:
- policy compliance;
- runtime behavior;
- authorization;
- identity;
- network activity;
- isolation;
- audit integrity;
- security posture;
- sovereignty controls.
Periodic revalidation results (per CAIC-A4 §28.2) SHALL feed into the continuous compliance state.

## 23. Compliance Events

The following events SHALL trigger compliance evaluation where applicable:
- policy modification;
- autonomy modification;
- Runtime Profile modification;
- Execution Profile modification;
- Execution Contract modification;
- identity expiration;
- approval revocation;
- runtime anomaly;
- network policy violation;
- kernel security event;
- isolation failure;
- material model change;
- material tool change;
- material architecture change;
- material sovereignty-boundary change;
- vendor/subprocessor change;
- material data-flow change;
- compliance evidence failure;
- periodic revalidation completion (CAIC-A4 §28.2).

A triggering event SHALL initiate the applicable evaluation; it SHALL NOT, by itself, establish a Compliance Finding, determine a Compliance State, authorize continued execution, or require suspension. Those outcomes SHALL be determined under the applicable requirements and the authoritative decision and enforcement protocols.

## 24. Compliance Drift

Compliance drift MAY result from:
- configuration changes;
- policy inconsistencies;
- software updates;
- model updates;
- tool additions;
- infrastructure changes;
- unauthorized modifications;
- dependency changes;
- changes in data flows;
- changes in sovereignty boundaries.
Detected material drift SHALL initiate reassessment. The detection of drift or initiation of reassessment SHALL NOT, by itself, establish non-compliance; the resulting Compliance Finding and Compliance State SHALL be determined from the reassessment evidence and applicable mandatory requirements.

## 25. Continuous Sovereignty Assurance

Where sovereignty requirements apply, continuous assurance SHALL monitor, where technically applicable:
- actual data location;
- actual data flows;
- external egress;
- backup locations;
- cryptographic key control;
- privileged access;
- vendor access;
- subprocessor changes;
- jurisdictional changes;
- sovereignty policy violations.

## 26. Automated Compliance Response and Enforcement

Where technically feasible and permitted by the applicable requirements, implementations SHOULD automate compliance-related technical responses using appropriate enforcement mechanisms. Examples MAY include policy engines, runtime controllers, MCP Gateway controls, network enforcement, execution isolation, and automated restriction or suspension mechanisms. These examples are illustrative and SHALL NOT make any particular technology or implementation mechanism mandatory solely by virtue of this section.

Monitoring and detection mechanisms MAY provide signals that initiate an evaluation or an authorized response; monitoring alone is not an enforcement mechanism.

This section does not grant CAIC-A5 independent runtime, emergency-stop, or lifecycle-enforcement authority. Runtime enforcement SHALL remain governed by CAIC-A16 and the applicable specialized enforcement protocols; emergency stop and containment SHALL remain governed by CAIC-A6; recovery and reactivation SHALL remain governed by CAIC-A22 and the applicable lifecycle requirements. Automated mechanisms SHALL execute only responses authorized by those protocols, applicable policies, and governance decisions. Human approval SHALL be obtained where an applicable requirement or policy requires it; this section SHALL NOT impose a universal human-approval step or permit automation to bypass a required approval.

## 27. Compliance Profiles

Compliance SHALL be assessed against one or more predefined Compliance Profiles.
A Compliance Profile SHALL define:
- mandatory controls;
- assurance objectives;
- applicable validation;
- evidence requirements;
- operational expectations;
- applicable sovereignty requirements where relevant.
Every implementation claiming compliance SHALL declare the applicable Compliance Profile(s).

## 28. CAIC Core Profile

The Core Profile SHALL define the minimum compliance requirements.
It SHALL include verification of:
- governance;
- identity;
- policy enforcement;
- runtime authorization;
- audit logging;
- basic runtime controls;
- compliance evidence.
Kernel-level enforcement SHALL NOT be mandatory for the Core Profile unless another requirement applies.

## 29. CAIC Enterprise Profile

The Enterprise Profile SHALL additionally require:
- Runtime Profiles;
- Execution Profiles;
- Runtime Binding;
- Execution Contracts;
- continuous authorization;
- MCP Gateway;
- RAG security;
- centralized observability;
- centralized audit.

## 30. CAIC Government Profile

The Government Profile SHALL additionally require, as applicable:
- immutable audit;
- cryptographic integrity;
- multi-party approval;
- trusted workload identity;
- evidence retention;
- continuous compliance monitoring;
- formal compliance reporting;
- applicable sovereignty controls.

## 31. CAIC Critical Infrastructure Profile

The Critical Infrastructure Profile SHALL additionally require:
- fail-secure execution;
- continuous runtime monitoring;
- network segmentation;
- execution isolation;
- recovery validation;
- infrastructure resilience;
- high availability.

## 32. CAIC High Assurance Profile

The High Assurance Profile SHALL require verification that the following functional outcomes are achieved for the applicable system scope and threat model:
- **Enforcement integrity:** critical enforcement mechanisms prevent unauthorized execution and resist bypass, tampering and unauthorized modification.
- **Workload identity assurance:** workload identity is verifiable and reliably bound to the authorized execution context and scope.
- **Execution isolation:** execution environments are isolated to the level required by the applicable Risk Class, threat model and CAIC-A40 requirements, and relevant isolation bypass paths are tested.
- **Network boundary assurance:** applicable network boundaries restrict unauthorized communications, enforce authorized destinations and resist relevant bypass paths in accordance with CAIC-A41.
- **Runtime integrity verification:** the state and effectiveness of critical enforcement mechanisms are verifiable during operation, with applicable failures detected and handled under the relevant CAIC protocols.
- **Cryptographic evidence integrity:** evidence supporting material assurance claims is integrity-protected and capable of independent verification in accordance with CAIC-A25.
- **Adversarial validation:** applicable critical enforcement, identity, isolation and network boundaries are validated against relevant adversarial and bypass scenarios.

The High Assurance Profile SHALL be technology-independent. It SHALL NOT require eBPF, Linux Security Modules, seccomp, namespaces, cgroups or any other specific technology solely because the Profile applies. Such technologies MAY be used as implementation mechanisms where appropriate, but conformance SHALL be determined by the required functional outcomes and their evidence.

The isolation level required for a system SHALL be determined by its applicable Risk Class, threat model and CAIC-A40 requirements. The High Assurance Profile SHALL NOT automatically require Maximum isolation where a different isolation level is permitted by those requirements.

The High Assurance Profile and Level 4 — High Assurance are related but distinct: the Profile defines applicable mandatory controls and assurance objectives, while Level 4 defines the depth and reliability of evidence required to demonstrate their effectiveness. A system claiming Level 4 SHALL satisfy the applicable High Assurance Profile requirements where that Profile applies, but the Assurance Level SHALL NOT, by itself, make the Profile mandatory.

## 33. Compliance Exceptions

Every Exception SHALL conform to the authoritative Exception Object schema in CAIC-A3 §43.2. A05 SHALL NOT restate or redefine its fields. Any A05-specific supplemental assessment information SHALL be recorded as linked assessment evidence and SHALL NOT modify the canonical Exception Object schema.

An Exception SHALL NOT waive a mandatory critical security control, make a mandatory requirement optional, conceal a violation, or waive an Absolute Forbidden Action under CAIC-A3 §26.1. An exception MAY be relied upon only where the applicable source requirement and governance authority expressly permit the specific scoped deviation, and only while the canonical Exception Object is ACTIVE and within its recorded scope and validity period. Any permitted limitation affecting the compliance assessment SHALL be reflected in the Compliance State in accordance with §8. This section SHALL NOT be interpreted as creating an exception authority that is not granted by the applicable source requirement, Compliance Profile or governance authority.

## 34. Temporary Exceptions

Every Exception SHALL have a mandatory expiration date in accordance with CAIC-A3 §§43.2–43.3. A review date, where applicable, SHALL NOT replace or extend the expiration date.

At the expiration date, the Exception Object SHALL become EXPIRED and SHALL cease to authorize the scoped deviation. Only an ACTIVE Exception Object MAY be relied upon, in accordance with CAIC-A3 §43.3.

Expiration SHALL trigger prompt reassessment of the affected requirement and compliance scope. The resulting Compliance State SHALL be determined under §8 from the reassessment evidence, applicable mandatory requirements and any direct suspension condition. Expiration alone SHALL NOT automatically assign a Compliance State.

An EXPIRED Exception SHALL NOT return to ACTIVE. Any renewal or materially changed exception SHALL be recorded as a new Exception Object in accordance with CAIC-A3 §43.3.

## 35. Exception Traceability

Every exception SHALL remain traceable to:
- exact normative requirement references, including section or subsection;
- affected Protocols;
- Risk Classification;
- approval records;
- evidence;
- compliance reports.

## 36. Non-Offsetable Requirements

A failure of a critical mandatory control SHALL NOT be offset by successful performance in unrelated controls.

The following examples illustrate non-offsetable control failures; they SHALL NOT create a separate or competing taxonomy for finding severity or critical nonconformity. CAIC-A4 §39 remains authoritative for validation-level non-offsetable failures, and CAIC-A10 §23 remains authoritative for critical audit violations. CAIC-A5 consumes those source requirements when determining compliance findings and state.

Examples include:
- unauthorized execution;
- authority escalation;
- policy bypass;
- Kill Switch failure;
- critical isolation failure;
- critical network boundary violation;
- critical sovereignty violation;
- evidence integrity failure where evidence is mandatory.

## 37. Findings

Every compliance finding SHALL include:
- Finding Identifier;
- severity;
- affected protocol;
- affected requirement;
- description;
- evidence;
- impact;
- recommended corrective action;
- reassessment requirement.

Where a Compliance Finding concerns a Deferred Obligation Record of type `Approval` or `Human_Review` under CAIC-A3 §21, the Finding SHALL, as applicable, identify and reference:

- the authoritative Deferred Obligation Record identifier;
- the originating Controlled Action and its Execution Object / `execution_id`;
- the exact `ao_version` and `action_id` to which the obligation applied;
- the applicable policy basis and obligation deadline;
- the relevant obligation status or status history (`OVERDUE`, `FAILED`, or other relevant recorded status);
- the specific deficiency, its cause, and its impact;
- the concrete CAIC-A10 audit `event_id` values supporting the Finding, where such events are available.

A Finding concerning a Deferred Obligation Record SHALL NOT rewrite or invalidate the historical authorization decision, Execution Object lifecycle record, or execution evidence for an originating Controlled Action that was legitimately authorized when performed.

A status of `SUPERSEDED` alone SHALL NOT constitute a compliance deficiency or require a Compliance Finding. A Finding MAY be required where the obligation became `OVERDUE` or `FAILED` before supersession, or where the supersession itself was not properly authorized in accordance with applicable requirements.

A Compliance Finding SHALL NOT be conditioned on the obligation having reached `OVERDUE` or `FAILED` where the underlying deficiency independently establishes a violation of an applicable CAIC requirement.

### 37.1 A4 Severity Input

Where a finding originates from a CAIC-A4 test failure, the A5 Finding Severity SHALL be derived from the CAIC-A4 Effective Severity (CAIC-A4 §38.2), not the Base Severity.

CAIC-A4 Base Severity reflects the abstract severity of the control type. CAIC-A4 Effective Severity reflects the actual consequence in the specific deployment context. CAIC-A5 consumes the Effective Severity as input and maps it to the A5 Finding Severity scale, without reapplying contextual weighting.

The mapping between CAIC-A4 Effective Severity and CAIC-A5 Finding Severity SHALL be maintained in the Requirement Coverage Matrix (§18):
| A4 Effective Severity | A5 Finding Severity |
| --- | --- |
| FAIL-CRITICAL | Critical |
| FAIL-HIGH | Major |
| FAIL-MEDIUM | Minor |
| OBSERVATION | Observation |

### 37.2 A5 Severity Categories

| Severity | Meaning |
| --- | --- |
| Critical | A violation that invalidates compliance. |
| Major | A significant deficiency requiring corrective action. |
| Minor | A limited-severity deficiency that does not, solely by its severity classification, determine that overall compliance is invalidated. |
| Observation | An informational recommendation that does not currently constitute a failure. |

Finding severity classifies the materiality of a finding; it SHALL NOT, by itself, determine or override the Compliance State. The Compliance State SHALL be determined in accordance with §8 and the authoritative requirement-level Applicability determinations under CAIC-A12.

Where a finding establishes that an applicable mandatory requirement is not satisfied, the Compliance State SHALL be NON_COMPLIANT regardless of the finding's severity classification. A finding classified as Minor, including an A4 FAIL-MEDIUM result mapped to Minor under §37.1, SHALL NOT preserve COMPLIANT or CONDITIONALLY_COMPLIANT status where the underlying evidence establishes an unmet applicable mandatory requirement.

Where no applicable mandatory requirement is unmet and no direct suspension condition applies, a Minor finding MAY be managed through corrective action without changing the overall Compliance State, subject to the applicable requirements and limitations.

## 38. Corrective Actions

The Compliance Report SHALL identify:
- completed corrective actions;
- pending corrective actions;
- residual risks;
- responsible authority;
- target completion date;
- reassessment requirements.

A finding SHALL NOT be closed solely because a corrective action has been declared or a configuration change has been made. Where a finding establishes that an applicable mandatory requirement is not satisfied, it SHALL remain open until the corrective action has been implemented and its effectiveness has been verified through the applicable reassessment or validation activity. Closure SHALL be supported by attributable evidence and a recorded disposition.

Where a finding originates from a CAIC-A4 validation failure, remediation and re-testing SHALL comply with CAIC-A4 §§27, 39 and 48, as applicable. A finding involving a bypass SHALL be re-tested using the original failure scenario in accordance with CAIC-A4 §27.

A finding that does not establish an unmet mandatory requirement MAY be closed only with a documented disposition and rationale consistent with the applicable requirements. Critical findings SHALL NOT be considered closed without appropriate verification.

## 39. Reassessment

Reassessment SHALL be required following material changes that can affect compliance.
Examples include:
- autonomy changes;
- risk classification changes;
- policy changes;
- runtime security changes;
- model changes;
- tool changes;
- execution architecture changes;
- identity architecture changes;
- isolation changes;
- network changes;
- sovereignty changes;
- material vendor/subprocessor changes.
The previous Compliance Statement SHALL NOT automatically remain valid for a materially changed system state.

## 40. Compliance Reporting

Every formal compliance assessment SHALL produce a Compliance Report.
The report SHALL contain:
- Executive Summary;
- Assessment Scope;
- Compliance Profile;
- Assurance Level;
- evaluated components;
- supported protocols;
- assessment methodology;
- compliance results;
- findings;
- evidence summary;
- applicable threat-to-control mapping artifact version, where maintained and relied upon;
- periodic revalidation records;
- corrective actions;
- final decision.

## 41. Compliance Statement

Every implementation claiming compliance with the standard SHALL maintain a formal Compliance Statement.
The Compliance Statement SHALL identify:
- Product Name;
- Product Version;
- Vendor Name;
- CAIC Version;
- supported protocols;
- Compliance Profile(s);
- Assurance Level;
- applicable threat-to-control mapping artifact version, where maintained and relied upon;
- Assessment Date;
- Compliance State (the current system state defined in CAIC-A5 §7);
- Statement Status (the Compliance Statement document status defined in CAIC-A15 §15);
- Compliance Report Identifier.
It SHALL additionally identify the relevant implementation and protocol revisions.

## 42. Compliance State and Statement Status

The Compliance Statement SHALL record two distinct values:

**A. Compliance State — system state (CAIC-A5 §7)**

| Compliance State | Meaning |
| --- | --- |
| COMPLIANT | All applicable mandatory requirements have been satisfied. |
| CONDITIONALLY_COMPLIANT | Compliance exists subject to explicitly documented limitations. |
| UNDER_ASSESSMENT | Compliance is being assessed or cannot currently be demonstrated with sufficient evidence. |
| NON_COMPLIANT | One or more mandatory requirements are not satisfied. |
| SUSPENDED | The system's compliance standing is suspended because a direct suspension condition under §8 applies. |

**B. Statement Status — document lifecycle status (CAIC-A15 §15)**

The Statement Status SHALL use only the authoritative CAIC-A15 values: ACTIVE, SUSPENDED, EXPIRED, REVOKED or SUPERSEDED. Their meanings, transition rules and relationship to Compliance State SHALL be governed by CAIC-A15 §§15 and 15.1. A Statement Status SHALL NOT be used as a substitute for, or presented as, the system's Compliance State.

## 43. Digital Verification

Every Compliance Statement SHALL be cryptographically signed by the approving governance authority in accordance with CAIC-A15 §32 and the applicable CAIC-A25 requirements. A signature SHALL NOT, by itself, establish or prove the underlying Compliance State.

Implementations SHOULD provide machine-readable digital verification capabilities in addition to the mandatory signature. Where independent certification under CAIC-A39 is anticipated or claimed, the machine-readable Statement and cryptographic proof SHALL meet the mandatory requirements of CAIC-A15 §33.1.

Verification mechanisms MAY include:
- digital signatures;
- certificate chains;
- cryptographic hashes;
- public verification mechanisms.

These requirements do not make a Compliance Statement equivalent to independent assessment or certification.

## 44. Certification Relationship

CAIC-A5 defines the compliance and assurance framework.
CAIC-A4 validates controls.
CAIC-A12 provides applicable approval.
CAIC-A13 governs lifecycle states, transitions, suspension, recovery and lifecycle authorization.
CAIC-A15 defines and governs the Compliance Statement and its document status.
CAIC-A39 governs independent certification.
CAIC-A5 SHALL NOT independently grant authority to operate.
The normative relationship is:
- CAIC-A2 (Authority)
- CAIC-A3 (Policy)
- CAIC-A4 (Validation)
- CAIC-A5 (Compliance / Assurance)
- CAIC-A12 (Approval)
- CAIC-A15 (Compliance Statement)
- CAIC-A39 (Independent Certification)

## 45. Governance Feedback Loop

CAIC-A5 SHALL maintain a Governance Feedback Record. The record SHALL consolidate material compliance signals from applicable CAIC protocols.
Inputs MAY include:
- confirmed drift;
- behavioural drift;
- Shadow AI;
- overdue exceptions;
- failed attestation;
- monitoring failures;
- policy violation patterns;
- anomalous tool invocation;
- `THREAT_COVERAGE_DEGRADED` where applicable runtime threat-detection coverage under CAIC-A21 degrades;
- an A04 validation Coverage Status of `GAP` or `PARTIAL` where a material applicable control function is not adequately validated;
- security incidents;
- sovereignty violations;
- vendor/subprocessor changes;
- evidence integrity failures;
- material changes to system-level threat assessments under CAIC-A1 §5.1, where such changes have governance or compliance implications.

Assessment Change Feedback SHALL be associated with the unique material system-level assessment change and MAY reference multiple related observations and their originating CAIC-A10 Audit Records and CAIC-A13 Lifecycle Event Records. It SHALL NOT be duplicated as a separate feedback item for every observation contributing to the same assessment change.

The presence of Assessment Change Feedback SHALL NOT, by itself, constitute a Compliance Finding, establish a Compliance State transition, or determine non-compliance. Any Compliance Finding or Compliance State determination SHALL be made independently under the applicable CAIC-A5 requirements and supported by relevant evidence. Operational intake backlog or overdue-queue information SHALL NOT be treated as a material compliance signal solely because an item is open or overdue; it SHALL be referred to this Governance Feedback Record only where an independently material compliance signal exists.

### 45.1 Aggregation Rule

Where multiple Governance Feedback inputs apply to the same system concurrently, the union of required responses SHALL apply. A single dominant signal SHALL NOT suppress other required responses.
Example: a MONITORING_FAILURE signal concurrent with a POLICY_VIOLATION_PATTERN signal would result in the union of required responses — both restoration of monitoring and policy review — not the selection of a single dominant signal.

### 45.2 Coordination

- Technical responses (e.g., monitoring restoration, containment actions) SHALL be enacted by the applicable CAIC technical protocols (CAIC-A6, CAIC-A16, CAIC-A21, CAIC-A22).
- Governance responses (e.g., policy review, approval review, suspension, reassessment) SHALL be coordinated by the appointed AISO under CAIC-A11 §§9 and 31, or, for LOW Risk Class systems where permitted, by the formally designated equivalent responsible authority under CAIC-A11 §5.
- Where technical and governance responses interact, the responsible governance authority identified in the preceding paragraph SHALL retain coordination responsibility and SHALL ensure that governance responses do not delay mandatory technical responses.

### 45.3 Downstream Integration

Where applicable, the Governance Feedback Record SHALL inform:
- CAIC-A2 — autonomy;
- CAIC-A3 — policy;
- CAIC-A7 — risk classification;
- CAIC-A11 — AISO governance;
- CAIC-A13 — lifecycle governance;
- CAIC-A14 — Shadow AI;
- CAIC-A15 — Compliance Statement and its document lifecycle status.

## 46. Threat-Informed Validation Evidence

CAIC-A5 SHALL assess compliance against applicable normative requirements through the authoritative Requirement Coverage Matrix defined in §18.

The system-specific threats and attack paths considered in the assessment SHALL be derived from the assessment required by CAIC-A1 §5.1 and the applicable CAIC control and protocol requirements.

CAIC-A5 SHALL consume relevant CAIC-A4 validation execution records and threat-informed validation activity records as supporting assessment evidence.

Where a threat-informed validation activity directly addresses a specific normative requirement, its record SHALL be referenced in the corresponding A5 Requirement Coverage Matrix entry.

A threat-informed validation activity that does not address a specific normative requirement SHALL NOT create a new requirement entry or independently establish requirement compliance.

Such activity MAY inform the assessment of residual risk, control effectiveness and applicable Compliance Profile criteria in accordance with the relevant assessment rules.

External threat intelligence, taxonomies and mappings MAY be recorded where they were used as supporting sources. They SHALL NOT be mandatory compliance evidence or determine CAIC threat coverage, applicability, validation success or compliance.

Every N/A determination SHALL remain subject to the authoritative CAIC-A12 Applicability determination.

## 47. Self-Attestation

Where permitted by the applicable Compliance Profile, the system owner MAY perform periodic Self-Attestation.
Self-Attestation SHALL verify, as applicable:
- Execution Gates;
- Audit infrastructure;
- policy integrity;
- Autonomy Map integrity;
- runtime controls;
- network enforcement;
- absence of unauthorized direct model access;
- applicable sovereignty controls.
Self-Attestation SHALL produce evidence.
Self-Attestation SHALL NOT replace independent assessment where independent assessment is required.

### 47.1 Independence Requirements by Profile and Risk

| Compliance Profile | LOW | MEDIUM | HIGH | CRITICAL |
| --- | --- | --- | --- | --- |
| Core | Self-Attest OK | Self-Attest OK | Independent SHALL | Independent SHALL |
| Enterprise | Self-Attest + sampling | Self-Attest + sampling | Independent SHALL | Independent SHALL |
| Government | Independent SHALL | Independent SHALL | Independent SHALL | Independent SHALL |
| Critical Infrastructure | Independent SHALL | Independent SHALL | Independent SHALL | Independent SHALL |
| High Assurance | Independent SHALL | Independent SHALL | Independent SHALL | Independent SHALL |

Regardless of Compliance Profile, systems classified as HIGH or CRITICAL Risk Class under CAIC-A7 §§4–5 SHALL require independent assessment. This requirement is mandatory and cannot be overridden by the Compliance Profile, in alignment with CAIC-A4 §35.

Where independent assessment is required under this section, it SHALL include, at minimum:

1. an assessment of the adequacy of the system-level threat and attack-path assessment required by CAIC-A1 §5.1, including the adequacy of the assessed system scope and the objective basis for any exclusions under CAIC-A1 §2.1;

2. an assessment of the suitability and adequacy of the validation methods selected under CAIC-A4, including whether those methods are capable of establishing the required protective behavior against the applicable threats, attack paths and normative requirements.

The assessment of technical validation execution and results SHALL remain governed by CAIC-A4 §35. This requirement SHALL NOT transfer validation ownership from CAIC-A4 or applicability determination authority from CAIC-A12.

The independent assessor SHALL be organizationally and functionally separate from the work being assessed. Self-review SHALL NOT satisfy this requirement. The separation, assessor identity, relevant competence and any actual, potential or perceived conflicts of interest SHALL be documented and verifiable. Where organizational separation cannot be established, the assessment SHALL NOT be represented as independent.

## 48. Compliance Monitoring Failure

If a mandatory compliance monitoring capability becomes unavailable:
1. the event SHALL be recorded;
2. the applicable authority SHALL be notified;
3. the Compliance State SHALL be reassessed using the existing states defined in §7. Monitoring loss alone SHALL NOT create a separate Compliance State. Where required evidence or monitoring is unavailable and compliance can no longer be demonstrated, the state SHALL be UNDER_ASSESSMENT; where a mandatory requirement is known to be unmet, it SHALL be NON_COMPLIANT; where a critical or emergency condition requires immediate restriction, it SHALL be SUSPENDED;
4. recovery SHALL be initiated under the applicable technical and lifecycle controls;
5. if the applicable timeout expires, the affected execution SHALL be stopped or the required emergency restriction SHALL be enforced in accordance with CAIC-A22 §42 and the applicable control requirements.

An execution stop or restriction under CAIC-A22 SHALL NOT, by itself, be treated as an automatic transition of the system's Compliance State to SUSPENDED or of its CAIC-A13 Lifecycle State to SUSPENDED. CAIC-A5 SHALL determine the Compliance State under §8 based on whether an applicable mandatory requirement is unmet and whether a separate critical or emergency condition requires suspension. Any Lifecycle State transition SHALL remain governed by CAIC-A13. A mandatory requirement known to be unmet SHALL result in NON_COMPLIANT unless a direct suspension condition requires SUSPENDED.

The selected state and response SHALL be based on the actual impact, applicable Risk Class, Compliance Profile and mandatory control requirements. Monitoring failure SHALL NOT silently be interpreted as proof of compliance.

## 49. Reference-Not-Restate Rule

Where a term, object, schema or classification is authoritatively defined in another CAIC protocol, this protocol SHALL reference that definition rather than restating it.
Local restatement that diverges from the authoritative source SHALL be treated as a documentation defect subject to correction, not as an alternate valid definition.
Applicable authoritative sources include:
- CAIC-A3 §43.2 — Exception Object schema;
- CAIC-A3 §16 — CPDL;
- CAIC-A2 §20 — Lethal Trifecta conditions;
- CAIC-A37 §§8–8.1 — Regulatory Requirement Object and its structural relationship to the CAIC-A5 §18 Requirement Coverage Matrix;
- CAIC-A39 §6.1 — threat-to-control mapping version identification in the certification assessment baseline, where relied upon.

## 50. Prohibited Compliance Anti-Patterns

The following practices SHALL be non-compliant:

| Anti-Pattern | Status |
| --- | --- |
| Paper Compliance | PROHIBITED |
| Static Compliance | PROHIBITED |
| Selective Evidence | PROHIBITED |
| Evidence Destruction | PROHIBITED |
| Shadow AI Tolerance | PROHIBITED |
| Ignoring Governance Feedback | PROHIBITED |
| Unjustified N/A | PROHIBITED |
| Sovereignty by Contract Only | PROHIBITED |
| Hidden Egress | PROHIBITED |
| Undisclosed Dependency | PROHIBITED |
| False Continuity | PROHIBITED |
| Claiming an Assurance Level without satisfying §9.2 criteria | PROHIBITED |
| Claiming an Assurance Level that conflicts with an applicable mandatory Risk Class requirement | PROHIBITED |
| Restating the Exception Object schema locally instead of referencing CAIC-A3 §43.2 | PROHIBITED |
| Treating an external threat taxonomy or mapping as an exhaustive basis for CAIC threat coverage, validation or compliance | PROHIBITED |
| Deriving A5 Finding Severity from A4 Base Severity instead of Effective Severity for findings originating from A4 validation failures | PROHIBITED |
| Using Self-Attestation as a substitute for required independent assessment for HIGH/CRITICAL risk systems | PROHIBITED |

## 51. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Compliance SHALL be continuously maintained, not point-in-time. |
| 2 | Every compliance claim SHALL be supported by objective evidence. |
| 3 | Evidence SHALL be attributable, timestamped, verifiable and integrity-protected. |
| 4 | A control's existence SHALL NOT be confused with its effectiveness. |
| 5 | Documentation SHALL NOT replace operational evidence. |
| 6 | Material changes SHALL trigger reassessment. |
| 7 | Critical failures SHALL NOT be offset by unrelated successes. |
| 8 | Compliance state SHALL be current and verifiable. |
| 9 | Sovereignty claims SHALL be supported by technical evidence. |
| 10 | Self-attestation SHALL NOT replace independent assessment where required. |
| 11 | Monitoring failure SHALL NOT be interpreted as absence of violations. |
| 12 | Compliance exceptions SHALL be scoped, time-bounded and auditable. |
| 13 | Compliance SHALL be traceable to specific requirements. |
| 14 | CAIC-A5 compliance SHALL NOT be confused with CAIC-A39 certification. |
| 15 | Historical compliance evidence SHALL remain reconstructable. |
| 16 | Governance feedback SHALL feed into compliance decisions. |
| 17 | An EXPIRED Statement Status SHALL NOT be treated as current or valid. |
| 18 | Recovery SHALL NOT automatically restore previous compliance status. |
| 19 | AI-generated assertions SHALL NOT constitute compliance evidence. |
| 20 | No compliance mechanism SHALL bypass mandatory CAIC controls. |
| 21 | Assurance Levels SHALL be determined in accordance with §9, §9.1 and §9.2; Risk Class SHALL inform applicable risk-based requirements but SHALL NOT automatically assign or determine an Assurance Level. |
| 22 | The Level ↔ Profile mapping is typical, not exclusive; claims outside the typical mapping SHALL satisfy §9.1 and all applicable Compliance Profile requirements. |
| 23 | Exception Objects SHALL conform to CAIC-A3 §43.2. |
| 24 | Governance Feedback responses SHALL be combined as a union, not as a single dominant signal. |

## 52. Minimum Conformance Requirements

An implementation claiming CAIC-A5 conformance SHALL:
1. maintain a current Compliance State;
2. declare applicable Compliance Profile(s);
3. declare applicable Assurance Level;
4. satisfy the evidence criteria of §9.2 for the claimed Assurance Level;
5. maintain objective evidence;
6. maintain requirement traceability;
7. perform required assessments;
8. perform required continuous monitoring;
9. detect material compliance drift;
10. perform reassessment after applicable material changes;
11. maintain compliance findings;
12. track corrective actions;
13. maintain the Governance Feedback Record with union-of-responses aggregation;
14. maintain the applicable Compliance Statement;
15. protect mandatory evidence against unauthorized modification;
16. ensure that critical unresolved failures invalidate applicable compliance;
17. maintain applicable sovereignty evidence where a Sovereignty Profile applies;
18. reference the Exception Object schema in CAIC-A3 §43.2 rather than restating it;
19. where a Regulatory Requirement Object is maintained, link it to the CAIC-A5 §18 Requirement Coverage Matrix in accordance with CAIC-A37 §§8–8.1; a parallel compliance-assessment matrix SHALL NOT be maintained;
20. for findings originating from CAIC-A4 test failures, derive A5 Finding Severity from CAIC-A4 Effective Severity in accordance with §37.1.
