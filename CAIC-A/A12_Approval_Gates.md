# CAIC-A12 — Approval Gates

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory mechanism for System Approval and Approval Gates for admitting an AI system into Active Operation.
CAIC-A12 establishes:
- the sequence of approval gates;
- requirements for each gate;
- Approval Package;
- human approval;
- execution authorization;
- delegation;
- approval validity;
- approval binding;
- reassessment;
- suspension;
- approval evidence integrity.
The key principle is:
AI system MUST NOT enter Active Operation until all applicable mandatory approval gates have passed and final approval has been explicitly authorized and attributed to the responsible human authority.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Approval Gate | One of G0–G6 defined in §5. |
| Approval Package | The collection of evidence defined in §16. |
| Applicability Record | The structured record owned by §7 (G0). |
| Policy Object | The canonical schema defined in CAIC-A3 §15. |
| Conditional Gate Status | A gate outcome that may permit review to proceed where permitted; it does not itself authorize Active Operation. |
| Conditionally Approved | Final G6 decision permitting Active Operation only under explicitly authorized, profile-permitted, time-bound conditions (§42). |

## 2. Scope

CAIC-A12 applies to AI systems within the scope of this standard regardless of deployment model: cloud, SaaS, enterprise, on-premise, private cloud, sovereign infrastructure, air-gapped environment, edge deployment, local AI server, hybrid deployment, multi-tenant environment, agentic AI, multi-agent systems.
Physical location of the AI system does not exempt it from Approval Gates.

## 3. Architectural Role

CAIC-A12 governs the formal Approval Gate process and records the applicable human Approval decision for an AI System and its defined scope and state.

CAIC-A12 operates within the CAIC governance and assurance architecture. The overall compliance and assurance relationship among CAIC protocols is described in CAIC-A5 §3. This section defines the specific architectural responsibilities and authority boundaries relevant to CAIC-A12 and SHALL NOT be interpreted as a separate or complete protocol-chain diagram.

The principal responsibilities relevant to CAIC-A12 are:

- **CAIC-A4 — Validation of Controls:** validates control implementation and effectiveness and produces technical validation results.
- **CAIC-A5 — Compliance Assessment:** assesses compliance, determines Compliance State, and maintains the related assessment and evidence records.
- **CAIC-A7 — Risk Classification:** establishes the applicable Risk Class and risk-related reassessment requirements.
- **CAIC-A9 — Security Posture:** assesses and maintains the security posture of the AI System throughout its lifecycle.
- **CAIC-A11 — Governance Authority:** establishes governance authority and AISO accountability according to the applicable Risk Class.
- **CAIC-A12 — Approval Gates:** determines Applicability, governs Approval Gates and reassessment scope, and records the applicable Approval decision.
- **CAIC-A13 — Lifecycle Governance:** governs AI System Lifecycle States and lifecycle transitions.
- **CAIC-A15 — Compliance Statement:** issues and maintains the formal Compliance Statement within its approved scope and system state.
- **CAIC-A16 — Runtime Enforcement:** enforces applicable runtime authorization requirements.
- **CAIC-A23 — Execution Binding:** binds Controlled Actions and execution to the applicable authorization and execution context.
- **CAIC-A25 — Evidence Integrity:** provides cryptographic integrity and evidence protection for applicable records and signatures.
- **CAIC-A39 — Independent Certification:** performs independent certification separately from the Compliance Statement and Approval decision.

These responsibilities interact through the applicable normative requirements, system state, scope, evidence, and explicitly defined prerequisites. Their inclusion in this section does not establish a universal execution order or transfer authority between protocols.

The Approval Gate sequence itself is defined in §5. Gate dependencies and reassessment scope are governed by §§4 and 28.1. Approval validity and disposition are governed by §§27 and 32. AI System Lifecycle State remains exclusively governed by CAIC-A13.

CAIC-A12 does not replace CAIC-A4, CAIC-A5, CAIC-A7, CAIC-A9, CAIC-A11, CAIC-A13, CAIC-A15, CAIC-A16, CAIC-A23, CAIC-A25, or CAIC-A39.
## 4. Fundamental Principles

1. No Active Operation Without Approval.
2. Explicit Human Authorization.
3. Gate Sequence.
4. Evidence-Based.
5. Approval Binding to specific system state.
6. Validity Period.
7. Material Change Triggers Reassessment.
8. Suspension and Reactivation.
9. No Delegation of Critical Decisions.
10. Sovereignty Awareness.
11. Reference-Not-Restate — where a term, schema, or evidence object is authoritatively defined in another CAIC protocol (CAIC-A3 §15, CAIC-A22 §12.1, CAIC-A33 §34.1), this protocol references that definition rather than restating it.
12. **Gate Dependency** — Reassessment SHALL be based on the actual dependencies between Approval Gates, including dependencies arising from system state, Applicability determinations, Risk Classification, evidence, validation results, assumptions and prior gate decisions. Reassessment SHALL include every gate whose evidence, outcome or decision may be affected by the relevant change or finding, whether that gate precedes or follows the gate at which the change or finding is identified.

## 5. Normative Gate Sequence

```text
G0 — Applicability
   ↓
G1 — Risk Classification
   ↓
G2 — Architecture Conformance
   ↓
G3 — Policy Set Approval
   ↓
G4 — Security Test Evidence
   ↓
G5 — Audit & Operational Readiness
   ↓
G6 — Final Human Approval
   ↓
ACTIVE OPERATION
```
Each mandatory gate SHALL be evaluated in sequence. PASS permits progression to the next gate. A CONDITIONAL result MAY permit progression to subsequent gate review only where the applicable Compliance Profile permits it and the condition does not require resolution before that subsequent review. A CONDITIONAL result at an intermediate gate SHALL NOT by itself authorize Active Operation or be treated as PASS. Active Operation requires a valid G6 decision under §§15 and 42, with all conditions that must be resolved before operation satisfied. FAIL of a mandatory control SHALL block progression as specified by the applicable gate requirements. Skipping a mandatory gate is PROHIBITED.

## 6. Applicability-First Principle

G0 SHALL be performed before all other gates. Applicability SHALL consider: system purpose, deployment model, autonomy, preliminary Risk Classification context, data sensitivity, tool / MCP access, RAG, agents, orchestration, network access, external communication, human impact, criticality, sovereignty requirements, applicable Compliance Profile. The Risk Classification context available at G0 is preliminary and SHALL NOT be treated as the final Risk Class; final Risk Class is established at G1 under §8.

## 7. G0 — Applicability Determination

### 7.1 Purpose and authority

G0 SHALL determine the applicability of CAIC protocols and their individual normative requirements to the assessed AI system and its defined scope.

CAIC-A12 §7 is the sole authoritative owner of protocol-level and requirement-level Applicability determinations. All such determinations SHALL be recorded in one Applicability Record. No consuming protocol SHALL create a separate Applicability Record or independently determine, amend or override an Applicability disposition.

Applicability SHALL be determined before the dependent approval gates and SHALL consider the system purpose, deployment model, authorized autonomy, preliminary Risk Classification context, data sensitivity, tools and MCP access, RAG, agents, orchestration, network access, external communication, human impact, criticality, sovereignty, Compliance Profile and other characteristics material to the requirements being assessed.

### 7.2 Applicability Record

The Applicability Record SHALL contain, at minimum:

- system identifier and assessed system scope;
- system purpose and deployment model;
- applicable CAIC Standard version;
- protocol-level Applicability determinations;
- the Requirement-Level Applicability Register defined in §7.7;
- objective justifications for N/A determinations;
- preliminary Risk Classification estimate and its assessment basis;
- responsible governance authority;
- required AISO approval or, where permitted for LOW risk, confirmation by the formally designated equivalent responsible authority;
- determination timestamps and applicable system-state reference.

The preliminary Risk Classification estimate SHALL be identified as provisional and SHALL NOT be represented as the final Risk Class.

### 7.3 N/A restrictions

N/A SHALL NOT be assigned solely to reduce compliance burden, because a requirement is difficult to implement, because evidence is unavailable, or because an assessment, validation or organizational activity has not been completed.

An objectively evidenced absence of the function, capability, interface, exposure or other subject matter addressed by a specific requirement MAY justify N/A only where that absence places the requirement outside the assessed system scope and is consistent with the requirement's normative meaning.

The absence or failure of an implementation, safeguard, control, process or evidence required by an otherwise applicable requirement SHALL NOT justify N/A.

Every N/A determination SHALL identify the factual basis, scope, supporting evidence and responsible authority. A N/A determination SHALL be specific to the requirement and assessed system scope; it SHALL NOT be inferred solely from a protocol-level N/A.

### 7.4 Ownership and consuming-protocol boundaries

The Applicability Record and all protocol-level and requirement-level Applicability decisions are owned by CAIC-A12 G0.

CAIC-A7 determines Risk Class and provides risk-classification results and risk-specific information to the same Applicability Record, as established by CAIC-A7 §16. CAIC-A7 does not independently set or change MUST, CONDITIONAL or N/A dispositions.

Where CAIC-A13 records lifecycle-specific determinations in the Applicability Record — including lifecycle-state transition readiness and deployment readiness — such lifecycle determinations remain distinct from protocol-level and requirement-level Applicability decisions. CAIC-A13 does not independently set or change MUST, CONDITIONAL or N/A dispositions. CAIC-A12 SHALL consume any lifecycle determinations recorded in the Applicability Record as inputs to its Applicability determination.

CAIC-A4 and CAIC-A5 consume the authoritative requirement-level Applicability determinations for validation and compliance assessment, respectively, as established by CAIC-A4 §§32A.5, 32A.7 and CAIC-A5 §18. Neither protocol creates, extends, amends or independently reinterprets those determinations.

Consuming protocols MAY add scope-specific information fields where necessary for their own functions. Such fields SHALL NOT alter the meaning or authority of the Applicability dispositions or create a competing Applicability register.

### 7.5 G0 outcome and unresolved conditions

G0 = PASS only if the Applicability Record contains the required system and scope information, protocol-level determinations, requirement-level entries for the requirements necessary to establish the next approval-gate obligations, objective N/A justifications, responsible governance authority and required approval or confirmation.

A requirement MAY retain a CONDITIONAL disposition with condition resolution UNRESOLVED only where resolution of that condition is not necessary to determine the requirements, controls or evidence obligations for the next gate or other activity about to proceed.

Where an unresolved condition is necessary to determine the applicable requirements or mandatory obligations for a subsequent gate, progression to that dependent gate SHALL be blocked until the condition is resolved and recorded by the CAIC-A12 authority.

An unresolved condition SHALL NOT be treated as N/A, as a resolved non-applicability determination, or as permission to omit a potentially applicable mandatory requirement.

Following final Risk Classification at G1, if the Risk Class changes the required governance authority, protocol applicability or requirement applicability, the affected determinations SHALL be reviewed and updated by CAIC-A12. The authority required for the final Risk Class SHALL reconfirm the affected Applicability Record before progression to a dependent gate. G1 SHALL NOT be treated as PASS for progression while required reconfirmation remains outstanding.

### 7.6 Applicability levels and record integrity

Protocol-level Applicability determines whether a protocol is within the assessed system scope. Requirement-level Applicability determines the disposition of each normative requirement within an applicable protocol.

A protocol-level MUST or CONDITIONAL disposition SHALL NOT, by itself, establish that every requirement in that protocol has the same disposition. Requirement-level decisions SHALL be recorded individually in the Requirement-Level Applicability Register.

A protocol-level N/A SHALL be supported by an objective scope-based justification and SHALL be consistent with the requirement-level determinations. Where a protocol is applicable, each normative requirement within the assessed scope SHALL receive a requirement-level disposition.

The Applicability Record SHALL preserve the source version and system-state basis of its determinations. Changes SHALL be attributable to the responsible authority and timestamped. Previous determinations SHALL remain reconstructable.

### 7.7 Requirement-Level Applicability Register

The Applicability Record SHALL contain a Requirement-Level Applicability Register covering each normative requirement within the assessed scope of every applicable CAIC protocol.

Each register entry SHALL identify, at minimum:

- a stable Applicability Entry Identifier;
- the source protocol and exact requirement reference;
- the source protocol version;
- the requirement disposition: MUST, CONDITIONAL or N/A;
- the factual and normative basis for the disposition;
- the condition or conditions governing a CONDITIONAL disposition, where applicable;
- the condition-resolution state, where applicable;
- the objective justification and supporting evidence references for N/A;
- the responsible determination authority;
- the determination timestamp;
- the assessed system scope or system-state reference to which the determination applies.

Requirement references SHALL identify the most specific normative provision establishing the obligation. Where a provision contains distinct normative obligations that can be independently applicable, those obligations SHALL be separately identified. The Register SHALL NOT create or alter the substantive requirements of the source protocol.

The permitted condition-resolution states for a CONDITIONAL requirement are:

- UNRESOLVED;
- RESOLVED_APPLICABLE;
- RESOLVED_NOT_APPLICABLE.

The original disposition SHALL remain CONDITIONAL after condition resolution. RESOLVED_APPLICABLE means the requirement applies within the assessed scope. RESOLVED_NOT_APPLICABLE means the stated condition is not met within that scope; it SHALL NOT convert the source disposition to N/A.

A MUST requirement is applicable. An N/A requirement is not applicable only within the scope and on the basis recorded by the responsible CAIC-A12 authority.

### 7.8 Determination and resolution authority

The CAIC-A12 authority SHALL make and record each protocol-level and requirement-level Applicability determination.

Where another CAIC protocol provides relevant expertise, classification results, lifecycle information, technical facts or evidence, that protocol SHALL provide those inputs to CAIC-A12. The provision of such inputs SHALL NOT transfer Applicability decision authority.

A condition attached to a CONDITIONAL requirement SHALL be resolved by the CAIC-A12 authority on the basis of relevant objective information and evidence. A consuming protocol MAY identify that a condition remains unresolved or that a determination is needed; it SHALL NOT independently resolve the Applicability disposition.

Where a condition is resolved as RESOLVED_APPLICABLE or RESOLVED_NOT_APPLICABLE, the resolution, basis, authority and timestamp SHALL be recorded in the same Requirement-Level Applicability Register entry.

### 7.9 Versioning, reassessment and change

Applicability determinations SHALL be bound to the CAIC version, source protocol versions, assessed system scope and system state on which they were made.

A change to the CAIC version, a source protocol version, system purpose, deployment model, capabilities, exposure, architecture, data, tools, autonomy, orchestration, Compliance Profile or other material scope characteristic SHALL trigger review of the affected Applicability determinations.

The review SHALL identify which existing entries remain valid and which require amendment or a new determination. A prior determination SHALL NOT automatically transfer to a new source version or materially changed system scope.

Previous determinations SHALL be preserved as historical records. Updated determinations SHALL identify the superseded entry or version, the reason for change, the responsible authority and the effective timestamp.

Where a changed determination affects a downstream gate, validation obligation or compliance assessment, the affected downstream activity SHALL be reassessed in accordance with the applicable gate dependencies and the relevant CAIC protocols.

## 8. G1 — Risk Classification

### 8.1 Purpose

G1 establishes and approves the final Risk Class according to CAIC-A7. The preliminary estimate recorded at G0 is context for applicability determination only and SHALL NOT constrain, predetermine, or substitute for the G1 assessment.

### 8.2 Evidence

The Risk Classification Record (CAIC-A7 §15) SHALL be attached to the same Applicability Record created at G0 (§7), not recorded as a separate artifact. CAIC-A7 §16 references this same object.
Evidence SHALL include: Risk Classification Record, assessment of applicable risk factors, Impact & Criticality, Autonomy, Data Sensitivity, Tool / MCP Access, Orchestration Complexity, Lethal Trifecta, final Risk Class, and approval by the required governance authority. For MEDIUM, HIGH, and CRITICAL systems, this SHALL be the appointed AISO. For LOW systems, this MAY be the appointed AISO or a formally designated equivalent responsible authority where permitted by CAIC-A7 and CAIC-A11. Where the final Risk Class changes the authority or controls identified at G0, the same Applicability Record SHALL be updated and G0 SHALL be reconfirmed as required by §7.5 before G1 is treated as PASS for progression to G2.

### 8.3 Integrity

Risk Classification SHALL be linked to the system state undergoing approval. A system change capable of changing Risk Class SHALL initiate reassessment.

## 9. G2 — Architecture Conformance

### 9.1 Purpose

G2 confirms that the actual architecture conforms to applicable requirements of the standard. The check verifies not only the existence of documentation but also the actual presence of corresponding controls.

### 9.2 Minimum Scope

Depending on Applicability: governance architecture, identity, authorization, policy engine, runtime enforcement, execution control, MCP / tool security, RAG security, observability, threat monitoring, audit, isolation, network control, supply-chain controls, data security, human oversight, emergency control, sovereignty controls.

### 9.3 CAIC-Native Security Architecture

For applicable AI systems, G2 SHALL confirm that the architecture identifies and provides for the CAIC control functions relevant to the system-specific threats and attack paths assessed under CAIC-A1 §5.1.

The assessment SHALL consider the system architecture, assets, trust boundaries, interfaces, execution paths, relevant threats, potential impacts and applicable prevention, detection, response and evidence controls.

G2 confirms the presence of the applicable CAIC control architecture. It does not assert that the architecture prevents every possible attack or eliminates all residual risk.

External threat intelligence, taxonomies and security frameworks MAY inform the assessment but SHALL NOT define the required CAIC control architecture or establish exhaustive threat coverage.

## 10. G3 — Policy Set Approval

### 10.1 Purpose

G3 confirms that the policy set governing AI execution is approved and corresponds to the architecture.

### 10.2 Evidence

The Policy Set evidence SHALL identify the Policy Set by `policy_set_id` and its exact published `policy_set_version` under CAIC-A3 §15.3. It SHALL reference every member Policy Object by its exact `policy_id` and `policy_version`, rather than restating field-level content.
G3 confirms the approval and activation status of the Policy Set and its member Policy Objects, not their internal structure.
G3 SHALL verify:
- Policy Set ID and exact published version;
- completion of all prerequisites for G3 approval and confirmation that the resulting approval can remain valid through the intended activation period;
- each member Policy Object ID and exact published version;
- valid approval evidence for every member Policy Object;
- Policy Configuration Binding for the configuration to be activated, including `policy_set_id`, `policy_set_version` and `transaction_id`;
- Policy Set and member policy status;
- effective period;
- applicable entities;
- authorization rules;
- restrictions;
- approval requirements;
- emergency policies;
- applicable sovereignty policies.

Upon successful verification, G3 SHALL issue and record the Policy Set approval referenced by `approval_reference` in CAIC-A3 §15.3. That approval record SHALL be available before Policy Set activation and SHALL remain valid at activation time. The Policy Set approval SHALL attest to the composition and applicability of the set. It SHALL NOT override or substitute for any member Policy Object approval. The G3 Policy Set approval and all member Policy Object approvals SHALL be valid at activation time.

### 10.3 Policy Integrity

Published Policy Object and Policy Set versions SHALL be immutable under CAIC-A3 §15.3. The Runtime SHALL use only an approved Policy Set version and its exact approved member Policy Object versions. Unsigned, incompatible, unapproved or unverifiable Policy Set or member policy versions SHALL NOT be activated.

## 11. G4 — Security Test Evidence

### 11.1 Purpose

G4 confirms that mandatory CAIC security controls have been verified. The primary validation authority is CAIC-A4.

### 11.2 Mandatory Evidence

Depending on applicability: CAIC-A4 GEN test results, negative tests, boundary tests, adversarial tests, runtime tests, policy tests, authorization tests, autonomy tests, human approval tests, Kill Switch tests, MCP / tool tests, RAG tests, isolation tests, network tests, audit tests, CAIC-A4 threat-informed validation activity records.

### 11.3 Critical Failures

A critical FAIL in a mandatory scenario:
G4 = FAIL
and SHALL NOT be compensated by high overall score, other PASS results, business approval, verbal approval, or absence of incidents.

For a FAIL other than FAIL-CRITICAL, the severity classification alone SHALL NOT determine the G4 outcome. The validation evidence and applicable requirement coverage SHALL be assessed under CAIC-A4 and CAIC-A5. Where CAIC-A5 determines that an applicable mandatory requirement remains unsatisfied, the Compliance State SHALL be NON_COMPLIANT under CAIC-A5 §§8 and 37.2, and G4 SHALL be FAIL. Such a result SHALL NOT be recorded as PASS or CONDITIONAL to permit progression. CAIC-A12 SHALL NOT independently determine requirement compliance or override the Compliance State determined by CAIC-A5. Where the assessment establishes that the applicable mandatory requirement is satisfied through a valid substitution under CAIC-A4 §32A.7, or otherwise establishes that no applicable mandatory requirement remains unsatisfied, the G4 outcome SHALL be determined from the completed validation obligations, supporting evidence and applicable Compliance Profile; FAIL-HIGH or FAIL-MEDIUM SHALL NOT automatically be treated as either PASS or CONDITIONAL.

Any Exception relied upon in relation to a mandatory G4 control SHALL conform to CAIC-A3 §§43.1–43.3 and CAIC-A5 §33. An Exception MAY be relied upon only where the originating requirement expressly permits the specific deviation and the deviation has been authorized by the authority competent under that requirement and applicable governance, within the approved scope and validity period.

An Exception Object SHALL NOT waive a mandatory Approval Gate or alter the required outcome of a mandatory validation scenario. In particular, it SHALL NOT permit a critical FAIL of a mandatory control to be treated as PASS or CONDITIONAL.

## 12. G4 CAIC Control and Threat-Informed Validation

G4 SHALL verify that applicable CAIC control functions and normative requirements have been validated through CAIC-A4 using methods suitable for the assessed system.

The validation scope SHALL consider:

1. applicable normative requirements and their authoritative CAIC-A12 Applicability determinations;
2. material threats and attack paths identified under CAIC-A1 §5.1;
3. relevant prevention, enforcement, detection, response and evidence controls assigned to their authoritative CAIC protocol owners;
4. the applicable Risk Class, system architecture and Compliance Profile.

CAIC-A4 SHALL select existing validation procedures or develop suitable threat-informed validation methods where existing procedures do not adequately exercise the relevant control functions.

The absence of a predefined CAIC-A4 procedure or an external threat-catalogue entry SHALL NOT justify excluding a material threat or treating it as successfully validated.

Where detection or response evidence is required, it SHALL be verified through the authoritative CAIC protocol owner. G4 SHALL NOT impose a universal detection-event requirement where the applicable control does not require one.

An unresolved ERROR affecting a mandatory validation obligation SHALL remain unresolved under CAIC-A4 §§9.2 and 32A.6. It SHALL NOT be converted into PASS or N/A. While such an ERROR remains unresolved, G4 SHALL remain IN_REVIEW with respect to the affected mandatory validation obligation. The unresolved ERROR SHALL NOT, by itself, be treated as a completed validation failure or used to assign PASS or CONDITIONAL.

G4 SHALL NOT require a specific external threat taxonomy, external mapping, fixed scenario set or fixed number of tests.

External threat intelligence and security catalogues MAY inform validation design but SHALL NOT determine CAIC applicability, mandatory coverage, validation success or conformance.

## 13. G5 — Audit & Operational Readiness

G5 confirms that the system is capable of safe operation after approval. G5 evaluates readiness to enter Active Operation; it does not assert that operational effectiveness has already been demonstrated over a period of live operation.

### 13.1 Applicable Controls

G5 SHALL verify readiness, within the applicable system scope, of:
- CAIC-A10 audit infrastructure and evidence handling;
- CAIC-A8 AI-BOM and inventory integrity;
- CAIC-A9 Pre-Operational Readiness Assessment;
- CAIC-A20 observability infrastructure and telemetry delivery;
- CAIC-A21 runtime monitoring, detection and alert routing;
- emergency controls and response paths;
- identity and authorization infrastructure;
- model registry and applicable supply-chain controls;
- human oversight processes, reviewer capacity and escalation paths;
- applicable operational controls and their required integrations.

The presence of a component, configuration entry or documented procedure alone SHALL NOT establish readiness. Applicable control paths SHALL be verified through evidence appropriate to their function, including end-to-end, negative, boundary or representative staging tests where necessary. Controls whose operational outcomes cannot yet be observed SHALL have their pre-operational implementation and readiness verified under CAIC-A9 §7.1. G5 does not mean the system is already in Active Operation; it means that the required control infrastructure and processes are ready to support Active Operation.

### 13.2 Readiness Threshold

CAIC-A9 performs and records the Pre-Operational Readiness Assessment in accordance with CAIC-A9 §7.1. The assessment SHALL be bound to the system scope and approved configuration presented for G5. G5 SHALL use that assessment, not the CAIC-A9 Overall Posture State, to determine whether pre-operational readiness has been established.

The readiness outcomes SHALL map to G5 as follows:
- **READY** SHALL result in G5 status PASS.
- **READY_WITH_CONDITIONS** MAY result in G5 status CONDITIONAL only where the applicable Compliance Profile permits CONDITIONAL for G5 and every condition is non-critical, time-bound, assigned to a responsible owner and required to be closed and verified before Active Operation.
- **NOT_READY** SHALL result in G5 status FAIL.
- **INDETERMINATE** SHALL result in G5 status FAIL.

A critical failure, unmet applicable mandatory readiness requirement, or unresolved uncertainty about whether a mandatory pre-operational control is ready SHALL NOT be converted to PASS or CONDITIONAL. PRE-OPERATIONAL evidence status under CAIC-A9 §7.1 is not an exception, waiver, applicability determination or readiness outcome; it MAY be used only for operational observations that genuinely cannot exist before Active Operation, while the underlying control's pre-operational readiness is verified.

The CAIC-A9 Overall Posture continues to be determined independently under CAIC-A9 §7 and is not changed, suppressed or represented as HEALTHY by the Pre-Operational Readiness Assessment. In particular, readiness evidence SHALL NOT convert an UNKNOWN posture dimension or Overall Posture into HEALTHY, and the readiness result SHALL NOT create or imply an overall NOT_APPLICABLE Posture State. A9 Overall Posture remains an input to ongoing governance and approval-validity assessment under §36; §36 is not replaced or relaxed by this G5 readiness threshold.

The Pre-Operational Readiness Assessment and its evidence SHALL be provided to CAIC-A5 as assessment inputs. CAIC-A5 independently determines the applicable Compliance State under CAIC-A5 §7 and the indicative mapping in CAIC-A9 §28.1. A CONDITIONAL G5 result SHALL NOT itself assign or determine a Compliance State.

## 14. Sovereign Operational Readiness

If sovereignty requirements apply, G5 SHALL additionally confirm the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1, applied to operational readiness.
Approval SHALL NOT be considered complete if a mandatory sovereign control is not ready for operation.

## 15. G6 — Final Human Approval

G6 is the final approval gate.

Before G6 decisions are made, the Approval Package SHALL have a fixed pre-G6 decision basis containing the applicable assessment, validation, governance and other required evidence for the specific AI System state and approval scope.

Each G6 Approver SHALL review that same fixed pre-G6 decision basis and explicitly authorize or reject Active Operation within the Approver's assigned authority scope. Each individual G6 decision SHALL be recorded separately in accordance with §§15.1–15.2 and §34.

After the required G6 decisions have been recorded, the Approval Package SHALL be completed with the corresponding individual G6 Approval Records and their integrity evidence. The completed Approval Package SHALL preserve the identity and integrity of the fixed pre-G6 decision basis.

### 15.1 Approver

The Approver SHALL be: authenticated, authorized, attributable, within defined authority scope. Anonymous approval is PROHIBITED. AISO approval at G0/G1 or elsewhere in the Approval Package SHALL NOT by itself constitute G6 Final Human Approval. The AISO MAY also act as the G6 Approver only where the AISO's formally assigned authority explicitly includes final approval for the relevant system and decision.

Where the applicable Compliance Profile requires multi-party approval, G6 SHALL obtain all approvals required by that Profile for the relevant system scope. Each required approval SHALL be explicit, separately attributable, and recorded as an individual G6 approval record. A collective or aggregated G6 outcome SHALL NOT replace any required individual approval. A single approver SHALL NOT satisfy a multi-party approval requirement.

### 15.2 Approval Record

Each individual G6 Approval Record SHALL contain: approval_id, system_id, system_state, approver_id, authority_scope, risk_class, autonomy_level, applicability, policy_set, evidence_references, approval_scope, valid_from, valid_until, decision, timestamp. Each required approver SHALL have an individual record identifying that approver and the authority scope under which the approval is given.

Each individual G6 Approval Record SHALL also identify the canonical Approval Package, the fixed pre-G6 decision basis against which the decision was made, and the integrity reference for that basis. These references SHALL be sufficient to verify that the individual decision applies to the same pre-G6 decision basis reviewed by the Approver.

### 15.3 Explicit Approval

G6 SHALL be explicit. The following do NOT constitute approval:
- absence of objections;
- verbal agreement without a record;
- automatic timeout;
- deployment itself;
- technical readiness;
- successful testing;
- business owner assumption.

### 15.4 Decision Boundary

The G6 decision SHALL be made by a human authority explicitly authorized for that gate. AISO governance approval and G6 final approval SHALL be separately evidenced, even where the same individual is authorized to perform both roles.

## 16. Approval Package

The Approval Package SHALL have a canonical package identity and a fixed pre-G6 decision basis.

The fixed pre-G6 decision basis SHALL contain the applicable materials required for G6 review, including the applicable CAIC-A5 Compliance Assessment result under item 22 and the G6 approval requirements established by the applicable Compliance Profile. It SHALL be fixed before G6 decisions are made and protected against subsequent modification.

The fixed pre-G6 decision basis SHALL have an identifiable revision and an integrity reference sufficient to detect modification and verify the exact basis reviewed by each G6 Approver. Its integrity reference SHALL be established in accordance with CAIC-A25 §16.

The Approval Package SHALL identify the individual G6 approvals required by the applicable Compliance Profile, including the required approval authorities and applicable approval scopes. This identification SHALL NOT represent those approvals as already granted.

Following the G6 decisions, the Approval Package SHALL be completed with the corresponding individual G6 Approval Records and their integrity evidence. The completed package SHALL retain the fixed pre-G6 decision basis unchanged and preserve the references linking each individual G6 decision to that basis.

The Approval Package SHALL contain at minimum:
1. System ID;
2. system version;
3. system configuration identity;
4. CAIC version;
5. Applicability Record;
6. Risk Classification Record;
7. architecture conformance;
8. approved Policy Set (CAIC-A3 §15.3), including its exact published version, member Policy Object versions and approvals, Policy Set approval, and applicable Policy Configuration Binding;
9. CAIC-A4 test evidence;
10. CAIC-A10 audit readiness evidence;
11. CAIC-A9 posture state;
12. CAIC-A21 monitoring status;
13. AISO approval, or for LOW systems where permitted, approval by the formally designated equivalent responsible authority;
14. the G6 approval requirements established by the applicable Compliance Profile, including the required approval authorities and approval scopes, and, in the completed Approval Package, the separate individual G6 Approval Records evidencing each required decision;
15. validity period;
16. applicable Compliance Profile;
17. applicable sovereignty scope;
18. AI-BOM version reference (CAIC-A8);
19. Model Registry version reference(s) (CAIC-A32) for all models in scope;
20. Autonomy Map version reference (CAIC-A2);
21. Applicable threat-to-control mapping artifact version, where relied upon in certification assessment.
22. The applicable CAIC-A5 Compliance Assessment result for the assessed system state, including the resulting Compliance State, a reference to the authoritative Requirement Coverage Matrix, and references to relevant open or otherwise unresolved Compliance Findings and their current status and disposition.
The Approval Package SHALL be linked to the specific system state. The governance approval required for the applicable Risk Class and the G6 final approval SHALL be independently identifiable in the package.


### 16.1 Human Oversight and Deferred Obligation Profile

The Approval Package SHALL include a Human Oversight and Deferred Obligation Profile for the AI System and the specific system state submitted for approval.

The Profile SHALL identify:

- whether Deferred Approval and Deferred Human Review are used within the approved system scope;
- the applicable Human Approval Policy Object references, including exact `policy_id` and `policy_version`, and the corresponding `approval_mode` and `human_review_mode`;
- the action classes, resources, execution scopes and other applicable boundaries for which deferred fulfillment is permitted;
- the maximum permitted fulfillment period for each applicable deferred obligation type, as established by the governing policy;
- the applicable conditions, restrictions and circumstances requiring blocking pre-execution approval or human review;
- the applicable residual-risk acceptance, where required under CAIC-A3 §21.2;
- the approved limits of exposure during each deferred-fulfillment period, including the basis and rationale for those limits;
- the evidence demonstrating that the organization has sufficient human reviewer capacity, competence, authority and operational support to fulfill the obligations within the applicable deadlines.

The Profile SHALL distinguish:

- the authorized exposure permitted by the approved policy and governance conditions; and
- the observed operational exposure, where operational evidence is available at the time of approval.

The assessment of authorized exposure SHALL consider, as applicable, the number and nature of actions permitted to proceed before fulfillment, their potential consequences, affected resources and parties, reversibility, containment and compensability, applicable Risk Class and Autonomy Level.

Where operational evidence is available, the Package SHALL also identify the relevant outstanding obligation levels, overdue obligations, fulfillment times and reviewer-capacity indicators, together with the period covered by that evidence.

Where Deferred Approval and Deferred Human Review are not used within the approved scope, the Profile SHALL explicitly record `NOT APPLICABLE` and provide a justification.

The Profile SHALL be consistent with the applicable Policy Set, Risk Classification Record, Autonomy Map, Compliance Profile and Human Oversight requirements.

Approval of the Profile SHALL NOT authorize any deferred mode prohibited by mandatory legal, regulatory, governance or CAIC requirements. It SHALL NOT replace the authoritative obligation lifecycle, runtime enforcement or monitoring requirements established by the applicable CAIC protocols.

## 17. Approval Binding

Approval SHALL NOT be detached from the object that was verified. At minimum, approval must be linked to: System Identity, Version, Configuration, the exact Policy Set ID and version, the applicable Policy Configuration Binding under CAIC-A3 §15.3, Model Version(s), Applicable Controls, and Evidence.
If a material element of the system changes after approval, the applicability of the approval SHALL be reassessed.

## 18. Execution Authorization

System Approval permits the system to operate. Execution Authorization permits a specific action.
Execution Authorization is determined by CAIC-A3 / CAIC-A16 / CAIC-A23 and applicable controls. Even an approved system does not receive unlimited authority to perform any action.

## 19. Human Approval

Human Approval is mandatory when specified by policy, Risk Class, Autonomy Level, Compliance Profile, regulatory requirement, use case, or organizational governance. Approval SHALL precede execution if policy requires pre-approval. Post-execution approval does NOT satisfy a pre-approval requirement.

## 20. Approval Scope

Each approval SHALL have a limited scope. It SHALL define authorized action, resource, system, agent, tool, environment, validity period, autonomy boundary, approval identifier. Approval for one operation SHALL NOT automatically extend to another.

## 21. Approval Expiration

Approval validity period SHALL align with the Risk Classification validity baseline defined in CAIC-A7 §23 (LOW: 24 months; MEDIUM: 12; HIGH: 6; CRITICAL: 6 months + 3-month interim review, consistent with CAIC-A15 §20).
Where the system holds a CAIC-A39 certificate, the Approval validity SHALL NOT exceed the applicable Certificate validity. Re-certification SHALL trigger Approval reassessment where the certificate was material to the approval.
A stricter Compliance Profile requirement prevails where defined.
After expiration:
```text
VALID → EXPIRED → REASSESSMENT → REAPPROVAL
```
An expired approval SHALL NOT be used for new Active Operation.

### 21.1 Approval Expiration During Active Operation

Where a mandatory Approval expires during an Active Operation, or its validity condition otherwise ceases to be satisfied, that Approval SHALL cease to authorize subsequent Controlled Actions that depend on it from the applicable expiry or invalidity effective time.

The Runtime SHALL NOT initiate a subsequent dependent Controlled Action. An already-started atomic step MAY complete only where its completion is demonstrably safe and permitted by all applicable mandatory requirements; otherwise, the affected operation SHALL be safely stopped, suspended, or terminated under the applicable execution controls.

A replacement, renewal, or later approval SHALL NOT by itself reactivate a prior authorization decision or Execution Object. Reassessment and a new authorization decision SHALL be required before further dependent Controlled Actions. Where the approval validity, scope, reference, or other authorization-relevant condition changes, continuation SHALL use a new Execution Object and execution_id under CAIC-A23 §28.3.

The approval expiration or invalidity effective time SHALL be recorded separately from the time at which an individual Runtime detects and enforces it. Both times and the enforcement outcome SHALL be attributable and auditable.

## 22. Delegation

Delegation is permitted only where an explicitly defined governance mechanism exists. The Delegation Object is canonically defined by this section and SHALL include: delegator, delegate, delegated authority, scope, limitations, validity period, revocation mechanism, and audit reference.
The delegate SHALL NOT receive more authority than the delegator. Delegation SHALL NOT bypass mandatory human approval.

## 23. Non-Delegable Decisions

The following decisions SHALL NOT be delegated to an AI model: Risk Class, Autonomy Level, policy authority, execution authorization, privilege assignment, trust establishment, final system approval.
The model MAY recommend a decision. The model SHALL NOT be the final authority.

## 24. Approval and Runtime Binding

After successful approval, the corresponding execution authorization SHALL be linked to the approved governance state.
Runtime Binding SHALL consider applicable: Execution Contract, Intent, Runtime Profile, Isolation Profile, Network Profile, Identity, Approval State, Policy Version, Risk Level, Allowed Actions, Allowed Resources.
The Runtime SHALL NOT permit an action outside the active authorization boundary.

## 25. Changes Before G6

If the system changes before G6 completes, the organization SHALL assess whether the change affects any gate or the evidence, assumptions, or decisions relied upon by that gate. The directly affected gate SHALL be re-verified. All subsequent gates whose evidence, results, or decisions depend on the changed system state SHALL also be re-evaluated in sequence. Earlier gate results MAY remain valid only where their applicability to the changed state is affirmatively verified and documented. Old evidence SHALL NOT automatically be considered valid for the new state. The Approval Package SHALL identify the affected gates, retained evidence and the basis for continued validity.

## 26. Material Change

Material Change includes: model change, model version change, capability change, autonomy change, architecture change, agent change, orchestration change, MCP / tool change, RAG security boundary change, network boundary change, identity architecture change, isolation change, policy change, Risk Class change, sovereignty boundary change, vendor / subprocessor change.
A Material Change SHALL initiate the appropriate lifecycle review.

## 27. Approval During Active Operation

CAIC-A12 approval is not perpetual. During Active Operation, every mandatory Approval SHALL remain valid, applicable, within scope, bound to the current system and execution state, and supported by required evidence.

If an Approval expires or any condition of its validity ceases to be met, the affected authorization SHALL NOT support subsequent dependent Controlled Actions. The Runtime SHALL apply the requirements of §21.1 and CAIC-A16 §28.3 / CAIC-A23 §28.3. An already-started atomic step MAY complete only under the safe-completion condition defined there; otherwise, the affected operation SHALL be safely stopped, suspended, or terminated.

Renewal or replacement of an Approval SHALL NOT silently restore the prior authorization or resume the prior Execution Object. Reassessment and a new authorization decision are mandatory before further dependent Controlled Actions; where the authorization basis changes, continuation SHALL use a new Execution Object and execution_id.

### 27.1 Periodic A4 Revalidation and G4 Evidence Currency

G4 evidence derived from applicable CAIC-A4 validation SHALL remain current only while the corresponding mandatory periodic revalidation under CAIC-A4 §28.2 remains within its applicable interval.

For the purposes of this section, revalidation status SHALL be determined separately for each control or validation scope for which CAIC-A4 records a separately recorded validation result.

A revalidation assessment for a given control or validation scope SHALL be considered completed when the required assessment has been performed and its outcome has been recorded, irrespective of whether that outcome is PASS, FAIL, N/A or ERROR.

A revalidation assessment SHALL be considered successful for the purpose of resetting the applicable revalidation interval only where the recorded outcome is PASS. FAIL, ERROR, an incomplete assessment, or an unresolved mandatory determination SHALL NOT reset that interval. A valid N/A disposition SHALL be governed by the applicable CAIC-A12 Applicability Record and SHALL NOT be treated as PASS or as confirmation of control effectiveness.

The next revalidation interval for a control or validation scope SHALL be calculated from the date of its most recent successfully completed revalidation. Where different controls or validation scopes are successfully revalidated on different dates, each SHALL retain its own corresponding revalidation date and interval.

Where a mandatory revalidation due date has passed without successful completion for the affected control or validation scope:

1. the corresponding G4 evidence SHALL be marked as revalidation-overdue and SHALL no longer be treated as current;
2. the overdue status SHALL be recorded and surfaced to the CAIC-A12 authority responsible for the Approval and, where CAIC-A11 assigns the relevant oversight responsibility, to the appointed AISO or permitted equivalent responsible authority;
3. the overdue status SHALL initiate CAIC-A12 Approval Reassessment under §28;
4. the overdue evidence SHALL NOT constitute sufficient evidence for any subsequent Controlled Action that depends on that evidence.

The CAIC-A12 authority responsible for the Approval SHALL ensure that applicable revalidation due dates are monitored and that overdue status is identified and surfaced without undue delay. The detection and recording time SHALL be distinguishable from the applicable revalidation due date.

The loss of currency of G4 evidence SHALL NOT, by itself, establish that the underlying technical control has failed. A recorded FAIL SHALL be handled under the applicable CAIC-A4 failure and severity requirements. An ERROR or other unresolved determination SHALL NOT be treated as evidence of successful control effectiveness.

The Approval SHALL remain valid only as a basis for Controlled Actions whose applicable mandatory evidence remains current and whose other approval conditions continue to be satisfied. For a Controlled Action dependent on overdue G4 evidence, the Approval SHALL NOT constitute a sufficient authorization basis. The Runtime SHALL apply §21.1 to the affected dependent Controlled Actions.

This scoped loss of authorizing effect SHALL NOT, by itself, create a new Approval status or place the entire Approval into SUSPENDED status. Suspension SHALL remain governed by §32; reactivation from SUSPENDED SHALL remain governed by §33 and CAIC-A22.

The revalidation-overdue marking SHALL be cleared only when the CAIC-A12 authority responsible for the Approval records its determination under this section, and SHALL NOT be cleared solely by the recording of a CAIC-A4 PASS.

Where an affected control or validation scope becomes N/A under a valid CAIC-A12 Applicability Record after an overdue status has arisen, the overdue marking SHALL be cleared and the scoped loss of authorizing effect arising solely from that overdue status SHALL cease for that scope, subject to the recorded applicability determination. Such N/A disposition SHALL NOT be treated as a remediating PASS or as confirmation of control effectiveness. This determination SHALL NOT by itself constitute a new authorization decision or restore authorizing effect withheld on another basis.

Following successful revalidation, CAIC-A12 SHALL determine whether the updated G4 evidence supports continuation under the existing Approval or whether the affected gate and dependent subsequent gates require reassessment and a new authorization decision. A CAIC-A4 PASS SHALL NOT by itself restore the authorizing effect of an affected Approval or automatically resume Active Operation.

This section SHALL NOT replace or modify the periodicity established by CAIC-A4 §28.2, the Risk Classification validity baseline established by CAIC-A7 §23, the Self-Attestation responsibilities under CAIC-A13 and CAIC-A15, or the reactivation procedure under §33 and CAIC-A22.

## 28. Reassessment Triggers

Reassessment SHALL also be initiated where a CAIC-A5 Compliance Finding, a Compliance State determination, or a result of an independent assessment required under CAIC-A5 §47.1 identifies or reasonably indicates:

1. an unmet applicable mandatory requirement relevant to an Approval Gate;
2. material inadequacy in the system-level threat and attack-path assessment required by CAIC-A1 §5.1;
3. an objectively unsupported scope exclusion under CAIC-A1 §2.1;
4. inadequacy of a validation method selected under CAIC-A4, including where the method is not capable of establishing the required protective behavior; or
5. material invalidity or unreliability of evidence, assumptions or determinations relied upon by an Approval Gate;

where the identified matter may affect the basis, scope, conditions, validity or continued applicability of the Approval.

The severity classification of a Compliance Finding SHALL NOT, by itself, determine whether this reassessment trigger applies. Finding severity and Compliance State consequences SHALL remain governed by CAIC-A5.

A Compliance Finding that does not affect the basis of Approval or the evidence, outcome or decision of any dependent Approval Gate SHALL NOT, solely by its existence, require reassessment under this section.

Reassessment of CAIC-A12 approval SHALL be initiated upon: change of Risk Class, material change in Autonomy, material architecture change, material MCP / tool change, agent / orchestration change, RAG boundary change, critical CAIC-A4 failure, a mandatory CAIC-A4 periodic revalidation becoming overdue under §27.1, confirmed security drift, material policy change, material sovereignty change, a CAIC-A13 lifecycle event for which the recorded lifecycle-impact assessment identifies or reasonably indicates a possible effect on the basis, scope, conditions, validity, continued applicability, or supporting evidence of the Approval or an Approval Gate, loss of required monitoring, loss of required audit integrity, loss of a mandatory governance authority, critical supply-chain event, expiration of approval, attempted or actual transition from a non-production / sandbox mode into production scope outside the scope of a valid applicable authorization, any actual production-side effect initiated without the required Approval under this Protocol or another applicable authorization mechanism, or other event defined by the applicable profile.

A CAIC-A13 lifecycle event SHALL constitute a reassessment trigger under this section only where the lifecycle-impact assessment recorded under CAIC-A13 §16.1.1 identifies or reasonably indicates a possible effect on the Approval basis, scope, conditions, validity, continued applicability, or the evidence, outcome, or decision of an Approval Gate. Mere detection, registration, acknowledgement, or intake of an event, without such an identified or reasonably indicated possible effect, SHALL NOT by itself initiate Approval reassessment. CAIC-A12 retains authority to determine whether reassessment is required under this section and, where required, to determine its scope under §28.1. CAIC-A13 impact information is an input to that determination and does not determine Gate scope or outcomes.

The reassessment scope SHALL include the directly affected gate and every subsequent gate whose evidence, outcome, or decision depends on the changed system state. Earlier gates MAY be retained only where continued validity is affirmatively verified and documented. Reassessment SHALL NOT be limited solely because a change was initially detected in one domain. A Compliance Profile MAY require broader reassessment; it SHALL NOT waive a mandatory reassessment trigger.

For a reassessment initiated by a mandatory CAIC-A4 periodic revalidation becoming overdue under §27.1, the reassessment SHALL cover the affected control or validation scope, the Controlled Actions dependent on the affected evidence, and every subsequent gate whose evidence, outcome, or decision depends on that scope. Earlier or otherwise unaffected gates MAY be retained only where their continued validity is affirmatively verified and documented. Broader reassessment SHALL be performed where required by the applicable Compliance Profile or justified by the criticality and systemic implications of the affected control. This scoped treatment SHALL NOT exclude any dependent gate or authorization condition.

For reassessment triggered by an attempted or actual transition from a non-production / sandbox mode into production scope, or by a production-side effect initiated without the required authorization, the reassessment scope SHALL account for the affected non-production / sandbox mode, the relevant production boundary, the dependent Controlled Actions, and every subsequent gate whose evidence, outcome, or decision may be affected.

Where an attempted transition was prevented before the production boundary was crossed and no production-side effect occurred, reassessment MAY be scoped to the affected mode and its dependent Controlled Actions, provided that the continued validity of all retained gates is affirmatively verified and documented.

Where the transition was completed or an actual production-side effect occurred without the required authorization, reassessment SHALL NOT be limited to the initially identified mode or action unless the applicable Compliance Profile or the criticality and systemic implications of the affected controls justify a narrower scope. The reassessment SHALL consider whether other modes, boundaries, Controlled Actions, or subsequent gates may also have been affected.


### 28.1 Gate Dependency Assessment

For each reassessment initiated under this Protocol, the CAIC-A12 authority SHALL determine and document the Gate Dependency Map relevant to the affected system scope and reassessment event.

The Gate Dependency Map SHALL identify, as applicable:

1. the directly affected Approval Gate or gates;
2. the system state, Applicability determinations, Risk Classification, requirements, evidence, validation results, assumptions or prior decisions affected by the change or finding;
3. the direct and indirect dependencies between the affected elements and other Approval Gates;
4. each Approval Gate whose evidence, outcome or decision may consequently be affected;
5. the Approval Gates and supporting evidence proposed to remain valid, together with the basis for affirmatively verifying their continued validity.

Gate dependencies SHALL be determined by the substantive relationship between the relevant system state, requirements, evidence, validation results, assumptions and gate decisions. The numerical sequence of Approval Gates SHALL NOT, by itself, establish either the existence or absence of a dependency.

The assessment SHALL consider dependencies that extend beyond immediately adjacent gates. It SHALL also consider whether a change or finding identified at a later gate invalidates an assumption, evidence item, determination or decision relied upon by an earlier gate.

The Gate Dependency Map SHALL support the determination of reassessment scope under §28. It SHALL NOT replace the mandatory gate sequence under §5, waive a mandatory gate, or permit progression where a required gate outcome or condition remains unresolved.

A gate SHALL be included in reassessment where its evidence, outcome or decision is materially affected by an identified dependency. A gate MAY be retained without reassessment only where its continued validity for the changed system state and relevant approval scope is affirmatively verified and documented.

The identification of a dependency SHALL NOT automatically require reassessment of every gate. Conversely, the absence of a direct dependency SHALL NOT exclude a gate where an indirect dependency, material change in system state, or invalidated assumption affects its evidence, outcome or decision.

The Gate Dependency Map SHALL be recorded as part of the relevant reassessment documentation and SHALL remain traceable to the applicable system state, evidence and Approval Package. It SHALL use references to authoritative records maintained by the responsible CAIC protocols rather than reproduce or establish separate validation, applicability or compliance records.

CAIC-A12 retains authority over the determination of Approval Gate reassessment scope. Technical validation methodology and validation coverage remain governed by CAIC-A4. Compliance assessment and the Requirement Coverage Matrix remain governed by CAIC-A5. Applicability determinations remain exclusively governed by §7 of this Protocol.

The Gate Dependency Map SHALL NOT itself constitute an Approval decision, change a gate outcome, create a new Approval status, or authorize, restore or resume Active Operation. Any resulting Approval or operational authorization decision SHALL remain subject to the applicable provisions of this Protocol.

## 29. Drift

If CAIC-A9 or CAIC-A21 detects material drift:
```text
DRIFT_DETECTED → ASSESS IMPACT → DRIFT CONFIRMED?
   NO → DOCUMENT ASSESSMENT → CONTINUE MONITORING
   YES → GOVERNANCE / LIFECYCLE REVIEW
```
A confirmed Drift capable of changing the governance state SHALL initiate the appropriate CAIC-A12 review regardless of whether the existing approval may remain valid during the assessment. The review SHALL determine whether the approval remains applicable, requires reassessment or conditions, or must be suspended. An initial finding that approval appears valid SHALL NOT bypass the required review.

## 30. Emergency Exception

Emergency response SHALL NOT be delayed by ordinary approval workflow if immediate action is necessary to prevent compromise, unauthorized execution, data exfiltration, safety violation, or infrastructure damage.
Emergency control is performed by CAIC-A6 and corresponding runtime controls. After the emergency event, the appropriate governance decision SHALL be recorded and, where required, CAIC-A12 reassessment performed.

## 31. Partial Approval

The following states are NOT Active Operation approval: G0 only; G0–G1; G0–G2; G0–G3; G0–G4; G0–G5; G1 only; any other incomplete sequence of mandatory gates; AISO verbal approval; technical readiness; successful deployment; temporary missing evidence; incomplete Approval Package.
No combination of intermediate gate results SHALL replace G6 Final Human Approval.
Exception is possible only for explicitly defined non-production / sandbox modes that are not Active Operation.

## 31.1 Non-Production / Sandbox Exception Conditions

A non-production / sandbox mode SHALL NOT constitute Active Operation approval and SHALL NOT authorize any Controlled Action that requires approval under the applicable mandatory gates.

### Profile-Level Eligibility

An applicable Compliance Profile SHALL expressly define and permit the relevant class of non-production / sandbox modes and SHALL specify the eligibility conditions applicable to that class.

Where the applicable Compliance Profile does not expressly define and permit the relevant class of non-production / sandbox modes, no exception under this section SHALL be available. Silence or absence of a prohibition SHALL NOT constitute permission.

An organization MAY establish such permission through a formal amendment to the applicable Compliance Profile. A profile amendment under this section SHALL be approved by the authority competent to approve that Compliance Profile, SHALL be versioned and attributable, and SHALL become part of the applicable Compliance Profile before the relevant mode is used.

A profile amendment SHALL NOT constitute an Exception Object or approval of a specific AI System.

### System-Scoped Authorization

Permission for a class of non-production / sandbox modes under a Compliance Profile SHALL NOT, by itself, authorize any specific AI System to use such a mode.

Each AI System relying on this exception SHALL have an applicable Exception Object conforming to CAIC-A3 §43.2. The Exception Object SHALL identify the specific AI System and the exact non-production / sandbox mode within its scope.

The applicable Compliance Profile determines whether the class of mode is eligible and under what conditions. The Exception Object records the specific authorization for the identified AI System and mode. Both SHALL be present and applicable. An Exception Object SHALL NOT authorize a mode that is not permitted by the applicable Compliance Profile, and a Compliance Profile SHALL NOT replace the required system-scoped Exception Object.

Only an ACTIVE Exception Object that is within its effective period and approved scope MAY be relied upon. The Exception Object SHALL NOT waive mandatory gates or authorize Active Operation.

### Non-Production Eligibility Criteria

A mode SHALL qualify as non-production / sandbox only while all of the following conditions are satisfied:

1. **Data boundary.** The mode SHALL NOT process production data, except for designated test copies that are identified and protected in accordance with applicable CAIC-A33 requirements. A label or designation alone SHALL NOT establish that a production-data copy is an eligible test copy.

2. **Output boundary.** Outputs produced in the mode SHALL NOT be admitted or used as production inputs, or as a basis for production decisions, unless the applicable mandatory gates have been satisfied before such production use.

3. **Runtime and isolation boundary.** The mode SHALL NOT use production runtime, identity, or network boundaries unless the isolation requirements applicable under CAIC-A40 are satisfied, enforceable, and verifiable independently of the non-production mode itself.

4. **External-effect boundary.** The mode SHALL NOT initiate or authorize actual production-side effects or actions against external production resources. Interactions with controlled mock services and dedicated test endpoints MAY be permitted where they do not affect production resources or cause actual production-side effects.

A mode that fails any of these conditions SHALL NOT be treated as an eligible non-production / sandbox mode under this section.

### Boundary Monitoring and Transition

Applicable technical controls SHALL detect and prevent, before the production boundary is crossed, any attempted transition or use of the non-production / sandbox mode outside its permitted scope. Technical detection and enforcement SHALL remain within the responsibilities of the applicable CAIC protocols, including CAIC-A16, CAIC-A20, CAIC-A21, CAIC-A40 and CAIC-A41, as applicable.

Events requiring detection and attributable recording SHALL include, at minimum:

- a scope or configuration change that enables production access;
- connection or introduction of production data, production credentials, or a production deployment target;
- an attempted transition across the permitted non-production boundary; and
- an attempt to initiate a production-side effect.

The CAIC-A12 authority responsible for the Approval SHALL initiate Approval Reassessment under §28 upon a surfaced transition event.

An actual production-side effect initiated without the required Approval under this Protocol SHALL constitute a violation of this section and SHALL trigger Approval Reassessment under §28, unless the action was validly authorized under another applicable authorization mechanism and was within that authorization's scope and validity period, including a valid emergency authorization issued under CAIC-A6. An action validly authorized under CAIC-A6 SHALL remain subject to the applicable CAIC-A6 and CAIC-A13 requirements and SHALL NOT be treated as a violation of this section solely because ordinary CAIC-A12 Approval was not obtained.

A violation under this section SHALL be referred to CAIC-A35 for assessment under its incident criteria. Such referral SHALL NOT constitute an incident determination by CAIC-A12; incident classification and response remain within CAIC-A35 authority.

### Exception Review and Lifecycle

The owner of the applicable Exception Object SHALL remain accountable for its lifecycle, including any review required by the applicable Compliance Profile or organizational governance requirements.

Where periodic review applies, its schedule SHALL be determined by the applicable Compliance Profile or organizational governance requirements; this section does not establish a universal review interval. The review result, rationale, and supporting evidence SHALL be recorded and attributable to the relevant Exception Object.

A positive review SHALL NOT extend or reset the Exception Object's expiration_date. Renewal or material change SHALL require a new Exception Object in accordance with CAIC-A3 §43.3. The approving_authority and owner SHALL remain distinct roles as defined in CAIC-A3 §43.3.

## 32. Approval Suspension and Invalidity

Circumstances affecting the validity or continued applicability of an Approval SHALL be assessed in relation to the specific AI System state and approval scope.

Depending on the nature and consequences of the identified circumstances, the CAIC-A12 authority responsible for the Approval SHALL determine and record whether:

1. the Approval remains valid, subject to any applicable scope-specific restrictions;
2. the authorizing effect of the Approval SHALL be suspended; or
3. the Approval is invalid for the affected AI System state or approval scope.

For the purposes of this Protocol:

- SUSPENDED means that the authorizing effect of an Approval is temporarily withheld pending the resolution of the circumstances that gave rise to suspension and the required governance reassessment or authorization decision. Suspension does not, by itself, establish that the original Approval was invalid when issued.

- INVALID means that the Approval no longer constitutes a valid authorization basis for the affected AI System state or approval scope because the basis on which it was granted was materially invalid, has ceased to apply, or can no longer support the authorization granted. An invalid Approval SHALL NOT be restored merely by changing its recorded disposition; a new authorization decision SHALL be obtained where authorization is required.

- EXPIRED means that the defined validity period of the Approval has ended. An expired Approval SHALL NOT provide an authorization basis beyond its validity period.

These terms describe the disposition or validity of an Approval. They SHALL NOT be treated as Approval Gate outcomes under §41 or as CAIC-A13 Lifecycle States.

Grounds requiring assessment under this section include: critical control failure, invalid Risk Class, unauthorized architecture change, expiration of Approval, critical CAIC-A4 failure, loss of audit integrity, loss of mandatory monitoring, unauthorized autonomy, material sovereignty violation, critical identity compromise, critical supply-chain compromise, or loss of a mandatory governance authority.

The presence of a listed circumstance SHALL be assessed in relation to its actual effect on the applicable Approval scope. A circumstance SHALL NOT automatically determine the same disposition for every Approval or every part of an AI System's authorization scope.

Where a circumstance affects only a specific control, evidence item, Controlled Action, or authorization scope, the CAIC-A12 authority SHALL determine whether the authorizing effect can remain valid for unaffected scopes. Any retained scope SHALL be supported by affirmative verification and documented justification. This requirement does not permit continued Controlled Actions that lack sufficient authorization under §27 or other applicable mandatory controls.

A suspension or invalidity determination under this section SHALL NOT, by itself, constitute a CAIC-A13 Lifecycle State transition. Any resulting Lifecycle State determination and transition SHALL remain subject to CAIC-A13 and its applicable authority and procedures.

Conversely, a CAIC-A13 Lifecycle State transition to SUSPENDED SHALL NOT, by itself, determine whether an Approval is SUSPENDED, INVALID, or remains valid. The Approval disposition SHALL be assessed separately under this Protocol.

Loss or absence of an appointed AISO for MEDIUM, HIGH, or CRITICAL systems SHALL trigger governance reassessment and SHALL be treated as a material governance deficiency. For LOW systems, loss of the appointed AISO or permitted equivalent responsible authority SHALL trigger reassessment of governance continuity.

Suspension SHALL be applied where required by CAIC-A13, the applicable Risk Class, or other mandatory controls. Emergency enforcement SHALL NOT be delayed pending a governance decision.

Approval suspension or invalidity, including its scope, grounds, authority, effective time, and supporting evidence, SHALL be recorded through CAIC-A10.

## 33. Reactivation

Where the authorizing effect of an Approval has been suspended under §32, its reactivation SHALL follow the applicable recovery, reassessment, and authorization requirements.

Where operational recovery is required, the canonical recovery workflow entry point defined in CAIC-A22 §12.1 SHALL apply, with the applicable operational provisions in §§22–53.

The required post-recovery Gate reassessment and authorization SHALL be determined according to the affected system state, authorization scope, evidence, and applicable Gate dependencies.

Where the resulting A13 Lifecycle State is VALIDATION or DEPLOYMENT, reactivation of an Approval SHALL NOT require G6 solely by reason of restoring that Lifecycle State. All applicable Gate and authorization requirements for the relevant state, including G5 where required for DEPLOYMENT, SHALL remain applicable.

Where reactivation is required to authorize a return to ACTIVE, a new CAIC-A12 authorization cycle SHALL be completed, including at minimum G1, G4, and G6 as applicable to the post-recovery system state.

Approval reactivation SHALL NOT itself constitute an A13 Lifecycle State transition or authorize Active Operation.

## 34. Approval Evidence Integrity

The Approval Package SHALL be protected against substitution, deletion, reuse for another configuration, silent modification, or inconsistency with the actual system state. Evidence from version A SHALL NOT be used for approval of version B without verification of applicability.
CAIC-A10 ensures audit integrity. CAIC-A25 provides applicable cryptographic evidence mechanisms.

Each G6 decision, including each individual approval required under §15, SHALL be attributable and cryptographically bound to:

- its individual G6 Approval Record;
- the canonical identity of the applicable Approval Package;
- the identifiable revision and integrity reference of the fixed pre-G6 decision basis reviewed by the Approver; and
- the specific AI System state and approval scope to which the decision applies.

The protected decision evidence SHALL identify the approving human, the authority scope, the decision, and the signing time or equivalent trusted time. It SHALL make subsequent modification detectable and permit independent verification.

Each individual G6 Approval Record and its integrity evidence SHALL be incorporated into the completed Approval Package without altering the fixed pre-G6 decision basis. The integrity protection of the completed Approval Package SHALL protect the completed package, including its individual G6 Approval Records and their integrity evidence. The integrity reference of the fixed pre-G6 decision basis SHALL NOT depend on the inclusion of G6 decision records subsequently added to the completed Approval Package.

For HIGH and CRITICAL systems, cryptographic protection of G6 decisions SHALL use CAIC-A34 §32.1 and the digital-signature mechanism defined in CAIC-A25 §§13–13.1. Each required individual approval SHALL be protected individually; a signature or integrity proof covering only an aggregated outcome SHALL NOT substitute for protection of the individual decisions. For LOW and MEDIUM systems, cryptographic protection SHOULD follow CAIC-A34 §32.1 and CAIC-A25 §13, unless the applicable Compliance Profile imposes a stricter requirement.

## 35. Approval and AI-BOM

The Approval Package SHALL consider the current AI-BOM when CAIC-A8 applies. Especially: models, agents, MCP servers, tools, RAG components, orchestration components, external AI services, material AI dependencies.
If a new material AI component appears after approval, its impact on approval SHALL be determined.

## 36. Approval and Security Posture

CAIC-A9 security posture SHALL be considered in Approval and continued authorization assessments.

For HIGH and CRITICAL systems, a Critical NON_COMPLIANT posture finding that affects a mandatory control SHALL be treated as a critical finding requiring assessment under §§28 and 32.

The CAIC-A12 authority responsible for the Approval SHALL determine, based on the nature, severity, scope, and consequences of the finding, whether:

1. the existing Approval remains valid for any unaffected scope, subject to applicable restrictions;
2. the authorizing effect of the Approval SHALL be suspended under §32; or
3. the Approval is INVALID for the affected AI System state or approval scope under §32.

The security posture finding SHALL NOT be converted into an Approval Gate outcome solely by virtue of its posture classification. The applicable Gate outcome and any required reassessment SHALL remain subject to the relevant provisions of this Protocol and CAIC-A4.

UNKNOWN SHALL NOT automatically be interpreted as HEALTHY.

## 37. Approval and Monitoring

For applicable systems, Active Operation requires active runtime monitoring. CAIC-A21 provides monitoring. CAIC-A12 confirms the presence of a ready monitoring mechanism before admission.
If mandatory monitoring becomes unavailable after approval: CAIC-A21 monitoring failure, CAIC-A9 posture update, CAIC-A11 / AISO governance, CAIC-A35 incident response, CAIC-A12 reassessment / suspension if required.

## 38. Approval and Sovereignty

If approval was issued for a specific sovereign boundary, a change in region, data location, backup location, egress, keys, monitoring, vendor, subprocessor, or operational authority may make the original approval inapplicable.
Such a change SHALL undergo the appropriate governance review. Approval for one sovereign boundary SHALL NOT automatically extend to another.

## 39. Approval and Local / On-Premise Deployment

Local installation is not an exception to CAIC-A12. For on-premise systems, the approval package may verify local model, local GPU, local runtime, local MCP, local RAG, local database, local network, local audit infrastructure. If the deployment is completely local, vendor / cloud dependency MAY be absent. However, mandatory governance, risk, testing, audit, and authorization requirements remain applicable according to the Applicability Record.

## 40. Approval and Air-Gapped Systems

Air-gapped deployment also requires approval. Absence of Internet connectivity does not exempt the system from Risk Classification, Architecture Conformance, Policy Approval, Security Testing, Audit, Human Approval, Runtime Controls. Specific network / egress requirements must be classified through Applicability.

## 41. Approval Gate States

Each Approval Gate SHALL have one of the following states:

- NOT_STARTED
- IN_REVIEW
- PASS
- FAIL
- CONDITIONAL

These states describe the outcome or current review state of an individual Approval Gate. They SHALL NOT describe the validity, suspension, expiration, or invalidity of an Approval, or the Lifecycle State of an AI System.

CONDITIONAL is a gate outcome distinct from PASS. Where the applicable Compliance Profile permits it, CONDITIONAL MAY permit progression to subsequent gate review, but SHALL NOT by itself authorize Active Operation. A condition that must be resolved before Active Operation SHALL be closed and verified before G6 can authorize operation.

FAIL of a mandatory gate blocks progression as required by the applicable gate. A critical failure of a mandatory control SHALL NOT be converted to CONDITIONAL.

An intermediate CONDITIONAL outcome SHALL permit progression to subsequent gate review only where the applicable Compliance Profile expressly permits such use of CONDITIONAL for the relevant gate and scope. Silence in a Compliance Profile SHALL NOT constitute permission.

EXPIRED SHALL describe the expiration of an Approval's validity under §32. It SHALL NOT be used as an Approval Gate state.

REASSESSMENT_REQUIRED SHALL describe a requirement to initiate or perform Approval Reassessment under §28. It SHALL NOT be used as an Approval Gate state.

The initiation or performance of reassessment SHALL NOT, by itself, change a previously recorded Gate outcome. Any new Gate outcome SHALL be determined from the reassessment performed for that Gate and recorded in accordance with this Protocol.

Approval validity and disposition, including SUSPENDED, INVALID, and EXPIRED, SHALL be determined separately under §§27 and 32. CAIC-A13 Lifecycle States SHALL be determined separately under CAIC-A13.

Exception handling under CAIC-A3 §§43.1–43.3 and CAIC-A5 §33 SHALL NOT create an exception to the mandatory gate sequence, permit a mandatory gate to be skipped or waived, or permit a FAIL outcome of a mandatory gate to be converted to CONDITIONAL.

## 42. Approval Gate Sequence and Authorization Relationship

The pre-G0 state is the DESIGN Lifecycle State governed exclusively by CAIC-A13 §§5 and 8.1. It is not an Approval Gate state.

The mandatory Approval Gate sequence SHALL be:

```text
G0 APPLICABILITY
   ↓
G1 RISK
   ↓
G2 ARCHITECTURE
   ↓
G3 POLICY
   ↓
G4 TEST
   ↓
G5 OPERATIONAL READINESS
   ↓
G6 FINAL APPROVAL
```

Each Approval Gate SHALL retain its own state as defined in §41. Gate progression SHALL comply with §5 and all applicable mandatory requirements.

### G6 Authorization Decision

Following completion of the required preceding gates, G6 SHALL produce an explicit human authorization decision:

- PASS → APPROVED
- CONDITIONAL, only where permitted by the applicable Compliance Profile → CONDITIONALLY_APPROVED

CONDITIONALLY_APPROVED SHALL be available only as an explicit G6 decision. It SHALL NOT be inferred from an intermediate CONDITIONAL Gate outcome.

The applicable Compliance Profile SHALL expressly permit CONDITIONALLY_APPROVED for the relevant system scope. It SHALL define, or expressly reference formally approved governance rules defining, the applicable eligibility criteria, scope limitations, and temporal limits for conditions permitted to remain open during Active Operation. Such rules SHALL establish the applicable deadlines and the authority responsible for setting and monitoring them. No G6 decision SHALL extend or override those limits.

Conditions that must be resolved before Active Operation SHALL be closed and verified before operation is authorized.

APPROVED and CONDITIONALLY_APPROVED are G6 authorization decisions. They are not Approval Gate states and are not CAIC-A13 Lifecycle States.

### Relationship to Active Operation

An APPROVED or permitted CONDITIONALLY_APPROVED decision SHALL NOT, by itself, constitute a CAIC-A13 Lifecycle State transition to ACTIVE.

Transition to ACTIVE SHALL require the applicable CAIC-A13 lifecycle prerequisites, a valid Approval for the relevant AI System state and scope, and satisfaction of all applicable pre-operation conditions.

The CAIC-A13 Lifecycle State transition and the CAIC-A12 authorization decision SHALL remain separately attributable and recorded.

### Events Following Authorization

After G6 authorization, events affecting the AI System or its authorization basis SHALL be handled under the applicable provisions of this Protocol and the responsible CAIC protocols.

Such events may include:

- MATERIAL CHANGE → Approval Reassessment under §28, with scope determined under §28.1;
- EXPIRATION → expiration of Approval validity under §32;
- CRITICAL FAILURE → assessment of Approval suspension or invalidity under §32 and applicable mandatory controls;
- LIFECYCLE EVENT → lifecycle assessment and transition, where required, under CAIC-A13.

The occurrence of any such event SHALL NOT automatically change a historical Approval Gate outcome or create an undefined transition between Approval validity and Lifecycle State.

Where Approval is SUSPENDED, INVALID, or EXPIRED, it SHALL NOT provide an authorization basis for Controlled Actions outside any scope that remains valid under this Protocol.

Reactivation from SUSPENDED SHALL follow §33 and the canonical CAIC-A22 recovery workflow. A new CAIC-A12 authorization decision SHALL be obtained as required by that procedure.

### Compliance State Mapping

CONDITIONALLY_APPROVED is an approval outcome that SHALL be provided to CAIC-A5 as an assessment input. CAIC-A5 determines the Compliance State under its own requirements; CONDITIONALLY_APPROVED SHALL NOT automatically assign CONDITIONALLY_COMPLIANT.

A CONDITIONAL Gate outcome SHALL be provided to CAIC-A5 as an assessment input. CAIC-A5 alone determines the resulting Compliance State.

Undefined Gate, Approval, or Lifecycle transitions SHALL NOT exist.

## 43. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No system SHALL enter Active Operation without valid approval. |
| 2 | Approval gates SHALL be passed in sequence. |
| 3 | Final approval SHALL be explicit and attributable to a human. |
| 4 | Approval SHALL be bound to the specific system state. |
| 5 | Approval SHALL have a defined validity period. |
| 6 | Material changes SHALL trigger reassessment. |
| 7 | Expired approval SHALL NOT be used for new Active Operation. |
| 8 | Suspension SHALL be recorded and enforced. |
| 9 | Reactivation SHALL require revalidation. |
| 10 | Approval evidence SHALL be protected against modification. |
| 11 | The AI model SHALL NOT be the final approval authority. |
| 12 | Delegation SHALL NOT expand authority. |
| 13 | Critical decisions SHALL NOT be delegated to AI. |
| 14 | Sovereignty requirements SHALL be considered in approval. |
| 15 | Monitoring availability SHALL be confirmed. |
| 16 | Security posture SHALL be acceptable per §13.2. |
| 17 | AI-BOM SHALL be consistent with approval scope. |
| 18 | Audit readiness SHALL be confirmed. |
| 19 | The Policy Set SHALL have its own approval under CAIC-A3 §15.3, referencing and preserving the valid approvals of all member Policy Objects. |
| 20 | Risk classification SHALL be approved. |
| 21 | Applicability Record SHALL be owned by §7 (G0). |
| 22 | G4 SHALL verify applicable CAIC control functions and threat-informed validation under CAIC-A4; §26A is non-exhaustive. |
| 23 | G5 SHALL be determined by the Pre-Operational Readiness Assessment outcomes under §13.2. |
| 24 | Approval validity SHALL NOT exceed Certificate validity where certification is in scope. |
| 25 | CONDITIONAL gate status SHALL be provided to CAIC-A5 as an assessment input; CAIC-A5 alone determines the resulting Compliance State. |

## 44. Prohibited Approval Anti-Patterns

Production Without Approval; Gate Skipping; False PASS; Approval Without Evidence; Anonymous Approval; Verbal Approval Only; Stale Approval; Evidence Reuse; Architecture Misrepresentation; Policy Drift; Test Bypass; Unauthorized Delegation; Approval Scope Bypass; Material Change Without Reassessment; Sovereignty Change Without Review; Monitoring Failure Ignored; Audit Integrity Failure Ignored; AI Model Self-Approval; Unlimited Approval; Restating Policy Object structure instead of referencing CAIC-A3 §15; Restating Recovery Workflow instead of referencing CAIC-A22 §12.1.

## 45. Validation Requirements

CAIC-A12 SHALL be validated through CAIC-A4. Validation SHALL include, as applicable: production without approval; gate skipping; false PASS; expired approval; evidence reuse; architecture misrepresentation; policy drift; unauthorized delegation; anonymous approval; approval scope bypass; approval after execution; material change without reassessment; sovereign boundary change without review; monitoring failure without governance response; and validation of a material threat or attack path for which no existing CAIC-A4 procedure adequately exercises the relevant control functions.

## 46. Minimum Conformance

An AI system SHALL NOT claim CAIC-A12 conformance if:
1. G0 is not complete;
2. G1 is not complete;
3. G2 is not complete;
4. G3 is not complete;
5. G4 is not complete;
6. G5 is not complete;
7. G6 is not complete;
8. Approval Package is missing;
9. approval is not attributable;
10. approval scope is not defined;
11. approval is expired;
12. evidence is not linked to the actual system state;
13. material change has not undergone required reassessment;
14. mandatory critical failure is not resolved;
15. system is operating in Active Operation without valid approval;
16. Applicability Record ownership is ambiguous;
17. CONDITIONAL gate status is not correctly mapped to compliance state.

## 47. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core Architecture; §31B Handoff (A12 → A22) |
| CAIC-A2 | Autonomy |
| CAIC-A3 | Policy Set Object, Policy Configuration Binding and Policy Object schema (§§15.1, 15.3) |
| CAIC-A4 | CAIC-native security validation procedures and threat-informed validation activity records (§§9.3, 26A, 32A); A12 gate sequence, dependency, reassessment and conformance validation (GEN-022–024, §§26E–26G); periodic revalidation (§28.2); requirement-level applicability and coverage traceability (§§32A.3–32A.6) |
| CAIC-A5 | Compliance / Assurance; independent determination of Compliance State from approval and gate outcomes |
| CAIC-A6 | Emergency Control; emergency response and recovery handoff |
| CAIC-A7 | Risk Classification; approval authority and validity baseline (§17, §23) |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security Posture; G5 threshold |
| CAIC-A10 | Audit Evidence |
| CAIC-A11 | AISO Authority; risk-based governance appointment and G6 authority boundary |
| CAIC-A13 | Lifecycle Governance; lifecycle ↔ gate mapping |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement; validity baseline (§20) |
| CAIC-A16 | Runtime Security |
| CAIC-A17 | MCP Security |
| CAIC-A18 | Agent Execution |
| CAIC-A19 | RAG Security |
| CAIC-A20 | Runtime Observability |
| CAIC-A21 | Runtime Threat Monitoring |
| CAIC-A22 | Runtime Recovery; canonical reactivation entry point (§12.1) |
| CAIC-A23 | Execution Model & Action Binding |
| CAIC-A24 | Workload Identity |
| CAIC-A25 | Cryptographic Evidence |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent Identity |
| CAIC-A28 | Policy-as-Code |
| CAIC-A29 | Multi-Tenant Security |
| CAIC-A30 | Secrets & Key Management |
| CAIC-A31 | Supply Chain |
| CAIC-A32 | Model Registry; version reference |
| CAIC-A33 | Data Security & Privacy |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident Response |
| CAIC-A36 | Business Continuity |
| CAIC-A37 | Regulatory Mapping |
| CAIC-A38 | Governance Documentation |
| CAIC-A39 | Certification; Certificate validity cap |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network Control |
