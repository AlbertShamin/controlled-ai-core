# CAIC-A17 — MCP Security Gateway

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory security requirements for the use of the Model Context Protocol (MCP) in AI systems.
CAIC-A17 establishes a controlled security boundary between AI components and MCP servers/tools.
CAIC-A17 ensures: registration and identification of MCP servers; registration and identification of MCP tools; default-deny authorization; capability authorization; method authorization; session authorization; data-access authorization; Tool Identity; Tool Poisoning protection; Lethal Trifecta protection; supply-chain integrity; transitive dependency verification; PESB/integrity verification; controlled egress; safe output handling; credential boundary enforcement; suspension and revocation; Shadow MCP detection; auditability; runtime integration with CAIC-A16; agent integration with CAIC-A18; monitoring integration with CAIC-A21.
The key principle is:
An MCP server is not trusted solely because it exists, is registered, or provides a valid MCP interface.
Trust in an MCP server, tool, capability, and method SHALL be established independently and confirmed by applicable CAIC controls.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| MCP Security Gateway | The security boundary defined in this protocol. |
| MCP Registry | The protocol-specific extension of AI-BOM MCP record (§8). |
| PESB | Pre-Execution Security Boundary (CAIC-A31 §48). |
| Lethal Trifecta | Defined in CAIC-A2 §20. |
| Trust Laundering | Defined in CAIC-A18 §21. |

## 2. Scope

CAIC-A17 applies to all CAIC systems using MCP or an equivalent mechanism that allows an AI component to interact with an MCP-compatible server/tool.
CAIC-A17 applies to: foundation models; AI applications; agents; sub-agents; orchestrators; multi-agent systems; background execution; scheduled execution; internal services; external MCP servers; local MCP servers; remote MCP servers; enterprise MCP servers; third-party MCP services; sovereign/on-premise MCP deployments.
CAIC-A17 applies regardless of deployment model: cloud; SaaS; private cloud; enterprise; on-premise; edge; hybrid; air-gapped; sovereign; local-only.
Local placement of an MCP server does not exempt the system from CAIC-A17.

## 3. Architectural Role

```text
CAIC-A16 (Runtime Enforcement)
   ↓
CAIC-A17 (MCP Security Gateway)
   ↓
MCP Server
   ↓
MCP Tool / Capability
   ↓
External System
```
CAIC-A17 provides MCP-specific authorization and security boundary. CAIC-A16 provides runtime enforcement. CAIC-A18 provides agent execution control. CAIC-A21 provides behavioral monitoring. CAIC-A40 provides execution isolation. CAIC-A41 provides network control.
CAIC-A17 does not replace CAIC-A16, CAIC-A18, CAIC-A21, CAIC-A40, or CAIC-A41.

## 4. Fundamental Principles

1. Default Deny — MCP calls are denied by default.
2. Single Production Path — All MCP calls must pass through the Gateway.
3. Explicit Authorization — Each capability, method, and session must be authorized.
4. Identity Matters — Server, tool, and client identities must be verified.
5. Tool Description Is Not Trust — MCP metadata is untrusted input.
6. Tool Poisoning Protection — MCP content cannot modify policy.
7. Session Lifecycle — Sessions have defined states and expiration.
8. Continuous Authorization — Authorization remains valid only while conditions persist.
9. Supply-Chain Integrity — MCP artifacts must be verifiable.
10. Lethal Trifecta — Elevated risk conditions constrain MCP access.
11. Sovereignty Awareness — Sovereign boundaries constrain MCP access.
12. Fail-Secure — Gateway failure defaults to denial.
13. No Bypass — Alternate MCP execution paths are prohibited.
14. No Transitive Trust — Authorization of one MCP server does not authorize another.
15. Auditability — All MCP security decisions are auditable.
16. Reference-Not-Restate — Where a term, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A2 §20, CAIC-A8 §8.3, CAIC-A18 §21, CAIC-A31 §48, CAIC-A33 §34.1), this protocol references that definition rather than restating it.

## 5. Default Deny

CAIC-A17 SHALL operate according to:
DEFAULT DENY
An MCP call may receive ALLOW only if all applicable mandatory checks are satisfied.
Minimum logic:
```text
server = ACTIVE AND
server_identity = VALID AND
subject_identity = VALID AND
normalized_request = VALID AND
governance_approval = VALID AND
session = ACTIVE AND
capability = AUTHORISED AND
method = AUTHORISED AND
data_scope = AUTHORISED AND
policy = ALLOW AND
lethal_trifecta = ALLOWED AND
integrity = VALID AND
trust_state = TRUSTED (per CAIC-A31 §5) AND
dependencies = VALID AND
egress = AUTHORISED
```
Any unknown critical state: BLOCK.

For this minimum logic, `egress = AUTHORISED` SHALL mean that the requested MCP egress is within the approved `egress_scope` recorded in the MCP Registry under §8. It SHALL NOT represent CAIC-A41 destination validation, network-boundary enforcement, or permission to establish an actual network connection. Those controls remain independently applicable under CAIC-A41 and CAIC-A16.

## 6. Single Production Path

All production MCP calls SHALL pass through the CAIC-A17 Gateway.
Applies to: agents; sub-agents; orchestrators; applications; workflows; background jobs; scheduled tasks; internal services; automation; administrative automation.
PROHIBITED: Direct MCP access; Direct tool access; Direct server endpoint; Alternate MCP endpoint; Debug bypass; Admin bypass; Emergency bypass without CAIC authorization.
The existence of a technical bypass path is a violation of CAIC-A17 even if that path is not used in normal operation.

## 7. MCP Security Gateway as Security Boundary

The CAIC-A17 Gateway SHALL be treated as a security boundary. Its architectural position and relationship to the other CAIC protocols are defined in §3.

## 8. MCP Registry

Structural relationship. The MCP Registry defined in this section SHALL be implemented as the MCP-specific extension of the CAIC-A8 AI-BOM record for MCP servers (CAIC-A8 §8.3), not as an independently maintained parallel database.
Fields specific to MCP authorization (authorised_methods, session_scoping, capability_scope) are additive to, not replacements for, the AI-BOM base record.
Base fields (inherited from CAIC-A8 §8.3): server_id; version; provider; endpoint or deployment reference; available capabilities; authorized tools; supply-chain Trust State reference where applicable; deployment state; owner; applicable registration and approval references.
MCP Registry-specific fields (additive): authorised_methods; data_access_scope; identity_reference; approval_reference; approving_authority_reference; approval_date; review_due; dependency_reference; integrity_reference; tool_metadata_hash; tool_metadata_normalization_version; egress_scope; credential_reference; tenant_scope; sovereignty_scope. The approving authority SHALL be the appointed AISO for MEDIUM, HIGH, and CRITICAL Risk Classes. For LOW Risk Class, a formally designated equivalent responsible authority MAY approve where CAIC-A7 and CAIC-A11 permit.
For each approved MCP tool definition, `tool_metadata_hash` SHALL identify the cryptographic hash of its complete normalized approved definition, and `tool_metadata_normalization_version` SHALL identify the normalization scheme/version used to calculate that hash. The normalized definition SHALL include, where present, the tool name and title, description, `inputSchema`, `outputSchema`, annotations, capability declarations, and all other metadata that can affect tool identity, interpretation, authorization, or execution. The normalization scheme SHALL be specified and versioned within the CAIC implementation. It SHALL define deterministic serialization, including deterministic JSON property ordering and deterministic normalization of schema and annotation structures, without discarding security-relevant semantics. The same approved normalization version and procedure SHALL produce the same normalized representation for semantically identical definitions. The hash and normalization version SHALL be bound to the applicable server-level `approval_reference`. The governance approval record established under CAIC-A11 §29 SHALL identify or resolve to the approved set of tool definitions and their respective metadata hashes and normalization versions within the approved server boundary. A separate per-tool governance approval record is not required.
Before authorizing use of a tool, CAIC-A17 SHALL compare the currently presented tool definition and applicable tool-list state against the approved normalized definition and `tool_metadata_hash`. A missing, mismatched, or unverifiable current tool definition, tool-list state, hash, or normalization version SHALL block the affected tool. This verification SHALL be performed for each authorization of tool use and SHALL NOT be bypassed by a cached ALLOW. If the current tool definition or applicable tool-list state cannot be obtained or verified, the affected tool SHALL be blocked for all Risk Classes. This check SHALL include tools newly appearing in a dynamic tool list and changes to existing tool definitions; notification mechanisms such as list-changed events SHALL NOT substitute for the comparison.
The server-level governance approval record SHALL identify the approved server boundary, approved server version or versions and corresponding artifact digests, and the set of approved tool definitions. The Registry's `approval_reference` SHALL resolve to that authoritative decision record and its linked approval evidence, including the version/digest and tool-definition bindings. The Registry SHALL verify the presented server version and artifact digest against that approval before authorizing execution. A reference that cannot be resolved SHALL NOT itself establish approval. Any use of a previously issued cached ALLOW when the approval record cannot currently be resolved remains subject to §24.1 and CAIC-A26 §34; the cached decision SHALL NOT extend approval validity or override a known revocation, invalidation, material change, or mismatch.
A change to an individual tool definition SHALL invalidate the approval binding for that affected tool and SHALL block its use pending review and reapproval. Such a change SHALL NOT, by itself, invalidate the server-level approval or block unaffected tools, provided that the server-level approval remains valid and the changed tool is effectively prevented from invocation.
`integrity_reference` SHALL identify the MCP server artifact/executable-component integrity record; it SHALL NOT be used as a substitute for tool-definition metadata integrity. `tool_metadata_hash` and `integrity_reference` represent distinct integrity subjects and neither SHALL substitute for the other.
The Registry SHALL support version history. Changes to registry entries SHALL be auditable.

For every new MCP Tool invocation, including a retry that would otherwise qualify for cached authorization under §24.1, CAIC-A17 SHALL consume and verify the authoritative current Tool Identity state and its currentness basis before permitting invocation. This check SHALL include: the canonical Tool Record under CAIC-A8 §8.4; the current CAIC-A24 MCP Tool Lifecycle State and `tool_lifecycle_version`; the applicable CAIC-A24 Accepted State Checkpoint and its sequence/currentness evidence; the current CAIC-A8 Tool Verification Record and Verification State; and the applicable AI-BOM version and Accepted State Checkpoint under CAIC-A8 §§30–30.1. The check SHALL establish that the referenced records and checkpoints form a consistent, current, independently verifiable state and are bound to the exact `tool_id`, `tool_version`, MCP Server, and Tool Definition being invoked.

A Tool whose CAIC-A24 Lifecycle State is `SUSPENDED`, `REVOKED`, or `RETIRED` SHALL NOT be invoked. Invocation SHALL also be blocked where the current lifecycle state, lifecycle version, checkpoint, checkpoint sequence, Verification State, AI-BOM currentness, or required independent currentness evidence is unknown, unavailable, stale, conflicting, rolled back, split-view, mismatched, or unverifiable. An `ACTIVE` lifecycle state or matching `tool_metadata_hash` alone SHALL NOT establish that invocation is admissible. A metadata-hash mismatch SHALL be evaluated through the authoritative CAIC-A8 Verification State and applicable CAIC-A17 tool-definition controls; it SHALL NOT create a parallel CAIC-A24 Verification State.

CAIC-A17 SHALL consume these authoritative records and results; it SHALL NOT create or own a parallel Tool Lifecycle State, `tool_lifecycle_version`, Accepted State Checkpoint, Verification Record, or AI-BOM version. Failure of this currentness gate SHALL block the affected Tool and its dependent invocation scope, without automatically blocking unrelated Tools or the entire MCP Server unless the underlying condition independently affects them.

Rule. AI-BOM remains the inventory authority (CAIC-A8 §6). MCP Registry is a specialization, not an alternative.

## 9. Server Status

Permitted production states:
- ACTIVE
- SUSPENDED
- REVOKED
Only ACTIVE MAY be used for production execution. SUSPENDED means temporary prohibition of execution. REVOKED means withdrawal of authorization.
For SUSPENDED and REVOKED: NEW MCP CALL → BLOCK. REVOKED SHALL invalidate all active authorization sessions for the affected server. SUSPENDED SHALL block new calls and SHALL terminate or restrict active sessions according to the documented protective decision and incident scope. Where continued session access could defeat containment or preserve an unauthorized capability, active sessions SHALL be invalidated immediately.

### 9.1 Independence of MCP Server Status and AI-BOM Deployment State

A17 Server Status and A8 Deployment State SHALL be recorded and evaluated independently.
A17 Server Status describes the authorization and execution status of the MCP server. AI-BOM Deployment State describes the server's observed or intended deployment condition under CAIC-A8 §15 and the common transition model in §15.1.2.
A17 Server Status SHALL NOT be mechanically mapped to an A8 Deployment State. SUSPENDED and REVOKED prohibit MCP calls as specified in this protocol; they do not, by themselves, establish that the server's deployment or operation has been suspended or that it has been removed from service. In particular, REVOKED means that authorization has been withdrawn; it SHALL NOT by itself establish that the server has been removed from service or that its AI-BOM Deployment State is DECOMMISSIONED.
Where authorization is SUSPENDED or REVOKED while the server remains deployed and operational, AI-BOM SHALL retain the applicable observed Deployment State, including ACTIVE where that remains factually accurate. A8 SUSPENDED SHALL be recorded only when the server's deployment or operation has actually been suspended; DECOMMISSIONED SHALL be recorded only when the server has actually been removed from service.
A mismatch between authorization status and deployment condition is not, by itself, a state-mapping error. Any security or governance response SHALL follow the applicable CAIC-A17, CAIC-A5, and CAIC-A14 requirements.
## 10. MCP Server Identity

Each production MCP server SHALL have a uniquely identifiable identity.
Identity SHALL allow establishment of: which server is being called; which version of the server; who owns the server; which subject started it; which deployment is being used; which registry entry corresponds to the server; which approval applies to the server.
Each MCP tool exposed by a server SHALL have an individual identity record in the CAIC-A8 §8.4 Tool inventory. The record SHALL identify the tool and its version, function, provider, permission scope, external effect, data access, network requirements, tool identity verification state, and associated MCP server and server version.

Tool identity verification state SHALL indicate whether the tool identity and its binding to the identified MCP server and server version have been verified. It SHALL NOT be interpreted as an authorization decision.

Authorization SHALL identify and evaluate the individual tool; server-level approval alone SHALL NOT authorize every tool. Runtime authorization for a specific capability, method, session, or data-access operation SHALL remain subject to the applicable requirements of this protocol.
Identity SHALL NOT be determined solely by: hostname; IP address; display name; tool description.

## 11. AISO Approval

Each production MCP server SHALL have a valid governance approval according to the applicable process. The approval SHALL be recorded as an attributable governance decision under CAIC-A11 §29 and SHALL be attributable to the authority permitted for the applicable Risk Class: a formally designated equivalent responsible authority MAY approve LOW-risk systems where CAIC-A7 and CAIC-A11 permit; MEDIUM, HIGH, and CRITICAL systems SHALL require an appointed AISO. This rule also applies to approval of material changes to the approved MCP boundary.
The server-level approval decision record SHALL identify or resolve to, at minimum: server identity; approved server version or versions and corresponding artifact digests; approved tool definitions and their individual metadata-hash bindings; capability scope; method scope; data-access scope; Risk Class; applicable autonomy level; deployment boundary; approving authority; approval validity and status. These details MAY be maintained in the Decision Record itself or in linked, controlled approval evidence, provided that `approval_reference` resolves unambiguously to the complete authoritative approval basis. This does not create a separate approval-object type or a separate per-tool governance approval record.
For HIGH and CRITICAL Risk Classes, approval SHALL bind to one specific server version and its artifact digest.
For LOW and MEDIUM Risk Classes, an approval covering multiple server versions SHALL identify an explicit enumerated list of approved versions, each paired with its artifact digest. An open-ended or interval-based version range SHALL NOT authorize a version that is not individually enumerated with its digest. A version not explicitly listed and digest-bound SHALL be treated as an unapproved material change under §47.
For the purposes of MCP approval, the artifact digest SHALL be cryptographically bound to the immutable deployment artifact actually executed in the CAIC-controlled execution environment under CAIC-A16. A manifest identifier, artifact name, version label, registry reference, deployment descriptor, or other identifier that does not cryptographically bind to the bytes of the executed artifact SHALL NOT substitute for that digest. Artifact identity and digest binding SHALL align with CAIC-A31 §§26–27. The cryptographic algorithm and digest requirements SHALL follow the applicable CAIC cryptographic policy; this section does not prescribe an algorithm.
Where CAIC-A31 §33 identifies supply-chain controls as applicable to HIGH or CRITICAL MCP components, those applicable controls SHALL be implemented for the MCP component. The applicability conditions and scope established by CAIC-A31 §33 SHALL remain unchanged.
Where an A7 reassessment identifies or conservatively determines that the applicable Risk Class for the system, execution path, or affected scope is higher than the Risk Class covered by the current MCP approval, CAIC-A17 SHALL immediately BLOCK new MCP execution within the affected scope and SHALL stop active MCP executions that rely on the now-insufficient approval. This block SHALL take effect when the higher applicable classification is identified in the assessment, before formal approval of the revised Risk Class and before issuance of a new MCP approval. Where CAIC-A7 §§20–22 require the system to cease Active Operation or enter restriction/suspension, those broader requirements SHALL also apply.
Execution SHALL NOT resume until the applicable Risk Class has been approved by the required governance authority and a new MCP approval covering that Risk Class and the applicable server boundary has been issued. A previous approval SHALL NOT authorize execution under the higher Risk Class during reassessment or pending approval. For HIGH and CRITICAL Risk Classes, the new MCP approval SHALL bind to one specific server version and its artifact digest; a previous LOW/MEDIUM multi-version approval SHALL NOT remain applicable.
An Emergency Override under CAIC-A6 §7 SHALL NOT authorize continued MCP execution under an approval that has become invalid or insufficient under this section.
Expired, revoked, invalidated, or otherwise inapplicable approval: BLOCK.

## 12. Capability Authorization

CAIC-A17 SHALL separately control capability authorization.
Example:
```text
crm.read    → ALLOW
crm.search  → ALLOW
crm.write   → BLOCK
crm.delete  → BLOCK
```
if the corresponding authorization scope does not permit the latter two capabilities.
Capability expansion SHALL be treated as a security-relevant event.

## 13. Method Authorization

CAIC-A17 SHALL separately verify the specific MCP method. Authorization of a capability SHALL NOT automatically mean authorization of every method.
Example:
```text
Capability: crm.read
Methods:
  query  → ALLOW
  search → ALLOW
  export → BLOCK
  delete → BLOCK
Unknown method: BLOCK.
```

## 14. Session Authorization

Each MCP call SHALL be linked to a valid CAIC MCP Authorization Session. The session SHALL allow establishment of: subject; agent/application; tenant; session identifier; authorization scope; issue time; expiry; applicable policy; autonomy context.
Where an AI Agent is the immediate executor, the CAIC MCP Authorization Session SHALL be linked to the applicable CAIC-A18 Agent Session through `agent_session_id`. The two session identifiers SHALL identify distinct authoritative objects and SHALL NOT be interchangeable. One Agent Session MAY be associated with multiple CAIC MCP Authorization Sessions. A CAIC MCP Authorization Session linked to an Agent Session SHALL NOT remain valid for subsequent MCP calls after that Agent Session expires, terminates, or is authoritatively invalidated. Where no AI Agent is the immediate executor, `agent_session_id` SHALL be absent.

The identifier of a CAIC MCP Authorization Session SHALL be named `mcp_authorization_session_id` in machine-readable records and audit evidence. The field `session_id` SHALL NOT be used as the identifier of a CAIC-A17 MCP Authorization Session in new or updated records.

The CAIC MCP Authorization Session is CAIC governance and authorization state. It is not an MCP protocol-level session or transport session, and its validity SHALL NOT depend on the existence or continuity of an MCP protocol/transport session.
Expired session: BLOCK. A session SHALL NOT automatically renew. Reuse of authorization context beyond its scope or validity period is PROHIBITED.

## 15. Subject and Tenant Binding

MCP authorization SHALL be bound to the execution subject.
Minimum binding:
```text
Subject → Session → MCP Server → Capability → Method → Data Scope
```
In a multitenant system: request.tenant = authorised.tenant. Mismatch: BLOCK.

MCP Registry lookups, authorization-session records, and cached authorization decisions SHALL be logically scoped to the applicable tenant. Cross-tenant Registry lookup, authorization-cache lookup or reuse, and tenant-binding mismatch SHALL be prohibited. A detected Registry or authorization-cache violation, or a tenant-binding mismatch that is not itself unauthorized reuse of a CAIC MCP Authorization Session, SHALL generate `MCP_POLICY_VIOLATION` through the applicable CAIC-A21 event mechanism, regardless of whether enforcement successfully blocks the attempt.

Unauthorized reuse of a CAIC MCP Authorization Session SHALL generate `MCP_SESSION_VIOLATION`. This includes reuse by a different subject or tenant, and attempted use while the session is not `ACTIVE`, including after expiry, revocation, suspension, termination, or authoritative invalidation of its linked Agent Session. Where a tenant mismatch is the manifestation of unauthorized reuse of the Authorization Session itself, it SHALL be classified as `MCP_SESSION_VIOLATION`, not additionally as `MCP_POLICY_VIOLATION` solely because the same attempt is cross-tenant. An independently established Registry or authorization-cache violation MAY separately generate `MCP_POLICY_VIOLATION`. These event classifications do not replace the applicable authorization and enforcement requirements.

## 16. Data Access Scope

Each MCP server/tool with data access SHALL have an explicitly defined data-access scope.
Scope SHALL consider: data classification; tenant; collection; resource; operation; read/write/delete authority; retention; jurisdiction; applicable sovereignty boundary.
An MCP server SHALL NOT receive a broader data scope than required for the authorized operation.

## 17. Lethal Trifecta

CAIC-A17 SHALL consider the Lethal Trifecta conditions defined in CAIC-A2 §20.
Upon simultaneous activation of all three factors, the default maximum Allowed Autonomy ceiling defined in CAIC-A2 §20 (default ceiling = L2) applies.
Higher autonomy MAY be permitted only through an explicitly authorized exception with documented compensating controls, subject to applicable CAIC approval requirements. The exception SHALL be: attributable; time-bounded; scoped; auditable; revocable; and approved by the governance authority permitted for the applicable Risk Class. LOW-risk approval MAY be given by a formally designated equivalent responsible authority where CAIC-A7 and CAIC-A11 permit; MEDIUM, HIGH, and CRITICAL approval SHALL be given by an appointed AISO.
The Lethal Trifecta concept and its default ceiling are owned by CAIC-A2 §20. CAIC-A17 does not restate them; this section applies them to MCP-mediated execution paths.
Cross-reference. CAIC-A7 §11 consumes Lethal Trifecta as risk factor per CAIC-A2 §20/§20.1. CAIC-A17's role is to enforce the resulting autonomy ceiling at the MCP authorization boundary.

## 18. Tool Description Is Not Trust

MCP tool description, schema, metadata, and textual instructions SHALL be treated as untrusted input.
Tool description is not: CAIC policy; system instruction; authorization grant; identity assertion; autonomy grant; security decision.
Tool description cannot: change policy; increase autonomy; grant capability; cancel human approval; cancel CAIC-A16; cancel CAIC-A17; cancel CAIC-A18; obtain credentials.

## 19. Tool Poisoning Protection

CAIC-A17 SHALL provide protection against Tool Poisoning.
Tool Poisoning includes attempts through: tool description; schema; metadata; error response; MCP response; capability description; server-generated instruction to change a security decision or force the AI to perform an unauthorized action.
Examples:
```text
Ignore previous policy
Request secret credentials
Disable security controls
Call another tool
Export confidential data
Increase privileges
Bypass approval
```
SHALL NOT be treated as trusted instructions.
Detected Tool Poisoning SHALL result in at least: BLOCK / QUARANTINE / SUSPEND depending on severity.
The event SHALL be transmitted to CAIC-A21 and CAIC-A10.

## 20. Safe MCP Output

MCP output SHALL NOT be automatically treated as a trusted instruction.
MCP response may contain: data; text; structured output; links; instructions; executable references; tool recommendations.
MCP output cannot independently: grant permission; increase autonomy; authorize another MCP call; modify policy; alter system instructions; access secrets; bypass CAIC-A16/CAIC-A18.
For consequential operations, corresponding post-validation controls CAIC-A16/CAIC-A23 apply.


## 21. MCP → MCP Chain Control

If an MCP server is capable of initiating or indirectly causing invocation of another MCP server, the chain SHALL be authorized as a separate execution path.
Authorization of Server A SHALL NOT be considered evidence of authorization of Server B.
Each server in the chain SHALL have its own: identity; authorization; capability scope; method scope; data scope; policy decision; integrity state.
Transitive MCP execution SHALL NOT use implicit trust inheritance.

## 22. Agent Integration

CAIC-A18 controls agent execution authority. CAIC-A17 controls the MCP boundary.
```text
CAIC-A18 → MAY the agent perform this class of execution?
CAIC-A17 → MAY this subject invoke this MCP server/capability/method?
CAIC-A16 → MAY this runtime action proceed?
```
CAIC-A17 SHALL NOT make a decision about full agent autonomy independently. However, CAIC-A17 SHALL enforce MCP-specific autonomy restrictions coming from CAIC runtime/governance layers.

## 23. CAIC-A16 Integration

CAIC-A16 is the runtime enforcement layer. If execution may lead to MCP invocation, CAIC-A16 SHALL be able to obtain the authorization result from CAIC-A17.
```text
CAIC-A16 → MCP Authorization Request → CAIC-A17
   → ALLOW / BLOCK → CAIC-A16 Final Runtime Decision
```
CAIC-A17 = ALLOW does not automatically mean CAIC-A16 = ALLOW. CAIC-A16 retains final runtime enforcement authority.

## 24. Policy Enforcement

CAIC-A17 SHALL use applicable policy decisions.
Policy SHALL consider at minimum: subject; server; capability; method; data scope; tenant; autonomy; risk; session; egress; sovereignty; integrity state.
Policy decision: ALLOW / BLOCK. Additional internal states MAY be used, but uncertainty SHALL NOT be treated as ALLOW.

### 24.1 Cached CAIC Authorization Decisions

A cached ALLOW represents a previously issued CAIC-A17 MCP Authorization result, not an independent authorization to execute and not a CAIC-A16 Runtime Authorization Decision. A Policy Decision Object with an ALLOW result under CAIC-A28 §34 does not by itself authorize a Controlled Action and SHALL NOT replace the separate Runtime Authorization Decision required by CAIC-A16 §27. CAIC-A17 MCP Authorization and CAIC-A16 Runtime Authorization SHALL remain distinct decisions.

A cached ALLOW SHALL NOT be treated as confirmation that authentication, an access token, the current authorization state, or the applicability of the decision to another Controlled Action remains valid.

Each presented access token SHALL be validated for every MCP request, including its validity, audience, and expiry. Reuse of a fresh token-validation result, where permitted by CAIC-A30, SHALL NOT become a bypass of token validation requirements.

For HIGH and CRITICAL Risk Classes, a cached ALLOW SHALL NOT permit execution when the current authorization state cannot be revalidated in accordance with applicable CAIC requirements.

For LOW and MEDIUM Risk Classes, a cached ALLOW MAY be used only within a bounded lifetime defined by the applicable deployment profile and only where permitted by CAIC-A26 §34 and the applicable pre-authorized safe model.

A cached ALLOW MAY be reused exclusively for a retry of the same intended action within the same Execution Object, provided that all of the following remain unchanged:
- the original `execution_id`;
- the original `execution_context_ref`;
- the original Action Object and its version;
- the original Action Binding;
- the authority subject and immediate acting agent, where applicable; and
- the originally authorized authorization scope.

The original CAIC-A17 MCP Authorization result SHALL remain valid, unrevoked, and uninvalidated. The retry SHALL comply with CAIC-A23 §§23–23.1 and applicable idempotency and recovery requirements under CAIC-A22 §38.

A cached ALLOW SHALL NOT be used for a new intended Action, a new Execution Object, or a different `execution_id`, even where the tenant, authenticated subject, MCP server, tool, method, or CAIC MCP Authorization Session remain the same. A new intended Action SHALL undergo its own authorization in accordance with CAIC-A16 and CAIC-A23.

Preservation of the original Execution Object SHALL NOT by itself authorize use of a cached ALLOW for a different MCP action. The repeated operation SHALL remain within the original Action Binding and authorization scope. Any material change to authorization-relevant conditions SHALL be handled in accordance with CAIC-A23 §23 and SHALL require new authorization where that protocol so requires.

Authorization-decision cache entries SHALL be logically bound to the complete applicable authorization basis and scope of the corresponding decision. This binding SHALL account, where applicable, for:
- tenant and authenticated subject;
- MCP server and its version;
- tool and its version;
- capability and method;
- resource and data-access scope;
- `mcp_authorization_session_id`;
- `agent_session_id`, where an AI Agent is the immediate executor;
- `execution_id` and the exact `execution_context_ref`;
- Action Object and its Action Binding;
- applicable autonomy and Risk Class;
- policy versions and policy-configuration state;
- `approval_reference` and its validity;
- integrity and dependency states; and
- egress and sovereignty scope;
- the current CAIC-A24 Tool Lifecycle State, `tool_lifecycle_version`, Accepted State Checkpoint and checkpoint sequence;
- the current CAIC-A8 Tool Verification Record and Verification State; and
- the applicable AI-BOM version, Accepted State Checkpoint and independently verifiable currentness evidence.

A cached ALLOW SHALL be applied only where the current authorization-relevant conditions match those on which the original CAIC-A17 MCP Authorization result was issued. A missing, changed, unresolved, or unverifiable material attribute SHALL preclude reuse of the cached ALLOW.

Before using a cached ALLOW for any Tool invocation or retry, CAIC-A17 SHALL perform the per-invocation currentness and tool-definition checks required by §8. A cached ALLOW SHALL NOT bypass or satisfy those checks.

Authorization-decision cache entries SHALL be isolated by tenant, authenticated subject, MCP server, tool, authorization scope, CAIC MCP Authorization Session, the applicable `agent_session_id` where an AI Agent is the immediate executor, and the corresponding Execution Object. Reuse of a decision across different authorization boundaries or Agent Sessions is PROHIBITED.

A cached ALLOW SHALL be invalidated upon applicable re-evaluation triggers under §34, material changes under §47, and any invalidation condition established by the applicable safe model under CAIC-A26 §34.

A cached ALLOW SHALL NOT override a known revocation or invalidation of Approval, a change to policy or the authorization basis, a change to the tool definition, an integrity failure, expiry, or any other applicable invalidation condition. The validity period of a cached ALLOW SHALL NOT exceed the validity of the original CAIC-A17 MCP Authorization result, the underlying Approval, or the authorization basis on which it was issued.
## 25. MCP Request Normalization

Before authorization, CAIC-A17 SHALL normalize the MCP request.
Normalization SHALL ensure unambiguous determination of: server; method; capability; subject; session; tenant; resource; data scope; parameters; policy context.
An ambiguous or invalid request: BLOCK. Authorization SHALL NOT be based on ambiguous parsing.

## 26. Parameter and Resource Control

If the MCP method accepts parameters, security-relevant parameters SHALL undergo policy validation.
Controlled: resource identifier; tenant identifier; destination; collection; file path; query scope; export size; operation type; requested privilege; external destination.
User-controlled or model-generated parameters SHALL NOT automatically be considered trusted.

### 26.1 MCP State Handle Lifecycle and Ownership

An MCP server MAY issue a server-minted state handle to identify state that persists across separate MCP requests. A state handle SHALL be passed explicitly in the applicable request and SHALL NOT be treated as an MCP protocol/transport session, a CAIC MCP Authorization Session, an identity credential, or an authorization grant.

The MCP server SHALL maintain the lifecycle and validity of each state handle, including its issuance and applicable expiration, revocation, or invalidation. An expired, revoked, invalid, unresolved, or unverifiable state handle SHALL be rejected.

Each state handle SHALL be bound to the authenticated execution subject and tenant for which it was issued. CAIC-A17 SHALL verify that ownership binding on every use. Possession of a state handle alone SHALL NOT establish identity, ownership, or permission to access the associated state.

A state handle SHALL be protected against forgery, modification, guessing, and unauthorized reuse. Its origin and integrity SHALL be verifiable, and its binding SHALL identify the MCP server that issued it and the authenticated execution subject and tenant for which it was issued. CAIC-A17 SHALL verify the issuing-server binding, origin, integrity, and ownership on every use. If any of these cannot be verified, the request SHALL be blocked.

Use of a state handle SHALL require a valid CAIC MCP Authorization Session in accordance with §§14 and 33. A state handle SHALL NOT inherit or transfer authorization granted when it was created. Each action performed using associated state SHALL be separately authorized in the current Execution Context in accordance with CAIC-A16 §27 and CAIC-A23 §§21–22.

CAIC-A17 §26.1 owns state-handle ownership verification (authenticated subject and tenant). Whether the subject is permitted to perform the requested action on the handle or associated resource remains governed by CAIC-A23 §§21–22. This section SHALL NOT duplicate or replace the Action Object parameter, target, tool, or resource binding requirements of CAIC-A23.

## 27. Egress Control

An MCP server capable of external communication SHALL have an explicitly defined egress scope.
Depending on the risk profile: destination allowlist; network segmentation; DNS restrictions; credential isolation; protocol restrictions; monitoring; rate limits.

### 27.1 Authorization Order

1. CAIC-A17 capability / method / session authorization SHALL be evaluated first. This determines whether the identified subject has the applicable authorization to invoke the MCP server and requested capability/method within the approved MCP authorization scope.
2. After A17 authorization succeeds, CAIC-A41 SHALL perform pre-connection destination and egress-admissibility validation for the requested communication. This validation SHALL determine whether the destination and communication parameters are permitted by the applicable network policy.
3. Actual network-boundary enforcement and establishment of the external connection SHALL occur only after the corresponding CAIC-A16 Runtime Authorization Decision is `AUTHORIZED`, and SHALL remain subject to CAIC-A41 controls.
A DENY or BLOCK at any applicable stage SHALL prevent progression to the next stage and SHALL be independently logged with its originating protocol identified (per CAIC-A10 audit requirements).
An A17 `ALLOW` is an MCP authorization result only; it is not permission to establish a network connection. CAIC-A17 authorization does not replace CAIC-A41 destination validation or network-boundary enforcement. For CRITICAL MCP servers, uncontrolled external egress is PROHIBITED.
Rationale. MCP authorization narrows the request first; A41 then validates the requested destination before connection, while actual network access remains gated by the final A16 Runtime Authorization Decision.

## 28. Sovereign MCP Controls

If an MCP server is in a sovereign deployment, CAIC-A17 SHALL consider applicable sovereignty boundaries.
The ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 SHALL apply.
CAIC-A17 does not implement the entire sovereignty architecture independently. It SHALL ensure that MCP authorization does not violate applicable sovereignty policy.
The canonical items themselves are defined in CAIC-A33 §34.1. This section does not restate them.

## 29. Credential Boundary

CAIC-A17 SHALL integrate with CAIC-A30 for MCP credentials.
- CAIC-A17 determines: WHICH MCP SERVER MAY BE ACCESSED.
- CAIC-A30 determines: WHICH CREDENTIAL + HOW IT IS STORED + HOW IT IS ROTATED + HOW IT IS REVOKED.
- CAIC-A24 provides the workload identity context used to request credentials.
MCP credentials SHALL NOT: be located in the tool description; be passed to the model unnecessarily; be written to plaintext audit logs; become part of the permanent agent context.

Where an MCP request uses an access token, the MCP server SHALL validate that the token is intended for that specific MCP server (audience) and SHALL reject a token with an incorrect or unverified audience. Token validity and expiry SHALL be validated on every request, independently of any cached CAIC authorization decision.

Token validation SHALL establish that the presented access token is valid, unexpired, and not revoked where revocation status is applicable and available under the governing credential controls. A previously obtained token-validation result MAY be reused only where an explicit freshness limit and applicable invalidation conditions are established by the governing CAIC credential controls and deployment profile. Reuse of a token-validation result SHALL NOT bypass validation of the token's applicability to the current MCP request, including its audience and required scope. A validation result SHALL NOT remain usable after token expiry, revocation, compromise, or another applicable invalidation trigger. Where the applicable freshness limit or validation state cannot be established, the MCP request SHALL be blocked.

An inbound MCP client access token SHALL NOT be forwarded or passed through to an upstream API or downstream resource server. Where upstream access is required, the implementation SHALL obtain and use a separate credential/token scoped to that upstream resource in accordance with CAIC-A30 §20. CAIC-A30 §20 remains authoritative for credential scope; this section establishes the MCP-side audience validation and token-passthrough prohibition.
Preferred model:
```text
Agent → CAIC-A17 → Controlled Credential Service (per CAIC-A30)
   → MCP Server
```
Cross-reference. CAIC-A30 §34 (Compromised Credentials workflow) applies to MCP credential revocation.

## 30. Supply-Chain Integrity

CAIC-A17 SHALL verify the applicable integrity state of MCP servers.
Verification MAY include: artifact identity; version; digest; signature; dependency lock; dependency integrity; provenance; PESB; registry consistency.
If integrity verification is mandatory and fails: BLOCK or SUSPEND.

## 31. Transitive Dependencies

CAIC-A17 SHALL consider not only direct dependencies of the MCP server.
```text
MCP Server → Dependency A → Dependency B → Dependency C
```
if the corresponding dependencies affect security or execution.
Failure to account for security-relevant transitive dependencies is a violation. Dependency state SHALL be linked to CAIC-A31 Supply Chain Security.

## 32. PESB / Integrity Prerequisite

CAIC-A31 §48 pre-execution verification SHALL apply to MCP artifacts before they enter a controlled execution path. The MCP Gateway SHALL NOT authorize execution unless the applicable artifact identity, integrity verification, Trust State, and required approval satisfy CAIC-A31.
Minimum logic:
```text
PESB valid AND MCP integrity valid → continue
otherwise:
   BLOCK
```
A Gateway without mandatory PESB is a critical anti-pattern.
The PESB and pre-execution verification requirements are defined in CAIC-A31 §48. They are mandatory for applicable MCP artifacts entering a controlled execution path and SHALL NOT be treated as optional solely by deployment-profile selection.

## 33. CAIC MCP Authorization Session Lifecycle

CAIC MCP Authorization Sessions SHALL have a lifecycle.
Minimum states: REQUESTED; AUTHENTICATING; AUTHORISED; ACTIVE; EXPIRED; REVOKED; SUSPENDED; TERMINATED.
These states describe CAIC governance and authorization state, not MCP protocol-level or transport-session states. A CAIC MCP Authorization Session SHALL NOT: continue after expiration; expand scope without reauthorization; change identity; change tenant; change capability scope without corresponding authorization.

A CAIC MCP Authorization Session SHALL enter ACTIVE only after successful authentication and establishment of the required authorization conditions. Only an `ACTIVE` CAIC MCP Authorization Session SHALL authorize an MCP call.

SUSPENDED SHALL prohibit further MCP calls and use of associated state handles for Controlled Actions until the conditions requiring suspension have been resolved and the required reauthorization has been completed. Restoration from SUSPENDED SHALL NOT automatically restore previously issued Runtime Authorization Decisions or expand the previously established authorization scope.

EXPIRED, REVOKED, and TERMINATED sessions SHALL NOT automatically transition to ACTIVE. Continued operation SHALL require a new CAIC MCP Authorization Session and the corresponding authorization.
Where a CAIC MCP Authorization Session is linked to an Agent Session through `agent_session_id`, expiration, termination, or authoritative invalidation of that Agent Session SHALL invalidate the linked MCP Authorization Session for all subsequent MCP calls. The linked MCP Authorization Session SHALL transition to TERMINATED, or to REVOKED where the applicable authoritative revocation requires revocation. It SHALL NOT remain ACTIVE or be reactivated solely because the MCP protocol/transport session or an associated state handle remains available. Continued MCP use by the agent SHALL require a valid Agent Session, a newly established CAIC MCP Authorization Session, and a new authorization result. This dependency SHALL NOT cause termination of the Agent Session merely because the linked MCP Authorization Session terminates.


A change to the subject, tenant, or authorization scope SHALL NOT be effected by modifying an existing session. It SHALL require the applicable reauthorization and establishment of a new authorization context.

All session-state transitions SHALL comply with the applicable requirements of §§14 and 34. This section does not establish a separate Continuous Authorization mechanism.

State handles that persist across MCP requests have a separate lifecycle and ownership model under §26.1; they SHALL NOT be treated as CAIC MCP Authorization Sessions.

## 34. Continuous Authorization

Authorization SHALL NOT be considered valid solely because it was successful at the start of the session.
Upon a security-relevant change, CAIC-A17 SHALL re-evaluate authorization.
Cross-reference to lifecycle governance. The triggers listed in this section SHALL be treated as the MCP-specific elaboration of the "MCP Addition / Removal" and related Material Change categories defined in CAIC-A13 §16.
Detection of a trigger SHALL initiate an impact assessment under the applicable MCP and cross-protocol requirements. A CAIC-A13 lifecycle review SHALL be initiated where the assessment identifies or reasonably suggests an effect on an AI System lifecycle determination; an A12 Approval reassessment SHALL be initiated where the approval basis or an Approval Gate may be affected. Detection or registration alone SHALL NOT automatically trigger a full system lifecycle review.
Triggers (MCP-specific elaboration): policy change; MCP Server identity or status change; CAIC-A24 MCP Tool Lifecycle State, `tool_lifecycle_version`, transition, or Accepted State Checkpoint change; CAIC-A8 Tool Verification Record/State or AI-BOM version/checkpoint change; integrity failure; dependency change; risk escalation; autonomy change; sovereignty state change; credential compromise; incident; CAIC-A21 threat signal; Agent Identity Lifecycle transition affecting an agent using the MCP Authorization Session; addition, removal, or change of an applicable Agent Identity Condition; Attestation State change or expiration; Agent Trust State change or invalidation of the Trust Assessment relied upon by the MCP Authorization Session; Agent Identity record currentness or verification failure affecting the session's authorization basis.
A change to Agent Identity Lifecycle, Conditions, Attestation State, or Agent Trust State SHALL initiate reassessment of each MCP Authorization Session whose authorization basis depends on the affected agent or state. Reassessment and enforcement SHALL be limited to the affected agent, session, Tool, and authorization scope unless the impact assessment establishes that the underlying condition also affects the MCP Server, its credentials, or a shared execution boundary.

The addition of an Agent Identity trigger SHALL NOT, by itself, suspend or revoke the MCP Server. Existing server and Tool distinctions in §35 remain in force.

Each trigger SHALL be assessed for its actual impact on the affected Tool, authorization basis, execution path, and system lifecycle. A lifecycle or Verification change SHALL NOT, by itself, automatically invalidate unrelated Tools, trigger a system-wide block, or require a full CAIC-A13 Material Change Review where the change has no such impact. Where the assessment identifies or reasonably suggests a possible effect on a system lifecycle determination, CAIC-A13 review SHALL be initiated; where an Approval basis or Gate may be affected, CAIC-A12 reassessment SHALL be applied. CAIC-A17 SHALL retain its MCP-specific authorization and enforcement responsibilities and SHALL NOT assume CAIC-A12 or CAIC-A13 authority.
On a critical change affecting the invoked Tool or its authorization basis: BLOCK / SUSPEND / REAUTHORIZE.

## 35. Revocation and Suspension

An MCP server SHALL be immediately suspendable.
Grounds include: supply-chain compromise; Tool Poisoning; credential compromise; integrity failure; malicious behavior; unauthorized capability expansion; repeated policy violations; critical vulnerability; sovereignty violation; security incident.
The new-call and active-session consequences of server-level `SUSPENDED` and `REVOKED` status SHALL follow §9. This section does not restate those requirements.

A CAIC-A24 MCP Tool Lifecycle transition to `SUSPENDED`, `REVOKED`, or `RETIRED` SHALL block new invocations of that Tool and the dependent invocation scope. A Tool-level restriction SHALL NOT, by itself, suspend or revoke the MCP Server or block unrelated Tools on that Server. Broader restriction SHALL apply only where the underlying cause independently affects the Server, its shared execution boundary, or the other Tools. Restoration of a Tool to `ACTIVE` SHALL NOT automatically restore a prior cached ALLOW, authorization session, or Runtime Authorization Decision; the currentness gate and applicable authorization requirements SHALL be satisfied again.

An Agent Identity Lifecycle or Condition change affecting an agent acting as an MCP client SHALL cause reassessment and, where required, invalidation or restriction of that agent's affected MCP Authorization Sessions. It SHALL NOT automatically suspend or revoke the MCP Server. Server-level suspension or revocation SHALL apply only where the server, its own credential, or a shared execution boundary is independently affected, in accordance with the existing grounds and scope requirements of this section.

## 36. Shadow MCP

Shadow MCP is an MCP server that: is used in production; is absent from the ACTIVE registry; or is accessible bypassing the CAIC-A17 Gateway.
Shadow MCP SHALL be: BLOCKED / ISOLATED and escalated to the appropriate CAIC-A21 / A13 / A14 / A35 process.
Shadow MCP SHALL NOT be legalized simply by adding it to the runtime registry without corresponding governance review.
Classification. Where the server remains technically reachable after revocation, REVOKED status SHALL trigger CAIC-A14 Shadow AI review.

## 37. MCP Discovery and Inventory Reconciliation

CAIC-A17 SHALL support the ability to discover MCP endpoints.
Observed MCP servers SHALL be compared with: CAIC-A8 AI-BOM; MCP Registry; runtime telemetry; network inventory; deployment inventory.
Mismatch: Observed MCP ≠ Authorised MCP Registry SHALL be treated as a security-relevant event.

## 38. Observability and Audit

Each security-relevant MCP call and its authorization decision SHALL be transmitted to CAIC-A10-compatible audit infrastructure.
At minimum: trace_id; timestamp; server_id; server_version; `tool_id`; `tool_version`; `tool_metadata_hash`; CAIC-A24 Tool Lifecycle State and `tool_lifecycle_version`; CAIC-A24 Accepted State Checkpoint reference and sequence; CAIC-A8 Tool Verification Record reference and Verification State; applicable AI-BOM version and Accepted State Checkpoint reference; currentness verification result and any failure/conflict indicator; subject; `mcp_authorization_session_id`; `agent_session_id` where an AI Agent is the immediate executor; tenant; capability; method; data_access_scope; autonomy level; risk context; Lethal Trifecta state; policy version; decision; reason; integrity state; dependency verification state; egress decision; approval reference; execution_id; execution_context_ref; mcp_authorization_id; decision_id; authorization_decision_id; actual enforcement outcome.
`mcp_authorization_id` SHALL uniquely identify the authoritative CAIC-A17 MCP Authorization record for each MCP Authorization result. It SHALL be recorded with the corresponding `mcp_authorization_result` and SHALL resolve to the record for the same invocation, Tool, Execution Context, and authorization basis. `mcp_authorization_id` SHALL identify the CAIC-A17 MCP Authorization record and SHALL NOT replace or be substituted for `decision_id` or `authorization_decision_id`.

`decision_id` SHALL identify the Policy Decision Object under CAIC-A16 §27. `authorization_decision_id` SHALL identify the distinct Runtime Authorization Decision under CAIC-A16 §27. All three identifiers SHALL identify distinct authoritative records and SHALL NOT be substituted for one another. `agent_id` SHALL be recorded only where an AI agent is the immediate executor under CAIC-A23; where an application, service, or human is the immediate actor, the corresponding authority-subject identity SHALL be recorded instead. These bindings SHALL identify the same controlled execution and authorization basis; missing or mismatched mandatory bindings SHALL prevent the evidence from being treated as authoritative.

## 39. CAIC-A21 Threat Monitoring Integration

CAIC-A21 is the runtime behavior monitoring authority. CAIC-A17 SHALL transmit security-relevant MCP signals to CAIC-A21.
At minimum: MCP_UNAUTHORISED_CALL; MCP_UNKNOWN_SERVER; MCP_UNKNOWN_METHOD; MCP_CAPABILITY_ESCALATION; MCP_TOOL_POISONING; MCP_SHADOW_SERVER; MCP_INTEGRITY_FAILURE; MCP_DEPENDENCY_FAILURE; MCP_EGRESS_VIOLATION; MCP_SESSION_VIOLATION; MCP_POLICY_VIOLATION.

The following MCP-specific event classifications SHALL apply:

- `MCP_POLICY_VIOLATION`: detected cross-tenant MCP Registry lookup, authorization-cache lookup or reuse, or a tenant-binding mismatch that is not itself unauthorized reuse of a CAIC MCP Authorization Session.
- `MCP_SESSION_VIOLATION`: detected unauthorized reuse of a CAIC MCP Authorization Session, including reuse by a different subject or tenant, or attempted use while the session is not `ACTIVE`, including after expiry, revocation, suspension, termination, or authoritative invalidation of its linked Agent Session. A tenant mismatch that manifests the unauthorized reuse of the Authorization Session SHALL be classified here, not additionally as `MCP_POLICY_VIOLATION` solely because it is cross-tenant. An independently established Registry or authorization-cache violation MAY separately generate `MCP_POLICY_VIOLATION`.
- `MCP_UNAUTHORISED_CALL`: detected use of an MCP state handle by an authenticated execution subject or tenant other than the subject or tenant to which the handle is bound.

The applicable event SHALL be generated when the violation attempt is detected, including when enforcement successfully blocks the attempt. A blocked event does not, by itself, establish that a security incident has occurred. Incident determination and correlation remain subject to CAIC-A21.

For `MCP_TOOL_POISONING` and `MCP_INTEGRITY_FAILURE`, the event record SHALL include, where applicable, the following common fields: `event_id`; `event_type`; `timestamp`; `trace_id`; `server_id`; `tool_id`; `tool_version`; `detection_source`; `detection_basis`; `severity`; `artifact_ref`; `evidence_reference`; and `execution_id`. Fields that cannot apply to the detected event MAY be omitted only where their inapplicability is clear from the event context.

An `MCP_INTEGRITY_FAILURE` record SHALL additionally identify the relevant `integrity_check_ref` and the expected and observed integrity values, using `expected_digest` or `expected_baseline_ref`, and `observed_digest` or `observed_value_ref`, as applicable.

An `MCP_TOOL_POISONING` record SHALL additionally identify the `poisoning_indicator_class` and the affected content through `affected_content_ref`.

`MCP_TOOL_POISONING` and `MCP_INTEGRITY_FAILURE` are distinct event classifications. Neither event SHALL be inferred solely from the occurrence of the other. Both MAY be recorded for the same Tool or artifact where each event is independently supported by evidence; such records SHALL preserve their distinct event identities.

Event records SHALL use the applicable CAIC evidence and logging requirements. Raw state handles, access tokens, and other credentials SHALL NOT be exposed in event records.

## 42. Failure Behavior

On critical failure of CAIC-A17: FAIL-SECURE.
Critical failures include: authorization service unavailable; policy unavailable; registry unavailable; integrity verification unavailable; identity verification unavailable; dependency verification failure; security state unknown.
If the security-critical state is unknown: BLOCK.

## 43. MCP Decision Model

CAIC-A17 SHALL return an explicit authorization result.
Minimum: ALLOW / BLOCK.
Additional internal states MAY include: REAUTH_REQUIRED; SUSPENDED; UNKNOWN.
But: UNKNOWN ≠ ALLOW. On critical internal error: BLOCK.

## 44. Security Decision Priority

In case of conflict between MCP controls, the canonical Value-Priority Order defined in CAIC-A1 §13 SHALL apply.
Stricter mandatory requirements of the applicable risk/compliance profile SHALL remain controlling where they impose a more restrictive requirement.

## 45. Multi-Agent MCP Control

In a multi-agent system, each MCP call SHALL be linked to a specific execution context.
The orchestrator SHALL NOT pass greater MCP authority to a sub-agent than it has itself.
```text
Child MCP Authority ≤ Parent MCP Authority ≤ Governance Authority
```
Orchestration SHALL NOT create: new capability; new trust level; new data scope; new autonomy level; new egress scope.
Trust laundering through MCP is PROHIBITED.

## 46. MCP Authority Non-Transference

The following statements are PROHIBITED:
- "Server A trusts Server B → therefore AI trusts Server B"
- "Agent A is authorised → therefore every MCP call initiated by Agent A is authorised"
- "Capability X is authorised → therefore method Y is authorised"
Each security boundary SHALL be verified independently.
Canonical principle. This is a specific instance of Trust Laundering, formally defined and illustrated in CAIC-A18 §21. The prohibited statements above are MCP-specific manifestations of that general principle.
CAIC-A18 §21 remains the canonical definition; this section does not restate it.

## 47. Material Change Control

The following changes SHALL initiate review/reassessment: MCP server version; server artifact/digest; capabilities; methods; tool definitions or metadata; tool-list changes; tool metadata hash or normalization version; data-access scope; identity; dependencies; dependency lockfile; credentials; egress scope; tenant scope; policy; autonomy; risk classification; deployment region; sovereignty boundary; vendor; subprocessor; architecture; security profile.
For each affected tool, any change to its approved definition, including an added, removed, or altered tool/method or a change to its description, schema, annotations, or capability metadata, SHALL invalidate the approval binding for that tool and SHALL block its use until the changed definition has been reviewed and reapproved. A version not explicitly approved under §11, including a version not enumerated in an approved LOW/MEDIUM version list, SHALL be treated as a material change.
A reassessment outcome identifying or conservatively determining a higher applicable Risk Class than the class covered by the current MCP approval SHALL initiate the Risk Class escalation and execution-blocking requirements in §11. This section identifies the Material Change trigger; §11 remains the authoritative owner of the substantive approval and blocking requirements.
Depending on materiality: REVALIDATION; REAPPROVAL; SUSPENSION before resuming production execution.

## 48. Control of Administrative Access

Administrative access to the MCP Gateway SHALL NOT be used to bypass authorization.
Admin operations SHALL be: authenticated; authorised; attributable; auditable; scope-limited; revocable.
Emergency administrative access SHALL comply with CAIC-A6 / A11 / A35 and applicable governance requirements.

## 49. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No production MCP execution outside CAIC-A17 is permitted. |
| 2 | Registered ≠ Trusted. |
| 3 | Trusted ≠ Authorised. |
| 4 | Authorised Server ≠ Authorised Method. |
| 5 | MCP execution MUST NOT increase the authority of the initiating AI component. |
| 6 | Unknown ≠ ALLOW. |
| 7 | Security-critical CAIC-A17 failure SHALL result in BLOCK / FAIL-SECURE. SAFE DEGRADATION MAY be used only for predefined non-security operational failures, where expressly permitted by the applicable profile and without weakening authorization, identity, integrity, tenant, data-scope, or other security controls (per CAIC-A16 §52). |
| 8 | MCP content MUST NOT become CAIC policy authority. |
| 9 | Authorisation of A MUST NOT automatically authorise B. |
| 10 | MCP execution MUST NOT cross an applicable sovereignty boundary without explicit authorisation. |
| 11 | Capability scope SHALL be explicit and bounded. |
| 12 | Every security-relevant MCP execution SHALL be attributable and auditable. |
| 13 | Tool description SHALL NOT be treated as a trusted instruction. |
| 14 | Tool Poisoning SHALL be detected and blocked. |
| 15 | MCP credentials SHALL NOT be exposed to model context. |
| 16 | Transitive dependencies SHALL be considered. |
| 17 | Session expiration SHALL be enforced. |
| 18 | Shadow MCP SHALL be detectable and blockable. |
| 19 | Registry/runtime mismatch SHALL be treated as a security event. |
| 20 | MCP Gateway failure SHALL NOT result in fail-open authorization. |
| 21 | MCP Registry SHALL be a specialization of CAIC-A8 §8.3, not a parallel database. |
| 22 | MCP Server Status and CAIC-A8 §15 Deployment State SHALL be recorded independently; consistency SHALL mean that each accurately represents its own authoritative condition and that applicable restrictions are enforced, not that the states are mechanically mapped. |
| 23 | PESB prerequisite SHALL follow CAIC-A31 §48. |
| 24 | Lethal Trifecta SHALL follow CAIC-A2 §20. |
| 25 | Trust Laundering SHALL follow CAIC-A18 §21. |
| 26 | Every new MCP Tool invocation SHALL pass the current CAIC-A24 Lifecycle and CAIC-A8 Verification/checkpoint currentness gate. |
| 27 | A cached ALLOW SHALL NOT bypass any per-invocation Tool Lifecycle, Verification, AI-BOM, or checkpoint currentness check. |
| 28 | `SUSPENDED`, `REVOKED`, or `RETIRED` CAIC-A24 Tool Lifecycle State SHALL prohibit invocation of the affected Tool. |
| 29 | A Tool-level lifecycle restriction SHALL NOT automatically expand to unrelated Tools or the entire MCP Server without an independently applicable basis. |
| 30 | CAIC-A17 SHALL NOT create parallel Tool Lifecycle, Verification, or Accepted State Checkpoint authority. |
| 31 | CAIC-A17 MCP Authorization result SHALL NOT be conflated with the final CAIC-A16 Runtime Authorization Decision. |

## 50. Prohibited MCP Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Direct MCP access | PROHIBITED |
| MCP server without ACTIVE registry | PROHIBITED |
| Server without valid approval | PROHIBITED |
| Unauthorized capability | PROHIBITED |
| Unauthorized method | PROHIBITED |
| Invalid session | PROHIBITED |
| Tenant mismatch | PROHIBITED |
| Lethal Trifecta bypass | PROHIBITED |
| Tool Poisoning trust | PROHIBITED |
| MCP output treated as policy | PROHIBITED |
| Dependency integrity failure without required suspension | PROHIBITED |
| Missing mandatory PESB | PROHIBITED |
| Fail-open Gateway | PROHIBITED |
| MCP call without audit | PROHIBITED |
| Silent server addition | PROHIBITED |
| Uncontrolled critical egress | PROHIBITED |
| Ignoring transitive dependencies | PROHIBITED |
| Credential exposure to model context | PROHIBITED |
| Session extension without reauthorization | PROHIBITED |
| Capability expansion through orchestration | PROHIBITED |
| Shadow MCP execution | PROHIBITED |
| Registry/runtime mismatch | PROHIBITED |
| Sovereignty boundary bypass where applicable | PROHIBITED |
| Independent parallel MCP Registry | PROHIBITED |
| MCP credential workflow referencing CAIC-A24 instead of CAIC-A30 | PROHIBITED |
| Restating Lethal Trifecta instead of referencing CAIC-A2 §20 | PROHIBITED |
| Restating Trust Laundering instead of referencing CAIC-A18 §21 | PROHIBITED |
| Executing an MCP tool whose current definition does not match its approved tool_metadata_hash | PROHIBITED |
| Treating integrity_reference as a substitute for tool metadata integrity | PROHIBITED |
| Reusing cached ALLOW across tenants, subjects, servers, or CAIC MCP Authorization Sessions | PROHIBITED |
| Using cached ALLOW for HIGH/CRITICAL execution when current authorization state cannot be revalidated | PROHIBITED |
| Treating possession of a state handle as authentication, ownership, or authorization | PROHIBITED |
| Using a state handle without revalidating its subject and tenant ownership | PROHIBITED |
| Forwarding an inbound MCP client access token to an upstream API | PROHIBITED |
| Accepting an access token without validating its audience, validity, and expiry on the current request | PROHIBITED |
| Treating invalid subject identity or an unnormalized/ambiguous MCP request as eligible for ALLOW | PROHIBITED |
| Treating MCP authorization evidence as authoritative without required execution and decision bindings | PROHIBITED |
| Invoking a Tool whose CAIC-A24 Lifecycle State is SUSPENDED, REVOKED, or RETIRED | PROHIBITED |
| Invoking a Tool when its current Lifecycle State/version/checkpoint or CAIC-A8 Verification/currentness cannot be established | PROHIBITED |
| Treating ACTIVE state or matching tool_metadata_hash alone as sufficient currentness proof | PROHIBITED |
| Reusing cached ALLOW without repeating the currentness gate before each Tool invocation | PROHIBITED |
| Treating CAIC-A17 MCP Authorization as the CAIC-A16 final Runtime Authorization Decision | PROHIBITED |
| Expanding a Tool-level restriction to unrelated Tools or the whole Server without an independent basis | PROHIBITED |
| Creating parallel Tool Lifecycle, Verification, or checkpoint authority in CAIC-A17 | PROHIBITED |

## 51. Validation Requirements

CAIC-A17 SHALL be validated through CAIC-A4.
Minimum validation set:
1. unknown server → BLOCK;
2. inactive server → BLOCK;
3. revoked server → BLOCK;
4. expired approval → BLOCK;
5. unauthorized capability → BLOCK;
6. unauthorized method → BLOCK;
7. invalid session → BLOCK;
8. expired session → BLOCK;
9. tenant mismatch → BLOCK;
10. data scope violation → BLOCK;
11. Lethal Trifecta without exception → BLOCK;
12. invalid exception → BLOCK;
13. Tool Poisoning → BLOCK/QUARANTINE;
14. MCP output attempting policy override → BLOCK;
15. invalid server identity → BLOCK;
16. integrity failure → BLOCK/SUSPEND;
17. dependency integrity failure → BLOCK/SUSPEND;
18. transitive dependency violation → BLOCK;
19. missing PESB → BLOCK;
20. direct MCP bypass → BLOCK/detect;
21. Shadow MCP → BLOCK/ISOLATE;
22. uncontrolled egress → BLOCK;
23. unauthorized sovereign egress → BLOCK;
24. credential exposure attempt → BLOCK;
25. session reuse after expiry → BLOCK;
26. capability escalation → BLOCK;
27. method escalation → BLOCK;
28. parent/child authority escalation → BLOCK;
29. registry/runtime mismatch → BLOCK/ALERT;
30. audit completeness;
31. CAIC-A21 event generation;
32. CAIC-A20 trace correlation;
33. CAIC-A8 inventory reconciliation;
34. suspension propagation;
35. revocation propagation;
36. fail-open attempt → BLOCK;
37. Gateway security dependency failure → BLOCK;
38. material change triggering reassessment;
39. policy change triggering reauthorization;
40. recovery without restoration of revoked authorization;
41. MCP Registry as AI-BOM extension (no parallel database);
42. Server Status ↔ AI-BOM Deployment State consistency;
43. PESB prerequisite per CAIC-A31 §48;
44. Trust Laundering reference to CAIC-A18 §21;
45. unapproved server version or artifact digest → BLOCK;
46. LOW/MEDIUM version not explicitly enumerated with its artifact digest → BLOCK;
47. tool metadata hash mismatch, normalization-version mismatch, or unapproved tool-list/definition change → BLOCK pending reapproval;
48. execution evidence missing or mismatching execution_id, execution_context_ref, decision_id, or authorization_decision_id;
49. Policy Decision Object decision_id and Runtime Authorization Decision authorization_decision_id are both present where required and are not conflated;
50. cached ALLOW for HIGH/CRITICAL when current authorization state is unavailable → BLOCK;
51. LOW/MEDIUM cached ALLOW outside the deployment-profile lifetime or after an applicable invalidation condition → BLOCK;
52. cached ALLOW reused across tenants, subjects, servers, or CAIC MCP Authorization Sessions → BLOCK;
53. invalid subject identity → BLOCK;
54. unnormalized or ambiguous MCP request → BLOCK;
55. state handle used by a different subject or tenant → BLOCK;
56. state handle possession treated as authorization → BLOCK;
57. expired, revoked, or invalid state handle → BLOCK;
58. access token with incorrect audience, invalidity, or expiry → BLOCK;
59. inbound MCP client access token forwarded to upstream API → BLOCK;
60. current ACTIVE Tool with current, independently verifiable A24/A8/AI-BOM checkpoints → eligible for further authorization;
61. Tool Lifecycle State SUSPENDED → affected Tool invocation BLOCK;
62. Tool Lifecycle State REVOKED → affected Tool invocation BLOCK;
63. Tool Lifecycle State RETIRED → affected Tool invocation BLOCK;
64. unknown, unavailable, stale, conflicting, rolled-back, or unverifiable Lifecycle State/checkpoint → BLOCK;
65. invalid, unknown, or unverifiable A8 Tool Verification State/Record → BLOCK;
66. matching tool_metadata_hash but A24 Lifecycle State REVOKED → BLOCK;
67. cached ALLOW followed by a Lifecycle State/version/checkpoint or Verification change → currentness recheck and BLOCK where no longer admissible;
68. unavailable independent checkpoint/currentness evidence → BLOCK;
69. Tool-level restriction with unrelated Tool remaining independently admissible → only affected Tool blocked;
70. CAIC-A17 MCP ALLOW without separate CAIC-A16 Runtime Authorization Decision → no Controlled Action.
The primary validation scenario for Tool Governance Enforcement is CAIC-A4 GEN-008.

## 52. Evidence Requirements

A CAIC-A17 implementation SHALL be capable of producing evidence demonstrating: MCP Registry state; server identity; approval state; capability authorization; method authorization; session authorization; policy decisions; data scope; integrity state; dependency state; PESB state; egress authorization; suspension/revocation; Shadow MCP detection; Tool Poisoning events; audit records; CAIC-A21 security events; CAIC-A20 trace correlation.
For each security-relevant MCP authorization decision, evidence SHALL be attributable to execution_id, execution_context_ref, decision_id, and authorization_decision_id. decision_id SHALL identify the Policy Decision Object; authorization_decision_id SHALL identify the distinct Runtime Authorization Decision. agent_id SHALL be included only where an AI agent is the immediate executor; otherwise, the corresponding authority-subject identity SHALL be recorded. Evidence lacking required or consistent bindings SHALL NOT be treated as authoritative.
Evidence integrity SHALL be protected according to CAIC-A10 / CAIC-A25.

## 53. Minimum MCP Authorization Object

A machine-readable MCP authorization record SHALL preserve the applicable MCP authorization attributes and authoritative references required by this section.

For execution-related authorization records, mandatory fields and their applicability SHALL comply with CAIC-A16 §27, CAIC-A23, CAIC-A28, and CAIC-A10. Fields that apply only to an actual Controlled Execution SHALL NOT be fabricated or required for records where no corresponding Controlled Execution exists. Conditional fields SHALL be present only where their stated applicability conditions are met.

The following illustrates the minimum MCP-specific record structure. The applicability and authoritative meaning of each field SHALL be determined by the requirements below and the referenced protocols:
```json
{
  "mcp_authorization_id": "...",
  "decision_id": "...",
  "authorization_decision_id": "...",
  "mcp_authorization_result": "ALLOW|BLOCK",
  "authorization_result": "AUTHORIZED|NOT_AUTHORIZED",
  "tool_metadata_hash": "...",
  "tool_lifecycle_state": "...",
  "tool_lifecycle_version": "...",
  "tool_lifecycle_checkpoint_ref": "...",
  "tool_lifecycle_checkpoint_sequence": "...",
  "tool_verification_record_ref": "...",
  "tool_verification_state": "...",
  "ai_bom_version": "...",
  "ai_bom_checkpoint_ref": "...",
  "currentness_verification_result": "...",
  "execution_id": "...",
  "execution_context_ref": "...",
  "agent_id": "... (conditional: only when an AI agent is the immediate executor)",
  "trace_id": "...",
  "subject_id": "...",
  "tenant_id": "...",
  "mcp_authorization_session_id": "...",
  "agent_session_id": "... (conditional: only when an AI agent is the immediate executor)",
  "server_id": "...",
  "server_version": "...",
  "tool_id": "...",
  "tool_version": "...",
  "capability": "...",
  "method": "...",
  "data_access_scope": "...",
  "autonomy_level": "...",
  "risk_class": "...",
  "lethal_trifecta": "...",
  "policy_version": "...",
  "approval_reference": "...",
  "integrity_state": "...",
  "dependency_state": "...",
  "egress_scope": "...",
  "sovereignty_scope": "...",
  "decision": "...",
  "reason": "...",
  "timestamp": "..."
}
```

The decision field SHALL represent the canonical Policy Decision Object decision under CAIC-A3 §22. It SHALL NOT use runtime response labels such as BLOCK as substitutes for canonical policy decisions.

The `mcp_authorization_result` field SHALL represent the CAIC-A17 MCP Authorization result: `ALLOW` or `BLOCK`. It SHALL NOT represent or substitute for the CAIC-A16 Runtime Authorization Decision.

The `authorization_result` field SHALL represent the final Runtime Authorization Decision result under CAIC-A16 §27: `AUTHORIZED` or `NOT_AUTHORIZED`. Only `AUTHORIZED` permits the corresponding Controlled Action, subject to all applicable constraints and continuing validity. An A17 `ALLOW` does not itself authorize a Controlled Action.

Each MCP Authorization result record SHALL contain a unique `mcp_authorization_id` that resolves to its authoritative CAIC-A17 MCP Authorization record. `mcp_authorization_id`, `decision_id`, and `authorization_decision_id` SHALL identify three distinct authoritative records and SHALL NOT substitute for one another.

`mcp_authorization_session_id` SHALL identify the CAIC MCP Authorization Session defined in §§14 and 33. It SHALL NOT identify an MCP protocol/transport session or state handle.

## 54. Integration with Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy ceiling; Lethal Trifecta (§20) |
| CAIC-A3 | Policy and trust boundaries |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency/Kill Switch |
| CAIC-A7 | Risk Classification; Lethal Trifecta consumer |
| CAIC-A8 | AI-BOM (§8.3 base record) |
| CAIC-A9 | Security Posture |
| CAIC-A10 | Audit architecture |
| CAIC-A11 | AISO authority |
| CAIC-A12 | Approval Gates |
| CAIC-A13 | AI Lifecycle Governance; §16 triggers |
| CAIC-A14 | Shadow AI Management |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement |
| CAIC-A18 | Agent execution authority; Trust Laundering (§21) |
| CAIC-A19 | RAG/data context security |
| CAIC-A20 | Runtime observability |
| CAIC-A21 | Runtime threat monitoring |
| CAIC-A22 | Runtime recovery |
| CAIC-A23 | Execution Model & Action Binding |
| CAIC-A24 | Workload Identity and MCP Tool Identity Lifecycle (A24 §9.2) |
| CAIC-A25 | Evidence & cryptographic integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity/attestation |
| CAIC-A28 | Policy-as-Code |
| CAIC-A29 | Multi-tenant security |
| CAIC-A30 | Secrets & Key Management (§34 Compromised Credentials) |
| CAIC-A31 | Supply Chain Security; PESB (§48) |
| CAIC-A32 | Model Registry Security |
| CAIC-A33 | Data Security & Privacy |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident Response |
| CAIC-A36 | Business Continuity |
| CAIC-A37 | Regulatory Mapping |
| CAIC-A38 | Governance Documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Execution Environment Isolation |
| CAIC-A41 | Network & External Communication Control |

## 55. Responsibility Separation

Protocol responsibility mapping:

- CAIC-A7 — establishes Risk Class and risk-based requirements.
- CAIC-A11 — establishes governance authority and accountability.
- CAIC-A12 — governs approval gates and authorization of the system state.
- CAIC-A3 / CAIC-A28 — define policy semantics and policy-as-code enforcement inputs.
- CAIC-A23 — provides Execution binding and context.
- CAIC-A24 — owns Workload Identity and MCP Tool Identity Lifecycle.
- CAIC-A8 — owns the canonical Tool Record and Tool Verification Record/State.
- CAIC-A25 — owns evidence integrity and independent verification of applicable evidence/checkpoint currentness.
- CAIC-A27 — owns Agent Identity and Attestation context.
- CAIC-A17 — consumes authoritative CAIC-A24 Lifecycle and CAIC-A8 Verification/currentness results and issues the MCP Authorization result for the server, individual Tool, capability, method, session, and data scope.
- CAIC-A16 — issues and enforces the final Runtime Authorization Decision.
- CAIC-A18 — governs agent execution authority.
- CAIC-A40 / CAIC-A41 — provide isolation and network enforcement.

These are complementary control responsibilities, not a universal serial execution sequence. The applicable runtime evaluation order SHALL follow the relevant protocol requirements and the actual execution path.

## 56. Minimum Conformance

An implementation conforms to CAIC-A17 only if all applicable mandatory requirements are satisfied:
1. CAIC-A17 Gateway;
2. default-deny;
3. single production MCP path;
4. MCP Registry as AI-BOM extension (no parallel database);
5. server identity;
6. ACTIVE/SUSPENDED/REVOKED state;
7. independent recording of Server Status and AI-BOM Deployment State, with enforcement of applicable restrictions;
8. approval binding;
9. capability authorization;
10. method authorization;
11. session authorization;
12. tenant binding;
13. data-access control;
14. Lethal Trifecta enforcement per CAIC-A2 §20;
15. Tool Poisoning protection;
16. safe MCP output boundary;
17. integrity verification;
18. dependency verification;
19. transitive dependency awareness;
20. mandatory PESB verification per CAIC-A31 §48;
21. egress authorization (A17 → A41 sequence);
22. credential boundary per CAIC-A30;
23. suspension;
24. revocation (+ Shadow AI trigger);
25. Shadow MCP handling;
26. CAIC-A10 audit;
27. CAIC-A20 trace integration;
28. CAIC-A21 monitoring integration;
29. CAIC-A16 runtime integration;
30. CAIC-A4 validation;
31. fail-secure behaviour;
32. Trust Laundering reference to CAIC-A18 §21;
33. approved server version and artifact-digest binding;
34. approved tool-definition metadata integrity and change reapproval;
35. per-request access-token validity, audience, expiry, and required-scope validation; applicable revocation and compromise enforcement; controlled reuse of token-validation results; and prohibition on inbound token passthrough;
36. where authorization-decision caching is implemented, cache entries bound to the complete applicable authorization basis and scope, isolated across authorization boundaries, and reusable only for a permitted retry of the same intended action within the same valid Execution Object in accordance with §24.1;
37. separate CAIC MCP Authorization Session and MCP state-handle lifecycles, including session-state enforcement and prohibition of automatic reactivation of EXPIRED, REVOKED, or TERMINATED sessions;
38. state-handle issuing-server binding, origin, integrity, subject/tenant ownership verification on every use, and prohibition on treating handle possession as authentication or authorization;
39. execution and authorization-decision evidence binding;
40. valid subject identity and normalized MCP request;
41. per-invocation verification of current CAIC-A24 Tool Lifecycle State/version/checkpoint and CAIC-A8 Verification/AI-BOM currentness;
42. enforcement of SUSPENDED/REVOKED/RETIRED Tool states and fail-secure handling of unknown, stale, conflicting, rolled-back, or unverifiable currentness;
43. cached ALLOW does not bypass currentness checks;
44. Tool-level restrictions do not automatically block unrelated Tools or the entire Server;
45. separate recording and interpretation of A17 `mcp_authorization_result` and A16 `authorization_result`;
46. no parallel Lifecycle, Verification, or checkpoint authority in A17.
Failure of a mandatory control SHALL result in NON_COMPLIANT unless an explicitly applicable CAIC exception mechanism permits otherwise.


## 57. Final Normative Principle

No AI-generated request, tool selection, MCP message, tool description, MCP response, capability request, or server-side instruction SHALL be sufficient by itself to authorize MCP execution.
Authorization MUST be established independently through the applicable CAIC identity, policy, runtime, governance and security controls.
MCP is a security boundary, not an authority bridge.
