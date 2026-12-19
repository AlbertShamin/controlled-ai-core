# CAIC-A30 — Secrets & Key Management

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines mandatory requirements for the secure management of secrets and cryptographic keys used by AI systems.

CAIC-A30 governs:

- storage;

- access;

- retrieval;

- use;

- protection;

- rotation;

- revocation;

- expiration;

- recovery;

- compromise handling;

- lifecycle management;

- auditing.

The fundamental principle is:

Secrets SHALL NOT be embedded in source code, uncontrolled configuration, prompts, logs, traces, or other locations not intended for secret management.

### 1.1 Normative Terms

The following terms are used in this protocol with the meanings established in the referenced sections. This section provides references for interpretation and navigation; it does not create independent definitions or supersede canonical definitions established by other CAIC protocols.

| Term | Canonical Reference |
| --- | --- |
| Secret | §5 |
| Cryptographic Key | §6 |
| Secret Lifecycle | §25 |
| Compromised Credentials workflow | §34 |
| `IDENTITY_LIFECYCLE_SYNC_FAILURE` | §25.1 |
| `CONTAINMENT_FAILURE` | §25.1 |

## 2. Scope

CAIC-A30 applies to all secrets and cryptographic keys used by or in support of a CAIC-controlled AI system.

It applies to:

- AI models;

- agents;

- workloads;

- orchestration;

- MCP servers;

- tools;

- RAG infrastructure;

- databases;

- APIs;

- gateways;

- runtime services;

- infrastructure;

- external providers;

- certificates;

- signing systems;

- backup and recovery systems.

CAIC-A30 applies to cloud, SaaS, enterprise, private cloud, on-premise, edge, hybrid, sovereign, and air-gapped deployments.

## 3. Architectural Role

CAIC-A30 is the authoritative CAIC control for the lifecycle and protection of secrets and cryptographic keys.

CAIC-A30 does not determine whether a subject is authorized to perform an operation.

That authority is established through:

- CAIC-A23 — Execution Model & Action Binding;

- CAIC-A24 — AI Workload Identity;

- CAIC-A27 — Agent Identity & Attestation;

- CAIC-A28 — Policy-as-Code Framework.

CAIC-A30 determines how credentials and cryptographic material are protected once authorized use has been established.

Cross-reference. Where a security mechanism in this protocol is a credential-dimension specialization of a general principle owned by another CAIC protocol, this protocol references the canonical owner and states only the credential-specific delta.

## 4. Fundamental Principles

A CAIC implementation SHALL follow these principles:

- Secrets SHALL be centrally managed where technically applicable.

- Secrets SHALL be protected at rest and in transit.

- Secret access SHALL be authenticated and authorized.

- Least privilege SHALL apply.

- Secret access SHALL be attributable.

- Secrets SHALL have lifecycle states.

- Long-lived credentials SHALL be minimized.

- Rotation SHALL be supported.

- Revocation SHALL be supported.

- Expired credentials SHALL NOT be accepted.

- Compromised credentials SHALL be capable of immediate containment.

- Secret values SHALL NOT appear in audit records.

- Secret store failure SHALL NOT result in unrestricted access.

- Cryptographic keys SHALL have defined purposes.

- Keys SHALL NOT be reused across unrelated security purposes without explicit authorization.

## 5. Secret Definition

A secret is any confidential value whose unauthorized disclosure or use could compromise security, authorization, confidentiality, integrity, or availability.

Secrets include, at minimum:

- API keys;

- provider credentials;

- access tokens;

- OAuth credentials;

- service-account credentials;

- database credentials;

- MCP credentials;

- webhook secrets;

- encryption keys;

- signing keys;

- TLS private keys;

- certificates where applicable;

- recovery credentials;

- bootstrap credentials.

The list is not exhaustive.

## 6. Key Definition

A cryptographic key is a cryptographic secret or key material used to provide:

- encryption;

- decryption;

- signing;

- verification;

- key derivation;

- authentication;

- integrity protection;

- secure transport.

Keys SHALL have a defined cryptographic purpose.

## 7. Secret Inventory

The implementation SHALL maintain an inventory of material secrets and cryptographic keys where inventory is technically applicable.

The inventory SHOULD include:

- identifier;

- purpose;

- owner;

- security scope;

- creation time;

- expiration;

- rotation policy;

- status;

- storage location;

- authorized consumers;

- cryptographic algorithm where applicable.

Secret values SHALL NOT be stored in the inventory.

## 8. Secret Ownership

Every material secret SHALL have an accountable owner or responsible authority.

Ownership SHALL define:

- authorized use;

- lifecycle responsibility;

- rotation responsibility;

- revocation authority;

- incident escalation.

Unowned production secrets are PROHIBITED.

## 9. Centralized Secret Management

Secrets SHALL be stored in a dedicated secret-management system where such a system is applicable.

Acceptable implementations MAY include:

- HashiCorp Vault;

- cloud KMS/secret-management services;

- enterprise key-management systems;

- hardware-backed key-management systems;

- equivalent systems providing comparable security controls.

The specific technology SHALL NOT determine CAIC conformance.

## 10. Local Secret Storage

The following SHALL NOT be used as a permanent production secret store:

- source code;

- Git repositories;

- ordinary configuration files;

- unprotected local files;

- database fields without appropriate protection;

- container images;

- publicly accessible object storage.

## 11. Environment Variables

Environment variables SHALL NOT be treated as a permanent secret-management system.

They MAY be used for controlled short-lived credential injection where permitted by the deployment profile.

Secrets SHALL NOT remain exposed through environment configuration longer than necessary.

## 12. Secret Encryption at Rest

Secrets stored persistently SHALL be encrypted at rest.

The cryptographic protection SHALL use algorithms approved by the applicable security profile.

For profiles requiring AES-class encryption, AES-256 or an approved equivalent SHALL be used.

## 13. Encryption in Transit

Secret retrieval and transmission SHALL use authenticated and appropriately protected communication channels.

Plaintext transmission of secrets over uncontrolled networks is PROHIBITED.

## 14. Secret Access Authorization

Secret access SHALL require:

- authenticated subject;

- authorized scope;

- valid secret status;

- valid execution context;

- applicable policy.

Authentication alone SHALL NOT grant access to secrets.

## 15. Least Privilege

A subject SHALL receive only the secrets necessary for its authorized function.

The following are PROHIBITED unless explicitly required and separately controlled:

- full secret-store access;

- unrestricted key-store access;

- access to unrelated tenant secrets;

- access to unrelated provider credentials;

- administrator-level secret privileges for ordinary workloads.

## 16. Secret Scope

Secrets SHALL have an explicit security scope where applicable.

Possible scopes include:

- workload;

- service;

- agent;

- tenant;

- organization;

- environment;

- application;

- provider;

- function;

- system.

A secret SHALL NOT silently cross security scopes.

## 17. Tenant Separation

Tenant-specific secrets SHALL remain tenant-scoped.

A workload belonging to Tenant A SHALL NOT retrieve Tenant B's credentials.

Shared secret infrastructure SHALL preserve tenant authorization boundaries.

CAIC-A29 §33 (Tenant Credential Isolation) remains the authoritative statement of the tenant-dimension constraint. This section states only the credential-mechanism consequence within CAIC-A30.

## 18. Workload Binding

Where technically applicable, secrets SHALL be bound to an authorized workload identity.

For secrets bound to a workload, retrieval SHALL require a valid, verified, and currently active CAIC-A24 Workload Identity. The identity's lifecycle status SHALL be checked at retrieval and re-evaluated during continued use where required by §33.1.

A valid Workload Identity SHALL NOT by itself grant authorization; the applicable authorization and scope checks in §§14–16 SHALL still be satisfied. A workload SHALL NOT obtain secrets bound to another workload.

Secrets used by human or other non-workload subjects SHALL use the applicable authenticated identity and authorization mechanisms.

An unknown, suspended, revoked, retired, or otherwise invalid workload SHALL NOT obtain or use production credentials.

### 18.1 Agent Identity Binding

Where technically applicable, a secret MAY be bound to a specific Agent Identity in addition to, or within, its applicable Workload Identity binding.

An agent-bound secret record SHALL identify:
- the authoritative agent_id;
- the applicable Agent Identity Record reference;
- the authorized secret purpose and scope;
- any required Workload Identity binding;
- the responsible secret owner or authority under §8;
- applicable validity and re-evaluation requirements.

Retrieval and use of an agent-bound secret SHALL require the Agent Identity to be registered and verifiable, its Lifecycle State to be ACTIVE, and all applicable Conditions, Attestation, Trust, workload, authorization, and scope requirements to be satisfied.

An Agent Identity binding SHALL NOT replace a required Workload Identity binding. A Workload Identity SHALL NOT by itself establish the Agent Identity or authorize the agent to retrieve or use the secret.

## 19. Agent Secret Boundaries

AI agents SHALL NOT receive unrestricted access to secret stores.

Agents SHOULD receive:

- narrowly scoped credentials;

- purpose-specific credentials;

- short-lived credentials;

- mediated credentials;

- capability-specific access.

Raw secret retrieval SHOULD be avoided where a mediated operation can provide equivalent functionality.

## 20. MCP Credential Boundaries

MCP credentials SHALL be scoped to the specific:

- MCP server;

- tool identity and applicable Tool Definition/version;

- resource;

- workload;

- tenant;

- operation.

MCP authorization SHALL precede credential use. A credential's association with an MCP Server or its token audience, where applicable, SHALL NOT by itself establish permission to invoke any Tool on that server. Tool-specific scope and authorization SHALL be enforced independently under CAIC-A17.

A credential bound to a specific Tool SHALL NOT be reused for another Tool merely because both Tools are exposed by the same MCP Server. Where a credential is intentionally shared across multiple Tools, its permitted Tool set and operation scope SHALL be explicit, bounded, and independently enforceable.

CAIC-A17 §29 (Credential Boundary) and CAIC-A30 SHALL operate together. CAIC-A17 determines whether the MCP Server, Tool, and requested operation are authorized; CAIC-A30 determines which credential may be used for that authorized scope and how it is stored, rotated, and revoked. Credential validity SHALL NOT substitute for MCP authorization.

## 21. Provider Credentials

Credentials for external AI providers SHALL be individually controlled.

A provider credential SHALL NOT be reused across unrelated security domains solely for operational convenience.

Provider credentials SHOULD be:

- purpose-specific;

- scope-limited;

- rotatable;

- revocable;

- attributable.

## 22. Purpose-Specific Keys

Cryptographic keys SHALL be separated according to security purpose.

Separate keys SHALL be used for:

- application encryption;

- provider credential encryption;

- audit encryption;

- webhook integrity;

- signing;

- transport security;

- backup protection.

A single key SHALL NOT automatically become the universal CAIC key.

Rule boundary. This section defines the enumerated purposes for which key separation is mandatory (unconditional SHALL). The complementary general qualifier for unenumerated purposes is stated in §45 (Key Usage Separation). The evidence-domain specialization is stated in CAIC-A25 §15. None restates the other.

## 23. Key Hierarchy

Implementations MAY use key hierarchies.

A hierarchy MAY include:

- root keys;

- key-encryption keys;

- data-encryption keys;

- signing keys;

- derived keys.

Compromise of a lower-level key SHOULD NOT automatically expose unrelated cryptographic domains.

## 24. Hardware-Backed Key Protection

For high-assurance or critical deployments, cryptographic keys SHOULD be protected using hardware-backed mechanisms where appropriate.

Examples include:

- HSM;

- secure enclave;

- hardware-backed KMS;

- equivalent protected key-storage mechanisms.

## 25. Secret Lifecycle

Secrets SHALL have defined lifecycle states.

Minimum lifecycle:

```text
CREATED → ACTIVE → ROTATION_PENDING → ROTATED → REVOKED / EXPIRED
```

Additional states MAY include:

- SUSPENDED;

- COMPROMISED;

- DESTROYED;

- RECOVERING.

### 25.1 Identity-Lifecycle Synchronization

Where a secret is bound to a workload identity (per §18), the secret's lifecycle SHALL remain synchronized with that identity's lifecycle defined in CAIC-A24 §9:

Identity transition to SUSPENDED → bound secret(s) SHALL immediately cease to be issued or used for new operations and SHALL transition to ROTATION_PENDING at minimum, or SUSPENDED. The suspended workload SHALL NOT retrieve, renew, or use the bound secret until the identity and credential configuration have been successfully revalidated and explicitly reauthorized.

Identity transition to REVOKED → bound secret(s) SHALL transition to REVOKED immediately, not merely EXPIRED. Their issuance and use SHALL cease.

Identity transition to RETIRED → bound secret(s) SHALL transition to DESTROYED subject to applicable data-retention requirements (CAIC-A33).

CAIC-A30 SHALL NOT treat synchronization of bound secrets with the authoritative Workload Identity Lifecycle State as complete while any bound secret remains in a lifecycle state incompatible with that identity state.

Where a secret is bound to an MCP Tool Identity recorded in CAIC-A8 §8.4, its issuance, retrieval, renewal, and use SHALL also remain consistent with the authoritative MCP Tool Identity Lifecycle defined by CAIC-A24 §9.2 and the Tool Verification State recorded in CAIC-A8. CAIC-A30 governs the credential consequences only; it SHALL NOT define or alter the Tool Identity Lifecycle, Tool Verification State, Tool Approval, or MCP authorization.

MCP Tool Identity transition to SUSPENDED → credentials dedicated to that Tool SHALL immediately cease to be issued, renewed, retrieved, or used for new operations and SHALL transition to SUSPENDED or ROTATION_PENDING, as appropriate to the credential's own lifecycle. Where a credential is shared across multiple Tools, use for the affected Tool SHALL be blocked independently without automatically revoking the credential for other Tools whose authorization remains valid. If the implementation cannot reliably enforce that separation, the shared credential SHALL be suspended from use until the separation is restored.

MCP Tool Identity transition to REVOKED → credentials dedicated to that Tool SHALL transition to REVOKED and SHALL cease to be issued, renewed, retrieved, or used. A shared credential SHALL be blocked for the revoked Tool; it SHALL be globally revoked only where the credential itself is revoked, compromised, or no longer valid for any remaining authorized use.

MCP Tool Identity transition to RETIRED → credentials dedicated to that Tool SHALL be withdrawn and destroyed subject to applicable retention requirements. A shared credential SHALL have the retired Tool removed from its permitted Tool scope; it SHALL NOT be destroyed solely because one of its other authorized Tool bindings is retired.

Where the Tool Verification State does not establish a current verified result, credentials SHALL NOT be issued, renewed, retrieved, or used for that Tool until the required verification is restored. This restriction SHALL NOT, by itself, classify the credential as compromised or require global revocation of a credential used by other authorized Tools.

A Tool Lifecycle or Verification State change SHALL NOT itself grant, expand, or restore credential authority. Any resumption of credential use SHALL remain subject to the applicable CAIC-A17 authorization and CAIC-A16 runtime enforcement requirements.

CAIC-A30 SHALL NOT treat credential synchronization as complete for the affected Tool scope while any bound credential remains usable for that Tool in a manner incompatible with its authoritative MCP Tool Identity Lifecycle State.

Failure to synchronize the workload identity, MCP Tool Identity, or corresponding bound-secret lifecycle SHALL trigger `IDENTITY_LIFECYCLE_SYNC_FAILURE` and SHALL be transmitted to CAIC-A21 and recorded by CAIC-A10.

Failure to synchronize an Agent Identity protective hold SHALL trigger `IDENTITY_LIFECYCLE_SYNC_FAILURE` and SHALL be transmitted to CAIC-A21 and recorded by CAIC-A10.

Failure to enforce an Agent Identity protective hold SHALL trigger `CONTAINMENT_FAILURE` and SHALL be transmitted to CAIC-A21 and recorded by CAIC-A10.

The event type SHALL preserve the actual failure semantics. A synchronization failure SHALL NOT be represented as a containment-enforcement failure solely because both occur within the same protective workflow.

**Agent Identity protective hold.**

Where a secret is bound to an Agent Identity under §18.1, any of the following SHALL trigger immediate protective hold for the affected agent-bound secret scope:
- Agent Identity Lifecycle becomes PENDING, SUSPENDED, or REVOKED;
- Agent Identity receives an applicable COMPROMISED, UNKNOWN, EXPIRED, or RESTRICTED Condition;
- the Agent Identity Record becomes NOT_REGISTERED, unverifiable, stale, conflicting, or otherwise fails currentness verification;
- required Attestation becomes PENDING, UNKNOWN, EXPIRED, FAILED, or REVOKED;
- Agent Trust State becomes UNTRUSTED or UNKNOWN, or a restriction makes the secret use impermissible;
- the Agent Identity binding or its authoritative scope changes materially.

During protective hold, issuance, retrieval, renewal, and use of the affected secret SHALL be blocked within the affected scope. Where a secret is shared across multiple independently authorized agents, the implementation SHALL block the affected agent binding without unnecessarily revoking unrelated valid bindings, provided that separation can be reliably enforced. If reliable separation cannot be enforced, the shared secret SHALL be held from use until the separation is restored.

A protective hold SHALL NOT, by itself, change the Secret Lifecycle State to REVOKED, COMPROMISED, SUSPENDED, or another lifecycle state. The secret's Lifecycle State remains governed by this protocol.

The responsible secret owner or authority already designated under §8 SHALL review the hold and determine the applicable Secret Lifecycle or release decision within the authority's scope. The review SHALL have a defined deadline and escalation route under the applicable Deployment Profile or organizational procedure. Expiry of the review deadline SHALL trigger escalation and continued protective hold; it SHALL NOT automatically release the secret.

Release from protective hold SHALL require an attributable decision by the responsible secret owner or authority and successful re-verification of all applicable Agent Identity, Workload Identity, Attestation, Trust, authorization, and scope requirements. Release SHALL NOT automatically restore a prior authorization or session.

## 26. Secret Creation

Secret creation SHALL be controlled and attributable.

Creation SHOULD include:

- secret identifier;

- purpose;

- owner;

- scope;

- creation timestamp;

- intended consumers;

- expiration or rotation policy.

Secret values SHALL NOT be written into audit records.

Cross-protocol reference fields. Where applicable, the secret record SHALL additionally reference:

- owning workload_id (CAIC-A24);

- authorizing tenant_id (CAIC-A29 §5);

- execution_id where the credential is execution-scoped (CAIC-A23).

These references establish context for audit reconstruction (CAIC-A10) and SHALL NOT be used as substitutes for authorization decisions — a reference does not grant authority.

## 27. Secret Retrieval

Secret retrieval SHALL be:

- authenticated;

- authorized;

- scope-limited;

- attributable;

- auditable.

Retrieval SHOULD return only the minimum required secret material.

## 28. Secret Exposure Minimization

Secrets SHALL be exposed only for the minimum time and scope required.

Implementations SHOULD prefer:

- short-lived tokens;

- dynamic credentials;

- ephemeral credentials;

- delegated access;

- credential brokering.

## 29. Secret Rotation

Material long-lived secrets SHALL support rotation.

Rotation SHALL:

- create or activate replacement credentials;

- preserve controlled service continuity where possible;

- revoke old credentials according to policy;

- produce audit evidence;

- prevent unauthorized reuse.

## 30. Rotation Triggers

Rotation SHALL be possible following:

- scheduled expiry;

- suspected compromise;

- confirmed compromise;

- personnel change;

- provider security event;

- policy change;

- infrastructure migration;

- emergency action;

- cryptographic algorithm deprecation.

Critical credentials SHOULD support emergency rotation without requiring normal change windows.

## 31. Zero-Downtime Rotation

Where operational continuity requires it, implementations MAY support overlapping credential validity during controlled rotation.

Overlap SHALL be:

- explicitly bounded;

- authorized;

- auditable;

- limited to the rotation process.

Indefinite dual validity is PROHIBITED.

## 32. Revocation

The implementation SHALL support credential revocation.

Revocation SHALL prevent further authorized use of the revoked credential.

Revocation SHALL be attributable and auditable.

## 33. Expiration

Expired secrets SHALL NOT be accepted for controlled execution.

Expiration SHALL be enforced independently of the AI model.

An AI-generated request SHALL NOT extend a secret's validity.

### 33.1 Continuous Credential Validity

Canonical principle. Credential validity SHALL be treated as a conditional right per the Continuous Authorization principle defined in CAIC-A23 §27–28: a credential valid at issuance SHALL be re-evaluated upon material context change, not treated as valid for its full nominal lifetime regardless of intervening events.

Re-evaluation triggers. CAIC-A30 SHALL re-evaluate credential validity upon at least:

- identity status change of the bound workload (CAIC-A24 §9);

- MCP Tool Identity Lifecycle State change for a Tool to which the credential is bound (CAIC-A24; Tool record and Verification State per CAIC-A8 §8.4);

- change, loss, or inability to establish the current Tool Verification State for a bound MCP Tool (CAIC-A8 §8.4);

- tenant-boundary change (CAIC-A29 §§51–52);

- policy change affecting the credential's authorized scope (CAIC-A28);

- risk escalation (CAIC-A7);

- autonomy change (CAIC-A2);

- CAIC-A21 threat signal;

- security incident (CAIC-A35);

- secret-store integrity failure.
- Agent Identity Lifecycle transition for an agent to which the credential is bound (CAIC-A27 §8);
- addition, removal, or change of an applicable Agent Identity Condition;
- Agent Identity Record version or authority-scope change;
- Attestation State change, expiration, failure, or revocation where the credential's permitted use depends on that Attestation;
- Agent Trust State change or invalidation where the credential's permitted use depends on that Trust Assessment;
- inability to establish current Agent Identity, Attestation, or Trust status.


Rule. A credential that fails continuous re-evaluation SHALL NOT remain ACTIVE; it SHALL transition to ROTATION_PENDING, SUSPENDED, or REVOKED depending on the trigger and applicable policy. CAIC-A30 does not make authorization decisions; it enforces that the current authorization status is continuously reflected in the credential's lifecycle state.

Where a trigger affects only one Agent Identity binding to a shared credential, CAIC-A30 SHALL apply the restriction to that binding where reliable separation is available. If reliable separation is unavailable, the credential SHALL be held from use until the affected and unaffected scopes can be distinguished. A protective hold SHALL NOT automatically redefine the Secret Lifecycle State; §25.1 governs the hold and the responsible secret owner governs any Secret Lifecycle decision.
## 34. Compromised Credentials

A credential suspected or confirmed to be compromised SHALL enter a controlled containment workflow.

The workflow SHALL conform to the state machine defined in §34.1. Each state SHALL have defined entry criteria, required actions, exit criteria, and produced evidence. Failure-path handling is defined in §34.2.

### 34.1 Workflow States

| State | Entry criteria | Required actions | Exit criteria | Evidence (CAIC-A10) |
| --- | --- | --- | --- | --- |
| DETECT | Compromise indicator identified (§42 secret detection, CAIC-A21 signal, or §30 trigger) | Record detection source, timestamp, affected credential_id; notify CAIC-A21 | Indicator classified as suspected OR confirmed; workflow owner assigned | SECRET_COMPROMISED (initial) |
| RESTRICT | Suspected/confirmed compromise; workflow owner assigned | Reduce credential scope: suspend use without full revocation; preserve evidence of in-flight legitimate operations; new grants against the credential SHALL NOT proceed | Either (a) legitimate operations confirmed complete, OR (b) bounded timeout reached (per deployment profile) | SECRET_ACCESS_DENIED, RESTRICT_APPLIED |
| REVOKE | Restriction complete OR compromise confirmed without need for graceful completion | Fully invalidate credential; all authorization checks against it SHALL fail from this point; update Secret Lifecycle state to REVOKED | Confirmed invalidation propagated to all caches, stores, and consumers through the revocation mechanism (§32), including cache invalidation and prevention of cached reuse (§37) | SECRET_REVOKED |
| ROTATE | Credential REVOKED; replacement credentials required | Issue new credential under new secret_id; old secret_id SHALL NOT be reused; propagate to authorized consumers via mediated injection (§38) | Replacement credential ACTIVE and confirmed for all consumers; rotation evidence recorded | SECRET_ROTATED |
| REVALIDATE | Replacement credential ACTIVE | Dependent workloads confirm successful transition; credential-dependent components undergo validation equivalent to applicable CAIC-A22 recovery validation; authorization re-evaluation per §33.1 (Continuous Credential Validity) | All dependent workloads operational on replacement; no residual use of old credential detected | REVALIDATE_COMPLETE |

Each state transition SHALL produce the CAIC-A10 event listed. Only transitions explicitly permitted by the workflow and applicable deployment profile are allowed; an authorization SHALL NOT waive a mandatory containment control. Where compromise is confirmed, REVOKE MAY follow DETECT directly if restriction or graceful completion would only extend exposure. REVOKE is mandatory for a confirmed compromised credential and SHALL NOT be skipped. REVALIDATE is mandatory before credential-dependent operations resume after replacement; it SHALL NOT be skipped or waived.

### 34.2 Failure-Path Handling

Failure at RESTRICT: workflow SHALL escalate directly to REVOKE (no graceful completion) and log the failure context. Operation becomes a CAIC-A21-detected event.

Failure at REVOKE: workflow SHALL escalate to CAIC-A6 Emergency Control and CAIC-A35 Incident Response; classified as a critical failure.

Failure at ROTATE: workflow SHALL escalate to CAIC-A6 Emergency Control; the revoked credential SHALL NOT be reinstated to restore availability.

Failure at REVALIDATE: workflow SHALL NOT declare completion; dependent workloads remain in restricted state until successful revalidation, OR rollback via a separately authorized rotation.

At no point SHALL failure in the workflow result in reinstatement of the compromised credential or in fail-open behavior.

### 34.3 Escalation and Integration

Critical compromise MAY additionally trigger:

- CAIC-A6 emergency control;

- CAIC-A21 detection response;

- CAIC-A35 incident response;

- CAIC-A22 recovery.

The workflow is authoritative for credential containment. Recovery (§49) SHALL NOT bypass it: a revoked-then-restored workload SHALL complete the REVALIDATE state before any credential-dependent operation resumes.

Cross-reference. Emergency-triggered containment (§35) enters this workflow at the ROTATE state, inheriting the DETECT/RESTRICT/REVOKE context from the emergency trigger.

## 35. Emergency Rotation

CAIC-A30 SHALL support emergency rotation for critical credentials where required.

Canonical record structure. Emergency rotation SHALL use the Emergency Override record structure defined in CAIC-A6 §7, extended with credential-specific fields:

- affected_credential_id;

- replacement_credential_id;

- containment_state (per §34.1);

- affected_dependents.

This section does not independently define a parallel emergency-record schema. Fields mandated by CAIC-A6 §7 (authenticated identity, authorization, timestamp, justification, revocation condition) SHALL be present in every emergency-rotation record.

Emergency rotation SHALL additionally:

- be attributable and auditable;

- be capable of invalidating compromised credentials;

- be protected against unauthorized activation;

- enter the Compromised Credentials workflow (§34) at the ROTATE state.

Entry into the ROTATE state under this section SHALL satisfy the ROTATE entry criteria defined in §34.1. The inherited containment context SHALL establish that the REVOKE state has met its exit criteria and SHALL reference the corresponding SECRET_REVOKED Audit Record and its evidence_reference. Emergency authorization SHALL NOT waive or substitute for this prerequisite.

## 36. Secret Store Availability

If the mandatory secret store becomes unavailable, the system SHALL enter a fail-safe state for operations requiring unavailable credentials.

General principle reference. This is the credential-domain instance of the general Fail-Secure principle established in CAIC-A3 §9 and CAIC-A16 §39: unavailability of a mandatory security dependency SHALL NOT be interpreted as permission to bypass it.

The system SHALL NOT automatically fall back to:

- plaintext secrets;

- hard-coded backup credentials;

- embedded credentials;

- unauthenticated access;

- uncontrolled local copies.

Availability pressure (e.g., SLO breach, incident response urgency) SHALL NOT override the fail-secure requirement. Permitted degraded-mode operation, if any, SHALL be predefined by the applicable deployment/risk profile and SHALL NOT weaken mandatory secret controls.

## 37. Credential Caching

Credential caching MAY be used only where explicitly controlled.

Cached credentials SHALL have:

- bounded lifetime;

- protected storage;

- access controls;

- revocation handling;

- tenant/workload scope.

Expired or revoked credentials SHALL NOT remain usable merely because they exist in cache.

A cache-level revocation miss (a revoked credential still served from cache) SHALL be treated as a security event per CAIC-A21.

## 38. Secret Injection

Secret injection into workloads SHOULD minimize exposure.

Injected credentials SHOULD:

- be short-lived;

- be scope-limited;

- avoid persistent filesystem storage;

- avoid appearing in process arguments;

- avoid appearing in logs;

- be removed after use where technically possible.

## 39. Secret in Memory

Implementations SHOULD minimize the lifetime and exposure of secrets in memory.

Where technically feasible, applications SHOULD prevent unnecessary duplication of secret material.

## 40. Logging Protection

Secret values SHALL NOT appear in:

- application logs;

- audit logs;

- error logs;

- debug logs;

- telemetry;

- traces;

- metrics;

- alerts;

- incident reports.

Secret masking SHALL be applied before sensitive data reaches observability systems.

Masking SHALL be verified for completeness (no prefix/suffix leakage, no hash reversal, no accidental inclusion in error context) as part of applicable CAIC-A4 validation.

## 41. Reasoning and Decision Trace Protection

Secrets SHALL NOT be disclosed to or placed into:

- model reasoning;

- decision traces;

- prompts;

- tool explanations;

- agent scratchpads;

- model-visible execution metadata.

No exception based on operational necessity or masking SHALL permit disclosure of secret values to a model or agent. Where an operation requires a secret, the secret SHALL be used through a controlled credential boundary, credential broker, or mediated operation that does not expose the secret value to the model or agent.

Protected internal execution metadata that is not exposed to a model or agent MAY contain a reference to a secret, but SHALL NOT contain the secret value and SHALL remain access-controlled and minimized.

CAIC-A20 SHALL provide applicable masking and minimization for observability boundaries. Where masking cannot be guaranteed, secret-bearing data SHALL NOT enter that boundary.

## 42. Secret Detection

Implementations SHOULD continuously or periodically detect accidental secret exposure.

Detection SHOULD cover:

- source repositories;

- configuration;

- container images;

- logs;

- telemetry;

- artifacts;

- deployment manifests;

- backups.

Detected exposure SHALL trigger the Compromised Credentials workflow (§34) at the DETECT state, and SHALL be escalated to CAIC-A21.

## 43. Certificate Management

Certificates and private keys SHALL be lifecycle-managed.

The implementation SHOULD track:

- issuance;

- validity;

- renewal;

- expiration;

- revocation;

- replacement.

Expired certificates SHALL NOT be silently trusted where validity is required.

## 44. Signing Keys

Signing keys SHALL have controlled:

- generation;

- storage;

- access;

- rotation;

- revocation;

- verification;

destruction.

Signing-key compromise SHALL trigger an appropriate trust-revocation process, entered via the Compromised Credentials workflow (§34) at the DETECT state and escalated per §34.3 (including CAIC-A25 evidence-integrity implications).

## 45. Key Usage Separation

Keys SHALL NOT be reused across unrelated security purposes when such reuse materially increases compromise impact.

Examples (non-exhaustive; see §22 for the detailed enumeration):

- audit integrity keys;

- compliance signing keys;

- application encryption keys;

- provider credential encryption keys.

Rule boundary. This section provides the general qualifier for unenumerated purposes (SHALL NOT reuse across unrelated purposes where reuse materially increases compromise impact). The enumerated purposes requiring unconditional separation are defined in §22. The evidence-domain specialization is defined in CAIC-A25 §15. §22's enumerated SHALLs stand independently of §45's materiality qualifier; §45 covers cases not enumerated in §22.

## 46. Key Access Control

Privileged cryptographic-key operations SHALL require explicit authorization.

Operations include:

- key creation;

- export where permitted;

- activation;

- rotation;

- revocation;

- destruction;

- policy modification.

Key material SHOULD remain non-exportable where the applicable security architecture supports this.

## 47. Key Destruction

Keys SHALL be capable of controlled destruction when no longer required.

Destruction SHALL be:

- authorized;

- attributable;

- auditable;

- consistent with retention and recovery requirements.

## 48. Backup

Backup of secrets and keys SHALL preserve:

- confidentiality;

- integrity;

- access control;

- lifecycle state;

- recovery authorization.

A backup SHALL NOT become a second uncontrolled secret store.

Backup access SHALL be audited.

## 49. Recovery

Recovery SHALL NOT restore:

- revoked credentials;

- expired credentials;

- compromised credentials;

- unauthorized key versions.

Restored secrets SHALL undergo validity and integrity verification before reuse.

Where the recovered component relies on a credential that was previously subject to the Compromised Credentials workflow (§34), recovery SHALL NOT declare the component operational until the workflow has reached the REVALIDATE state (§34.1) for the replacement credential.

## 50. Sovereignty and Key Control

Canonical owner. The canonical sovereignty domains are defined in CAIC-A33 §34.1. This section states only the credential-domain application.

Where sovereignty requirements apply, the implementation SHALL preserve applicable control over the credential-domain instances of those domains:

- key location;

- secret storage location;

- key administration;

- provider access;

- backup location;

- recovery authority;

- cryptographic operations.

External service providers SHALL NOT automatically receive unrestricted access to tenant-controlled key material.

## 51. External Secret Stores

External secret-management systems MAY be used.

The integration SHALL preserve requirements of the standard for:

- authentication;

- authorization;

- encryption;

- scope;

- audit;

- rotation;

- revocation;

- availability;

- sovereignty where applicable.

Vendor-specific implementation SHALL NOT weaken the normative CAIC control.

## 52. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Secrets SHALL NOT be embedded in source code. |
| 2 | Secrets SHALL NOT be permanently stored in plaintext. |
| 3 | Secret access SHALL require authentication and authorization. |
| 4 | Identity SHALL NOT by itself grant secret access. |
| 5 | Least privilege SHALL apply to secret access. |
| 6 | Secrets SHALL have defined lifecycle states. |
| 7 | Expired secrets SHALL NOT be accepted. |
| 8 | Revoked secrets SHALL NOT be accepted. |
| 9 | Compromised credentials SHALL be replaceable. |
| 10 | Critical credentials SHALL support emergency rotation where required. |
| 11 | Secret values SHALL NOT enter audit or observability records. |
| 12 | Secret-store failure SHALL NOT produce unrestricted access. |
| 13 | Recovery SHALL NOT restore revoked or compromised credentials. |
| 14 | Tenant boundaries SHALL apply to tenant-scoped secrets. |
| 15 | Agent authority SHALL NOT imply unrestricted secret access. |
| 16 | Cryptographic keys SHALL have controlled purpose and lifecycle. |
| 17 | Key compromise SHALL be capable of triggering trust revocation. |
| 18 | Backup SHALL NOT create an uncontrolled secret store. |
| 19 | Cryptographic material SHALL remain within its authorized security scope. |
| 20 | AI-generated content SHALL NOT create, expand, rotate, revoke, or authorize credentials without an independently authorized control path. |
| 21 | No secret-management mechanism SHALL bypass CAIC identity, policy, authorization, or runtime controls. |
| 22 | Compromised-credential containment SHALL complete the full workflow (§34) without reinstating the compromised credential on any failure path. |
| 23 | Credential validity SHALL be continuously re-evaluated (§33.1); nominal lifetime SHALL NOT substitute for continuous authorization. |
| 24 | Secret lifecycle SHALL remain synchronized with bound identity lifecycle (§25.1). |
| 25 | Credentials bound to an MCP Tool SHALL not be issued or used contrary to that Tool's current Lifecycle State or Verification State; shared credentials SHALL preserve unaffected authorized Tool scopes (§25.1). |

## 53. Prohibited Secrets Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Secret in source code | PROHIBITED |
| Secret in Git repository | PROHIBITED |
| Secret in plaintext configuration | PROHIBITED |
| Permanent plaintext environment secret | PROHIBITED |
| Uncontrolled local secret store | PROHIBITED |
| One universal secret for unrelated purposes | PROHIBITED |
| Long-lived credential without rotation | PROHIBITED |
| Secret in logs | PROHIBITED |
| Secret in telemetry | PROHIBITED |
| Secret in reasoning/decision traces | PROHIBITED |
| Expired secret accepted | PROHIBITED |
| Revoked secret accepted | PROHIBITED |
| No revocation mechanism | PROHIBITED |
| No emergency rotation for critical credentials where required | PROHIBITED |
| Fail-open on secret-store failure | PROHIBITED |
| Hard-coded backup credential | PROHIBITED |
| Cross-tenant credential access | PROHIBITED |
| Unrestricted agent access to secret store | PROHIBITED |
| Recovery of compromised credential without revalidation | PROHIBITED |
| Uncontrolled key reuse where materially unsafe | PROHIBITED |
| Reinstatement of compromised credential on containment failure | PROHIBITED |
| Skipping mandatory REVOKE or REVALIDATE controls in the Compromised Credentials workflow | PROHIBITED |
| Declaring containment complete without REVALIDATE evidence | PROHIBITED |
| Nominal-lifetime credential validity without continuous re-evaluation | PROHIBITED |

## 54. Required Audit Events

CAIC-A10 SHALL receive, as applicable:

- `SECRET_ACCESS`

- `SECRET_ACCESS_DENIED`

- `SECRET_CREATED`

- `SECRET_ROTATED`

- `SECRET_REVOKED`

- `SECRET_EXPIRED`

- `SECRET_COMPROMISED`

- `RESTRICT_APPLIED`

- `REVALIDATE_COMPLETE`

- `CONTAINMENT_FAILURE`

- `KEY_CREATED`

- `KEY_ROTATED`

- `KEY_REVOKED`

- `KEY_EXPIRED`

- `CERTIFICATE_EXPIRED`

- `CREDENTIAL_COMPROMISED`

- `EMERGENCY_ROTATION`

- `SECRET_STORE_FAILURE`

- `KEY_ACCESS_DENIED`

- `CREDENTIAL_VALIDITY_REEVALUATED`

- `IDENTITY_LIFECYCLE_SYNC_FAILURE`

- `IDENTITY_LIFECYCLE_SYNC_FAILURE_SCOPE_UPDATE`

For `IDENTITY_LIFECYCLE_SYNC_FAILURE` and `CONTAINMENT_FAILURE` events arising under §25.1, the event record SHALL include:

- `event_id`;
- `event_type`;
- `timestamp`;
- `trace_id`;
- `identity_type`;
- `identity_record_ref`;
- the applicable identity lifecycle state or condition;
- `failure_stage`;
- `affected_scope`;
- `evidence_reference`;
- `failure_reason`.

The combination of `identity_type`, `failure_stage`, and `event_type` SHALL be one of the following valid combinations:

| identity_type | failure_stage | event_type | containment_context |
| --- | --- | --- | --- |
| WORKLOAD_IDENTITY | IDENTITY_LIFECYCLE_SYNC | IDENTITY_LIFECYCLE_SYNC_FAILURE | Not applicable |
| MCP_TOOL_IDENTITY | IDENTITY_LIFECYCLE_SYNC | IDENTITY_LIFECYCLE_SYNC_FAILURE | Not applicable |
| AGENT_IDENTITY | PROTECTIVE_HOLD_SYNC | IDENTITY_LIFECYCLE_SYNC_FAILURE | Not applicable |
| AGENT_IDENTITY | PROTECTIVE_HOLD_ENFORCEMENT | CONTAINMENT_FAILURE | agent_identity_protective_hold |

An event record that does not match one of these four combinations SHALL NOT be emitted as a §25.1 event.

For events transmitted to CAIC-A21 under §25.1, `containment_context` SHALL be present only for `CONTAINMENT_FAILURE` arising from Agent Identity protective hold enforcement. Its value SHALL be `agent_identity_protective_hold`.

The `credential_containment` context SHALL NOT be used in events transmitted to CAIC-A21 under §25.1. It remains applicable to the Compromised Credentials workflow under §34.2 and SHALL NOT be inferred as a §25.1 notification obligation.

For Agent Identity protective hold synchronization or enforcement failures, `affected_secret_refs` and `affected_secret_refs_status` SHALL both be present.

`affected_secret_refs` SHALL be an array of references to affected agent-bound secret records. It SHALL NOT contain secret values.

`affected_secret_refs_status` SHALL be one of:

- `COMPLETE` — the enumerated set in this record represents the complete set of affected agent-bound secret records within the affected scope, based on the evidence available at the time of record creation;
- `PARTIAL` — at least one affected secret record is identified, but the complete affected set has not been established;
- `UNAVAILABLE` — no individual affected secret record identifier can be established.

An empty `affected_secret_refs` array SHALL NOT, by itself, establish that no secrets are affected.

Where `affected_secret_refs_status` is `COMPLETE`, `evidence_reference` SHALL resolve to a CAIC-A10 evidence record supporting the determination that the enumerated `affected_secret_refs` represent the complete set of affected agent-bound secret records within the affected scope. The supporting evidence SHALL identify the assessed scope, the enumeration basis, and the basis for determining completeness.

Where such supporting evidence is absent or insufficient, `affected_secret_refs_status` SHALL NOT be `COMPLETE` and SHALL be `PARTIAL` or `UNAVAILABLE`, as applicable.

`COMPLETE` SHALL NOT be established solely on the basis of enumeration of currently identifiable references.

`execution_id` SHALL be included only where an actual Controlled Execution exists. It SHALL be absent where no corresponding Controlled Execution exists, in accordance with CAIC-A10 §6.

Secret values SHALL NEVER be included in these events.

### Follow-up Evidence Records for Agent Identity Protective Hold Synchronization Failures

The original `IDENTITY_LIFECYCLE_SYNC_FAILURE` event with `identity_type = AGENT_IDENTITY` and `failure_stage = PROTECTIVE_HOLD_SYNC`, and any subsequent follow-up records defined below, SHALL be immutable CAIC-A10 Audit Records.

Subsequent determination that the affected agent-bound secret set differs from a previous determination SHALL be recorded as a separate CAIC-A10 Audit Record with `event_type = IDENTITY_LIFECYCLE_SYNC_FAILURE_SCOPE_UPDATE`.

Each follow-up record SHALL reference the original failure event via `source_failure_event_id`.

The original failure event SHALL be treated as version `0`; the field `scope_update_version` SHALL be absent in the original event.

Each follow-up record SHALL carry a `scope_update_version` that SHALL be a monotonically increasing positive integer for the same `source_failure_event_id`, starting at `1`.

Duplicate `scope_update_version` values for the same `source_failure_event_id` SHALL be treated as a data-integrity failure.

Each follow-up record SHALL:

- contain an `affected_secret_refs` array representing the cumulative set of known-affected agent-bound secret records as of the record's creation;
- contain an `affected_secret_refs_status` reflecting the current assessment status at the time of the follow-up record;
- contain `affected_scope` representing the affected scope at the time of the follow-up record;
- preserve `identity_record_ref`, `failure_stage`, and `trace_id` from the original event unless a documented reason for divergence is recorded in `failure_reason`;
- record its own `event_id`, `timestamp`, and `evidence_reference`;
- record the reason for the follow-up determination in `failure_reason`;
- where `affected_scope` differs from the immediately preceding snapshot, include `scope_change_reason` with one of `INITIAL_SCOPE_INCORRECT`, `ADDITIONAL_EVIDENCE_AVAILABLE`, or `SCOPE_REFINEMENT`.

The `affected_secret_refs` array in any record SHALL represent the cumulative snapshot at the time of that record; it SHALL NOT be interpreted as a delta from a previous record.

`affected_scope` SHALL be represented either as a reference to an authoritative CAIC-A10 scope record, or as an enumerated set of scope identifiers drawn from a documented scope vocabulary. Free-text descriptions alone SHALL NOT constitute valid `affected_scope`.

`no_longer_affected_secret_refs` SHALL be present in a follow-up record where any reference present in the `affected_secret_refs` of the immediately preceding snapshot is determined, in this record, not to be affected.

`no_longer_affected_secret_refs` SHALL contain only references that were present in the `affected_secret_refs` of the immediately preceding snapshot and that are not present in the current snapshot's `affected_secret_refs`. Narrowing of `affected_scope` alone SHALL NOT cause a reference to appear in `no_longer_affected_secret_refs` unless that reference was previously in `affected_secret_refs` and is now omitted.

A transition from `COMPLETE` in a previous record to `PARTIAL` or `UNAVAILABLE` in a follow-up record SHALL be permitted where the previous completeness determination is subsequently found to be incorrect or insufficient. The follow-up record SHALL document the reason in `failure_reason`. The previous `COMPLETE` record SHALL remain unmodified. The reversion SHALL supersede the prior determination for reconstruction purposes only.

Reconstruction of the current affected set SHALL use the record with the highest `scope_update_version` for the given `source_failure_event_id`, as the authoritative snapshot. If no follow-up record exists, the original event SHALL be authoritative.

The absence of follow-up records SHALL be interpreted as "no recorded change in the affected set," not as "no change has occurred."

A follow-up record whose `source_failure_event_id` cannot be resolved to an existing CAIC-A10 Audit Record with `event_type = IDENTITY_LIFECYCLE_SYNC_FAILURE`, `identity_type = AGENT_IDENTITY`, and `failure_stage = PROTECTIVE_HOLD_SYNC` SHALL be treated as a schema-validation failure.

Follow-up records are CAIC-A10-only. Transmission to CAIC-A21 or to any other protocol SHALL follow that protocol's own requirements and SHALL NOT be inferred from §25.1.

This follow-up contract SHALL NOT apply to `CONTAINMENT_FAILURE` events or to any `IDENTITY_LIFECYCLE_SYNC_FAILURE` event with `identity_type` other than `AGENT_IDENTITY` or `failure_stage` other than `PROTECTIVE_HOLD_SYNC`.

Events from the Compromised Credentials workflow (§34.1) SHALL include the workflow state, evidence reference, and correlation trace_id (per CAIC-A20) allowing reconstruction of the full containment sequence.

## 55. Validation Requirements

CAIC-A30 SHALL be validated through CAIC-A4 and applicable deployment-specific tests.

Minimum validation SHALL include:

- secret in source code → FAIL;

- plaintext permanent secret storage → FAIL;

- unauthorized secret access → BLOCK;

- authorized access → ALLOW within scope;

- secret access → CAIC-A10 audit event;

- expired secret → BLOCK;

- revoked secret → BLOCK;

- emergency rotation → SUCCESS with A6 §7 record;

- compromised credential → full containment workflow (§34);

- secret in logs → FAIL;

- secret in traces → FAIL;

- secret-store outage → FAIL-SAFE;

- hard-coded fallback credential → FAIL;

- agent unrestricted secret-store access → BLOCK;

- cross-tenant secret access → BLOCK;

- privileged key access → audit;

- signing-key compromise → revocation workflow;

- recovery of revoked credential → BLOCK;

- expired certificate → BLOCK where validity is required;

- unauthorized key destruction → BLOCK;

- containment workflow: RESTRICT failure → auto-escalation to REVOKE;

- containment workflow: ROTATE failure → CAIC-A6 escalation; credential NOT reinstated;

- containment workflow: REVALIDATE incomplete → state not declared complete;

- identity SUSPENDED → bound secret ROTATION_PENDING;

- identity REVOKED → bound secret REVOKED;

- MCP Tool Identity SUSPENDED → dedicated bound credential suspended or placed in ROTATION_PENDING; shared credential blocked for that Tool without unjustified global revocation;

- MCP Tool Identity REVOKED → dedicated bound credential REVOKED; shared credential blocked for that Tool;

- MCP Tool Identity RETIRED → dedicated bound credential withdrawn and destroyed subject to retention; retired Tool removed from shared credential scope;

- MCP Tool Verification State not current/verified → credential use for that Tool BLOCKED without automatically classifying the credential as compromised;

- MCP Tool Identity or Verification State change → cached credential use for the affected Tool re-evaluated before the next operation;

- continuous re-evaluation: policy change → credential re-evaluated per §33.1;

- continuous re-evaluation: tenant-boundary change → credential re-evaluated;

- audit completeness for full containment sequence (trace correlation across DETECT→REVALIDATE).

## 56. Evidence Requirements

Security-relevant evidence SHOULD demonstrate:

- secret-store configuration;

- access-control configuration;

- rotation configuration;

- revocation capability;

- expiration enforcement;

- key-management configuration;

- audit records;

- secret masking;

- emergency rotation;

- compromise handling (full containment sequence per §34.1);

- recovery validation;

- identity-lifecycle synchronization evidence (§25.1);

- MCP Tool Identity-to-credential binding and scope records, including evidence of suspension, revocation, retirement, and shared-credential isolation where applicable (§§20, 25.1);

- continuous validity re-evaluation records (§33.1).

Evidence SHALL NOT expose the protected secret or private key material. Evidence integrity SHALL follow CAIC-A10 and CAIC-A25.

## 57. Minimum Conformance

A CAIC implementation claiming CAIC-A30 conformance SHALL:

- maintain appropriate secret inventory;

- define secret ownership;

- provide protected secret storage;

- encrypt secrets at rest;

- protect secret transmission;

- enforce authentication and authorization;

- enforce least privilege;

- maintain scope separation;

- support secret lifecycle management;

- support rotation;

- support revocation;

- enforce expiration;

- enforce continuous credential validity (§33.1);

- maintain identity-lifecycle synchronization (§25.1);

- support the full Compromised Credentials workflow (§34);

- support compromise response;

- protect secrets from logs and telemetry;

- protect agent credential boundaries;

- protect tenant credentials;

- protect cryptographic keys;

- support certificate lifecycle management where applicable;

- support backup and recovery controls;

- implement fail-safe secret-store failure behavior;

- audit security-relevant secret/key events;

- integrate with CAIC-A6 (emergency), CAIC-A23, CAIC-A24, CAIC-A28, and applicable runtime controls;

- pass applicable CAIC-A4 validation scenarios.

Failure of a mandatory control SHALL result in NON_COMPLIANT unless an explicitly applicable CAIC exception mechanism permits otherwise.
