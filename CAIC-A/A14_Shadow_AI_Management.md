# CAIC-A14 — Shadow AI Management

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory model for detection, identification, assessment, management, and elimination of Shadow AI.
CAIC-A14 ensures: detection of AI systems and AI components outside the approved governance scope; detection of unregistered AI assets; detection of unauthorized AI endpoints; detection of unauthorized models; detection of unauthorized agents; detection of MCP servers and tools outside governance; detection of AI systems operating outside the established CAIC control boundary; classification of Shadow AI; registration of Shadow AI findings; risk-based response; containment; remediation; transition of legitimate systems under CAIC governance; controlled withdrawal of unauthorized systems from operation; linkage of Shadow AI with AI-BOM, lifecycle, risk, audit, and incident processes.
Technical continuous detection is performed primarily by CAIC-A21. Runtime enforcement is performed by the corresponding runtime protocols, including CAIC-A16 / CAIC-A17 / CAIC-A18.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Shadow AI | AI asset/model/service/tool meeting any SA-1…SA-7 category (§7). |
| SA-1…SA-7 | Shadow AI classification taxonomy (§7). |
| Finding Lifecycle | The canonical lifecycle defined in §39. |
| Response States | The summary states defined in §17; not canonical. |

## 2. Scope

CAIC-A14 applies to: AI systems; AI models; AI agents; autonomous agents; multi-agent systems; MCP servers; MCP tools; RAG systems; vector stores; AI APIs; AI endpoints; AI-enabled applications; AI workloads; local AI runtimes; embedded AI components; AI-enabled plugins; AI-enabled browser extensions; unregistered AI infrastructure; all deployment models.
Local or on-premise placement does not exempt the system from CAIC-A14.

## 3. Architectural Role

```text
CAIC-A8 (AI-BOM — Authoritative Inventory)
   ↓
CAIC-A21 (Runtime Detection)
   ↓
CAIC-A14 (Shadow AI Management)
   ↓
CAIC-A7 (Risk Classification)
   ↓
CAIC-A13 (Lifecycle Governance)
   ↓
CAIC-A35 (Incident Response)
```
CAIC-A14 governs unauthorized AI assets. CAIC-A8 provides the approved inventory baseline. CAIC-A21 detects unauthorized assets. CAIC-A7 assesses risk. CAIC-A13 governs lifecycle decisions. CAIC-A35 handles incidents.
CAIC-A14 does not replace CAIC-A8, CAIC-A21, CAIC-A7, CAIC-A13, or CAIC-A35.

## 4. Fundamental Principles

The following principles SHALL apply:
1. No Operation Without Governance.
2. Discovery Required.
3. Detection Independence.
4. Risk-Based Response.
5. Containment.
6. Govern Path.
7. Disallow Path.
8. No Automatic Authorization.
9. Sovereignty Awareness.
10. Auditability.
11. No Tolerance.
12. Governance Feedback.
13. Reference-Not-Restate — where a term, checklist, or schema is authoritatively defined in another CAIC protocol (CAIC-A7 §5, CAIC-A30 §34, CAIC-A33 §34.1), this protocol references that definition rather than restating it.

## 5. Definition of Shadow AI

Shadow AI is an AI system, AI component, or AI-enabled capability that: is used or available within the organizational scope; performs or is capable of performing AI-related processing; lacks the required governance status; or is outside the established CAIC control boundary.
Shadow AI may exist regardless of whether the system: was acquired officially by the organization; was created by an employee; is provided by a SaaS provider; is deployed on-premise; runs in private cloud; runs locally; runs offline; is open-source; is used by a human or another AI agent.

## 6. Shadow AI Assets

Shadow AI may include: AI models; model endpoints; AI APIs; AI agents; autonomous agents; MCP servers; MCP tools; RAG systems; vector stores; AI-enabled applications; orchestration systems; external AI services; AI workloads; local AI runtimes; embedded AI components; AI-enabled plugins; AI-enabled browser extensions; unregistered AI infrastructure.

## 7. Shadow AI Classification

| Category | Description |
| --- | --- |
| SA-1 Unregistered | Object lacks a record in an authoritative registry where registration is required by the applicable CAIC protocol or binding legal or regulatory requirement |
| SA-2 Unauthorized | Object is known but not permitted |
| SA-3 Out-of-Boundary | Object is outside the CAIC control boundary |
| SA-4 Unknown | Object is detected but identity/status is unknown |
| SA-5 Policy-Violating | Usage violates policy |
| SA-6 High-Risk Shadow AI | Shadow AI creates high/critical risk |
| SA-7 Sovereignty-Boundary Violation | Established sovereignty boundary is violated |
One object may simultaneously have multiple categories.

Absence from a registry where no registration requirement applies SHALL NOT, by itself, establish SA-1. Where the applicable registration requirement, authoritative registry, or registration status cannot be reliably established, the object SHALL be assessed under SA-4 Unknown until resolved.

## 8. Shadow AI and AI-BOM

CAIC-A8 is the authoritative inventory for CAIC AI-BOM.

Each detected AI asset SHALL be reconciled against both:
- the actual inventory; and
- the approved inventory baseline maintained under CAIC-A8.

A detected asset not yet represented in the actual inventory SHALL be recorded as a discovered component in accordance with CAIC-A8 §6.

A discrepancy between the actual inventory and the approved inventory baseline SHALL be recorded as AI-BOM drift and assessed for applicable Shadow AI categories under §7.

Absence from the approved inventory baseline SHALL be treated as an indicator requiring assessment. It SHALL NOT, by itself, conclusively establish that the component is unregistered or unauthorized.

Likewise, presence in the actual AI-BOM SHALL NOT, by itself, establish approval, authorization, or compliance with the applicable CAIC control boundary.

Registration, approval, authorization, trust, and policy status SHALL be verified against their applicable authoritative records.

Where the assessment identifies one or more Shadow AI categories under §7, a corresponding Shadow AI finding SHALL be created.

AI-BOM does not turn Shadow AI into an approved system. Registration is only the beginning of the governance process.

## 9. Shadow AI and Model Registry

The Model Registry is governed by CAIC-A32. If a model is detected absent from the required Model Registry record, lacking the required Model Status, lacking required approval, or used with unauthorized capabilities, it MAY be classified under one or more applicable Shadow AI categories in §7.
CAIC-A14 does not replace CAIC-A32, CAIC-A12, or CAIC-A31. CAIC-A32 governs Model Registry records and Model Status; CAIC-A12 governs applicable approval decisions; CAIC-A31 §5 governs supply-chain Trust State. These are distinct governance dimensions and SHALL NOT be treated as interchangeable. CAIC-A14 defines Shadow AI classification and governance status.

## 10. Shadow AI Detection

CAIC-A21 SHOULD provide continuous detection of applicable Shadow AI indicators. Detection sources MAY include: network telemetry; DNS; API gateway telemetry; process inspection; workload inventory; container inventory; endpoint telemetry; identity telemetry; authentication logs; proxy logs; cloud inventory; package / dependency analysis; AI-BOM reconciliation; Model Registry reconciliation; MCP inventory; agent inventory; RAG inventory; application discovery; user-reported discovery; audit analysis.
The standard does not require a single detection technology.

## 11. Detection Independence

Shadow AI detection SHALL NOT depend solely on self-reporting by the user or system owner.

The organization SHALL apply independent technical or operational discovery mechanisms according to the applicable Risk Class and documented risk assessment.

For HIGH and CRITICAL systems, the organization SHALL implement at least one independent discovery mechanism capable of detecting Shadow AI within the assessed system scope. Such mechanism SHALL NOT rely exclusively on information, telemetry, inventory, or status declarations generated or supplied by the system being monitored.

For LOW and MEDIUM systems, the need, scope, and depth of additional independent discovery mechanisms SHALL be determined according to the applicable risk assessment and requirement-level Applicability determination under CAIC-A12 §7.

The absence of an additional independent discovery mechanism for a LOW or MEDIUM system SHALL be supported by an objective, documented basis in the CAIC-A12 Applicability Record.

The standard does not prescribe a specific detection technology or organizational monitoring infrastructure.

## 12. Shadow AI Detection Event

Upon detection of Shadow AI, an event SHALL be created: SHADOW_AI_DETECTED.
Minimum content: event_id, timestamp, asset_id, asset_type, detection_source, confidence, system_owner, environment, control_boundary, observed_activity, severity, evidence_reference, inventory_reference, recommended_action. The `risk_class` field SHALL be included when the detected AI asset is itself an AI System or when its association with an AI System and that system's applicable System Risk Class have been established. Where no such association or class has been established, the field SHALL be omitted until established. Omission SHALL NOT be interpreted as LOW, UNKNOWN, or any separate Risk Class.

The `risk_class` field, where present, SHALL represent the applicable System Risk Class determined under CAIC-A7 for the AI System itself or the AI System with which the detected component is associated. A component SHALL NOT receive a separate System Risk Class.

The `severity` field in the SHADOW_AI_DETECTED event SHALL represent Event Severity under CAIC-A21 §42. It SHALL NOT be interpreted as the Finding Severity of the associated Shadow AI Finding or as Incident Severity under CAIC-A35 §10.

Each Shadow AI Finding SHALL maintain a separate Finding Severity assigned and reviewed under §39.

A Detection Event and a Shadow AI Finding are distinct records. Each Detection Event SHALL have a unique event_id. Each Shadow AI Finding SHALL have a unique finding_id. The event_id identifies an individual observation; the finding_id identifies the managed governance finding to which one or more related Detection Events are linked. Each Finding SHALL reference its associated event_id value(s), asset_id, and current lifecycle state. A recurrence SHALL create a new Finding with its own finding_id and a parent_finding_id referencing the earlier closed Finding; it SHALL NOT reuse the earlier finding_id. The same asset identity used to correlate events SHALL be established from reliable asset identifiers and supporting evidence, not inferred from event_id alone.

## 13. Audit

Each confirmed SHADOW_AI_DETECTED SHALL be registered in CAIC-A10. The audit record SHALL allow establishment of: when the object was detected; by what mechanism; where it was detected; which asset was detected; what observed behavior was; who the owner is; what governance status existed; what decision was made; what actions were performed.

## 14. Governance Authority and Notification

Upon confirmed Shadow AI, the applicable governance authority SHALL be notified according to the associated AI System's System Risk Class under CAIC-A7 and the current Finding Severity assigned under §39.

The governance authority for a Shadow AI Finding associated with an AI System SHALL be determined by that system's applicable System Risk Class under CAIC-A7 and the appointment requirements of CAIC-A11 §5.

For a LOW System Risk Class, the governance role MAY be fulfilled by the appointed AISO or a formally designated equivalent responsible authority, where permitted by CAIC-A11 §5.

For a System Risk Class of MEDIUM, HIGH, or CRITICAL, the appointed AISO SHALL hold the governance decision authority. An equivalent responsible authority, deputy, or temporary delegate SHALL NOT substitute for the required AISO appointment.

Finding Severity SHALL determine the urgency of notification and response under this Protocol, but SHALL NOT determine AISO appointment eligibility or independently change the governance authority established by the System Risk Class.

Where the detected object is a component and its association with an AI System has not yet been established, no component-level System Risk Class or governance authority SHALL be inferred. The accountable person or function assigned under §39 SHALL coordinate the Finding and the effort to establish the association within the organization's governance scope; that assignment SHALL NOT confer governance decision authority or substitute for an AISO appointment.

For a System Risk Class of HIGH or CRITICAL, or a Finding Severity of HIGH or CRITICAL, notification to the applicable governance authority SHALL be immediate. Where the governance authority cannot yet be identified because the system association is unresolved, the accountable person or function SHALL immediately escalate the unresolved association through the organization's governance process for identification of the applicable authority. This coordination SHALL NOT be treated as a governance decision.

For other cases, notification SHALL occur within the timeframe established by the applicable governance procedure and SHALL NOT be omitted.

The designated governance authority is responsible for the governance decision but is not required to personally perform technical detection or containment. Technical containment SHALL NOT be delayed while awaiting governance notification or decision.

## 15. Risk Assessment

Each confirmed Shadow AI SHALL receive a risk assessment.
At minimum, the following are evaluated: data sensitivity; access privileges; autonomy; execution capability; network connectivity; external communication; model capabilities; tool access; MCP access; RAG / data access; user population; business criticality; potential impact; sovereignty implications; supply-chain exposure.
Risk classification is performed according to CAIC-A7 at the AI System level. Where the detected object is itself an AI System, CAIC-A7 applies to that system. Where the detected object is a component of an established AI System, the component's evidence and characteristics SHALL inform the risk assessment of the associated AI System. A component SHALL NOT receive a separate System Risk Class. Where no system association has been established, no component-level or provisional System Risk Class SHALL be created; the association SHALL be investigated and Finding Severity SHALL remain an independent basis for response under §§16 and 39.

## 16. Immediate Risk Controls

The CAIC-A7 §5 MAX() formula SHALL be applied at the AI System level across the six standard risk factors. The assessment SHALL use the best-available information about the AI System, including relevant evidence from its discovered components and execution scopes. A component SHALL NOT receive a separate System Risk Class.

Where insufficient information exists to assess an applicable factor of the AI System, CAIC-A7 §5.1 SHALL apply. The factor SHALL NOT be excluded from the computation. An UNKNOWN factor may arise from initial discovery conditions, including where tool access is known to exist but its scope has not yet been established. An unresolved association between a detected component and an AI System SHALL NOT itself create a component-level UNKNOWN or provisional System Risk Class.

An Immediate Containment Trigger exists where either or both of the following apply:
- the applicable System Risk Class of the AI System is HIGH or CRITICAL; or
- the current Finding Severity assigned under §39 is HIGH or CRITICAL.

Either condition independently triggers immediate containment. Where the system association or System Risk Class has not been established, HIGH or CRITICAL Finding Severity remains an independent basis for immediate containment.

Upon an Immediate Containment Trigger, the organization SHALL immediately initiate containment. The specific technical restrictions SHALL be selected according to the risk, affected asset, available enforcement mechanisms, control boundary, and potential impact. Applicable controls MAY include: block access; isolate workload; revoke credentials; disable endpoint; disable tool access; block network path; restrict data access; suspend execution. Flexibility in control selection SHALL NOT permit delay in initiating containment.

The organization SHALL distinguish and record, as separate facts, containment initiation, actual application of the selected restriction, and confirmation that the restriction is effective. A command, request, acknowledgement, or self-report by the restricted component SHALL NOT by itself establish that the restriction was applied or confirmed. The evidence and attribution requirements for entry into CONTAINED are defined in §39.

CAIC-A16 SHALL be used for containment only where the affected execution is within the CAIC-controlled runtime or execution boundary to which A16 applies. Where it does not apply, the organization SHALL use available controls appropriate to the affected boundary, which MAY include isolation under CAIC-A40, network restrictions under CAIC-A41, credential revocation under CAIC-A30, or emergency controls under CAIC-A6, as applicable. This Protocol SHALL NOT imply that CAIC-A16 is available or authoritative for assets outside its controlled boundary.

Failed or unconfirmed containment attempts, preservation of the prior Finding lifecycle state, escalation where HIGH or CRITICAL containment cannot be confirmed, and the conditions for release from CONTAINED SHALL be governed by the canonical Finding Lifecycle in §39. Containment initiation and release SHALL remain distinct from the resolution deadlines under §21.

Emergency actions SHALL NOT be delayed by waiting for full governance review. CAIC-A6 and CAIC-A35 apply where their respective emergency or incident criteria are met.

## 17. Response States (Summary)

This section provides a summary of Shadow AI response states. The authoritative Finding Lifecycle with full branching is defined in §39.
Mapping between the summary states below and the canonical lifecycle in §39:
| §17 Summary State | §39 Canonical State(s) |
| --- | --- |
| DETECTED | DETECTED |
| UNDER_ASSESSMENT | TRIAGED + ASSESSED |
| CONTAINED | CONTAINED (protective state; assessment resumes after containment) |
| GOVERNED (summary outcome) | GOVERNED → VERIFIED → CLOSED |
| DISALLOWED | DISALLOWED → REMEDIATION → DECOMMISSIONING → VERIFIED → CLOSED |
| REMEDIATION | REMEDIATION (for removal of a DISALLOWED asset) |
| DECOMMISSIONING | DECOMMISSIONING (a required removal stage on the DISALLOWED path) |
| CLOSED | CLOSED |
Where a state reference in this protocol or in another CAIC protocol is ambiguous, §39 SHALL be treated as authoritative.

## 18. Shadow AI Response Decision

Following assessment, each confirmed Shadow AI Finding SHALL receive exactly one final governance disposition:

| Final disposition | Description |
| --- | --- |
| GOVERN | The asset is legitimate and may be transitioned into the applicable CAIC governance state, subject to completion and verification of the requirements in this section and §19. |
| DISALLOW | The asset is not permitted to operate within the applicable organizational scope and SHALL follow the removal path in §20 and §39. |

CONTAINED is a protective lifecycle state, not a final governance disposition. It MAY be entered from TRIAGED or ASSESSED only where an Immediate Containment Trigger under §16 exists and the required restriction has been applied and independently confirmed in accordance with §39. Containment SHALL NOT replace or predetermine the subsequent GOVERN or DISALLOW decision.

Where an Immediate Containment Trigger under §16 exists, containment SHALL be initiated immediately. The initiation or continuation of containment SHALL NOT be delayed pending governance notification, approval, incident triage, or completion of the assessment.

Containment SHALL NOT suspend, reset, or extend the resolution deadline established under §21. Where a Finding remains CONTAINED without a final governance disposition by the applicable §21 deadline, the matter SHALL be escalated to the appointed AISO or, where the applicable System Risk Class is LOW and such designation is permitted by CAIC-A11 §5, the formally designated equivalent responsible authority. Such escalation SHALL NOT authorize continued operation, waive a required control, or replace the required governance disposition.

Where DISALLOW is selected, DECOMMISSIONING SHALL be completed as a mandatory stage of the DISALLOW lifecycle path under §39. It SHALL NOT be treated as an independent alternative to DISALLOW.

Referral to CAIC-A35 for independent incident triage under §7, and invocation of CAIC-A6 where emergency criteria are met, are parallel processes. Neither referral nor escalation constitutes the final A14 governance disposition, and neither SHALL delay required containment or remediation.

**Incident Referral and Authority Boundary**

Where evidence associated with a Shadow AI Finding contains indicators that reasonably suggest that one or more incident criteria under CAIC-A35 §5 may be met, CAIC-A14 SHALL refer the observation to CAIC-A35 for independent incident triage under §7.

The referral SHALL NOT require a prior definitive determination that an incident exists. The referral SHALL NOT itself establish that an incident has occurred.

The referral SHALL preserve and provide, at minimum:

1. the originating `event_id` value(s);
2. the associated `finding_id`;
3. the relevant `asset_id` and established asset identity;
4. available evidence references;
5. the observed activity and relevant detection context;
6. known evidence limitations and material uncertainties;
7. the current Shadow AI classification and Finding Severity, where assigned.

CAIC-A35 SHALL retain exclusive authority for incident determination, incident classification, Incident Severity under §10, and the incident lifecycle.

CAIC-A14 SHALL retain ownership of the Shadow AI Finding and its lifecycle under §39. Referral to CAIC-A35, declaration of an incident, or closure of an Incident Record SHALL NOT automatically close, merge, or replace the Shadow AI Finding.

Incident handling and Shadow AI governance SHALL proceed as separate but linked processes. Required incident response and emergency controls SHALL NOT be delayed pending completion of the A14 Finding Lifecycle or other assessment activities.

## 19. Govern Path

If Shadow AI is deemed permissible, it SHALL undergo the applicable governance process:
1. identification;
2. ownership assignment;
3. risk classification;
4. applicability determination;
5. AI-BOM registration;
6. Model Registry registration, if applicable;
7. policy assignment;
8. security validation;
9. authorization;
10. lifecycle registration;
11. monitoring enablement;
12. required approval under CAIC-A12, where applicable.
Until the required controls are completed, the object SHALL NOT be considered fully governed.

The system or asset ownership assignment under this section SHALL identify the responsible owner of the governed asset. It SHALL NOT, by itself, be treated as assignment of accountability for managing the Shadow AI Finding or executing its required actions. Finding accountability and action execution responsibility SHALL be established in accordance with §39.

CAIC-A14 does not establish an independent approval procedure. Applicable approval requirements and approval decisions SHALL remain governed by CAIC-A12.

## 20. Disallow Path

If the object is prohibited, the following SHALL be defined: reason, authority, scope, containment, required removal, the accountable party responsible for coordinating the Finding's resolution, the person or function responsible for executing each required action, applicable deadlines, and evidence requirements. Responsibility assignments SHALL follow §39.
A prohibited Shadow AI SHALL NOT continue production operation solely because its removal takes time.

## 21. Shadow AI Resolution and Remediation Deadline

Each confirmed Shadow AI Finding SHALL have a resolution deadline based on its Finding Severity.

The resolution period SHALL begin when the Finding enters TRIAGED. This start point SHALL NOT be deferred by delaying assessment, assigning an owner, initiating containment, or awaiting governance notification.

| Finding Severity | Maximum resolution target |
| --- | --- |
| CRITICAL | Resolution as soon as practicable |
| HIGH | ≤ 7 days |
| MEDIUM | ≤ 30 days |
| LOW | ≤ 90 days |

For the purposes of this section, resolution requires completion of the applicable final path:
- GOVERN: the applicable governance controls under §19 have been completed and verified under §39;
- DISALLOW: the required remediation and decommissioning have been completed and verified under §39.

Containment SHALL NOT pause, reset, or extend the resolution period. A Finding remaining CONTAINED does not constitute resolution. Immediate containment under §16 is a separate obligation from resolution: the maximum resolution targets in this section, including the HIGH target of seven days, SHALL NOT permit continued operation without the containment required by an Immediate Containment Trigger. For CRITICAL Findings, containment SHALL be initiated immediately under §16; the resolution path SHALL then be completed as soon as practicable.

Where the applicable regulatory, contractual, or organizational requirement establishes a stricter deadline, the stricter deadline SHALL apply.

An overdue Finding SHALL be escalated to the appointed AISO or, where the applicable System Risk Class is LOW and such designation is permitted by CAIC-A11 §5, the formally designated equivalent responsible authority. Escalation SHALL NOT authorize continued operation, waive a required control, or replace the required governance disposition.

For systems creating immediate risk, the deadline SHALL NOT be used as permission to continue operation. Immediate containment and other required risk controls SHALL be initiated without waiting for the resolution deadline.

Distinction from Validity Period Scale. Resolution deadlines are intentionally distinct from validity periods (CAIC-A7 §23, CAIC-A15 §20, CAIC-A12 §21).

## 22. Unknown AI

If the detected object cannot be identified, it is classified as: UNKNOWN_AI.
UNKNOWN_AI SHALL NOT be considered safe solely due to the absence of confirmed malicious behavior. Until identity / status is established, the following MAY apply: restricted execution, network isolation, access restriction, enhanced monitoring, containment.

## 23. Unauthorized AI Endpoint

An AI endpoint is Shadow AI if: the endpoint is not registered; the endpoint lacks authorization; the endpoint is outside the authorized boundary; the endpoint provides AI capability absent from the governance inventory.

## 24. Unauthorized MCP Server

An MCP server is considered a Shadow AI asset if it: is not registered; lacks required authorization; provides tools outside the approved scope; is connected to the AI system without corresponding governance.
MCP-specific enforcement is performed by CAIC-A17.

## 25. Unauthorized Agent

An agent is Shadow AI if: identity is absent; agent inventory is absent; capabilities are not registered; permissions are not agreed; autonomy is not defined; the agent acts outside the authorized execution boundary.
Agent registration does not automatically grant authority.

## 26. Local / On-Premise Shadow AI

Local or on-premise placement does not exempt from CAIC-A14.
The following systems are also in scope: local LLM; private inference server; workstation AI; internal GPU cluster; air-gapped AI; embedded AI; private agent runtime.
Air-gapped deployment may change the applicability of individual network controls but does not negate: identity; inventory; risk; governance; authorization; audit; lifecycle.

## 27. Sovereignty and Shadow AI

Shadow AI assessment SHALL evaluate impact against the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1.
Application to Shadow AI:
- Data Residency — where the discovered component processes or stores protected data;
- Derived / Temporary Data Residency — caches, temporary artifacts created by the component;
- Backup Residency — backups involving the component;
- Sovereign Egress — external communication paths of the component;
- Key Control — cryptographic material accessible to the component;
- Sovereign Monitoring — observability of the component;
- Vendor Access — vendor access to the component;
- Subprocessor Transparency — subprocessors interacting with the component;
- Regional Operational Authority — operational authority over the component;
- Sovereign Exit — portability / removal of the component.
CAIC-A14 applies the canonical domains to Shadow AI assessment and SHALL NOT restate their definitions independently.
Shadow AI violating the established sovereignty boundary SHALL be classified as at least SA-7.

## 28. External AI Services

Use of an external AI service without required governance is Shadow AI. This includes: public AI APIs; external hosted models; AI SaaS; AI coding assistants; AI agents; external RAG services; external MCP services.
Having an enterprise subscription does not by itself replace CAIC governance.

## 29. User-Initiated Shadow AI

Shadow AI may arise from: employee usage; developer experimentation; business-unit deployment; temporary project; personal account; unmanaged browser extension; local model installation; direct API usage.
The reason for emergence does not change the governance status.

## 30. Developer / Experimental AI

Development and experimentation may have a separate controlled environment.
The organization MAY permit experimentation outside production provided that: defined boundary; defined permissions; data restrictions; monitoring appropriate to risk; prohibition of unauthorized production use; lifecycle ownership.
Experimental status does not mean production authorization.

## 31. Shadow AI to Production

Shadow AI SHALL NOT automatically transition from development / research / experimentation / pilot / personal use to production.
Production transition requires the applicable CAIC-A12 approval process and lifecycle transition according to CAIC-A13.

## 32. Shadow AI and Data

If Shadow AI has access to organizational data, the assessment SHALL determine: data classes; data volume; data residency; retention; external transfer; derived data; temporary data; logging; backup; deletion requirements.
Use of sensitive data through an unmanaged AI system SHALL be treated as elevated risk.

## 33. Shadow AI and Credentials

Upon detection of Shadow AI, the following SHOULD be checked: API keys; access tokens; workload identity; service accounts; OAuth grants; cloud credentials; secrets; delegated permissions.
If credentials are used by an unauthorized AI system, immediate credential revocation SHALL follow the Compromised Credentials workflow defined in CAIC-A30 §34.
This section does not independently define the credential response procedure. CAIC-A30 §34 remains authoritative.

## 34. Shadow AI and Supply Chain

Shadow AI may include AI functionality introduced through: dependencies; packages; plugins; libraries; containers; vendor products; embedded models.
If material supply-chain exposure occurs, the event SHALL be linked to CAIC-A31.

## 35. Shadow AI Discovery Coverage

The organization SHALL define discovery coverage for applicable environments: production; staging; development; research; endpoints; cloud; on-premise; private infrastructure; external services; agent infrastructure; MCP infrastructure.
For HIGH / CRITICAL systems, discovery coverage SHALL be sufficient to provide reasonable assurance that unauthorized AI assets are detectable.

Discovery coverage SHALL provide reasonable assurance appropriate to the applicable Risk Class and SHALL NOT be interpreted as a guarantee that every individual AI asset will always be detected.

## 36. Discovery Gaps

If the organization is unable to detect Shadow AI in a significant part of the environment, this SHALL be reflected in: CAIC-A9 Security Posture; CAIC-A5 Compliance Assessment; CAIC-A11 AISO governance; applicable risk assessment.
Discovery gaps SHALL NOT be concealed through N/A without objective justification.

## 37. False Positive Handling

Shadow AI detection may have false positives. Each confirmed false positive SHOULD: have a reason; preserve evidence; not delete the original detection event; update detection logic if necessary; preserve audit history.
A false positive SHALL NOT be used to suppress subsequent detection events.

## 38. False Negative Risk

The organization SHALL consider the risk of false negatives. Special attention SHOULD be paid to: encrypted traffic; local inference; unknown endpoints; unmanaged devices; decentralized AI; temporary workloads; ephemeral agents; dynamically provisioned AI services.
For HIGH / CRITICAL environments, detection architecture SHOULD have multiple independent signal sources.

## 39. Shadow AI Finding Lifecycle (canonical)

The following is the canonical lifecycle for each Shadow AI Finding:

```text
DETECTED → TRIAGED
             ├── CONTAINED (from TRIAGED) ──→ resume TRIAGED after authorized, verified release
             └── ASSESSED
                    ├── CONTAINED (from ASSESSED) ──→ resume ASSESSED after authorized, verified release
                    ├── GOVERNED → VERIFIED ── PASS → CLOSED
                    │                         └─ FAIL → ASSESSED
                    └── DISALLOWED → REMEDIATION → DECOMMISSIONING → VERIFIED
                                                               ├─ PASS → CLOSED
                                                               └─ FAIL → REMEDIATION
```

This is the canonical Shadow AI Finding Lifecycle. Related state references across CAIC resolve to this section.

DETECTED → TRIAGED → ASSESSED

### 39.1 Finding Severity Assignment

Each Shadow AI Finding SHALL have a Finding Severity separate from:

- Event Severity under CAIC-A21 §42;
- System Risk Class under CAIC-A7;
- Incident Severity under CAIC-A35 §10;
- the Shadow AI classification under §7.

Finding Severity SHALL first be assigned when the Finding enters TRIAGED, using the best available evidence.

Finding Severity SHALL be reassessed when the Finding enters ASSESSED and whenever material new evidence changes the understanding of the affected asset, its capabilities, exposure, or potential impact.

Finding Severity SHALL use the following ordered scale:

| Finding Severity | Assessment Criteria |
| --- | --- |
| LOW | The identified scope, capabilities, access, and exposure are limited and sufficiently bounded. Available evidence indicates limited potential impact, with no identified material sensitive-data exposure, privileged capability, autonomous external action, or material sovereignty impact. Potential consequences are readily reversible. |
| MEDIUM | The Shadow AI presents a non-trivial but bounded exposure, capability, or potential impact. Limited sensitive-data access, privileges, external connectivity, or autonomy may be present, but available evidence does not indicate significant, widespread, or difficult-to-reverse consequences. |
| HIGH | The Shadow AI presents a credible potential for significant impact. Relevant indicators may include access to sensitive data or privileged capabilities, autonomous or externally acting capabilities, broad or multi-system scope, persistence, difficult reversibility, or material sovereignty-boundary impact. |
| CRITICAL | The Shadow AI presents an actual or credible potential for severe, widespread, or difficult-to-reverse impact. Relevant indicators may include material safety consequences, large-scale sensitive-data or credential exposure, uncontrolled high-autonomy external actions with material consequences, or severe sovereignty or operational impact. |

The criteria above SHALL be evaluated in the context of the affected system, its actual capabilities, exposure, and potential consequences. They SHALL NOT be treated as an independent mechanical scoring formula.

A material sovereignty-boundary violation SHALL be treated as a material impact factor and SHALL NOT be assigned LOW Finding Severity solely because other impact indicators are absent.

Where evidence is incomplete, Finding Severity SHALL reflect the highest severity reasonably supported by the available evidence. The assessor SHALL record material uncertainties, assumptions, and the basis for the assigned level. Absence of evidence SHALL NOT, by itself, justify LOW Finding Severity. Incomplete evidence SHALL NOT automatically require CRITICAL Finding Severity without a supporting basis.

Finding Severity SHALL be updated when subsequent assessment or evidence justifies a different level.

Finding Severity SHALL NOT determine, replace, or independently change the System Risk Class assigned under CAIC-A7. Incident identification, Incident Severity, and the incident lifecycle remain under CAIC-A35.

### 39.2 Protective Containment State

CONTAINED is a protective state that MAY be entered from TRIAGED or ASSESSED only where an Immediate Containment Trigger under §16 exists, the required restriction has actually been applied, and its effectiveness has been independently confirmed. Entry into CONTAINED SHALL represent an achieved protective condition, not an attempted or requested action.

The Finding SHALL retain its pre-containment lifecycle state on entry into CONTAINED. The record SHALL separately identify and attribute: (1) containment initiation; (2) application of the selected restriction; and (3) independent confirmation that the restriction is effective. Each fact SHALL be linked to supporting evidence. A command, request, acknowledgement, log of an attempted action, or self-report by the restricted component SHALL NOT, by itself, establish that the restriction was applied or confirmed. Confirmation SHALL be independent of the restricted component and appropriate to the affected technical or operational boundary.

Where the required restriction cannot be applied or its effectiveness cannot be confirmed, the Finding SHALL remain in its prior lifecycle state. The failed or unconfirmed attempt SHALL be recorded, and the organization SHALL continue the applicable protective response. For HIGH or CRITICAL triggers, inability to confirm containment within an organization-defined timeframe SHALL be escalated to the applicable governance authority and SHALL trigger assessment of whether CAIC-A6 emergency controls or CAIC-A35 incident triage criteria apply. This escalation or assessment SHALL NOT automatically establish an incident.

A reduction in Finding Severity or System Risk Class SHALL NOT, by itself, release containment. Exit from CONTAINED SHALL require a documented governance basis authorizing release and verification that the release action has been applied. Following verified release, the Finding SHALL resume the lifecycle state retained on entry into CONTAINED. CONTAINED SHALL NOT automatically advance the Finding to ASSESSED or determine its final GOVERN or DISALLOW disposition.

Containment does not determine whether the asset is ultimately permissible. The Finding SHALL proceed to the applicable governance outcome, and containment SHALL NOT suspend or extend the resolution deadline under §21.

### 39.3 Governance and Removal Paths

From ASSESSED, the Finding SHALL proceed through exactly one of the following final governance paths:

- GOVERNED → VERIFIED → CLOSED, where the asset is accepted under governance and all applicable controls under §19 have been completed and verified;
- DISALLOWED → REMEDIATION → DECOMMISSIONING → VERIFIED → CLOSED, where the asset is prohibited and must be withdrawn from operation. REMEDIATION addresses the unauthorized condition and required removal; DECOMMISSIONING records and completes withdrawal from operation.

A GOVERNED Finding SHALL NOT be routed through REMEDIATION or DECOMMISSIONING solely because it was initially discovered as Shadow AI. A DISALLOWED Finding SHALL NOT enter VERIFIED until the required remediation and decommissioning are complete.

### 39.4 Finding Accountability and Action Execution

Each Shadow AI Finding SHALL have an assigned accountable person or function responsible for coordinating its resolution, tracking applicable deadlines, monitoring action completion, identifying unresolved dependencies, and initiating required escalation.

Each required containment, remediation, or decommissioning action SHALL have an identified person or function responsible for its execution, with the applicable completion target and evidence of completion.

The accountable Finding owner and the person or function executing an action MAY be the same person or function. The system owner MAY fulfill either responsibility where formally assigned and capable of performing it.

Where the system owner or technical operator is unknown, unavailable, or outside the organization's direct control, the organization SHALL assign an interim accountable person or function within its own governance scope. Such assignment SHALL NOT imply authority over an external party or transfer responsibility for actions outside the organization's control.

Responsibility assignments SHALL NOT confer governance decision authority, approval authority, or technical execution privileges beyond those separately established under the applicable CAIC protocols.

This requirement SHALL NOT mandate separate positions, departments, teams, or dedicated records. Existing controlled records MAY be used where they provide attributable evidence of the required assignments and actions.

### 39.5 Verification and Failed Verification

VERIFIED SHALL represent the verification stage for the applicable GOVERNED or DISALLOWED path. Verification SHALL determine whether the requirements for that path have been satisfied.

Where verification of a GOVERNED Finding fails, the same Finding SHALL return to ASSESSED for further governance assessment and action. Where verification of a DISALLOWED Finding fails, the same Finding SHALL return to REMEDIATION. In either case, the Finding SHALL remain open, retain its existing finding_id, and SHALL NOT be treated as CLOSED.

A14 does not establish a separate REOPENED lifecycle state. Redetection after closure SHALL be handled under the recurrence requirements in §41, where applicable. CAIC-A35 incident REOPENED status is specific to the incident lifecycle and SHALL NOT be imported into the A14 Finding Lifecycle.

For HIGH and CRITICAL Findings, the person or function performing final verification SHOULD differ from the person or function performing remediation. Where organizational size or available resources prevent this separation, the basis and any compensating review SHOULD be recorded. This provision SHALL NOT require a dedicated verification role, department, or committee.

### 39.6 Permitted Lifecycle Transitions

| Current state | Permitted next state | Condition |
| --- | --- | --- |
| DETECTED | TRIAGED | Finding is registered for triage |
| TRIAGED | CONTAINED | Immediate Containment Trigger under §16 exists; the required restriction has been applied and independently confirmed |
| TRIAGED | ASSESSED | Initial triage is complete |
| ASSESSED | CONTAINED | Immediate Containment Trigger under §16 exists; the required restriction has been applied and independently confirmed |
| CONTAINED | TRIAGED or ASSESSED | A documented governance basis authorizes release and the release action has been verified; resume the state retained on entry into CONTAINED |
| ASSESSED | GOVERNED or DISALLOWED | Final governance disposition is recorded |
| GOVERNED | VERIFIED | Applicable §19 controls are completed and ready for verification |
| VERIFIED (GOVERNED path) | CLOSED or ASSESSED | Verification passes or fails, respectively |
| DISALLOWED | REMEDIATION | Disallow disposition is recorded |
| REMEDIATION | DECOMMISSIONING | Required remediation and removal actions are complete |
| DECOMMISSIONING | VERIFIED | Withdrawal from operation is complete and ready for verification |
| VERIFIED (DISALLOWED path) | CLOSED or REMEDIATION | Verification passes or fails, respectively |

External consumers:
- CAIC-A9 §44 — Shadow AI posture reflection;
- CAIC-A11 §33 — governance authority for the corresponding Shadow AI governance decision; the applicable authority and AISO appointment requirements are determined by the System Risk Class under CAIC-A7 and CAIC-A11 §5. Technical assessment, verification, and Finding Lifecycle state management remain under CAIC-A14.
- CAIC-A13 §16 — Intra-Phase Lifecycle Event trigger;
- CAIC-A35 §7 — independent incident triage referral under §18; incident determination and lifecycle remain under CAIC-A35 authority.

A Finding SHALL NOT be closed solely because the alert was acknowledged.

## 40. Closure Criteria

A Shadow AI Finding SHALL be closed only when all applicable conditions below are satisfied:

1. The asset identity has been established to the extent required to determine the scope and disposition of the Finding.
2. A final GOVERNED or DISALLOWED disposition has been recorded.
3. For a GOVERNED Finding, all applicable governance controls under §19 have been completed and successfully verified under §39.
4. For a DISALLOWED Finding, the required remediation and decommissioning have been completed and successfully verified under §39.
5. The unauthorized capability has been eliminated or brought within the authorized scope, as applicable to the final disposition.
6. The required AI-BOM, Model Registry, and other applicable inventory records have been updated.
7. The applicable lifecycle and Finding records are consistent with the final disposition and verification result.
8. Required evidence has been preserved, linked to the Finding, and recorded in accordance with CAIC-A10.
9. The required governance review has been completed by the appointed AISO where the applicable System Risk Class is MEDIUM, HIGH, or CRITICAL; for a LOW System Risk Class, the review SHALL be completed by the appointed AISO or a formally designated equivalent responsible authority where permitted by CAIC-A11 §5.
10. The closure authorization and its basis are recorded in the applicable AISO Decision Record under CAIC-A11 §29, or in the corresponding controlled record where CAIC-A11 §5 permits an equivalent responsible authority, with the record linked to CAIC-A10.
11. Absence of residual unauthorized operation has been confirmed.
12. The applicable lifecycle path has reached VERIFIED with a passing verification result.

Notification under §14 is separate from governance review and closure authorization. Notification, acknowledgement of an alert, initiation of containment, declaration or closure of an incident under CAIC-A35, or recording a governance disposition without completion and verification of the applicable path SHALL NOT, by itself, satisfy the closure criteria.

## 41. Recurrence

A Finding SHALL be classified as Recurrence where:
- the same component (by asset identity established under §12) is re-detected within 90 days of closure; OR
- the same component is detected 3 or more times regardless of interval.

Recurrence SHALL:
1. increase the Finding Severity by one level, using the ordered LOW < MEDIUM < HIGH < CRITICAL scale; CRITICAL SHALL remain CRITICAL. This is a Finding Severity adjustment and SHALL NOT alter the SA-1…SA-7 Shadow AI category or independently change the CAIC-A7 Risk Class. Where the event also meets the incident criteria, incident severity SHALL be determined and managed under CAIC-A35;
2. mandatorily trigger root-cause analysis;
3. be recorded as a new Finding with a new finding_id and a parent_finding_id linked to the earlier Finding;
4. appear in §43 metrics as a "recurrence rate" entry.

The Finding record SHALL distinguish finding_id, parent_finding_id, linked event_id value(s), asset_id, Finding Severity, and SA classification. event_id SHALL NOT be used as a substitute for finding_id. Incident severity remains governed by CAIC-A35 §10.
Recurrence is a shall-not-be-left-to-discretion classification. It SHALL NOT be treated as a "SHOULD" judgment.

## 42. Intentional Circumvention

Intentional use of Shadow AI to bypass CAIC policy and obtain capabilities is a governance violation. If circumvention involves security impact, CAIC-A35 applies. If immediate cessation of operation is required, CAIC-A6 / CAIC-A16 apply as applicable.

## 43. Shadow AI Governance Metrics

The organization SHOULD track: number of Shadow AI findings; detection rate; false positive rate; mean time to containment; mean time to remediation; recurrence rate (per §41); unknown AI count; unauthorized endpoint count; unauthorized model count; unauthorized agent count; MCP Shadow AI count; percentage governed; percentage decommissioned; discovery coverage.
For HIGH / CRITICAL environments, such metrics SHOULD be part of CAIC-A9 posture.

## 44. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | The organization SHALL establish and maintain risk-proportionate discovery coverage for AI systems and AI-enabled capabilities within the applicable control boundary, in accordance with §35. |
| 2 | Every AI system SHALL be attributable to an authorized governance state. |
| 3 | Any AI system operating outside that state SHALL be treated as Shadow AI. |
| 4 | Shadow AI SHALL be detected and governed or removed. |
| 5 | Detection SHALL NOT rely solely on self-reporting. |
| 6 | Immediate containment SHALL be initiated when either the applicable System Risk Class or the current Finding Severity is HIGH or CRITICAL; either condition is independently sufficient. CONTAINED SHALL be entered only after the required restriction is applied and independently confirmed under §39. |
| 7 | Govern path SHALL require full authorization. |
| 8 | Disallow path SHALL require removal. |
| 9 | Unknown AI SHALL NOT be treated as safe. |
| 10 | Shadow AI events SHALL be auditable. |
| 11 | The governance authority determined under §14 SHALL be notified of critical Shadow AI. |
| 12 | Sovereignty violations SHALL be treated with elevated severity. |
| 13 | Recurrence SHALL increase severity per §41. |
| 14 | Discovery gaps SHALL be reflected in posture. |
| 15 | Shadow AI SHALL NOT automatically become authorized. |
| 16 | Experimental AI SHALL NOT become production without approval. |
| 17 | Credentials used by Shadow AI SHALL be revoked per CAIC-A30 §34. |
| 18 | Supply-chain Shadow AI SHALL be linked to CAIC-A31. |
| 19 | Shadow AI findings SHALL have a closed lifecycle (§39). |
| 20 | Governance feedback SHALL be generated from Shadow AI findings. |
| 21 | CAIC-A7 §5 MAX() SHALL be applied at the AI System level; components SHALL NOT receive separate System Risk Classes. Finding Severity independently triggers immediate containment under §16, including where no system association has yet been established. Containment SHALL be confirmed at the applicable enforcement boundary before entry into CONTAINED (§39). |
| 22 | Sovereignty assessment SHALL reference CAIC-A33 §34.1. |
| 23 | §39 SHALL be the canonical Finding Lifecycle; §17 is a summary only. |

## 45. Prohibited Shadow AI Anti-Patterns

Shadow AI Tolerance; Inventory Blindness; Registry Blindness; Unknown AI Ignored; Acknowledgement = Closure; Shadow AI Without AISO; No Containment; Production Shadow AI; MCP Shadow AI; Agent Shadow AI; Endpoint Shadow AI; Sovereignty Blindness; Historical Destruction; Silent Recurrence; Manual-Only Discovery; Detection Bypass; Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1; Restating credential workflow instead of referencing CAIC-A30 §34; Using §17 as if canonical instead of §39.

## 46. Validation Requirements

CAIC-A14 SHALL be validated through CAIC-A4 and applicable operational controls. At minimum:

Shadow AI discovery; unknown AI detection; unregistered model detection; unregistered endpoint detection; unregistered agent detection; MCP Shadow AI detection; out-of-boundary detection; AI-BOM reconciliation; Model Registry reconciliation through CAIC-A32; SHADOW_AI_DETECTED generation; CAIC-A10 audit generation; risk-based governance notification and decision authority per §14; system-level risk classification and component-to-system association handling; Finding Severity assignment and reassessment per §39; separation of Event Severity, Finding Severity, System Risk Class, and Incident Severity; immediate containment trigger testing for either System Risk Class or Finding Severity HIGH/CRITICAL; verification that the seven-day HIGH resolution target does not defer containment; verification that initiation, application, and independent confirmation are separately evidenced; verification that CONTAINED cannot be entered on an attempted or unconfirmed restriction; verification of both TRIAGED-to-CONTAINED and ASSESSED-to-CONTAINED transitions; verification of retained-state resumption and documented, verified release; verification of escalation where HIGH/CRITICAL containment cannot be confirmed within the organization-defined timeframe; validation that A16 is used only within its applicable controlled runtime/execution boundary and that other applicable boundary controls are used where necessary; remediation; governance path; disallow path; closure verification; recurrence detection and finding identity linkage; incident referral and independent triage under §18; verification that incident referral does not itself establish an incident or close the A14 Finding; sovereignty assessment per CAIC-A33 §34.1; production Shadow AI blocking; discovery-gap reporting; risk-proportionate discovery coverage and false-negative risk handling under §§35–38; fail-secure default per §16; Finding Lifecycle canonical per §39.

## 47. Minimum Conformance

An AI deployment conforms to CAIC-A14 if: Shadow AI concept is defined; CAIC control boundary is defined; risk-proportionate discovery coverage exists; AI inventory is reconciled with the actual environment; unknown AI is identified; unauthorized AI is identified; unregistered models are identified; unauthorized endpoints are identified; unauthorized agents are identified; unauthorized MCP / tools are identified; SHADOW_AI_DETECTED is generated; events are audited; the appointed AISO or permitted equivalent responsible authority is notified according to §14; risk assessment is performed at the AI System level; components do not receive separate System Risk Classes; component observations inform the associated AI System risk assessment where the association is established; Finding Severity is assigned and reassessed according to §39; Event Severity, Finding Severity, System Risk Class, and Incident Severity remain distinct; immediate containment is initiated where either the applicable System Risk Class or Finding Severity is HIGH or CRITICAL; the HIGH resolution target does not defer containment; entry into CONTAINED requires separately evidenced application and independent confirmation of the restriction; both TRIAGED and ASSESSED may transition to CONTAINED; containment release has a documented governance basis and verified application; inability to confirm HIGH/CRITICAL containment is escalated within an organization-defined timeframe; applicable containment controls are selected for the actual boundary and A16 is not presumed to apply outside its controlled runtime/execution scope; Govern path exists; Disallow path exists; Decommission path exists; findings have a lifecycle per §39; closure requires verification; recurrence is tracked per §41; qualifying incident indicators are referred to CAIC-A35 under §18 without transferring incident determination authority or automatically closing the A14 Finding; discovery gaps and material false-negative risks are reflected in posture / compliance; local / on-premise AI is not excluded; sovereignty boundary is considered per CAIC-A33 §34.1; Shadow AI cannot automatically receive production authorization.

## 48. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture; §31B Handoff |
| CAIC-A2 | Autonomy |
| CAIC-A3 | Policy; Exception Object schema (§43.2) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency control |
| CAIC-A7 | Risk classification; MAX() formula (§5) |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO; governance role (§33) |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle governance |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement |
| CAIC-A17 | MCP / tool security |
| CAIC-A18 | Agent execution |
| CAIC-A19 | RAG security |
| CAIC-A20 | Observability |
| CAIC-A21 | Detection |
| CAIC-A22 | Recovery |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Workload identity |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets; Compromised Credentials workflow (§34) |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model registry |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response; independent incident triage referral under §18 |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
