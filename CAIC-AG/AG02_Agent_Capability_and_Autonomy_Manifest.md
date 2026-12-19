# CAIC-AG2 — Agent Capability & Autonomy Manifest
Document: CAIC-AG2 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A2, A18, A23

## 1. Purpose
CAIC-AG2 defines the machine-readable Agent Capability Manifest (ACM), the Access Package, action-level policy enforcement, and formal policy verification.

## 2. Agent Capability Manifest (ACM)
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

yaml
agent_capability_manifest:
  schema_version:             # version of this ACM schema
  agent_id:
  agent_class:
  version:                     # version of this manifest instance
  digest:

  max_autonomy_level:
  allowed_actions: []
  forbidden_actions: []
  allowed_tools: []
  allowed_mcp_servers: []
  allowed_data_classes: []
  allowed_network_destinations: []

  access_package_ref:
  policy_template_refs: []
  tool_contract_ref:
  policy_verification_ref:
  bundle_signature:
  trust_root_ref:
  compiled_artifact_digest:
  semantic_contract_ref:          # where applicable under **AG10 §13.1**

  budgets:
    max_tool_calls_per_session:
    max_execution_seconds:
    max_tokens:
    max_concurrent_operations:
    max_operational_impact:

  resource_control:
    gpu_quota:
    local_inference_quota:
    compute_quota:

  delegation:
    allowed:
    max_depth:
    max_sub_agents:

  memory:
    persistent:
    allowed_classes: []
    retention:

  human_oversight:
    mode:
    required_for: []

  action_level_policies:
    - action_type:
      target_scope:
      decision:                     # ALLOW | DENY
      obligations:                  # REQUIRE_APPROVAL | REQUIRE_ISOLATION | REQUIRE_HUMAN_REVIEW
        - type:
          approval_ref:
      conditions: []
      context_requirements: []
      impact_class:                 # LOW | MODERATE | HIGH | CRITICAL, per trusted classification scheme
      reversibility_class:          # READ_ONLY | REVERSIBLE | EXTERNALLY_REVERSIBLE | IRREVERSIBLE
      classification_ref:           # trusted classification source/record
      classification_version:       # immutable version of the classification scheme/record

  approval_ref:
  policy_ref:
  effective_from:
  expires_at:
Field notes:

`schema_version` identifies the schema contract used to interpret the manifest; `version` identifies this manifest instance. They **SHALL NOT** be treated as interchangeable. `digest` **SHALL** identify the canonical manifest content, excluding the digest and detached signature fields themselves.

Fields **SHALL** be present when required by the applicable class and deployment profile. A field that is not applicable **SHALL** be explicitly represented as NOT_APPLICABLE where the serialization format supports it; an omitted required field or an unresolved UNKNOWN value **SHALL** fail validation. Optional references below may be absent only under their stated applicability conditions. Empty scope lists **SHALL NOT** be interpreted as unrestricted access.

`policy_template_refs` identifies reusable source templates used to derive policies; `policy_ref` identifies the effective, approved policy set bound to this manifest. They serve different purposes and **SHALL NOT** substitute for one another.

The ACM **SHALL** define the maximum capability boundary available to the agent. The Access Package **SHALL** grant only the specific permissions required within that boundary. Every permission granted by an Access Package **SHALL** be within the corresponding capabilities and scopes declared by the active ACM. At issuance and upon every material update, the Access Package **SHALL** be validated against the ACM, including applicable action, tool, data and resource scopes. An Access Package **SHALL NOT** expand, override or substitute for any ACM constraint. A missing, unresolved or incompatible ACM-to-Access-Package binding **SHALL** prevent issuance or activation of the affected grant.

`memory` and `delegation` declare applicable constraints only. Memory lifecycle/retention requirements remain governed by AG5; delegation identity, credential and lifecycle requirements remain governed by AG3/AG4. AG2 **SHALL NOT** duplicate those lifecycle specifications.

`resource_control` quotas are conditional on the resource being present or exposed by the deployment. An unavailable resource **SHALL** be marked NOT_APPLICABLE, not treated as an unlimited quota.

The `intent_fingerprint` is a per-intent cryptographic attribute defined by the signed intent manifest under **AG3 §6.5**. It **SHALL NOT** be treated as a static ACM attribute. For every action performed by a delegate, the action's execution authorization context and attributable action record **SHALL** reference the `intent_fingerprint` of the governing signed intent manifest in accordance with AG3 §6.5. This reference belongs to the applicable execution and audit context, not to the static ACM schema.

The `semantic_contract_ref` **SHALL** be required or marked NOT_APPLICABLE according to the applicability rules in **AG10 §13.1**. AG2 **SHALL NOT** independently extend the applicability of the Semantic Contract beyond AG10.

### 2.1 Compiled Enforcement Artifact
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The ACM **SHALL** be compilable into an enforcement artifact (compiled bundle) that runtime is obligated to check before each action. The artifact **SHALL** contain allow/block lists, resource patterns, typed policies and an integrity digest. A declarative ACM without a compiled artifact is declared, but not enforced.

### 2.2 Default Enforcement Mode
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The default enforcement mode **SHALL** be strict (fail-closed): if an action is not explicitly allowed, it is denied. A permissive mode **SHALL** require explicit approval, be time-bounded, and be limited to non-production environments. This is the single normative definition of default/permissive mode; §5.2 is a cross-reference.

## 3. Access Package
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

yaml
access_package:
  package_id:
  version:
  scope:
  resources: []
  allowed_actions: []
  allowed_tools: []
  allowed_data_classes: []
  jit:
    enabled:
    max_duration:
  approval:
    required:
    approver_role:
  revocation:
    trigger:
  expires_at:
The Access Package **SHALL** be bound to agent_id, agent_class, the applicable resource and action scopes, and the issuing task or execution context where JIT is used. It **SHALL** be versioned, pass approval in accordance with A12 wherever approval is required by A12 or the package policy, support JIT, be revocable independently of the agent, and be mandatory for Class ≥ AG-C2. `approval.required: true` **SHALL** invoke the A12 approval workflow; setting it to false **SHALL NOT** waive an approval independently required by A12 or another applicable normative requirement.

A JIT grant **SHALL** specify its scope, activation time, maximum duration/expiry, and revocation conditions. It **SHALL** be limited to the approved agent, resource, action and task/context; it **SHALL** expire automatically on its stated expiry or task completion, whichever occurs first, unless the governing policy explicitly defines a shorter validity. Revocation **SHALL** take effect before the next protected action. A JIT grant **SHALL NOT** itself create an exemption from applicable approval requirements. Where approval is required by A12 or the governing package policy, the grant **SHALL NOT** be activated until the required approval has been obtained and recorded. For AG-C3+ JIT access, approval **SHALL** be obtained before activation, in accordance with AG3 §10. This requirement applies independently of `approval.required` in the Access Package. For delegated execution, the JIT grant **SHALL** also be bound to the applicable intent manifest in accordance with AG3 §6.5. Wildcard privileges for consequential actions are PROHIBITED.

When a JIT grant expires under this section due to its stated expiry or task completion, the system SHALL generate AGENT_JIT_EXPIRED for A21 event recording and AG7 §11 notification. Revocation or cancellation of a JIT grant SHALL NOT generate this event under this section.

## 4. Policy Templates
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

A normative library of templates for typical scenarios (finance, HR, security operations, customer support, engineering automation, research/analysis). Providing templates is **SHOULD**. When a template is provided or deployed, each template **SHALL** be versioned, customisable without weakening normative constraints, approved at first use where required by A12, and reference A3/A28.

## 5. Action-Level Policy
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Beyond tool scope and data scope, AG2 requires action-level policies:

action_type identifies the action (approve_transaction, send_external_email, modify_production_config, etc.);

decision specifies the permission outcome: ALLOW or DENY;

obligations specify additional enforcement requirements, where applicable: REQUIRE_APPROVAL, REQUIRE_ISOLATION or REQUIRE_HUMAN_REVIEW;

conditions and context_requirements define when the policy applies and which execution attributes must be available and verified;

enforcement occurs in A16/A23 before actual execution;

action-level policy is part of the ACM.

Action-level policy does not replace tool/MCP control (AG6) and data control (A33); it complements them at the level of intent. For C2+, an action permission **SHALL** be bound to the target resource or a defined resource pattern and, where relevant, to data scope and execution context. An action name alone (for example, `modify_production_config`) is not a sufficient permission scope.

The action-level policy decision **SHALL** distinguish the permission outcome (ALLOW or DENY) from additional enforcement obligations. Obligations such as REQUIRE_APPROVAL, REQUIRE_ISOLATION and REQUIRE_HUMAN_REVIEW **SHALL** be represented separately from the permission decision and **SHALL NOT** override a DENY. Conditions **SHALL** define the predicates under which the policy applies. Context requirements **SHALL** identify the execution attributes that must be available and verified for evaluation. A required condition or context attribute that is missing, stale, invalid or unverifiable **SHALL** cause the affected protected action to fail closed.

When action-level policy evaluation yields a REQUIRE_APPROVAL obligation under this section, the system SHALL generate AGENT_APPROVAL_REQUIRED for A21 event recording and AG7 §11 notification. An ALLOW or DENY permission outcome alone SHALL NOT generate this event; REQUIRE_ISOLATION and REQUIRE_HUMAN_REVIEW are distinct obligations and SHALL NOT generate this event under this section.

### 5.1 Two-Level Policy Separation
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Policy **SHALL** be split into organization-wide and agent-specific. Organization-wide policy applies to all agents and **SHALL NOT** be overridden by agent-specific policy. Agent-specific policy **MAY** strengthen, but **SHALL NOT** weaken, org-level policy.

### 5.2 Default and Permissive Modes
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The requirements in §2.2 govern default and permissive enforcement modes and **SHALL** be applied without variation.

### 5.3 Permission Composition and Decision Precedence
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The effective permission for an action **SHALL** be the intersection of all applicable constraints and grants, including the active ACM, Access Package, organization-wide policy, agent-specific policy, action/resource/data scope, tool/MCP scope, execution contract and applicable runtime authorization requirements. A grant in one layer **SHALL NOT** override a restriction or denial in another layer.

An explicit DENY from any applicable policy or enforcement layer **SHALL** take precedence over ALLOW. Absence of an explicit applicable allow **SHALL** result in DENY. Agent-specific policy **MAY** narrow organization-wide permission but **SHALL NOT** broaden it. Scope composition **SHALL** be type-aware: resource, tool and data scopes use intersection; policy predicates and mandatory conditions are conjunctive; numeric ceilings use the most restrictive applicable bound; and enumerated action permissions use the intersection of permitted actions. Implementations **SHALL** preserve the semantics of each constraint type rather than flattening unlike constraints into one scalar.

If a required policy, scope, contract, artifact, identity binding or evaluation result is missing, invalid, stale or unavailable, the protected action **SHALL** fail closed. A policy evaluation error **SHALL NOT** be interpreted as permission. This rule defines CAIC behavior regardless of the policy engine selected.

### 5.4 Impact and Reversibility Classification
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Every high-impact or consequential action represented in an action-level policy **SHALL** carry a trusted, machine-readable impact and reversibility classification. The classification **SHALL** be supplied by an organization-approved trusted classification source or control-plane registry; an agent, model, tool response, task prompt or other execution-time untrusted input **SHALL NOT** assign or downgrade its own classification.

The classification record **SHALL** identify at minimum: the action type; the target resource or resource class; the material action parameters on which impact or reversibility depends; the impact class; the reversibility class; the classification source/reference; and the immutable classification record or scheme version. The reversibility vocabulary **SHALL** distinguish at least READ_ONLY, REVERSIBLE, EXTERNALLY_REVERSIBLE and IRREVERSIBLE. Impact classes **SHALL** be defined by the organization-approved classification scheme and **SHALL** include an unambiguous mapping to the applicable policy consequences.

The classification **SHALL** be bound to the canonical action parameters, target and execution context used for authorization. A material change to the action, target or parameters **SHALL** invalidate the prior classification and require reclassification and policy evaluation before execution. Runtime enforcement **SHALL** validate the classification reference and version and **SHALL** apply the corresponding deterministic policy constraints; the classification **SHALL NOT** itself grant permission or replace approval, semantic-intent, tool, resource or runtime authorization checks.

A missing, unknown, ambiguous, stale, unverifiable or contradictory classification **SHALL** fail closed. Where the governing policy permits a review path, the action **MAY** be escalated for classification or human review; it **SHALL NOT** execute while classification remains unresolved.

For a multi-step action, workflow or multi-agent execution chain, the effective classification **SHALL** preserve the highest impact and least reversible classification among all steps and delegated actions that contribute to the requested outcome. A later step, sub-agent or intermediary **SHALL NOT** downgrade the chain classification. Reclassification **SHALL** occur if the planned steps, target or material parameters change.

This section defines classification and enforcement requirements only. Action-specific human authorization and approval requirements for destructive or materially irreversible production actions remain governed by **AG6 §§8.3–8.4** and A12; AG2 **SHALL NOT** duplicate or weaken them.


### 5.5 Informative Credential Lifetime Guidance
> **Requirement level:** Informative · **Applies to:** all deployments using scoped credentials

The following values are illustrative starting points for policy design, not CAIC limits or safe harbors. Implementations **SHOULD** set credential validity to the shortest period compatible with the authorized task and operational need. The applicable lifetime **SHALL** also account for Agent Class, impact, reversibility, credential type, task duration, audience, revocation capability and the consequences of credential compromise. A shorter lifetime or stricter binding **SHALL** be used where required by policy or risk.

| Risk classification | Illustrative maximum credential lifetime | Binding guidance |
| --- | ---: | --- |
| LOW | Up to 30 days | Bearer only where permitted by policy and supported by adequate scope, audience, expiry and revocation controls |
| MEDIUM | Up to 7 days | Prefer sender-constrained binding where supported; bearer remains subject to documented residual-risk acceptance |
| HIGH | Up to 24 hours | Sender-constrained binding strongly recommended; required where policy or risk assessment determines it necessary |
| CRITICAL | Up to 1 hour | Sender-constrained binding strongly recommended; required where policy or risk assessment determines it necessary |
| JIT grant | No general lifetime; bounded by the approved task and Access Package | Use the shortest practical grant and credential lifetime; AG3 §10 and §6.4 govern JIT and credential binding |

These examples **SHALL NOT** override stricter requirements in AG3, A12, the applicable policy or the deployment profile. Risk labels are determined by the trusted classification scheme under §5.4; they **SHALL NOT** be inferred from credential lifetime. A JIT grant duration and the lifetime of a credential used to exercise that grant are distinct limits and **SHALL** be governed separately. AG3 §10 governs JIT access, and AG3 §6.4 governs credential mode classification and binding.

## 6. Resource Control

### 6.1 Extended Resource Control
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Resource control **SHALL** cover tokens, GPU, local inference and compute quotas. For Class ≥ AG-C3 quotas **SHALL** be enforceable in runtime, not only in reporting.

### 6.2 Continuous Permission Right-Sizing
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

The system **SHOULD** periodically (at least quarterly) generate least-privilege recommendations based on actual access patterns. Any recommendations generated **SHALL** be attributable; application **SHALL** be via controlled change.

### 6.3 Long-Running Session Governance
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Sessions longer than 1 hour **SHALL** require re-attestation (AG3). A new session **MAY** receive a new session budget, but starting, splitting or renewing a session **SHALL NOT** reset or replenish cumulative daily or other period-based budgets. Cumulative usage **SHALL** remain attributable across sessions for the same applicable agent, tenant and budget period. Sessions longer than 8 hours **SHALL** require explicit renewal with Sponsor approval before further protected actions.
### 6.5 Live Policy Updates and State Tracking
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

For long-running executions, policy updates **SHALL** be activated atomically as a new identifiable policy version and **SHALL** apply to every protected action authorized after activation. Enforcement points **SHALL** not mix rules from partially activated versions. In-flight actions **SHALL** follow the policy version and authorization decision under which they were admitted, unless an applicable emergency revocation or safety control requires termination or containment. Before any subsequent protected action, the runtime **SHALL** evaluate the currently active version; if it is unavailable, invalid or cannot be evaluated, the action **SHALL** fail closed. The system **SHALL** retain sufficient execution state to assess completed actions and resources already touched. A new policy version **SHALL NOT** retroactively rewrite completed side effects; conflicts with completed actions **SHALL** generate a finding and, where needed, remediation workflow. A policy update that removes or narrows permission **SHALL** prevent subsequent actions outside the new scope.

### 6.6 Separation of Routing and Authorization
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Model routing and authorization **SHALL** be separate concerns. A routing rule **SHALL NOT** grant permission to mutate a system. Tool permission **SHALL NOT** grant permission to send data to any model provider. A different model or route **SHALL NOT** silently become a more privileged route.
## 7. ACM Binding
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The ACM **SHALL** be bound to:

agent_id + version + artifact digest;

approval (A12);

Execution Contract (A23);

policy version (A28);

Access Package;

Semantic Contract, where applicable under **AG10 §13.1**;

The ACM **SHALL NOT** be portable between versions without reassessment.

### 7.1 Formal Policy Verification
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+
> **Requirement level:** **MUST** (Extended) · **Applies to:** AG-C6 (partial Extended), AG-C7 (full Extended), Risk Class CRITICAL (as defined by A7), and Regulated High-Assurance deployments, in accordance with CAIC-AG-Extended §§2 and 5

`CRITICAL` refers to the A7 risk classification; `AG-C7` refers to the agent class. These are independent classifications. The Extended **MUST** requirement also applies to AG-C6 to the extent specified by CAIC-AG-Extended §5 and to Regulated High-Assurance deployments.

For baseline AG-C4+ deployments outside the Extended Profile and absent another applicable normative requirement that expressly makes verification mandatory, formal policy verification is **SHOULD**: it is recommended but is not a **MUST** solely because the agent is AG-C4 or higher. Formal verification becomes mandatory (**MUST**) where the Extended Profile applies, within the scope defined for the applicable deployment in CAIC-AG-Extended §4.1 and §5, or where another applicable normative requirement expressly requires it, including the elevation of applicable **SHOULD** requirements under **AG0 §7.2**. Whenever the **MUST** level applies, verification **SHALL** be completed before activation. Verification **SHALL** check that policy remains within the organization-defined boundary and **SHALL** identify whether new rules add risky access relative to the current state.

### 7.2 Contract Check (Pre-Deployment)
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Contract Check **SHALL** be performed before deployment — a static check of alignment between the declared agent boundary and the actual tools/resources it can reach. The check **SHALL** detect at minimum: UNSCOPED_ALLOW_PERMISSION, UNDECLARED_TOOL_SCOPE, STALE_ALLOW/BLOCK_PERMISSION. Critical findings block deployment. The resource-specific action-binding requirement in **AG6 §8.1** is a separate control and does not establish AG-C2+ applicability for this Contract Check.

### 7.3 Bundle Signature and Trust Root
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

For production enforcement the ACM and its compiled enforcement artifact **SHALL** be cryptographically bound and signed (Ed25519 or an equivalent secure signature scheme). The signed statement **SHALL** identify the canonical digest(s) of the ACM and compiled artifact, schema and manifest versions, issuer, issued_at, not-before/expiry metadata, and relevant policy/package version references. The signature itself **SHALL** be detached from the signed content to avoid self-reference. Canonicalization and digest calculation **SHALL** be deterministic and documented sufficiently for independent verification. Runtime **SHALL** verify the signature, digest, validity window and signer authorization against a deployment-owned trust root before activation. Trust-root rotation and signer-key revocation **SHALL** be supported; revoked, expired, invalid or superseded artifacts **SHALL NOT** be newly activated. Key rotation **SHALL** preserve verifiable provenance for historical decisions without treating a revoked key as currently trusted. Unsigned bundles **SHALL** be accepted only in explicitly designated non-production development or validation environments. A local deployment **SHALL NOT** qualify for unsigned bundle acceptance solely because it is executed locally. Production environments **SHALL** require signed bundles regardless of deployment location.

### 7.4 Anti-Tamper Requirements
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The enforcement artifact **SHALL** resist substitution: duplicate-ID rejection; immutable runtime representation (copies, not references); prohibition of contract loading from untrusted paths; explicit expiry (validity window).

## 8. Runtime Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Runtime **SHALL** check ACM, Access Package and action-level policies via A16/A18 before and during execution. Violation → BLOCK/TERMINATE/SUSPEND/REQUIRE_REAUTHORIZATION.

### 8.1 Enforcement sequence
The canonical sequence **SHALL** be:

text
Agent Intent
   ↓
Action Type Identification
   ↓
Action-Level Policy (§5)
   ↓
Semantic Intent Alignment (where required under **AG6 §8.3**)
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

The enforcement sequence **SHALL** include execution-context binding and credential brokering wherever their respective applicability conditions are met. Credential brokering **SHALL** occur through the independent enforcement point after the applicable authorization checks and before the protected action uses downstream credentials. These conditional steps **SHALL NOT** be interpreted as optional where AG3 §4.7 or AG6 §12.15 applies. Semantic Intent Alignment **SHALL** be performed for destructive or materially irreversible actions regardless of Agent Class, as required by AG6 §8.3. For consequential tool calls, general semantic intent alignment **SHOULD** be performed for AG-C3+ as specified in AG6 §8.3. The enforcement sequence **SHALL** be consistent with **AG6 §8** (action-level enforcement) and the applicable runtime authorization requirements.

### 8.2 Enforcement independence
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Enforcement **SHALL** work without agent cooperation:

the agent cannot "skip" enforcement via instruction;

the agent cannot request a bypass of policy gates;

enforcement is independent of model/provider;

failure of the enforcement layer → DENY.

This complements **AG6 §12.2** (enforcement independence) and does not replace it.

## 9. Autonomy Declaration
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

`max_autonomy_level` in the ACM is an additional declared constraint and **SHALL NOT** replace the A2 autonomy calculation. The runtime **SHALL** calculate Configured Autonomy, Allowed Autonomy, Effective Autonomy and Autonomy Ceiling as defined by A2. The ACM constraint **SHALL** be incorporated into that calculation: where autonomy is ordinal, the most restrictive applicable level applies; where authority is represented by typed constraints (including policy predicates, tool scope, resource scope or data scope), the applicable constraints **SHALL** be intersected by type. The resulting Effective Authority **SHALL** remain a bounded authority object, not be reduced to a single L0–L5 scalar where doing so would lose scope information. A conflict, missing required value or failed evaluation **SHALL** fail closed.

## 10. Budget Enforcement
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

A18 execution limits and AG2 technical budgets remain normative. Exceedance **SHALL** be recorded as a security/control event. These limits **SHALL** constrain execution time, tool calls, tokens, concurrency and applicable compute resources; they **SHALL NOT** be interpreted as financial governance requirements. Enforcement **SHALL** account for cumulative and concurrent consumption within the applicable agent, task or tenant budget scope. Delegated and parallel work **SHALL** be attributed to the governing budget; starting or renewing a session, or splitting work, **SHALL NOT** reset a period-based cumulative budget. Exceedance **SHALL** block, restrict or terminate further protected execution or tool invocation as required by policy, with the configured limit, measured consumption, scope, timestamp and enforcement result retained as attributable evidence.

## 11. Capability Drift
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

A change in actual agent capabilities relative to the ACM **SHALL** be considered Silent Capability Drift (**A2 §27**) and **SHALL** be detected through AG7.

When Silent Capability Drift is detected under this section, the system SHALL generate AGENT_CAPABILITY_DRIFT for A21 event recording and AG7 §11 notification. A change in actual agent capabilities relative to the ACM SHALL NOT by itself generate this event unless the change is established as Silent Capability Drift under this section.

## 12. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | Class ≥ AG-C2 agent **SHALL** have an ACM. | AG-C2+ |
| 2 | Class ≥ AG-C2 agent **SHALL** have an Access Package. | AG-C2+ |
| 3 | ACM and Access Package **SHALL** be versioned. | AG-C2+ |
| 4 | ACM **SHALL** be bound to approval and, where applicable, the Semantic Contract. | AG-C2+ |
| 5 | Runtime **SHALL** check ACM, Access Package and action-level policies. | AG-C2+ |
| 6 | ACM **SHALL NOT** expand Autonomy Ceiling. | AG-C2+ |
| 7 | Wildcard for consequential actions PROHIBITED. | AG-C2+ |
| 8 | Action-level policy **SHALL** be enforceable. | AG-C2+ |
| 9 | Material ACM change **SHALL** require reassessment. | AG-C2+ |
| 10 | Where Policy Templates are provided or deployed, each template **SHALL** preserve normative constraints. | AG-C3+ (conditional on template use) |
| 11 | ACM **SHALL** be compilable into an enforcement artifact. | AG-C2+ |
| 12 | Contract Check **SHALL** be performed. | AG-C3+ |
| 13 | Production ACM **SHALL** be signed against a deployment-owned trust root. | AG-C2+ |
| 14 | Default enforcement mode **SHALL** be strict. | AG-C2+ |
| 15 | Formal policy verification **SHOULD** be used for AG-C4+ and **MUST** be required where the Extended Profile applies, to the extent specified by CAIC-AG-Extended §5. | AG-C4+ (**SHOULD**) / AG-C6 (partial Extended) / AG-C7 / CRITICAL / Regulated High-Assurance (**MUST**, per Extended Profile applicability) |
| 16 | Two-level policy separation **SHALL** be maintained. | AG-C2+ |
| 17 | Resource quotas **SHALL** be enforceable. | AG-C3+ |
| 18 | Routing and authorization **SHALL** be separate concerns. | AG-C2+ |
| 19 | Enforcement **SHALL** work without agent cooperation. | AG-C2+ |
## 13. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Agent without ACM | PROHIBITED | AG-C2+ |
| Agent without Access Package | PROHIBITED | AG-C2+ |
| ACM/Access Package without runtime enforcement | PROHIBITED | AG-C2+ |
| Wildcard privileges | PROHIBITED | AG-C2+ |
| ACM carried without review | PROHIBITED | AG-C2+ |
| Action-level policy not enforceable | PROHIBITED | AG-C2+ |
| A provided or deployed Policy Template weakening a normative constraint | PROHIBITED | AG-C3+ (conditional on template use) |
| JIT grant activated or used without approval required by AG3 §10, A12 or the applicable package policy | PROHIBITED | AG-C2+ |
| Declarative ACM without compiled artifact | PROHIBITED | AG-C2+ |
| Signed bundle without deployment trust root | PROHIBITED | AG-C2+ |
| Permissive default mode | PROHIBITED | AG-C2+ |
| Agent-specific policy weakening org-wide policy | PROHIBITED | AG-C2+ |
| Enforcement bypassable by agent instruction | PROHIBITED | AG-C2+ |
## 14. Requirement Level Summary (AG2)
| Section | Level | Applies To |
| --- | --- | --- |
| §2 ACM | **MUST** | AG-C2+ |
| §2.1 Compiled artifact | **MUST** | AG-C2+ |
| §2.2 Default strict mode | **MUST** | AG-C2+ |
| §3 Access Package | **MUST** | AG-C2+ |
| §4 Policy templates | **SHOULD** | AG-C3+ |
| §5 Action-level policy | **MUST** | AG-C2+ |
| §5.1 Two-level separation | **MUST** | AG-C2+ |
| §5.2 Default/permissive modes | **MUST** | AG-C2+ |
| §5.3 Permission composition | **MUST** | AG-C2+ |
| §5.4 Impact and reversibility classification | **MUST** | AG-C2+ |
| §6.1 Extended resource control | **MUST** | AG-C3+ |
| §6.2 Continuous right-sizing | **SHOULD** | AG-C3+ |
| §6.3 Long-running sessions | **MUST** | AG-C3+ |
| §6.5 Live policy updates | **MUST** | AG-C3+ |
| §6.6 Separation of routing and authorization | **MUST** | AG-C2+ |
| §7 ACM binding | **MUST** | AG-C2+ |
| §7.1 Formal policy verification | **SHOULD** (AG-C4+) / **MUST** (Extended) | AG-C4+ / AG-C6 (partial Extended) / AG-C7 / Risk Class CRITICAL / Regulated High-Assurance, as applicable under CAIC-AG-Extended §5 |
| §7.2 Contract Check | **MUST** | AG-C3+ |
| §7.3 Bundle signature and trust root | **MUST** | AG-C2+ |
| §7.4 Anti-tamper | **MUST** | AG-C2+ |
| §8 Runtime enforcement | **MUST** | AG-C2+ |
| §8.2 Enforcement independence | **MUST** | AG-C2+ |
| §9 Autonomy ceiling | **MUST** | AG-C2+ |
| §10 Budget enforcement | **MUST** | AG-C2+ |
| §11 Capability drift | **MUST** | AG-C2+ |
## 15. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The ACM is a capability declaration and constraint artifact; the Access Package is a scoped grant package; action-level and organization/agent policies are authorization constraints; compiled artifacts are enforcement inputs. None of these declarations or packages, by itself, grants authority beyond the complete applicable authorization decision. Runtime **SHALL** enforce the intersection of all applicable constraints and grants, including resource, action, data, execution-context and technical resource limits. A schema is not an enforcement boundary. Enforcement **SHALL** work without agent cooperation.

## 16. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG2 |
| Title | Capability & Autonomy Manifest |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A2, A18, A23 |
| Covers | ACM, Access Package, action-level policy, trusted impact/reversibility classification, technical resource controls, formal policy verification |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
