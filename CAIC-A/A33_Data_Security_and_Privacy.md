# CAIC-A33 — Data Security & Privacy

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
This protocol defines the normative requirements for protection, governance, controlled processing, and lifecycle management of data processed by AI systems within the scope of this standard.

CAIC-A33 establishes controls for:

- data classification

- personally identifiable information (PII);

- sensitive and regulated data

- data minimization

- purpose limitation

- data access

- data processing

- data retention

- data deletion

- data transfer

- data residency

- privacy protection

- AI-specific data risks;

- data governance and accountability.

## 2. Scope
CAIC-A33 applies to data processed, generated, retrieved, transformed, stored, transmitted, cached, logged, or otherwise handled by:

- AI models;

- AI agents;

- AI workloads;

- inference systems

- tools

- MCP services;

- RAG systems;

- vector stores

- databases

- execution environments

- observability systems

- audit systems

- external AI services;

- human operators

- supporting infrastructure.

CAIC-A33 applies to cloud, hybrid, on-premise, private, edge, local, air-gapped, and sovereign deployments.

## 3. Architectural Role
CAIC-A33 is the CAIC authority for data security and privacy requirements.

CAIC-A33 does not replace:

- CAIC-A19 — RAG Security Architecture;

- CAIC-A29 — Multi-Tenant Security;

- CAIC-A30 — Secrets & Key Management;

- CAIC-A31 — Supply Chain Security;

- CAIC-A32 — Model Registry Security;

- CAIC-A40 — Execution Environment Isolation;

- CAIC-A41 — Network & External Communication Control.

Those protocols enforce their respective security boundaries.

CAIC-A33 defines what data may be processed, under which conditions, for what purpose, and with what protection requirements.

Cross-reference. Where this protocol states a constraint that is structurally identical to a principle owned by another CAIC protocol, this protocol references the canonical owner and states only the data-specific delta.

Canonical ownership note. This protocol is the canonical owner of the ten sovereignty domains (§34.1), the Data Classification scale (§7), and the CAIC-A7 Risk Class mapping for that scale (§7.1). Other protocols SHALL reference these canonical definitions and SHALL NOT independently restate them.

## 4. Fundamental Principles
CAIC implementations SHALL apply the following principles:

- Data SHALL be classified before controlled processing where classification is applicable.

- Access SHALL be authorized.

- Data processing SHALL have an approved purpose.

- Data collection SHALL be limited to what is necessary.

- Sensitive data SHALL receive stronger protection.

- PII SHALL NOT be exposed unnecessarily.

- Data processing SHALL remain attributable.

- Data transfers SHALL be controlled.

- Retention SHALL be defined.

- Deletion requirements SHALL be enforceable.

- Unknown data classification SHALL NOT be treated as unrestricted.

- AI-generated data SHALL remain subject to data governance.

- Data policy SHALL NOT be replaced by model behavior.

- Privacy requirements SHALL remain effective during degraded operation.

## 5. Data Asset Definition
A Data Asset is any information that may be processed by a CAIC-controlled system.

Data Assets include:

- user input

- AI output;

- documents

- databases

- files

- messages

- metadata

- telemetry

- audit records

- embeddings

- vector records

- prompts

- system configuration data

- business data

- personal data

- derived data

- temporary data

- cached data

- backups.

## 6. Data Ownership
Every material Data Asset SHALL have an identified owner, controller, or responsible authority appropriate to the deployment and applicable legal framework.

Ownership SHALL define:

- permitted use

- access authority

- retention

- classification

- transfer restrictions

- deletion requirements

- responsible authority.

## 7. Data Classification
Every CAIC implementation SHALL support a documented data-classification mechanism.

At minimum, the implementation SHALL support and distinguish all six canonical CAIC data-classification levels:

- PUBLIC

- INTERNAL

- CONFIDENTIAL

- SENSITIVE

- RESTRICTED

- REGULATED

Organizations MAY define additional classifications, provided that the six canonical levels remain supported and their protection semantics are preserved.

### 7.1 Classification ↔ CAIC-A7 Risk Class Mapping
The six-level classification scale defined in this section SHALL map to the CAIC-A7 §8 Risk Classification factor (Data Classification) as follows:

| A33 Classification | CAIC-A7 §8 Risk Factor |
| --- | --- |
| PUBLIC | LOW |
| INTERNAL | MEDIUM |
| CONFIDENTIAL | HIGH |
| SENSITIVE | HIGH (upper bound within HIGH tier; additional controls per §12) |
| RESTRICTED | CRITICAL |
| REGULATED | CRITICAL (plus mandatory regulatory-specific controls beyond CAIC-A7 baseline) |

The two A33-only levels (SENSITIVE, REGULATED) do not introduce new Risk Classes into CAIC-A7; they constrain handling within the existing HIGH and CRITICAL tiers respectively. This mapping is defined in §7.1.

## 8. Classification Attributes
Classification MAY be based on:

- confidentiality

- privacy sensitivity

- regulatory status

- business impact

- security impact

- safety impact

- sovereignty requirements

- contractual restrictions

- intellectual-property sensitivity.

The highest applicable protection requirement SHALL prevail.

## 9. Unknown Classification
Data whose classification cannot be established SHALL be treated according to a predefined restrictive policy.

UNKNOWN data classification SHALL NOT automatically result in PUBLIC or unrestricted treatment.

For HIGH and CRITICAL systems, unknown classification SHALL default to the more restrictive applicable handling state.

## 10. Data Classification Propagation
When data is transformed, combined, aggregated, enriched, or derived, applicable classification requirements SHALL propagate to the resulting data.

A transformation SHALL NOT reduce classification solely because the representation has changed.

## 11. Personally Identifiable Information
PII SHALL be identified and protected according to applicable law, regulation, contractual requirements, and organizational policy.

PII MAY include:

- names

- contact information

- identifiers

- account information

- location information

- identifiers associated with devices

- authentication-related information

- other information capable of identifying an individual.

The implementation SHALL support organization-defined PII categories.

## 12. Sensitive Personal Data
Where applicable, additional controls SHALL be applied to categories of personal data requiring heightened protection.

Such controls MAY include:

- stronger access restrictions

- additional approval

- encryption

- redaction

- masking

- restricted processing

- regional processing

- enhanced audit

- shorter retention.

## 13. PII Detection
CAIC implementations processing PII SHOULD provide automated or deterministic PII detection appropriate to the environment.

Detection MAY use:

- pattern recognition

- structured-field classification

- metadata

- deterministic classifiers

- validated machine-learning classifiers.

AI-based detection SHALL NOT be the sole control for HIGH or CRITICAL data where deterministic enforcement is required.

## 14. PII Input Protection
Where PII is detected in input, the applicable policy SHALL determine whether the data is:

- ALLOWED

- MASKED

- REDACTED

- TRANSFORMED

- ESCALATED

- BLOCKED.

PII SHALL NOT be transmitted to an external model or service unless such processing is explicitly authorized.

## 15. PII Output Protection
AI-generated output SHALL be evaluated for unauthorized disclosure of protected data.

Applicable controls MAY include:

- redaction

- masking

- blocking

- human review

- output transformation

- destination restriction.

A model's authorization to generate content SHALL NOT constitute authorization to disclose protected data.

## 16. Data Minimization
CAIC implementations SHALL minimize collection, processing, transmission, and retention of data to what is necessary for the approved purpose.

Unnecessary data SHALL NOT be supplied to:

- models

- agents

- tools

- MCP servers;

- RAG systems;

- external services.

## 17. Purpose Limitation
Data SHALL be processed only for an authorized purpose.

The purpose SHALL be attributable to:

- system

- workload

- user

- execution context

- policy

- applicable authorization.

A model SHALL NOT independently redefine the approved purpose.

## 18. Purpose Binding
For controlled processing, the approved purpose SHOULD be bound to the execution context.

A material change in purpose SHALL trigger policy re-evaluation.

Where the new purpose is not authorized, processing SHALL be denied or escalated.

Canonical principle. Purpose validity is a conditional right under the general Continuous Authorization principle defined in CAIC-A23 §27–28. This is the data-domain instance: a purpose that was valid at authorization lapses upon material change, and the change SHALL trigger re-evaluation. This mirrors the application of the same principle to credentials (CAIC-A30 §33.1) and to execution (CAIC-A23 §27–28).

## 19. Data Access Authorization
Access to protected data SHALL require valid authorization.

Authorization SHALL consider, where applicable:

- identity

- tenant

- role

- purpose

- data classification

- execution context

- autonomy level

- geographic boundary

- regulatory requirements

- policy constraints.

## 20. Least-Privilege Data Access
AI workloads SHALL receive only the minimum data access required for their approved function.

Broad database, filesystem, object-store, or document access SHALL NOT be granted merely because an AI workload technically supports such access.

## 21. Agent Data Access
Agents SHALL NOT receive unrestricted access to organizational data.

Agent access SHALL be:

- scoped

- attributable

- policy-controlled

- time-bounded where appropriate

- revocable

- auditable.

## 22. Data Access During Autonomous Execution
For autonomous workloads, data access SHALL remain subject to continuous authorization.

Increasing autonomy SHALL NOT automatically increase data access privileges.

## 23. Cross-Tenant Data Protection
Tenant data SHALL remain isolated according to CAIC-A29.

CAIC-A33 SHALL ensure that privacy and classification requirements remain attached to tenant data.

Cross-tenant processing SHALL require explicit authorization.

Cross-tenant retrieval SHALL NOT be permitted merely because technically accessible data exists.

## 24. Data in AI Context
Data supplied to model context SHALL be subject to applicable:

- classification

- authorization

- purpose

- tenant

- privacy

- sovereignty

- minimization requirements.

Context inclusion SHALL NOT be treated as automatically authorized.

## 25. RAG Data
RAG-related data SHALL additionally comply with CAIC-A19.

CAIC-A33 governs:

- data classification

- privacy

- purpose

- retention

- residency

- authorized use.

CAIC-A19 governs retrieval-specific security and provenance.

## 26. Embeddings
Embeddings SHALL be treated as potentially sensitive derived data.

Where embeddings may encode or permit inference about protected information, they SHALL inherit appropriate protection requirements.

Embeddings SHALL NOT be assumed to be non-sensitive merely because they are numerical representations.

## 27. Derived Data
Derived data SHALL remain subject to applicable source-data restrictions.

Derived data includes:

- summaries

- classifications

- embeddings

- extracted attributes

- inferred profiles

- generated metadata

- transformed records.

The transformation of protected data SHALL NOT automatically remove its protection requirements.

## 28. Inference Privacy
AI systems SHALL consider privacy risks arising from inference.

Where an AI system can derive sensitive information from otherwise non-sensitive inputs, applicable privacy policies SHALL govern such inference.

Unauthorized inference of protected attributes SHALL be prohibited where required by policy, law, regulation, or system purpose.

Detection requirement. Static policy prohibition alone is insufficient for HIGH and CRITICAL systems. A runtime capability SHALL detect unauthorized inference of protected attributes. Detection SHALL use the sensitive-information-disclosure monitoring responsibility defined in CAIC-A21 §20 and SHALL generate the distinct security event INFERENCE_PRIVACY_VIOLATION. The event SHALL be recorded and handled through the CAIC-A21 §41 Security Events mechanism and the applicable CAIC-A10 audit path. Absence of the runtime detection capability for HIGH/CRITICAL systems is a conformance gap.

## 29. Training Data
Where AI systems use organizational or user data for training, fine-tuning, evaluation, or adaptation, such use SHALL be explicitly governed.

The system SHALL identify:

- data source

- permitted purpose

- authorization basis

- retention

- processing location

- access controls

- applicable restrictions.

Data SHALL NOT be used for model training solely because it was available to the system.

Lifecycle integration. Data use for training, fine-tuning, evaluation, or adaptation SHALL remain governed by this section regardless of whether it changes a model. The CAIC-A32 §41 Model Version Change workflow SHALL also be triggered when training, fine-tuning, or adaptation produces a new or materially changed model version or model artifact. Evaluation alone, and data use that does not produce such a model or artifact change, SHALL NOT automatically be classified as a Model Version Change. Where the workflow is triggered, it includes the applicable lifecycle steps, behavioral reassessment, and approval. Data authorization under this section does not substitute for the Model Version Change workflow.

## 30. Model Improvement and Feedback Data
User interactions, feedback, prompts, outputs, and telemetry SHALL NOT automatically become training data.

Any reuse for:

- training

- fine-tuning

- evaluation

- profiling

- product improvement

SHALL be subject to applicable authorization, purpose limitation, and data-governance requirements under §29. Such reuse SHALL trigger the CAIC-A32 §41 Model Version Change workflow only where it produces a new or materially changed model version or model artifact. Profiling, product improvement, or evaluation alone SHALL NOT automatically constitute a Model Version Change.

## 31. External AI Services
Before protected data is transmitted to an external AI service, the implementation SHALL evaluate:

- authorization

- data classification

- purpose

- destination

- processing terms

- residency requirements

- retention

- security requirements

- applicable legal restrictions

- subprocessor implications.

Unauthorized external processing SHALL be blocked.

Two-stage ordering. Authorization and data-classification evaluation before external transfer (this section) SHALL be evaluated first; CAIC-A41 network/egress enforcement (destination validation, protocol control, egress allowlists) SHALL be evaluated second, applied only to transfers already authorized under this section. This mirrors the two-stage ordering established between CAIC-A17 and CAIC-A41 (per CAIC-A17 §27). A DENY from either stage SHALL be independently logged with its originating protocol identified (per CAIC-A10).

## 32. Data Transfer Control
Transfers of protected data SHALL be controlled according to policy.

Controls SHALL apply to:

- API requests;

- model calls

- MCP calls;

- network transfers

- file transfers

- synchronization

- replication

- backups

- telemetry

- administrative access.

## 33. Data Residency
Where residency requirements apply, the implementation SHALL maintain defined geographic processing and storage boundaries.

Residency requirements MAY apply to:

- primary data

- backups

- caches

- temporary data

- logs

- telemetry

- embeddings

- derived data

- recovery copies.

Data Residency constitutes domains 1–3 of the canonical sovereignty domains defined in §34.1. Detailed handling within this section is authoritative for those three domains; the ten-domain list in §34.1 is the umbrella structural reference.

## 34. Sovereign Data Boundary
For systems subject to sovereignty requirements, CAIC-A33 SHALL define applicable data handling boundaries.

### 34.1 Canonical Sovereignty Domains
CAIC-A33 establishes the following ten sovereignty domains as the single canonical list for all CAIC protocols:

- Data Residency — primary data location (detailed in §33);

- Derived and Temporary Data Residency — derived, cached, temporary, and intermediate data location (detailed in §33);

- Backup Residency — backup and recovery copy location (detailed in §33);

- Sovereign Egress — controlled network boundary crossing;

- Key Control — cryptographic key custody and authority (mechanics per CAIC-A30);

- Sovereign Monitoring — monitoring and observability within the boundary;

- Vendor Access — external vendor operational access;

- Subprocessor Transparency — visibility into subprocessors;

- Regional Operational Authority — administrative authority within the region;

- Sovereign Exit — controlled exit, data export, and termination authority.

This list is the single canonical source for sovereignty domains in CAIC. Other CAIC protocols (CAIC-A5 §12, CAIC-A6 §§22, 24, CAIC-A10 §17, CAIC-A14 §27, CAIC-A19 §39, CAIC-A22 §26, CAIC-A26 §50, CAIC-A29 §47, CAIC-A32 §47, CAIC-A36 §26, and any other protocol invoking sovereignty requirements) SHALL reference this section and SHALL NOT independently restate the list. Where a protocol applies these domains to a specific dimension (e.g., model deployment in CAIC-A32 §47, tenant boundary in CAIC-A29 §47), the protocol SHALL reference this section and state only the dimension-specific delta.



### 34.2 Operational Applications
The operational concerns typically subject to sovereign-boundary enforcement include, but are not limited to, the following — each is an application of one or more of the ten domains in §34.1:

- data location (§33; domain 1);

- processing location (domain 1)

- storage location (domain 1)

- backup location (domain 3)

- administrative access (domains 7, 9);

- external transfer (domain 4)

- operational jurisdiction (domain 9)

- deletion authority (domain 10).

### 34.3 Boundary Persistence
A sovereignty boundary SHALL remain effective during failover and recovery.

## 35. Data in Transit
Protected data SHALL be protected during transmission using security mechanisms appropriate to its classification and risk.

Unencrypted transmission of protected data SHALL be prohibited unless explicitly justified and authorized by applicable policy.

## 36. Data at Rest
Protected data SHALL be protected at rest using controls appropriate to classification and risk.

Encryption SHOULD be used for SENSITIVE, RESTRICTED, and REGULATED data where technically applicable.

Cryptographic key management SHALL be governed by CAIC-A30.

## 37. Data in Memory
Implementations SHOULD minimize the lifetime and exposure of protected data in memory.

Protected data SHALL NOT remain in memory longer than necessary for authorized processing.

Where secure memory or equivalent mechanisms are available and appropriate, they SHOULD be used.

## 38. Logging Protection
Sensitive and personal data SHALL NOT be unnecessarily written to logs.

Logging systems SHALL apply:

- minimization

- redaction

- masking

- access control

- retention

- classification.

Audit requirements remain governed by CAIC-A10 and CAIC-A25.

## 39. Observability Protection
Telemetry SHALL NOT become an uncontrolled secondary data repository.

CAIC-A20-controlled telemetry SHALL apply the same or stronger data protection requirements as the underlying data where applicable.

Sensitive values SHALL be minimized or redacted.

## 40. Prompt and Context Protection
Prompts and model contexts MAY contain sensitive information.

They SHALL therefore be governed according to their actual classification.

The fact that information is contained in a prompt SHALL NOT reduce its privacy or security requirements.

## 41. Cache Protection
Caches containing protected data SHALL inherit applicable data classification and retention requirements.

Cached data SHALL:

- have defined lifetime

- remain access-controlled

- remain tenant-scoped where applicable

- be deleted when retention expires

- not bypass authorization.

## 42. Temporary Data
Temporary files, intermediate results, staging objects, working datasets, and processing artifacts SHALL be subject to applicable data protection requirements.

Temporary status SHALL NOT exempt data from privacy controls.

## 43. Data Retention
Every material protected data category SHALL have a defined retention requirement where applicable.

Retention SHALL consider:

- legal requirements

- contractual requirements

- business requirements

- security requirements

- operational requirements

- privacy requirements.

Baseline retention by classification and risk. Where no stricter legal, contractual, or regulatory requirement exists, the following baseline retention SHALL apply:

| Classification × Risk Class | Baseline Retention |
| --- | --- |
| Below CONFIDENTIAL, any Risk Class | Per business/legal requirement (no CAIC baseline) |
| CONFIDENTIAL+ at LOW/MEDIUM Risk Class | 24 months default; 12 months for derived data |
| CONFIDENTIAL+ at HIGH/CRITICAL Risk Class | 6 months, with mandatory interim review before extension |
This is the CAIC-A33 baseline for retention of protected data. It is independent of the validity periods and retention requirements owned by other protocols. In particular, CAIC-A10 §14 independently governs minimum retention of Audit Evidence by Risk Class; CAIC-A7 risk-classification validity, CAIC-A12 approval validity, and CAIC-A15 Compliance Statement validity are not data-retention periods. Where protected data is included in Audit Evidence, CAIC-A10 §14 governs retention of the audit record, while CAIC-A33 data-protection, minimization, access, and privacy requirements continue to apply to the protected content. Audit records SHOULD use references, hashes, classifications, and minimized payloads where these are sufficient to establish the evidence.

## 44. Retention Enforcement
Retention policies SHALL be enforceable rather than purely declarative.

Expired data SHALL be:

- deleted

- anonymized

- irreversibly transformed

- or retained only where a documented and authorized requirement exists.

## 45. Deletion
Where deletion is required, the implementation SHALL provide a controlled deletion mechanism appropriate to the storage architecture.

Deletion SHALL cover applicable:

- primary data

- replicas

- caches

- temporary data

- derived data

- indexes

- embeddings

- recovery copies

- backups

subject to applicable retention and legal requirements.

## 46. Deletion Verification
Where required by policy or regulation, deletion SHALL produce verifiable evidence.

Deletion evidence SHOULD identify:

- data object

- deletion request

- execution time

- affected storage

- deletion result

- responsible authority.

## 47. Data Subject and User Rights
Where applicable, implementations SHALL support organizational processes for legally applicable data rights.

Such processes MAY include:

- access

- correction

- deletion

- restriction

- objection

- portability

- review.

The standard does not itself define jurisdiction-specific legal rights; CAIC-A33 provides the technical governance boundary required to implement applicable rights.

## 48. Privacy Requests and AI Systems
AI systems SHALL NOT independently determine that a privacy request is legally valid unless such authority is explicitly delegated.

Where legal or governance interpretation is required, the request SHALL be escalated to an authorized human or governance process.

## 49. Data Breach and Exposure
Unauthorized disclosure, loss, corruption, or uncontrolled access to protected data SHALL be treated as a security event.

Applicable events SHALL integrate with CAIC-A21 and CAIC-A35.

Where severity warrants, processing SHALL be restricted or suspended.

## 50. Data Integrity
Data integrity SHALL be preserved according to its classification and use.

Security-relevant data corruption SHALL be detectable where technically required.

CAIC-A25 SHALL provide cryptographic integrity mechanisms where evidence integrity is required.

## 51. Data Governance Events
Material data-security events SHALL be auditable.

Events MAY include:

```text
DATA_CLASSIFIED
DATA_RECLASSIFIED
PII_DETECTED
PII_MASKED
PII_REDACTED
DATA_ACCESS_GRANTED
DATA_ACCESS_DENIED
DATA_TRANSFER_BLOCKED
DATA_TRANSFER_ALLOWED
DATA_RESIDENCY_VIOLATION
DATA_RETENTION_EXPIRED
DATA_DELETED
DATA_DELETION_FAILED
UNAUTHORIZED_DATA_ACCESS
DATA_EXPOSURE_DETECTED
TRAINING_DATA_AUTHORIZED
TRAINING_DATA_BLOCKED
DATA_POLICY_VIOLATION
INFERENCE_PRIVACY_VIOLATION
```

## 52. Data Security States
A protected data flow MAY use the following states:

- UNKNOWN

- CLASSIFIED

- AUTHORIZED

- RESTRICTED

- BLOCKED

- QUARANTINED

- EXPIRED

- DELETED

UNKNOWN SHALL NOT be interpreted as AUTHORIZED.

## 53. Core Invariants
| # | Invariant |
| --- | --- |
| 1 | Unknown Data ≠ Authorized Data. |
| 2 | Data classification SHALL influence applicable protection. |
| 3 | Protected data SHALL NOT be processed outside its authorized purpose. |
| 4 | Data access SHALL require authorization. |
| 5 | AI capability SHALL NOT create data-access authority. |
| 6 | Model output SHALL NOT create disclosure authority. |
| 7 | PII SHALL NOT be exposed unnecessarily. |
| 8 | Derived data SHALL retain applicable protection requirements. |
| 9 | Embedding representation SHALL NOT automatically remove sensitivity. |
| 10 | Cross-tenant data SHALL remain isolated. |
| 11 | External data transfer SHALL be policy-controlled. |
| 12 | Residency requirements SHALL remain effective during failover. |
| 13 | Retention requirements SHALL be enforceable. |
| 14 | Deletion requirements SHALL be verifiable where required. |
| 15 | Telemetry and audit systems SHALL NOT become uncontrolled data-exfiltration channels. |
| 16 | Privacy controls SHALL NOT be bypassed by autonomous execution. |
| 17 | Fail-open behavior SHALL NOT be used when mandatory data-security enforcement is unavailable. |
| 18 | Recovery SHALL NOT restore unauthorized access to protected data. |
| 19 | Data-security decisions SHALL be attributable and auditable where required. |
| 20 | AI-generated content SHALL NOT independently modify data-governance authority. |
| 21 | The ten sovereignty domains defined in §34.1 SHALL be the sole canonical representation of sovereignty requirements in CAIC. |
| 22 | Purpose validity SHALL be continuously re-evaluated per §18 (CAIC-A23 §27–28 data-domain instance); nominal authorization SHALL NOT substitute for continuous authorization. |
| 23 | Where training, fine-tuning, or adaptation produces a new or materially changed model version or artifact, the CAIC-A32 §41 Model Version Change workflow SHALL be followed; data use alone SHALL NOT automatically constitute such a change. |
| 24 | Unauthorized inference SHALL be detectable for HIGH/CRITICAL systems per §28 (CAIC-A21 §20 detection responsibility and §41 event integration). |
| 25 | External transfer SHALL complete CAIC-A33 authorization before CAIC-A41 network enforcement is evaluated (§31). |
## 54. Prohibited Data Security Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| Treating all AI input as PUBLIC | PROHIBITED |
| Sending PII to external models without authorization | PROHIBITED |
| Using unrestricted database access for AI workloads | PROHIBITED |
| Treating embeddings as automatically non-sensitive | PROHIBITED |
| Treating logs as exempt from privacy controls | PROHIBITED |
| Treating telemetry as exempt from data governance | PROHIBITED |
| Using prompts to bypass data classification | PROHIBITED |
| Allowing agents to redefine data-access scope | PROHIBITED |
| Using AI-generated decisions as authorization for protected-data access | PROHIBITED |
| Retaining data indefinitely without an applicable basis | PROHIBITED |
| Declaring data deleted while recoverable copies remain without documented justification | PROHIBITED |
| Ignoring tenant boundaries | PROHIBITED |
| Ignoring residency during failover | PROHIBITED |
| Using unknown classification as unrestricted access | PROHIBITED |
| Using training-data reuse without authorization | PROHIBITED |
| Treating derived data as automatically unrestricted | PROHIBITED |
| Disabling privacy controls during degraded operation | PROHIBITED |
| Allowing external providers unrestricted access to protected data | PROHIBITED |
| Using data classification only as documentation without enforcement | PROHIBITED |
| Allowing a model to override data-governance policy | PROHIBITED |
| Parallel sovereignty-domain list outside §34.1 | PROHIBITED |
| Failure to apply CAIC-A32 §41 when training, fine-tuning, or adaptation produces a new or materially changed model version or artifact | PROHIBITED |
| Unauthorized inference on HIGH/CRITICAL systems without CAIC-A21 §41 detection capability | PROHIBITED |
| External transfer evaluated only by CAIC-A41 without prior CAIC-A33 authorization | PROHIBITED |
| Retention baseline below §43 risk-dependent scale without documented legal basis | PROHIBITED |
## 55. Validation Requirements
CAIC-A33 SHALL be validated through CAIC-A4.

Validation SHALL include, where applicable:

- PII detection;

- PII input protection;

- PII output protection;

- unknown classification handling

- data minimization

- purpose enforcement

- unauthorized data access

- cross-tenant data access

- external model transfer

- unauthorized data export

- data residency violation

- cache protection

- telemetry leakage

- audit-log leakage

- retention enforcement

- deletion

- deletion verification

- training-data authorization

- derived-data classification

- embedding protection

- agent data-access restriction

- fail-secure behavior

- degraded-mode privacy protection

- recovery boundary preservation

- data-access attribution

- classification ↔ Risk Class mapping (§7.1) correctly applied for SENSITIVE and REGULATED levels;

- ten sovereignty domains (§34.1) correctly enumerated in cross-protocol references (no parallel variant);

- purpose change → CAIC-A23 §27–28 re-evaluation triggered (§18);

- training/fine-tuning/adaptation that materially changes a model version or artifact → CAIC-A32 §41 workflow executed (§29); evaluation-only use does not automatically trigger that workflow;

- unauthorized inference on HIGH/CRITICAL → detection under CAIC-A21 §20 and INFERENCE_PRIVACY_VIOLATION event handling under §41 (§28);

- external transfer → CAIC-A33 authorization first, CAIC-A41 second (§31);

- CAIC-A33 protected-data retention baseline per §43 correctly applied by classification × risk class, separately from CAIC-A10 §14 Audit Evidence retention.

Critical data-security controls SHALL NOT fail silently.

## 56. Minimum Conformance
A CAIC implementation claiming conformance with CAIC-A33 SHALL provide, as applicable:

- data classification (per §7, mapped to CAIC-A7 per §7.1);

- PII handling;

- data-access authorization

- data minimization

- purpose limitation and continuous re-evaluation (§18);

- protected-data handling

- external-transfer control (with two-stage ordering per §31);

- protected-data retention policy (with the independent §43 baseline; Audit Evidence retention remains separately governed by CAIC-A10 §14);

- deletion mechanisms

- auditability

- privacy protection

- tenant-aware data handling

- residency controls where applicable

- ten-domain sovereignty handling per §34.1;

- inference-privacy detection per §28 (CAIC-A21 §20 detection responsibility and §41 event integration);

- training-data authorization and governance per §29, with CAIC-A32 §41 lifecycle integration where a material model version or artifact change occurs;

- integration with CAIC-A16;

- integration with CAIC-A19 where RAG is used;

- integration with CAIC-A29 where multi-tenancy exists;

- integration with CAIC-A30 for cryptographic key management;

- integration with CAIC-A41 for external transfer enforcement;

- validation through CAIC-A4;

- evidence through CAIC-A10/CAIC-A25.

Failure of a mandatory control SHALL result in NON_COMPLIANT unless an explicitly applicable CAIC exception mechanism permits otherwise.
