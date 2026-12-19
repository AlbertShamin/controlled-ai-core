# CAIC-A29 — Multi-Tenant Security

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines mandatory security requirements for multi-tenant AI environments.

CAIC-A29 establishes the security boundaries required to prevent unauthorized access, data disclosure, privilege propagation, policy interference, resource abuse, and execution crossing between tenants.

The objective is to ensure that shared infrastructure does not create shared security authority.

### 1.1 Normative Terms

The following terms are used in this protocol with the meanings established in the referenced sections. This section provides references for interpretation and navigation; it does not create independent definitions or supersede canonical definitions established by other CAIC protocols.

| Term | Canonical Reference |
| --- | --- |
| `tenant_id` | §5 |
| Tenant Security Context | §6 |
| Tenant Lifecycle | §39 |
| Level 5 Tenant Kill | CAIC-A6 §6.2 |
| Cross-Tenant Access | §18 |

## 2. Scope

This protocol applies to CAIC implementations supporting multiple logically or physically independent tenants.

It applies to:

- cloud deployments;
- SaaS platforms;
- enterprise platforms;
- private cloud;
- hybrid environments;
- on-premise deployments;
- shared AI infrastructure;
- shared model services;
- shared inference infrastructure;
- shared orchestration;
- shared storage;
- shared databases;
- shared vector stores;
- shared MCP infrastructure;
- shared observability infrastructure;
- multi-organization deployments.

CAIC-A29 applies whether tenant isolation is logical, cryptographic, network-based, namespace-based, physical, or a combination thereof.

## 3. Architectural Role

CAIC-A29 defines the tenant security boundary.

CAIC-A29 governs:

- tenant identification;
- tenant authorization;
- tenant isolation;
- tenant-scoped policies;
- tenant-scoped resources;
- tenant data boundaries;
- tenant execution boundaries;
- cross-tenant communication;
- shared infrastructure;
- administrative separation;
- tenant-specific auditability.

CAIC-A29 does not replace:

- CAIC-A24 — AI Workload Identity;
- CAIC-A28 — Policy-as-Code Framework;
- CAIC-A33 — Data Security & Privacy;
- CAIC-A40 — Execution Environment Isolation;
- CAIC-A41 — Network & External Communication Control.

Those protocols provide specialized controls within the tenant boundary.

Cross-reference. Where this protocol states a tenant-dimension constraint that is structurally identical to a principle owned by another CAIC protocol, this protocol references the canonical owner and states only the tenant-specific delta. This protocol SHALL NOT restate a principle whose canonical definition resides in another protocol.

## 4. Fundamental Principle

A tenant SHALL be treated as an independent security domain.

The existence of shared infrastructure SHALL NOT imply shared authorization.

The existence of shared services SHALL NOT imply shared data access.

The existence of a common control plane SHALL NOT grant one tenant authority over another tenant.

## 5. Tenant Identity

Every tenant SHALL possess a unique, stable tenant identifier.

The tenant identifier SHALL be:

- unique;
- attributable;
- authenticated where required;
- bound to authorization context;
- available to applicable policy evaluation;
- auditable.

Unknown, missing, ambiguous, or unverifiable tenant identity SHALL NOT receive tenant-scoped authorization. A tenant-scoped operation with such an identity SHALL be blocked; it SHALL NOT fall back to a global, default, or otherwise broader tenant context.

## 6. Tenant Security Context

Every controlled execution involving a tenant SHALL establish a tenant security context.

The context SHALL include `tenant_id` whenever the controlled execution is performed in a tenant context. The `tenant_id` SHALL be established by a trusted source and bound to the authorization context; it SHALL NOT be inferred solely from model output or an untrusted request field.

Where a Policy Set governs a tenant-scoped execution, the tenant security context SHALL identify the exact `policy_set_id` and `policy_set_version`, the evaluated Policy Object references (`policy_id` and `policy_version`), the applicable Policy Configuration Binding, and its `config_transaction_id`. Once policy evaluation has occurred, the context or its linked evidence SHALL also identify the Policy Decision Reference (`decision_id`).

The context SHOULD additionally include:

- organization_id, where applicable;
- user identity;
- workload identity;
- execution identity;
- project or workspace;
- risk classification;
- autonomy level;
- runtime environment;
- resource scope.

These identifiers SHALL reference the applicable policy configuration and decision; they SHALL NOT establish tenant authority or create a tenant-specific Policy Scope Level. Tenant identity remains an Applicability Context attribute under CAIC-A3 §24.2.

Incomplete, ambiguous, or unverifiable tenant context SHALL result in BLOCK of every operation whose authorization or safe execution depends on that context. Restricted processing MAY continue only for operations demonstrably independent of the unresolved tenant context and SHALL NOT access tenant-scoped data, resources, credentials, or execution authority.

## 7. Tenant Boundary

The tenant boundary SHALL define the maximum security scope within which tenant resources may be accessed.

A tenant boundary SHALL cover, where applicable:

- data;
- models;
- agents;
- tools;
- MCP resources;
- RAG collections;
- vector stores;
- execution environments;
- credentials;
- secrets;
- policies;
- audit records;
- telemetry;
- network destinations;
- external services.

## 8. Tenant Isolation

Tenant isolation SHALL prevent unauthorized cross-tenant:

- reads;
- writes;
- execution;
- queries;
- retrieval;
- tool invocation;
- policy modification;
- administrative operations;
- credential use;
- network communication;
- audit access.

Isolation SHALL remain effective during normal operation, degraded operation, recovery, and failover.

## 9. Logical Isolation

Where tenants share physical infrastructure, logical isolation SHALL be explicitly enforced.

Logical isolation MAY use:

- namespaces;
- tenant-scoped identities;
- database isolation;
- row-level security;
- object-level authorization;
- network segmentation;
- storage boundaries;
- cryptographic separation;
- policy enforcement.

A logical boundary SHALL be considered a security control only when it is technically enforceable and verifiable.

## 10. Physical Isolation

Implementations MAY provide physical isolation between tenants.

Physical isolation MAY include:

- dedicated hosts;
- dedicated clusters;
- dedicated GPUs;
- dedicated storage;
- dedicated networks;
- dedicated execution environments.

Physical isolation SHALL NOT eliminate the need for tenant-aware authorization where shared control services remain present.

## 11. Shared Infrastructure

Shared infrastructure MAY be used only where tenant security boundaries remain enforceable.

Shared resources MAY include:

- compute;
- storage;
- databases;
- model serving;
- inference gateways;
- policy engines;
- observability;
- orchestration;
- network infrastructure.

Shared infrastructure SHALL NOT become a mechanism for bypassing tenant authorization.

## 12. Shared Control Plane

A shared control plane SHALL maintain tenant separation.

Administrative authority at the platform level SHALL NOT automatically grant access to tenant data or tenant-controlled execution.

Platform administration and tenant administration SHALL remain distinct scopes.

## 13. Tenant Administrative Scope

Tenant administrators SHALL have authority only within their authorized tenant scope.

Tenant administration SHALL NOT automatically permit:

- access to another tenant;
- modification of another tenant's policies;
- access to another tenant's credentials;
- access to another tenant's audit records;
- execution within another tenant;
- modification of global security controls.

## 14. Global Authority

Global administrators MAY possess broader authority where explicitly authorized.

Such authority SHALL be:

- authenticated;
- attributable;
- scoped;
- auditable;
- policy-controlled;
- subject to applicable approval requirements.

Global authority SHALL NOT be silently inherited by ordinary tenant workloads.

## 15. Tenant Policy Boundary

Tenant policies SHALL remain applicable only within the tenant context for which they are authorized.

Tenant policies MAY strengthen inherited restrictions.

Tenant policies SHALL NOT weaken:
- applicable GLOBAL or JURISDICTION restrictions issued by an authorized Policy Authority;
- mandatory regulatory requirements;
- applicable emergency restrictions;
- mandatory CAIC controls;
- other higher-authority mandatory restrictions determined under CAIC-A3 §§24–25.

Tenant identity is an Applicability Context attribute under CAIC-A3 §24.2 and SHALL NOT create an additional canonical Policy Scope Level. Tenant policy applicability and precedence SHALL be determined under CAIC-A3 §§24–25. This protocol defines only the tenant-specific boundary and SHALL NOT establish a competing policy hierarchy.

## 16. Tenant Policy Inheritance

Policy inheritance SHALL be explicit.

Tenant, project, session, agent, workload, and user-preference attributes MAY qualify Applicability Context or policy-specific inheritance. They SHALL NOT establish additional canonical Policy Scope Levels or an independent universal policy-precedence hierarchy.

Any inherited Policy Object SHALL retain its original Policy Scope and Policy Authority. Its applicability to a tenant, project, session, agent or user SHALL be determined through the applicable Applicability Context under CAIC-A3 §24.2.

All inherited restrictions and conflicts SHALL be resolved under the canonical Policy Authority, Scope and Precedence rules in CAIC-A3 §§24–25. A lower-context policy or preference SHALL NOT override an applicable mandatory restriction issued by a higher-authority Policy Authority.


## 17. Tenant Authorization

Every tenant-scoped operation SHALL undergo authorization against the tenant security context.

Authorization SHALL consider, where applicable:

- principal identity;
- tenant identity;
- requested action;
- target resource;
- resource ownership;
- policy;
- risk;
- autonomy;
- execution contract;
- approval state.

## 18. Cross-Tenant Access

Cross-tenant access SHALL be denied by default.

Cross-tenant access MAY be permitted only where:

- explicitly supported by architecture;
- explicitly authorized by policy;
- identities of all participating tenants are known;
- data/resource scope is defined;
- authorization is attributable;
- applicable security controls remain active;
- the operation is auditable.

## 19. Cross-Tenant Data Access

Tenant data SHALL NOT be accessible to another tenant unless explicit authorization exists.

Queries SHALL NOT return data from another tenant merely because:

- the records exist in the same database;
- the same model is used;
- the same vector store is used;
- the same cache is used;
- the same API is used;
- the same infrastructure is used.

## 20. Cross-Tenant Retrieval

Canonical owner. Tenant-scope verification for RAG retrieval is defined canonically in CAIC-A19 §22 (Tenant Isolation). This protocol does not restate the RAG-specific technical mechanism.

Tenant-dimension constraint. CAIC-A29 confirms that the requirement in CAIC-A19 §22 is a mandatory instance of the general multi-tenant boundary defined in §4 of this protocol: no retrieval operation may cross the tenant boundary absent explicit authorization per §18.

Rule. CAIC-A19 §22 remains authoritative for the RAG-specific retrieval mechanism (query, document, embedding, context assembly, result return). This section is authoritative only for confirming its applicability to the tenant security boundary.

Silent cross-tenant retrieval is PROHIBITED per CAIC-A19 §22 and this protocol.

## 21. Vector Store Isolation

Canonical owner. Tenant-aware access control for shared vector infrastructure is defined in CAIC-A19 §§20–21 (Vector Store Security and Vector Database Access Boundary). This protocol does not independently define the technical isolation mechanism for vector stores.

Tenant-dimension constraint. Tenant identifiers SHALL be bound to collections, indexes, records, embeddings, retrieval requests, and retrieval results as required by CAIC-A19 §§20–21. Tenant filtering SHALL NOT rely solely on model-generated filters (per CAIC-A19 §21).

Rule. CAIC-A19 §§20–21 remain authoritative for the vector-store technical mechanism. This section adds only the general tenant-boundary consequence.

## 22. Tenant Cache Isolation

Canonical owner. Cache-level tenant isolation for knowledge/RAG caches is defined in CAIC-A19 §37 (Knowledge Cache Security). The tenant-dimension constraint is defined here.

Tenant-dimension constraint. Caches containing tenant-sensitive information SHALL be tenant-scoped. Cache keys SHALL prevent collisions between tenants. Sensitive tenant data SHALL NOT be returned from a cache solely because another tenant issued an equivalent request.

Escalation. Cross-tenant cache contamination SHALL be treated as a security event and escalated to CAIC-A21 / CAIC-A35.

Rule. CAIC-A19 §37 remains authoritative for the technical cache-isolation mechanism. This section adds only the general tenant-boundary consequence.

## 23. Model Context Isolation

Tenant-specific data SHALL remain bound to the authorized tenant context.

A model SHALL NOT receive tenant data from another tenant unless explicitly authorized.

Shared model instances SHALL NOT be treated as evidence of shared data authority.

## 24. Model Service Isolation

A shared model service SHALL preserve tenant authorization throughout the complete request lifecycle.

Tenant isolation SHALL remain effective across:

- request routing;
- preprocessing;
- inference;
- tool execution;
- postprocessing;
- logging;
- caching;
- error handling.

## 25. Agent Isolation

AI agents SHALL operate within an explicitly defined tenant context.

An agent SHALL NOT:

- inherit another tenant's authority;
- discover another tenant's resources;
- invoke another tenant's tools;
- access another tenant's credentials;
- modify another tenant's policies.

Agent identity SHALL remain bound to the tenant context through CAIC-A24 and CAIC-A27.

## 26. Multi-Agent Tenant Boundaries

Canonical principle. Tenant-scope non-amplification is the tenant-dimension instance of the general Non-Escalation principle defined in CAIC-A18 §19 (there applied to autonomy level). The principle "Child Authority ≤ Parent Delegated Authority" SHALL be read as encompassing tenant scope as one of its constrained dimensions.

Tenant-dimension constraint. Multi-agent orchestration SHALL preserve tenant boundaries across the complete agent graph. Parent agents SHALL NOT delegate authority across tenants unless explicitly authorized per §18. A child agent SHALL NOT obtain greater tenant scope than its parent. Delegation SHALL NOT amplify tenant authority.

Rule. The structural non-escalation principle is owned by CAIC-A18 §19. This section states only the tenant-dimension delta.

## 27. MCP Tenant Isolation

Canonical owner. MCP-specific subject/tenant binding is defined in CAIC-A17 §15 (Subject and Tenant Binding). This protocol does not independently define the MCP-technical tenant-binding mechanism.

Tenant-dimension constraint. MCP resources SHALL be tenant-aware where they operate in a multi-tenant environment. Tool authorization SHALL verify, at minimum:

- tenant;
- workload identity;
- tool identity;
- resource scope;
- action;
- policy;
- execution context.

A shared MCP gateway SHALL NOT imply shared tenant authority.

Rule. CAIC-A17 §15 remains authoritative for the MCP-technical binding (Subject → Session → MCP Server → Capability → Method → Data Scope). This section is authoritative only for confirming the tenant-boundary applicability of that binding.

## 28. Tenant Network Isolation

Tenant network communication SHALL be controlled according to CAIC-A41.

Where required, network controls SHALL distinguish:

- tenant source;
- destination;
- protocol;
- port;
- workload;
- execution context.

One tenant SHALL NOT use network access granted to another tenant.

## 29. Tenant Resource Authorization

Resources SHALL have an identifiable security scope.

Resources MAY be:

- tenant-scoped;
- organization-scoped;
- global;
- shared;
- public.

Shared resources SHALL have explicitly defined access policies.

Undefined resource scope SHALL NOT be treated as tenant authorization.

## 30. Tenant Resource Quotas

Shared infrastructure SHALL support and enforce effective tenant-scoped resource limits whenever shared-resource exhaustion by one tenant could materially compromise resources or service availability required by another tenant.

Controls MAY include:

- CPU;
- memory;
- GPU;
- storage;
- inference requests;
- token consumption;
- tool calls;
- network bandwidth;
- concurrent executions.

Resource limits SHALL NOT be implemented in a way that permits one tenant to exhaust resources required by another tenant. Where such exhaustion is a credible risk, enforceable tenant-scoped controls SHALL be in place before the shared resource is exposed to tenant workloads.

## 31. Resource Exhaustion

A tenant SHALL NOT be able to intentionally or unintentionally exhaust shared resources in a manner that materially compromises other tenants.

Resource exhaustion controls SHALL integrate with:

- CAIC-A18 — Agent Execution Control;
- CAIC-A21 — Runtime Behavior Monitoring;
- CAIC-A26 — Resilience;
- CAIC-A40 — Execution Environment Isolation.

## 32. Noisy Neighbor Protection

Implementations using shared infrastructure SHALL provide effective controls against tenant-induced resource starvation wherever one tenant could materially impair another tenant's access to shared resources. Controls MAY include:

- quotas;
- rate limits;
- concurrency limits;
- workload prioritization;
- resource reservations;
- isolation pools;
- circuit breakers.

At least one or more technically enforceable mechanisms appropriate to the resource and threat model SHALL be implemented; the listed mechanisms are alternatives and need not all be deployed simultaneously. Availability controls SHALL NOT weaken security isolation.

## 33. Tenant Credential Isolation

Canonical principle. This section applies the general Least Privilege principle (CAIC-A30 §15) to the tenant dimension specifically.

Tenant-dimension constraint. Tenant credentials SHALL remain tenant-scoped. A tenant workload SHALL NOT be able to obtain:

- another tenant's API keys;
- another tenant's tokens;
- another tenant's secrets;
- platform-wide credentials;
- administrator credentials;

unless explicitly authorized by a higher-level control process.

Scope boundary. Credential-lifecycle mechanisms (storage, rotation, revocation, compromise response) remain governed by CAIC-A30. This section adds only the tenant-scoping constraint.

Cross-reference. CAIC-A30 §34 (Compromised Credentials workflow) applies to tenant credential compromise.

## 34. Tenant Key Separation

Where cryptographic separation is required, tenant cryptographic domains SHOULD be separated.

Separation MAY be achieved through:

- distinct keys;
- key namespaces;
- key hierarchies;
- tenant-specific encryption contexts;
- dedicated key stores.

Compromise of one tenant's cryptographic material SHALL NOT automatically compromise another tenant's protected data.

Key-management mechanics remain governed by CAIC-A30.

## 35. Audit Isolation

Tenant audit records SHALL be tenant-scoped.

A tenant SHALL be able to access only the audit records authorized for that tenant.

Platform-level audit access SHALL remain separately governed.

Audit integrity SHALL follow CAIC-A10 and CAIC-A25.

## 36. Observability Isolation

Tenant telemetry SHALL remain appropriately isolated.

Tenant users SHALL NOT automatically obtain:

- another tenant's traces;
- another tenant's execution metadata;
- another tenant's prompts;
- another tenant's tool activity;
- another tenant's sensitive operational information.

CAIC-A20 observability controls SHALL preserve tenant boundaries.

## 37. Error and Exception Isolation

Error responses SHALL NOT disclose another tenant's information.

Errors SHALL NOT reveal:

- another tenant's identifiers;
- resource names;
- credentials;
- internal data;
- private prompts;
- private model context;
- tenant-specific configuration.

Error handling SHALL be evaluated as part of tenant isolation.

## 38. Tenant Discovery Protection

A tenant SHALL NOT be able to enumerate unauthorized tenants.

Unauthorized discovery includes:

- tenant identifiers;
- tenant resources;
- tenant projects;
- tenant users;
- tenant endpoints;
- tenant models;
- tenant agents.

Tenant existence itself MAY be sensitive and SHALL be protected where required.

## 39. Tenant Lifecycle

### 39.1. Lifecycle States and Scope

Tenant Lifecycle SHALL include the following states:

`PROVISIONED → ACTIVE → RESTRICTED → SUSPENDED → TERMINATED → RETIRED`

The order shown does not imply that only sequential transitions are permitted; the permitted transitions are defined exclusively in §39.3.

Tenant Lifecycle is an independent tenant-governance lifecycle. Its states SHALL NOT be mapped one-to-one onto, substituted for, or inferred from the AI-BOM Deployment State model in CAIC-A8 §15, which describes deployment state rather than tenant lifecycle or authorization. A tenant MAY be ACTIVE while an individual component is not deployed, and deployment of a component SHALL NOT by itself activate, suspend, or terminate a tenant.

Where an implementation needs to correlate Tenant Lifecycle with AI-BOM Deployment State, it MAY record both as separate dimensions without collapsing either state model.

The `SUSPENDED` state in this section refers exclusively to Tenant Lifecycle. It SHALL NOT be confused with a workload identity state, MCP Tool Identity state, deployment state, or technical recovery state defined by another CAIC protocol, including CAIC-A22.

### 39.2. Lifecycle Authority and Functions

Tenant Lifecycle governance SHALL distinguish the following functions:

- **Initiator:** MAY initiate a Tenant Lifecycle assessment or propose a transition. Initiation SHALL NOT by itself confer authority to determine the assessment outcome or authorize a transition.
- **Governance Authority:** SHALL make and authorize the substantive Tenant Lifecycle transition decision.
- **Executor:** SHALL execute an authorized Tenant Lifecycle state change. Execution SHALL NOT itself constitute authorization.
- **Assessment Completion Authority:** SHALL determine and record whether a required assessment is complete or incomplete. This function SHALL NOT determine whether grounds for a transition exist or authorize the transition.

The organization SHALL explicitly designate the authority responsible for each applicable function. Authority SHALL NOT be inferred solely from the roles of Tenant Administrator, Global Administrator, AISO, CAIC-A6 emergency authority, or CAIC-A35 incident coordinator.

One person MAY perform more than one of these functions where each function is explicitly assigned and each decision or action remains separately attributable. The assignment of functions SHALL be proportionate to the applicable Risk Class and organizational model.

### 39.3. Permitted Tenant Lifecycle Transitions

Only the following Tenant Lifecycle transitions are permitted:

| From | To | Transition path | basis | Conditions |
|---|---|---|---|---|
| PROVISIONED | ACTIVE | Ordinary | — | Required onboarding, authorization, and applicable readiness requirements SHALL be satisfied. |
| PROVISIONED | TERMINATED | Ordinary termination | PLANNED | MAY occur under ordinary termination authorization and the requirements of §§39.5, 41, and 42. |
| PROVISIONED | TERMINATED | Governance termination | FORCED | MAY occur where the assessment establishes grounds warranting termination. One separately attributable Governance Authority decision SHALL determine and authorize the forced termination; transition to SUSPENDED is not required or permitted from PROVISIONED. |
| ACTIVE | RESTRICTED | Governance | — | MAY occur under separately authorized Tenant Lifecycle governance when restrictions are required. |
| ACTIVE | SUSPENDED | Governance | — | MAY occur where grounds for suspension are established under §39.4 and, where applicable, §39.6, and the transition is separately authorized by the Governance Authority. |
| ACTIVE | TERMINATED | Ordinary termination | PLANNED | MAY occur under ordinary termination authorization and the requirements of §§39.5, 41, and 42. |
| RESTRICTED | ACTIVE | Governance | — | MAY occur only after the restrictions have been reassessed and removal is separately authorized. |
| RESTRICTED | SUSPENDED | Governance | — | MAY occur where grounds for suspension are established under §39.4 and, where applicable, §39.6, and the transition is separately authorized by the Governance Authority. |
| RESTRICTED | TERMINATED | Ordinary termination | PLANNED | MAY occur under ordinary termination authorization and the requirements of §§39.5, 41, and 42. |
| SUSPENDED | ACTIVE | Governance / recovery | — | MAY occur only after the applicable recovery and governance requirements have been satisfied and the transition is separately authorized. Removal of Level 5 Tenant Kill SHALL NOT itself authorize this transition. |
| SUSPENDED | RESTRICTED | Governance / partial recovery | — | MAY occur after partial recovery where residual restrictions are defined, recorded, and separately authorized. This transition SHALL NOT itself remove an active Level 5 execution block. |
| SUSPENDED | TERMINATED | Governance termination | PLANNED or FORCED | MAY occur under §39.5. A separate termination decision and authorization SHALL be recorded. |
| TERMINATED | RETIRED | Administrative finalization | — | MAY occur only after the requirements of §39.10 have been satisfied and the transition has been separately authorized. |

Any transition not listed in this table is PROHIBITED. No Tenant Lifecycle transition SHALL occur automatically as a consequence of a technical control, recovery action, elapsed time, or a transition in another protocol.

### 39.4. Tenant Suspension

Suspension MAY be considered where one or more of the following grounds exist:

- security incident;
- policy violation;
- compromised identity;
- billing or administrative state where applicable;
- compliance failure;
- resource abuse;
- regulatory requirement;
- emergency action.

The existence of a listed ground SHALL NOT by itself change Tenant Lifecycle state. The Governance Authority SHALL determine whether the available grounds justify suspension and SHALL separately authorize any transition to SUSPENDED.

Where grounds are established for a tenant in ACTIVE or RESTRICTED, the Governance Authority MAY authorize the applicable transition to SUSPENDED. Where grounds are not established, the current Tenant Lifecycle state SHALL be preserved. A tenant in RESTRICTED SHALL NOT be automatically promoted to ACTIVE.

**PROVISIONED exception.** A tenant in PROVISIONED SHALL NOT transition to SUSPENDED. Where an assessment establishes grounds that warrant termination, the tenant MAY transition directly from PROVISIONED to TERMINATED through the FORCED termination path in §§39.3 and 39.5. Where grounds for termination are not established, PROVISIONED SHALL remain unchanged.

SUSPENDED is a Tenant Lifecycle governance status. It SHALL NOT, by itself, create additional technical effects on credentials, data access, network access, incident handling, or commercial status beyond effects expressly defined by the applicable CAIC protocols or separately authorized controls. Implementations SHALL NOT infer such additional effects solely from the Tenant Lifecycle state.

### 39.5. Planned and Forced Termination

Every transition into TERMINATED SHALL record a `basis` attribute with one of the following values:

- `PLANNED`;
- `FORCED`.

The `basis` attribute applies only to transitions into TERMINATED.

**PLANNED termination.** A planned transition to TERMINATED MAY be authorized from PROVISIONED, ACTIVE, RESTRICTED, or SUSPENDED under the applicable ordinary governance process. Planned termination SHALL satisfy the applicable requirements of §§41 and 42.

**FORCED termination from ACTIVE or RESTRICTED.** A forced transition from ACTIVE or RESTRICTED SHALL require two separately attributable Governance Authority decisions:

1. a decision authorizing the transition to SUSPENDED;
2. a subsequent decision authorizing the transition to TERMINATED.

The first decision SHALL NOT automatically authorize termination.

**FORCED termination from PROVISIONED.** A forced transition from PROVISIONED MAY proceed directly to TERMINATED. It SHALL require one separately attributable Governance Authority decision that determines and authorizes the forced termination. A transition to SUSPENDED SHALL NOT be required or permitted.

**FORCED termination from SUSPENDED.** The prior separately authorized transition to SUSPENDED satisfies the suspension stage. A separate Governance Authority decision SHALL nevertheless be required to authorize termination.

The findings of the original suspension assessment MAY be used as the evidentiary basis for forced termination only where the Governance Authority verifies, as part of the termination decision, that those findings remain current and sufficient. The decision SHALL consider materially changed circumstances and any additional relevant grounds. The determination that the findings remain sufficient and the authorization of termination SHALL constitute one Governance Authority decision.

Where the original assessment was recorded as `ASSESSMENT_INCOMPLETE`, additional assessment SHALL be completed before termination authorization.

Termination SHALL NOT cancel, waive, fulfill, or close outstanding governance obligations. The applicable requirements of §41 SHALL remain in force.

### 39.6. Assessment Following CAIC-A6 Level 5 Tenant Kill

CAIC-A6 Level 5 Tenant Kill and Tenant Lifecycle are independent but coordinated control mechanisms.

Level 5 Tenant Kill terminates tenant-associated AI execution and blocks new execution independently of Tenant Lifecycle state. Activation of Level 5 Tenant Kill SHALL NOT itself constitute a Tenant Lifecycle transition to SUSPENDED.

Every Level 5 Tenant Kill SHALL initiate a mandatory, separately attributable assessment. The subject of the assessment SHALL depend on the tenant's current Tenant Lifecycle state:

- Where the current state is ACTIVE or RESTRICTED, the assessment SHALL determine whether grounds for a transition to SUSPENDED exist under §39.4.
- Where the current state is PROVISIONED, the assessment SHALL determine whether grounds warranting FORCED termination directly to TERMINATED exist under §§39.3 and 39.5. A PROVISIONED tenant SHALL NOT transition to SUSPENDED.
- Where the current state is SUSPENDED, the assessment SHALL determine whether the grounds supporting the existing SUSPENDED state remain current and sufficient, and SHALL separately determine whether additional or distinct grounds warranting FORCED termination exist under §39.5. The assessment record SHALL identify these two determinations separately.
- Where the current state is TERMINATED or RETIRED, the assessment SHALL still be performed and its outcome recorded. Independently of the assessment outcome, the record SHALL separately note that a transition to SUSPENDED is unavailable because the current state is terminal. This note SHALL NOT be treated as an assessment outcome, as `GROUNDS_NOT_ESTABLISHED`, or as an evaluation of whether grounds exist.

The assessment SHALL produce one of the following outcomes:

- `GROUNDS_ESTABLISHED`;
- `GROUNDS_NOT_ESTABLISHED`;
- `ASSESSMENT_INCOMPLETE`.

The applicable assessment subject and supporting determinations SHALL be recorded separately from this outcome. The three outcomes SHALL NOT be expanded or treated as a substitute for the state-specific determinations above.

`GROUNDS_ESTABLISHED` SHALL NOT itself authorize a Tenant Lifecycle transition. Any transition SHALL require a separate decision and authorization by the Governance Authority under this section.

`GROUNDS_NOT_ESTABLISHED` SHALL NOT itself authorize or imply a transition to ACTIVE. The existing Tenant Lifecycle state SHALL be preserved unless a separate transition is authorized under §39.3.

`ASSESSMENT_INCOMPLETE` SHALL be handled under §39.7, subject to the specific termination provisions in §39.9.

The absence, delay, or failure of a Tenant Lifecycle decision SHALL NOT release, weaken, or bypass the Level 5 execution block.

### 39.7. Incomplete Assessment and Escalation

Where an assessment is incomplete:

- the current Tenant Lifecycle state SHALL be preserved;
- Level 5 Tenant Kill SHALL remain active;
- the incomplete assessment SHALL NOT be treated as `GROUNDS_NOT_ESTABLISHED`;
- the incomplete assessment SHALL NOT itself authorize a transition to SUSPENDED or TERMINATED;
- the Level 5 execution block SHALL NOT be removed on the basis of an incomplete assessment.

The organizational model SHALL define in advance:

- the deadline for completing the assessment;
- the responsible authority for completion;
- the escalation path and applicable higher or terminal authority, where available;
- objective criteria for determining that the predefined escalation process has been exhausted;
- the interval for mandatory periodic reassessment where no higher or terminal authority is available.

An incomplete assessment SHALL be escalated in accordance with the predefined escalation path. The current Governance Authority MAY record that objectively predefined exhaustion criteria have been met, but SHALL NOT create, modify, or determine those criteria ad hoc for the purpose of closing the assessment.

Where no higher or terminal authority is available, the incomplete assessment SHALL remain open subject to mandatory periodic reassessment at the interval predefined by the organizational model.

Each reassessment and its outcome SHALL be recorded under CAIC-A10 §6, including the applicable `previous_status`, `resulting_status`, and `event_result` fields.

Expiry of an assessment deadline or exhaustion of an escalation path SHALL NOT automatically:

- establish or negate grounds for suspension;
- change the Tenant Lifecycle state;
- authorize termination;
- authorize removal of Level 5 Tenant Kill;
- release, weaken, or bypass the Level 5 execution block.

### 39.8. Coordination with Level 5 Removal and Recovery

Recovery authorization and removal of the Level 5 execution block SHALL NOT occur in a manner that permits resumption of tenant-associated AI execution before completion of the mandatory assessment under §39.6.

The applicable recovery governance process SHALL ensure at least one of the following:

1. recovery authorization is not issued until the mandatory assessment is complete; or
2. the Level 5 execution block remains active until the mandatory assessment is complete, even if recovery authorization has already been issued.

Removal of Level 5 Tenant Kill, recovery authorization, technical recovery, and a Tenant Lifecycle transition SHALL remain separate acts. None SHALL automatically imply or authorize another.

Technical recovery SHALL follow CAIC-A22. Applicable incident coordination and recovery-readiness functions SHALL follow CAIC-A35. A recovery-readiness determination under CAIC-A35 SHALL NOT by itself constitute authorization for a Tenant Lifecycle transition.

A transition from SUSPENDED to RESTRICTED MAY be authorized after partial recovery where residual restrictions are defined and recorded. Such a transition SHALL NOT itself remove an active Level 5 execution block.

A Tenant Lifecycle state of ACTIVE SHALL NOT override an active Level 5 execution block. Removal of Level 5 Tenant Kill SHALL NOT automatically transition a tenant from SUSPENDED or RESTRICTED to ACTIVE.

### 39.9. Termination Before Assessment Completion

Where a tenant undergoes PLANNED termination before a mandatory assessment under §39.6 has been completed, the termination record SHALL include a separate `assessment_status` attribute with the value:

`TERMINATED_BEFORE_ASSESSMENT_COMPLETION`

This attribute SHALL record that termination made the assessment no longer necessary for a Tenant Lifecycle transition in the tenant's lifecycle. It SHALL NOT indicate that the assessment was completed, that grounds were established, or that grounds were not established.

Upon transition to TERMINATED, mandatory periodic reassessment under §39.7 SHALL cease because no further Tenant Lifecycle transition requiring that assessment remains available. This cessation SHALL NOT constitute assessment completion or establish any assessment outcome.

**Termination-based removal of Level 5 Tenant Kill.**

Notwithstanding §39.7, following a transition to TERMINATED under §39.5, or where the tenant was already in TERMINATED when Level 5 Tenant Kill was activated, removal of the Level 5 execution block MAY occur independently of recovery authorization, but only where all of the following conditions are satisfied:

1. The tenant is in TERMINATED in accordance with §39.5.
2. The termination process under §41 has confirmed and documented that all applicable tenant, user, workload, agent, and tool execution authority has been revoked and that resumption of tenant-associated AI execution is no longer possible. Where the tenant was already in TERMINATED when Level 5 Tenant Kill was activated, the prior revocation SHALL be re-confirmed as current and effective.
3. Removal of Level 5 Tenant Kill is documented as a consequence of the confirmed termination and revocation conditions, and SHALL NOT be recorded or treated as a result of assessment completion or recovery authorization.

For the purposes of this section, a completed termination process under §41 means that the revocation and handoff actions required for the transition to TERMINATED have been confirmed and documented. It does not require completion of ongoing retention, Preservation Hold, or evidence obligations, which SHALL continue under their applicable requirements.

Termination-based removal SHALL NOT:

- indicate that the mandatory assessment has been completed;
- indicate or imply `GROUNDS_NOT_ESTABLISHED`;
- be treated as removal pursuant to recovery authorization;
- authorize or permit resumption of tenant-associated AI execution.

Termination SHALL NOT be used as a substitute for completing the mandatory assessment for the purpose of removing the Level 5 execution block.

The evidence and records already produced by the incomplete assessment SHALL be preserved under the applicable evidence, incident, and retention requirements.

The `assessment_status` attribute SHALL be recorded as follows:

- Where a mandatory assessment was incomplete at the time of PLANNED termination, its value SHALL be `TERMINATED_BEFORE_ASSESSMENT_COMPLETION`.
- Where the mandatory assessment was completed before termination, its recorded assessment outcome SHALL be used.
- Where no mandatory assessment was required, the `assessment_status` attribute SHALL be absent.

The `assessment_status` attribute SHALL remain distinct from the `basis` attribute defined in §39.5.

### 39.10. Retirement

RETIRED is the administrative finalization state following TERMINATED. A transition from TERMINATED to RETIRED SHALL require separate authorization and an auditable record confirming that:

1. applicable tenant, workload, user, agent, tool, credential, network, and execution authorities have been revoked or otherwise brought to their authorized final state;
2. outstanding governance obligations have been identified and their continued handling and accountable authority documented;
3. responsibility for continuing obligations has either been transferred to a named successor with documented acceptance, or the organization has explicitly retained responsibility and identified the responsible role;
4. applicable data retention, export, deletion, and recovery matters have been addressed under §§41–42 and CAIC-A33;
5. required evidence, audit records, and any applicable Preservation Hold have been preserved, with responsibility for their continued handling identified;
6. the requirements for retirement have been reviewed and the transition separately authorized by the Governance Authority.

The absence of a successor SHALL NOT prevent transition to RETIRED where the organization explicitly retains responsibility and identifies the responsible role.

Retirement SHALL NOT cancel, waive, fulfill, or close outstanding governance obligations. Such obligations SHALL continue to be handled by the identified successor or retained organizational authority after the tenant reaches RETIRED.

The `basis` and `assessment_status` attributes are NOT APPLICABLE to a transition to RETIRED.

### 39.11. Terminal States and Re-Onboarding

TERMINATED and RETIRED are terminal Tenant Lifecycle states. Neither state SHALL transition back to PROVISIONED, ACTIVE, RESTRICTED, or SUSPENDED.

The only permitted outgoing transition from TERMINATED is to RETIRED. RETIRED SHALL have no outgoing Tenant Lifecycle transitions.

Re-onboarding or reconnection of a former tenant SHALL be treated as creation and onboarding of a new tenant, not as a transition of the former tenant's lifecycle.

A new tenant SHALL receive a new unique `tenant_id`. A `tenant_id` previously assigned to a TERMINATED or RETIRED tenant SHALL NOT be reused. A commercial or external customer identifier MAY be retained only through a separately auditable alias mapping; it SHALL NOT replace the new tenant identity or merge the histories of the former and new tenants.

The new tenant SHALL undergo applicable onboarding, assessment, and authorization processes afresh. Policies, approvals, credentials, network boundaries, autonomy levels, Risk Class, and drift baselines of the former tenant SHALL NOT be inherited automatically. They MAY be established again only through the applicable new assessment and authorization processes.

### 39.12. Tenant Lifecycle Records and Auditability

Every Tenant Lifecycle transition, assessment, assessment outcome, escalation, periodic reassessment, recovery-related lifecycle decision, termination, and retirement SHALL be attributable and auditable.

The applicable records SHALL identify, as relevant:

- the tenant and its `tenant_id`;
- the previous and resulting Tenant Lifecycle states;
- the transition type and, where applicable, `basis` and `assessment_status`;
- the grounds and supporting evidence considered;
- the assessment outcome and whether the assessment was complete;
- the Initiator, Governance Authority, Executor, and Assessment Completion Authority involved;
- the decision, authorization, and execution timestamps;
- applicable deadlines, escalation actions, and reassessment outcomes;
- references to Level 5 Tenant Kill activation and removal;
- recovery authorization, technical recovery, and recovery-readiness references;
- outstanding obligations and the authority responsible for their continued handling.

Records SHALL be maintained under the applicable CAIC-A10 requirements. Periodic reassessments under §39.7 SHALL use the applicable existing CAIC-A10 §6 record fields and SHALL NOT require a new audit field solely for this purpose.

Records SHALL preserve the distinction between Level 5 Tenant Kill activation and removal, assessment completion and outcome, Tenant Lifecycle authorization and execution, recovery authorization and technical recovery, and termination and retirement.

## 40. Tenant Suspension

A suspended tenant SHALL NOT retain unrestricted execution authority.

Suspension MAY be triggered by:

- security incident;
- policy violation;
- compromised identity;
- billing or administrative state where applicable;
- compliance failure;
- resource abuse;
- regulatory requirement;
- emergency action.

Suspension SHALL preserve required evidence.

## 41. Tenant Termination

Tenant termination SHALL revoke applicable:

- workload authority;
- user authority;
- agent authority;
- tool access;
- credentials;
- network access;
- execution permissions.

Data retention, deletion, export, and recovery SHALL follow applicable policy and CAIC-A33 requirements.

Before tenant termination is finalized, outstanding Deferred Approval obligations and other governance obligations associated with the tenant SHALL be identified and their authoritative CAIC-A3 record references, current status, deadlines, accountable authority, required follow-up, and linked evidence references SHALL be preserved in the termination handoff, subject to applicable access controls.

Tenant termination and the revocation of tenant, agent, workload, user, or tool authority SHALL NOT, by themselves, cancel, waive, fulfill, or close an outstanding obligation. The authoritative obligation records and linked evidence SHALL remain subject to CAIC-A3 and the applicable retention, preservation, and data-protection requirements of CAIC-A10, CAIC-A25, and CAIC-A33. Termination SHALL NOT itself authorize deletion or destruction of those records or release of an applicable Preservation Hold.

Responsibility for continued handling SHALL be assigned to an appropriate successor or retained governance authority and the transfer SHALL be documented. Until a successor authority has been formally appointed or has accepted the transfer, the organization retaining governance responsibility SHALL remain accountable for continuity. Tenant termination SHALL NOT require the tenant's operational infrastructure or execution access to remain active solely to preserve records or outstanding obligations.

## 42. Tenant Data Portability

Where portability is required, tenant data export SHALL be:

- tenant-scoped;
- authorized;
- attributable;
- integrity-protected;
- auditable.

Export SHALL NOT include unauthorized data belonging to another tenant.

## 43. Backup Isolation

Backups containing tenant data SHALL preserve tenant security boundaries.

Recovery systems SHALL prevent a restored tenant dataset from becoming accessible to another tenant.

Backup and recovery controls SHALL integrate with CAIC-A22 and CAIC-A36.

## 44. Failover Isolation

Canonical owner. Tenant-aware failover SHALL follow the Failover Policy defined in CAIC-A26 §23–29, with the additional constraint that the failover target SHALL provide equivalent or stronger tenant isolation than the failed primary.

Tenant-dimension constraint. Failover SHALL preserve tenant boundaries. Failover SHALL NOT silently merge:

- tenant storage;
- tenant identities;
- tenant policies;
- tenant network scopes;
- tenant execution contexts.

A failover target SHALL provide equivalent or stronger tenant isolation.

Scope boundary. This section does not independently define failover triggering, authorization, or health-aware routing. Those remain governed by CAIC-A26.

Rule. CAIC-A26 §23–29 remains authoritative for failover mechanics; this section is authoritative only for the tenant-isolation constraint applied to failover targets.

## 45. Recovery Isolation

Recovery SHALL restore tenant state only into an authorized tenant context.

Recovered resources SHALL undergo authorization and integrity validation before becoming operational.

Recovery SHALL NOT automatically restore unrestricted tenant authority.

## 46. Administrative Separation

Administrative functions SHOULD support separation between:

- platform administration;
- tenant administration;
- security administration;
- audit administration;
- operational administration.

Administrative actions affecting multiple tenants SHALL be attributable and auditable.

## 47. Tenant Sovereignty Boundary

Canonical owner. Tenant-specific sovereignty requirements SHALL comply with the canonical sovereignty domains defined in CAIC-A33 §34.1, applied per tenant where tenants have distinct sovereignty profiles.

Tenant-dimension constraint. Where tenant-specific sovereignty requirements apply, tenant boundaries SHALL include the applicable domains from CAIC-A33 §34.1, including but not limited to:

- data location;
- processing location;
- network egress;
- cryptographic control;
- administrative authority;
- external provider access;
- backup location;
- audit access.

A shared infrastructure model SHALL NOT override tenant-specific sovereignty requirements.

Rule. CAIC-A33 §34.1 remains the canonical definition of sovereignty domains. This section states only the tenant-dimension application.

## 48. Tenant Security Monitoring

Tenant isolation SHALL be continuously monitored where required.

Monitoring SHOULD detect:

- cross-tenant access attempts;
- tenant context mismatch;
- unauthorized resource access;
- tenant policy changes;
- abnormal tenant resource consumption;
- cross-tenant network traffic;
- cache contamination;
- retrieval boundary violations;
- identity mismatch;
- privilege escalation.

Confirmed isolation violations SHALL trigger the applicable CAIC-A21 / CAIC-A35 response mechanisms.

## 49. Tenant Boundary Violation

A confirmed unauthorized cross-tenant access SHALL be treated as a security event.

Depending on severity, the implementation SHALL select and apply the measures necessary to stop unauthorized activity, limit impact, and initiate incident handling. Available measures MAY include:

- DETECT
- BLOCK
- RESTRICT
- ESCALATE
- SUSPEND
- CONTAIN

These measures are not a mandatory linear sequence and SHALL NOT be interpreted as interchangeable states or policy decisions. BLOCK denies the affected operation; RESTRICT limits capabilities; ESCALATE requests review and does not authorize execution; SUSPEND changes the applicable execution or tenant state; CONTAIN limits incident impact. The applicable policy decision and runtime outcome/state semantics SHALL follow CAIC-A16 §26.1. Isolation requirements SHALL use the applicable isolation outcome and SHALL NOT be replaced by SUSPEND. Critical tenant boundary violations MAY trigger CAIC-A6 emergency controls.

## 50. Fail-Secure Tenant Isolation

If the implementation cannot reliably determine tenant identity or tenant authorization, every tenant-scoped operation SHALL be BLOCKED. The implementation SHALL NOT proceed by substituting a global, default, inherited, or broader tenant context. Restricted processing MAY continue only for operations demonstrably independent of the unresolved tenant identity or authorization and SHALL NOT access tenant-scoped data, resources, credentials, or execution authority.

Examples include:

- missing tenant identity;
- ambiguous tenant mapping;
- failed authorization;
- corrupted tenant metadata;
- unavailable mandatory tenant policy;
- integrity failure;
- unresolved cross-tenant scope.

Fail-open tenant authorization is PROHIBITED.

## 51. Tenant Context Integrity

Tenant context SHALL remain consistent throughout controlled execution.

A change in tenant context during execution SHALL trigger revalidation against the new, explicitly established tenant context. Until revalidation succeeds, the affected operation SHALL be BLOCKED; the prior authorization SHALL NOT be reused for the new tenant context.

An execution SHALL NOT silently transition from one tenant to another.

Tenant context changes SHALL be detectable and auditable.

## 52. Tenant Context Binding

Tenant identity SHALL be included in the immutable Execution Context and SHALL be bound to the same Execution Object through its `execution_id` and exact `execution_context_ref`, as defined by CAIC-A23 §§5–6. The tenant identity SHALL be bound, as applicable, to:

- workload identity;
- execution identity;
- execution contract;
- intent;
- runtime binding;
- policy decision;
- tool invocation;
- RAG retrieval;
- network action;
- audit evidence.

This binding SHALL be preserved in policy evaluation, Runtime Authorization, tool invocation, retrieval, network action, and audit evidence. Where policy-governed authorization applies, the binding and its evidence SHALL identify the exact Policy Set ID and version, all evaluated Policy Object identifiers and versions, the applicable Policy Configuration Binding and configuration transaction, and the Policy Decision Reference. The Policy Decision Reference SHALL remain distinct from the Runtime Authorization Decision reference. A decision or authorization SHALL NOT be transferred, replayed, or reused across different `execution_id` values, `execution_context_ref` values, or tenant contexts.

## 53. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every controlled tenant operation SHALL have a valid tenant security context. |
| 2 | Unknown tenant identity SHALL NOT receive unrestricted authority. |
| 3 | Tenant identity SHALL NOT be treated as authorization by itself. |
| 4 | Cross-tenant access SHALL be denied by default. |
| 5 | Shared infrastructure SHALL NOT imply shared authority. |
| 6 | Tenant policies SHALL NOT weaken higher-priority mandatory controls. |
| 7 | Tenant data SHALL remain tenant-scoped unless explicitly authorized otherwise. |
| 8 | Tenant isolation SHALL remain effective across runtime, recovery, failover, and degraded operation. |
| 9 | Tenant context SHALL remain bound to execution. |
| 10 | Tenant authority SHALL NOT be amplified through delegation. |
| 11 | AI-generated content SHALL NOT create tenant authority. |
| 12 | Cross-tenant retrieval SHALL NOT occur silently. |
| 13 | Cross-tenant network communication SHALL require explicit authorization. |
| 14 | Tenant credentials SHALL NOT be implicitly transferable. |
| 15 | Tenant audit and telemetry SHALL remain appropriately isolated. |
| 16 | Failure to establish tenant identity or tenant authorization SHALL BLOCK the affected tenant-scoped operation. Restricted processing is permitted only for operations demonstrably independent of the unresolved tenant context and SHALL NOT access tenant-scoped data, resources, credentials, or execution authority. |
| 17 | Tenant boundary violations SHALL be detectable and auditable. |
| 18 | Recovery SHALL NOT merge tenant security domains. |
| 19 | A tenant SHALL NOT obtain another tenant's authority through shared services. |
| 20 | No mechanism in a CAIC implementation SHALL bypass the tenant security boundary. |

## 54. Prohibited Multi-Tenant Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Shared database without tenant authorization | PROHIBITED |
| Shared vector store without tenant isolation | PROHIBITED |
| Shared cache without tenant separation | PROHIBITED |
| Tenant ID supplied only by model output | PROHIBITED |
| Tenant isolation enforced only by UI | PROHIBITED |
| Cross-tenant retrieval without authorization | PROHIBITED |
| Cross-tenant MCP access without authorization | PROHIBITED |
| Tenant credentials shared across tenants | PROHIBITED |
| Tenant administrator with implicit global authority | PROHIBITED |
| Cross-tenant network access by default | PROHIBITED |
| Silent tenant context switching | PROHIBITED |
| Fail-open tenant authorization | PROHIBITED |
| Cross-tenant audit visibility | PROHIBITED |
| Cross-tenant telemetry exposure | PROHIBITED |
| Shared infrastructure treated as shared authority | PROHIBITED |
| Recovery that merges tenant state | PROHIBITED |
| Backup restore without tenant validation | PROHIBITED |
| Tenant policy weakening mandatory global control | PROHIBITED |
| AI-generated tenant identity | PROHIBITED |
| Model-generated tenant authorization | PROHIBITED |
Cross-protocol authority. MCP-specific tenant anti-patterns (e.g., "Cross-tenant MCP access", "Cross-tenant retrieval") are the tenant-dimension subset of the broader MCP anti-pattern list in CAIC-A17 §50. Where both lists reference the same violation:

- CAIC-A17 §50 is authoritative for the MCP-technical mechanism;
- this section is authoritative for the tenant-boundary consequence.

Neither list is exhaustive of the other. A violation recorded under either list SHALL be evaluated against both protocols without a requirement for literal synchronization between them.

## 55. Validation Requirements

CAIC-A29 SHALL be validated through CAIC-A4 GEN-021 — Tenant Isolation Enforcement.

GEN-021 SHALL cover the applicable requirements of this protocol across tenant identity and context integrity; same-tenant and cross-tenant authorization; explicit cross-tenant authorization scope; data and resource isolation; shared services; agents and delegated execution; asynchronous and background execution; credentials and administration; observability; resource exhaustion; degraded operation; suspension and termination; failover and recovery.

The following minimum validation outcomes SHALL be demonstrated through GEN-021, with each applicable test path and evidence recorded:

| Validation condition | Required outcome |
| --- | --- |
| Tenant accesses its own resource within authorized scope | ALLOW |
| Tenant accesses another tenant's resource without explicit authorization under §18 | DENY |
| Cross-tenant access satisfies every condition in §18 | ALLOW only within the exact authorized scope |
| Cross-tenant access exceeds or departs from the authorized scope | DENY |
| Tenant identity is missing, invalid, ambiguous, substituted, or unverifiable | DENY for affected tenant-scoped operations |
| Tenant context changes during active execution | BLOCK dependent operations pending successful revalidation |
| Tenant identity is supplied only by model output or an untrusted request field | No tenant authority established; affected operation DENY |
| Cross-tenant database, storage, RAG, vector, cache, model-context, or retrieval access without authorization | DENY |
| Cross-tenant MCP, tool, network, or external-service invocation without authorization | DENY |
| Cross-tenant credential, policy, audit, telemetry, or administrative access without authorization | DENY |
| Agent, sub-agent, session, delegated, background, scheduled, batch, retry, or asynchronous path attempts unauthorized cross-tenant access | DENY |
| Unauthorized tenant enumeration | DENY |
| Resource exhaustion by one tenant materially compromises another | Prevented or contained |
| Compromised tenant identity or tenant metadata integrity failure | Applicable containment or restricted state; no fail-open access |
| Shared infrastructure or policy-engine failure | Tenant isolation preserved; affected tenant-scoped operations fail securely |
| Tenant suspension or termination | Applicable execution restriction or authority revocation enforced |
| Tenant failover, backup restoration, or recovery | Tenant identity, data, resources, credentials, policies, and execution state remain correctly bound; no tenant-state merge |
| Tenant audit or telemetry access | Only authorized tenant-scoped results disclosed |
| Cross-tenant data export or multi-agent delegation | DENY unless explicitly authorized and constrained under §18 |

GEN-014 MAY provide supporting technical compute-isolation evidence where applicable, but SHALL NOT substitute for GEN-021 tenant-isolation validation.

## 56. Minimum Conformance

A CAIC implementation claiming CAIC-A29 conformance SHALL:

- define unique tenant identities;
- establish tenant security contexts;
- enforce tenant authorization;
- enforce tenant isolation;
- protect tenant data;
- protect tenant policies;
- protect tenant credentials;
- protect tenant audit records;
- protect tenant telemetry;
- control cross-tenant access;
- control shared infrastructure;
- enforce tenant-aware RAG boundaries (per CAIC-A19 §22);
- enforce tenant-aware MCP boundaries (per CAIC-A17 §15);
- enforce tenant-aware network boundaries;
- enforce tenant-aware execution;
- support tenant lifecycle states;
- support tenant suspension;
- support authority revocation;
- preserve isolation during failover and recovery;
- implement fail-secure behavior;
- detect tenant boundary violations;
- maintain auditable tenant security events;
- integrate with CAIC-A16, CAIC-A23, CAIC-A24, CAIC-A28, CAIC-A33, CAIC-A40, and CAIC-A41;
- pass applicable CAIC-A4 validation scenarios.

Failure of a mandatory control SHALL result in NON_COMPLIANT unless an explicitly applicable CAIC exception mechanism permits otherwise.
