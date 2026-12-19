# CAIC-A25 — Evidence & Cryptographic Integrity

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A25 establishes the normative requirements for the integrity, authenticity, provenance, and verifiability of CAIC evidence.

CAIC-A25 ensures the ability to prove that: evidence actually relates to the claimed event; evidence has not been covertly modified; the source of evidence can be established; the sequence of events can be verified; cryptographic proof can be independently verified; evidence is linked to the specific system, workload, execution, and transaction; historical evidence can be used for audit, compliance, and incident investigation.

The key principle is:

No Verifiable Evidence Integrity — No Verifiable Assurance.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Evidence Object | The structured representation defined in §5. |
| Proof Object | The verification structure defined in §19–§20. |
| Verification Status | The status enum defined in §28. |
| Trusted last-known state (evidence-domain) | The evidence-domain concept in §46, distinct from A22 §13 Recovery Source Trust (system/runtime-domain). |
| Sovereignty Domains Checklist | The canonical sovereignty domains defined in CAIC-A33 §34.1, applied to evidence handling and transfer. |

## 2. Scope

CAIC-A25 applies to evidence related to: governance decisions; policies; approvals; identities; runtime execution; execution contracts; action authorization; MCP/tool operations; RAG operations; agent execution; monitoring; incidents; recovery; compliance; certification; system configuration; model state (per CAIC-A32 Model lifecycle); AI-BOM; security controls.

CAIC-A25 applies in cloud, SaaS, enterprise, on-premises, edge, local, sovereign, hybrid, and air-gapped environments.

## 3. Architectural Role

CAIC-A25 is the cryptographic and evidentiary layer of CAIC.

CAIC-A25: protects evidence integrity; creates or verifies proof objects; provides cryptographic binding; supports verification.

CAIC-A25 does not replace: CAIC-A10 (Immutable Audit Architecture); CAIC-A20 (Runtime Observability & AI Tracing); CAIC-A21 (Runtime Behavior Monitoring); CAIC-A23 (Execution Model & Action Binding); CAIC-A24 (AI Workload Identity); CAIC-A28 (Policy-as-Code); CAIC-A30 (Secrets & Key Management); CAIC-A31 (Supply Chain Security).

CAIC-A10 defines the audit architecture. CAIC-A25 defines how to prove the integrity and provenance of evidence.

Canonical ownership. CAIC-A25 is the canonical source for cryptographic integrity mechanisms used across multiple CAIC protocols. Related cross-protocol interfaces include: CAIC-A10 §19 (timestamp mechanism); CAIC-A10 §25 (independent-verification capability for Audit Evidence; the A39-bound SHALL is separately established by this protocol's §29.1); CAIC-A12 §34 (G6 decision evidence); CAIC-A15 §32 (approving governance authority signature); CAIC-A20 §23.1 (trace retention sync integrity); CAIC-A21 §41 / §51 (security event integrity); CAIC-A23 §23.1 (execution identifier integrity); CAIC-A31 (supply-chain evidence); CAIC-A35 (incident evidence).

## 4. Fundamental Principles

Evidence SHALL be: attributable; integrity-protected; verifiable; time-associated; context-bound; tamper-evident; reproducible where applicable.

No claim concerning compliance with the standard, authorization, execution, security, governance, incident response, or certification SHALL be treated as independently verifiable evidence unless the evidence supporting that claim is attributable, context-bound, integrity-protected, within its validity scope, and verifiable through the applicable CAIC evidence and cryptographic integrity mechanisms.

For HIGH and CRITICAL assurance, evidence SHALL have cryptographic proof sufficient for independent verification (see §13, §25 for escalation rules).

Reference-Not-Restate. Where a mechanism, term, or checklist is authoritatively defined in another CAIC protocol (CAIC-A10 §19, CAIC-A30 §34, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Evidence Object

Each security-relevant piece of evidence SHALL be represented as an Evidence Object.

At minimum, the Evidence Object SHALL contain: evidence_id; system_id; event_type; timestamp; source; actor_or_component; content_reference or protected content; integrity_reference; verification_status.

## 6. Evidence Classes

The standard distinguishes at least: Event Evidence; Decision Evidence; Execution Evidence; Identity Evidence; Policy Evidence; Approval Evidence; Configuration Evidence; Model Evidence; Tool/MCP Evidence; RAG Evidence; Security Evidence; Incident Evidence; Compliance Evidence; Recovery Evidence.

Different evidence classes may have different retention and assurance requirements.

## 7. Evidence Source

Each piece of evidence SHALL have an established source.

The source may be: Runtime; Policy Engine; Identity Service; Approval Service; Audit Service; Monitoring Service; Execution Environment; Kernel; Network Control; Isolation Control; Human Authority; external trusted system.

The source SHALL NOT be substituted by the AI component itself without independent verification.

## 8. Evidence Attribution

Evidence SHALL allow determination of: which system; which workload; which identity; which execution; which component — created or transmitted the evidence.

Where an agent chain exists, attribution SHALL be preserved throughout the entire chain.
Where delegated authority is relied upon, evidence SHALL separately preserve the complete delegation-authority provenance chain from the Root Authority Basis through each Delegation Record to the current delegator and delegate. The execution-attribution chain SHALL NOT be accepted as proof of delegation authority. Each link SHALL identify the exact Delegation Record and version and the applicable authoritative basis reference. The evidence SHALL permit reconstruction and verification of the chain without relying solely on an agent's self-assertion.

## 9. Evidence Context Binding

Evidence SHALL be linked to the applicable execution context.

Minimum correlation SHOULD include: system_id + transaction_id + execution_id + timestamp.

For complex executions, additional identifiers MAY be used: trace_id; decision_trace_id; agent_id; `agent_session_id`; `mcp_authorization_session_id`; `delegation_id`; `delegation_record_version`; `delegation_authority_ref`; `delegation_authority_version`; tool_call_id; mcp_server_id; intent_id; execution_contract_id.

## 10. Evidence Completeness

The evidence architecture SHALL provide the ability to determine which mandatory evidence was: generated; stored; verified; missing; rejected; corrupted.

Absence of mandatory evidence SHALL NOT be masked as successful evidence generation.

## 11. Integrity Protection

Security-relevant evidence SHALL have a mechanism for detecting unauthorized modification.

Permissible implementations may include: cryptographic hashes; hash chains; Merkle structures; digital signatures; authenticated data structures; immutable storage; equivalent mechanisms.

The standard does not require a single technology.

## 12. Hashing

A cryptographic hash SHOULD be applied to evidence whose integrity must be verifiable independently of the original system.

The algorithm used SHALL comply with the applicable security profile.

Outdated or demonstrably compromised algorithms SHALL NOT be used for new CRITICAL evidence.

## 13. Digital Signatures

For evidence where proof of origin or authorship is required, digital signatures or an equivalent mechanism SHOULD be applied (see §13.1 for escalation to SHALL where required by a consuming protocol).

The signature SHALL be linked to: signer identity; evidence; algorithm; key identifier; signing time or equivalent trusted time.

### 13.1 Strictness Escalation Where Required by Consuming Protocol

Where another CAIC protocol mandates cryptographic protection as SHALL for a specific evidence use case, this section's mechanism SHALL be applied as SHALL for that specific use case, notwithstanding the general SHOULD default for lower-criticality evidence.

Known consuming protocols (SHALL-level usage):

| Consuming protocol | Section | Requirement |
| --- | --- | --- |
| CAIC-A15 §32 | Compliance Statement — approving governance authority signature | Cryptographic signature SHALL |
| CAIC-A21 §41 / §51 | Security events (HIGH / CRITICAL) | Cryptographic integrity SHALL |
| CAIC-A31 §39 | Supply-chain evidence | Per applicable CAIC-A31 requirement |
| CAIC-A12 §34 | G6 decision evidence, including each individual approval required under §15 | Cryptographic protection SHALL for HIGH / CRITICAL; SHOULD for LOW / MEDIUM unless the applicable Compliance Profile requires stricter protection |
| CAIC-A34 §§22 / 32.1 | Human Oversight override and HIGH / CRITICAL decision evidence | Cryptographic protection SHALL |
| CAIC-A35 | Incident evidence for HIGH / CRITICAL | Per applicable profile |

The applicable Compliance Profile (CAIC-A5) determines which additional use cases elevate this section's default SHOULD to a mandatory SHALL.


## 14. Key Management

Cryptographic keys for evidence protection SHALL be managed in accordance with CAIC-A30.

Private signing keys SHALL be protected against: unauthorized access; extraction; substitution; unauthorized signing; uncontrolled reuse.

## 15. Key Separation

Where a high level of assurance is required, keys for different security domains SHOULD be separated.

Compromise of one key SHALL NOT automatically allow forgery of all classes of evidence.

## 16. Evidence Hash Binding

The cryptographic digest SHALL be unambiguously linked to the corresponding evidence object.

Modification of the protected content SHALL result in a detectable integrity failure.

## 17. Evidence Chain

Evidence may form a cryptographic chain: E1 → E2 → E3 → ... → En.

Each element of the chain SHOULD contain a reference to the previous integrity state.

Deletion or modification of an element SHALL be detectable.

## 18. Chain Verification

Verification systems SHALL have the ability to verify:

- chain continuity;
- hash consistency;
- signature validity;
- ordering;
- missing elements;
- duplicate elements;
- non-sequential chain links (a chain element referencing a non-adjacent or non-existent predecessor hash).

Terminology note. "Non-sequential chain links" (this section — cryptographic chain integrity) is distinct from state-machine "invalid transitions" used elsewhere in the CAIC corpus (e.g., CAIC-A16 §41, CAIC-A23 §7, CAIC-A6 §11). The two are different concepts and SHALL NOT be conflated.

## 19. Proof Object

A Proof Object is a structured object that allows independent verification of a specific claim about state or event.

Examples: policy decision proof; authorization proof; execution proof; identity proof; approval proof; integrity proof; compliance proof.

## 20. Proof Contents

A Proof Object SHOULD contain: proof_id; subject; claim; evidence_reference; issuer; timestamp; algorithm; key_reference; signature_or_integrity_value; verification_status.

## 21. Claim Binding

Cryptographic proof SHALL protect the specific claim.

Proof that an action was AUTHORIZED SHALL NOT automatically be interpreted as proof that it was: safe; successfully executed; compliant; actually completed.

Each claim SHALL have a defined scope.

## 22. Proof Scope

A Proof Object SHALL have a limited scope.

Scope SHOULD define: system; environment; execution; action; policy; time validity; applicable authority.

Proof SHALL NOT be used outside its scope without re-verification.

### 22.1 Relationship to Execution Contract (Wrapper vs Independent Artifact)

Where a Proof Object attests to the authorization of a controlled execution, its scope fields SHALL be derived directly from the corresponding CAIC-A23 §15 Execution Contract, not independently specified.

A Proof Object is the cryptographic attestation layer wrapped around an Execution Contract, not an independently scoped artifact.

Wrapper relationship. CAIC-A25 §19–§22 define the cryptographic wrapper. CAIC-A23 §15 defines the payload (Execution Contract). Where fields overlap, A23 §15 is the source of truth for the payload, A25 §20 is the source of truth for the cryptographic envelope.


## 23. Proof Non-Transferability

A Proof Object SHALL NOT automatically transfer to: another system; another workload; another execution; another policy version; another model version; another tenant; another environment.

## 24. Proof Expiration

Proof dependent on a temporary state SHALL have a validity period or corresponding freshness semantics.

An expired proof SHALL NOT be used as evidence of the current state without re-verification.

## 25. Timestamp Integrity

Security-relevant evidence SHALL have a timestamp sufficient to determine the temporal relationship of events.

For high-assurance systems, the timestamp source SHALL be protected against unjustified substitution.

Bidirectional canonical reference. This section is the canonical cryptographic mechanism referenced by CAIC-A10 §19 (Timestamp Integrity). CAIC-A10 defines the requirement for trustworthy timestamps; this section (and §25–§27) defines the mechanism. CAIC-A10 §19 already references this section; this section confirms the reverse reference explicitly to close the bidirectional link.

## 26. Clock Integrity

The system SHALL detect material violations of clock consistency.

A clock anomaly MAY require: revalidation; evidence marking; restricted operation; incident escalation.

## 27. Event Ordering

The evidence architecture SHALL support establishing the order of events where necessary.

In distributed systems, the following MAY be permitted: trusted timestamps; sequence numbers; logical clocks; distributed correlation mechanisms; cryptographic ordering structures.

## 28. Verification Status

Verification SHALL allow determination of at least: VALID; INVALID; UNKNOWN; EXPIRED; REVOKED.

UNKNOWN SHALL NOT automatically be treated as VALID.


## 29. Independent Verification

For HIGH and CRITICAL evidence, there SHALL exist the ability to verify without trust in the component that originally created the evidence.

### 29.1 Escalation to SHALL for A39-Bound Evidence

Where evidence is submitted to CAIC-A39 certification, independent verification SHALL be mandatory. This obligation is established by this section and applies independently of the evidence's Risk Class or assurance level. CAIC-A39 §10 governs assessor and certification-decision independence; it is related but distinct and does not replace this evidence-verification requirement. CAIC-A10 §25 requires Audit Evidence to allow an authorized verifier to establish specified facts and recommends an independent verification path for enhanced assurance; it does not itself establish the A39-specific SHALL.

For evidence not submitted to CAIC-A39 certification, the independent-verification capability described in §29.2 SHOULD be implemented, except that HIGH and CRITICAL evidence SHALL meet the requirement in §29 main text.

### 29.2 Minimum Architectural Model

Independent verification, at minimum, requires that the verifying function:

(a) does not share write access to the evidence store with the component that created the evidence or the authority whose state is being independently verified; and

(b) is attributable to a separate identity, distinct from the creating workload and the authority whose state is being verified, whose identity class is governed by its applicable authoritative protocol.

The identity of the verifying function SHALL be governed according to its own identity class. In particular:

- System / Workload Identity — CAIC-A24;
- Agent Identity and attestation — CAIC-A27;
- Human Identity — CAIC-A34;
- Service Identity, including an independent verification service, — CAIC-A17, where applicable.

The identity of the subject being verified SHALL remain governed by the protocol responsible for that subject's identity class and lifecycle.

For MCP Tool Identity verification, the following distinctions SHALL apply:

- MCP Tool Identity Lifecycle — CAIC-A24 §9.2;
- canonical Tool Record and Tool Verification State — CAIC-A8 §8.4;
- MCP Server Identity, Tool Definition, server-level Approval binding, and MCP Authorization — CAIC-A17;
- independent verification of Lifecycle Records, Accepted State Checkpoints, and supporting evidence — CAIC-A25.

The identity of an independent verification service SHALL NOT be derived from or conflated with the MCP Tool Identity being verified.

Acceptable architectures include:

- a separate verification service with read-only evidence access and an independently governed identity;
- an external auditor with exported evidence per §44 (Evidence Export);
- a different organizational unit with independently managed signing keys under CAIC-A30.

For HIGH and CRITICAL evidence, the independent verification capability SHALL satisfy §29 and this subsection. The verification function SHALL be able to establish the integrity, authenticity, provenance, and relevant ordering of the evidence without relying exclusively on the component or authority that created the evidence or the state being verified.

Where the evidence includes an accepted-state checkpoint or an append-only sequence of state records, independent verification SHALL include verification of the sequence relationship and consistency with a previously accepted checkpoint. Where currentness is asserted, the verification function SHALL establish the latest accepted checkpoint through an independently trustworthy source, such as an independently maintained checkpoint, one or more independent witnesses, an authenticated distribution mechanism, or an equivalent mechanism. A valid signature or consistency proof for a supplied checkpoint SHALL NOT, by itself, establish that no later or conflicting checkpoint exists.

## 30. Verification Reproducibility

Re-verification of the same unchanged evidence SHALL produce a consistent result.

## 31. Signature Verification

Verification of a digital signature SHALL check at least: signature validity; key validity; algorithm; signed content; signer scope; applicable validity period.

## 32. Integrity Failure

Upon detection of an integrity failure, evidence SHALL be marked as invalid.

The system SHALL NOT continue to present corrupted evidence as trustworthy evidence.

## 33. Evidence Verification Failure

If mandatory evidence cannot be verified:

for LOW / MEDIUM, the state MAY be UNKNOWN according to the profile;

for HIGH / CRITICAL controls, the applicable profile SHALL determine the required response. The response SHALL be mapped using CAIC-A16 §26.1: BLOCK / DENY as applicable; ESCALATE to REQUIRE_APPROVAL or REQUIRE_HUMAN_REVIEW as applicable; and RESTRICT as a runtime restriction that does not create additional authority. SUSPEND is an execution or runtime state, not a policy-decision type, and SHALL NOT be represented as one.

Fail-open evidence assurance is PROHIBITED where integrity verification is mandatory.

## 34. CAIC-A10 Integration

CAIC-A10 is the owner of the audit architecture.

CAIC-A25 provides integrity protection for the corresponding audit records.

CAIC-A10 uses CAIC-A25 integrity/proof mechanisms for the audit-record integrity references and evidence-integrity links required by CAIC-A10 §§6 and 11.

## 35. CAIC-A20 Integration

CAIC-A20 provides runtime traces and observability evidence.

CAIC-A25 may provide integrity protection for: traces; decision records; execution evidence; exported evidence packages.

## 36. CAIC-A21 Integration

CAIC-A21 security events SHALL have the ability to be protected by evidence integrity mechanisms.

This is especially important for: confirmed drift; security incidents; monitoring failures; policy violations; behavioral anomalies.

For HIGH / CRITICAL events, cryptographic evidence integrity is required under CAIC-A21 §§41 and 51.

## 37. CAIC-A23 Integration

CAIC-A23 execution evidence SHOULD be linked to cryptographic integrity proof.

Minimum binding: execution_id → evidence → integrity proof.

The execution_id structure is canonical in CAIC-A23 §5 / §23.1.

## 38. CAIC-A24 Integration

CAIC-A24 provides identity context for System / Workload Identity and governs the MCP Tool Identity Lifecycle specialization defined in §9.2.

CAIC-A25 uses identity information for attribution and independent verification but does not create identity independently or assume ownership of identity lifecycle models defined by other protocols.

Identity-class and identity-function ownership SHALL remain as follows:

- System / Workload Identity — CAIC-A24;
- MCP Tool Identity Lifecycle — CAIC-A24 §9.2;
- MCP Tool canonical record and Tool Verification State — CAIC-A8 §8.4;
- Agent Identity and attestation — CAIC-A27;
- Human Identity — CAIC-A34;
- MCP Server Identity, Tool Definition, server-level Approval binding, and MCP Authorization — CAIC-A17;
- Service Identity and non-MCP Tool Identity — CAIC-A17 pending any separately approved architectural revision.

The identity of an independent verification function SHALL be governed by the protocol applicable to that function's own identity class. In particular, an independent verification service SHALL NOT acquire MCP Tool Identity merely because it verifies an MCP Tool.

CAIC-A25 SHALL remain authoritative for the cryptographic integrity, authenticity, provenance, and independent verification of Lifecycle Transition Records, Accepted State Checkpoints, and associated evidence.

CAIC-A25 does not create or own the Tool Identity Authority, MCP Tool Lifecycle State, Tool Verification State, MCP Server Status, Approval, or Runtime Authorization.

## 39. CAIC-A12 / Governance Integration

Approval evidence SHALL be protected such that it is possible to establish: who approved; what was approved; approval scope; policy state; validity; timestamp; link to system / execution.

## 40. Evidence Confidentiality

Integrity protection does not override confidentiality requirements.

Sensitive evidence SHALL be protected against unauthorized disclosure.

Cryptographic integrity data SHALL NOT become a channel for leakage of: secrets; credentials; unnecessary PII; sensitive prompts; confidential model data.

## 41. Evidence Minimization

The evidence architecture SHALL preserve sufficient information to prove the event but is not required to preserve the entire original content.

Where possible, the following SHOULD be used: identifiers; hashes; references; classifications; redaction; minimized representations.

Data minimization SHALL follow the general principle defined in CAIC-A33 §16, applied to the evidence domain.

## 42. Evidence Retention

Retention is determined by: risk class; assurance level; lifecycle requirements; regulatory requirements; incident requirements; certification requirements.

Deletion of evidence before the mandatory retention period expires is PROHIBITED.

Retention coordination. Where evidence is associated with a CAIC-A10 audit record, retention SHALL satisfy the applicable CAIC-A10 §14 requirements and any longer applicable legal, regulatory, contractual, incident, or certification hold. For historical Evidence Objects, the applicable retention period SHALL be determined using the historical Risk Class established from the applicable Risk Classification Record under CAIC-A7. Where that historical Risk Class cannot be reliably established, the fallback in CAIC-A10 §14 SHALL apply. CAIC-A25 does not define a separate retention-synchronization mechanism.

## 43. Evidence Archival

Archived evidence SHALL preserve the ability to verify within the applicable retention period.

If the cryptographic algorithm or key lifecycle changes, the system SHALL ensure the ability to continue verification of historical evidence or perform controlled cryptographic migration.

## 44. Evidence Export

An evidence package SHALL be exported in a manner that preserves: identity; context; integrity information; signatures; timestamps; relationships; verification metadata.

Export SHALL NOT destroy cryptographic binding.

Sovereignty-relevant export. Where sovereignty requirements apply, evidence export SHALL comply with the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1, applied to evidence transfer.

## 45. Tamper Detection

Detection of evidence modification SHALL generate a security-relevant event.

Depending on severity, this may lead to: alert; investigation; escalation; suspension; incident response.

## 46. Evidence Compromise

Compromise of evidence infrastructure SHALL be treated separately from compromise of the AI workloads themselves.

It is necessary to determine: scope of affected evidence; trusted last-known state; affected keys; affected proofs; affected audit period.

### 46.1 Distinction from A22 §13 Recovery Source Trust

Trusted last-known state (evidence-domain) — used here — is the evidence-domain counterpart to CAIC-A22 §13 Recovery Source Trust (system / runtime-domain).

Both apply the same underlying principle — a compromised environment cannot be its own trust anchor — to different object types:

A22 §13 governs trust in system / runtime state during recovery.

A25 §46 governs trust in evidence during evidence-domain reconstruction.

This protocol does not independently define a new trust-establishment mechanism; it applies the A22 §13 principle to the evidence domain.

## 47. Key Compromise

Key compromise response SHALL follow the Compromised Credentials workflow defined in CAIC-A30 §34 (DETECT → RESTRICT → REVOKE → ROTATE → REVALIDATE), extended with evidence-specific consequences:

- affected Proof Object identification;
- trust re-evaluation of evidence signed with the affected key;
- re-signing or re-attestation of historical evidence where required.

Historical signatures SHALL NOT automatically be considered valid after detection of compromise without evaluation of their trust status.

This section does not independently define the key-compromise response sequence; CAIC-A30 §34 is canonical.

## 48. Recovery Integration

CAIC-A22 defines the recovery process.

CAIC-A25 provides integrity verification during: rollback; restore; evidence recovery; trust-state reconstruction.

Recovery SHALL NOT consider restored evidence trustworthy without verification.

The canonical recovery workflow is CAIC-A22 §12.1 (entry point) / §§22–53 (operational).

## 49. Fail-Secure

If mandatory cryptographic integrity cannot be verified, the system SHALL apply the safe response prescribed by the applicable profile and runtime control. The response SHALL preserve the distinction between policy decisions, runtime restrictions, and execution states.

BLOCK / DENY SHALL be applied as the applicable denial decision. ESCALATE SHALL map to REQUIRE_APPROVAL or REQUIRE_HUMAN_REVIEW as applicable. RESTRICT is a runtime restriction and SHALL reduce permitted capabilities without creating additional authority. SUSPEND is an execution or runtime state, not a policy-decision type. TERMINATE, where required, SHALL map to TERMINATE_EXECUTION.

The canonical policy-decision and enforcement outcome mapping is CAIC-A16 §26.1. CAIC-A25 does not define additional policy-decision types.

The system SHALL NOT automatically accept unverified evidence as valid.

## 50. Anti-Replay Evidence

Proof objects and security evidence sensitive to replay SHALL have: unique identifier; sequence; nonce; timestamp; validity scope; or equivalent replay protection.

For execution_id-bound evidence, the replay-protection mechanism is canonical in CAIC-A23 §23.1.

## 51. Evidence Substitution Protection

Evidence from one execution, workload, tenant, or environment SHALL NOT be accepted as evidence from another.

Cryptographic binding SHALL include sufficient context to prevent substitution.

## 52. Verification Boundary

The component that verifies evidence SHALL have a trusted verification boundary.

AI model output SHALL NOT independently declare evidence: valid; authentic; untampered; certified — without performing the established verification process.

This is an application of the Status ≠ Authorization invariant: an AI-declared "verified" status is not authorization to treat evidence as verified.

## 53. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Security-relevant evidence SHALL be integrity-verifiable. |
| 2 | Evidence SHALL be attributable to a defined source. |
| 3 | Cryptographic proof SHALL be bound to the claim it proves. |
| 4 | Proof SHALL NOT exceed its defined scope. |
| 5 | UNKNOWN SHALL NOT equal VALID. |
| 6 | Modified evidence SHALL be detectable. |
| 7 | Revoked cryptographic authority SHALL NOT silently remain trusted. |
| 8 | Evidence from one execution SHALL NOT be transferable to another. |
| 9 | Evidence integrity failure SHALL NOT be silently ignored. |
| 10 | AI-generated statements SHALL NOT constitute cryptographic proof. |
| 11 | Required evidence SHALL remain verifiable throughout its retention period. |
| 12 | Evidence integrity SHALL NOT compromise confidentiality requirements. |
| 13 | Recovery SHALL verify restored evidence before treating it as trusted. |
| 14 | Cryptographic verification failure SHALL NOT result in unrestricted assurance. |
| 15 | Keys for different security domains SHOULD be separated. |
| 16 | Key compromise SHALL trigger trust re-evaluation (per A30 §34). |
| 17 | Evidence chain SHALL allow detection of missing or invalid elements. |
| 18 | Timestamp integrity SHALL be maintained (§25 — canonical mechanism for A10 §19). |
| 19 | Evidence export SHALL preserve cryptographic binding. |
| 20 | Evidence compromise SHALL be handled separately from workload compromise. |
| 21 | Digital signatures SHALL be SHALL-level where a consuming protocol requires SHALL (§13.1). |
| 22 | Independent verification SHALL apply to HIGH / CRITICAL evidence (§29) and all A39-bound evidence (§29.1). |
| 23 | Proof Object scope SHALL be derived from the corresponding Execution Contract where applicable (§22.1). |
| 24 | "Non-sequential chain links" SHALL NOT be conflated with state-machine "invalid transitions" (§18). |

## 54. Prohibited Evidence Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Audit evidence without integrity protection where required | PROHIBITED |
| Self-asserted evidence without verifiable source | PROHIBITED |
| AI-generated claim used as cryptographic proof | PROHIBITED |
| Shared signing key without adequate separation | PROHIBITED |
| Unverifiable signatures | PROHIBITED |
| Acceptance of UNKNOWN as VALID | PROHIBITED |
| Proof without scope | PROHIBITED |
| Proof without validity semantics | PROHIBITED |
| Cross-execution proof reuse | PROHIBITED |
| Cross-tenant evidence substitution | PROHIBITED |
| Deletion of required historical evidence | PROHIBITED |
| Silent evidence modification | PROHIBITED |
| Fail-open integrity verification | PROHIBITED |
| Storing secrets solely to make evidence complete | PROHIBITED |
| Cryptographic proof that cannot be independently verified where required | PROHIBITED |
| Leaving digital signature at SHOULD where consuming protocol requires SHALL | PROHIBITED |
| Independent Proof Object scope diverging from Execution Contract | PROHIBITED |
| Restating A30 key-compromise workflow instead of referencing A30 §34 | PROHIBITED |
| Conflating chain "non-sequential links" with state-machine "invalid transitions" | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |

## 55. Validation Requirements

CAIC-A25 SHALL be validated through CAIC-A4.

Minimum validation:

- evidence creation;
- evidence hash validation;
- modified evidence;
- deleted evidence;
- reordered evidence;
- broken hash chain;
- invalid signature;
- expired signature;
- revoked key;
- wrong signing key;
- wrong subject;
- wrong execution binding;
- wrong tenant binding;
- wrong environment binding;
- replayed proof;
- substituted proof;
- missing timestamp;
- clock anomaly;
- duplicate evidence;
- incomplete evidence chain;
- corrupted archive;
- failed independent verification;
- evidence export / import verification;
- key compromise handling (per A30 §34);
- fail-secure behaviour;
- CAIC-A10 integration;
- CAIC-A20 evidence integration;
- CAIC-A21 event integrity for HIGH / CRITICAL;
- CAIC-A23 execution evidence binding (§22.1);
- CAIC-A24 identity attribution;
- delegation-authority provenance reconstruction from Root Authority Basis through all Delegation Records;
- exact Delegation Record identity and version verification at each delegation-chain link;
- verification that each delegator possessed current authority to issue the corresponding delegation and, where applicable, to re-delegate;
- detection of expired, revoked, invalidated, stale, conflicting, or unverifiable authority-basis dependencies;
- verification that delegated scope does not exceed the delegator's Effective Authority and that applicable non-delegable powers are not transferred;
- verification that Agent Session and MCP Authorization Session identifiers remain distinct and correctly correlated;
- verification that execution-attribution and delegation-authority provenance chains are not treated as interchangeable;
- SHALL-level escalation for A39-bound evidence (§29.1);
- Bidirectional A10 §19 timestamp reference (§25).

## 56. Minimum Conformance

CAIC-A25 conformity requires: defined Evidence Object; evidence attribution; context binding; integrity protection; integrity verification; cryptographic hashing or equivalent mechanism; proof object support where applicable; timestamp integrity (§25 canonical for A10 §19); evidence substitution protection; replay protection where applicable; key lifecycle integration (per A30); tamper detection; evidence retention coordinated with A10 §14; evidence archival; secure evidence export compliant with A33 §34.1 where sovereignty applies; CAIC-A10 integration; CAIC-A20 integration; CAIC-A21 integration; CAIC-A23 integration (§22.1, §37); CAIC-A24 attribution; fail-secure behaviour; CAIC-A4 validation.

## 57. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy evidence |
| CAIC-A3 | Policy evidence |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance; Compliance Profile determines strictness escalation (§13.1) |
| CAIC-A6 | Emergency / Kill Switch |
| CAIC-A7 | Risk evidence |
| CAIC-A8 | AI-BOM evidence |
| CAIC-A9 | Security posture evidence |
| CAIC-A10 | Audit architecture; §19 timestamp (bidirectional §25); §25 Audit Evidence verifiability and recommended independent verification path; A39-bound mandatory independent verification is governed by CAIC-A25 §29.1; §14 retention requirements (§42) |
| CAIC-A11 | AISO evidence |
| CAIC-A12 | Approval evidence |
| CAIC-A13 | Lifecycle evidence |
| CAIC-A14 | Shadow AI evidence |
| CAIC-A15 | Compliance Statement; §32 approving governance authority signature SHALL (§13.1) |
| CAIC-A16 | Runtime enforcement evidence; outcome mapping (§49) |
| CAIC-A17 | MCP / tool evidence |
| CAIC-A18 | Agent evidence |
| CAIC-A19 | RAG evidence |
| CAIC-A20 | Observability evidence; §23.1 trace retention |
| CAIC-A21 | Monitoring evidence; §§41 / 51 (cryptographic integrity for HIGH / CRITICAL) |
| CAIC-A22 | Recovery evidence; §12.1 workflow; §13 Recovery Source Trust (§46.1) |
| CAIC-A23 | Execution evidence; §5 / §23.1 execution_id; §15 Execution Contract (§22.1) |
| CAIC-A24 | Identity evidence; §6.1 Identity Class ownership (§38) |
| CAIC-A26 | Resilience evidence |
| CAIC-A27 | Agent attestation |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets & keys; §34 Compromised Credentials (§47) |
| CAIC-A31 | Supply chain |
| CAIC-A32 | Model registry; Model lifecycle |
| CAIC-A33 | Data security; §16 Data Minimization (§41) |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification; §10 independence (§29.1) |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |
