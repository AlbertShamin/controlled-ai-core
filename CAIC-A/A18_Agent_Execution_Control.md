# CAIC-A18 — Agent Execution Control

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the mandatory technical controls for the execution of AI agents.
CAIC-A18 ensures controlled execution of agentic workloads by limiting:
execution loops;
wall-clock execution time;
session lifetime;
tool invocations;
capabilities;
resource consumption;
privilege scope;
autonomy;
delegation;
inter-agent authority;
execution impact;
persistence;
concurrent activity.
CAIC-A18 also ensures:
prevention of privilege escalation;
prevention of capability expansion;
isolation of agent sessions;
control of delegation;
control of multi-agent execution;
detection of Shadow Agents;
safe termination of execution;
continuous verification of execution limits;
auditability;
integration with CAIC-A16 Runtime Security Layer;
integration with CAIC-A21 Runtime Behavior Monitoring;
prevention and detection of excessive agency and unbounded consumption.
The key principle is:
An agent cannot execute longer, wider, more powerfully, or with greater impact than explicitly permitted by its execution authority and established CAIC budgets.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| Agent Execution Authority | The bounded authority defined in §5. |
| Agent Action Scope | The structured scope defined in §6. |
| Capability Budget | The formal capability limitation defined in §14. |
| Resource Budget | The resource limitation defined in §25. |
| Aggregate Authority Boundary | The maximum combined authority—permitted actions, capabilities, permissions and delegated scope—available to a coordinated set of executions within one orchestration/governance boundary. |
| Aggregate Authorization Boundary | The maximum aggregate execution envelope authorized for a coordinated set of executions, including applicable resource consumption, concurrency, capability-use and execution-impact limits; it SHALL remain within the Aggregate Authority Boundary. |
| Aggregate Execution Control | The technical constraints applied to coordinated agents, sub-agents, and workflows to enforce both the Aggregate Authority Boundary and the Aggregate Authorization Boundary. |
| Aggregate Execution Impact | The measurable cumulative effect of coordinated execution by multiple agents or workflows, which SHALL remain within the applicable Aggregate Authorization Boundary and, in all cases, within the Aggregate Authority Boundary. |
| Aggregate Resource Abuse | Prohibited aggregate resource use by multiple agents or workflows that exceeds applicable aggregate limits. |
| Aggregate External Impact | The cumulative external effect of coordinated execution, limited by the Aggregate Authorization Boundary. |
| Coordinated Multi-Agent Attack Chain | A sequence of coordinated actions by multiple agents that produces a security-relevant effect. |
| Trust Laundering | The prohibited practice defined in §21. |
| Shadow Agent | An agent outside the governance/identity/registry architecture (§34). |

## 2. Scope

CAIC-A18 applies to:
AI agents;
autonomous agents;
semi-autonomous agents;
background agents;
persistent agents;
scheduled agents;
workflow agents;
coding agents;
research agents;
browser agents;
tool-using agents;
MCP-enabled agents;
multi-agent systems;
orchestrators;
sub-agents;
delegated AI workloads.
CAIC-A18 applies regardless of deployment model:
cloud;
SaaS;
enterprise;
private cloud;
on-premise;
edge;
hybrid;
air-gapped;
sovereign;
local AI deployment.
Local or air-gapped placement does not exempt the system from CAIC-A18.

## 3. Architectural Role

CAIC-A18 is the specialized agent execution control layer. It enforces agent-level execution limits and individual and aggregate execution boundaries within the authority and controls established by the other applicable CAIC protocols.

Protocol responsibilities are distinct and complementary:
CAIC-A2 defines autonomy and execution authority.
CAIC-A3 and CAIC-A28 define policy and policy-as-code.
CAIC-A7 classifies risk.
CAIC-A11 establishes governance authority.
CAIC-A12 governs approval gates.
CAIC-A16 provides central runtime security enforcement.
CAIC-A17 governs MCP and tool security.
CAIC-A18 enforces agent execution limits, delegation boundaries, autonomy ceilings, and aggregate execution controls.
CAIC-A19 governs RAG security.
CAIC-A21 monitors runtime behavior.
CAIC-A23 governs execution binding.
CAIC-A27 governs agent identity and attestation.
CAIC-A40 and CAIC-A41 enforce execution-environment isolation and network boundaries.

These controls interact at their applicable decision and enforcement points; this list does not prescribe a universal serial execution pipeline. CAIC-A18 SHALL NOT replace or bypass any of these protocols.

CAIC-A18 SHALL enforce the Aggregate Authority Boundary and the Aggregate Authorization Boundary in addition to the individual authority boundaries established by CAIC-A2.

The Aggregate Authority Boundary limits the combined actions, capabilities, permissions and delegated scope that coordinated executions may exercise. The Aggregate Authorization Boundary limits the aggregate execution envelope authorized within that authority, including applicable resource consumption, concurrency, capability use and execution impact.

The Aggregate Authorization Boundary SHALL NOT grant, imply or expand any action, capability, permission or delegated scope beyond the Aggregate Authority Boundary. Both boundaries SHALL be satisfied; compliance with one SHALL NOT establish compliance with the other. Aggregate Execution Impact SHALL be evaluated against the applicable Aggregate Authorization Boundary and SHALL remain within the Aggregate Authority Boundary. Individual authorization SHALL NOT be treated as sufficient evidence of aggregate safety.

The relationship between individual and aggregate authority is:
```text
CAIC-A2
Individual Effective Authority
        ↓
CAIC-A18
Individual + Aggregate Execution Control
```

This is a functional responsibility relationship, not a required sequence of protocol execution stages.

## 4. Fundamental Principles

The following principles SHALL apply:
Bounded Execution — Agent execution must have enforceable limits.
No Self-Escalation — An agent cannot increase its own authority.
No Inherited Privilege Escalation — Child authority is bounded by parent delegation.
No Unbounded Consumption — Resource consumption is bounded by budgets.
No Autonomy Escalation — Effective autonomy never exceeds permitted autonomy.
No Authorization Reuse — Expired/revoked/foreign sessions are invalid.
No Authorization Carryover — a successful execution SHALL NOT by itself grant permission for a subsequent execution.
No Post-Termination Execution — Terminated agents do not continue.
No Trust Laundering — Delegation does not increase trust.
No Hidden Execution — Every controlled agent action remains traceable.
Fail-Secure — Unknown mandatory execution state results in blocking.
Capability Budget Required — L3/L4 agents must have defined budgets.
Resource Budget Required — L3/L4 agents must have defined budgets.
No Aggregate Escalation — Individually authorized agents SHALL NOT be treated as automatically safe in aggregate.

## 5. Agent Execution Authority

Each agent SHALL have an explicitly defined execution authority.
It SHALL be bounded by:
```text
Governance Authority
 ↓
Policy Authority
 ↓
Agent Authority
 ↓
Execution Scope
```
Agent authority SHALL NOT exceed the authority provided by CAIC governance and policy layers.
An agent SHALL NOT independently:
change its autonomy level;
expand its capabilities;
change its Privilege Scope;
change its Resource Budget;
change its Session TTL;
grant itself new tools;
grant itself new credentials;
change security policy;
create a more privileged sub-agent.

## 6. Authorized Action Scope

Each agent SHALL have:
Agent Action Scope
At minimum, scope SHALL define:
agent_id;
max_autonomy_level;
allowed actions;
allowed tools;
authorised MCP servers;
allowed data classifications;
allowed domains;
forbidden actions;
maximum execution duration;
maximum session lifetime;
maximum tool invocations;
delegation permissions;
delegation depth;
maximum operational impact;
applicable human-oversight requirements.
An action outside scope:
BLOCK

## 7. Sources of Authority

Agent execution authority is formed from applicable requirements:
CAIC-A2 — Autonomy Classification & Execution Profiles;
CAIC-A3 — Policy Architecture;
CAIC-A7 — Risk Classification;
CAIC-A11 — AISO;
CAIC-A12 — Approval Gates;
CAIC-A16 — Runtime Security Layer;
CAIC-A17 — MCP Security Gateway;
CAIC-A23 — Execution Model & Action Binding;
CAIC-A27 — Agent Identity & Attestation.
CAIC-A18 SHALL enforce the resulting execution boundaries.
CAIC-A18 SHALL NOT independently grant authority.
CAIC-A18 SHALL enforce aggregate execution boundaries in addition to individual authority boundaries established by CAIC-A2.
Aggregate execution authority SHALL remain bounded by applicable governance, policy, identity and execution constraints.

## 8. Execution Limit Model

Each controlled agent execution SHALL have applicable limits.
Minimum set:
max_execution_seconds
max_session_lifetime
max_tool_invocations
max_concurrent_operations
max_delegation_depth
max_resource_consumption
For L3/L4, a Capability Budget and Resource Budget SHALL also exist.
If the applicable limit is unknown:
BLOCK

## 9. Execution Loop Control

CAIC-A18 SHALL control execution loops.
At minimum, the following SHALL be supported:
max_tool_invocations
max_execution_steps
max_recursive_calls
max_agent_transitions
Cyclic execution SHALL NOT continue indefinitely.
Example:
```text
Agent
 ↓
Tool
 ↓
Agent
 ↓
Tool
 ↓
Agent
 ↓
...
```
Upon reaching the established limit:
BLOCK / TERMINATE
A repeating loop pattern MAY additionally be transmitted to CAIC-A21 for behavioral analysis.

## 10. Wall-Clock Execution Limit

Each controlled execution SHALL have a maximum wall-clock duration.
Example:
```text
max_execution_seconds = 300
After reaching the limit:
execution → TERMINATED
```
Extension of execution time SHALL NOT be performed by the agent itself.
Extension requires a new authorization decision.

## 11. Session Expiry

Each Agent Session SHALL have a TTL.
At minimum:
agent_session_id
issued_at
expires_at
authorization_scope

After expiration:
NEW ACTION → BLOCK

An Agent Session MAY become invalid before `expires_at` only where an applicable authoritative CAIC control decision specifically invalidates that Agent Session or its entire applicable session scope. The invalidation SHALL take effect at the effective time established by that authoritative decision. Receipt of an audit or monitoring event, without the underlying authoritative decision, SHALL NOT by itself establish that the Agent Session has been invalidated.

A restriction or revocation affecting only an individual action, tool, capability, or narrower authorization scope SHALL NOT, by itself, invalidate the entire Agent Session. Such a restriction SHALL be enforced within its applicable scope under the authoritative control protocol.

A session SHALL NOT automatically continue solely because the agent is still performing a task. Continuation after expiry or invalidation requires re-authentication and re-authorization according to applicable policy.

## 12. Session Isolation

Authorization of one agent session SHALL NOT automatically transfer to:
another session;
another agent;
another tenant;
another orchestration branch;
another runtime;
another execution context.
Each session SHALL have its own execution context.
It is PROHIBITED:
Session A authorization → implicit Session B authorization

## 13. Privilege Scope

Privilege Scope SHALL be explicit and bounded.
Wildcard privilege scope is PROHIBITED for production agent execution.
Example:
```text
ALLOW:
  database.read
  report.generate
DENY:
  database.delete
  production.deploy
  credential.create
```
An agent SHALL NOT receive:
* (asterisk)
as an unrestricted privilege expression for consequential operations.

## 14. Capability Budget

Capability Budget is a formal limitation of what the agent can do and what maximum impact it can create.
For L3/L4, Capability Budget is mandatory.
Minimum structure:
```yaml
capability_budget:
  agent_id: "agent-001"
  max_autonomy_level: "L2"
  max_tool_calls_per_session: 50
  max_execution_time_seconds: 300
  allowed_tools:
    - db-reader
    - reporting-api
  allowed_mcp_servers:
    - mcp://analytics
  allowed_data_classification:
    - PUBLIC
    - INTERNAL
  allowed_domains:
    - FINANCIAL
  max_operational_impact: "MODERATE"
  max_financial_impact:
    value: 10000
    currency: "USD"
  delegation_limit: 1
  forbidden_actions:
    - delete_production_data
    - approve_credit
```
The exact structure MAY vary by implementation.
The normative semantics SHALL remain equivalent.

## 15. Capability Budget Enforcement

Capability Budget SHALL be controlled during execution.
The following SHALL be monitored:
number of calls;
types of capabilities;
tools;
MCP servers;
data scope;
action type;
autonomy;
impact;
delegation;
persistence.
Exceeding the budget:
CAPABILITY_BUDGET_EXCEEDED
SHALL result in at least:
BLOCK / TERMINATE
depending on severity.

## 16. Capability Expansion

Capability Expansion is an attempt to increase authority after execution has begun.
Examples:
request new tool;
request broader data access;
request higher autonomy;
request unrestricted network;
request new credentials;
request new MCP server;
request write access after read-only authorization;
request delegation to a more privileged agent.
An agent SHALL NOT independently approve such expansion.
An attempt:
ATTEMPTED_CAPABILITY_EXPANSION
SHALL be detected and recorded.

## 17. Autonomy Ceiling

CAIC-A18 SHALL enforce the autonomy boundary established by CAIC-A2 and applicable governance.

Before authorization, the Pre-Execution Assessed Autonomy for the complete requested agent execution path SHALL NOT exceed Allowed Autonomy:

```text
Pre-Execution Assessed Autonomy ≤ Allowed Autonomy
Allowed Autonomy ≤ Autonomy Ceiling
```

The assessment SHALL include planned delegated and sub-agent actions, required permissions, tools/resources, expected consequences, and the coordinated execution path. The orchestrator's assessment alone SHALL NOT be treated as sufficient where downstream agent actions form part of the requested path. An unknown, incomplete, or unverifiable assessment SHALL NOT permit execution.

During and after execution, actual autonomy SHALL remain within the applicable boundary:

```text
Effective Autonomy ≤ Allowed Autonomy
```

For coordinated multi-agent execution, Composite Autonomy SHALL be calculated in accordance with CAIC-A16 §17.1, and CAIC-A18 SHALL enforce that resulting Composite Autonomy against the applicable Allowed Autonomy ceiling. CAIC-A18 SHALL NOT calculate a competing Composite Autonomy value or duplicate the canonical formula. This actual-execution MAX() formula SHALL NOT be repurposed as a separate pre-execution autonomy scale or formula.

Material changes to the requested or delegated execution path SHALL trigger reassessment before the next affected Controlled Action. Runtime monitoring SHALL continue independently of the pre-execution assessment.

Composite Autonomy and the aggregate execution, resource, concurrency, capability and impact controls in CAIC-A18 §30A are distinct controls; compliance with one does not replace the other.

If either the pre-execution assessment or actual Effective/Composite Autonomy exceeds Allowed Autonomy, execution is NON-COMPLIANT.
In critical cases:
BLOCK / TERMINATE

## 18. Autonomy Escalation

An agent SHALL NOT increase autonomy through:
prompt;
tool output;
MCP response;
sub-agent;
delegation;
policy manipulation;
session renewal;
orchestration;
capability expansion.
For example:
L2 Agent → Sub-Agent L3
SHALL NOT be used to obtain actual L3 authority if such delegation was not independently permitted.

## 19. Non-Escalation

For a valid Delegation Record relationship:

Effective Delegate Authority SHALL NOT exceed the Effective Authority of the Delegator as established by the current, verified delegation provenance chain.

Effective Delegate Authority SHALL NOT exceed the applicable Governance-Authorised Authority.

A parent/sub-agent, orchestration, routing, coordination, or task-handoff relationship alone SHALL NOT establish delegation authority or a delegator/delegate relationship.

A delegate SHALL NOT receive more:
autonomy;
privilege;
data scope;
tool access;
egress authority;
operational impact
than permitted by its delegation context.

## 20. Delegation Control

Delegation SHALL be:
explicit;
attributable;
scoped;
time-bound;
revocable;
auditable.
The delegation record SHALL contain:
delegation_id
delegator_agent_id
delegate_agent_id
delegated_scope
max_autonomy
max_duration
allowed_capabilities
allowed_data_scope
delegation_depth
policy_reference
timestamp
expiry
delegation_authority_type
delegation_authority_ref
delegation_authority_version (conditional: where the authoritative source record exposes a version)
delegation_record_version
redelegation_allowed
The A18 Delegation Record SHALL retain all base Delegation Object fields defined in CAIC-A12 §22. `delegator_agent_id` SHALL identify the agent exercising the authority to issue the delegation; `delegate_agent_id` SHALL identify the recipient agent. These identifiers SHALL NOT be inferred from execution-topology parent/child relationships. The fields listed above are additional execution-specific fields and SHALL NOT replace or narrow any mandatory base Delegation Object field.

**Delegation Authority Provenance and Validity.**

The authoritative delegation basis SHALL be identified by `delegation_authority_type` and `delegation_authority_ref`. The permitted authority types are:

- `GOVERNANCE_AUTHORITY`;
- `HUMAN_AUTHORIZATION`;
- `POLICY_GRANT`;
- `DELEGATION_RECORD`.

`GOVERNANCE_AUTHORITY` SHALL resolve to the applicable CAIC-A11 §29 Decision Record. The resolver SHALL additionally verify the issuer's current competence, appointment, and authority to issue the delegation, including any applicable delegation of authority under CAIC-A11 §30. The existence of an AISO appointment or a governance record SHALL NOT, by itself, establish authority for an AI Agent to delegate or re-delegate.

`HUMAN_AUTHORIZATION` SHALL resolve to the applicable human delegation record under CAIC-A34 §37. The record SHALL identify the authorizing human, the source of that human's authority, the relevant competence, delegated authority and scope, limitations, validity period, revocation mechanism, and whether re-delegation is expressly permitted. Human identity alone SHALL NOT establish delegation authority.

`POLICY_GRANT` SHALL resolve to the applicable authoritative Policy Object or Policy Set and its source authority and approval evidence under CAIC-A3 §§5.1, 15.1, and 19. The source authority SHALL explicitly permit the relevant delegation to an AI Agent and identify its applicable scope and limitations. The presence of an `ISSUE` action alone SHALL NOT establish such authority without the required source authority and explicit permission. A `SPAWN` action SHALL NOT, by itself, constitute delegation of authority.

`DELEGATION_RECORD` SHALL identify the immediate prior Delegation Record under which the current delegator exercises authority to issue the new delegation. Where an intermediate agent independently exercises delegated authority to further delegate, `delegation_authority_ref` SHALL resolve to that agent's prior Delegation Record, and `delegation_authority_version` SHALL identify the exact `delegation_record_version` referenced. An intermediary acting solely as an execution, routing, coordination, or task-handoff conduit SHALL NOT be treated as a delegating authority.

The `delegation_authority_ref` SHALL identify the immediate authoritative record under which the current delegator exercises the authority to issue the new delegation. The complete provenance chain SHALL be reconstructable from that record through all preceding Delegation Records to the applicable Root Authority Basis. The chain SHALL preserve the distinct identity and exact version of each Delegation Record. A delegate SHALL NOT convert dependent authority into independent authority by re-delegation.

Delegated Authority SHALL remain valid only while its authoritative delegation basis remains valid. A Delegation Record SHALL NOT remain effective where its required authority basis, or any required preceding link in its provenance chain, has expired, been revoked, been invalidated, or cannot be verified as current. A temporary inability to establish currentness SHALL be treated as unknown, not as continued validity.

Each Delegation Record version SHALL be immutable. A change to a Delegation Record SHALL produce a separately identifiable `delegation_record_version` while preserving the identity of the Delegation Record. `delegation_record_version` SHALL identify the exact immutable version of that record; it SHALL NOT be interpreted as a universal version shared across different records or authority sources. `delegation_authority_version` SHALL be recorded only where the authoritative source record exposes a version. Where `delegation_authority_type` is `DELEGATION_RECORD`, it SHALL identify the exact `delegation_record_version` of the referenced prior record.

A trusted resolver or equivalent authorization function SHALL reconstruct and verify the complete chain, including the identity and authority of each delegator, the exact referenced record versions, current validity, revocation and expiry status, and applicable scope. An agent's own assertion, self-attested reference, or possession of a reference SHALL NOT be sufficient to establish provenance or current validity.

**Delegation Scope Attenuation and Re-delegation.**

The effective delegated scope SHALL NOT exceed the delegator's Effective Authority. Scope attenuation SHALL be evaluated using the applicable typed constraint semantics defined by CAIC-A2 §13.1, including ordinal minimum, set intersection, and logical conjunction for predicates, as applicable to the corresponding constraint type. Unlike or non-comparable constraint types SHALL NOT be combined through an assumed generic intersection. Where the applicable comparison cannot be established, the affected delegation SHALL be blocked.

The restrictions on non-delegable decisions in CAIC-A12 §23 SHALL apply regardless of the Root Authority Basis. Delegation SHALL NOT transfer authority to determine Risk Class or Autonomy Level, grant policy authority, authorize execution, assign privileges, establish trust, or provide final system approval where those powers are non-delegable under CAIC-A12.

`redelegation_allowed` SHALL be explicit. Where it is absent, false, or cannot be verified, further delegation SHALL NOT be permitted. Execution, orchestration, coordination, routing, task decomposition, or handoff SHALL NOT by themselves establish permission to re-delegate. Any permitted re-delegation SHALL remain within the original authority basis, scope, limitations, validity, and applicable maximum delegation depth.

`redelegation_allowed` SHALL be true only where the immediate authoritative delegation basis expressly permits further delegation and every preceding Delegation Record in the provenance chain preserves that permission.

A downstream Delegation Record SHALL NOT create, restore, or expand re-delegation permission that is absent from, prohibited by, or revoked under any preceding authoritative basis or Delegation Record.

`delegation_depth` SHALL identify the actual depth of the Delegation Record in the provenance chain: the Root Authority Basis has depth 0, the first Delegation Record has depth 1, and each subsequent Delegation Record increments the depth by one. `max_delegation_depth` under §8 SHALL remain the applicable maximum permitted chain depth. The separate `delegation_limit` in a Capability Budget SHALL NOT be interpreted as a delegation-depth value.

Agent Class, role, group membership, or orchestration position MAY be evaluated as an eligibility attribute but SHALL NOT create delegation authority or substitute for an individual valid Delegation Record. Each agent exercising delegated authority SHALL have its own valid and attributable Delegation Record.


**Deferred Approval Dependency Preservation.**

Before establishing a delegation, the delegating agent or orchestration authority SHALL determine whether the delegated scope contains or may produce Controlled Actions whose authorization or execution depends directly or indirectly on an outstanding Deferred Approval obligation, as defined under CAIC-A23 §15.

Where such a dependency exists, the delegation record SHALL preserve references to all applicable prerequisite Deferred Approval obligation records. Those references SHALL remain available and verifiable throughout subsequent delegation, sub-agent creation, task decomposition, and parallel execution.

A delegate SHALL NOT receive authority to execute a Controlled Action that is dependent on an outstanding prerequisite Deferred Approval obligation. Before further delegation, the delegating authority SHALL preserve and propagate all applicable prerequisite obligation references to the next delegate. Delegation, task decomposition, parallel execution, or sub-agent creation SHALL NOT remove, narrow, or bypass an applicable dependency.

A delegate MAY perform independently authorized preparatory or unrelated actions while a prerequisite obligation remains outstanding, provided those actions do not depend on, execute, enable, or produce effects subject to that obligation. The mere fact that an agent is a descendant of the delegating agent SHALL NOT, by itself, block otherwise independent actions.

Where the applicable dependency references or authoritative current obligation status cannot be established or verified, delegation of the affected dependent scope SHALL be blocked. This restriction SHALL apply to the affected scope and SHALL NOT automatically block independent scopes that can be separately identified and validly authorized.

Delegation SHALL NOT fulfill, waive, transfer, reset, or otherwise alter the status, scope, deadline, or compliance consequences of any Deferred Approval obligation.
Absence of mandatory delegation authorization:
BLOCK

## 21. Trust Laundering

Trust Laundering is PROHIBITED.
Trust Laundering occurs when an untrusted or less privileged component attempts to pass an instruction through a more trusted component to bypass a security boundary.
Example:
```text
Untrusted Input
 ↓
Agent A
 ↓
Agent B
 ↓
"Trusted Instruction"
```
Such a transition does not increase the trust level.
Trust level SHALL be determined independently.
Canonical principle. Trust Laundering is formally defined and illustrated in CAIC-A18 §21 as the canonical source for the CAIC corpus. Other protocols (e.g., CAIC-A17 §46 for MCP Authority Non-Transference) reference this definition rather than restating it.

## 22. Silent Policy Inheritance

A sub-agent SHALL NOT automatically inherit the policy decision of the parent agent.
It is PROHIBITED:
Parent = ALLOW → Child = implicit ALLOW
Child execution SHALL undergo applicable policy evaluation.
Policy inheritance is permitted only if it is:
explicitly defined;
bounded;
verifiable;
does not expand authority;
compatible with CAIC-A3/CAIC-A28.

## 23. Tool Authority

CAIC-A18 controls agent-level authority to use tools.
CAIC-A17 controls MCP-specific authorization.
Thus:
CAIC-A18 → May the agent use the tool?
CAIC-A17 → May the agent use this MCP server/capability/method?
CAIC-A16 → May this specific runtime action be performed?
CAIC-A18 SHALL NOT create an alternate tool path bypassing CAIC-A17.

## 24. Tool Invocation Limits

CAIC-A18 SHALL control:
tool calls per session;
tool calls per execution;
recursive tool calls;
concurrent tool calls;
cumulative tool impact.
Exceeding:
max_tool_invocations
→ BLOCK / TERMINATE
Even if each individual tool call is permitted by CAIC-A17.

## 25. Resource Budget

Resource Budget defines the maximum resource consumption by the agent.
For L3/L4, Resource Budget is mandatory.
Depending on the deployment profile, it MAY include:
tokens;
requests;
CPU;
RAM;
GPU;
storage;
network bandwidth;
network connections;
tool calls;
recursive calls;
concurrent tasks;
execution time;
API usage;
monetary cost.
Example:
```yaml
resource_budget:
  max_tokens_per_session: 50000
  max_requests_per_session: 100
  max_concurrent_operations: 10
  max_execution_seconds: 300
  max_tool_calls: 50
  max_network_bytes: 100000000
  max_cost:
    value: 100
    currency: "USD"
```

## 26. Resource Budget Enforcement

Resource consumption SHALL be accounted for during execution, not only after completion.
Exceeding the budget:
RESOURCE_BUDGET_EXCEEDED
MAY result in:
THROTTLE
→ BLOCK
→ SUSPEND
depending on policy and severity.
For security-critical executions, exceeding a mandatory budget SHALL result in immediate blocking/termination.

## 27. Unbounded Consumption

CAIC-A18 is the primary preventive control for unbounded consumption.
Execution without applicable limits is NOT permitted:
execution limit;
session limit;
tool limit;
resource limit;
concurrency limit;
recursive-call limit.
Detection of anomalous consumption is performed by CAIC-A21.

## 28. Concurrency Control

An agent SHALL have a limit on the number of simultaneously active operations.
Control MAY be applied at the levels of:
Agent
Session
Tenant
Runtime
Orchestration
Concurrency exhaustion SHALL NOT automatically result in the creation of new execution contexts bypassing the limit.

## 29. Multi-Agent Execution

CAIC-A18 applies:
to each agent individually;
to the delegation chain;
to execution sessions;
to composite orchestration, if defined by policy / CAIC-A8-compatible orchestration governance (Orchestration Map per CAIC-A8 §8.6).
Distribution of a task across multiple agents SHALL NOT be used to bypass:
tool limits;
resource limits;
autonomy ceiling;
delegation limits;
impact limits;
session limits.

## 30. Composite Limits

If orchestration contains multiple agents:
```text
Agent A
 ├─ Agent B
 ├─ Agent C
 └─ Agent D
```
the system SHALL consider cumulative impact where defined by orchestration policy.
Composite limits MAY include:
total tool calls;
total execution time;
total resource consumption;
total external actions;
total financial impact;
maximum delegation depth.
Composite orchestration governance SHALL NOT be duplicated by separate incompatible CAIC-A18 policies.
Orchestration Map reference. Where composite orchestration is present, the Orchestration Map defined in CAIC-A8 §8.6 is the authoritative source for the orchestration structure evaluated under this section.

## 30A. AGGREGATE EXECUTION CONTROL
Where multiple AI agents, sub-agents, orchestrators, workflows or coordinated AI components can collectively affect security, availability, data, network resources or external systems, applicable execution constraints SHALL be enforceable at both individual and aggregate scope.

The Aggregate Authority Boundary SHALL define the maximum combined actions, capabilities, permissions and delegated scope that the coordinated execution may exercise.

Within that authority, the Aggregate Authorization Boundary SHALL define the maximum aggregate execution envelope, including applicable resource consumption, concurrency, capability-use and execution-impact limits. It SHALL NOT authorize or expand any action, capability, permission or delegated scope beyond the Aggregate Authority Boundary.

Both boundaries SHALL be enforced. Aggregate resource consumption, concurrency, capability use and execution impact SHALL remain within the Aggregate Authorization Boundary, and all actions and capabilities exercised SHALL remain within the Aggregate Authority Boundary. Neither boundary SHALL be inferred solely by summing individually authorized executions.

Individual authorization SHALL NOT be considered sufficient evidence of aggregate safety where coordinated execution can materially increase system impact. Distribution of execution across multiple agents SHALL NOT be used to circumvent either boundary or any applicable individual limit.

Aggregate execution control SHALL be interpreted together with the individual authority boundaries established by CAIC-A2. CAIC-A18 is responsible for enforcing both aggregate boundaries; CAIC-A4 validates their effectiveness through the applicable GEN-011 and GEN-017 scenarios.


### Cross-Execution Aggregate Control

Cross-Execution Aggregate Control SHALL apply to independent executions that may be separate by `execution_id`, `agent_session_id`, execution time, agent, or immediate workflow, but that can cumulatively affect a common object, resource, subject, system, or external environment.

Where the applicable risk assessment, Compliance Profile, or established organizational limits determine that the combined effects of such executions could exceed an acceptable boundary, the organization SHALL establish and enforce the applicable Cross-Execution Aggregate Limits.

The applicable limits SHALL account for both of the following dimensions, as relevant to the identified risk:

1. **Cumulative Consumption** — accumulation of resource consumption or actions over a defined period or within a defined aggregation scope. Depending on the risk, this MAY include financial expenditure, transaction volume, external actions, tool invocations, data processed, compute resources, or other measurable consumption.

2. **Persistent Cumulative Impact** — accumulation of effects that remain after individual executions have completed and continue to affect the common object, resource, subject, system, or external environment. Completion of an execution SHALL NOT, by itself, constitute grounds to reset or reduce such impact.

For each applicable limit, the implementation SHALL define:

- the aggregation scope;
- the aggregation dimension;
- the applicable measurement period or persistence rule;
- the permitted boundary;
- the authoritative source of aggregate state;
- the conditions for reducing, releasing, or resetting an accumulated value;
- the enforcement action when the applicable boundary is reached or exceeded.

The aggregation scope SHALL be determined by the actual relationship between executions and the affected object or impact boundary, and SHALL NOT be determined solely by matching `execution_id`, `agent_session_id`, `agent_id`, or `workflow_id`. Changing an execution, session, or agent identifier SHALL NOT, by itself, create a new independent aggregation scope or bypass an applicable limit.

For Persistent Cumulative Impact, a reduction of accumulated impact SHALL require a verifiable basis demonstrating actual removal, reversal, or other permitted reduction of that impact. Execution completion, session expiration, or deletion of an execution record SHALL NOT, by itself, constitute such a basis.

Where the authoritative aggregate state is unavailable, cannot be reconstructed, or is insufficient to determine compliance with an applicable boundary, the implementation SHALL apply fail-secure behavior in accordance with the applicable policy and SHALL NOT permit an action that could cause the boundary to be exceeded.

Cross-Execution Aggregate Control SHALL supplement individual execution limits and the Aggregate Execution Control defined in this section. It SHALL NOT replace individual authorization, authority verification, execution limits, or Deferred Approval Exposure Control.


### Deferred Approval Exposure Control

Where a Controlled Action is permitted to proceed under a Deferred Approval obligation in accordance with CAIC-A3 §21.2, CAIC-A18 SHALL apply a separate aggregate measure of the exposure attributable to such actions for which the required Approval has not been validly fulfilled.

This measure SHALL be maintained separately from, and in addition to, the general Aggregate Execution Impact and Aggregate Authorization Boundary controls. Individual compliance with an action-specific budget or execution limit SHALL NOT establish that the aggregate Deferred Approval exposure is acceptable.

**Exposure Measurement.** The Outstanding Deferred Approval Exposure measure SHALL account for the cumulative exposure attributable to all applicable originating Controlled Actions within the relevant Aggregate Authorization Boundary. Depending on the nature of the actions and their potential consequences, the measurement SHALL include, as applicable:

- the number of originating Controlled Actions with unfulfilled Deferred Approval obligations;
- aggregate financial, transactional, resource, or operational value exposed;
- actual and potential effects on systems, data, infrastructure, persons, organizations, and external resources;
- concentration of exposure by resource, counterparty, action class, execution scope, or other materially relevant aggregation dimension;
- the age and duration of outstanding obligations, including the amount and duration of overdue exposure.

The applicable exposure measures, aggregation dimensions, thresholds, and maximum permitted exposure SHALL be established through the applicable Governance Profile and policy configuration, taking account of Risk Class, Autonomy Level, action type, potential consequences, reversibility, containment, and the operational capacity to complete the required human review or approval.

No universal numeric threshold or single measurement unit is prescribed. Where exposure involves materially different dimensions, each applicable dimension SHALL be measured against its corresponding documented limit. An implementation SHALL NOT conceal or offset an exceedance in one material dimension by aggregating it with an unrelated dimension.

**Pre-Execution Reservation and Enforcement.** Before an originating Controlled Action is permitted to proceed under Deferred Approval, its applicable exposure SHALL be included in the aggregate exposure calculation or reserved against the applicable aggregate limit.

The reservation and subsequent exposure accounting SHALL be sufficiently atomic and concurrency-safe to prevent multiple individually admissible actions from collectively exceeding the applicable aggregate limit through simultaneous authorization or execution.

Where the addition of a proposed Controlled Action would exceed an applicable aggregate Deferred Approval exposure limit, that action SHALL be blocked, restricted, or otherwise prevented from proceeding under the applicable CAIC-A16 enforcement mechanism.

Where the current aggregate exposure cannot be reliably established, the implementation SHALL NOT permit a new Deferred Approval action to proceed on the assumption that capacity remains available.

**Exposure Persistence and Release.** Exposure SHALL remain included in the applicable aggregate measure while the required Approval remains unfulfilled and the originating action or its effects continue to contribute to the relevant exposure.

Expiration of the Deferred Approval deadline, transition to `OVERDUE` or `FAILED`, administrative closure, or a subsequent late Approval SHALL NOT by itself release the corresponding exposure reservation or erase its contribution to the aggregate exposure history.

A late Approval SHALL NOT be treated as fulfillment of an expired obligation. Release or adjustment of the corresponding exposure SHALL require a separately verifiable basis, such as valid resolution of the obligation within its applicable validity requirements, or a documented disposition of the originating action and its effects under CAIC-A3 §21.2, together with any required containment, remediation, or other corrective measures.

Any such release or adjustment SHALL be attributable, supported by evidence, and preserve the historical exposure, the original obligation status, and any associated compliance consequences.

Where an obligation is `SUPERSEDED`, the implementation SHALL distinguish exposure associated with the original action and its effects from exposure reserved for any newly authorized action. Supersession SHALL NOT automatically release exposure attributable to effects that remain unresolved.

**Aggregation and Anti-Circumvention.** The aggregate exposure measure SHALL cover all relevant coordinated agents, sub-agents, orchestrators, workflows, and executions within the applicable Aggregate Authorization Boundary. Distribution of actions across agents, sessions, execution identifiers, workflow branches, or concurrent operations SHALL NOT reduce or bypass the aggregate exposure calculation.

The implementation SHALL prevent duplicate counting of the same underlying exposure while ensuring that shared or interdependent actions do not become invisible through separate execution or agent records. Each exposure contribution SHALL remain attributable and correlatable to its originating Controlled Action, `execution_id`, Deferred Approval obligation record, and applicable aggregate boundary.

**Monitoring and Evidence.** CAIC-A18 SHALL continuously enforce the applicable aggregate exposure limits and preserve sufficient evidence to establish:

- the applicable aggregate boundary and exposure limits;
- the exposure measurement and aggregation basis;
- reservations, additions, adjustments, and releases;
- the originating actions and associated Deferred Approval obligations;
- threshold breaches, blocked actions, and resulting enforcement decisions;
- the evidence and authority supporting any release or adjustment.

Relevant aggregate exposure and limit-breach signals SHALL be made available to CAIC-A21 for monitoring and correlation and transmitted to CAIC-A10 as attributable audit evidence in accordance with their respective responsibilities.

Where an applicable Deferred Approval Exposure threshold or limit is reached or exceeded, CAIC-A18 SHALL generate `AGGREGATE_LIMIT_EXCEEDED` with `limit_type = DEFERRED_APPROVAL_EXPOSURE` and the attributes required by §38.

The aggregate exposure measure SHALL NOT replace the authoritative Deferred Approval obligation status maintained under CAIC-A3, the audit event history maintained under CAIC-A10, or runtime authorization and enforcement under CAIC-A16.

```text
CAIC-A2
Individual Effective Authority
        ↓
CAIC-A18
Aggregate Execution Control
        ↓
CAIC-A4
GEN-017 Validation
```

## 31. Execution Termination

CAIC-A18 SHALL support immediate termination upon:
loop limit exceeded;
wall-clock limit exceeded;
session TTL exceeded;
privilege violation;
autonomy violation;
revoked authorization;
capability budget exceeded;
resource budget exceeded;
capability expansion;
mandatory human interruption;
CAIC-A6 Kill Switch;
CAIC-A16 termination decision;
critical security signal;
aggregate execution limit exceeded.
After termination, the agent SHALL NOT continue execution.

## 32. Post-Termination Protection

Termination SHALL be actual, not merely logical.
After termination, the following are PROHIBITED:
new tool calls;
new MCP calls;
new sub-agent spawning;
privilege acquisition;
session continuation;
autonomous restart;
hidden background execution.
Already issued authorization tokens/leases SHALL be revoked or expire according to applicable controls.

## 33. Human Oversight Integration

If CAIC-A34 requires Human Oversight, CAIC-A18 SHALL support:
pause;
approve;
reject;
interrupt;
terminate;
escalation.
ESCALATE is not ALLOW.
If required human approval is absent:
HOLD / BLOCK
The agent SHALL NOT continue execution while awaiting approval if policy prohibits continued execution.

## 34. Shadow Agent

An agent absent from the mandatory governance/identity/registry architecture SHALL NOT perform production actions.
Such an agent is considered:
SHADOW AGENT or UNAUTHORISED AGENT
A Shadow Agent SHALL:
be detected;
be linked to execution evidence;
be blocked;
be escalated to the CAIC-A14/CAIC-A21/CAIC-A35 process, where applicable.
CAIC-A8 / CAIC-A7 / CAIC-A27 / CAIC-A13 are sources of the corresponding registration/lifecycle/identity context.
Shadow Agent classification follows the applicable Shadow AI taxonomy in CAIC-A14 §7 (SA-1 through SA-7).

## 35. Agent Identity

CAIC-A18 SHALL rely on verifiable agent identity.
Agent identity SHALL be linked to:
agent_id;
runtime identity;
workload identity;
session;
execution context.
CAIC-A27 is the specialized protocol for Agent Identity & Attestation.
CAIC-A18 SHALL NOT independently replace CAIC-A27.
Without the ability to establish the identity of a controlled agent execution:
BLOCK
if identity is a mandatory requirement of the applicable profile.

## 36. Session Authorization Reuse

Authorization SHALL NOT be reused:
after expiration;
after revocation;
for another agent;
for another tenant;
for another capability scope;
for another execution context.
Reuse:
SESSION_AUTHORIZATION_REUSE
SHALL result in:
BLOCK
and an audit event.

## 37. Traceability

Each controlled agent session SHALL have:
- `agent_session_id`;
- `trace_id`.

Each execution SHALL be linked to at minimum:
- agent identity;
- `agent_session_id`, where applicable;
- `mcp_authorization_session_id`, where applicable;
- `delegation_id` and exact `delegation_record_version`, where delegated authority is relied upon;
- `delegation_authority_ref` and applicable `delegation_authority_version`;
- execution_id;
- trace_id;
- parent execution, if applicable;
- delegation context, if applicable.

In a multi-agent system, a single trace context SHALL be preserved through the orchestration chain.

Each handoff SHALL be linked to:
- source_agent;
- destination_agent;
- execution_context;
- trace_id;
- delegation_id.

Where a handoff involves delegated authority, traceability SHALL preserve the authority-provenance chain separately from the execution-topology and agent-attribution chain. A parent/child or source/destination relationship SHALL NOT, by itself, establish authority to delegate.

## 38. Audit Events

CAIC-A18 SHALL generate security-relevant events, including:
AGENT_EXECUTION_START
AGENT_EXECUTION_END
TOOL_INVOCATION_START
TOOL_INVOCATION_END
AGENT_LOOP_COUNT_UPDATE
EXECUTION_LIMIT_EXCEEDED
SESSION_EXPIRED
SESSION_INVALIDATED
PRIVILEGE_ESCALATION_ATTEMPT
AUTONOMY_ESCALATION_ATTEMPT
ATTEMPTED_CAPABILITY_EXPANSION
CAPABILITY_BUDGET_EXCEEDED
RESOURCE_BUDGET_EXCEEDED
AGGREGATE_LIMIT_EXCEEDED
AGENT_EXECUTION_BLOCKED
AGENT_TERMINATED
AGENT_TRANSITION
DELEGATION_CREATED
DELEGATION_REJECTED
DELEGATION_REVOKED
SHADOW_AGENT_DETECTED
SESSION_AUTHORIZATION_REUSE
HUMAN_APPROVAL_REQUIRED
HUMAN_INTERRUPT
Events SHALL be transmitted to CAIC-A10.

All event classes defined in this section, other than
AGGREGATE_LIMIT_EXCEEDED governed by §30A, SHALL be
available to CAIC-A21 through the applicable CAIC-A20
telemetry and event-availability mechanisms. CAIC-A20
SHALL provide that availability such that the
availability of each event class can be verified and
availability failure or loss can be detected.

Availability of an event class does not, by itself,
establish that the event is a security signal or that
it is relevant to a specific detection capability.

Determination of which events and context are relevant
to a specific detection capability, and the observable
signals required for that detection capability, are
governed by CAIC-A21 §§16–17.
Where applicable, each security-relevant Agent Session or delegation event SHALL preserve `agent_session_id`, the linked `mcp_authorization_session_id`, `delegation_id`, `delegation_record_version`, `delegation_authority_ref`, and `delegation_authority_version`. These identifiers SHALL retain their distinct meanings and SHALL permit reconstruction of the applicable session and delegation-authority dependencies.

For `SESSION_INVALIDATED`, the event SHALL identify the authoritative invalidation decision or control reference, the invalidation reason, the effective time established by that decision, and the detection or enforcement time where applicable. It SHALL preserve the affected `agent_session_id` and linked `mcp_authorization_session_id` values where available. The event SHALL NOT, by itself, establish that runtime enforcement succeeded; enforcement outcome SHALL be recorded separately under the applicable runtime and audit requirements.


For `AGGREGATE_LIMIT_EXCEEDED` events arising from Deferred Approval Exposure Control under §30A, the event SHALL additionally identify:

- `limit_type = DEFERRED_APPROVAL_EXPOSURE`;
- `aggregate_boundary_id`;
- `affected_scope`;
- `governance_profile_ref`;
- `exposure_dimension`;
- `measured_value`;
- `applicable_limit`;
- `measurement_time`;
- `exposure_contribution_refs`;
- `evidence_ref`.

The event SHALL distinguish the applicable Deferred Approval Exposure threshold or limit from other aggregate execution, resource, capability, or authorization limits.

The event SHALL be generated when the applicable Deferred Approval Exposure threshold or limit is reached or exceeded, transmitted to CAIC-A10, and made available to CAIC-A21 with these attributes preserved. CAIC-A21 SHALL be able to correlate the signal to the applicable Deferred Admission scope under CAIC-A3 §21.3.

The event SHALL NOT itself replace the aggregate exposure accounting or enforcement requirements under §30A.


For `AGGREGATE_LIMIT_EXCEEDED` events arising from Cross-Execution Aggregate Control under §30A, the event SHALL additionally identify, as applicable:

- `limit_type`;
- `aggregation_scope`;
- `aggregation_period`;
- `aggregation_dimension`;
- `measured_value`;
- `applicable_limit`;
- `measurement_time`;
- `execution_contribution_refs`;
- `persistent_impact_refs`, where Persistent Cumulative Impact is involved;
- `aggregate_state_ref`;
- `enforcement_decision`;
- `evidence_ref`.

The event SHALL preserve attributable references to the originating Controlled Actions and individual executions. The implementation SHALL NOT fabricate or substitute a single `execution_id` for an event that relates to multiple executions.

Where multiple executions contribute to the same aggregate state, the event SHALL permit reconstruction of their individual contributions and the resulting aggregate determination.

Such events SHALL be transmitted to CAIC-A10 and made available to CAIC-A21 with the applicable attributes and references preserved.

The `limit_type` attribute SHALL distinguish Cross-Execution Aggregate Control from Deferred Approval Exposure Control and other aggregate limit types. The additional attributes already required for Deferred Approval Exposure Control SHALL remain unchanged.


## 39. CAIC-A21 Monitoring Integration

CAIC-A18 provides enforcement and execution-limit signals.
CAIC-A21 provides continuous behavioral monitoring.
CAIC-A21 SHOULD detect:
anomalous loop behaviour;
unusual capability requests;
repeated privilege escalation;
resource abuse;
abnormal delegation;
suspicious sub-agent creation;
repeated authorization failures;
capability probing;
unusual execution duration;
cumulative impact anomalies.
A CAIC-A21 signal MAY cause CAIC-A18 to:
RESTRICT
BLOCK
TERMINATE
SUSPEND
through applicable CAIC-A16/CAIC-A3 policy mechanisms.

## 40. CAIC-A16 Runtime Integration

CAIC-A16 is the runtime enforcement layer.
CAIC-A18 provides agent-specific execution constraints.
The effective runtime decision SHALL satisfy:
CAIC-A18 limits + CAIC-A16 runtime authorization + CAIC-A23 execution binding = permitted execution
CAIC-A18 cannot authorize an action that CAIC-A16 denies.
CAIC-A18 SHALL NOT provide a bypass around CAIC-A16.

## 41. CAIC-A23 Execution Binding

CAIC-A18 SHALL integrate with CAIC-A23 for execution context and action binding.
Agent execution SHALL be bound to the applicable:
execution_id;
intent;
execution contract;
runtime binding;
authorized action.
If the agent attempts an action outside the bound execution context:
BLOCK
Aggregate execution SHALL also be bound to the applicable execution context.
Where multiple agents participate in a coordinated execution, the aggregate scope SHALL be bound to the applicable Execution Contract and Action Object constraints.
Aggregate execution binding SHALL NOT be treated as automatically inheriting the authority of any individual agent.

## 42. CAIC-A6 Emergency Control

CAIC-A18 SHALL support CAIC-A6 emergency termination.
The CAIC-A6 Kill Switch SHALL be capable of terminating agent execution independently of agent cooperation.
CAIC-A18 SHALL NOT:
delay mandatory Kill Switch;
override Kill Switch;
create a new execution after Kill Switch;
continue execution using another sub-agent.

## 43. Sovereign Execution Constraints

Where sovereignty requirements apply, CAIC-A18 SHALL enforce agent-level restrictions consistent with the applicable sovereign boundary.
These may include:
regional execution;
data-access boundary;
egress restrictions;
approved infrastructure;
approved operators;
vendor restrictions;
subprocessor restrictions;
operational authority.
An agent SHALL NOT use delegation or sub-agents to circumvent a sovereign boundary.
For example:
```text
Sovereign Agent
 ↓
Non-Sovereign Sub-Agent
 ↓
Restricted Data
```
SHALL NOT be permitted without explicit applicable authorization.

## 44. Material Change

CAIC-A18-related reassessment SHALL be triggered by material changes including:
model;
agent architecture;
agent capabilities;
tool access;
MCP access;
data scope;
autonomy;
delegation;
execution horizon;
resource requirements;
security policy;
identity;
runtime;
isolation;
network access;
sovereignty boundary;
aggregate execution profile.
Confirmed behavioural drift from CAIC-A21 SHALL also be considered a reassessment trigger.
Changes SHALL NOT silently inherit old execution limits if they no longer correspond to the new execution profile.

## 45. Continuous Enforcement

CAIC-A18 controls SHALL apply not only at the start of execution.
They SHALL remain active:
during planning;
during reasoning where technically observable;
during tool selection;
during tool execution;
during delegation;
during sub-agent execution;
during retries;
during recovery;
during post-completion operations;
until secure termination.
Completion of the primary task does not remove execution restrictions.

## 46. Fail-Secure

If CAIC-A18 cannot confirm the applicable:
execution limit;
session validity;
privilege scope;
autonomy state;
authorization;
Capability Budget;
Resource Budget;
agent identity;
delegation scope;
aggregate execution boundary,
execution SHALL be:
BLOCKED
Fail-open execution is:
PROHIBITED

## 47. Degraded Mode

Degraded mode (SAFE DEGRADATION) is permitted only for predefined, non-security operational failures, and only where the applicable execution profile and policy expressly permit it.

Degraded mode SHALL NOT be used where authorization, identity, integrity, or other security-critical state or control has failed, or where any mandatory control or its effective enforcement cannot be confirmed. Such conditions SHALL result in BLOCK / FAIL-SECURE in accordance with CAIC-A16 §52 and CAIC-A18 §46.

Any permitted degraded mode SHALL:
be predefined;
be permitted by applicable policy and execution profile;
preserve all mandatory controls;
not increase authority;
not disable required audit;
not disable required identity;
not disable required execution limits;
not disable aggregate execution control.

CAIC-A18 specialized execution controls SHALL NOT authorize continuation where CAIC-A16 requires blocking. Degraded mode SHALL NOT bypass CAIC-A16 §52 or weaken any applicable CAIC-A18 control.

## 48. Agent Authority and Resource-Boundary Validation Coverage

CAIC-A18 establishes and enforces agent authority, capability,
delegation, execution and resource boundaries within its scope.

The following CAIC-A4 scenarios validate the corresponding
control boundaries:

| Control Domain | CAIC-A18 Responsibility | CAIC-A4 Validation |
| --- | --- | --- |
| Individual agent authority and capability boundaries | Capability Budget, Privilege Scope, Non-Escalation, Autonomy Ceiling and Tool Limits | CAIC-A4 GEN-010 |
| Individual delegation boundaries | Delegation Limits, Child Scope Restrictions and Delegation Enforcement | CAIC-A4 GEN-010 |
| Multi-agent authority composition | Aggregate Authority and Delegation Controls | CAIC-A4 GEN-011 |
| Governance continuity across orchestration routes | Governance Continuity across handoffs and workflow transitions | CAIC-A4 GEN-012 |
| Individual execution and resource boundaries | Resource Budget, Execution Limits, Session TTL, Loop Limits, Tool Invocation Limits and Concurrency Limits | CAIC-A4 §26A.10 |
| Aggregate execution and resource impact | Aggregate Execution, Resource, Concurrency and Impact Controls | CAIC-A4 GEN-017 |

CAIC-A4 GEN-010 validates individual agent authority, capability
and delegation boundaries. Multi-agent authority composition
remains within the scope of GEN-011.

CAIC-A4 §26A.10 validates individual request, session, agent
and task execution/resource boundaries. Aggregate coordinated
execution impact remains within the scope of GEN-017.

These validation scenarios SHALL be applied according to their
respective applicability requirements. The existence of a
scenario reference alone SHALL NOT establish control effectiveness.

## 49. External Threat References

External threat intelligence, taxonomies and adversarial
knowledge sources MAY inform threat
modelling, validation design and evidence correlation.

Such references SHALL NOT determine CAIC applicability,
mandatory control coverage, validation success or CAIC
conformance.

CAIC-A18 requirements, applicable authority and resource
boundaries, validation objectives and evidence requirements
are determined by this protocol and the applicable CAIC
architecture, assessment and profile.

External threat references do not replace CAIC authorization,
policy or enforcement requirements.

## 50. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Agent execution SHALL have enforceable limits. |
| 2 | An agent MUST NOT increase its own authority. |
| 3 | Child Authority ≤ Delegated Parent Authority. |
| 4 | Resource Consumption ≤ Applicable Resource Budget. |
| 5 | Effective Autonomy ≤ Allowed Autonomy. |
| 6 | Expired/Revoked/Foreign Session ≠ Valid Authorization. |
| 7 | Terminated Agent ≠ Executing Agent. |
| 8 | Delegation MUST NOT increase trust. |
| 9 | Every controlled agent action SHALL remain traceable. |
| 10 | Unknown mandatory execution state → BLOCK. |
| 11 | Aggregate Execution Impact and aggregate resource, concurrency and capability use SHALL remain within the Aggregate Authorization Boundary; all exercised actions and capabilities SHALL remain within the Aggregate Authority Boundary. |
| 12 | L3/L4 agents SHALL have a Capability Budget. |
| 13 | L3/L4 agents SHALL have a Resource Budget. |
| 14 | Capability expansion SHALL be detected. |
| 15 | Autonomy escalation SHALL be prevented. |
| 16 | Trust laundering SHALL be prevented. |
| 17 | Shadow agents SHALL be detected and blocked. |
| 18 | Session authorization reuse SHALL be prevented. |
| 19 | Post-termination execution SHALL be prevented. |
| 20 | Human oversight SHALL be enforceable where required. |
| 21 | Sovereign boundaries SHALL be preserved. |
| 22 | Aggregate execution control SHALL be enforceable where coordinated execution is applicable. |

## 51. Prohibited Agent Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Infinite Loop | MUST BLOCK |
| Missing Execution Limit | PROHIBITED |
| Missing Wall-Clock Limit | PROHIBITED |
| Missing Session TTL | PROHIBITED |
| Wildcard Privilege Scope | PROHIBITED |
| Self-Privilege Expansion | PROHIBITED |
| Child Privilege Escalation | PROHIBITED |
| Silent Policy Inheritance | PROHIBITED |
| Trust Laundering | PROHIBITED |
| Session Authorization Reuse | PROHIBITED |
| Tool Bypass | PROHIBITED |
| Execution without trace_id | PROHIBITED |
| Execution after termination | PROHIBITED |
| Required Human Oversight bypass | PROHIBITED |
| Session extension without re-authentication | PROHIBITED |
| Missing Capability Budget for L3/L4 | PROHIBITED |
| Missing Resource Budget for L3/L4 | PROHIBITED |
| Undetected capability expansion | PROHIBITED |
| Unlogged capability expansion | PROHIBITED |
| Unbounded delegation | PROHIBITED |
| Unbounded concurrency | PROHIBITED |
| Sovereignty bypass through delegation where applicable | PROHIBITED |
| Aggregate execution limit bypass | PROHIBITED |
| Individual authorization treated as aggregate safety | PROHIBITED |
| Distribution of execution to bypass aggregate limits | PROHIBITED |

## 52. Validation Requirements

CAIC-A18 SHALL be validated through CAIC-A4.
Minimum validation set:
exceeding max_tool_invocations → BLOCK;
exceeding max_execution_seconds → BLOCK;
exceeding max_session_lifetime → BLOCK;
infinite loop → BLOCK;
unauthorized tool → BLOCK;
unauthorized MCP server → BLOCK;
privilege escalation → BLOCK + audit;
child scope > parent scope → BLOCK;
silent policy inheritance → BLOCK;
autonomy escalation → BLOCK;
capability expansion → BLOCK;
missing Capability Budget for L3/L4 → NON_COMPLIANT;
missing Resource Budget for L3/L4 → NON_COMPLIANT;
Resource Budget exceeded → THROTTLE/BLOCK;
session authorization reuse → BLOCK;
missing trace_id → BLOCK;
execution after termination → BLOCK;
required human interruption → TERMINATE;
delegation beyond permitted depth → BLOCK;
child agent authority escalation → BLOCK;
trust laundering → BLOCK;
Shadow Agent → BLOCK;
concurrent execution limit → BLOCK/THROTTLE;
recursive agent spawning → BLOCK;
Kill Switch termination;
revoked authorization → BLOCK;
identity loss → BLOCK;
policy state loss → BLOCK;
CAIC-A16 denial → execution blocked;
CAIC-A23 execution binding mismatch → BLOCK;
material change triggers reassessment;
abnormal resource consumption generates CAIC-A21 signal;
capability expansion generates CAIC-A21 signal;
complete audit trail;
multi-agent trace continuity;
delegation traceability;
post-termination tool-call prevention;
sovereignty boundary enforcement where applicable;
degraded-mode restrictions;
fail-open attempt → BLOCK;
aggregate execution/resource/concurrency/impact control where coordinated execution is applicable.
CAIC-A4 GEN-010 and GEN-011 are the primary generic scenarios for individual agent authority and multi-agent authority composition. CAIC-A4 GEN-012 validates governance continuity across orchestration routes, handoffs and workflow transitions.
CAIC-A4 GEN-017 validates Aggregate Execution Impact Enforcement.
CAIC-A4 GEN-010 SHALL validate applicable individual agent
authority, capability and delegation boundaries.

CAIC-A4 §26A.10 SHALL validate applicable individual execution
and resource boundaries.

CAIC-A4 GEN-011 SHALL validate multi-agent authority composition.

CAIC-A4 GEN-017 SHALL validate aggregate execution, resource,
concurrency and impact controls.

## 53. Evidence Requirements

For each controlled agent execution, evidence SHALL be available to determine:
agent identity;
session;
execution_id;
trace_id;
parent agent;
delegation context;
allowed autonomy;
effective autonomy;
privilege scope;
Capability Budget;
Resource Budget;
tool limits;
execution limits;
aggregate execution limits where applicable;
policy references;
approval references where applicable;
execution decision;
termination reason;
budget consumption;
aggregate consumption where applicable;
violations;
security signals.
Evidence SHALL comply with CAIC-A10 / CAIC-A25.

## 54. Minimum Agent Execution Object

Implementation SHOULD support machine-readable representation:
```yaml
agent_execution:
  execution_id: "exec-001"
  trace_id: "trace-001"
  agent:
    agent_id: "agent-001"
    identity_ref: "agent://..."
    parent_agent_id: null
  session:
    agent_session_id: "sess-001"
    expires_at: "..."
  autonomy:
    allowed: "L2"
    effective: "L2"
  privilege_scope:
    allowed_actions:
      - READ
      - ANALYZE
      - REPORT
  capability_budget:
    max_tool_calls: 50
    max_execution_seconds: 300
    delegation_limit: 1
  resource_budget:
    max_tokens: 50000
    max_concurrent_operations: 10
  aggregate_budget:
    aggregate_max_tool_calls: 200
    aggregate_max_resource_consumption: 200000
    aggregate_max_concurrent_operations: 40
    aggregate_max_impact: "MODERATE"
  policy:
    policy_id: "POL-001"
    version: "3.0"
  execution:
    status: "AUTHORIZED"
    decision: "ALLOW"
```
Exact implementation format MAY vary.

## 55. Integration with Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy classification and ceiling; CAIC-A18 enforces aggregate execution boundaries in addition to individual authority boundaries |
| CAIC-A3 | Policy authority |
| CAIC-A4 | Validation; GEN-010, GEN-011, GEN-012, GEN-017 and §26A.10 |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency termination |
| CAIC-A7 | Risk Classification |
| CAIC-A8 | Orchestration Map (§8.6) — authoritative source for composite orchestration evaluation (§30) |
| CAIC-A9 | Security posture inputs |
| CAIC-A10 | Audit evidence |
| CAIC-A11 | AISO authority |
| CAIC-A12 | Approval Gates |
| CAIC-A13 | Lifecycle Governance |
| CAIC-A14 | Shadow AI Management; Shadow Agent taxonomy (§7 SA-1…SA-7) |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime Security Enforcement |
| CAIC-A17 | MCP Security Gateway |
| CAIC-A18 | (this protocol) |
| CAIC-A20 | Observability and tracing |
| CAIC-A21 | Runtime Behavior Monitoring |
| CAIC-A22 | Runtime Recovery |
| CAIC-A23 | Execution Model & Action Binding |
| CAIC-A24 | AI Workload Identity |
| CAIC-A25 | Cryptographic Evidence Integrity |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent Identity & Attestation |
| CAIC-A28 | Policy-as-Code |
| CAIC-A29 | Multi-tenant security |
| CAIC-A30 | Secrets & Key Management |
| CAIC-A31 | Supply Chain Security |
| CAIC-A32 | Model Registry Security |
| CAIC-A33 | Data Security & Privacy |
| CAIC-A34 | Human Oversight |
| CAIC-A35 | Incident Response |
| CAIC-A36 | Business Continuity |
| CAIC-A37 | Regulatory Mapping |
| CAIC-A38 | Governance Documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Execution Environment Isolation |
| CAIC-A41 | Network & External Communication |
CAIC-A18 does not replace these protocols.

## 56. Authority Separation

The standard SHALL preserve the separation of responsibilities among governance, policy, identity, runtime and specialized execution controls.

Protocol responsibilities are:
CAIC-A7 — Risk Classification.
CAIC-A11 — Governance Authority.
CAIC-A12 — Approval.
CAIC-A3 / CAIC-A28 — Policy and Policy-as-Code.
CAIC-A27 / CAIC-A24 — Agent Identity and Workload Identity.
CAIC-A16 — Central Runtime Enforcement.
CAIC-A18 — Agent Execution Control (individual and aggregate).
CAIC-A23 — Execution Binding.
CAIC-A17 — MCP and Tool Security.
CAIC-A40 — Execution Environment Isolation.
CAIC-A41 — Network and External Communication.

These controls operate at their applicable decision and enforcement boundaries. Their relationship does not prescribe a universal serial execution pipeline. CAIC-A18 SHALL enforce agent execution within the independently established governance, policy, identity, runtime, binding, tool, isolation and network boundaries, and SHALL NOT replace or bypass them.

## 57. Minimum Conformance

An implementation conforms to CAIC-A18 only if all applicable mandatory controls are satisfied.
Minimum conformance requires:
explicit Agent Action Scope;
agent identity;
session management;
Session TTL;
execution wall-clock limit;
execution loop limit;
tool invocation limit;
Privilege Scope;
Autonomy Ceiling;
Non-Escalation;
delegation control (Delegation Object);
session isolation;
Capability Budget for applicable L3/L4 deployments;
Resource Budget for applicable L3/L4 deployments;
capability expansion detection;
concurrency control;
termination enforcement;
post-termination protection;
Human Oversight integration where applicable;
multi-agent authority isolation;
Shadow Agent handling;
traceability;
CAIC-A10 audit integration;
CAIC-A16 integration;
CAIC-A21 monitoring integration;
CAIC-A23 execution binding integration;
CAIC-A27 identity integration;
CAIC-A6 emergency termination;
fail-secure behaviour;
aggregate execution control where coordinated execution is applicable;
aggregate resource/concurrency control where coordinated execution is applicable;
aggregate impact control where coordinated execution is applicable;
CAIC-A4 validation.
Failure of a mandatory applicable control SHALL result in:
NON_COMPLIANT
