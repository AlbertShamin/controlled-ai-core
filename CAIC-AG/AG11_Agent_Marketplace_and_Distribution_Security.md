# CAIC-AG11 — Agent Marketplace & Distribution Security

Document: CAIC-AG11 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A8, A12, A27, A31, A39

## 1. Purpose
CAIC-AG11 defines normative requirements for the distribution of agents between organizations — marketplaces, vendor-supplied agents, embedded agents in SaaS, cross-organization sharing.

## 2. Scope
> **Requirement level:** **MUST** · **Applies to:** all (if distribution is used)

AG11 applies to:

agent marketplaces (public and internal);

vendor-supplied agents;

embedded agents within SaaS;

cross-organization agent sharing;

federated agent deployment;

agent packages and their distribution channels.

AG11 applies in all deployment models and for all Agent Classes when its scope conditions are met. Requirements are subject to the explicit applicability thresholds in each section. AG-C1 implementations **SHALL** preserve basic package identity, version, publisher/source attribution, and deployment provenance where distribution is used. For AG-C1, deployment provenance **SHALL** minimally identify the publisher or source, package identity and version, receiving organization or deployment environment, deployment timestamp, and deployment outcome. This baseline record does not require the signed manifest, cryptographic transfer evidence, or full transfer-chain controls specified for AG-C2+. AG-C2+ requirements apply where explicitly stated; enhanced controls apply at the higher thresholds stated below. A higher Agent Class does not make an otherwise inapplicable distribution activity applicable.

If no distribution is used (agent built and deployed inside one organization only), AG11 is not applicable; the AG-C5+ class may still use AG11 concepts for internal package management, but conformance is not required.

## 3. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** all (if distribution is used)

A8 — AI-BOM remains the inventory; AG11 adds marketplace distribution.

A12 — approval; AG11 adds marketplace approval workflow.

A27 — agent identity; AG11 adds cross-organization identity federation.

A31 — supply chain; AG11 integrates for agent distribution.

A39 — certification; AG11 extends scope (AG-S5).

AG11 **SHALL NOT** weaken any A-requirement.

## 4. Definitions
> **Requirement level:** Informative · **Applies to:** all

Agent Package — a versioned distribution artifact consisting of a manifest and immutable references to the agent artifact, Agent BOM, ACM, Access Package, attestations, prompts, and dependencies, together with a detached package signature. The exact required contents depend on the applicable Agent Class and distribution scope.

Publisher — an organization or person publishing an Agent Package.

Marketplace — a distribution channel publishing Agent Packages.

Consumer — an organization deploying an Agent Package.

Agent Provenance Chain — the attributable record of the actual distribution participants and transfers from publisher to consumer; a marketplace is included only when it participates.

Embedded Agent — an agent embedded in a SaaS product that performs actions on behalf of the consumer.

## 5. Agent Package Format
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if distribution)

An Agent Package **SHALL** provide a versioned manifest that binds, at minimum, package_id, package_version, publisher identity, agent_id, agent_version, agent_artifact_digest, and immutable digests or version-pinned references for each artifact required by the applicable verification gate. For AG-C5+ the package **SHALL** additionally include the complete set of Agent BOM, ACM, Access Package, attestation, prompt-artifact, dependency, certification (where applicable), and distribution metadata represented below. The manifest **SHALL** identify the schema version and the exact digest/version of every referenced artifact; mutable tags or unversioned references **SHALL NOT** determine package meaning.

The package **SHALL** be verifiable by the consumer using material contained in the package or obtained from independently trusted sources; mandatory online access to publisher systems **SHALL NOT** be required. If required verification material is unavailable, verification **SHALL** fail closed. The following is an illustrative AG-C5+ manifest shape, not a requirement to include fields that are not applicable:

yaml
agent_package:
  package_id:
  package_version:
  publisher:
    org_id:
    identity_ref:
    signing_key_ref:
  agent:
    agent_id:
    agent_class:
    agent_version:
    agent_artifact_digest:
  agent_bom_ref:
  capability_manifest_ref:
  access_package_ref:
  attestation_refs: []
  prompt_artifacts_ref: []
  dependencies_ref: []
  certification_ref:
    scope:
    certificate_id:
    status:
  distribution:
    allowed_consumers: []
    restrictions: []
    sovereignty_scope:
  schema_version:
  signature_ref:  # detached signature; not included in signed manifest bytes
  signature_algorithm:
  signer_identity:
  signing_key_id:
  signed_at:

The signature object **SHALL** be detached from the canonical manifest bytes to avoid self-referential signing. The manifest digest **SHALL** be calculated over the exact canonical manifest bytes and **SHALL** be recorded externally as verification and provenance metadata; it **SHALL NOT** be embedded in the same manifest bytes it identifies. The detached signature **SHALL** cover those exact canonical manifest bytes. Any digest of a distribution archive or transport container **MAY** be recorded separately, but its scope and byte representation **SHALL** be explicitly identified and **SHALL NOT** be confused with the manifest digest. Required artifacts **SHALL** be retrievable and independently verifiable without relying on mutable publisher-controlled references.

## 6. Signing and Verification
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if distribution)

The publisher **SHALL** sign each Agent Package using a protected key (A30) and an approved signing algorithm. The detached signature **SHALL** cover the canonical manifest and, through immutable digests, every artifact and dependency whose identity or content affects package execution, authority, policy, or verification. This includes the Agent BOM, ACM, Access Package, attestations, applicable prompt artifacts, and dependency lock/reference data.

Canonicalization, digest construction, signature metadata, signer authorization, and verification **SHALL** reuse the deterministic integrity and signature model in **AG2 §7.3**; AG11 **SHALL NOT** define a separate cryptographic scheme. The signed data **SHALL** identify the schema version, issuer/signer, key identifier, package version, and artifact digests.

The consumer **SHALL** verify before deployment, at minimum: signature validity and trust chain; signer authorization and publisher identity (A27); exact package and artifact digests; package/version freshness and anti-rollback status; consumer/tenant scope and distribution restrictions; Agent Class compatibility; required ACM and Access Package constraints; required attestations and dependency integrity; and certification status and sovereignty compatibility where applicable.

Verification failure, unavailable required verification material, expired trust metadata, or an unverifiable signer **SHALL** block deployment and produce AGENT_PACKAGE_REJECTED.

### 6.1 Trust Root
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if distribution)

The package signature **SHALL** be verified against a trust root configured and controlled by the consumer deployment. Marketplace or publisher trust **MAY** supplement but **SHALL NOT** replace the consumer trust root. Trust-root changes, key rotation, and key revocation **SHALL** be authenticated and auditable, consistent with **AG2 §7.3** and A31. Trust-root and signing-key status metadata **SHALL** identify the issuer, a version or monotonically increasing sequence number, issuance time, and validity period, and **SHALL** be authenticated and linked to the previously trusted state. The consumer **SHALL** reject rollback to an older metadata version. Expired or otherwise stale metadata **SHALL NOT** authorize a new deployment. Authenticated cached metadata **MAY** be used offline within its declared validity period; continuous connectivity **SHALL NOT** be required.

## 7. Marketplace Trust Model
> **Requirement level:** **MUST** · **Applies to:** marketplace operators

The marketplace **SHALL** define its trust boundaries and responsibilities. The distribution path **SHALL** represent the actual participants: publisher → [marketplace, if used] → consumer → deployment/runtime. Direct publisher-to-consumer distribution **SHALL** be valid and **SHALL NOT** be treated as missing provenance merely because no marketplace participates.
Marketplace roles:

curation — verification of publisher identity, package signature, basic safety;

catalog — hosting and distribution;

revocation — revoking compromised agents;

transparency — publishing provenance and certification status.

The marketplace **SHALL NOT** be the sole trust anchor. For AG-C2+ distribution, the consumer **SHALL** independently verify the package signature and critical artifacts before deployment, in accordance with §§6 and 9. This cryptographic verification requirement does not apply to AG-C1; AG-C1 consumers remain subject to the baseline source and publisher identification and revocation-status requirements in §§2 and 10.

The marketplace **MAY** perform additional verification, but **SHALL NOT** replace the consumer verification required at the applicable class threshold.


**Informative trust registry guidance:** A marketplace or distribution ecosystem MAY publish issuer and publisher trust information through a centralized, federated or bridged trust registry. Such a registry is a discovery and policy-information mechanism; publication in the registry does not itself make an issuer trusted and does not replace signature validation or the consumer's trust policy. For AG-C2+ distribution, the consumer deployment **SHALL** verify package signatures against its independently configured consumer-controlled trust root under §6.1. This signature-verification requirement does not apply to AG-C1. Where a trust registry is used, it **SHOULD** identify its operator, trust-anchor references, issuer-recognition policy, status/freshness behavior and dispute or correction process. The marketplace **SHALL NOT** become the sole trust anchor by operating or publishing such a registry.

## 8. Distribution Provenance
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if distribution)

An Agent Provenance Chain **SHALL** record the actual transfer path from publisher to consumer. A marketplace **SHALL** be recorded only if it participates. Each participating stage and transfer **SHALL** be attributable and time-bounded. The consumer **SHALL** preserve package identity, publisher identity, package digest, transfer/source information, and relevant verification result in A8 (AI-BOM), with evidence available for audit (A10).

The package identity, publisher identity, manifest digest, and distribution records **SHALL** be maintained as distribution-provenance references associated with the relevant Agent BOM / AI-BOM agent record. They **SHALL NOT** replace or redefine the canonical agent/component identity, agent artifact digest, or supply-chain Trust State governed by CAIC-A8, CAIC-A27, and CAIC-A31. The record **SHALL** preserve the explicit binding between package_id/package_version and manifest digest, the agent identity, and the exact agent_artifact_digest accepted for deployment. Where a distribution-archive or transport-container digest exists, it **SHALL** be recorded separately with its defined scope.

Each recorded transfer **SHALL** identify the participating sender and recipient, transfer source or channel, timestamp, package manifest digest, and transfer outcome. Where a distribution-archive or transport-container digest exists, the transfer record **SHALL** reference it separately. Transfer evidence **SHALL** be attributable and retained under A10.

Provenance **SHALL** include, as applicable:

publisher identity;

marketplace identity, only when a marketplace participates;

publication/transfer timestamp;

package manifest digest (the digest of the exact canonical manifest bytes; any distribution-archive or transport-container digest **SHALL** be separately identified with its own scope);

certification status at publication time, where applicable;

revocation status at consumption time.

## 9. Consumer Verification Gate
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if consuming an agent from a publisher)

Before deployment the consumer **SHALL** perform the Consumer Verification Gate using the exact package version and digests being deployed. The gate **SHALL** verify, where applicable to the package and declared scope:

- package schema/version and immutable package/artifact digests;
- detached signature, consumer-controlled trust root, signer authorization, and publisher identity (A27);
- package status, signing-key status, metadata freshness, and anti-rollback requirements;
- consumer/tenant scope, distribution restrictions, and sovereignty compatibility;
- Agent Class compatibility and the declared agent identity;
- ACM capabilities against consumer policy (A3/A28), including exact ACM version/digest;
- Access Package scope, tenant binding, expiry, and required approval evidence (A12);
- required attestations and prompt-artifact verification under AG10;
- dependency identities and integrity under A31.

A check that is not applicable **SHALL** be explicitly recorded as NOT_APPLICABLE; an unknown, missing, stale, or unverifiable required value **SHALL NOT** be treated as a pass.

Failure of any applicable item → deployment BLOCKED. The result **SHALL** record each check as PASS, FAIL, or NOT_APPLICABLE, with UNKNOWN treated as failure for required checks. The gate and its exact package/version/digest inputs **SHALL** be documented in the consumer Approval Package (A12).

## 10. Marketplace Revocation
> **Requirement level:** **MUST** · **Applies to:** AG-C1+ baseline revocation status (if distribution); AG-C3+ revocation propagation (if distribution); marketplace operators where a marketplace is used

The publisher or marketplace **SHALL** be able to revoke an Agent Package:

revocation reason;

revocation timestamp;

affected versions;

evidence (A10).

Revocation status **SHALL** be made available to consumers through the actual distribution channel, including direct publisher status where no marketplace is used. For AG-C1+, a consumer **SHALL** identify the applicable revocation/status source, assess its authenticity, integrity, and currency using means appropriate to the deployment context, and **SHALL NOT** deploy a package already known to be revoked. Source identification alone **SHALL NOT** be treated as proof that the status information is trustworthy. AG-C1 does not require cryptographically signed revocation-status metadata or the signing-key, version/sequence, and anti-rollback controls specified for AG-C2+.

For AG-C2+, revocation-status metadata used to authorize deployment **SHALL** be authenticated and integrity-protected through cryptographic means, time-bounded, and protected against rollback. For AG-C3+, publishers and marketplaces (where used) **SHALL** provide auditable revocation publication and notification to known consumers where recipient tracking exists; consumers **SHALL** perform status checks at deployment and at a defined, risk-appropriate freshness interval. Continuous internet connectivity **SHALL NOT** be required: authenticated, signed, time-bounded status metadata **MAY** be cached.

For all applicable classes, if status information is absent, cannot be authenticated or otherwise reliably validated under the applicable class requirements, or is too stale to support a reliable deployment decision, new deployment **SHALL** fail closed. Revocation of a package, signing key, certification, and credential **SHALL** be represented as four distinct status types, each with its own scope and effect:

- **Package revocation:** new deployments of affected package versions **SHALL** be blocked. Existing deployments **SHALL** be assessed in light of the revocation reason, affected versions and scope, severity, confidence, and exposure. Revocation alone **SHALL NOT** require automatic termination of every existing instance; containment **SHALL** be proportionate to the identified risk under AG8.
- **Package-signing-key revocation:** this status type concerns a key used to sign the Agent Package manifest or artifacts; it is distinct from a cryptographic identity key or certificate of the agent itself. The consumer **SHALL** assess which signatures, package versions, and deployed instances may be affected, taking account of the reason, effective time, and scope. Where artifact authenticity or integrity cannot be established, affected instances **SHALL** be contained pending reliable revalidation, in accordance with AG8. Routine key rotation or replacement, where the integrity and authenticity of deployed artifacts remain established, **SHALL NOT** by itself require termination of those instances. A package-signing-key revocation record **SHALL** identify the affected key, reason, effective time, and scope of the revocation. Revocation of an agent identity key or certificate, by contrast, **SHALL** be handled under AG3 §4.2 and applicable identity and authority enforcement requirements in AG3 §4.5, with containment determined under AG8.
- **Certification status change:** certification validity, suspension, withdrawal, and revocation **SHALL** be governed by the applicable A39 certification scheme and certificate terms, as specified in AG9 §14; this section does not establish a separate certification lifecycle or withdrawal procedure. Certification status and associated public claims **SHALL** be updated, suspended, or withdrawn as applicable under that scheme, and a certification claim **SHALL NOT** be made while the certificate is suspended, withdrawn, expired, or otherwise invalid. A certification status change alone **SHALL NOT** be treated as evidence of runtime compromise or require automatic termination. Where certification was a condition or material basis for an authorization or approval, that basis **SHALL** be reassessed and affected authority restricted where necessary pending the required decision.
- **Credential revocation:** the affected credential and authority derived from it, including dependent tokens, sessions, and delegation where applicable, **SHALL** be made unusable in accordance with the applicable requirements of AG3 §§4.5, 6.3, and 6.5. This includes the applicable revocation-propagation and status-freshness controls and fail-closed handling specified by AG3; this section does not create a parallel credential-revocation mechanism. The consumer **SHALL** apply the appropriate AG8 containment scope. Termination of the entire agent is not required where the affected authority can be safely and verifiably restricted; a narrower permission or credential revocation MAY be used where supported by the applicable AG3 and AG8 requirements.

These distinctions **SHALL** govern the assessment of deployed instances; they **SHALL NOT** be interpreted as preventing stronger containment where the evidence and risk warrant it. Historical signatures and verification evidence **SHALL** be retained where required for audit and provenance; their continued historical verifiability **SHALL NOT** mean that a revoked key remains trusted or authorize a new deployment of a package signed with that key.

On receiving a revocation, the consumer **SHALL**:

stop new deployments;

evaluate deployed instances (AG8 containment);

initiate reassessment or kill per severity;

preserve evidence.

For AG-C3+ distribution, revocation publication and propagation **SHALL** be auditable. New deployments of revoked package versions **SHALL** be blocked. Existing deployments **SHALL** be assessed under AG8 using severity, confidence, exposure, and revocation reason; containment **SHALL** be proportionate and **SHALL NOT** be replaced by indiscriminate automatic termination. Revocation propagation **SHALL** be auditable; event AGENT_PACKAGE_REVOKED.

## 11. Cross-Organization Agent Identity
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if cross-organization)

For agents performing actions on behalf of a consumer:

publisher identity verified by the consumer;

agent identity (A27) federated between publisher and consumer;

the delegation chain (AG3) reflects the publisher → consumer relationship;

agent authority bounded by consumer policy (A3/A28);

cross-organization trust **SHALL** be explicit, not implicit;

trust boundaries (**A1 §8**) **SHALL** account for the organizational boundary.

A cross-organization agent **SHALL NOT** automatically receive authority from the publisher environment; authority is determined by consumer governance.

### 11.1 Federation Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if cross-organization)

Cross-organization identity federation **SHALL** be explicit, not implicit. Trust boundaries (**A1 §8**) **SHALL** account for the organizational boundary. This requirement **SHALL** be implemented once through §11; this subsection defines the enforcement outcome and does not create a second independent control.

## 12. Embedded Agent Governance
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ baseline; expanded controls AG-C5+ (if embedded agents are used)

For agents embedded in SaaS, the consumer **SHALL** receive sufficient identity and capability information to discover the agent (**AG1 §10**), understand its consequential actions and effective permissions (AG2/AG6), and identify the provider/consumer responsibility split (A38). The consumer **SHALL** be able to prevent embedded consequential actions from bypassing consumer authorization. Where the provider cannot expose a control interface, the integration **SHALL** enforce an equivalent consumer-side restriction or **SHALL NOT** perform those consequential actions. For AG-C5+, the SaaS provider **SHALL** additionally provide the Agent BOM, ACM, Access Package, and expanded governance evidence; consequential embedded agents **SHALL** be represented in the consumer Agent Registry (AG1).

### 12.1 Consumer Visibility
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if embedded)

The consumer **SHALL** receive the identity, capability, and responsibility information specified in §12. This subsection does not duplicate those controls.

## 13. Marketplace Certification Scope
> **Requirement level:** **MUST** · **Applies to:** if AG-S5 is claimed

AG11 introduces AG-S5 — Consumed Agent (extension of **AG9 §4**):

| Scope | What Is Certified | Minimum Requirements |
| --- | --- | --- |
| AG-S5 — Consumed Agent | Agent consumed by consumer, developed by publisher | Core + all Agent Profiles applicable to the certified scope and Agent Class (including, where applicable, AG1–AG11); publisher evidence; consumer verification gate |
For AG-S5:

the publisher **SHALL** provide relevant assurance evidence, certification status and attestation;

the consumer **SHALL** perform the Consumer Verification Gate;

responsibility for governance is shared (publisher — design, consumer — deployment);

certification **SHALL** explicitly indicate the consumer scope.

AG-S5 **SHALL NOT** replace AG-S1 (Product) for the publisher; they complement each other.

## 14. Supply Chain Integration
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ (if distribution)

The Agent Package **SHALL** integrate with A31. Package dependencies (including tools, models, MCP servers, and transitive dependencies) **SHALL** be represented by immutable identity/version/digest data in the Agent BOM and verified under A31. A compromised dependency **SHALL** trigger risk assessment and, where package integrity or safety is affected, package revocation or an equivalent documented containment action.

The Agent Package **SHALL** be subject to A31 supply chain controls like other artifacts.

## 15. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | A distributed package **SHALL** have identifiable publisher/source, package identity/version, and attributable deployment provenance identifying the receiving organization or deployment environment, deployment timestamp, and outcome. | AG-C1+ if distribution |
| 2 | AG-C2+ distributed packages **SHALL** have a signed manifest and immutable artifact bindings. | AG-C2+ if distribution |
| 3 | The consumer **SHALL** verify applicable package controls before deployment. | AG-C2+ if consuming an agent from a publisher |
| 4 | The marketplace **SHALL NOT** be the sole trust anchor or sole source of publisher identity and revocation-status information; consumer-controlled cryptographic trust-root verification applies from AG-C2+. | if marketplace; signature verification AG-C2+ if distribution |
| 5 | Distribution provenance **SHALL** be auditable. | if distribution |
| 6 | A package known to be revoked **SHALL NOT** be deployed. AG-C1+ consumers SHALL establish revocation status from an identified source using validation appropriate to the deployment context; AG-C2+ requires authenticated, integrity-protected, time-bounded, rollback-protected status metadata; enhanced auditable propagation applies from AG-C3+. | AG-C1+ baseline; AG-C2+ authenticated status; AG-C3+ propagation |
| 7 | A cross-organization agent **SHALL** have explicit trust boundaries. | if cross-organization |
| 8 | An embedded agent performing consequential consumer actions **SHALL** be identifiable and subject to consumer authorization. | AG-C2+ if embedded |
| 9 | AG-S5 certification **SHALL** explicitly indicate the consumer scope. | if AG-S5 claimed |
| 10 | The Agent Package **SHALL** integrate with A31. | if distribution |
| 11 | Signature **SHALL** be verified against a consumer-controlled trust root. | AG-C2+ if distribution |
## 16. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Agent Package without signature | PROHIBITED | AG-C2+ if distribution |
| Consumer deployment without verification | PROHIBITED | AG-C2+ if consuming an agent from a publisher |
| Marketplace as sole trust anchor | PROHIBITED | if marketplace |
| Silent revocation | PROHIBITED | if distribution |
| Cross-org trust without explicit boundary | PROHIBITED | if cross-organization |
| Embedded consequential action that bypasses consumer authorization | PROHIBITED | AG-C2+ if embedded |
| AG-S5 without consumer scope | PROHIBITED | if AG-S5 claimed |
| Package dependency without A31 verification | PROHIBITED | if distribution |
| Revoked package deployable | PROHIBITED | if distribution |
| Agent Package without Agent BOM | PROHIBITED | if distribution |
| Signature verified only against marketplace trust | PROHIBITED | AG-C2+ if distribution |
## 17. Requirement Level Summary (AG11)
| Section | Level | Applies To |
| --- | --- | --- |
| §2 Scope | **MUST** | if distribution |
| §5 Agent Package format | **MUST** | AG-C2+ (if distribution) |
| §6 Signing and verification | **MUST** | AG-C2+ (if distribution) |
| §6.1 Trust root | **MUST** | AG-C2+ (if distribution) |
| §7 Marketplace trust model | **MUST** | marketplace operators |
| §8 Distribution provenance | **MUST** | AG-C2+ (if distribution) |
| §9 Consumer Verification Gate | **MUST** | AG-C2+ (if consuming) |
| §10 Marketplace revocation | **MUST** | AG-C1+ baseline; AG-C3+ propagation (if distribution) |
| §11 Cross-organization identity | **MUST** | AG-C2+ (if cross-org) |
| §11.1 Federation enforcement | **MUST** | AG-C2+ (if cross-org) |
| §12 Embedded agent governance | **MUST** | AG-C2+ baseline; expanded controls AG-C5+ (if embedded) |
| §12.1 Consumer visibility | **MUST** | AG-C2+ (if embedded) |
| §13 Marketplace certification scope | **MUST** | if AG-S5 claimed |
| §14 Supply chain integration | **MUST** | AG-C2+ (if distribution) |
## 18. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** all (if distribution is used)

An agent distributed between organizations **SHALL** have identifiable publisher, package identity, version, and attributable provenance. From AG-C2+, the package **SHALL** have a signed manifest with immutable artifact bindings and **SHALL** be independently verified by the consumer against a consumer-controlled trust root before deployment. A marketplace, when used, **SHALL NOT** replace consumer verification. Revocation status **SHALL** be checked and known-revoked packages **SHALL NOT** be deployed; enhanced auditable propagation applies from AG-C3+. Cross-organization trust **SHALL** be explicit. Embedded agents performing consequential actions **SHALL** be identifiable and **SHALL NOT** bypass consumer authorization.
