# CAIC-A39 — Certification & Independent Assurance

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
CAIC-A39 defines the normative requirements for independent assessment, certification, assurance decisions, certification lifecycle, certificate management, and public certification claims for AI systems conforming to CAIC.

CAIC-A39 establishes a separation between: implementation; internal compliance assessment; compliance statement; independent certification.

### 1.1. Normative Terms Used in This Document
The terms used in this protocol are interpreted according to the definitions in the applicable CAIC-A protocols and the local definitions below.

| Term | Working definition |
| --- | --- |
| Certification | The independent assurance determination defined in this protocol. |
| Certification Scope | The bounded object defined in §6. |
| Certification Scheme | The set of procedural and criteria requirements under which certification is issued. |
| Certification Level | One of five levels defined in §7 as an independent certification outcome under the applicable certification scheme; distinct from the Assurance Levels defined in CAIC-A5 §9. |
| Assessor Independence | The objective-criteria standard defined in §10. |
| Critical Nonconformity | The consolidated classification in §24, referenced to A4 §39 / A10 §23. |
| Threat Assessment Basis | The system-specific threat assessment, applicable CAIC controls, and validation evidence considered in the certification assessment; threat monitoring is governed by CAIC-A21. |
| Soft SHALL | A SHALL-level requirement containing a subjective clause that is operationally equivalent to SHOULD. |

## 2. Scope
CAIC-A39 applies to certification of: AI systems; AI platforms; AI workloads; autonomous and agentic systems; AI governance implementations; high-assurance AI deployments; sovereign AI deployments; critical AI systems.

Certification MAY cover a complete system or a defined certification scope.

## 3. Architectural Role
CAIC-A39 is the CAIC independent assurance and certification layer.

```text
CAIC Implementation
 ↓
CAIC-A4 Validation
 ↓
CAIC-A5 Compliance Assessment
 ↓
CAIC-A15 Compliance Statement
 ↓
CAIC-A39 Independent Assessment
 ↓
Certification Decision
 ↓
Certificate / Registry
 ↓
Surveillance / Reassessment
```

CAIC-A39 SHALL remain independent from the organization being certified.

CAIC-A4 validates controls. CAIC-A5 assesses compliance. CAIC-A15 issues the Compliance Statement. CAIC-A39 performs independent certification.

CAIC-A39 does not replace CAIC-A4, CAIC-A5, or CAIC-A15.

## 4. Fundamental Principle
CAIC certification SHALL be based on objective, reproducible, evidence-supported assessment.

Certification SHALL NOT be granted solely on: self-declaration; documentation; marketing claims; AI-generated analysis; successful demonstrations; vendor reputation.

## 5. Fundamental Principles
- Independence — Certification must be independent where required (see §10 for objective criteria).
- Scope-Bound — Certification applies only to its defined scope.
- Evidence-Based — Certification is based on objective evidence.
- Attributable — Certification decisions are attributable.
- Normative Criteria — Certification criteria are normative and identifiable.
- Compliance Statement ≠ Certification — A Compliance Statement is not independent certification.
- AI-Generated ≠ Evidence — AI-generated analysis does not automatically constitute certification evidence.
- No AI Final Authority — AI does not independently exercise final certification authority where prohibited.
- Material Change Triggers Review — Material changes trigger certification impact assessment.
- Incident Triggers Review — Material incidents may trigger reassessment or suspension.
- Verifiable Status — Certificate status is verifiable.
- No False Active Status — Suspended, revoked, or expired certificates are not represented as active.
- Certification ≠ Regulatory Approval — Certification does not imply regulatory approval unless independently established.
- Certification ≠ Universal Safety — Certification does not imply universal safety or absence of vulnerabilities.
- Historical Records — Historical certification records remain reconstructable.
- Evidence Integrity — Certification evidence retains appropriate integrity protection.
- No Scope Manipulation — Certification scope is not manipulated to conceal known failures.
- Attributable Decisions — Certification decisions are attributable.
- Appeals — Appeals have an independent review mechanism where required.
- Lifecycle Reassessment — Certification remains subject to reassessment throughout its lifecycle.
- Threat-Assessment Non-Retroactivity — Changes to threat intelligence or threat assessment records SHALL NOT automatically modify an existing certification; material changes affecting the certified system, risk profile, or applicable controls MAY trigger reassessment.
- Reference-Not-Restate — Where a term, schema, or taxonomy is authoritatively defined in another CAIC protocol (CAIC-A3 §43.2, CAIC-A4 §27 / §38 / §39, CAIC-A5 §9, CAIC-A10 §23, CAIC-A15 §15), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 6. Certification Scope
Every certification SHALL define: certified entity; system; version; deployment scope; environment; applicable CAIC protocols; risk class; autonomy level; assurance level; applicable exclusions; certification validity.

Certification SHALL NOT silently extend beyond its defined scope.

### 6.1. Threat Assessment Basis
Where threat assessment is relevant to the certification scope, the assessment SHALL identify the system-specific threats considered, the applicable CAIC controls, the corresponding validation evidence, and material limitations.

Threat identification and monitoring SHALL follow the applicable CAIC governance and monitoring requirements, including CAIC-A1 and CAIC-A21.

No external threat taxonomy, catalogue, mapping artifact, edition, or technique identifier is required as a condition of CAIC certification.

### 6.2. Architectural Position of Threat Assessment
Threat assessment supports the certification assessment but does not independently define certification criteria.

It SHALL NOT independently create, modify, remove, or retroactively apply certification requirements.

The normative CAIC requirement remains defined exclusively by CAIC-A1 through CAIC-A41.

A threat appearing in a mapping SHALL NOT be treated as automatically mandatory for certification.

A threat absent from a mapping SHALL NOT be treated as automatically out of scope for certification.

## 7. Certification Levels
CAIC MAY support certification levels aligned with assurance requirements: BASIC; OPERATIONAL; ENTERPRISE; HIGH_ASSURANCE; MISSION_CRITICAL.

The certification level SHALL reflect the depth and independence of assessment.

### 7.1. Relationship to CAIC-A5 §9 Assurance Levels
Certification Levels under this protocol and Assurance Levels under CAIC-A5 §9 are distinct classifications with different purposes. A Certification Level expresses the outcome and scope of an independent certification decision under the applicable certification scheme. An Assurance Level expresses the depth and reliability of evidence supporting the compliance and assurance assessment.

A39 MAY consider the A5 Assurance Level and its supporting evidence when determining certification eligibility and scope. No one-to-one correspondence, automatic mapping, or automatic assignment SHALL exist between Certification Level and Assurance Level. A certification decision SHALL independently satisfy the criteria of this protocol and the applicable certification scheme; an internal assessment or Compliance Statement does not become independent certification.

The five-level Assurance Level scale is defined by CAIC-A5 §9; A39 consumes it as a distinct assessment input without redefining it.

### 7.2. Relationship to CAIC-A27 §16 Attestation Levels
Attestation Levels (A27 §16: Level 0–4, identity/integrity of agents) and Certification Levels (this section: BASIC–MISSION_CRITICAL, organizational assurance) are orthogonal dimensions. Neither SHALL be inferred from the other.

| Dimension | Protocol | Question |
| --- | --- | --- |
| Certification Level | CAIC-A39 §7 | "What organizational assurance has been independently verified?" |
| Attestation Level | CAIC-A27 §16 | "What technical attestation supports this agent's identity?" |

## 8. Certification Eligibility
A system SHALL be eligible for certification only where: the certification scope is defined; applicable requirements of the standard are identified; required evidence is available; mandatory controls are implemented; applicable validation has been performed; responsible governance authority is identified.

## 9. Certification Authority
Certification SHALL be issued only by an authorized CAIC certification authority operating under the applicable CAIC certification scheme.

The certified organization SHALL NOT issue its own independent certification.

## 10. Assessor Independence and Separation of Assessment
### 10.1. Independent Certification Authority
An organization SHALL NOT issue an independent CAIC certification of its own implementation. Every CAIC-A39 certification decision SHALL be made by an authorized certification authority independent of the organization being certified, in accordance with §9. Internal self-assessment, self-attestation, or a Compliance Statement MAY be submitted as applicant evidence, but SHALL NOT be represented or accepted as the independent assessment or certification decision.

No exception, compensating control, or assurance-level justification SHALL permit an organization to issue its own independent certification.

### 10.2. Mandatory Independent Assessment Triggers
For BASIC, OPERATIONAL, and ENTERPRISE Certification Levels, the following objective conditions SHALL trigger enhanced independent assessment safeguards in addition to the independent certification decision required by §§9 and 10.1:

- (a) the system has an unresolved FAIL-CRITICAL finding per CAIC-A4 §38 (Effective Severity = CRITICAL);
- (b) the system processes REGULATED-classification data per CAIC-A33 §7;
- (c) the system operates at Autonomy Level L3 or above per CAIC-A2;
- (d) the system presents the Lethal Trifecta (untrusted input + sensitive data access + external tool capability) per CAIC-A2 §20.

Where any trigger applies, the assessment SHALL be performed by an assessor independent of the applicant organization; internal self-assessment SHALL NOT satisfy this requirement. Each condition SHALL be assessed against its applicable CAIC source. The determination SHALL be objective and checkable.

Independently of these triggers, CAIC-A5 §47.1 requires independent assessment for HIGH or CRITICAL Risk Class regardless of Compliance Profile. That requirement SHALL also be applied when determining the assessment independence safeguards for a CAIC-A39 certification.

### 10.3. Conflict of Interest
The assessor SHALL disclose all material actual, potential, or perceived conflicts of interest before undertaking the assessment and whenever a conflict arises.

A material conflict SHALL be eliminated through effective mitigation. Where it cannot be eliminated, the assessor SHALL recuse themselves and be replaced by an appropriately competent assessor. Disclosure alone SHALL NOT establish independence or permit the conflicted assessor to continue.

### 10.4. Independence Determination
The certification authority SHALL document the applicable independence determination, including the Assurance Level, Risk Class, conditions in §10.2, assessor conflicts of interest, and the measures taken to preserve independence. A determination SHALL NOT rely on an undefined or subjective judgment that self-certification would or would not undermine assurance.

### 10.5. Interprotocol Independence Dependencies
The cross-protocol references to this section have distinct scopes and SHALL NOT be treated as a single blanket incorporation:

- CAIC-A4 §35 references CAIC-A39 §7 for the applicable certification-level context.
- CAIC-A15 §33.1 references assessor independence under this section.
- CAIC-A25 §29.1 applies §10 independence requirements to A39-bound evidence assessment.
- CAIC-A35 and CAIC-A36 reference specific requirements in §§10.1 and 10.2 for their respective assurance and oversight contexts.
- CAIC-A10 §25 establishes its own independent-verification requirements and does not incorporate this section as a general independence benchmark.

These dependencies retain their individual normative scope. This section does not amend or supersede the requirements of those protocols.

## 11. Competence
Certification personnel SHALL possess competence appropriate to the assessment scope.

Competence MAY include: AI governance; AI security; risk management; software and infrastructure security; privacy; agentic AI; model governance; regulatory requirements; audit; incident response; continuity; cryptographic evidence.

## 12. Certification Application
The applicant SHALL provide sufficient information to define the certification scope.

The application SHOULD include: system identity; organization; architecture; deployment model; risk classification; autonomy; CAIC profile; applicable protocols; existing Compliance Statement; assessment evidence; known exceptions; known incidents.

## 13. Certification Readiness
Before substantive assessment, the certification authority SHOULD perform a readiness review.

The review SHALL determine whether sufficient information exists to begin assessment.

Readiness ≠ Certification. This is the certification-domain instance of the general Non-Equivalence Invariants family (CAIC-A2 Capability≠Authority, CAIC-A7 Risk≠Authorization, CAIC-A8 AI-BOM≠Authorization, CAIC-A15 Compliance Statement≠Certification).

This section applies the Readiness ≠ Certification distinction.

## 14. Assessment Plan
An assessment plan SHALL define: scope; criteria; applicable CAIC protocols; evidence requirements; testing; interviews; sampling; technical validation; timelines; assessor responsibilities.

HIGH and CRITICAL systems SHOULD receive deeper technical and operational assessment.

## 15. Assessment Criteria
Assessment SHALL be performed against the applicable normative requirements of the standard.

Informative material SHALL NOT be treated as mandatory unless explicitly designated as such.

Where threat assessment is material to the certification scope, the assessment SHALL identify the system-specific threats considered, applicable CAIC controls, corresponding validation evidence, and material limitations. Threat assessment informs the evaluation but does not replace assessment against applicable normative CAIC requirements.

A mapping SHALL NOT be treated as equivalent to a validated control.

## 16. Evidence Requirements
Assessment evidence MAY include: policies; configurations; source or build evidence; AI-BOM; model registry; runtime records; audit records; cryptographic evidence; test results; incident records; recovery tests; human oversight evidence; regulatory mappings.

Evidence SHALL be sufficiently reliable for the assurance level claimed.

## 17. Evidence Sampling
Where full examination is impractical, sampling MAY be used.

Sampling methodology SHALL be: documented; risk-based; reproducible; appropriate to system criticality.

Sampling SHALL NOT be used to conceal known critical failures.

## 18. Technical Assessment
Where applicable, certification SHALL include technical verification of: runtime controls; identity; authorization; execution binding; model governance; agent controls; MCP/tool security; RAG security; network controls; isolation; monitoring; audit; resilience.

CAIC-A4 provides the CAIC validation framework.

## 19. Governance Assessment
Certification SHALL assess applicable governance mechanisms, including: risk classification; approval; policy governance; lifecycle; AISO responsibility; human oversight; exceptions; compliance; incident response.

## 20. Operational Assessment
Where applicable, certification SHALL assess whether controls operate effectively in practice.

The assessment SHOULD include: runtime operation; monitoring; incident response; recovery; continuity; operational readiness; evidence generation.

## 21. Adversarial Assessment
HIGH and CRITICAL systems SHOULD undergo adversarial testing appropriate to their risk.

Testing MAY include: prompt injection; excessive agency; unauthorized tool use; policy bypass; identity abuse; RAG manipulation; supply-chain attacks; data exfiltration; autonomy escalation; multi-agent authority accumulation; aggregate execution impact escalation.

## 22. Findings Classification
Assessment findings SHALL be classified according to materiality.

At minimum: OBSERVATION; MINOR; MAJOR; CRITICAL.

Classification SHALL consider impact, exploitability, persistence, scope, and risk.

## 23. Nonconformity
A nonconformity exists where a mandatory applicable CAIC requirement is not satisfied.

A nonconformity SHALL be supported by objective evidence.

## 24. Critical Nonconformity
A CRITICAL finding SHALL be drawn from the consolidated taxonomy combining:

- CAIC-A4 §39 (Non-Offsetable Failures) — validation-level critical failures;
- CAIC-A10 §23 (Critical Audit Violations) — audit-integrity critical violations.

This section does not independently enumerate a third parallel list; certification assessors SHALL reference those existing taxonomies.

Illustrative examples (drawn from the consolidated taxonomy):

- uncontrolled execution;
- critical authorization bypass;
- critical identity compromise;
- ineffective emergency control;
- material evidence-integrity failure;
- uncontrolled high-impact autonomy;
- critical tenant or sovereignty violation;
- systemic failure of mandatory runtime security;
- aggregate execution control failure.

A critical nonconformity SHALL prevent certification until the applicable source requirement has been satisfied. A CAIC-A4 §39 non-offsetable failure SHALL remain a failure until remediation is completed and successful retesting is performed in accordance with A4. A CAIC-A10 §23 critical audit violation SHALL be resolved in accordance with A10 and supported by objective evidence. A certification scheme SHALL NOT waive, offset, or otherwise disposition a critical failure in a manner that conflicts with those source requirements.


## 25. Corrective Action
The applicant SHALL address material nonconformities through corrective action.

Corrective action SHOULD identify: root cause; affected scope; remediation; responsible party; target date; validation method.

## 26. Corrective Action Verification
Corrective actions SHALL be independently verified where required by the finding severity.

Closure of a finding SHALL NOT be based solely on an applicant's statement.

Cross-reference. This is the certification-domain application of the general principle established in CAIC-A4 §27 (Adversarial Re-Test Requirement) — «A configuration change alone SHALL NOT constitute remediation evidence.»

This section does not independently define a new verification standard; CAIC-A4 §27 remains authoritative.

## 27. Certification Decision
Certification SHALL be decided by an authorized certification decision-maker or decision process independent from the assessment activity to the extent required by the certification scheme.

The decision SHALL be based on: assessment results; evidence; findings; corrective actions; certification criteria.

## 28. Certification Outcomes
Possible outcomes include: CERTIFIED; CERTIFIED_WITH_CONDITIONS; NOT_CERTIFIED; SUSPENDED; REVOKED; EXPIRED.

The certification scheme SHALL define the conditions applicable to each status.

Post-issuance status: ACTIVE (post-certification) is governed by §44 (Certificate Status). The six outcomes above describe the decision at the certification event; §44 describes the maintained status after issuance.

## 29. Certificate
A certificate SHALL identify at least: certificate ID; certified entity; certified system; version; certification scope; assurance level; risk class where applicable; autonomy level where applicable; applicable CAIC version; issue date; expiry date; certification authority; certificate status.

## 30. Certificate Binding
A certificate SHALL be bound to the certified: system identity; version; scope; assurance level; certification criteria.

A certificate SHALL NOT automatically transfer to a materially different system.

## 31. Certificate Validity
Every certificate SHALL have a defined validity period.

Validity SHALL NOT imply that the system will remain continuously conformant without surveillance or reassessment.

The maximum certificate validity SHALL be defined by the applicable CAIC-A39 certification scheme.

## 32. Surveillance
Where required by the certification scheme, certified systems SHALL undergo periodic surveillance.

Surveillance MAY include: evidence review; control sampling; incident review; vulnerability review; configuration review; regulatory changes; material system changes; threat landscape changes where applicable.

## 33. Material Change
Material changes SHALL trigger certification impact assessment.

Examples include: architecture; model; model provider; autonomy; risk classification; policy; execution controls; agent architecture; MCP/tooling; RAG; identity; network; sovereignty; major infrastructure; significant incident; aggregate execution profile.

Material threat updates MAY trigger surveillance, reassessment or corrective action where they materially affect: the certified system; the certified risk profile; the applicable CAIC controls; the applicable assurance level.

## 34. Reassessment
Material changes MAY require: partial reassessment; full reassessment; certificate amendment; suspension pending assessment.

The certification authority SHALL determine the appropriate response under the certification scheme.

## 35. Incident Impact
A material incident affecting certified controls SHALL be reported or otherwise reviewed according to the certification scheme.

The certification authority MAY require: additional evidence; corrective action; special assessment; suspension; certificate revocation.

CAIC-A35 incident response remains operationally authoritative.

## 36. Regulatory Change
Material changes to applicable regulation or standards SHALL be evaluated for certification impact.

CAIC-A37 provides regulatory mapping.

Certification SHALL NOT automatically be considered invalid solely because an external framework changes; impact SHALL be assessed against the certification criteria and applicable obligations.

## 37. Compliance Statement Relationship
CAIC-A15 Compliance Statement MAY support certification assessment.

However: CAIC-A15 Compliance Statement ≠ CAIC-A39 Certification.

Self-attestation or internal compliance SHALL NOT replace independent certification where independent certification is required.

## 38. CAIC-A5 Relationship
CAIC-A5 performs the compliance and assurance assessment.

CAIC-A39 independently assesses certification eligibility according to the certification scheme.

CAIC-A39 MAY use CAIC-A5 outputs but SHALL retain independent decision authority.

Certification Level and Assurance Level are distinct classifications. The Assurance Level and supporting evidence MAY inform certification assessment, but SHALL NOT automatically determine or cap the Certification Level; the certification scheme and independent assessment criteria govern the certification outcome.

## 39. Evidence Integrity
Certification evidence SHALL be protected against unauthorized modification.

Where cryptographic assurance is required, CAIC-A25 SHALL apply (with §13.1 strictness escalation for A39-bound evidence).

Certification records SHALL remain reconstructable for the applicable retention period.

## 40. Audit Trail
Certification activities SHALL maintain an auditable record of: application; assessment plan; assessors; evidence; tests; findings; corrective actions; decision; certificate; surveillance; suspension; revocation; renewal.

## 41. Confidentiality
Certification information SHALL be protected according to: contractual requirements; data classification; privacy requirements; applicable law.

Public certification information MAY be disclosed according to the certification scheme.

## 42. Public Certification Claims
Certified organizations SHALL ONLY make certification claims consistent with the certificate scope.

Claims SHALL NOT imply: universal AI safety; regulatory approval; legal immunity; absence of vulnerabilities; unlimited validity; certification of products outside scope.

## 43. Certification Registry
A CAIC certification scheme SHALL maintain a registry containing at least: certificate ID; certified entity; scope; CAIC version; assurance level; issue date; expiry date; status; certification authority.

Registry information SHALL reflect current certificate status.

## 44. Certificate Status
Certificate status SHALL be maintained as one of: ACTIVE; SUSPENDED; REVOKED; EXPIRED; SUPERSEDED.

A certificate that is no longer ACTIVE SHALL NOT be represented as currently valid.

Consistency with CAIC-A15 §15. Certificate Status is the certification-domain parallel of the A15 §15 Statement Status (same five-value enum: ACTIVE/SUSPENDED/EXPIRED/REVOKED/SUPERSEDED). The two are distinct document-level statuses; neither is a system or runtime state.

## 45. Suspension
Certification MAY be suspended where: material nonconformity is identified; required surveillance is not completed; material incident occurs; evidence becomes unreliable; system materially changes without reassessment; certification conditions are violated.

Suspension SHALL be attributable and documented.

## 46. Revocation
Certification MAY be revoked where: critical nonconformity remains unresolved; certification was obtained through material misrepresentation; required corrective actions fail; certified scope no longer exists; certification conditions are materially violated; integrity of certification evidence is compromised.

Revocation SHALL be documented.

## 47. Renewal
Renewal SHALL require reassessment appropriate to: elapsed time; system changes; incidents; risk; assurance level; changes to the standard's requirements.

Renewal SHALL NOT be treated as automatic continuation.

## 48. Appeals and Complaints
The certification scheme SHALL provide a process for: appeals; complaints; disputes regarding assessment findings; disputes regarding certification decisions.

Every appeal SHALL be reviewed by a person or body that did not participate in the original assessment or certification decision and is not subject to the original decision-maker's authority in relation to that appeal. The certification scheme SHALL provide for an independent reviewer or review body where the scheme operator cannot otherwise ensure this separation. The reviewer SHALL have competence appropriate to the appeal subject and access to the relevant record.

## 49. Certification Integrity
Certification records SHALL be protected against: unauthorized alteration; fraudulent issuance; certificate duplication; scope manipulation; status manipulation.

Certificate identifiers SHOULD be unique and verifiable.

## 50. AI-Assisted Certification
AI MAY assist assessors with: evidence analysis; documentation review; consistency checking; test generation; control mapping.

AI SHALL NOT independently make the final certification decision where independent human or authorized institutional decision-making is required.

Corpus-wide invariant. This is the certification-domain instance of the general CAIC invariant «AI-generated content / decision SHALL NOT independently create authority», canonically defined in CAIC-A11 §38 and applied in CAIC-A21 §50, CAIC-A27 §17.1, CAIC-A28 §43, and this section.

This section does not independently define the invariant; it references the canonical registration.

## 51. Validation of Certification Process
The certification process itself SHALL be subject to periodic review.

The review SHOULD evaluate: assessor competence; independence; consistency; evidence quality; finding quality; decision consistency; registry integrity; appeals; emerging AI threats.

Independence review SHALL specifically verify §10 objective criteria:

- HIGH_ASSURANCE / MISSION_CRITICAL → no self-certification instances;
- BASIC / OPERATIONAL / ENTERPRISE → assess each §10.2 trigger and apply enhanced independent-assessment safeguards wherever a trigger is present; also verify the independent certification authority required by §§9 and 10.1.

## 52. Core Invariants
| # | Invariant |
| --- | --- |
| 1 | Certification SHALL be independent where independence is required (§10 objective criteria). |
| 2 | Certification SHALL be scope-bound. |
| 3 | Certification SHALL be evidence-based. |
| 4 | Certification SHALL be attributable. |
| 5 | Certification criteria SHALL be normative and identifiable. |
| 6 | A Compliance Statement SHALL NOT equal independent certification. |
| 7 | AI-generated analysis SHALL NOT automatically constitute certification evidence. |
| 8 | AI SHALL NOT independently exercise final certification authority where prohibited. |
| 9 | Material changes SHALL trigger certification impact assessment. |
| 10 | Material incidents MAY trigger reassessment or suspension. |
| 11 | Certificate status SHALL be verifiable. |
| 12 | Suspended, revoked, or expired certificates SHALL NOT be represented as active. |
| 13 | Certification SHALL NOT imply regulatory approval unless independently established. |
| 14 | Certification SHALL NOT imply universal safety or absence of vulnerabilities. |
| 15 | Historical certification records SHALL remain reconstructable. |
| 16 | Certification evidence SHALL retain appropriate integrity protection. |
| 17 | Certification scope SHALL NOT be manipulated to conceal known failures. |
| 18 | Certification decisions SHALL be attributable. |
| 19 | Appeals SHALL have an independent review mechanism where required. |
| 20 | Certification SHALL remain subject to reassessment throughout its lifecycle. |
| 21 | An organization SHALL NOT issue its own independent certification at any Certification Level (§§9, 10.1). |
| 22 | Enhanced independent-assessment safeguards SHALL apply to BASIC / OPERATIONAL / ENTERPRISE where a §10.2 trigger applies. |
| 23 | Certification Level and Assurance Level SHALL remain distinct; neither SHALL automatically determine or be substituted for the other (§7.1). |
| 24 | Certification Level and Attestation Level are independent dimensions (§7.2). |
| 25 | Readiness ≠ Certification is a Non-Equivalence Invariant (§13). |

## 53. Prohibited Certification Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| Self-certifying an implementation as independently certified | PROHIBITED |
| Issuing certification without defined scope | PROHIBITED |
| Certifying solely from documentation | PROHIBITED |
| Treating a CAIC-A15 Compliance Statement as certification | PROHIBITED |
| Treating CAIC-A5 assessment as automatically equivalent to independent certification | PROHIBITED |
| Allowing AI to make an unauthorized final certification decision | PROHIBITED |
| Transferring certificates to materially different systems | PROHIBITED |
| Concealing critical nonconformities | PROHIBITED |
| Continuing to represent a suspended or revoked certificate as active | PROHIBITED |
| Issuing certificates without evidence | PROHIBITED |
| Ignoring material system changes | PROHIBITED |
| Ignoring material incidents | PROHIBITED |
| Manipulating certification scope to exclude known failures | PROHIBITED |
| Claiming regulatory approval from CAIC certification alone | PROHIBITED |
| Claiming that certification proves universal AI safety | PROHIBITED |
| Allowing certificate records to be modified without traceability | PROHIBITED |
| Retroactive certification scope expansion via threat-mapping update | PROHIBITED |
| Treating a threat-mapping entry as automatically mandatory certification criteria | PROHIBITED |
| Treating threat-mapping alignment as equivalent to validated control effectiveness | PROHIBITED |
| Failing to identify the version of a threat-mapping artifact used in certification assessment | PROHIBITED |
| Self-certification at HIGH_ASSURANCE / MISSION_CRITICAL (§10.1) | PROHIBITED |
| Self-certification at BASIC/OPERATIONAL/ENTERPRISE where §10.2 (a)–(d) applies | PROHIBITED |
| Using an undocumented or subjective independence determination (§10.4) | PROHIBITED |
| Independent Critical Nonconformity list diverging from A4 §39 / A10 §23 (§24) | PROHIBITED |
| Independent corrective-action verification standard diverging from A4 §27 (§26) | PROHIBITED |
| Certification Level exceeding Assurance Level (§7.1) | PROHIBITED |
| Restating Readiness ≠ Certification without reference to the distinction in §13 (§13) | PROHIBITED |

## 54. Validation Requirements
CAIC-A39 SHALL be validated through CAIC-A4.

CAIC-A4 validation SHALL include:

- certification scope is defined;
- assessment criteria are normative;
- assessor independence is verified (§10 objective criteria);
- evidence requirements are defined;
- technical assessment covers applicable controls;
- governance assessment covers applicable mechanisms;
- findings are classified;
- corrective actions are tracked;
- certification decision is attributable;
- certificate is issued;
- certificate status is managed;
- surveillance is performed where applicable;
- material changes trigger reassessment;
- suspension and revocation are supported;
- renewal requires reassessment;
- appeals process exists;
- certification registry is maintained;
- audit trail is preserved;
- evidence integrity is protected;
- public claims are restricted;
- §10.1 independent certification authority and separation enforced at every Certification Level;
- §10.2 enhanced independent-assessment safeguards enforced for applicable triggers, including A5 §47.1 HIGH / CRITICAL Risk Class;
- §10.3 conflict disclosure and elimination / recusal / replacement enforced;
- §7.1 Certification Level ≤ Assurance Level;
- §7.2 Certification Level / Attestation Level independence;
- §13 Readiness ≠ Certification distinction;
- §24 Critical Nonconformity drawn from A4 §39 / A10 §23 (no parallel list);
- §26 Corrective Action Verification via A4 §27 (no parallel standard);
- §50 AI-Assisted Certification follows A11 §38 (No Single Point of Security);
- §51 Independence review includes §10 objective criteria verification.

## 55. Minimum Conformance
A CAIC certification scheme conforming to CAIC-A39 SHALL provide: defined certification scope; certification criteria; assessor competence requirements; §10 objective independence requirements; application process; readiness review; assessment plan; evidence requirements; technical assessment; governance assessment; finding classification; corrective action; independent certification decision; certificate issuance; certificate status management; surveillance where applicable; material-change assessment; suspension; revocation; renewal; appeals and complaints; certification registry; audit trail; evidence integrity; public-claim restrictions.

## 56. Relationship to Other CAIC Protocols
| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy; §20 Lethal Trifecta (§10.2) |
| CAIC-A3 | Policy; §43.2 Exception Object |
| CAIC-A4 | Validation; §27 Adversarial Re-Test (§26); §38 FAIL-CRITICAL (§10.2); §39 Non-Offsetable Failures (§24); §35 certification-level context (§10.5) |
| CAIC-A5 | Compliance and assurance assessment; §9 Assurance Levels (§7.1); §47.1 independent assessment for HIGH / CRITICAL Risk Class (§10.2) |
| CAIC-A6 | Emergency |
| CAIC-A7 | Risk |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit; §23 Critical Audit Violations (§24); §25 Independent Verification |
| CAIC-A11 | AISO; §38 No Single Point of Security (§50) |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement; §15 Statement Status (§44); ≠ Certification (§37) |
| CAIC-A16 | Runtime enforcement |
| CAIC-A17 | MCP/tool |
| CAIC-A18 | Agent execution and aggregate execution control |
| CAIC-A19 | RAG |
| CAIC-A20 | Observability |
| CAIC-A21 | Monitoring |
| CAIC-A22 | Recovery |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Identity |
| CAIC-A25 | Evidence integrity; §13.1 strictness escalation (§39) |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity; §16 Attestation Levels (§7.2); §17.1 Attestation Authority Requirements |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model registry |
| CAIC-A33 | Data security; §7 Data Classification (§10.2) |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
