# CAIC-AG1 — Agent Governance & Lifecycle
Document: CAIC-AG1 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A8, A11, A12, A13, A14

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

CAIC-AG1 defines agent-specific governance: Agent Registry, Agent BOM, lifecycle states, approval, sponsor accountability, Shadow Agent, discovery, catalog, skills repository, staging validation and decommissioning.

## 2. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** all

A8, A11, A12, A13 and A14 remain authoritative. AG1 adds agent-specific objects and requirements; it does not introduce a second lifecycle model.

## 3. Agent Registry
> **Requirement level:** **MUST** · **Applies to:** all

Every production agent **SHALL** have a record in the Agent Registry.

For this profile, a production agent is an agent deployed, enabled or otherwise authorized to perform production activity within the organization's operational scope. Production activity means execution that can access production data or resources, use production credentials or permissions, invoke production tools or services, or cause an external or otherwise consequential effect on behalf of the organization.

An agent does not become a production agent solely because its artifact, source code or configuration exists. An agent operating only in a genuinely isolated development, staging or other non-production environment is not a production agent for this definition, provided that the environment prevents access to production credentials, protected production resources and production effect paths.

Where an agent can cross from a non-production environment into production scope, the production-agent requirements **SHALL** apply before that access or activity is enabled.

Mandatory fields:

agent_id, agent_class, agent_version, agent_artifact_digest;

owner and sponsor (**AG1 §7**);

agent_bom_ref, identity_ref;

capability_manifest_ref — required for AG-C2+ under AG2 §2;
  for AG-C1, NOT_APPLICABLE with reason, unless the agent
  voluntarily maintains a Capability Manifest, in which case
  the reference SHALL be recorded.

orchestration_ref, agent_map_ref, memory_profile_ref, tool_scope_ref — where the corresponding component exists or applies;

approval_ref, risk_class, autonomy_ceiling;

lifecycle_state (as defined by A13), attestation_state;

approval_status and discoverability_status, maintained as separate governance fields under §3.1; the fields are mandatory for all production-agent records, while the additional status workflow and discoverability controls in §3.1 apply to AG-C2+;

source_platform, import_provenance;

dependencies, last_activity;

staging_quality_score — required for AG-C2+; not applicable to AG-C1 unless separately required by A12;

validated_use_case_ref — required for every production agent before transition to ACTIVE; for AG-C1 it may reference a proportionate, auditable use-case record and does not imply a staging quality score;

semantic_contract_ref (**AG10 §13.1**), where a Semantic Contract applies;

discovery_method (registered vs discovered);

runtime_instance_refs and credential_set_refs, where available, to link changing deployments and credentials to the stable agent identity;

execution_context_refs and process_binding_evidence_refs, where local execution applies, to link each execution to its specific CAIC-A23 execution binding and verifiable process/workload attribution (**AG1 §10.4**).

For all conditional fields in this section, the values NOT_PRESENT, NOT_APPLICABLE and UNKNOWN **SHALL** have the meanings defined in §5; an applicable mandatory field that is NOT_PRESENT or UNKNOWN **SHALL** fail the relevant conformity check closed. UNKNOWN **SHALL NOT** be interpreted as evidence of absence for any conditional field.

The Registry **SHALL** preserve the history of material field changes and the source/evidence for each update.

Each material revision of an Agent Registry record **SHALL** be versioned. The version history **SHALL** make it possible to determine, for each revision: the record version; the effective timestamp; the fields changed; the initiating actor or authorized change actor; the reason or basis for the change; and the source and related evidence supporting it. A revision **SHALL NOT** erase or silently replace the prior version.

The Registry does not replace the A8 AI-BOM; it is the agent-specific governance layer.

### 3.1 Approval and Discoverability Status
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The approval_status and discoverability_status fields **SHALL** be present in every production-agent record, as required by §3. Approval and discoverability **SHALL** be recorded as governance statuses, not as lifecycle states. For AG-C2+, the Registry **SHALL** apply the status values and governance controls defined in this section. For AG-C1, the fields **SHALL** reflect the approval and discoverability requirements actually applicable under A12 and the organization's governance policy; this section does not independently impose the AG-C2+ discoverability workflow on AG-C1.

For AG-C2+, at minimum, approval_status **SHALL** distinguish PENDING, APPROVED, REJECTED, EXPIRED and REVOKED; discoverability_status **SHALL** distinguish HIDDEN and DISCOVERABLE. Implementations **MAY** use equivalent identifiers if their meanings and transitions are documented.

A resource **SHALL NOT** be made discoverable to other teams before the required approval is valid and the resource has passed applicable staging validation. Approval **SHALL** be attributable, version-bound and auditable. A change in approval or discoverability status **SHALL NOT** silently change the A13 lifecycle_state.

### 3.2 Governed Catalog
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

The Registry **SHALL** include a governed catalog — a curated collection of approved agents with explicit approval status. The catalog differs from the full inventory: only staging-validated agents enter it.

### 3.3 Agent Hub
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

A centralised Agent Hub **SHOULD** be provided: a workspace where authorised users can discover, use and request creation of approved agents. The Hub **SHALL** preserve IT control over access to models, data and lifecycle.

### 3.4 GenAI Registry (Strategic Layer)
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

AG1 **SHOULD** distinguish the operational Agent Registry (technical inventory) from a GenAI Registry (strategic view of use cases: business value, risk, approval status). Where both layers are maintained, they **SHALL** be consistent but not duplicate each other.

### 3.5 Stable Agent Identity Across Deployments
> **Requirement level:** **MUST** · **Applies to:** all

The Registry **SHALL** maintain a stable logical agent_id across credential rotation, runtime restart, redeployment and replacement of runtime instances, provided the governed agent identity and approval scope have not been replaced.

Runtime instances, deployment revisions, artifact digests and credential sets **SHALL** be recorded as versioned or time-bounded references linked to agent_id. Credential rotation or runtime-instance replacement **SHALL NOT**, by itself, create a new agent identity or erase historical attribution.

A change that establishes a distinct agent principal **SHALL** receive a distinct agent_id and **SHALL** be linked to its predecessor where applicable. Identity replacement **SHALL** trigger the applicable identity review and reassessment under AG3 and A13.

## 4. Multi-Source Registry Sync
### 4.1 General Sync
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The Registry **SHALL** support synchronisation from multiple sources:

API/SDK registration;

discovery from runtime environments;

discovery from endpoint devices;

discovery from cloud providers;

discovery from third-party agent platforms;

discovery from orchestration layers.

Synchronisation **SHALL** be attributable, preserve record provenance, not overwrite approved records without governance review, and generate AGENT_DISCOVERED_VIA_SYNC.

Where multiple sources can provide or update the same Registry field, the organization **SHALL** designate the authoritative source for that field or define an authorized resolution process. Source authority **SHALL** be explicit and attributable; it **SHALL NOT** be inferred solely from arrival order or timestamp.

Where sources provide conflicting values, the Registry **SHALL** preserve the conflicting values and their provenance as an unresolved conflict until an authorized resolution is recorded. An unresolved conflict **SHALL NOT** be silently resolved by overwriting an existing value.

Synchronisation **SHALL** account for source version and observation or effective time where available. A stale, delayed or out-of-order update **SHALL NOT** overwrite a more current accepted value solely because it arrived later. Where freshness or ordering cannot be established reliably, the update **SHALL** be retained as an unresolved conflict or otherwise prevented from changing the accepted value until reviewed through the authorized resolution process.

### 4.2 OpenTelemetry-Based Cross-Platform Discovery
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The Registry **SHALL** support discovery via OpenTelemetry (or an equivalent vendor-neutral protocol) in addition to native connectors. Discovery **SHALL** cover agents built on external platforms without requiring migration.

### 4.3 Cross-Platform Import with Provenance
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Import of external agents **SHALL** preserve native identity, provenance and source platform. An imported agent **SHALL** be a first-class citizen: policies apply equally as for native agents.

### 4.4 Continuous Auto-Sync
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

Synchronisation **SHOULD** be continuous (real-time or near-real-time), rather than relying only on manual import. Incremental sync **SHALL** preserve provenance and conflict detection.

### 4.5 Semantic Discoverability
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

The Registry **SHOULD** support semantic search by use-case description, not only keyword search by name. This **SHOULD** reduce duplicate agent creation.

## 5. Agent BOM
> **Requirement level:** **MUST** · **Applies to:** all

The Agent BOM **SHALL** include applicable components and dependencies. For each component category, it **SHALL** distinguish PRESENT, NOT_PRESENT, NOT_APPLICABLE and UNKNOWN. NOT_APPLICABLE **SHALL** include a reason; NOT_PRESENT means the component is confirmed absent; UNKNOWN means its presence or state has not been established. UNKNOWN **SHALL NOT** satisfy a mandatory verification requirement.

The Agent BOM **SHALL** include:

agent artifact and digest;

runtime;

models from A32;

tools/MCP from A17;

memory stores (AG5);

delegation configuration;

prompt/instruction artifacts (versioned);

semantic contract (**AG10 §13.1**);

skills repository reference;

tool contract reference;

trusted artifact verification reference;

dependencies.

The Agent BOM **SHALL** reference A8 and A31 and **SHALL NOT** duplicate them.

### 5.1 Skills Repository
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

A centralised skills repository **SHALL** be provided: versioned, reviewed, signed. Each skill **SHALL** have provenance and an approval record. Unsigned or unreviewed skills **SHALL NOT** be available to production agents.

### 5.2 Trusted Artifact Verification
> **Requirement level:** **MUST** · **Applies to:** all

Before production deployment the agent artifact **SHALL** pass trusted artifact verification (binary authorization or equivalent): only verified artifacts **SHALL** reach production.

### 5.3 Tool Contract as First-Class Artifact
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

The Registry **SHALL** require a Tool Contract — a framework-neutral description of the resources that the agent's tools actually access. The Tool Contract is used in Contract Check (**AG2 §7.2**) to detect mismatches.

## 6. Lifecycle State Integration
> **Requirement level:** **MUST** · **Applies to:** all

A13 is the sole authoritative source for lifecycle states, permitted transitions, transition conditions and lifecycle semantics. AG1 **SHALL NOT** define a parallel lifecycle state machine or redefine A13 states.

The Registry **SHALL** record lifecycle_state using the A13 model. AG1-specific conditions such as staging validation, approval, discoverability, dormancy, orphaning and incident quarantine **SHALL** be represented using the applicable A13 state, governance status or separately identified condition/event, as applicable. Lifecycle states are defined by A13. Separately identified conditions/events **SHALL** be defined in the applicable AG protocol (which may be this profile or another AG protocol). They **SHALL NOT** be introduced as additional lifecycle states unless A13 explicitly recognizes them.

Decommissioning of an individual agent under §12 **SHALL** apply to that agent and its associated execution, identity, credential and effect paths. It **SHALL NOT**, by itself, place the containing AI system into DECOMMISSIONING or PERMANENT_EXIT, revoke the AI system's Approval Package, or terminate the operation of other agents. Any lifecycle transition of the containing AI system **SHALL** remain subject to CAIC-A13 and the authority defined therein.

SUSPENDED and DEGRADED **SHALL** follow the authoritative definitions and transition rules of A13. QUARANTINED is a containment condition under AG8 §12 and **SHALL** be recorded separately from lifecycle_state; it is not an A13 lifecycle state. DORMANT and ORPHANED are governance conditions detected under §§12.1 and 12.4; they **SHALL NOT** create an alternative lifecycle model.

Every lifecycle transition **SHALL** generate an A10 audit event. Transitions **SHALL** be attributable to an authorized identity or an authorized automated rule and **SHALL** comply with A13.

## 7. Sponsor Accountability
> **Requirement level:** **MUST** · **Applies to:** all

Every production agent **SHALL** have a Sponsor — an accountable human role distinct from the technical owner. Where the organization does not use a role formally named Sponsor, it **MAY** designate an accountable human owner as the Sponsor-equivalent. That designation **SHALL** be explicit, attributable and recorded; the designated person **SHALL** assume all responsibilities and approval/escalation obligations assigned to the Sponsor by this profile. The alternative title **SHALL NOT** create a reduced accountability standard.

The Sponsor **SHALL**:

carry accountability for the agent lifecycle;

confirm access reviews;

initiate reassessment on material change;

participate in approval (A12);

be available for escalation (AG8);

confirm the validated use case;

review dormant and orphaned agent notifications (**AG1 §12.1**, §12.4);

review Semantic Intent Verification escalations (**AG10 §13.1**);

review oversight tampering and control degradation notifications (**AG6 §12.11**, **AG7 §20.1**).

### 7.1 Validated Use Case
> **Requirement level:** **MUST** · **Applies to:** all

Before an agent transitions to ACTIVE, the Sponsor **SHALL** confirm a validated use case: purpose, expected impact, data scope, and business acceptance of the intended use and its expected impact within the Sponsor's assigned authority. This confirmation **SHALL NOT** constitute approval of the CAIC Risk Classification, acceptance or waiver of risks reserved to the AISO or another authorized governance authority, satisfaction of a mandatory CAIC control, or authorization for Active Operation. Risk Classification approval SHALL remain with the AISO as defined by CAIC-A11 and CAIC-A7. Admission to Active Operation **SHALL** remain subject to the applicable CAIC-A12 approval gates and explicit authorization by the responsible human authority. An agent without a validated use case **SHALL NOT** receive production approval or enter production-active operation; its approval_status **SHALL** remain pending (or the equivalent non-approved status defined by the implementation).

### 7.2 Unsponsored Agents
> **Requirement level:** **MUST** · **Applies to:** all

For unsponsored agents:

status **SHALL** be UNSPONSORED;

production execution **SHALL** be blocked;

event AGENT_UNSPONSORED **SHALL** be generated.

The Sponsor does not replace AISO (A11); it complements accountability at the agent level.

## 8. Condition-Based Lifecycle Automation
> **Requirement level:** **SHOULD** · **Applies to:** AG-C2+ (lifecycle automation where adopted)
> **Requirement level:** **MUST** · **Applies to:** AG-C3+ (Lifecycle Automation Engine capability and approval-gating controls)

For AG-C3+, a Lifecycle Automation Engine capability **SHALL** be provided in accordance with CAIC-AG Blueprint §5.19. This requirement establishes the availability of the governed lifecycle-automation capability; it does not make every listed automated response mandatory. Individual capabilities **SHALL** retain the requirement levels and applicability defined in this section and Blueprint §5.19.

For AG-C2+, condition-based lifecycle automation **SHOULD** be implemented. Where implemented, automation rules **SHALL** be versioned, attributable, auditable and evidence-preserving. The following automated responses **SHOULD** be supported:

auto-expire on validity expiry;

auto-suspend on failed attestation;

auto-quarantine on incident trigger;

auto-block on policy violation threshold;

auto-suspend on OVERSIGHT_TAMPERING_ATTEMPT or CONTROL_TAMPERED incident (**AG8 §9**);

auto-decommission on retention expiry and non-use;

approval-gated deactivation for Class ≥ AG-C3.

For AG-C3+, approval-gating controls **SHALL** be mandatory: automation **SHALL NOT** bypass a required A12 approval or perform a transition that requires human authorization without that approval. Each automated action **SHALL** generate an event and preserve evidence through A10.

Automation rules, where deployed, **SHALL** be versioned and **SHALL** record the triggering condition, rule version, acting service identity, outcome and evidence reference.

Automation **SHALL NOT** perform decommissioning without the final audit required by §12.

## 9. Approval
> **Requirement level:** **MUST** · **Applies to:** all

Approval (A12) **SHALL** be bound to: Agent Class and Agent BOM; and each Capability Manifest (AG2), tool scope (AG6), memory profile (AG5), Agent Map (AG0), and Semantic Contract (**AG10 §13.1**) that is required or maintained for the agent under AG0 and the owning AG protocol.

Where a listed object is not applicable, the Agent Registry **SHALL** record NOT_APPLICABLE with a reason. An object maintained voluntarily **SHALL** be included in the approval binding even where it is not mandatory for the agent's class.

A SHOULD-level object that is applicable but not maintained **SHALL NOT** be classified as NOT_APPLICABLE solely because it was not adopted. Its absence **SHALL** be handled under the applicable gap/exception provisions.

An applicable MUST-level object that is not maintained is non-conformity; it **SHALL NOT** be recorded as NOT_APPLICABLE.

For each bound artifact or profile, the approval record **SHALL** identify its specific version or immutable digest. Agent Class is bound as a classified value and does not require a version or digest. A logical object reference alone **SHALL NOT** establish version binding for versioned artifacts or profiles.

Approval of one version/manifest **SHALL NOT** automatically extend to a materially changed version.

### 9.1 Staging Validation and Quality Score
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

Before production activation, AG-C2+ agents **SHALL** pass staging validation covering applicable functional, security and latency criteria in an appropriately isolated environment. The validation result **SHALL** include a transparent quality score, its scale, evaluation criteria, validation scope and timestamp.

A quality score **SHALL** be required for AG-C2+ and **SHALL** be bound to the validated agent version/configuration. An AG-C2+ agent without a valid score, or below the approved acceptance threshold, **SHALL NOT** receive production approval or enter production-active operation. The threshold and any permitted exceptions **SHALL** be defined by the applicable approval criteria (A12). A score change **SHALL** trigger reassessment only when it crosses the acceptance threshold or materially changes the readiness/risk assessment.

AG-C1 is not required by this section to produce a staging quality score. Other staging or approval requirements imposed by A12 remain applicable.

### 9.2 Curated Template Library
> **Requirement level:** **SHOULD** · **Applies to:** AG-C3+

A curated library of approved agent templates **SHOULD** be provided. Where provided, templates **SHALL** be reviewed, versioned and signed; unsigned templates **SHALL NOT** be available for production.

## 10. Shadow Agent and Discovery
> **Requirement level:** **MUST** · **Applies to:** all

A Shadow Agent is an agent that performs production activity while it is absent from the Agent Registry, or while it lacks the valid identity, attestation or lifecycle authorization required for that activity. Production activity performed without the lifecycle authorization required by A13 (including activity while SUSPENDED or otherwise not authorized for execution) **SHALL** be treated as unauthorized agent activity and reported under A14/AG8.

A registered agent record in SUSPENDED, DEGRADED or another non-active lifecycle state does not, by its existence alone, constitute a Shadow Agent if the agent is not performing unauthorized production activity. The existence of a QUARANTINED containment condition likewise does not, by itself, constitute a Shadow Agent. The control plane **SHALL** still detect and report any execution that violates the applicable lifecycle authorization or active containment restrictions under AG8.

AG1 requires:

discovery from runtime, endpoints, cloud and third-party platforms;

recording a discovered but not yet registered or authorized agent in the Agent Registry with the discovery classification UNREGISTERED_DISCOVERED. This classification **SHALL NOT** be represented as, or alter, the A13 lifecycle_state; it records discovery and pending governance disposition only and grants no execution authority;

governance review and completion of applicable identity, attestation, approval and lifecycle requirements before the agent may be admitted to ACTIVE;

creation and handling of a Shadow Agent finding under the canonical finding lifecycle in A14 §39, with the applicable agent-specific incident classification and response under AG8. An initial or unverified discovery signal **SHALL NOT**, by itself, be treated as confirmation of unauthorized agent activity or as a confirmed Shadow Agent finding. SHADOW_AGENT_DETECTED (A14 + AG8) **SHALL** be generated when the available evidence establishes the applicable unauthorized agent activity or status.

### 10.1 Out-of-Band Kernel Discovery
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Discovery **SHALL** include an out-of-band mechanism that operates independently of the gateway. Kernel-level signals (including TLS handshakes, library loads and MCP traffic) **MAY** be used as detection signals; individually, they **SHALL NOT** be treated as conclusive agent identity. Findings **SHALL** be correlated, where technically available, with workload identity, process/container or endpoint attribution, runtime context and observed activity before an agent record is created or a Shadow Agent finding is confirmed. Discovery **SHALL** be capable of identifying agent activity that bypasses the gateway.

### 10.2 Endpoint-Metadata Discovery
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

The Registry **SHALL** support automatic extraction of metadata from running MCP servers and agent endpoints, where those components are present (including capabilities, schemas and invocation methods). The Registry **SHALL** record when MCP or endpoint metadata is not applicable. Extracted metadata **SHALL** be validated and attributed to its source before it is relied upon for registration or governance decisions.

### 10.3 Local Endpoint Discovery
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Local endpoint discovery **SHALL** be supported.

### 10.4 Local Execution Context Attribution
> **Requirement level:** **MUST** · **Applies to:** AG-C2+ where an agent executes locally and can invoke tools, access protected resources, hold or obtain credentials, or initiate an external effect

For each in-scope local execution, the Agent Registry **SHALL** reference the specific execution context using the applicable CAIC-A23 execution binding and **SHALL** link it to the stable agent_id and the corresponding workload/agent identity under A24/A27, as applicable. The Registry **SHALL** distinguish separate execution contexts of the same agent; a stable agent_id **SHALL NOT** cause authority or trust to be inherited from another device, process, runtime instance, or execution context.

The association between the executing process/workload and agent_id plus execution context **SHALL** be verifiable through evidence produced by a source or mechanism outside the agent's control. A process name, hostname, IP address, agent-provided identifier, or self-reported metadata **SHALL NOT**, alone, establish that binding. The verification mechanism **SHALL** be appropriate to the deployment and threat model; this section does not impose a universal hardware-attestation requirement or a particular operating-system mechanism.

Where the process/workload binding cannot be verified, the Registry **SHALL** record the context as UNVERIFIED or UNKNOWN and preserve the reason and available evidence. The context **SHALL NOT** inherit permissions assigned to another execution context. Authorization consequences **SHALL** be determined under **AG6 §12.15** and the applicable Core requirements.

### 10.5 Discovery Source Provenance and Reliability
> **Requirement level:** **MUST** · **Applies to:** all discovery and synchronization findings

Each discovery finding **SHALL** record, where available, the source type and identity, collection method, observation time, integrity/provenance information, and validation or trust status. The Registry **SHALL** distinguish agent/self-reported registration from independently observed runtime, endpoint, host, network, platform, operator, or other discovery inputs. Sources **SHALL NOT** be assumed equally reliable merely because they are available to the Registry.

The implementation **SHALL** assess whether a source is authentic, sufficiently independent of the discovered agent, current, and protected against alteration by that agent before relying on it for identity binding, managed status, or authorization-related governance decisions. Agent self-report **MAY** provide supplementary metadata but **SHALL NOT**, by itself, establish process identity, execution-context binding, or trusted status. Unverified discovery **SHALL** remain distinguishable from verified identity and **SHALL NOT** silently promote an agent to ACTIVE or confer execution authority.

## 11. Managed Runtime Reference
> **Requirement level:** **SHOULD** · **Applies to:** AG-C5+

CAIC Agent Profile does not require a specific runtime. A runtime **SHOULD** be used that provides:

isolation (A40);

workload identity (A24);

attestation (A27);

execution limits (A18);

runtime enforcement (A16);

evidence generation (A10).

The runtime **MAY** be proprietary, platform-based or hybrid. Use of a managed runtime and the choice of runtime **SHOULD** be documented in the Approval Package. Where a specific runtime control is mandatory under the applicable Core protocol, risk classification or approval conditions, that control remains **MUST** and **SHALL** be evidenced; this **SHOULD**-level reference does not weaken it.

## 12. Decommissioning
> **Requirement level:** **MUST** · **Applies to:** all

Decommissioning **SHALL** include, for every applicable execution surface and resource:

termination and prevention of further execution;

revocation of all credentials and permissions associated with the agent (A30; see §12.2);

identity retirement or disabling (A24/A27), while preserving historical attribution;

disconnection or revocation of tool/MCP access, where used (AG6);

handling of agent memory and stored state in accordance with AG5 and applicable retention/legal-hold requirements;

Semantic Contract archival, where a Semantic Contract exists or applies (**AG10 §13.1**);

Agent Map update, where an Agent Map is required (AG0);

Agent BOM closure, including explicit disposition of applicable components;

final audit (A10);

cryptographic proof of non-execution (per §12.3 for AG-C3+).

A component or operation **SHALL** be marked NOT_APPLICABLE only when it is genuinely absent or outside the declared architecture and the reason is recorded. This **SHALL NOT** waive termination, credential revocation, identity retirement or verification of all actual execution surfaces and access paths.

Historical records **SHALL** be retained per retention requirements.

### 12.1 Dormant Agent Discovery
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The control plane **SHALL** automatically discover dormant agents — agents registered in the Agent Registry but with no recorded activity (last_activity) for a configurable threshold period.

For dormant detection, last_activity **SHALL** represent the most recent attributable production activity performed by or on behalf of the agent. It **SHALL** be updated by an actual authorized production execution or consequential production action attributable to the agent.

Health checks, heartbeat signals, registry synchronization, metadata refreshes, scheduled status polling and other control-plane maintenance signals **SHALL NOT**, by themselves, reset the dormant threshold. The source and timestamp of the activity used to update last_activity **SHALL** be recorded or traceable to retained evidence. Where production activity cannot be reliably established, an unverified signal **SHALL NOT** be treated as proof of activity.

The threshold **SHALL** be defined per Agent Class:

| Agent Class | Dormant threshold (baseline) |
| --- | --- |
| AG-C1 | 90 days |
| AG-C2 | 60 days |
| AG-C3 | 45 days |
| AG-C4 | 30 days |
| AG-C5 | 30 days |
| AG-C6 | 14 days |
| AG-C7 | 7 days |
The thresholds listed for AG-C4 through AG-C7 define the mandatory baseline for this section. The AG-C1 through AG-C3 values are reference values only; they do not extend the mandatory dormant-agent discovery requirement beyond AG-C4+. An organization **MAY** voluntarily apply dormant-agent discovery to AG-C1 through AG-C3, but doing so does not change the applicability of this section.

Discovery **SHALL** produce event DORMANT_AGENT_DETECTED and **SHALL** notify the Sponsor and AISO.

Dormant status **SHALL NOT** automatically mean decommissioning; it means the agent enters governance review (**AG1 §13**). Dormant agent reactivation **SHALL** count as a material change.

### 12.2 Forced Credential Revocation on Decommission
> **Requirement level:** **MUST** · **Applies to:** all

Upon decommission, the implementation **SHALL** revoke every credential, permission grant and active authorization associated with the agent that exists or was issued for its use, including where applicable:

agent identity credentials (**AG3 §4**);

execution role permissions (**AG3 §4.3**);

delegated credentials held by sub-agents (**AG3 §6**);

task-scoped credentials (**AG3 §6.3**);

MCP session tokens (**AG6 §6**);

network credentials (A30);

credentials obtained via credential brokering (**AG3 §4.7**).

The list is illustrative, not exhaustive. Implementations **SHALL** identify and revoke all credential types actually used, including equivalent or vendor-specific credentials. A type that was never issued or used **MAY** be recorded as NOT_PRESENT; it **SHALL NOT** be silently omitted.

Revocation **SHALL** be verified, not merely issued. Verification **SHALL** confirm that the credential cannot be used for any subsequent action.

### 12.3 Cryptographic Proof of Non-Execution
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

Decommissioning **SHALL** produce a cryptographic proof of non-execution — an evidence artifact that proves, after decommission, that the agent:

cannot authenticate (identity revoked);

cannot obtain new credentials (broker revoked);

cannot invoke tools/MCP (sessions terminated, allowlist removed);

cannot execute code through any execution surface available to the agent (for example, a sandbox, worker, container, endpoint or remote execution service is disabled, terminated or otherwise rendered inaccessible);

cannot resume from any checkpoint or persisted execution state, where such capability exists (handled under AG5 and applicable retention/legal-hold requirements);

cannot be re-activated without a new approval (A12).

The proof **SHALL** also establish bounded closure of asynchronous execution and effect paths attributable to the decommissioned agent. The organization **SHALL** identify, within the declared architecture, all applicable authority carriers and effect sinks that may outlive the initiating process, including delegated tasks, queues, scheduled work, retries, callbacks, webhooks, reservations, provider-side operations and derived or brokered credentials. The inventory **SHALL** identify the relevant execution/effect sinks and the evidence source used to verify each one.

For each applicable effect sink, the organization **SHALL** enforce a fence that prevents further protected acceptance under the retired agent authority. Every operation accepted before the applicable fence **SHALL** be accounted for as one of the following: terminally completed; verifiably cancelled, rejected or otherwise closed; or explicitly rebound to a current, independently sufficient authority through a new, attributable authorization decision. A mere transfer, retry or continuation **SHALL NOT** be treated as an independent authorization.

Cancellation, local process termination or credential revocation alone **SHALL NOT** constitute proof that asynchronous paths are closed. Missing, inaccessible or opaque applicable sinks; incomplete path inventory; or missing, conflicting or unverifiable closure evidence **SHALL** result in an INDETERMINATE outcome, not a successful proof. Decommissioning **SHALL NOT** be reported complete while an applicable path remains INDETERMINATE.

The proof **SHALL** state its scope, including the declared architecture, inventoried carriers and sinks, enforcement configuration and evidence time. It establishes closure only within that stated scope; it **SHALL NOT** be represented as proof of global system inactivity, rollback of already committed effects or completion of the associated business operation.

The proof **SHALL** be cryptographically signed and attributable to the producing control or authorized evidence source for AG-C3+. For AG-C4+, the proof **SHALL** also be included in the Continuous Certification Record in accordance with AG9 §12. The AG-C4+ record-inclusion requirement does not defer or weaken the AG-C3+ signing requirement.

### 12.4 Orphaned Agent Detection
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

An orphaned agent is an agent whose Sponsor has left the organization or is no longer able to fulfil the assigned accountability, whose owner team no longer exists or cannot be identified, or whose approval has expired without renewal.

The control plane **SHALL** detect orphaned agents and **SHALL**:

block production execution immediately;

generate event ORPHANED_AGENT_DETECTED;

notify AISO;

record the condition, detection time, affected accountability or approval reference, and supporting evidence;

initiate decommissioning under §12 if a valid Sponsor is not reassigned within the applicable reassignment threshold.

The organization **SHALL** define and document the reassignment threshold in its governance policy. The threshold **SHALL** be established before it is needed, be appropriate to the Agent Class and risk, and specify when the reassignment period starts and expires. The threshold **SHALL NOT** delay the immediate production execution block.

A reassignment **SHALL** be explicit, attributable and recorded in the Agent Registry. The replacement Sponsor **SHALL** accept the responsibilities under §7. Reassignment **SHALL** be subject to applicable approval and lifecycle requirements; it **SHALL NOT** restore production execution automatically.

If no valid Sponsor is reassigned within the threshold, decommissioning **SHALL** be initiated under §12. The detection, blocking, notification, reassignment or decommissioning outcome **SHALL** be auditable.

## 13. Material Change Triggers
> **Requirement level:** **MUST** · **Applies to:** all

Reassessment **SHALL** be required when a change materially affects the agent's approved identity, capabilities, authority, risk, control effectiveness, intended use or deployment scope. The triggers below identify presumptive material changes; a change that demonstrably does not affect the agent **SHALL** be recorded with its impact assessment and does not, by itself, require full reassessment. The triggers are grouped by category; a single change may trigger multiple categories.

### 13.1 Agent Definition
Agent Class change;

Capability Manifest change (AG2);

tool scope change (AG6);

delegation scope change (AG3/AG4);

memory profile change (AG5);

model change (A32);

autonomy ceiling change (A2);

Sponsor change;

owner change;

Agent Map structure change;

skills repository contents change;

curated template library change;

staging quality score falling below its approved threshold or changing materially enough to affect readiness, risk or approval;

validated use case change.

### 13.2 Security & Control
Semantic Contract change (**AG10 §13.1**);

prompt version change (**AG10 §6**), if P-C3/P-C4;

policy version change (A3/A28) affecting the agent;

tenant-wide MCP allowlist change (**AG6 §3**), only where the change affects this agent's available tools, permissions, data access or execution path;

enforcement configuration change (**AG2 §2**, **AG6 §12**);

isolation profile change (A40);

network profile change (A41);

identity architecture change (AG3, A24, A27);

attestation level change (**AG3 §5**).

### 13.3 Incident & Control Degradation
oversight tampering incident (OVERSIGHT_TAMPERING, **AG8 §9**);

control degradation incident (CONTROL_DEGRADED or CONTROL_TAMPERED, **AG7 §20.1**);

significant security incident (A35, AG8);

repeated semantic intent mismatch (**AG10 §13.1**).

### 13.4 Reactivation Events
reactivation of a dormant agent (§12.1);

reactivation of an orphaned agent (§12.4);

reactivation after a SUSPENDED lifecycle state (**AG8 §16**);

completion of authorized quarantine recovery and revocation of the QUARANTINED containment condition (**AG8 §16**).

### 13.5 Deployment
runtime placement change (**AG0 §14.2**), sovereign deployments;

cross-cloud propagation change (**AG8 §8**);

Extended Profile applicability change (AG-Extended §2).

A material change **SHALL** initiate a lifecycle review (**AG1 §13**). The scope of reassessment **MAY** be limited to the affected categories if permitted by the lifecycle/profile, but the agent **SHALL NOT** operate under the obsolete assessment for a materially changed state.

## 14. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | Each production agent **SHALL** be in the Agent Registry. | all |
| 2 | ACTIVE **SHALL** require valid approval and Sponsor; a valid staging quality score is additionally required for AG-C2+. | all |
| 3 | Agent BOM **SHALL** reference A8/A31, not duplicate. | all |
| 4 | Shadow Agent **SHALL** be considered unauthorised. | all |
| 5 | Multi-source sync **SHALL** be attributable. | AG-C4+ |
| 6 | Lifecycle automation **SHALL** be versioned and auditable. | AG-C2+ |
| 7 | Decommission **SHALL** include a final audit and cryptographic proof of non-execution. | all / AG-C3+ (proof) |
| 8 | Unsponsored agent **SHALL NOT** execute production actions. | all |
| 9 | Agent Map **SHALL** be updated on material change. | AG-C3+ |
| 10 | Material change **SHALL** require reassessment. | all |
| 11 | Discovery **SHALL** include out-of-band mechanism. | AG-C4+ |
| 12 | Skills **SHALL** be signed and reviewed before production use. | AG-C3+ |
| 13 | Artifact **SHALL** pass trusted artifact verification before production. | all |
| 14 | Dormant agents **SHALL** be discovered per class threshold. | AG-C4+ |
| 15 | Orphaned agents **SHALL** be detected and blocked. | AG-C3+ |
| 16 | Credential revocation on decommission **SHALL** be verified. | all |
| 17 | Semantic Contract **SHALL** be archived on decommission. | AG-C3+ (semantic-contract-applicable) |
| 18 | Oversight tampering incident **SHALL** trigger lifecycle review. | AG-C2+ |
| 19 | Control degradation incident **SHALL** trigger lifecycle review. | AG-C3+ |
## 15. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Production agent without Agent Registry | PROHIBITED | all |
| Agent BOM without artifact digest | PROHIBITED | all |
| Approval carried to a new version without reassessment | PROHIBITED | all |
| Quarantined agent still executing | PROHIBITED | all |
| Registry without multi-source reconciliation | PROHIBITED | AG-C4+ |
| Unsponsored production agent | PROHIBITED | all |
| Automation decommission without final audit | PROHIBITED | all |
| Silent discovery without governance review | PROHIBITED | all |
| Unsigned skill available to production | PROHIBITED | AG-C3+ |
| Unverified artifact reaching production | PROHIBITED | all |
| AG-C2+ agent entering production-active operation without a valid staging quality score | PROHIBITED | AG-C2+ |
| Decommissioning without verified credential revocation | PROHIBITED | all |
| Decommissioning without cryptographic proof | PROHIBITED | AG-C3+ |
| Dormant agent remaining undetected beyond threshold | PROHIBITED | AG-C4+ |
| Orphaned agent executing | PROHIBITED | AG-C3+ |
| Oversight tampering incident without lifecycle review | PROHIBITED | AG-C2+ |
| Control degradation incident without lifecycle review | PROHIBITED | AG-C3+ |
## 16. Requirement Level Summary (AG1)
| Section | Level | Applies To |
| --- | --- | --- |
| §3 Agent Registry | **MUST** | all |
| §3.1 Approval-gated discoverability | **MUST** | AG-C2+ |
| §3.2 Governed catalog | **MUST** | AG-C5+ |
| §3.3 Agent Hub | **SHOULD** | AG-C3+ |
| §3.4 GenAI Registry | **SHOULD** | AG-C3+ |
| §4.1 General sync | **MUST** | AG-C4+ |
| §4.2 OTel discovery | **MUST** | AG-C4+ |
| §4.3 Cross-platform import | **MUST** | AG-C4+ |
| §4.4 Continuous auto-sync | **SHOULD** | AG-C4+ |
| §4.5 Semantic discoverability | **SHOULD** | AG-C3+ |
| §5 Agent BOM | **MUST** | all |
| §5.1 Skills repository | **MUST** | AG-C3+ |
| §5.2 Trusted artifact verification | **MUST** | all |
| §5.3 Tool Contract | **MUST** | AG-C3+ |
| §6 Lifecycle states | **MUST** | all |
| §7 Sponsor accountability | **MUST** | all |
| §7.1 Validated use case | **MUST** | all |
| §7.2 Unsponsored agents | **MUST** | all |
| §8 Lifecycle automation | **SHOULD** (adoption AG-C2+) / **MUST** (Lifecycle Automation Engine capability and approval-gating controls AG-C3+) | per level |
| §9 Approval binding | **MUST** | all |
| §9.1 Staging validation and quality score | **MUST** | AG-C2+ |
| §9.2 Curated template library | **SHOULD** | AG-C3+ |
| §10 Shadow Agent | **MUST** | all |
| §10.1 Out-of-band kernel discovery | **MUST** | AG-C4+ |
| §10.2 Endpoint-metadata discovery | **MUST** | AG-C3+ |
| §10.3 Local endpoint discovery | **MUST** | AG-C4+ |
| §10.4 Local execution context attribution | **MUST** (where applicable) | AG-C2+ |
| §10.5 Discovery source provenance and reliability | **MUST** | all discovery findings |
| §11 Managed runtime reference | **SHOULD** | AG-C5+ |
| §12 Decommissioning | **MUST** | all |
| §12.1 Dormant agent discovery | **MUST** | AG-C4+ |
| §12.2 Forced credential revocation | **MUST** | all |
| §12.3 Cryptographic proof of non-execution | **MUST** | AG-C3+ |
| §12.4 Orphaned agent detection | **MUST** | AG-C3+ |
| §13 Material change triggers | **MUST** | all |
## 17. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** all

Every production agent **SHALL** be represented in the Agent Registry and governed under A13, A11 and A12. Missing registration, invalid identity or unauthorized production activity **SHALL** be handled as a Shadow Agent or unauthorized-activity finding under A14; a missing optional or conditionally applicable field **SHALL** be handled according to its applicability status and **SHALL NOT** automatically create a Shadow Agent finding. A decommissioned agent **SHALL** have verified revocation of all credentials actually used and, for AG-C3+, signed cryptographic evidence establishing that no execution or reactivation path remains within the declared architecture and the stated scope of the decommission proof, in accordance with §12.3. A material change affecting the approved state **SHALL** trigger reassessment before the changed state becomes effective. Where local execution is in scope under §10.4, each execution context **SHALL** remain separately attributable to the stable agent_id and its verifiable process/workload binding; authority **SHALL NOT** be inherited across contexts. Discovery provenance and source reliability **SHALL** be preserved under §10.5.

## 18. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG1 |
| Title | Agent Governance & Lifecycle |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A8, A11, A12, A13, A14 |
| Covers | Agent Registry, Agent BOM, lifecycle states, sponsor accountability, discovery, catalog, skills repository, staging validation, decommissioning, material change triggers |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
