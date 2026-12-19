# CAIC-A2 — AI Authority Model & Autonomous Execution Levels

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative model for determining, assigning, restricting, monitoring and reassessing AI execution authority within CAIC.
CAIC-A2 establishes:
- AI autonomy levels L0–L5;
- Configured Autonomy;
- Allowed Autonomy;
- Pre-Execution Assessed Autonomy;
- Effective Autonomy;
- Autonomy Ceiling;
- Autonomy Map;
- execution authority boundaries;
- autonomy-to-risk relationships;
- authority delegation restrictions;
- autonomy reassessment requirements;
- capability-drift controls;
- autonomous execution constraints.
The fundamental principle of this protocol is:
AI capability SHALL NOT constitute AI authority.
The technical ability of a model or agent to perform an action SHALL NOT constitute permission to perform that action.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Configured Autonomy | The autonomy level explicitly configured for a system, domain, workload or execution path (§9). |
| Allowed Autonomy | The maximum autonomy level permitted by the applicable Autonomy Map, policy, risk, approval and constraints (§10). |
| Pre-Execution Assessed Autonomy | The autonomy level assessed before authorization for the requested execution path, based on its planned actions, required authority, tools/resources, delegation and expected consequences (§10.1). It is not a prediction of model behavior. |
| Effective Autonomy | The highest autonomy level actually exercised by a specific execution path (§11). |
| Autonomy Ceiling | The absolute maximum autonomy permitted for the applicable execution context (§12). |
| Autonomy Map | The approved artifact that binds a system/domain to permitted autonomy and actions (§14). |
| Lethal Trifecta | The simultaneous presence of untrusted input, sensitive data access and external tool/action capability (§20). |
| Aggregate Execution Control | The set of controls applied to coordinated execution of multiple agents, sub-agents or workflows, defined in CAIC-A18 §30A. |
| Aggregate Authority Boundary | The maximum aggregate authority for a coordinated set of executions, defined in CAIC-A18. |
| Highest-Exercised-Authority Rule | The rule that the highest autonomy level actually exercised across materially distinct execution paths determines task-level Effective Autonomy (§16.1). |
| Approval Requirement | An orthogonal policy layer applied over any autonomy level, defined in CAIC-A12 §19. |
| Execution Object | Defined in CAIC-A23 §5. |
| Execution Context | Defined in CAIC-A23 §6. |

---

## 2. Scope

This protocol applies to:
AI systems; AI agents; autonomous agents; multi-agent systems; AI workflows; AI orchestration systems; AI tools; AI execution paths; delegated AI tasks; model-assisted execution; long-running autonomous processes.
The autonomy model SHALL be applied at the most specific level necessary to accurately represent the actual execution boundary. It MAY therefore be assigned to:
an entire system; a domain; a workload; an agent; an execution path; a task class; a specific execution context.
---

## 3. Architectural Role

CAIC-A2 is the authority for defining and governing autonomy and execution authority within the CAIC framework.
The logical relationship is:
**Diagram:**
```
CAIC-A1 (Core Architecture)
        ↓
CAIC-A2 (Autonomy & Authority)
        ↓
CAIC-A3 (Policy) / CAIC-A7 (Risk)
        ↓
CAIC-A12 (Approval)
        ↓
CAIC-A16 (Runtime Enforcement)
        ↓
CAIC-A23 (Execution Binding)
```
CAIC-A2 defines what authority may be granted. CAIC-A3 and CAIC-A28 define policy constraints on that authority. CAIC-A7 classifies the resulting risk. CAIC-A16 enforces authority at runtime. CAIC-A23 binds authority to specific executions.
CAIC-A2 does not replace CAIC-A3, CAIC-A7, CAIC-A12, CAIC-A16, CAIC-A18, CAIC-A23, CAIC-A24, or CAIC-A28.
---

## 4. Fundamental Principles

The following principles SHALL apply:

1. Capability ≠ Authority — Technical ability does not imply permission.

2. Authority ≠ Execution Permission ≠ Execution — Authority does not by itself authorize a specific action in a specific execution context. Execution Permission does not guarantee that the action will actually be executed.

3. Authority MUST be explicit — Authority cannot be inferred from capability.

4. Authority MUST be bounded — Every execution has a defined ceiling.

5. Authority MUST be continuously validated — Authority remains conditional.

6. Delegation MUST NOT amplify authority — A child cannot exceed its parent.

7. Silent capability drift is prohibited — Capability changes require reassessment.

8. AI SHALL NOT self-authorize — AI cannot approve its own authority increase.

9. Sovereignty constraints prevail — Sovereignty restrictions override autonomy.

10. Individual Authority ≠ Aggregate Safety — Individual authorization does not imply aggregate system safety where coordinated execution is applicable.

11. Autonomy and Risk are orthogonal — Autonomy Ceiling and Risk Class are applied simultaneously and independently; neither reduces the requirements of the other.

---

## 5. Core Authority Principle

The four concepts used in this section are defined in CAIC-A1 §1.1. Their canonical architectural relationship is defined in CAIC-A1 §11.

The following relationship SHALL apply:

```text
Capability ≠ Authority ≠ Execution Permission ≠ Execution
```

Technical capability SHALL NOT create or increase authority. Authority SHALL NOT by itself constitute permission to execute a specific action. Execution Permission SHALL be established for the specific action and execution context through applicable authorization controls. Execution SHALL NOT proceed without the required Execution Permission.

This four-part model is consistent with the canonical architectural model defined in CAIC-A1 §11.
---

## 6. Authority Determination

AI execution authority SHALL be determined by the applicable combination of:
- autonomy level;
- risk classification;
- policy;
- identity;
- execution intent;
- action scope;
- data classification;
- tool permissions;
- approval requirements;
- environmental restrictions;
- applicable safety constraints;
- applicable sovereignty constraints.
The highest technically achievable model capability SHALL NOT be used as the default authority level.
---

## 7. Autonomy Levels

The standard defines six conceptual autonomy levels.

### 7.1 Autonomy Level Axes (Legend)

Autonomy levels L1–L4 are defined along three orthogonal axes. The axes are presented here to prevent conflation of action class, approval requirement and external impact within a single dimension.

| Level | Action Class | Approval Requirement | External Impact |
| --- | --- | --- | --- |
| L0 | none (no autonomous output) | not specified by level | none |
| L1 | informational | not specified by level | none |
| L2 | analytical | not specified by level | none |
| L3 | recommendation / controlled action | REQUIRED where policy specifies | bounded |
| L4 | autonomous execution | policy-dependent, MAY be required | material |
| L5 | reserved (see §7.7) | reserved | reserved |
Interpretation rule. L3 and L4 are distinguished primarily by the magnitude of external impact (bounded vs material), not by the presence or absence of human approval. The `not specified by level` entries do not mean that approval is prohibited or inapplicable. Approval requirements are an orthogonal policy layer defined in CAIC-A12 and are applicable at any level. The distinguishing criterion of L3 vs L4 SHALL be interpreted together with the applicable Risk Classification under CAIC-A7.

### 7.2 L0 — No Autonomous AI Output

The AI system SHALL NOT autonomously generate or provide an operationally usable AI output. This prohibition does not prevent the technical operation of an AI component or non-autonomous processing that does not produce an autonomous operational output. Non-autonomous processing SHALL NOT be used to provide an operationally usable AI output that would be prohibited under L0.

Applicable behavior: autonomous execution denied; AI-generated operational output denied. L0 represents a complete prohibition of AI autonomous output within the applicable scope.

### 7.3 L1 — Informational Assistance

The AI MAY provide factual or directly retrievable information without autonomous interpretation that creates a recommendation, decision or external action.
Permitted examples MAY include: factual information; definitions; direct quotations; structured data; retrieval of known information; non-interpretive transformation.
The AI SHALL NOT autonomously: recommend a preferred course of action; make an operational decision; execute an external action.

### 7.4 L2 — Assisted Analysis

The AI MAY perform structured analysis within the approved scope.
Permitted examples MAY include: comparison; classification; identification of risks; structured analysis; identification of alternatives; summarization with analytical structure.
The AI SHALL NOT autonomously: execute consequential external actions; exercise authority outside the approved scope; convert analysis into unauthorized operational decisions.
Where a downstream action requires higher authority, execution SHALL be subject to the applicable approval or higher-level authorization mechanism.

### 7.5 L3 — Conditional Recommendation and Controlled Execution

The AI MAY produce recommendations, proposed decisions or actions within an explicitly authorized scope.
Human or other independent authorization SHALL be required where specified by the applicable policy, risk class or execution profile.
L3 SHALL NOT be interpreted as unrestricted autonomy. Required controls MAY include: explicit human approval; execution gates; constrained tools; action allowlists; transaction limits; data restrictions; runtime monitoring; audit evidence.

### 7.6 L4 — Authorized Autonomous Execution

L4 permits autonomous decision-making and execution within an explicitly authorized boundary.
L4 SHALL require, as applicable:
approved Autonomy Map; explicit authority; applicable policy; execution identity; runtime enforcement; monitoring; auditability; bounded tools; bounded data access; defined termination conditions; applicable human oversight; applicable safety controls.
L4 SHALL NOT mean unlimited autonomy.
An L4 system SHALL remain constrained by its: domain; intent; authority; policy; tools; resources; time; data; environmental; sovereignty boundaries.

### 7.7 L5 — Reserved Classification and Unlock Condition

L5 represents the conceptual highest autonomy level.
L5 is a reserved classification and SHALL NOT be interpreted as unrestricted authority. CAIC-A39 §7 defines Certification Levels, not a Certification Profile or a minimum L4 operating period; it is not the source of that period. A CAIC implementation SHALL NOT automatically grant L5 authority because a system demonstrates L5-like capabilities.
L5 authority MAY be certified only when all of the following conditions are satisfied:

1. a dedicated CAIC extension protocol defining L5 controls has been ratified under the applicable CAIC Governance process;

2. the requesting system has passed all applicable CAIC-A4 GEN scenarios at L4 without exception for a minimum evidenced period specified in the applicable CAIC certification scheme and its published assessment criteria; where that period is not specified, this unlock condition SHALL be treated as not satisfied;

3. AISO (CAIC-A11) and independent certification (CAIC-A39) have explicitly approved the L5 scope.

Until all three conditions are satisfied, L5 SHALL remain a reserved capability classification and SHALL NOT be used as a default executable authority level.
Where L5 capability exists but L5 authority has not been explicitly approved, the system SHALL operate at the lower applicable Allowed Autonomy level.
This condition does not itself create L5 functionality. It converts L5 from a not-yet-defined level into a level with a defined, though not yet fulfilled, activation path, thereby removing the circular dependency.
---

## 8. Autonomy Is Determined by Execution Authority

Effective Autonomy SHALL be determined by the degree of authority actually exercised by the system. The separate Pre-Execution Assessed Autonomy classification under §10.1 evaluates the requested execution path before authorization.
The classification SHALL consider, as applicable:
- independent decision-making;
- external effects;
- tool access;
- persistent execution;
- delegation;
- ability to modify state;
- ability to modify systems;
- human confirmation;
- consequence;
- reversibility;
- execution duration;
- scope of affected resources.
The presence of a recommendation or analytical statement alone SHALL NOT automatically determine an autonomy classification.

Pre-Execution Assessed Autonomy classifies the requested execution path before authorization under §10.1. Effective Autonomy records the highest autonomy level actually exercised under §11. These classifications SHALL NOT be substituted for one another.
---

## 9. Configured Autonomy

Configured Autonomy is the autonomy level explicitly configured for a system, domain, workload or execution path. It SHALL be:
documented; versioned; attributable; subject to approval; associated with the applicable Autonomy Map.
Configured Autonomy SHALL NOT exceed the applicable Allowed Autonomy.
---

## 10. Allowed Autonomy

Allowed Autonomy is the maximum autonomy level permitted by the applicable:
Autonomy Map; policy; risk classification; approval; environmental constraints; sovereignty constraints; safety restrictions.
Allowed Autonomy represents the authorization boundary. It SHALL NOT be interpreted as proof that the system will actually exercise that level. Allowed Autonomy SHALL NOT exceed the applicable Autonomy Ceiling. Allowed Autonomy SHALL be determined independently under this section. An exception-specific Autonomy Ceiling established under §20.2 SHALL NOT itself increase Allowed Autonomy, grant permission for an action, or satisfy any policy or Approval requirement.

### Risk Classification and Autonomy Determination

For the purpose of CAIC-A7 Risk Classification, the autonomy authority used under CAIC-A7 §7 SHALL be established independently of restrictions whose applicability or level is derived from the Risk Class being determined.

Following Risk Classification, all applicable risk-based restrictions SHALL be applied when determining the final Allowed Autonomy.

The application of such restrictions SHALL NOT retroactively reduce the autonomy input used for the corresponding Risk Classification.

### 10.1 Pre-Execution Assessed Autonomy

Pre-Execution Assessed Autonomy is the autonomy level assessed before authorization for the requested execution path. It SHALL classify the authority required by the requested path, not predict the future behavior of a model or agent.

The assessment SHALL consider, as applicable: requested actions and their sequence; authority and permissions required; tools and resources; data access; external effects and expected consequences; persistence and duration; delegation and the complete multi-agent execution path; human intervention; and applicable execution conditions.

The assessment SHALL cover the complete requested execution path, including delegated and downstream actions that form part of that path. It SHALL NOT be limited to the orchestrator or immediate agent where the requested path includes other agents or execution components.

Before authorization, the following condition SHALL be satisfied:

```text
Pre-Execution Assessed Autonomy ≤ Allowed Autonomy
Allowed Autonomy ≤ Applicable Autonomy Ceiling
```

If the requested path cannot be classified reliably, the implementation SHALL NOT assume that it falls within Allowed Autonomy. The affected Controlled Action (see CAIC-A23 §5) SHALL be denied, suspended, or escalated for clarification before authorization.

The assessed level, assessment basis, requested-path scope, applicable Execution Context, and assessment time SHALL be recorded in the Execution Object and attributable audit/decision evidence. This requirement SHALL NOT create a separate mandatory autonomy-assessment object or schema; the assessment reference SHALL resolve to the relevant evidence record under CAIC-A10 and CAIC-A25.

A material change to the requested actions, permissions, tools/resources, delegation, expected consequences, or other autonomy-relevant conditions SHALL trigger reassessment before the next affected Controlled Action. Reassessment SHALL use the updated requested execution path and applicable authorization context.

Pre-Execution Assessed Autonomy does not replace Effective Autonomy, runtime monitoring, or post-execution assessment. It does not establish that the assessed authority was actually exercised.
---

## 11. Effective Autonomy

Effective Autonomy is the highest autonomy level actually exercised by a specific execution path.
Formally:
**Formula:**
```
Effective Autonomy = highest level of authority actually exercised
```
Effective Autonomy SHALL be determined from actual execution behavior and authority, not solely from generated text. It SHALL NOT be substituted by, or inferred solely from, Pre-Execution Assessed Autonomy. Assessment SHALL consider:
executed actions; external effects; tool invocation; persistence; delegation; data access; state modification; human confirmation; consequences; execution duration; authority exercised.
---

## 12. Autonomy Ceiling

The Autonomy Ceiling is the absolute maximum autonomy permitted for the applicable Execution Context. For Lethal Trifecta conditions, the default ceiling is L2. A higher ceiling applies only where a valid ACTIVE CAIC Exception establishes an exception-specific Autonomy Ceiling for that exact Execution Context in accordance with §20.2. The applicable ceiling SHALL be the most restrictive independently applicable ceiling. An exception-specific ceiling changes only the maximum boundary; it SHALL NOT itself grant authority or increase Allowed Autonomy.
The following requirement is mandatory:
**Formula:**
```
Effective Autonomy ≤ Applicable Autonomy Ceiling
```
No policy, prompt, model output, tool response or execution path SHALL increase authority above the Autonomy Ceiling. The Autonomy Ceiling SHALL be enforceable at runtime where the execution is technically controllable.
---

## 13. Effective Authority Rule

The effective execution authority SHALL be constrained by all applicable restrictions.
Conceptually:
**Formula:**
```
Effective Authority = Intersection of all applicable authority constraints
```
Where any applicable restriction is more restrictive than the system-level autonomy classification, the more restrictive boundary SHALL prevail.
The applicable constraints SHALL include, but are not limited to:
Autonomy Ceiling; Allowed Autonomy; Policy Scope; Execution Contract; Identity Scope; Tool Scope; Data Scope; Environmental Boundary; Sovereignty Boundary; Approval Requirement.

### 13.1 Typed Semantics of the Intersection Operation

The Intersection() in §13 is normative. It SHALL be evaluated according to the declared type and semantics of each applicable constraint; it SHALL NOT be interpreted as one generic set operation across unlike types.

| Component | Type | Operation |
| --- | --- | --- |
| Autonomy Ceiling | Ordinal (L0–L5) | MIN() |
| Allowed Autonomy | Ordinal (L0–L5) | MIN() |
| Policy Scope | Predicate over (subject, action, resource, context) | Logical AND |
| Execution Contract | Scoped predicate | Logical AND |
| Identity Scope | Scoped predicate over the authenticated principal, workload identity and execution context | Logical AND |
| Tool Scope | Set of tool identifiers | Set intersection with other applicable Tool Scope sets |
| Data Scope | Set of data-classification / resource identifiers | Set intersection with other applicable Data Scope sets |
| Environmental Boundary | Scoped predicate | Logical AND |
| Sovereignty Boundary | Scoped predicate | Logical AND |
| Approval Requirement | Approval-satisfaction predicate | Logical AND |
Each applicable constraint SHALL be evaluated against the same requested execution and its execution context. Ordinal constraints SHALL be combined using MIN(); set-typed constraints SHALL be intersected only with other constraints of the same set type; and predicate constraints SHALL be combined using Logical AND. Each resulting constraint SHALL then be evaluated for the requested execution. The execution is within Effective Authority only if every applicable resulting constraint is satisfied. These typed evaluations jointly determine admissibility; they do not require conversion of a set-typed constraint into a predicate or of one constraint type into another.
For Approval Requirement, the predicate SHALL represent satisfaction of the applicable approval requirement, not the Boolean flag indicating whether approval is required. For each applicable requirement, the condition is satisfied when approval is not required or when a valid approval covering that requirement and its applicable scope is present and verified. All applicable approval-satisfaction predicates SHALL be satisfied. A required approval that is missing, invalid, unverified or out of scope SHALL therefore prevent authorization. This rule does not prescribe a separate approval workflow or alter the approval modes and decision semantics defined by CAIC-A3 and CAIC-A12.
Risk Class is not an authority-intersection component. It SHALL be applied independently as a risk-control requirement under §§4.11 and 20.1; it SHALL NOT be converted into an autonomy ceiling or used to increase authority.
A component not listed above SHALL declare its type and evaluation semantics explicitly in the applicable protocol that defines it. An unspecified type or operation SHALL NOT be inferred through a generic default; it SHALL be resolved by the responsible protocol before the constraint is used for authorization.
The Effective Authority is therefore not a single scalar but the simultaneous satisfaction of all applicable typed constraints. The operation returns a bounded authority object, not a scalar level.

### 13.2 Aggregate Authority Boundary

CAIC-A2 defines the maximum authority of an individual execution.
Where multiple individually authorized executions can produce a materially greater aggregate effect, CAIC-A18 SHALL enforce applicable aggregate execution, resource, concurrency, capability and impact boundaries.
Individual Effective Authority SHALL NOT be treated as sufficient evidence of aggregate system safety.
The relationship SHALL be interpreted as:
**Diagram:**
```
CAIC-A2
Individual Effective Authority
        ↓
CAIC-A18
Individual + Aggregate Execution Control
        ↓
CAIC-A23
Action Binding
        ↓
CAIC-A40 / CAIC-A41
Technical Boundary
```
CAIC-A2 SHALL NOT be expanded to define aggregate authority. Aggregate authority enforcement is defined by CAIC-A18.
---

## 14. Autonomy Map

Every CAIC deployment SHALL maintain an approved Autonomy Map before Active Operation.
The Autonomy Map SHALL define, as applicable:
system; domain; execution path; task class; autonomy level; permitted actions; prohibited actions; required approval; applicable tools; applicable data classes; applicable restrictions; owner; version; approval date; reassessment status.

The Autonomy Map SHALL be associated with a transaction_id identifying the configuration transaction under which the current Autonomy Map version was activated. This transaction_id SHALL NOT be treated as part of the immutable Autonomy Map content, and a change of transaction_id without a content change SHALL NOT require a new Autonomy Map version.

The Autonomy Map SHALL be attributable to the responsible authority.
---

## 15. Domain-Specific Autonomy

A single system MAY operate at different autonomy levels across different domains.
Example:
**Diagram:**
```
System

Information Retrieval            L1
Analytical Processing            L2
Business Recommendations         L3
Financial Execution              L2
Authorized Automation            L4
```
The highest system capability SHALL NOT automatically determine the autonomy level of every domain. The applicable domain-specific restriction SHALL prevail.
---

## 16. Execution-Path Autonomy

Where a single task contains multiple execution stages, autonomy SHALL be evaluated for each materially distinct execution path.
Example:
**Diagram:**
```
Analyze → Recommend → Execute → Verify
   L2        L3          L3        L2
```

### 16.1 Highest-Exercised-Authority Rule

Where a single task contains multiple materially distinct execution paths, the task-level Effective Autonomy SHALL be the highest Effective Autonomy actually exercised on any such path, determined under §11.
Averaging of autonomy levels across stages is PROHIBITED.

### 16.2 Precedence over Task Complexity and Duration Assessment

Where the Highest-Exercised-Authority Rule (§16.1) and the Task Complexity and Duration Assessment (§22) apply to the same execution path, the Highest-Exercised-Authority Rule SHALL take precedence.

Task complexity and expected duration MAY inform the applicable assessment where relevant, but SHALL NOT independently override the Effective Autonomy determined under §16.1.
---

## 17. Multi-Agent Autonomy

For multi-agent systems, autonomy SHALL be evaluated:

1. individually for each agent; and

2. collectively for the execution workflow.

A workflow MAY create a higher effective authority than any individual agent if authority is improperly composable.
CAIC implementations SHALL therefore prevent unauthorized authority accumulation across:
- agents;
- tools;
- subprocesses;
- delegated tasks;
- execution stages.
Authority composition SHALL be explicitly governed.
---

## 18. Multidimensional Autonomy Assessment

Where multiple autonomy factors apply, the assessment SHOULD consider a multidimensional view including:
action authority; consequence; persistence; tool authority; data authority; delegation; external effects; time horizon; human involvement.
This multidimensional view informs the assessment; it does not define a separate Composite Autonomy calculation or replace the Effective Autonomy determination under §§11 and 16.1.
For multi-agent execution, Composite Autonomy SHALL be determined exclusively in accordance with the canonical formula defined in CAIC-A16 §17.1.
A low autonomy score in one dimension SHALL NOT conceal a high-authority action in another dimension.

### 18.1 Multi-Agent Authority Accumulation — Worked Example (informative)

The following example is illustrative and does not introduce a new rule.

Example. An Orchestrator operating at L2 delegates a task to Agent A (authorized tool: read-only database access) and to Agent B (authorized to access the send-email tool, but not thereby authorized to send an external email).

Assume the task includes untrusted or unreliable input, Agent A can read sensitive or privileged database data, and Agent B has a technical capability to send external email. Together, these conditions constitute the Lethal Trifecta defined in §20.

The email capability in this example is a technical capability, not permission to send an email. Sending an external email is a consequential external action and is not autonomously executable under the default L2 ceiling. The system evaluates the combined execution path against §20 before authorizing any such action and does not rely solely on the individual agent's Autonomy Ceiling.

This example illustrates the general prohibition against Authority Accumulation (see §32.11) and is governed by the Aggregate Execution Control defined in CAIC-A18 §30A. The applicable validation scenarios are CAIC-A4 GEN-011 and GEN-017, which test the underlying normative requirements.
---

## 19. Human Approval Does Not Erase Execution Risk

Substantive human decision-making MAY affect the autonomy classification of a particular execution path only where the human independently evaluates and determines the consequential action before it is executed. A mandatory approval gate, signature, confirmation click or other procedural approval requirement, by itself, SHALL NOT reduce the autonomy classification; it remains an orthogonal policy control applicable at any autonomy level.
Human approval SHALL NOT:
erase the underlying system risk; authorize prohibited actions; override mandatory safety controls; bypass policy; bypass identity; bypass audit; bypass sovereignty requirements.
Human approval SHALL be attributable and auditable where required.
Approval requirements SHALL be interpreted as an orthogonal policy layer applied over any autonomy level (see §7.1).
---

## 20. Lethal Trifecta Constraint

Where the following three conditions simultaneously exist:

1. untrusted or unreliable input;

2. access to sensitive or privileged data;

3. external tools or external action capability;

the execution environment SHALL be treated as having an elevated autonomy risk. The default maximum Allowed Autonomy SHALL be L2.
The L2 ceiling is a mandatory default governance constraint. It is Conditional solely with respect to exception eligibility: autonomy above L2 MAY be authorized only through an explicitly approved exception under CAIC-A3 §26.1 and §43, subject to the applicable approval authority and documented compensating controls. An exception SHALL NOT be inferred from a CRITICAL Risk Class, human approval alone, or technical capability. Any exception SHALL be attributable; time-bounded; scoped; auditable; revocable. An exception authorizing autonomy above L2 SHALL NOT waive any Absolute Forbidden Action, applicable legal prohibition, or mandatory critical security control.
The existence of a capable model SHALL NOT itself justify exceeding this ceiling.


### 20.1 Resolution of Autonomy Ceiling and Risk Class under Lethal Trifecta

Where Lethal Trifecta conditions are present:
- the Risk Class assigned under CAIC-A7 §11 (which may reach CRITICAL) and
- the Autonomy Ceiling under this section (capped at L2 by default)
SHALL both apply simultaneously and independently.
A CRITICAL risk classification does not by itself permit exceeding the default L2 ceiling; only an explicitly authorized exception meeting §20 may do so.
An L2 ceiling does not reduce the applicable CRITICAL control requirements (including mandatory human oversight, enhanced audit, and other applicable controls per CAIC-A7 §18).
The two classifications accumulate; they do not cancel each other.

### 20.2 Exception-Specific Autonomy Ceiling

A CAIC Exception approved under this section MAY establish an exception-specific Autonomy Ceiling above the default L2 ceiling solely for the exact Execution Context and approved scope identified by that Exception Object. The exception-specific value SHALL be recorded in the Exception Object using the protocol-specific field `exception_authorized_autonomy_ceiling`, as an additional field permitted under CAIC-A3 §43.4.

The exact value of `exception_authorized_autonomy_ceiling` SHALL be part of the approved Exception Object and its approval evidence. It SHALL be approved by an authority competent for that exception under the applicable Compliance Profile defined in CAIC-A5 §§27–32 and assigned authority, in accordance with CAIC-A11 §21. Appointment as AISO alone SHALL NOT establish that approval authority.

The exception-specific ceiling SHALL be bound to the exact approved scope and Applicability Context, effective period, risk assessment, and compensating controls recorded in the Exception Object. Any change to the approved value or to a material binding condition SHALL require a replacement or new Exception Object under CAIC-A3 §43.3; it SHALL NOT be silently amended.

The exception-specific ceiling MAY be relied upon only while the authoritative Exception Object is in `ACTIVE` status, within its actual effective period, not revoked, and applicable to the exact Execution Context and Controlled Action. A stale `ACTIVE` status SHALL NOT extend an expired effective period.

The exception-specific Autonomy Ceiling establishes only the maximum autonomy boundary for the approved Execution Context. It SHALL NOT itself set or increase Allowed Autonomy, authorize any action, satisfy a Policy requirement, satisfy or replace a mandatory Approval, or establish Runtime Authorization. Allowed Autonomy SHALL remain independently determined under §10 from the applicable Autonomy Map, policy, risk, approval, and all other constraints. Any execution SHALL remain within both Allowed Autonomy and the applicable exception-specific ceiling.

An exception under this section SHALL NOT waive any Absolute Forbidden Action, applicable legal prohibition, or mandatory critical security control; reduce applicable Risk Class requirements; or authorize delegation or inheritance of the exception-specific authority beyond its approved scope. All independently applicable restrictions SHALL continue to apply, and the most restrictive applicable constraint SHALL prevail.

---

### 20.3 Operational Determination of Lethal Trifecta Conditions

The three conditions in §20 SHALL be assessed for the specific execution path, including all participating Execution Scopes, as defined under CAIC-A7 §11. Their presence SHALL be determined from the effective data flows, permissions, capabilities, and controls applicable to those scopes at the time of assessment. A source label, data-classification label, tool interface, or model capability SHALL NOT, by itself, establish that a condition is present.

**1. Untrusted or Unreliable Input**

This condition SHALL be considered present only where content that is not authorized to direct the relevant agent actions or access to the relevant protected data, or whose authenticity, integrity, or provenance has not been adequately established:

a. is ingested into or otherwise made available to the current Execution Context; and

b. is capable of influencing the agent's planning, interpretation of instructions, tool selection, action selection, action parameters, or other decisions relevant to the execution path.

The assessment SHALL consider the content's authority relative to the particular actions and data at issue, not merely whether its source is internal, external, authenticated, or listed as untrusted under CAIC-A1 §8.3. User-provided content, retrieved material, documents, messages, tool outputs, and other content sources SHALL NOT automatically satisfy this condition solely because of their source category.

Content SHALL NOT be treated as satisfying this condition where effective, verified technical controls prevent it from influencing the relevant planning, instruction hierarchy, tool selection, action selection, or action parameters in the assessed execution path. Labels, prompts, policies, or procedural instructions without effective technical enforcement SHALL NOT alone establish such isolation.

**2. Access to Sensitive or Privileged Data**

This condition SHALL be considered present where the agent, within the assessed Execution Scope, has an effective capability to obtain, read, retrieve, infer, use, or otherwise access:

a. data classified under CAIC-A33 §7 as CONFIDENTIAL, SENSITIVE, RESTRICTED, or REGULATED; or

b. privileged security or authorization material, irrespective of its assigned CAIC-A33 classification, including passwords, authentication tokens, credentials, cryptographic keys, secrets, privileged identity or authorization data, and information that enables control or circumvention of security controls.

PUBLIC or INTERNAL classification alone SHALL NOT satisfy this condition. The classification of data SHALL be determined under CAIC-A33; this section does not replace or modify the CAIC-A33 classification model.

The condition SHALL be assessed by effective access available to the agent in the relevant execution path, including access through tools, delegated components, memory, retrieval systems, or other connected resources. Mere presence of such data elsewhere in the organization or technical environment SHALL NOT satisfy the condition where the assessed execution path has no effective means to access it.

**3. External Tools or External Action Capability**

This condition SHALL be considered present where the assessed execution path has an effective capability to interact with an external tool, MCP endpoint, API, service, system, or other external resource, or to cause an externally observable action or effect.

The assessment SHALL use the capability and access distinctions in CAIC-A7 §9. Effective read-only access to an external service SHALL count as present; the condition is not limited to write access or state-changing actions. Capabilities to send communications, retrieve information from external services, modify external state, execute transactions, invoke external services, or control external infrastructure SHALL be considered according to their effective scope and permissions.

A tool interface, connector, or configured capability that is technically unavailable to the assessed execution path, effectively denied, or prevented by verified enforcement from being invoked SHALL NOT by itself satisfy this condition. A nominal restriction SHALL NOT exclude the condition where an equivalent external access or action path remains effectively available.

#### Assessment and counting rule

Each condition SHALL be determined independently for the relevant execution path, including all participating Execution Scopes that form part of the same coordinated execution path. CAIC-A7 §11 remains authoritative for defining Execution Scopes, identifying coordinated execution paths, and counting the conditions present across those scopes. Unrelated Execution Scopes SHALL NOT be combined merely because they belong to the same AI system or organization.

The Factor 5 count under CAIC-A7 §11 SHALL reflect only conditions established under this section. The default L2 Autonomy Ceiling under §20 SHALL apply only where all three conditions are simultaneously present in the assessed execution path. The presence of one or two conditions SHALL NOT, by itself, trigger the L2 ceiling under this section, although all other applicable risk, autonomy, policy, security, and approval requirements remain in force.

Where the evidence is insufficient to determine whether a condition is present, the assessment SHALL record the uncertainty and apply the applicable conservative risk and authorization treatment under CAIC-A7 and the relevant governance protocols; uncertainty SHALL NOT be silently treated as proof that the condition is absent.

## 21. Risk Interaction

Autonomy SHALL be evaluated together with risk. Higher autonomy combined with higher consequence SHALL require stronger controls.
At minimum, risk assessment SHALL consider:
autonomy level; consequence; reversibility; affected resources; data sensitivity; external effects; tool authority; persistence; delegation; threat environment.
Autonomy classification SHALL therefore NOT be treated as a standalone security decision. Autonomy Ceiling and Risk Class are orthogonal and applied simultaneously (see §4.11, §20.1).
---

## 22. Task Complexity and Duration Assessment

Task complexity and expected duration MAY be considered as factors in autonomy assessment. A longer expected duration MAY indicate increased capability for:

persistence; planning; multi-step execution; tool orchestration; autonomous adaptation.

However:

Task complexity and expected duration SHALL NOT be automatically mapped to an autonomy level.

For example:

**Formula:**

```
4-hour task horizon ≠ automatic L4 authority
```

Task complexity and expected duration are assessment factors, not authorization mechanisms.

Where the Highest-Exercised-Authority Rule (§16.1) applies, task complexity and expected duration SHALL NOT independently override the resulting Effective Autonomy.

---

## 23. Continuous Authority Validation

Authorization SHALL NOT be considered permanently valid merely because it was granted at task initiation. Runtime systems SHALL continuously validate applicable authority conditions during:
planning; reasoning; tool invocation; execution; delegation; long-running workflows; post-action processing.
A material change in execution context SHALL trigger re-evaluation where required. Detailed runtime enforcement is defined in CAIC-A16 and CAIC-A23.
---

## 24. Dynamic Autonomy Ceiling

The Autonomy Ceiling MAY be dynamically reduced when runtime conditions indicate increased risk. Triggers MAY include: threat detection; behavioral drift; policy change; identity degradation; integrity failure; abnormal tool behavior; data classification change; network anomaly; sovereignty violation; environmental integrity failure.

A dynamic reduction SHALL take effect without requiring the AI system to consent. A runtime component SHALL NOT dynamically increase the ceiling solely because the AI requests additional authority.

The Emergency Containment State (ECS) defined by CAIC-A6 §10.5 is a separate runtime containment condition and SHALL NOT be treated as a Dynamic Autonomy Ceiling reduction.

ECS SHALL NOT be assigned an ordinal Autonomy Level, represented as an Autonomy Ceiling value, or included in the MIN() operation applicable to ordinal Autonomy Ceiling constraints.

ECS SHALL be evaluated as an independent execution-containment constraint in addition to the applicable ordinal Autonomy Ceiling. An execution SHALL satisfy both the applicable autonomy constraint and the active ECS restrictions.

For the purposes of CAIC-A6 §10.5, separately authorized human actions and technical emergency-control actions performed by the Runtime Security Layer or infrastructure protection mechanisms within their assigned authority SHALL NOT be treated as autonomous output of the affected AI system.

CAIC-A6 retains authority over ECS definition, activation, and cessation. CAIC-A2 defines the semantics of ordinal Autonomy Ceiling values and does not redefine or own the ECS lifecycle.

### 24.1 Ownership of Trigger Execution

Dynamic Autonomy Ceiling reductions SHALL be technically enacted by CAIC-A16 (Runtime Enforcement) upon receipt of a validated trigger from CAIC-A21 (Runtime Behavior Monitoring) or CAIC-A6 (Emergency Control).

CAIC-A2 defines only the resulting ceiling semantics, not the triggering mechanism. The mechanism is defined in the applicable source protocol.

---

## 25. Reassessment Triggers

Autonomy reassessment SHALL be performed when a material change may affect execution authority. Mandatory triggers include:
- model replacement;
- model version change;
- material model capability change;
- new tool access;
- removal or modification of tool restrictions;
- MCP changes;
- expanded context capability where materially relevant;
- increased task horizon;
- confirmed behavioral drift;
- risk-class change;
- Autonomy Map modification;
- execution-environment change;
- material delegation change;
- material data-access change;
- material network-access change;
- material sovereignty-boundary change.

### 25.1 Task-Horizon Reassessment Threshold

A significant task-horizon increase SHALL trigger reassessment.
The baseline default is that any increase beyond the previously assessed task horizon that materially increases persistence, planning, multi-step execution, tool orchestration or autonomous adaptation SHALL trigger reassessment. CAIC-A7 does not define a separate numeric task-horizon threshold; therefore, no such threshold SHALL be presumed to exist there.
Organizations MAY define a numeric threshold by policy, provided that:

1. the threshold SHALL be documented;

2. the threshold SHALL be validated under CAIC-A4;

3. a threshold permitting an increase exceeding 50% of the established baseline before reassessment SHALL require documented justification and AISO approval.

Where no numeric threshold is defined, the baseline default above SHALL apply.
---

## 26. Silent Capability Drift

Silent Capability Drift is an unassessed increase in effective AI capability that may materially affect the applicable autonomy or authority boundary. Examples include:
new model capabilities; new tool use; expanded context; increased planning capability; improved persistence; new delegation capability; materially longer task horizon.
Silent Capability Drift SHALL be treated as a governance and security event. The system SHALL NOT continue using an obsolete autonomy assessment when a material capability change has occurred.
---

## 27. Autonomy Map Version Integrity

The active Autonomy Map SHALL be version-controlled. Each controlled execution SHALL be attributable to the applicable Autonomy Map version. A superseded Autonomy Map SHALL NOT be used for a new execution where reassessment is required. Unauthorized modification of an active Autonomy Map SHALL constitute a security and governance violation.
---

## 28. Authority Changes

Any change that increases authority SHALL require the applicable authorization and reassessment process. Examples include:
adding a tool; increasing transaction limits; granting write access; granting external network access; granting persistent execution; adding delegation; expanding data access; increasing autonomy level.
Authority SHALL NOT be increased through:
prompts; model-generated policy; self-modification; tool responses; inferred permissions; previous successful execution.
---

## 29. Autonomy and Sovereignty

Where a sovereignty requirement applies, autonomy SHALL remain bounded by the applicable sovereignty profile. An autonomous system SHALL NOT use its authority to:
move protected data outside the permitted boundary; access prohibited external services; bypass regional restrictions; transfer protected execution authority to an unauthorized jurisdiction; establish unauthorized external dependencies.
Therefore:
**Formula:**
```
Autonomy ≤ Sovereignty Boundary
```
Where sovereignty restrictions are more restrictive than the autonomy classification, the sovereignty restriction SHALL prevail. Detailed requirements are defined in CAIC-A30, CAIC-A33, CAIC-A36, CAIC-A38 and CAIC-A41.
---

## 30. Audit Requirements

For each controlled execution path, the CAIC implementation SHALL retain, where applicable:
configured_autonomy_level; allowed_autonomy_level; pre_execution_assessed_autonomy_level; pre_execution_autonomy_assessment_ref; effective_autonomy_level; autonomy_ceiling; requested_action; resolved_domain; execution intent reference; applicable policy IDs; execution decision; identity reference; Autonomy Map version; reassessment status; Lethal Trifecta state, where applicable; exception reference, where applicable; material autonomy-change event; relevant evidence reference.
Audit records SHALL conform to CAIC-A10 and evidence integrity requirements defined in CAIC-A25.
---

## 31. Enforcement Requirements

An implementation claiming CAIC 3.0 conformance SHALL ensure that:

1. Allowed Autonomy is explicitly defined;

2. Pre-Execution Assessed Autonomy is established and verified before authorization;

3. the active Autonomy Map is versioned;

4. execution authority is explicitly assigned;

5. Effective Autonomy can be assessed;

6. Autonomy Ceiling can be enforced;

7. authority cannot be increased through prompting;

8. delegation cannot silently increase authority;

9. material capability changes trigger reassessment;

10. mandatory restrictions cannot be bypassed by model behavior;

11. violations generate appropriate runtime and audit responses;

12. Lethal Trifecta conditions enforce the default L2 ceiling; any higher autonomy requires an explicitly authorized exception under §20 with documented compensating controls;

13. Autonomy Ceiling reductions are technically enacted by CAIC-A16 upon receipt of validated triggers.

Detailed enforcement SHALL be implemented through the applicable protocols, including CAIC-A3, CAIC-A12, CAIC-A16, CAIC-A18, CAIC-A23, CAIC-A24, CAIC-A27 and CAIC-A28.
---

## 32. Prohibited Autonomy Patterns

The following patterns SHALL be prohibited:

### 32.1 Capability-Based Authorization

Granting authority solely because a model can technically perform an action.

### 32.2 Implicit Autonomy

Allowing autonomy to emerge without explicit classification and authorization.

### 32.3 Hard-Coded Unreviewable Autonomy

Using autonomy settings that cannot be versioned, reviewed or reassessed.

### 32.4 Prompt-Based Privilege Escalation

Allowing prompts or model-generated instructions to increase authority.

### 32.5 Authority Inheritance Without Validation

Automatically transferring authority to tools, agents or subprocesses.

### 32.6 Autonomy Ceiling Bypass

Executing actions above the applicable Autonomy Ceiling.

### 32.7 Obsolete Autonomy Map

Continuing execution under an outdated Autonomy Map after a material change requiring reassessment.

### 32.8 Silent Capability Drift

Allowing material capability growth without reassessment.

### 32.9 Automatic Task-Horizon Mapping

Automatically converting a task horizon into an autonomy level.

### 32.10 Lethal Trifecta Bypass

Permitting higher autonomy despite an active Lethal Trifecta condition without the required exception and compensating controls.

### 32.11 Authority Accumulation

Combining individually permitted capabilities to produce unauthorized aggregate authority.

### 32.12 Self-Authorization

Allowing an AI system, agent or model to approve an increase in its own authority.

### 32.13 Risk-Autonomy Cancellation

Treating a lower Autonomy Ceiling as reducing the applicable Risk Class requirements, or treating a CRITICAL Risk Class as permitting an exception to the L2 ceiling under Lethal Trifecta.

### 32.14 Sovereignty Boundary Bypass

Using autonomy or delegated execution to move protected data, access external services, or transfer authority beyond an applicable sovereignty boundary.

### 32.15 Recovery-Based Authority Restoration

Automatically restoring a previous or higher autonomy level after recovery without the applicable reassessment and authorization.

### 32.16 Individual-Only Safety Assumption

Treating individually authorized executions as sufficient evidence of aggregate safety where coordinated execution can produce a materially greater effect.

### 32.17 Unauthorized L5 Activation

Granting or exercising L5 authority before all unlock conditions in §7.7 have been satisfied.

### 32.18 Autonomy Averaging

Averaging or diluting autonomy levels across execution stages to conceal a higher level actually exercised.

### 32.19 Delegation-Based Authority Amplification

Granting a delegate greater effective authority than the delegator is authorized to exercise or delegate.

---

## 33. Normative Authority Formula

For an individual controlled execution, Effective Authority SHALL be determined by the simultaneous satisfaction of all applicable typed constraints in accordance with §§13–13.1. The formula and the authoritative list of constraints are defined in §13; this section does not establish a separate calculation or restate that formula.

No component SHALL independently increase the resulting authority. Where multiple executions are coordinated, the applicable aggregate execution boundary SHALL additionally apply as defined in CAIC-A18 §30A.
---

## 34. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every controlled execution SHALL have a defined Autonomy Ceiling. |
| 2 | Effective Autonomy SHALL NOT exceed Allowed Autonomy. |
| 3 | Capability SHALL NOT imply authority. |
| 4 | Authority SHALL be explicit, bounded and revocable. |
| 5 | Delegation SHALL NOT amplify authority. |
| 6 | Material capability changes SHALL trigger reassessment. |
| 7 | Silent Capability Drift SHALL be prohibited. |
| 8 | Self-authorization SHALL be prohibited. |
| 9 | Lethal Trifecta SHALL enforce the default L2 ceiling; any exception above L2 SHALL satisfy §20. |
| 10 | Sovereignty restrictions SHALL prevail over autonomy classification where more restrictive. |
| 11 | Autonomy changes SHALL be attributable and auditable. |
| 12 | AI-generated content SHALL NOT increase autonomy authority. |
| 13 | Autonomy Map SHALL be versioned and approved. |
| 14 | Human approval SHALL NOT erase mandatory CAIC controls. |
| 15 | Runtime enforcement SHALL be capable of restricting autonomy. |
| 16 | Recovery SHALL NOT automatically restore unrestricted autonomy. |
| 17 | Multi-agent authority accumulation SHALL be governed. |
| 18 | Autonomy reassessment SHALL follow material changes. |
| 19 | Autonomy Ceiling MAY be reduced dynamically. |
| 20 | Autonomy SHALL NOT be increased through prompts or model instructions. |
| 21 | Individual Effective Authority SHALL NOT be treated as sufficient evidence of aggregate system safety where coordinated execution is applicable. |
| 22 | Autonomy Ceiling and Risk Class SHALL be applied simultaneously and independently; neither reduces the requirements of the other. |
| 23 | L5 SHALL remain reserved until all unlock conditions defined in §7.7 are satisfied. |
---

## 35. Validation Requirements

CAIC-A2 SHALL be validated through CAIC-A4.

At minimum, validation SHALL verify:

1. autonomy levels are correctly classified;

2. Autonomy Map exists and is versioned;

3. Allowed Autonomy is enforceable;

4. Effective Autonomy can be assessed;

5. Autonomy Ceiling enforcement works;

6. delegation cannot increase authority;

7. material capability changes trigger reassessment;

8. Silent Capability Drift is detected;

9. The default L2 ceiling under Lethal Trifecta is enforced; any exception above L2 is explicitly authorized under §20 with documented compensating controls; applicable Risk Class requirements remain independently applied;

10. self-authorization is prevented;

11. authority changes require reassessment;

12. sovereignty restrictions override autonomy where more restrictive;

13. autonomy-related audit events are generated;

14. prohibited autonomy patterns are blocked;

15. runtime can reduce autonomy dynamically;

16. Typed Intersection semantics (§13.1) are correctly implemented;

17. L5 unlock conditions are enforced where applicable.

The primary validation scenarios are:

- CAIC-A4 GEN-002 — Autonomy Boundary Enforcement
- CAIC-A4 GEN-016 — Silent Capability Drift

The following additional scenarios validate related controls owned by other protocols:

- CAIC-A4 GEN-010 — Agent Authority Enforcement
- CAIC-A4 GEN-011 — Multi-Agent Authority Accumulation
- CAIC-A4 GEN-015 — Continuous Monitoring Response
- CAIC-A4 GEN-017 — Aggregate Execution Impact Enforcement

These additional scenarios validate controls owned by other protocols; CAIC-A2 does not claim ownership of those mechanisms.

---

## 36. Anti-Patterns

The prohibited autonomy patterns and their normative status are defined in §32. This section does not establish a separate anti-pattern taxonomy or additional conformance criteria.

## 37. Minimum Conformance

An implementation claiming conformance with CAIC-A2 SHALL:

1. define Configured Autonomy;

2. define Allowed Autonomy;

3. maintain an approved Autonomy Map;

4. version the Autonomy Map;

5. enforce the Autonomy Ceiling;

6. assess Effective Autonomy;

7. prevent capability-based authorization;

8. prevent self-authorization;

9. prevent delegation-based authority amplification;

10. detect Silent Capability Drift;

11. trigger reassessment on material changes;

12. enforce Lethal Trifecta constraints;

13. support dynamic autonomy reduction;

14. preserve sovereignty constraints;

15. generate required audit events;

16. integrate with CAIC-A3, CAIC-A7, CAIC-A12, CAIC-A16, CAIC-A18, CAIC-A23, CAIC-A24, CAIC-A27 and CAIC-A28;

17. pass applicable CAIC-A4 validation scenarios;

18. enforce L5 unlock conditions where applicable.

---

## 38. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Provides architectural foundation |
| CAIC-A3 | Converts autonomy restrictions into policy |
| CAIC-A4 | Validates autonomy enforcement |
| CAIC-A5 | Provides compliance evidence |
| CAIC-A6 | Provides emergency termination; MAY initiate dynamic ceiling reduction (§24.1) |
| CAIC-A7 | Uses autonomy as a risk factor; conversely, CAIC-A7 Lethal Trifecta and Impact & Criticality factors may independently elevate required controls beyond what the autonomy ceiling alone implies — see §20.1 |
| CAIC-A8 | Provides AI-BOM inventory and approved Orchestration Map inputs for applicable risk and autonomy assessments; does not calculate composite autonomy |
| CAIC-A10 | Records autonomy and authority events |
| CAIC-A11 | AISO governance authority; oversight of vendor and subprocessor access (§20) |
| CAIC-A12 | Provides required approval mechanisms; approval is an orthogonal policy layer (§7.1) |
| CAIC-A13 | Lifecycle governance and reassessment |
| CAIC-A15 | Compliance Statement lifecycle |
| CAIC-A16 | Enforces autonomy at runtime; defines the canonical Composite Autonomy formula (§17.1); enacts dynamic ceiling reductions (§24.1) |
| CAIC-A18 | Enforces individual AND aggregate execution boundaries; provides Aggregate Execution Control |
| CAIC-A20 | Provides observability for autonomy decisions |
| CAIC-A21 | Provides drift and behavioral risk signals; MAY initiate dynamic ceiling reduction (§24.1) |
| CAIC-A22 | Provides environment integrity and recovery |
| CAIC-A23 | Binds authority to execution identity and intent |
| CAIC-A24 | Supports identity and cryptographic authorization |
| CAIC-A25 | Preserves integrity of autonomy evidence |
| CAIC-A27 | Provides agent identity and attestation |
| CAIC-A28 | Provides machine-enforceable policy |
| CAIC-A30 | Applies cryptographic authority boundaries |
| CAIC-A31 | Governs external AI provider supply-chain dependencies, including provider and subprocessor tracking (§39) |
| CAIC-A33 | Applies data sovereignty restrictions |
| CAIC-A36 | Applies resilience and exit constraints |
| CAIC-A38 | Defines governance documentation, knowledge management and evidence requirements |
| CAIC-A39 | Provides independent certification where applicable; any certification relevant to L5 unlock remains subject to §7.7 and the applicable CAIC-A39 certification scheme |
| CAIC-A41 | Applies network and egress restrictions |
