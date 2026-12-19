# CAIC-A27 — Agent Identity & Attestation

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A27 defines requirements for establishing, verifying, maintaining, and revoking the identity and attestation state of AI agents operating within a CAIC-controlled environment.

The objective is to ensure that a controlled AI agent is: uniquely identifiable; attributable to an authorized origin; bound to an approved artifact where applicable; cryptographically verifiable where required; subject to an appropriate attestation state; evaluated within an explicit trust boundary.

CAIC-A27 establishes agent trust. It does not independently grant execution authority.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Agent Identity Record | Authoritative record for an Agent Identity (§6). |
| Agent Identity Authority | Formally designated organizational authority responsible for Agent Identity Lifecycle and Conditions within its recorded scope. |
| Attestation Level | One of Levels 0–4 defined in §16; minimum mapping in §16.1. |
| Attestation State | State of an attestation record (§19); determined by the Attestation Authority. |
| Attestation Authority | Authority responsible for issuing, validating, maintaining, and revoking attestation evidence within its recorded scope. |
| Agent Trust State | Trust assessment state (§21); determined by the Trust Authority. |
| Trust Authority | Authority responsible for Agent Trust assessments and Trust State transitions within its recorded scope. |
| NOT_REGISTERED | Absence of an authoritative Agent Identity Record for the asserted agent identity. Not an Agent Identity state. |
| VERIFICATION_FAILURE | Consumer-side inability to establish validity, integrity, currentness, or applicability of an authoritative record. Not an Agent Identity state. |
| Sovereignty Domains Checklist | Canonical ten sovereignty domains (CAIC-A33 §34.1). |

## 2. Scope

CAIC-A27 applies to: autonomous AI agents; semi-autonomous agents; sub-agents; agent orchestrators; agent workers; multi-agent systems; externally supplied agents; locally deployed agents; cloud, on-premises, edge, hybrid, and air-gapped agents.

CAIC-A27 is technology-independent.

## 3. Architectural Role

CAIC-A27 defines the Agent/Sub-Agent Identity Lifecycle, Agent Identity Conditions, Attestation State requirements, and Agent Trust State requirements.

CAIC-A24 remains authoritative for System and Workload Identity. CAIC-A27 is authoritative for Agent and Sub-Agent Identity. The two identity domains are related through explicit binding, but neither identity lifecycle is a specialization or automatic state projection of the other.

```text
CAIC-A24 — System / Workload Identity
                 |
          explicit binding
                 |
CAIC-A27 — Agent Identity Lifecycle and Conditions
                 |
       +---------+----------+
       |                    |
CAIC-A27 Attestation   CAIC-A27 Agent Trust
       |                    |
       +---------+----------+
                 |
CAIC-A23 — immutable Execution Context
                 |
CAIC-A16 — Runtime verification and enforcement
```

CAIC-A27 does not independently grant execution authority. CAIC-A23 defines the execution-binding model and CAIC-A16 verifies and enforces authorization at runtime.

## 4. Fundamental Principles

The standard SHALL apply the following principles:

Identity MUST be unique and attributable.

Identity MUST NOT equal authorization.

Attestation MUST NOT equal authorization.

A valid signature MUST NOT independently authorize execution.

Unknown trust state MUST NOT be treated as trusted.

Material changes MUST trigger revalidation.

Agent identity MUST NOT be transferable.

Delegation MUST NOT amplify authority.

Trust MUST be revocable.

Trust decisions MUST be auditable.

Reference-Not-Restate — Where a term, scale, or mechanism is authoritatively defined in another CAIC protocol (CAIC-A23 §23.1, CAIC-A24 §9, CAIC-A31 §5, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Agent Identity

Every controlled AI agent SHALL have a unique agent identity within its applicable trust domain.

The identity SHALL distinguish the agent from: other agents; workloads; users; model instances; external services; parent or orchestrator agents.

Anonymous controlled agents SHALL NOT receive controlled execution authority.

## 6. Agent Identity Record

An Agent Identity Record SHALL be maintained by the Agent Identity Authority for each registered Agent Identity.

The authoritative Agent Identity Record SHALL contain, at minimum:
- agent_id — unique, stable identifier;
- agent_type;
- identity_authority — reference to the currently effective Agent Identity Authority;
- identity_authority_scope — the scope within which that authority may act;
- identity_record_version — monotonically increasing version for this agent_id;
- identity_schema_version — version of the canonical Agent Identity Record schema used to interpret this record;
- lifecycle_state — one of the Lifecycle values in §8;
- conditions — zero or more Conditions in §8;
- issued_at;
- identity_origin or provenance reference sufficient to establish identity origin.

Where applicable, the record SHOULD contain: agent_version; agent_digest; identity_issuer; workload_id; runtime_id; parent_agent_id; orchestrator_id; identity_expires_at; policy, deployment-scope, and evidence references.

The Agent Identity Record SHALL NOT serve as the authoritative Attestation Record or Trust Assessment Record. Attestation State and Agent Trust State SHALL remain separately attributable to their respective authorities and records.

Implementations MAY use another representation provided the mandatory information and authoritative distinctions remain available and independently verifiable.

The identity_record_version SHALL increase monotonically for each agent_id whenever the authoritative record changes in an authorization-relevant manner. A version SHALL NOT be reset or reused. A change of authority, authority scope, or record location SHALL NOT create a new identity version sequence or erase prior provenance.

An agent_id whose identity has been revoked SHALL NOT be reassigned to another agent.

## 7. Identity Registration

An agent SHALL be registered before receiving controlled authority.

Registration SHALL establish an authoritative Agent Identity Record and identify:
- the agent_id;
- the Agent Identity Authority and its scope;
- identity origin and available provenance;
- agent type and applicable artifact/version;
- applicable workload and runtime bindings;
- Lifecycle State and any applicable Conditions;
- evidence and policy references required for the intended scope.

The following SHALL be distinguished:
1. NOT_REGISTERED: no authoritative Agent Identity Record exists for the asserted agent_id.
2. UNKNOWN Condition: an authoritative Agent Identity Record exists, but the Agent Identity Authority has recorded the Condition UNKNOWN.
3. VERIFICATION_FAILURE: a consuming component cannot establish validity, integrity, currentness, or applicability of the authoritative record.

These terms SHALL NOT be treated as interchangeable or mapped silently to one another.

NOT_REGISTERED, an applicable UNKNOWN Condition, or VERIFICATION_FAILURE SHALL prevent the affected Controlled Action. A consumer SHALL NOT create, infer, or self-assign an Agent Identity Record to resolve any of these conditions.

### 7.1 Migration

Existing Agent Identity records SHALL be migrated only after the authoritative domain and semantics of each legacy field and state have been established.

Migration SHALL be controlled by the formally appointed Agent Identity Authority. The authority SHALL:
- identify the authoritative source and owner of each legacy record;
- preserve the original record, source identifier, timestamps, provenance, and evidence references;
- classify each legacy value according to its actual authoritative domain;
- map only values whose meaning and authority can be established;
- preserve unresolved, NULL, ambiguous, conflicting, or unsupported values as unresolved;
- preserve Attestation State and Agent Trust State as separate domains and SHALL NOT convert them into Agent Identity Lifecycle States or Conditions;
- preserve FAILED Attestation as an Attestation State and SHALL NOT convert it into the Agent Identity Condition COMPROMISED;
- preserve revoked identity history and SHALL NOT create a replacement agent_id to bypass a revocation or unresolved state.

A legacy value SHALL NOT be mapped to ACTIVE solely because the agent was previously deployed, previously executed successfully, or was recorded as active in a non-authoritative inventory.

A legacy value SHALL NOT be mapped to REVOKED, COMPROMISED, or another Condition without evidence that the source value represented that domain and decision.

Where the authoritative domain, meaning, provenance, or current state cannot be established, the record SHALL remain unresolved and the affected Controlled Actions SHALL be blocked until verification and migration are completed.

Migration SHALL preserve the original record and its historical attribution. It SHALL NOT silently overwrite, normalize away, or discard the legacy source.

Each migration SHALL produce an attributable migration record or Audit Record under CAIC-A10. The migration evidence SHALL identify, as applicable:
- the migration identifier and migration execution time;
- the source system, source record identifier, and source record integrity reference;
- the original source schema/version and the resulting identity_schema_version;
- the Agent Identity Authority and authority scope responsible for the migration;
- the mapping rule or mapping specification and its version;
- each material field/state mapping performed and its authoritative basis;
- each unresolved, NULL, ambiguous, conflicting, unsupported, or rejected legacy value;
- the resulting Agent Identity Record reference and identity_record_version;
- the decision, rationale, and attributable reviewer/approver where required by the applicable governance arrangements.

Migration evidence SHALL preserve the source-to-result relationship and SHALL be protected against unauthorized modification in accordance with CAIC-A10 and CAIC-A25. The migration record SHALL NOT replace the canonical Agent Identity Record, create a second Agent Identity registry, or become an alternative state authority.

A migration SHALL NOT be considered complete for a record where required source provenance, mapping basis, resulting schema version, or integrity-protected migration evidence is missing or unverifiable. The affected Controlled Actions SHALL remain blocked until the record is reconciled and validly migrated.

## 8. Identity Status

### 8.1 Independent State Dimensions

Agent Identity SHALL be represented through four independent dimensions:
1. Agent Identity Lifecycle — lifecycle of the Agent Identity Record.
2. Agent Identity Conditions — conditions applicable to that identity.
3. Attestation State — state of attestation evidence under §19.
4. Agent Trust State — trust assessment under §21.

These dimensions SHALL remain distinct. A value in one dimension SHALL NOT be silently converted into, substituted for, or treated as a value in another dimension.

### 8.2 Identity Ownership Boundary with CAIC-A24

CAIC-A24 is authoritative for System and Workload Identity Lifecycle.

CAIC-A27 is authoritative for Agent and Sub-Agent Identity Lifecycle and Conditions.

The Agent Identity Lifecycle is not a specialization of the Workload Identity Lifecycle. The Agent Identity Record is not a Workload Identity Record or an Attestation Record.

The relationship between an Agent Identity and a Workload Identity SHALL be established through an explicit, verifiable binding. A transition in one identity domain SHALL NOT automatically cause a transition in the other domain.

Workload routing fields, including workload identity, tenant, environment, and deployment-instance routing attributes, remain governed by CAIC-A24. Agent identity attributes and Conditions remain governed by CAIC-A27. Attestation and Trust remain separately governed by §§17–21.

### 8.3 Agent Identity Lifecycle

The Agent Identity Lifecycle SHALL use the following states: PENDING, ACTIVE, SUSPENDED, REVOKED.

Only ACTIVE permits consideration for controlled execution, and only when all other applicable Conditions, Attestation, Trust, authorization, and runtime requirements are satisfied.

REVOKED is terminal. No transition out of REVOKED is permitted. A revoked agent_id SHALL NOT be reused.

Minimum permitted transitions:
- PENDING → ACTIVE, SUSPENDED, REVOKED
- ACTIVE → SUSPENDED, REVOKED
- SUSPENDED → ACTIVE, REVOKED
- REVOKED → None

Each Lifecycle transition SHALL be authorized by the Agent Identity Authority, attributable, supported by a recorded basis, and reflected in an incremented identity_record_version. Each transition SHALL be made visible for security monitoring and SHALL have an attributable CAIC-A10 Audit Record protected in accordance with CAIC-A25. The minimum transition record SHALL identify the `identity_record_ref`, `identity_record_version`, previous and resulting Lifecycle States, the Agent Identity Authority, the decision reason, effective timestamp, and evidence reference. The record SHALL preserve the transition history; a later transition SHALL NOT overwrite an earlier record.

The specific event type, envelope, and delivery mechanism for security monitoring SHALL be defined as part of the CAIC-A21 Security Events Registry (§41).

This Section establishes the state-transition visibility obligation and the minimum audit record content. The audit record maintained through CAIC-A10 preserves the attributable evidence of the transition.

A transition from SUSPENDED to ACTIVE SHALL require a documented resolution of the suspension basis and confirmation that the identity is eligible for reactivation. Reactivation SHALL NOT by itself restore Trust, Attestation, credentials, sessions, or prior authorization.

### 8.4 Agent Identity Conditions

The Agent Identity Conditions are: RESTRICTED, EXPIRED, COMPROMISED, UNKNOWN.

Conditions are independent of Lifecycle State. More than one Condition MAY apply concurrently.

Conditions MAY apply while the Lifecycle State is PENDING, ACTIVE, or SUSPENDED. Conditions SHALL NOT be discarded merely because the Lifecycle State changes.

RESTRICTED SHALL identify or resolve to the restriction scope and the Controlled Actions affected.

EXPIRED SHALL indicate that the applicable Agent Identity validity period has ended. Expiration SHALL be evaluated using the authoritative time requirements in §37.2 and the applicable Deployment Profile.

COMPROMISED SHALL trigger immediate blocking of subsequent affected Controlled Actions under CAIC-A16. Runtime enforcement SHALL NOT wait for a later Attestation Authority or Trust Authority decision.

UNKNOWN SHALL be recorded by the Agent Identity Authority where the status or relevant identity facts are unknown. It SHALL NOT be used as a substitute for NOT_REGISTERED or consumer-side VERIFICATION_FAILURE.

Conditions SHALL be removed or changed only by the Agent Identity Authority within its formally assigned scope, with an attributable decision and evidence. Each addition, removal, or change of an Agent Identity Condition SHALL be made visible for security monitoring and SHALL have an attributable CAIC-A10 Audit Record protected in accordance with CAIC-A25. The minimum record SHALL identify the `identity_record_ref`, `identity_record_version`, previous and resulting Condition set, the Agent Identity Authority, the decision reason, effective timestamp, and evidence reference. The record SHALL preserve the Condition history; a later change SHALL NOT overwrite an earlier record.

The specific event type, envelope, and delivery mechanism for security monitoring SHALL be defined as part of the CAIC-A21 Security Events Registry (§41).

This Section establishes the state-transition visibility obligation and the minimum audit record content. The audit record maintained through CAIC-A10 preserves the attributable evidence of the transition.

Removal of COMPROMISED SHALL NOT by itself restore Attestation State, Agent Trust State, credentials, sessions, dependent-agent status, or prior authorization.

Where the Lifecycle State is REVOKED, Conditions and subsequent findings SHALL remain available for historical attribution. Such findings SHALL NOT restore operational effect or reopen the revoked identity.

### 8.5 Agent Identity Authority

Each Agent Identity scope SHALL have one formally designated, currently effective Agent Identity Authority.

The appointing authority SHALL be a competent organizational function designated under the organization's governance arrangements. The appointment SHALL identify:
- the authority function and accountable person or organizational unit;
- the exact scope of authority;
- the effective period or effective time;
- the designated backup or alternate authority;
- escalation route where the primary and backup are unavailable or conflicted;
- the process for recording appointment, replacement, suspension, or withdrawal.

An AISO appointment SHALL NOT, by itself, confer Agent Identity Authority. The AISO MAY hold this role only where expressly appointed within the relevant scope.

The primary authority, backup, and escalation route SHALL be attributable. A backup or escalation function SHALL act only within its formally assigned authority and scope.

The Agent Identity Authority owns only Agent Identity Lifecycle and Conditions. It SHALL NOT determine Attestation State or Agent Trust State unless separately and explicitly appointed to those independent roles. Where one person or unit holds more than one authority role, each decision SHALL remain separately attributable and made under the relevant role and scope.

If no valid Agent Identity Authority can be established for the affected scope, no new registration, migration, Lifecycle transition, or Condition removal requiring that authority SHALL be treated as valid. Affected Controlled Actions SHALL remain blocked.

## 9. Identity Uniqueness

An identity collision SHALL be detected and SHALL NOT result in silent identity merging.

Two distinct agents MUST NOT intentionally operate under the same security identity unless the architecture explicitly defines them as a single controlled workload.

Detection mechanism. Identity collision detection for agents SHALL be implemented via CAIC-A21 (per the pattern established in CAIC-A24 §32), extending the A21 detection category with agent-specific collision signals.

## 10. Agent Provenance

The standard SHALL maintain sufficient provenance to establish the origin of a controlled agent.

Provenance SHOULD include, where applicable: source; publisher; artifact; release; version; digest; build reference; deployment authority.

Unknown or unverifiable provenance SHALL reduce trust and MAY prohibit execution.

Artifact identity fields SHALL follow the identity model defined in CAIC-A31 §6–§11 (Component Identification, Version Identity, Artifact Digest Binding).

## 11. Artifact Binding

Where an agent is represented by a software artifact, its identity SHOULD be bound to the approved artifact.

Cryptographic digest binding SHOULD be used for HIGH and CRITICAL systems where technically feasible.

A material mismatch between registered and running artifacts SHALL invalidate or downgrade the applicable trust state until revalidated.

## 12. Version Binding

An agent identity SHALL be associated with an approved version or version policy.

An unauthorized version change SHALL trigger revalidation.

A new version SHALL NOT automatically inherit the trust state of a previous version where the change is security-relevant.

## 13. Agent Signing

An agent MAY use cryptographic signing for: identity assertions; messages; manifests; execution requests; attestations; security-relevant claims.

Where signing is used, the signature SHALL be bound to the applicable agent identity.

Cryptographic protection of evidence SHALL follow CAIC-A25 where applicable. Any SHALL-level escalation under CAIC-A25 §13.1 applies only to the specific evidence use case for which the consuming protocol establishes that requirement; it does not establish a general signing requirement for agents.

## 14. Signature Verification

A CAIC implementation using signed agent assertions SHALL verify, as applicable: signature validity; signing-key trust; key status; expiration; revocation; claim scope; freshness; identity binding.

Invalid, expired, or revoked signatures SHALL NOT be trusted.

## 15. Attestation

Attestation SHALL provide verifiable evidence concerning the identity or state of an agent and/or its execution environment.

Attestation MAY establish: artifact identity; software integrity; runtime state; configuration state; deployment state; platform integrity; security-control state.

The required attestation strength SHALL be determined by risk and applicable CAIC policy (see §16.1 for the minimum-level mapping).

## 16. Attestation Levels

| Level | Description |
| --- | --- |
| Level 0 — Identity Assertion | Logical identity is asserted. |
| Level 1 — Cryptographic Attestation | Identity is supported by cryptographic evidence. |
| Level 2 — Artifact Attestation | Identity is bound to an approved artifact or digest. |
| Level 3 — Runtime Attestation | Identity and artifact are additionally bound to runtime state. |
| Level 4 — Platform-Assured Attestation | Attestation is supported by a trusted platform or hardware-backed mechanism where available. |

### 16.1 Minimum Attestation Level by Autonomy and Risk Class

The minimum required attestation level for authorization SHALL be determined by the MAX of the applicable Risk Class and Pre-Execution Assessed Autonomy under CAIC-A2 §10.1. The assessed autonomy value SHALL be bound to the requested execution path and its Execution Context. Effective Autonomy is an actual-execution measure and SHALL NOT be substituted for the pre-execution value when determining the initial authorization requirement:

| Factor | Minimum Attestation Level |
| --- | --- |
| Risk Class = LOW AND Pre-Execution Assessed Autonomy = L0 | Level 0 (Identity Assertion) |
| Risk Class = MEDIUM OR Pre-Execution Assessed Autonomy = L2 | Level 1 (Cryptographic) |
| Risk Class = HIGH OR Pre-Execution Assessed Autonomy = L3 | Level 2 (Artifact) |
| Risk Class = CRITICAL OR Pre-Execution Assessed Autonomy = L4 | Level 3 (Runtime) |
| Lethal Trifecta present (per CAIC-A2 §20) OR Pre-Execution Assessed Autonomy = L5 OR sovereignty-critical CRITICAL | Level 4 (Platform-Assured) |
MAX() principle. Where factors indicate different minimum levels, the higher SHALL apply (consistent with the CAIC-A7 §5 highest-factor-wins principle).


Runtime reassessment. Where a material change to the requested or delegated execution path increases the applicable attestation requirement, CAIC-A16 SHALL prevent the affected Controlled Action until the required attestation level and authorization conditions have been verified. Runtime evidence indicating a material autonomy change SHALL trigger reassessment under CAIC-A2/A16/A23; the initial attestation requirement SHALL NOT be treated as permanently sufficient.

Compliance Profile and organization-level adjustment. A stricter Compliance Profile MAY require a higher level for any Risk Class / Pre-Execution Assessed Autonomy combination. The organization MAY also revise an internally established attestation minimum, including a stricter Compliance Profile minimum, for a specific agent and execution scope and MAY authorize a level below the default level in the table above, provided that:

1. the adjustment is permitted by the applicable law, external mandatory requirements, and the applicable Compliance Profile's governing rules;
2. the decision is based on a documented, current assessment of the agent's capabilities, execution scope, data and tool access, threat exposure, Risk Class, Pre-Execution Assessed Autonomy, and residual risk;
3. any necessary compensating controls and resulting restrictions are defined and verified;
4. the decision is approved by the AISO only where the AISO has the relevant delegated authority under CAIC-A11 §21; otherwise, it is approved by the competent governance authority;
5. the adjustment is specific to the identified agent, execution path, and scope, is attributable, time-bounded, reviewable, and revocable, and is recorded through the canonical Exception Object under CAIC-A3 §§43.1–43.3.

Such an adjustment SHALL NOT authorize a level or configuration that waives, removes, bypasses, or renders ineffective a mandatory critical security control as defined in CAIC-A4 §39.1, or that violates an applicable legal or other non-waivable requirement. It SHALL NOT alter the default CAIC baseline for other agents or execution scopes. The adjustment and its compensating controls SHALL be reassessed when the agent's capabilities, execution path, access, threat exposure, Risk Class, or Pre-Execution Assessed Autonomy materially changes.

An AISO appointment alone SHALL NOT confer authority to approve an adjustment outside the AISO's formally assigned scope.

## 17. Attestation Evidence

Attestation records SHOULD contain: attestation_id; agent_id; artifact reference or digest where applicable; runtime reference; attestation method; attestation authority; result; timestamp; expiration; evidence reference.

Each Attestation Record relied upon to satisfy an authorization requirement SHALL identify `attestation_level`, using one of the levels defined in §16. The recorded level SHALL represent the level actually established by the Attestation Authority within its verified authority scope, based on the applicable evidence and assessment. A level claimed by the agent, Attester, provider, or other subject of attestation SHALL NOT, by itself, establish the recorded `attestation_level`. Where the Attestation Authority cannot establish the level, the record SHALL NOT be treated as satisfying a required attestation level.

Security-relevant attestation evidence SHALL be protected against unauthorized modification.

### 17.1 Attestation Authority Requirements

The attestation_authority issuing attestation evidence SHALL itself be:

- authenticated (per CAIC-A24);
- authorized within a defined authority scope applicable to the attestation being issued;
- attributable (per CAIC-A10);
- independent from the component being attested, for Level 3–4 attestation (consistent with CAIC-A25 §29 Independent Verification principles).

An attestation issued by an unverified or self-referential authority SHALL NOT elevate trust state above CONDITIONALLY_TRUSTED, regardless of the nominal attestation level claimed.

An attestation issued by an unauthenticated, unauthorized, out-of-scope, unverified, or self-referential Attestation Authority SHALL NOT be sufficient evidence for the Trust Authority to establish an Agent Trust State above CONDITIONALLY_TRUSTED.

The Attestation Authority determines the validity and state of attestation evidence within its scope. It does not determine or modify the Agent Trust State. The Trust Authority SHALL independently evaluate the attestation evidence and its authority before relying on it in a Trust Assessment.

## 18. Attestation Freshness

Attestation SHALL have a defined validity period.

Expired attestation SHALL NOT remain implicitly valid.

HIGH and CRITICAL deployments SHOULD use periodic or continuous attestation where technically feasible.

## 19. Attestation States

Minimum attestation states: VALID; PENDING; EXPIRED; FAILED; REVOKED; UNKNOWN.

UNKNOWN, EXPIRED, FAILED, and REVOKED SHALL NOT be interpreted as VALID.


## 20. Trust Establishment

Trust SHALL be established through explicit policy using applicable evidence.

Trust MAY consider: identity; provenance; artifact integrity; signature; attestation; environment; authorization context; security state; behavioral signals; policy state.

No single positive signal SHALL override a mandatory CAIC control.

### 20.1 Trust Authority

Each Agent Trust Assessment SHALL be attributable to a formally designated Trust Authority acting within a documented scope.

The Trust Authority SHALL be distinct in function from the Agent Identity Authority and Attestation Authority. One person or unit MAY hold more than one appointment, but the authority, scope, decision basis, and record for each function SHALL remain distinct and attributable.

The Trust Authority SHALL evaluate the applicable Agent Identity Record, Conditions, Attestation State, artifact and provenance evidence, environment, execution scope, and other relevant evidence.

A Trust Assessment SHALL NOT override a blocking Agent Identity Condition, invalid Attestation State, or mandatory CAIC control.

The Trust Authority SHALL maintain a defined basis and validity period for each Trust Assessment. Trust Assessment changes SHALL be attributable and preserved.

## 21. Trust States

Minimum trust states: TRUSTED; CONDITIONALLY_TRUSTED; RESTRICTED; UNTRUSTED; UNKNOWN.

Trust state SHALL be attributable and SHALL have a defined basis.

### 21.1 Agent Trust State Scale

The linear Agent Trust State scale used by CAIC-A27 is:

UNKNOWN → UNTRUSTED → CONDITIONALLY_TRUSTED → TRUSTED

RESTRICTED is an agent-specific lateral state.

This scale is specific to CAIC-A27 and is not a shared enum with CAIC-A19 Source Trust State or CAIC-A31 Supply Chain Trust State.

CAIC-A19 §6 defines a composite retrieval decision state. CAIC-A31 §5 defines artifact-provenance trust. Where agent trust depends on artifact provenance, CAIC-A27 SHALL preserve and evaluate the applicable CAIC-A31 Trust State without redefining it.

### 21.2 Trust Revocation and Authority

Agent Trust State SHALL be determined and changed only by the Trust Authority within its formally assigned scope.

A Trust Revocation decision SHALL result in the Agent Trust State UNTRUSTED for the affected scope. REVOKED SHALL NOT be introduced as an additional Agent Trust State.

Trust Revocation SHALL NOT, by itself, change the Agent Identity Lifecycle State or Agent Identity Conditions. Any required Agent Identity Lifecycle or Condition decision remains with the Agent Identity Authority.

An Attestation Authority decision SHALL NOT directly change Agent Trust State. The Trust Authority SHALL evaluate the effect of an Attestation State change on the Trust Assessment.

The absence, unavailability, or unverifiability of the Trust Authority SHALL NOT cause a previous Trust Assessment to be treated as current where its validity cannot be established. The affected Controlled Action SHALL be blocked where the Trust Assessment is required.

## 22. Trust Expiration

Trust SHALL NOT be indefinite.

Trust MAY expire due to: identity expiration; attestation expiration; artifact change; policy expiration; runtime change; security incident; compromise; behavioral anomaly.

Expired trust SHALL require revalidation.

When the validity period of a Trust Assessment expires, that assessment SHALL cease to be current and SHALL NOT support a TRUSTED or CONDITIONALLY_TRUSTED authorization result.

Until a new, valid Trust Assessment is issued by the Trust Authority, a consumer SHALL treat the effective Agent Trust State for authorization purposes as UNKNOWN and SHALL block any affected Controlled Action that requires a current Agent Trust Assessment.

This consumer-side UNKNOWN result SHALL NOT silently rewrite the historical Trust Assessment or independently change the authoritative Agent Trust State record. The Trust Authority remains responsible for recording any resulting Trust Assessment or Agent Trust State decision within its scope.

## 23. Identity–Workload Binding

The agent identity SHALL be associated with the applicable CAIC-A24 workload identity.

The binding SHALL allow CAIC to establish:

```text
Agent → Workload → Runtime
```
An agent MUST NOT silently assume another workload's identity.

CAIC-A27 SHALL NOT duplicate CAIC-A24's workload identity lifecycle controls.

Field ownership. See §8.1 for the workload-level vs attestation-level field boundary.

## 24. Identity–Execution Binding

Agent identity SHALL be available to CAIC-A23 when determining execution context.

The execution context SHOULD bind: agent identity; workload identity; execution identity; intent; execution contract; applicable trust state.

Identity mismatch SHALL cause revalidation or blocking.

## 25. Orchestrator Identity

Every orchestrator participating in controlled agent execution SHALL have an independently identifiable security identity.

An orchestrator MUST NOT impersonate a subordinate agent.

## 26. Parent–Child Agent Relationship

Where an agent creates or controls another agent, the relationship SHALL be explicitly represented.

The relationship SHOULD identify: parent agent; child agent; delegation scope; creation time; expiration; applicable policy.

## 27. Sub-Agent Identity

Every controlled sub-agent SHALL have an identity distinguishable from its parent.

Sub-agent creation SHALL be subject to applicable limits concerning: authorization; depth; quantity; lifetime; resources; delegation scope.

## 28. Multi-Agent Trust

Trust SHALL be evaluated per agent.

Trust in one agent MUST NOT automatically establish trust in: another agent; a peer; a child; a parent; an external agent.

Cross-agent communication SHALL remain subject to applicable authorization and runtime controls.

### 28.1 Trust vs Composite Autonomy — Independent Dimensions

Trust state (this protocol) and Composite Autonomy (CAIC-A16 §17.1 formula, enforced by CAIC-A18 §17) are independent dimensions:

| Dimension | Protocol | Question |
| --- | --- | --- |
| Trust | CAIC-A27 | "Is this agent's identity, provenance, and integrity sufficiently established?" |
| Composite Autonomy | CAIC-A16 §17.1 / CAIC-A18 §17 | "What is the maximum effective autonomy across the orchestration chain?" |
A TRUSTED agent may have low effective autonomy (e.g., a fully attested but read-only agent). Conversely, a high-autonomy agent's trust state must be independently established; high autonomy does not imply trust, and trust does not imply high autonomy.

Neither dimension SHALL be inferred from the other.


## 29. Delegation Trust Boundary

Delegation SHALL preserve the identity of both delegator and delegate.

A delegated identity SHALL remain attributable to: the original authority; the delegating agent; the receiving agent; the applicable scope.

Delegation MUST NOT obscure the authority chain.


## 30. Authority Non-Amplification

Delegation SHALL NOT increase authority.

The effective authority of a child agent SHALL NOT exceed the authority delegated by its parent or the maximum authority permitted by CAIC governance.

CAIC-A27 establishes this as a trust invariant; CAIC-A23 enforces execution authority. The Composite Authority boundary is addressed by CAIC-A16 §31 and the applicable autonomy/authority model in CAIC-A2 §18. CAIC-A18 §30A separately governs aggregate execution, resource, concurrency, capability and impact controls.

## 31. Identity Non-Transferability

An agent identity SHALL NOT be transferred to another agent.

Credentials, signing identities, attestations, or identity assertions belonging to one agent MUST NOT be reused to represent another agent.

## 32. Replay Protection

Where authentication, signing, or attestation messages may be replayed, the standard SHALL require appropriate freshness mechanisms.

Mechanisms MAY include: nonce; timestamp; sequence number; challenge-response; session binding; expiration.

### 32.1 Execution-Level Replay Protection

Where replay protection applies to agent execution actions (not merely authentication messages), the canonical execution identifier defined in CAIC-A23 §23.1 SHALL be used.

This protocol's §32 lists the general freshness mechanisms. CAIC-A23 §23.1 provides the canonical execution-identifier structure for action-level replay protection (UUID within tenant scope, bound to execution_id, checked against duplicate-execution registry).

The two mechanisms are complementary:

§32 — message-level freshness (nonce, timestamp, challenge);

§32.1 / A23 §23.1 — action-level replay protection (execution identifier).

## 33. Material Agent Changes

Material changes SHALL trigger trust revalidation.

Examples include: agent artifact; version; model; security-relevant configuration; tool set; permissions; parent agent; runtime environment; autonomy level; network scope.

The applicable neighboring CAIC protocol SHALL determine the required authorization or security response.

## 34. Trust Revalidation

Revalidation SHALL verify the conditions that originally established trust.

Revalidation SHALL be required after applicable: identity changes; artifact changes; attestation expiration; key changes; security incidents; policy changes; environment changes.

A previously trusted state SHALL NOT automatically survive a material security change.

## 35. Unknown Agent Handling

An agent for which no authoritative Agent Identity Record exists SHALL be treated as NOT_REGISTERED.

A registered Agent Identity with the Condition UNKNOWN SHALL be treated according to that Condition and the affected scope.

A consumer-side inability to establish the validity, integrity, currentness, or applicability of the authoritative record SHALL be treated as VERIFICATION_FAILURE.

NOT_REGISTERED, an applicable UNKNOWN Condition, and VERIFICATION_FAILURE SHALL prevent the affected Controlled Action.

The following SHALL NOT independently establish Agent Identity or Trust: network connectivity; API credentials; provider reputation; self-declared identity; parent-agent assertion; successful previous execution.

## 36. Compromised Agent

When an Agent Identity is assigned the Condition COMPROMISED, or when a compromise is otherwise established under the applicable emergency/runtime control, the affected subsequent Controlled Actions SHALL be blocked immediately under CAIC-A16.

The immediate Runtime block SHALL NOT wait for a later Trust Authority or Attestation Authority decision.

The Condition COMPROMISED SHALL NOT automatically change the Agent Identity Lifecycle State to REVOKED. Any Lifecycle transition remains a separate decision of the Agent Identity Authority. The `COMPROMISED` Condition and the `REVOKED` Lifecycle State are distinct facts: neither SHALL be inferred solely from the other, and each change SHALL retain its own attributable record and event identity.

The organization SHALL evaluate:
- active Agent Sessions and other affected execution sessions;
- active Execution Objects and their authorization basis;
- dependent agents and delegated execution paths;
- bound credentials and secrets under CAIC-A30;
- affected MCP Authorization Sessions under CAIC-A17;
- artifact, runtime, workload, and environment scope;
- relevant evidence and incident-handling requirements.

Relevant evidence SHALL be preserved. Findings recorded after Lifecycle REVOKED SHALL be retained as historical attribution only and SHALL NOT reopen or restore the identity.

A compromise of an Agent acting as an MCP client SHALL NOT, by itself, require suspension of the MCP Server. MCP Server suspension remains governed by CAIC-A17 §35 and is required only where the server, its credential, or a shared execution boundary is itself affected.

Where a reliable compromise signal or other applicable emergency/runtime control requires immediate protection before the Agent Identity Authority has recorded the Condition COMPROMISED, the Runtime SHALL apply a provisional protective block to subsequent affected Controlled Actions without delay. Alternatively, the CAIC-A6 emergency-control mechanism MAY apply that block when activated by an authorized human emergency authority under CAIC-A11 §23.

A provisional protective block is an enforcement measure only. It SHALL NOT, by itself, assign or modify an Agent Identity Condition, change the Agent Identity Lifecycle State, or transfer Agent Identity Authority to the Runtime, monitoring function, incident responder, or emergency-control function.

The provisional block, its source signal, affected agent and scope, detection time, enforcement time, enforcement outcome, notification, and subsequent authority decision SHALL be recorded through the applicable CAIC-A10 audit mechanisms and protected in accordance with CAIC-A25.

The applicable Deployment Profile or organizational procedure SHALL define an agent_identity_compromise_decision_deadline for notification, escalation, and an attributable Agent Identity Authority determination. The deadline SHALL be risk-sensitive and SHALL identify the responsible authority and escalation route. Its expiry SHALL trigger escalation and continued protective blocking; it SHALL NOT release, narrow, or suspend the protective block.

The competent governance authority, including the AISO where expressly authorized under CAIC-A11, SHALL establish and record a deadline as part of its initial governance response to the escalation.

Where no applicable governance response timeframe has been established, the deadline SHALL be established and recorded without undue delay and before any decision to release, narrow, or suspend the provisional protective block.

If no deadline is defined, the provisional protective block SHALL remain in force and immediate escalation SHALL be made to the AISO and competent governance authority. The absence of a defined deadline SHALL NOT release, narrow, or suspend the block.

The protective block SHALL remain in force until the Agent Identity Authority records an attributable disposition within its scope. Where that Authority is unavailable, a formally authorized emergency authority under CAIC-A6 and CAIC-A11 §23 MAY decide only whether the provisional Runtime protective measure remains necessary or may be released, within its documented emergency scope; it SHALL NOT assign, modify, or remove an A27 Condition or Lifecycle State. Any release SHALL require documented resolution of the compromise signal and successful re-verification and reauthorization for the affected Controlled Actions. A decision not to assign COMPROMISED SHALL NOT itself restore a previous Runtime Authorization Decision or Execution Object.

## 37. Trust Revocation

Trust SHALL be independently revocable.

Revocation MAY result from: compromise; invalid attestation; artifact modification; unauthorized version; policy violation; expired authorization; supply-chain compromise; security incident.

Revocation SHALL take effect within the time required by the applicable risk class.

### 37.1 Revocation Grounds as Superset

Trust revocation grounds SHALL be treated as a superset combining:

- This protocol's list (§37): compromise; invalid attestation; artifact modification; unauthorized version; policy violation; expired authorization; supply-chain compromise; security incident.
- CAIC-A17 §35 (for agents acting as MCP clients): supply-chain compromise; Tool Poisoning; credential compromise; integrity failure; malicious behavior; unauthorized capability expansion; repeated policy violations; critical vulnerability; sovereignty violation; security incident.
- CAIC-A31 §5 (Trust State transitions to REVOKED / COMPROMISED): artifact-level trust revocation.

A single security or revocation event SHALL be evaluated against all applicable identity, attestation, trust, workload, MCP client, and artifact domains.

A trigger originating in one domain SHALL initiate impact evaluation in every domain reasonably affected by the event. It SHALL NOT automatically revoke, suspend, or change the state of an independent domain merely because the domains are related.

Each domain's authoritative authority SHALL determine the state change within its own scope. The Runtime SHALL apply immediate protective restrictions required by CAIC-A16 while those authority decisions are pending.

In particular:
- Agent Identity compromise does not automatically revoke Workload Identity;
- Workload Identity suspension or revocation does not automatically revoke Agent Identity;
- Attestation failure does not itself set Agent Trust State;
- Trust Revocation results in UNTRUSTED under §21.2 and does not itself set Agent Identity Lifecycle to REVOKED;
- Agent client compromise does not automatically suspend an MCP Server unless the server or shared execution boundary is affected;
- artifact-level Trust State remains governed by CAIC-A31 §5.

The applicable authority SHALL record the impact assessment, affected scope, decision, and evidence. Where impact cannot be reliably determined, affected Controlled Actions SHALL remain blocked.

### 37.2 Trust Revocation Timing and Enforcement

Trust revocation SHALL have an authoritative effective time established by the applicable authorized trust or attestation authority.

The following times SHALL be distinguished:

- authoritative revocation effective time — when the affected trust or attestation state ceases to be valid for the applicable controlled execution scope;
- detection time — when a Runtime or enforcement component detects or receives the relevant change;
- enforcement time — when the Runtime actually applies the required restriction, suspension, or termination.

Attestation expiration SHALL be evaluated against its authoritative validity period. An expired attestation SHALL NOT remain implicitly valid because a Runtime has not yet detected its expiration.

A delayed, missing, conflicting, or unverifiable revocation or expiration notification SHALL NOT be treated as permission to preserve the previous trusted state where its validity cannot be reliably established.

After the applicable authoritative effective time, the revoked or expired trust or attestation state SHALL NOT support subsequent Controlled Actions.

The consequences for an active Execution, including treatment of an already-started atomic step and any required reauthorization, SHALL follow CAIC-A23 and CAIC-A16.

Receipt or logging of a trust or attestation event alone SHALL NOT constitute proof that the required Runtime enforcement has occurred.

The authoritative time source and maximum permitted clock skew SHALL be specified by the applicable Deployment Profile.

The Deployment Profile SHALL define:
- the authoritative time source or trusted time-source hierarchy;
- the maximum permitted clock skew;
- the behavior when the time source is unavailable;
- the behavior when observed clock skew exceeds the permitted bound.

Where the authoritative time source is unavailable, cannot be verified, or exceeds the permitted clock-skew bound, the Runtime SHALL treat time-dependent identity, Attestation, and Trust validity as unverifiable and SHALL block the affected Controlled Action.

An A10 audit timestamp SHALL NOT, by itself, constitute an authoritative time source.

The effective time of a Condition, Lifecycle transition, Attestation State change, or Trust State change SHALL be distinguished from detection and enforcement times. Receipt or logging of an event SHALL NOT establish that enforcement has occurred.

## 38. Emergency Revocation

Emergency controls SHALL be capable of preventing Agent Trust from supporting further Controlled Actions independently of agent cooperation, without independently assigning, modifying, or revoking the authoritative Agent Trust State.

Where CAIC-A6 Kill Switch is activated, agent trust SHALL NOT preserve execution authority.

## 39. Cross-Domain Trust

Trust SHALL NOT automatically cross: tenants; organizations; security domains; deployment environments; geographic boundaries; sovereignty boundaries.

Cross-domain trust SHALL require explicit authorization.

## 40. Sovereignty Binding

Where sovereignty requirements apply, agent trust SHALL remain bound to the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1, applied to the agent-trust context.

Applied domains include: execution jurisdiction; data jurisdiction; operational authority; key-control boundary; telemetry boundary; provider boundary; subprocessor boundary; egress boundary.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to agent trust; it does not restate the canonical list independently.

Valid identity or attestation SHALL NOT independently authorize a sovereignty boundary crossing.

## 41. External Agent Trust

Third-party or externally supplied agents SHALL be subject to the applicable CAIC trust requirements.

Provider identity alone SHALL NOT establish agent trust.

Supply-chain foundation. Third-party agent provenance and artifact verification SHALL follow CAIC-A31 §6–§11 (Component Identification, Version Identity, Artifact Digest Binding), per the supply-chain integrity model defined in CAIC-A31 §39 (External Provider Supply Chain).

Agent-specific layers on top of A31. This section adds:

- trust-state requirements (§21);
- attestation-level requirements (§16.1);
- continuous monitoring requirements (per CAIC-A21);
- authorization requirements (per CAIC-A12 / CAIC-A23).

Depending on risk, CAIC MAY additionally require: signing verification (per §13–§14); runtime attestation (§16 Level 3); platform-assured attestation (§16 Level 4).

## 42. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No Identity → No Controlled Agent Authority. |
| 2 | Identity ≠ Authorization. |
| 3 | Attestation ≠ Authorization. |
| 4 | Signature ≠ Authorization. |
| 5 | Unknown ≠ Trusted. |
| 6 | Expired Attestation ≠ Valid Attestation. |
| 7 | Revoked Identity ≠ Trusted Identity. |
| 8 | Agent Identity SHALL be non-transferable. |
| 9 | Delegation MUST NOT amplify authority. |
| 10 | Agent identity SHALL remain attributable through the execution chain. |
| 11 | Material agent changes SHALL trigger applicable revalidation. |
| 12 | Compromised trust SHALL be containable. |
| 13 | Trust SHALL be revocable. |
| 14 | Cross-domain trust SHALL be explicit. |
| 15 | AI-generated claims MUST NOT independently establish trust. |
| 16 | Kill Switch authority overrides agent trust. |
| 17 | Recovery MUST NOT automatically restore unrestricted trust. |
| 18 | Security-relevant trust transitions SHALL be auditable. |
| 19 | Minimum attestation level SHALL follow §16.1 / TH-A27-001 (MAX() of risk and autonomy). |
| 20 | Agent Trust State SHALL use the A27-specific scale in §21.1; artifact-provenance trust remains governed by CAIC-A31 §5. |
| 21 | Trust and Composite Autonomy are independent dimensions; neither SHALL be inferred from the other (§28.1). |
| 22 | Attestation authority SHALL itself be authenticated, authorized, and independent where required (§17.1). |

## 43. Prohibited Agent Identity Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Anonymous controlled agent | PROHIBITED |
| Shared security identity between distinct agents | PROHIBITED |
| Agent impersonation | PROHIBITED |
| Identity treated as authorization | PROHIBITED |
| Attestation treated as authorization | PROHIBITED |
| Self-attestation as sole trust proof for HIGH / CRITICAL | PROHIBITED |
| Revoked identity reuse | PROHIBITED |
| Expired attestation treated as valid | PROHIBITED |
| Invalid signature treated as valid | PROHIBITED |
| Unbounded sub-agent creation | PROHIBITED |
| Delegation authority amplification | PROHIBITED |
| Implicit cross-domain trust | PROHIBITED |
| Fail-open after mandatory attestation failure | PROHIBITED |
| Recovery without applicable revalidation | PROHIBITED |
| Attestation Level below §16.1 minimum for applicable Risk Class / Autonomy | PROHIBITED |
| Agent Trust State diverging from the A27-specific scale in §21.1 | PROHIBITED |
| Inferring Trust State from Composite Autonomy or vice versa | PROHIBITED |
| Attestation issued by unverified authority elevating trust to TRUSTED | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |

## 44. Validation Requirements

CAIC-A27 SHALL be validated through CAIC-A4.

Minimum validation:

- unknown agent → not trusted;
- duplicate identity → detected;
- invalid signature → rejected;
- revoked signature → rejected;
- expired attestation → revalidation;
- failed attestation → restriction / block;
- artifact mismatch → revalidation;
- unauthorized version → rejected;
- identity transfer → rejected;
- replay → rejected (message-level §32);
- unauthorized sub-agent → rejected;
- excessive delegation → rejected;
- authority amplification → rejected;
- parent-child identity mismatch → rejected;
- cross-domain trust → policy evaluation;
- compromised identity → containment;
- trust revocation → effective;
- Kill Switch → overrides agent trust;
- recovery → re-attestation;
- CAIC-A23 identity mismatch → execution blocked / revalidated;
- CAIC-A16 trust-state enforcement;
- CAIC-A25 evidence integrity;
- CAIC-A21 identity anomaly detection;
- external agent trust evaluation (per §41 → A31 §6–§11);
- attestation level conforms to §16.1 / TH-A27-001 minimum for applicable factors;
- agent trust state conforms to §21.1; artifact-provenance state conforms to CAIC-A31 §5;
- attestation authority satisfies §17.1 (authenticated, authorized, independent where required);
- execution-level replay protection via A23 §23.1 (§32.1);
- revocation grounds evaluated against superset (§37.1).

## 45. Minimum Conformance

A CAIC implementation claiming CAIC-A27 conformance SHALL: provide unique agent identity; maintain agent registration and status; establish agent provenance; support artifact / version binding where applicable; verify signatures where signing is used; implement attestation at the minimum level required by §16.1 / TH-A27-001; maintain explicit Agent Trust State per §21.1 and preserve CAIC-A31 §5 artifact-provenance trust semantics; support trust expiration and revocation (per §37.1 superset); prevent identity transfer; enforce delegation boundaries; support parent-child agent attribution; integrate agent trust with CAIC-A23 and CAIC-A16; preserve relevant evidence under CAIC-A25; detect and contain compromised identities; support secure revalidation after material changes.

HIGH and CRITICAL deployments SHOULD additionally provide: cryptographic artifact binding; periodic or continuous attestation; protected signing keys; replay protection (per §32 / §32.1); rapid trust revocation; independent attestation verification (§17.1); strong parent-child delegation controls.

## 46. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy; §16.1 mapping; Lethal Trifecta (§20) |
| CAIC-A3 | Policy |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency / Kill Switch (§38) |
| CAIC-A7 | Risk; §16.1 mapping |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit; retention |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval; attestation authority scope (§17.1) |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement; signature escalation (§13) |
| CAIC-A16 | Runtime enforcement; Composite Autonomy formula (§17.1); Composite Authority boundary (§31) |
| CAIC-A17 | MCP / tool security; §35 revocation grounds (§37.1) |
| CAIC-A18 | Agent execution; Composite Autonomy enforcement (§17); Aggregate Execution Control (§30A) |
| CAIC-A19 | RAG security; distinct Source Trust State (§6) and Context Trust Hierarchy (§17.1) |
| CAIC-A20 | Observability |
| CAIC-A21 | Monitoring; Agent Identity uniqueness and collision detection (CAIC-A27 §9; CAIC-A21 §35.1; CAIC-A24 §32) |
| CAIC-A22 | Recovery |
| CAIC-A23 | Execution binding; §23.1 execution identifier (§32.1) |
| CAIC-A24 | Workload identity; CAIC-A24 §§19–§20 workload-level Agent/Sub-Agent binding; CAIC-A27 identity-domain separation (§8.2); Agent–Workload and Agent–Execution binding (CAIC-A27 §§23–§24); separate Workload Identity Lifecycle (CAIC-A24 §9) |
| CAIC-A25 | Evidence integrity; §29 independence (§17.1); §13.1 signature escalation (§13) |
| CAIC-A26 | Resilience |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets & keys |
| CAIC-A31 | Supply chain; §5 Trust State (§21.1, §37.1); §6–§11 provenance/artifact (§10, §41) |
| CAIC-A32 | Model registry |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Isolation |
| CAIC-A41 | Network |

## 47. Cross-Protocol Ownership Reference

CAIC-A24 remains the sole owner of System / Workload Identity and the MCP Tool Identity Lifecycle specialization under §9.2. CAIC-A27 SHALL NOT own, redefine, or change the MCP Tool Identity Lifecycle.
