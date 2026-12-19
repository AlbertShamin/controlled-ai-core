# CAIC-A34 — Human Oversight

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
CAIC-A34 defines the normative requirements for Human Oversight of AI systems.

The purpose of CAIC-A34 is to ensure that an authorized human can, where required: understand the relevant AI state; review proposed actions; approve or reject controlled actions; interrupt execution; override AI decisions; escalate decisions; challenge or contest AI outcomes; initiate or request restriction or suspension.

Human Oversight SHALL remain effective within the applicable autonomy, risk, safety, security, and governance boundaries.

### 1.1 Normative Terms Used in This Document
For self-contained reading of CAIC-A34, the following terms are used with the meaning defined below.

| Term | Working definition |
| --- | --- |
| Human Oversight | The six-capability model defined in §9. |
| HITL / HOTL / Escalation | The three oversight modes defined in §6. |
| Human Oversight Capabilities (HOC) | The six mandatory capabilities listed in §9. |
| Contestability Review | The state machine defined in §44.1. |
| Override | The human action defined in §19. |
| Cryptographic Override Anchor | The binding mechanism defined in §22; consumes CAIC-A25 §13 / §22. |
| Operator Readiness | The readiness check defined in §29–§30; verifier rigor per CAIC-A27 §17.1. |
| Safe Degradation | The state machine defined in CAIC-A26 §30.1. |
| Silence ≠ Approval / Timeout ≠ Approval | Safeguards defined in §§12–13 and §27. |

## 2. Scope
CAIC-A34 applies to AI systems, agents, autonomous workflows, orchestration systems, decision-support systems, and AI-enabled execution systems where human oversight is required by: CAIC; risk classification; autonomy level; policy; organizational governance; applicable regulation; safety requirements; security requirements; contractual requirements.

CAIC-A34 applies to cloud, hybrid, on-premise, local, edge, air-gapped, and sovereign deployments.

## 3. Architectural Role
CAIC-A34 defines the human-control boundary.

CAIC-A34 does not replace: CAIC-A6 (Emergency Control); CAIC-A7 (Risk Classification); CAIC-A11 (AISO); CAIC-A12 (Approval Gates); CAIC-A16 (Runtime Security Layer); CAIC-A18 (Agent Execution Control); CAIC-A20 (Runtime Observability); CAIC-A21 (Runtime Behavior Monitoring); CAIC-A23 (Execution Model & Action Binding); CAIC-A25 (Evidence & Cryptographic Integrity); CAIC-A35 (Incident Response).

CAIC-A34 determines how human authority participates in these mechanisms.

## 4. Fundamental Principle
Human Oversight MUST provide an authorized human with sufficient visibility, intervention capability, and escalation authority to control AI actions within the applicable autonomy scope.

Human Oversight SHALL be an actual control capability, not merely a documented organizational role.

## 5. Fundamental Principles
- Effective Oversight — Human Oversight must be effective, not merely documented.
- Explicit Approval — Required human approval must be explicit.
- Silence ≠ Approval — Silence must not equal approval.
- AI ≠ Human — AI recommendations must not equal human decisions.
- Attributable Decisions — Human decisions must be attributable.
- Context-Bound — Human decisions must be bound to their execution context.
- No Scope Expansion — Approval must not silently expand scope.
- Override Within Authority — Override must remain within authorized human authority.
- Enforceable Interrupt — Interrupt must be enforceable.
- No Bypass — Mandatory Human Oversight must not be bypassed by autonomous execution.
- Escalation ≠ Authority Creation — Escalation must not create authority.
- Delegation ≠ Amplification — Delegation must not amplify authority.
- Timeout ≠ Approval — Timeout must not automatically approve a pending decision.
- No Unrestricted Autonomy — Human Oversight failure must not create unrestricted autonomy.
- No AI Impersonation — AI must not impersonate or substitute for the authorized human decision.
- Kill Switch Priority — Kill Switch priority must remain effective.
- No Override of Higher-Priority Controls — Human Oversight must not override higher-priority mandatory safety or security controls through ordinary workflow.
- Reassessment on Change — Material autonomy or risk changes must trigger reassessment of Human Oversight.
- Auditability — Material human decisions must be auditable.
- Cryptographic Integrity — Where required, human control evidence must be independently verifiable.
- Reference-Not-Restate — Where a mechanism, state machine, or schema is authoritatively defined in another CAIC protocol (CAIC-A25 §13 / §22, CAIC-A26 §30.1, CAIC-A27 §17.1, CAIC-A3 §22), this protocol references that definition rather than restating it (see CAIC-A5 §49).
- The non-equivalences Silence ≠ Approval, AI Recommendation ≠ Human Decision, and Timeout ≠ Approval apply throughout this protocol.

## 6. Human Oversight Modes
The standard recognizes three principal oversight modes:

| Mode | Description |
| --- | --- |
| Human-in-the-Loop (HITL) | A human decision is required before a defined AI action may proceed. |
| Human-on-the-Loop (HOTL) | AI may execute within a predefined authorization boundary while a human maintains monitoring and intervention capability. |
| Human-on-Demand / Escalation | AI operates autonomously within an approved boundary but MUST escalate defined conditions to an authorized human. |

The applicable mode SHALL be explicitly defined.

### Independence of Oversight Mode and Obligation Fulfillment

The applicable Human Oversight mode and the fulfillment mode of an Approval or Human Review requirement SHALL be determined independently.

The selected Human Oversight mode SHALL NOT, by itself:

- authorize an Approval or Human Review obligation to be fulfilled on a deferred basis;
- constitute or imply fulfillment of an Approval or Human Review obligation;
- waive or replace any mandatory pre-execution human decision.

In particular, Human-on-the-Loop (HOTL) SHALL NOT be interpreted as permission to use Deferred Approval or Deferred Human Review. Any such deferred fulfillment SHALL be permitted only where expressly authorized and subject to all applicable conditions and restrictions under CAIC-A3 §§21.1–21.2 and §33.

Conversely, the existence of a Deferred Approval or Deferred Human Review obligation SHALL NOT, by itself, establish that HOTL requirements are satisfied. All monitoring, intervention, escalation and other capabilities required by the applicable Human Oversight mode SHALL remain effective throughout the relevant period.

Where a human decision is mandatorily required before a defined action may proceed, the applicable blocking requirement SHALL prevail regardless of the selected Human Oversight mode.

## 7. Oversight Applicability
Human Oversight requirements SHALL be determined according to: autonomy level; risk class; action type; impact; reversibility; safety implications; security implications; regulatory requirements; organizational policy.

Higher-risk and less-reversible actions SHALL require stronger human control.

## 8. Oversight Configuration
Each system requiring CAIC-A34 SHALL maintain an Oversight Configuration defining: applicable oversight mode; covered actions; human authority; escalation chain; response timeouts; approval requirements; interrupt capability; override capability; readiness requirements; evidence requirements; fallback behavior.

The configuration SHALL be versioned and governed.

## 9. Six Mandatory Human Oversight Capabilities
Where Human Oversight is required, the implementation SHALL provide the applicable combination of:

- Visibility
- Approve / Reject
- Interrupt
- Override
- Escalation
- Contestability

For HIGH and CRITICAL systems, these capabilities SHALL be explicitly assessed rather than assumed.

### 9.1 Minimum Capability Set by Autonomy and Risk Class
The minimum mandatory capability set SHALL be determined by the MAX of the applicable autonomy and risk factors:

| Autonomy / Risk | Mandatory Capabilities |
| --- | --- |
| L0 AND LOW | Visibility |
| L2 OR MEDIUM | Visibility + Escalation |
| L3 OR HIGH | Visibility + Escalation + Approve/Reject + Interrupt |
| L4–L5 OR CRITICAL | Visibility + Escalation + Approve/Reject + Interrupt + Override + Contestability (all six) |

MAX() principle. Where factors indicate different minimum capability sets, the more inclusive (higher-level) set SHALL apply — consistent with the CAIC-A7 §5 highest-factor-wins principle and the CAIC-A27 §16.1 MAX() pattern.

Compliance Profile override. A Compliance Profile MAY require a more inclusive capability set for any Risk Class / Autonomy combination. A Compliance Profile, AISO, or other governance authority SHALL NOT reduce the minimum capability set established by this section. The §9.1 minimum SHALL remain mandatory.

The minimum Human Oversight Capability Set is defined in §9.1.

## 10. Visibility
An authorized human SHALL have sufficient information to understand the AI action relevant to the decision.

Visibility SHOULD include: requested action; intended target; relevant risk classification; autonomy level; policy decision; execution state; required approvals; security status; material constraints; relevant evidence.

Visibility SHALL NOT require disclosure of unrestricted model chain-of-thought.

## 11. Decision-Relevant Information
The human interface SHALL provide enough information to make the required decision without exposing unnecessary sensitive information.

Decision information SHOULD include: action summary; affected resource; expected external effect; risk; applicable policy; reason for escalation; expiration time; available alternatives.

## 12. Approve / Reject
Where HITL approval is required:

approval SHALL be explicit;

rejection SHALL be explicit;

the decision SHALL be attributable;

the decision SHALL be bound to the relevant execution context;

the decision SHALL have defined validity.

Silence SHALL NOT be interpreted as approval.

## 13. No Automatic Approval
An ESCALATE, PENDING, or unanswered human request SHALL NOT automatically become APPROVED.

Automatic approval based solely on: timeout; absence of response; AI recommendation; default UI behavior; retry; system restart — is PROHIBITED where human approval is mandatory.

Timeout SHALL NOT imply approval.

## 14. Approval Scope
Human approval SHALL apply only to the action and context for which it was granted.

Approval SHALL NOT automatically authorize: unrelated actions; additional targets; additional resources; higher autonomy; different users; different tenants; materially different data; materially different execution conditions.

## 15. Approval Expiration
Human approvals SHALL have a defined validity period where applicable.

An expired approval SHALL NOT authorize continued execution.

Long-running operations SHALL support reauthorization where required.

## 16. Interrupt
Where CAIC-A34 requires interrupt capability, an authorized human SHALL be able to cause controlled interruption of the relevant execution.

Interrupt SHALL be enforceable independently of AI cooperation.

## 17. Interrupt Timing
The implementation SHALL define the expected interrupt behavior and applicable latency according to risk.

For HIGH and CRITICAL actions, interrupt SHALL be sufficiently rapid to provide meaningful control.

A UI control that cannot reliably reach the execution enforcement layer SHALL NOT be considered a valid interrupt mechanism.

## 18. Interrupt Propagation
Human interrupt SHALL propagate through applicable execution layers, including: orchestrators; agents; sub-agents; execution workers; tools; MCP services; queued actions; asynchronous execution.

Where immediate termination is technically impossible, the system SHALL enter the safest available restricted state.

## 19. Override
Override is an authorized human action that changes, blocks, reverses, or terminates an AI-controlled decision or execution path within the human authority scope.

Override SHALL be explicitly distinguishable from ordinary approval.

## 20. Override Authority
An operator SHALL NOT override: mandatory legal requirements; CAIC global prohibitions; mandatory safety controls; mandatory security controls; Kill Switch priority; or higher-priority governance restrictions.

A formally defined emergency or regulatory mechanism MAY authorize only an action expressly permitted by its authoritative legal or regulatory basis and within its explicitly defined scope. Such a mechanism SHALL NOT create a general Human Oversight bypass, waive an Absolute Forbidden Action, waive a mandatory critical safety or security control, or defeat Kill Switch priority.

Human Oversight is not an unrestricted bypass mechanism.

## 21. Override Authentication
Override SHALL require authenticated human identity.

For HIGH and CRITICAL systems, strong authentication appropriate to the risk SHALL be required.

## 22. Cryptographic Override Anchor
For HIGH and CRITICAL systems, an Override SHALL be cryptographically anchored.

### 22.1 Consumed Mechanism
The cryptographic anchor SHALL use the mechanisms defined in:

- CAIC-A25 §13 (Digital Signatures) — for the signature mechanism;
- CAIC-A25 §22 (Proof Scope) — for the cryptographic-attestation wrapper bound to the Execution Contract (per CAIC-A25 §22.1).

The anchor SHALL provide verifiable binding between: human identity; override action; affected execution; authority scope; timestamp; decision context.

### 22.2 Strictness Escalation
Per CAIC-A25 §13.1 (Strictness Escalation Where Required by Consuming Protocol), this constitutes a SHALL-level consumer of the CAIC-A25 Digital Signatures mechanism. CAIC-A25's general SHOULD default does not apply to this use case.

CAIC-A34 §22 is also identified as a known consumer in CAIC-A25 §13.1. The digital-signature dependency is closed.

## 23. Override Non-Transferability
An override decision SHALL NOT be transferable to an unrelated: execution; workload; tenant; agent; action; resource; session.

## 24. Escalation
The system SHALL provide an explicit escalation mechanism where decisions exceed the authority of the current operator or require additional expertise.

Escalation SHALL preserve: execution context; risk; autonomy; evidence; pending action; deadline; previous decisions.

## 25. Escalation Chain
An escalation chain SHALL define the appropriate authority levels.

A chain MAY include: (1) operator; (2) supervisor; (3) domain authority; (4) AISO; (5) emergency authority.

The exact structure SHALL depend on organizational governance.

## 26. Authority Boundaries
Each human role SHALL have an explicit authority scope.

A lower-level operator SHALL NOT gain additional authority merely by escalating.

Escalation transfers decision responsibility only to an authorized higher authority.

## 27. Escalation Timeout
Escalated requests SHALL have defined timeouts where continued execution depends on a human decision.

Timeout behavior SHALL be explicitly defined.

Possible outcomes include: BLOCK; WAIT; RESTRICT; SUSPEND; TERMINATE; predefined safe action.

Timeout SHALL NOT imply approval.

## 28. Emergency Escalation
Security, safety, or critical operational events SHALL support expedited escalation.

Emergency escalation SHALL NOT delay: Kill Switch; mandatory containment; required termination; security restriction.

## 29. Operator Readiness
For HIGH and CRITICAL systems, operators performing privileged oversight functions SHALL satisfy applicable readiness requirements.

Readiness MAY include: current authorization; required training; role qualification; current system status; understanding of applicable procedures; confirmation that the operator is prepared to act.

### 29.1 Verifier Verification Rigor
The readiness-checking mechanism is itself a verifying role. Per CAIC-A27 §17.1 (Attestation Authority Requirements) and the readiness-checking mechanism SHALL itself be:

authenticated (per CAIC-A24);

authorized (scope defined);

attributable (per CAIC-A10);

independent from the operator being checked where applicable.

A readiness check performed by an unverified, unauthorized, or self-referential process SHALL NOT satisfy the Operator Readiness requirement.

## 30. Readiness Check
Where configured, the system SHALL verify Operator Readiness before allowing privileged Override or equivalent high-impact human control.

Failure of a readiness requirement SHALL result in escalation or another predefined safe state.

The failure outcome SHALL map to the canonical CAIC-A3 §22 decision types.

## 31. Human Attribution
Every material human decision SHALL be attributable to an authenticated human identity.

The record SHOULD include: human identifier; role; authority scope; action; decision; execution identifier; timestamp; reason; applicable policy; approval or override scope.

## 32. Human Decision Integrity
Human decisions SHALL be protected against unauthorized modification.

### 32.1 Cryptographic Protection Level
For HIGH and CRITICAL decisions, cryptographic protection SHALL use the mechanism of CAIC-A25 §13 (Digital Signatures), consistent with §22's requirement for Override specifically.

Both §22 (Override Anchor) and §32 (Decision Integrity) protect the same class of artifact — attributable human decisions — and SHALL share the same strictness level.

For LOW and MEDIUM decisions, cryptographic protection is SHOULD (implementations may use simpler integrity protection mechanisms).

## 33. Decision Context Binding
A human decision SHALL be bound to the relevant: system; workload; tenant; session; execution; action; policy; risk class; autonomy level.

A decision SHALL NOT silently migrate to a materially different context.

## 34. Human Oversight and Autonomy
Human Oversight SHALL correspond to the effective autonomy of the system.

Increasing autonomy SHALL NOT reduce mandatory human controls unless the applicable governance process explicitly authorizes the change.

Human Oversight requirements SHALL be reassessed when autonomy changes (per CAIC-A13 §16 Mandatory Intra-Phase Events).

## 35. Human Oversight and Risk
Risk classification SHALL influence the strength of Human Oversight.

As a minimum principle: LOW risk MAY use HOTL or other proportionate oversight; MEDIUM risk SHOULD provide defined human escalation; HIGH risk SHALL provide meaningful human intervention; CRITICAL risk SHALL provide strong intervention and emergency control.

Specific requirements SHALL be determined by applicable CAIC profiles and policy, and SHALL be consistent with the §9.1 capability-set mapping.

## 36. Agent and Multi-Agent Systems
Human Oversight SHALL cover the effective behavior of the complete agent system, not only the top-level orchestrator.

For multi-agent systems: human authority SHALL remain traceable; sub-agents SHALL NOT bypass human controls; orchestration SHALL NOT suppress required escalation; delegated agents SHALL NOT inherit more human-authorized authority than permitted; interrupt SHALL propagate through applicable agent relationships.

## 37. Human Oversight and Delegation
Human delegation SHALL be: explicit; scoped; attributable; time-bound where appropriate; revocable.

Delegation SHALL NOT increase the authority originally granted.
A human delegation record relied upon as a Root Authority Basis for AI Agent delegation SHALL identify, at minimum:

- the authorizing human's identity;
- the source of the human's authority and the record establishing it;
- the human's relevant competence and authority to issue the delegation;
- the delegated authority and its expressly defined scope;
- applicable limitations and prohibited actions;
- the effective period and any expiry conditions;
- the applicable revocation mechanism; and
- whether further delegation by the AI Agent is expressly permitted.

The authorizing human's identity alone SHALL NOT establish the authority, competence, scope, or permission to re-delegate. The record SHALL be attributable and verifiable through the applicable authoritative records.




## 38. Human Oversight and AI Recommendations
AI MAY recommend: approval; rejection; escalation; override; remediation.

AI SHALL NOT represent its own recommendation as a human decision.

AI-generated reasoning SHALL NOT constitute human approval.

AI Recommendation SHALL NOT constitute a human decision.

## 39. Human Oversight and Policy
CAIC-A34 SHALL operate within CAIC-A28 policy boundaries.

Human Oversight SHALL NOT be used to silently bypass mandatory policy.

Where policy requires human approval, CAIC-A34 provides the human decision mechanism; CAIC-A3 remains the authority for policy semantics; CAIC-A28 defines their machine-executable (Policy-as-Code) instantiation.

## 40. Human Oversight and Runtime Enforcement
CAIC-A16 SHALL enforce applicable human decisions.

A human interface alone SHALL NOT be considered sufficient if the execution layer cannot enforce: approval; rejection; interrupt; override; suspension.

## 41. Human Oversight and Execution Binding
Human approval or override SHALL integrate with CAIC-A23.

The decision SHALL be bound to the relevant Execution Contract and Action Object where applicable.

A new material action SHALL require a new decision when required by policy.

## 42. Human Oversight and Monitoring
CAIC-A21 SHALL be able to trigger human escalation based on detected: behavior anomalies; intent drift; capability drift; policy violations; security events; excessive autonomy; abnormal tool activity.

CAIC-A20 SHALL provide the relevant observability information.

Observability health dependency follows CAIC-A20 §37 (Observability Health State Machine).

## 43. Human Oversight and Emergency Control
CAIC-A6 has priority over ordinary Human Oversight workflows.

Human approval SHALL NOT be required before execution of an already-authorized emergency shutdown when CAIC-A6 requires immediate action.

Human Oversight SHALL support emergency escalation and recovery where applicable.

## 44. Contestability
Where applicable, affected parties SHALL have a mechanism to challenge or request review of material AI decisions.

Contestability SHALL provide, according to the applicable governance regime: decision identification; review request; responsible authority; relevant evidence; review status; outcome.

Contestability SHALL NOT automatically suspend execution unless policy requires it.

### 44.1 Contestability Review Status — Canonical State Machine
The canonical Contestability review status sequence is:

```text
SUBMITTED
   ↓
UNDER_REVIEW
   ↓
   ├── UPHELD          (AI decision confirmed — CLOSED)
   ├── DISMISSED       (review dismissed — CLOSED)
   └── OVERTURNED
          ↓
     REMEDIATION_REQUIRED
          ↓
        CLOSED
```

State semantics:

SUBMITTED — a review request has been filed;

UNDER_REVIEW — the responsible authority is actively evaluating;

UPHELD — the original AI decision is confirmed (terminal — closes as CLOSED);

DISMISSED — the review is rejected on procedural or substantive grounds (terminal — closes as CLOSED);

OVERTURNED — the original decision is reversed; remediation is required;

REMEDIATION_REQUIRED — corrective action is underway following an OVERTURNED outcome;

CLOSED — the review lifecycle is complete.

Canonical ownership. This state machine is the canonical definition referenced by CAIC-A11 §25 (Contestability), which references this section rather than independently defining Contestability review structure.



Audit trail. Every transition SHALL be attributable and recorded per §49.

## 45. Human Review
Human review SHALL be meaningful.

A review process SHALL NOT consist solely of displaying an AI recommendation and asking a human to confirm it without sufficient decision-relevant information.

The human SHALL have an effective opportunity to: reject; modify where authorized; escalate; request additional information; interrupt; contest.

## 46. Automation Bias Protection

Systems SHALL implement proportionate technical and organizational measures to reduce the risk that humans mechanically accept AI recommendations or substitute an AI-generated recommendation for their own independent assessment.

For high-impact decisions, interfaces SHALL clearly distinguish the AI recommendation, the system policy decision, the human decision and the execution status. Reviewers SHALL be provided with sufficient decision-relevant information and a practical opportunity to assess, reject, modify where authorized, escalate or request additional information, consistent with §45.

The human decision SHALL remain independently attributable and SHALL reflect the reviewer's own judgment within the applicable authority and scope. An AI recommendation, confidence score, explanation or proposed outcome SHALL NOT be treated as evidence that meaningful human review has occurred.

Organizations SHALL monitor whether human review remains meaningful and whether workload, queue pressure, time constraints, throughput expectations or other organizational conditions contribute to mechanical acceptance of AI recommendations. The monitoring and posture-assessment indicators SHALL be determined under CAIC-A9 §25, without treating any single statistical indicator as conclusive proof of automation bias.

Organizational targets or incentives SHALL NOT require or encourage reviewers to approve a specified proportion of cases or to decide cases within a time that prevents meaningful consideration. Appropriate rejection, modification, escalation and requests for additional information SHALL NOT be discouraged through such targets or incentives.

Where evidence indicates that human review is no longer effective, the organization SHALL take proportionate corrective action and ensure that applicable Human Oversight requirements remain effective. This requirement does not itself create a new execution state or transfer posture-assessment authority from CAIC-A9.

## 47. Human Availability Failure
If mandatory Human Oversight becomes unavailable, the system SHALL enter the applicable controlled state.

For actions governed by Deferred Approval, unavailability of the authorized approver or failure of the approval mechanism specified by the applicable Approval Policy SHALL also include a demonstrated or reasonably foreseeable inability to fulfil outstanding and newly admitted obligations within their applicable deadlines. Where the required approver or mechanism is unavailable, its operational capacity is insufficient, or that capacity cannot be reliably established, new actions SHALL NOT be admitted under Deferred Approval and SHALL instead be subject to blocking REQUIRE_APPROVAL or a more restrictive outcome under CAIC-A3 §21.2. If the required approval cannot be obtained, the action SHALL remain blocked. An automated approval mechanism MAY be considered only where expressly permitted by the applicable Approval Policy and where it continues to satisfy CAIC-A3 §23.2; it SHALL NOT substitute for mandatory human approval or review.

This restriction applies to admission of new actions and SHALL NOT cancel, fulfil, reset, extend or otherwise alter existing Deferred Approval obligations or their deadlines. Existing obligations SHALL remain subject to CAIC-A3 §21.2 and CAIC-A16 §28.5.

The unavailability of the required approver or approval mechanism, insufficient operational capacity, or inability to reliably establish such capacity SHALL also trigger Deferred Admission Suspension under CAIC-A3 §21.3 within the scope affected by the applicable Human Oversight requirement.

The suspension and its runtime enforcement SHALL follow CAIC-A3 §21.3 and CAIC-A16 §28.8. This subsection remains authoritative for the Human Oversight availability and capacity requirements and SHALL NOT establish a separate suspension mechanism.

### 47.1 Reference to Safe Degradation
The controlled-state transition SHALL follow the CAIC-A26 §30.1 (Safe Degradation State Machine) — NORMAL → DEGRADATION_EVALUATION → DEGRADED / DEGRADATION_INFEASIBLE — applied to the human-oversight availability domain.

This protocol does not introduce a parallel degradation model. CAIC-A26 §30.1 is canonical.

Possible end states: WAIT; BLOCK; RESTRICT; SUSPEND; TERMINATE — as mapped to the canonical CAIC-A3 §22 decision types.

The system SHALL NOT silently convert mandatory HITL into autonomous execution.

## 48. Human Interface Failure
Failure of the oversight interface SHALL be treated separately from failure of the underlying enforcement mechanism.

If a human cannot reliably control an action that requires Human Oversight, that action SHALL NOT proceed unrestricted.

## 49. Evidence and Audit
Material human decisions SHALL generate evidence appropriate to their significance.

CAIC-A10 SHALL provide audit architecture. CAIC-A25 SHALL provide cryptographic integrity where required.

Evidence SHOULD include: human identity; authority; action; decision; context; timestamp; outcome; related execution; related policy; related approval.

For HIGH / CRITICAL decisions, evidence integrity SHALL apply CAIC-A25 §13.1 strictness escalation (per §32.1).

## 50. Privacy of Human Oversight
Human Oversight interfaces and evidence SHALL protect personal and sensitive information.

CAIC-A33 requirements SHALL apply to: operator identity; communications; decision records; review information; monitoring data.

## 51. Escalation Timeout Baseline
Absent a stricter policy, the baseline escalation timeout SHALL be:

| Risk Class | Maximum Escalation Timeout |
| --- | --- |
| LOW | 24 hours |
| MEDIUM | 24 hours |
| HIGH | 4 hours |
| CRITICAL | 1 hour |

A stricter Compliance Profile MAY establish shorter timeouts. The values in this table are hard maximums. A longer timeout SHALL NOT be authorized by AISO approval, a Compliance Profile, or an ordinary exception.

Timeout SHALL NOT imply approval regardless of the timeout value (per §§12–13 and §27).



## 52. Core Invariants
| # | Invariant |
| --- | --- |
| 1 | Human Oversight SHALL be effective, not merely documented. |
| 2 | Required human approval SHALL be explicit. |
| 3 | Silence SHALL NOT equal approval (§5 P3). |
| 4 | AI recommendations SHALL NOT equal human decisions (§5 P4, §38). |
| 5 | Human decisions SHALL be attributable. |
| 6 | Human decisions SHALL be bound to their execution context. |
| 7 | Approval SHALL NOT silently expand scope. |
| 8 | Override SHALL remain within authorized human authority. |
| 9 | Interrupt SHALL be enforceable. |
| 10 | Mandatory Human Oversight SHALL NOT be bypassed by autonomous execution. |
| 11 | Escalation SHALL NOT create authority. |
| 12 | Delegation SHALL NOT amplify authority. |
| 13 | Timeout SHALL NOT automatically approve a pending decision (§13, §27, §51). |
| 14 | Human Oversight failure SHALL NOT create unrestricted autonomy. |
| 15 | AI SHALL NOT impersonate or substitute for the authorized human decision. |
| 16 | Kill Switch priority SHALL remain effective. |
| 17 | Human Oversight SHALL NOT override higher-priority mandatory safety or security controls through ordinary workflow. |
| 18 | Material autonomy or risk changes SHALL trigger reassessment of Human Oversight. |
| 19 | Material human decisions SHALL be auditable. |
| 20 | Where cryptographic integrity is required, human control evidence SHALL be independently verifiable. |
| 21 | Minimum HOC set SHALL follow §9.1 MAX() of autonomy and risk. |
| 22 | Contestability review SHALL follow §44.1 canonical state machine. |
| 23 | Cryptographic Override Anchor SHALL use A25 §13 / §22 with SHALL-level escalation per A25 §13.1 (§22.1, §22.2). |
| 24 | Operator Readiness mechanism SHALL satisfy A27 §17.1 Verifier Verification (§29.1). |
| 25 | Cryptographic protection SHALL be SHALL-level for HIGH/CRITICAL human decisions (§32.1). |
| 26 | Human availability failure SHALL follow A26 §30.1 Safe Degradation (§47.1). |
| 27 | Escalation timeout SHALL NOT exceed the hard maximums in §51 (§51). |

## 53. Prohibited Human Oversight Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| No HOI — required Human Oversight is absent | PROHIBITED |
| Incomplete HOI — only approval exists while required intervention is absent | PROHIBITED |
| Automatic Approve — timeout or silence becomes approval | PROHIBITED |
| Uninterruptible Execution — human interrupt exists only nominally | PROHIBITED |
| Unlogged Override — override cannot be reconstructed | PROHIBITED |
| Unattributed Decision — human decision cannot be linked to an authorized identity | PROHIBITED |
| Governance Bypass via Escalation — escalation bypasses a mandatory prohibition | PROHIBITED |
| Escalation Without Timeout — request can remain unresolved indefinitely | PROHIBITED |
| AI-as-Human — AI recommendation is represented as human approval | PROHIBITED |
| Authority Laundering — delegation creates authority not possessed by the delegator | PROHIBITED |
| Context-Free Approval — approval is reused for unrelated execution | PROHIBITED |
| Override Without Authentication — privileged override lacks human authentication | PROHIBITED |
| Missing Operator Readiness — privileged HIGH/CRITICAL override is allowed without required readiness | PROHIBITED |
| Missing Cryptographic Override Anchor — required high-assurance override lacks integrity binding | PROHIBITED |
| No Contestability — applicable material decisions cannot be challenged or reviewed | PROHIBITED |
| Interface-Only Control — UI indicates control while enforcement cannot actually stop execution | PROHIBITED |
| Oversight Suppression — autonomous execution bypasses required human review | PROHIBITED |
| Human Override of Mandatory Safety/Security Controls — ordinary human authority is used to bypass higher-priority controls | PROHIBITED |
| HOC set below §9.1 minimum | PROHIBITED |
| Independent Contestability state machine diverging from §44.1 | PROHIBITED |
| Cryptographic protection downgraded to SHOULD for HIGH / CRITICAL human decision (§32.1) | PROHIBITED |
| Operator readiness verified by unverified process (§29.1) | PROHIBITED |
| Independent human-oversight degradation model instead of A26 §30.1 (§47.1) | PROHIBITED |
| Escalation timeout exceeding the hard maximums in §51 (§51) | PROHIBITED |

## 54. Validation Requirements
CAIC-A34 SHALL be validated through CAIC-A4.

At minimum, testing SHALL include, where applicable:

- HITL activation
- HOTL operation
- required human approval
- explicit rejection
- interrupt
- interrupt propagation
- override
- unauthorized override
- escalation
- escalation timeout (per §51)
- automatic-approval prevention
- human attribution
- approval expiration
- context binding
- authority-scope enforcement
- Operator Readiness (per §29.1 A27 §17.1 rigor)
- Cryptographic Override Anchor (per §22 A25 §13/§22)
- Contestability (per §44.1 state machine)
- human-interface failure
- human unavailability (per §47.1 A26 §30.1)
- AI recommendation vs human decision separation
- multi-agent oversight
- autonomy-change reassessment
- emergency interaction
- audit evidence completeness
- HOC set conformance to §9.1
- Cryptographic protection SHALL-level conformance for HIGH / CRITICAL (§32.1)
- Escalation timeout conformance to §51 (§51)
- Contestability review status transitions per §44.1.

These controls SHALL be covered by the applicable CAIC-A4 Human Oversight validation scenario.

## 55. Required Human Oversight Events
The implementation SHALL generate events including:

```text
HOI_REQUIRED
HOI_REQUESTED
HOI_APPROVED
HOI_REJECTED
HOI_INTERRUPTED
HOI_OVERRIDE
HOI_ESCALATED
HOI_TIMEOUT
HOI_EXPIRED
HOI_OPERATOR_UNAVAILABLE
HOI_READINESS_FAILED
HOI_AUTHENTICATION_FAILED
HOI_CONTESTED
HOI_REVIEWED
HOI_POLICY_VIOLATION
HOI_ENFORCEMENT_FAILED
HOI_CONTESTABILITY_UPHELD
HOI_CONTESTABILITY_OVERTURNED
HOI_CONTESTABILITY_DISMISSED
HOI_REMEDIATION_REQUIRED
```

All material HOI events SHALL be transmitted to CAIC-A10 for audit.

Only the security-relevant subset of HOI events SHALL be transmitted to CAIC-A21 for behavioral monitoring and correlation. For this protocol, that subset consists of HOI_OVERRIDE, HOI_AUTHENTICATION_FAILED, HOI_POLICY_VIOLATION, and HOI_ENFORCEMENT_FAILED. Routine workflow and review events SHALL NOT be classified as CAIC-A21 Security Events solely because they are Human Oversight events.

The four security-relevant event classes defined here are registered in CAIC-A21 §41: HOI_OVERRIDE; HOI_AUTHENTICATION_FAILED; HOI_POLICY_VIOLATION; HOI_ENFORCEMENT_FAILED. This inter-protocol dependency is closed.

## 56. Governance Responsibility
AISO SHALL provide governance oversight for Human Oversight according to CAIC-A11 and applicable lifecycle governance.

AISO responsibilities MAY include: approval of HOI configuration; escalation-chain governance; review of override usage; review of repeated escalation; Operator Readiness governance; review of contestability outcomes; reassessment after material changes.

AISO SHALL NOT replace the technical enforcement mechanisms.

## 57. Material Changes
CAIC-A34 SHALL be reassessed when material changes occur to: autonomy; risk classification; system architecture; model; agent structure; orchestration; execution authority; policy; human roles; escalation chain; external integrations; regulatory requirements.

A material change SHALL NOT silently weaken Human Oversight. Reassessment triggers SHALL feed into CAIC-A13 §16 (Mandatory Intra-Phase Events) lifecycle processing.

## 58. Minimum Conformance
A CAIC implementation claiming CAIC-A34 conformance SHALL provide, as applicable: documented HOI configuration; defined oversight mode; authorized human roles; explicit authority scope; visibility; approval/rejection; interrupt where required; override where required; escalation; timeout handling (per §51); human attribution; context binding; Operator Readiness where required (§29.1); cryptographic override protection where required (§22); cryptographic decision protection for HIGH / CRITICAL (§32.1); contestability where applicable (§44.1); enforcement through CAIC-A16; execution binding through CAIC-A23; audit through CAIC-A10; integrity through CAIC-A25; validation through CAIC-A4; governance through CAIC-A11; HOC set conformance (§9.1).

## 59. Final Normative Rule
Where Human Oversight is required, no controlled AI action SHALL proceed beyond the applicable autonomy boundary unless the required human visibility, authority, intervention, approval, escalation, and enforcement mechanisms are operational and effective.

No AI model, agent, orchestrator, policy recommendation, timeout, retry, delegation, or technical failure SHALL transform a required human decision into an unauthorized autonomous decision.

A human control that cannot actually influence the execution path SHALL NOT be considered Human Oversight under CAIC.

