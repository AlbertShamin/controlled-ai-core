# CAIC-AG9 — Certification & Assurance
Document: CAIC-AG9 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A5, A15, A39

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

CAIC-AG9 defines agent-specific assurance requirements and, when certification is sought, certification scopes and evidence requirements for agents, agent platforms, multi-agent orchestration, managed runtimes and consumed agents.

The applicable AG9 assurance and evidence requirements may be used for internal governance and assurance without making a certification claim. Certification procedures, certification decisions and certificate status remain governed by A39 and apply only when certification is sought.

AG9 also defines:

the evidence deltas that agent-specific certification requires;

the GRC Evidence Profile for regulated deployments;

the Continuous Certification Record;

the Extended Profile declaration (with reference to CAIC-AG-Extended);

public-claim restrictions.

AG9 does not replace A5 (Compliance), A15 (Compliance Statement) or A39 (Certification). It specializes them for agents.

## 2. Scope
> **Requirement level:** **MUST** · **Applies to:** all (agent assurance); certification-specific provisions apply when certification is sought

AG9 has two distinct application modes:

- **Agent assurance:** the applicable AG9 requirements and evidence elements apply when AG9 is included by the AG0 applicability matrix or when an organization adopts AG9 for internal assurance. This does not constitute certification and does not authorize a certification claim.
- **Certification:** the certification scopes, assessment procedure, certification decision and public-claim rules in this document apply when an organization seeks or claims certification under A39.

The absence of a certification claim does not make AG9 assurance requirements inapplicable where AG0 or another normative requirement calls for them. It does mean that no certification status, certificate, surveillance obligation or certification claim is created by internal use of AG9.

## 3. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** all

A5, A15 and A39 remain authoritative. AG9 **SHALL NOT** replace A39; AG9 defines only agent-specific scopes and evidence deltas.

A5 — defines compliance and assurance framework.

A15 — defines Compliance Statement.

A39 — defines independent certification.

AG9 — defines agent-specific assurance evidence and, where certification is sought, certification scopes and evidence deltas used with A5/A15/A39.

A39 remains authoritative for certification-body competence, impartiality, assessment governance, certification decisions, certificate validity, surveillance, suspension, withdrawal, complaints and appeals. AG9 does not independently establish those procedures or time periods.

On conflict between AG9 and A5/A15/A39, the stricter applicable requirement applies.

## 4. Certification Scopes
> **Requirement level:** **MUST** · **Applies to:** all (if certification claimed)

AG9 defines five certification scopes.

| Scope | What Is Assessed | Scope Boundary and Minimum Requirements |
| --- | --- | --- |
| AG-S1 — Agent Product | An individual agent product, including its agent-specific design, artifacts, declared capabilities and supported execution configuration | The product publisher's agent-level responsibilities. Does not by itself certify a hosting platform, a separately operated managed runtime or every consumer deployment. Apply all AG profiles required by AG0 for the assessed Agent Class and triggered capabilities; Class D requires AG1–AG11 and full AG-Extended. |
| AG-S2 — Agent Platform | A platform used to build, configure, govern or operate agents | The platform's own control plane and platform-level functions, plus applicable evidence for participating agents. Does not automatically certify every agent, customer configuration or runtime hosted on the platform. Apply AG0 applicability and all platform-relevant AG profiles. |
| AG-S3 — Multi-Agent System | A defined, versioned multi-agent composition and its operating organization | The specific agents, orchestration, delegation, shared resources and system-level controls within the declared boundary. Does not certify the underlying platform or managed runtime unless separately included. AG9 itself is an assurance/certification protocol and is not a technical profile that the assessed system must implement. |
| AG-S4 — Managed Agent Runtime | A runtime execution service operated by a provider for agents or customers | The provider's runtime isolation, identity, enforcement, operations and evidence within the declared service boundary. Does not automatically certify agent products or customer-configured agents executed by the service. |
| AG-S5 — Consumed Agent | A third-party agent or agent package accepted and deployed by a consumer | The consumer's verification, authorization, configuration and operation of the consumed agent, together with identified publisher-supplied evidence. Publisher certification, if any, remains a separate claim and does not transfer responsibility for consumer configuration or deployment. |
Each certification **SHALL** declare:

the assessed boundary, responsible organization(s), included components and explicit exclusions;

the applicable Agent Class(es) and deployment conditions;

the applicable AG profiles, determined by AG0 and the feature/deployment applicability rules of each profile (the scope table above does not override that matrix);

the Extended Profile applicability and status, determined by CAIC-AG-Extended §2 and §5;

the applicable GRC Evidence Profile (where required under §11).

Where scopes overlap, each party's assessed responsibilities **SHALL** be identified. Certification of a platform, managed runtime, agent product or publisher **SHALL NOT** automatically extend to another scope or to a separately controlled deployment.

A certification **SHALL NOT** claim a scope broader than what was assessed. Certification for AG-S1 does not extend to AG-S3; certification for one Agent Class does not extend to a higher class.

## 5. Evidence Deltas
> **Requirement level:** **MUST** · **Applies to:** all (if certification claimed)

In addition to A10/A25, agent certification **SHALL** require the following evidence deltas.

### 5.1 Governance & Lifecycle
Agent Registry snapshot;

Agent BOM;

Sponsor records;

Lifecycle automation evidence;

Staging quality scores;

Validated use case records;

Skills repository records;

Template library records;

Trusted artifact verification records;

Dormant agent records (**AG1 §12.1**);

Cryptographic proof of non-execution for decommissioned agents (**AG1 §12.3**);

Orphaned agent records (**AG1 §12.4**).

### 5.2 Authority & Capability
Capability Manifest (ACM);

Access Package records;

Conditional access evidence;

JIT evidence;

Policy decision trail evidence;

Declared-vs-enforced evidence;

Intent manifests (**AG3 §6.5**);

### 5.3 Identity & Delegation
Delegation Chain records;

Attestation records;

Credential mode declarations;

Subject-actor separation records;

IdP integration records;

Recursive attribution records (**AG3 §6.5**).

### 5.4 Orchestration
Orchestration Map;

Agent Map snapshot;

MAS failure records (**AG4 §11**, **AG7 §21**);

### 5.5 Memory & Prompts
Memory security evidence, including memory oversight-tampering detection and forensic deletion/tampering evidence (**AG5 §§10.1**, 11.1–11.2);

Prompt artifacts;

Bidirectional detection evidence;

Context layer separation evidence;

Semantic Contract records (**AG10 §13.1**);

Prompt change records (**AG10 §9**);

Semantic-intent deviation and remediation records (**AG10 §13.1**).

### 5.6 Runtime & Enforcement
Inline enforcement latency evidence;

Transport-neutral MCP authentication and credential-binding evidence (**AG6 §3.3**);

MCP invocation and session-binding evidence (**AG6 §6**);

Pre-side-effect runtime interception evidence (**AG6 §8.2**);

Runtime authorization records;

Dual-layer enforcement evidence;

Enforcement process separation evidence;

Multi-dimensional enforcement evidence;

Verified enforcement evidence;

Oversight tampering records (**AG6 §12.11**);

Control-plane integrity records (**AG6 §12.12**);

Watchdog independence evidence (**AG6 §12.13**);

Control degradation records (**AG7 §20.1**).

### 5.7 Observability & Evaluation

Red-team report;

OTel-compatible telemetry evidence;

Evaluation sovereignty evidence;

Business KPI records;

Call intent logs;

Divergence-point records;

Trust score records (if used);

Continuous Certification Record;

Cross-provider audit correlation records;

Hybrid trace evidence (**AG7 §14.5**);

Control degradation evidence (**AG7 §20.1**);

### 5.8 Incident & Distribution
Agent incident history;

Agent Package and Consumer Verification evidence (AG-S5);

Autonomous containment records;

Closed-loop remediation records;

Oversight tampering remediation records (**AG8 §15.2**);

Control degradation remediation records (**AG8 §15.3**).

### 5.9 Regulatory
GRC Evidence Profile (for regulated deployments).

### 5.10 Extended Profile (if claimed)
Extended Controls evidence per CAIC-AG-Extended §4.

Evidence deltas **SHALL** be:

attributable (A10);

integrity-protected (A25);

retained per **A10 §14**;

available for independent verification (A39).

## 6. AG Conformance Levels
> **Requirement level:** **MUST** · **Applies to:** all (if certification claimed)

| AG-Level | Assurance meaning |
| --- | --- |
| AG-Level 1 | Foundational assurance: documented scope, baseline identity/governance and evidence sufficient for the declared low-complexity scope. |
| AG-Level 2 | Controlled assurance: verified authority, runtime controls and evidence for the declared agent capabilities. |
| AG-Level 3 | Advanced assurance: deeper verification of persistent, delegated, integrated or multi-agent operation and its continuing controls. |
| AG-Level 4 | High assurance: enhanced independent verification, resilience and evidence depth for high-autonomy, Class D or otherwise high-assurance scopes. |

AG-Level is an assurance and conformity-maturity level; it is not an Agent Class and does not define a separate list of mandatory AG profiles. The applicable profiles and controls **SHALL** be determined from the AG0 applicability matrix, feature/deployment triggers and the applicable AG protocol. AG-Level **SHALL NOT** remove, replace or narrow any such requirement. The AG0 rule that applicable **SHOULD** requirements become mandatory at AG-Level 3+ remains in force.

The organization **SHALL** record and justify the AG-Level in the Applicability Record under **AG0 §11**. Where an assessment is performed, the assessor **SHALL** determine and record the **AG-Level achieved** based on the highest Agent Class, the assessed scope, deployment conditions, autonomy and consequence profile. A higher AG-Level may require additional assessment depth but **SHALL NOT** be used to infer that an otherwise inapplicable technical profile is mandatory.

Extended Profile applicability is determined independently by CAIC-AG-Extended §2 and §5, not by AG-Level. It **SHALL** be declared separately.

## 7. Assessment Requirements
> **Requirement level:** **MUST** · **Applies to:** all (if certification claimed)

Where certification is sought, the A39-governed certification assessment **SHALL** include the following agent-specific assessment inputs. For internal assurance, applicable technical/evidence checks may be used without creating a certification decision or certificate:

### 7.1 Document Review
architecture (A38);

Applicability Record (**A7 §16**);

Risk Classification Record (A7);

Autonomy Map (A2);

Policy Set (A3/A28);

Approval Package (A12);

governance documentation (A38).

### 7.2 Technical Verification
CAIC-A4 validation results;

Agent Map consistency;

Orchestration Map consistency;

Contract Check results;

Bundle signature verification;

Cross-provider audit correlation;

Memory oversight-tampering detection and forensic evidence;

Transport-neutral MCP authentication and invocation/session binding;

Pre-side-effect runtime interception; watchdog independence; agent telemetry baseline and extended fields; agent-specific span contract; telemetry export and data protection.

The assessor **SHALL** independently verify a risk-based sample of applicable technical controls by re-performing the relevant check or directly observing its operation. The basis for sample selection **SHALL** be documented. Evidence or test results supplied solely by the assessed party **SHALL NOT** be sufficient to establish that a control operates effectively. This verification supplements, and does not replace, validation under CAIC-A4 §§9, 32 and 35.

### 7.3 Adversarial Assessment
**Requirement level:** **MUST** · **Applies to:** AG-C6+, CRITICAL

For AG-C6+ and CRITICAL deployments, the adversarial assessment **SHALL** be reviewed by an organizationally independent assessor. The assessor **SHALL** be independent of the team responsible for developing or operating the assessed agents and **SHALL** review the assessment scope, scenario coverage, methodology, findings, severity, disposition, and remediation evidence. The assessor **MAY** be an internal independent function or an external party.

The assessor requirement in this section applies to the adversarial assessment as a whole. The independent assessment of the continuous automated probing program under **CAIC-AG-Extended §4.10** is a distinct scope; the same assessor or function **MAY** cover both scopes where it satisfies both sets of requirements. This section does not require two separate assessors.

A4 adversarial assessment evidence;

**AG7 §8** red-teaming profile (agent-specific scenarios);

**AG10 §13.1** semantic-intent integrity evidence (**MUST** for AG-C6+, AG-C7);

multi-agent collusion detection and response evidence (**AG7 §21.3**).

### 7.4 Evidence Verification
A25 evidence integrity;

Continuous Certification Record (§12);

evidence deltas per §5.

### 7.5 Governance Review
AISO accountability (A11);

Sponsor accountability (**AG1 §7**);

approval validity (A12);

exception records;

incident history (A35, AG8).

### 7.6 Assurance-Specific Assessment
When Extended Profile is claimed, Extended Profile assessment per CAIC-AG-Extended §4 **SHALL** be included.

## 8. Material Change
> **Requirement level:** **MUST** · **Applies to:** all (lifecycle review); certification reassessment applies when certification is sought or held

AG1 §13 establishes the lifecycle-review obligation for all agents when a change materially affects the agent's approved identity, capabilities, authority, risk, control effectiveness, intended use or deployment scope. This section defines additional agent-specific triggers for certification reassessment. Where certification is sought or held, certification reassessment **SHALL** be required on:

### 8.1 Architecture and Autonomy
Agent Class change;

Orchestration Map change;

Agent Map change;

Capability Manifest change;

Access Package change;

delegation model change;

addition of a new agent to a multi-agent system;

memory profile change;

Semantic Contract change (**AG10 §13.1**).

### 8.2 Security and Control
significant incident;

lifecycle automation rule change;

conditional access policy change;

tenant-wide MCP allowlist change;

inline enforcement configuration change;

evaluation sovereignty profile change;

oversight tampering incident (**AG8 §9**);

control degradation incident (**AG7 §20.1**);

### 8.3 Deployment
runtime placement change (sovereign deployments);

cross-cloud propagation change;

extended profile applicability change.

A material change **SHALL** initiate a lifecycle review under **AG1 §13**, whether or not certification is sought. Where certification is sought or held, the scope of certification reassessment **MAY** be limited to affected gates if permitted by the applicable lifecycle/profile, but the certification **SHALL NOT** continue under the old state for a materially changed system.

## 9. Regulatory Mapping
> **Requirement level:** **MUST** (if regulatory claim is made) · **Applies to:** all

Regulatory mapping **SHALL** reference A37, preserve version binding and not create false equivalence.

Regulatory mapping through A37 **SHALL** cover:

AI-specific regulation (e.g., EU AI Act-style);

data protection (e.g., GDPR-style);

sector-specific (financial services, healthcare, critical infrastructure);

cybersecurity (e.g., DORA, NIS2);

AI assurance frameworks.

Regulatory mapping **SHALL** be part of the GRC Evidence Profile (§11) where that profile is required. A CAIC mapping, assessment or private certification is an evidence input only; it **SHALL NOT** be represented as replacing a statutory conformity assessment, notified-body assessment, regulator authorization or other legally prescribed route. Under the EU AI Act, the applicable conformity-assessment route is determined by the Act and the relevant system/category; CAIC certification does not itself confer notified-body status or regulatory approval.

## 10. Cross-Cloud Certification Scope
> **Requirement level:** **MUST** · **Applies to:** multi-cloud AG-C4+

For multi-cloud agents:

scope **SHALL** explicitly indicate all deployment environments;

Agent Registry and Agent Map **SHALL** cover all environments;

evidence **SHALL** include cross-cloud sync records;

certification **SHALL** consider cross-cloud kill propagation (**AG8 §8**).

Certification for one cloud **SHALL NOT** automatically extend to another.

## 11. GRC Evidence Profile
### 11.1 Purpose
> **Requirement level:** **MUST** · **Applies to:** regulated

For regulated deployments AG9 **SHALL** support a GRC Evidence Profile bound to a specific regulatory regime: a set of mandatory evidence and control requirements.

### 11.2 Supported Regulatory Regimes
> **Requirement level:** **MUST** · **Applies to:** regulated

The GRC Evidence Profile **MAY** cover:

financial-services model risk (e.g., SR 11-7-style);

healthcare (e.g., HIPAA-style);

AI-specific regulation (e.g., EU AI Act-style);

sector-specific (energy, transport, critical infrastructure);

sovereign/jurisdictional requirements;

organizational governance frameworks.

Specific regulatory regimes **SHALL** be specified in the Applicability Record (**A7 §16**) and A37 mapping.

### 11.3 Profile Content
> **Requirement level:** **MUST** · **Applies to:** regulated

Each GRC Evidence Profile **SHALL** define:

profile_id, version, regulatory_regime;

mandatory control requirements;

mandatory evidence deltas (§5);

mandatory approval records;

mandatory audit records (A10);

mandatory human oversight records (A34);

mandatory sovereignty evidence (where applicable);

retention requirements;

reporting requirements.

### 11.4 Profile Binding
> **Requirement level:** **MUST** · **Applies to:** regulated

Certification **SHALL** explicitly indicate which GRC Evidence Profile applies. Claims **SHALL NOT** extend beyond the profile scope.

A claim of "GRC-compliant" without a declared GRC Evidence Profile is PROHIBITED.

### 11.5 Profile vs A37
> **Requirement level:** **MUST** · **Applies to:** regulated

The GRC Evidence Profile **SHALL** reference the A37 regulatory mapping but not replace it. A37 defines the mapping; the GRC Evidence Profile defines which evidence and control requirements are mandatory for certification in that regime.

### 11.6 Profile Change
> **Requirement level:** **MUST** · **Applies to:** regulated

A change to the GRC Evidence Profile (new regime, new version) **SHALL** trigger reassessment per §8.

### 11.7 Pre-Built Regulatory Content Library
> **Requirement level:** **MAY** · **Applies to:** regulated

The GRC Evidence Profile **MAY** reference a pre-built regulatory content library (versioned, updated on regulation change). Use of the library **SHALL NOT** replace A37 mapping.

### 11.8 AI-CSPM Integration
> **Requirement level:** **MUST** · **Applies to:** regulated

For regulated deployments the GRC Profile **SHALL** include continuous posture assessment (AI-CSPM-equivalent):

continuous evaluation of agent configuration against baseline;

real-time detection of drift and over-permission;

mapping to compliance frameworks.

## 12. Continuous Certification Record
> **Requirement level:** **MUST** · **Applies to:** AG-C4+ (full record); AG-C3+ (specified evidence elements)

For AG-C4+, a Continuous Certification Record **SHALL** be maintained as a persistent artifact containing:

certification status;

named risks;

scheduled assurance activities;

results of recent assurance activities;

next reassessment date;

oversight tampering and control degradation history (**AG7 §20.1**, **AG8 §9**);

cross-cloud propagation status (for multi-cloud deployments).

The record **SHALL** be audit-ready and available to the relevant oversight parties and regulators where legally required or otherwise authorized. AG-C3+ **SHALL** retain the required oversight-tampering history in an attributable, integrity-protected assurance/evidence record; this does not require the full AG-C4+ Continuous Certification Record. The full record **SHALL** be updated on:

each evaluation cycle (**AG7 §13**);

each material change (§8);

each incident (**AG8 §9**);

each reassessment (§8).

## 13. Extended Profile
> **Requirement level:** **MUST** · **Applies to:** AG-C6 (partial), AG-C7 (full), CRITICAL (full), and Regulated High-Assurance deployments (full), in accordance with CAIC-AG-Extended §2 and §5

Extended Profile applicability is determined by CAIC-AG-Extended, not by AG-Level or by whether an organization chooses to make a public claim. Required Extended Controls **SHALL** be implemented and assessed even where no public Extended Profile claim is made. Any conformance claim **SHALL** be declared separately from baseline AG conformance.

For scopes where Extended Profile is applicable:

all Extended Controls per CAIC-AG-Extended §4 are mandatory;

assessment includes Extended Profile assessment per CAIC-AG-Extended §4;

failure of any Extended Control = non-conformant to Extended Profile;

baseline AG conformance **MAY** still be claimed if baseline **MUST** are satisfied.

For AG-C6, applicable Extended Controls are partial as specified in CAIC-AG-Extended §5, unless the deployment is independently classified CRITICAL or designated Regulated High-Assurance. For AG-C7, CRITICAL and Regulated High-Assurance deployments, the Extended Profile is full. Requiring a GRC Evidence Profile under §11 does not, by itself, trigger Extended Profile coverage.

Partial Extended Profile conformance **SHALL NOT** be presented as full Extended Profile conformance.

## 14. Public Claims
> **Requirement level:** **MUST** · **Applies to:** all (where a public CAIC certification or conformity claim is made)

Public CAIC certification and conformity claims **SHALL** be limited to the declared and assessed scope; certification claims **SHALL** be limited to the certified scope. The following **SHALL NOT** be claimed:

"CAIC certified agent" without scope;

"CAIC certified" for the whole organization based on one agent;

"universally safe agent";

"certified across all environments" without cross-cloud scope;

"GRC-compliant" without a GRC Evidence Profile;

"Extended Profile conformant" without Extended assessment;

"no incidents" as a claim of compliance — absence of detected incidents is not evidence of absence of risk;

"certified" without a valid, non-expired certificate.

Public CAIC certification and conformity claims **SHALL** reference the applicable CAIC version, Agent Class, declared and assessed scope, and assessment basis. Certification claims **SHALL** additionally reference the certification scope and validity period. Certificate validity, surveillance cadence, renewal, suspension and withdrawal **SHALL** be stated and governed by the applicable A39 certification scheme and certificate terms; AG9 does not prescribe a validity period or surveillance interval.

A CAIC certification or GRC Evidence Profile **SHALL NOT** be described as statutory conformity assessment, notified-body approval, accreditation or regulator authorization unless that separate legal status has actually been granted by the competent authority. In particular, a CAIC certificate does not replace any conformity-assessment procedure required by the EU AI Act or other applicable law. Internal assurance using AG9 **SHALL NOT** be described as certification.

## 15. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | AG certification **SHALL** be within A39. | all |
| 2 | Certification **SHALL** be scope-bound. | all |
| 3 | Certification evidence deltas **SHALL** be provided when certification is sought. | all (if certification is sought) |
| 4 | Class D **SHALL** require all AG profiles + AG-Extended full. | AG-C7 |
| 5 | A material change **SHALL** trigger lifecycle review under AG1 §13; where certification is sought or held, it **SHALL** additionally trigger the applicable certification reassessment under this section and A39. | all (lifecycle review); certification reassessment if certification is sought or held |
| 6 | A public CAIC certification or conformity claim **SHALL NOT** exceed its declared and assessed scope; a certification claim **SHALL** remain within the certified scope. | all (where such a claim is made) |
| 7 | AG certification **SHALL NOT** replace Core certification. | all |
| 8 | Cross-cloud **SHALL** be explicit in scope. | multi-cloud AG-C4+ |
| 9 | Regulatory mapping **SHALL** reference A37. | regulated |
| 10 | Agent Map **SHALL** be part of evidence. | AG-C3+ |
| 11 | GRC Evidence Profile **SHALL** be explicit for regulated deployments. | regulated |
| 12 | "GRC-compliant" claim without profile is PROHIBITED. | regulated |
| 13 | OTel telemetry evidence **SHALL** be included. | AG-C3+ |
| 14 | Inline enforcement latency evidence **SHALL** be included. | AG-C3+ |
| 15 | Continuous Certification Record **SHALL** be maintained. | AG-C4+ |
| 16 | Extended Profile **SHALL** be declared separately. | if claimed |
| 17 | Partial Extended Profile **SHALL NOT** be presented as full. | AG-C6 |
| 18 | Evidence **SHALL** be attributable and integrity-protected. | all |
| 19 | For AG-C3+, oversight-tampering history **SHALL** be retained in an attributable, integrity-protected assurance/evidence record; for AG-C4+, it **SHALL** be included in the Continuous Certification Record. | AG-C3+ |
| 20 | Cross-cloud propagation status **SHALL** be part of the Continuous Certification Record. | multi-cloud AG-C4+ |
| 21 | Certification **SHALL NOT** be claimed without evidence deltas. | all |
| 22 | Adversarial assessment under §7.3 **SHALL** be reviewed by an organizationally independent assessor, as defined in §7.3. | AG-C6+, CRITICAL |
## 16. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| AG certification without Core certification | PROHIBITED | all |
| Scope inflation | PROHIBITED | all |
| Class D certified without AG1–AG11 + AG-Extended | PROHIBITED | AG-C7 |
| Certification without evidence deltas | PROHIBITED | all |
| Reusing a certificate for a materially changed agent | PROHIBITED | all |
| Cross-cloud claims without cross-cloud scope | PROHIBITED | multi-cloud AG-C4+ |
| Regulatory claim without A37 mapping | PROHIBITED | regulated |
| "GRC-ready" without GRC Evidence Profile | PROHIBITED | regulated |
| Regulated deployment without GRC profile | PROHIBITED | regulated |
| OTel telemetry missing | PROHIBITED | AG-C3+ |
| Inline latency evidence missing | PROHIBITED | AG-C3+ |
| Required AG-C3+ oversight-tampering evidence missing; or full Continuous Certification Record missing for AG-C4+ | PROHIBITED | AG-C3+ (evidence elements); AG-C4+ (full record) |
| Extended Profile claim without Extended assessment | PROHIBITED | if claimed |
| Partial Extended presented as full | PROHIBITED | AG-C6 |
| "No incidents" as compliance claim | PROHIBITED | all |
| Certification claimed without validity period | PROHIBITED | all |
| Oversight tampering history concealed | PROHIBITED | AG-C3+ |
## 17. Requirement Level Summary (AG9)
| Section | Level | Applies To |
| --- | --- | --- |
| §4 Certification scopes | **MUST** | if certification claimed |
| §5 Evidence deltas | **MUST** | if certification claimed |
| §6 Conformance levels | **MUST** | if certification claimed |
| §7 Assessment requirements | **MUST** | if certification claimed |
| §7.3 Adversarial assessment with organizationally independent assessor | **MUST** | AG-C6+, CRITICAL |
| §8 Material change | **MUST** | all (lifecycle review); certification reassessment if certification is sought or held |
| §9 Regulatory mapping | **MUST** | if regulatory claim |
| §10 Cross-cloud scope | **MUST** | multi-cloud AG-C4+ |
| §11 GRC Evidence Profile | **MUST** | regulated |
| §11.7 Pre-built regulatory library | **MAY** | regulated |
| §11.8 AI-CSPM integration | **MUST** | regulated |
| §12 Continuous Certification Record | **MUST** | AG-C4+ (full record); AG-C3+ (specified evidence elements) |
| §13 Extended Profile | **MUST** | AG-C6+ (partial at AG-C6); AG-C7, CRITICAL and Regulated High-Assurance (full), per CAIC-AG-Extended §2 and §5; independent of public claim |
| §14 Public claims | **MUST** | all (where a public CAIC certification or conformity claim is made) |
## 18. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** all (agent assurance); certification-specific provisions apply when certification is sought

Agent assurance and evidence requirements apply according to AG0 and the applicable AG protocols; formal certification, where sought, is performed only within A39. Any certification is scope-bound and requires Core conformance, all applicable AG profiles and agent-specific evidence. AG-Level does not replace the AG0 applicability matrix. A Continuous Certification Record is required in full at AG-C4+, while the specified oversight-tampering evidence is retained from AG-C3+. Extended Profile applicability follows CAIC-AG-Extended §2 and §5 and is not optional where required. No CAIC assessment or certification replaces statutory conformity assessment, notified-body review or regulator authorization. Claims **SHALL NOT** exceed the assessed scope.
