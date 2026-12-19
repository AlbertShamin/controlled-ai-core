# CAIC-A37 — Regulatory Mapping

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
CAIC-A37 defines the normative framework for mapping external laws, regulations, standards, frameworks, and security references to the requirements of CAIC.

CAIC-A37 provides a structured relationship between: external requirements; requirements of the standard; applicable controls; evidence; implementation status; responsible authority.

CAIC-A37 does not itself constitute legal compliance, certification, or regulatory approval.

1.1 Normative Terms Used in This Document
The terms used in this protocol are interpreted according to the definitions in the applicable CAIC-A protocols and the local definitions below.

| Term | Working definition |
| --- | --- |
| Mapping Type | One of DIRECT / PARTIAL / SUPPORTING / COMPLEMENTARY / NOT_COVERED / NOT_APPLICABLE (§9). |
| Regulatory Requirement Object | The structured object defined in §8; specialization of CAIC-A5 §18 Requirement Coverage Matrix. |
| Requirement Status | The separate applicability and implementation status categories defined in §21. |
| Prevention/Detection/Response/Evidence Model | The four-component model canonically defined in CAIC-A21 §16–§17. |
| No False Equivalence | The anti-overclaiming principle defined in §10; linked to CAIC-A15 §48. |
| Staleness Pattern | The corpus-wide staleness principle referenced in §23.1 (A7 §22 / A9 / A15 / A20 / A21 / A2 §26). |

## 2. Scope
CAIC-A37 applies to AI systems claiming CAIC conformance where external regulatory, contractual, industry, or standards-based obligations are applicable.

The protocol applies to: AI providers; AI deployers; enterprises; public-sector organizations; regulated organizations; critical infrastructure; sovereign deployments; AI platforms; autonomous and multi-agent systems.

## 3. Architectural Role
CAIC-A37 is the external-requirement mapping layer of CAIC.

```text
External Requirement
        ↓
Applicability
        ↓
Regulatory Requirement
        ↓
CAIC Mapping
        ↓
CAIC Control
        ↓
Evidence
        ↓
Compliance Assessment
```

CAIC-A37 does not replace CAIC-A5. CAIC-A5 determines CAIC compliance and assurance status. CAIC-A15 controls the formal Compliance Statement. CAIC-A39 governs independent CAIC certification.

## 4. Fundamental Principle
The standard SHALL maintain a clear distinction between: (1) regulatory requirement; (2) CAIC requirement; (3) implementation control; (4) evidence; (5) compliance determination.

Mapping an external requirement to a CAIC control SHALL NOT by itself establish legal or regulatory compliance.

Reference-Not-Restate. Where a model, taxonomy, or checklist is authoritatively defined in another CAIC protocol (CAIC-A5 §18, CAIC-A7 §23, CAIC-A15 §48, CAIC-A21 §16–§17), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Technology and Jurisdiction Independence
CAIC-A37 SHALL remain independent of: specific vendors; cloud providers; AI models; operating systems; programming languages; deployment models; infrastructure providers.

The same CAIC mapping principles SHALL apply to cloud, on-premise, hybrid, local, edge, air-gapped, and sovereign environments.

## 6. Regulatory Applicability
Every external requirement SHALL be evaluated for applicability.

Applicability MAY depend on: jurisdiction; organization type; AI system role; AI use case; risk classification; autonomy; sector; data processed; deployment location; affected persons; contractual obligations.

Non-applicability SHALL be documented where it materially affects a compliance claim.

## 7. Applicability Record
Where required, an implementation SHALL maintain an Applicability Record containing: requirement identifier; source; jurisdiction; applicable entity; applicability decision; rationale; responsible authority; effective date; review date; related CAIC controls.

## 8. Regulatory Requirement Object
Each mapped external requirement SHOULD be represented by a structured object containing:

```yaml
regulatory_requirement:
  external_requirement_id:
  source:
  source_version:
  jurisdiction:
  article_or_control:
  applicability_status:
  mapping_type:
  caic_requirement_refs:  # exact CAIC-A5 §18 normative requirement references
  caic_protocol_refs:
  controls:
  implementation_status:
  evidence_refs:
  owner:
  effective_from:
  review_date:
```

### 8.1 Structural Relationship to CAIC-A5 §18 Requirement Coverage Matrix
This object is a regulatory-mapping-specific specialization linked to the general CAIC-A5 §18 Requirement Coverage Matrix. CAIC-A5 §18 remains the canonical owner of the base matrix and its fields: exact normative Requirement Reference, Protocol, Applicability, Compliance Profile, Assurance Level, Validation, Evidence, and Compliance Assessment Status.

The identifier `external_requirement_id` identifies the external law, regulation, standard, or framework requirement. It SHALL NOT be confused with the exact CAIC normative requirement references recorded in CAIC-A5 §18. The field `caic_requirement_refs` SHALL reference one or more such normative requirement references; it does not redefine or duplicate the A5 matrix. A37-specific fields add external source, jurisdiction, applicability, and mapping context without creating a parallel compliance-assessment matrix.

CAIC-A5 §18 remains authoritative for compliance-assessment fields and results. In particular, the A5 matrix `Status` is an assessment result and SHALL NOT be conflated with A37 `implementation_status`.

## 9. Mapping Types
CAIC-A37 SHALL distinguish at least:

- DIRECT — CAIC requirement directly addresses the external requirement;
- PARTIAL — CAIC addresses only part of the external requirement;
- SUPPORTING — The standard provides supporting controls;
- COMPLEMENTARY — CAIC contributes but another control is required;
- NOT_COVERED — no applicable CAIC requirement identified;
- NOT_APPLICABLE — external requirement does not apply.

## 10. No False Equivalence
A CAIC control SHALL NOT be represented as equivalent to an external legal or regulatory obligation unless such equivalence is explicitly established by an authorized legal or regulatory authority.

Terms such as: "aligned with"; "supports"; "maps to"; "addresses" — SHALL NOT be replaced with: "certified"; "legally compliant"; "regulator approved" — without independent evidence.

10.1 Relationship to CAIC-A15 §48 Limitations
This is the regulatory-mapping-domain instance of the general anti-overclaiming principle established in CAIC-A15 §48 (Limitations: Compliance Statement is NOT a guarantee of absolute safety, not independent certification, not regulatory approval).

Both protocols SHALL be read as expressions of the same corpus-wide invariant: a CAIC artifact never implies more assurance than its underlying evidence supports.

## 11. Requirement Granularity
Mapping SHOULD be performed at the most useful normative level, such as: regulation; chapter; article; section; control; requirement; principle.

A single external requirement MAY map to multiple CAIC protocols.

A single CAIC requirement MAY support multiple external requirements.

## 12. Bidirectional Traceability
Regulatory mapping SHALL support bidirectional traceability:

```text
External Requirement
        ↕
CAIC Requirement
        ↕
CAIC Control
        ↕
Implementation
        ↕
Evidence
```

An implementation SHOULD be able to determine: which external obligations a CAIC control supports; which CAIC controls support an external obligation; which evidence demonstrates implementation.

## 13. NIST Mapping
CAIC-A37 SHALL support mapping to applicable NIST frameworks and publications.

Applicable mappings MAY include: NIST AI Risk Management Framework; NIST Cybersecurity Framework; NIST Secure Software Development Framework; NIST SP 800-series controls where applicable.

NIST mappings SHALL identify the specific external requirement or control being mapped.

CAIC remains normative independently of NIST.

## 14. ISO Mapping
CAIC-A37 SHALL support mapping to applicable ISO/IEC standards relevant to AI governance, security, risk, privacy, and management systems.

Applicable mappings MAY include: ISO/IEC 42001; ISO/IEC 23894; ISO/IEC 27001; ISO/IEC 27002; other applicable ISO/IEC standards.

The mapping SHALL identify the relevant external requirement and corresponding CAIC control.

## 15. EU AI Act Mapping
Where the EU AI Act applies, CAIC-A37 SHALL support mapping applicable requirements to relevant CAIC controls.

Mapping SHOULD consider, where applicable: risk management; technical documentation; record keeping; transparency; human oversight; accuracy; robustness; cybersecurity; post-market monitoring; provider/deployer responsibilities; obligations associated with the applicable AI system category.

CAIC mapping SHALL NOT be represented as a determination that an organization satisfies the EU AI Act.

## 18. Cross-Framework Mapping
CAIC-A37 MAY map one CAIC requirement to multiple external frameworks.

Example:

| CAIC Domain | NIST | ISO | EU AI Act |
| --- | --- | --- | --- |
| Risk Management | AI RMF | ISO/IEC 23894 | Risk obligations |
| Human Oversight | AI RMF | ISO/IEC 42001 | Human oversight |
| Security | CSF / SP 800 | ISO/IEC 27001 | Cybersecurity |
| Auditability | AI RMF | ISO/IEC 42001 | Record keeping |
| Runtime Control | CSF | ISO/IEC 27001 | Robustness/security |
| Data Governance | AI RMF | ISO/IEC 42001 | Data governance |
18.1 Informative vs Normative Content
The matrix above is informative unless a specific mapping is designated normative.

General rule. Any example, template, illustrative object, or matrix presented in this protocol — including the cross-framework matrix (§18), the requirement-to-protocol mapping (§20), and the machine-readable object (§43) — is informative unless explicitly designated normative.

Normative designation requires explicit declaration (e.g., «this mapping is normative for the applicable deployment profile»).

## 19. CAIC Control Mapping
External requirements SHALL ultimately map to one or more CAIC control domains, including where applicable: Governance; Risk; Policy; Approval; Runtime Security; Identity; Execution; MCP/Tool Security; RAG; Monitoring; Audit; Evidence; Data Security; Human Oversight; Incident Response; Continuity; Supply Chain; Model Governance; Isolation; Network Security.

## 20. Regulatory Requirement to Protocol Mapping
A mapping SHOULD identify the applicable CAIC protocol.

Examples (informative):

| External Requirement | Primary CAIC Area |
| --- | --- |
| AI risk management | CAIC-A7 / CAIC-A5 |
| AI governance | CAIC-A11 / CAIC-A13 |
| Human oversight | CAIC-A34 |
| Runtime cybersecurity | CAIC-A16 |
| AI incident response | CAIC-A35 |
| Business continuity | CAIC-A36 |
| Data protection | CAIC-A33 |
| Auditability | CAIC-A10 / CAIC-A25 |
| Model governance | CAIC-A32 |
| Supply-chain security | CAIC-A31 |
| Policy enforcement | CAIC-A28 |
| Execution control | CAIC-A23 |
| Identity | CAIC-A24 / CAIC-A27 |
| Network control | CAIC-A41 |
| Isolation | CAIC-A40 |

## 21. Requirement Status
Each mapped external requirement SHALL record applicability and implementation as separate dimensions:

Applicability status SHALL be one of: NOT_ASSESSED; APPLICABLE; NOT_APPLICABLE.

Implementation status SHALL be one of: NOT_IMPLEMENTED; PARTIALLY_IMPLEMENTED; IMPLEMENTED.

Evidence availability, review activity, and source lifecycle SHALL be recorded separately from these two dimensions. For example, pending evidence, an ongoing review, or a superseded external requirement SHALL NOT be represented as an applicability or implementation status.

Neither applicability nor implementation status SHALL be inferred solely from the existence of a mapping. This section defines status categories; it does not establish a transition state machine. Any registry-level registration requires separate verification and is not asserted here.

## 22. Evidence Binding
Where a mapping supports a compliance claim, the mapping SHALL reference relevant evidence.

Evidence MAY include: policy records; test results; audit records; runtime evidence; configuration; approval records; risk assessments; incident records; technical documentation; monitoring results; human-oversight records.

Evidence integrity SHALL be governed by CAIC-A25.

## 23. Evidence Freshness
Regulatory mapping evidence SHALL have a defined freshness expectation.

Higher-risk systems SHALL use shorter evidence validity periods.

Material changes SHALL trigger reassessment where they affect the mapped requirement.

23.1 Staleness Pattern Reference
Evidence freshness for regulatory mappings follows the general Staleness pattern already established for:

- Risk Classification (CAIC-A7 §22, STALE state);
- Evidence Freshness (CAIC-A9, CAIC-A15, CAIC-A20);
- Model Behavior Drift (CAIC-A21 §11);
- Silent Capability Drift (CAIC-A2 §26).

This section does not independently define freshness; it applies the existing pattern to regulatory mapping evidence.

## 24. Regulatory Change Management
Organizations SHALL monitor material changes to applicable external requirements.

Changes MAY include: new regulation; amended regulation; revised standard; new supervisory guidance; changed jurisdictional applicability; withdrawn requirement.

Material changes SHALL trigger impact analysis.

## 25. Regulatory Change Impact Analysis
A regulatory change SHALL be evaluated for impact on: CAIC controls; policies; risk classification; autonomy; data handling; human oversight; security; audit; evidence; Compliance Statement.

Where required, CAIC-A5, CAIC-A12, CAIC-A13, and CAIC-A15 SHALL be invoked. Lifecycle-trigger processing SHALL follow CAIC-A13 §16 (Mandatory Intra-Phase Events).

## 26. Version Binding
Every regulatory mapping SHALL identify the applicable version or effective revision of the external source where such versioning exists.

Historical mappings SHALL remain reconstructable.

A new version SHALL NOT silently replace the historical basis of an existing compliance assessment.

## 27. Effective Dates
Mappings SHALL support: publication date; effective date; transition period; review date; supersession date where applicable.

An obligation that is published but not yet effective MAY be tracked separately from an active obligation.

## 28. Jurisdictional Boundaries
Regulatory mappings SHALL identify the jurisdiction to which the requirement applies.

A mapping for one jurisdiction SHALL NOT automatically be treated as applicable to another jurisdiction.

Cross-border AI processing SHALL consider applicable requirements in each relevant jurisdiction.

## 29. Regulatory Conflicts
Where applicable external requirements conflict, the organization SHALL document the conflict and determine the applicable legal or governance basis.

The standard SHALL NOT instruct an organization to violate applicable law.

Where multiple mandatory requirements apply, the implementation SHOULD apply the more restrictive control where legally and operationally appropriate.

Priority context. The canonical six-element CAIC Value-Priority Order is defined in CAIC-A1 §13: Safety > Security > Authorization > Compliance > Sovereignty > Availability. This order governs CAIC value-priority conflicts. Applicable law SHALL prevail where CAIC and regulatory requirements directly conflict.

## 30. CAIC Minimum Baseline
External regulatory mapping SHALL NOT be used to weaken mandatory requirements of the standard.

An organization MAY implement additional controls required by law or contract.

Such controls SHALL coexist with the CAIC baseline.

Formula: External Requirement + CAIC Mandatory Baseline + Organization / Contract Requirements = Effective Control Set.

## 31. Regulatory Gap Analysis
CAIC-A37 SHALL support identification of gaps between: external requirements; CAIC controls; implementation; evidence.

A gap MAY be: regulatory; technical; governance; operational; evidentiary; jurisdictional.

## 32. Gap Treatment
Every material gap SHALL have a documented treatment, such as: remediation; compensating control; additional CAIC control; legal determination; risk acceptance where permitted; exception; non-compliance.

A gap SHALL NOT be hidden by assigning a misleading mapping type.

## 33. Compensating Controls
Where the standard does not fully address an external requirement, additional controls MAY be implemented.

Compensating controls SHALL: be documented; have an owner; have defined scope; be validated where appropriate; produce evidence; be included in compliance assessment.

## 34. Legal Interpretation Boundary
CAIC-A37 SHALL NOT be used as a substitute for legal interpretation.

Where applicability, jurisdiction, or legal meaning is uncertain, the organization SHALL obtain appropriate legal or regulatory determination.

The standard provides technical and governance mapping, not legal advice.

## 35. Compliance Claim Boundary
An organization SHALL NOT claim: «Compliance with this standard means regulatory compliance.»

Instead, claims SHOULD identify the actual relationship, for example: «The CAIC implementation provides controls mapped to applicable requirements of the referenced regulatory framework.»

Any stronger claim SHALL require independent substantiation.

## 36. Relationship with CAIC-A5
CAIC-A5 uses CAIC-A37 mappings as supporting compliance information.

CAIC-A5 SHALL determine: compliance status; assurance status; evidence sufficiency; findings; remediation; applicable compliance profile.

CAIC-A37 SHALL NOT independently issue a compliance status.

## 37. Relationship with CAIC-A15
CAIC-A15 MAY reference the applicable regulatory mappings supporting a Compliance Statement.

The Compliance Statement SHOULD identify: applicable jurisdictions; mapped frameworks; mapping version; relevant evidence; unresolved gaps; limitations.

CAIC-A15 SHALL NOT represent a mapping as independent regulatory certification.

## 38. Relationship with CAIC-A39
CAIC-A39 MAY use CAIC-A37 mappings during certification assessment.

The certification body SHALL independently determine whether the submitted evidence supports the applicable CAIC certification requirements.

Regulatory mapping SHALL NOT replace independent assessment.

## 39. Governance Ownership
The organization SHALL designate responsibility for maintaining regulatory mappings.

Responsibilities SHOULD include: regulatory monitoring; mapping maintenance; applicability determination; change impact analysis; evidence coordination; escalation; review.

AISO SHOULD have appropriate oversight of material AI-related regulatory mappings.

## 40. Regulatory Mapping Review
Mappings SHALL be reviewed: when applicable regulation changes; when CAIC changes materially; when system architecture changes materially; when jurisdiction changes; when use case changes; when risk classification changes; when new AI capabilities are introduced.

40.1 Risk-Dependent Review Cadence
Where a regulatory mapping supports a material compliance claim, the review cadence SHALL follow the risk-dependent validity scale established in CAIC-A7 §23 (Classification Validity):

| Risk Class | Baseline Review Cadence |
| --- | --- |
| LOW | 24 months |
| MEDIUM | 12 months |
| HIGH | 6 months |
| CRITICAL | 6 months + 3-month interim review |
This protocol adopts the existing corpus-wide risk-dependent scale defined in CAIC-A7 §23. The applicable review cadence is specified in §40.1.

A stricter Compliance Profile MAY establish shorter review intervals.

## 41. Auditability
Material mapping decisions SHALL be auditable.

The audit trail SHOULD establish: who created the mapping; who reviewed it; which external source was used; which version applied; which requirements of the standard were mapped; which evidence supported the mapping; when the mapping became effective.

## 42. Mapping Integrity
Published mappings SHALL be protected against unauthorized modification.

Material mapping changes SHALL be versioned.

Where cryptographic integrity is required, CAIC-A25 SHALL apply (with §13.1 strictness escalation for A39-bound evidence).

## 43. Mapping Object
A machine-readable mapping SHOULD contain:

```yaml
caic_regulatory_mapping:
  mapping_id:
  version:
  external_requirement_id:
  requirement_text_reference:
  framework:
  framework_version:
  jurisdiction:
  applicability_status:
  mapping_type:
  caic_requirement_refs:  # exact CAIC-A5 §18 normative requirement references
  caic_protocol_refs:
  controls:
  implementation_status:
  evidence_refs:
  owner:
  reviewer:
  effective_from:
  review_date:
  limitations:
```

Informative status. Per §18.1, this machine-readable object is informative unless explicitly designated normative. It illustrates the minimum recommended structure; implementations MAY vary the serialization provided the semantic fields remain preserved.

## 44. Core Invariants
| # | Invariant |
| --- | --- |
| 1 | A regulatory mapping is not regulatory compliance (§10). |
| 2 | CAIC remains normative independently of external frameworks. |
| 3 | Every material mapping SHALL identify its external requirement. |
| 4 | Applicability SHALL be explicitly determined. |
| 5 | Jurisdiction SHALL be preserved. |
| 6 | External requirement versions SHALL be traceable. |
| 7 | Mapping status SHALL NOT be confused with implementation status. |
| 8 | Evidence SHALL support material compliance claims. |
| 9 | Partial coverage SHALL NOT be represented as full coverage. |
| 10 | External requirements SHALL NOT weaken mandatory CAIC controls. |
| 11 | Regulatory changes SHALL trigger impact analysis where material. |
| 12 | Historical mappings SHALL remain reconstructable. |
| 13 | Mapping changes SHALL be versioned. |
| 14 | Legal interpretation SHALL remain distinct from technical mapping. |
| 15 | AI SHALL NOT independently establish a material regulatory compliance claim (per CAIC-A11 §38). |
| 16 | CAIC-A5 remains the CAIC compliance-assessment authority. |
| 17 | CAIC-A15 remains the Compliance Statement authority. |
| 18 | CAIC-A39 remains the certification authority. |
| 19 | Regulatory mapping SHALL remain auditable. |
| 20 | No mapping SHALL be used to create a false claim of legal, regulatory, or certification status. |
| 21 | Regulatory Requirement Object SHALL be a specialization of CAIC-A5 §18, not a parallel structure (§8.1). |
| 22 | Prevention/Detection/Response/Evidence SHALL reference CAIC-A21 §16–§17 canonical model (including CAIC-A21 §16.1). |
| 23 | Regulatory Mapping Review cadence SHALL follow the risk-dependent scale in CAIC-A7 §23 (§40.1). |
| 24 | Machine-readable and illustrative content SHALL be treated as informative unless explicitly designated normative (§18.1). |
## 45. Prohibited Regulatory Mapping Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| Treating CAIC mapping as legal certification | PROHIBITED |
| Claiming regulatory compliance solely because a framework is listed | PROHIBITED |
| Mapping without identifying the external requirement | PROHIBITED |
| Mapping obsolete regulatory versions as current without disclosure | PROHIBITED |
| Hiding partial coverage behind a "compliant" label | PROHIBITED |
| Ignoring jurisdiction | PROHIBITED |
| Ignoring applicability | PROHIBITED |
| Treating N/A as automatic without justification where required | PROHIBITED |
| Using a mapping to weaken mandatory CAIC controls | PROHIBITED |
| Replacing legal determination with an AI-generated interpretation | PROHIBITED |
| Removing historical mappings | PROHIBITED |
| Modifying mappings without version control | PROHIBITED |
| Claiming evidence exists when it has not been verified | PROHIBITED |
| Treating external framework alignment as independent certification | PROHIBITED |
| Allowing an AI model to independently determine regulatory applicability for a material compliance claim | PROHIBITED |
| Restating Prevention/Detection/Response/Evidence instead of referencing CAIC-A21 §16–§17 (including CAIC-A21 §16.1) | PROHIBITED |
| Maintaining Regulatory Requirement Object as a parallel structure instead of specialization of CAIC-A5 §18 (§8.1) | PROHIBITED |
| Risk-independent regulatory mapping review cadence (§40.1) | PROHIBITED |
| Treating informative examples (§18, §20, §43) as normative without explicit designation (§18.1) | PROHIBITED |
| Restating No False Equivalence without reference to the distinction in §10 (§10.1) | PROHIBITED |
## 46. Validation Requirements
CAIC-A37 SHALL be validated through CAIC-A4.

CAIC-A4 SHALL validate:

- mapping completeness;
- requirement traceability;
- version correctness;
- applicability records;
- evidence references;
- control implementation;
- gap handling;
- mapping integrity;
- Regulatory Requirement Object conforms to §8.1 specialization of A5 §18;
- No False Equivalence via A15 §48 (§10.1);
- Separate applicability and implementation status categories per §21;
- Evidence Freshness via Staleness pattern (§23.1);
- Regulatory Mapping Review cadence per §40.1 / A7 §23;
- Informative/normative designation applied per §18.1.

CAIC-A4 SHALL NOT substitute legal interpretation for the organization's applicable legal determination.

## 47. Continuous Monitoring
Where a regulatory mapping affects continuous compliance, relevant changes SHALL feed into: CAIC-A5; CAIC-A9; CAIC-A21; CAIC-A13; CAIC-A15.

Examples include: regulatory change; compliance control degradation; missing evidence; expired evidence; changed jurisdiction; changed system use case.

## 48. Regulatory Mapping Events
Implementations SHALL support events including:

- `REGULATORY_REQUIREMENT_ADDED`
- `REGULATORY_REQUIREMENT_UPDATED`
- `REGULATORY_REQUIREMENT_SUPERSEDED`
- `REGULATORY_APPLICABILITY_CHANGED`
- `REGULATORY_MAPPING_CREATED`
- `REGULATORY_MAPPING_UPDATED`
- `REGULATORY_GAP_IDENTIFIED`
- `REGULATORY_GAP_REMEDIATED`
- `REGULATORY_EVIDENCE_EXPIRED`
- `REGULATORY_REVIEW_REQUIRED`
- `REGULATORY_COMPLIANCE_IMPACT`

Material events SHALL be auditable.

Forward reference. The event classes defined in this section SHALL be added to CAIC-A21 §41 (Security Events table) at A21's next revision. The 10 escape event classes from CAIC-A40 §46.1 and the A41-generated network event classes defined in CAIC-A41 §49.1 are already registered in CAIC-A21 §41 and are not pending additions. NETWORK_ANOMALY is generated and classified by CAIC-A21 under §36 and is not an A41-generated event class. IDENTITY_COLLISION_DETECTED from CAIC-A24 §32 is already registered in CAIC-A21 §41 and is not a pending addition.

Until that revision, the event class names in this section are the authoritative identifiers for regulatory mapping events.

## 49. Minimum Conformance
An implementation claiming CAIC-A37 conformance SHALL provide: regulatory applicability determination; regulatory requirement identification; version-aware mapping; jurisdiction identification; mapping classification; CAIC control mapping; evidence references; gap identification; gap treatment; mapping ownership; mapping review per §40.1; change management; historical traceability; auditability.

Where NIST, ISO, or the EU AI Act are claimed as applicable references, their relevant requirements SHALL be explicitly mapped rather than merely listed.
