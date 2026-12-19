# CAIC-A11 — AI Security Officer (AISO)

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative role, responsibility, authority, and requirements for the AI Security Officer (AISO) within the CAIC governance framework.
The AISO is the designated governance authority responsible for ensuring that:
- the AI system has a defined governance state;
- applicable CAIC controls are defined;
- Risk Classification is approved;
- Autonomy boundaries are defined and maintained;
- mandatory policies are approved;
- security validation is performed;
- compliance evidence exists;
- material changes undergo required reassessment;
- security incidents and control failures receive appropriate response;
- the AI system is not operated outside the approved governance scope.
The AISO provides accountability but does not replace the technical enforcement mechanisms of CAIC.

## 2. Scope

This protocol applies to AI systems within the scope of this standard where organizational governance is required.
CAIC-A11 applies to:
- AI systems;
- AI agents;
- autonomous agents;
- multi-agent systems;
- enterprise AI platforms;
- AI orchestration platforms;
- RAG systems;
- MCP ecosystems;
- all deployment models: cloud, SaaS, enterprise, on-premises, private cloud, edge, hybrid, sovereign, air-gapped.
For LOW systems, an appointed AISO or a formally designated equivalent responsible authority MAY fulfill the governance role where permitted by CAIC-A7 and the applicable governance requirements.
For MEDIUM, HIGH, and CRITICAL systems, appointment of an AISO is mandatory. An equivalent responsible authority or temporary delegate SHALL NOT replace this appointment.
The AISO SHALL have sufficient:
- authority;
- competence;
- access to required information;
- independence within the established organizational structure;
- escalation capability;
- ability to initiate suspension or reassessment.
The AISO SHALL NOT be responsible for system security without having the corresponding authority to influence its governance state.

## 3. Architectural Role

CAIC-A11 establishes the governance authority and human accountability layer within the CAIC governance architecture.

The overall compliance and assurance relationship among CAIC protocols is described in CAIC-A5 §3. This section defines the specific architectural responsibilities relevant to CAIC-A11 and SHALL NOT be interpreted as a mandatory linear execution sequence.

The principal responsibilities relevant to CAIC-A11 are:

- **CAIC-A7 — Risk Classification:** establishes the applicable Risk Class and risk-related governance requirements.
- **CAIC-A11 — Governance Authority:** establishes governance authority, AISO appointment and accountability according to the applicable Risk Class.
- **CAIC-A12 — Approval Gates:** governs formal Approval Gates and records the applicable human Approval decision.
- **CAIC-A13 — Lifecycle Governance:** governs AI System Lifecycle States and lifecycle transitions.
- **CAIC-A15 — Compliance Statement:** issues and maintains the formal Compliance Statement within its approved scope and system state.
- **CAIC-A39 — Independent Certification:** performs independent certification separately from governance authority, Approval decisions and the Compliance Statement.

These responsibilities interact through the applicable normative requirements, system state, scope, evidence and explicitly defined prerequisites. Their inclusion in this section does not establish a universal execution order or transfer authority between protocols.

CAIC-A11 establishes governance authority and accountability. It does not replace CAIC-A7, CAIC-A12, CAIC-A13, CAIC-A15 or CAIC-A39.
## 4. Fundamental Principles

The following principles SHALL apply:
1. Risk-Based Designated Authority — Every AI system requiring governance SHALL have an appointed AISO, except that LOW systems MAY use a formally designated equivalent responsible authority where permitted by CAIC-A7.
2. Sufficient Authority — The AISO or permitted equivalent responsible authority must have authority to govern the system.
3. Independence — The AISO must be able to report concerns without suppression.
4. Accountability — The designated governance authority is accountable for governance decisions within its assigned scope.
5. Competence — The designated governance authority must possess or have access to required expertise.
6. Traceability — Governance decisions must be attributable and auditable.
7. No Conflict of Interest — Business interests must not override mandatory security controls.
8. Delegation — The AISO may delegate tasks but not ultimate accountability. Delegation SHALL NOT replace mandatory AISO appointment for MEDIUM, HIGH, or CRITICAL systems.
9. Emergency Authority — The AISO may initiate emergency actions where required.
10. Lifecycle Participation — The AISO participates in material lifecycle decisions.
11. Compliance Oversight — The AISO oversees compliance with requirements of the standard.
12. Sovereignty Awareness — The AISO considers sovereignty requirements where applicable.

## 5. AISO Status

The AISO is a governance role, not a mandatory technical position.
An organization MAY appoint an internal or external individual as AISO. An external AISO MAY be engaged under a contractual or service arrangement and MAY serve on a part-time basis.
An external AISO SHALL be formally appointed by the organization. The appointment SHALL establish the AISO's authority, scope of responsibility, access to required information and evidence, reporting and escalation path, and ability to exercise the governance powers defined by this Protocol.
The internal or external status, contractual arrangement, or part-time nature of the appointment SHALL NOT reduce the AISO's required competence, authority, independence, accountability within the assigned scope, or ability to perform the required governance functions.
The organization SHALL retain its own responsibilities under CAIC and applicable law. Appointment of an external AISO SHALL NOT transfer or discharge those responsibilities.
An AISO appointment, whether internal or external, SHALL NOT by itself satisfy independent testing, assessment, or certification requirements under CAIC-A4, CAIC-A5, or CAIC-A39.
An organization MAY appoint:
- one AISO for one AI system;
- one AISO for multiple AI systems;
- central AISO;
- regional AISO;
- delegated AISO.
For LOW systems, an organization MAY designate an equivalent responsible authority instead of appointing an AISO, where CAIC-A7 and applicable governance requirements permit it. Such designation SHALL be formal, documented, scope-bound, and attributable.
For MEDIUM, HIGH, and CRITICAL systems, an appointed AISO is mandatory. An equivalent responsible authority, deputy, or temporary delegate SHALL NOT be treated as a substitute for the appointment.
Responsibility SHALL be clearly defined.
The presence of multiple responsible persons SHALL NOT lead to ambiguity regarding who has the final governance decision authority.

## 6. AISO Appointment

For MEDIUM, HIGH, and CRITICAL systems, the AISO SHALL be appointed during the DESIGN stage and before the procedures under CAIC-A12 G0 and G1 are performed. In all cases, the required governance authority SHALL be established before Active Operation.
For LOW systems, a formally designated equivalent responsible authority MAY fulfill the role where permitted by CAIC-A7 and applicable governance requirements.
The appointment or designation record SHALL define:
- AISO identity or equivalent responsible authority identity, as applicable;
- internal or external appointment status and, where applicable, the contractual basis of the appointment;
- organizational authority;
- scope of responsibility;
- authority level;
- delegated responsibilities, if applicable;
- backup/deputy authority, if required;
- contact/escalation path.
Appointment or designation SHALL be recorded in the governance record and linked to CAIC-A10 Audit Evidence.

## 7. Competence

The AISO SHALL possess sufficient competence to understand:
- AI system architecture;
- AI security;
- risk management;
- AI autonomy;
- identity and authorization;
- policy enforcement;
- runtime controls;
- audit/evidence;
- incident response;
- data security;
- supply-chain security;
- applicable regulatory requirements;
- sovereignty requirements, if applicable.
For HIGH/CRITICAL systems, the AISO SHALL possess or have direct access to specialists capable of assessing:
- runtime security;
- AI-specific threats;
- agentic systems;
- MCP/tool security;
- RAG security;
- model security;
- infrastructure security;
- cryptographic integrity.
The AISO is not required to personally perform all technical operations.
The AISO is required to ensure that appropriate expertise exists and that governance decisions are made based on that expertise.

## 8. Independence and Conflict of Interest

The AISO SHALL have the ability to report security/compliance concerns without suppression by operational or commercial interests.
The AISO SHALL NOT:
- conceal a known critical violation;
- approve compliance in the absence of required evidence;
- permit operation solely due to business pressure;
- independently waive a mandatory CAIC requirement without a provided exception mechanism;
- issue approval beyond the scope of authority.
In case of conflict between business objectives and mandatory CAIC security requirements, the CAIC security requirement applies.

## 9. AISO Authority

Within the assigned authority, the AISO SHALL have the ability to:
1. approve;
2. reject;
3. conditionally approve;
4. require reassessment;
5. require remediation;
6. require additional validation;
7. escalate;
8. initiate suspension;
9. request emergency action;
10. revoke governance approval;
11. require lifecycle review;
12. require evidence preservation.
The AISO SHALL NOT have the ability to technically bypass mandatory runtime controls solely by virtue of the administrative role.
Governance authority and technical enforcement SHALL remain separated.

## 10. AISO and Risk Classification

The AISO is responsible for approving Risk Classification as defined by CAIC-A7.
The AISO SHALL ensure that classification is based on applicable factors, including:
- Autonomy;
- Data Sensitivity;
- Tool/MCP Access;
- Orchestration Complexity;
- Lethal Trifecta;
- Impact & Criticality;
- other factors provided by the current version of CAIC-A7.
The AISO SHALL NOT artificially lower the Risk Class through averaging or exclusion of an unfavorable factor.
The final Risk Classification SHALL be linked to CAIC-A10 Audit Evidence.

## 11. AISO and Autonomy

The AISO participates in approving the governance boundary of autonomy according to CAIC-A2.
The AISO SHALL ensure consistency between:
- Allowed Autonomy;
- Risk Classification;
- Capabilities;
- Permissions;
- Runtime Enforcement.
If the system's actual capability exceeds the approved governance scope, the AISO SHALL initiate the appropriate review.
Silent Capability Drift SHALL NOT be considered permitted solely because the system continues to use the previous model or configuration identifier.

## 12. AISO and Policies

The AISO is responsible for governance approval of the applicable policy set.
This includes, where applicable:
- autonomy policies;
- authorization policies;
- tool/MCP policies;
- RAG policies;
- data policies;
- network policies;
- human oversight policies;
- emergency policies;
- retention policies;
- sovereignty policies.
Technical execution of policy is performed by the corresponding CAIC controls.
The AISO does not replace the policy engine.

## 13. AISO and System Approval

The AISO is responsible for governance readiness and the AISO approval required within the CAIC-A12 approval process. This governance approval is distinct from the Final Human Approval at CAIC-A12 G6.
Before providing the applicable AISO approval, the AISO SHALL have the ability to establish the presence of:
- Applicability determination;
- Risk Classification;
- architecture conformance;
- approved policies;
- required validation;
- audit infrastructure;
- required evidence;
- assigned responsible roles.
The Final Human Approval at G6 SHALL be made by a human approver authorized for that gate under CAIC-A12. The AISO MAY also act as the G6 approver only where the AISO's formally assigned authority explicitly includes that approval. AISO approval SHALL NOT by itself be treated as Final Human Approval.
CAIC-A12 defines the procedure and distinct approval gates.
CAIC-A11 defines the governance responsibility and authority of the AISO for the corresponding decisions.

## 14. AISO and Compliance

The AISO SHALL participate in:
- compliance assessment;
- review of findings;
- corrective action decisions;
- exception approval;
- reassessment;
- Compliance Statement approval;
- certification preparation.
The AISO SHALL NOT declare a system compliant if a mandatory requirement is not satisfied.
A numerical compliance score SHALL NOT be used by the AISO as a basis for ignoring a critical mandatory failure.

## 15. AISO and Audit Evidence

The AISO SHALL have access to evidence necessary to fulfill governance responsibility.
Key governance decisions SHALL be linked to CAIC-A10.
At minimum, evidence must be available for:
- approval;
- Risk Classification;
- policy changes;
- autonomy changes;
- exceptions;
- overrides;
- incidents;
- suspensions;
- reassessments;
- material lifecycle changes.
The AISO SHALL NOT modify historical audit evidence.

## 16. AISO and Security Monitoring

The AISO SHALL receive or have access to security-relevant alerts, observations, and governance triggers produced by applicable CAIC protocols. This includes, where applicable:
- critical security events and incident-triage referrals;
- degradation in CAIC-defined threat, attack-path, control, detection, or validation coverage;
- emerging or previously uncatalogued threats and techniques;
- runtime anomalies and material deviations from approved behavior;
- policy, identity, authorization, and privilege violations;
- supply-chain, model, data, RAG, agent, tool, and orchestration integrity concerns;
- model behavior drift, Shadow AI, and Shadow MCP;
- monitoring, telemetry, or evidence-collection failures;
- sovereignty violations and material changes to security assumptions.

CAIC-A21 is responsible for the detection and monitoring functions assigned to it. Other CAIC protocols retain their respective detection, assessment, and response authorities. CAIC-A11 defines the governance responsibility of the AISO for receiving, reviewing, escalating, and overseeing responses to these signals.

External threat intelligence, taxonomies, and catalogues MAY be used as supplementary sources to inform monitoring priorities, threat hypotheses, and validation planning. Their use is optional and SHALL NOT determine CAIC applicability, mandatory threat coverage, technical assessment outcomes, validation success, or CAIC compliance.

## 17. CAIC-Native Security Governance

For AI systems subject to CAIC security requirements, the AISO SHALL ensure governance oversight of the applicable CAIC-defined threats, attack paths, security objectives, and control functions. This oversight SHALL include:
- whether a current system-level threat and attack-path assessment required by CAIC-A1 §5.1 exists for the applicable system scope and reflects material changes affecting the system's threat exposure;
- whether the assessment addresses the applicable elements required by CAIC-A1 §5.1, including system architecture, components, dependencies, interfaces, assets, trust boundaries, relevant threats and attack paths, potential impacts, applicable controls, coverage gaps, residual risks, and accountable control owners;
- whether the assessment identifies the organization's relevant lifecycle roles, responsibility boundaries, dependencies on other organizations, and material limitations in available information or evidence, where applicable;
- whether incoming security observations referred for technical assessment have an attributable disposition under CAIC-A1 §5.1 and remain traceable through the applicable CAIC-A10 and CAIC-A13 records;
- whether corresponding prevention, detection, response, validation, and evidence functions are assigned and adequately covered under the authoritative CAIC protocols;
- whether monitoring and validation coverage has materially degraded or material gaps remain;
- whether emerging, novel, or previously uncatalogued threats require assessment or reassessment;
- whether unresolved uncertainty, control failure, or evidence limitations require clarification, additional technical assessment, interim safeguards, restriction, escalation, or another governance action.

Where the assessment or its supporting evidence is insufficient for the required governance decision, the AISO SHALL require appropriate clarification, additional technical assessment, evidence, safeguards, restriction, or escalation within the AISO's assigned authority.

The AISO's review under this section is a governance sufficiency review. It SHALL NOT make the AISO the technical assessor, transfer the technical assessment authority assigned to CAIC-A1, or authorize the AISO to replace the competent and authorized assessor's technical conclusions.

The AISO SHALL NOT treat the absence of a detected incident as evidence of the absence of a corresponding threat. For each applicable threat or attack path, the organization SHALL maintain an appropriate control, validation, monitoring, and evidence chain in accordance with the authoritative CAIC protocols:
- CAIC-A1 establishes the system-level threat and attack-path assessment;
- CAIC-A21 provides applicable continuous monitoring and detection;
- CAIC-A4 provides validation;
- CAIC-A5 provides assurance;
- CAIC-A10 provides evidence;
- CAIC-A13 coordinates applicable lifecycle intake and follow-up;
- the AISO provides governance oversight and accountability.

Governance arrangements and the means used to perform these functions MAY be proportionate to the organization's size, structure, resources, system complexity, and applicable Risk Class. A single qualified IT or security specialist, a small team, or a large organization MAY allocate and combine responsibilities differently, provided that all applicable CAIC requirements, competence, authority, accountability, evidence, and required separation of duties are maintained. This section SHALL NOT require a dedicated security department, a separate position for every governance function, a specific organizational structure, or a separate threat-assessment document where the authoritative CAIC requirements permit integration into existing records.

External taxonomies MAY supplement this work but SHALL NOT be a prerequisite for identifying a threat, establishing coverage, conducting validation, or demonstrating CAIC conformity.

## 18. AISO and Sovereignty

If the system operates in a sovereign deployment, the AISO SHALL control the governance aspects of the applicable sovereign boundary.
This includes oversight of:
1. Data Residency;
2. Derived/Temporary Data Residency;
3. Backup Residency;
4. Sovereign Egress;
5. Key Control;
6. Sovereign Monitoring;
7. Vendor Access;
8. Subprocessor Transparency;
9. Regional Operational Authority;
10. Sovereign Exit.
The AISO SHALL have the ability to determine that a change in infrastructure or vendor relationship may change the sovereignty state.
A change to the sovereign boundary that may affect the security/compliance state SHALL initiate the appropriate reassessment.
The AISO does not replace technical sovereignty controls.

## 19. Regional Operational Authority

For deployments subject to jurisdictional or sovereign requirements, the organization SHALL define who has the authority to make operational governance decisions in the corresponding region.
The AISO or delegated regional authority SHALL be identifiable.
Critical governance actions SHALL NOT be performed by an unknown or unauthorized subject.

Where a governance approval is required for a sovereign or jurisdictionally constrained deployment, the approving person SHALL, at the time the decision is issued, be physically located within a jurisdiction permitted to make that decision under the applicable law and Sovereignty Profile. The approving person SHALL also hold the required regional or sovereign authority for the decision. The organization SHALL verify and retain evidence of the approver's identity, location eligibility, and decision authority. A corporate affiliation, account region, nationality, or delegation record alone SHALL NOT establish that the approver is eligible to approve from the relevant jurisdiction.

Regional delegation SHALL be:
- scope-bound;
- attributable;
- auditable;
- revocable.

## 20. Vendor and Subprocessor Access

The AISO SHALL have visibility into:
- vendors;
- cloud providers;
- model providers;
- infrastructure providers;
- subprocessors;
- managed security providers
that are capable of influencing the governance or security state of the AI system.
For applicable deployments, the AISO SHALL have the ability to establish:
- who has access;
- to what they have access;
- why they have access;
- for what duration;
- in which jurisdiction;
- how access is controlled;
- how access is audited.
Unknown privileged vendor access is a governance finding.

## 21. Exceptions

The canonical Exception Object schema and field semantics are defined in CAIC-A3 §43.2–§43.5. CAIC-A11 SHALL use that schema and SHALL NOT restate or create a competing base schema.
The AISO MAY approve an exception only within the authority expressly provided by the applicable Compliance Profile and the AISO's assigned authority. The existence of an AISO appointment does not itself grant exception-approval authority.
An exception SHALL NOT:
- waive an Absolute Forbidden Action;
- waive a mandatory critical security control;
- conceal a violation;
- make a mandatory requirement optional;
- permanently bypass a security boundary.

An exception expressly authorized under CAIC-A2 §20 may exceed the default L2 Autonomy Ceiling within its approved scope and duration. Such authorization SHALL NOT be interpreted as a waiver of any mandatory critical security control; all such controls remain applicable and enforceable throughout the exception.

## 22. Suspension Authority

The AISO SHALL have the ability to initiate suspension when sufficient grounds exist.
Grounds include:
- critical security failure;
- critical policy violation;
- unauthorized autonomy;
- compromised identity;
- compromised execution environment;
- critical supply-chain compromise;
- integrity failure;
- failed mandatory validation;
- expired approval;
- material governance drift;
- unresolved critical compliance finding;
- loss of required monitoring;
- loss of required audit evidence;
- material sovereignty violation.
Technical enforcement of suspension is performed by the corresponding control mechanisms.

For Deferred Admission Suspension under CAIC-A3 §21.3, authorization to resume an active suspension SHALL belong to the responsible governance authority designated for the affected AI System under this Protocol.

For LOW-risk systems, this authority MAY be exercised by the appointed AISO or a formally designated equivalent responsible authority, where permitted by CAIC-A7 and applicable governance requirements.

For MEDIUM, HIGH, and CRITICAL systems, resumption authorization SHALL be exercised by the appointed AISO, except where a specific resumption authority has been validly delegated under §30 while the mandatory AISO appointment remains in effect.

Any delegation SHALL explicitly cover the authority to authorize Deferred Admission Suspension resumption and identify its scope, limitations, validity period, and revocation conditions. Delegation SHALL NOT replace the mandatory AISO appointment or transfer ultimate governance accountability.

A technical control component MAY detect restoration conditions and provide attributable verification evidence. It SHALL NOT independently authorize governance resumption or release an active suspension.

## 23. Emergency Authority

In an emergency situation, the AISO MAY initiate emergency control.
In such cases:
- CAIC-A6 defines the emergency control mechanism;
- the runtime layer performs technical enforcement;
- CAIC-A10 records the event;
- CAIC-A35 manages incident response;
- the AISO provides the governance decision.
In the event of an immediate security threat, the technical emergency mechanism SHALL NOT wait for administrative action by the AISO if the applicable CAIC control requires immediate enforcement.

## 24. AISO and Human Oversight

The AISO SHALL ensure that Human Oversight corresponds to:
- Risk Class;
- Autonomy Level;
- capability;
- impact;
- reversibility;
- domain requirements.
For L3/L4 systems and HIGH/CRITICAL deployments, the AISO SHALL define:
- required oversight model;
- escalation path;
- override authority;
- emergency authority;
- operator requirements;
- evidence requirements.
The AISO SHALL NOT consider the presence of a human as formal compliance evidence if the human is not actually capable of intervention.

## 25. Contestability

For systems whose decisions may materially affect people, organizations SHALL provide an applicable mechanism for:
- review;
- challenge;
- escalation;
- correction;
- reconsideration.
For HIGH/CRITICAL systems and L3/L4 systems, the AISO SHALL define the appropriate governance process if contestability is applicable to the use case.
Contestability does not mean automatic reversal of an AI decision.
It means the existence of a controlled mechanism for challenging and reviewing.

## 26. Training and Awareness

The organization SHALL ensure that the AISO and relevant personnel possess sufficient training to perform their assigned duties.

Training SHALL be relevant to the AI system's architecture, capabilities, deployment context, applicable Risk Class, and the responsibilities assigned to the personnel receiving the training.

Training SHOULD cover, as applicable:
- AI security;
- CAIC architecture;
- AI-specific threats and CAIC-defined threats and attack paths;
- security of autonomous and agentic systems, where the system architecture or assigned duties involve autonomous or agentic capabilities;
- threat detection, validation, monitoring, and incident-response functions relevant to assigned responsibilities;
- relevant emerging threats and techniques, including optional external threat-intelligence sources;
- incident response;
- data protection;
- governance;
- applicable sovereignty requirements.

The organization MAY provide training through internal instruction, external training, professional development, documented briefings, or other suitable means. The format and depth of training MAY be proportionate to organizational size, available resources, system complexity, and assigned responsibilities, provided that the required competence is achieved and maintained.

For HIGH/CRITICAL systems, training of relevant personnel SHALL be documented.

## 27. AISO Handover

When the AISO changes, a formal handover SHALL be performed.
Handover SHALL include:
- current governance state;
- current Risk Class;
- current Autonomy Map;
- outstanding findings;
- exceptions;
- incidents;
- pending reassessments;
- certification/compliance status;
- applicable sovereignty constraints;
- current vendor/subprocessor risks;
- pending lifecycle events;
- outstanding Deferred Approval obligations and other governance obligations requiring follow-up, including authoritative record references, current status, applicable deadlines, accountable authority, required follow-up, and linked evidence references.

The handover SHALL identify the authority responsible for continued handling of each outstanding obligation and any transfer or reassignment that remains pending. AISO replacement SHALL NOT, by itself, fulfill, waive, close, or change the status of an obligation. Transfer of governance oversight SHALL NOT automatically make the incoming AISO the approver for an outstanding Deferred Approval; approver identity, authority, scope, and independence SHALL continue to be determined under CAIC-A3 and the applicable Approval Policy.

AISO change SHALL be recorded in CAIC-A10 Audit Evidence.
The AI system SHALL NOT remain without a responsible governance authority longer than the established organizational control window.

### 27.1. Recommended AISO Continuity Arrangements

Organizations SHOULD establish and periodically review continuity arrangements for the AISO function, proportionate to the applicable Risk Class, system criticality, organizational structure, and reasonably foreseeable periods of absence or unavailability.

Such arrangements MAY include:
- identifying a deputy or alternate for periods when the appointed AISO remains in office but is temporarily unavailable;
- defining in advance which individual tasks or authorities may be delegated under §30, together with their scope, limitations, duration, activation conditions, and revocation;
- defining escalation and notification paths for temporary unavailability and for the cessation of an AISO appointment;
- maintaining the governance information and handover materials needed to support continuity;
- establishing an organizational process for appointing a new AISO without undue delay when the existing appointment ends.

Any temporary delegation or deputy arrangement SHOULD be documented and attributable. It SHALL remain subject to §30 and SHALL NOT transfer the AISO's ultimate accountability or, for MEDIUM, HIGH, or CRITICAL systems, be treated as satisfying, replacing, or extending the mandatory AISO appointment.

Where the AISO appointment has ended, a deputy, alternate, or delegate SHALL NOT be treated as the appointed AISO. The requirements and consequences established by §§2, 5, 27, and 28 and the applicable CAIC lifecycle controls SHALL continue to apply.

These continuity arrangements are recommended organizational practices. They do not create a mandatory deputy or successor role under CAIC and do not transfer the organization's responsibility for its governance arrangements to CAIC.

## 28. Absence of AISO

The consequences of an absent governance authority SHALL be determined according to the system's Risk Class:
- LOW — A formally designated equivalent responsible authority MAY maintain the required governance function where permitted by CAIC-A7 and applicable requirements. If neither an AISO nor a permitted equivalent authority is in place, a governance gap SHALL be recorded and reviewed; operation SHALL be restricted or suspended where required by the applicable risk and lifecycle controls.
- MEDIUM, HIGH, and CRITICAL — Absence of an appointed AISO is a material governance deficiency. A deputy, equivalent responsible authority, or temporary delegate SHALL NOT be treated as satisfying the appointment requirement. The deficiency SHALL trigger governance review and the restrictions, remediation, or suspension required by CAIC-A12, CAIC-A13, and applicable risk requirements.
A temporary delegation MAY preserve specifically authorized tasks during an absence, but SHALL NOT remove or cure a mandatory AISO appointment requirement.
Any governance gap, interim restriction, remediation decision, and restoration of the required authority SHALL be recorded in CAIC-A10 Audit Evidence.

## 29. AISO Decision Record

Each key AISO decision SHALL have an attributable record.

The minimum structure SHALL include:
- decision_id
- system_id
- aiso_id or the identity of the formally designated equivalent responsible authority, where permitted
- decision_type
- scope
- risk_class
- autonomy_level
- affected_controls
- reason
- evidence_references
- timestamp
- valid_from
- valid_until
- status

Where a decision concerns a CAIC-A1 §5.1 system-level threat assessment, a Security Observation, or material uncertainty arising from such an assessment, the record SHALL additionally include, as applicable:
- a reference to the authoritative CAIC-A1 assessment;
- references to the originating CAIC-A10 Audit Record and the corresponding CAIC-A13 Lifecycle Event Record, where a Security Observation is involved;
- references to the relevant technical disposition and material assessment conclusions, without reproducing or replacing the authoritative technical assessment;
- material evidence limitations and unresolved uncertainty relevant to the governance decision;
- the governance decision, its rationale, and any resulting restrictions, conditions, safeguards, escalation, or reassessment requirements;
- the identity and authority of the person or body making the governance decision;
- the documented decision of the authorized governance authority concerning acceptance of residual uncertainty, where permitted.

The AISO SHALL verify that any required governance decision and any acceptance of residual uncertainty by the authorized governance authority, where permitted, are documented. The AISO SHALL NOT be treated as the authority to accept residual uncertainty solely by virtue of the AISO appointment. Any such authority SHALL arise from the applicable governance arrangement and assigned decision authority.

A governance decision under this section SHALL NOT alter or replace the technical disposition established under CAIC-A1 §5.1, convert `ASSESSMENT_UNCERTAIN` into `ASSESSED_NO_CHANGE`, establish that a threat is absent, or waive a mandatory CAIC requirement.

The Decision Record MAY be maintained within an existing governance, security, or risk-management record system, provided that the required information remains attributable, retrievable, protected, and linked to CAIC-A10. CAIC SHALL NOT require a particular record-management product, dedicated governance platform, or separate document where the required record can be maintained within an existing controlled record.

For critical decisions, cryptographic attribution is recommended.
The Decision Record SHALL be linked to CAIC-A10.

## 30. Delegation

The AISO MAY delegate individual authorities.
Delegation SHALL define:
- delegate;
- authority;
- scope;
- limitations;
- validity period;
- revocation mechanism.
Delegation does not automatically transfer accountability for the governance state.
The AISO SHALL retain visibility over delegated decisions.
For HIGH/CRITICAL actions, delegation SHALL be explicitly defined and auditable.

## 31. AISO and Continuous Improvement

The AISO SHALL participate in the governance feedback cycle.
The minimum cycle is:
text
PLAN
 ↓
CONTROL
 ↓
MONITOR
 ↓
EVIDENCE
 ↓
ASSESS
 ↓
CORRECT
 ↓
REASSESS
 ↓
PLAN

The AISO SHALL consider:
- recurring security findings;
- repeated overrides;
- repeated policy violations;
- threat trends and material changes to system-level threat assessments under CAIC-A1 §5.1;
- Assessment Change Feedback referred under CAIC-A13, where a material CAIC-A1 §5.1 assessment change has governance or compliance implications and is referred to the CAIC-A5 §45 Governance Feedback Record;
- operational Intake Backlog / Overdue Feedback provided under CAIC-A13, including open, unassigned, overdue, aging, or unresolved uncertain intake items requiring governance attention;
- degradation of CAIC-defined threat detection or validation coverage;
- emerging threats and attack techniques, including information from external threat-intelligence and attack-pattern sources where used;
- model behavior drift;
- architecture changes;
- sovereignty changes;
- vendor changes.

Assessment Change Feedback and operational Intake Backlog / Overdue Feedback SHALL remain distinct governance inputs:
- Assessment Change Feedback concerns a unique material change to the authoritative system-level threat assessment and its governance or compliance implications. It SHALL be considered in the context of the corresponding CAIC-A5 Governance Feedback Record.
- Operational Intake Backlog / Overdue Feedback concerns the status and handling of lifecycle intake items. It SHALL support oversight of assignment, timeliness, unresolved uncertainty, escalation, and follow-up. An open, unassigned, aging, or overdue item SHALL NOT, solely by that status, be treated as a technical threat conclusion, an incident determination, or a compliance finding.

The AISO SHALL provide governance oversight and escalation without assuming the technical assessment authority assigned to CAIC-A1, the lifecycle intake coordination assigned to CAIC-A13, or the incident classification and response authority assigned to CAIC-A35.

External catalogs and threat-intelligence sources MAY inform governance review, but SHALL NOT determine CAIC applicability, mandatory threat coverage, technical assessment outcomes, validation success, or CAIC compliance.

The continuous improvement cycle SHALL NOT be limited to an annual review.

## 32. AISO and Lifecycle Governance

The AISO SHALL participate in lifecycle decisions capable of changing the governance state.
Especially:
- model changes;
- capability changes;
- autonomy changes;
- tool/MCP changes;
- RAG changes;
- orchestration changes;
- architecture changes;
- identity changes;
- vendor changes;
- sovereign boundary changes;
- material policy changes.
CAIC-A13 defines lifecycle governance.
CAIC-A11 defines the responsibility of the AISO for governance decisions in this lifecycle.

## 33. AISO and Shadow AI

The AISO SHALL ensure governance response to the detection of Shadow AI.
When an unknown AI system is discovered, the applicable controls apply:
text
DISCOVER
   ↓
IDENTIFY
   ↓
RISK ASSESS
   ↓
REGISTER / APPROVE
   OR
ISOLATE / SUSPEND
CAIC-A14 is responsible for Shadow AI management.
The AISO is responsible for the corresponding governance decision.

## 34. AISO and Shadow MCP / Unauthorized Tools

If the production system uses:
- unregistered MCP;
- unauthorized tool;
- unapproved connector;
- bypassed gateway;
the AISO SHALL ensure the appropriate review.
For critical violations, use SHALL be:
- BLOCKED / ISOLATED / SUSPENDED
until the corresponding governance issue is resolved.

## 35. AISO and Monitoring Failure

If mandatory security monitoring becomes unavailable:
The AISO SHALL be notified according to the applicable risk profile.
For HIGH/CRITICAL systems, absence of mandatory monitoring MAY require:
- immediate escalation;
- execution restriction;
- suspension;
- emergency action.
CAIC-A21 defines monitoring failure detection.
CAIC-A11 defines the governance responsibility of the AISO.

## 36. AISO and Auditability

The AISO SHALL ensure the ability to prove:
- who appointed the AISO;
- when the appointment occurred;
- what authorities were provided;
- what decisions were made;
- what decisions were delegated;
- what exceptions were approved;
- when authority was changed;
- when the AISO was replaced.
AISO history SHALL be immutable according to CAIC-A10.

## 37. AISO and Critical Decisions

The following decisions SHALL have an explicit governance record:
- production approval;
- Risk Class approval;
- autonomy approval;
- critical exception;
- suspension;
- reactivation;
- material architecture change;
- material policy change;
- material sovereignty change;
- critical vendor access approval;
- critical override authority;
- certification/conformance statement.

## 38. AISO Is Not a Single Point of Security

The standard does not assume that system security depends on the constant presence of a human.
The AISO provides:
Governance Authority
But:
- CAIC-A16 → Runtime Enforcement
- CAIC-A17 → MCP Security
- CAIC-A18 → Agent Execution Control
- CAIC-A20 → Observability
- CAIC-A21 → Threat Monitoring
- CAIC-A23 → Execution Binding
- CAIC-A40 → Isolation
- CAIC-A41 → Network Enforcement
provide technical enforcement.
If the AISO is unavailable, the system SHALL NOT automatically receive expanded authority.

## 39. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every AI system requiring governance SHALL have a designated and accountable governance authority; MEDIUM, HIGH, and CRITICAL systems SHALL have an appointed AISO. |
| 2 | A LOW system MAY use a formally designated equivalent responsible authority only where permitted by CAIC-A7 and applicable requirements. |
| 3 | The AISO SHALL have sufficient authority to govern the system. |
| 4 | The AISO SHALL be accountable for governance decisions. |
| 5 | AISO decisions SHALL be attributable and auditable. |
| 6 | Business interests SHALL NOT override mandatory CAIC security requirements. |
| 7 | Delegation SHALL NOT transfer ultimate accountability or replace mandatory AISO appointment. |
| 8 | The AISO SHALL have access to required evidence. |
| 9 | The AISO SHALL NOT modify historical audit evidence. |
| 10 | Critical AISO decisions SHALL be recorded. |
| 11 | AISO absence SHALL trigger risk-based governance review. |
| 12 | AISO handover SHALL be formal and auditable. |
| 13 | The AISO SHALL participate in lifecycle governance. |
| 14 | The AISO SHALL oversee Shadow AI response. |
| 15 | The AISO SHALL receive security monitoring signals. |
| 16 | The AISO SHALL oversee governance coverage of applicable CAIC-defined threats, attack paths, security objectives, and control functions under the authoritative CAIC protocols; external taxonomy coverage SHALL NOT be required. |
| 17 | The AISO SHALL consider sovereignty requirements where applicable. |
| 18 | The AISO SHALL NOT be the single point of technical security. |
| 19 | The AISO SHALL participate in continuous improvement. |
| 20 | Emergency authority SHALL be available but governed. |
| 21 | Suspension authority SHALL be available to the AISO. |

## 40. Prohibited AISO Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| AISO without authority | PROHIBITED |
| AISO without accountability | PROHIBITED |
| Approval without evidence | PROHIBITED |
| Approval outside authority scope | PROHIBITED |
| Hidden delegation | PROHIBITED |
| Unauthorized exception | PROHIBITED |
| Silent Risk downgrade | PROHIBITED |
| Silent autonomy increase | PROHIBITED |
| Ignoring critical monitoring failure | PROHIBITED |
| Ignoring material sovereignty violation | PROHIBITED |
| Undocumented critical decision | PROHIBITED |
| Audit evidence modification by AISO | PROHIBITED |
| Business-pressure override of mandatory control | PROHIBITED |
| Permanent governance gap | PROHIBITED |
| Unattributed emergency decision | PROHIBITED |

## 41. Validation Requirements

CAIC-A11 SHALL be validated through CAIC-A4.
Minimum validation SHALL verify:
1. For MEDIUM, HIGH, and CRITICAL systems, an AISO is appointed during DESIGN and before CAIC-A12 G0/G1 procedures; for LOW systems, an AISO or permitted formally designated equivalent responsible authority is in place;
2. identity of the appointed AISO or permitted equivalent responsible authority is confirmed;
3. authority is defined;
4. scope of responsibility is defined;
5. Risk Class has approval;
6. Autonomy governance has approval;
7. required policies are approved;
8. critical decisions have evidence;
9. exceptions have approval within assigned authority and the canonical CAIC-A3 Exception Object requirements;
10. suspension authority exists;
11. emergency authority exists;
12. delegation is controlled and does not replace a mandatory AISO appointment;
13. AISO handover works;
14. AISO decisions are linked to CAIC-A10;
15. AISO receives critical security notifications;
16. the AISO receives and oversees applicable CAIC-defined security monitoring signals, threat and attack-path coverage, and material detection or validation coverage degradation; validation SHALL also verify, through review of relevant records and evidence, that:
    - the applicable CAIC-A1 §5.1 system-level threat assessment exists and addresses the elements applicable to the assessed system scope;
    - the assessment and its material technical dispositions are attributable and traceable to the relevant evidence and lifecycle records, where applicable;
    - material evidence limitations and unresolved uncertainty are visible to the governance authority;
    - the governance decision, including the documented decision of the authorized governance authority concerning acceptance of residual uncertainty, where permitted, and resulting restrictions, safeguards, escalation, or reassessment requirements, is documented where applicable;
    - Assessment Change Feedback and operational Intake Backlog / Overdue Feedback are distinguishable and handled according to their respective authoritative CAIC-A13 and CAIC-A5 requirements;
    - the AISO's review remains a governance sufficiency and oversight activity and does not replace the technical assessment authority of CAIC-A1 or the lifecycle coordination authority of CAIC-A13.

    No external taxonomy identifier or mapping is required.
17. sovereignty governance requirements are fulfilled where applicable.

## 42. Minimum Conformance

An AI system SHALL NOT claim full conformance with CAIC-A11 if applicable requirements do not provide:
1. designated responsible governance authority under the applicable Risk Class;
2. documented authority;
3. documented accountability;
4. Risk Classification oversight;
5. Autonomy oversight;
6. approval governance;
7. exception governance;
8. incident escalation;
9. lifecycle participation;
10. auditability;
11. suspension capability;
12. governance continuity;
13. required threat/security oversight;
14. applicable sovereignty oversight.
For MEDIUM, HIGH, and CRITICAL systems, appointment of an AISO is mandatory and SHALL NOT be waived by a Compliance Profile. For LOW systems, a formally designated equivalent responsible authority MAY satisfy the governance-role requirement only where permitted by CAIC-A7 and applicable governance requirements.

## 43. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core governance architecture |
| CAIC-A2 | Autonomy classification |
| CAIC-A3 | Policy governance |
| CAIC-A4 | Validation of AISO controls |
| CAIC-A5 | Compliance / assurance |
| CAIC-A6 | Emergency control |
| CAIC-A7 | Risk Classification |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | AI Security Posture |
| CAIC-A10 | Audit Evidence |
| CAIC-A12 | Approval Gates |
| CAIC-A13 | Lifecycle Governance |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime Enforcement |
| CAIC-A17 | MCP Security |
| CAIC-A18 | Agent Execution |
| CAIC-A19 | RAG Security |
| CAIC-A20 | Observability |
| CAIC-A21 | Threat / Behavior Monitoring |
| CAIC-A22 | Runtime Recovery |
| CAIC-A23 | Execution Model & Action Binding |
| CAIC-A24 | Workload Identity / Authentication Context |
| CAIC-A25 | Evidence Cryptographic Integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent Identity & Attestation |
| CAIC-A28 | Policy-as-Code |
| CAIC-A29 | Multi-Tenant Security |
| CAIC-A30 | Secrets & Key Management |
| CAIC-A31 | Supply Chain |
| CAIC-A32 | Model Registry |
| CAIC-A33 | Data Security & Privacy |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident Response |
| CAIC-A36 | Business Continuity |
| CAIC-A37 | Regulatory Mapping |
| CAIC-A38 | Governance Documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Execution Environment Isolation |
| CAIC-A41 | Network / External Communication |
CAIC-A11 does not replace any of the listed protocols.
