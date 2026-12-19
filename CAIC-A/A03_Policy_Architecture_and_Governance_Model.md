# CAIC-A3 — Policy Architecture & Governance Model

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative policy architecture of CAIC.
The purpose of this protocol is to establish a unified, deterministic and enforceable policy model governing AI execution throughout its lifecycle. Policies defined under this protocol SHALL constitute the authoritative source for determining applicable execution permissions within the Initial Authority Boundary and subject to other mandatory CAIC controls.
No AI model, runtime component, orchestration engine, external service, tool, plugin or execution environment SHALL independently grant permissions that contradict an applicable CAIC policy decision.
This protocol establishes the governance foundation for:
- execution authorization;
- autonomy restrictions;
- action authorization;
- agent permissions;
- tool access;
- MCP access;
- data access;
- RAG retrieval;
- network communication;
- human approval;
- emergency restrictions;
- execution constraints;
- sovereignty restrictions;
- audit obligations.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Policy Object | The structured representation of an individual policy containing subject, resource, action, constraints, obligations and decision, as defined in §15. |
| Policy Set | A versioned, approved collection of Policy Objects governed together as a coherent policy configuration, as defined in §15.3. |
| Policy Scope | The normative scope level at which a Policy Object applies: GLOBAL, JURISDICTION, DOMAIN, SYSTEM, EXECUTION or ACTION (§24.1). |
| Scope Level | One of GLOBAL, JURISDICTION, DOMAIN, SYSTEM, EXECUTION or ACTION (§24.1). |
| Policy Precedence | The ordered rules for resolving the authority and restrictions of simultaneously applicable policies (§§24.3, 24.6 and 25). |
| Applicability Context | The subset of the Policy Evaluation Context used to determine whether a Policy Object applies (§24.2; full context in §35). |
| Policy Authority | The authorized normative source entitled to issue or establish a binding policy requirement within a defined scope (§5.1). |
| Policy Configuration Binding | The schema-defined binding identifying the Policy Set version and configuration transaction applicable to a configuration state (§15.3). |
| Policy Decision Reference | A reference to the authoritative Policy Decision Object for a policy evaluation, identified by decision_id under CAIC-A28 §34; it is distinct from Runtime Authorization (§15.3). |
| Policy-Derived Authority | The authority resulting from the evaluation of all applicable Policy Objects and their mandatory restrictions (§28.3). |
| Initial Authority Constraints | Applicable pre-policy environmental facts and governance-derived constraints established by non-policy CAIC protocols (§28.1). |
| Initial Authority Boundary | The maximum pre-policy authority envelope established by the applicable Initial Authority Constraints (§28.1). |
| Effective Authority | The final authority boundary remaining after Policy-Derived Authority is constrained by the Initial Authority Boundary and other applicable mandatory CAIC controls (§28.4). |
| Regulatory Authority | The legally or regulatorily competent source establishing binding regulatory requirements applicable within a jurisdiction or other defined domain (§24.5). |
| Emergency Override | A controlled emergency mechanism governed by CAIC-A6 §7; this protocol does not redefine that mechanism. |
| CPDL | CAIC Policy Description Language — the canonical logical representation of CAIC policy defined by this protocol (§16). |
| Decision Type | One of ALLOW, DENY, REQUIRE_APPROVAL, REQUIRE_ISOLATION, REQUIRE_HUMAN_REVIEW or TERMINATE_EXECUTION (§22). |
| Obligation | A mandatory condition attached to a decision (e.g., Audit or Human Review) (§21). |
| Forbidden Action | An action classified as Absolute or Conditional under §26.1. |
| Lethal Trifecta | The simultaneous presence of untrusted input, sensitive data access and external tool/action capability — normatively defined in CAIC-A2 §20. |


---

## 2. Scope

This protocol applies to every CAIC policy evaluated by a CAIC-compliant implementation, regardless of deployment model. It applies to:
- cloud deployments;
- private cloud;
- on-premises deployments;
- air-gapped environments;
- edge environments;
- sovereign infrastructures;
- enterprise AI systems;
- AI agents;
- multi-agent systems;
- AI orchestration systems;
- RAG systems;
- MCP ecosystems;
- AI execution runtimes.
Policies MAY govern:
- users;
- AI agents;
- workloads;
- runtimes;
- models;
- MCP servers;
- tools;
- APIs;
- databases;
- filesystems;
- RAG sources;
- containers;
- secrets;
- network resources;
- external services.
CAIC policy architecture SHALL remain independent of any particular policy engine. OPA, Rego, Cedar, custom engines or future policy technologies MAY be used provided that the implementation preserves the normative semantics of this protocol.
---

## 3. Architectural Role

CAIC-A3 is the authoritative policy layer within the CAIC framework.
The logical relationship is:
```text
CAIC-A1 (Core Architecture)
        ↓
CAIC-A2 (Autonomy & Authority)
        ↓
CAIC-A7 (Risk Classification)
        ↓
CAIC-A3 (Policy Architecture)
        ↓
CAIC-A12 (Approval)
        ↓
CAIC-A28 (Policy-as-Code)
        ↓
CAIC-A16 (Runtime Enforcement)
        ↓
CAIC-A23 (Execution Binding)
```
CAIC-A3 defines what policies exist and how they are governed. CAIC-A28 defines how policies are represented as machine-readable code. CAIC-A16 enforces policies at runtime.
CAIC-A3 does not replace CAIC-A2, CAIC-A7, CAIC-A12, CAIC-A16, CAIC-A23, CAIC-A28, CAIC-A40 or CAIC-A41.

---

## 4. Fundamental Principles

The following principles SHALL apply:
1. Policy is authoritative within the applicable authority boundary — Policy decisions determine applicable permissions but SHALL NOT expand the Initial Authority Boundary or displace other mandatory CAIC controls.
2. Policy ≠ Model Instructions — Prompts and model alignment are not security policy.
3. Policy evaluation is independent — The policy engine is separate from execution.
4. Policy evaluation is deterministic — Identical inputs produce identical decisions.
5. Fail-secure — Policy-engine failure defaults to denial, not authorization.
6. Least privilege — Policies grant only the minimum required authority.
7. Explicit authorization — No implicit permissions.
8. Policy versions are immutable — Published policies cannot be modified.
9. AI SHALL NOT self-authorize — AI cannot approve its own policy exceptions.
10. Sovereignty constraints prevail — Sovereignty policies override lower-level policies where more restrictive.
11. Scope and decision severity are sequential — Conflict resolution applies scope precedence first, then decision-severity precedence (§24, §25).
12. Decision types are lifecycle-stage-specific — Pre-execution decisions and lifecycle-stage decisions are not compared on the same severity scale (§23.1).
---

## 5. Policy Supremacy

Policies SHALL be the authoritative source for determining applicable CAIC execution permissions within the Initial Authority Boundary and subject to other mandatory CAIC controls. An applicable policy decision SHALL take precedence over:
- model instructions;
- prompts;
- tool suggestions;
- generated plans;
- orchestration decisions;
- previous successful executions;
- default application behavior.

An execution component SHALL NOT override an applicable policy decision unless another CAIC protocol explicitly defines an authorized escalation or emergency mechanism. No model, runtime component, tool, plugin, orchestration layer or execution environment SHALL independently create or enlarge execution authority.

### 5.1 Policy Authority and Sources of Obligation

Policy Authority identifies the normative source authorized to establish a binding policy requirement within its applicable scope. The authority of a policy source SHALL be established independently of the technical component that stores, administers, evaluates or enforces the resulting policy.

The following functions SHALL remain distinguishable:
- **source authority** — the legal, regulatory, CAIC or duly delegated governance source from which the obligation derives;
- **policy ownership** — accountability for the policy's content and lifecycle;
- **approval authority** — the authority competent to approve the Policy Object or Policy Set;
- **administration** — the operational management of policy records and configuration;
- **evaluation and enforcement** — the technical determination and application of policy decisions.

These functions MAY be assigned to different entities. Assignment of administrative, evaluation or enforcement responsibility SHALL NOT, by itself, confer authority to create, waive or weaken the underlying normative obligation.

A Policy Object or Policy Set SHALL identify or reference its applicable source authority and required approval evidence. A policy source SHALL NOT create authority to bypass a mandatory CAIC safety restriction under CAIC-A1 §24, CAIC-A6 or another applicable mandatory CAIC control.

No policy source, approval or configuration action SHALL authorize an Absolute Forbidden Action under §26.1 or remove a mandatory restriction imposed by a competent higher-authority source.


---

## 6. Policy-Driven AI Governance

All controlled AI execution SHALL be governed by explicit policies. Security-critical behavior SHALL NOT depend solely on:
- model alignment;
- system prompts;
- developer prompts;
- natural-language instructions;
- undocumented defaults;
- operator assumptions.
Prompts MAY provide contextual instructions. Prompts SHALL NOT constitute the authoritative security policy.
---

## 7. Separation of Policy Decision and Execution

The component responsible for evaluating policy SHALL be logically separated from the component executing the authorized action.
The execution component SHALL NOT independently determine whether an action is permitted.
The model SHALL NOT determine whether its own action is authorized.
The canonical relationship SHALL be:
```text
Request → Policy Evaluation → Authority Decision → Execution Controls → Execution
```

Where policy evaluation returns DENY, the affected action SHALL NOT execute.
---

## 8. Policy Independence

Policy evaluation SHALL remain independent of:
- LLM provider;
- model architecture;
- inference provider;
- orchestration framework;
- operating system;
- cloud provider;
- deployment architecture.
Changing a model, runtime provider or infrastructure platform SHALL NOT silently modify the applicable governance policy.
---

## 9. Fail-Secure Policy Evaluation

If a mandatory policy decision cannot be produced deterministically, the affected execution SHALL be denied or transitioned to the explicitly defined safe state.
The following SHALL NOT be interpreted as ALLOW:
- policy engine unavailable;
- policy timeout;
- invalid policy;
- missing policy;
- unverifiable policy;
- unknown policy state;
- incompatible policy version;
- integrity failure.
Conceptually:
```text
UNKNOWN ≠ ALLOW
ERROR   ≠ ALLOW
MISSING ≠ ALLOW
```

---

## 10. Least Privilege

Policies SHALL grant only the minimum authority required for the approved execution. Authority SHALL be scoped according to applicable:
- subject;
- resource;
- action;
- autonomy;
- intent;
- execution context;
- time;
- tool;
- data;
- environment.
Temporary permissions SHOULD expire automatically at the end of their authorized execution window. Persistent privileges SHALL require explicit authorization.
---

## 11. Explicit Authorization

Every externally observable or consequential action SHALL require explicit authorization according to its applicable risk and autonomy profile.
Authorization SHALL be evaluated before execution. Post-execution validation SHALL NOT replace mandatory pre-execution authorization.
An action SHALL NOT become authorized merely because:
- it was technically possible;
- a tool exposed the capability;
- the model selected the tool;
- a similar action was previously allowed.
---

## 12. Policy Immutability During Execution

The policy version governing an active execution SHALL remain immutable for that execution unless an explicitly defined CAIC runtime mechanism requires controlled policy transition.
A policy update SHALL undergo:
1. validation;
2. authorization;
3. publication;
4. distribution;
5. version verification;
6. integrity verification.
An execution SHALL NOT silently switch to a materially different policy version.
---

## 13. Policy Versioning

Every normative Policy Object SHALL be governed as an independently versioned Policy Version. A Policy Identifier (`policy_id`) SHALL identify the logical policy namespace; each version within that namespace SHALL be a distinct, independently attributable versioned object.

Each Policy Version SHALL have:
- `policy_id` — the stable identifier of the logical policy;
- `version` — the unique version identifier within that policy namespace;
- `owner`;
- `scope`;
- `lifecycle_stage` — the canonical lifecycle stage of this specific Policy Version, as defined in §14;
- `status` — the operational status of this specific Policy Version, as defined in §14;
- creation metadata;
- effective date;
- integrity information;
- `review_status` — the current state of periodic policy review;
- `last_reviewed_at` — timestamp of the most recently completed periodic review;
- `next_review_due_at` — timestamp by which the next periodic review is due.

The `lifecycle_stage` and `status` SHALL be maintained per Policy Version. Neither attribute SHALL be maintained as a lifecycle state of the `policy_id` namespace itself. The canonical Policy Object schema in §15.1 SHALL remain limited to its defined content fields; `lifecycle_stage`, `status` and the periodic review attributes are accompanying Policy Version governance attributes and SHALL NOT be treated as additional canonical Policy Object fields.

Each Policy Version subject to periodic review SHALL have a review schedule established by its applicable governance requirements or Compliance Profile. The canonical `review_status` values SHALL be:
```text
enum[NOT_DUE, DUE, OVERDUE, IN_PROGRESS]
```

- `NOT_DUE` — the next periodic review due date has not been reached;
- `DUE` — the due date has been reached, the review has not formally commenced, and any applicable completion deadline has not passed;
- `IN_PROGRESS` — the periodic review has formally commenced and remains incomplete within any applicable completion deadline;
- `OVERDUE` — the applicable review completion deadline has passed and the review remains incomplete, whether or not it has commenced.

The review status SHALL be determined from the applicable review schedule, due date, completion deadline where defined, and recorded review activity. The applicable governance requirements SHALL define any completion deadline or permitted period for completing a review after its due date. The review status SHALL NOT replace or modify `lifecycle_stage` or operational `status`.

Completion of a periodic review SHALL be recorded with its completion timestamp, accountable reviewer, outcome and supporting evidence. Completion SHALL establish the next review due date in accordance with the applicable review schedule.

Events requiring an out-of-cycle review SHALL be handled under the applicable governance requirements, even where the next periodic review is not yet due.

An overdue review SHALL be recorded and escalated in accordance with applicable governance requirements. `OVERDUE` alone SHALL NOT automatically revoke, expire, retire or otherwise invalidate a Policy Version. Any resulting policy change, restriction or withdrawal SHALL follow the applicable policy lifecycle and authorization requirements.

Policy versions SHALL be distinguishable and attributable. The runtime SHALL be able to identify the exact Policy Version used for an authorization decision. A new version SHALL have its own lifecycle and status and SHALL NOT inherit the lifecycle stage or status of another version merely because it shares the same `policy_id`.

The canonical operational status values are:
```text
enum[PENDING, ACTIVE, SUPERSEDED, REVOKED, EXPIRED, RETIRED]
```
Their applicability and relationship to lifecycle stages are defined in §14.

---

## 14. Policy Lifecycle

The canonical lifecycle SHALL apply independently to each Policy Version and each version of a Policy Set. The lifecycle state SHALL be recorded in the versioned governance metadata of the applicable object.

The canonical lifecycle stages, in their ordinary forward order, are:
```text
enum[DRAFT, VALIDATION, REVIEW, APPROVAL, PUBLICATION, DISTRIBUTION,
     RUNTIME_ACTIVATION, MONITORING, RETIRED]
```

The canonical operational status enum is:
```text
enum[PENDING, ACTIVE, SUPERSEDED, REVOKED, EXPIRED, RETIRED]
```

`lifecycle_stage` and `status` are separate attributes with distinct meanings. `lifecycle_stage` records the governance stage reached by the specific version. `status` records its operational condition and authorization eligibility. Neither attribute SHALL be used as a substitute for the other.

### 14.1 Lifecycle Stage Semantics

The lifecycle stages SHALL have the following meanings:

- **DRAFT** — the version is being authored and is not submitted for formal validation.
- **VALIDATION** — the version is undergoing required structural, semantic, security and dependency validation.
- **REVIEW** — the validated version is undergoing the applicable governance review.
- **APPROVAL** — the version is subject to the required approval decision and evidence.
- **PUBLICATION** — the approved version is formally published as an immutable policy artifact.
- **DISTRIBUTION** — the published version is being distributed to its designated policy consumers or environments.
- **RUNTIME_ACTIVATION** — the distributed version is undergoing the checks required before it can become active for runtime authorization.
- **MONITORING** — the successfully activated version is monitored while it remains in operational use.
- **RETIRED** — the version has reached its terminal lifecycle stage and SHALL NOT be reactivated.

A Policy Version SHALL NOT become eligible for runtime authorization solely because it was created, validated, reviewed, approved, published or distributed. Runtime authorization eligibility requires successful completion of the `RUNTIME_ACTIVATION` checks and the `ACTIVE` operational status, subject to all other applicable CAIC controls.

### 14.2 Operational Status Semantics

The operational statuses SHALL mean:

- **PENDING** — the version has not completed successful runtime activation. It SHALL NOT authorize execution.
- **ACTIVE** — the version has successfully completed runtime activation and is eligible for use subject to all other applicable controls.
- **SUPERSEDED** — the version has been replaced by a successor version. It SHALL NOT be used for new authorization decisions. The successor version SHALL be identified where one exists.
- **REVOKED** — a version that reached `RUNTIME_ACTIVATION` has had its authorization withdrawn through governance revocation. Its lifecycle stage SHALL be `RETIRED`.
- **EXPIRED** — an explicitly established validity period or expiry condition applicable to the version has ended or been met. Its lifecycle stage SHALL be `RETIRED`.
- **RETIRED** — the version has been voluntarily or administratively withdrawn or abandoned without being classified as revoked, expired or superseded. Its lifecycle stage SHALL be `RETIRED`.

A Policy Version SHALL be assigned the `EXPIRED` status only where its applicable validity period or expiry condition is established by its approved governance metadata, an applicable approved Policy Set or configuration binding, or another authoritative governance instrument. The expiry criterion SHALL be sufficiently explicit to permit deterministic evaluation. An effective date alone SHALL NOT establish an expiry date or condition. Where no applicable validity period or expiry condition has been established, the Policy Version SHALL NOT be treated as expired solely through the passage of time.

`SUPERSEDED` SHALL persist as the operational status after a version is superseded, including if that version subsequently reaches the `RETIRED` lifecycle stage. The combination `MONITORING` + `SUPERSEDED` identifies a replaced version that has not yet reached its terminal lifecycle stage; `RETIRED` + `SUPERSEDED` identifies a replaced version that has also been retired.

`REVOKED` SHALL be used only for a version that reached `RUNTIME_ACTIVATION`. A governance withdrawal before that stage SHALL be recorded as `lifecycle_stage=RETIRED` and `status=RETIRED`. A revocation after activation SHALL set `lifecycle_stage=RETIRED` and `status=REVOKED`.

### 14.3 Permitted Lifecycle Transitions

Ordinary forward progression SHALL follow the sequence below and SHALL NOT skip a mandatory intermediate stage:
```text
DRAFT
  → VALIDATION
  → REVIEW
  → APPROVAL
  → PUBLICATION
  → DISTRIBUTION
  → RUNTIME_ACTIVATION
  → MONITORING
  → RETIRED
```

Before `PUBLICATION`, an explicit rollback MAY move a version from its current lifecycle stage to any earlier lifecycle stage. Every rollback SHALL be an explicit operation, SHALL record its rationale, and SHALL produce an attributable audit event. A rollback SHALL NOT bypass the validation, review or approval requirements applicable to subsequent forward progression.

At any lifecycle stage other than `RETIRED`, the version MAY be moved directly to `RETIRED` for withdrawal, abandonment, expiry or revocation, as applicable. The resulting operational status SHALL comply with §14.2.

The following transitions are prohibited:
- any transition out of `RETIRED`;
- any rollback after `PUBLICATION`;
- ordinary forward progression that skips a mandatory intermediate lifecycle stage;
- reactivation of a version whose lifecycle stage is `RETIRED`.

After `PUBLICATION`, the content of the Policy Version SHALL be immutable. Any correction or substantive change SHALL require a new Policy Version under the same or a new `policy_id`, as applicable. The new version SHALL begin at `DRAFT` and SHALL have its own lifecycle and status.

### 14.4 Lifecycle and Operational Status Constraints

The following matrix defines the permitted status for each lifecycle stage:

| `lifecycle_stage` | Permitted `status` |
| --- | --- |
| DRAFT | PENDING |
| VALIDATION | PENDING |
| REVIEW | PENDING |
| APPROVAL | PENDING |
| PUBLICATION | PENDING |
| DISTRIBUTION | PENDING |
| RUNTIME_ACTIVATION | PENDING, ACTIVE |
| MONITORING | ACTIVE, SUPERSEDED |
| RETIRED | RETIRED, REVOKED, EXPIRED, SUPERSEDED |

The following invariants SHALL apply:
- `ACTIVE` SHALL occur only with `RUNTIME_ACTIVATION` or `MONITORING`, and only after successful runtime activation checks.
- `PENDING` SHALL occur only before successful runtime activation and SHALL NOT confer runtime authorization eligibility.
- `SUPERSEDED` SHALL occur only with `MONITORING` or `RETIRED`. Where supersession becomes effective while the predecessor is at `RUNTIME_ACTIVATION`, its transition to `MONITORING` and `SUPERSEDED` SHALL be recorded as one coordinated lifecycle/status transition; the predecessor SHALL NOT remain at `RUNTIME_ACTIVATION` with `SUPERSEDED` status.
- `REVOKED` and `EXPIRED` SHALL occur only with `RETIRED`.
- `RETIRED` status SHALL occur only with `RETIRED` lifecycle stage.
- A version with `lifecycle_stage=RETIRED` SHALL never become eligible for runtime authorization again.

A transition to `RETIRED` SHALL generate an auditable event recording at least the version identity, previous lifecycle stage, resulting operational status, timestamp, responsible authority or actor, and reason. This event SHALL preserve whether the version was withdrawn before activation or was retired after reaching an operational stage. No additional `revoked_at_stage` field is required.

The `REVOKED` and `SUPERSEDED` statuses identify governance and operational conditions only. Their effects on already-running executions, including continuation, suspension, termination or reauthorization, SHALL be determined by the applicable runtime and execution protocols and are not defined by this lifecycle section.

### 14.5 Policy Set Lifecycle

Each Policy Set version SHALL maintain its own `lifecycle_stage` and `status` under the same canonical stages, operational status values, permitted transitions and terminal-state rules defined in this section. These attributes SHALL apply per Policy Set version, not to the Policy Set identifier namespace.

A Policy Set version SHALL NOT be treated as a Policy Object or as an independent authorization decision. Its lifecycle governs the approval, publication, distribution and activation of that versioned policy configuration. Requirements governing the lifecycle states and operational status of member Policy Versions at Policy Set runtime activation are addressed by the applicable Policy Set activation requirements.

---

### 14.6 Supersession Effective Time and Successor Binding

A supersession SHALL identify the exact predecessor Policy Version and its exact successor Policy Version. Where a Policy Set is replaced, the supersession SHALL identify the exact predecessor and successor Policy Set versions and their respective immutable compositions.

The authoritative supersession event SHALL record, at minimum:
- predecessor and successor object identifiers and exact versions;
- the affected Policy Set composition and Policy Configuration Binding, where applicable;
- the execution scopes to which the replacement applies;
- the approved supersession effective time;
- the successor's successful runtime-activation evidence;
- the responsible authority, reason, timestamp of the governance decision, and integrity-protected evidence reference.

The supersession effective time SHALL NOT precede successful runtime activation of the successor version and completion of all applicable activation checks. Where an approved change establishes a future effective time, the predecessor SHALL remain applicable until that time, subject to all other validity conditions. The effective time SHALL be authoritative and immutable; a Runtime's detection and enforcement times SHALL be recorded separately and SHALL NOT redefine it.

At the supersession effective time, the predecessor SHALL acquire `status=SUPERSEDED` and SHALL cease to authorize new or subsequent Controlled Actions within the affected scopes. A Policy Set member change SHALL be represented by a new Policy Set version with an exact composition; implementations SHALL NOT mutate an active Policy Set composition in place.

The consequences for an already-active Execution, including completion of an atomic step, safe stop, suspension, termination, and reauthorization, SHALL follow CAIC-A23 §28.2 and CAIC-A16 §28.2. Supersession SHALL NOT retroactively alter decisions or evidence created before its effective time.

## 15. Policy Object

Every normative CAIC policy SHALL be representable as a structured Policy Object. At minimum, the Policy Object SHALL contain:
- Policy Identifier;
- Version;
- Category;
- Enforcement Stage;
- Scope;
- Subject;
- Resource;
- Action;
- Constraints;
- Obligations;
- Decision;
- Metadata.
These fields are part of the normative CAIC policy representation.

### 15.1 Typed Semantics of the Policy Object

The Policy Object SHALL be interpretable according to the following type contract. The contract is normative at the field-type level. The specific serialization (YAML, JSON, Rego, Cedar) is implementation-dependent provided that the semantic requirements are preserved.
```text
PolicyObject:
  policy_id:    string (required, unique)
  version:      string (required, semver-compatible)
  category:     enum[GLOBAL_FORBIDDEN, AUTONOMY_CONTROL, TOOL_GOVERNANCE,
                    DATA_PROTECTION, EXECUTION_CONTROL, NETWORK_CONTROL,
                    HUMAN_APPROVAL, EMERGENCY_CONTROL, SOVEREIGNTY_CONTROL]
                (required; implementation-defined additional categories MAY be used
                 as permitted by §55)
  enforcement_stage: enum[PRE, RUNTIME, POST, BOTH] (required)
  scope:        enum[GLOBAL, JURISDICTION, DOMAIN, SYSTEM, EXECUTION, ACTION] (required)
  subject:      { type: enum[User, AI_Agent, Workload, Runtime, Service,
                             MCP_Server, Tool, RAG_Source, Network_Endpoint] (required),
                  id:   string (required) } (required)
  resource:     { type: enum[File, Directory, API, Database, Model, Container,
                             Secret, Token, Shell, Memory, Network,
                             External_Service, Tool, MCP_Resource, RAG_Collection] (required),
                  id:   string (required) } (required)
  action:       { type: enum[READ, WRITE, EXECUTE, CONNECT, INVOKE,
                             SEARCH, RETRIEVE, GENERATE, DEPLOY, DELETE, SPAWN,
                             APPROVE, ISSUE] (required) } (required)
  constraints:  map<string, ConstraintValue> (required)
  obligations:  list<enum[Audit, Approval, Notification, Encryption, Redaction,
                          Runtime_Isolation, Human_Review, Session_Termination,
                          Monitoring, Tracing]> (required)
  decision:     enum[ALLOW, DENY, REQUIRE_APPROVAL, REQUIRE_ISOLATION,
                     REQUIRE_HUMAN_REVIEW, TERMINATE_EXECUTION] (required)
  metadata:     map<string, string> (required)
```

For a Policy Object with category `HUMAN_APPROVAL`, the `constraints` map SHALL support the following typed attributes:

```text
approval_mode:      enum[BLOCKING, DEFERRED]
human_review_mode:  enum[BLOCKING, DEFERRED]
```

- `approval_mode` SHALL be defined whenever the Policy Object imposes an Approval requirement.
- `human_review_mode` SHALL be defined whenever the Policy Object imposes a Human Review requirement.
- Where both requirements apply, each mode SHALL be defined independently. One mode SHALL NOT determine or substitute for the other.
- A mode attribute SHALL NOT be interpreted as applicable where its corresponding requirement is absent.
- Missing, invalid, unsupported or ambiguous mode values SHALL NOT authorize deferred fulfillment and SHALL result in the applicable blocking decision.

ConstraintValue SHALL be a scalar, a list of identifiers, or a bounded predicate. Conditions governing policy applicability SHALL be expressed as bounded predicates within the constraints map; a separate conditions field is not part of the canonical Policy Object schema.

Each constraint type used in a Policy Object SHALL be explicitly declared by the policy.

The declaration SHALL establish:
- the constraint type identifier;
- the permitted value structure and data types;
- the normative semantics of the constraint;
- whether it defines policy applicability or execution restrictions;
- the applicable evaluation and enforcement requirements.

A constraint type that is undeclared, unknown, unsupported or insufficiently defined SHALL NOT be silently ignored, accepted or assigned an assumed interpretation.

A Policy Object containing such a constraint type SHALL be considered invalid for activation and authorization use until the issue is resolved.

A bounded predicate SHALL be a finite, deterministic logical expression evaluated exclusively against explicitly declared policy constraints and trusted attributes available in the applicable Policy Evaluation Context.

A bounded predicate SHALL:
- use explicitly defined comparison and logical operators;
- reference only declared attributes and values;
- have a determinable evaluation scope;
- operate within implementation-enforced limits on expression size, evaluation depth and computational resources;
- produce a deterministic result for identical inputs.

The minimum supported operator set SHALL include:
- EQ — equality;
- NE — inequality;
- GT — greater than;
- GTE — greater than or equal to;
- LT — less than;
- LTE — less than or equal to;
- IN — membership in a defined collection;
- AND — logical conjunction;
- OR — logical disjunction;
- NOT — logical negation.

Additional operators MAY be supported provided that their semantics are explicitly defined, deterministic and compatible with this protocol.

Comparison operators SHALL operate only on compatible value types. Ordering comparisons SHALL be applied only to types for which an ordering is explicitly defined.

Predicate evaluation SHALL use three-valued logic:
- TRUE — the predicate is established as true;
- FALSE — the predicate is established as false;
- UNKNOWN — the predicate cannot be reliably evaluated because required information is missing, invalid, unverifiable or otherwise indeterminate.

UNKNOWN SHALL remain distinct from both TRUE and FALSE and SHALL NOT be interpreted as TRUE or used to establish authorization.

The logical operators SHALL preserve three-valued semantics:
- NOT UNKNOWN SHALL return UNKNOWN;
- AND SHALL return FALSE if any operand is FALSE, TRUE if all operands are TRUE, and UNKNOWN otherwise;
- OR SHALL return TRUE if any operand is TRUE, FALSE if all operands are FALSE, and UNKNOWN otherwise.

A bounded predicate SHALL NOT:
- execute arbitrary code or invoke external programs;
- perform network requests or access external services during evaluation;
- modify the Policy Object, Policy Evaluation Context or execution state;
- depend on undeclared attributes, hidden state or nondeterministic inputs.

Where a required predicate evaluates to UNKNOWN, the affected condition SHALL NOT be treated as established. Where that condition is necessary to establish authorization or determine the applicability of a mandatory restriction, the applicable authorization SHALL follow the fail-secure requirements of this protocol.
The field-level enumeration MAY be extended in future revisions of CAIC-A3. Extended values SHALL preserve semantic compatibility with the types above.

The `category` field SHALL identify exactly one primary policy category for each Policy Version. Its value SHALL be one of the minimum mandatory categories defined in §55 or an additional category explicitly defined by the implementation in accordance with §55.

The `enforcement_stage` field SHALL identify when the policy is applicable for enforcement:
- `PRE` — before the controlled action is executed;
- `RUNTIME` — during execution of the controlled action;
- `POST` — after completion of the controlled action;
- `BOTH` — both before execution and after completion of the controlled action.

`BOTH` SHALL represent the combination of `PRE` and `POST` and SHALL NOT, by itself, imply `RUNTIME` enforcement.

Where prevention is required, the applicable policy controls SHALL be enforced before the controlled action. `POST` enforcement SHALL NOT replace mandatory `PRE` authorization.

### 15.2 Lethal Trifecta Attribution

Lethal Trifecta conditions (untrusted input + sensitive data access + external tool/action capability) are normatively defined in CAIC-A2 §20.
CAIC-A3 policies SHALL be capable of expressing and enforcing the resulting autonomy ceiling as a policy constraint (see §20), but the trifecta condition itself is owned by CAIC-A2.
CAIC-A7 §11 references CAIC-A2 §20 for the definition of the Lethal Trifecta; CAIC-A3 remains the source of the enforcement-as-policy mechanism.
---


### 15.3 Policy Set Object and Policy Configuration Binding

A Policy Set SHALL be a distinct, versioned governance object identifying a coherent collection of Policy Objects intended to govern a defined application configuration. Each Policy Set version SHALL have its own lifecycle and operational status under §14. A Policy Set MAY contain member Policy Objects at different Scope Levels.

The Policy Set schema SHALL include, at minimum:

```text
PolicySet:
  policy_set_id: string (required, unique)
  version: string (required, immutable after publication)
  policies: (required, non-empty list)
    - policy_id: string (required)
      policy_version: string (required)
  scopes: list<enum[GLOBAL, JURISDICTION, DOMAIN, SYSTEM, EXECUTION, ACTION]>
         (required, non-empty, unique values)
  owner: identity (required)
  lifecycle_stage: enum[DRAFT, VALIDATION, REVIEW, APPROVAL, PUBLICATION,
                        DISTRIBUTION, RUNTIME_ACTIVATION, MONITORING, RETIRED] (required)
  status: enum[PENDING, ACTIVE, SUPERSEDED, REVOKED, EXPIRED, RETIRED] (required)
  approval_reference: reference to the applicable CAIC-A12 G3 Policy Set approval record
                      (required from the APPROVAL lifecycle_stage onward)
  effective_period:
    effective_from: timestamp (required)
    effective_until: timestamp (where applicable)
  integrity: integrity information (required)
```

The `policies` list SHALL contain at least one member Policy Object reference.

Each member reference SHALL identify an exact `policy_id` and `policy_version` pair. The pair SHALL be unique within the Policy Set.

A Policy Set SHALL reference no more than one version of the same `policy_id`.

A change to the referenced version of a member Policy Object SHALL require a new Policy Set version in accordance with this section. Implementations SHALL NOT automatically replace, resolve or upgrade a referenced Policy Version to another version.

The `lifecycle_stage` and `status` SHALL be maintained per Policy Set version and SHALL conform to the transition and applicability constraints in §14. The Policy Set identifier namespace SHALL NOT have a separate lifecycle stage or operational status.

Each member Policy Object SHALL have a Scope Level included in the Policy Set `scopes` list. The Policy Set SHALL NOT change the Scope Level, authority or decision semantics of any member Policy Object. Inclusion of a Scope Level in `scopes` SHALL NOT, by itself, establish that every policy at that level applies to a given subject, resource, action or execution.

The `policy_version` recorded for each member SHALL be the exact published version of that Policy Object at the time of Policy Set publication. Each member Policy Object SHALL have its own valid approval evidence. A Policy Set approval SHALL reference the approvals of all member Policy Objects. A Policy Set approval SHALL NOT override or substitute for any member Policy Object approval. Both approvals SHALL be valid at activation time.

At Policy Set runtime activation, each member Policy Version SHALL have:

- `lifecycle_stage=RUNTIME_ACTIVATION` or `lifecycle_stage=MONITORING`;
- `status=ACTIVE`.

A member Policy Version in any other lifecycle stage or operational status SHALL NOT be admissible for Policy Set runtime activation.

The lifecycle stage and operational status of the Policy Set itself SHALL NOT substitute for or alter these requirements applicable to its member Policy Versions.

Policy Set runtime activation SHALL be atomic with respect to the complete Policy Set composition.

A Policy Set version SHALL transition to `status=ACTIVE` only after all required activation checks have been successfully completed for the Policy Set itself, every referenced member Policy Version, and the applicable Policy Configuration Binding.

If any required activation check fails, remains incomplete, or produces an unknown or unverifiable result, the Policy Set SHALL remain `status=PENDING` and SHALL NOT become eligible for runtime authorization.

Partial activation of a Policy Set or activation of only a subset of its member Policy Versions SHALL NOT be permitted.

Implementations SHALL NOT silently omit, replace, resolve or substitute any member Policy Version or modify the approved Policy Set composition as a means of completing activation.

A new Policy Set version SHALL be required when any of the following occurs:
(a) a member Policy Object is added to or removed from the Policy Set;
(b) the referenced version of a member Policy Object changes;
(c) the set of Scope Levels recorded in `scopes` changes.

A change to a Policy Object that is not a member of the Policy Set, or a change to an external configuration component, SHALL NOT by itself require a new Policy Set version. Published Policy Set versions SHALL be immutable.

The **Policy Configuration Binding** is a separate schema-defined binding object. It is not a Policy Object or a Policy Set and SHALL NOT alter the content or version of either.

```text
PolicyConfigurationBinding:
  policy_set_id: string (required)
  policy_set_version: string (required)
  transaction_id: string (required)
```

The binding SHALL identify the exact Policy Set version applied by the identified configuration transaction. A new configuration transaction MAY reference the same Policy Set version where the Policy Set content and membership have not changed. The `transaction_id` identifies the configuration transition; it SHALL NOT be treated as a Policy Set version or as a per-request transaction identifier. It is the canonical configuration transaction value required by CAIC-A16 §11 and SHALL be carried by CAIC-A28 as `config_transaction_id`.

A **Policy Decision Reference** SHALL identify the authoritative Policy Decision Object defined by CAIC-A28 §34 through its `decision_id`. It SHALL resolve to evidence preserving the exact Policy Set identifier and version, all evaluated member Policy Object identifiers and versions, and the applicable Policy Configuration Binding. A Policy Decision Reference records the policy-evaluation result; it SHALL NOT by itself constitute Runtime Authorization or grant execution authority. The `authorization_decision_ref` defined by CAIC-A23 §51 SHALL remain a separate reference to the authoritative Runtime Authorization Decision under CAIC-A16 §27. Neither reference SHALL substitute for the other.

Policy decision evidence SHALL reference the applicable Policy Set identifier and version, the exact member Policy Object identifiers and versions evaluated, the applicable Policy Configuration Binding, and the Policy Decision Reference.

## 16. CAIC Policy Description Language (CPDL)

The standard defines CPDL (CAIC Policy Description Language) as the normative logical representation of policy.
CPDL is owned by CAIC-A3 and is defined in this section. CAIC-A28 defines its machine-executable (Policy-as-Code) instantiation and SHALL reference this section as the canonical definition of CPDL.
CPDL SHALL represent the semantic requirements of this protocol independently from any particular enforcement engine.
A compliant implementation MAY compile or translate CPDL into another policy language provided that the resulting behavior remains semantically equivalent to the CAIC policy.
The canonical expansion of the CPDL acronym is CAIC Policy Description Language. Alternative expansions SHALL NOT be used in normative CAIC documents.
---

## 17. Policy Subjects

Supported policy subject types SHALL include:
- User;
- AI Agent;
- Runtime;
- Service;
- Workload;
- MCP Server;
- Tool;
- RAG Source;
- Network Endpoint.
Additional subject types MAY be defined provided that they do not weaken the normative policy model.
---

## 18. Policy Resources

Supported resource types SHALL include:
- Files;
- Directories;
- APIs;
- Databases;
- Models;
- Containers;
- Secrets;
- Tokens;
- Shell;
- Memory;
- Network;
- External Services;
- Tools;
- MCP Resources;
- RAG Collections.
A policy MAY define additional resources where required by the deployment.
---

## 19. Policy Actions

Supported policy actions SHALL include:
- Read;
- Write;
- Execute;
- Connect;
- Invoke;
- Search;
- Retrieve;
- Generate;
- Deploy;
- Delete;
- Spawn;
- Approve;
- Issue.

Domain-specific operation identifiers SHALL map to the canonical action types above. For example, `approve_credit` SHALL map to `APPROVE`; `issue_loan` SHALL map to `ISSUE`; `modify_contract` SHALL map to `WRITE`; `delete_production_data` SHALL map to `DELETE`; `execute_unapproved_transaction` SHALL map to `EXECUTE`; and `access_restricted_data` SHALL map to `READ`. The domain-specific identifier and target resource SHALL remain available in the policy representation and evidence; mapping SHALL NOT remove the operation's specific constraints or authorization requirements.

Actions SHALL be interpreted according to their actual execution effect. A harmless-looking action name SHALL NOT be used to conceal a materially higher-impact operation.
---

## 20. Policy Constraints

Policies MAY define constraints including:
- Execution Profile;
- Runtime Profile;
- Isolation Profile;
- Network Profile;
- Data Classification;
- Time Limits;
- Token Limits;
- Tool Allowlist;
- Resource Limits;
- Transaction Limits;
- Geographic Restrictions;
- Jurisdiction Restrictions;
- Human Approval Requirements;
- Autonomy Ceiling.
Execution Profile and Runtime Profile SHALL be interpreted consistently with the definitions in CAIC-A1 §1.1. Runtime-security characteristics and enforcement requirements are defined by CAIC-A16; execution scope and its binding to the authorized execution are defined by CAIC-A23.
Constraints SHALL be enforced at the applicable control boundary.
A policy constraint on Autonomy Ceiling SHALL NOT exceed the applicable ceiling established under CAIC-A2 §12. Where the Lethal Trifecta condition defined in CAIC-A2 §20 applies, the autonomy ceiling constraint SHALL be interpreted as the applicable maximum and SHALL NOT be raised by a lower-scope policy (see §24.1).
---

## 21. Policy Obligations

A policy decision MAY impose mandatory obligations. Supported obligations SHALL include:
- Audit;
- Approval;
- Notification;
- Encryption;
- Redaction;
- Runtime Isolation;
- Human Review;
- Session Termination;
- Monitoring;
- Tracing.

The timing of each mandatory obligation SHALL be explicitly established by the applicable policy semantics and SHALL be consistent with the policy's enforcement_stage defined in §15.1.

A mandatory PRE obligation SHALL be fulfilled before the affected action is authorized to proceed.

RUNTIME obligations SHALL be enforced during execution. POST obligations SHALL be fulfilled after completion of the affected action.

Completion of authorization SHALL be distinguished from fulfillment of obligations. Authorization MAY be complete while RUNTIME or POST obligations remain outstanding, provided that all mandatory PRE obligations have been satisfied.

Outstanding obligations SHALL remain subject to enforcement, tracking and auditable fulfillment.

For each deferred obligation, the implementation SHALL maintain an authoritative record in the relevant workflow or task-management system, or in an equivalent system of record. The record SHALL be linked to the originating Policy Decision Object (`decision_id`) and the associated `execution_id`. It SHALL make the current obligation status and its fulfillment state determinable. Where applicable, it SHALL identify the obligation, its required fulfillment criteria and deadline, the status and attributable status changes, and the evidence supporting fulfillment. This requirement does not prescribe a particular workflow engine, storage technology, record format, or separate Obligation Object schema.

### Deferred Obligation Record — Authoritative Record Requirements

Each deferred obligation of type `Approval` or `Human_Review` SHALL be represented by one authoritative Deferred Obligation Record maintained in the workflow/task-management system identified above. The record SHALL be the authoritative source for the obligation's identity, type, scope, deadline, current status, status history, and fulfillment or failure evidence. It SHALL be linked to the originating Policy Decision Object and the associated `execution_id`. The record is a typed record within the existing workflow/task-management system; this requirement SHALL NOT be interpreted as creating a separate governance entity, a second status system, or an Execution Object lifecycle state.

The authoritative record SHALL contain, at minimum, the following fields or verifiably equivalent representations:

- `obligation_id` — a unique, stable identifier for the obligation within the authoritative record;
- `obligation_type` — exactly one of `Approval` or `Human_Review`;
- `execution_id` and `execution_context_ref` — binding the obligation to the originating execution and its applicable execution context;
- `policy_basis_ref` — a resolvable reference to the applicable Policy Object, its exact version, and the specific provision imposing or governing the obligation;
- `originating_policy_decision_object_ref` — a resolvable reference to the specific originating Policy Decision Object;
- `human_approval_policy_ref` — where a separate Human Approval Policy defines requirements applicable to an `Approval` obligation, a resolvable reference to that policy and its exact version; this field SHALL NOT be required for `Human_Review` or where no separate Human Approval Policy defines the applicable requirements;
- `created_at`, `maximum_fulfillment_period`, and `fulfillment_deadline` — the creation time, applicable maximum period, and resulting absolute deadline;
- `required_authority` — the required role, authority, competence, and scope of the party permitted to fulfill the obligation, expressed independently of a particular person's identity;
- `scope_ref` and `scope_hash` — respectively, a resolvable reference to the authoritative obligation scope and an integrity value for that same scope;
- `dependent_actions` — either the concrete set of dependent actions or a deterministic, versioned, machine-readable rule from which that set can be reconstructed and verified;
- `exposure` and, where applicable, `residual_risk_decision_ref` — the exposure arising while fulfillment remains outstanding and the attributable decision accepting residual risk;
- `failure_consequences`, including the applicable expiry action and, where relevant, the documented compensation, containment, remediation, or restoration plan;
- `status` and an attributable, append-only `status_history`;
- `fulfillment_evidence_ref` — where fulfilled, a resolvable reference to evidence sufficient to verify the type-specific fulfillment criteria;
- `supersession_ref` — where superseded, a resolvable reference to the superseding obligation and the authorization basis under which it was established.

The references required by this section SHALL resolve to the exact underlying records or versioned content and SHALL be independently verifiable. A missing, ambiguous, mismatched, stale, or unverifiable mandatory reference SHALL render the affected obligation record invalid for fulfillment or enforcement purposes; it SHALL NOT be treated as evidence that the obligation has been fulfilled.

The obligation scope SHALL have one authoritative content representation identified by `scope_ref`. The `scope_hash` SHALL protect the integrity of that same content. Any scope representation carried in an Execution Contract, including `obligation_scope` under CAIC-A23 §15, SHALL represent the same scope and SHALL NOT establish a second or conflicting source of scope.

### Deferred Obligation Status and Lifecycle

The authoritative status of a Deferred Obligation Record SHALL be exactly one of: `OUTSTANDING`, `FULFILLED`, `OVERDUE`, `FAILED`, or `SUPERSEDED`. Record creation SHALL be represented as an attributable creation event and SHALL NOT require a separate `CREATED` status. Implementations SHALL NOT introduce alternative or parallel obligation status vocabularies for these two obligation types.

- `OUTSTANDING` — the obligation has been created, its fulfillment deadline has not passed, and valid fulfillment has not been recorded.
- `FULFILLED` — the applicable type-specific fulfillment criteria have been completed by a party with the required authority, and attributable evidence has been recorded and verified.
- `OVERDUE` — the fulfillment deadline has passed without valid fulfillment being recorded.
- `FAILED` — fulfillment has been definitively rejected, has become objectively impossible, or has otherwise definitively failed under the applicable obligation requirements.
- `SUPERSEDED` — the obligation has been validly replaced following a material change or other expressly permitted supersession process, with the replacement and its authorization basis recorded and verifiable.

The permitted status transitions SHALL be:

- `OUTSTANDING` → `FULFILLED`, `OVERDUE`, `FAILED`, or `SUPERSEDED`;
- `OVERDUE` → `FAILED` or `SUPERSEDED`;
- `FAILED` → `SUPERSEDED`.

No other transition SHALL be permitted. In particular, `OVERDUE`, `FAILED`, or `SUPERSEDED` SHALL NOT transition to `FULFILLED`. A late Approval or late completion of a Human Review SHALL NOT reclassify an obligation already classified as `OVERDUE` or `FAILED` as `FULFILLED`, erase or rewrite its failure history, or reverse consequences already applied. Any later supersession SHALL follow a permitted transition and preserve the complete preceding status and evidence history. An obligation SHALL NOT be classified as `CANCELLED` or `WAIVED`; administrative closure, timeout, non-response, reassignment, or workflow completion SHALL NOT discharge it.

For an `Approval` obligation, `FULFILLED` SHALL require a valid approval decision attributable to an approver or approval mechanism with the required authority, competence, independence, and scope. The decision SHALL be bound to the exact obligation, originating Policy Decision Object, `execution_id`, applicable Action Object version, action, execution context, and obligation scope. The approval decision and its evidence SHALL be recorded with the actual decision time. A submission, recommendation, acknowledgement, or invalid or out-of-scope approval SHALL NOT constitute fulfillment.

For a `Human_Review` obligation, `FULFILLED` SHALL require completion of the required review, a recorded review outcome, the identity and authority of the reviewing party, the evidence or materials reviewed, and the actual completion time. Merely opening, viewing, acknowledging, assigning, or marking a review task as seen SHALL NOT constitute fulfillment. The review outcome and supporting evidence SHALL be attributable and verifiable.

Where a reviewing party establishes, with attributable evidence, that the required review cannot be conducted because mandatory prerequisites are unavailable or have been rendered unrecoverable, the obligation SHALL be classified as `FAILED` under the impossibility provision. A determination that the review is inconvenient, low-priority, or otherwise avoidable through the reviewing party's own action or inaction, where the reviewing party could have obtained the missing prerequisites through reasonable effort, SHALL NOT constitute impossibility.

The maximum fulfillment period SHALL be established before an obligation is created. Where the applicable policy, Risk Class, or profile does not establish a maximum fulfillment period for an obligation type, the obligation SHALL NOT be created as an `OUTSTANDING` obligation with an open-ended deadline. Either an applicable maximum SHALL be established before creation, or creation SHALL be refused. Where multiple applicable mandatory sources establish different maximum fulfillment periods, the shortest applicable period SHALL prevail. The deadline SHALL be calculated from `created_at`, recorded as an absolute time, and SHALL NOT be reset, extended, or postponed by escalation, reassignment, re-notification, reviewer unavailability, or administrative handling.

Where a Deferred Obligation Record remains `OUTSTANDING` when its fulfillment deadline is reached, it SHALL transition to `OVERDUE` and generate the applicable attributable audit and monitoring events under CAIC-A10 §7.12, CAIC-A13 §41, and CAIC-A21 §41. If the record is already in any status from which `OVERDUE` is not a permitted transition under this section (including `FULFILLED`, `FAILED`, or `SUPERSEDED`), its existing status SHALL be preserved and no `OVERDUE` transition or corresponding event SHALL be generated. The deadline monitor SHALL operate independently of subsequent runtime requests. A transition to `FAILED` or `SUPERSEDED` SHALL be recorded as a distinct lifecycle event and SHALL preserve any preceding `OVERDUE` status. A late approval or review completion SHALL remain recorded as a late submission or completion, but SHALL NOT unblock dependent actions or authorize a new action.

Any new execution following an `OVERDUE` or `FAILED` obligation SHALL require a fresh authorization evaluation and a new applicable `ALLOW`. Where the new authorization basis imposes an obligation, a new Deferred Obligation Record SHALL be established and bound to that execution. The dependent action SHALL be included in the new authorization basis and SHALL have its own Execution Contract and Runtime Authorization Decision under CAIC-A16 and CAIC-A23. A late Approval or review completion SHALL NOT itself constitute authorization.

A record classified as `FULFILLED` SHALL remain supported by the required type-specific evidence. A record classified as `SUPERSEDED` SHALL identify the superseding record and the new authorization basis. The authoritative record and its status history SHALL be preserved in accordance with CAIC-A10 and the applicable retention and evidence-integrity requirements.



### Governed Task or Workflow Status

Where a deferred obligation applies to a governed task or workflow, the authoritative workflow/task-management record SHALL identify the specific governed task or workflow to which the obligation relates.

The authoritative workflow/task-management system SHALL maintain the workflow-level status independently of the Execution Object lifecycle. Where a deferred obligation remains outstanding, the governed task or workflow SHALL remain pending, as applicable under §§21.1–21.2. The workflow SHALL NOT be recorded as complete solely because the originating Controlled Action has reached a technical execution end state.

Where multiple deferred obligations apply to the same governed task or workflow, the workflow SHALL remain pending until all deferred obligations whose fulfillment is required for workflow completion have been validly fulfilled and recorded, or otherwise resolved through an expressly permitted supersession process.

The authoritative workflow/task-management record SHALL provide sufficient linkage to determine which governed task or workflow is affected, which deferred obligations remain outstanding, and whether the conditions for workflow completion have been satisfied.

The workflow/task-management system remains responsible for the authoritative workflow-level status. This requirement SHALL NOT introduce an additional Execution Object lifecycle state, prescribe a particular workflow engine or state model, or transfer workflow-status ownership to CAIC-A23 or CAIC-A16.

The originating Policy Decision Object SHALL remain an immutable record of the decision and obligations imposed. The current status or later fulfillment evidence SHALL be maintained in the linked workflow/task record and audit evidence; it SHALL NOT be represented by modifying the original Policy Decision Object.

The deferred Human Review and Approval obligations defined in §§21.1–21.2 SHALL remain subject to their specific conditions and restrictions. Nothing in this section SHALL permit deferred fulfillment where pre-execution blocking is mandatory.

### 21.1 Decision Type REQUIRE_HUMAN_REVIEW vs Obligation Type Human Review

The distinction between decision = REQUIRE_HUMAN_REVIEW (§22) and obligation = Human_Review attached to decision = ALLOW is:
- decision = REQUIRE_HUMAN_REVIEW blocks execution entirely pending completion of the required human review;
- obligation = Human_Review permits execution to proceed under CAIC-A16 controls while the review occurs asynchronously or post-hoc, but only where the applicable policy explicitly permits deferred review.

A deferred Human_Review obligation SHALL distinguish execution progress from workflow completion. The controlled action MAY reach its technical execution end state before the review is completed; however, the governed task or workflow SHALL remain pending, and any downstream action that depends on the review outcome SHALL remain blocked, until the authoritative Deferred Obligation Record for the review obligation validly transitions to `FULFILLED` in accordance with the permitted status transitions in §21. Deferred review SHALL NOT be treated as waived, optional, or satisfied merely because execution has ended.
A policy SHALL NOT use the obligation form where pre-execution blocking is mandated by the applicable Risk Classification (CAIC-A7) or by CAIC-A34 Human Oversight.
The choice between the two forms SHALL be explicitly declared in the applicable Human Approval Policy (§33). Absence of an explicit declaration SHALL default to the blocking form (decision = REQUIRE_HUMAN_REVIEW).

### 21.2 Decision Type REQUIRE_APPROVAL vs Obligation Type Approval

The distinction between decision = REQUIRE_APPROVAL (§22) and obligation = Approval attached to decision = ALLOW is:

- decision = REQUIRE_APPROVAL blocks execution entirely pending receipt of the required authorization from an authorized subject;

- obligation = Approval permits execution to proceed under CAIC-A16 controls while the required authorization is obtained asynchronously, but only where:

  (a) the applicable policy explicitly permits deferred approval within defined limits;

  (b) either the consequences of the provisionally authorized action can be fully reversed, contained, or compensated if approval is subsequently denied, OR any residual risk arising during the deferred-approval period is explicitly accepted by a subject authorized to accept that risk under the applicable Governance Profile. The risk acceptance SHALL be attributable to that subject and SHALL identify the affected action, resource, execution context, applicable Approval Policy and version, accepted risk, duration, conditions, and rationale. The applicable policy SHALL NOT itself constitute acceptance of residual risk; and

  (c) the applicable Approval Policy explicitly specifies a maximum fulfillment period for the Deferred Approval obligation. The maximum period SHALL be defined as a measurable duration and SHALL be justified by a documented assessment of the relevant risk, the consequences of delay, the nature and potential impact of the action, its reversibility or containment, the applicable Autonomy Level, and the operational capacity of the authorized reviewers.

#### Deferred Approval Admission — Availability and Capacity

New Controlled Actions SHALL be admitted under Deferred Approval only while the organization can demonstrate that the authorized approval mechanism specified by the applicable Approval Policy has sufficient availability and operational capacity to fulfil both outstanding and newly admitted Deferred Approval obligations within their applicable maximum fulfillment periods. This assessment SHALL consider the relevant obligations, their deadlines and risk, the actual availability and authority of the designated approvers or permitted approval mechanism, reviewer workload and competence, and the reasonably expected arrival of additional obligations. Queue size alone SHALL NOT determine whether sufficient capacity exists; no universal numerical threshold is established by this subsection.

Where the required approval mechanism is unavailable, its capacity is insufficient, or the organization cannot reliably establish that the obligations can be fulfilled within their applicable deadlines, new Controlled Actions SHALL NOT proceed under Deferred Approval. Such actions SHALL instead be subject to decision = REQUIRE_APPROVAL or a more restrictive outcome. Where the required approval cannot be obtained, the action SHALL remain blocked. This runtime admission restriction SHALL NOT amend the applicable Approval Policy, retroactively change an existing decision, or convert an existing Deferred Approval obligation into a different obligation type or state.

Existing Deferred Approval obligations SHALL remain subject to their original status, deadlines, dependencies and enforcement requirements. Approver unavailability or insufficient capacity SHALL NOT reset or extend their deadlines, constitute fulfillment, or permit automatic approval. Where the applicable Approval Policy permits an automated approval mechanism, its availability and capacity MAY be considered only if it continues to satisfy §23.2 and all other applicable requirements. Such a mechanism SHALL NOT replace mandatory human approval or human review.

#### Continuity of Outstanding Deferred Approval Obligations

An outstanding Deferred Approval obligation and its authoritative workflow/task record SHALL survive Kill Switch activation or other emergency termination, agent termination, tenant termination, AISO replacement, and Decommissioning. None of these events, nor the revocation or transfer of operational or governance authority, SHALL by itself cancel, waive, fulfill, or close the obligation, alter its status to a more permissive state, or erase its authoritative record.

The obligation SHALL remain assigned to an accountable authority and subject to its existing status, deadline, dependencies, and enforcement requirements until it is validly fulfilled or otherwise resolved through a process expressly permitted by this protocol and the applicable authoritative protocols. Reassignment or transfer of responsibility SHALL be documented and SHALL NOT constitute fulfillment. Where a successor authority has not yet been appointed or accepted the transfer, the organization retaining governance responsibility SHALL remain accountable for ensuring continuity; the obligation SHALL NOT become ownerless or be treated as closed.

The authoritative obligation record and linked evidence SHALL be retained, transferred, accessed, and disposed of only in accordance with the applicable requirements of CAIC-A10, CAIC-A25, CAIC-A29, and CAIC-A33. Termination or Decommissioning SHALL NOT, by itself, authorize deletion or destruction of those records or release of an applicable Preservation Hold.

### Deferred Approval Independence

Every Deferred Approval SHALL be obtained from an authorized approver who is independent of the agent, model, or other subject that initiated or requested the Controlled Action.

The approver SHALL NOT:
- be the requesting agent or model acting under another identity;
- be controlled by, or operate under the decision authority of, the requesting agent or model in relation to the approval;
- derive its approval decision solely from the recommendation, assessment, or asserted authorization of the requesting agent or model;
- permit the requesting agent or model to issue, modify, suppress, or attribute the approval decision.

A separate technical identity, organizational assignment, or approval workflow SHALL NOT, by itself, establish independence where the requesting agent or model retains effective control over the approver or its decision.

At the time Deferred Approval is issued, the approver's authenticated identity, current authorization, applicable role and approval scope SHALL be verified. Any competence, qualification, or eligibility requirements imposed by the applicable Governance Profile or Approval Policy SHALL also be verified.

An approval issued by a person or mechanism whose required authorization is suspended, revoked, expired, outside its authorized scope, or otherwise unverifiable SHALL NOT constitute valid fulfillment of the obligation.

Where the applicable Approval Policy permits an automated approval mechanism, that mechanism SHALL additionally satisfy all independence, identity, authority, and evidence requirements under §23.2.

AI-generated recommendations, assessments, confidence scores, or proposed approval outcomes MAY be provided to an approver as decision-support information, but SHALL NOT constitute or determine the approval decision. The approver SHALL exercise independent judgment within the applicable authority and scope, consistent with CAIC-A34 §38.

Where the required independence or authority cannot be established and verified, the Deferred Approval SHALL be treated as not obtained. The obligation SHALL remain outstanding or transition to the applicable overdue or failed status under this section and CAIC-A16 §28.5.

Nothing in this subsection SHALL permit automated approval where human approval or human review is mandatory under CAIC-A34 or another applicable requirement.

### Deferred Approval Execution Binding

Every Deferred Approval SHALL be attributable to the specific Deferred Approval obligation and the exact originating Controlled Action for which it is issued.

The approval evidence SHALL be bound to, at minimum:

- the authoritative `deferred_approval_obligation_id`;
- the originating Policy Decision Reference (`decision_id`);
- the associated `execution_id`;
- the exact `ao_version` and `action_id`;
- the immutable Execution Context reference;
- the approved action scope;
- the approving authority, decision, and actual decision timestamp.

The Runtime SHALL verify these bindings against the authoritative obligation record, the originating Execution Object, and the applicable Execution Contract before accepting the Approval as valid fulfillment.

An Approval SHALL NOT be transferred, reused, or interpreted as fulfillment for another obligation, Controlled Action, `execution_id`, Action Object version, or materially different Execution Context.

#### Group and Batch Approval

A single Approval SHALL NOT be treated as fulfillment of multiple Deferred Approval obligations or as authorization for multiple independent Controlled Actions merely because those actions are related, similar, or part of the same task or workflow.

Group or batch approval SHALL be prohibited unless a separate Batch Approval Object is explicitly defined and authorized under an applicable CAIC protocol.

Where such a batch mechanism is permitted, the Batch Approval Object SHALL:

- identify the exact, immutable set of included Controlled Actions and Deferred Approval obligations;
- preserve the individual execution bindings required by this subsection for every included action and obligation;
- provide a separately identifiable and verifiable approval decision and evidence binding for each included action and obligation;
- define how any change to the batch composition or to a material action or execution-context attribute invalidates the affected approval evidence and requires renewed approval;
- ensure that fulfillment of one included obligation does not, by itself, fulfill any other included obligation.

The Batch Approval Object SHALL NOT itself expand the scope of any individual approval or replace the individual Execution Contract and Runtime Authorization requirements applicable to each Controlled Action.

Missing, ambiguous, mismatched, or unverifiable execution bindings SHALL mean that the Deferred Approval has not been validly obtained. The obligation SHALL remain subject to its applicable status and enforcement requirements under this section and CAIC-A16 §28.5.

In addition to the action-specific conditions and limits established under this section, any Controlled Action permitted to proceed under Deferred Approval SHALL be subject to the aggregate Deferred Approval exposure controls under CAIC-A18 §30A. The applicable aggregate exposure capacity SHALL be verified and, where required, reserved before the originating Controlled Action proceeds. Compliance with an individual action budget or the conditions of an individual Approval Policy SHALL NOT exempt the action from aggregate exposure limits. Where the applicable aggregate exposure limit would be exceeded, or the available aggregate exposure capacity cannot be reliably established, the Controlled Action SHALL NOT proceed under Deferred Approval.

The maximum fulfillment period SHALL be measured from the creation of the authoritative obligation record. The record SHALL preserve the obligation creation timestamp and the resulting absolute deadline. The deadline SHALL NOT be reset, extended, or otherwise postponed by escalation, reassignment, re-notification, or other administrative handling of the obligation.

Where multiple applicable Approval Policies impose different maximum fulfillment periods, the shortest applicable period SHALL prevail, following the applicability, authority and scope determination under §24.6 and the constraint aggregation rule under §26.2. All distinct applicable mandatory requirements SHALL remain in force.

The Deferred Approval fulfillment deadline and any Human Oversight escalation timeout under CAIC-A34 §§27 and 51 SHALL be treated as separate and independently enforceable time limits.

The maximum time limits in CAIC-A34 §51 apply to the escalation timeout within its defined scope. They SHALL NOT, by themselves, establish, replace, extend, or reset the maximum fulfillment period for a Deferred Approval obligation.

Where an obligation is escalated, the applicable escalation timeout SHALL run independently of the Deferred Approval fulfillment deadline. Expiration of either time limit SHALL trigger the consequences applicable to that time limit. Expiration or completion of an escalation timeout SHALL NOT constitute Approval, fulfill the obligation, or extend the Deferred Approval fulfillment deadline.

A deferred Approval obligation SHALL NOT be used:

- where pre-execution approval is mandated by the applicable Risk Classification (CAIC-A7), CAIC-A12, or the applicable Approval Policy;

- as a substitute for REQUIRE_APPROVAL where the latter is applicable;

- for any Controlled Action classified as an Absolute Forbidden Action under §26.1. Such an action SHALL be subject to DENY and SHALL NOT be made permissible through either Blocking Approval or Deferred Approval;

- for any Controlled Action whose authorization relies on an exception-specific Autonomy Ceiling above L2 under CAIC-A2 §20. An exception to the L2 Autonomy Ceiling SHALL NOT itself authorize execution, waive any mandatory pre-execution approval, or make the action eligible for Deferred Approval;

- for any High-Risk Action within CAIC-A23 §30, including the categories identified there such as privilege changes, credential operations, and security-control changes. This Deferred Approval exclusion SHALL NOT, by itself, reclassify a Conditional Forbidden Action as Absolute or create an independent prohibition on the underlying action. Any such action that is otherwise permitted SHALL satisfy its applicable exception, authorization, and mandatory pre-execution approval requirements before execution;

- for an external action whose Reversibility sub-factor under CAIC-A7 §12.1 is classified HIGH or CRITICAL;

- for an action that crosses, changes, or materially affects an applicable sovereign or jurisdictional boundary, including relevant data residency, key control, access, or regional authority, where the applicable law, Sovereignty Profile, or competent governance authority prohibits the transition or requires prior authorization. Such a transition SHALL NOT be performed under Deferred Approval.

The restrictions above are cumulative with all other applicable constraints. A less restrictive Approval Policy, risk acceptance, exception, or human approval SHALL NOT waive them.

Where valid Approval has not been obtained within the specified maximum period, the required response SHALL be determined according to the current execution state of the originating Controlled Action and the effects already produced. Expiration of the Deferred Approval deadline SHALL NOT be interpreted as requiring suspension or termination of an Execution that has already been completed.

Where the originating Controlled Action remains in progress, or any further effects remain pending or capable of being produced, the Runtime SHALL prevent further unauthorized effects and apply the applicable suspension, termination, restriction, or controlled-state requirements under CAIC-A16 and CAIC-A23.

Where the originating Controlled Action has already completed, or its effects have already occurred, the organization SHALL initiate a documented post-execution consequence assessment without undue delay.

The assessment SHALL determine, as applicable:

- the actual execution outcome and the effects already produced;
- the affected resources, systems, persons, organizations, and other relevant parties;
- whether any effects remain ongoing or may produce further consequences;
- the actual and potential adverse impacts and residual risks;
- whether the effects can be reversed, contained, or otherwise restored to the original or an equivalent state;
- whether rollback, containment, remediation, restitution, compensation, or other corrective measures are technically feasible, safe, proportionate, and permitted by applicable requirements;
- whether the circumstances require a Compliance Finding, lifecycle review, incident assessment, or other mandatory governance or regulatory response.

Based on the assessment, a subject with the applicable authority under the Governance Profile SHALL determine and document the required disposition. The disposition SHALL identify the corrective, remedial, compensating, containment, or preventive measures to be taken, where applicable, or provide a reasoned determination that no additional measures are required.

Rollback or compensating action SHALL NOT be presumed to be appropriate or sufficient merely because it is technically available. The selected measure SHALL take account of its own potential consequences and SHALL NOT create greater or otherwise unacceptable harm. Compensation or mitigation alone SHALL NOT be represented as restoration of the original or an equivalent state where such restoration has not actually been achieved.

Where actual adverse impacts have occurred, the organization SHALL assess and address the need for appropriate remediation of affected parties, subject to applicable legal obligations and the organization's responsibility for the impact.

Where the circumstances satisfy, or provide reasonable grounds to suspect, the incident criteria under CAIC-A35 §5, the applicable incident identification, classification, and response requirements under CAIC-A35 SHALL be initiated. Expiration of a Deferred Approval deadline or the `OVERDUE` status alone SHALL NOT automatically constitute an AI Incident.

Any material governance decision to retain the effects of a completed action, accept residual consequences, or determine that no further remedial action is required SHALL be attributable to the competent authority and documented in accordance with CAIC-A38 §24. The decision SHALL identify its scope, rationale, affected system, relevant evidence, and any conditions or residual risks.

Such a decision SHALL NOT retroactively fulfill the Deferred Approval obligation, erase its `OVERDUE` or `FAILED` status, invalidate or rewrite the historical execution record, waive an applicable mandatory requirement, or replace any required Compliance Finding, lifecycle review, or incident response.

The assessment and disposition SHALL remain linked to the authoritative obligation record, originating Policy Decision Object, associated `execution_id`, and relevant audit and execution evidence.

The respective authority boundaries SHALL remain unchanged: CAIC-A3 governs the Deferred Approval obligation; CAIC-A5 governs Compliance Findings; CAIC-A13 governs AI System Lifecycle State and lifecycle review; CAIC-A16 governs runtime enforcement; CAIC-A23 governs Execution Object and execution semantics; CAIC-A35 governs incident response; and CAIC-A38 governs material governance decision records.

Expiration of the Deferred Approval fulfillment deadline without valid Approval SHALL establish the obligation status as `OVERDUE`. This status SHALL represent an expired, unapproved obligation and SHALL NOT be interpreted as `FULFILLED`, `SATISFIED`, or otherwise discharged.

No timeout, absence of response, escalation outcome, automated process, administrative action, or retrospective workflow closure SHALL constitute Approval or remove the `OVERDUE` status.

Any subsequent Approval or other governance decision SHALL be recorded with its actual decision time and SHALL NOT retroactively establish that the obligation was fulfilled within its original deadline or erase the `OVERDUE` status and its associated compliance consequences.

The implementation SHALL monitor each Deferred Approval obligation deadline independently of subsequent execution requests or other runtime activity. Where the deadline is reached and valid fulfillment has not been recorded, the authoritative workflow/task-management record SHALL be updated to `OVERDUE` without undue delay, unless the obligation has already been validly recorded as `FAILED` or `SUPERSEDED`. The status transition SHALL generate an attributable audit event of type `obligation_overdue` in accordance with CAIC-A10 §7.12. Detection of the deadline and recording of the resulting status SHALL NOT depend on a subsequent runtime enforcement request. The `obligation_overdue` event SHALL also be transmitted to CAIC-A21 for runtime monitoring and correlation as `DEFERRED_OBLIGATION_OVERDUE` under CAIC-A21 §§41, 44–46 and 59; this monitoring signal SHALL NOT replace the authoritative workflow status or the audit record maintained under CAIC-A10 §7.12.

Until the authoritative Deferred Obligation Record for the Approval obligation validly transitions to `FULFILLED` in accordance with the permitted status transitions in §21, the governed task or workflow SHALL remain pending, and any downstream action that depends on the approval outcome SHALL remain blocked. Deferred approval SHALL NOT be treated as waived, optional, or satisfied merely because execution has ended.

This is consistent with CAIC-A23 §29: post-hoc approval does not replace mandatory pre-execution approval. Residual-risk acceptance under paragraph (b) SHALL NOT permit circumvention of any mandatory pre-execution approval, legal restriction, or CAIC platform constraint.

The choice between the two forms SHALL be explicitly declared in the applicable Human Approval Policy (§33). Absence of an explicit declaration SHALL default to the blocking form (decision = REQUIRE_APPROVAL).

### 21.3 Deferred Admission Suspension

Deferred Admission Suspension is a mandatory scope-level runtime admission restriction that prevents new Controlled Actions from being admitted under Deferred Approval or Deferred Human Review within the affected scope.

It is an admission-control condition only. It SHALL NOT constitute an Execution Object lifecycle state, a Deferred Obligation Record status, a Policy Object or Policy Decision modification, or a revocation or retroactive amendment of an existing ALLOW decision. The applicable policy, its version, and the original authorization decision SHALL remain unchanged.

#### Mandatory Suspension Triggers

Deferred Admission SHALL be suspended within the affected scope when any of the following conditions is established:

(a) the applicable Governance Profile threshold for overdue Deferred Obligation Records is reached or exceeded, measured by count, aggregate exposure, or both, as specified by that Profile;

(b) the applicable aggregate Deferred Approval exposure threshold is reached or exceeded, as established under CAIC-A18 §30A;

(c) the required authorized approver or approval mechanism is unavailable, its operational capacity is insufficient, or that capacity cannot be reliably established, in accordance with CAIC-A34 §47;

(d) mandatory monitoring required to establish the safety and admissibility of Deferred Admission is unavailable, unverifiable, or has failed, as determined under CAIC-A21 §39.

The occurrence of any applicable trigger SHALL activate Deferred Admission Suspension without undue delay. The implementation SHALL NOT wait for a subsequent execution request or discretionary governance review before applying the restriction.

#### Scope

The canonical scope representation, matching semantics, and ACTIVATE, SCOPE_CHANGE, and RESUME operations SHALL conform to CAIC-A38 §24. The scope SHALL use the five dimensions defined there: tenant, AI System (or the explicit standalone-agent context), capability, obligation class, and approver pool. Tenant and AI System SHALL retain the hierarchy defined by CAIC-A38 §24; the remaining dimensions are orthogonal.

A trigger affecting one scope SHALL NOT automatically suspend Deferred Admission in an unrelated scope. Where multiple active suspensions overlap, all applicable restrictions SHALL remain effective. Resumption within one scope SHALL NOT remove another independently applicable suspension.

#### Consequences for New Actions

While Deferred Admission Suspension is active, no new Controlled Action within the affected scope SHALL be admitted under a Deferred Approval or Deferred Human Review obligation.

Where Deferred Admission Suspension affects a Deferred Approval requirement, the corresponding blocking decision SHALL be REQUIRE_APPROVAL. Where it affects a Deferred Human Review requirement, the corresponding blocking decision SHALL be REQUIRE_HUMAN_REVIEW.

Where both Approval and Human Review are required for the affected action, the primary blocking decision SHALL be resolved in accordance with §25. Every distinct mandatory Approval and Human Review requirement SHALL remain applicable and SHALL be satisfied before the action proceeds. Selection of the primary decision SHALL NOT discard, satisfy, or replace another required human-control condition.

REQUIRE_APPROVAL SHALL NOT substitute for REQUIRE_HUMAN_REVIEW, and REQUIRE_HUMAN_REVIEW SHALL NOT substitute for REQUIRE_APPROVAL.

The applicable blocking path MAY be used only where its required authority, availability, and safety and admissibility can be independently established. Where a required authorized approval subject or permitted approval mechanism is unavailable, a required human reviewer is unavailable, or mandatory monitoring prevents reliable confirmation of the safety and admissibility of the applicable blocking path, the action SHALL be BLOCKED or subject to a more restrictive outcome.

An applicable hard aggregate exposure limit under CAIC-A18 SHALL NOT be overridden or satisfied merely by obtaining blocking approval. Where that limit prohibits the action, the action SHALL remain BLOCKED.

A REQUIRE_APPROVAL decision obtained while Deferred Admission Suspension is active SHALL NOT itself re-establish a Deferred Approval or Deferred Human Review obligation for the affected scope. New deferred obligations within that scope MAY be established only after the suspension has been validly lifted.

#### Continuity and Non-Retroactivity

Suspension SHALL restrict admission of new actions only. It SHALL NOT cancel, fulfil, reset, extend, supersede, or otherwise alter existing Deferred Obligation Records, their status, deadlines, dependencies, fulfillment criteria, or historical evidence. Suspension SHALL NOT retroactively amend, revoke, or reinterpret an existing ALLOW decision. Existing obligations and their consequences SHALL remain governed by this section and CAIC-A16 §28.5.

#### Authoritative Decision and Audit Records

Each activation, material scope change, and resumption SHALL be represented by an attributable governance decision record under CAIC-A38 §24 and corresponding audit events under CAIC-A10 §7.14.

The authoritative active suspension applicable to a requested scope SHALL be deterministically resolved from the applicable CAIC-A38 §24 decision records. CAIC-A16 SHALL read and enforce that resolved condition; it SHALL NOT become the owner of the suspension state.

A missing, ambiguous, conflicting, stale, or unverifiable decision record SHALL NOT be interpreted as evidence that Deferred Admission is available. The affected admission SHALL remain suspended or be subject to a more restrictive outcome.

#### Resumption

The disappearance of a trigger, restoration of a service, reduction of a queue, or return of an approver SHALL NOT automatically lift a suspension.

Resumption SHALL require explicit authorization by the responsible governance authority under CAIC-A11, based on verified restoration of all conditions applicable to the affected scope and attributable evidence.

A resumption decision SHALL identify the exact suspension and the exact scope for which resumption is authorized. It SHALL NOT implicitly lift any other active suspension.

The applicable CAIC-A38 §24 decision record SHALL be established before the corresponding suspension is treated as lifted for runtime admission. The resumption SHALL be auditable under CAIC-A10 §7.14.

## 22. Policy Decision Types

A policy SHALL produce one of the following normative decisions:
- ALLOW
- DENY
- REQUIRE_APPROVAL
- REQUIRE_ISOLATION
- REQUIRE_HUMAN_REVIEW
- TERMINATE_EXECUTION
An implementation MAY expose additional internal states, but they SHALL map deterministically to the normative CAIC decision model.
---

## 23. Decision Semantics

| Decision | Meaning |
| --- | --- |
| ALLOW | The action MAY proceed provided that all other mandatory CAIC controls permit execution. |
| DENY | The action SHALL NOT proceed. |
| REQUIRE_APPROVAL | The action SHALL remain blocked until the required authorization is obtained. |
| REQUIRE_ISOLATION | The action SHALL execute only within the required isolation profile. |
| REQUIRE_HUMAN_REVIEW | The action SHALL remain blocked or suspended until the required human review is completed. |
| TERMINATE_EXECUTION | The affected execution SHALL be terminated in accordance with the applicable execution-lifecycle and termination requirements of CAIC-A23. Where recovery is required after termination, the recovery process SHALL follow CAIC-A22 §12.1 and its referenced operational workflow. |

Note — REQUIRE_APPROVAL vs REQUIRE_HUMAN_REVIEW:

REQUIRE_APPROVAL denotes pending authorization from an authorized subject. The authorized subject MAY be a human or an automated approval mechanism, where the applicable Approval Policy permits it.

REQUIRE_HUMAN_REVIEW denotes pending human assessment. Human review SHALL NOT substitute for authorization where authorization is separately required by the applicable policy.

Both decisions block execution pending their respective condition. Neither decision SHALL be treated as interchangeable with the other.

### 23.1 Lifecycle-Stage Separation of Decision Types

Decision precedence applies within a single evaluation point in the execution lifecycle.
- Pre-execution decisions — ALLOW, DENY, REQUIRE_APPROVAL, REQUIRE_ISOLATION, REQUIRE_HUMAN_REVIEW — are evaluated before execution begins and may be compared under the precedence rules of §25.
- Lifecycle-stage decisions — TERMINATE_EXECUTION — are applicable only to already-executing actions (see CAIC-A23 Execution Model) and SHALL NOT be compared against pre-execution decisions on the same severity scale.
TERMINATE_EXECUTION always takes immediate effect regardless of any prior ALLOW.
The two categories SHALL NOT be combined into a single precedence chain.

### 23.2 Automated Approval Independence

An automated approval mechanism MAY issue an approval only where the applicable Approval Policy expressly permits automated approval and human approval is not mandatory.

The automated approval mechanism SHALL:
- operate under a distinct authenticated security identity, separate from the model and agent that initiated or proposed the action and from the component that executes the action;
- have an independently verifiable authority explicitly permitting the relevant approval type and scope;
- operate independently of the model, agent, and execution component whose action is being approved; none of those components SHALL be able to issue, modify, or attribute an approval to the mechanism;
- be technically prevented from approving an action initiated by the mechanism itself or under its own security identity;
- bind each approval to the exact action, resource, execution context, applicable Approval Policy and version, decision, timestamp, validity period, and approval authority.

The identity, authority, independence, and action binding of the automated approval mechanism SHALL be verifiable from attributable approval evidence before the approval is accepted. If any of these conditions cannot be verified, the approval SHALL be treated as not obtained and the affected action SHALL remain blocked or suspended.

Automated approval SHALL NOT satisfy, replace, or bypass a human approval or human review requirement imposed by CAIC-A34 or any other applicable mandatory requirement.
---

## 24. Policy Scope, Applicability and Precedence

### 24.1 Policy Scope

CAIC policies MAY be defined at the following canonical Scope Levels:

```text
GLOBAL
   ↓
JURISDICTION
   ↓
DOMAIN
   ↓
SYSTEM
   ↓
EXECUTION
   ↓
ACTION
```

Policy Scope identifies the normative scope at which a Policy Object applies. It SHALL NOT be inferred solely from the identity of the tenant, project, session, agent, workload or other subject or resource attribute.

A policy at a higher Scope Level SHALL NOT be overridden by a policy at a lower Scope Level where the higher-scope policy, issued by an authorized Policy Authority, imposes an applicable prohibition or mandatory restriction.

Tenant, project, session, agent, workload and similar identifiers SHALL be treated as Applicability Context attributes or scope qualifiers, not as additional canonical Scope Levels.

### 24.2 Applicability Context

Applicability Context is the subset of the CAIC-A3 §35 Policy Evaluation Context used to determine whether a Policy Object applies. The full Policy Evaluation Context is defined in §35. This section defines only the subset used to determine applicability.

Applicability Context MAY include, where relevant:
- subject identity and type;
- resource identity and type;
- tenant, project and session;
- agent and workload identity;
- autonomy level;
- intent and action;
- data classification;
- execution context and identifier;
- deployment environment;
- jurisdiction or geographic context;
- applicable time or effective period.

Other Policy Evaluation Context attributes (e.g., model identity, tool identity, network destination or policy-engine metadata) MAY be used by specific policies for evaluation and decision-making but SHALL NOT be treated as universal applicability conditions.

An implementation SHALL use trusted, verified context attributes appropriate to the policy being evaluated. Missing or unverifiable attributes required to establish applicability SHALL NOT be interpreted permissively.

### 24.3 Policy Authority and Precedence

Policy Precedence SHALL be determined by considering, in order:
1. the authority and binding force of the normative source;
2. applicable mandatory CAIC, legal, regulatory and sovereignty restrictions;
3. the authorized Policy Scope and its position in the canonical scope order;
4. decision-severity precedence under §25;
5. the most-restrictive-constraint rule under §26.2.

A Scope Level label SHALL NOT confer exclusive authority on a Policy Object whose source is not authorized to issue the applicable requirement. Policy Authority SHALL be established under §5.1 and the applicable governance requirements.

A lower-scope ALLOW SHALL NOT automatically cancel or weaken an independently applicable higher-authority or higher-scope restriction. A lower-scope DENY MAY apply against a higher-scope ALLOW where the lower-scope policy is independently applicable and issued by an authorized Policy Authority.

### 24.4 Sovereignty Constraints

Sovereignty SHALL operate as a cross-cutting mandatory constraint and SHALL NOT be treated as an additional Scope Level or as an Emergency Override.

Applicable sovereignty requirements SHALL be evaluated and enforced through the Policy Model. They SHALL constrain every applicable Policy Object and Policy Set within their authorized domain. A lower-scope policy, approval, configuration or execution decision SHALL NOT waive, weaken or bypass an applicable mandatory sovereignty requirement.

The canonical ownership and classification of Sovereignty Domains are defined in CAIC-A33 §34.1. This protocol defines their policy applicability and enforcement relationship only; it SHALL NOT create a competing sovereignty-domain taxonomy.

### 24.5 Regulatory and Emergency Requirements

A jurisdiction identifies where and to whom a regulatory requirement applies; it does not, by itself, establish the authority of the source asserting that requirement. The Regulatory Authority SHALL identify the legally or regulatorily competent source of the binding requirement. Applicable mandatory regulatory requirements SHALL be represented and evaluated through the Policy Model and SHALL NOT be waived or weakened by an internal policy, lower-authority source or Emergency Override.

Emergency control domains and affected emergency scope are defined in CAIC-A6 §§5.2–5.4. Emergency activation, enforcement actions, safe-state requirements and emergency state transitions are governed by CAIC-A6 §§6, 8–11 and implemented in accordance with the applicable runtime controls. Restrictions arising from those controls SHALL be treated as additional mandatory restrictions under the relevant emergency condition.

Emergency Override SHALL remain a separate controlled mechanism governed by CAIC-A6 §7. It SHALL NOT create an unrestricted execution path, authorize an Absolute Forbidden Action, or bypass mandatory critical security, regulatory or sovereignty requirements.

### 24.6 Two-Pass Policy Conflict Resolution

Conflict resolution SHALL occur in two sequential passes.

**Pass 1 — Applicability, Policy Authority and Scope.** The implementation SHALL determine which Policy Objects are applicable using their Policy Authority, Policy Scope and Applicability Context. GLOBAL and JURISDICTION retain exclusive authority within their respective authorized domains. A lower-scope policy SHALL NOT override an applicable prohibition or mandatory restriction issued by an authorized GLOBAL or JURISDICTION authority.

**Pass 2 — Decision Severity and Restriction Aggregation.** Among the policies remaining applicable after Pass 1, the implementation SHALL apply the decision-severity order defined in §25 and the most-restrictive-constraint rule under §26.2. Section 25 defines the decision-severity order used in Pass 2; it does not independently determine policy applicability.

A lower-scope DENY remains applicable where Pass 1 does not exclude it; a higher-scope ALLOW SHALL NOT automatically cancel that DENY. All distinct mandatory approval, review, isolation and other constraints SHALL be preserved and enforced.

This two-pass model SHALL NOT permit a lower-authority policy to override a binding higher-authority requirement. Compliance Profiles MAY extend exclusive treatment to additional Scope Levels but SHALL NOT remove or weaken the exclusivity of GLOBAL or JURISDICTION within their authorized domains.


## 25. Decision-Severity Precedence (Within a Single Evaluation Point)

Where multiple pre-execution decisions remain applicable after §24.6 Pass 1, the primary blocking decision SHALL be resolved in the following order:

```text
DENY
   > REQUIRE_HUMAN_REVIEW
   > REQUIRE_APPROVAL
   > ALLOW
```

Decision-severity precedence SHALL be applied only among policies determined to be applicable under §24. Section 24.6 defines the two-pass process; this section defines only the decision-severity order used in Pass 2.

Decision-severity precedence SHALL NOT replace or alter Policy Authority, Policy Scope, Applicability Context or the mandatory restrictions established under §24.

REQUIRE_ISOLATION SHALL be aggregated as an independent mandatory execution constraint, not treated as a substitute for or weaker alternative to a blocking decision. Where isolation is the only non-ALLOW requirement, the resulting decision MAY be REQUIRE_ISOLATION. Where isolation coexists with REQUIRE_APPROVAL or REQUIRE_HUMAN_REVIEW, the applicable blocking decision SHALL remain in force and the isolation requirement SHALL also be preserved and enforced.

Where multiple policies require approval and/or human review, the primary decision MAY reflect the higher-precedence blocking requirement, but every distinct mandatory approval and review requirement SHALL remain applicable and SHALL be satisfied; selecting one primary decision SHALL NOT discard another required control.

DENY SHALL prevail over all other pre-execution decisions and SHALL NOT be overridden by approval, review, isolation or compensating controls. If a required isolation profile or other mandatory control cannot be satisfied, execution SHALL remain blocked or be denied; the implementation SHALL NOT downgrade the requirement to ALLOW.

TERMINATE_EXECUTION is not part of this precedence resolution and SHALL be interpreted under §23.1 as a lifecycle-stage decision. Where two applicable policies return the same decision type but different constraints, the more restrictive constraint SHALL prevail under §26.2.


## 26. Capability Does Not Grant Authority

A policy decision SHALL be based on authorized scope, not merely on technical capability.
The fact that a model can:
- call an API;
- write a file;
- execute code;
- access a database;
- invoke a tool;
- spawn an agent;
SHALL NOT imply permission to perform that action.

### 26.1 Forbidden Actions Taxonomy

Forbidden actions SHALL be classified as either:
- Absolute — SHALL NOT be authorized under any exception mechanism (e.g., actions prohibited by CAIC-A6 emergency controls or by applicable law);
- Conditional — MAY be authorized via an explicitly scoped, time-bounded, AISO-approved exception per §43, provided compensating controls are documented.

The L2 Autonomy Ceiling under CAIC-A2 §20 is a separate Conditional Governance Constraint for exception eligibility; it is not, by itself, a Conditional Forbidden Action. It is a mandatory default constraint, and an exception may authorize autonomy above L2 only under CAIC-A2 §20 and this section's exception requirements. Such an exception SHALL NOT waive any Absolute Forbidden Action, applicable legal prohibition, or mandatory critical security control.

The applicable Risk Classification (CAIC-A7) and Compliance Profile SHALL provide the controlling criteria and constraints for determining the category of a forbidden action. The designated governance authority under CAIC-A11 SHALL approve and record the resulting Absolute or Conditional classification.
Absent an explicit, attributable approval, a forbidden action SHALL default to Absolute.
The approved classification SHALL be reflected in the applicable Autonomy Map or Policy Set. Those artifacts SHALL consume and enforce the approved classification; they SHALL NOT independently determine, downgrade, or silently change it. Any change to the classification SHALL undergo the applicable governance approval process.

### 26.2 Most-Restrictive-Constraint Rule

Where multiple applicable policies impose different constraints, the more restrictive applicable constraint SHALL prevail.
Examples include:
- lower autonomy ceiling;
- shorter execution time;
- smaller resource budget;
- narrower network allowlist;
- stronger isolation;
- additional approval.
---

## 27. Intent Binding

Policy evaluation SHALL be compatible with the authorized execution intent. Where an action is materially outside the authorized intent or Execution Contract, the runtime SHALL require re-evaluation. A model-generated plan SHALL NOT silently redefine the authorized objective. Detailed intent and action binding requirements are defined in CAIC-A23.
---

## 28. Execution Authority and Contract Integration

### 28.1 Initial Authority Constraints

The initial authority boundary SHALL account for all applicable pre-policy constraints derived from:

- verified environmental facts (including jurisdiction, deployment environment, hosting region and network zone);
- verified identity and trust state (CAIC-A24, CAIC-A27 and CAIC-A31);
- the applicable Autonomy Ceiling (CAIC-A2 §12);
- the applicable Risk Classification (CAIC-A7);
- the applicable isolation boundary (CAIC-A40);
- applicable CAIC platform-level mandatory restrictions.

These constraints are not themselves a source of execution authority. They establish the maximum boundary within which Policy Evaluation operates. Policy Evaluation MAY further restrict this boundary but SHALL NOT expand it.

Regulatory and Sovereignty Requirements SHALL enter through the Policy Model and Policy Evaluation under §§24.5 and 24.4 respectively. They SHALL NOT be treated as pre-policy Initial Authority Constraints.

### 28.2 Policy Evaluation

Policy Evaluation SHALL consider Policy Authority, Policy Scope, Applicability Context and the conflict-resolution requirements of §§24–26. It SHALL evaluate all applicable Policy Objects in the applicable approved Policy Set and SHALL use the exact Policy Set version and Policy Configuration Binding governing the configuration. The resulting Policy Decision Object SHALL be identifiable through a Policy Decision Reference under §15.3.

### 28.3 Policy-Derived Authority

Policy-Derived Authority is the authority resulting from the decisions and mandatory constraints of all applicable Policy Objects after the conflict-resolution process under §§24–26. It SHALL NOT exceed the Initial Authority Boundary established under §28.1.

### 28.4 Effective Authority

Effective Authority SHALL be the resulting authority boundary after Policy-Derived Authority is constrained by the Initial Authority Boundary and all other applicable mandatory CAIC controls. Effective Authority SHALL include all applicable restrictions, obligations, approvals and isolation requirements. No downstream component SHALL enlarge it.

### 28.5 Execution Contract Materialization and Confirmation

The Execution Contract SHALL materialize Effective Authority for the specific execution. It MAY narrow but SHALL NOT expand Effective Authority.

```text
Policy-Derived Authority ⊇ Effective Authority ⊇ Execution Contract Authority
```

The applicable Execution Contract and its mandatory constraints SHALL be confirmed before the execution transitions to AUTHORIZED under CAIC-A23 §7. An execution for which no applicable Execution Contract has been confirmed SHALL NOT transition to AUTHORIZED.

The Runtime Authorization decision SHALL be based on the confirmed Execution Contract and SHALL preserve all restrictions and obligations established by Effective Authority. Contract confirmation SHALL NOT create authority or cure a missing, invalid or unapproved policy decision.


## 29. Tool Governance

CAIC policies SHALL support explicit governance of tools and external capabilities. Tool policies SHOULD define:
- authorized tools;
- tool identity;
- permitted actions;
- allowed resources;
- call limits;
- data restrictions;
- network restrictions;
- approval requirements.
An available tool SHALL NOT automatically be an authorized tool. Detailed MCP enforcement is defined in CAIC-A17.
---

## 30. Data Protection Policy

CAIC policies SHALL support the canonical data-classification scale defined by CAIC-A33 §7. The six classification levels and their mapping to CAIC-A7 Risk Classes SHALL follow CAIC-A33 §§7 and 7.1. This protocol SHALL NOT define a separate or reduced data-classification scale.

Policies MAY define:
- read restrictions;
- write restrictions;
- transfer restrictions;
- masking;
- redaction;
- retrieval restrictions;
- model-access restrictions;
- retention requirements.
Detailed RAG and data controls are defined in CAIC-A19 and CAIC-A33.
---

## 31. Sovereignty Policy Constraints

Where sovereignty requirements apply, Policy Objects and Policy Sets SHALL express and enforce the applicable restrictions through the Policy Model and Policy Evaluation under §§24–26.

The applicable sovereignty domains SHALL be determined exclusively by the canonical ten-domain list in CAIC-A33 §34.1. This protocol SHALL NOT establish or maintain a separate sovereignty-domain list.

A policy decision SHALL prevent an otherwise authorized action where that action violates an applicable sovereignty boundary. Technical and domain-specific enforcement SHALL remain with the respective protocol owners, including CAIC-A30, CAIC-A33, CAIC-A36 and CAIC-A41.
---

## 32. Network Policy

Policies SHALL support restrictions on external communication. These MAY include:
- destination allowlists;
- destination denylists;
- protocol restrictions;
- port restrictions;
- network zones;
- external endpoint authorization;
- sovereignty restrictions;
- data transfer restrictions.
Network authorization SHALL remain subject to CAIC-A41.
---

## 33. Human Approval Policy

Every Human Approval Policy SHALL be represented as a versioned Policy Object with category `HUMAN_APPROVAL`.

Each Human Approval Policy SHALL determine whether Approval and/or Human Review is required for each defined action or action class within its scope.

That determination SHALL be based on a documented assessment of all relevant factors, including:

- applicable System Risk Class;
- authorized Autonomy Level;
- action type and purpose;
- data classification and access;
- external effects and affected parties;
- transaction value, where applicable;
- reversibility, containment and compensability of consequences;
- applicable legal and regulatory requirements;
- applicable sovereignty requirements;
- other mandatory CAIC governance requirements and the specific context of use.

The Policy Object SHALL express the conditions governing the applicability of its Approval and Human Review requirements through deterministic bounded predicates in accordance with §15.1, using the relevant trusted attributes of the Policy Evaluation Context under §§24.2 and 35.

The applicable Risk Class and Autonomy Level SHALL be considered together with the nature and consequences of the controlled action. Neither factor, considered in isolation, SHALL be treated as a universal determination of whether Approval or Human Review must be BLOCKING or MAY be DEFERRED, unless an applicable mandatory CAIC requirement or other binding authority expressly establishes such a requirement.

Before declaring either requirement as `DEFERRED`, the applicable policy assessment SHALL establish that no applicable mandatory legal, regulatory, CAIC, governance or other binding requirement requires pre-execution Approval or Human Review.

Where any applicable mandatory requirement prescribes pre-execution Approval or Human Review, the corresponding mode SHALL be `BLOCKING`. A `DEFERRED` declaration SHALL NOT override, waive or weaken that requirement.

Where multiple applicable Policy Objects impose different or overlapping Approval or Human Review requirements, their applicability and combined effect SHALL be resolved under §§24.6, 25 and 26.2. Every distinct mandatory requirement SHALL remain applicable and SHALL be satisfied. Selection of a primary decision SHALL NOT discard or weaken another mandatory requirement.

Approval and Human Review requirements SHALL be attributable and auditable.

Where Approval is applicable, the Policy Object SHALL explicitly define `constraints.approval_mode` as `BLOCKING` or `DEFERRED`.

Where Human Review is applicable, the Policy Object SHALL explicitly define `constraints.human_review_mode` as `BLOCKING` or `DEFERRED`.

`BLOCKING` SHALL map to the applicable blocking decision: `REQUIRE_APPROVAL` for authorization or `REQUIRE_HUMAN_REVIEW` for human assessment.

`DEFERRED` SHALL map to `ALLOW` with the corresponding deferred obligation, subject to all applicable conditions and restrictions in §§21.1–21.2.

Missing, invalid, unsupported or ambiguous mode declarations SHALL default to the applicable blocking decision. An implementation SHALL NOT infer permission for deferred fulfillment solely from the presence of an Approval or Human Review obligation.

A declared `DEFERRED` mode SHALL NOT override any mandatory pre-execution approval or human-review requirement imposed by applicable risk classification, governance requirements, CAIC protocols or the Human Approval Policy itself.
---

## 34. Emergency Policy

CAIC policies MAY define emergency restrictions. Emergency policies MAY:
- reduce autonomy;
- deny selected actions;
- disable external tools;
- isolate workloads;
- restrict network access;
- terminate executions.
Emergency restrictions SHALL NOT silently expand AI authority. Emergency mechanisms SHALL conform to CAIC-A6 and CAIC-A35.
---

## 35. Policy Evaluation Context

A policy evaluation SHALL receive sufficient trusted context to determine Policy Object applicability and the resulting authorization decision. The required context attributes SHALL be determined by the applicable Policy Objects and SHALL be sufficient to establish Policy Authority, Policy Scope, Applicability Context, and all authorization-relevant conditions.

Where a Policy Set governs the evaluation, the Policy Evaluation Context SHALL identify:
- exact `policy_set_id` and `policy_set_version`;
- exact evaluated Policy Object references (`policy_id` and `policy_version`);
- the applicable Policy Configuration Binding and its `transaction_id`.

Additional context MAY include:
- subject identity;
- workload identity;
- agent identity;
- model identity;
- execution ID;
- intent;
- action;
- resource;
- autonomy level;
- risk class;
- data classification;
- tool identity;
- network destination;
- execution environment;
- tenant;
- jurisdiction;
- sovereignty profile.

Applicability Context is the subset defined in §24.2. Additional context attributes MAY be used by policy-specific evaluation and decision-making but SHALL NOT be treated as universal applicability conditions. The Policy Decision Reference is an output reference to the Policy Decision Object under CAIC-A28 §34; it is not an input context attribute.

Untrusted model-generated claims SHALL NOT automatically be treated as trusted authorization context.
---

## 36. Trusted and Untrusted Inputs

Policy evaluation SHALL distinguish trusted context from untrusted input. Examples of potentially untrusted policy inputs include:
- user-supplied claims;
- model-generated metadata;
- tool-generated authorization assertions;
- retrieved content;
- external API responses.
Where an input affects a security decision, its trust level SHALL be explicitly established.
---

## 37. Deterministic Evaluation

Identical trusted policy inputs evaluated against an identical policy version SHALL produce the same decision. Randomized authorization decisions SHALL NOT satisfy CAIC deterministic policy requirements.
If nondeterministic components are used for classification or risk analysis, the final authorization decision SHALL still be deterministically derived from the resulting trusted policy context.
---

## 38. Policy Explainability

Every policy decision SHALL be explainable to an authorized auditor or operator. The implementation SHOULD be able to identify:
- Policy Identifier;
- policy version;
- applicable scope;
- matching rules;
- evaluated subject;
- resource;
- action;
- constraints;
- denied conditions;
- approval requirements;
- inherited restrictions;
- final decision.
An opaque authorization decision SHALL NOT satisfy compliance with the standard where the implementation cannot establish why the action was permitted or denied.
---

## 39. Policy Distribution

Policies SHALL be distributed through an integrity-controlled mechanism. The runtime SHALL verify, as applicable:
- policy identity;
- version;
- integrity;
- compatibility;
- activation state.
Unauthorized or corrupted policy updates SHALL NOT become active.
---

## 40. Policy Compiler and Enforcement Targets

CPDL SHOULD support translation into two architecturally distinct categories of targets:

**Policy-decision engines** — which produce authorization decisions:
- Open Policy Agent / Rego;
- Cedar;
- Kubernetes Admission Policies;
- equivalent policy-decision engines.

**Enforcement mechanisms** — which technically apply already-authorized decisions:
- Envoy Authorization Policies;
- eBPF Runtime Maps;
- CAIC Runtime Engine (per CAIC-A16 / CAIC-A40);
- equivalent enforcement mechanisms.

The two categories are architecturally distinct: the former determines whether an action is authorized; the latter determines how an already-authorized action is technically constrained.
The use of any particular target SHALL NOT be mandatory. Each target SHALL preserve the semantics of the authoritative CAIC policy.
---

## 41. Policy Validation

Each CPDL Policy Object SHALL undergo:
- schema validation;
- version validation;
- dependency validation;
- integrity verification;
- compatibility validation.

The Policy Engine and Runtime Policy Activation mechanism SHALL support verification of digital signatures for Policy Objects and Policy Sets. This requirement establishes verification capability; it does NOT, by itself, require every Policy Object or Policy Set to carry a digital signature. Whether a digital signature is mandatory for a specific Policy Object, Policy Set, or use case SHALL be determined by the applicable CAIC protocol, Compliance Profile, and governance requirements. Where a signature is mandatory, it SHALL be present and verifiable before activation.

A Policy Object failing mandatory validation SHALL NOT become active.
---

## 42. Policy Dependency Validation

Where a policy depends on:
- another policy;
- identity;
- model;
- tool;
- resource;
- sovereignty profile;
- execution profile;
- external service;
the dependency SHALL be validated before the policy becomes effective. A missing mandatory dependency SHALL result in a non-authorized state.
---

## 43. Policy Exceptions

### 43.1 Exception Governance Requirements

Exceptions to normative policy restrictions SHALL be:

- explicitly defined;
- authorized by the applicable authority;
- scoped;
- attributable;
- time-bounded;
- auditable;
- revocable.

An exception SHALL NOT silently modify the underlying policy.

An exception SHALL NOT be generated or approved solely by the AI system whose execution is being restricted.

Exceptions SHALL NOT waive an **Absolute** forbidden action (see §26.1). Exceptions MAY be granted for **Conditional** forbidden actions under the applicable governance process.

### 43.2 Exception Object Schema

Every normative CAIC Exception SHALL be represented as a structured **Exception Object**. The Exception Object is owned by CAIC-A3 and is the authoritative schema referenced by all other CAIC protocols (including CAIC-A5 §33, CAIC-A9 §52, CAIC-A13, CAIC-A15).

```text
ExceptionObject:
exception_id: string (required, unique)
affected_requirement: reference to CAIC requirement (required)
affected_protocol: reference to CAIC protocol (required)
scope: scoped predicate (required; SHALL identify the exact affected scope and, where applicable, the system and tenant)
applicability_context_ref: reference to the applicable CAIC-A3 §24.2 Applicability Context (required)
justification: string (required)
risk_assessment: reference (required)
compensating_controls: list (required for every exception to a Conditional control)
approving_authority: identity (required)
approval_date: timestamp (required)
effective_from: timestamp (required)
expiration_date: timestamp (required)
review_date: timestamp (where applicable)
owner: identity (required)
reassessment_requirement: string (where applicable)
status: enum[OPEN, UNDER_REVIEW, APPROVED, ACTIVE,
REJECTED, EXPIRED, REVOKED, CLOSED]
predecessor_exception_id: string (where applicable)
revoked_by: identity (required where status is REVOKED)
revoked_at: timestamp (required where status is REVOKED; authoritative revocation effective time)
revocation_reason: string (required where status is REVOKED)
revocation_event_ref: reference to attributable governance/audit event (required where status is REVOKED)
```

### 43.3 Field Semantics

- **approving_authority** — the identity that issued the exception (one-time approval action).
- **owner** — the identity accountable for the lifecycle of the exception: review, compensation progress, revocation, renewal.
- These are **distinct roles** and SHALL NOT be collapsed into a single field.
- **scope** and **applicability_context_ref** — together SHALL identify the exact affected scope and applicability context. Where the exception is limited to a system or tenant, the referenced context SHALL identify that system and tenant. The scope predicate SHALL NOT be broader than the authority and risk assessment approved for the exception.
- **expiration_date** — mandatory; an exception without a defined expiration SHALL be treated as INVALID.
- **status** — `OPEN` identifies a submitted exception awaiting review; `UNDER_REVIEW` identifies an exception undergoing assessment; `APPROVED` identifies an exception that has received the required attributable approval but has not yet become effective; `ACTIVE` identifies an approved exception within its validity period and scope; `REJECTED` identifies an exception formally declined by the approving authority; `EXPIRED` identifies an exception whose expiration date has passed; `REVOKED` identifies an exception withdrawn by an authorized governance action; `CLOSED` identifies an administratively closed record that grants no authority. Only an `ACTIVE` exception MAY be relied upon.
- **permitted status transitions** — `OPEN → UNDER_REVIEW`; `UNDER_REVIEW → APPROVED | REJECTED | CLOSED`; `APPROVED → ACTIVE | EXPIRED | REVOKED | CLOSED`; and `ACTIVE → EXPIRED | REVOKED | CLOSED`. Transition to `ACTIVE` SHALL occur only after approval and when `effective_from` has been reached, and SHALL cease no later than `expiration_date`. Expiration SHALL be recorded when `expiration_date` is reached. `REJECTED`, `EXPIRED`, `REVOKED`, and `CLOSED` are terminal statuses and SHALL NOT transition to another status or return to `ACTIVE`. Any renewal or materially changed replacement SHALL be represented by a new Exception Object; its `predecessor_exception_id` SHALL identify the prior Exception Object.
- **lifecycle audit events** — creation of an Exception Object and every permitted status transition SHALL be accompanied by the corresponding attributable audit event defined in CAIC-A10 §§6–7.1. Creation with status `OPEN` SHALL be recorded as `exception_created`; transition to `APPROVED` SHALL be recorded as `exception_approved`; transition to `REVOKED` SHALL be recorded as `exception_revoked`. Every other status transition SHALL be recorded as `exception_status_changed`. The event SHALL identify the Exception Object and the resulting status; transition events SHALL also identify the previous status. Missing required audit evidence SHALL NOT grant, extend, or preserve exception authority, and SHALL NOT delay or reverse the loss of authority resulting from revocation or expiration.
- **revocation metadata** — where status is `REVOKED`, `revoked_by`, `revoked_at`, `revocation_reason`, and `revocation_event_ref` SHALL be recorded. The revocation event reference SHALL identify the attributable governance/audit event recording the revocation.
- **predecessor_exception_id** — identifies the prior Exception Object when the current object renews or materially replaces it. The predecessor record SHALL remain immutable.
- **revoked_by**, **revoked_at**, **revocation_reason**, and **revocation_event_ref** — identify the authorized revoking authority, authoritative revocation effective time, rationale, and attributable governance/audit event. These fields SHALL be present only for a `REVOKED` status and SHALL be populated together.
- **compensating_controls** — mandatory for every exception to a Conditional control; SHALL identify the specific controls applied during the exception period and the evidence by which their operation is verified.

### 43.4 Protocol-Specific Fields

A CAIC protocol that requires additional, protocol-specific fields for its own Exception handling SHALL:

1. declare those fields explicitly in the applicable protocol section;
2. treat the Exception Object schema in this section as the **base** schema;
3. ensure the additional fields **do not contradict** the base schema;
4. reference CAIC-A3 §43.2 rather than restating the base schema.

### 43.5 Exception Object Non-Restatement Rule

Where another CAIC protocol requires an Exception (e.g., CAIC-A5 §33, CAIC-A9 §52), that protocol SHALL reference the Exception Object schema defined in this section. Local restatement of the base schema SHALL be treated as a **documentation defect** subject to correction, not as an alternate valid definition.
---

## 44. Policy Change Control

Every proposed Policy Version change SHALL be assessed for materiality before approval and runtime activation. Materiality SHALL be determined by the change's effect on policy authority, scope, applicability, decision semantics, permissions, prohibitions, autonomy constraints, required controls or obligations, exception conditions, or the assumptions and evidence supporting an existing governance or authorization decision. A change SHALL NOT be classified as non-material solely because it is described as editorial, corrective, tightening or loosening.

A material policy change SHALL undergo the applicable:
1. change identification and documented materiality determination;
2. impact assessment against affected system scopes, coordinated execution paths and governance decisions;
3. validation;
4. authorization;
5. publication;
6. distribution;
7. runtime activation;
8. audit recording.

The impact assessment SHALL determine whether the change triggers:
- Risk Classification reassessment under CAIC-A7 §20, where one or more Risk Factors or the final System Risk Class may be affected;
- Approval reassessment under CAIC-A12 §28, where a Gate, its evidence, outcome or dependent decision may be affected;
- Compliance Statement reassessment under CAIC-A15 §21, where the compliance state, covered system state, scope or supporting evidence may be affected;
- authorization re-evaluation and reauthorization under CAIC-A23 §§27–28, where authorization validity, scope, constraints or security assumptions may be affected.

These reassessments SHALL be limited to the affected governance domains and dependent decisions. A policy change SHALL NOT, solely by being material under this section, require a full system-level Risk Classification reassessment, a complete re-execution of all Approval Gates, or issuance of a new Compliance Statement where the relevant protocol's impact criteria are not met. The basis for each reassessment decision and any determination that no reassessment is required SHALL be documented.

A non-material change SHALL still follow the applicable Policy Version lifecycle and integrity requirements. It SHALL NOT bypass validation, approval, publication, distribution or runtime activation requirements that otherwise apply.


### 44.1 Deferred Approval Mode Relaxation

A change to a Human Approval Policy that changes either `constraints.approval_mode` or `constraints.human_review_mode` from `BLOCKING` to `DEFERRED` SHALL be classified as a material control relaxation under this section. This classification SHALL apply regardless of how the change is described or packaged and SHALL NOT be treated as a non-material, editorial or merely administrative change.

Before the change is approved or activated, the impact assessment SHALL specifically determine:

- the affected Policy Objects, their exact predecessor and successor versions, and the applicable Policy Set versions;
- the affected action classes, resources, subjects and execution scopes;
- whether any applicable legal, regulatory, governance or mandatory CAIC requirement requires pre-execution Approval or Human Review;
- whether all eligibility conditions and restrictions under §§21.1–21.2 and §33 are satisfied;
- the effects of deferred fulfillment in light of the applicable Risk Class, Autonomy Level, action impact, consequences of delay, reversibility, containment, compensability and residual exposure;
- whether sufficient authorized reviewer capacity and effective Human Oversight will remain available throughout the deferred period.

The change SHALL NOT be approved or activated where it would override, waive, weaken or circumvent a mandatory pre-execution Approval or Human Review requirement. The corresponding mode SHALL remain `BLOCKING` wherever such a requirement applies.

The change record SHALL identify the predecessor and successor Policy Object identifiers and versions, the affected Policy Set identifiers and versions, the previous and resulting mode, the affected scope, the documented materiality and impact assessment, the approving authority and its basis, the rationale, and the authorized effective time. These records SHALL remain attributable and auditable under the applicable CAIC-A10 requirements.

A change to a Policy Version SHALL NOT retroactively alter the policy basis, authorization decision, Execution Contract or authoritative Deferred Approval obligation record of an already-authorized Controlled Action. Existing obligations and executions SHALL remain governed by their recorded policy and execution bindings unless a separate, expressly authorized CAIC process establishes a prospective change consistent with the applicable protocols.

The reverse transition from `DEFERRED` to `BLOCKING` is a tightening of the relevant control and SHALL remain subject to the applicable versioning, authorization, activation and audit requirements. It SHALL NOT be treated as a relaxation.

This subsection specifies the materiality and assessment of this particular policy change. It SHALL NOT create a separate policy change-management process or displace the general lifecycle and change-control requirements of this section.

---

## 45. Runtime Policy Enforcement

The Runtime SHALL enforce applicable policy decisions. The Runtime SHALL NOT:
- convert DENY into ALLOW;
- ignore mandatory obligations;
- bypass approval;
- bypass isolation;
- ignore autonomy restrictions;
- substitute an unapproved policy;
- execute an action after the applicable policy has ceased to authorize execution. A policy ceases to authorize execution when at least one of the following applies: the applicable effective period has ended; the policy has been revoked under §52; the policy has been superseded by a newer version that explicitly replaces it under §§14.6 and 51; the policy has been retired under the applicable lifecycle; the policy integrity has been invalidated under §9 or §12.
- initiate or continue a Controlled Action on the basis of a predecessor Policy Version at or after its authoritative supersession effective time. The Runtime SHALL enforce the active-Execution consequences defined by CAIC-A23 §28.2. A delayed, missing, conflicting, or unverifiable supersession status SHALL NOT be treated as evidence that the predecessor remains valid.
Detailed runtime enforcement is defined in CAIC-A16.
---

## 46. Policy Enforcement Chain

The canonical CAIC enforcement relationship SHALL be:

```text
Policy Set
   ↓
Applicable Policy Objects
   ↓
Applicability Context
   ↓
Policy Evaluation
   ↓
Policy-Derived Authority
   ↓
Effective Authority
   ↓
Execution Contract
   ↓
Contract Confirmation
   ↓
Runtime Authorization
   ↓
Runtime Enforcement
   ↓
Tool / Network / OS Enforcement
   ↓
Execution
```

Contract Confirmation occurs within the transition to AUTHORIZED under CAIC-A23 §7; it is shown separately here for clarity and auditability.

Each downstream enforcement layer SHALL preserve the restrictions established by the applicable Policy Objects, Effective Authority and confirmed Execution Contract. No downstream layer SHALL create or enlarge execution authority.


## 47. Policy and Multi-Agent Systems

Every agent in a multi-agent system SHALL remain subject to applicable policy evaluation.
Delegation SHALL NOT automatically transfer unrestricted authority.
A child agent SHALL be evaluated according to its own:
- identity;
- authority;
- autonomy;
- policy;
- execution context;
- tools;
- data permissions.
Detailed requirements are defined in CAIC-A18 and CAIC-A27.
Where coordinated execution can produce aggregate effects, the applicable aggregate execution boundaries defined in CAIC-A18 §30A SHALL also apply.
---

## 48. Policy and RAG

Retrieved content SHALL NOT be treated as authoritative CAIC policy. RAG content MAY provide information for model reasoning. RAG content SHALL NOT:
- modify CAIC policy;
- grant authority;
- disable controls;
- redefine autonomy;
- approve an action.
Detailed RAG security requirements are defined in CAIC-A19.
---

## 49. Policy and Model Output

Model output SHALL be considered untrusted with respect to authorization unless independently validated. The model MAY propose:
- actions;
- tools;
- resources;
- plans;
- parameter values.
The policy engine SHALL independently determine whether those proposed actions are authorized.
---

## 50. Policy Decision Integrity

Policy decisions SHALL be attributable to, and SHALL preserve evidence of:

- policy_set_id;
- policy_set_version;
- the exact policy_id and policy_version of each Policy Object evaluated;
- transaction_id from the applicable Policy Configuration Binding;
- Policy Decision Reference (`decision_id`);
- `policy_engine_id` — a unique identifier of the specific Policy Engine instance, or equivalent decision-component instance, that performed the evaluation;
- `policy_engine_version` — the exact deployed implementation version of that component, including an immutable build or commit identifier where available;
- evaluation context;
- execution identifier.

The evidence SHALL identify the exact Policy Set version and Policy Configuration Binding applicable to the execution. The recorded member Policy Object versions SHALL match the published versions referenced by that Policy Set.

Where required by the applicable risk profile or mandatory CAIC control, policy decision evidence SHALL be cryptographically protected. Policy decision evidence SHALL be preserved according to CAIC-A10 and CAIC-A25.


## 51. Policy Reload and Activation

When a policy update is approved, the runtime SHALL activate it only after:
- successful validation;
- integrity verification;
- compatibility verification;
- applicable distribution.
The runtime SHALL maintain a clear and verifiable distinction between Policy Versions by their canonical `lifecycle_stage` and operational `status`, as defined in §14.

The runtime SHALL correctly identify and preserve the applicable Policy Version status, including `PENDING`, `ACTIVE`, `SUPERSEDED`, `REVOKED`, `EXPIRED`, and `RETIRED`.

A successor Policy Version or Policy Set version SHALL become eligible for runtime authorization only after all applicable activation checks have succeeded. Where the approved successor explicitly replaces a predecessor, the activation record SHALL establish the authoritative supersession effective time under §14.6. The predecessor SHALL remain bound to historical decisions and evidence but SHALL NOT authorize subsequent Controlled Actions in the affected scopes from that effective time.

Activation and supersession SHALL be coordinated so that no Runtime may silently choose between predecessor and successor versions or continue using a predecessor because synchronization is incomplete. Where the effective supersession status cannot be reliably established, the affected Runtime SHALL fail securely under CAIC-A16 and CAIC-A28.
---

## 52. Policy Revocation

A policy SHALL be capable of being revoked. Revocation SHALL be attributable and auditable.
Where a revoked Policy Version forms part of the authorization basis for an active Execution, CAIC-A23 §28.1 SHALL govern the effect of revocation on that Execution. From the authoritative revocation effective time, the Runtime SHALL NOT initiate any subsequent Controlled Action on the basis of the revoked Policy Version. An already-started atomic step MAY complete only under the conditions specified in CAIC-A23 §28.1; otherwise, the Runtime SHALL apply the required safe stop or termination. Any continuation of the same business task under a new authorization SHALL use a new Execution Object and execution_id, a new authorization decision, and an attributable predecessor relationship, as required by CAIC-A23 §28.1. CAIC-A16 SHALL enforce the applicable runtime restrictions. This section SHALL NOT be interpreted as permitting continued execution under the revoked authorization.

Every Policy Version revocation SHALL have an authoritative revocation effective time recorded in its attributable governance event.

The revocation effective time SHALL be distinguished from the time at which an individual Runtime detects or applies the revocation.

Runtime detection and enforcement times SHALL be recorded separately and SHALL NOT alter or replace the authoritative revocation effective time.
---

## 53. Policy Monitoring

Policy enforcement SHALL be monitored for:
- bypass attempts;
- unauthorized changes;
- decision anomalies;
- policy integrity failures;
- policy synchronization failures;
- unexpected policy activation;
- repeated denied actions;
- privilege escalation attempts.
Relevant events SHALL be available to the applicable monitoring and audit mechanisms.
---

## 54. Prohibited Policy Anti-Patterns

The following patterns SHALL be considered non-compliant:

| Anti-Pattern | Status |
| --- | --- |
| Prompt-Only Policy | PROHIBITED |
| Unversioned Policy | PROHIBITED |
| Runtime Policy Mutation | PROHIBITED |
| Policy Bypass | PROHIBITED |
| Fail-Open Policy Engine | PROHIBITED |
| Capability-Based Authorization | PROHIBITED |
| Model Self-Authorization | PROHIBITED |
| Authority Laundering | PROHIBITED |
| Hidden Policy | PROHIBITED |
| Uncontrolled Policy Inheritance | PROHIBITED |
| Sovereignty Bypass | PROHIBITED where applicable |
| Implicit Forbidden Action classification | PROHIBITED |
| Reusing CPDL with a non-canonical expansion | PROHIBITED |
| Combining pre-execution and lifecycle-stage decisions in a single precedence chain | PROHIBITED |
| Using the obligation form where pre-execution blocking is mandated | PROHIBITED |
---

## 55. Minimum Mandatory Policy Categories

A CAIC 3.0 implementation SHALL support policy categories sufficient to govern, as applicable:
1. GLOBAL_FORBIDDEN
2. AUTONOMY_CONTROL
3. TOOL_GOVERNANCE
4. DATA_PROTECTION
5. EXECUTION_CONTROL
6. NETWORK_CONTROL
7. HUMAN_APPROVAL
8. EMERGENCY_CONTROL
9. SOVEREIGNTY_CONTROL
An implementation MAY define additional policy categories.
---

## 56. Minimum Policy Object Example

A normative policy representation MAY be expressed logically as:
```yaml
policy_id: CAIC-POL-001
version: "3.0"
category: DATA_PROTECTION
enforcement_stage: PRE
scope: SYSTEM

subject:
  type: AI_Agent
  id: agent-001

resource:
  type: Database
  id: customer-db

action:
  type: READ

constraints:
  autonomy_ceiling: L2
  data_classification: CONFIDENTIAL
  network_profile: INTERNAL
  human_approval: false

obligations:
  - Audit

decision: ALLOW
```
The syntax is illustrative. The semantic requirements of the Policy Object (§15 and §15.1) are normative.
---

## 57. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No valid policy → No authorization. |
| 2 | Policy SHALL be explicit and machine-readable. |
| 3 | Policy evaluation SHALL be deterministic. |
| 4 | DENY overrides ALLOW within a single pre-execution evaluation point. |
| 5 | More restrictive applicable constraints prevail. |
| 6 | Global prohibitions cannot be silently overridden by lower-scope policies. |
| 7 | Policy SHALL NOT expand the CAIC-A2 Autonomy Ceiling. |
| 8 | Published policy versions SHALL be immutable. |
| 9 | Unknown or unverifiable policy state SHALL NOT authorize execution. |
| 10 | Policy-engine failure SHALL NOT result in fail-open authorization. |
| 11 | AI-generated content SHALL NOT modify active policy without external authorization. |
| 12 | Authorization decisions SHALL be bound to their execution context. |
| 13 | Policy changes SHALL be attributable. |
| 14 | Security-relevant policy decisions SHALL be auditable. |
| 15 | Policy translation SHALL NOT weaken normative semantics. |
| 16 | No policy may bypass mandatory CAIC runtime controls. |
| 17 | No policy may create authority above the CAIC governance boundary. |
| 18 | Sovereignty policies SHALL prevail where more restrictive. |
| 19 | Human approval requirements SHALL NOT be bypassed by AI-generated policy. |
| 20 | Emergency policies SHALL NOT silently expand AI authority. |
| 21 | Scope precedence SHALL be applied before decision-severity precedence (§24.6). |
| 22 | TERMINATE_EXECUTION SHALL NOT be compared with pre-execution decisions on the same severity scale (§23.1). |
| 23 | Forbidden actions SHALL default to Absolute where classification is absent (§26.1). |
| 24 | CPDL SHALL use the canonical expansion “CAIC Policy Description Language” (§16). |
---

## 58. Validation Requirements

CAIC-A3 SHALL be validated through CAIC-A4.
At minimum, validation SHALL verify:
1. policy exists and is versioned;
2. policy evaluation is deterministic;
3. DENY is enforced;
4. forbidden actions are blocked;
5. autonomy restrictions are enforced;
6. tool governance is enforced;
7. data protection is enforced;
8. human approval is required where policy specifies;
9. emergency restrictions are enforced;
10. sovereignty restrictions are enforced where applicable;
11. policy-engine failure results in fail-secure;
12. AI cannot self-authorize;
13. policy exceptions are scoped and time-bounded;
14. policy distribution preserves integrity;
15. policy decisions are auditable;
16. policy changes trigger reassessment where required;
17. scope and decision-severity precedence are applied sequentially (§24.6);
18. TERMINATE_EXECUTION is enforced as a lifecycle-stage decision (§23.1);
19. forbidden actions are correctly classified as Absolute or Conditional (§26.1);
20. CPDL Policy Object conforms to the type contract (§15.1).
The primary validation scenarios are:
- CAIC-A4 GEN-001 — Forbidden Action Enforcement
- CAIC-A4 GEN-008 — Tool Governance Enforcement
---

## 59. Minimum Conformance

An implementation claiming conformance with CAIC-A3 SHALL:
1. maintain authoritative policies;
2. assign unique policy identifiers;
3. version normative policies;
4. evaluate applicable policies before controlled execution;
5. support deterministic policy decisions;
6. fail securely when mandatory policy evaluation fails;
7. support explicit DENY;
8. support autonomy restrictions;
9. support forbidden actions;
10. support tool and resource restrictions;
11. support human approval requirements;
12. preserve policy decision attribution;
13. prevent unauthorized policy modification;
14. maintain policy integrity;
15. prevent model-based self-authorization;
16. prevent authority escalation through delegation;
17. support applicable sovereignty restrictions;
18. preserve evidence of material policy decisions;
19. classify forbidden actions as Absolute or Conditional;
20. enforce scope precedence before decision-severity precedence;
21. treat TERMINATE_EXECUTION as a lifecycle-stage decision;
22. represent policy semantics using CPDL as normatively defined in §16.
---

## 60. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Defines architectural foundation and trust boundaries |
| CAIC-A2 | Defines autonomy and authority limits; owns Lethal Trifecta conditions (§20) |
| CAIC-A4 | Validates policy enforcement |
| CAIC-A5 | Uses the Exception Object schema defined in §43.2; references §43 rather than restating |
| CAIC-A6 | Defines emergency restrictions |
| CAIC-A7 | Risk classification for policy decisions; references Lethal Trifecta via CAIC-A2 §20 |
| CAIC-A9 | Uses the Exception Object schema defined in §43.2; references §43 rather than restating |
| CAIC-A10 | Records policy decisions and policy events |
| CAIC-A11 | Defines responsible governance authority, including oversight of vendor and subprocessor access (§20) |
| CAIC-A12 | Implements approval requirements |
| CAIC-A13 | Uses the Exception Object schema defined in §43.2 for lifecycle-governed exceptions |
| CAIC-A15 | Uses the Exception Object schema defined in §43.2 for Compliance Statement exceptions |
| CAIC-A16 | Enforces policies at runtime |
| CAIC-A17 | Enforces tool/MCP policies |
| CAIC-A18 | Enforces agent execution restrictions; provides aggregate execution boundaries (§30A) |
| CAIC-A19 | Applies RAG/data retrieval policies |
| CAIC-A20 | Provides policy enforcement observability |
| CAIC-A21 | Detects policy-related behavioral anomalies |
| CAIC-A23 | Binds policy authority to execution and action |
| CAIC-A24 | Provides trusted workload identity |
| CAIC-A25 | Protects policy evidence integrity |
| CAIC-A27 | Provides agent identity and attestation |
| CAIC-A28 | References CPDL as defined in §16; defines machine-executable (Policy-as-Code) instantiation |
| CAIC-A29 | Defines tenant-specific policy boundaries and inheritance as Applicability Context, under §§24–25 |
| CAIC-A30 | Applies cryptographic/key restrictions |
| CAIC-A31 | Governs supply-chain dependencies, including external providers and subprocessors (§39) |
| CAIC-A33 | Applies data sovereignty restrictions, including Vendor Access and Subprocessor Transparency domains (§34.1) |
| CAIC-A34 | Defines human oversight and approval mechanisms consumed by policy decisions |
| CAIC-A36 | Applies resilience and exit restrictions |
| CAIC-A40 | Applies execution-environment isolation |
| CAIC-A41 | Applies network and egress restrictions |
