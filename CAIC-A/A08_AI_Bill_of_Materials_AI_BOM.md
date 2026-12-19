# CAIC-A8 — AI Bill of Materials (AI-BOM)

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative requirements for the creation, maintenance, integrity and governance of an AI Bill of Materials (AI-BOM).
AI-BOM provides a machine-readable and auditable inventory of AI-related components that materially affect:
- AI capability;
- autonomy;
- policy;
- execution;
- data access;
- external communication;
- security;
- compliance;
- operational behavior.
The purpose of AI-BOM is to establish an authoritative answer to:
What AI components are actually present, what versions are deployed, how they are connected, who is responsible for them, and what governance state they currently have?
AI-BOM SHALL represent the actual system state, not merely the intended architecture.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.
| Term | Meaning |
| --- | --- |
| AI-BOM | The authoritative inventory of AI components maintained under this protocol. |
| Orchestration Map | The structured representation of orchestration relationships (§8.6). Authoritative definition: CAIC-A8 §8.6. |
| Model Registry Record | The model governance record defined in CAIC-A32 §11. |
| Component Identity | The artifact identity model defined in CAIC-A31 §6–11. |
| Shadow AI | Any category SA-1 through SA-7 defined in CAIC-A14 §7. |
| IDENTITY_UNRESOLVED | Component status indicating that identity cannot be established (§43). |
| Deployment State | The observed or intended deployment condition of a component in the AI-BOM (§15). |
| Non-Equivalence Invariants | The distinctions specified in §16, including that inventory presence does not establish approval or authorization. |

## 2. Scope

AI-BOM SHALL apply to AI systems within the scope of this standard where components can materially affect governance, security, autonomy, execution or compliance.
Depending on system architecture, AI-BOM MAY include:
- foundation models;
- fine-tuned models;
- model versions;
- AI agents;
- agent runtimes;
- MCP servers;
- tools;
- APIs;
- RAG systems;
- RAG sources;
- vector databases;
- embedding models;
- orchestration components;
- execution runtimes;
- AI-specific libraries;
- AI gateways;
- external AI services;
- policy components that directly determine AI execution;
- security components that materially constrain AI execution;
- other AI assets that materially affect the governed system.
The inventory SHALL be proportional to the system architecture. A component SHALL NOT be omitted merely because it is operated by a third party if it materially affects the CAIC-controlled system.

## 3. Architectural Role

CAIC-A8 is the CAIC authoritative inventory layer and provides inventory information to specialized governance and control protocols.
The relationship is a set of consumers and complementary responsibilities, not a mandatory sequential processing chain:
```text
CAIC-A8 (AI-BOM)
  ├── CAIC-A5  Compliance assessment and evidence
  ├── CAIC-A7  Risk classification and approved orchestration context
  ├── CAIC-A9  Security posture assessment
  ├── CAIC-A12 Approval Package and approval-scope assessment
  ├── CAIC-A13 Lifecycle governance and change reassessment
  ├── CAIC-A14 Shadow AI discovery and governance
  ├── CAIC-A15 Compliance Statement and evidence scope
  ├── CAIC-A16 Runtime Security Layer inventory and integrity checks
  ├── CAIC-A17 MCP Registry extension and MCP inventory
  ├── CAIC-A21 Runtime monitoring and inventory reconciliation
  ├── CAIC-A31 Supply-chain identity, provenance and integrity
  └── CAIC-A32 Model Registry and model lifecycle governance
```
- CAIC-A8 answers: "What AI components are actually present, and what is their recorded inventory and governance state?"
- CAIC-A5 uses AI-BOM as an input to applicable compliance assessment and evidence.
- CAIC-A7 uses inventory and the approved Orchestration Map as inputs to applicable risk classification; autonomy calculations remain governed by their authoritative protocols.
- CAIC-A9 uses inventory information to assess security posture.
- CAIC-A12 uses the current AI-BOM to assess consistency with approval scope.
- CAIC-A13 uses inventory consistency in lifecycle and change governance.
- CAIC-A14 uses inventory and discovery findings to govern Shadow AI.
- CAIC-A15 references the applicable AI-BOM version in compliance statements.
- CAIC-A16 performs applicable runtime inventory and integrity checks; it remains authoritative for runtime enforcement.
- CAIC-A17 defines the MCP-specific extension of the AI-BOM MCP record.
- CAIC-A21 uses inventory as context for runtime monitoring and reconciliation.
- CAIC-A31 governs component identity, provenance and supply-chain integrity.
- CAIC-A32 governs model registry records and model lifecycle approval.
These protocols may exchange information and trigger actions in accordance with their own requirements; the diagram does not prescribe a strict execution order.
CAIC-A8 does not replace the governance, assessment, authorization, or enforcement authority of any consuming protocol.

## 4. Fundamental Principles

The following principles SHALL apply:
1. Inventory Completeness — All material AI components must be represented.
2. Exact Identity — Components must be precisely identifiable by identity and version.
3. Current State — AI-BOM represents the actual inventory state, separately records component governance state, and retains the approved inventory baseline for comparison.
4. Historical Traceability — Previous AI-BOM states remain reconstructable.
5. No Silent Change — Material component changes require governance and inventory updates.
6. No Shadow AI — Material unauthorized components must not remain in production.
7. Inventory ≠ Authorization — AI-BOM does not itself grant execution authority.
8. Inventory ≠ Security — AI-BOM presence does not prove a component is secure.
9. Runtime Reconciliation — Approved inventory is reconciled against observed runtime state.
10. Dependency Visibility — Material dependencies are identifiable.
11. Ownership — Material components have an accountable owner or responsible authority.
12. Governance Integration — Material AI-BOM changes integrate with lifecycle, risk, approval and compliance processes.
13. Reference-Not-Restate — Where a term, object schema, or identity model is authoritatively defined in another CAIC protocol (CAIC-A31, CAIC-A32, CAIC-A14, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 5. AI-BOM as Governance Artifact

AI-BOM SHALL be both:
1. an operational inventory; and
2. a governance and audit artifact.
AI-BOM SHALL support:
- system inventory;
- change detection;
- dependency analysis;
- risk assessment;
- lifecycle governance;
- compliance evidence;
- Shadow AI detection;
- incident response;
- supply-chain analysis;
- authorization verification;
- forensic reconstruction.
CAIC-A5 SHALL use AI-BOM as compliance evidence where applicable.

## 6. Authoritative System Inventory

The AI-BOM SHALL represent all components actually deployed or otherwise materially available to the AI system, including components that are discovered but not approved, registered or authorized.
The following distinction SHALL apply:
Declared Architecture ≠ Actual Inventory (AI-BOM) ≠ Observed Runtime State
The AI-BOM SHALL preserve, as separately identifiable information:
- the actual inventory, including discovered or otherwise confirmed unauthorized components;
- the governance and authorization state recorded for each component; and
- the approved inventory baseline against which actual inventory is reconciled.
A component SHALL NOT be excluded from the actual inventory merely because it is absent from the approved baseline or lacks approval or authorization. Such a discrepancy SHALL be recorded as a governance finding and handled under the applicable protocols.

## 7. Minimum AI-BOM Content

Every AI-BOM record SHALL allow identification of, at minimum:
- WHAT — component identity and type;
- VERSION — exact component version or an explicit unresolved value;
- DEPLOYMENT STATE — the component's observed or intended deployment condition as defined in §15;
- GOVERNANCE REFERENCES — applicable references to the authoritative governance records and decisions concerning the component, as specified below;
- OWNER / RESPONSIBLE AUTHORITY.

GOVERNANCE REFERENCES SHALL preserve the following distinctions, where applicable:

- **Registration Reference** — identifies the authoritative registry record for the component, where registration is required or performed. The registry record and its current state SHALL remain authoritative under the protocol governing that registry. AI-BOM SHALL NOT define a generic registration status or independently determine registry status.
- **Approval Reference** — identifies the applicable approval decision or Approval Record, including its scope, validity period and current decision status, where approval is required. Approval requirements and approval authority SHALL remain governed by the applicable CAIC protocol.
- **Authorization Reference** — where required by an applicable protocol, identifies the correlation key or reference by which runtime authorization decisions involving this component can be located in the authoritative runtime authorization record. AI-BOM SHALL NOT store, summarize, or represent runtime authorization decisions themselves. A previously recorded authorization reference SHALL NOT be treated as evidence of current or future authorization for any action.

These references SHALL NOT be treated as interchangeable. The existence of a registry record, approval record or prior authorization decision SHALL NOT, by itself, establish that a component is currently authorized for a particular execution.

For material supply-chain components, the applicable Supply Chain Trust State SHALL be referenced in accordance with CAIC-A31 §5. AI-BOM SHALL NOT independently define or maintain a competing supply-chain Trust State model.

For controlled AI agents, identity, attestation and agent Trust State SHALL be referenced from the authoritative CAIC-A27 Agent Identity Record in accordance with §8.2. The CAIC-A27 agent Trust State SHALL NOT be conflated with the CAIC-A31 supply-chain Trust State.

The generic field name STATUS SHALL NOT be used without a defined meaning. Implementations MAY use specific field names for inventory references or projections, provided their semantics and authoritative source are documented and the distinctions above are preserved.

Where technically applicable, records SHOULD additionally contain:
- unique identifier;
- component type;
- supplier / provider;
- source;
- artifact reference;
- environment;
- deployment location;
- dependencies;
- parent component;
- child components;
- interfaces;
- capabilities;
- permissions;
- data access;
- network access;
- autonomy relevance;
- risk classification;
- validation status;
- integrity information;
- lifecycle state;
- effective date;
- expiration / reassessment date.

### 7.1 AI-BOM System and Tenant Scope

Each AI-BOM SHALL be explicitly associated with the AI System whose actual inventory it represents. The association SHALL use a stable and unambiguous system identifier.

Where the AI System operates within a tenant context, the AI-BOM SHALL identify the applicable tenant using the authoritative tenant identity established under CAIC-A29.

The system and tenant scope SHALL be preserved in AI-BOM records and in their corresponding snapshots. A missing, ambiguous, or unverifiable scope SHALL NOT be interpreted as global scope or as permission to associate the inventory with another system or tenant.

Where a material component is shared across multiple AI Systems or tenants, the inventory MAY be maintained in a centralized repository. Its canonical component identity MAY be represented once, provided that its association with each applicable AI System and tenant scope remains explicit, attributable, and independently distinguishable.

A shared component record SHALL NOT, by itself, merge the inventory, governance authority, ownership, authorization, or security context of the systems or tenants using that component.

Access to AI-BOM records, snapshots, and inventory views SHALL preserve the tenant isolation and access restrictions defined by CAIC-A29. Centralized storage SHALL NOT permit unauthorized cross-tenant visibility or access.

This section does not prescribe a separate AI-BOM repository for each tenant or AI System, nor a specific storage architecture.

## 8. AI-BOM Component Classes

AI-BOM SHALL support at least the following component classes.

### 8.1 Models

Where a component is a registered model, its record in AI-BOM SHALL reference the corresponding CAIC-A32 Model Registry Record by model_record_id rather than restating its fields.
The authoritative source for model fields (model_id, version, provider, artifact_digest, capability_profile, risk_class, allowed_autonomy_level, validation_evidence, approval_record, status) is CAIC-A32 §11.
AI-BOM SHALL additionally track only inventory-specific attributes not covered by CAIC-A32:
- deployment location;
- parent orchestrator (where applicable);
- AI-BOM-specific dependency links;
- inventory-level governance state references.
For production models, the exact version SHALL be identifiable via the referenced A32 record.

### 8.2 AI Agents

Where AI agents exist, AI-BOM SHALL identify:
- agent identifier;
- agent version;
- agent class;
- runtime;
- owner;
- allowed autonomy;
- tool permissions;
- data permissions;
- parent / orchestrator where applicable;
- deployment state;
- approval state;
- reference to the corresponding Agent Identity Record under CAIC-A27 §6, where the agent is subject to CAIC-A27.

For controlled agents, AI-BOM SHALL reference the authoritative CAIC-A27 Agent Identity Record and, where applicable, the separate authoritative Attestation Record and Trust Assessment Record.

AI-BOM MAY maintain inventory projections of the following four Agent Identity dimensions:
1. Agent Identity Lifecycle;
2. Agent Identity Conditions;
3. Attestation State;
4. Agent Trust State.

Any such projection SHALL identify its authoritative source and SHALL be traceable to the corresponding authoritative record. It SHALL NOT create an independent state authority, redefine the state semantics, or be treated as the current authoritative state merely because it appears in the AI-BOM.

CAIC-A27 remains authoritative for Agent Identity Lifecycle and Conditions, Attestation State requirements, and Agent Trust State requirements. The relevant Attestation Authority and Trust Authority remain authoritative for their respective records and decisions.

AI-BOM remains authoritative for inventory-specific attributes, including ownership, allowed autonomy, tool permissions, data permissions, deployment state, and approval-state references.

Agent Identity, Workload Identity, Attestation, and Trust SHALL NOT be collapsed into one generic AI-BOM status field. Agent capabilities SHALL NOT be inferred solely from their names.

### 8.3 MCP Servers

Where MCP is used, AI-BOM SHALL identify:
- MCP server identifier;
- version;
- provider;
- endpoint or deployment reference;
- available capabilities;
- authorized tools;
- supply-chain Trust State reference, where the MCP server is a material supply-chain component, sourced from CAIC-A31 §5;
- deployment state;
- owner;
- applicable registration and approval references.

The referenced Trust State SHALL remain authoritative under CAIC-A31 §5 and SHALL NOT be independently redefined or maintained by AI-BOM or the MCP Registry.

Where the MCP server is subject to a separate registration or approval process, AI-BOM SHALL reference the applicable authoritative registry record and approval decision. Registration and approval SHALL remain distinct from supply-chain Trust State.

The presence of a valid Trust State, registration record or approval decision SHALL NOT, by itself, authorize an MCP server, its tools or any particular operation. MCP authorization and security enforcement remain governed by CAIC-A17 and the applicable runtime protocols.

### 8.4 Tools

Each materially controlled Tool SHALL have a canonical Tool Record in the AI-BOM.

The canonical Tool Record SHALL contain, at minimum, where applicable to the Tool:

- stable tool identifier (`tool_id`);
- Tool Identity Authority reference and applicable authority scope;
- Tool version or other immutable version reference;
- Tool function or capability description;
- provider identity or attributable provider reference;
- Tool Identity Verification State;
- reference to the immutable Verification Record or sufficient supporting evidence;
- permission scope;
- external effect;
- data access;
- network requirements;
- authorization reference, where applicable, in accordance with §7;
- associated MCP Server identity and version, where applicable;
- Tool Definition reference and `tool_metadata_hash`, where applicable;
- MCP Tool Identity Lifecycle State reference and accepted Lifecycle Checkpoint reference, where applicable.

For MCP Tools, `tool_id` SHALL be issued by the Tool Identity Authority under CAIC-A24 §9.2 and SHALL be unique within the designated `identity_authority_scope`.

The canonical Tool Record SHALL preserve the reference to the issuing Tool Identity Authority and its scope. CAIC-A8 SHALL store and reference the identifier but SHALL NOT independently issue, redefine, or transfer ownership of the MCP Tool Identity.

For non-MCP Service or Tool identities, the applicable identity authority and lifecycle model SHALL remain governed by the currently authoritative protocol, including CAIC-A17 pending any separately approved architectural revision.

Tool Identity Verification State SHALL indicate whether the Tool Identity and its association with the identified provider or MCP Server and applicable Tool version have been verified.

The Verification Record or supporting evidence reference SHALL be attributable, integrity-protected, and sufficient to establish the subject, scope, result, time, and evidence basis of the Verification.

Where the Tool is an MCP Tool, the canonical Tool Record SHALL reference the applicable A24 Tool Identity Lifecycle record and Accepted State Checkpoint. Such reference SHALL NOT make the AI-BOM the owner of the global Tool Identity Lifecycle State.

Tool Identity Verification SHALL remain distinct from:

- MCP Tool Identity Lifecycle State under CAIC-A24 §9.2;
- Supply Chain Trust State under CAIC-A31 §5;
- MCP Server Identity and Status under CAIC-A17;
- Tool Definition and server-level Approval binding under CAIC-A17;
- Deployment State under this protocol;
- MCP Authorization under CAIC-A17;
- final Runtime Authorization Decision under CAIC-A16.

Neither a verified Tool Identity nor a recorded permission scope, Lifecycle State, Approval reference, Supply Chain Trust State, or AI-BOM presence SHALL by itself authorize a Tool invocation.

Where Tool Verification is unknown, conflicting, unverifiable, or demonstrably stale, the affected Tool SHALL NOT be treated as currently verified. Invocation admissibility SHALL be determined and enforced under CAIC-A17 and CAIC-A16.

### 8.5 RAG Components

Where RAG is used, AI-BOM SHALL identify applicable:
- retrieval system;
- knowledge source;
- vector store;
- embedding model;
- indexing pipeline;
- retrieval service;
- materially relevant data source.
CAIC-A19 and CAIC-A33 remain authoritative for RAG security and data governance.

### 8.6 Orchestration Components and the Orchestration Map

Where multi-agent or multi-component orchestration exists, AI-BOM SHALL identify the participating components and their relationships.
Orchestration Map. The Orchestration Map (referenced by CAIC-A7 §10) is the structured representation of orchestration relationships maintained under this section. It SHALL contain, at minimum:
- orchestrator identity and role;
- participating agents / sub-agents and their parent-child relationships;
- delegation relationships, including delegated task or authority scope where identifiable;
- tool / MCP bindings per agent and the relevant permission scope;
- trust relationships between participating components;
- privilege and authority propagation paths;
- shared credentials, shared resources and shared data relationships;
- cross-agent communication paths and interfaces;
- external systems and effects reachable through the orchestration;
- component and map versions, with effective time or change reference.
The map SHALL describe observable or configured relationships sufficiently to support reconstruction of the orchestration risk characteristics considered by CAIC-A7 §10, including trust relationships, privilege propagation, shared resources, shared credentials, shared data, cross-agent communication, authority accumulation and external effects. Where a relationship cannot be established, the map SHALL record it as unknown rather than imply that no such relationship exists.
This is the authoritative inventory artifact that CAIC-A7 Factor 4 (Orchestration Complexity) evaluates. The map records relationships; the applicable protocols remain authoritative for their risk interpretation, trust decisions and authorization rules.
The Orchestration Map SHALL allow reconstruction of:
```text
Orchestrator
     ↓
Agent
     ↓
Sub-Agent
     ↓
Tool / MCP
     ↓
External System
```
The detailed authority and trust rules remain governed by the applicable runtime protocols. AI-BOM SHALL NOT itself grant authority.


### 8.6.1 Approved Baseline and Actual Orchestration State

The Orchestration Map SHALL preserve the distinction between:

- the Approved Orchestration Baseline — the orchestration relationships accepted through the applicable CAIC lifecycle review and authorization;
- the Configured Orchestration State — the relationships established in the system's actual configuration; and
- the Observed Orchestration State — the relationships confirmed through available runtime observations.

The Approved Orchestration Baseline SHALL NOT be silently overwritten or replaced by configured or observed changes. Changes to the approved baseline SHALL follow the applicable lifecycle governance requirements under CAIC-A13.

The organization SHALL reconcile the configured and observed orchestration states against the Approved Orchestration Baseline to the extent necessary to support the applicable monitoring and governance objectives.

Material discrepancies, including previously unidentified agents, delegation paths, tool or MCP bindings, privilege propagation paths, shared resources, or external effects, SHALL be recorded and assessed under CAIC-A8 §27 and applicable CAIC-A13 change governance.

A detected discrepancy SHALL NOT automatically be treated as authorized merely because it appears in the configured or observed state. Its authorization and governance status SHALL be verified against the applicable authoritative records.

Where a relationship cannot be reliably established, its status SHALL be recorded as UNKNOWN. Absence of observation SHALL NOT be interpreted as evidence that the relationship does not exist.

The organization SHALL preserve sufficient version, source, timestamp, and change-reference information to distinguish approved, configured, and observed orchestration relationships and to reconstruct material changes over time.

This section does not prescribe a specific runtime tracing technology, monitoring architecture, or mandatory real-time observation mechanism. The depth and frequency of reconciliation SHALL follow applicable Risk Class, monitoring requirements, system architecture, and the consequences of an undetected orchestration change.

### 8.7 AI-Related Infrastructure

Where infrastructure materially affects AI governance or execution, AI-BOM MAY include:
- inference runtime;
- execution gateway;
- AI gateway;
- policy enforcement component;
- sandbox;
- model serving infrastructure;
- AI-specific container / image;
- execution kernel.
CAIC-A31 remains authoritative for software / artifact supply-chain verification.

## 9. Component Identity

Component identity fields (component_id, version, digest, provenance) SHALL follow the identity model defined in CAIC-A31 §6–11.
AI-BOM adds only inventory-level attributes not covered by CAIC-A31:
- ownership (responsible authority);
- deployment state (§15);
- dependency graph position;
- parent component reference;
- AI-BOM-specific metadata.
Version changes SHALL NOT silently overwrite historical component identity.
The inventory SHOULD support:
- component_id
- component_version
- instance_id
- deployment_id
where required to distinguish a logical component from its deployed instances.

## 10. Version Identification

Version identification SHALL follow the version model defined in CAIC-A31 §10.
Additional version-related attributes tracked in AI-BOM MAY include the deployment instance identifier (deployment_id) where distinguishable from the logical component.
Where technically supported, AI-BOM SHOULD record references to:
- version;
- digest;
- hash;
- artifact identifier;
- immutable reference.
For production systems, cryptographically identifiable artifacts SHOULD be used where available, per CAIC-A31 §6–11.

## 11. Model Registry Relationship

AI-BOM and Model Registry SHALL remain separate governance layers.
| Property | AI-BOM | Model Registry |
| --- | --- | --- |
| Primary purpose | AI system inventory | Model governance |
| Scope | Multiple AI assets | Models and versions |
| Detail | Inventory-level | Model-level |
| Lifecycle | System / asset lifecycle | Model lifecycle |
| Approval | Governance reference | Model approval |
| History | System inventory history | Model history |
AI-BOM SHALL reference the applicable Model Registry record for registered models by model_record_id. The Model Registry SHALL remain the authoritative source for detailed model governance under CAIC-A32.
This relationship follows CAIC-A5 §49 Reference-Not-Restate.

## 12. Software SBOM Relationship

AI-BOM SHALL NOT replace a conventional software SBOM.
The relationship SHALL be:
```text
AI-BOM
 │
 ├── Models
 ├── Agents
 ├── MCP
 ├── Tools
 ├── RAG
 ├── AI Services
 │
 └── Software Dependencies
       │
       ▼
      SBOM
```
CAIC-A31 SHALL govern software supply-chain security, artifact verification and SBOM requirements. AI-BOM SHALL reference relevant SBOM records where applicable.
Artifact identity for software components SHALL follow the identity model defined in CAIC-A31 §6–11.

## 13. Dependency Relationships

AI-BOM SHALL support dependency relationships between components.
Examples include:
- Agent → Model
- Agent → Tool
- Agent → MCP Server
- Agent → RAG
- MCP Server → External Service
- RAG → Vector Database
- RAG → Embedding Model
- Runtime → Model
- Execution Gateway → Runtime
Dependencies SHALL be represented sufficiently to identify material security or governance impact.

## 14. Dependency Direction

Where technically applicable, AI-BOM SHOULD distinguish:
- consumes;
- provides;
- invokes;
- hosts;
- authenticates;
- retrieves from;
- controls;
- depends on.
This allows analysis of the effect of a compromised or changed component.

## 15. Deployment State

Each AI-BOM component SHALL have a deployment state where applicable. Deployment State describes the component's observed or intended deployment condition; it SHALL NOT represent approval, authorization, or supply-chain trust.

The deployment-state values are:
- PLANNED — intended for a future deployment; not currently deployed;
- DEPLOYED — installed or provisioned in the relevant environment, but not necessarily active;
- ACTIVE — currently available or operating in the relevant environment;
- SUSPENDED — deployment or operation of the instance has actually been suspended; a separate authorization restriction or denial of calls does not, by itself, change Deployment State;
- DECOMMISSIONED — removed from service and no longer deployed or provisioned for operational use in the relevant environment;
- UNKNOWN — deployment condition cannot currently be established.

APPROVED SHALL NOT be used as a deployment state. Approval is a separate governance status and SHALL be recorded independently.

UNKNOWN SHALL NOT be treated as equivalent to ACTIVE or as evidence that execution is permitted. An unknown deployment condition or governance status SHALL be investigated according to CAIC-A5 / CAIC-A14 / CAIC-A21 as applicable.

Note. UNKNOWN is a deployment-state value, distinct from IDENTITY_UNRESOLVED (§43), which concerns identity resolvability.

### 15.1 Deployment Instance and Environment Scope

Where a component has an intended, deployed, or provisioned deployment in an identifiable environment, Deployment State SHALL be recorded for each deployment instance or planned deployment target in each applicable environment. A logical component deployed in multiple instances or environments MAY therefore have different Deployment States for those instances. The state of one instance SHALL NOT be inferred solely from the state of another instance. A planned deployment target SHALL be assigned a stable deployment_instance_id and an environment reference before transition to DEPLOYED. The same deployment_instance_id SHALL be retained when the planned deployment becomes an actual deployment instance. Where a component is externally hosted or its deployment instance cannot be directly controlled, the AI-BOM SHALL record the best available authoritative deployment reference and the source of the observed state.

For model components, CAIC-A32 remains authoritative for Model Status and model governance lifecycle. CAIC-A31 §5 remains authoritative for supply-chain Trust State. These are three independent state dimensions:
- Model Status — the model's registry and governance lifecycle state, defined by CAIC-A32;
- Deployment State — the observed or intended deployment condition of a specific instance in a specific environment, defined by this section;
- Trust State — the component's supply-chain trust state, defined by CAIC-A31 §5.

The implementation SHALL record and evaluate these values independently. Presence in the AI-BOM SHALL NOT establish approval, authorization, or trust. A valid Model Status or Deployment State SHALL NOT, by itself, establish a valid Trust State.

#### 15.1.1 Model Status / Deployment State Compatibility

The following compatibility matrix SHALL be used to evaluate the relationship between CAIC-A32 Model Status and the Deployment State of each corresponding model deployment instance.

| Model Status ↓ / Deployment State → | PLANNED | DEPLOYED | ACTIVE | SUSPENDED | DECOMMISSIONED | UNKNOWN |
| --- | --- | --- | --- | --- | --- | --- |
| PENDING_APPROVAL | P | C¹ | C² | P | P | C³ |
| ACTIVE | P | P | P | P | P⁴ | C³ |
| SUSPENDED | P | F + X⁵ | F + X⁵ | P | P | C³ |
| DECOMMISSIONED | F⁶ | F + X⁷ | F + X⁷ | F⁸ | P | C³ |

The matrix classifications mean:
- P — PERMITTED: the combination is normally compatible, subject to all other applicable requirements of the standard.
- C — CONDITIONAL: the combination is permissible only under the conditions stated for that combination. The applicable conditions SHALL be verified and documented.
- F — FLAGGED: the combination constitutes a governance finding and requires documented remediation.
- X — PROHIBITED: controlled execution of the affected deployment instance is prohibited.
- F + X — the combination constitutes a governance finding and independently triggers the applicable prohibition. The finding and the prohibition are separate outcomes.

The following conditions apply:

1. PENDING_APPROVAL + DEPLOYED = C. The deployment MAY exist only in an explicitly isolated validation or testing environment. Isolation SHALL be at least Baseline under CAIC-A40 §9. Production data access, production controlled execution, and uncontrolled external effects SHALL be excluded. The applicable policy SHALL explicitly permit the activity. This condition does not authorize production use.

2. PENDING_APPROVAL + ACTIVE = C. Production controlled execution is PROHIBITED. Isolated validation and testing MAY proceed only in accordance with CAIC-A32 §13 and CAIC-A40 §9, and only where the applicable policy explicitly permits such activity. The deployment SHALL NOT transition to production controlled execution until Model Status becomes ACTIVE under CAIC-A32 §14.

3. Any Model Status + UNKNOWN Deployment State = C. The actual deployment condition SHALL be investigated and established before controlled execution. Until the actual state is determined, controlled execution of the affected instance SHALL be prohibited. Once determined, the corresponding matrix rule SHALL apply. For a DECOMMISSIONED model, discovery that the instance is DEPLOYED or ACTIVE SHALL trigger the F + X rule in condition 7; investigation does not authorize continued execution.

4. ACTIVE + DECOMMISSIONED = P only where the specific deployment instance has in fact been removed from service, its decommissioning is correctly recorded, and its historical record is retained in accordance with §45. This combination represents a retired instance of a model that remains ACTIVE for approved use in another instance or environment. If the instance is observed to remain operational despite being recorded as DECOMMISSIONED, the condition is an AI-BOM inventory mismatch under §27 and SHALL be handled as a governance finding under this section and §15.1.

5. SUSPENDED + DEPLOYED or ACTIVE = F + X. A SUSPENDED Model Status SHALL make all associated deployment instances unavailable for controlled execution by default. A documented, approved, time-bounded exception MAY permit access solely for forensic analysis or data/evidence extraction. Such an exception SHALL NOT permit production controlled execution and SHALL NOT change the Model Status from SUSPENDED.

6. DECOMMISSIONED + PLANNED = F. A planned deployment of a model permanently removed from approved use is a governance inconsistency. Remediation SHALL either cancel the planned deployment or subject the model to a separate governance and approval process for any proposed return to approved use. A simple change of the existing DECOMMISSIONED status to ACTIVE SHALL NOT constitute valid reactivation. CAIC-A32 §16 remains authoritative for the meaning and historical treatment of DECOMMISSIONED.

7. DECOMMISSIONED + DEPLOYED or ACTIVE = F + X. Continued controlled execution is prohibited immediately. The affected instance SHALL be decommissioned and remediated in accordance with §45 and CAIC-A32 §16. Historical inventory and lifecycle evidence SHALL be retained.

8. DECOMMISSIONED + SUSPENDED = F. This is a transitional state. The affected instance SHALL be decommissioned within a documented timeframe in accordance with §45 and CAIC-A32 §16.

Where a combination is classified FLAGGED, the resulting governance finding SHALL identify the specific remediation action required. Where the combination also triggers a PROHIBITED action, that action SHALL be enforced independently of the FLAGGED classification and SHALL take effect immediately.

Any combination that violates applicable CAIC-A32 requirements, or any mismatch between the observed deployment and the registry record, SHALL be treated as a governance finding under CAIC-A5. Applicable enforcement SHALL be performed under CAIC-A16. Runtime-to-inventory mismatches constituting AI-BOM Drift SHALL additionally be handled under §27 and the corresponding CAIC-A21 event requirements. This section does not redefine CAIC-A21 event classes.

A compatible Model Status / Deployment State combination does not by itself authorize execution. All other applicable policy, approval, isolation, integrity, identity, and Trust State requirements SHALL continue to apply.


#### 15.1.2 Common Deployment State Transition Model

All AI-BOM component types SHALL use the common Deployment State values and semantics defined in §15. Component-specific protocols MAY establish additional transition conditions, restrictions, prerequisites and evidence requirements, provided they do not redefine or contradict the common Deployment State model.

The transition model SHALL apply to each deployment instance identified under §15.1. A transition SHALL describe an actual or intended change in the deployment condition of that instance. A change in approval, authorization, Model Status, Trust State, lifecycle state of the containing AI System, or policy decision SHALL NOT, by itself, constitute a Deployment State transition.

The following matrix defines the permitted transition paths between the ordinary Deployment States. C means CONDITIONAL: the transition is permitted only when the conditions below and all applicable component-specific protocol requirements are satisfied. X means PROHIBITED: the direct transition SHALL NOT be made. A dash indicates that no state transition occurs.

| Previous State ↓ / New State → | PLANNED | DEPLOYED | ACTIVE | SUSPENDED | DECOMMISSIONED |
| --- | --- | --- | --- | --- | --- |
| PLANNED | — | C | X | X | X |
| DEPLOYED | X | — | C | C | C |
| ACTIVE | X | C | — | C | C |
| SUSPENDED | X | C | C | — | C |
| DECOMMISSIONED | X | X | X | X | — |

The following transition conditions SHALL apply:

1. **PLANNED → DEPLOYED.** The component SHALL actually be installed or provisioned in the identified environment. Any approval, change authorization, validation, integrity, identity, isolation, or other prerequisite required before deployment by an applicable CAIC protocol SHALL be satisfied before the deployment takes effect. The resulting instance identity and deployment evidence SHALL be recorded.

2. **PLANNED → ACTIVE.** PROHIBITED. A deployment SHALL NOT bypass DEPLOYED. Where installation and activation occur as one technical operation, the record SHALL preserve both transitions in order, with evidence for each.

Cancellation of a PLANNED deployment before installation SHALL be recorded as a planning/change event, not as a Deployment State transition to DECOMMISSIONED. The historical PLANNED record and cancellation evidence SHALL be retained; the cancelled plan SHALL NOT be represented as an installed or decommissioned deployment instance.

3. **DEPLOYED → ACTIVE.** The instance SHALL actually become available or operate in the identified environment. Required deployment checks and applicable pre-use controls SHALL be satisfied. This transition records availability or operation; it SHALL NOT itself grant approval, authorization, or permission to execute.

4. **DEPLOYED → SUSPENDED.** The deployment or operation of the installed instance SHALL actually be suspended before or at the time the transition is recorded. The reason, scope and evidence of suspension SHALL be retained.

5. **DEPLOYED → DECOMMISSIONED.** The instance SHALL actually be removed from service and no longer remain deployed or provisioned for use in that environment. Retained artifacts for audit, recovery or forensic purposes do not, by themselves, mean that the instance remains deployed, provided they are not available for operational use.

6. **ACTIVE → DEPLOYED.** The instance SHALL cease to be available or operating, while remaining installed or provisioned in the environment. This transition SHALL NOT be used where the component remains available or operating and only its authorization to execute particular actions has been withdrawn.

7. **ACTIVE → SUSPENDED.** The instance's deployment or operation SHALL actually be suspended. A policy denial, authorization revocation, or gateway block alone SHALL NOT change the Deployment State if the component remains deployed and active. Protective suspension MAY be enforced immediately; required human governance review and evidence finalization SHALL NOT delay emergency containment.

8. **ACTIVE → DECOMMISSIONED.** The instance SHALL actually cease operation and be removed from service in the relevant environment. A decision to revoke approval or authorization, disable access, or stop accepting requests SHALL NOT alone establish decommissioning while the instance remains deployed or operational.

9. **SUSPENDED → DEPLOYED.** The instance SHALL remain installed or provisioned but no longer be in the suspended deployment/operation condition. This transition does not authorize activation or controlled execution.

10. **SUSPENDED → ACTIVE.** The reason for suspension SHALL be resolved; required technical checks and revalidation SHALL be completed; any applicable approval or recovery authorization SHALL be obtained; and actual availability or operation SHALL be confirmed. Automatic return to ACTIVE without the applicable recovery requirements is PROHIBITED.

11. **SUSPENDED → DECOMMISSIONED.** The instance SHALL actually be removed from service in accordance with applicable decommissioning requirements. Its historical record and required evidence SHALL be retained.

12. **DECOMMISSIONED is terminal for the deployment instance.** No transition from DECOMMISSIONED to PLANNED, DEPLOYED, ACTIVE or SUSPENDED is permitted for the same deployment_instance_id. A later deployment of the same logical component SHALL receive a new deployment_instance_id and SHALL retain a link to the prior instance where relevant. A correction of an erroneous decommissioning record is an auditable record correction, not a lifecycle transition or reactivation.

**UNKNOWN handling.** UNKNOWN is an observation-uncertainty condition, not an ordinary lifecycle stage in the transition matrix. Where the current state of a non-decommissioned instance cannot be established, the implementation SHALL record UNKNOWN, preserve the last known state and its timestamp, record the reason and source of uncertainty, and initiate investigation under the applicable CAIC protocols. UNKNOWN SHALL NOT be treated as ACTIVE, as evidence of availability, or as permission for controlled execution. A transition from UNKNOWN to a known state SHALL be CONDITIONAL on verifiable evidence establishing the actual current condition and satisfaction of applicable requirements. Discovery of evidence contradicting a recorded DECOMMISSIONED state SHALL trigger an inventory-integrity/governance finding; it SHALL NOT silently reopen the terminal instance.

**Transition evidence.** Each Deployment State transition SHALL produce an attributable, auditable record containing at minimum: deployment_state_change_id; component_id; deployment_instance_id; environment reference; previous_state; new_state; reason; initiator; responsible authority or applicable automated control; timestamp; and evidence_reference. Where applicable, the record SHOULD also reference the change request, deployment record, approval decision, lifecycle record, incident, validation result, and relevant policy or runtime decision. The authoritative approval and authorization records SHALL remain in their owning protocols; A8 stores references, not substitute decisions.

A transition SHALL be recorded only after the resulting deployment condition is verified, except that an immediate protective suspension or containment action MAY be enforced first where necessary to prevent harm. In that case, the transition and its evidence SHALL be finalized without unreasonable delay. A transition record SHALL NOT be used as a substitute for the underlying technical enforcement.

Component-specific transition rules SHALL be applied in addition to this common model:
- CAIC-A13 governs the lifecycle of the AI System and does not mechanically rewrite the Deployment State of every component when the system lifecycle state changes;
- CAIC-A32 governs Model Status and the compatibility matrix in §15.1.1; Model Status is evaluated against, not converted into, Deployment State;
- CAIC-A17 governs MCP Server Status and authorization; MCP Server Status is evaluated independently from Deployment State. A server may remain ACTIVE in Deployment State while its MCP Server Status is SUSPENDED or REVOKED, where the server remains deployed and operational but calls are blocked.

Where a component-specific protocol imposes a stricter restriction, the stricter requirement SHALL apply. A compatible Deployment State transition SHALL NOT, by itself, authorize production use or controlled execution.

## 16. Governance Status

AI-BOM SHALL preserve the distinction between inventory presence, registration, approval, supply-chain trust, agent identity and trust, deployment state, and runtime authorization.

The following distinctions SHALL apply:

- Component Present ≠ Component Registered.
- Component Registered ≠ Component Approved.
- Component Approved ≠ Component Trusted.
- Component Trusted ≠ Component Authorized.
- Component Authorized ≠ Component Active.

These distinctions describe separate governance facts. Not every fact is required for every component; applicability of each fact SHALL be determined by the relevant CAIC protocol. A given component MAY be present without being registered, registered without being approved, approved without being currently trusted, or trusted without being currently authorized. The distinctions SHALL NOT be interpreted as a mandatory sequential lifecycle.

For the purposes of the distinction above, Active refers to Deployment State under §15, not to a governance fact.

The authoritative source for each fact SHALL remain the CAIC protocol responsible for that governance function:

- Inventory presence and Deployment State — CAIC-A8.
- Component registration — the applicable authoritative registry protocol.
- Approval and approval validity — the applicable approval authority and protocol, including CAIC-A12 where applicable.
- Supply-chain Trust State — CAIC-A31 §5.
- Agent identity, attestation and agent Trust State — CAIC-A27.
- Runtime authorization and enforcement — the applicable runtime and policy protocols.

AI-BOM SHALL reference or preserve the relevant authoritative records and decisions without redefining their state models or assuming their authority.

A component SHALL NOT become approved, trusted or authorized merely because it appears in AI-BOM, has a registry record, has an approval reference, or has a valid deployment state.

A valid supply-chain Trust State SHALL NOT, by itself, grant runtime authorization. A valid approval SHALL NOT, by itself, establish supply-chain trust or authorize every possible operation. An authorization decision SHALL apply only within its defined subject, resource, action and execution context.

AI-BOM is an inventory and governance evidence mechanism. It SHALL NOT itself grant approval, establish trust or authorize execution.

## 17. Ownership

Every material AI-BOM component SHALL have an identified owner or responsible authority.
The owner MAY be:
- organizational role;
- team;
- service owner;
- AISO-designated authority;
- external provider where applicable.
For HIGH and CRITICAL systems, ownership SHALL be attributable to an accountable organizational authority.
Ownership SHALL NOT be represented solely by an informal name without an attributable organizational identity where stronger identification is required.

## 18. Capability Metadata

Where relevant to governance, AI-BOM SHOULD record component capabilities, including:
- reasoning;
- tool use;
- external communication;
- data access;
- persistence;
- autonomous execution;
- delegation;
- orchestration;
- code execution;
- privileged operations.
Capability metadata SHALL support identification of governance-relevant changes. Capability metadata SHALL NOT be interpreted as an authorization grant.

### 18.1 Untrusted Self-Description and Generated Metadata

Self-descriptions, capability declarations, and metadata supplied by or automatically generated from an AI component, vendor, external service, registry, discovery mechanism, or other source SHALL be treated as unverified input unless independently validated.

Such information MAY be used to support component discovery, inventory creation, and the identification of potential governance-relevant changes. By itself, it SHALL NOT establish or prove a component's identity, capabilities, trust status, registration, approval, authorization, or compliance status.

Where such information is material to AI-BOM accuracy or a governance decision, the organization SHALL verify the relevant claims against an authoritative source or other independently verifiable evidence appropriate to the claim and applicable Risk Class.

The organization SHALL preserve sufficient source and verification context to distinguish declared or generated information from information that has been independently verified. Where a material claim cannot be verified, its status and the resulting limitation SHALL be recorded; the claim SHALL NOT be represented as verified.

## 19. Permission Metadata

For agents, tools, MCP servers and execution components, AI-BOM SHOULD record relevant permission scope.
Examples:
- read;
- write;
- execute;
- network;
- filesystem;
- database;
- external API;
- sensitive data;
- infrastructure control.
The actual enforcement remains the responsibility of CAIC-A3 / CAIC-A16 / CAIC-A17 / CAIC-A18 / CAIC-A28 / CAIC-A40 / CAIC-A41 as applicable.

## 20. Data Relationship

Where an AI component can access material data classes, AI-BOM SHOULD identify the relationship.
Examples:
- Agent → CONFIDENTIAL DATA
- RAG → RESTRICTED DATA
- Tool → INTERNAL DATA
- Model → PUBLIC DATA
The data classification itself SHALL remain governed by CAIC-A33. AI-BOM SHALL not replace data-classification controls.

## 21. Network Relationship

Where a component can communicate externally, AI-BOM SHOULD identify:
- communication capability;
- destination category;
- trust boundary;
- network zone;
- external dependency.
CAIC-A41 remains authoritative for network enforcement. AI-BOM SHALL provide inventory context rather than replace network controls.

## 22. Runtime Relationship

For components participating in runtime execution, AI-BOM SHOULD identify the applicable:
- Runtime Profile;
- Runtime Instance;
- deployment;
- execution environment;
- sandbox / isolation profile.
CAIC-A23, CAIC-A26 and CAIC-A40 remain authoritative for runtime and environment enforcement.

## 23. AI-BOM Update Requirements

AI-BOM SHALL be updated after any change capable of affecting:
- governance;
- security;
- autonomy;
- policy;
- execution;
- data access;
- external communication;
- compliance.
Examples include:
- model version change;
- model replacement;
- agent addition;
- agent removal;
- MCP server addition;
- MCP server removal;
- tool addition;
- tool removal;
- tool permission change;
- RAG source change;
- embedding model change;
- orchestration change;
- execution runtime change;
- material dependency change.

## 24. Lifecycle Integration

AI-BOM changes SHALL be integrated with CAIC-A13 lifecycle governance.
Where an AI-BOM-affecting change constitutes an Intra-Phase Lifecycle Event:
```text
Change
   ↓
AI-BOM Update
   ↓
Required Reassessment
   ↓
Validation
   ↓
Approval
   ↓
Deployment
```
The AI-BOM update SHALL NOT be deferred until after production deployment where the change requires pre-deployment governance.

## 25. Maximum Update Window

Where a change requires prior governance, approval, registration or an AI-BOM update before deployment or use, those requirements SHALL be completed before the change takes effect. The 24-hour window SHALL NOT authorize post-deployment delay of any required prior control.
Unless a stricter requirement applies, the baseline maximum window of 24 hours applies only to synchronizing the AI-BOM record after an already authorized and effective change where pre-change inventory update is not required.
For this post-change synchronization window:
- the period SHALL begin when the change becomes effective or when the component is first discovered, whichever occurs first;
- the actual inventory SHALL record a discovered component immediately when it is detected, even if full metadata or identity remains unresolved;
- the remaining metadata and reconciliation record SHALL be completed within the applicable window;
- a material unauthorized component, dangerous discrepancy or condition requiring containment SHALL be handled immediately under the applicable governance and enforcement protocols and SHALL NOT wait for the window to expire.
For HIGH and CRITICAL systems, automated or near-real-time synchronization SHOULD be used where technically feasible.

## 26. Runtime Discovery

CAIC implementations SHOULD support discovery mechanisms capable of identifying components actually present in the runtime environment.
Discovery MAY use:
- deployment metadata;
- registries;
- orchestration APIs;
- runtime telemetry;
- network telemetry;
- package metadata;
- model-serving metadata;
- MCP registries;
- configuration state;
- infrastructure inventory.
Observed components SHALL be compared with the approved inventory baseline. Every discovered material component SHALL also be represented in the actual inventory, including where it is not present in the approved baseline.

## 27. AI-BOM Drift

AI-BOM drift occurs when the observed system or actual inventory differs materially from the approved inventory baseline.
The actual inventory SHALL retain discovered components even when they are absent from the approved baseline. Examples of drift include:
- unregistered model;
- unregistered agent;
- unregistered MCP server;
- undeclared tool;
- undeclared external dependency;
- unexpected RAG source;
- unexpected execution component.
AI-BOM drift SHALL be treated as a governance event.
Where runtime monitoring under CAIC-A21 detects a runtime-to-inventory mismatch constituting AI-BOM drift under this section, CAIC-A21 generates the BOM_UNAPPROVED_CHANGE event defined in CAIC-A21 §41, as established by CAIC-A21 §31 and §41. This event reports the detected mismatch; it does not replace the AI-BOM drift definition or baseline authority established by this protocol.
Depending on severity, the system MAY require:
- investigation;
- registration;
- reassessment;
- restriction;
- suspension;
- Kill Switch activation.
Ownership. Baseline drift involving model components SHALL be reported as an AI-BOM Drift event under this section and SHALL trigger consistency check against CAIC-A32 status (§15.1).

## 28. Shadow AI

An AI component SHALL be treated as potential Shadow AI where it meets any applicable category defined in CAIC-A14 §7 (SA-1 through SA-7):
- SA-1 Unregistered
- SA-2 Unauthorized
- SA-3 Out-of-Boundary
- SA-4 Unknown
- SA-5 Policy-Violating
- SA-6 High-Risk Shadow AI
- SA-7 Sovereignty-Boundary Violation
Absence from the approved AI-BOM baseline is evidence of an unregistered component (SA-1). It SHALL NOT by itself establish that the component is out-of-boundary (SA-3); SA-3 applies only where the component is independently determined to be outside the applicable control boundary. Presence in the actual AI-BOM SHALL NOT by itself exclude a component from Shadow AI classification where it is unauthorized (SA-2), out-of-boundary (SA-3), unknown (SA-4), policy-violating (SA-5), high-risk (SA-6), or sovereignty-boundary-violating (SA-7).
Authoritative source: CAIC-A14 §7. This section does not redefine the SA taxonomy.
CAIC-A14 defines Shadow AI governance.

## 29. AI-BOM Integrity

AI-BOM SHALL be protected against unauthorized modification.
The implementation SHOULD provide:
- version control;
- access control;
- integrity protection;
- change attribution;
- immutable or append-only history where required;
- cryptographic integrity where supported.
Material changes SHALL be auditable through CAIC-A10 and, where applicable, protected through CAIC-A25.

## 30. AI-BOM Versioning

Every material AI-BOM state SHALL be versioned.

An `ai_bom_version` SHALL identify a distinct material state of the AI-BOM within its applicable `system_id` and inventory scope.

The version sequence SHALL be monotonically increasing and SHALL NOT be silently reduced, reused, or overwritten.

A version SHALL identify, at minimum:

- `system_id`;
- applicable inventory scope;
- `ai_bom_version`;
- effective timestamp;
- change reference;
- responsible identity;
- change reason;
- affected components;
- corresponding snapshot reference.

Every material change to the AI-BOM SHALL result in a new `ai_bom_version` and corresponding snapshot under §30.1.

Re-verification, re-signing, renewal of integrity evidence, or creation of a new checkpoint for an unchanged AI-BOM state SHALL NOT, by itself, create a new `ai_bom_version`.

The AI-BOM version sequence SHALL remain distinct from the checkpoint sequence used to establish the accepted currentness of AI-BOM snapshots.

The initial AI-BOM registration SHALL establish:

- the applicable `system_id` and inventory scope;
- the initial inventory content;
- the initial `ai_bom_version`;
- the initial immutable snapshot;
- the responsible and authorizing identities;
- the initial AI-BOM Accepted State Checkpoint under §30.1;
- the integrity and verification evidence required for independent verification.

The initial accepted state SHALL be independently verified in accordance with CAIC-A25. The organization SHALL document the trust assumptions and residual risks associated with establishing the initial inventory and its first accepted checkpoint.

Historical AI-BOM versions and their associated snapshots and checkpoints SHALL remain available in accordance with applicable retention requirements.

AI-BOM versioning SHALL NOT establish or replace the global MCP Tool Identity Lifecycle version or checkpoint governed by CAIC-A24 §9.2.
### 30.1 AI-BOM Snapshot Integrity and Accepted State Checkpoint

Each material AI-BOM version SHALL be preserved as an immutable snapshot or an equivalent deterministically reconstructable representation of the complete material inventory state associated with that version.

Each snapshot SHALL have a unique `snapshot_id` and SHALL be bound to:

- `system_id`;
- applicable inventory scope;
- corresponding `ai_bom_version`;
- effective timestamp;
- snapshot creation timestamp;
- applicable change reference.

For machine-readable snapshots, the organization SHALL generate a cryptographic digest of a deterministic representation of the snapshot content. The digest SHALL be bound to the snapshot identity, version, system, and inventory scope. The digest algorithm SHALL be identified and SHALL comply with the applicable security profile.

Where deterministic cryptographic hashing is not technically applicable to the snapshot format, an equivalent verifiable integrity mechanism SHALL be applied.

The organization SHALL retain sufficient information to independently verify that a preserved snapshot corresponds to its recorded digest or equivalent integrity proof.

Any material change to the AI-BOM SHALL result in a new version and corresponding snapshot. An existing historical snapshot SHALL NOT be silently overwritten or modified.

Snapshot integrity evidence, including applicable digests, signatures, timestamps, and verification records, SHALL be protected in accordance with CAIC-A25 and applicable key-management requirements under CAIC-A30.

The integrity protection SHALL prevent an actor or process able to modify the preserved snapshot from establishing an apparently valid replacement merely by modifying the snapshot and its recorded digest or integrity reference together. The digest and its binding to the snapshot identity, AI-BOM version, inventory scope, and applicable time/change context SHALL therefore be recorded or anchored through an integrity-protected mechanism whose trust does not depend solely on the same mutable storage or write authority that controls the snapshot and its recorded digest.

The mechanism MAY use a digital signature, an independently protected append-only record, immutable storage, or an equivalent verifiable mechanism consistent with CAIC-A25. The implementation SHALL retain sufficient information to verify the binding and integrity protection independently of the component or authority that can modify the snapshot.

#### AI-BOM Accepted State Checkpoint

The organization SHALL maintain an AI-BOM Accepted State Checkpoint for each applicable `system_id` and inventory scope.

The checkpoint SHALL identify the latest accepted AI-BOM snapshot within that scope. It SHALL be distinct from both `ai_bom_version` and the global MCP Tool Identity Lifecycle Checkpoint defined in CAIC-A24 §9.2.

Each AI-BOM Accepted State Checkpoint SHALL contain, at minimum:

- `checkpoint_id`;
- `checkpoint_sequence`;
- `system_id`;
- inventory scope;
- `ai_bom_version`;
- `snapshot_id`;
- snapshot digest or equivalent integrity reference;
- `previous_checkpoint_reference`, where applicable;
- checkpoint acceptance timestamp;
- responsible and authorizing identity references;
- checkpoint integrity and authenticity references.

`checkpoint_sequence` SHALL be monotonically increasing within the applicable `system_id` and inventory scope. It SHALL be distinct from `ai_bom_version`.

Each checkpoint SHALL reference the exact snapshot and AI-BOM version it accepts. A checkpoint SHALL NOT accept an unknown, uncommitted, unauthorized, or conflicting snapshot.

Where the AI-BOM contains MCP Tools, the relevant Tool Records SHALL reference the applicable A24 Tool Identity Lifecycle Accepted State Checkpoints. An AI-BOM checkpoint SHALL NOT replace, redefine, or independently establish the global MCP Tool Identity Lifecycle State.

The organization SHALL ensure that the latest accepted AI-BOM checkpoint can be independently verified in accordance with CAIC-A25.

A consumer or verifier relying on the current AI-BOM state SHALL establish checkpoint freshness through a trusted mechanism that is not controlled solely by the authority or mutable storage publishing the checkpoint. Such a mechanism MAY use an independently maintained last-accepted checkpoint, one or more independent witnesses, an authenticated checkpoint distribution channel, or an equivalent independently verifiable currentness mechanism.

The consumer or verifier SHALL compare the presented checkpoint with its previously accepted checkpoint and establish that the presented checkpoint is not older than the latest accepted checkpoint that can be established through that trusted mechanism. Where no trustworthy basis exists to establish that the presented checkpoint is current, the consumer or verifier SHALL treat currentness as unknown.

A valid signature or integrity proof for an older checkpoint SHALL NOT, by itself, establish that the checkpoint represents the current AI-BOM state.

For HIGH and CRITICAL systems, the architecture SHALL provide an independently verifiable mechanism to detect inconsistent or conflicting views of the accepted AI-BOM checkpoint history, including split-view conditions.

For LOW and MEDIUM systems, an independently verifiable split-view detection mechanism SHOULD be implemented proportionate to the applicable risk and assurance requirements.

Regardless of Risk Class, an unknown, conflicting, unverifiable, or demonstrably stale checkpoint SHALL NOT be accepted as evidence of the current AI-BOM state.

The mechanism MAY use independent witnesses, checkpoint comparison, authenticated append-only structures, gossip, or equivalent mechanisms. No specific technology, protocol, service, or vendor is mandated.

#### Initial Checkpoint and Genesis Trust

The initial AI-BOM Accepted State Checkpoint SHALL be independently verified and accepted by a verification function meeting the applicable requirements of CAIC-A25 §29.

The initial checkpoint SHALL NOT be treated as historically independent merely because it is signed by the same authority that created the initial AI-BOM snapshot.

The organization SHALL document the trust assumptions and residual risks associated with establishing the initial AI-BOM state and its first accepted checkpoint, including the possibility that the initial snapshot and its initial verification evidence were compromised before independent acceptance.

The initial checkpoint SHALL NOT be silently replaced or reset. Subsequent checkpoints SHALL be verifiably related to the accepted initial checkpoint.

#### Relationship to Recovery

A restored AI-BOM snapshot SHALL NOT be accepted as the current AI-BOM state solely because its integrity or authenticity can be verified.

Before a restored snapshot is accepted as current, it SHALL be reconciled with the latest independently retained accepted AI-BOM checkpoint and the applicable recovery requirements of CAIC-A22 and CAIC-A26.

Where the latest accepted checkpoint cannot be established, the restored snapshot SHALL NOT be represented as the current AI-BOM state.

This section does not define a separate recovery workflow or override the recovery authority and procedures of CAIC-A22 and CAIC-A26.

This section does not prescribe a specific snapshot format, hashing algorithm, signature technology, transparency log, witness architecture, or storage architecture.
## 31. Historical Reconstruction

AI-BOM history SHALL be sufficient to reconstruct the AI system's relevant inventory at a given point in time.
It SHALL be possible, where evidence exists, to determine:
- What was deployed?
- Which version?
- Which model?
- Which agent?
- Which tools?
- Which MCP servers?
- Which RAG sources?
- Which dependencies?
- Who owned them?
- What was their governance state?
Historical AI-BOM information SHALL NOT be destroyed in a way that prevents required forensic or compliance reconstruction.

## 32. Change Correlation

Material AI-BOM changes SHOULD reference the corresponding:
- lifecycle event;
- deployment;
- configuration transaction;
- approval;
- change request;
- incident;
- reassessment.
This allows correlation between:
```text
AI-BOM ↔ Lifecycle ↔ Approval ↔ Runtime ↔ Audit
```

## 33. AI-BOM and Compliance

An AI-BOM SHALL support evidence for:
- inventory completeness;
- component ownership;
- model governance;
- tool governance;
- MCP governance;
- RAG governance;
- dependency visibility;
- lifecycle compliance;
- Shadow AI detection.
An AI-BOM SHALL NOT by itself prove that a component is secure. Inventory presence is not equivalent to control effectiveness.

## 34. AI-BOM and Risk Classification

CAIC-A7 SHALL use AI-BOM information where required to determine or validate:
- autonomy;
- tool access;
- orchestration;
- dependencies;
- impact;
- criticality.
A change to an AI-BOM component that may affect a risk factor SHALL trigger the applicable reassessment.
Where CAIC-A7 Factor 4 (Orchestration Complexity) applies, the assessment uses the Orchestration Map defined in §8.6, as established by CAIC-A7 §10.

## 35. AI-BOM and Runtime Authorization

Runtime enforcement MAY use AI-BOM as an inventory source.
Where runtime controls require component registration, the implementation SHOULD verify:
```text
Requested Component
        ↓
AI-BOM
        ↓
Exists?
        ↓
Correct Version?
        ↓
Approved?
        ↓
Active?
        ↓
Applicable Controls Valid?
        ↓
ALLOW / BLOCK / ESCALATE
```
AI-BOM SHALL NOT replace:
- CAIC-A3 policy evaluation;
- CAIC-A12 approval;
- CAIC-A16 runtime enforcement;
- CAIC-A17 tool authorization;
- CAIC-A23 execution authorization;
- CAIC-A28 policy-as-code.

## 36. AI-BOM and Model Version Changes

A model version change SHALL be treated as a material AI-BOM event.
Before production use of a new model version, the applicable process SHALL include:
1. Model Registry update (CAIC-A32);
2. AI-BOM update;
3. capability assessment;
4. applicable CAIC-A4 validation;
5. autonomy reassessment where applicable;
6. risk reassessment where applicable;
7. AISO / governance approval where required.
The exact sequence MAY vary according to lifecycle architecture, but the required governance state SHALL exist before production execution of the new model version.
The canonical Model Version Change process is defined in CAIC-A32 §41. This section identifies AI-BOM update as a required step; CAIC-A32 §41 governs the full sequence.

## 37. AI-BOM and MCP Changes

Addition of an MCP server SHALL trigger, where applicable:
- AI-BOM update;
- MCP registry update;
- tool inventory update;
- permission review;
- Lethal Trifecta review;
- risk reassessment;
- CAIC-A4 validation where required.
Removal SHALL trigger:
- AI-BOM update;
- dependency review;
- authorization cleanup;
- credential review where applicable.

## 38. AI-BOM and RAG Changes

Changes to:
- RAG source;
- vector database;
- embedding model;
- retrieval service;
- indexing pipeline
SHALL update the applicable AI-BOM records.
Where the change affects data sensitivity or context trust, the corresponding CAIC-A19 / CAIC-A33 controls SHALL be reassessed.

## 39. AI-BOM and Behavioural Drift

AI-BOM SHALL NOT be treated as a substitute for behavioral monitoring.
CAIC-A21 remains responsible for runtime behavior monitoring.
Where CAIC-A21 identifies:
- capability drift;
- model behavior drift;
- unexpected tool use;
- unexpected execution behavior
the relevant AI-BOM records SHALL be reviewed where the event may indicate an undocumented component or capability change.

## 40. AI-BOM and AI-SPM

AI-SPM MAY consume AI-BOM information to establish the expected AI system inventory.
The relationship SHALL be:
```text
Approved Inventory Baseline
     ↕
Actual AI-BOM Inventory (including discovered components)
     ↕
Observed Runtime
     ↕
Deployment and Governance States
```
Material divergence SHALL generate a governance event.
AI-SPM SHALL NOT replace the authoritative AI-BOM.

## 41. Evidence Requirements

For each material AI-BOM state, the implementation SHOULD retain evidence supporting:
- component identity;
- version;
- deployment;
- ownership;
- approval;
- status;
- dependencies;
- change history.
For HIGH and CRITICAL systems, stronger integrity and traceability controls SHALL apply according to CAIC-A5 / CAIC-A10 / CAIC-A25.

## 42. Completeness

An AI-BOM SHALL be considered complete only when it represents all in-scope AI components required by the applicable CAIC architecture.
Completeness SHALL be evaluated against:
- architecture;
- deployment;
- runtime observation;
- registries;
- configuration;
- external dependencies;
- lifecycle records.
A document containing only model names SHALL NOT qualify as a complete AI-BOM for a system with agents, tools, MCP, RAG or other material AI components.

## 43. Unknown Components

Where an AI component cannot immediately be identified, the inventory SHALL represent it as:
`IDENTITY_UNRESOLVED`
rather than silently omitting it.
Distinction. IDENTITY_UNRESOLVED is an identity status value, distinct from the deployment-state value UNKNOWN in §15. IDENTITY_UNRESOLVED means the component's identity cannot be established. UNKNOWN (deployment state) means the deployment condition of an already-identified component cannot currently be established.
The unknown component SHALL trigger investigation according to risk and applicability.
For HIGH and CRITICAL systems, unresolved unknown AI components SHOULD result in restriction or suspension where they can materially affect execution security.

## 44. Unauthorized Components

A component that is:
- present;
- materially used;
- absent from the approved AI-BOM;
- and not otherwise authorized
SHALL be treated as unauthorized.
The applicable enforcement MAY include:
- BLOCK
- ISOLATE
- SUSPEND
- REMOVE
- ESCALATE
The response SHALL be proportional to risk.

## 45. Decommissioning

When an AI component is removed from service:
- its status SHALL be updated;
- the removal SHALL be recorded;
- historical records SHALL be retained;
- dependencies SHALL be reviewed;
- credentials SHALL be revoked where applicable;
- runtime references SHALL be removed;
- related lifecycle events SHALL be preserved.
Decommissioning SHALL NOT erase historical inventory state.

## 46. Third-Party Components

Third-party AI components SHALL be represented in AI-BOM where they materially participate in the governed system.
Examples:
- external models;
- hosted inference APIs;
- external MCP servers;
- external RAG services;
- external AI APIs;
- managed vector stores.
The AI-BOM SHOULD identify the provider and applicable dependency relationship.
Vendor and subprocessor access governance remains governed by CAIC-A11 §20.

External AI provider supply-chain requirements remain governed by CAIC-A31, including §39.

Where sovereignty requirements apply, vendor access and subprocessor transparency SHALL be addressed according to the canonical sovereignty domains defined in CAIC-A33 §34.1.

## 47. Sovereignty-Relevant Inventory

Where sovereignty requirements apply, AI-BOM SHOULD identify components relevant to the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 (Sovereignty Domains Checklist).
Applied to AI-BOM inventory metadata, this includes identification of components whose deployment, processing, backup, egress, key management, monitoring, vendor access, subprocessor relationship, regional operational authority, or exit path is material to the applicable sovereignty assessment.
The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to AI-BOM inventory metadata; it does not restate the canonical list independently.
This information supports sovereignty assessment under the applicable CAIC protocols. AI-BOM SHALL not itself constitute a sovereignty control.

## 48. Regional and Jurisdictional Metadata

Where applicable, AI-BOM MAY include:
- deployment region;
- processing region;
- provider jurisdiction;
- legal entity;
- operational authority;
- data residency classification.
Where sovereignty is mandatory, the relevant inventory information SHALL be sufficiently precise to support verification.

## 49. Automation

AI-BOM generation and synchronization SHOULD be automated where technically feasible.
Automation MAY obtain data from:
- CI/CD;
- model registries;
- artifact registries;
- Kubernetes;
- cloud infrastructure;
- runtime telemetry;
- MCP registries;
- configuration management;
- SBOM systems.
Automated inventory SHALL remain subject to validation.
An automatically generated incorrect inventory SHALL NOT be considered compliant merely because it was generated automatically.

## 50. Continuous Reconciliation

For systems requiring continuous governance, AI-BOM SHOULD be continuously reconciled against observed state.
The normative concept is:
```text
Approved AI-BOM
     ↕
Observed Runtime
     ↕
Deployment State
     ↕
Infrastructure Inventory
```
Material divergence SHALL generate a governance event.

### 50.1 AI-BOM Freshness

AI-BOM freshness SHALL be determined by successful verification and reconciliation against the applicable system state, not solely by the timestamp of the last material inventory change.

For each material inventory scope subject to freshness verification, the organization SHALL define and document a maximum freshness interval. The interval SHALL be determined according to:
- the applicable Risk Class;
- the nature and volatility of the inventory scope and its material sources;
- the system architecture and available discovery mechanisms; and
- the potential consequences of an undetected inventory change.

The organization SHALL retain sufficient evidence to establish:
- the inventory scope and material sources assessed;
- the timestamp of the last successful verification or reconciliation;
- the coverage and result of that verification;
- the applicable freshness interval; and
- any known limitations affecting the verification.

An AI-BOM SHALL NOT be considered stale solely because no material inventory changes have occurred, provided that the required verification and reconciliation have been successfully completed within the applicable freshness intervals.

Where an applicable freshness interval is exceeded, or a required verification cannot establish the current state of a material inventory scope, the affected scope SHALL be identified as STALE.

Where any material inventory scope is STALE, the AI-BOM SHALL NOT be represented as fully current.

AI-BOM staleness SHALL indicate that inventory currency has not been established. It SHALL NOT, by itself, establish unauthorized use, an inventory mismatch, or an integrity failure.

Verification methods, frequency, and level of automation MAY be adapted to the system architecture and organizational capabilities, provided that the applicable freshness intervals and required inventory coverage are maintained.

The 24-hour synchronization window under §25 SHALL NOT be interpreted as a general AI-BOM freshness interval.

## 51. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | All material AI components within CAIC scope SHALL be represented in AI-BOM. |
| 2 | Material production components SHALL be identifiable by sufficiently precise identity and version. |
| 3 | AI-BOM SHALL represent the actual inventory, including discovered unauthorized components, and separately retain the approved inventory baseline and component governance states. |
| 4 | Previous AI-BOM states SHALL remain reconstructable. |
| 5 | Material AI component changes SHALL NOT occur without corresponding governance and inventory updates. |
| 6 | Material unauthorized AI components SHALL NOT remain silently in production. |
| 7 | AI-BOM SHALL NOT itself grant execution authority. |
| 8 | AI-BOM presence SHALL NOT be treated as evidence that a component is secure. |
| 9 | Where required, approved inventory SHALL be reconciled against observed runtime state. |
| 10 | Material dependencies SHALL be identifiable. |
| 11 | Material components SHALL have an accountable owner or responsible authority. |
| 12 | Material AI-BOM changes SHALL integrate with applicable lifecycle, risk, approval and compliance processes. |
| 13 | UNKNOWN component status SHALL NOT be treated as ACTIVE. |
| 14 | Shadow AI SHALL be detectable and controllable. |
| 15 | AI-BOM integrity SHALL be protected. |
| 16 | AI-BOM drift SHALL be treated as a governance event. |
| 17 | Historical AI-BOM information SHALL NOT be destroyed. |
| 18 | Third-party components SHALL be represented. |
| 19 | Sovereignty-relevant components SHALL be identified where applicable. |
| 20 | Runtime discovery SHALL be reconciled with AI-BOM. |
| 21 | Model component records SHALL reference CAIC-A32 by model_record_id; AI-BOM SHALL NOT restate A32 fields. |
| 22 | Component identity SHALL follow CAIC-A31 §6–11; AI-BOM SHALL NOT restate A31 identity fields. |
| 23 | Deployment State for model components SHALL represent deployment condition independently of CAIC-A32 governance lifecycle status; both SHALL be recorded and reconciled. |
| 24 | Orchestration Map SHALL be maintained where multi-agent orchestration exists. |
| 25 | Shadow AI classification SHALL follow CAIC-A14 §7 taxonomy. |

## 52. Prohibited AI-BOM Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Unregistered AI Component | PROHIBITED |
| Unknown component silently omitted | PROHIBITED |
| Version ambiguity for material production component | PROHIBITED |
| AI-BOM without ownership | PROHIBITED |
| AI-BOM without deployment state | PROHIBITED |
| AI-BOM without historical versioning | PROHIBITED |
| Silent component replacement | PROHIBITED |
| Silent model version change | PROHIBITED |
| Production model absent from AI-BOM | PROHIBITED |
| Production agent absent from AI-BOM | PROHIBITED |
| Material MCP server absent from AI-BOM | PROHIBITED |
| Material RAG source absent from AI-BOM | PROHIBITED |
| AI-BOM used as authorization by itself | PROHIBITED |
| AI-BOM used as proof of security by itself | PROHIBITED |
| Historical destruction | PROHIBITED |
| Shadow AI tolerance | PROHIBITED |
| Manual inventory with no reconciliation for required systems | PROHIBITED |
| Undocumented material dependency | PROHIBITED |
| Restating CAIC-A32 Model Registry fields in AI-BOM | PROHIBITED |
| Restating CAIC-A31 identity model fields in AI-BOM | PROHIBITED |
| Independently maintained deployment state for model components | PROHIBITED |
| Unregistered Orchestration Map for multi-agent systems | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |

## 53. Validation Requirements

CAIC-A8 SHALL be validated through CAIC-A4.
Validation SHALL verify, where applicable:
1. AI-BOM exists;
2. all required component classes are represented;
3. exact model versions are identifiable via CAIC-A32 reference;
4. agents are represented where applicable;
5. MCP servers are represented where applicable;
6. tools are represented where applicable;
7. RAG components are represented where applicable;
8. dependencies are represented;
9. ownership exists;
10. deployment state exists;
11. model deployment state is recorded separately from CAIC-A32 governance lifecycle status and reconciled against applicable CAIC-A32 requirements;
12. historical versions are retained;
13. material changes trigger AI-BOM updates;
14. unauthorized components are detected;
15. Shadow AI is detected per CAIC-A14 §7;
16. AI-BOM integrity is protected;
17. runtime state can be reconciled against inventory;
18. AI-BOM does not independently grant authorization;
19. Orchestration Map is maintained where required;
20. component identity follows CAIC-A31 §6–11;
21. Sovereignty-relevant inventory references CAIC-A33 §34.1 without restating canonical items.
Where multi-agent orchestration exists, validation of the applicable orchestration inventory and trust relationships is covered by CAIC-A4 GEN-011 and GEN-012. Aggregate execution impact is validated under CAIC-A4 GEN-017, as applicable.

## 54. Continuous Compliance

CAIC-A8 SHALL participate in CAIC-A5 Continuous Compliance.
The following conditions SHALL be detectable where applicable:
- `AI_BOM_STALE`
- `AI_BOM_DRIFT`
- `UNREGISTERED_AI_COMPONENT`
- `IDENTITY_UNRESOLVED`
- `VERSION_MISMATCH`
- `UNAUTHORIZED_COMPONENT`
- `MISSING_OWNER`
- `MISSING_DEPENDENCY`
- `MISSING_DEPLOYMENT_STATE`
- `MODEL_STATE_MISMATCH`
The resulting compliance action SHALL depend on Risk Class and applicable Compliance Profile.

## 55. Incident Response

CAIC-A35 MAY use AI-BOM to determine:
- affected components;
- dependencies;
- affected deployments;
- impacted models;
- affected agents;
- affected MCP servers;
- affected RAG systems;
- potentially compromised paths.
During incident response, the AI-BOM SHALL support rapid scope determination.
CAIC-A35 remains authoritative for incident response procedures.

## 56. Emergency Control

Where AI-BOM drift indicates a critical unauthorized component or dependency capable of creating immediate unacceptable risk, CAIC-A6 MAY be invoked.
The relationship SHALL be:
```text
AI-BOM Drift
        ↓
Risk Evaluation
        ↓
Critical Condition?
        ↓
CAIC-A6 Emergency Control
```
CAIC-A8 identifies the inventory condition. CAIC-A6 performs emergency enforcement where required.

## 57. Minimum Conformance

An implementation claiming conformance with CAIC-A8 SHALL:
1. maintain an AI-BOM;
2. represent all material AI components;
3. identify exact versions via CAIC-A31/A32 references;
4. maintain component ownership;
5. track deployment states;
6. maintain historical versions;
7. detect material changes;
8. support runtime reconciliation;
9. detect Shadow AI per CAIC-A14 §7;
10. protect AI-BOM integrity;
11. integrate with lifecycle governance;
12. integrate with risk classification;
13. integrate with compliance;
14. support incident response;
15. support emergency control where applicable;
16. maintain Orchestration Map where required;
17. reference CAIC-A32 for model records;
18. reference CAIC-A31 §6–11 for component identity;
19. reference CAIC-A33 §34.1 for sovereignty domains without restating them;
20. pass applicable CAIC-A4 validation scenarios.
