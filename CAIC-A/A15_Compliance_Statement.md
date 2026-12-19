# CAIC-A15 — Compliance Statement

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative model for the Compliance Statement (CS) — a formal declaration of conformity of an AI system to the applicable requirements of CAIC.
The Compliance Statement:
- confirms conformity within the established scope;
- identifies the specific AI system and its state;
- indicates the applicable CAIC version;
- indicates the Compliance Profile;
- is linked to the corresponding evidence;
- is linked to approval;
- is approved and signed by the governance authority required for the applicable Risk Class under CAIC-A11 §5;
- has a defined validity period or review date;
- has a controlled lifecycle;
- can be independently verified.
The Compliance Statement is a formal governance artifact, not a guarantee of absolute safety.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.
| Term | Meaning |
| --- | --- |
| Compliance Statement (CS) | The formal declaration defined in this protocol. |
| Statement Status | One of ACTIVE, SUSPENDED, EXPIRED, REVOKED, SUPERSEDED (§15). |
| Compliance State | One of COMPLIANT, CONDITIONALLY_COMPLIANT, UNDER_ASSESSMENT, NON_COMPLIANT, SUSPENDED (CAIC-A5 §7). |
| Governance Feedback Record | Defined in CAIC-A5 §45. |
| Assurance Level | Defined by the cumulative objectives and criteria in CAIC-A5 §§9 and 9.2; requirement and evidence traceability is maintained in CAIC-A5 §18. |

## 2. Scope

CAIC-A15 applies to: AI systems; AI platforms; AI workloads; autonomous and agentic systems; AI governance implementations; all deployment models: cloud, SaaS, enterprise, on-premises, private cloud, edge, hybrid, sovereign, air-gapped.
The Compliance Statement is required for any system claiming conformity with CAIC.

## 3. Architectural Role

CAIC-A15 consumes and records outputs from the applicable CAIC governance and assurance processes; this section describes responsibilities, not a mandatory linear execution sequence.

- CAIC-A4 validates controls and produces validation results.
- CAIC-A5 assesses compliance, determines Compliance State, and maintains the related assessment and evidence records.
- CAIC-A7 establishes Risk Class and its reassessment requirements.
- CAIC-A12 governs approval gates and records the applicable approval decision.
- CAIC-A11 establishes governance authority and AISO accountability according to Risk Class.
- CAIC-A25 provides cryptographic integrity and evidence protection for applicable records and signatures.
- CAIC-A15 issues and maintains the formal Compliance Statement within the approved scope and system state.
- CAIC-A39 performs independent certification; it is separate from the Compliance Statement and cannot be replaced by it.

These responsibilities interact as required by their respective protocols. Their relationship SHALL NOT be interpreted as a universal fixed ordering beyond the explicit prerequisites established by the applicable protocol gates.
CAIC-A15 does not replace CAIC-A4, CAIC-A5, CAIC-A7, CAIC-A11, CAIC-A12, CAIC-A25, or CAIC-A39.

## 4. Fundamental Principles

1. Formal Declaration — The Compliance Statement is a formal governance artifact.
2. Evidence-Based — Every compliance claim is supported by verifiable evidence.
3. Scope-Bound — The Statement applies only to its declared scope.
4. State-Bound — The Statement applies only to the specific system state.
5. Governance Accountability — The Statement is approved and signed by the governance authority required for the applicable Risk Class under CAIC-A11 §5.
6. Cryptographic Integrity — The Statement is cryptographically protected where required.
7. Validity Period — The Statement has a defined validity period.
8. No False Equivalence — Compliance Statement ≠ Certification.
9. Continuous Compliance — The Statement requires continuous monitoring.
10. Material Change Triggers Reassessment — Changes require review.
11. Sovereignty Awareness — Sovereignty claims require evidence.
12. Transparency — Material limitations must be disclosed.
13. Reference-Not-Restate — Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A5 §9.2, CAIC-A5 §45, CAIC-A7 §23, CAIC-A33 §34.1), this protocol references that definition rather than restating it.

## 5. Condition for Issuance

A Compliance Statement may be issued only after completion of all applicable applicability determination, risk classification, validation, evidence collection, Compliance Assessment, approval, governance review, and required security / compliance assessment.

Where G6 Final Human Approval is required, issuance SHALL additionally require completion of the applicable G6 approval process under CAIC-A12, including all required individual G6 Approval Records evidencing authorization of Active Operation, completion of the Approval Package, and verification of its applicable integrity evidence.

The G6 decision SHALL NOT itself establish, modify or replace the Compliance State determined under CAIC-A5. The Compliance Statement SHALL reflect the applicable CAIC-A5 Compliance Assessment result for the assessed system state.

The following identifies the minimum governance and evidence dependencies; it does not prescribe a universal temporal order for governance activities that form part of the pre-G6 decision basis.

Applicable CAIC-A11 governance review and approval SHALL be completed at the stage required by the relevant gate and Compliance Profile and included in the applicable decision basis and evidence.

## 6. Binding to a Specific System

Each Compliance Statement SHALL be uniquely linked to: system_id; system name; implementation / vendor; version or identifiable system state; declared scope; applicable configuration; the exact `policy_set_id` and `policy_set_version`; the applicable CAIC-A12 G3 Policy Set approval reference; the applicable Policy Configuration Binding under CAIC-A3 §15.3, including its `transaction_id`; applicable model versions; applicable Compliance Profile. A reference to an unspecified or merely current Policy Set, without its exact published version and configuration binding, SHALL NOT satisfy this requirement.
A Statement that cannot be uniquely linked to a specific system state is invalid for a conformance claim.

## 7. Scope

The Compliance Statement SHALL explicitly define its scope. The scope may include: AI application; model; agent; MCP / tool layer; RAG; orchestration; runtime; infrastructure; data processing; deployment environment; geographic boundary; sovereignty boundary; operational organization.
An unspecified component SHALL NOT be considered automatically included in scope.

## 8. Compliance Profile

The Statement SHALL indicate the applicable Compliance Profile. CAIC 3.0 defines at least: Core Profile; Enterprise Profile; Government Profile; Critical Infrastructure Profile; High Assurance Profile.

## 9. Assurance Level

### 9.1 Assignment

The Assurance Level SHALL be assigned in accordance with the level objectives and cumulative criteria defined in CAIC-A5 §9 and §9.2, using the applicable requirement, validation and evidence records maintained in the Requirement Coverage Matrix under CAIC-A5 §18.
This protocol does not independently define or calculate the Assurance Level; it records the value established by the CAIC-A5 assessment.

### 9.2 Evidence Factors Considered

The assessment SHALL apply the level-specific evidence criteria in CAIC-A5 §9.2 and use the Requirement Coverage Matrix under CAIC-A5 §18 to trace applicable requirements, validation methods, evidence and assessment results.

### 9.3 Level Claim

A higher Assurance Level SHALL NOT be claimed than is supported by assessment evidence.
Canonical owner: CAIC-A5 §§9 and 9.2; supporting requirement and evidence traceability: CAIC-A5 §18.

## 10. Mandatory Information

The Compliance Statement SHALL contain:
| Field | Requirement |
| --- | --- |
| Statement ID | MUST |
| AI System Name | MUST |
| System ID | MUST |
| System Version / State | MUST |
| Vendor / Organization | MUST |
| CAIC Version | MUST |
| Protocol Revision | MUST |
| Scope | MUST |
| Risk Class | MUST |
| Autonomy Level | MUST, if applicable |
| Compliance Profile | MUST |
| Assurance Level | MUST |
| CAIC-A12 Approval ID | MUST |
| CAIC-A5 Evidence Reference | MUST |
| Effective From | MUST |
| Effective Until / Review Date | MUST |
| Approving Governance Authority | MUST |
| Statement Status | MUST |
| Governance Feedback Record | MUST |
| AI Objectives | MUST, if applicable; otherwise documented N/A with justification |
| Human Oversight and Deferred Obligation Profile Reference | MUST, if either deferred mode applies; otherwise NOT APPLICABLE |
| Deferred Approval Applicability | MUST |
| Deferred Human Review Applicability | MUST |
| Approved Deferred Obligation Deadlines and Exposure Limits | MUST, if either deferred mode applies |
| Current Deferred Obligation Monitoring Evidence | MUST while in Active Operation if either deferred mode applies; before Active Operation, record NOT YET AVAILABLE — PRE-OPERATIONAL with justification; otherwise NOT APPLICABLE |
| Signature | MUST |

## 11. Risk Class

The Statement SHALL contain the current Risk Class according to CAIC-A7: LOW; MEDIUM; HIGH; CRITICAL.
The Risk Class SHALL correspond to the current Risk Classification Record.
A change in Risk Class may require a new Compliance Statement.

## 12. Autonomy

If the AI system has a defined CAIC Autonomy Level, the Statement SHALL indicate it.
A change in L0 → L1 → L2 → L3 → L4 → L5, or a change in effective autonomy within one level, may require reassessment and a new Statement.
The Compliance Statement does not grant autonomy.


### 12.1 Human Oversight and Deferred Obligation Disclosure

The Compliance Statement SHALL disclose whether Deferred Approval and Deferred Human Review are used within its declared scope.

Where either deferred mode applies, the Statement SHALL identify or reference:

- the applicable Human Oversight and Deferred Obligation Profile included in the CAIC-A12 Approval Package;
- the action classes and execution scopes for which deferred fulfillment is permitted;
- the applicable maximum fulfillment periods;
- the approved exposure limits and the principal conditions restricting exposure during the deferred-fulfillment period;
- the applicable residual-risk acceptance arrangements, where required;
- current operational monitoring evidence sufficient to assess outstanding obligations, overdue obligations, fulfillment times and the availability and capacity of authorized human reviewers.

The operational monitoring evidence SHALL identify its reporting period or assessment date and SHALL be sufficiently current to support the compliance assessment.

Where the system has not yet entered Active Operation and no operational obligation data exists, the Statement SHALL record `NOT YET AVAILABLE — PRE-OPERATIONAL` and provide a justification. This status SHALL NOT, by itself, be treated as a compliance failure. Once the system enters Active Operation, the applicable current operational monitoring evidence SHALL be provided.

The Statement SHALL distinguish approved exposure limits from observed operational exposure. It SHALL NOT represent an approved exposure limit as evidence that actual operations remain within that limit.

Where Deferred Approval or Deferred Human Review is not used within the declared scope, the Statement SHALL explicitly record `NOT APPLICABLE`.

The information disclosed under this section SHALL be consistent with the applicable CAIC-A12 Approval Package and the authoritative records and monitoring evidence maintained under CAIC-A3 §21, CAIC-A9 §25 and CAIC-A21.

CAIC-A15 records and discloses the relevant compliance information. It SHALL NOT replace CAIC-A3 obligation lifecycle records, CAIC-A9 Human Oversight Posture assessment, CAIC-A10 audit evidence or CAIC-A21 monitoring and correlation.

## 13. AI Objectives

The Compliance Statement SHALL contain or reference the current AI Objectives where they are applicable to the declared conformance scope. Where AI Objectives are not applicable, the Statement SHALL record N/A and provide an objective justification. AI Objectives SHALL NOT be silently omitted.
Objectives, where applicable, SHALL consider: security; compliance; autonomy governance; auditability; accountability; continuous improvement.

## 14. Governance Feedback Record

The Statement SHALL reference the current Governance Feedback Record (CAIC-A5 §45).

### 14.1 Aggregation Rules

The Record's aggregation rules are defined in CAIC-A5 §45.1 (union of responses). Coordination of concurrent technical and governance responses is governed by CAIC-A5 §45.2, by the responsible governance authority identified there.

### 14.2 Freshness

A Statement SHALL NOT be issued on the basis of an outdated Governance Feedback Record.

### 14.3 Ownership

The mechanism is owned by CAIC-A5 §45. This section does not restate it.

## 15. Statement Status

The following statuses are established for the Statement:
| Status | Meaning |
| --- | --- |
| ACTIVE | Statement is valid |
| SUSPENDED | Validity is temporarily suspended |
| EXPIRED | Validity period has expired |
| REVOKED | Statement has been withdrawn |
| SUPERSEDED | Replaced by a new Statement |
Historical Statements SHALL NOT be deleted in a manner that destroys the audit trail.

### 15.1 Statement Status ↔ Compliance State Mapping

| A15 Statement Status (document) | Corresponding A5 Compliance State (system) |
| --- | --- |
| ACTIVE | Statement is currently in force; the Compliance State at issuance was COMPLIANT or CONDITIONALLY_COMPLIANT. The current Compliance State SHALL be recorded separately and may change while the Statement remains ACTIVE, subject to the suspension and reassessment requirements of this protocol. |
| SUSPENDED | Statement validity is suspended following a triggering condition; the underlying Compliance State remains independently determined by CAIC-A5. |
| EXPIRED | Validity period lapsed regardless of underlying state |
| REVOKED | Statement withdrawn following a revocation decision under §37 |
| SUPERSEDED | Replaced by new Statement following reassessment |
Authority. This mapping is indicative for governance routing only; it does not equate document status with system Compliance State. CAIC-A5 retains sole authority over the Compliance State. An ACTIVE Statement may coexist with CONDITIONALLY_COMPLIANT only where the applicable profile permits conditional compliance and all conditions are disclosed and controlled. A stale or ACTIVE Compliance Statement SHALL NOT override a current NON_COMPLIANT or SUSPENDED state (per §36).

## 16. Compliant State

A Statement with ACTIVE status may be used for a conformance claim only if: scope remains unchanged; system state corresponds to the declared state; mandatory evidence remains valid; approval remains valid; there is no event requiring suspension / revocation; the Compliance Profile remains applicable.

## 17. Conditional Compliance

If the CAIC Compliance Profile permits conditional compliance, the Statement MAY indicate CONDITIONALLY COMPLIANT, provided that there are: documented limitations; identified findings; approved exceptions; defined remediation; validity conditions.
Conditional compliance SHALL NOT be used to conceal a mandatory security failure.

## 18. Non-Compliant

Where CAIC-A5 determines that an applicable mandatory requirement is not satisfied, the Compliance State SHALL be NON_COMPLIANT under CAIC-A5 §§7–8. The Statement SHALL NOT describe the system as fully compliant or CONDITIONALLY_COMPLIANT on that basis.

A Statement SHALL NOT be issued as a positive conformance declaration while the applicable mandatory requirement remains unsatisfied. Suspension or revocation of an already-issued Statement SHALL be determined under §§36–37 and their respective conditions. A NON_COMPLIANT Compliance State SHALL NOT, by itself, be treated as an automatic ground for revocation.

## 19. Statement Validity

The Compliance Statement is time-limited. The period is determined by: Compliance Profile; Risk Class; assurance requirements; regulatory / contractual requirements; mandatory reassessment events.

## 20. Baseline Maximum Validity Targets

CRITICAL systems SHALL undergo interim review no later than 3 months, per the baseline established in CAIC-A7 §23.
This Statement inherits, not independently sets, that interval.
If the applicable Compliance Profile does not establish a stricter period, baseline maximum validity targets align with CAIC-A7 §23.

## 21. Mandatory Reassessment Events

A new Statement or reassessment SHALL be considered when a change may affect the compliance state, the system state or scope covered by the Statement, or the evidence and governance decisions supporting it. Relevant changes include: material architecture change; material model change; autonomy change; Risk Class change; policy change; AI-BOM material change; agent capability change; MCP / tool boundary change; RAG boundary change; runtime security control change; identity / trust architecture change; sovereignty boundary change; material vendor / subprocessor change; critical security finding; compliance drift; approval revocation; material incident.

A policy change SHALL be assessed for its effect on the compliance state, Statement scope and supporting evidence. A new Statement or reassessment SHALL be required where that assessment identifies an affected compliance determination, material change to the covered system state or scope, or evidence that is no longer valid. A policy change SHALL NOT, solely by being classified as material under CAIC-A3 §44, require a new Statement where the existing compliance determination, covered state and supporting evidence remain valid; the impact assessment and its rationale SHALL be documented.

## 22. Old Statement Invalidation

An old Statement SHALL NOT automatically be used to confirm compliance of a new system state.
```text
OLD SYSTEM STATE → OLD COMPLIANCE STATEMENT
   → MATERIAL CHANGE → REASSESSMENT
   → NEW SYSTEM STATE → NEW COMPLIANCE STATEMENT
```

## 23. Compliance Evidence

The Statement SHALL reference evidence sufficient to confirm the declared scope. Evidence may include: CAIC-A4 validation results; CAIC-A5 assessment records; CAIC-A10 audit evidence; CAIC-A21 monitoring evidence; CAIC-A8 AI-BOM; CAIC-A9 security posture; CAIC-A12 Approval Package; CAIC-A32 Model Registry; security testing; incident records; sovereignty evidence.

## 24. Evidence Freshness

Evidence SHALL be current relative to the system state covered by the Statement. Evidence pertaining to an old version: SHALL NOT automatically confirm a new version; SHALL NOT be used after material change without reassessment; SHALL have an identifiable validity context.

## 25. AI-BOM Reference

The Compliance Statement SHALL reference the corresponding AI-BOM version hash (CAIC-A8) as of the assessment date.
Absence of this reference SHALL invalidate the Statement's Evidence Freshness claim under §24.

## 26. Model Registry Reference

Where the system scope includes models, the Statement SHALL reference the corresponding Model Registry record version(s) (CAIC-A32) as of the assessment date.
Absence of this reference SHALL invalidate the Statement's Evidence Freshness claim under §24.
N/A. Where a specific profile does not require model governance (e.g., LOW risk without model components), this section SHALL be interpreted as N/A with documented justification.

## 27. CAIC Requirement Coverage

The Compliance Statement SHALL reference the applicable Requirement Coverage Matrix and assessment records maintained under CAIC-A5 §18.

The referenced assessment SHALL identify the applicable CAIC requirements, their assessment status, supporting validation and evidence, and any material findings or limitations relevant to the declared scope.

CAIC-A5 remains the authority for applicability, compliance assessment, evidence sufficiency and assessment status. CAIC-A15 records the resulting assessment basis and does not create a separate threat-taxonomy coverage requirement.

## 28. Security Threat Assessment Reference

Where the system-level threat assessment under CAIC-A1 §5.1 identifies material security threats relevant to the declared Compliance Statement scope, the Statement SHALL reference the current assessment and the applicable CAIC control, validation, and evidence records.

Where runtime monitoring evidence under CAIC-A21 is material to the assessment, the Statement SHALL reference the relevant monitoring evidence and its assessment period.

No external threat taxonomy, catalogue, mapping artifact, edition, or technique identifier is required for this disclosure.

## 29. Sovereignty

If sovereignty requirements apply, the Statement SHALL indicate applicability.

### 29.1 Sovereignty Domains

Assessment SHALL cover the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1.

## 30. Sovereignty Claim

Sovereign compliance SHALL NOT be claimed solely on the basis of: physical server location; vendor declaration; contractual clause; absence of public access.
A sovereignty claim SHALL be based on verifiable controls and evidence.

## 31. Human Accountability

The Compliance Statement SHALL have an assigned human governance authority in accordance with CAIC-A11 §5.
For LOW Risk Class, the appointed AISO or a formally designated equivalent responsible authority MAY approve the Statement where permitted by CAIC-A11 §5. For MEDIUM, HIGH, and CRITICAL Risk Classes, the appointed AISO SHALL hold the approval authority; temporary delegation SHALL NOT substitute for the required appointment.
The authorized governance authority SHALL approve the Statement and confirm its accuracy within scope, the presence of required evidence, the disclosure of material findings and limitations, and correspondence between the Statement and the actual system state.

## 32. Governance Authority Signature

The Compliance Statement SHALL be cryptographically signed by the approving governance authority required under §31, using the mechanism defined in CAIC-A25.
For LOW Risk Class, where a formally designated equivalent responsible authority is permitted to approve the Statement, that authority's attributable signature MAY be used in place of an AISO signature. For MEDIUM, HIGH, and CRITICAL Risk Classes, the appointed AISO SHALL sign; temporary delegation SHALL NOT replace this requirement.
The signature SHALL be: attributable; verifiable; bound to the Statement version; bound to the system state; timestamped; protected against unauthorized modification.
The Statement SHALL identify the signatory, governance role, applicable authority basis, and scope of authority.
A cryptographic signature does not replace evidence.

## 33. Digital Verification

Implementations SHOULD provide digitally verifiable Compliance Statements.

### 33.1 Mandatory for Certification

Where independent certification under CAIC-A39 is anticipated or claimed, Digital Verification (machine-readable Statement with cryptographic proof) SHALL be mandatory.
For systems not pursuing certification, it remains SHOULD.
This requirement does not raise the general baseline for all Statements. It is a separate technical prerequisite for machine-verifiable downstream certification workflows; it does not derive from or replace the assessor-independence requirements of CAIC-A39 §10.

### 33.2 Verification Methods

Verification MAY use: digital signatures; certificate chains; cryptographic hashes; public verification endpoint; machine-readable Statement; evidence references.

## 34. Machine-Readable Statement

Implementations SHOULD support a machine-readable representation with at minimum:
```text
statement_id
system_id
system_version
caic_version
protocol_revision
scope
risk_class
autonomy_level
compliance_profile
assurance_level
approval_id
evidence_reference
governance_feedback_id
effective_from
effective_until
status
approving_governance_authority_identity
signature
```

This minimum field set is not exhaustive and does not replace the mandatory information requirements in §10. Where a machine-readable representation is used as the Compliance Statement itself or purports to represent its complete contents, it SHALL include all applicable fields required by §10 and preserve the references to the relevant assessment and evidence records.

## 35. Statement Status Transitions

```text
ACTIVE
   ├──→ SUSPENDED
   ├──→ EXPIRED
   ├──→ REVOKED
   └──→ SUPERSEDED

SUSPENDED
   ├──→ REVOKED
   └──→ SUPERSEDED (after a replacement Statement is issued)
```

### 35.1 Restoration from SUSPENDED

Restoration from SUSPENDED SHALL require, in sequence:
1. The underlying Compliance State is reassessed and the condition that caused suspension is resolved, in accordance with CAIC-A5 §8.
2. Where suspension was triggered by a runtime or security event, the applicable recovery workflow is completed in accordance with CAIC-A22 §12.1.
3. The authorized governance authority completes the required review and a new ACTIVE Compliance Statement is issued under this protocol.
All applicable steps SHALL be completed before an ACTIVE Statement is issued. Where step 2 is not applicable, it SHALL be recorded as not applicable with justification.
The previously SUSPENDED Statement SHALL remain historically SUSPENDED and SHALL transition to SUPERSEDED only when the replacement ACTIVE Statement has been issued and linked to it. It SHALL NOT be silently relabeled ACTIVE or deleted.
The Statement SHALL NOT be treated as ACTIVE merely because the underlying Compliance State has changed; re-issuance is a governance action under this protocol.

## 36. Suspension

The Statement SHALL be suspended under conditions defined by the applicable governance process, including: unresolved critical compliance violation; expired mandatory authorization; critical security failure; invalid evidence; material unapproved change; sovereignty violation; audit integrity failure; loss of mandatory monitoring; failed required reassessment.
Multi-jurisdictional AISO governance gaps SHALL be evaluated under CAIC-A11 §§18–19 and §28. The resulting Compliance State SHALL be determined under CAIC-A5 §8.

## 37. Revocation

The Statement SHALL be revoked if it is established that: the Statement was issued on materially false information; required evidence was absent; a critical violation was intentionally concealed; the system state materially differed from the declared state; authorization was invalid; the Statement was used outside its scope.
Revocation is a governance action and is preserved in the historical record.

## 38. Supersession

A new Statement replacing a previous one SHALL have a link:
```text
CS-001 → SUPERSEDED → CS-002
```
The history SHALL allow determination of: which Statement was replaced; why; when; with which system state; with which evidence.

## 39. Compliance Statement and Incidents

A security incident does not automatically make the Statement invalid. However, an incident SHALL trigger a compliance review if it is capable of affecting: declared controls; risk; system state; authorization; evidence integrity; sovereignty; compliance claims.

## 40. Compliance Drift

Compliance drift is a change in the actual system state relative to the state on which the Statement was based. Confirmed material drift SHALL initiate reassessment.

## 41. Continuous Compliance

The Compliance Statement does not cancel continuous compliance. During the validity period, applicable controls SHALL continue: monitoring; audit; validation; Self-Attestation; posture assessment; lifecycle governance; incident review.

## 42. Self-Attestation

The following baseline schedule is normative for Compliance Statements unless a stricter applicable Compliance Profile requires more frequent attestation:
| Risk Class | Frequency |
| --- | --- |
| LOW | Quarterly |
| MEDIUM | Quarterly |
| HIGH | Monthly |
| CRITICAL | Monthly |
The Statement SHALL record the applicable frequency and next due date. Any profile-specific stricter frequency SHALL also be recorded.
Each Self-Attestation supporting a Compliance Statement SHALL, at minimum, confirm and provide or reference evidence that:
1. The actual system state remains consistent with the system state and scope declared in the current Compliance Statement.
2. Mandatory controls applicable to the declared scope remain implemented and operational.
3. Material changes since the previous attestation have been disclosed and assessed for reassessment impact.
4. Critical findings and other material compliance limitations have been disclosed and have not been concealed or omitted.
5. Required evidence exists, remains identifiable, and is sufficiently current to support the attested claims.
Any item that cannot be confirmed SHALL be identified as an exception or finding, with its impact and required corrective action recorded; it SHALL NOT be silently attested as satisfied. The general Self-Attestation mechanism and its evidence requirements remain governed by CAIC-A5 §47.
CAIC-A15 §42 is the canonical owner of this baseline schedule. CAIC-A13 §29 applies the schedule within lifecycle governance, and CAIC-A5 §47 defines the Self-Attestation assessment and evidence requirements. Neither consuming protocol changes the baseline schedule established here.

## 43. Self-Attestation Failure

A missed Self-Attestation SHALL be recorded and SHALL initiate corrective action and a warning to the responsible governance authority. The first missed scheduled attestation SHALL trigger a documented corrective action with an assigned owner and completion deadline; it SHALL NOT by itself automatically suspend the Statement unless the applicable Compliance Profile expressly requires that outcome.
A second consecutive missed scheduled attestation SHALL trigger a compliance review and reassessment. The Statement SHALL be suspended where required by the applicable Compliance Profile or where the review determines that continued reliance on the Statement is not justified. This rule SHALL be applied consistently with CAIC-A13 §30.
For CRITICAL systems, the applicable Compliance Profile MAY require automatic suspension upon a missed attestation. A material failure, falsified attestation, or evidence of concealed non-compliance SHALL be escalated immediately and is not subject to the first-miss warning sequence.

## 44. Certification Relationship

CAIC-A15 defines and maintains the formal Compliance Statement. It consumes the applicable compliance assessment, evidence, risk classification, approval, and governance decisions established by the responsible protocols.
CAIC-A39 performs independent certification under its own requirements. A Compliance Statement is not certification, does not establish assessor independence, and SHALL NOT be represented as a certification outcome.
The relationship among protocol responsibilities is described in §3; no separate linear protocol chain is established by this section.

## 45. Exceptions

A Compliance Exception SHALL conform to the Exception Object schema defined in CAIC-A3 §43.2.
Exceptions SHALL NOT silently invalidate mandatory security requirements.

## 46. Expired Exception

An expired exception SHALL trigger reassessment. Continuation of an exception after expiration without new authorization is PROHIBITED.
Exception history SHALL be preserved.

## 47. Compliance Report Reference

Each Statement SHOULD reference the corresponding Compliance Report. The Report SHALL contain at minimum: assessment scope; applicable profile; assurance level; evaluated components; methodology; compliance results; findings; evidence summary; corrective actions; final decision.

## 48. Limitations

The Compliance Statement is NOT: a guarantee of absolute safety; a guarantee of absence of vulnerabilities; a guarantee of absence of incidents; independent certification; regulatory approval; a license; legal advice; a guarantee of compliance with all laws of all jurisdictions.
Independent certification SHALL be separately designated in the C-series.

## 49. Transparency

For HIGH / CRITICAL systems, the organization SHOULD provide stakeholder-appropriate transparency regarding: scope; compliance status; assurance level; material limitations; major findings; applicable exceptions; review date.

## 50. Compliance Claim

Use of a CAIC Compliance Claim SHALL be accurate.
It is PROHIBITED to claim «CAIC certified» if in fact there is only a Compliance Statement without independent certification.

## 51. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | A Compliance Statement SHALL represent the actual and authorized state of a specific AI system. |
| 2 | A Statement SHALL be within a defined scope and validity period. |
| 3 | A Statement SHALL be supported by verifiable evidence. |
| 4 | A Statement SHALL have attributable human governance authority in accordance with CAIC-A11 §5. |
| 5 | A Statement SHALL be cryptographically signed by the governance authority required under §§31–32. |
| 6 | A Statement SHALL NOT be used beyond its declared scope. |
| 7 | Stale evidence SHALL NOT be used for a new state. |
| 8 | Old approval SHALL NOT automatically apply to a changed system. |
| 9 | Critical findings SHALL NOT be hidden. |
| 10 | An expired Statement SHALL NOT be used as ACTIVE. |
| 11 | A Compliance Statement is NOT certification. |
| 12 | An unsigned Statement is invalid where signature is required. |
| 13 | Identity ambiguity SHALL be prohibited. |
| 14 | Profile misrepresentation SHALL be prohibited. |
| 15 | Assurance inflation SHALL be prohibited. |
| 16 | Sovereignty claims without evidence SHALL be prohibited. |
| 17 | Automatic validity extension without reassessment SHALL be prohibited. |
| 18 | Historical deletion SHALL be prohibited. |
| 19 | Conditional compliance concealment SHALL be prohibited. |
| 20 | Assurance Level SHALL follow the cumulative level objectives and evidence criteria in CAIC-A5 §§9 and 9.2, supported by the Requirement Coverage Matrix under CAIC-A5 §18. |
| 21 | AI-BOM and Model Registry references SHALL be version-bound. |
| 22 | Statement Status ↔ Compliance State mapping SHALL be indicative only; A5 retains sole authority. |
| 23 | Digital Verification SHALL be mandatory where A39 certification is claimed. |

## 52. Prohibited Compliance Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Scope Inflation | PROHIBITED |
| Stale Evidence | PROHIBITED |
| Approval Reuse | PROHIBITED |
| Hidden Findings | PROHIBITED |
| Expired Statement Usage | PROHIBITED |
| False Certification Claim | PROHIBITED |
| Unsigned Statement where signature required | PROHIBITED |
| Identity Ambiguity | PROHIBITED |
| Profile Misrepresentation | PROHIBITED |
| Assurance Inflation | PROHIBITED |
| Sovereignty Claim Without Evidence | PROHIBITED |
| Automatic Validity Extension | PROHIBITED |
| Historical Deletion | PROHIBITED |
| Conditional Compliance Concealment | PROHIBITED |
| Model State Mismatch | PROHIBITED |
| AI-BOM Mismatch | PROHIBITED |
| Lifecycle Mismatch | PROHIBITED |
| Unauthorized AISO Substitution | PROHIBITED |
| Compliance by Documentation | PROHIBITED |
| Restating Assurance Level formula instead of referencing CAIC-A5 §9.2 | PROHIBITED |
| Restating Governance Feedback Record structure instead of referencing CAIC-A5 §45 | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Duplicating protocol chain diagram instead of referencing CAIC-A5 §3 | PROHIBITED |

## 53. Normative Template

```text
CONTROLLED AI CORE™
COMPLIANCE STATEMENT

Statement ID: CAIC-CS-YYYY-NNNNN
CAIC Version: 3.0
Protocol Revision: [revision]
AI System: [full name]
System ID: [system_id]
System Version / State: [version/state]
Vendor / Organization: [name]

Scope: [declared scope]
Applicable Configuration: [configuration reference]
Policy Set ID: [policy_set_id]
Policy Set Version: [policy_set_version]
Policy Set Approval Reference: [CAIC-A12 G3 approval_reference]
Policy Configuration Binding: [policy_set_id / policy_set_version / transaction_id]

Risk Class: [LOW / MEDIUM / HIGH / CRITICAL]
Autonomy Level: [L0 / L1 / L2 / L3 / L4 / L5]
Compliance Profile: [Core / Enterprise / Government /
                    Critical Infrastructure / High Assurance]
Assurance Level: [level established under CAIC-A5 §§9 and 9.2, supported by the Requirement Coverage Matrix under CAIC-A5 §18]

CAIC-A12 Approval ID: [approval_id]
CAIC-A5 Evidence Reference: [evidence_reference]
Requirement Coverage Matrix Reference: [CAIC-A5 §18 matrix and assessment records]
Security Threat Assessment Reference: [CAIC-A1 §5.1 current assessment; applicable CAIC controls, validation and evidence; where no material threats are identified, record N/A with rationale]
Runtime Monitoring Evidence Reference: [CAIC-A21 evidence and assessment period, where material to the assessment]
AI-BOM Version Hash: [ai_bom_version_hash]
Model Registry Record Version(s): [model_registry_version]
Governance Feedback Record: [record_id / date]
Human Oversight and Deferred Obligation Profile Reference: [profile reference / NOT APPLICABLE]
Deferred Approval Applicability: [YES / NO]
Deferred Human Review Applicability: [YES / NO]
Approved Deferred Obligation Deadlines and Exposure Limits: [deadlines and limits / NOT APPLICABLE]
Current Deferred Obligation Monitoring Evidence: [evidence reference / NOT YET AVAILABLE — PRE-OPERATIONAL with justification / NOT APPLICABLE]

AI Objectives: [documented objectives]
Sovereignty Scope: [applicable / not applicable]

Effective From: [ISO 8601]
Effective Until / Review Date: [ISO 8601]
Self-Attestation Schedule: [frequency per CAIC-A15 §42]

Approving Governance Authority: [name]
Governance Role: [appointed AISO / formally designated equivalent responsible authority, where permitted for LOW]
Authority Basis: [appointment / formal designation reference under CAIC-A11 §5]
Scope: [applicable region / domain]
Signatory Identity: [verifiable identity]

Status: [ACTIVE / SUSPENDED / EXPIRED / REVOKED / SUPERSEDED]

──────── DECLARATION ────────

The undersigned authorized governance representative confirms that the AI system identified above has been assessed against the applicable requirements of CAIC 3.0 within the declared scope.

The corresponding compliance evidence exists and is available for verification.

Approving Governance Authority: [appointed AISO / formally designated equivalent responsible authority, where permitted for LOW]
Authority Basis and Scope: [CAIC-A11 §5 / appointment or formal designation reference]

This Compliance Statement does not constitute a guarantee of absolute safety, independent certification, regulatory approval, or legal compliance in all jurisdictions.

Approving Governance Authority Cryptographic Signature: [signature]
Signature Timestamp: [ISO 8601]
Statement Verification: [verification reference]
Governance Authority Role(s): Identify the approving AISO or, where permitted for LOW Risk Class, the formally designated equivalent responsible authority. Where multiple AISO designations apply, all SHALL be listed with their respective scopes. Where a single Central AISO exists, a single entry suffices. Where Regional AISOs override Central within sovereignty scope (per CAIC-A11 §§18–19), the applicable scope SHALL be documented.
```

## 54. Minimum Conformance

An AI implementation conforms to CAIC-A15 if:
1. Compliance Statement is formally defined;
2. Statement is bound to system_id;
3. scope is defined;
4. CAIC version is specified;
5. Protocol Revision is specified;
6. Risk Class is specified;
7. Autonomy is specified, if applicable;
8. Compliance Profile is specified;
9. Assurance Level is specified in accordance with CAIC-A5 §§9 and 9.2, supported by the Requirement Coverage Matrix under CAIC-A5 §18;
10. CAIC-A12 Approval is specified;
11. CAIC-A5 Evidence is specified;
12. The approving and signing governance authority is appointed or formally designated as permitted by CAIC-A11 §5;
13. Statement has attributable signature;
14. validity period is defined;
15. status is managed;
16. material changes trigger reassessment;
17. old Statement is not automatically used for new state;
18. historical Statements are preserved;
19. Self-Attestation applies (per §42);
20. Governance Feedback Record is considered (per §14);
21. AI Objectives are considered;
22. AI-BOM consistency is verifiable;
23. Model Registry consistency is verifiable;
24. sovereignty claims are supported by evidence;
25. exceptions are traceable (per CAIC-A3 §43.2);
26. Statement is not issued as a substitute for independent certification;
27. Statement is not interpreted as a guarantee of safety;
28. compliance claim is limited to the declared scope;
29. Digital Verification mandatory where A39 certification is claimed;
30. the exact Policy Set ID, published version, and applicable Policy Configuration Binding are recorded and verifiable;
31. the applicable Requirement Coverage Matrix and assessment records under CAIC-A5 §18 are referenced, including applicable CAIC requirements, assessment status, supporting validation and evidence, and material findings or limitations relevant to the declared scope;
32. where CAIC-A1 §5.1 identifies material security threats relevant to the declared scope, the current threat assessment and applicable CAIC control, validation and evidence records are referenced; relevant CAIC-A21 monitoring evidence and its assessment period are referenced where material to the assessment.

## 55. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy |
| CAIC-A3 | Policy Set Object and Policy Configuration Binding (§15.3); Policy Decision Reference (§15.3); Exception Object schema (§43.2) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance assessment; Assurance Level (§9.2); Governance Feedback (§45) |
| CAIC-A6 | Emergency |
| CAIC-A7 | Risk classification; validity baseline (§23) |
| CAIC-A8 | AI-BOM; version hash reference |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO; hierarchy (§5) |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A16 | Runtime enforcement |
| CAIC-A17 | MCP/tool security |
| CAIC-A18 | Agent execution |
| CAIC-A19 | RAG security |
| CAIC-A20 | Observability |
| CAIC-A21 | Monitoring |
| CAIC-A22 | Recovery; §12.1 Canonical Recovery Workflow |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Workload identity |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model registry; version reference |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification; independence (§10) |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
