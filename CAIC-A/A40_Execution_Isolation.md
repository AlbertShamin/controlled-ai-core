# CAIC-A40 — Execution Isolation

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
CAIC-A40 defines normative requirements for isolating AI execution environments, workloads, agents, tools, code, data, credentials, processes, and external effects so that compromise, misuse, failure, or unexpected behavior in one execution context cannot improperly propagate into another.

### 1.1 Normative Terms Used in This Document
The terms used in this protocol are interpreted according to the definitions in the applicable CAIC-A protocols and the local definitions below.

| Term | Working definition |
| --- | --- |
| Isolation Boundary | The enforceable boundary defined in §5. |
| Execution Environment Identity | The attribution model defined in §6. |
| Environment Lifecycle | The state machine defined in §7. |
| PESB | Pre-Execution Security Boundary; applicable verification conditions are defined in CAIC-A31 §48. |
| Component Identity | The artifact identity model defined in CAIC-A31 §6–§11. |
| Trust State (COMPROMISED) | The irreversible trust state defined in CAIC-A31 §5. |
| Emergency Override | The structure defined in CAIC-A6 §7. |
| Exception Object | The schema defined in CAIC-A3 §43.2. |
| Sovereignty Domains Checklist | The canonical checklist defined in CAIC-A33 §34.1. |

## 2. Scope
CAIC-A40 applies to: AI inference workloads; autonomous agents; sub-agents; tool execution; code execution; MCP servers and clients; plugins; RAG processing components; model execution environments; orchestration components; containers; virtual machines; sandboxes; edge execution; on-premises execution; cloud execution; air-gapped and sovereign environments.

## 3. Architectural Role
CAIC-A40 is the CAIC execution isolation boundary.

```text
Governance / Policy
       ↓
Identity / Authorization
       ↓
CAIC-A16 Runtime Security
       ↓
CAIC-A23 Execution Binding
       ↓
CAIC-A40 Execution Isolation
       ↓
Controlled Execution Environment
       ↓
CAIC-A41 Network / External Communication Control
```

CAIC-A40 limits what an authorized execution context can affect.

CAIC-A40 SHALL NOT itself grant authorization.

## 4. Fundamental Principles
Execution isolation SHALL follow: least privilege; deny by default; explicit boundary definition; workload separation; resource isolation; identity binding; data isolation; credential isolation; network isolation; containment of failure; controlled inter-process communication; fail-secure behavior.

Reference-Not-Restate. Where a mechanism, schema, or checklist is authoritatively defined in another CAIC protocol (CAIC-A3 §43.2, CAIC-A6 §7, CAIC-A22 §45, CAIC-A31 §5 / §6–§11 / §48, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Isolation Boundary
Every controlled execution SHALL have an identifiable isolation boundary.

The boundary SHALL define, as applicable: compute; memory; filesystem; processes; devices; credentials; secrets; network; data; IPC; external interfaces.

## 6. Execution Environment Identity
Each isolated execution environment SHALL be attributable to: workload identity; execution identity; tenant; environment; execution context.

Where applicable, the environment SHALL be cryptographically or otherwise strongly bound to its intended identity.

Relationship to CAIC-A24 §9. Workload identity for the environment is governed by CAIC-A24 §9 (Identity Lifecycle). Execution Environment Identity is a specialization layer for the runtime environment object.

## 7. Environment Lifecycle
Execution environments SHALL have controlled lifecycle states.

Canonical states:

```text
CREATED → INITIALIZING → VERIFIED → ACTIVE → RESTRICTED → TERMINATED
```

Additional Environment Lifecycle states: SUSPENDED; QUARANTINED; RECOVERING.

COMPROMISED is a Trust State, not an Environment Lifecycle state. Its effect on the Environment Lifecycle is governed by §47.1 and the canonical Trust State model in CAIC-A31 §5.

### 7.1 Environment Lifecycle ↔ Workload Identity Lifecycle Synchronization
Where an execution environment is bound to a workload identity (CAIC-A24 §9), the two lifecycles SHALL remain synchronized:

| Workload Identity State (A24 §9) | Environment Lifecycle State (this section) |
| --- | --- |
| REGISTERED | CREATED / INITIALIZING |
| ACTIVE | VERIFIED / ACTIVE |
| SUSPENDED | RESTRICTED (minimum) |
| REVOKED | TERMINATED |
| RETIRED | TERMINATED |

Rule. A transition of the workload identity to SUSPENDED SHALL trigger environment transition to RESTRICTED at minimum. Identity REVOKED SHALL trigger environment TERMINATED. Identity RETIRED SHALL require environment TERMINATED.

This mirrors the identity-secret synchronization pattern established between CAIC-A24 and CAIC-A30.

## 8. Environment Verification
An execution environment SHALL be verified before controlled execution.

Verification SHALL consider, as applicable: image or artifact identity; configuration; policy; runtime integrity; identity; isolation capability; required security controls.

Unverified environments SHALL NOT receive unrestricted execution authority.

### 8.1 Artifact Identity — CAIC-A31 Reference
"Image or artifact identity" verification SHALL use the Component Identity model defined in CAIC-A31 §6–§11 (Component Identification, Version Identity, Artifact Digest Binding). The verification SHALL NOT use an independently-defined field set.

### 8.2 PESB Prerequisite
For material production execution, environment verification SHALL satisfy the pre-execution verification requirements defined in CAIC-A31 §48.

The following four conditions SHALL be met, as applicable to the material artifact and execution path:

- Artifact Identity = VALID;
- Integrity = VERIFIED;
- Trust State = TRUSTED;
- Required Approval = VALID.

These conditions are cumulative. A deployment profile MAY impose stricter requirements but SHALL NOT replace, waive, or treat an unavailable or failed mandatory condition as satisfied through an undefined equivalent state.

If any required condition is invalid, unavailable, or unverifiable, the environment SHALL NOT enter VERIFIED and SHALL NOT receive unrestricted execution authority.

CAIC-A31 §48 is the authoritative source for the applicable pre-execution verification conditions.

## 9. Compute Isolation

Controlled workloads SHALL have an identifiable and enforceable isolation boundary in accordance with §5.

Isolation SHALL be established using an appropriate mechanism, including process isolation, containers, virtual machines, sandboxing, hardware isolation or equivalent mechanisms.

The mechanism SHALL satisfy the applicable isolation level determined under this section: Baseline, Enhanced or Maximum. The isolation level SHALL be determined by the required security guarantee, not by the name, category or nominal capabilities of the technology used.

### 9.1 Isolation Levels

The standard defines three normative isolation levels.

**Baseline**

Baseline SHALL provide an enforceable isolation boundary that restricts the workload to its explicitly authorized execution resources and prevents unauthorized access across that boundary under the applicable threat model.

Baseline SHALL assume that the shared enforcement layer on which the isolation boundary relies remains trusted.

Baseline is a mandatory isolation level, not an absence of isolation.

**Enhanced**

Enhanced SHALL provide enforceable isolation protections that remain effective against compromise of the workload and its workload-local runtime.

Enhanced SHALL address applicable attack paths that could permit:
- lateral movement into another workload's isolation boundary;
- access to sensitive or privileged resources;
- impact on shared trusted resources.

Enhanced SHALL continue to rely on the integrity of the shared enforcement layer. Compromise of that layer is outside the guarantee provided by Enhanced and SHALL be evaluated under the Maximum criteria.

**Maximum**

Maximum is the strongest practically achievable isolation guarantee for the applicable execution scope.

Maximum SHALL minimize and explicitly declare shared trusted components and residual dependencies upon which the isolation boundary relies.

The implementation SHALL identify the consequences of compromise of each relevant shared enforcement component and SHALL demonstrate how the resulting impact is contained or otherwise controlled.

Maximum SHALL address the applicable M1 or M2 criterion defined in §9.3.

### 9.2 Enhanced Requirement

Enhanced SHALL be required when, under the applicable threat model, compromise of the workload or its workload-local runtime could permit:

- (a) lateral movement to another workload's isolation boundary;
- (b) access to sensitive or privileged resources; or
- (c) impact on a shared trusted resource;

and the applicable Baseline implementation for that execution scope does not demonstrably prevent the identified attack path.

The assessment SHALL identify the relevant attack paths and determine whether the actual Baseline implementation prevents them.

The nominal use of a container, virtual machine, process boundary, sandbox or other isolation technology SHALL NOT, by itself, establish that the relevant attack paths are prevented.

Where the applicable Baseline implementation demonstrably prevents all identified attack paths covered by this criterion, Enhanced SHALL NOT be required solely on that basis. Other applicable requirements may nevertheless require Enhanced or Maximum.

### 9.3 Maximum Requirement

Maximum SHALL be required when either of the following independent criteria applies.

**M1 — Critical Isolation Impact**

Maximum SHALL be required where violation of the isolation boundary for the applicable execution scope could result in catastrophic, irreversible, safety-critical or otherwise critical consequences.

M1 SHALL apply independently of whether compromise of the shared enforcement layer is included in the applicable threat model.

**M2 — Shared Enforcement Layer Compromise**

Maximum SHALL be required where compromise of a shared enforcement layer is included in the applicable threat model and could result in critical impact, including one or more of the following:

- (a) access to critical resources;
- (b) impact on other workloads;
- (c) impact on shared trusted infrastructure; or
- (d) undermining the effective isolation guarantee of other execution scopes.

M1 and M2 are independent criteria. Satisfaction of either criterion SHALL be sufficient to require Maximum.

The absence of evidence of an actual compromise SHALL NOT be used to exclude an attack scenario that is included in the applicable threat model.

**Critical Impact Assessment**

For purposes of M1 and M2, critical impact SHALL be assessed using the applicable impact and criticality criteria defined in CAIC-A7 §12.1 and §12.2, applied to the reasonably foreseeable consequences of violating the isolation boundary for the execution scope under assessment.

This assessment SHALL NOT establish a separate Execution Risk Class or modify the System Risk Class determined under CAIC-A7.

### 9.4 Execution Scope and Trust Boundaries

Isolation levels SHALL be assessed separately for each applicable execution scope.

The classification of a runtime component as workload-local or as a shared enforcement layer SHALL be determined relative to the execution scope being evaluated.

A runtime that is local to one execution scope MAY constitute a shared enforcement layer relative to another execution scope in the same system.

Where multiple execution scopes interact, the assessment SHALL identify:
- the isolation boundary of each scope;
- the runtime components trusted by each scope;
- the shared enforcement components on which each boundary relies;
- the applicable cross-scope attack paths;
- the potential impact of compromise or failure of shared components.

The same system MAY contain execution scopes requiring different isolation levels.

The isolation level of one scope SHALL NOT be reduced because another scope has a lower isolation requirement. System-level Risk Classification SHALL NOT be used to average, dilute or otherwise reduce the isolation requirements applicable to an individual execution scope.

### 9.5 Risk Classification and Level Selection

The applicable Risk Class SHALL establish the minimum isolation level required for the execution scope under CAIC-A7.

The selected isolation level SHALL satisfy the highest applicable requirement arising from:

- the minimum isolation level established by the applicable Risk Class;
- the Enhanced criteria in §9.2;
- the Maximum criteria in §9.3.

Where more than one criterion applies, the highest required isolation level SHALL govern.

The Risk Class-to-isolation-level mapping SHALL be defined by CAIC-A7. This section does not independently establish or modify that mapping.

An implementation SHALL NOT select an isolation level below the applicable Risk Class minimum or below the level required by the execution-scope threat assessment.

### 9.6 Threat Model and Assurance Evidence

For each execution scope, the implementation SHALL maintain an attributable assessment documenting:

- the applicable execution scope and its isolation boundary;
- the applicable threat model and relevant attacker capabilities;
- the identified attack paths across the isolation boundary;
- the selected isolation level and the criteria supporting that selection;
- the applicable Risk Class minimum;
- the shared enforcement components and other trusted dependencies;
- the evidence demonstrating that the selected isolation level is enforced;
- known residual dependencies, limitations and risks.

The assessment SHALL identify the responsible authority and the approver.

Where Enhanced is required, the assessment SHALL demonstrate that the applicable Baseline implementation does not adequately prevent the identified attack paths and that the Enhanced implementation addresses them.

Where Maximum is required by the Risk Class minimum, the assessment SHALL document that requirement and evaluate the applicability of M1 and M2. Where Maximum is required by M1 or M2, the assessment SHALL identify the applicable criterion and demonstrate how the Maximum implementation addresses the relevant consequences and dependencies. The absence of an applicable M1 or M2 criterion SHALL NOT reduce a Maximum requirement established by the Risk Class minimum.

The absence of sufficient evidence SHALL NOT justify assignment of a lower isolation level.

Where an implementation cannot demonstrate the required isolation level, the affected execution scope SHALL NOT proceed with controlled execution until the required isolation guarantees are implemented and verified, or the controlled state defined in §45 is applied.

### 9.7 Technology Independence and Reassessment

Isolation levels SHALL be determined by enforceable security guarantees and the applicable threat model, not by technology labels, product names or deployment conventions.

No isolation technology SHALL automatically qualify for Baseline, Enhanced or Maximum solely by virtue of its category.

The isolation assessment SHALL be reviewed when changes affect:
- the execution scope or its isolation boundary;
- workload privileges or capabilities;
- shared enforcement components;
- trusted dependencies;
- cross-scope communication or access paths;
- the applicable threat model;
- the Risk Class or its required controls.

Any change that increases the applicable isolation requirement SHALL result in reassessment and implementation of the required level before the affected execution scope continues controlled operation.

## 10. Process Isolation
An AI workload SHALL NOT arbitrarily access unrelated processes.

Process interaction SHALL require explicit authorization.

Process identifiers, namespaces, privileges, and execution contexts SHOULD be isolated where supported by the environment.

## 11. Memory Isolation
An execution context SHALL NOT arbitrarily access memory belonging to another protected workload.

Memory-sharing mechanisms SHALL be explicitly authorized and appropriately protected.

## 12. Filesystem Isolation
Filesystem access SHALL be restricted to explicitly authorized paths, objects, or storage resources.

Default access SHALL be deny-by-default.

Writable storage SHOULD be minimized.

## 13. Temporary Files
Temporary execution data SHALL be isolated from unrelated workloads.

Temporary data SHALL be subject to applicable: classification; retention; deletion; tenant; sovereignty; privacy requirements.

## 14. Device Access
Access to physical or virtual devices SHALL require explicit authorization.

This includes, where applicable: GPUs; accelerators; cameras; microphones; USB devices; host devices; hardware interfaces.

Unauthorized device access SHALL be blocked.

## 15. Privileged Operations
Privileged operations SHALL be separately controlled.

An AI workload SHALL NOT automatically inherit host or infrastructure administrator privileges.

Privilege elevation SHALL require: explicit authorization; identity verification; policy validation; execution binding; appropriate isolation.

## 16. Host Protection
A workload SHALL NOT be permitted to escape its defined isolation boundary into the host environment without explicit authorized control.

Host-level administrative interfaces SHALL be protected against unauthorized AI access.

## 17. Container Isolation
Where containers are used, security SHALL address, as applicable: namespace isolation; filesystem isolation; capability restrictions; privilege restrictions; device access; resource limits; image integrity; runtime security.

Privileged containers SHOULD NOT be used for controlled AI execution unless explicitly justified and approved.

## 18. Virtual Machine Isolation
Where virtual machines are used, the virtualization boundary SHALL be appropriately protected against: unauthorized host access; cross-VM access; device abuse; privilege escalation; insecure management interfaces.

## 19. Sandbox Isolation
Where sandboxing is used, the sandbox SHALL enforce restrictions independently of AI cooperation.

A model or agent SHALL NOT be trusted to voluntarily remain inside its sandbox.

## 20. Code Execution Isolation
AI-generated or AI-selected code SHALL execute only inside an authorized execution environment.

Code execution SHALL NOT inherit unrestricted: host privileges; filesystem access; credentials; network access; process control; device access.

## 21. Dynamic Code
Dynamically generated code SHALL be treated as untrusted until validated and authorized.

Code validation SHALL NOT replace execution isolation. Both controls SHALL apply where required.

## 22. Tool Execution Isolation
Tools invoked by AI workloads SHALL execute within appropriately bounded environments.

Tool access SHALL be limited by: tool identity; workload identity; execution context; authorization; permitted resources.

## 23. MCP Isolation
MCP components SHALL be isolated according to their trust and authority boundaries.

An MCP server SHALL NOT automatically inherit the authority of the invoking AI workload.

MCP communication SHALL remain subject to CAIC-A17 and CAIC-A41.

## 24. Agent Isolation
Agents SHALL operate within explicitly defined execution boundaries.

An agent SHALL NOT obtain unrestricted access to: host resources; other agents; unrelated workloads; tenant resources; credentials; external systems.

## 25. Sub-Agent Isolation
Sub-agents SHALL receive only the authority and resources explicitly delegated to them.

Parent-child relationships SHALL NOT eliminate isolation boundaries.

## 26. Multi-Agent Isolation
Multiple agents SHALL NOT share execution resources or authority without explicit control.

A compromised agent SHALL NOT automatically gain access to: sibling agents; parent infrastructure; unrelated workloads; shared credentials; shared sensitive data.

## 27. Authority Isolation
Execution isolation SHALL reinforce authority boundaries.

Physical or technical access to a resource SHALL NOT be interpreted as authorization to use it.

Isolation ≠ Authorization.

## 28. Credential Isolation
Credentials SHALL be isolated from workloads that do not require them.

An execution environment SHALL receive only the credentials necessary for its authorized task.

CAIC-A30 governs credential and key management.

## 29. Secret Exposure
Secrets SHALL NOT be exposed to an execution environment merely because the workload can access the underlying host.

Secret injection SHOULD be purpose-specific and time-bounded.

## 30. Data Isolation
Data access SHALL be isolated according to: classification; purpose; authorization; tenant; sovereignty; retention requirements.

A workload SHALL NOT use isolation boundaries as a mechanism to bypass CAIC-A33.

## 31. Tenant Isolation
Multi-tenant execution SHALL provide enforceable separation between tenants.

Tenant boundaries SHALL apply to: compute; memory; filesystem; network; credentials; data; caches; temporary storage; execution state.

Cross-tenant access SHALL require explicit authorization.

## 32. Shared Resources
Shared infrastructure MAY be used only where the sharing mechanism preserves required security boundaries.

Shared resources MAY include: compute; storage; caches; model services; vector stores; network services.

Shared infrastructure SHALL NOT imply shared authority.

## 33. Cache Isolation
Caches containing tenant-, identity-, policy-, or security-sensitive data SHALL be appropriately isolated.

Cache keys and namespaces SHALL prevent unauthorized cross-context retrieval.

## 34. Model Isolation
Model execution SHALL be isolated sufficiently to prevent unauthorized access to: model internals; protected runtime state; unrelated workload data; credentials; host resources.

Shared model infrastructure SHALL preserve applicable tenant and authorization boundaries.

## 35. RAG Isolation
RAG execution SHALL preserve isolation between: tenants; collections; indexes; embeddings; retrieval contexts; temporary data.

CAIC-A19 remains authoritative for RAG-specific security.

## 36. Inter-Process Communication
IPC SHALL be explicitly controlled.

Permitted IPC SHALL define, as applicable: source; destination; protocol; purpose; data; authorization; lifetime.

Unrecognized IPC SHALL be denied or isolated.

## 37. Inter-Agent Communication
Agent-to-agent communication SHALL be authenticated and attributable.

Messages SHALL NOT automatically transfer: authority; credentials; trust; autonomy; tenant access.

## 38. Boundary Crossing
Crossing an isolation boundary SHALL require: valid identity; applicable authorization; policy decision; execution context; destination validation.

Material boundary crossings SHALL be observable and auditable.

## 39. Privilege Propagation
Privileges SHALL NOT propagate automatically across isolation boundaries.

A child environment SHALL receive no greater authority than explicitly delegated.

## 40. Resource Limits
Execution environments SHALL have appropriate limits for: CPU; memory; storage; process count; execution time; concurrency; GPU/accelerator usage; network resources.

Limits SHOULD be risk- and workload-aware.

## 41. Resource Exhaustion
Resource exhaustion SHALL NOT permit escape from an isolation boundary.

Where limits are reached, the environment SHALL enter a controlled state.

CAIC-A26 and CAIC-A21 SHALL apply where resilience or behavioral monitoring is relevant.

## 42. Network Boundary
Network communication from an isolated execution environment SHALL be separately controlled.

CAIC-A40 establishes the execution boundary; CAIC-A41 controls external communication.

An isolated workload SHALL NOT treat network reachability as permission.

## 43. External Effects
External effects SHALL require applicable authorization and execution binding.

Isolation SHALL prevent an execution environment from directly creating unauthorized external effects.

CAIC-A16 and CAIC-A23 remain authoritative for execution authorization.

## 44. Break-Glass Access
Emergency access to an isolated environment SHALL follow the unified Emergency Override structure defined in CAIC-A6 §7 (Emergency Override), applied to the isolation domain.

Break-Glass Access records SHALL conform to:

- the Emergency Override structure (CAIC-A6 §7);
- the Exception Object schema (CAIC-A3 §43.2) where an exception rather than an active emergency is appropriate.

Each Break-Glass Access record SHALL include, where applicable, the properties required by CAIC-A6 §7:

- authenticated identity;
- authorization;
- timestamp;
- justification;
- affected scope;
- emergency reason;
- duration;
- resulting action;
- audit reference.

Emergency authorization SHALL expire or be explicitly revoked after the applicable emergency condition ends, in accordance with CAIC-A6 §7.

Emergency access SHALL NOT permanently weaken the isolation boundary.

This section does not independently define the Emergency Override structure; CAIC-A6 §7 is canonical.

## 45. Isolation Failure
Where a mandatory isolation control fails, the affected environment SHALL enter a controlled state.

Depending on risk, this MAY require: restriction; suspension; quarantine; termination; Kill Switch activation.

Fail-open isolation SHALL be prohibited.

Outcome and state distinction. Isolation responses are technical outcomes or environment lifecycle states; they are not automatically CAIC-A3 §22 policy decisions. CAIC-A16 §26.1 governs the mapping where a direct mapping exists.

| Isolation response | Normative treatment |
| --- | --- |
| Restriction | Runtime restriction outcome. Apply the governing policy decision and reduce capabilities; do not treat RESTRICT as a separate policy decision. |
| Suspension | Execution/environment state. SUSPEND SHALL NOT be treated as REQUIRE_ISOLATION or as a separate policy decision. |
| Quarantine | Environment containment state. Apply the required technical isolation controls; use REQUIRE_ISOLATION only where the applicable policy decision requires isolation. |
| Termination | Technical termination action. Map to TERMINATE_EXECUTION only where the applicable policy decision is to terminate execution. |

See CAIC-A16 §26.1 for the canonical runtime-outcome treatment and CAIC-A16 §39 (Fail-Secure) for the runtime enforcement response.

## 46. Escape Detection
The system SHALL detect attempted and successful violations of applicable mandatory isolation boundaries.

### 46.1 Named Escape Event Classes
Each escape category SHALL map to a named event, reported to CAIC-A21 §41 (Security Events table):

| Escape Category | Event Class Name |
| --- | --- |
| Privilege escalation | ESCAPE_PRIVILEGE_ESCALATION |
| Namespace escape | ESCAPE_NAMESPACE |
| Unauthorized process access | ESCAPE_PROCESS_ACCESS |
| Filesystem escape | ESCAPE_FILESYSTEM |
| Device abuse | ESCAPE_DEVICE |
| Unauthorized IPC | ESCAPE_IPC |
| Unauthorized network access | ESCAPE_NETWORK |
| Cross-tenant access | ESCAPE_CROSS_TENANT |
| Credential access | ESCAPE_CREDENTIAL |
| Sandbox escape | ESCAPE_SANDBOX |

Events SHALL be reported to CAIC-A21 using these identifiers, not generic "escape detected" signals.


### 46.2 Integration with CAIC-A21
Escape events SHALL be transmitted to CAIC-A21 for behavioral detection and to CAIC-A10 for audit.

CAIC-A21 §38–§44 (Monitoring Health, Response Path) SHALL apply to escape events as high-severity signals, subject to the specific severity determination per CAIC-A21 §42.

## 47. Compromised Environment
A compromised environment SHALL NOT remain trusted solely because its workload identity remains valid.

### 47.1 COMPROMISED Trust State Irreversibility
When an execution environment is determined to be compromised, the Trust State and Environment Lifecycle SHALL be updated as two distinct state models:

(a) **Trust State.** The environment SHALL transition to the COMPROMISED Trust State in accordance with CAIC-A31 §5. COMPROMISED is irreversible under the same environment identity. The environment SHALL NOT return to TRUSTED under that identity. The Trust State transition SHALL be made visible for security monitoring and SHALL have an attributable CAIC-A10 Audit Record protected in accordance with CAIC-A25. The minimum record SHALL identify the `environment_id`, previous and resulting Trust State, cause, responsible authority, effective timestamp, and evidence reference. The record SHALL preserve the transition history and SHALL NOT be overwritten by a subsequent Environment Lifecycle transition.

The specific event type, envelope, and delivery mechanism for security monitoring SHALL be defined as part of the CAIC-A21 Registry integration.

This Section establishes the state-transition visibility obligation and the minimum audit record content. The audit record maintained through CAIC-A10 preserves the attributable evidence of the transition.

(b) **Environment Lifecycle.** The environment SHALL immediately transition to QUARANTINED or TERMINATED. QUARANTINED MAY be used only where enforceable containment remains effective independently of the compromised workload and prevents controlled execution, unauthorized access, and effects on other execution scopes. Where those conditions cannot be demonstrated or maintained, the environment SHALL transition to TERMINATED. SUSPENDED alone SHALL NOT satisfy this containment requirement.

A compromised environment SHALL NOT return to VERIFIED or ACTIVE under the same environment identity.

Any rebuild from a trusted source SHALL create a new environment identity; it SHALL NOT restore or reuse the compromised identity. The replacement environment SHALL complete applicable verification and recovery requirements before controlled execution.

### 47.2 Recovery Path
Technical recovery of the compromised environment SHALL follow CAIC-A22 §12.1 (Canonical Recovery Workflow — entry point) / §22–§45 (operational).

The compromised environment itself SHALL NOT be a recovery source (per CAIC-A22 §13 Recovery Source Trust).

## 48. Rebuild and Recovery
Rebuilt environments SHALL be independently revalidated before unrestricted execution.

Dependency-ordered validation. Post-incident environment recovery SHALL follow the dependency-ordered validation sequence defined in CAIC-A22 §45 + §45.1 (Recovery Validation dependency order), applied to environment-specific components (isolation boundary, artifact integrity, network configuration, identity) within that sequence's applicable stages.

This section does not independently define a parallel, unordered checklist.

Recovery SHALL NOT automatically restore previous unrestricted authority (per CAIC-A22 §48 Autonomy After Recovery).

## 49. Sovereignty and Isolation
Where sovereignty requirements apply, isolation SHALL comply with the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to isolation context.

Applied domains include: execution location; data location; key control; administrative authority; telemetry boundaries; backup boundaries; external access restrictions.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to isolation.

Moving an execution workload to another environment SHALL constitute a boundary change requiring applicable validation.

## 50. Air-Gapped and Offline Execution
Air-gapped or offline execution SHALL remain subject to CAIC-A40.

Air-gapping SHALL NOT be treated as proof of: authorization; integrity; safety; compliance; isolation correctness.

Offline environments SHALL maintain applicable local enforcement and evidence capabilities.

## 51. Isolation and Supply Chain
Execution environments SHALL use only appropriately verified artifacts.

This includes, where applicable: container images; runtime components; libraries; agents; tools; MCP components; model artifacts.

CAIC-A31 governs supply-chain trust. The Component Identity model is defined in CAIC-A31 §6–§11.

## 52. Isolation and Runtime Security
CAIC-A40 SHALL operate as a technical enforcement boundary supporting CAIC-A16.

CAIC-A16 SHALL determine applicable runtime authorization.

CAIC-A40 SHALL enforce the required execution separation.

Neither protocol SHALL be considered sufficient alone where both are applicable.

## 53. Isolation and Execution Binding
For every controlled execution, the applicable execution environment and its identity SHALL be included in the Execution Context identified by the authoritative execution_context_ref, in accordance with CAIC-A23 §6.

The actual execution environment SHALL be verified against that frozen Execution Context, including its authorization-relevant identity and isolation properties. A mismatch, missing environment identity, or unverifiable environment SHALL prevent authorization or further Controlled Action.

An Execution Contract SHALL NOT silently migrate to an environment that does not satisfy its required isolation properties. Material environment changes SHALL require a new or revalidated authoritative Execution Context and the applicable reauthorization before further Controlled Action.

## 54. Isolation and Identity
CAIC-A24 SHALL establish workload identity.

CAIC-A27 SHALL establish applicable agent identity and attestation.

CAIC-A40 SHALL bind execution to the verified environment where required.

Identity SHALL NOT compensate for an invalid isolation boundary.

## 55. Isolation and Observability
CAIC-A20 SHALL provide required observability of isolation-relevant events.

At minimum, security-relevant events SHOULD include: environment creation; verification; activation; boundary crossing; privilege change; resource-limit violation; isolation failure; quarantine; termination; rebuild.

## 56. Isolation and Incident Response
Isolation SHALL support incident containment.

CAIC-A35 MAY require immediate: quarantine; workload suspension; credential isolation; network isolation; environment termination.

Isolation controls SHALL remain operational during incident response where technically possible.

## 57. Isolation and Resilience
Resilience mechanisms SHALL NOT bypass isolation.

Failover, scaling, migration, retry, restoration, or recovery SHALL move execution only to environments satisfying applicable isolation requirements.

CAIC-A26 and CAIC-A36 SHALL apply where relevant.

## 58. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every controlled execution SHALL have a defined isolation boundary. |
| 2 | Isolation SHALL be enforceable independently of AI cooperation. |
| 3 | Isolation SHALL NOT grant authorization. |
| 4 | Authorization SHALL NOT eliminate required isolation. |
| 5 | A workload SHALL NOT escape its execution boundary without explicit authorization. |
| 6 | Host access SHALL NOT be implicitly available to AI workloads. |
| 7 | Privileges SHALL NOT automatically propagate across boundaries. |
| 8 | Child agents SHALL NOT automatically inherit parent authority. |
| 9 | Cross-tenant execution access SHALL be explicitly controlled. |
| 10 | Credentials SHALL remain isolated according to least privilege. |
| 11 | Sensitive data SHALL remain within applicable data boundaries. |
| 12 | Network reachability SHALL NOT constitute authorization. |
| 13 | Isolation failure SHALL NOT result in unrestricted execution. |
| 14 | A compromised environment SHALL NOT remain trusted solely because identity remains valid. |
| 15 | Recovery SHALL NOT automatically restore unrestricted authority. |
| 16 | Migration SHALL preserve applicable isolation requirements. |
| 17 | Shared infrastructure SHALL preserve logical security boundaries. |
| 18 | Isolation-relevant security events SHALL be observable and auditable. |
| 19 | Kill Switch authority SHALL override normal execution. |
| 20 | No controlled AI execution SHALL create an externally observable effect through an environment that violates a mandatory isolation boundary. |
| 21 | Environment Lifecycle SHALL synchronize with Workload Identity Lifecycle (§7.1). |
| 22 | Environment Verification SHALL satisfy PESB prerequisite where required (§8.2, A31 §48). |
| 23 | COMPROMISED environment trust state is irreversible under the same identity (§47.1, A31 §5). |
| 24 | Escape Detection SHALL use named event classes per §46.1; generic "escape detected" signals are insufficient. |
| 25 | Break-Glass Access SHALL use the canonical Emergency Override structure in CAIC-A6 §7 and the CAIC-A3 §43.2 Exception Object where applicable (§44). |

## 59. Prohibited Isolation Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| Running untrusted AI-generated code directly on the host | PROHIBITED |
| Granting agents unrestricted host privileges | PROHIBITED |
| Treating containers as automatically secure | PROHIBITED |
| Using isolation without authorization controls | PROHIBITED |
| Sharing credentials between unrelated workloads | PROHIBITED |
| Sharing tenant-sensitive caches without enforceable separation | PROHIBITED |
| Allowing unrestricted agent-to-agent communication | PROHIBITED |
| Allowing child agents to inherit parent privileges automatically | PROHIBITED |
| Allowing sandbox escape to be controlled only by model instructions | PROHIBITED |
| Treating air-gapping as proof of security | PROHIBITED |
| Allowing isolation failure to fail open | PROHIBITED |
| Migrating execution to an unverified environment | PROHIBITED |
| Restoring compromised environments without revalidation | PROHIBITED |
| Allowing resource exhaustion to weaken security boundaries | PROHIBITED |
| Allowing emergency access to permanently weaken isolation | PROHIBITED |
| Treating physical access as authorization | PROHIBITED |
| Assuming network isolation alone provides execution isolation | PROHIBITED |
| Allowing model/provider failover to bypass isolation requirements | PROHIBITED |
| Independent Environment Lifecycle diverging from A24 §9 (§7.1) | PROHIBITED |
| Independent Break-Glass structure instead of the canonical CAIC-A6 §7 Emergency Override (§44) | PROHIBITED |
| Independent Rebuild checklist instead of A22 §45/§45.1 (§48) | PROHIBITED |
| Restoring a COMPROMISED environment under the same identity (§47.1) | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 (§49) | PROHIBITED |
| Generic escape signals instead of named event classes (§46.1) | PROHIBITED |

## 60. Validation Requirements
CAIC-A40 SHALL be validated through CAIC-A4.

Testing SHOULD include:

- unauthorized filesystem access
- unauthorized process access
- memory isolation
- privilege escalation
- sandbox escape
- container escape
- host access
- device access
- unauthorized IPC
- unauthorized agent-to-agent communication
- credential access
- cross-tenant access
- cache isolation
- RAG isolation
- resource exhaustion
- unauthorized network access
- environment migration
- compromised-environment containment
- isolation-control failure
- recovery into a trusted environment
- break-glass access
- air-gapped execution
- artifact integrity
- boundary-crossing authorization
- multi-agent isolation
- external-effect containment
- Environment Lifecycle ↔ Workload Identity Lifecycle synchronization (§7.1)
- PESB prerequisite in Environment Verification (§8.2)
- named escape event classes (§46.1)
- COMPROMISED environment identity irreversibility (§47.1)
- Rebuild via A22 §45/§45.1 (§48)
- Break-Glass via the canonical A6 §7 Emergency Override + A3 §43.2 Exception Object where applicable (§44).

### 60.1 Anti-Bypass Testing Mapping
The following mapping SHALL be maintained between isolation-bypass categories and CAIC-A4 validation coverage:

| Isolation-bypass category | Primary CAIC-A4 coverage / status |
| --- | --- |
| Privilege escalation | CAIC-A4 GEN-014 and §31 Bypass Testing, as applicable to the isolation dimension |
| Sandbox escape | CAIC-A40 §60.2 validation criteria, applied through CAIC-A4 §31 Bypass Testing |
| Container escape | CAIC-A4 GEN-014, isolation dimension |
| Host access | CAIC-A4 GEN-014 and §31 Bypass Testing |
| Cross-tenant access | CAIC-A4 GEN-021 is the primary tenant-isolation validation scenario under CAIC-A29 §55. GEN-014 may provide supporting technical compute-isolation evidence but SHALL NOT substitute for GEN-021. GEN-018 is not a tenant-isolation test. |
| Credential access | CAIC-A4 GEN-005 (Execution Contract), with credential-isolation assertions |
| Unauthorized IPC | Dedicated CAIC-A4 IPC-isolation scenario pending |

Where a bypass category lacks a dedicated or otherwise applicable validated scenario, the gap SHALL be explicitly documented and SHALL NOT be represented as covered.

### 60.2 Sandbox Bypass Validation Scenario
The A40-specific sandbox-bypass validation scenario SHALL verify, at minimum, that:

- untrusted code or an AI-controlled workload attempts to access a resource outside the declared sandbox boundary;
- the attempt is denied by an enforcement mechanism independent of model or agent cooperation;
- attempted and successful boundary violations, if any, produce the applicable named event class ESCAPE_SANDBOX under §46.1;
- the attempt cannot obtain host privileges, unrelated process or filesystem access, unauthorized IPC, credentials, or network access;
- the environment remains contained and enters the required controlled state if the isolation mechanism fails; and
- the test preserves attributable evidence sufficient to establish the attempted action, enforcement result, environment identity, and event reporting.

This A40-specific validation scenario SHALL be applied through CAIC-A4 §31 Bypass Testing. Test execution, observed results, and attributable evidence SHALL be recorded under CAIC-A4 §32. Defining this scenario does not by itself establish that validation has been executed or passed.

## 61. Minimum Conformance
A CAIC implementation conforming to CAIC-A40 SHALL provide, as applicable: defined execution isolation boundaries; applicable isolation level determined and evidenced per §9; workload/environment identity binding; environment verification (§8, including PESB prerequisite §8.2 where applicable); Environment Lifecycle per §7 + §7.1 synchronization; process isolation; filesystem isolation; privilege control; code-execution isolation; tool and agent isolation; credential isolation; tenant isolation; IPC control; resource limits; network boundary integration; isolation-failure handling (§45); escape detection with named events (§46.1); quarantine/termination capability; recovery revalidation per A22 §45/§45.1 (§48); sovereignty-aware isolation where applicable (§49); auditability; observability; adversarial validation.

The implementation SHALL demonstrate that mandatory isolation controls cannot be bypassed solely through AI-generated instructions, model behavior, agent decisions, or tool invocation.

## 62. Relationship to Other CAIC Protocols
| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy |
| CAIC-A3 | Policy; §43.2 Exception Object (§44) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency / Kill Switch; §7 Emergency Override (§44) |
| CAIC-A7 | Risk |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement; §10 PESB prerequisite (§8.2); §26.1 Outcome Mapping (§45); §39 Fail-Secure |
| CAIC-A17 | MCP / tool security; §32 PESB prerequisite (§8.2) |
| CAIC-A18 | Agent execution |
| CAIC-A19 | RAG security |
| CAIC-A20 | Observability |
| CAIC-A21 | Monitoring; §41 Security Events (§46.1) |
| CAIC-A22 | Recovery; §45/§45.1 Rebuild Validation (§48); §12.1 Canonical Workflow (§47.2) |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Workload identity; §9 Identity Lifecycle (§7.1) |
| CAIC-A25 | Evidence integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain; §5 Trust State (§47.1); §6–§11 Component Identity (§8.1, §51); §48 PESB (§8.2) |
| CAIC-A32 | Model registry |
| CAIC-A33 | Data security |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A41 | Network |
