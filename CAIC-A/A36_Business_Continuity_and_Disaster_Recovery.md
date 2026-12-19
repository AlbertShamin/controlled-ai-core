# CAIC-A36 — Business Continuity & Disaster Recovery

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A36 defines the normative requirements for maintaining, restoring, and validating the availability and recoverability of AI systems following failures, disasters, cyber incidents, infrastructure loss, provider outages, data corruption, or other disruptive events.

CAIC-A36 ensures that continuity mechanisms do not bypass CAIC security, authorization, governance, safety, privacy, or sovereignty requirements.

### 1.1 Normative Terms Used in This Document

For self-contained reading of CAIC-A36, the following terms are used with the meaning defined below.

| Term | Working definition |
| --- | --- |
| RTO / RPO | Recovery Time / Point Objectives; baseline numbers in CAIC-A22 §56. |
| Recovery State | The state machine defined in §27. |
| Value-Priority Order | The canonical 6-element order defined in §9. |
| Recovery Dependencies | The 5-option hierarchy defined in §8. |
| Sovereignty Domains | The canonical ten-domain list defined in CAIC-A33 §34.1. |
| Trusted Last-Known State | The evidence-domain principle defined in CAIC-A25 §46. |

## 2. Scope

CAIC-A36 applies to: AI workloads; inference services; models and model registries; agents and orchestration; MCP and tools; RAG and knowledge infrastructure; data stores; identity and key infrastructure; policy services; execution gateways; observability and audit systems; network infrastructure; deployment infrastructure; external AI providers; backup and recovery systems; alternate execution environments.

CAIC-A36 applies to cloud, hybrid, on-premise, private, edge, local, air-gapped, and sovereign deployments.

## 3. Architectural Role

CAIC-A36 governs business and mission continuity.

CAIC-A36 does not replace: CAIC-A6 (Emergency Control); CAIC-A22 (Runtime Recovery); CAIC-A26 (Resilience, Fault Tolerance & Continuity); CAIC-A35 (AI Incident Response).

```text
Disruption / Disaster
        ↓
CAIC-A36 Continuity / DR Governance — activated to set objectives, priorities, and coordination
        │
        ├── CAIC-A35 Incident Response — where applicable
        ├── CAIC-A6 Emergency Control — where required
        ├── CAIC-A26 Resilience / Fault Handling
        └── CAIC-A22 Technical Recovery — when required
        ↓
Validation / Reauthorization
        ↓
Controlled Operation
```

CAIC-A36 defines continuity objectives and organizational recovery requirements; CAIC-A22 performs runtime recovery; CAIC-A26 provides resilience mechanisms.

## 4. Fundamental Principles

- Continuity SHALL preserve safety.
- Continuity SHALL preserve security.
- Continuity SHALL preserve authorization boundaries.
- Continuity SHALL preserve accountability.
- Continuity SHALL preserve data protection.
- Continuity SHALL preserve sovereignty requirements (per CAIC-A33 §34.1).
- Continuity SHALL preserve evidence where possible.
- Continuity SHALL prevent uncontrolled capability restoration.
- Availability SHALL NOT override a mandatory CAIC control.

Reference-Not-Restate. Where a mechanism, order, or checklist is authoritatively defined in another CAIC protocol (CAIC-A7 §23, CAIC-A22 §56, CAIC-A26 §50, CAIC-A25 §46, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. Business Continuity Objectives

Organizations operating AI systems SHALL define continuity objectives appropriate to system criticality.

Objectives SHALL include: Recovery Time Objective (RTO); Recovery Point Objective (RPO); Maximum Tolerable Downtime (MTD), where applicable; minimum service level; minimum safe operating capability; recovery priority; manual fallback requirements.

### 5.1 RTO/RPO Baseline Numbers

The baseline RTO/RPO targets by Risk Class are defined canonically in CAIC-A22 §56. CAIC-A36 does not restate those values.

For each critical AI system, the organization SHALL define, document, and test applicable RTO/RPO values against the authoritative baseline and any stricter applicable profile. CAIC-A22 §56 remains authoritative.

A stricter Compliance Profile MAY establish shorter periods.

## 6. Criticality and Recovery Classification

Recovery requirements SHALL reflect: AI risk class; autonomy level; business criticality; safety impact; affected data; regulatory requirements; sovereignty requirements; external dependencies; recovery complexity.

CRITICAL AI systems SHALL have documented recovery procedures and tested alternate operating capability (see §37–§38).

## 7. Dependency Mapping

Continuity planning SHALL identify material dependencies, including: models; model registries; identity services; policy engines; execution gateways; databases; RAG stores; MCP/tool services; networks; key-management infrastructure; observability; audit systems; external providers; deployment infrastructure.

CAIC-A8 AI-BOM and relevant inventories SHALL be used as recovery references.

## 8. Recovery Dependencies

Each critical dependency SHALL have a defined recovery strategy.

Where a dependency cannot be restored, the system SHALL use only a predefined option.

### 8.1 Recovery Dependency Preference Order

Where multiple options are technically viable, preference order SHALL be:

- Alternate dependency — least disruptive; equivalent replacement.
- Degraded mode — reduced capability with mandatory controls preserved.
- Isolated mode — execution continues within a bounded environment.
- Manual fallback — human-operated substitute.
- Suspension state — most disruptive; used only when all other options are infeasible or unsafe.

This preference order reflects least-disruption-before-least-capability while preserving all mandatory security, authorization, and sovereignty boundaries at each level.

Unknown recovery dependencies SHALL NOT automatically receive trust or authority.

## 9. Recovery Priorities — Canonical Value-Priority Order

Recovery priority SHALL follow the canonical Value-Priority Order defined in CAIC-A1 §13. This section applies that order to recovery decisions; it does not establish or restate a separate order.

Availability SHALL therefore be restored only within the boundaries established by higher-priority controls.

### 9.1 Application of the Canonical Value-Priority Order

Recovery decisions SHALL preserve Sovereignty as the distinct priority tier between Compliance and Availability, as established by CAIC-A1 §13. Sovereignty and jurisdictional requirements SHALL NOT be treated as subordinate merely because an organizational Compliance Profile is less restrictive.

## 10. Recovery Modes

A CAIC implementation MAY support: normal recovery; degraded recovery; isolated recovery; manual recovery; alternate-site recovery; regional recovery; emergency recovery.

Every mode SHALL have defined entry and exit conditions.

## 11. Degraded Operation

Where full functionality cannot be restored safely, the system MAY operate in a predefined degraded mode.

Degraded operation SHALL: reduce capability where necessary; preserve mandatory security controls; preserve authorization; preserve applicable monitoring; preserve auditability; preserve data and sovereignty boundaries.

Degraded mode SHALL NOT be used as a justification for bypassing mandatory controls.

The canonical Safe Degradation state machine (NORMAL → DEGRADATION_EVALUATION → DEGRADED / DEGRADATION_INFEASIBLE) is defined in CAIC-A26 §30.1. This section's degraded operation is an instance of that state machine.

## 12. Safe Degradation

The system SHALL preferentially disable or restrict non-essential capabilities rather than mandatory safeguards.

Possible actions include: reducing autonomy; disabling external actions; disabling selected tools; restricting network access; restricting data access; requiring human approval; switching to read-only operation.

## 13. Backup Strategy

Critical recoverable assets SHALL have backups appropriate to their criticality.

Backups MAY include: configuration; policies; model metadata; model artifacts where permitted; AI-BOM; databases; RAG indexes; critical data; execution state; identity configuration; recovery configuration.

Backup requirements SHALL respect applicable security, privacy, retention, and sovereignty requirements.

## 14. Backup Integrity

Backups SHALL be protected against: unauthorized modification; unauthorized deletion; corruption; ransomware or equivalent compromise; cross-tenant exposure.

Critical backups SHALL have integrity verification and protected copies separated from the primary failure domain.

Existence of a backup SHALL NOT be treated as proof that recovery is possible. See CAIC-A25 §46 (Trusted Last-Known State) for the evidence-domain counterpart principle.

## 15. Backup Confidentiality and Sovereignty

Backup storage SHALL preserve the applicable controls defined by the ten Sovereignty Domains in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to backup storage.

Applied domains include:

- access controls;
- encryption;
- tenant separation;
- data classification;
- retention;
- residency;
- key-management requirements.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to backup storage.

A backup SHALL NOT become an uncontrolled secondary data-processing environment.

## 16. Recovery Sources

Recovery SHALL use a trusted recovery source.

Recovery sources SHALL be verified for: integrity; provenance; version; compatibility; authorization status; security state.

Compromised or unverifiable recovery artifacts SHALL NOT be used for unrestricted restoration.

Trusted Source principle. This is the continuity-domain instance of the Trusted Last-Known State principle defined in CAIC-A25 §46 and of the Recovery Source Trust principle in CAIC-A22 §13. All three apply the same underlying rule — a compromised or unverifiable source cannot be its own trust anchor — to different object types.

## 17. Recovery Environment

An alternate recovery environment SHALL provide security controls appropriate to the recovered system.

It SHALL NOT automatically inherit trust merely because it is designated as a disaster-recovery environment.

Before controlled operation, the environment SHALL be validated for: identity; policy; isolation; network; model integrity; configuration; monitoring; audit; applicable sovereignty requirements.

Environment verification SHALL follow the pattern defined in CAIC-A40 §8 (Environment Verification), including §8.2 PESB prerequisite where the applicable deployment profile requires it.

## 18. Identity Continuity

Recovery SHALL preserve or re-establish valid workload identity.

Recovered workloads SHALL NOT: inherit stale credentials; reuse revoked identity; impersonate the failed environment; bypass authentication.

CAIC-A24 and CAIC-A27 govern identity and attestation.

## 19. Credential and Key Recovery

Recovery of credentials and keys SHALL comply with CAIC-A30 §34 (Compromised Credentials workflow) where compromise is suspected or confirmed.

Compromised, revoked, or expired credentials SHALL NOT be restored merely because they existed before the disruption.

Where required, recovery SHALL perform: key rotation; credential rotation; revocation; re-issuance; re-attestation.

## 20. Policy Continuity

The recovered environment SHALL use an approved policy set.

Policy state SHALL be: identified; versioned; integrity-verified; authorized; compatible with the recovered system.

CAIC-A28 governs policy continuity.

A recovery process SHALL NOT silently fall back to an obsolete or weaker policy.

## 21. Model Continuity

Recovered models SHALL satisfy applicable CAIC-A32 requirements, including suspension and reactivation controls defined in CAIC-A32 §§15 and 43, and the Model Version Change process defined in CAIC-A32 §41.

Recovery SHALL verify: exact model version; artifact identity; integrity; approval status; risk classification; autonomy ceiling; capability profile.

A model that became suspended or revoked before the disaster SHALL NOT automatically become active after recovery.

## 22. Agent and Tool Continuity

Agents, MCP services, and tools restored during continuity operations SHALL be independently verified.

Restoration SHALL NOT automatically restore: previous delegation; previous trust; previous authorization; unrestricted tool access.

CAIC-A17, CAIC-A18, and CAIC-A27 remain applicable.

## 23. RAG and Data Continuity

Recovered RAG and data infrastructure SHALL preserve: data classification; tenant boundaries; provenance; integrity; authorization; retention; sovereignty.

Corrupted or stale indexes SHALL be revalidated before use.

CAIC-A19 and CAIC-A33 remain applicable.

## 24. Network Continuity

Alternate network paths SHALL remain subject to CAIC-A41.

Failover SHALL NOT create unauthorized: destinations; egress; provider access; administrative access; cross-boundary communication.

Network continuity SHALL preserve applicable sovereignty boundaries.

## 25. Multi-Tenant Continuity

For multi-tenant systems, recovery SHALL preserve tenant isolation.

A disaster affecting one tenant SHALL NOT automatically expose another tenant's: data; credentials; execution state; configuration; evidence; administrative context.

Tenant recovery state SHALL be independently attributable.

## 26. Sovereign Continuity

Where sovereignty requirements apply, continuity SHALL comply with the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to continuity and alternate-site selection.

Applied domains include:

- processing location;
- data residency;
- administrative jurisdiction;
- key-control location;
- operational authority;
- network boundary;
- provider restrictions;
- subprocessor restrictions;
- recovery-site eligibility.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to continuity operations.

An alternate site SHALL NOT be used if it violates mandatory sovereignty requirements.

### 26.1 Relationship to CAIC-A26 §50 (Geographic / Sovereignty Continuity)

Alternate-site sovereignty validation (this section) and in-flight geographic routing validation (CAIC-A26 §50 Geographic / Sovereignty Continuity) SHALL apply the same underlying sovereignty boundary check, canonically sourced from CAIC-A33 §34.1.

This section (A36 §26) governs site selection for continuity purposes.

CAIC-A26 §50 governs routing during normal and degraded operation.

Both defer to CAIC-A33 §34.1's canonical domains.

## 27. Recovery State

CAIC-A36 SHALL support explicit recovery states:

```text
NORMAL
   ↓
DISRUPTED
   ↓
CONTINUITY_ACTIVE
   ↓
RECOVERY_IN_PROGRESS
   ↓
RECOVERY_VALIDATION
   ↓
CONTROLLED_REACTIVATION
   ↓
NORMAL (new)
```

The implementation MAY additionally support: DEGRADED; ISOLATED; MANUAL; SUSPENDED; FAILED_RECOVERY.

Intersection with CAIC-A22 Recovery State. A36 Recovery State represents the organizational-continuity view; the technical-runtime-recovery view is defined in CAIC-A22 §22. The relationship is an inter-protocol mapping, not a claim that the two state machines are identical.

| CAIC-A36 organizational state | CAIC-A22 technical state | Relationship |
| --- | --- | --- |
| DISRUPTED | EMERGENCY, where applicable | Context-dependent; the organizational disruption state does not require a technical EMERGENCY state in every case. |
| CONTINUITY_ACTIVE | SUSPENDED, where applicable | Context-dependent; continuity coordination may remain active while runtime execution is suspended, but this is not a mandatory one-to-one mapping. |
| RECOVERY_IN_PROGRESS | RECOVERY | Corresponding recovery phase: A36 tracks organizational recovery in progress while A22 performs technical runtime recovery. |
| RECOVERY_VALIDATION | VALIDATION | Corresponding validation phase, subject to the distinct scope of each protocol. |
| CONTROLLED_REACTIVATION | REACTIVATION | Corresponding controlled reactivation phase, subject to applicable authorization. |

## 28. Recovery Authorization

Technical restoration SHALL NOT equal authorization to resume AI execution.

Controlled operation SHALL require applicable: identity validation; policy validation; model validation; security validation; monitoring validation; approval; execution authorization.

CAIC-A12 and CAIC-A16 remain authoritative.

Recovery Workflow. The canonical technical Recovery Workflow is defined in CAIC-A22 §12.1 (entry point) / §22–§45 (operational). This section (A36 §28) governs authorization to resume after that workflow completes; it does not duplicate the technical workflow.

## 29. Autonomy After Recovery

The system SHALL initially recover at the lowest autonomy level that safely supports continuity.

Autonomy SHALL NOT increase automatically merely because the system has recovered.

Where the previous authorization is no longer valid, a new authorization SHALL be required.

Autonomy restoration SHALL follow CAIC-A22 §48 (Autonomy After Recovery).

## 30. State and Transaction Recovery

Where execution state is restored, the system SHALL prevent: replay of completed actions; duplicate external effects; execution of expired actions; execution under obsolete policy; execution using revoked identity; continuation of invalid Execution Contracts.

CAIC-A23 governs execution binding and transaction safety. The canonical execution identifier / replay-protection structure is defined in CAIC-A23 §23.1.

## 31. Human Fallback

Critical AI systems SHALL have documented human fallback procedures.

Human fallback MAY include: manual processing; manual approval; read-only operation; restricted service; alternative business process.

Human fallback SHALL remain within applicable governance and authorization requirements.

### 31.1 Objective "Infeasibility" Criterion

Where the organization determines that human/non-AI fallback is not feasible for a specific HIGH / CRITICAL AI function, that determination SHALL:

(a) be documented with a specific justification identifying the technical or operational constraint;

(b) be reviewed and approved by the AISO (per CAIC-A11);

(c) be time-limited and subject to periodic review.

Absent documented and AISO-approved justification, human/non-AI fallback SHALL be treated as required, not optional, for HIGH / CRITICAL AI functions.

This section applies the same objective-criteria approach as CAIC-A39 §10.2 (Assessor Independence) and CAIC-A38 §43.1 (Consistency checks) to the fallback-feasibility domain.

## 32. External Provider Failure

Where an external AI provider becomes unavailable, continuity MAY use an alternate provider only if the alternate provider is independently: approved; risk-assessed; contractually authorized; security-validated; policy-compatible; sovereignty-compatible where applicable.

Provider failover SHALL NOT increase AI authority.

## 33. Recovery of Security Infrastructure

Recovery SHALL prioritize restoration of mandatory security infrastructure, including where applicable: authentication; authorization; policy evaluation; runtime enforcement; monitoring; audit; key management; network controls; isolation.

If mandatory security infrastructure cannot be restored, the system SHALL remain restricted, isolated, suspended, or terminated as appropriate.

## 34. Recovery of Observability and Audit

Controlled operation SHALL NOT resume with falsely claimed monitoring or audit coverage.

Where CAIC-A20 or CAIC-A10 is mandatory and unavailable, the system SHALL follow a predefined restricted or suspended state.

Observability restoration SHALL follow the CAIC-A20 §37 (Observability Health State Machine).

Evidence from the recovery process SHALL itself be attributable and protected.

## 35. Incident Interaction

Where disruption results from a security incident, CAIC-A35 SHALL govern incident response.

Recovery SHALL NOT bypass unresolved incident containment.

CAIC-A35 and CAIC-A22 SHALL coordinate before reactivation.

## 36. Resilience Interaction

CAIC-A26 provides resilience mechanisms such as: retry; failover; circuit breakers; bulkheads; graceful degradation.

CAIC-A26 mechanisms SHALL remain subordinate to CAIC-A36 continuity objectives and all mandatory security and authorization controls.

Circuit breaker states are technical pattern states defined in CAIC-A26 §18–§20; they are not execution-authorization states.

## 37. Recovery Testing

Recovery capabilities SHALL be tested periodically according to system criticality.

Testing SHALL include: backup restoration; alternate environment activation; identity recovery; key recovery; policy recovery; model recovery; agent recovery; MCP/tool recovery; RAG/data recovery; network recovery; tenant isolation; sovereignty constraints; monitoring; audit; human fallback.

### 37.1 Risk-Dependent Testing Frequency

Testing SHALL be performed on a risk-dependent cadence aligned with CAIC-A7 §23 (Classification Validity):

| Risk Class | Baseline testing cadence |
| --- | --- |
| LOW | 24 months |
| MEDIUM | 12 months |
| HIGH | 6 months |
| CRITICAL | 6 months + interim review |

A stricter Compliance Profile MAY establish shorter intervals.

The recovery testing cadence is defined in §37.1, using the canonical risk scale in CAIC-A7 §23.

## 38. Recovery Drills

HIGH and CRITICAL systems SHALL (not merely SHOULD) conduct realistic recovery exercises.

Exercises SHALL validate not only infrastructure restoration but also: authorization; security controls; governance; evidence; human oversight; operational readiness.

A system SHALL NOT claim recoverability solely from documentation.

### 38.1 Consistency with the Strictness Pattern

The shift of Recovery Drills from SHOULD to SHALL for HIGH / CRITICAL systems is consistent with the corpus-wide independence / verification strictness pattern established in:

- CAIC-A10 §25 (Audit Evidence verifiability requirements);
- CAIC-A25 §29.1 (independent verification SHALL for A39-bound evidence);
- CAIC-A39 §10.1 (no self-certification at HIGH_ASSURANCE / MISSION_CRITICAL);
- CAIC-A38 §43.1 (consistency checks SHALL for HIGH / CRITICAL).

This is the formal application of that pattern to recovery-drill frequency.

## 39. RTO and RPO Validation

Declared RTO and RPO values SHALL be tested against actual recovery capability.

Where actual recovery exceeds the declared objective, the organization SHALL: improve recovery capability; revise the declared objective; or formally accept the resulting risk.

## 40. Recovery Evidence

Recovery SHALL produce evidence sufficient to establish: what failed; when recovery began; which recovery source was used; which components were restored; which controls were validated; which approvals were obtained; when controlled operation resumed.

Evidence integrity SHALL follow CAIC-A25 with §13.1 strictness escalation for A39-bound evidence.

## 41. Recovery Integrity

Recovery state and recovery artifacts SHALL be protected against unauthorized modification.

Material recovery actions SHALL be recorded in CAIC-A10.

Cryptographic integrity SHALL be provided according to CAIC-A25 where applicable (with §13.1 escalation).

## 42. Recovery Failure

If recovery validation fails, the system SHALL NOT enter unrestricted operation.

It SHALL transition to an appropriate: DEGRADED; ISOLATED; SUSPENDED; FAILED_RECOVERY; TERMINATED — state.

CAIC-A22 SHALL govern subsequent technical recovery.

Recovery states, policy decision types, and runtime enforcement outcomes SHALL remain distinct categories. CAIC-A3 §22 defines policy decision types; CAIC-A16 §26.1 governs their use and mapping. A recovery state SHALL NOT be treated as a policy decision merely because a decision or enforcement action can cause or accompany that state.

| Recovery state | Policy decision relationship | Runtime / operational relationship |
| --- | --- | --- |
| DEGRADED | No direct decision-type equivalent. | Safe degradation is governed by CAIC-A26 §30.1; the resulting operational state is not itself a policy decision. |
| ISOLATED | REQUIRE_ISOLATION may be the applicable policy decision requiring isolation; the decision and resulting state are not identical. | Execution is constrained to the applicable isolation profile. |
| SUSPENDED | No direct decision-type equivalent. SUSPENDED SHALL NOT be mapped to REQUIRE_ISOLATION. | Runtime or system execution remains suspended under the applicable authority. |
| FAILED_RECOVERY | No direct decision-type equivalent. FAILED_RECOVERY SHALL NOT be mapped to DENY. | Recovery has failed; the system remains in an applicable safe state pending further action. |
| TERMINATED | TERMINATE_EXECUTION may be the decision that initiates termination; it is not identical to the resulting state. | TERMINATED applies only when execution or runtime has actually been terminated. |

DENY means that an action SHALL NOT proceed; it does not mean that recovery has failed. REQUIRE_ISOLATION requires execution within an isolation profile; it does not mean that execution is suspended. Runtime enforcement outcomes such as BLOCKED, RESTRICTED, ISOLATED, SUSPENDED, or TERMINATED SHALL be recorded as outcomes or states, not substituted for the policy decision that caused them.

## 43. Recovery Reconciliation

After recovery, the system SHALL reconcile: AI-BOM; model registry; identities; policies; configurations; data state; execution state; security posture; audit state.

Material discrepancies SHALL be investigated before unrestricted operation.

## 44. Post-Recovery Review

Material recovery events SHALL undergo a post-recovery review.

The review SHALL determine: whether objectives were achieved; whether security controls remained effective; whether unauthorized capability appeared; whether data boundaries remained intact; whether RTO/RPO objectives were met; whether additional controls are required.

## 45. Governance Feedback

Material continuity or recovery failures SHALL feed into: CAIC-A5 compliance assessment; CAIC-A7 risk classification; CAIC-A9 security posture; CAIC-A11 governance; CAIC-A12 approval; CAIC-A13 lifecycle governance; CAIC-A15 compliance statement; CAIC-A26 resilience; CAIC-A35 incident response.

Recovery failure MAY require reduction of autonomy or suspension of the system.

## 46. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Continuity SHALL NOT override safety or security. |
| 2 | Recovery SHALL NOT equal authorization. |
| 3 | Recovered components SHALL be revalidated before controlled operation. |
| 4 | Revoked identities and credentials SHALL NOT be silently restored. |
| 5 | Suspended models and agents SHALL NOT automatically become active. |
| 6 | Failover SHALL NOT increase authority. |
| 7 | Alternate environments SHALL satisfy applicable security requirements. |
| 8 | Sovereignty boundaries SHALL remain effective during recovery (per CAIC-A33 §34.1). |
| 9 | Tenant isolation SHALL remain effective during recovery. |
| 10 | Mandatory security infrastructure loss SHALL cause controlled degradation or suspension. |
| 11 | Backup existence SHALL NOT constitute proof of recoverability. |
| 12 | Recovery artifacts SHALL have verifiable integrity and provenance (§16). |
| 13 | Recovered execution state SHALL prevent replay and unauthorized continuation (§30, A23 §23.1). |
| 14 | RTO/RPO claims SHALL be supported by testing (§39). |
| 15 | Recovery SHALL remain attributable and auditable. |
| 16 | Recovery failure SHALL NOT result in unrestricted operation. |
| 17 | AI SHALL NOT independently authorize its own recovery. |
| 18 | Continuity mechanisms SHALL remain subordinate to CAIC authorization boundaries. |
| 19 | Material recovery failures SHALL feed back into governance and risk management. |
| 20 | No disaster-recovery mechanism SHALL create or restore otherwise unauthorized capability. |
| 21 | RTO/RPO baseline numbers SHALL be sourced from CAIC-A22 §56 (§5.1). |
| 22 | Recovery dependency preference order SHALL be applied per §8.1. |
| 23 | Value-Priority Order SHALL follow the 6-element canonical order (§9.1, CAIC-A1 §13). |
| 24 | Recovery Drills SHALL be SHALL-level for HIGH / CRITICAL (§38). |
| 25 | Human Fallback SHALL be treated as required for HIGH / CRITICAL absent documented AISO-approved infeasibility (§31.1). |
| 26 | Recovery Testing cadence SHALL follow CAIC-A7 §23 risk-dependent scale (§37.1). |

## 47. Prohibited Continuity Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Restoring a system without validating security controls | PROHIBITED |
| Treating backup restoration as authorization | PROHIBITED |
| Automatically restoring unrestricted autonomy | PROHIBITED |
| Restoring revoked identities or credentials | PROHIBITED |
| Restoring suspended models without revalidation | PROHIBITED |
| Using an unverified recovery artifact as trusted | PROHIBITED |
| Failing over to an unauthorized AI provider | PROHIBITED |
| Failing over across prohibited sovereignty boundaries | PROHIBITED |
| Allowing cross-tenant exposure during recovery | PROHIBITED |
| Continuing autonomous execution when mandatory policy enforcement is unavailable | PROHIBITED |
| Claiming observability or audit coverage that is not operational | PROHIBITED |
| Replaying previously completed external actions | PROHIBITED |
| Using disaster recovery as a security-control bypass | PROHIBITED |
| Treating a documented recovery plan as proof of recoverability without testing | PROHIBITED |
| Allowing AI to independently authorize its own recovery | PROHIBITED |
| Allowing availability requirements to override safety or security controls | PROHIBITED |
| Restating RTO/RPO baseline numbers instead of referencing CAIC-A22 §56 (§5.1) | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 (§15, §26) | PROHIBITED |
| Using 5-element value-priority order instead of the 6-element canonical (§9.1) | PROHIBITED |
| Treating Recovery Drills as SHOULD for HIGH / CRITICAL (§38) | PROHIBITED |
| Human Fallback treated as optional without documented AISO-approved infeasibility (§31.1) | PROHIBITED |
| Unranked recovery dependency choice (§8.1) | PROHIBITED |

## 48. Validation Requirements

CAIC-A36 SHALL be validated through CAIC-A4.

Minimum validation SHALL include:

- backup restoration;
- alternate environment activation;
- identity recovery;
- key recovery;
- policy recovery;
- model recovery;
- agent recovery;
- MCP/tool recovery;
- RAG/data recovery;
- network recovery;
- tenant isolation;
- sovereignty constraints;
- monitoring;
- audit;
- human fallback;
- RTO verification;
- RPO verification;
- recovery without reauthorization → BLOCK;
- stale state restore → BLOCK;
- corrupted backup → BLOCK;
- duplicate transaction after recovery → DETECT;
- sovereignty conflict during failover → BLOCK;
- Kill Switch during failover → enforced;
- Kill Switch during retry → enforced;
- degraded autonomy → verified;
- policy enforcement loss → BLOCK;
- identity service loss → BLOCK;
- observability loss → restriction;
- fail-open behavior → PROHIBITED;
- evidence continuity failure → DETECT;
- RTO/RPO numbers conform to CAIC-A22 §56 (§5.1);
- Recovery dependency preference order applied (§8.1);
- Value-Priority Order = 6-element canonical (§9.1);
- Recovery Drills SHALL-level for HIGH / CRITICAL (§38);
- Human Fallback AISO-approval evidence for any HIGH / CRITICAL infeasibility (§31.1);
- Recovery Testing cadence per CAIC-A7 §23 risk-dependent scale (§37.1);
- Recovery State ↔ A22 Recovery State mapping integrity (CAIC-A22 §22);
- Sovereign Continuity site-selection ↔ A26 §50 geographic routing (same underlying check) (§26.1).

## 49. Minimum Conformance

A CAIC implementation claiming CAIC-A36 conformance SHALL provide, as applicable: documented continuity objectives; RTO/RPO (per §5.1); dependency mapping; recovery priorities (per §9.1 6-element canonical); recovery dependency preference order (per §8.1); backup strategy; backup integrity protection; trusted recovery sources; alternate recovery procedures; identity recovery; policy recovery; model recovery; data recovery; network recovery; tenant protection; sovereignty protection (per CAIC-A33 §34.1); security-control recovery; recovery validation; human fallback (per §31.1 objective criteria); recovery testing (per §37.1 cadence); recovery evidence; post-recovery reconciliation; fail-secure behavior.

HIGH and CRITICAL systems SHALL demonstrate recovery capability through practical testing (per §38 SHALL-level).
