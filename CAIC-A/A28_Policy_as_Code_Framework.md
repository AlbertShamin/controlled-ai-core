# CAIC-A28 — Policy-as-Code Framework

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A28 defines the normative requirements for representing, evaluating, distributing, versioning, and enforcing CAIC policies as machine-readable policy objects.

The purpose of CAIC-A28 is to ensure that security and governance policies are: explicit; machine-readable; deterministic; versioned; attributable; integrity-protected; consistently distributed; enforceable at runtime; auditable.

CAIC-A28 establishes the machine-executable instantiation of the CAIC policy model. The conceptual policy model itself (CPDL definition, policy architecture, decision types) is defined canonically in CAIC-A3 (Policy Architecture).

CAIC-A28 does not prescribe a single policy engine implementation.

### 1.1 Normative Terms Used in This Document

| Term | Meaning |
| --- | --- |
| CPDL | CAIC Policy Description Language — canonical policy representation, defined in CAIC-A3 §16. |
| Policy Object | The machine-executable policy schema defined in §6 (instantiation of A3 §15 Policy Object). |
| Policy Set | The approved versioned collection of Policy Objects defined in CAIC-A3 §15.3. |
| Policy Configuration Binding | The binding defined in CAIC-A3 §15.3 that associates a Policy Set version with a configuration transaction. |
| Policy Decision Reference | A reference by `decision_id` to the Policy Decision Object defined in this protocol's §34, as canonically referenced by CAIC-A3 §15.3. |
| Policy Decision | The evaluation result defined in §13 (canonical types in CAIC-A3 §22). |
| Policy Lifecycle | The lifecycle state machine defined in §28, referencing CAIC-A3 §14 (canonical). |
| Policy Decision Object | The structured decision record defined in §34. |
| config_transaction_id | The atomicity identifier defined in CAIC-A16 §11 (canonical). |
| Effective Authority formula | The Effective Authority Rule and typed Intersection semantics defined in CAIC-A2 §§13–13.1. |

## 2. Scope

CAIC-A28 applies to policies governing: AI models; AI agents; workloads; runtimes; users; tools; MCP servers; RAG sources; APIs; network endpoints; files and data; execution environments; external services.

CAIC-A28 applies to cloud, enterprise, on-premises, edge, hybrid, sovereign, and air-gapped deployments.

## 3. Architectural Role

CAIC-A28 provides the machine-executable policy layer between governance requirements and runtime enforcement.

```text
Governance
    ↓
Policy Definition       (CAIC-A3: conceptual model, CPDL definition)
    ↓
Policy-as-Code / CPDL   (CAIC-A28: machine-executable instantiation)
    ↓
Policy Engine           (CAIC-A28)
    ↓
Authorization Decision  (CAIC-A28; decision types canonical in A3 §22)
    ↓
Execution Contract      (CAIC-A23)
    ↓
Runtime Enforcement     (CAIC-A16)
    ↓
Execution
```

Layered ownership. CAIC-A3 defines the conceptual policy model, CPDL semantics, and decision types. CAIC-A28 defines the machine-executable instantiation — compilation, distribution, versioning, activation, and decision object representation. CAIC-A16 remains responsible for runtime enforcement. CAIC-A23 remains responsible for execution binding.

CAIC-A28 does not replace CAIC-A3 (Policy Architecture), CAIC-A16 (Runtime Enforcement), or CAIC-A23 (Execution Binding).

## 4. Fundamental Principles

Policy MUST be explicit.

Policy MUST be machine-readable.

Policy evaluation MUST be deterministic.

Policy versions MUST be immutable once published.

Policy changes MUST be attributable.

Policy distribution MUST preserve integrity.

Unknown policy state MUST NOT result in unrestricted execution.

Policy enforcement MUST remain independent of the AI model.

Policies MUST NOT rely solely on prompts or model alignment.

Runtime enforcement MUST remain capable of enforcing policy decisions.

Reference-Not-Restate — Where a term, schema, enum, or mechanism is authoritatively defined in another CAIC protocol (CAIC-A2 §§13–13.1, CAIC-A3 §§14/§16/§22/§36/§40, CAIC-A16 §11, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Canonical Policy Representation — CPDL

Canonical source. CPDL (CAIC Policy Description Language) is defined normatively in CAIC-A3 §16 as the CAIC policy description language. The conceptual policy model, CPDL semantics, and the canonical policy status as the corpus-wide policy representation are owned by CAIC-A3.

This protocol's role. CAIC-A28 defines the machine-executable Policy-as-Code instantiation of CPDL — the compilation, distribution, versioning, and runtime activation of policies expressed in CPDL.

CAIC-A28 does not redefine CPDL's canonical status; it consumes it. A CAIC implementation MAY translate CPDL into an implementation-specific representation provided that the normative semantics defined by A3 §16 are preserved.

Architectural invariant. Where two CAIC protocols could both claim "canonical" status for the same abstraction, one SHALL be declared the model-layer owner and the other the instantiation-layer consumer.
## 6. Policy Object

Every CAIC policy SHALL be represented by the canonical Policy Object defined in CAIC-A3 §15.1. The canonical Policy Object SHALL contain the fields and semantics specified there: `policy_id`; `version`; `category`; `enforcement_stage`; `scope`; `subject`; `resource`; `action`; `constraints`; `obligations`; `decision`; and `metadata`. CAIC-A28 defines the machine-executable instantiation and evaluation semantics without changing that canonical schema.

Each logical policy SHALL have a globally unique `policy_id`. Each version within that namespace SHALL be identified by its `version` value and SHALL be governed as a separate Policy Version.

Policy ownership, version/lifecycle control and periodic review information SHALL be maintained in accordance with CAIC-A3 §§13–14, including `owner`, `lifecycle_stage`, `status`, `review_status`, `last_reviewed_at`, `next_review_due_at`, creation metadata, effective date and integrity information. These are accompanying per-version governance attributes, not additional fields in the canonical Policy Object schema. They MAY be stored alongside the Policy Object in the same machine-readable document, provided their distinction is preserved.

CAIC-A28 implementations SHALL maintain and expose the periodic review attributes defined by CAIC-A3 §13. Their values SHALL be consistent with the applicable review schedule, completion deadline where defined, and recorded review activity. CAIC-A28 SHALL NOT define an independent review lifecycle or treat periodic review status as a Policy Lifecycle stage or operational Policy Version status.

The canonical `lifecycle_stage` SHALL identify the lifecycle stage of the specific Policy Version. The operational `status` SHALL identify that same version's operational condition. Neither attribute SHALL be conflated with the other or maintained as a lifecycle state of the `policy_id` namespace. The canonical status values, their applicability and their relationship to lifecycle stages are defined by CAIC-A3 §14 and SHALL NOT be independently redefined by this protocol.

A separate `effective_period` field is not required by the canonical Policy Object schema; the effective date SHALL be maintained as a Policy Version attribute.

## 7. Subjects

A policy subject MAY be: User; AI Agent; Workload; Runtime; Service; MCP Server; Tool; RAG Source; Network Endpoint; other explicitly defined CAIC-controlled entity.

Subject identity SHALL be resolved before authorization (per CAIC-A24 / CAIC-A27).

## 8. Resources

A policy resource MAY include: file; directory; database; API; model; container; secret; token; shell; memory; network; external service; tool; MCP resource; RAG collection.

Resources SHALL be identifiable within the applicable security domain.

## 9. Actions

Policies SHALL use explicit action definitions.

Examples include: READ; WRITE; EXECUTE; CONNECT; INVOKE; SEARCH; RETRIEVE; GENERATE; DEPLOY; DELETE; SPAWN; APPROVE; ISSUE.

The canonical action types and their semantics are defined by CAIC-A3 §§15.1 and 19. Domain-specific operation identifiers SHALL map to those canonical action types in accordance with CAIC-A3 §19.

Security-critical actions SHOULD use stable machine-readable action identifiers.

## 10. Conditions

Conditions define when a policy applies.

Conditions MAY evaluate: identity; tenant; agent identity; workload; risk class; autonomy level; execution state; runtime profile; environment; resource classification; action category; network destination; time; geographic or sovereignty boundary; security posture; attestation state.

Conditions describe policy applicability and SHALL be represented as bounded predicates within the constraints map of the canonical Policy Object defined by CAIC-A3 §15.1. A separate conditions field SHALL NOT be introduced into the canonical Policy Object schema.

Conditions SHALL be evaluated deterministically.

A bounded predicate SHALL be represented using a finite and explicitly defined expression structure supported by the implementation.

The implementation SHALL validate:
- referenced attributes against the declared policy schema and trusted Policy Evaluation Context;
- operators and operand types;
- expression structure and evaluation limits;
- handling of missing, invalid or unverifiable values.

Predicate evaluation SHALL preserve the three-valued logic and operator semantics defined in CAIC-A3 §15.1.

Predicate evaluation SHALL NOT execute arbitrary code, invoke external services or introduce side effects.

An implementation MAY use different internal representations or evaluation technologies, provided that the normative semantics and bounded-evaluation requirements of CAIC-A3 §15.1 are preserved.

## 11. Constraints

The constraints map MAY contain both:
- bounded predicates that determine whether the policy is applicable; and
- execution constraints that limit or govern the permitted execution.

Execution constraints MAY include: maximum execution time; token budget; API-call budget; resource limits; filesystem restrictions; network restrictions; geographic restrictions; tenant restrictions; tool allowlists; isolation requirements; autonomy limits.

Both categories SHALL have deterministic semantics. Execution constraints SHALL remain effective for the duration defined by the applicable policy-version attributes and execution context.

Applicability predicates SHALL determine whether the policy applies.

Execution constraints SHALL determine the limits and conditions governing an action after policy applicability has been established.

An implementation SHALL preserve this distinction during policy evaluation and runtime enforcement.

A predicate establishing policy applicability SHALL NOT, by itself, grant authorization or override execution constraints or other mandatory CAIC controls.

## 12. Obligations

For Policy Objects with category `HUMAN_APPROVAL`, CAIC-A28 SHALL interpret and enforce `approval_mode` and `human_review_mode` according to their canonical definitions in CAIC-A3 §§15.1 and 33. The selected mode SHALL be preserved in the Policy Decision Object and its associated authorization and obligation records. Missing, invalid, unsupported or ambiguous mode values SHALL NOT authorize deferred fulfillment and SHALL result in the applicable blocking decision.

A policy MAY require mandatory obligations before, during or after execution of the controlled action.

Examples include: Audit; Approval; Human Review; Notification; Encryption; Redaction; Runtime Isolation; Monitoring; Tracing; Session Termination.

The canonical obligation types and their semantics are defined by CAIC-A3 §§15.1 and 21. Approval and Human Review SHALL retain the distinct meanings and blocking or deferred-fulfillment conditions specified in CAIC-A3 §§21.1–21.2.

The timing of each mandatory obligation SHALL be explicitly established by the applicable policy semantics and SHALL be consistent with the policy's enforcement_stage defined in CAIC-A3 §15.1.

A mandatory obligation that must be satisfied before the controlled action SHALL be fulfilled before the action is authorized to proceed.

Runtime obligations SHALL be enforced during execution. Post-execution obligations SHALL be fulfilled after completion of the controlled action.

Completion of authorization SHALL be distinguished from fulfillment of obligations. Authorization MAY be complete while runtime or post-execution obligations remain outstanding, provided that all mandatory pre-execution obligations have been satisfied. Outstanding obligations SHALL remain subject to enforcement and auditable fulfillment.

Where a Policy Decision imposes a deferred obligation, the Policy Decision Object SHALL preserve the obligation type and a resolvable reference or identifier sufficient to link that obligation to its originating decision and associated `execution_id`. The linked workflow/task-management record or equivalent system of record SHALL maintain the current status and fulfillment evidence in accordance with CAIC-A3 §21. The Policy Decision Object SHALL remain immutable; subsequent status changes and fulfillment evidence SHALL NOT modify the original decision record.

## 13. Decision Types

A CAIC policy evaluation SHALL produce a defined decision.

The decision types are defined canonically in CAIC-A3 §22 (Policy Decision Types):

- ALLOW
- DENY
- REQUIRE_APPROVAL
- REQUIRE_HUMAN_REVIEW
- REQUIRE_ISOLATION
- TERMINATE_EXECUTION

This protocol does not introduce additional decision types. Any implementation-level state used during policy compilation (§40) SHALL deterministically map onto exactly these canonical types.

REQUIRE_ADDITIONAL_CONTROLS (used informally in earlier versions) maps to REQUIRE_APPROVAL or REQUIRE_ISOLATION depending on the applicable control, per the CAIC-A16 §26.1 Enforcement Outcome Mapping.

No undefined decision state SHALL authorize execution.

## 14. Policy Enforcement Stage

Each Policy Version SHALL contain the canonical `enforcement_stage` field defined in CAIC-A3 §15.1.

The supported values SHALL have the following meanings:
- `PRE` — enforcement before execution of the controlled action;
- `RUNTIME` — enforcement during execution of the controlled action;
- `POST` — enforcement after completion of the controlled action;
- `BOTH` — enforcement both before execution and after completion of the controlled action.

`BOTH` SHALL represent PRE and POST and SHALL NOT, by itself, imply RUNTIME enforcement.

Security controls requiring prevention SHALL be evaluated before the controlled action.

Post-execution validation SHALL NOT replace mandatory pre-execution authorization.

## 15. Policy Evaluation Pipeline

A CAIC authorization decision SHALL follow a deterministic evaluation process:

```text
Request
   ↓
Identity Resolution
   ↓
Scope / Tenant Resolution
   ↓
Risk Classification
   ↓
Applicable Policy Discovery
   ↓
Policy Version Selection
   ↓
Rule Evaluation
   ↓
Conflict Resolution
   ↓
Intent / Execution Context / Action Object Binding
   ↓
Approval Verification (where required)
   ↓
Execution Contract
   ↓
Runtime Authorization
   ↓
Execution
```
Policy Evaluation SHALL evaluate the specific proposed Controlled Action using the applicable subject, resource, action, Intent, and immutable Execution Context information.

The specific Action Object and its material authorization-relevant parameters SHALL be fully established before Policy Evaluation. The applicable Intent and immutable Execution Context SHALL also be available as evaluation inputs.

Following Policy Evaluation, the authoritative Intent Binding and Action Binding SHALL bind the exact Intent, Action Object version, and immutable Execution Context that were evaluated.

The binding process SHALL NOT modify, substitute, or expand the evaluated action, its material parameters, or its authorization-relevant context.

Where any material authorization-relevant attribute of the proposed Intent, Action Object, or Execution Context changes after Policy Evaluation and before completion of the authoritative bindings, the affected action SHALL undergo Policy Re-Evaluation before Approval Verification or Runtime Authorization.

Where mandatory pre-execution Approval is required, the Approval request SHALL occur only after the applicable authoritative bindings have been established. Approval Verification SHALL verify the Approval against the exact Action Object version and immutable Execution Context established by those bindings.

Where Approval is not required, the Approval Verification stage SHALL be omitted without bypassing any other mandatory stage.

A Deferred Obligation Record SHALL NOT be treated as a pending mandatory pre-execution Approval. Its handling SHALL follow CAIC-A3 §21.2 and CAIC-A23 §7.

Skipping a mandatory applicable stage SHALL constitute non-conformance.

## 16. Policy Engine

The Policy Engine SHALL: load the applicable approved Policy Set and its member Policy Objects; validate the exact Policy Set version and status; validate each member policy version and approval; verify Policy Set and member policy integrity; verify that each member Scope Level is included in the Policy Set `scopes`; verify the applicable Policy Configuration Binding and configuration transaction; evaluate applicable rules; resolve conflicts under CAIC-A3 §§24–25; generate a deterministic decision; return required constraints and obligations; produce the Policy Decision Object and required audit information; validate that every constraint type used by each member Policy Object is explicitly declared, supported by the implementation, and has valid value structure and defined semantics; and reject activation or authorization use of a Policy Object containing an undeclared, unknown, unsupported or invalid constraint type.

The Policy Engine SHALL NOT be controlled by the AI model.

## 17. Separation of Policy and Execution

The component evaluating policy SHALL remain logically separated from the component executing AI actions.

Logical separation does NOT require physical process separation. A policy engine and an executor MAY run in the same process, provided that policy decision interfaces, authority boundaries, and data flows are logically distinct and auditable.

The execution component SHALL NOT independently determine whether an action is permitted or independently grant authority. It SHALL enforce the applicable Policy Decision and the separate Runtime Authorization issued under CAIC-A16.

The model MUST NOT act as the final policy authority.

## 18. Deterministic Evaluation

Identical Policy Set version, exact evaluated member Policy Object versions, input context, subject, resource, action, and evaluated applicability predicates SHALL produce the same policy decision.

Randomized policy evaluation SHALL NOT be used for authorization.

## 19. Policy Precedence

CAIC-A3 §§24–25 define the canonical Policy Authority, Policy Scope, Applicability Context, and two-pass Policy Precedence model.

The Policy Engine SHALL implement that canonical model. CAIC-A28 SHALL NOT establish an independent or conflicting policy hierarchy.

Tenant, project, session, agent, workload, and user attributes SHALL be treated as Applicability Context attributes or policy-specific qualifiers under CAIC-A3 §24.2. They SHALL NOT be treated as additional canonical Policy Scope Levels.

The Policy Engine SHALL first determine applicability, Policy Authority, and Scope precedence under CAIC-A3 §24 and §24.6 Pass 1. It SHALL then apply decision-severity precedence and restriction aggregation under CAIC-A3 §25 and §24.6 Pass 2.

A Compliance Profile MAY add stricter precedence or exclusivity requirements as permitted by CAIC-A3 §24.6, but SHALL NOT remove or weaken GLOBAL or JURISDICTION exclusivity within their authorized domains.


## 20. Deny-Overrides-Allow

Among policies remaining applicable after CAIC-A3 §24.6 Pass 1, DENY SHALL prevail over ALLOW in accordance with CAIC-A3 §25.

This rule SHALL NOT bypass or replace the Policy Authority, Policy Scope, or applicability determination required by CAIC-A3 §24. A higher-scope ALLOW SHALL NOT automatically cancel an independently applicable lower-scope DENY.


## 21. Most-Restrictive-Constraint Rule

Where multiple policies remaining applicable after CAIC-A3 §24.6 Pass 1 impose different constraints, the more restrictive applicable constraint SHALL prevail in accordance with CAIC-A3 §26.2.

Examples include: lower autonomy ceiling; shorter execution time; smaller resource budget; narrower network allowlist; stronger isolation; additional approval.

## 22. Global Prohibitions

A prohibition issued by an authorized GLOBAL or JURISDICTION Policy Authority SHALL NOT be overridden by a lower-scope policy within the prohibition's applicable domain, in accordance with CAIC-A3 §§24.3 and 24.6.

A Scope Level label alone SHALL NOT confer exclusive authority. The source of the prohibition SHALL be authorized under CAIC-A3 §5.1.

A domain, tenant, session, agent, or user-specific policy SHALL NOT authorize an action explicitly prohibited by an applicable higher-authority mandatory policy.


## 23. Autonomy Policy

Policies MAY restrict permitted autonomy levels.

The policy ceiling MUST NOT increase the autonomy ceiling established by CAIC-A2.

The effective policy ceiling SHALL satisfy:

```text
Effective Policy Ceiling = MIN(CAIC-A2 Autonomy Ceiling, Applicable Policy Ceiling)
```

Relationship to CAIC-A2 §§13–13.1 Effective Authority Rule and typed Intersection semantics. The MIN() above is the single-dimension (autonomy-level) instantiation of the typed Intersection operation defined in CAIC-A2 §13.1, applied specifically to the autonomy scalar.

This section does not introduce an independent ceiling-computation method; the general Effective Authority and Intersection model is owned by CAIC-A2 §§13–13.1.

A policy cannot create autonomy authority that CAIC-A2 does not permit.

## 24. Forbidden Actions

Security-critical forbidden actions SHALL be represented explicitly.

Examples include: approve_credit; issue_loan; modify_contract; delete_production_data; execute_unapproved_transaction; access_restricted_data.

A forbidden action SHALL result in DENY or another explicitly permitted restrictive outcome (per CAIC-A3 §22).

Taxonomy. The Absolute / Conditional taxonomy of forbidden actions is defined canonically in CAIC-A3 §26. This section's examples are illustrative; the canonical classification is owned by CAIC-A3 §26.

## 25. Human Escalation

A policy MAY require human escalation.

Where escalation is required, the policy SHALL define, as applicable: recipient; approval role; timeout; approval scope; audit requirement; permitted continuation path.

An escalation requirement MUST NOT be silently converted into ALLOW.

## 26. Policy Exceptions

Exceptions SHALL be: explicitly defined; authorized; scoped; time-limited; attributable; auditable.

Permanent undocumented exceptions are PROHIBITED.

An exception MUST NOT override a mandatory global prohibition unless the applicable CAIC governance model explicitly provides such authority.

Exceptions SHALL conform to the Exception Object schema defined in CAIC-A3 §43.2.

## 27. Policy Versioning

Every Policy Object SHALL have an immutable version identifier.

Published Policy Object versions MUST NOT be modified. Published Policy Set versions SHALL also remain immutable and SHALL follow the version-creation triggers defined in CAIC-A3 §15.3.

A Policy Object change SHALL create a new Policy Object version. A Policy Set membership, referenced member-version, or `scopes` change SHALL create a new Policy Set version under CAIC-A3 §15.3.

Historical Policy Object and Policy Set versions SHALL remain available for audit and reconstruction according to applicable retention requirements.

## 28. Policy Lifecycle

The canonical policy lifecycle state machine is defined by CAIC-A3 §14. This protocol's machine-executable instantiation SHALL be a faithful projection of that canonical state machine, including its per-version semantics, permitted transitions, terminal state and operational status constraints.

The canonical lifecycle stages are:
`DRAFT`, `VALIDATION`, `REVIEW`, `APPROVAL`, `PUBLICATION`, `DISTRIBUTION`, `RUNTIME_ACTIVATION`, `MONITORING` and `RETIRED`.

The canonical operational statuses are:
`PENDING`, `ACTIVE`, `SUPERSEDED`, `REVOKED`, `EXPIRED` and `RETIRED`.

The canonical `lifecycle_stage` and operational `status` SHALL remain distinct attributes of each Policy Version. A28 SHALL NOT collapse, rename or independently redefine either attribute.

Mapping (informative — CAIC-A3 §14 is authoritative):

| A3 §14 Lifecycle Stage (canonical) | A28 §28 Lifecycle Stage (projection) | Operational Status | Authorization Eligibility |
| --- | --- | --- | --- |
| DRAFT | DRAFT | PENDING | NOT ELIGIBLE |
| VALIDATION | VALIDATION | PENDING | NOT ELIGIBLE |
| REVIEW | REVIEW | PENDING | NOT ELIGIBLE |
| APPROVAL | APPROVAL | PENDING | NOT ELIGIBLE |
| PUBLICATION | PUBLICATION | PENDING | NOT ELIGIBLE |
| DISTRIBUTION | DISTRIBUTION | PENDING | NOT ELIGIBLE |
| RUNTIME_ACTIVATION | RUNTIME_ACTIVATION | PENDING while activation checks are incomplete; ACTIVE only after successful checks | PENDING: NOT ELIGIBLE; ACTIVE: ELIGIBLE subject to all other controls |
| MONITORING | MONITORING | ACTIVE or SUPERSEDED | ACTIVE: ELIGIBLE subject to continuous authorization and all other controls; SUPERSEDED: NOT ELIGIBLE for new authorization decisions |
| RETIRED | RETIRED | RETIRED, REVOKED, EXPIRED or SUPERSEDED | NOT ELIGIBLE |

`SUPERSEDED` is a canonical operational status defined by CAIC-A3 §14, not a lifecycle stage. A superseded Policy Version SHALL NOT be used for new authorization decisions. The successor Policy Version SHALL be identified where one exists. `SUPERSEDED` SHALL remain the operational status if the version subsequently reaches the `RETIRED` lifecycle stage.

`REVOKED`, `EXPIRED` and `RETIRED` are terminal operational statuses and SHALL appear only with `lifecycle_stage=RETIRED`, as specified by CAIC-A3 §14. `REVOKED` SHALL apply only to a version that reached `RUNTIME_ACTIVATION`; withdrawal before that stage SHALL use `RETIRED` status. A version at `lifecycle_stage=RETIRED` SHALL NOT be reactivated.

A Policy Version SHALL NOT be used as an active authorization policy before successful `RUNTIME_ACTIVATION` and `status=ACTIVE`. In particular, DRAFT, VALIDATION, REVIEW, APPROVAL, PUBLICATION and DISTRIBUTION SHALL NOT authorize execution. At `RUNTIME_ACTIVATION`, `PENDING` SHALL remain NOT ELIGIBLE while checks are incomplete; only `ACTIVE` following successful checks is eligible, subject to all other controls. Approval or publication alone SHALL NOT confer runtime authorization eligibility. Failed, incomplete, unknown or unverifiable runtime activation SHALL remain NOT ELIGIBLE and SHALL fail securely.

This projection SHALL preserve the transition, rollback, audit and immutability requirements defined by CAIC-A3 §14. The canonical lifecycle SHALL remain authoritative; A28 SHALL NOT introduce an independent lifecycle state machine.

## 29. Policy Approval

Each member Policy Object SHALL be approved by an authorized governance authority before becoming active. The composition and applicability of the Policy Set SHALL receive a separate CAIC-A12 G3 Policy Set approval under CAIC-A3 §15.3. The Policy Set approval SHALL reference all member Policy Object approvals and SHALL NOT substitute for them. Both the Policy Set approval and all member Policy Object approvals SHALL be valid at activation.

Material Policy Object or Policy Set changes SHALL undergo applicable approval and validation.

Policy Object and Policy Set approvals SHALL be attributable.

## 30. Policy Integrity

Every active policy SHALL have a verifiable integrity state.

Where cryptographic protection is used, the policy SHOULD include: integrity hash; signature; signing authority; version; timestamp; applicable trust information. Where a digital signature is mandatory under the applicable requirements of the standard, the signature SHALL be present and verifiable; this general SHOULD provision SHALL NOT reduce that requirement.

Invalid policy integrity SHALL prevent activation.

Cryptographic mechanism SHALL follow CAIC-A25 where applicable.

## 31. Policy Distribution

Policy repositories and distribution channels SHALL support: authenticated distribution; integrity verification; version synchronization; controlled rollback; auditability.

Policy distribution MUST NOT bypass policy approval.

## 32. Runtime Policy Activation

Before activation, the Runtime SHALL verify: Policy Set identity and exact version; each member Policy Object identity and exact version; member Scope Level membership in the Policy Set `scopes`; Policy Set Version and member Policy Version `lifecycle_stage` and `status`, including compliance with the lifecycle-stage/status constraints defined in CAIC-A3 §14; Policy Set approval and all member Policy Object approvals; Policy Configuration Binding and configuration transaction consistency; integrity; compatibility; dependencies; and applicable signature requirements.

Unsigned or otherwise unverifiable Policy Sets or member Policy Objects SHALL NOT be activated where a signature is required by the applicable CAIC protocol, Compliance Profile, or governance requirement, applying CAIC-A25 §§13 and 13.1.

The Runtime SHALL perform Policy Set activation as an all-or-nothing operation.

The Runtime SHALL activate the complete approved Policy Set composition only after all required checks for the Policy Set, every exact member Policy Version, and the applicable Policy Configuration Binding have succeeded.

If any required check fails, remains incomplete, or produces an unknown or unverifiable result, the Runtime SHALL NOT activate the Policy Set or authorize execution using that Policy Set.

The Runtime SHALL NOT partially activate the composition, omit a member, or silently substitute another Policy Version or Policy Configuration Binding.

## 33. Policy Synchronization

Distributed Policy Engines SHALL maintain a known and verifiable Policy Set version, exact member Policy Object versions, and applicable Policy Configuration Binding.

A runtime MUST NOT silently operate with an unknown, unapproved, superseded, or unverifiable Policy Set version, member Policy Object version, or configuration binding.

Where synchronization fails, the implementation SHALL enter the applicable protected state rather than silently expanding permissions.

### 33.1 Policy Revocation Synchronization

Distributed Policy Engines SHALL receive, verify, and apply the authoritative revocation status of each Policy Version included in their active or potentially applicable Policy Sets.

A Policy Version with status `REVOKED` SHALL NOT be used to authorize any subsequent Controlled Action.

Where the current revocation status cannot be reliably established, or synchronization is delayed, incomplete, inconsistent, or unverifiable, the affected Policy Engine SHALL NOT issue or maintain authorization based on the potentially revoked Policy Version and SHALL enter the applicable protected state.

Revocation synchronization SHALL preserve the authoritative revocation effective time and attributable evidence of its propagation and verification. Runtime detection time SHALL remain separately identifiable.

### 33.2 Policy Supersession Synchronization

Distributed Policy Engines SHALL receive, verify, and apply authoritative supersession events for Policy Versions and Policy Set versions within their active or potentially applicable scopes.

A predecessor version SHALL NOT be used to authorize a subsequent Controlled Action from its authoritative supersession effective time, even where a distributed Policy Engine has not yet received or completed local processing of the supersession event.

Where the current supersession status, effective time, successor identity, exact successor composition, or applicable Policy Configuration Binding cannot be reliably established, the affected Policy Engine SHALL NOT issue or maintain authorization based on the potentially superseded predecessor and SHALL enter the applicable protected state.

Supersession synchronization SHALL preserve the authoritative effective time separately from local detection, receipt, and enforcement times. Evidence SHALL identify the predecessor, successor, affected scopes, synchronization state, and enforcement outcome.

## 34. Policy Decision Object

A Policy Decision Object SHALL contain, at minimum, `decision_id`; `policy_set_id`; `policy_set_version`; `policy_id`; `policy_version`; `evaluated_policy_refs` (the exact `policy_id` and `policy_version` of every member Policy Object evaluated); `policy_configuration_binding_ref`; `config_transaction_id`; `policy_engine_id`; `policy_engine_version`; `execution_id`; `execution_context_ref`; `decision`; `subject`; `resource`; `action`; `timestamp`; and `trace_id`. Where an AI agent is the immediate actor, it SHALL also contain `agent_id`; where no AI agent is the immediate actor, `agent_id` SHALL be absent. The object SHOULD additionally contain: evaluated_rules; matching_conditions; obligations; runtime_restrictions; authorized_actions; denied_actions; execution_constraints; and expiration. These SHOULD fields MAY be omitted only where the decision record and associated evidence remain sufficient to satisfy CAIC-A3 §38; their omission SHALL NOT render the decision opaque or prevent an authorized auditor or operator from establishing why the action was permitted or denied. `config_transaction_id` SHALL carry the exact `transaction_id` value in the applicable Policy Configuration Binding under CAIC-A3 §15.3 and SHALL NOT identify an independently generated transaction.

Where the decision imposes one or more obligations, the `obligations` content SHALL be present notwithstanding its general SHOULD classification above. For each deferred obligation, it SHALL contain or resolve to an obligation identifier/reference that links the obligation to the originating `decision_id` and `execution_id`. The current obligation status and fulfillment evidence SHALL remain in the linked workflow/task record and SHALL NOT be written back by mutating this Policy Decision Object.

The decision SHALL be attributable to the applicable policy evaluation. `policy_engine_id` SHALL uniquely identify the specific Policy Engine instance, or equivalent decision-component instance, that performed this evaluation; it SHALL NOT be merely a product or vendor name. `policy_engine_version` SHALL identify the exact deployed implementation version and SHOULD include an immutable build or commit identifier where available. Both fields SHALL be recorded as part of the evidence for the corresponding `decision_id` and SHALL match the values preserved under CAIC-A3 §50. An implementation SHALL NOT produce a conformant decision record where the evaluating component or its deployed version cannot be reliably identified. `execution_id` and `execution_context_ref` SHALL identify the same Execution Object and exact immutable Execution Context used for the evaluation, as defined by CAIC-A23 §§5–6. `agent_id`, where applicable, SHALL identify the immediate acting agent and SHALL NOT substitute for the authority-subject identity. `policy_id` and `policy_version` identify the Policy Object directly associated with this Policy Decision Object; `evaluated_policy_refs` is the complete list of all member Policy Objects evaluated and SHALL be authoritative for full evaluation attribution. `policy_set_id`, `policy_set_version`, `evaluated_policy_refs`, and `policy_configuration_binding_ref` SHALL resolve to the exact approved Policy Set and member Policy Object versions governing the evaluation. `policy_configuration_binding_ref` SHALL resolve to the tuple `policy_set_id`, `policy_set_version`, and `transaction_id` defined by CAIC-A3 §15.3. The `config_transaction_id` field SHALL equal the binding's `transaction_id` and carry the same configuration transaction value defined by CAIC-A16 §11.

Where policy evaluation depends on autonomy, it SHALL use the Pre-Execution Assessed Autonomy value in the referenced Execution Context under CAIC-A23 §6. Effective Autonomy is an actual-execution measure and SHALL NOT be substituted for the pre-execution value in the initial Policy Decision. The Policy Decision Object remains bound to that exact Execution Context through `execution_context_ref`.

The decision field SHALL use the canonical CAIC-A3 §22 decision types.

## 35. Decision Binding

A generated decision SHALL be bound to the exact Execution Object and immutable Execution Context used for the policy evaluation. The binding SHALL include `execution_id` and `execution_context_ref`, and SHALL include `agent_id` where an AI agent is the immediate actor. It SHALL also preserve, as applicable: authority-subject identity; authenticated identity; workload identity; tenant; runtime; execution contract; intent; authorized resources; authorized actions; applicable network destinations; applicable tools; exact Policy Set ID and version; all evaluated Policy Object identifiers and versions; Policy Configuration Binding; Policy Decision Reference (`decision_id`); and the configuration transaction value.

The `execution_context_ref` SHALL resolve to the exact context instance or version defined by CAIC-A23 §6. `agent_id` SHALL identify the immediate acting agent as distinguished from the authority subject under CAIC-A23 §20.1 and shall be verified under CAIC-A27. Where no AI agent is the immediate actor, `agent_id` SHALL be absent.

A decision MUST NOT be transferable, replayed, or reused between distinct Execution Objects, execution contexts, authority subjects, agents, workloads, runtimes, tenants, or execution sessions. A28 produces the policy evaluation decision; final Runtime Authorization remains owned by CAIC-A16.

## 36. Continuous Authorization

Policy authorization SHALL remain effective throughout controlled execution.

Authorization MAY become invalid because of: policy change; identity change; execution-contract change; runtime change; risk escalation; autonomy change; security-state change; expiration.

When authorization becomes invalid, the affected execution is subject to the invalidation, reauthorization, and runtime-enforcement requirements of CAIC-A23 §28 and CAIC-A16 §28.

## 37. Policy Update During Execution

A Policy Object or Policy Set update SHALL NOT silently modify the authorization basis of an active execution. A change to the applicable Policy Configuration Binding or configuration transaction SHALL also be treated as an authorization-relevant configuration change.

A policy or binding update that does not supersede or otherwise invalidate the authorization basis of an active Execution MAY apply only to subsequent executions, provided that the existing authorization remains valid under all applicable requirements of the standard.

Where an approved successor Policy Version or Policy Set version supersedes an object forming part of an active Execution's authorization basis, the predecessor's authorization SHALL cease to authorize subsequent Controlled Actions in the affected scope from the authoritative supersession effective time. The active Execution SHALL be handled under CAIC-A23 §28.2; the update SHALL NOT silently grandfather continued execution under the predecessor.

An active Execution SHALL remain immutably bound to the exact approved Policy Set version, evaluated member Policy Object versions, and Policy Configuration Binding used for its authorization decision. This historical binding preserves attribution and evidence; it SHALL NOT be interpreted as permission to continue Controlled Actions after that authorization basis ceases to be valid.

A successor Policy Set SHALL identify its exact member Policy Object versions and configuration binding. Implementations SHALL NOT mutate the active composition in place, silently substitute a member version, or automatically transfer the predecessor Execution's authority to the successor. Any continuation requiring the successor authorization basis SHALL follow CAIC-A23 §28.2 and use a new Execution Object and execution_id.

## 38. Configuration Atomicity

Policy changes SHALL be associated with the applicable configuration transaction.

Canonical mechanism. The config_transaction_id mechanism is defined canonically in CAIC-A16 §11 (Configuration Consistency).

This protocol SHALL propagate the same configuration transaction value across the CAIC-A2 Autonomy Map, the `transaction_id` in the CAIC-A3 Policy Configuration Binding, and Runtime configuration. The canonical transaction mechanism is defined by CAIC-A16 §11. The `config_transaction_id` in the Policy Decision Object SHALL carry that same value; it is not an independently generated identifier.

Where applicable:

```text
CAIC-A2.AutonomyMap.transaction_id ==
CAIC-A3.PolicyConfigurationBinding.transaction_id ==
CAIC-A23.ExecutionObject.config_transaction_id ==
the active Runtime configuration's config_transaction_id ==
PolicyDecisionObject.config_transaction_id
```

The applicable Policy Set ID and version SHALL remain consistent across the Policy Configuration Binding, Policy Decision Object, and Runtime configuration. A material mismatch SHALL cause revalidation or blocking. The `transaction_id` in the CAIC-A3 Policy Configuration Binding and `config_transaction_id` in the Policy Decision Object and Runtime configuration identify the same configuration transaction. The `transaction_id` in the CAIC-A23 Execution Object remains the separate request/transaction grouping identifier and SHALL NOT be substituted for the configuration transaction value.


## 39. Policy Dependencies

Policies MAY depend on: other policies; identity state; risk classification; autonomy classification; model state; agent state; tool state; RAG state; network state; isolation state.

Dependencies SHALL be explicit.

An unresolved mandatory dependency SHALL NOT silently produce ALLOW.

## 40. Policy Compilation and Translation

CPDL MAY be compiled or translated into an executable representation for a policy engine.

Canonical distinction. The distinction between policy-decision engines (OPA/Rego, Cedar, Kubernetes Admission Policies, etc.) and enforcement mechanisms (Envoy, eBPF, CAIC Runtime Engine, etc.) is defined canonically in CAIC-A3 §40 (Policy Compiler and Enforcement Targets).

This section does not restate the engine/enforcement target lists; it adds Policy-as-Code-specific compilation requirements:

- CPDL → target translation semantics;
- version pinning (a compiled artifact SHALL reference its source CPDL version);
- translation-fidelity verification (compiled artifact SHALL be verifiable against source CPDL semantics);
- compiled-artifact integrity protection (per §30);
- rollback of compiled artifacts (per §31).

Translation fidelity rule. Translation MUST NOT: remove a prohibition; expand authorization; increase autonomy; remove a mandatory obligation; weaken a required constraint.

A translation-fidelity failure SHALL be treated as a policy integrity failure (§30).

## 41. Policy Engine Independence

The standard SHALL remain independent of a particular policy engine.

Implementations MAY use: OPA; Rego; Cedar; custom policy engines; distributed policy engines; embedded policy engines.

Conformance SHALL be evaluated against CAIC policy semantics (per CAIC-A3 §16 / this protocol), not against the use of a particular product.

## 42. Policy Failure

If the Policy Engine cannot produce a trustworthy deterministic decision:

```text
NO VALID POLICY DECISION
        ↓
NO AUTHORIZATION
        ↓
PROTECTED STATE
```

Policy-engine failure MUST NOT result in unrestricted execution.

CAIC-A16 runtime requirements SHALL determine the applicable enforcement response.

## 43. Policy and AI Models

AI models MAY: propose policy-relevant information; classify requests; suggest policy candidates; assist policy authoring.

AI models MUST NOT independently: activate policies; modify active policies; bypass policy evaluation; override mandatory prohibitions; grant themselves permissions; increase autonomy; alter policy precedence.

## 44. Policy and Agent Systems

Policies SHALL be capable of governing: agent identity; agent scope; delegation; sub-agent creation; tool access; MCP access; execution budgets; autonomy; network communication; RAG access.

Agent-generated policy changes SHALL remain subject to external governance and approval.

## 45. Policy and MCP/RAG/Network Controls

CAIC-A28 SHALL provide policy inputs for applicable specialized controls: CAIC-A17 MCP authorization; CAIC-A19 RAG retrieval authorization; CAIC-A41 network authorization; CAIC-A40 isolation requirements.

Enforcement of the respective technical controls remains governed by the applicable requirements of CAIC-A17, CAIC-A19, CAIC-A41, and CAIC-A40.

CAIC-A28 SHALL NOT replace their enforcement mechanisms.

## 46. Audit Requirements

Security-relevant policy evaluations SHALL be auditable.

Where applicable, the audit record SHALL include: policy_id; policy_version; evaluation stage; decision; enforcement action; reason; trace_id; timestamp; config_transaction_id.

Audit architecture is governed by CAIC-A10.

## 47. Evidence & Integrity

Policy artifacts and security-relevant policy decisions SHALL be capable of integrity verification.

CAIC-A25 SHALL provide applicable cryptographic evidence and integrity mechanisms.

Policy integrity failures SHALL be detectable.

## 48. Runtime Policy Enforcement Chain

The Policy Enforcement Chain is:

```text
Policy Evaluation
        ↓
Decision
        ↓
Execution Authority
        ↓
Execution Contract (CAIC-A23)
        ↓
Runtime Enforcement (CAIC-A16)
        ↓
Execution
```

Each node SHALL preserve the decision's canonical type (per CAIC-A3 §22) and its mandatory binding to `execution_id`, `execution_context_ref`, and `agent_id` where applicable (§§34–35).

### 48.1 Node-Level Prohibitions

The following Runtime behaviors retained from earlier versions of this protocol are PROHIBITED, and each maps to a specific node in the chain:

| Prohibited Runtime behavior | Chain node |
| --- | --- |
| Convert DENY into ALLOW | Decision → Execution Authority |
| Bypass approval | Execution Authority → Execution Contract |
| Ignore mandatory obligations | Execution Contract → Runtime Enforcement |
| Substitute policy version silently | Policy Evaluation → Decision |
| Operate on unknown policy state | Policy Evaluation → Decision |
| Transfer decision to unrelated context | Decision → Execution Authority |

## 49. Trusted and Untrusted Policy Input

The trusted/untrusted policy input classification follows the model defined canonically in CAIC-A3 §36 (Trusted and Untrusted Inputs).

This protocol applies that model specifically to:

- CPDL compilation-time context resolution (using the applicable conditions in §10 and evaluation pipeline in §15);
- Runtime model-output handling (§43 Policy and AI Models).

A28 does not independently redefine trust boundaries for policy input.

## 50. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | No Valid Policy → No Authorization. |
| 2 | Policy SHALL be explicit and machine-readable. |
| 3 | Policy evaluation SHALL be deterministic. |
| 4 | Deny overrides Allow. |
| 5 | More restrictive applicable constraints prevail. |
| 6 | Global prohibitions cannot be silently overridden by lower-scope policies. |
| 7 | Policy MUST NOT expand the CAIC-A2 Autonomy Ceiling. |
| 8 | Published policy versions SHALL be immutable. |
| 9 | Unknown or unverifiable policy state MUST NOT authorize execution. |
| 10 | Policy-engine failure MUST NOT result in fail-open authorization. |
| 11 | AI-generated content MUST NOT modify active policy without external authorization. |
| 12 | Authorization decisions SHALL be bound to their execution context. |
| 13 | Policy changes SHALL be attributable. |
| 14 | Security-relevant policy decisions SHALL be auditable. |
| 15 | Policy translation MUST NOT weaken normative semantics. |
| 16 | No policy may bypass mandatory CAIC runtime controls. |
| 17 | No policy may create authority above the CAIC governance boundary. |
| 18 | Policy distribution SHALL preserve integrity. |
| 19 | Policy approval SHALL be required before activation. |
| 20 | Policy exceptions SHALL be scoped and time-bounded. |
| 21 | CPDL SHALL be defined canonically by CAIC-A3 §16; A28 is the instantiation layer (§5). |
| 22 | Policy Lifecycle SHALL follow CAIC-A3 §14; A28's §28 is a faithful projection (§28). |
| 23 | Decision types SHALL use the canonical CAIC-A3 §22 enum (§13). |
| 24 | config_transaction_id SHALL use the canonical CAIC-A16 §11 mechanism (§38). |
| 25 | Effective Policy Ceiling SHALL be a single-dimension instance of CAIC-A2 §§13–13.1 Intersection (§23). |

## 51. Prohibited Policy Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Policy implemented only in prompts | PROHIBITED |
| Policy evaluation and execution without logical separation | PROHIBITED |
| Unversioned active policy | PROHIBITED |
| Hidden policy change | PROHIBITED |
| Unapproved active policy | PROHIBITED |
| Policy-engine fail-open | PROHIBITED |
| AI model modifying its own active policy | PROHIBITED |
| Policy bypassing CAIC-A16 | PROHIBITED |
| Policy expanding CAIC-A2 autonomy ceiling | PROHIBITED |
| Global prohibition overridden by lower-scope policy | PROHIBITED |
| Missing audit trail for required decisions | PROHIBITED |
| Undefined decision state granting execution | PROHIBITED |
| Transfer of authorization decision between unrelated contexts | PROHIBITED |
| Integrity failure treated as valid policy | PROHIBITED |
| Unresolved mandatory dependency treated as ALLOW | PROHIBITED |
| Policy distribution without integrity verification | PROHIBITED |
| Redefining CPDL instead of referencing CAIC-A3 §16 | PROHIBITED |
| Independent Policy Lifecycle diverging from CAIC-A3 §14 | PROHIBITED |
| Independent Decision Types diverging from CAIC-A3 §22 | PROHIBITED |
| Independent config_transaction_id mechanism diverging from CAIC-A16 §11 | PROHIBITED |
| Restating policy compiler/enforcement target lists instead of referencing CAIC-A3 §40 | PROHIBITED |

## 52. Validation Requirements

Every CPDL policy SHALL support applicable: schema validation; version validation; signature verification; dependency validation; integrity verification; compatibility validation; deterministic evaluation testing.

CAIC-A28 SHALL be validated through CAIC-A4. Validation SHALL include policy behavior, including negative and bypass scenarios.

Minimum validation:

- policy identity;
- policy version immutability;
- policy integrity;
- policy approval gate;
- deterministic decision;
- deny-overrides-allow;
- most-restrictive-constraint;
- policy precedence;
- global prohibition enforcement;
- autonomy ceiling enforcement;
- forbidden action denial;
- human escalation;
- exception scope and expiry;
- policy distribution integrity;
- runtime policy activation gate;
- config_transaction_id consistency;
- policy decision binding;
- continuous authorization;
- policy update during execution handling;
- fail-secure behavior;
- AI model cannot modify active policy;
- CPDL translation fidelity;
- CPDL canonical reference (§5) — A28 does not redefine A3 §16;
- Policy Lifecycle conformance (§28, CAIC-A3 §14);
- Decision types canonical (§13, A3 §22);
- config_transaction_id canonical (§38, A16 §11);
- Effective Policy Ceiling = MIN() instance of A2 §§13–13.1 Intersection (§23);
- Trusted/untrusted policy input via A3 §36 (§49).

## 53. Minimum Conformance

A CAIC implementation claiming CAIC-A28 conformance SHALL: implement the normative CPDL policy model or semantically equivalent representation; support machine-readable policies; maintain immutable policy versions; support deterministic evaluation; implement explicit authorization; implement deny-overrides-allow; enforce applicable constraints; enforce autonomy ceilings (per A2 §§13–13.1 instance); support policy lifecycle (per A3 §14 projection); support policy approval; verify policy integrity; securely distribute policies; prevent activation of unapproved policies; maintain policy decision traceability; support policy-to-execution binding; fail securely on unresolved mandatory policy decisions; prevent AI models from independently modifying active policy; integrate with CAIC-A16, CAIC-A23, and applicable specialized protocols; support CAIC-A4 validation and CAIC-A10/CAIC-A25 evidence requirements.

## 54. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy ceiling; §34 Effective Authority formula (§23) |
| CAIC-A3 | Policy architecture; Policy Set and Policy Configuration Binding (§15.3); Policy Decision Reference (§15.3); CPDL (§16, canonical); Policy Lifecycle (§14, canonical); Decision Types (§22, canonical); Trusted/Untrusted Input (§36, canonical); Compiler/Enforcement Targets (§40, canonical); Exception Object (§43.2) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency restrictions |
| CAIC-A7 | Risk-based policy |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI |
| CAIC-A15 | Compliance Statement |
| CAIC-A16 | Runtime enforcement; §11 config_transaction_id (canonical, §38); §26.1 Enforcement Outcome Mapping (§13) |
| CAIC-A17 | MCP policy |
| CAIC-A18 | Agent policy |
| CAIC-A19 | RAG policy |
| CAIC-A20 | Observability |
| CAIC-A21 | Monitoring |
| CAIC-A22 | Recovery |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Identity |
| CAIC-A25 | Evidence integrity; §13.1 signature escalation (§30, §32) |
| CAIC-A26 | Resilience |
| CAIC-A27 | Agent identity |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain |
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
