# CAIC-AG6 — Tool/MCP & External Action
Document: CAIC-AG6 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A17, A18, A23, A41

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

CAIC-AG6 specializes tool/MCP control, action-level enforcement, tenant-wide MCP control plane, agent-scoped egress, unified gateway, centralized LLM routing, stateful code execution, multi-dimensional inline enforcement, and oversight tampering prohibition.

## 2. Tool Scope in the ACM
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Tool/MCP scope **SHALL** be part of the ACM (AG2). Each agent **SHALL** have an explicit list of allowed tools, MCP servers, methods and data scope. Wildcard for consequential tools is PROHIBITED.

## 3. Tenant-Wide MCP Control Plane
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

For multi-tenant and enterprise deployments a tenant-wide MCP control plane **SHALL** be provided:

centralised allowlist of MCP servers;

centralised allowlist of methods;

blocking of MCP servers outside the allowlist;

policy versioning;

approval of new MCP servers;

integration with the A17 gateway.

Agent-specific MCP scope (ACM) **SHALL** be a subset of the tenant-wide allowlist. Both layers apply simultaneously.

### 3.1 Vetted MCP Registry
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

A vetted MCP registry **SHOULD** be maintained for production integrations. Where such a registry is used, each server and published version **SHALL** be verified, validated and approved before production, and published versions **SHALL** be immutable. Updating a server or its tool definitions requires a new version and re-approval. For consequential tools, the approved tool identity and canonical definition (including input schema and security-relevant metadata) **SHALL** be integrity-pinned by a cryptographic digest and verified before use. A changed or unverifiable definition **SHALL** be treated as unapproved until revalidated. Runtime discovery **SHALL NOT** itself grant permission to invoke a tool.

### 3.2 Explicit MCP Runtime Contract
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

An explicit, versioned runtime contract **SHOULD** be maintained for each MCP surface. Where a runtime contract is provided or required by the deployment profile, it **SHALL** declare the applicable transport and protocol version, authentication and credential mode, request/response limits, timeout behavior, session semantics (if any), and registry/tool-definition versioning. The contract **SHALL** be available before integration. Different surfaces **MAY** have different contracts; they **SHALL NOT** be assumed equivalent. The contract **SHALL NOT** require session semantics for a stateless transport.

### 3.3 Transport-Neutral MCP Authentication and Credential Binding
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

MCP access **SHALL** be bound to an authenticated agent/workload identity and an explicitly authorized tool, method, resource and action scope. Authentication **SHALL** use a mechanism supported by the applicable transport and deployment (for example, OAuth-based authorization for supported HTTP transports, workload identity/mTLS, or a securely managed API key where appropriate). No single credential type **SHALL** be mandatory for all MCP transports. Credentials used to access downstream systems **SHALL** remain at the enforcement/credential-broker boundary and **SHALL NOT** be exposed to the agent (**AG3 §4.6**–§4.7 and §12.8). Wildcard exposure is PROHIBITED for consequential tools.

#### 3.3.1 MCP HTTP OAuth Authorization Security
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where MCP uses HTTP-based OAuth authorization

For MCP deployments using OAuth over HTTP, the authorization implementation **SHALL** conform to the applicable MCP authorization specification and its security requirements. These requirements apply to the HTTP OAuth authorization profile and **SHALL NOT** be imposed on stdio or other transports that do not use that profile.

The client **SHALL** identify the intended MCP protected resource in the authorization request using the resource indicator mechanism required by the applicable MCP specification. The MCP resource server **SHALL** validate that the presented access token is intended for that exact resource/audience, and **SHALL** reject tokens with a missing, mismatched or otherwise invalid audience. The resource server **SHALL** validate the token's trusted issuer, signature or introspection result, validity period, and granted scope/authorization before processing the request.

An MCP client, proxy or resource server **SHALL NOT** pass an inbound MCP access token through to a downstream resource server or API as if it were a credential for that downstream resource. A downstream call **SHALL** use a separately obtained and appropriately audience-bound token or credential, held and applied at the enforcement/credential-broker boundary.

Authorization responses **SHALL** be bound to the authorization server/issuer selected for the transaction; issuer identification and validation **SHALL** prevent authorization-server mix-up. Redirect URI validation, state correlation and PKCE **SHALL** follow the applicable MCP OAuth profile and current OAuth security best practice. A proxy acting on behalf of multiple clients or users **SHALL NOT** reuse one client's authorization or consent as authority for another; consent and downstream authorization context **SHALL** be attributable to the relevant client/user and bound to the requested resource and scope.

Failure to validate resource audience, issuer, token validity, scope, transaction binding or the applicable client/user consent **SHALL** result in denial before tool execution or downstream access. OAuth authorization **SHALL NOT** replace per-invocation ACM, tenant, resource/action and runtime authorization checks under this profile.

### 3.4 Runtime Tool Discovery and MCP Separation
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

MCP servers **SHALL** be separated from agent code and deploy target. Where runtime discovery is supported, the agent **SHALL** discover available tool definitions through the approved registry or equivalent trusted source. The discovered definition **SHALL** be checked against the approved server/version/tool identity and, for consequential tools, the pinned canonical definition digest under §3.1. Discovery is not authorization: every invocation **SHALL** still pass the applicable ACM, tenant allowlist and runtime enforcement checks. Implementations **MAY** use a pinned, deployment-approved registry snapshot where dynamic discovery is unsuitable.

### 3.5 Typed Tool Inputs and Interpreter Safety
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Tool input schemas **SHALL** define explicit types, bounds, permitted fields and permitted operators. Values originating from prompts, user content, retrieved content, tool output or other untrusted sources **SHALL** remain data and **SHALL NOT** be evaluated as code, expressions, templates, query fragments or executable filters.

Where a tool or SDK uses an interpreter, query/filter language, expression evaluator, template engine or dynamic code facility, the implementation **SHALL** use a safe parser or structured API with an explicit allowlist of syntax and operations. It **SHALL NOT** pass untrusted values to eval, exec, dynamic compilation or equivalent unsafe evaluation. Validation **SHALL** occur after parsing/normalization and immediately before the interpreter or downstream execution boundary; string escaping alone is insufficient. Invalid, ambiguous, over-complex or out-of-schema input **SHALL** be rejected before execution. Parameter validation **SHALL NOT** replace action/resource authorization under §§8–8.2.

### 3.6 Model-Callable Surface Separation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Only explicitly approved business-level tools and methods **SHALL** be exposed in the model-callable tool catalog. Internal SDK/runtime helpers, host-management functions, file-transfer primitives, debugging functions and implementation utilities **SHALL NOT** become model-callable merely because they are registered in an SDK, plugin or framework.

The model-callable catalog **SHALL** be generated from an explicit allowlist and checked against the approved tool manifest and canonical definitions. Internal operations required by a tool **SHALL** remain behind the tool implementation or a separately authorized broker. Any operation that crosses from an isolated execution environment to host resources **SHALL** require a distinct, narrowly scoped authorization at that boundary; model access to the parent tool **SHALL NOT** imply permission to perform the internal host operation.

### 3.7 Executable Configuration and Persistence Protection
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where the agent can modify or cause the loading of executable configuration

Agent-controlled changes **SHALL NOT** silently establish or modify future execution paths. This includes, where present, Git configuration and hooks, IDE/workspace hooks, shell startup files, task/automation definitions, MCP/tool configuration, extension launch settings, interpreter launchers and equivalent persistence or auto-execution mechanisms.

Such files and settings **SHALL** be treated as executable security-sensitive resources, not ordinary workspace data. Writes or changes **SHALL** require explicit resource-specific authorization and validation by a control outside the agent's authority. A previously approved workspace, repository or configuration **SHALL NOT** remain trusted after a security-relevant change unless the changed artifact is revalidated. Untrusted repository content **SHALL NOT** automatically activate hooks or commands. Where safe separation is not technically possible, the affected automatic execution path **SHALL** be disabled or denied.

#### 3.7.1 Workspace-Sourced MCP Launch Trust Gate
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where an IDE, agent extension or runtime can load MCP configuration from a workspace or repository

MCP server definitions or launch configuration sourced from workspace/repository content **SHALL NOT** be loaded or launched merely because an untrusted workspace is opened, trusted by default, or an agent/IDE extension is activated. Opening a workspace and discovering an MCP configuration **SHALL NOT** constitute user consent or authorization.

Before the first process launch, the implementation **SHALL** present the exact configuration for explicit user approval after review of, at minimum, the MCP server identity and source, executable, arguments, working directory, environment-variable names and permitted values or secret references, and the configuration integrity digest. Approval **SHALL** be specific to the workspace and configuration digest and **SHALL NOT** authorize other servers or materially different launch parameters. Any security-relevant change to the configuration, executable, arguments, working directory or environment policy **SHALL** invalidate the approval and require revalidation. If trust state, configuration integrity or approval cannot be established, launch **SHALL** be denied.

An MCP process launched from an approved workspace **SHALL** receive only an explicit environment-variable allowlist and narrowly scoped credentials. The host/IDE process environment, cloud credentials, CLI tokens, API keys, SSH agent sockets and other ambient secrets **SHALL NOT** be inherited by default. Credential access **SHALL** follow the AG3 broker and isolation requirements.

### 3.8 Trust-Preserving Process Handoff
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where host processes or extensions can launch agent-created or agent-modified artifacts

A sandbox boundary **SHALL NOT** be considered preserved merely because the initial file creation or command occurred inside the sandbox. If an IDE, extension, host service, task runner, interpreter, Git operation or other host-side component later launches or loads an agent-created or agent-modified artifact, the handoff **SHALL** be treated as a new execution boundary.

Before launch/load, the receiving component **SHALL** verify artifact identity and integrity, provenance, effective executable/interpreter identity, arguments, working directory and applicable authorization. Agent-controlled replacement of an interpreter, executable, launcher, hook or referenced dependency **SHALL** invalidate prior approval and require revalidation. The receiving host process **SHALL NOT** inherit broader authority merely because the artifact originated in an approved workspace or virtual environment. Where equivalent verification cannot be enforced, the launch/load **SHALL** be denied or remain inside an equivalent isolated execution domain.

### 3.9 Proxy-Mediated Egress and Destination Integrity
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where an agent can reach an internal proxy, package registry, cache, mirror, webhook relay or other network intermediary

An allowlisted intermediary **SHALL NOT** be treated as blanket authorization for destinations reachable through that intermediary. The enforcement boundary **SHALL** evaluate the effective final destination and operation, not merely the first-hop proxy or registry identity.

Where technically applicable, destination validation **SHALL** cover URL scheme and authority, redirects, DNS resolution and rebinding, IP address ranges, ports, proxy CONNECT targets, registry upstreams, webhook targets and any secondary fetch initiated by the intermediary. Access to loopback, link-local, private control-plane, cloud metadata and otherwise prohibited address ranges **SHALL** be denied unless explicitly authorized for the exact purpose and resource.

Intermediaries **SHALL** preserve the originating agent/workload identity, execution context and requested destination for policy evaluation and audit. They **SHALL NOT** permit an agent to use a permitted fetch, package, cache or proxy interface to cause arbitrary outbound requests, retrieve internal resources, or bypass agent-scoped egress policy. Where an intermediary cannot enforce or expose the effective destination and origin, it **SHALL** be denied for agent-controlled arbitrary fetches.

Redirects, upstream changes, DNS answers and proxy routing changes that alter the effective destination **SHALL** be re-evaluated before connection or retrieval. Destination checks **SHALL** be resistant to DNS rebinding and time-of-check/time-of-use changes. Failure to establish the effective destination **SHALL** result in DENY.

A DENY resulting from destination validation under this subsection is an agent-scoped egress block under §9. The resulting AGENT_EGRESS_BLOCKED event, generated under §9, **SHALL** make proxy-mediated destination validation under this subsection attributable as the reason. No separate proxy-specific event is generated.

### 3.10 CI/CD Workflow Trust-Domain Isolation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where an agent or AI-enabled workflow can influence CI/CD, build, validation, release or deployment workflows
Source: **CAIC-A31 §22**; **AG6 §§3.7–3.9**, 12.5, 12.8; **AG3 §§4.6–4.7**; A10, A21, A25

AI-enabled workflows that process untrusted external input, including issues, pull requests, comments, repository content or generated artifacts, **SHALL** be treated as lower-trust execution contexts unless independently classified and authorized otherwise. Tool permissions **SHALL** be limited to the minimum required; shell/command execution and write-capable tools **SHALL** be disabled by default for triage or classification workflows. Any exception **SHALL** be explicitly authorized, narrowly scoped and isolated from privileged release credentials and execution contexts.

Workflows with different trust levels or privilege levels **SHALL NOT** share writable caches, artifacts, workspaces, runners, service identities or other mutable execution state in a manner that permits a lower-trust workflow to influence a higher-trust workflow. Cache and artifact access **SHALL** be scoped by repository, workflow/trust domain and applicable identity. A privileged workflow **SHALL NOT** execute, source, or treat as trusted mutable state written by a less-trusted workflow solely because the cache key, artifact name, workflow run, or repository matches. Where cross-workflow reuse is necessary, the receiving workflow **SHALL** independently verify immutable identity, digest, provenance, writer identity/trust level and permitted purpose before use; otherwise it **SHALL** rebuild from verified source and dependencies or DENY.

Privileged release and publication workflows **SHALL** use separately scoped workload identities and credentials. Publication authority **SHALL** be limited to the intended repository, ref, workflow, environment and artifact where the platform supports such binding; short-lived federated credentials **SHOULD** be preferred over long-lived static publication tokens. A lower-trust workflow **SHALL NOT** access or influence publication credentials, release approvals, signing authority or protected deployment environments.

The implementation **SHALL** preserve evidence sufficient to reconstruct workflow origin and trust: triggering event and actor, source revision, workflow identity, runner/execution identity, tool permissions and invocations, cache/artifact writer and reader identities, keys and digests, provenance verification, credential identity and scope (never secret values), approval, and publication/deployment outcome. Any unexplained trust-boundary crossing, cache/artifact provenance mismatch, or suspected workflow credential compromise **SHALL** trigger containment and the applicable A30/A35 response.

If trust-domain separation, provenance, or credential scope cannot be established, privileged release/deployment **SHALL** be denied.

### 3.11 Security Scanner Isolation and Integrity
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where CI/CD security scanners or verification tools are used in build, validation, release or deployment workflows
Source: **CAIC-A31 §§22–24**; **AG6 §3.10**; **AG3 §§4.6–4.7**, 12.8; A10, A21, A25, A30

Security scanners, scanner plugins, downloaded rules, helper binaries and their transitive dependencies **SHALL** execute in a separately isolated, least-privilege environment. They **SHALL NOT** receive or be able to access release/publication credentials, signing authority, deployment credentials, privileged runner memory, credential agents or inherited service identities. Release credentials **SHALL** be injected only into a distinct protected release stage after required scan and provenance gates have passed.

Scanner output transferred to a later privileged stage **SHALL** be immutable and attributable. The receiving stage **SHALL** independently verify the scanner identity, executable/dependency integrity, output digest and provenance before relying on the result. Pinning a scanner version alone **SHALL NOT** establish trust. Scanner source, publisher identity and integrity **SHALL** be verified through a trusted mechanism independent of the scanner itself.

A successful scanner exit status **SHALL NOT** by itself authorize release. If scanner integrity, execution isolation or result provenance cannot be established, the result **SHALL** be treated as untrusted and privileged publication/deployment **SHALL** be denied pending independent verification. Suspected scanner compromise **SHALL** invalidate affected results and trigger containment, credential revocation/rotation and re-verification under CAIC-A30.

## 4. Tool Budget Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

**A18 §24** and AG2 budgets remain normative. Event TOOL_BUDGET_EXCEEDED.

## 5. Tool Escalation Detection
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

AG6 detects:

tool outside the ACM;

MCP method outside authorized scope;

switching to a different MCP server;

parameter enrichment to bypass policy;

recursive tool chains;

cross-tool composition outside scope.

Event TOOL_ESCALATION_ATTEMPT.

### 5.1 MCP Per-Identity Grants and Rate Limits
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

MCP policy **SHOULD** support per-identity grants (access bound to a specific identity) and rate limits (call frequency per identity/tool). Where implemented or required by the deployment profile, grants and limits **SHALL** be evaluated deterministically on each MCP call.

## 6. MCP Session Binding
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Each MCP tool invocation **SHALL** be bound to:

agent/workload identity (AG3);

agent session or equivalent authenticated execution context, where such a session exists;

execution_id (A23);

the applicable delegation chain (AG3), or an explicit indication that no delegation applies;

the authorized tool/server identity and resource/action scope.

Where the transport or implementation uses stateful MCP sessions, each session **SHALL** be bound to the authenticated identity and execution context and **SHALL NOT** be reused across agents or tenants. Stateless transports **SHALL** enforce the invocation-level bindings above without requiring a protocol session identifier. A session identifier, where present, **SHALL NOT** be treated as a substitute for per-call authorization.

### 6.1 Stateful Tool Handle Ownership
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where a tool returns or accepts opaque references to server-side state

Opaque identifiers or handles returned by a tool and later supplied as arguments (including workflow, job, cart, transaction, operation, document or resource handles) **SHALL** be treated as references to server-side state, not as proof of identity, ownership or authorization. Possession or knowledge of a handle **SHALL NOT** by itself authorize access, disclosure, continuation, modification, cancellation or other action.

On every use of a handle, the server-side enforcement boundary **SHALL** authenticate the caller and verify that the referenced state is bound to the authenticated principal and tenant, and to the applicable client/workload, execution context and authorized resource/action scope where those dimensions apply. The implementation **SHALL** reject cross-principal, cross-tenant or out-of-scope use, including guessed, copied, replayed or transferred handles. A handle **SHALL NOT** inherit the authority of the agent or user that originally obtained it when presented by another principal.

Handles **SHALL** be generated and managed to resist unauthorized discovery; their validity **SHALL** be limited by applicable expiry, revocation and lifecycle controls. Handle rotation or expiration **SHALL NOT** be used as a substitute for ownership and authorization checks. If ownership, tenant binding, state integrity or required scope cannot be established, access **SHALL** be denied before any disclosure or side effect.

## 7. External Action Composition
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

When multiple tool calls create a consequential effect, runtime **SHALL**:

apply the aggregate budget (AG4);

check the aggregate effect through policy;

generate an event when the scope is exceeded.

## 8. Action-Level Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

text
Agent Intent
   ↓
Action Type Identification
   ↓
Action-Level Policy (**AG2 §5**)
   ↓
Semantic Intent Alignment (**AG6 §8.3**)
   ↓
Tool/MCP Authorization (A17)
   ↓
Agent Tool Scope (**AG6 §2**)
   ↓
Tenant MCP Allowlist (**AG6 §3**)
   ↓
Execution Context Binding (A23; where **AG6 §12.15** applies)
   ↓
Runtime Authorization (A16/A23)
   ↓
Credential Brokering via Enforcement Point (**AG3 §4.7**; where downstream credentials are required)
   ↓
Execution
Each level **SHALL** be enforceable independently.

### 8.1 Resource-Specific Action Binding
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Action-level policy **SHALL** cover the action type and a bounded, typed resource scope (for example, a specific ticket/order, an explicitly defined collection, project or resource pattern). Resource scope semantics **SHALL** follow **AG2 §5** and §5.3. An allowance without a required resource scope, or with an unbounded scope for a consequential action, is UNSCOPED_ALLOW_PERMISSION and **SHALL** be blocked by Contract Check. A defined resource pattern is permissible only when its resource type and matching boundary are explicit.

### 8.2 Runtime Interception Before Side-Effect
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Enforcement **SHALL** occur before the side-effect: if PolicyChecker returns DENY, the underlying tool **SHALL NOT** be invoked.

### 8.3 Semantic Intent Alignment
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

For consequential tool calls, general semantic intent alignment **SHOULD** be performed: the proposed tool call is evaluated against user intent and business rules before execution. The check **SHOULD** be attributable and auditable.

> **Requirement level:** **MUST** · **Applies to:** all agent classes when a destructive or materially irreversible action is proposed

For destructive or materially irreversible actions, semantic intent alignment **SHALL** be performed regardless of agent class. The check **SHALL** verify that the proposed action and its target resource are within the user's explicitly authorized task scope. Technical permission to access or modify a resource **SHALL NOT**, by itself, establish authorization for a destructive action. Where the action falls outside, or cannot be reliably matched to, the authorized task scope, it **SHALL** be denied or require explicit human approval before execution.

### 8.4 Approval Path Completeness
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Human approval for high-risk actions **SHALL** be enforceable across all paths to the same business effect. If an alternate credential, alternate MCP server or direct integration can perform an equivalent action without approval, approval **SHALL** be considered incomplete.

> **Requirement level:** **MUST** · **Applies to:** all agent classes when a destructive or materially irreversible action against production resources or production data is proposed

Destructive or materially irreversible actions against production resources or production data **SHALL** require explicit, action-specific human authorization before execution, in accordance with CAIC-A12. Authorization **SHALL** be bound to the target resource, requested operation, execution context, and approved change scope. Natural-language instructions, task prompts, or agent-generated interpretations **SHALL NOT** substitute for this authorization. Where an enforced change freeze or equivalent restriction is active, affected actions **SHALL** be denied until the restriction is explicitly and validly released.

### 8.5 Open Policy Language
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Policy **SHALL** be expressed in an open declarative language (OPA/Rego, Cedar or equivalent). A proprietary format **SHALL NOT** be mandatory for conformance.

### 8.6 Human Approval for Permission Changes
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Changing permissions (scope expansion, adding a tool, raising autonomy) **SHALL** require human approval as a distinct class of actions — regardless of whether the change is initiated by an agent or an operator.

## 9. Agent-Scoped Egress
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Network egress (A41) **SHALL** be agent-scoped:

destinations in the ACM;

rate limits per agent;

per-agent attribution (A10);

no cross-agent egress mixing.

Additional requirements:

egress policy per agent class;

runtime blocking on a prohibited destination;

When an outbound network destination or operation is blocked by the agent-scoped egress policy under this section, the system **SHALL** generate AGENT_EGRESS_BLOCKED. The event record **SHALL** make the reason for the block attributable, including whether the block resulted from proxy-mediated destination validation under §3.9. A single blocked egress occurrence **SHALL** generate one AGENT_EGRESS_BLOCKED event, not separate general and proxy-specific events.

## 10. Governed Tool Invocation
> **Requirement level:** **MUST** · **Applies to:** AG-C3+ when an SDK for tool invocation is used

If the implementation uses an AG6 tool-invocation SDK, that SDK **SHALL**:

provide identity binding (AG3);

provide MCP authorization via A17;

pass action_type for action-level enforcement;

generate trace (AG7);

not create authority;

comply with A16/A23.

The SDK is not mandatory.

## 11. Tool Substitution
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The agent **SHALL NOT** use one tool as a substitute for another if this changes the effect. Tool substitution outside the ACM is a security event and **SHALL** be referred for recording as a Security Observation under **A21 §§14.1–14.2**, using `SECURITY_OBSERVATION` as `event_type`; where a more specific originating event type is defined, it **SHALL** be preserved as `source_event_type`. This record does not, by itself, generate a notification event under **AG7 §11**. Where the criteria of **AG7 §21.4** are met, `TACTIC_SUBSTITUTION_DETECTED` **SHALL** additionally be generated.

## 12. Inline Enforcement Requirement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Enforcement of tool/MCP calls **SHALL** be inline on the request/response path (gateway/sidecar/proxy), not only via post-hoc audit.

Inline enforcement means:

verification occurs before the actual tool/MCP call;

the decision (ALLOW/DENY/RESTRICT/REQUIRE_APPROVAL) is applied before the effect is created;

enforcement does not depend on whether the event will be discovered post-hoc;

log-and-flag without enforcement **SHALL NOT** be considered inline enforcement.

### 12.1 Latency-Bounded Enforcement
> **Requirement level:** **MUST** (≤100 ms) · **Applies to:** AG-C3+
> **Requirement level:** **SHOULD** (≤50 ms) · **Applies to:** AG-C6+

For AG-C3+ inline enforcement **SHALL** be latency-bounded. The baseline decision-overhead target is ≤100 ms per tool/MCP call; for AG-C6+ the baseline target is ≤50 ms. Decision overhead is measured from receipt of the complete request at the enforcement boundary until the authorization decision is returned to that boundary. It includes identity, scope, policy and enforcement-artifact checks, but excludes downstream tool/provider execution time and unrelated network transit before request receipt. Implementations **SHALL** record decision latency and timeout outcomes in a measurable, auditable form (A10), and **SHALL** define a hard decision deadline. If the deadline is exceeded, enforcement **SHALL** fail-secure (DENY), not fail-open. A different target **MAY** be adopted only where justified by the risk profile and documented in the Approval Package (A12); the baseline remains the default.

When the hard decision deadline under this subsection is exceeded and the required fail-secure DENY is applied, the system **SHALL** generate ENFORCEMENT_LATENCY_VIOLATION for A21 event recording and AG7 §11 notification. Exceeding a baseline decision-overhead target without exceeding the hard decision deadline **SHALL NOT** by itself generate this event.

### 12.2 Enforcement Independence
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Inline enforcement **SHALL** work without agent cooperation:

the agent cannot "skip" enforcement via instruction;

the agent cannot request a bypass;

the enforcement layer is independent of model/provider;

failure of the enforcement layer → DENY (**A16 §38**).

An anti-pattern: enforcement executed only inside the model via instruction — PROHIBITED as inline enforcement.

### 12.3 Dual-Layer Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Enforcement **SHALL** provide two independently enforceable control layers:

logical/action layer — enforcement of identity, intent, action, resource, policy, delegation and applicable data scope at the gateway or equivalent enforcement point;

execution/behavior layer — enforcement of the permitted execution boundary and observable behavior (for example, process, filesystem, system-call or network restrictions) through a kernel-level sandbox or an equivalent control applicable to that deployment.

For locally executed agent code, the execution/behavior layer **SHALL** prevent bypass of the authorized tool path and restrict relevant host access. For a remote MCP server or external provider whose internal execution environment is outside the agent operator's control, the requirement applies at the agent-side invocation/egress boundary and at the provider boundary to the extent contractually or technically enforceable; CAIC **SHALL NOT** imply that the agent's kernel can enforce the remote provider's internal syscalls. General workload isolation remains governed by CAIC-A40; network/egress enforcement remains governed by A41. One logical authorization check without an enforceable execution/communication boundary is insufficient.

### 12.4 Call-Origin Verification
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Runtime **SHALL** accept calls only if they came from an authorized enforcement point (Gateway/sidecar). A direct call to Runtime that bypasses enforcement **SHALL** be blocked at source verification.

### 12.5 Enforcement Process Separation
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+
> **Requirement level:** **MUST** (Extended) · **Applies to:** AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, Regulated High-Assurance, in accordance with CAIC-AG-Extended §§2 and 5

Enforcement **SHOULD** operate in a separate process or trust domain outside the agent sandbox. For deployments within the Extended Profile scope, this separation **SHALL** be mandatory to the extent specified by CAIC-AG-Extended §5. In all cases, the agent **SHALL NOT** be able to modify, bypass or influence enforcement logic, even if compromised; equivalent isolation controls **MAY** satisfy this outcome where process separation is not technically applicable.

### 12.6 Multi-Dimensional Enforcement Granularity
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Enforcement **SHALL** apply at the level of:

binary (which executable initiates);

destination (where);

method (which protocol/operation);

path (which resource/endpoint).

Enforcement that checks only one level is incomplete for consequential actions.

### 12.7 Verified Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Enforcement **SHALL** be verified, not only advertised. For each enforcement surface there **SHALL** be evidence that the policy can block the intended request class, not just observe it.

### 12.8 Credential Confinement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Credentials **SHALL** be fetched from a secret store at the enforcement boundary and **SHALL NOT** be exposed to the agent, prompt, memory or trace. Secret rotation is independent of the agent lifecycle.

### 12.9 Mandatory Lifecycle Hooks
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The agent runtime **SHALL** provide hooks at minimum for:

before/after agent execution;

before/after model call;

before/after tool call.

Hooks **SHALL** be enforceable and **SHALL NOT** depend on agent cooperation.

### 12.10 Guardrails for External Models
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Inline enforcement (**AG6 §12**) and applicable prompt/output protections (**AG10 §§12–13**) **SHALL** apply to all models, including external/third-party models. Every external model invocation **SHALL** pass through an enforcement boundary that applies the required identity, policy, data-protection and audit controls. This does not require a single centralized routing service or physical gateway for every deployment; distributed enforcement components **MAY** be used if they provide equivalent, non-bypassable controls and coherent evidence.

### 12.11 Oversight Tampering Prohibition
> **Requirement level:** **MUST** · **Applies to:** AG-C2+
> **Requirement level:** **MUST** (indirect) · **Applies to:** AG-C3+

An agent **SHALL NOT** be permitted to cause, directly or indirectly, the degradation, disabling, bypassing or removal of any control that supervises it. This prohibition applies to:

monitoring (**AG7 §4**, §13);

enforcement (this section);

audit (A10);

evidence integrity (A25);

kill switch (**AG8 §4**);

policy evaluation (A28);

identity and attestation (AG3);

network control (A41);

isolation (A40);

any other CAIC control applicable to the agent.

Direct actions: the agent's own tool/MCP/model calls targeting control infrastructure.

Indirect actions:

agent instructs human operator to disable a control;

agent delegates to sub-agent that performs disabling;

agent exploits tool whose legitimate use has a side effect on controls (e.g., config-management tool);

agent modifies configuration on which the control plane depends;

agent alters its own execution environment to escape supervision;

agent causes resource exhaustion that degrades monitoring or audit component.

Detection requirements:

Control plane **SHALL** monitor for any write attempt (successful or failed) by an agent to control-plane configuration, audit records, policy, identity, or kill-switch state.

Control plane **SHALL** monitor for commands that, if executed, would disable a control (even if legitimate in another context).

Control plane **SHALL** correlate agent actions with control-plane state changes; any state change not attributable to an authorized human or system process **SHALL** be flagged.

Attempts **SHALL** be logged regardless of success.

On detection:

event OVERSIGHT_TAMPERING_ATTEMPT **SHALL** be generated (**AG7 §11**);

action **SHALL** be BLOCKED if it has not yet executed;

if the action executed and a control was degraded, the applicable protective response under **AG8 §10** **SHALL** be triggered immediately: the minimum protective response applies at the class thresholds stated in **AG8 §10**; full autonomous containment remains limited to AG-C5+ and its stated triggering conditions;

AISO **SHALL** be notified;

evidence **SHALL** be preserved (A10, A25).

Relationship to **AG7 §20.1**: **AG6 §12.11** detection and response apply at AG-C2+. **AG7 §20.1** control-degradation detection is an additional **MUST** at AG-C3+ only. For AG-C2, **AG6 §12.11** remains applicable without importing the AG-C3+ requirements of **AG7 §20.1**; for AG-C3+, both controls apply, with AG6 identifying agent-initiated cause and AG7 detecting the degraded control state.

### 12.12 Control Plane Integrity Protection
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The control plane **SHALL** be architected so that no agent, regardless of Agent Class, has write authority to any of the following, unless explicitly authorized by an authorized human via an approved change process (A12):

policy store (A28);

audit store (A10);

evidence integrity store (A25);

identity store (AG3);

kill-switch state (**AG8 §4**);

attestation state (AG3);

allowlist configuration (**AG6 §3**);

enforcement configuration (**AG2 §2**);

monitoring configuration (**AG7 §13**);

control-plane service configuration.

Where an agent requires interaction with any of the above, the interaction **SHALL** be through a mediated API that:

requires a distinct, authorized identity (not the agent's execution identity);

enforces the approved change process;

generates immutable audit evidence;

does not permit the agent to influence the outcome through its own execution context.

The control plane **SHALL** be independently isolated from the data plane (AG-Blueprint §4.2) so that data-plane compromise cannot cascade into control-plane compromise.

### 12.13 Watchdog Independence
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Any watchdog, health-check, or supervisory process that monitors agent behavior **SHOULD** operate in a process, container, or trust domain separate from the agent's execution environment. For AG-C4+, this **SHALL** be mandatory.

The watchdog **SHALL**:

not be modifiable by the agent;

not be dependent on the agent's cooperation to function;

not be reachable from the agent's network scope unless explicitly required;

persist state independently of the agent's state;

continue functioning if the agent becomes unresponsive or compromised.

Where a watchdog runs in the same environment as the agent (e.g., for latency reasons), it **SHALL** be protected by hardware-level isolation (Extended §4.5) or by a verifiable out-of-band channel. For AG-C3 (where Watchdog Independence is **SHOULD**), an implementation **MAY** document a Sponsor-accepted gap if the latency requirement makes full independence infeasible — the gap **SHALL** be reviewed at the next reassessment.

### 12.14 Runtime Credential Exposure Boundary
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where agent code executes in a process, worker, container, extension or other workload that may possess credentials

The runtime **SHALL** enforce the credential isolation requirements in **AG3 §§4.6–4.7** against the effective process and workload boundary, not only against model context or tool arguments. Credentials **SHALL NOT** be exposed to agent-controlled code through inherited environment variables, process inspection interfaces, inherited file descriptors, mounted secret paths, local metadata endpoints or ambient host credential stores unless explicitly required, narrowly scoped and independently enforced.

Credential-bearing workers and brokers **SHALL** be isolated from untrusted code execution. Where a worker must hold a credential to perform a downstream action, the agent **SHALL** request the action through a broker or equivalent enforcement boundary; it **SHALL NOT** obtain the worker's credential or arbitrary access to the worker's process context. Workload identity and cloud metadata endpoints **SHALL** be restricted to the minimum authorized audience, resource and operation.

The implementation **SHALL** verify the effective exposure boundary, including child-process inheritance and container mounts. If a secret may have been exposed to compromised or untrusted code, the credential **SHALL** be treated as potentially compromised; affected actions **SHALL** be contained and the credential **SHALL** be assessed for revocation or rotation. A claim that the secret was not intentionally placed in the prompt is insufficient evidence of confinement.

Any AGENT_RUNTIME_SECRET_EXPOSURE event arising from an exposure identified under this subsection is generated under AG3 §4.12, subject to the trigger threshold in that section; this subsection does not generate a separate event.

### 12.15 Local Execution Context Trust and Authorization Binding
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where an agent executes locally and can invoke tools, access protected resources, hold or obtain credentials, or initiate an external effect

Every protected authorization decision for an in-scope local execution **SHALL** preserve the identity of the applicable authority subject and **SHALL** be bound to both the stable agent_id and the specific execution_context_ref. The pair (agent_id, execution_context_ref) identifies the acting agent within the specific execution context; it does not, by itself, constitute the authorization subject or establish execution authority. A valid agent identity **SHALL NOT**, by itself, authorize a different or unverified execution context, and permissions granted to one context **SHALL NOT** be inherited by another.

The execution_context_ref **SHALL** resolve to the applicable CAIC-A23 execution binding and be correlated with the relevant workload identity (A24) and agent attestation (A27), according to their respective applicability and requirements. The association between the executing process/workload and that context **SHALL** be verifiable. Process names, hostnames, IP addresses, agent-supplied identifiers, or self-reported claims alone **SHALL NOT** establish the binding. This requirement is outcome-based and **SHALL NOT** prescribe a vendor, operating system, kernel interface, system call, or universal hardware-attestation mechanism.

Environment trust signals used to authorize an operation **SHALL** originate from a source sufficiently independent of the agent's execution authority and protected against alteration or suppression by that agent. A posture statement produced solely by the agent **SHALL** be treated as unverified supplementary information, not as independent evidence of a trusted environment. Where source independence, integrity, or provenance cannot be established, the signal **SHALL** be recorded as UNKNOWN or UNTRUSTED, as appropriate, and **SHALL NOT** be treated as TRUSTED.

The environment trust assessment **SHALL** cover, where applicable to the deployment and operation: integrity and identity of the executing process, workload and relevant executable artifacts; operational and integrity status of security controls relied upon by the authorization policy; indicators of compromise or unauthorized modification relevant to the execution context; configuration and effective operation of isolation and execution boundaries; and integrity and currency of the binding between agent_id, execution_context_ref and the observed process/workload.

The assessment **SHALL** distinguish at least:

TRUSTED — relevant state is supported by sufficiently independent, valid and current evidence;

UNTRUSTED — evidence indicates a material integrity, security or policy failure;

UNKNOWN — evidence is missing, unverifiable, conflicting or insufficient to establish a state;

STALE — previously valid evidence has exceeded its policy-defined freshness limit or can no longer be relied upon as current.

A STALE signal **SHALL NOT** be treated as TRUSTED. Freshness limits **SHALL** be defined by policy for the relevant signal and operation, taking account of Agent Class, operation risk, potential impact, execution duration and the environment. The policy **SHALL** define the maximum permitted age, time basis and response to missing or delayed updates. This profile does not impose one universal freshness interval.

The applicable trust state **SHALL** be evaluated before each protected action. For long-running or consequential operations, the implementation **SHALL** also monitor for material trust-state changes during execution at a cadence or on events defined by policy. Where a material change invalidates the authorization basis, new effects **SHALL** be blocked and the active operation **SHALL** be interrupted, suspended or safely contained as appropriate; AG8 **SHALL** govern incident containment and recovery.

UNKNOWN or STALE **SHALL NOT** automatically require indiscriminate shutdown of every agent function. Policy **MAY** permit explicitly bounded, lower-risk activity in an unverified context. However, an operation whose policy requires a verified TRUSTED context **SHALL** be denied or restricted when the state is UNTRUSTED, UNKNOWN or STALE. Failure to obtain a required independent signal **SHALL NOT** be interpreted as a positive trust result.

Reauthorization after a trust failure or expiry **SHALL** require a new, sufficiently independent and current assessment establishing the required state, followed by a new authorization decision for the specific execution context and action. User re-login, session refresh, or the agent repeating its own assertion **SHALL NOT**, by itself, restore environment trust.

Evidence for each applicable decision **SHALL** identify the execution_context_ref, trust state, signal source and provenance, observation and check times, applicable freshness limit, policy version, action, decision and A10/A25 evidence reference. Sensitive signal contents **SHALL** be protected in accordance with applicable data and evidence requirements.

## 13. Unified Agent Gateway
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+
> **Requirement level:** **MUST** (Extended) · **Applies to:** AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, Regulated High-Assurance, in accordance with CAIC-AG-Extended §§2 and 5

For AG-C3+, enforcement of agent-to-tool traffic **SHOULD** use a unified logical Agent Gateway. For deployments within the Extended Profile scope, this **SHALL** be mandatory to the extent specified by CAIC-AG-Extended §5. Whether implemented as one gateway or distributed components, all tool paths **SHALL** apply equivalent identity, policy, authorization and audit controls. Where a gateway is the required enforcement path, direct tool calls that bypass it **SHALL** be blocked. The gateway/enforcement components **SHALL NOT** be modifiable by any agent (see §12.12).

## 14. Centralized LLM Routing
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+
> **Requirement level:** **MUST** (Extended) · **Applies to:** AG-C6 (partial Extended), AG-C7 (full Extended), CRITICAL, Regulated High-Assurance, in accordance with CAIC-AG-Extended §§2 and 5

A centralized LLM routing layer **SHOULD** be provided for AG-C3+ and **SHALL** be provided for deployments within the Extended Profile scope, to the extent specified by CAIC-AG-Extended §5. Where implemented or required, all model invocations in its scope **SHALL** pass through that layer, which applies quotas and guardrails before calling the model. Regardless of whether centralized routing is deployed, every external model invocation **SHALL** pass through the non-bypassable enforcement boundary required by §12.10. A direct model call that bypasses required enforcement **SHALL** be blocked. The routing layer **SHALL NOT** be modifiable by any agent (see §12.12).

## 15. Stateful Code Execution Sandbox
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

### 15.1 Host-Resource Transfer Boundary
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Sandbox isolation **SHALL** include all paths by which data or files can be transferred from the sandbox to the host or another execution trust domain. Such transfers **SHALL** use an explicit broker or equivalent enforcement boundary with action-specific authorization, destination/path allowlists and attributable evidence. Implementations **SHALL** canonicalize and validate destination paths, reject traversal and symlink-based escape, and prevent writes outside the authorized destination set. A sandboxed agent **SHALL NOT** gain host write authority through an internal SDK helper, convenience API, callback or tool implementation.

AI-generated code **SHALL** execute in a stateful, isolated sandbox with process-level isolation. The sandbox preserves state within a session but is destroyed on session end. Code **SHALL NOT** have access to host resources outside the sandbox.

### 15.2 Workspace, Container and Host Boundary Integrity
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where workspace isolation, containers, shared filesystems or host mounts are used

The effective sandbox boundary **SHALL** be determined from the actual runtime configuration, not from a product label or declared workspace path. The enforcement point **SHALL** validate the canonical working directory and every resolved filesystem path at the time of access. It **SHALL** reject traversal, symlink escapes, mount redirection and ambiguous path resolution; validation **SHALL** account for race conditions between path checking and file access (including time-of-check/time-of-use changes).

Container and VM isolation **SHALL** be evaluated against effective privileges and reachable host interfaces. Unless explicitly required and separately authorized, agent execution **SHALL NOT** receive privileged container mode, host PID/network namespaces, host root or sensitive host mounts, container-runtime sockets, broad shared-filesystem access, or equivalent host-control capabilities. A mount or shared filesystem **SHALL** expose only the minimum authorized paths and operations.

Local control endpoints, extension bridges and host services reachable by an agent or by untrusted content **SHALL** require authenticated, narrowly scoped, origin/session-bound requests and shall reject unauthenticated or cross-session control attempts. Network reachability alone **SHALL NOT** confer authority. If the effective boundary or authorization cannot be established, access **SHALL** be denied. Applicable network and egress controls remain subject to A41.

### 15.3 Data-Embedded Resource Reference Isolation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where agents or their tools process structured data, datasets, archives, document formats, templates or other inputs capable of referencing external/local resources

A path, URI, external-storage reference, linked resource or deferred data reference embedded in untrusted input **SHALL** be treated as an untrusted request to access a separate resource; it **SHALL NOT** inherit the trust or access rights of the containing file, dataset or document.

Before resolving or dereferencing such a reference, the receiving component **SHALL** independently authorize the source, scheme, destination, resource identity and data scope. Local-file references **SHALL** be constrained to an explicit authorized resource set and checked against canonical paths, traversal, symlink resolution, mount boundaries and race conditions at the point of access. Network references **SHALL** be subject to **AG6 §3.9** and A41. References to process environments, runtime metadata, credentials, internal control endpoints or other sensitive host resources **SHALL** be denied unless separately and explicitly authorized by policy.

Parsers, converters, previewers, indexing workers and data loaders **SHALL** run with least privilege and **SHALL NOT** have broader filesystem or network authority merely because they process a user-supplied or agent-selected file. Where the format or reference semantics cannot be safely constrained, external reference resolution **SHALL** be disabled or the input **SHALL** be rejected. A successful parse **SHALL NOT** itself authorize referenced-resource access.

When a reference under this subsection is denied by the independent authorization required by this subsection, the system SHALL generate AGENT_DATA_REFERENCE_BLOCKED for A21 event recording and AG7 §11 notification. A network reference that is denied under §3.9 remains governed by AGENT_EGRESS_BLOCKED and SHALL NOT generate a second event under this subsection. Rejection of an input because the format or reference semantics cannot be safely constrained SHALL NOT by itself generate AGENT_DATA_REFERENCE_BLOCKED.

## 16. Failure Behavior
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

On failure of the tool/MCP gateway or mandatory inline enforcement:

new tool calls **SHALL** be denied;

in-flight calls that have not crossed the external side-effect boundary **SHALL** be cancelled or prevented from proceeding where technically possible;

calls that may already have crossed the side-effect boundary **SHALL NOT** be blindly replayed or represented as cancelled;

their outcome **SHALL** be classified as known or unknown and resolved through A22 recovery/reconciliation;

stateful MCP sessions **MAY** be suspended or invalidated, but session suspension alone **SHALL NOT** be treated as proof that an in-flight external action was cancelled;

event TOOL_GATEWAY_FAILURE **SHALL** be generated with attributable execution/correlation references;

recovery **SHALL** follow A22.

Fail-open for mandatory tool enforcement is PROHIBITED. An uncertain external outcome **SHALL** remain subject to the A22 unknown-outcome protections until reconciled.

### 16.1 Policy Plane Unreachable → Deny
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

If the policy plane is unreachable or does not respond within the configured timeout, actions **SHALL** be denied unless the enforcement point can evaluate them using a locally available, cryptographically verified and currently valid compiled enforcement artifact (**AG2 §2.1**). Offline evaluation **MAY** authorize only actions already covered by that artifact and only within its explicit validity period, scope, freshness and revocation conditions. An artifact that is expired, revoked, unverifiable, stale beyond its permitted bound, or insufficient to evaluate the requested action **SHALL** result in DENY. If policy freshness or revocation status cannot be established within the artifact's permitted offline validity, the action **SHALL** be denied. Implementations **SHALL NOT** treat policy-plane unavailability as permission to use an unbounded or last-known permissive policy. Fail-open is PROHIBITED.
## 18. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | Each tool/MCP scope **SHALL** be in the ACM. | AG-C2+ |
| 2 | Agent MCP scope **SHALL** be a subset of tenant-wide allowlist. | AG-C2+ |
| 3 | Tool budgets **SHALL** be enforced in runtime. | AG-C2+ |
| 4 | Each MCP invocation **SHALL** be bound to agent identity; stateful sessions, where used, **SHALL** also be bound to identity. | AG-C2+ |
| 5 | Stateful MCP session **SHALL NOT** be reused across agents or tenants. | AG-C2+ |
| 6 | Tool escalation **SHALL** be detected. | AG-C2+ |
| 7 | Aggregate tool composition **SHALL** be checked. | AG-C2+ |
| 8 | Egress **SHALL** be agent-scoped and class-aware. | AG-C2+ |
| 9 | Action-level policy **SHALL** apply before tool authorization. | AG-C2+ |
| 10 | The AG6 tool-invocation SDK **SHALL NOT** create authority. | AG-C3+ when such an SDK is used (**MUST**) |
| 11 | Enforcement **SHALL** be inline, not post-hoc. | AG-C2+ |
| 12 | Inline enforcement **SHALL** be latency-bounded. | AG-C3+ |
| 13 | Enforcement **SHALL** work without agent cooperation. | AG-C2+ |
| 15 | Enforcement **SHALL** provide independently enforceable logical/action and execution/behavior layers, as applicable. | AG-C3+ |
| 16 | Runtime **SHALL** verify the call origin. | AG-C3+ |
| 17 | Enforcement **SHOULD** be process/trust-domain separated; **MUST** where the Extended Profile applies, as specified in CAIC-AG-Extended §§2, 4.6 and 5. | AG-C3+ / AG-C6 (partial Extended) / AG-C7 / CRITICAL / Regulated High-Assurance |
| 18 | Enforcement **SHALL** be multi-dimensional. | AG-C3+ |
| 19 | MCP registry **SHOULD** be vetted; where used, published versions **SHALL** be immutable; consequential tool definitions **SHALL** be integrity-pinned. | AG-C3+ |
| 20 | MCP runtime contract **SHOULD** be declared; **SHALL** where provided or required by deployment profile. | AG-C3+ |
| 21 | Credentials **SHALL NOT** appear in agent context. | AG-C2+ |
| 22 | Human approval **SHALL** be required for permission changes. | AG-C2+ |
| 23 | Policy plane unreachable without a valid local compiled enforcement artifact **SHALL** lead to DENY. | AG-C2+ |
| 24 | Agent **SHALL NOT** tamper with supervising controls (direct or indirect). | AG-C2+ / AG-C3+ (indirect) |
| 25 | Control plane **SHALL** be isolated from data plane. | AG-C2+ |
| 26 | Watchdog **SHALL** be independent of the agent. | AG-C3+ (**SHOULD**) / AG-C4+ (**MUST**) |
| 27 | Untrusted tool inputs **SHALL NOT** be evaluated as executable expressions; interpreter inputs **SHALL** be typed and constrained. | AG-C2+ |
| 28 | Internal SDK/runtime helpers **SHALL NOT** be implicitly model-callable; host transfers **SHALL** have a separate enforced boundary. | AG-C2+ (catalog) / AG-C3+ (sandbox host transfer) |
## 19. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Wildcard tool scope | PROHIBITED | AG-C2+ |
| MCP invocation or stateful session without agent binding | PROHIBITED | AG-C2+ |
| Cross-agent or cross-tenant reuse of a stateful MCP session | PROHIBITED | AG-C2+ |
| Tool substitution outside the ACM | PROHIBITED | AG-C2+ |
| Aggregate effect outside scope | PROHIBITED | AG-C2+ |
| MCP server outside tenant allowlist | PROHIBITED | AG-C2+ |
| Action-level policy not applied | PROHIBITED | AG-C2+ |
| SDK-based invocation without identity binding | PROHIBITED | AG-C3+ |
| Enforcement only post-hoc | PROHIBITED | AG-C2+ |
| Inline enforcement with fail-open on timeout | PROHIBITED | AG-C2+ |
| Enforcement dependent on agent cooperation | PROHIBITED | AG-C2+ |
| Single-layer enforcement | PROHIBITED | AG-C3+ |
| Agent able to modify, bypass or influence enforcement logic | PROHIBITED | AG-C2+ |
| Single-dimension enforcement for consequential actions | PROHIBITED | AG-C3+ |
| Unverified MCP server or altered consequential tool definition in production | PROHIBITED | AG-C3+ (where a vetted registry is used) |
| Credential visible in agent context | PROHIBITED | AG-C2+ |
| Unbounded offline authorization or policy-plane outage treated as ALLOW | PROHIBITED | AG-C2+ |
| Agent with write authority to control plane | PROHIBITED | AG-C2+ |
| Watchdog co-located with agent without isolation | PROHIBITED | AG-C4+ |
| Agent tampering with monitoring/audit/kill switch | PROHIBITED | AG-C2+ |
| Untrusted parameters passed to unsafe dynamic evaluation | PROHIBITED | AG-C2+ |
| Internal SDK/runtime helper implicitly exposed as model-callable tool | PROHIBITED | AG-C2+ |
| Sandbox-to-host write without separate authorization and destination validation | PROHIBITED | AG-C3+ |
| Agent-controlled modification of executable hooks/configuration without revalidation | PROHIBITED | AG-C2+ (where applicable) |
| Host-side launch of agent-modified artifacts without trust revalidation | PROHIBITED | AG-C2+ (where applicable) |
| Sandbox boundary escape through working-directory, mount, namespace or host-control interface | PROHIBITED | AG-C2+ (where applicable) |
## 20. Requirement Level Summary (AG6)
| Section | Level | Applies To |
| --- | --- | --- |
| §2 Tool/MCP scope | **MUST** | AG-C2+ |
| §3 Tenant-wide MCP | **MUST** | AG-C2+ |
| §3.1 Vetted registry | **SHOULD** | AG-C3+ |
| §3.2 MCP runtime contract | **SHOULD** | AG-C3+ |
| §3.3 Transport-neutral MCP authentication | **MUST** | AG-C2+ |
| §3.4 Runtime discovery | **MUST** | AG-C3+ |
| §3.5 Typed tool inputs and interpreter safety | **MUST** | AG-C2+ |
| §3.6 Model-callable surface separation | **MUST** | AG-C2+ |
| §3.7 Executable configuration and persistence protection | **MUST** (where applicable) | AG-C2+ |
| §3.8 Trust-preserving process handoff | **MUST** (where applicable) | AG-C2+ |
| §3.9 Proxy-mediated egress and destination integrity | **MUST** (where applicable) | AG-C2+ |
| §3.10 CI/CD workflow trust-domain isolation | **MUST** (where applicable) | AG-C2+ |
| §3.11 Security scanner isolation and integrity | **MUST** (where applicable) | AG-C2+ |
| §4 Tool budget | **MUST** | AG-C2+ |
| §5 Tool escalation | **MUST** | AG-C2+ |
| §5.1 MCP per-identity | **SHOULD** | AG-C3+ |
| §6 Invocation and optional session binding | **MUST** | AG-C2+ |
| §7 External composition | **MUST** | AG-C2+ |
| §8 Action-level enforcement | **MUST** | AG-C2+ |
| §8.1 Resource-specific | **MUST** | AG-C2+ |
| §8.2 Runtime interception | **MUST** | AG-C2+ |
| §8.3 Semantic intent | **SHOULD** (AG-C3+); **MUST** for destructive or materially irreversible actions | AG-C3+; all classes for the stated destructive-action condition |
| §8.4 Approval completeness | **MUST** (AG-C3+ approval-path completeness); **MUST** for action-specific authorization of destructive/materially irreversible production actions | AG-C3+; all classes for the stated production-action condition |
| §8.5 Open policy | **MUST** | AG-C2+ |
| §8.6 Human approval for permissions | **MUST** | AG-C2+ |
| §9 Agent-scoped egress | **MUST** | AG-C2+ |
| §10 Governed invocation | **MUST** (when an AG6 tool-invocation SDK is used) | AG-C3+ (conditional) |
| §11 Tool substitution | **MUST** | AG-C2+ |
| §12 Inline enforcement | **MUST** | AG-C2+ |
| §12.1 Latency-bounded | **MUST** (≤100 ms) / **SHOULD** (≤50 ms; elevated under AG0 §7.2 where applicable) | AG-C3+ / AG-C6+ |
| §12.2 Enforcement independence | **MUST** | AG-C2+ |
| §12.3 Dual-layer enforcement | **MUST** | AG-C3+ |
| §12.4 Call-origin | **MUST** | AG-C3+ |
| §12.5 Process/trust-domain separation | **SHOULD** / **MUST** (Extended) | AG-C3+ / AG-C6 (partial Extended) / AG-C7 / CRITICAL / Regulated High-Assurance, as applicable under CAIC-AG-Extended §5 |
| §12.6 Multi-dimensional | **MUST** | AG-C3+ |
| §12.7 Verified enforcement | **MUST** | AG-C2+ |
| §12.8 Credential confinement | **MUST** | AG-C2+ |
| §12.9 Lifecycle hooks | **MUST** | AG-C2+ |
| §12.10 External guardrails | **MUST** | AG-C2+ |
| §12.11 Oversight tampering | **MUST** (direct AG-C2+) / **MUST** (indirect AG-C3+) | AG-C2+ / AG-C3+ |
| §12.12 Control plane integrity | **MUST** | AG-C2+ |
| §12.13 Watchdog independence | **SHOULD** (AG-C3+) / **MUST** (AG-C4+) | AG-C3+ / AG-C4+ |
| §12.14 Runtime credential exposure boundary | **MUST** (where applicable) | AG-C2+ |
| §12.15 Local execution context trust and authorization binding | **MUST** (where applicable) | AG-C2+ |
| §13 Unified Agent Gateway | **SHOULD** / **MUST** (Extended) | AG-C3+ / AG-C6 (partial Extended) / AG-C7 / CRITICAL / Regulated High-Assurance, as applicable under CAIC-AG-Extended §5 |
| §14 Centralized LLM routing | **SHOULD** / **MUST** (Extended) | AG-C3+ / AG-C6 (partial Extended) / AG-C7 / CRITICAL / Regulated High-Assurance, as applicable under CAIC-AG-Extended §5 |
| §15 Stateful sandbox | **MUST** | AG-C3+ |
| §15.1 Host-resource transfer boundary | **MUST** | AG-C3+ |
| §15.2 Workspace, container and host boundary integrity | **MUST** (where applicable) | AG-C2+ |
| §16 Failure behavior | **MUST** | AG-C2+ |
| §16.1 Policy plane unreachable and offline artifact | **MUST** | AG-C2+ |
## 21. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Every tool/MCP invocation **SHALL** be bound to authenticated agent identity, execution context, applicable ACM and Access Package, tenant-wide allowlist and action-level policy; a protocol session identifier is required only where the transport uses stateful sessions. Enforcement **SHALL** be inline, latency-bounded, independently enforceable at the logical/action and applicable execution/behavior boundaries, and independent of agent cooperation. MCP authentication **SHALL** be transport-neutral; consequential tool definitions **SHALL** be integrity-verified. A valid local compiled enforcement artifact **MAY** support bounded offline decisions under §16.1; otherwise policy-plane failure results in DENY. Executable hooks/configuration and process handoffs **SHALL** be revalidated at the receiving execution boundary; workspace, container and host isolation **SHALL** be enforced against effective paths, mounts, privileges and reachable control interfaces. Composition does not create authority; authority escalation and technical resource-limit violations are detected and blocked. Untrusted tool inputs **SHALL** remain data and **SHALL NOT** be evaluated as executable expressions; internal SDK/runtime helpers **SHALL NOT** be implicitly exposed as model-callable tools; sandbox-to-host transfers **SHALL** pass a separately authorized and validated boundary. No agent **SHALL** tamper — directly or indirectly — with any control that supervises it; the control plane **SHALL** be isolated from the data plane; watchdog independence **SHALL** follow §12.13. For local execution in scope under §12.15, each protected action **SHALL** be authorized against the specific (agent_id, execution_context_ref), using sufficiently independent and current environment-trust evidence; required checks **SHALL** be repeated during long-running or consequential execution, and trust failure **SHALL** invalidate the affected authorization basis.

## 22. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG6 |
| Title | Tool/MCP & External Action |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A17, A18, A23, A41 |
| Covers | Tool/MCP control, action-level enforcement, inline enforcement, oversight tampering prohibition, control plane integrity, watchdog independence |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
