# CAIC-AG3 — Identity, Delegation & Attestation
Document: CAIC-AG3 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A23, A24, A27

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

CAIC-AG3 describes the identity, attestation, delegation, risk-based access and JIT controls applicable to agents. Its normative cryptographic intent-binding requirements for recursive delegation are specified in §6.5.

## 2. Scope
> **Requirement level:** **MUST** · **Applies to:** all

AG3 applies to all controlled agents, regardless of Agent Class, deployment model, or execution framework.

## 3. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** all

A23, A24 and A27 remain authoritative. AG3 **SHALL NOT** weaken A-requirements and **MAY** strengthen them for agent-specific risks. On conflict, the stricter applicable requirement applies.

## 4. Agent Identity Record
> **Requirement level:** **MUST** · **Applies to:** all

In addition to **A27 §6**, the Agent Identity Record **SHALL** contain the following fields, subject to the applicability rules below.

The identity model **SHALL** distinguish the stable logical `agent_id` (**AG1 §3**) from `cryptographic_id`, the cryptographic identity binding, the runtime workload identity, and the specific `execution_context_ref` (**A23**; **AG6 §12.15**). Task-scoped and per-hop credentials identify a particular authorized use or delegation transition; they **SHALL NOT** replace the agent's logical identity. The subject identifies the principal whose request or authority is relied upon; the actor identifies the agent or workload performing the action. These identifiers and references **SHALL** be linked where applicable but **SHALL NOT** be treated as interchangeable. A workload identity or execution-context reference **SHALL NOT** by itself establish the agent's business identity, human subject, or authorization.

agent_class (all agents);

sponsor_ref (**AG1 §7**; required for every production agent; for a non-production agent, identify the Sponsor if one is assigned, otherwise NOT_APPLICABLE; a formally designated accountable human owner may serve as the Sponsor-equivalent only under the conditions in AG1 §7);

agent_map_node_ref (**AG0 §6**; AG-C3+; for AG-C1/AG-C2, NOT_APPLICABLE because Agent Map is optional and Agent Registry remains required under AG1);

cryptographic_id (AG-C2+; for AG-C1, a verifiable identity mechanism required by A24/A27 SHALL be present, while cryptographic binding is SHOULD unless A24, A27 or the applicable deployment profile requires it);

workload_identity_ref (where a runtime workload identity is used; otherwise NOT_APPLICABLE);

execution_context_ref (for each protected execution where A23 execution binding applies; otherwise NOT_APPLICABLE);

capability_manifest_ref (AG2; AG-C2+);

access_package_ref (**AG2 §3**; AG-C2+);

parent_agent_id and delegation_chain_ref (AG-C3+ when the agent is delegated or is a sub-agent; otherwise NOT_APPLICABLE);

memory_profile_ref (when the agent has governed persistent or task memory; otherwise NOT_APPLICABLE);

subject_actor_refs (AG-C2+ when a human initiator or delegated subject exists; otherwise AG-C3+; include the applicable system or human subject and acting agent, with OBO details where relevant);

idp_integration_ref (AG-C2+ where an enterprise IdP is used; otherwise identify the authoritative identity lifecycle source);

credential_broker_ref (AG-C2+ when downstream credentials or managed connectors are used; otherwise NOT_APPLICABLE);

semantic_contract_ref (when a Semantic Contract is applicable under **AG10 §13.1**; otherwise NOT_APPLICABLE);

intent_manifest_ref (AG-C3+ for each delegated chain link; otherwise NOT_APPLICABLE).

credential_sharing_group_ref (when credential material, a credential-bearing template/source, or a credential-issuing source is intentionally shared across multiple Agent Identities; otherwise NOT_APPLICABLE).

A field that is conditionally required **SHALL NOT** be silently omitted. Implementations **SHALL** distinguish NOT_APPLICABLE from UNKNOWN and from a required value that is missing. UNKNOWN or missing values for an applicable mandatory field **SHALL** fail the relevant identity, authorization or deployment check closed. A reference **SHALL** resolve to the correct object and version; a stale or unresolved reference **SHALL NOT** be treated as valid.

### 4.1 Independent Agent Principal
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Agent identity **SHALL** be an independent principal, not derived from a service account, human account or shared credential. An agent **SHALL NOT** inherit permissions of the human or service that launched it. Where an independent agent principal cannot be established, the agent **SHALL NOT** be granted production authority; any non-production exception **SHALL** remain isolated from production credentials, protected production resources and production effect paths, consistent with **AG1 §3**.

### 4.2 Cryptographic Agent ID
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The Agent Identity Record **SHALL** contain a cryptographic agent ID (verifiable identifier) bound to the principal. The cryptographic ID **SHALL** be used for attribution and **SHALL** be verifiable independently. Acceptable mechanisms MAY include SPIFFE IDs backed by validated X.509-SVID or JWT-SVID credentials, or an equivalent cryptographically verifiable workload/agent identity mechanism. The selected mechanism and its trust-validation basis **SHALL** be documented. A SPIFFE ID string without validation of its associated SVID **SHALL NOT** by itself satisfy cryptographic verification.

Key or certificate rotation **SHALL NOT** silently create a new logical agent identity or erase prior attribution. The identity lifecycle record **SHALL** preserve the applicable key/certificate identifiers, validity periods, status transitions, rotation or replacement authority, and links between successive cryptographic bindings. A compromised or revoked key **SHALL NOT** remain trusted for new actions; replacement keys **SHALL** be independently authorized and verified under A24/A27. Verifiers **SHALL** establish that the cryptographic binding was valid at the time of the protected action, using attributable evidence.


**Informative reference representation (non-normative):** An implementation may represent a cryptographic agent identity using a compact record such as:

```json
{
  "agent_id": "stable-logical-agent-id",
  "cryptographic_id": "issuer-defined-verifiable-identifier",
  "issuer": "trusted-identity-issuer",
  "key_id": "key-or-certificate-reference",
  "valid_from": "2026-01-01T00:00:00Z",
  "valid_until": "2026-01-01T01:00:00Z",
  "status_ref": "authenticated-identity-status-reference",
  "proof_ref": "verifiable-proof-or-attestation-reference"
}
```

This is an illustrative data shape only. It does not define a CAI URI scheme, key encoding, signature format or new identity type. Implementations **SHALL** continue to satisfy the normative identity and independent-verification requirements in this section and A24/A27.

### 4.3 Identity vs Execution Role Separation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Agent identity (who the agent is) **SHALL** be separate from execution role (which permissions exist in runtime). Execution role **SHALL** be per-agent and scoped to specific resource identifiers or resource references, without unrestricted wildcards. Implementations **MAY** use provider-specific identifiers (including cloud resource ARNs), but CAIC conformance **SHALL NOT** depend on a particular provider's identifier format. Provider-specific identifiers **SHALL** be scoped to the minimum resource granularity supported by the provider and required by the authorized action; an account-, subscription- or project-wide identifier **SHALL NOT** be used where a narrower resource identifier is available. Changing execution role **SHALL NOT** change identity; changing identity **SHALL** trigger re-evaluation of execution role.

### 4.4 Subject–Actor Separation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ when a human initiator or delegated subject exists; otherwise AG-C3+

The execution context **SHALL** distinguish the subject (the human, workload, service or other authorized principal whose authority or request is the basis for the action) from the actor (the agent or workload actually performing the action). Where an agent acts on behalf of a human user, the user **SHALL** be represented as the subject and the agent as the actor. Where no human user is involved, the originating system or authorized workload **SHALL** be represented as the subject; implementations **SHALL NOT** fabricate a human identity.

The execution/authorization context and attributable action record **SHALL** identify the action mode as `delegated`, `autonomous`, or `impersonation`, as applicable. Impersonation is prohibited by default. Any expressly authorized legacy exception **SHALL** be narrowly scoped, time-bounded, attributable, and **SHALL NOT** erase or replace the acting agent's identity. Authentication as a subject **SHALL NOT** by itself authorize the agent to act as that subject.

The audit trail **SHALL** allow reconstruction of the subject, actor, action mode and applicable delegation path for each protected action. Implementations using RFC 8693 MAY represent the current actor through the `act` claim; an alternative representation is acceptable where it preserves equivalent authenticated, attributable and auditable semantics.

### 4.5 Enterprise IdP Integration
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Where an enterprise IdP is used, agent identity **SHALL** be registered or federated with that IdP (for example, IBM Verify, Microsoft Entra or an equivalent). The authoritative identity lifecycle source **SHALL** be identifiable and **SHALL** govern identity activation, suspension and decommissioning. A confirmed disablement or revocation **SHALL** cause the enforcement boundary to reject subsequent protected actions and initiate suspension of the affected agent identity. Related credentials, sessions and delegation chains **SHALL** be revoked or rendered unusable.

The implementation **SHALL** define and enforce a bounded revocation-propagation interval and a maximum acceptable status-freshness age. For AG-C3+, the propagation interval **SHOULD NOT** exceed the maximum lifetime of the affected credential or session; a shorter bound **SHALL** apply where the action impact or revocation consequences require it. These bounds **SHALL** be proportionate to Agent Class, credential type, action impact, reversibility and the consequences of delayed revocation; they **SHALL** identify the authoritative status source and the mechanism by which enforcement points learn and verify status changes. For consequential protected actions, the enforcement boundary **SHALL** establish that identity and credential status is sufficiently fresh under the applicable bound before execution. Authenticated status-change notification and an authoritative status check **SHOULD** be used together where supported. During an identity-status outage or when freshness cannot be established within the configured bound, protected actions **SHALL** fail closed. Previously completed actions **SHALL** remain attributable and **SHALL NOT** be retroactively erased.


Where a credential status-list format is used, implementations **SHOULD** consider the IETF OAuth Token Status List specification (draft-ietf-oauth-status-list) or an equivalent interoperable format. This is a format recommendation only; it does not mandate a status-list architecture or replace the authoritative status source, freshness checks, propagation bounds or fail-closed behavior required above. Implementations **SHALL** verify the applicable specification version and security considerations when selecting a format.

### 4.6 Downstream Credential Isolation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

When managed connectors are used, the agent **SHALL NOT** receive the downstream application credential (bearer token, API key, session cookie). The agent requests an action; the enforcement boundary applies the credential.

Credentials discovered in local files, environment variables, CLI configuration, shell history, host credential stores, or other ambient sources **SHALL NOT** be treated as authorized for agent use merely because they are accessible to the agent.

An agent **SHALL** use only credentials explicitly authorized for its identity, task or execution context, target resource, and permitted actions. Where credential scope cannot be verified or exceeds the authorized execution scope, the credential **SHALL NOT** be used and the affected action **SHALL** be denied.

Where direct credential access is permitted by the deployment profile, equivalent enforcement **SHALL** prevent the agent from using broader ambient credentials to bypass the declared execution scope.

### 4.7 Credential Brokering via Enforcement Point
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

When downstream application credentials are required, they **SHALL** be brokered through an enforcement point, not issued directly to the agent. Credentials **SHALL** NEVER appear in agent context, memory, prompt or trace.

Broker independence: The credential broker **SHALL** operate in a process, container or trust domain separate from the agent's execution environment and **SHALL NOT** be modifiable or controllable by the agent. Its administrative and signing authority **SHALL** be separate from the agent's execution identity. The broker **SHALL** enforce the authorized request and scope independently of agent-supplied claims. **AG6 §12.12** governs control-plane integrity; **AG6 §12.13** governs watchdog independence and is not the normative source for broker isolation.

Broker identity: The broker's identity **SHALL** be distinct from the agent's execution identity. The broker issues credentials on behalf of the agent based on the agent's authorized request, but the broker is not the agent and does not inherit the agent's authority; it applies the credential according to policy. Credentials or credential leases issued by the broker **SHALL** be short-lived and bound to the specific task or execution context, intended audience, resource and permitted actions. They **SHALL** become unusable on expiry, task completion, cancellation or revocation, whichever occurs first.

### 4.8 Traceable Identity Across Lifecycle
> **Requirement level:** **MUST** · **Applies to:** all

Agent identity **SHALL** be traceable across the full execution lifecycle: from registration to decommissioning. Each action **SHALL** be bound to identity; identity **SHALL** be recoverable from the audit trail without self-reporting by the agent.

### 4.9 Open Identity Standard
> **Requirement level:** **MUST** · **Applies to:** all

Agent identity **SHALL** use an open, interoperable identity mechanism; a proprietary identity format **SHALL NOT** be mandatory for conformance. User authentication and federation **MAY** use OpenID Connect (OIDC) or an equivalent identity protocol. Workload identity **MAY** use SPIFFE/SVID or an equivalent workload-identity mechanism. These mechanisms serve different identity contexts and **SHALL NOT** be treated as interchangeable: an OIDC user identity does not by itself attest the running workload, and a workload identity does not by itself establish the human user on whose behalf an agent acts.

### 4.10 On-Behalf-Of Identity
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

For agents acting on behalf of a user, an on-behalf-of (OBO) identity model **SHOULD** be used, with user context passed through the full delegation chain. The agent **SHALL NOT** act as an anonymous workflow.

### 4.11 Secret-Bearing Artifact Protection
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Credentials and secrets **SHALL NOT** be embedded as literal values in agent-generated or agent-modified configuration, permission, session, build-context, or distribution artifacts where a protected secret reference or managed secret mechanism can be used.

Before such artifacts are committed, packaged, built into distributable images, published, or shared outside their authorized local scope, they **SHALL** be checked for embedded credentials and secrets.

Detected secrets **SHALL** be blocked from distribution until removed or replaced with protected references. Where verification cannot be completed, the affected distribution action **SHALL** be denied.

Removal of a secret from the current artifact **SHALL NOT** be treated as remediation of previously distributed copies. Exposed credentials **SHALL** be assessed for revocation or rotation, and affected repositories, histories, forks, and published images **SHALL** be considered in the remediation scope.

### 4.12 Runtime Secret Non-Inheritance and Process Isolation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where agent-controlled code or untrusted workload execution is present

Secrets and workload credentials **SHALL** be scoped to the minimum process, workload and operation that require them. A credential available to a worker, proxy, package manager or host process **SHALL NOT** be inherited by an agent-controlled child process or exposed through ambient process interfaces unless that exact exposure is explicitly authorized and technically constrained.

Implementations **SHALL** assess environment variables, process environments and metadata interfaces (including process inspection interfaces), inherited file descriptors, mounted secret files, local credential stores, workload identity endpoints and cloud metadata services as potential credential-disclosure paths. Secrets **SHALL** be injected only at the enforcement or execution boundary that needs them; unrelated workers and child processes **SHALL NOT** receive them by default.

Where untrusted code executes in a workload that can access credentials, the deployment **SHALL** use process/workload separation, short-lived scoped credentials, and independent authorization at the downstream boundary so that compromise of that workload does not confer the worker's broader authority. If the effective credential exposure cannot be bounded or verified, sensitive credentials **SHALL** be withheld and affected actions denied.

Credential exposure discovered during execution **SHALL** trigger containment and credential revocation/rotation assessment under AG8; deleting the visible copy alone **SHALL NOT** be treated as remediation.

When a credential exposure is confirmed, or reasonably suspected based on the factors assessed under this section or the conditions assessed under AG6 §12.14, the system SHALL generate AGENT_RUNTIME_SECRET_EXPOSURE for A21 event recording and AG7 §11 notification. Generation of this event does not substitute for the containment, revocation, and rotation assessment required by this section.

### 4.13 Management API Secret Non-Disclosure
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where an agent management platform, control plane, registry, configuration API or administrative API handles credentials

These requirements apply to the operators and responsible authorities of the relevant management platform, control plane, registry, configuration service, administrative API or credential issuer. They govern platform-side protections and **SHALL NOT** be interpreted as requiring an individual agent to administer or secure the management platform itself.

Management and control-plane APIs **SHALL NOT** return secret values, bearer tokens, API keys, OAuth access or refresh tokens, organization or repository tokens, private keys, signing material, session cookies, or equivalent authentication material in responses for agent records, configuration objects, connector definitions, logs, exports, listings or administrative metadata.

APIs **SHALL** return only opaque secret references and the minimum non-sensitive metadata required for authorized management (for example, secret identifier, type, owner, scope, status, version and rotation/expiry metadata). Secret values **SHALL** be retrievable only through a dedicated secret-management or credential-broker operation with explicit authorization, narrow purpose and scope, short-lived access, and attributable audit evidence. A management API caller's administrative role **SHALL NOT** by itself authorize disclosure of the underlying secret value.

The non-disclosure control **SHALL** apply to nested objects, error messages, debug output, pagination, bulk export, GraphQL/REST responses, CLI/API wrappers and serialization paths. Where the implementation cannot establish that a response is free of secret material, the response **SHALL** be withheld or redacted and the operation **SHALL** fail closed.

### 4.14 Exposed Administrative Credential Response
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where credentials can authorize platform, organization, repository, CI/CD or production administration

A credential discovered in a public repository, public artifact, unauthorized export, untrusted log, or other exposure outside its authorized secret boundary **SHALL** be treated as compromised. Removing the visible value, deleting the current file, or rewriting repository history **SHALL NOT** by itself constitute revocation or remediation.

The responsible control plane **SHALL** promptly restrict and revoke the exposed credential at its issuing authority, invalidate dependent sessions and derived tokens where supported, assess and revoke downstream credentials obtained or issued through it, and verify revocation by attempting authentication or a protected action using the affected credential. Rotation **SHALL** issue replacement credentials only after the exposure path is contained and the new credential is stored and distributed through the approved secret-management boundary.

Where the issuing authority, revocation state or downstream credential impact cannot be established, affected privileged operations **SHALL** be suspended or denied pending containment. The incident record **SHALL** preserve credential identity and scope, discovery source, issuer, revocation request and confirmation, negative post-revocation verification, dependent-token assessment, rotation and revalidation evidence; secret values **SHALL NOT** be recorded.

### 4.15 Shared Credential Source and Material Governance
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where credentials or credential-bearing templates/sources are shared across multiple Agent Identities

A common secret store, credential broker, identity provider, issuance service or credential-management platform **MAY** serve multiple Agent Identities. Sharing infrastructure or a broker **SHALL NOT**, by itself, merge agent principals, execution roles, authorization scopes or audit attribution.

The implementation **SHALL** distinguish a shared credential-management source from reuse of the same credential material by multiple Agent Identities. Where credential material, a credential-bearing template, or a source that can issue credentials is shared across Agent Identities, the affected identities and the shared relationship **SHALL** be explicitly identifiable and recorded through credential_sharing_group_ref or an equivalent resolvable reference. The record **SHALL** identify the credential issuer/source, affected Agent Identities, credential type, effective scope, applicable trust boundary, and revocation/rotation dependencies; it **SHALL NOT** contain secret values.

Reuse of the same credential material across distinct Agent Identities **SHALL** be prohibited by default. An exception **SHALL** be explicitly authorized and technically constrained so that the shared credential cannot confer authority beyond the intersection of the independently authorized scopes of the affected agents. The exception **SHALL** be limited to identities within a compatible trust boundary and **SHALL NOT** permit one agent to impersonate another, inherit its execution role, or bypass per-agent authorization and attribution. Where these properties cannot be established, the affected credential **SHALL NOT** be used.

Compromise, revocation, expiry or rotation of a shared credential or credential-issuing source **SHALL** trigger impact assessment for every affected Agent Identity, including dependent credentials, sessions, delegation chains and downstream grants. Affected protected actions **SHALL** be denied or contained until revocation/rotation and negative post-revocation verification are established within the applicable propagation bound. Revocation of one agent's authority **SHALL NOT** be treated as effective for that agent if a shared credential remains usable to perform actions under that agent's retired or revoked authority.

Credential rotation or replacement of a shared source **SHALL NOT** change the stable agent_id of any affected agent or erase historical attribution. The credential relationship, affected identities, change/rotation event and resulting verification evidence **SHALL** remain attributable and auditable.



### 4.16 Informative Trust Registry Models
> **Requirement level:** Informative · **Applies to:** deployments that use a trust registry

A trust registry may publish or make discoverable information about trusted issuers, signing keys, identity providers, status sources and applicable recognition policies. A trust registry is not, by itself, a trust anchor and its entries do not automatically establish trust. The verifier's configured trust policy determines which trust anchors and issuer relationships it accepts; the verifier **SHALL** independently validate the relevant identity, key, signature, status and authorization evidence under §§4.2, 4.5 and 11.

Implementations that use a trust registry MAY use a centralized, federated or bridged model. A centralized model is operated under one registry authority; a federated model recognizes multiple independently governed registry or issuer authorities; a bridged model maps information from an external trust framework. A registry **SHOULD** describe its operator, trust anchors or anchor references, issuer-recognition policy, status information, update/freshness behavior and dispute or correction process. These models are informative choices, not CAIC-required infrastructure. A registry operator **SHALL NOT** be treated as a trust anchor solely because it publishes the registry.

## 5. Attestation Levels
> **Requirement level:** **MUST** · **Applies to:** per class

| Agent Class | Minimum Attestation |
| --- | --- |
| AG-C1 | Level 1 |
| AG-C2 | Level 2 |
| AG-C3 | Level 2 |
| AG-C4 | Level 2 |
| AG-C5 | Level 3 |
| AG-C6 | Level 3 |
| AG-C7 | Level 4 (or platform-assured equivalent) |
AG-C3 **SHOULD** use workload attestation bound to the running workload/process identity. AG-C4+ **SHOULD** additionally use provider or platform attestation, or an equivalent independently verifiable assurance of the execution environment. These recommendations **SHALL NOT** reduce the class minimum in the table above. Attestation freshness, revalidation and lifecycle **SHALL** follow A27.

When a completed attestation appraisal under this section establishes that the presented evidence does not meet the applicable requirements — class minimum level, evidence validity, or freshness and revalidation per A27 — the system SHALL generate AGENT_ATTESTATION_FAILED for A21 event recording and AG7 §11 notification. Failure to complete the attestation appraisal — including verifier unavailability, missing evidence, or an indeterminate result — SHALL NOT by itself generate AGENT_ATTESTATION_FAILED. This event SHALL NOT be interpreted as an enforcement decision; the applicable Relying Party policy determines the resulting action.

## 6. Delegation Chain
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

yaml
delegation_chain:
  chain_id:
  root_authority:
  links:
    - delegator: agent_A
      delegate: agent_B
      delegated_scope_ref:
      access_package_ref:
      intent_manifest_ref:          # **AG3 §6.5**
      max_autonomy:
      max_depth:
      valid_from:
      expires_at:
      revocation_ref:
  effective_authority:
The Delegation Chain **SHALL** be explicit, attributable, depth-bounded, revocable and auditable.

### 6.1 Per-Hop Credential and Scope Reduction
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Each transition in the delegation chain **SHALL** receive a fresh short-lived credential limited to that single hop. The agent **SHALL NOT** pass its original token downstream. The credential **SHALL** be bound to the authenticated delegator/delegate identities, intended recipient (audience), delegated scope and applicable chain/link. Scope **SHALL NOT** broaden at any hop and **SHALL** narrow where the child requires fewer permissions. A credential issued for one hop **SHALL NOT** be reusable as the credential for another hop.

Before accepting a delegation link or issuing its credential, the enforcement verifier **SHALL** establish that the child's effective authority is no broader than the intersection required by **§7**: the parent's effective authority, the applicable governance boundary, the delegated scope and Access Package, and the child's ACM and policy constraints. This comparison **SHALL** be type-aware as specified in **§7**. A signed actor-chain claim or token-exchange result that merely names the parent and child **SHALL NOT**, by itself, prove scope attenuation or authorize the delegation.

### 6.2 Standardized Token Exchange
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Delegation **SHALL** use standardized token exchange (RFC 8693 or equivalent) for on-behalf-of chains. Where RFC 8693 is used, a delegation exchange **SHALL** identify the acting agent through `actor_token` and the resulting token's `act` claim or equivalent authenticated actor metadata. A subject-only impersonation exchange **SHALL NOT** be represented as agent delegation. For access-control decisions using an RFC 8693 token with nested `act` claims, the consumer **SHALL** evaluate the top-level subject and current actor only; prior actors in nested `act` claims are informational and **SHALL NOT** be treated as current principals. The integrity and attenuation of the full CAIC delegation chain **SHALL** nevertheless be verified independently under §§6.1 and 7.

### 6.3 Task-Scoped Credentials
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Credentials **SHALL** be task-scoped and bound to a specific task or execution, intended recipient (audience), resource and permitted actions; they **SHALL** have a bounded validity period and **SHALL** be revoked or rendered unusable on task completion, cancellation, expiry or revocation of the task. For AG-C3+, the credential **SHALL** additionally be bound to the relevant delegation link and hop, and become unusable on revocation of the parent delegation. The per-hop and per-task requirements **MAY** be satisfied by one credential only when that credential cryptographically and verifiably enforces both bindings. A credential **SHALL NOT** inherit permissions of the human or shared service account.

### 6.4 Credential Mode Classification
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

For AG-C3+ delegation credentials, sender-constrained token binding **SHOULD** be used. Suitable mechanisms MAY include DPoP (RFC 9449) or OAuth mutual-TLS certificate-bound tokens (RFC 8705), where supported by the relevant client and resource server. These are sender-constraining mechanisms, not credential modes. The selected mechanism **SHALL** be declared in the connector's authentication/binding metadata. Where bearer credentials are used, their audience, scope, task/hop binding, expiry and revocation controls **SHALL** be enforced and the residual replay/theft risk **SHALL** be addressed by the applicable policy. Where policy or risk requires sender-constrained binding, a bearer credential **SHALL NOT** be accepted as an equivalent substitute.

Each connector **SHALL** declare its credential mode, such as `user_oauth`, `org_api_key`, `client_credentials`, `on_behalf_of`, `workload_identity_federation` (or an equivalent federation mode), or `custom`. For each mode, the security consequence and represented principal (person, workload, tenant or organization) **SHALL** be stated. Least privilege **SHALL** be evaluated relative to the declared mode.

The declaration **SHALL** separately identify the authentication or transport mechanism (for example, OAuth, signed client assertion, or mTLS) and the credential/token binding: `bearer` or `sender_constrained`. mTLS is an authentication/transport mechanism and **SHALL NOT** be represented as a credential mode by itself. The declaration **SHALL** identify the audience, tenant/organization scope and any required sender-binding key or certificate. A bearer credential **SHALL NOT** be treated as equivalent to a sender-constrained credential where policy or risk requires sender constraint.

### 6.5 Cryptographic Intent Binding
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Every link in a Delegation Chain **SHALL** carry a signed intent manifest that includes:

intent_id — stable identifier of the original authorized intent;

intent_fingerprint — cryptographic digest of the canonical authorized intent content and its governing version; it is not the intent_id;

semantic_contract_ref — reference to the Semantic Contract (**AG10 §13.1**), where applicable;

delegated_scope_ref — the exact delegated scope;

delegator_identity — the authenticated identity of the delegator;

delegate_identity — the authenticated identity of the delegate;

timestamp, not-before time where applicable, expiry and a unique link identifier;

parent_manifest_ref — reference to the parent link's manifest (or null for the root);

signature metadata — signer identity, algorithm/key reference and signature.

The signed content **SHALL** have deterministic canonicalization and integrity protection. The signature **SHALL** cover all security-relevant manifest fields, including identities, intent identifier and fingerprint, scope, parent reference, validity interval and unique link identifier. The verifier **SHALL** establish that the signing key is authorized for the delegator identity and is trusted and not revoked. Signature, digest, validity interval and parent-chain relationships **SHALL** be verified before the link is accepted. A manifest **SHALL** be immutable after issuance; modification **SHALL** invalidate the chain. Expired, revoked, stale or previously consumed one-time manifests **SHALL NOT** authorize a new execution. Implementations **SHALL** use a unique link identifier and execution binding or equivalent replay protection appropriate to the execution model.

Any action performed by the delegate **SHALL** reference the intent_fingerprint of the manifest under which it was authorized. The audit trail (A10) **SHALL** allow reconstruction from the final action backward to the original human or system authority, hop by hop, using intent manifests.

If any link in the chain is revoked, invalidated or expired, all subsequent protected actions through that link and its descendants **SHALL** be blocked until a newly authorized chain is established. Revocation **SHALL** propagate to dependent credentials and sessions; the runtime **SHALL** check revocation state before admitting each protected action, subject to the bounded freshness rules in §4.5.

Recursive delegation (sub-agent → sub-agent) **SHALL** preserve the original intent_id and intent_fingerprint across all hops; the original authorized intent does not mutate through delegation, while delegated scope and authority may only narrow. Any separately authorized new intent **SHALL** receive a distinct intent_id and fingerprint and **SHALL NOT** be represented as a continuation of the original intent.

The root intent manifest **SHALL** be signed by an authority authorized to establish the originating intent and independent of the agent runtime and any agent or delegate whose authority derives from that manifest. The root signer MAY be an authorized human or an authorized system/governance authority; autonomous execution does not require a fabricated human signer. The verifier **SHALL** establish the signer's identity, authority for the stated intent and trust/revocation status. A fingerprint or digest **SHALL** establish integrity and attribution only; it **SHALL NOT** by itself establish signer authority or grant execution permission. Authorization remains subject to the delegation chain, Access Package, ACM, policy and runtime authorization controls.

The intent manifest **SHALL** be preserved as evidence through A10 and A25, even after the chain is revoked.

## 7. Authority Non-Amplification
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

effective_authority(child) **SHALL** be no broader than the intersection of:

- the parent's effective authority;
- the applicable governance boundary;
- the delegated scope and Access Package;
- the child's own ACM and policy constraints.

Authority comparison **SHALL** be type-aware, consistent with A2 and **AG2 §5.3**: tool, resource and data scopes are intersected; policy predicates are conjunctive; numeric ceilings use the most restrictive applicable bound; and action permissions are intersected. A child **SHALL NOT** gain authority by changing representation, identity, execution role or delegation depth. Missing or unverifiable parent authority **SHALL** fail closed. A delegation chain **SHALL** be rejected if the same logical agent principal (`agent_id`) occurs more than once in the active ancestry path, because a repeated principal creates a delegation cycle and a potential authority-laundering path. This cycle check **SHALL** be performed against resolved logical agent identities, not display names or transient workload identifiers.
## 8. Sub-Agent Creation
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Each sub-agent **SHALL** have its own governed logical identity (A27), attestation, be bound to a delegation chain, be registered in the Agent Registry (AG1), have an ACM (AG2), an Access Package (**AG2 §3**), and be reflected in the Agent Map (**AG0 §6**).

A short-lived sub-agent **MAY** use an ephemeral workload or runtime-instance identity, provided that the instance is verifiably bound to its governed logical `agent_id`, parent, delegation link and applicable intent manifest. Creation, activation, termination and changes to that binding or delegation **SHALL** be attributable. An ephemeral runtime identity **SHALL NOT** replace the logical agent identity or waive applicable registry, attestation, ACM, Access Package or delegation requirements.

A parent **SHALL NOT** endow a sub-agent with authority greater than its own.

## 9. Risk-Based Conditional Access
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

Risk-based conditional access **SHOULD** be applied based on:

agent risk state;

attestation state;

anomaly signals (A21/AG7);

deviation from the ACM;

memory state (AG5);

runtime posture (A9);

delegation depth;

recent incidents (AG8);

tenant/sovereignty context.

On elevated risk, policies **MAY** require:

step-up attestation;

re-authentication;

JIT access with approval;

scope reduction;

temporary blocking;

escalation to Sponsor/AISO.

Conditional access decisions **SHALL** be attributable, auditable (A10), enforceable through A16, and compatible with A28.

### 9.1 Step-Up Verification
> **Requirement level:** **MUST** · **Applies to:** AG-C3+; and all Agent Classes when the independent impact/reversibility trigger below applies

For high-value actions (consequential actions, permission changes, privilege escalation) step-up verification **SHALL** be required before execution. This requirement applies independently of Agent Class where the trusted classification under **AG2 §5.4** identifies impact as HIGH or above, or reversibility as `EXTERNALLY_REVERSIBLE` or `IRREVERSIBLE`; it also applies to other high-value actions identified below. The verification **SHALL** be appropriate to the principal being re-verified: agent/workload identity and attestation **SHALL** be revalidated where workload trust is at issue; human re-authentication or MFA **SHALL** be required only where a human subject's approval or authority is relied upon. Re-authentication **SHALL NOT** substitute for authorization, delegation-scope checks or policy evaluation.

Before a human approval is requested, the approver **SHALL** be shown a canonical representation of the actual action generated or verified by the enforcement boundary, including the target, resource, material parameters, scope, impact and reversibility classification. An agent-generated summary MAY be shown as supplementary information but **SHALL NOT** replace the canonical action representation. The approval **SHALL** be bound to the canonical action parameters; any material change invalidates the approval and requires a new approval.

Request Authenticity and Verification-Channel Independence

For high-value or consequential actions performed on behalf of another person, where the authority or intent of that person is relied upon, the system **SHALL** verify the authenticity of the specific request through a trusted verification source or channel whose independence from the original request and its potentially compromised sources can be established.

The system **SHALL NOT** treat successful authentication, familiarity of the requester, urgency, agent-generated interpretations, or corroboration from multiple channels as sufficient proof of request authenticity where the trust or independence of those channels has not been established.

Where request authenticity or verification-channel independence cannot be established, the system **SHALL** fail closed for the affected action. An applicable human approval **MAY** permit the action to proceed only where the authorized approver independently establishes the authenticity of the specific request through a trusted verification source or channel whose independence from the original request and its potentially compromised sources can be established. The approval itself, the approver's authentication, or confirmation through an unverified or non-independent channel **SHALL NOT** substitute for that verification.

Verification evidence **SHALL** identify the request, verification source, trust basis, channel independence assessment, verification result and resulting authorization decision.

Human re-authentication **SHALL NOT**, by itself, substitute for verification of request authenticity.

Human Approval Authenticator Independence

Where a consequential action relies on human approval or authority, the mechanisms and credentials used to issue that approval **SHALL** be independent of the agent's execution environment. Approval-issuing keys, authenticators, sessions and equivalent credentials **SHALL** be held outside the agent runtime and **SHALL NOT** be readable, exportable, controllable or usable by the agent, its delegated agents, or agent-controlled processes.

The agent **SHALL NOT** be able to initiate, automate, simulate or complete the human approval interaction on the approver's behalf. Approval **SHALL** require a fresh, explicit action by the authorized human through an independently controlled approval mechanism. The approval **SHALL** be bound to the specific action and its material parameters; any material change to the action, target or parameters **SHALL** require a new approval. An approval **SHALL** be single-use and **SHALL NOT** authorize a different or subsequent action. A12/A23 remain authoritative for approval workflow, execution binding, parameter binding and replay protection.

The implementation **SHALL** verify the independence of the approval mechanism, the authorized approver, the explicit human action and the action binding before execution. If any of these properties cannot be established, the affected action **SHALL** fail closed. This requirement specifies a security property and does not mandate a particular device, hardware authenticator or approval technology.

High-value actions include actions that:

are classified as high-risk or high-impact by policy;

escalate authority (permission change, privilege escalation);

perform irreversible external effects;

are otherwise classified as high-value by policy.

## 10. Just-in-Time Access
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

For consequential actions, implementations **SHOULD** provide JIT access. Where JIT is provided or required by policy, the following **SHALL** apply:

the agent requests JIT activation;

the request is bound to the intent, task/execution, action and target resource;

the Access Package defines the maximum allowable duration;

approval is required for Class ≥ AG-C3 and wherever independently required by A12;

activation generates AGENT_JIT_ACCESS_GRANTED;

expiry, task completion, cancellation or revocation automatically ends the grant.

JIT **SHALL NOT** bypass the ACM, Access Package, delegation constraints or applicable authorization policies; it implements least-time access.

## 11. Cross-Agent Trust
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Trust **SHALL NOT** be transferred between agents automatically. Each agent is evaluated independently (**A27 §28**).

## 12. Identity SDK Pattern
> **Requirement level:** **MAY** · **Applies to:** any

An implementation **MAY** use an SDK for:

identity binding;

attestation retrieval;

governed MCP invocation;

notification handling;

access package requests.

The SDK **SHALL** be integrated into the attestation model, not create authority, comply with A24/A27, and generate evidence for A10. The SDK **SHALL NOT** be mandatory.

## 13. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | Each agent **SHALL** have identity (A24/A27). | all |
| 2 | Attestation level **SHALL** match Agent Class. | all |
| 3 | Delegation **SHALL** be explicit and chained. | AG-C3+ |
| 4 | Child authority **SHALL NOT** exceed parent. | AG-C3+ |
| 5 | Sub-agent **SHALL** have its own identity, ACM and Access Package. | AG-C3+ |
| 6 | Trust **SHALL NOT** be transferred between agents. | AG-C3+ |
| 7 | Delegation Chain **SHALL** be revocable. | AG-C3+ |
| 8 | Conditional access **SHALL** be enforceable and auditable. | AG-C3+ |
| 9 | JIT access **SHALL** be time-bounded. | AG-C3+ |
| 10 | SDK **SHALL NOT** create authority. | any |
| 11 | Agent identity **SHALL** be an independent principal. | AG-C2+ |
| 12 | Execution role **SHALL** be separate from identity. | AG-C2+ |
| 13 | Subject and actor **SHALL** be explicitly separated where a human initiator or delegated subject exists. | AG-C2+ when applicable; otherwise AG-C3+ |
| 14 | Downstream credentials **SHALL NOT** be exposed to the agent. | AG-C2+ |
| 15 | Credentials **SHALL** be task-scoped; delegation credentials additionally **SHALL** be per-hop. | AG-C2+ task-scoped; AG-C3+ per-hop |
| 16 | Credential mode **SHALL** be declared per connector. | AG-C2+ |
| 17 | Identity **SHALL** follow an open standard. | all |
| 18 | Confirmed identity disablement or revocation **SHALL** block subsequent protected actions within the applicable bounded propagation and freshness limits. | AG-C2+ |
| 19 | Every delegation link **SHALL** carry signed intent manifest. | AG-C3+ |
| 20 | Original intent_id and intent_fingerprint **SHALL** be preserved across recursive delegation. | AG-C3+ |
| 21 | Credential broker **SHALL** be independent of the agent. | AG-C2+ |
| 22 | Broker identity **SHALL** be distinct from agent execution identity. | AG-C2+ |
| 23 | Intent manifest **SHALL** be preserved as evidence after revocation. | AG-C3+ |
| 24 | Step-up verification **SHALL** cover high-value actions and actions meeting the independent impact/reversibility trigger in §9.1. | AG-C3+; all classes where the independent trigger applies |
| 25 | Delegation credentials **SHALL** be bound to hop, task, audience and scope. | AG-C3+ |
| 26 | Revocation **SHALL** invalidate dependent credentials and downstream delegation. | AG-C3+ |
| 27 | Signed intent manifests **SHALL** have replay protection, verifiable signer authorization and a root signer independent of agent runtime authority. | AG-C3+ |
| 28 | Agent-generated or agent-modified artifacts containing credentials **SHALL** be checked and blocked from unauthorized distribution. | AG-C2+ |
| 29 | Shared credential use **SHALL** be explicitly recorded, scope-bounded and revocation-impact assessed. | AG-C2+ where shared |
| 30 | Each delegation hop **SHALL** have independently verified, type-aware scope attenuation. | AG-C3+ |
| 31 | Cryptographic identity rotation **SHALL** preserve logical identity and historical attribution. | AG-C2+ |
| 32 | Ephemeral runtime identity **SHALL** remain bound to a governed logical sub-agent identity. | AG-C3+ where ephemeral instances are used |
| 33 | High-impact or materially irreversible actions **SHALL** receive applicable step-up verification and canonical action display. | all applicable classes |
| 34 | Delegation chains **SHALL** reject repeated logical agent principals in the active ancestry path. | AG-C3+ |
## 14. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Sub-agent without its own identity | PROHIBITED | AG-C3+ |
| Delegation without chain record | PROHIBITED | AG-C3+ |
| Attestation below class minimum | PROHIBITED | all |
| Authority amplification through delegation | PROHIBITED | AG-C3+ |
| Trust inheritance between agents | PROHIBITED | AG-C3+ |
| Risk-based policy without enforcement | PROHIBITED | AG-C3+ |
| JIT without bounded duration | PROHIBITED | AG-C3+ |
| SDK as a mandatory dependency | PROHIBITED | any |
| Agent inheriting service account permissions | PROHIBITED | AG-C2+ |
| Downstream credential exposed in agent context | PROHIBITED | AG-C2+ |
| Reuse of original token across delegation hops | PROHIBITED | AG-C3+ |
| Identity format tied to a specific vendor | PROHIBITED | all |
| Treating OIDC user identity as workload attestation, or workload identity as human authentication | PROHIBITED | all |
| Replaying expired, revoked or consumed one-time delegation manifest | PROHIBITED | AG-C3+ |
| Credential reusable across unrelated tasks, audiences or delegation hops | PROHIBITED | AG-C3+ |
| Delegation link without intent manifest | PROHIBITED | AG-C3+ |
| Intent mutation through recursive delegation | PROHIBITED | AG-C3+ |
| Attribution chain break | PROHIBITED | AG-C3+ |
| Broker modifiable by agent | PROHIBITED | AG-C2+ |
| Broker using agent's execution identity | PROHIBITED | AG-C2+ |
| Intent manifest discarded after revocation | PROHIBITED | AG-C3+ |
| Secret-bearing agent artifact distributed without required checks | PROHIBITED | AG-C2+ |
| Management API returning secret values in agent, connector or administrative objects | PROHIBITED | AG-C2+ |
| Treating deletion of an exposed credential as revocation without issuer-side invalidation and verification | PROHIBITED | AG-C2+ |
| Shared credential reuse across distinct agents without explicit authorization and scope/boundary controls | PROHIBITED | AG-C2+ where shared |
| Agent-accessible or agent-usable human approval authenticator | PROHIBITED | AG-C3+ |
| Subject-only impersonation used to represent agent delegation | PROHIBITED | AG-C3+ |
| Cyclic delegation chain containing a repeated logical agent principal | PROHIBITED | AG-C3+ |
| Prior actors in nested RFC 8693 `act` claims treated as current principals in access-control decisions | PROHIBITED | AG-C3+ |
## 15. Requirement Level Summary (AG3)
| Section | Level | Applies To |
| --- | --- | --- |
| §4 Agent Identity Record | **MUST** | all |
| §4.1 Independent principal | **MUST** | AG-C2+ |
| §4.2 Cryptographic agent ID | **MUST** | AG-C2+ |
| §4.3 Identity vs execution role | **MUST** | AG-C2+ |
| §4.4 Subject–actor separation | **MUST** | AG-C2+ when a human initiator or delegated subject exists; otherwise AG-C3+ |
| §4.5 Enterprise IdP integration | **MUST** | AG-C2+ |
| §4.6 Downstream credential isolation | **MUST** | AG-C2+ |
| §4.7 Credential brokering | **MUST** | AG-C2+ |
| §4.8 Traceable identity | **MUST** | all |
| §4.9 Open identity standard | **MUST** | all |
| §4.10 On-behalf-of identity | **SHOULD** | AG-C3+ |
| §4.11 Secret-bearing artifact protection | **MUST** | AG-C2+ |
| §4.12 Runtime secret non-inheritance and process isolation | **MUST** (where applicable) | AG-C2+ |
| §4.13 Management API secret non-disclosure | **MUST** | AG-C2+ |
| §4.14 Exposed administrative credential response | **MUST** | AG-C2+ |
| §4.15 Shared credential source and material governance | **MUST** | AG-C2+ where shared |
| §5 Attestation levels | **MUST** | per class table |
| §6 Delegation Chain | **MUST** | AG-C3+ |
| §6.1 Per-hop credential and verified scope attenuation | **MUST** | AG-C3+ |
| §6.2 Standardized token exchange | **MUST** | AG-C3+ |
| §6.3 Task-scoped credentials | **MUST** | AG-C2+; delegation-hop binding additionally AG-C3+ |
| §6.4 Credential mode classification | **MUST** | AG-C2+ |
| §6.5 Cryptographic intent binding | **MUST** | AG-C3+ |
| §7 Authority non-amplification | **MUST** | AG-C3+ |
| §8 Sub-agent creation | **MUST** | AG-C3+ |
| §9 Risk-based conditional access | **SHOULD** | AG-C3+ |
| §9.1 Step-up verification | **MUST** | AG-C3+; all classes where the independent impact/reversibility trigger applies |
| §10 JIT access | **SHOULD** | AG-C3+ |
| §11 Cross-agent trust | **MUST** | AG-C3+ |
| §12 Identity SDK | **MAY** | any |
## 16. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** all

An agent has authority only within its logical identity, attestation, execution context, delegation chain and Access Package. Cryptographic key rotation **SHALL** preserve logical identity and historical attribution. Risk-based conditional access and JIT strengthen control without creating authority; no trust is transferred between agents automatically. Every delegation link is cryptographically bound to a stable intent identifier and fingerprint, with verifiable signer identity, bounded validity and replay protection, so that each action can be attributed hop by hop to its root authority; the root signer **SHALL** be authorized and independent of the agent runtime. Delegated authority **SHALL** be no broader than the type-aware intersection of parent authority, governance boundary, delegated scope and child constraints; cyclic delegation paths containing a repeated logical agent principal **SHALL** be rejected. Credentials **SHALL** be task-scoped for AG-C2+ and additionally bound to the delegation hop for AG-C3+; sender-constrained binding **SHOULD** be used for AG-C3+ delegation credentials, subject to stricter policy. Revocation **SHALL** render dependent credentials and downstream delegation unusable within the applicable propagation and freshness bounds. High-impact or materially irreversible actions **SHALL** receive the applicable step-up verification and canonical action display. The credential broker is independent of the agent and distinct in identity; the agent cannot modify the broker or impersonate it. Intent manifests are preserved as evidence even after the chain is revoked.

## 17. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG3 |
| Title | Identity, Delegation & Attestation |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A23, A24, A27 |
| Covers | Agent identity, attestation, delegation chain, cryptographic intent binding, risk-based access, JIT, credential brokering |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
