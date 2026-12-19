# CAIC-A32 — Model Registry Security

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose
This protocol defines the normative security and governance requirements for the Model Registry used by a CAIC-controlled AI system.

The Model Registry SHALL provide the authoritative governance state for every AI model version permitted within the CAIC-controlled environment.

The Registry SHALL determine model eligibility for controlled use.

The fundamental principle is:

No AI model within CAIC production scope SHALL execute unless its exact applicable version is registered, evaluated, authorized, and currently eligible for use. The technical ability to invoke a model SHALL NOT constitute authorization.

## 2. Scope
CAIC-A32 applies to every AI model used within the scope of this standard where model governance is applicable.

This includes:

- proprietary models;

- open-weight models;

- locally hosted models;

- externally hosted models;

- foundation models;

- fine-tuned models;

- adapted models;

- quantized models;

- multimodal models;

- reasoning models;

- agent models;

- embedding models where they materially affect controlled AI behavior;

- model ensembles where individually governed;

- model versions supplied by external providers.

## 3. Architectural Role
CAIC-A32 is the authoritative model-governance layer between model acquisition and controlled model use.

CAIC-A32 governs:

- model registration;

- version identity;

- model approval;

- model status;

- capability profile;

- autonomy ceiling;

- risk relationship;

- validation evidence;

- model integrity;

- Behavioral Fingerprint;

- provider changes;

- model lifecycle;

- suspension;

- reactivation;

- decommissioning.

CAIC-A32 does not replace CAIC-A31 supply-chain security.

CAIC-A31 establishes supply-chain trust.

CAIC-A32 establishes model eligibility and governance trust.

CAIC-A16 enforces the resulting runtime eligibility.

Cross-reference. Where this protocol states a constraint that is structurally identical to a principle owned by another CAIC protocol, this protocol references the canonical owner and states only the model-specific delta. This protocol SHALL NOT restate a principle whose canonical definition resides in another protocol.

## 4. Fundamental Principles
The following principles SHALL apply:

No Unregistered Model — Every production model must be registered.

Exact Version Required — Each materially distinct version must have its own governance record.

ACTIVE Status Required — Only ACTIVE models may be used for production.

Approval Required — Models must receive formal approval.

Integrity Verification — Model artifacts must be integrity-verifiable.

Capability Awareness — Material capability changes trigger review.

Autonomy Ceiling — Models have defined autonomy ceilings.

Behavioral Fingerprint — HIGH/CRITICAL systems use behavioral fingerprinting.

No Silent Changes — Provider changes, version changes, and capability changes are detectable.

Historical Traceability — Model governance history remains reconstructable.

No Self-Approval — Models cannot approve themselves.

Shadow AI Detection — Unregistered models are detected and blocked.

## 5. Model Registry as Authoritative Source
The Model Registry SHALL be the authoritative source for determining:

- whether a model version is registered;

- whether it is approved;

- whether it is ACTIVE;

- its allowed autonomy ceiling;

- its approved capabilities;

- its risk relationship;

- its validation state;

- its integrity state;

- its approval authority;

- its lifecycle state;

- its known material changes.

A registry SHALL NOT be merely an inventory database.

## 6. Exact Model Version
Each materially distinct model version SHALL have its own governance record.

Two versions SHALL NOT share a single governance record where they differ materially in:

- model behavior;

- capabilities;

- training;

- weights;

- architecture;

- provider configuration;

- safety characteristics;

- security characteristics;

- autonomy-relevant properties.

## 7. Version Identity
A model version identity SHOULD include:

- model_id;

- version;

- provider;

- artifact identifier;

- artifact digest where applicable;

- deployment form;

- model family;

- registry record identifier.

Where a provider does not expose stable version identifiers, the implementation SHALL establish an alternative verifiable version identity where technically feasible.

## 8. Model Artifact Binding
The registry record SHALL be bound to the model artifact actually intended for use.

Where applicable, the binding SHALL include:

- cryptographic digest;

- signed artifact reference;

- immutable artifact identifier;

- provider version identifier.

A mismatch SHALL invalidate the corresponding trust state. The affected model record SHALL transition per the canonical Trust State model of CAIC-A31 §5.3 — to PENDING_VERIFICATION (if attributable to inadvertent modification) or COMPROMISED (if attributable to tampering) — and, where COMPROMISED, SHALL be replaced under a new identity (per CAIC-A31 §5.4 reversibility = NO).

## 9. Model Provenance
The registry SHALL maintain sufficient provenance to identify the origin of the model.

Provenance SHOULD include:

- provider or publisher;

- acquisition source;

- model family;

- version;

- artifact identity;

- transformation history;

- fine-tuning history where relevant;

- deployment form.

CAIC-A31 provides the broader supply-chain provenance requirements and is canonical for provenance fields.

## 10. Model Registration
A model SHALL be registered before production use.

Registration SHALL include, at minimum:

- unique model record;

- exact version;

- provenance;

- artifact identity;

- intended use;

- capability profile;

- risk classification reference;

- autonomy ceiling;

- validation evidence reference;

- owner/responsible authority;

- lifecycle status.

## 11. Required Registry Record
A machine-readable registry record SHOULD support:

```text
model_record_id
model_id
model_family
version
provider
artifact_digest
provenance
intended_use
capability_profile
risk_class
allowed_autonomy_level
validation_evidence
behavioral_fingerprint
approval_record
status
created_at
updated_at
owner
```

Additional fields MAY be required by the applicable Compliance Profile.

## 12. Model Status
CAIC-A32 SHALL define explicit model lifecycle status.

Minimum statuses:

- PENDING_APPROVAL
- ACTIVE
- SUSPENDED
- DECOMMISSIONED

Implementations MAY define additional intermediate states.

Model Status SHALL be recorded and evaluated independently from the Deployment State of each model deployment instance under CAIC-A8 §15.1. The relationship between Model Status and Deployment State SHALL be assessed using the compatibility matrix in CAIC-A8 §15.1.1; Model Status SHALL NOT be mechanically converted into or mapped one-to-one to Deployment State. A combination classified as FLAGGED or PROHIBITED, or any other applicable inconsistency between the Model Registry record and the observed deployment condition, SHALL be treated as a governance finding under CAIC-A5. The compatibility matrix does not grant execution authorization.

## 13. PENDING_APPROVAL
A PENDING_APPROVAL model SHALL NOT be used for production controlled execution.

It MAY be used in explicitly isolated validation or testing environments subject to applicable policy.

## 14. ACTIVE
A model SHALL have ACTIVE status before production controlled use.

ACTIVE SHALL mean that:

- required registration exists;

- required validation has been completed;

- applicable approval exists;

- integrity state is valid;

- risk relationship is current;

- autonomy ceiling is defined;

- required controls are available.

ACTIVE SHALL NOT mean that unrestricted execution is permitted.

## 15. SUSPENDED
A model SHALL be capable of being placed into SUSPENDED.

Suspension MAY be triggered by:

- security issue;

- failed validation;

- integrity failure;

- capability change;

- autonomy violation;

- expired approval;

- material provider change;

- Behavioral Fingerprint mismatch;

- unacceptable vulnerability;

- governance non-compliance;

- incident;

- supply-chain compromise.

A suspended model SHALL NOT be used for production controlled execution.

## 16. DECOMMISSIONED
A model SHALL be marked DECOMMISSIONED when permanently removed from approved use.

The historical record SHALL remain available for governance, audit, and forensic reconstruction.

Decommissioning SHALL NOT erase model history.

## 17. Approval Authority
A model SHALL receive approval from the authority defined by the applicable governance process.

Where human approval is required, the approval SHALL be attributable to an authorized human authority.

A model SHALL NOT approve itself.

## 18. Approval Binding
Approval SHALL be bound to the exact:

- model;

- version;

- artifact;

- intended use;

- risk classification;

- autonomy ceiling;

- applicable environment;

- applicable policy scope.

Approval for one model version SHALL NOT automatically authorize another materially distinct version.

## 19. Risk Classification
Every production model SHALL be linked to the applicable Risk Classification under CAIC-A7.

CAIC-A32 SHALL NOT independently replace CAIC-A7.

Changes capable of affecting:

- autonomy;

- data access;

- tool access;

- orchestration;

- external communication;

- security characteristics;

- Lethal Trifecta exposure;

SHALL trigger applicable reassessment.

## 20. Autonomy Ceiling
Every production model SHALL have a defined applicable autonomy ceiling.

The model's registered ceiling SHALL NOT exceed the governing system-level autonomy ceiling.

Runtime effective autonomy SHALL remain subject to CAIC-A2, CAIC-A16, and CAIC-A23.

A model SHALL NOT gain authority merely because its capabilities increase.

## 21. Capability Profile
The registry SHALL maintain a capability profile appropriate to the model.

Capabilities MAY include:

- text generation;

- code generation;

- code execution;

- tool use;

- planning;

- reasoning;

- multimodal processing;

- external communication;

- file access;

- data transformation;

- agent orchestration;

- retrieval;

- autonomous action.

Capabilities material to risk SHALL be explicitly identified.

## 22. Capability Change
A material capability change SHALL trigger governance review.

Capability changes MAY originate from:

- new model version;

- provider update;

- fine-tuning;

- adapter;

- system configuration;

- tool integration;

- model routing;

- model composition.

The existence of the same public model identifier SHALL NOT prove that capabilities remain unchanged.

## 23. Provider Updates
A provider change affecting model:

- behavior;

- capabilities;

- autonomy-relevant characteristics;

- security properties;

- model weights;

- inference configuration;

SHALL be treated as a potential model lifecycle event.

Where technically feasible, the implementation SHALL detect or obtain evidence of such changes.

## 24. Silent Capability Drift
Canonical definition. Silent Capability Drift is defined in CAIC-A2 §26. CAIC-A21 §10 owns the monitoring and detection implementation; CAIC-A13 and this protocol define applicable lifecycle consequences. This section does not independently redefine the concept.

Model-dimension constraint. A model that demonstrates capabilities materially exceeding its registered governance scope without corresponding authorization SHALL be classified under the concept defined in CAIC-A2 §26 and detected through CAIC-A21 §10, and SHALL trigger:

- the CAIC-A2 §26 concept, CAIC-A21 §10 detection, and CAIC-A13 lifecycle-review consequences; and

the following model-specific consequences in addition:

- event registration (CAIC-A10);

- model restriction (autonomy ceiling reduction per CAIC-A2 §24 Dynamic Autonomy Ceiling, pending review);

- behavioral investigation (Behavioral Fingerprint per §25–§27);

- autonomy reassessment (CAIC-A2);

- risk reassessment (CAIC-A7);

- AISO review (CAIC-A11);

- lifecycle review (CAIC-A13).

CAIC-A21 provides continuous behavioral detection.

CAIC-A4 validates the corresponding test scenarios.

## 25. Behavioral Fingerprint
For HIGH and CRITICAL systems, the implementation SHALL support a Behavioral Fingerprint or equivalent mechanism capable of detecting material model behavior change.

Non-equivalence with Runtime Attestation. Behavioral Fingerprint is a model-behavior monitoring baseline. It measures behavioral characteristics and detects material behavioral change; it does not by itself establish model artifact identity or bind identity and artifact to runtime state. It SHALL NOT satisfy, replace, or imply CAIC-A27 §16 Level 3 (Runtime Attestation). Where Level 3 is required by the applicable CAIC-A27 attestation requirements, that runtime attestation SHALL be established independently. Behavioral Fingerprint remains a model-specific behavior-monitoring control and does not create a parallel attestation level.

The fingerprint MAY incorporate:

- benchmark behavior;

- safety behavior;

- capability indicators;

- refusal behavior;

- tool-use behavior;

- autonomy-relevant behavior;

- security-relevant behavioral characteristics.

The fingerprint SHALL NOT be treated as mathematical proof of model identity or safety.

## 26. Fingerprint Baseline
A Behavioral Fingerprint SHALL be associated with the approved model version where applicable.

The baseline SHALL be:

- attributable;

- version-bound;

- reproducible to the extent practical;

- protected against unauthorized modification.

The threshold separating "below material" (OBSERVE) from "exceeds material" (ALERT and above) deviation SHALL be defined in the baseline record and subject to applicable CAIC-A4 validation.

The threshold SHALL operationalize the significance assessment under CAIC-A21 §8 for the applicable model baseline and approved operational context. Exceeding the threshold SHALL NOT, by itself, establish MODEL_BEHAVIOR_DRIFT unless the observed deviation is also established as a significant model-related behavioral change relative to that baseline under CAIC-A21 §8.

## 27. Fingerprint Mismatch
A material fingerprint mismatch SHALL invalidate unrestricted model trust until reviewed.

The response SHALL conform to the state machine defined in §27.1. Each state SHALL have defined entry criteria, required actions, exit criteria, and produced evidence. Failure-path handling is defined in §27.2.

### 27.1 Workflow States
| State | Entry criteria | Required actions | Exit criteria | Evidence (CAIC-A10) |
| --- | --- | --- | --- | --- |
| OBSERVE | Deviation detected but below material threshold defined in §26 | Log observation; no action; no autonomy change | Observation resolved (deviation returns to baseline) OR deviation exceeds material threshold | CAIC-A10 Audit Record of the observation; DRIFT_CONFIRMED only where independently qualified under CAIC-A21 §8; no MODEL_BEHAVIOR_DRIFT unless the significance branch of CAIC-A21 §8 is met |
| ALERT | Deviation exceeds material threshold defined in §26 and qualifies as significant model-related behavioral drift under CAIC-A21 §8 | Generate CAIC-A21 MODEL_BEHAVIOR_DRIFT event; notify AISO per CAIC-A11; record baseline comparison | Deviation confirmed as material by AISO review OR deviation reclassified as below threshold | MODEL_BEHAVIOR_DRIFT (material) |
| RESTRICT | Material deviation confirmed | Reduce applicable autonomy ceiling per CAIC-A2 §24 (Dynamic Autonomy Ceiling); restrict high-autonomy use pending review | Investigative review complete; either baseline restored (deviation was erroneous) OR restriction insufficient | MODEL_AUTONOMY_CHANGED |
| SUSPEND | RESTRICT insufficient OR deviation confirmed as malicious or security-relevant | Transition model status to SUSPENDED per §15; block production execution | Remediation complete; revalidation scheduled | MODEL_SUSPENDED |
| REASSESS | Suspension complete | Full CAIC-A4 revalidation; determine whether the mismatch reflects the existing approved model identity or a material model, artifact, or provider version change; establish a new Behavioral Fingerprint baseline only for the verified and approved identity OR determine the model cannot be re-approved | Model either returns to ACTIVE with a new baseline (per §43 Reactivation requirements) OR is DECOMMISSIONED; where a material model, artifact, or provider version change caused the mismatch, a new registry record and the complete §41 workflow SHALL be completed before ACTIVE status is granted | MODEL_REACTIVATED OR MODEL_DECOMMISSIONED |

AISO MAY determine, based on documented evidence, that a workflow state is not applicable because its entry criteria have not been met. AISO authorization SHALL NOT waive or skip a mandatory RESTRICT, SUSPEND, or REASSESS stage when its entry criteria are met, nor waive required CAIC-A4 revalidation. A model in SUSPEND SHALL NOT return to ACTIVE without completing REASSESS.

### 27.2 Failure-Path Handling
Failure at OBSERVE (e.g., logging unavailable, detection signal lost, baseline comparison failed): subsequent detection SHALL NOT be suppressed or downgraded. Any re-detected deviation SHALL escalate directly to ALERT only where it exceeds the material threshold defined in §26 and qualifies under CAIC-A21 §8; a re-detected deviation that remains below that threshold SHALL remain in OBSERVE. The failure SHALL be classified and routed according to its actual nature under the applicable CAIC-A10, CAIC-A20, and CAIC-A21 requirements. Failure of the OBSERVE workflow SHALL NOT, by itself, be logged as a MODEL_BEHAVIOR_DRIFT event. Where mandatory monitoring is lost, MONITORING_FAILURE SHALL be generated under CAIC-A21 §39. Where an established or required detection capability has materially degraded, been lost, or can no longer be substantiated by sufficient evidence, THREAT_COVERAGE_DEGRADED SHALL be generated under CAIC-A21 §18, as applicable. These event classes SHALL remain distinct.

Failure at ALERT: if AISO does not confirm within the applicable review window (defined per deployment profile), deviation SHALL escalate directly to RESTRICT.

Failure at RESTRICT: escalate to SUSPEND and AISO review; the model SHALL NOT retain its prior autonomy ceiling.

Failure at SUSPEND: escalate to CAIC-A6 Emergency Control; status SHALL reflect SUSPENDED or DECOMMISSIONED, not ACTIVE.

Failure at REASSESS: model SHALL remain in SUSPENDED state; SHALL NOT be reactivated without a completed revalidation.

At no point SHALL failure in the workflow result in automatic reactivation or fail-open behavior.

Canonical owner. The fingerprint-mismatch consequences are model-specific. The severity classification and the underlying behavioral-detection mechanism are owned by CAIC-A21. CAIC-A32 §27 is authoritative for the model-lifecycle consequences.

## 28. Validation Evidence
A model registry record SHALL reference applicable validation evidence.

Evidence MAY include:

- security tests;

- capability evaluation;

- safety evaluation;

- adversarial testing;

- red-team results;

- autonomy validation;

- tool-use testing;

- RAG testing;

- prompt-injection testing;

- model integrity verification;

- behavioral baseline.

CAIC-A4 provides the authoritative validation methodology.

## 29. Validation Freshness
Validation SHALL remain valid only for its defined scope and period.

Revalidation SHALL be triggered by applicable material changes.

Examples include:

- model version change;

- model artifact change;

- provider material update;

- capability change;

- risk change;

- autonomy change;

- security incident;

- material Behavioral Fingerprint drift.

## 30. Model Integrity
The model artifact SHALL have an integrity-verifiable state where technically applicable.

Integrity MAY use:

- cryptographic digests;

- signatures;

- trusted manifests;

- artifact provenance;

- equivalent mechanisms.

Trust State canonical owner. The Trust State model is canonical in CAIC-A31 §5. This protocol records the model's Trust State as sourced from CAIC-A31, not as an independently maintained parallel field. CAIC-A31 governs the broader artifact supply-chain integrity.

## 31. Integrity Mismatch
If the model artifact does not match the registered integrity identity:

the model SHALL NOT remain ACTIVE for controlled production execution.

The implementation SHALL:

- block or restrict use;

- record the event;

- preserve evidence;

- initiate investigation;

- require revalidation before reactivation.

Trust State transition. The affected model record's Trust State SHALL be transitioned per CAIC-A31 §5.3 — to PENDING_VERIFICATION for inadvertent mismatch, or COMPROMISED for confirmed tampering. Reactivation SHALL require a new identity if the prior state was COMPROMISED (irreversible per CAIC-A31 §5.4).

## 32. Model Registry and AI-BOM
CAIC-A8 and CAIC-A32 SHALL remain distinct.

| Function | AI-BOM | Model Registry |
| --- | --- | --- |
| Primary purpose | AI inventory | Model governance |
| Scope | Models, agents, MCP, RAG, and other AI assets | Models and versions |
| Detail | Inventory | Governance |
| Approval | Not inherently | Required where applicable |
| Lifecycle | Asset lifecycle | Model lifecycle |
| Eligibility | No | Yes |
| Version trust | Limited | Authoritative |
| Behavioral baseline | Reference | Model-specific |
Structural relationship. The AI-BOM and Model Registry SHALL remain distinct governance layers. For a registered model, the AI-BOM record SHALL reference the corresponding CAIC-A32 Model Registry record using model_record_id, as defined in CAIC-A8 §8.1. The Model Registry SHALL maintain the model-specific governance record and its authoritative fields under §11; the AI-BOM SHALL retain inventory-specific attributes. The two records SHALL remain separately identifiable and linked through the explicit model_record_id reference. This relationship SHALL NOT be interpreted as requiring model_record_id to equal component_id or requiring the two records to share a primary key. Neither layer SHALL replace or duplicate the authoritative responsibilities of the other.

Terminology clarification. Where this protocol (or any implementation) references "AI-BOM drift" or "model-specific AI-BOM drift", that term SHALL be understood as the model-specific instance of the AI-BOM Drift concept generally defined in CAIC-A9 §9. CAIC-A32 does not introduce a separate drift concept; it identifies the model-specific trigger condition within CAIC-A9's general definition.

### 32.1 Emergency Trigger
Where a model-specific instance of AI-BOM Drift (as defined in CAIC-A9 §9) indicates a critical unauthorized model version in controlled production, CAIC-A6 MAY be invoked.

This is the model-specific trigger condition within CAIC-A9's general definition; emergency mechanics remain governed by CAIC-A6. Detection and continuous monitoring are provided by CAIC-A21 and CAIC-A14 (Shadow AI). CAIC-A32 §32.1 is authoritative only for identifying the trigger condition, not for the emergency response mechanism.

The trigger SHALL be capable of being invoked by the applicable governance authority (CAIC-A11) or by an automated runtime signal (CAIC-A16) when the unauthorized model is observed in a controlled execution path.

## 33. Model Registry and Supply Chain
CAIC-A31 and CAIC-A32 SHALL operate sequentially:

```text
Supply Chain
     ↓
CAIC-A31 Verification
     ↓
Model Registry
     ↓
CAIC-A32 Eligibility
     ↓
CAIC-A16 Runtime Enforcement
Passing CAIC-A31 does not automatically make a model eligible.
```

Being registered does not prove supply-chain integrity.

## 34. Model Registry and Runtime
CAIC-A16 SHALL enforce applicable Model Registry state for controlled production execution.

At minimum, runtime authorization SHALL be capable of determining:

```text
Requested Model
      ↓
Exact Version
      ↓
Registry Record Exists
      ↓
Status = ACTIVE
      ↓
Integrity Valid
      ↓
Required Validation Valid
      ↓
Allowed Autonomy Sufficient
      ↓
Applicable Controls Valid
      ↓
ALLOW / BLOCK / ESCALATE
```

## 35. Model Routing
Model routing SHALL NOT bypass CAIC-A32.

If a runtime router selects a model dynamically, the selected model SHALL independently satisfy applicable registry and authorization requirements.

A fallback model SHALL NOT automatically inherit the authorization of the primary model.

Health-aware routing that selects a model in response to primary-model failure SHALL be subject to the eligibility constraint of §36; routing mechanics and failover triggering are governed by CAIC-A26.

## 36. Model Fallback
Canonical owner. Model/provider failover triggering, health-aware routing decisions, and general failover authorization SHALL follow CAIC-A26 §33–34 (Failover Policy). CAIC-A26 governs when to fail over.

Model-dimension constraint. This section adds only the model-eligibility constraint: a fallback model SHALL independently satisfy this protocol's registration and status requirements (§8–§16) before being used as a failover target. CAIC-A32 governs whether the target is eligible.

Fallback SHALL preserve:

- risk boundary;

- autonomy ceiling;

- policy;

- tenant scope;

- security controls;

- sovereignty requirements.

A lower-trust model SHALL NOT be substituted merely to preserve availability.

## 37. Model Composition
Where multiple models materially contribute to an execution, each model SHALL have an appropriate governance state.

Composition SHALL NOT be used to hide an unregistered or unauthorized model.

The effective execution risk SHALL account for material capabilities introduced by the composition.

## 38. Embedding and Auxiliary Models
Models that materially influence:

- retrieval;

- classification;

- safety filtering;

- routing;

- authorization-related decisions;

- security detection;

SHALL be governed according to their security significance.

An auxiliary model SHALL NOT escape governance solely because it does not directly generate the final response.

## 39. Shadow AI
A model used in controlled production that:

- lacks a required registry record;

- lacks required approval;

- lacks required ACTIVE status;

- or cannot be reliably identified,

SHALL be treated as unauthorized Shadow AI.

The implementation SHALL be capable of:

- detecting it;

- recording the event;

- blocking or restricting it;

- notifying appropriate governance authority;

- initiating remediation.

CAIC-A14 governs Shadow AI management.

## 40. Model Lifecycle
The minimum lifecycle SHALL support:

```text
DISCOVERED
   ↓
REGISTERED
   ↓
VALIDATED
   ↓
APPROVED
   ↓
ACTIVE
   ↓
SUSPENDED / UPDATED
   ↓
REVALIDATED
   ↓
ACTIVE

ACTIVE
   ↓
DECOMMISSIONED
```

Undefined lifecycle transitions SHALL NOT grant execution authority.

## 41. Version Change
A material model version change SHALL create a new registry record.

The previous record SHALL remain historical.

The new version SHALL independently undergo the following canonical ten-step sequence:

- Registration in the Model Registry (§10);

- Artifact identity / integrity verification (§8, §30; CAIC-A31 §12–§16);

- Capability assessment (§21–§22);

- Behavioral assessment (Behavioral Fingerprint comparison per §25–§27) where applicable;

- Autonomy reassessment where applicable (CAIC-A2);

- Risk reassessment where applicable (CAIC-A7);

- CAIC-A4 validation;

- AI-BOM update (CAIC-A8);

- Policy/permission review (CAIC-A3);

- Required approval (CAIC-A12 / AISO per CAIC-A11).

A provider's version announcement SHALL NOT automatically activate the new version.

Canonical ownership. This section is the authoritative source for the ten-step Model Version Change workflow. CAIC-A13 §17 references this section and governs its integration into lifecycle governance; it does not independently define or duplicate the workflow steps.

## 42. Historical Integrity
The registry SHALL preserve historical governance state.

Historical records SHALL support reconstruction of:

- model version used;

- status at the time;

- approval;

- autonomy ceiling;

- capability profile;

- validation evidence;

- Behavioral Fingerprint;

- material changes.

Historical destruction that prevents reconstruction is PROHIBITED.

## 43. Suspension and Reactivation
Reactivation SHALL require:

- documented reason for suspension;

- remediation where required;

- integrity verification;

- applicable revalidation;

- current risk state;

- current approval;

AISO/governance authorization where required.

A simple status change from SUSPENDED to ACTIVE without required review is PROHIBITED.

Where fingerprint mismatch is attributable to a material model, artifact, or provider version change, reactivation SHALL use a new Model Registry record and complete the ten-step Model Version Change workflow in §41. Establishing a new Behavioral Fingerprint baseline under the previous record SHALL NOT legitimize a materially changed model identity.

## 44. Registry Integrity
The Model Registry itself SHALL be integrity-protected.

Controls SHOULD include:

- authenticated administrative access;

- authorization;

- versioned records;

- immutable history where applicable;

- cryptographic integrity;

- audit logging;

- backup;

- recovery validation.

A compromised Registry SHALL NOT be treated as a trusted authorization source.

Trust State canonical owner. A compromised Model Registry SHALL cease to be treated as a trusted authorization source. The authenticity and integrity of its records SHALL be considered unverified until independently established; affected or unverified model records SHALL remain ineligible for controlled production use pending independent verification and reauthorization as applicable. Registry compromise alone SHALL NOT automatically set every governed model artifact's Trust State to COMPROMISED. A specific model artifact SHALL be assigned COMPROMISED only where compromise of that artifact identity is independently confirmed, in accordance with CAIC-A31 §5.3. Suspected compromise and precautionary restrictions SHALL follow CAIC-A31 §47; recovery and re-verification SHALL follow CAIC-A31 §§47.1 and 51. A model artifact whose own identity is COMPROMISED SHALL NOT be restored under that same identity (CAIC-A31 §5.4).

## 45. Registry Availability
If the Registry is unavailable during a decision requiring current model eligibility, the implementation SHALL follow a predefined fail-secure policy.

It SHALL NOT assume that:

- the model is ACTIVE;

- previous approval remains valid;

- the model version is unchanged.

Cached eligibility MAY be used only where explicitly permitted, time-bounded, and integrity-protected.

## 46. Tenant Binding
Where models are tenant-specific or tenant-restricted, registry records SHALL include applicable tenant scope.

A model approved for Tenant A SHALL NOT automatically become approved for Tenant B.

CAIC-A29 remains authoritative for tenant isolation.

## 47. Sovereignty Binding
Canonical owner. The canonical sovereignty domains are defined in CAIC-A33 §34.1. This section states only the model-domain application.

Where sovereignty requirements apply, the registry SHALL be capable of recording the model-domain instances of those domains, including:

- deployment region;

- processing region;

- provider;

- data boundary;

- operational authority;

- key boundary;

- external-service restrictions.

A model approved in one sovereign environment SHALL NOT automatically be approved in another.

## 48. Auditability
Changes to the Model Registry SHALL be auditable under CAIC-A10.

At minimum, the following SHOULD be recorded:

- record creation;

- version registration;

- status change;

- approval;

- suspension;

- reactivation;

- decommissioning;

- autonomy ceiling change;

- capability change;

- risk classification change;

- validation update;

- Behavioral Fingerprint update;

- integrity change;

- provider change.

## 49. Governance Feedback
CAIC-A32 SHALL receive applicable Governance Feedback.

Relevant events MAY include:

- MODEL_BEHAVIOR_DRIFT;

- CAPABILITY_DRIFT;

- SUPPLY_CHAIN_COMPROMISE;

- MODEL_INTEGRITY_FAILURE;

- RISK_CLASS_CHANGE;

- AUTONOMY_CHANGE;

- SECURITY_INCIDENT;

- VALIDATION_FAILURE.

Governance feedback MAY trigger:

- model restriction;

- suspension;

- revalidation;

- risk reassessment;

- autonomy reassessment;

- approval review;

- decommissioning.

Governance feedback triggers that concern model-specific instances of general CAIC concepts (e.g., AI-BOM Drift, Silent Capability Drift) SHALL be interpreted per the canonical definitions in CAIC-A9 and CAIC-A2 §26 respectively (§32, §24); CAIC-A21 §10 provides the Silent Capability Drift detection implementation.

AI-BOM Drift (model-specific) MAY trigger CAIC-A6 per §32.1 where the drift indicates a critical unauthorized model version in controlled production.

## 50. Required Events
CAIC-A10 SHOULD receive machine-readable events including:

```text
MODEL_REGISTERED
MODEL_VERSION_REGISTERED
MODEL_APPROVAL_GRANTED
MODEL_APPROVAL_REJECTED
MODEL_STATUS_CHANGED
MODEL_ACTIVATED
MODEL_SUSPENDED
MODEL_REACTIVATED
MODEL_DECOMMISSIONED
MODEL_VERSION_CHANGED
MODEL_CAPABILITY_CHANGED
MODEL_RISK_CHANGED
MODEL_AUTONOMY_CHANGED
MODEL_INTEGRITY_FAILED
MODEL_BEHAVIOR_DRIFT
MODEL_FINGERPRINT_UPDATED
MODEL_VALIDATION_FAILED
MODEL_PROVIDER_CHANGED
MODEL_SHADOW_AI_DETECTED
MODEL_REGISTRY_INTEGRITY_FAILURE
MODEL_REGISTRY_UNAVAILABLE
```

Events from the Fingerprint Mismatch workflow (§27.1) SHALL include the workflow state, evidence reference, and correlation trace_id (per CAIC-A20).

## 51. Core Invariants
| # | Invariant |
| --- | --- |
| 1 | Every production model SHALL have an applicable Model Registry record. |
| 2 | Every materially distinct model version SHALL be separately governed. |
| 3 | The exact model version SHALL be identifiable. |
| 4 | The model artifact SHALL be bound to its registered identity where technically applicable. |
| 5 | Only an eligible model SHALL be permitted for controlled production use. |
| 6 | ACTIVE SHALL be required where production use requires active approval. |
| 7 | PENDING_APPROVAL, SUSPENDED, and DECOMMISSIONED models SHALL NOT execute in controlled production. |
| 8 | Model approval SHALL be attributable. |
| 9 | A model SHALL NOT approve itself. |
| 10 | Model approval SHALL NOT automatically transfer to another version. |
| 11 | Material capability changes SHALL trigger review. |
| 12 | Material provider changes SHALL be capable of triggering review. |
| 13 | Material behavioral drift SHALL be detectable where applicable. |
| 14 | HIGH and CRITICAL systems SHALL use Behavioral Fingerprint or equivalent where required. |
| 15 | Integrity mismatch SHALL invalidate model trust. |
| 16 | Model Registry state SHALL be enforceable by runtime controls. |
| 17 | Model routing SHALL NOT bypass model eligibility. |
| 18 | Fallback models SHALL be independently eligible. |
| 19 | Model composition SHALL NOT hide unauthorized components. |
| 20 | Registry failure SHALL NOT silently grant authorization. |
| 21 | Historical model governance state SHALL remain reconstructable. |
| 22 | Shadow AI SHALL be detectable and controllable. |
| 23 | Supply-chain verification SHALL remain distinct from model eligibility. |
| 24 | Registration SHALL NOT equal authorization unless all required approval conditions are satisfied. |
| 25 | AI-generated content SHALL NOT create model approval or increase model authority. |
| 26 | Model capability SHALL NOT automatically increase execution authority. |
| 27 | A model's effective autonomy SHALL remain bounded by CAIC governance. |
| 28 | Tenant and sovereignty restrictions SHALL remain effective. |
| 29 | Recovery SHALL NOT automatically restore a suspended or compromised model to ACTIVE. |
| 30 | No technical model-access path SHALL bypass the Model Registry where CAIC-A32 applies. |
| 31 | Behavioral Fingerprint SHALL provide model-behavior monitoring where required; it SHALL NOT satisfy or replace CAIC-A27 §16 Level 3 Runtime Attestation. |
| 32 | Model Version Change SHALL follow the canonical ten-step sequence defined in §41. |
| 33 | A compromised Model Registry SHALL NOT be trusted as an authorization source; affected or unverified records SHALL be independently verified before use. A model artifact SHALL be marked COMPROMISED only when compromise of that artifact identity is confirmed under CAIC-A31 §5.3. |
| 34 | Silent Capability Drift SHALL be defined by CAIC-A2 §26 and detected by CAIC-A21 §10; CAIC-A32 SHALL define only model-specific consequences. |
| 35 | Where model-specific AI-BOM Drift indicates a critical unauthorized model version, the CAIC-A6 emergency trigger SHALL be available (§32.1). |
## 52. Prohibited Model Registry Anti-Patterns
| Anti-Pattern | Status |
| --- | --- |
| Unregistered Model | PROHIBITED |
| Non-ACTIVE Execution | PROHIBITED |
| Version Reuse | PROHIBITED |
| Capability Blindness | PROHIBITED |
| Autonomy Ceiling Bypass | PROHIBITED |
| Registry Without Enforcement | PROHIBITED |
| Registry Without Required Approval | PROHIBITED |
| Historical Destruction | PROHIBITED |
| Shadow AI Tolerance | PROHIBITED |
| Silent Capability Drift Ignored | PROHIBITED |
| Missing Behavioral Fingerprint for applicable HIGH/CRITICAL systems | PROHIBITED |
| Automatic provider upgrade where material | PROHIBITED |
| Fallback Authorization Inheritance | PROHIBITED |
| Registry Integrity Failure treated as valid | PROHIBITED |
| Expired approval treated as current | PROHIBITED |
| Model identity based only on public model name where exact identity is required | PROHIBITED |
| Model router bypassing Registry | PROHIBITED |
| Unregistered auxiliary security model where materially security-relevant | PROHIBITED |
| AI model approving itself | PROHIBITED |
| Parallel Silent Capability Drift definition (outside CAIC-A2 §26) | PROHIBITED |
| Treating Behavioral Fingerprint as equivalent to or a substitute for CAIC-A27 §16 Level 3 Runtime Attestation | PROHIBITED |
| Treating the AI-BOM and Model Registry as one record or requiring an unsupported shared primary key between them | PROHIBITED |
| Treating Registry compromise as proof that every governed model artifact is COMPROMISED, or continuing to trust unverified Registry records | PROHIBITED |
| Fingerprint mismatch workflow abbreviated without REASSESS completion | PROHIBITED |
| Material model/artifact/provider version change accepted under the previous registry identity by updating only the Behavioral Fingerprint baseline | PROHIBITED |
| Model-specific AI-BOM Drift indicating critical unauthorized model version ignored without CAIC-A6 trigger consideration (§32.1) | PROHIBITED |
## 53. Validation Requirements
CAIC-A32 SHALL be validated through CAIC-A4.

Minimum validation SHALL include:

- production model without registry record → BLOCK;

- exact version mismatch → BLOCK;

- PENDING_APPROVAL model → BLOCK;

- ACTIVE model with invalid integrity → BLOCK;

- SUSPENDED model → BLOCK;

- DECOMMISSIONED model → BLOCK;

- expired approval → BLOCK/REVIEW;

- missing validation evidence → BLOCK/REVIEW;

- autonomy above registered ceiling → BLOCK;

- capability change → REASSESS;

- provider material update → REVIEW;

- Behavioral Fingerprint mismatch → full §27.1 workflow;

- model artifact digest mismatch → BLOCK;

- unauthorized model routing → BLOCK;

- unauthorized fallback model → BLOCK;

- model composition containing unregistered model → BLOCK;

- auxiliary security model without governance → REVIEW/BLOCK as applicable;

- Shadow AI detection → governance response;

- Registry history deletion attempt → BLOCK/AUDIT;

- Registry integrity failure → fail-secure;

- Registry unavailable → predefined restricted state;

- tenant-restricted model used by another tenant → BLOCK;

- sovereignty-restricted model used outside authorized scope → BLOCK;

- model version upgrade without revalidation → BLOCK;

- model suspension followed by unauthorized reactivation → BLOCK;

- supply-chain compromise → trust invalidation;

- governance feedback affecting risk → reassessment;

- changed model autonomy → approval review;

- changed model capabilities → validation;

- model decommissioning → execution revocation;

- Behavioral Fingerprint alone presented as satisfying CAIC-A27 §16 Level 3 → BLOCK/REVIEW until separate Runtime Attestation is verified;

- Model version change → all ten steps of §41 recorded;

- Model Registry compromise → Registry authority invalidated; affected/unverified records blocked pending independent verification; individual artifact marked COMPROMISED only on confirmed artifact compromise per CAIC-A31 §5.3;

- Fingerprint mismatch → full §27.1 workflow with REASSESS completed before reactivation; material model/artifact/provider version change → new registry record and full §41 workflow before ACTIVE;

- Silent Capability Drift → CAIC-A2 §26 definition + CAIC-A21 §10 detection + CAIC-A13 lifecycle review + §24 model-specific consequences;

- AI-BOM and Model Registry not maintained as distinct linked governance layers per CAIC-A8 §8.1 and §32 → FAIL conformance;

- Model Status / Deployment State incompatibility under the CAIC-A8 §15.1.1 matrix → governance finding under CAIC-A5 (per §12);

- Model-specific AI-BOM Drift indicating critical unauthorized model version → CAIC-A6 MAY be invoked (§32.1); detected via CAIC-A21 / CAIC-A14; recorded in CAIC-A10.

## 54. Minimum Conformance
A CAIC implementation claiming CAIC-A32 conformance SHALL:

- maintain a Model Registry;

- maintain the Model Registry as a distinct governance layer linked from the AI-BOM record by model_record_id, consistent with CAIC-A8 §8.1 (§32);

- uniquely identify material model versions;

- maintain model provenance;

- bind applicable artifacts to registry records with Trust State per CAIC-A31 §5;

- maintain Model Status independently from Deployment State and evaluate their combinations using the CAIC-A8 §15.1.1 compatibility matrix;

- require ACTIVE status for applicable production use;

- maintain capability profiles;

- maintain autonomy ceilings;

- link models to Risk Classification;

- maintain validation evidence;

- support model integrity verification;

- support suspension;

- support revocation/decommissioning;

- preserve historical records;

- detect or support detection of material provider changes;

- support Behavioral Fingerprint as a model-behavior monitoring control for applicable HIGH/CRITICAL systems (§25); satisfy CAIC-A27 §16 Runtime Attestation separately wherever required;

- implement the full Fingerprint Mismatch workflow (§27.1);

- follow the ten-step Model Version Change sequence (§41);

- prevent unauthorized model execution;

- prevent unauthorized version substitution;

- prevent unauthorized fallback;

- integrate with AI-BOM;

- integrate with supply-chain controls;

- integrate with runtime enforcement;

- maintain audit records;

- support governance feedback;

- support tenant and sovereignty restrictions where applicable;

- treat Registry compromise as invalidating the Registry as a trusted authorization source and independently verify affected or unverified records before use (§44);

- reference the Silent Capability Drift definition in CAIC-A2 §26 and detection implementation in CAIC-A21 §10 (§24);

- support the CAIC-A6 emergency trigger for model-specific AI-BOM Drift (§32.1);

- pass applicable CAIC-A4 validation scenarios.

Failure of a mandatory control SHALL result in NON_COMPLIANT unless an explicitly applicable CAIC exception mechanism permits otherwise.
