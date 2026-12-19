# CAIC-A31 — Supply Chain Security

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines mandatory security requirements for the AI software, model, data, artifact, dependency, build, and deployment supply chain.

CAIC-A31 establishes controls preventing compromised, unauthorized, modified, counterfeit, malicious, or otherwise untrusted components from entering or remaining within a CAIC-controlled AI system.

The fundamental principle is:

No unverified supply-chain component SHALL become a trusted execution component.

### 1.1 Normative Terms

The following terms are used in this protocol with the meanings established in the referenced sections. This section provides references for interpretation and navigation; it does not create independent definitions or supersede canonical definitions established by other CAIC protocols.

| Term | Canonical Reference |
| --- | --- |
| Secret | CAIC-A30 §5 |
| Trust State | §5 |
| Assessment Outcome | §5.3.3 |
| Component Identity | §6 |
| SBOM | §8 |
| PESB | §48 |

## 2. Scope

CAIC-A31 applies to all components that materially contribute to AI system operation.

This includes, where applicable:

- source code;

- software dependencies;

- libraries;

- packages;

- containers;

- operating-system components;

- runtime components;

- AI models;

- model weights;

- tokenizers;

- model adapters;

- agent packages;

- MCP servers;

- tools;

- plugins;

- RAG components;

- embeddings;

- datasets;

- configuration artifacts;

- infrastructure-as-code;

- CI/CD components;

- build tools;

- security tools;

- deployment artifacts;

- external AI services;

- third-party services;

- transitive dependencies.

## 3. Architectural Role

CAIC-A31 establishes the supply-chain trust boundary.

CAIC-A31 governs:

- component provenance;

- dependency integrity;

- artifact integrity;

- build integrity;

- model supply chain;

- SBOM;

- artifact verification;

- CI/CD security;

- third-party components;

- supply-chain risk;

- compromise detection.

CAIC-A31 does not replace:

- CAIC-A8 — AI-BOM;

- CAIC-A25 — Evidence & Cryptographic Integrity;

- CAIC-A27 — Agent Identity & Attestation;

- CAIC-A30 — Secrets & Key Management;

- CAIC-A32 — Model Registry Security;

- CAIC-A35 — Incident Response.

Cross-reference. Where this protocol states a constraint that is structurally identical to a principle owned by another CAIC protocol, this protocol references the canonical owner and states only the supply-chain-specific delta.

## 4. Fundamental Principles

The following principles SHALL apply:

Component Identity Required — Every material component must be identifiable.

Provenance Matters — Origin of components must be traceable.

Integrity Verification — Artifact integrity must be verifiable.

Dependency Control — Dependencies must be explicitly controlled.

Transitive Dependencies — Transitive dependencies must be considered.

Build Integrity — Build environments must be controlled.

SBOM Required — Software composition must be inventoried.

No Trust by Proximity — Proximity to trusted components does not grant trust.

Third-Party Verification — Third-party components require independent verification.

Continuous Monitoring — Supply-chain drift must be detectable.

Compromise Response — Supply-chain compromise must be containable.

Fail-Secure — Unverified components must not execute.

## 5. Supply Chain Trust State Model

Every material component SHALL have a defined Trust State before being used in a controlled execution path.

### 5.1 Canonical Trust States

The following Trust State model is canonical for CAIC supply-chain trust and SHALL be used by all CAIC protocols that reference supply-chain trust state:

| State | Meaning | Reversible |
| --- | --- | --- |
| UNKNOWN | No trust information exists | YES |
| PENDING_VERIFICATION | Verification in progress; not yet resolved | YES |
| VERIFIED | Integrity verification completed successfully; approval pending where required | YES |
| TRUSTED | Integrity verified AND applicable approval established; authorized for controlled use | YES (subject to lifecycle events) |
| EXPIRED | Verification freshness period elapsed (§44); requires re-verification | CONDITIONAL |
| REVOKED | Administrative/lifecycle withdrawal of trust; re-verifiable | YES |
| COMPROMISED | Confirmed malicious tampering or confirmed compromise | NO (terminal for the artifact identity) |

Alias note. UNVERIFIED (used in prior versions of this protocol and referenced by some CAIC protocols) SHALL be treated as equivalent to PENDING_VERIFICATION. Implementations SHALL NOT maintain both labels as separate states.

### 5.2 State Transition Model

```text
         ┌──────────┐
         │ UNKNOWN  │
         └────┬─────┘
              │ register
              ▼
    ┌──────────────────────┐
    │ PENDING_VERIFICATION │  (alias: UNVERIFIED)
    └───┬──────────────┬───┘
        │ verify ok    │ verify fail / source withdrawn
        ▼              ▼
    ┌──────────┐   ┌─────────┐
    │ VERIFIED │──►│ REVOKED │
    └───┬──────┘   └──┬──────┘
        │ approve     │ resubmit
        ▼             │
    ┌──────────┐      │
    │ TRUSTED  │◄─────┘
    └───┬──┬───┘
        │  │
   expire  compromise / build-env compromise (§19) / supply-chain compromise (§47)
        │  │
        ▼  ▼
  ┌─────────┐  ┌─────────────┐
  │ EXPIRED │  │ COMPROMISED │  ← terminal for identity (§5.4)
  └────┬────┘  └─────────────┘
       │ reverify
       ▼
  PENDING_VERIFICATION

  TRUSTED ── administrative / lifecycle withdrawal ──► REVOKED
  (any state) ── compromise confirmed ──► COMPROMISED  (overrides normal transition)
```

### 5.3 Transition Criteria and Authority

| Transition | Required criteria |
| --- | --- |
| UNKNOWN → PENDING_VERIFICATION | Component registered for verification |
| PENDING_VERIFICATION → VERIFIED | Integrity verification passes per §12–§16; artifact digest established (§26–§27) |
| PENDING_VERIFICATION → REVOKED | Verification fails or source withdrawn |
| VERIFIED → TRUSTED | Applicable approval established per CAIC-A12 where required; provenance established (§29) |
| VERIFIED → REVOKED | Verification basis withdrawn |
| TRUSTED → REVOKED | Administrative or lifecycle withdrawal |
| TRUSTED → EXPIRED | Verification freshness period elapsed (§44) |
| REVOKED → PENDING_VERIFICATION | Re-submission for verification |
| EXPIRED → PENDING_VERIFICATION | Re-verification initiated |
| (any state) → COMPROMISED | Confirmed malicious tampering, confirmed build-environment compromise (§19), OR confirmed supply-chain compromise (§47). This transition takes precedence over any normal transition and is irreversible for the artifact identity (§5.4). |
| COMPROMISED → (any) | PROHIBITED for the same artifact identity. A compromised artifact SHALL NOT return to TRUSTED or be reused under the same identity. Any replacement artifact SHALL receive a new unique identity and complete the full applicable verification and approval process before use. |


### 5.3.1 Authority and Confirmation

For assessment-based transitions to COMPROMISED based on confirmed
malicious tampering or confirmed supply-chain compromise, the
determination of the applicable compromise basis SHALL be made by
an authorized Authority.

Authority MAY be:
- an individual designated by the organization;
- an organizational function;
- a technical system to which the organization has explicitly
  delegated the authority to make the applicable determination
  in advance, in accordance with §5.3.2.

A technical system performing evidence collection, verification,
or analysis SHALL NOT thereby become an Authority. Technical
assessment SHALL be distinguished from the authoritative
determination, except where the authority to make that
determination has been explicitly delegated to the technical
system in accordance with §5.3.2.

For an Authority consisting of an individual or organizational
function, its authority SHALL be established through an applicable
organizational designation. The automated-authority delegation
requirements in §5.3.2 SHALL NOT apply to such an Authority.

### 5.3.2 Automated Authority Delegation

An automated Authority SHALL be used only where the organization
has documented the delegation of the applicable authority in
advance.

The delegation record SHALL:
1. identify the organization or organizational function granting
   the authority;
2. identify the technical system receiving the delegated authority;
3. identify the individual or organizational function authorizing
   the delegation;
4. record the date and time when the authority was granted and,
   where applicable, its validity period;
5. define the component classes and circumstances within which
   the system is authorized to make determinations;
6. define in advance the objective, verifiable criteria, evidence,
   and sufficiency thresholds under which the system may determine
   CONFIRMED;
7. define the limits and boundaries of the delegated authority.

The delegation SHALL be retrospectively verifiable. It SHALL be
possible to establish that the authority had been granted, applied
to the relevant component, and remained valid at the time of the
specific determination.

The technical capability to detect an integrity violation or
suspicious indicators, without documented delegation of the
applicable authority, SHALL NOT constitute a basis for an
automated CONFIRMED determination.

An automated Authority SHALL determine CONFIRMED only where the
predefined criteria are met and sufficient evidence establishes
the applicable compromise basis.

A hash mismatch or invalid signature, by itself, SHALL NOT
constitute sufficient evidence of malicious tampering and SHALL
NOT automatically result in COMPROMISED. Such conditions SHALL
result in PENDING_VERIFICATION and applicable precautionary
restrictions pending the assessment outcome.

### 5.3.3 Assessment Outcomes

The result of determining whether a confirmed compromise basis
has been established SHALL be expressed as one of the following
Assessment Outcomes:

- CONFIRMED — the Authority has established a confirmed
  compromise basis using sufficient evidence.
- NOT_CONFIRMED — the completed assessment has not established
  sufficient grounds to confirm the compromise.
- INCOMPLETE — the assessment has not been completed, or the
  Authority cannot make a substantiated determination, including
  because the designated Authority is unavailable or necessary
  evidence is insufficient.

Assessment Outcomes SHALL NOT be Trust States and SHALL NOT be
recorded as Trust State values. They express the assessment result
and determine the permissible Trust State consequences of that
assessment.

The term "confirmation status" in §47.1 SHALL mean the recorded
Assessment Outcome defined in this section. No separate
"confirmation status" value or category is introduced.

Where §47.1 requires recording confirmation status at a workflow
stage at which the assessment is not complete, the recorded value
SHALL be INCOMPLETE.

### 5.3.4 Trust State Consequences

The Assessment Outcomes defined in §5.3.3 apply to assessment-based
transitions to COMPROMISED whose basis is confirmed malicious
tampering or confirmed supply-chain compromise.

For an outcome of CONFIRMED, the affected artifact SHALL transition
to COMPROMISED in accordance with the criteria in the §5.3
transition table and §5.4.

For cases governed by §19 and §5.3.6, artifacts produced by a
compromised build environment SHALL transition to COMPROMISED
based on the CAIC-A40 determination that the build environment
is compromised. Such transitions SHALL NOT require a separate
CONFIRMED Assessment Outcome for each produced artifact.

For an outcome of NOT_CONFIRMED or INCOMPLETE, an artifact whose
assessment was initiated from PENDING_VERIFICATION SHALL remain
in PENDING_VERIFICATION.

Neither outcome, by itself, SHALL constitute a basis for
transition to VERIFIED or TRUSTED.

The unavailability of the designated Authority when an assessment
determination is required SHALL result in INCOMPLETE, and SHALL
NOT default to CONFIRMED or NOT_CONFIRMED. In such circumstances,
PENDING_VERIFICATION and applicable precautionary restrictions
SHALL remain in effect pending completion of the assessment and
satisfaction of the applicable re-verification requirements.

Precautionary measures, including usage restrictions, blocking,
or isolation, MAY be applied before CONFIRMED where required by
applicable CAIC-A31 provisions. Such measures, including
confirmation of containment, SHALL NOT by themselves constitute
confirmation of compromise.

Exit from PENDING_VERIFICATION SHALL require successful
completion of the applicable verification requirements and
transition criteria established in the §5.3 table, including
applicable verification-freshness requirements under §44.

REVOKED SHALL remain an independent Trust State applicable on
the basis of administrative or lifecycle withdrawal in accordance
with the §5.3 transition table. REVOKED is not an Assessment
Outcome and SHALL NOT require CONFIRMED as a prerequisite for
such withdrawal.

An outcome of NOT_CONFIRMED SHALL NOT prohibit an independent
administrative or lifecycle transition of the artifact to REVOKED
in accordance with the §5.3 transition table, where a separate
applicable basis for such withdrawal exists.

This section governs assessment-based transitions to COMPROMISED
and the consequences of Assessment Outcomes. It SHALL NOT modify
the criteria for other transitions defined in the §5.3 table.

### 5.3.5 Subsequent Human Attribution and Challenge

Where subsequent human attribution or review is performed after
an automated CONFIRMED determination, the result of that review
SHALL be recorded separately from the original determination
and its evidentiary basis.

Disagreement with an automated CONFIRMED determination SHALL NOT
reverse or cancel the transition of the corresponding artifact
to COMPROMISED. In accordance with §5.4, this Trust State is
irreversible for the same artifact identity.

The result of subsequent attribution SHALL be recorded as a
separate evidence record. It MAY inform the assessment of a
replacement artifact, related components, or other objects, but
SHALL NOT be used to restore the original artifact identity
from COMPROMISED.

This section addresses the additional process applicable to
automated determinations. A challenge to a human determination
SHALL follow the applicable organizational governance process,
subject to the irreversibility of COMPROMISED under §5.4.

### 5.3.6 Environment Trust State Boundary

For cases governed by §19, determination of the build
environment's Trust State SHALL remain within the authority
of CAIC-A40.

Where CAIC-A40 determines that a build environment is
compromised, CAIC-A31 SHALL determine the consequences of that
determination for artifacts produced by that environment in
accordance with §19 and the §5.3 transition table.

Such a transition SHALL NOT require a separate assessment of
each produced artifact through the Assessment Outcomes defined
in §5.3.3.

CAIC-A31 SHALL NOT duplicate or supersede the Environment Trust
State model defined by CAIC-A40. Determination of environment
compromise and determination of the Trust State of artifacts
produced by that environment are distinct architectural decisions.

### 5.3.7 Decision and Evidence Recording

Each Authority determination SHALL be documented with sufficient
information to permit subsequent verification of its authority
and evidentiary basis.

The record SHALL make it possible to establish:
1. the Assessment Outcome;
2. the identity of the Authority, whether an individual,
   organizational function, or technical system;
3. the basis of the Authority's authorization;
4. for an automated Authority, the applicable delegation and
   criteria in force;
5. the date and time of the determination;
6. the affected artifact and scope of the determination;
7. the evidence used and the rationale for the outcome.

The Assessment Outcome SHALL be recorded as an attribute of
the Authority's determination. The mechanism for storing the
Authority's determination SHALL be implementation-defined and
MAY use CAIC-A10 as an evidentiary record.

The applicable information SHALL be recorded through the
evidence and audit mechanisms of CAIC-A10.

An A10 record SHALL document the Authority's determination and
its basis. An A10 record is evidence of the Authority's
determination, but is not the determination itself and SHALL
NOT independently create a Trust State.

### 5.4 Reversibility Attribute

Each Trust State in §5.1 has an explicit reversibility attribute. The attribute describes whether an artifact can exit that state and under what conditions:

YES — the state can be exited through the transition criteria in §5.3, including re-verification or administrative/lifecycle re-authorization where applicable.

CONDITIONAL — the state can be exited only through the specific re-verification workflow in §44.

NO — the state is irreversible for the given artifact identity; recovery requires a replacement artifact with a new identity.

COMPROMISED is the only irreversible state for a given artifact identity within CAIC-A31.

### 5.5 Non-Trust States

UNKNOWN, PENDING_VERIFICATION, VERIFIED (without applicable approval where required), EXPIRED, REVOKED, and COMPROMISED SHALL NOT be treated as TRUSTED for any controlled execution path.

### 5.6 Canonical Status

This Trust State model (§5.1–§5.5) is the canonical Trust State model for CAIC supply-chain trust. Other CAIC protocols that reference supply-chain trust states (e.g., CAIC-A19 external source trust, CAIC-A27 agent artifact trust, CAIC-A17 MCP artifact trust) SHALL reference this model and SHALL NOT independently redefine the state names, transitions, or reversibility attributes. Any protocol-specific extension SHALL be expressed as a mapping to this model, not as a parallel enum.

## 6. Component Identification

Every material supply-chain component SHALL have a unique or sufficiently unambiguous identity.

Identity SHOULD include:

- component name;

- type;

- version;

- publisher/source;

- artifact identifier;

- digest where applicable;

- provenance;

- dependency relationships;

- verification status (per §5).

### 6.1 Canonical Identity Model

The identity model defined in §6 (Component Identification) and §7 (Component Inventory) is the canonical supply-chain component identity model for CAIC. It is referenced by:

- CAIC-A8 §9–10 (AI-BOM component identity);

- CAIC-A17 §8 (MCP Registry — as extension of AI-BOM base record);

- CAIC-A32 (Model Registry — as extension of AI-BOM base record).

This protocol confirms that canonical role explicitly. Where a component is tracked by both AI-BOM and a protocol-specific registry, the identity fields (component_id, version, digest, provenance) SHALL be sourced from this model and SHALL NOT be independently defined in the extension registry.

## 7. Component Inventory

Material supply-chain components SHALL be represented in an appropriate inventory.

The inventory SHALL support reconstruction of:

- what component was used;

- which version was used;

- where it originated;

- which dependencies it contained;

- which artifact was deployed;

which environment consumed it.

CAIC-A8 AI-BOM SHALL be used for the AI-system inventory layer. Where a protocol-specific registry (e.g., MCP Registry per CAIC-A17 §8, Model Registry per CAIC-A32) records the same component, that registry SHALL be implemented as an extension of the AI-BOM base record, not as an independent parallel database.

## 8. SBOM Requirement

Applicable software components SHALL have an SBOM or semantically equivalent machine-readable software composition inventory.

The SBOM SHOULD identify:

- direct dependencies;

- transitive dependencies;

- versions;

- package identifiers;

- licenses where relevant;

- component relationships;

- artifact identifiers;

integrity information where available.

SBOM generation SHALL be integrated into the applicable lifecycle.

## 9. AI-BOM Relationship

CAIC-A8 AI-BOM and CAIC-A31 supply-chain inventory serve different purposes.

CAIC-A8 answers: "What AI components exist in the system?"

CAIC-A31 answers: "Can the origin, integrity, and supply-chain trust of those components be established?"

AI-BOM presence does not confer trust. AI-BOM absence of a material component is a §7 violation. The Trust State (§5) is the authoritative indicator of a component's supply-chain trust.

## 10. Model Supply Chain

The model supply chain SHALL include, where applicable:

```text
Model Source
   ↓
Model Artifact
   ↓
Model Weights
   ↓
Tokenizer / Adapter
   ↓
Conversion / Quantization
   ↓
Packaging
   ↓
Registry
   ↓
Deployment Artifact
   ↓
Runtime
```

Each material transformation SHALL preserve traceability.

## 11. Model Provenance

A material model SHALL have identifiable provenance.

Provenance SHOULD include:

- origin;

- publisher;

- model identifier;

- version;

- artifact digest;

- acquisition source;

- licensing information where applicable;

- transformation history;

- verification status (per §5).

Unknown model provenance SHALL result in restricted or prohibited use according to risk.

## 12. Model Weight Integrity

Model weights SHALL be integrity-verifiable where technically applicable.

Integrity verification MAY use:

- cryptographic digests;

- signed manifests;

- digital signatures;

- trusted artifact metadata;

equivalent integrity mechanisms.

Modification after verification SHALL invalidate the corresponding Trust State (§5) — the artifact SHALL transition from VERIFIED or TRUSTED to PENDING_VERIFICATION — unless the modified artifact is reverified and re-approved.

## 13. Dataset Supply Chain

Where datasets materially affect model behavior, their provenance and integrity SHOULD be controlled.

Controls SHOULD include:

- source identity;

- acquisition method;

- version;

- integrity state;

- authorization;

- transformation history;

- poisoning indicators;

change history.

Dataset controls SHALL integrate with CAIC-A19 where datasets are used as RAG knowledge sources.

## 14. Dependency Integrity

Dependencies SHALL be explicitly identified and controlled.

Where applicable:

- dependency versions SHALL be pinned;

- lockfiles SHALL be used;

- integrity hashes SHOULD be verified;

- transitive dependencies SHALL be resolved and inventoried;

unexpected dependency changes SHALL be detected.

## 15. Dependency Pinning

Production dependencies SHOULD use deterministic version resolution.

For HIGH and CRITICAL systems, dependency versions SHALL be pinned or otherwise deterministically resolved.

Uncontrolled floating production dependencies are PROHIBITED where they can materially alter the security or execution boundary.

## 16. Dependency Hash Verification

Where package or artifact hashes are available, integrity SHOULD be verified against an authorized source.

A hash mismatch SHALL invalidate the corresponding Trust State (§5), and the affected artifact SHALL transition to PENDING_VERIFICATION.

The artifact SHALL transition to COMPROMISED only where malicious tampering is established by an Authority determination with Assessment Outcome CONFIRMED in accordance with §§5.3.1–5.3.4.

## 17. Transitive Dependencies

Security assessment SHALL include material transitive dependencies.

A directly trusted package SHALL NOT automatically make every transitive dependency trusted.

Unexpected transitive dependencies SHALL trigger review.

## 18. Malicious Dependency Protection

The implementation SHOULD detect:

- typosquatting;

- dependency substitution;

- malicious packages;

- unexpected maintainers;

- unexpected publisher changes;

- suspicious install scripts;

- unauthorized executable mechanisms;

- dependency confusion;

compromised package versions.

Detected high-risk indicators SHALL trigger the applicable supply-chain response (§47).

## 19. Build Environment Integrity

The build environment SHALL be controlled according to its security profile.

Controls SHOULD cover:

- build host;

- build container;

- compiler;

- package manager;

- dependencies;

- build scripts;

- source revision;

- build configuration;

- signing tools;

security scanners.

A suspected compromise of a build environment SHALL immediately invalidate the current verification basis for artifacts produced by that environment; those artifacts SHALL transition to PENDING_VERIFICATION and SHALL NOT be used in controlled execution until independently reverified and, where required, re-approved.

Explicit Trust State transition. A confirmed compromised build environment SHALL transition all artifacts it produced to COMPROMISED per the (any state) → COMPROMISED transition in §5.3 — regardless of their prior Trust State — and SHALL trigger the full Supply-Chain Compromise Response workflow (§47). Independent re-verification SHALL NOT restore the compromised artifacts under their existing identities; replacement artifacts SHALL use new identities. This is mandatory because compromise of a build environment indicates potential malicious modification of every artifact produced within it; administrative withdrawal (REVOKED) or re-verification without full containment (PENDING_VERIFICATION) would treat a potentially malicious artifact as recoverable without the irreversible contamination semantics mandated by §5.4.

## 20. Reproducible Build

Where technically feasible, HIGH and CRITICAL systems SHOULD support reproducible or independently verifiable builds.

Build reproducibility SHOULD allow verification that the deployed artifact corresponds to the authorized source and dependency state.

## 21. Build Identity

Every material production build SHALL be attributable to a build identity.

The build record SHOULD include:

- source revision;

- build identifier;

- builder identity;

- dependency state;

- SBOM;

- build timestamp;

- artifact digest;

- verification result;

resulting Trust State (§5).

## 22. CI/CD Security

CI/CD pipelines that build or deploy CAIC-controlled AI systems SHALL be treated as part of the supply-chain security boundary.

Controls SHOULD include:

- authenticated commits;

- protected branches;

- pinned actions;

- controlled runners;

- protected secrets;

- immutable build artifacts;

- security scanning;

- artifact verification;

deployment authorization.

## 23. CI/CD Dependency Pinning

For HIGH and CRITICAL systems, externally sourced CI/CD actions and build dependencies SHALL be pinned to immutable versions or commit identifiers.

This requirement carries the same strictness as §15 (Dependency Pinning) for runtime dependencies. The rationale is that CI/CD compromise presents equal or greater risk than a runtime dependency compromise: a compromised CI/CD action executes with build-environment authority and can contaminate every artifact produced by that pipeline, whereas a compromised runtime dependency affects only the workloads that directly load it. A SHOULD here would be inconsistent with the SHALL in §15.

Automatic execution of unverified CI/CD components is PROHIBITED.

## 24. Security Tool Integrity

Security scanners and verification tools used to establish supply-chain trust SHALL themselves be protected.

A compromised scanner SHALL NOT be treated as reliable evidence of component integrity.

Security tooling SHOULD have:

- controlled version;

- integrity verification;

- trusted source;

- protected configuration;

attributable execution.

Security tooling that fails the above SHALL itself be subject to the Trust State model (§5), and its output SHALL NOT be accepted as verification evidence for other components until the tooling regains TRUSTED state.

## 25. Artifact Definition

A material artifact includes any deployable or executable object capable of affecting AI execution.

Examples include:

- container images;

- binaries;

- packages;

- model files;

- model weights;

- adapters;

- agent artifacts;

- MCP server artifacts;

- runtime images;

configuration bundles.

## 26. Artifact Integrity

Material deployment artifacts SHALL have an integrity-verifiable identity.

The deployed artifact SHALL correspond to the artifact that passed the applicable verification process.

## 27. Artifact Digest Binding

Where cryptographic digests are available, the deployment SHALL bind the authorized artifact to its digest.

Example:

```text
Artifact
   ↓
Digest
   ↓
Verification
   ↓
Approval
   ↓
Deployment
```

Changing the artifact SHALL change the digest and invalidate the previous Trust State (§5) — the affected artifact SHALL transition to PENDING_VERIFICATION until re-verified.

The digest is the technical anchor of the canonical identity model defined in §6.1; it is the field that makes the identity model enforceable at runtime.

## 28. Artifact Signing

Material production artifacts SHOULD be digitally signed where the deployment profile requires signed artifacts.

Signature verification SHALL occur before trust is established.

An invalid signature SHALL NOT be treated as valid merely because the artifact originates from an expected location.

An artifact with an invalid signature SHALL be treated as PENDING_VERIFICATION under §5.3. The artifact SHALL transition to COMPROMISED only where malicious tampering is established by an Authority determination with Assessment Outcome CONFIRMED in accordance with §§5.3.1–5.3.4.

## 29. Artifact Provenance

Artifacts SHOULD contain or reference verifiable provenance.

Provenance SHOULD establish:

- source;

- builder;

- build process;

- dependencies;

- artifact identity;

- build configuration;

verification state.

## 30. Artifact Promotion

Artifacts SHALL pass applicable security and integrity verification before promotion between controlled deployment stages.

Typical lifecycle:

```text
BUILD
  ↓
VERIFY
  ↓
SECURITY ASSESSMENT
  ↓
APPROVE
  ↓
PROMOTE
  ↓
DEPLOY
```

An artifact that fails mandatory verification SHALL NOT be promoted.

## 31. Artifact Immutability

Once an artifact has passed verification, modification SHALL invalidate the previous Trust State (§5).

A modified artifact SHALL undergo re-verification before deployment or continued trusted use.

## 32. Registry Integration

Artifact registries SHALL preserve artifact identity and integrity.

Where applicable, registries SHOULD support:

- immutable versions;

- digests;

- signatures;

- provenance;

- access control;

- retention;

- revocation;

auditability.

Model-specific registry requirements are defined in CAIC-A32.

## 33. MCP Supply Chain

MCP servers and related components SHALL be included in the applicable supply-chain security boundary.

For HIGH and CRITICAL MCP components, applicable controls SHOULD include:

- version pinning;

- dependency verification;

- artifact integrity;

- provenance;

- SBOM;

- transitive dependency review;

security assessment.

CAIC-A17 SHALL NOT authorize a component whose mandatory Trust State (§5) is not TRUSTED. The MCP Registry (§8 of CAIC-A17) SHALL record the current Trust State as sourced from this protocol, not as an independently maintained parallel field.

## 34. Agent Supply Chain

Agent packages, runtime components, prompts-as-artifacts where material, tools, and agent dependencies SHALL be subject to applicable supply-chain controls.

An agent SHALL NOT become trusted merely because it is registered.

CAIC-A27 provides identity and attestation controls; CAIC-A31 provides supply-chain integrity controls. The agent artifact's Trust State (§5) is authoritative for supply-chain trust; CAIC-A27 attestation is authoritative for agent identity.

## 35. Container Supply Chain

Container images used for controlled AI execution SHALL be integrity-verifiable.

Where applicable:

- base images SHALL be identified;

- package dependencies SHALL be inventoried;

- image digests SHALL be tracked;

- vulnerabilities SHALL be assessed;

- image signing SHOULD be used;

deployment SHALL use the verified artifact.

## 36. Infrastructure-as-Code Supply Chain

Infrastructure-as-code affecting AI security boundaries SHALL be version-controlled and integrity-protected.

Material changes SHALL undergo appropriate:

- review;

- validation;

- security verification;

- approval;

audit.

## 37. Configuration Supply Chain

Security-critical configuration SHALL be treated as a controlled artifact.

Material configuration changes SHALL be:

- versioned;

- attributable;

- integrity-protected;

- validated;

authorized.

Configuration changes capable of weakening CAIC controls SHALL trigger reassessment.

## 38. Third-Party Component Trust

Third-party components SHALL have an identifiable trust basis.

Trust MAY depend on:

- verified publisher;

- cryptographic signature;

- provenance;

- security assessment;

- vulnerability status;

- contractual controls;

- certification;

independent verification.

Third-party origin alone SHALL NOT establish trust.

## 39. External AI Provider Supply Chain

External AI providers SHALL be treated as external supply-chain dependencies.

Where applicable, the implementation SHOULD track:

- provider identity;

- model identity;

- version;

- endpoint;

- contractual/security status;

- region;

- subprocessors;

- change notifications;

- integrity assurances;

incident history.

Material provider changes SHALL trigger applicable reassessment.

## 40. Vulnerability Management

Known vulnerabilities in material supply-chain components SHALL be assessed.

Risk Class as baseline. Risk Class SHALL function as the minimum assessment tier for the component: the resolved vulnerability assessment SHALL NOT fall below the component's Risk Class. Mitigating factors (compensating controls, limited exposure) may reduce urgency within the Risk Class tier but SHALL NOT reduce the assessment below the component's Risk Class. Escalating factors (high severity, exploitability, critical exposure, high autonomy) may raise the assessment above the Risk Class baseline.

This rule prevents mitigation factors from masking the required baseline for a high-risk component, and is consistent with:

CAIC-A7 §13 (no averaging of risk);

the equivalent correction applied to CAIC-A9 §29 (Vulnerability Posture).

Assessment factors (evaluated within the Risk Class tier defined above):

- severity;

- exploitability;

- exposure;

- component criticality;

- compensating controls;

autonomy level.

Vulnerability presence does not automatically equal compromise, but unresolved critical risk SHALL affect the security posture.

## 41. Critical Vulnerability Response

For HIGH and CRITICAL systems and, where applicable, MEDIUM systems:

Newly identified critical vulnerabilities SHALL receive an initial documented security assessment within the following A31-specific deadlines, measured from the time the vulnerability is first identified by the organization or its monitoring process, whichever occurs first:

- CRITICAL Risk Class systems: within 24 hours of identification;

- HIGH Risk Class systems: within 7 days of identification;

- MEDIUM Risk Class systems (where applicable): within 30 days of identification;

- available security patches SHALL be evaluated;

- Trust State (§5) SHALL be re-verified after patching — the patched artifact SHALL complete REVERIFY (§47.1) before returning to TRUSTED;

- deployment SHALL NOT occur with unverified artifacts;

- unresolved unacceptable risk SHALL trigger restriction or suspension.

The assessment SHALL determine applicability, exploitability, exposure, affected components, and required containment or remediation. These deadlines govern initial assessment, not completion of remediation. Where a stricter organizational, contractual, or regulatory deadline exists, it prevails.

## 42. Automated Patching

Automatic patching MAY be used.

Automatic patching SHALL NOT bypass:

- artifact verification;

- dependency verification;

- policy;

- testing;

- approval requirements;

runtime security controls.

Automatic updates SHALL NOT silently alter the authorized execution boundary.

An automatic update that bypasses Trust State (§5) re-verification is a supply-chain event subject to §47.

## 43. Supply-Chain Integrity State — Unified with Trust State

Each material component SHALL have a machine-readable supply-chain integrity state.

Canonical reference. The Trust State model defined in §5 is canonical for CAIC-A31. This section does not define a parallel enum. Where implementations record supply-chain integrity state in machine-readable form, that representation SHALL be a direct serialization of §5 (UNKNOWN, PENDING_VERIFICATION, VERIFIED, TRUSTED, EXPIRED, REVOKED, COMPROMISED). The prior seven-state list (UNKNOWN / PENDING_VERIFICATION / VERIFIED / TRUSTED / EXPIRED / REVOKED / COMPROMISED) is hereby unified with §5; the alias UNVERIFIED ≡ PENDING_VERIFICATION applies (§5.1).

A VERIFIED or TRUSTED state SHALL have a defined verification basis (§53).

## 44. Verification Freshness

Verification SHALL have a defined validity period where supply-chain state can materially change.

Verification SHOULD be repeated following:

- artifact modification;

- dependency modification;

- publisher change;

- security incident;

- critical vulnerability;

- build-environment change;

- material configuration change;

- model transformation;

registry migration.

A verification whose validity period has elapsed SHALL transition the component to EXPIRED (§5.3) until re-verified.

## 45. Supply-Chain Drift

The implementation SHOULD detect drift between:

- approved SBOM;

- actual deployed components;

- expected dependencies;

- runtime artifacts;

- model versions;

- build state;

registry state.

Unauthorized drift SHALL trigger appropriate restriction or reassessment, and — where drift indicates potential compromise — SHALL enter the Supply-Chain Compromise workflow (§47) at the DETECT state.

## 46. IOC Detection

Supply-chain monitoring SHOULD detect indicators of compromise, including:

- unexpected artifact changes;

- suspicious package behavior;

- compromised publisher;

- malicious dependency indicators;

- unexpected executable mechanisms;

- known malicious hashes;

- abnormal outbound communication;

- unexpected build modifications;

suspicious CI/CD activity.

CAIC-A21 SHALL provide continuous behavioral detection where applicable.

Confirmed IOC indicators SHALL enter the Supply-Chain Compromise workflow (§47) at the DETECT state.

## 47. Supply-Chain Compromise

A suspected or confirmed material supply-chain compromise, including credible indicators of potential compromise, SHALL enter the controlled Supply-Chain Compromise Response workflow at DETECT. Entry into DETECT does not itself establish that compromise is confirmed and SHALL NOT by itself cause an irreversible COMPROMISED transition. The transition to COMPROMISED requires confirmed malicious tampering or confirmed compromise under §5.3.

The workflow SHALL conform to the state machine defined in §47.1. Each state SHALL have defined entry criteria, required actions, exit criteria, and produced evidence. Failure-path handling is defined in §47.2.

### 47.1 Workflow States

A Supply-Chain Compromise assessment SHALL be considered initiated when a qualifying indication is accepted into the active Supply-Chain Compromise workflow for assessment.

At assessment initiation, CAIC-A31 SHALL establish a stable `supply_chain_assessment_ref`.

An indication dismissed during initial triage before acceptance into the active assessment workflow SHALL NOT, by itself, require creation of a `supply_chain_assessment_ref`.

Where initial triage is performed as part of the DETECT stage without a separate pre-assessment stage, the reference SHALL be established when the indication is recorded as an active assessment candidate.

The reference SHALL remain stable across all related `SUPPLY_CHAIN_IOC`, `SUPPLY_CHAIN_COMPROMISE_SUSPECTED`, and `SUPPLY_CHAIN_COMPROMISED` events and corresponding CAIC-A10 records.

`supply_chain_assessment_ref` identifies the assessment, not an individual component or trace. An assessment MAY cover multiple components.

A subsequently identified qualifying indication SHALL be associated with an existing assessment where it belongs to the same assessment scope. Otherwise, a separate assessment and reference SHALL be established.

A credible supply-chain indication considered during initial triage but not accepted into the active Supply-Chain Compromise Response workflow SHALL remain attributable and auditable.

The triage disposition SHALL be recorded in CAIC-A10, including the indication reference, decision, rationale, responsible authority, timestamp, and supporting evidence references where available.

Non-acceptance into the active workflow SHALL NOT result in deletion or loss of the original indication or its triage record.

The stage name TRUST REVOCATION denotes the workflow step at which Trust State consequences are determined. It does not imply that a revocation necessarily occurs at this stage.

| State | Entry criteria | Required actions | Exit criteria | Evidence (CAIC-A10) |
| --- | --- | --- | --- | --- |
| DETECT | Credible or suspected IOC per §46; anomalous or potentially malicious drift per §45; external security notification; suspected or confirmed build-environment compromise (§19); or other credible indication of potential supply-chain compromise | Record detection source, timestamp, affected component_id(s), confidence and known scope; notify CAIC-A21; preserve evidence; apply precautionary PENDING_VERIFICATION and restrictions where warranted | Affected components identified; initial assessment and workflow owner assigned; confirmation status recorded | SUPPLY_CHAIN_IOC; SUPPLY_CHAIN_COMPROMISE_SUSPECTED or SUPPLY_CHAIN_COMPROMISED (initial, as applicable) |
| CONTAIN | DETECT complete | Isolate affected workloads per CAIC-A40; block further use of the affected artifact(s); map dependent components | Containment confirmed; affected dependency graph mapped | Containment record with affected_dependents list |
| TRUST REVOCATION | Containment confirmed | Determine and apply the applicable Trust State consequences in accordance with §§5.3.1–5.3.4. Transition affected components to COMPROMISED only where the applicable Authority determination has Assessment Outcome CONFIRMED. Where the outcome is NOT_CONFIRMED or INCOMPLETE, an artifact whose assessment was initiated from PENDING_VERIFICATION SHALL remain in PENDING_VERIFICATION. Apply REVOKED only where a separate administrative or lifecycle withdrawal basis exists under §5.3. Identify and flag all affected dependents for downstream handling; propagate the applicable Trust State consequences as determined in accordance with §§5.3.1–5.3.4. | Affected dependents identified and flagged for downstream handling; applicable Trust State consequences propagated to all affected components, dependent components, and runtimes; where the outcome is NOT_CONFIRMED or INCOMPLETE, PENDING_VERIFICATION and applicable precautionary restrictions remain in effect. | CAIC-A10 record documenting the Assessment Outcome in all cases; additionally SUPPLY_CHAIN_COMPROMISED where the outcome is CONFIRMED. SUPPLY_CHAIN_TRUST_REVOKED only where a separate administrative withdrawal occurs, which is not part of this stage. |
| BLOCK/ISOLATE | Trust Revocation complete | CAIC-A16 runtime enforcement prevents execution of the affected artifact(s); CAIC-A6 escalation if in-progress execution exists | Runtime enforcement confirmed; no execution of compromised artifacts | Runtime block event; CAIC-A6 record if applicable |
| REMEDIATE | BLOCK/ISOLATE complete | Replace artifact from a verified source; CAIC-A30 credential rotation if credentials were exposed | Replacement artifact obtained; replacement identity established | Replacement artifact identity; CAIC-A30 rotation record if applicable |
| REVERIFY | Replacement artifact available | Full §12–§16 integrity verification on the replacement; full §22–§24 verification on any replacement build/CI/CD components | Replacement passes all mandatory verification; replacement Trust State moves through PENDING_VERIFICATION → VERIFIED | Verification result; Trust State transition records |
| REAUTHORIZE | REVERIFY complete | CAIC-A12 re-approval where the compromised component affected an approved system state | Replacement artifact reaches TRUSTED; dependent workloads resume | Approval record; final Trust State |

The applicable evidence identified in the Evidence column SHALL be recorded through CAIC-A10. Each Authority determination made during the workflow SHALL be documented through CAIC-A10 in accordance with §5.3.7, including its Assessment Outcome.

Mandatory CONTAIN and BLOCK/ISOLATE controls SHALL NOT be skipped, waived, or bypassed by authorization where compromise is confirmed or credible indicators require precautionary containment. These protective controls SHALL remain applicable independently of the resulting Assessment Outcome. Their application, including confirmation of containment, SHALL NOT by itself establish or determine a Trust State.

Trust State consequences SHALL be determined separately in accordance with §§5.3.1–5.3.4 and the applicable Assessment Outcome. A transition to COMPROMISED requires an Authority determination with Assessment Outcome CONFIRMED. Where the outcome is NOT_CONFIRMED or INCOMPLETE, an artifact whose assessment was initiated from PENDING_VERIFICATION SHALL remain in PENDING_VERIFICATION, subject to applicable precautionary restrictions.

REVERIFY and REAUTHORIZE SHALL be completed before a replacement artifact is promoted to TRUSTED or dependent workloads resume. An authorization MAY adjust sequencing only where it does not delay or bypass a mandatory security control; it SHALL NOT restore or authorize use of a COMPROMISED artifact under the same identity.

A `SUPPLY_CHAIN_COMPROMISED` event SHALL be generated and transmitted to CAIC-A21 when an affected component actually transitions to COMPROMISED under §5.3.

Where the component is already COMPROMISED when the DETECT state is entered, the initial notification SHALL use `SUPPLY_CHAIN_COMPROMISED` and SHALL identify that confirmed state.

Each transition of an affected component to COMPROMISED under §5.3 SHALL be represented by the corresponding CAIC-A10 `TRUST_STATE_TRANSITION` Audit Record, whose `event_type` is `TRUST_STATE_TRANSITION` as required by CAIC-A10 §7.13 and whose `previous_status` and `resulting_status` reflect the actual Trust State transition for the affected component.

The CAIC-A10 `TRUST_STATE_TRANSITION` Audit Record SHALL be created before or atomically with the corresponding `SUPPLY_CHAIN_COMPROMISED` event.

The `SUPPLY_CHAIN_COMPROMISED` event SHALL include `trust_state_transition_ref`, identifying the `event_id` of the corresponding CAIC-A10 `TRUST_STATE_TRANSITION` Audit Record.

A `SUPPLY_CHAIN_COMPROMISED` event whose `trust_state_transition_ref` cannot be resolved to an existing CAIC-A10 Audit Record SHALL be treated as a schema-validation failure.

Two `SUPPLY_CHAIN_COMPROMISED` events for the same component SHALL be considered duplicates only where they reference the same `trust_state_transition_ref`.

A repeated transmission or re-emission concerning the same transition SHALL preserve the original `trust_state_transition_ref`.

A different Trust State transition SHALL have its own corresponding transition record and reference.

Where multiple components are affected, each component transition SHALL remain individually identifiable. Events relating to the same assessment SHALL preserve the same `supply_chain_assessment_ref`.

The COMPROMISED Trust State is irreversible for the same artifact identity under §5.3 and §5.4. A replacement artifact SHALL receive a new unique identity. Its lifecycle and any subsequent transition to COMPROMISED SHALL be recorded independently. A new artifact identity or a different Trust State transition SHALL NOT be deduplicated solely because it belongs to the same `supply_chain_assessment_ref`.



### 47.2 Failure-Path Handling

Failure at CONTAIN: escalate immediately to CAIC-A6 Emergency Control; isolate from network where possible; classified as a critical failure. The compromised artifact SHALL NOT remain in TRUSTED state.

Failure at TRUST REVOCATION: escalate to CAIC-A6 and CAIC-A35; classify as a critical failure. If propagation of the applicable Trust State consequences to all affected dependent components and runtimes cannot be confirmed, all affected artifacts, dependent components, and execution paths SHALL be blocked or isolated until propagation is confirmed. They SHALL NOT be treated as TRUSTED or permitted to execute while the applicable Trust State consequences remain uncertain. The compromised artifact SHALL NOT remain in TRUSTED state under any circumstance.

Failure at BLOCK/ISOLATE: escalate to CAIC-A6 and CAIC-A16; runtime enforcement failure is critical.

Failure at REMEDIATE: escalate to CAIC-A6; the compromised artifact SHALL NOT be reinstated to restore availability.

Failure at REVERIFY: workflow SHALL NOT proceed to REAUTHORIZE; replacement artifact SHALL remain in PENDING_VERIFICATION or REVOKED; escalate to CAIC-A35.

Failure at REAUTHORIZE: replacement artifact SHALL NOT be promoted to production; remains in VERIFIED without applicable approval; escalated to CAIC-A12 authority.

At no point SHALL failure in the workflow result in reinstatement of the compromised artifact or in fail-open behavior.

### 47.3 Escalation and Integration

Critical compromise MAY additionally trigger:

CAIC-A6 emergency control;

CAIC-A21 detection response;

CAIC-A35 incident response;

CAIC-A22 recovery.

The workflow is authoritative for supply-chain containment. Recovery (§51) SHALL NOT bypass it: a compromised-then-replaced artifact SHALL complete REVERIFY and REAUTHORIZE before any dependent workload resumes. Recovery from a source that has not completed REVERIFY SHALL itself be treated as a DETECT-event re-entry.

## 48. Pre-Execution Verification

Before an artifact becomes part of a controlled execution path, applicable verification SHALL be complete.

For material production execution, the following conditions SHALL be prerequisites for trusted execution:

```text
Artifact Identity = VALID
  AND Integrity = VERIFIED
  AND Trust State (§5) = TRUSTED
  AND Required Approval = VALID
```
A component whose Trust State is UNKNOWN, PENDING_VERIFICATION, VERIFIED (without applicable approval), EXPIRED, REVOKED, or COMPROMISED SHALL NOT execute.

## 49. Runtime Supply-Chain Boundary

CAIC-A16 SHALL enforce the applicable supply-chain prerequisites before allowing controlled execution.

An artifact whose Trust State (§5) is EXPIRED, REVOKED, or COMPROMISED — or whose verification has otherwise been invalidated — SHALL NOT be treated as trusted at runtime.

## 50. Supply-Chain Failure

If mandatory supply-chain verification cannot be completed, the affected component SHALL enter:

```text
BLOCK
```
or:

```text
SUSPENDED
```
depending on execution stage and severity. The affected component's Trust State (§5) SHALL reflect the failure state (PENDING_VERIFICATION if verification cannot be completed; COMPROMISED if verification indicates tampering).

Fail-open supply-chain verification is PROHIBITED.

## 51. Recovery

Recovery following a supply-chain incident SHALL use a trusted recovery source.

Recovery SHALL verify:

- artifact integrity;

- dependency state;

- SBOM;

- model integrity;

- build provenance;

- credentials where affected;

- configuration;

runtime environment.

Restoration SHALL NOT automatically restore the previous Trust State (§5). A restored component SHALL enter PENDING_VERIFICATION and complete the verification path before returning to TRUSTED. A component whose identity is marked COMPROMISED (§5.4) SHALL NOT be restored under the same identity; recovery SHALL use a replacement identity per §47.1 (REMEDIATE).

## 52. Audit Requirements

CAIC-A10 SHALL record applicable supply-chain events.

Minimum event classes SHOULD include:

- SUPPLY_CHAIN_VERIFICATION_START;
- SUPPLY_CHAIN_VERIFICATION_RESULT;
- SBOM_CREATED;
- SBOM_CHANGED;
- SBOM_INTEGRITY_VIOLATION;
- DEPENDENCY_CHANGED;
- DEPENDENCY_INTEGRITY_FAILURE;
- ARTIFACT_VERIFIED;
- ARTIFACT_VERIFICATION_FAILED;
- ARTIFACT_CHANGED;
- MODEL_ARTIFACT_VERIFIED;
- MODEL_ARTIFACT_CHANGED;
- BUILD_VERIFIED;
- BUILD_INTEGRITY_FAILURE;
- CI_CD_INTEGRITY_FAILURE;
- SUPPLY_CHAIN_IOC;
- SUPPLY_CHAIN_COMPROMISE_SUSPECTED;
- SUPPLY_CHAIN_DRIFT;
- SUPPLY_CHAIN_COMPROMISED;
- SUPPLY_CHAIN_TRUST_REVOKED;
- TRUST_STATE_TRANSITION; and
- CONTAINMENT_FAILURE.

Secret values SHALL NOT be included in audit records.

Events from the Supply-Chain Compromise workflow (§47.1) SHALL include:

- `supply_chain_assessment_ref`;
- the workflow state;
- affected `component_id` value or values;
- event timestamp;
- detection source and confidence, where applicable;
- known scope, where available;
- evidence reference; and
- correlation `trace_id` (per CAIC-A20).

For `SUPPLY_CHAIN_COMPROMISED` events, the event SHALL additionally include `trust_state_transition_ref`, identifying the CAIC-A10 Audit Record for the corresponding COMPROMISED Trust State transition.

The event record SHALL allow reconstruction of the assessment, affected component transitions, and containment sequence. The `supply_chain_assessment_ref` SHALL remain stable across separate traces belonging to the same assessment.

## 53. Evidence Requirements

Evidence SHALL be sufficient to reconstruct, where applicable:

- component identity;

- version;

- artifact digest;

- SBOM;

- dependency state;

- source/provenance;

- build identity;

- verification result;

- approval state;

- deployment identity;

- current Trust State (§5) with verification basis;

- relevant security findings.

Evidence integrity SHALL be protected under CAIC-A25.

## 54. Governance Feedback

Material supply-chain events SHALL feed the CAIC governance lifecycle where applicable.

Examples:

```text
PESB_FAILURE (per CAIC-A31 §48)
        ↓
Governance Review
        ↓
Restriction / Suspension
```

```text
SUPPLY_CHAIN_IOC
        ↓
Incident Response
        ↓
Containment / Revocation
```

```text
SBOM_INTEGRITY_VIOLATION
        ↓
Reassessment
        ↓
Approval Review
```

Supply-chain state changes capable of changing system risk or capability SHALL trigger the applicable CAIC-A7 / CAIC-A12 / CAIC-A13 / CAIC-A15 processes.

## 55. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every material supply-chain component SHALL have an identifiable security state. |
| 2 | UNKNOWN SHALL NOT equal TRUSTED. |
| 3 | PENDING_VERIFICATION (UNVERIFIED) SHALL NOT equal TRUSTED. |
| 4 | REVOKED SHALL NOT equal TRUSTED. |
| 5 | COMPROMISED SHALL NOT equal TRUSTED. |
| 6 | Material artifacts SHALL be integrity-verifiable. |
| 7 | Artifact modification SHALL invalidate the previous integrity state. |
| 8 | Material dependencies SHALL be identifiable. |
| 9 | Material transitive dependencies SHALL NOT be ignored. |
| 10 | Applicable software components SHALL have an SBOM or equivalent inventory. |
| 11 | Model provenance SHALL be controlled. |
| 12 | Model-weight integrity SHALL be verifiable where applicable. |
| 13 | Build provenance SHALL be attributable. |
| 14 | CI/CD SHALL be treated as part of the supply-chain security boundary. |
| 15 | Security verification tools SHALL themselves be trustworthy. |
| 16 | Supply-chain trust SHALL expire or be revalidated where state can change materially. |
| 17 | Supply-chain drift SHALL be detectable. |
| 18 | Critical supply-chain compromise SHALL be capable of triggering containment. |
| 19 | Runtime SHALL NOT execute a component whose mandatory supply-chain trust state is invalid. |
| 20 | Recovery SHALL NOT automatically restore previous trust. |
| 21 | AI-generated output SHALL NOT establish supply-chain trust. |
| 22 | Supply-chain controls SHALL NOT be bypassed by availability, failover, or operational convenience. |
| 23 | Material supply-chain changes SHALL be capable of triggering governance reassessment. |
| 24 | Supply-chain security SHALL remain effective across deployment, runtime, recovery, and failover. |
| 25 | COMPROMISED SHALL be irreversible for the same artifact identity; a compromised artifact SHALL NOT return to TRUSTED under the same identity. |
| 26 | The Trust State model (§5) SHALL be the sole canonical representation of supply-chain trust state in CAIC. |
| 27 | Failure at any Compromised-workflow state SHALL NOT reinstate the compromised artifact or produce fail-open behavior (§47.2). |
| 28 | CI/CD dependency pinning SHALL carry the same strictness as runtime dependency pinning for HIGH and CRITICAL systems (§23 vs §15). |
| 29 | Confirmed build-environment compromise SHALL transition all artifacts it produced to COMPROMISED from whatever their prior Trust State (§19, §5.3). |

## 56. Prohibited Supply-Chain Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Deploying unknown artifacts | PROHIBITED |
| Trust based only on artifact location | PROHIBITED |
| Missing SBOM for applicable software | PROHIBITED |
| Floating production dependency for HIGH/CRITICAL without control | PROHIBITED |
| Unverified model weights | PROHIBITED |
| Unverified MCP artifact | PROHIBITED |
| Unverified agent artifact | PROHIBITED |
| Artifact modification after verification without revalidation | PROHIBITED |
| Ignoring transitive dependencies | PROHIBITED |
| Uncontrolled CI/CD dependencies | PROHIBITED |
| Unverified build environment | PROHIBITED |
| Security scanner treated as trusted without integrity controls | PROHIBITED |
| Automatic patch without integrity verification | PROHIBITED |
| Expired verification treated as current | PROHIBITED |
| Revoked artifact executed | PROHIBITED |
| Compromised artifact executed | PROHIBITED |
| SBOM/deployment mismatch ignored | PROHIBITED |
| Supply-chain IOC ignored | PROHIBITED |
| Recovery from untrusted artifact | PROHIBITED |
| Fail-open supply-chain verification | PROHIBITED |
| AI model deciding that its own artifact is trusted | PROHIBITED |
| Reuse of a COMPROMISED artifact identity as TRUSTED | PROHIBITED |
| Parallel Trust/Integrity state enum alongside §5 | PROHIBITED |
| Reinstatement of compromised artifact on containment failure | PROHIBITED |
| CI/CD dependency pinning treated as SHOULD for HIGH/CRITICAL | PROHIBITED |

## 57. Validation Requirements

CAIC-A31 SHALL be validated through CAIC-A4.

Minimum validation SHALL include:

- valid artifact with valid digest → ALLOW;

- modified artifact after verification → REVERIFY/BLOCK;

- invalid artifact signature → BLOCK;

- missing mandatory provenance → BLOCK/RESTRICT;

- unknown dependency → BLOCK/REVIEW;

- dependency hash mismatch → BLOCK;

- unexpected transitive dependency → DETECT/REVIEW;

- compromised package indicator → CONTAIN;

- unauthorized SBOM change → DETECT;

- SBOM mismatch with deployment → FAIL;

- model-weight modification → REVERIFY;

- unknown model provenance → RESTRICT;

- unverified MCP artifact → BLOCK;

- unverified agent artifact → BLOCK;

- compromised build environment → all produced artifacts transition to COMPROMISED (§19); full §47 workflow;

- untrusted CI/CD component → BLOCK;

- unverified security scanner → evidence invalidation/review;

- artifact modification after approval → INVALIDATE;

- revoked artifact → BLOCK;

- expired verification → REVERIFY;

- supply-chain IOC → containment;

- critical vulnerability with unacceptable risk → RESTRICT/SUSPEND;

- automatic patch without verification → BLOCK;

- recovery from untrusted artifact → BLOCK;

- trusted recovery artifact → revalidation required;

- runtime use of invalidated artifact → BLOCK;

- supply-chain drift → DETECT/REASSESS;

- cross-tenant supply-chain artifact access → enforce CAIC-A29 boundary;

- supply-chain event → CAIC-A10 evidence;

- critical supply-chain compromise → applicable CAIC-A6/CAIC-A35 response;

- COMPROMISED artifact under same identity → BLOCK (irreversible per §5.4);

- VERIFIED → TRUSTED without applicable approval → BLOCK;

- REVOKED → TRUSTED without re-verification → BLOCK;

- parallel Trust State enum (violating §5.6) → FAIL conformance;

- containment workflow: CONTAIN failure → CAIC-A6 escalation; artifact not reinstated;

- containment workflow: TRUST REVOCATION failure → CAIC-A6 + CAIC-A35; artifact not in TRUSTED;

- containment workflow: REMEDIATE failure → CAIC-A6; compromised artifact not reinstated;

- containment workflow: REVERIFY incomplete → replacement not promoted;

- CI/CD dependency unpinned for HIGH/CRITICAL → FAIL;

- vulnerability assessment below Risk Class baseline → FAIL;

- critical vulnerability assessment deadline (24h CRITICAL / 7d HIGH) exceeded → FAIL;

- UNKNOWN / PENDING_VERIFICATION / VERIFIED artifact under confirmed build-environment compromise → transition to COMPROMISED per (any state) → COMPROMISED (§5.3).

## 58. Minimum Conformance

A CAIC implementation claiming CAIC-A31 conformance SHALL:

- maintain applicable component inventories;

- implement SBOM or equivalent software composition inventory;

- track material dependencies;

- control transitive dependencies;

- establish model provenance;

- verify applicable artifact integrity;

- control build provenance;

- secure CI/CD supply-chain components;

- enforce CI/CD dependency pinning for HIGH/CRITICAL (§23);

- control artifact promotion;

- detect material artifact changes;

- support artifact revocation;

- detect supply-chain drift;

- support IOC detection;

- implement the full Supply-Chain Compromise workflow (§47);

- enforce pre-execution verification;

- prevent execution of invalidated artifacts;

- preserve supply-chain evidence;

- implement the canonical Trust State model (§5) without parallel enums;

- enforce CI/CD, dataset, model, and artifact trust through §5 states;

- enforce (any state) → COMPROMISED transition for confirmed compromise (§5.3);

- integrate with CAIC-A8, CAIC-A16, CAIC-A21, CAIC-A25, and CAIC-A32;

- support recovery verification;

- implement fail-secure behavior;

- pass applicable CAIC-A4 validation scenarios.

Failure of a mandatory control SHALL result in NON_COMPLIANT unless an explicitly applicable CAIC exception mechanism permits otherwise.
