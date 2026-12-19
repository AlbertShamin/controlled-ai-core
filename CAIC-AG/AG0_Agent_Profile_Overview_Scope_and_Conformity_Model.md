# CAIC-AG0 — Agent Profile: Overview, Scope and Conformity Model

**Document:** CAIC-AG0 · **Version:** 1.0 · **Status:** Normative · **Author:** Albert Shamin
**Domain:** AI agent governance and architecture
**Primary Scope:** Agent Profile scope, conformity model, agent classes, requirement levels, and Minimum Viable Conformance (MVC)
**Standard:** Controlled AI Core™ (CAIC Standard™) — Agent Profile

## 1. Purpose

CAIC-AG0 defines the Agent Profile — a specialized extension of Controlled AI Core™ (CAIC Standard™) for AI agents. This document establishes the relationship between the Agent Profile and CAIC Core (A1–A41), defines agent classes, the conformity model, requirement levels (**MUST**/**SHOULD**/**MAY**), Minimum Viable Conformance (MVC) for each class, and the integration of the Agent Profile with CAIC-A4 (validation), CAIC-A10 (audit), CAIC-A25 (evidence integrity), and CAIC-A39 (certification).

CAIC-AG0 introduces no new foundational execution principles. All CAIC Core principles remain in force: capability ≠ authority ≠ execution; fail-secure behavior; no implicit inheritance of authority; and execution-oriented governance.

## 2. Scope

**Level:** **MUST** · **Applicability:** all

CAIC-AG0 applies to:

- any AI agent within the scope of CAIC;
- single-agent and multi-agent systems;
- agent orchestration platforms;
- agent runtime environments;
- agent platforms provided as products;
- agentic workflows;
- autonomous and semi-autonomous agents;
- sub-agents and delegated agents.

This document applies to all deployment models: cloud, SaaS, on-premises, private cloud, edge, hybrid environments, air-gapped networks, and sovereign infrastructure.

## 3. Relationship to CAIC Core

**Level:** **MUST** · **Applicability:** all

The Agent Profile uses CAIC Core as its mandatory normative foundation and does not replace any A-protocol.

```text
CAIC Core (A1–A41) — normative foundation
        │
        ├── CAIC-AG0 — overview and conformity
        ├── CAIC-AG1 — governance and lifecycle
        ├── CAIC-AG2 — capability and autonomy manifest
        ├── CAIC-AG3 — identity, delegation and attestation
        ├── CAIC-AG4 — orchestration and authority composition
        ├── CAIC-AG5 — memory and state security
        ├── CAIC-AG6 — tools/MCP and external actions
        ├── CAIC-AG7 — observability, evaluation and red teaming
        ├── CAIC-AG8 — incident response and Kill Switch
        ├── CAIC-AG9 — certification and assurance
        ├── CAIC-AG10 — prompt and instruction governance
        ├── CAIC-AG11 — marketplace and distribution security
        └── CAIC-AG-Extended — extended high-assurance profile
```

Rules:

- AG **SHALL NOT** weaken any mandatory A-protocol requirement.
- AG **MAY** strengthen an A-protocol requirement.
- In the event of a conflict, the stricter requirement applies.
- AG **SHALL NOT** introduce a new foundational term where an equivalent term is already defined in CAIC Core.
- AG conformity requires conformity with CAIC Core within the applicable scope.

## 4. Definition of an AI Agent

**Level:** **MUST** · **Applicability:** all

An AI agent is a CAIC-governed AI-based system that:

- receives and processes input data or context;
- formulates a plan, decision, or sequence of actions;
- can initiate one or more actions within a governed process, including calls to tools, MCP, APIs, other agents, or external systems;
- has its own identity (A24, A27);
- has explicitly bounded execution authority (A18, A23);
- is governed by CAIC and subject to execution control.

An agent may perform only an informational function and have no authority to initiate external actions. Such an agent is classified as AG-C1 if it meets the other criteria in this definition. For AG-C1, an “action” means processing information and generating a response; an external action means invoking a tool, changing external state, sending a command to an external system, or initiating execution by another agent.

A system that has no independent identity or explicitly bounded execution authority is not a CAIC-governed agent and is not granted execution authority.

## 5. Agent Classes

**Level:** **MUST** · **Applicability:** all

Each governed agent **SHALL** be assigned one primary class. Classes reflect the risk and assurance profile, not a mutually exclusive list of technical capabilities.

| Class | Description | Baseline Protocol Applicability |
|---|---|---|
| AG-C1 — Informational | Processes information and generates responses; does not initiate external actions or side effects | AG1, AG3, AG7, AG8, AG10 |
| AG-C2 — Tool-Using | Invokes tools/MCP within a bounded authority scope | AG1–AG3, AG6–AG8, AG10 |
| AG-C3 — Delegating | Creates sub-agents or delegates tasks to them | AG1–AG4, AG6–AG10 |
| AG-C4 — Persistent | Retains memory or state across sessions | AG1–AG10 |
| AG-C5 — Multi-Agent Orchestrator | Manages a multi-agent workflow | AG1–AG10 |
| AG-C6 — Highly Autonomous | Has Effective Autonomy L3 (below L4) and/or performs actions with significant consequences, unless the Class D criterion applies. Consequence significance is assessed with regard to Impact & Criticality under A2 §21 and the applicable A7 risk classification. | AG1–AG10 + AG-Extended (partially, according to the AG-Extended §5 matrix) + enhanced A34, A6, A35 |
| AG-C7 — Class D | Highest CAIC control profile | AG1–AG11 + AG-Extended (in full, subject to the explicit applicability conditions of individual requirements) |

**Conditional Protocol Applicability Rule.** The baseline matrix does not override explicit conditions and thresholds in normative AG sections. In particular:

- AG5: for AG-C1…AG-C3, only the expressly specified baseline controls for transient working memory/cache apply; persistent-memory requirements apply from AG-C4+.
- AG6: requirements for tools, MCP, and external actions are activated when they are actually used; the absence of such functions does not create a fictitious obligation to implement them.
- AG9: assurance requirements are part of the baseline set for AG-C3+; AG9 may also apply to any class where the profile is voluntarily adopted. Certification procedures and claims apply only when certification is sought or a corresponding claim is made.
- AG10: applicable requirements are activated when prompts or instructions affect agent behavior.
- AG11: applies to any class where a marketplace, external distribution, vendor-supplied agent, or embedded agent is used. If no distribution takes place, AG11 does not become mandatory solely because of a higher class; C1 requirements and enhanced thresholds are defined by the relevant AG11 sections.

For AG-C7, the requirement to apply the full AG1–AG11 set means applying all requirements whose conditions are met; it does not override explicit non-applicability conditions in the relevant AG protocol (for example, the absence of distribution activity under AG11).

**Class Assignment Rule.** If an agent meets the criteria for multiple classes, it **SHALL** be assigned the highest applicable class in the C1–C7 order. This rule does not mean that classes form a cumulative model of technical capabilities: lower-class requirements apply only to the extent specified in the applicability matrix and the relevant protocols. Additional agent features activate applicable requirements regardless of the primary class.

**Additional Applicability Triggers.** Regardless of the primary class:

- use of tools, MCP, or external actions activates applicable AG6 requirements;
- delegation, creation of sub-agents, or transfer of tasks to another agent activates applicable AG3 and AG4 requirements;
- use of transient working memory or cache within a session activates the baseline AG5 requirements expressly specified for transient state in §2; this does not activate persistent retention/eDiscovery requirements;
- memory or state retained across sessions activates applicable AG5 requirements;
- processing of prompts and instructions activates applicable AG10 requirements;
- use of a marketplace or external distribution activates applicable AG11 requirements;
- multi-agent composition activates applicable AG4, AG7, and AG8 requirements in accordance with the applicability markers in those protocols;
- access by two or more agents to a shared or externally accessible mutable resource activates the conditional requirements of **AG4 §8.1**, regardless of class; this does not extend the other AG4 requirements to AG-C1/AG-C2;
- use of memory as a vector for oversight interference activates **AG5 §10.1** from AG-C2+; this does not extend the other requirements of the AG5 persistent-memory profile to AG-C1…AG-C3;
- memory deletion as part of incident response or release of a legal hold activates forensic deletion evidence under **AG5 §11.1** from AG-C3+;
- investigation of an oversight-tampering incident involving memory activates memory forensics under **AG5 §11.2** from AG-C3+;
- memory eDiscovery is activated under **AG5 §7** from AG-C5+.

Class D is an agent that meets at least one of the following criteria:

1. Effective Autonomy ≥ L4 under CAIC-A2;
2. the ability to cause irreversible external effects whose consequence significance meets the consequence and reversibility factors under CAIC-A2 §21 and the critical-significance and restoration criteria under CAIC-A7 §12.1. Technical irreversibility alone SHALL NOT satisfy this criterion; or
3. the Lethal Trifecta, where the external action capability can cause effects meeting the consequence-significance conditions in criterion 2.

An agent meeting at least one of these criteria **SHALL** be classified as AG-C7 and comply with AG1–AG11 and AG-Extended in full, subject to the explicit applicability conditions of individual requirements; the full set of A-controls is determined in accordance with the Applicability Record, without prejudice to the explicit minimums for AG-C7 in §8.7.

Class D is an agent assurance classification and **SHALL NOT** assign or change an A7 Risk Class. Facts underlying a Class D criterion **SHALL** be considered in the A7 risk assessment where relevant; A7 remains the sole authority for Risk Class. Agent class **SHALL NOT** expand the Autonomy Ceiling under A2. Higher risk may strengthen requirements, but it cannot lower the class or mandatory controls.

## 6. Agent Map

**Level:** **MUST** · **Applicability:** AG-C3+

An organization operating AG-C3 or higher agents **SHALL** maintain an Agent Map — a machine-readable graph representation of the agent ecosystem.

The Agent Map **SHALL** include:

- agents from the Agent Registry (AG1);
- agent ↔ agent relationships (delegation, invocation, message exchange);
- agent ↔ human relationships (owner, Sponsor, operator, approver);
- agent ↔ data relationships (memory, RAG, data scope);
- agent ↔ tools/MCP relationships;
- agent ↔ external systems relationships;
- agent ↔ runtime environment relationships;
- trust boundaries and authority boundaries.

The Agent Map **SHALL** be machine-readable, versioned, updated upon material changes, and consistent with the Orchestration Map (AG4) and Agent BOM (AG1).

The Orchestration Map under AG4 is an operational representation/subgraph of the Agent Map for the orchestration domain; it does not replace the Agent Map or Agent Registry and does not create a separate competing registry. The Agent Map **SHALL** remain consistent with the authoritative Agent Registry record and the Agent BOM contents.

The Agent Map is a mandatory source for AG4 (Orchestration Map), AG7 (observability), and AG8 (containment scope).

For AG-C1 and AG-C2, an Agent Registry record **SHALL** be maintained. A graph visualization of the ecosystem for these classes **MAY** be created voluntarily; it is not a mandatory Agent Map and does not replace the Agent Registry.

## 7. Requirement Level System

### 7.1. Purpose

**Level:** **MUST** · **Applicability:** all

Each AG requirement has a level that defines its role in conformity assessment. The level does not cancel the requirement; it establishes whether fulfilment is mandatory.

### 7.2. Levels

**Level:** **MUST** · **Applicability:** all

| Level | Meaning | Consequence |
|---|---|---|
| **MUST** | Mandatory baseline requirement | Failure to fulfil constitutes nonconformity |
| **SHOULD** | Target requirement | Non-fulfilment is recorded as a GAP with a remediation plan; it becomes mandatory in the cases specified in this section |
| **MAY** | Optional capability | Not required for baseline conformity; may increase the assurance level |

Rules:

- **MUST** is mandatory for the classes specified in the applicable AG protocol.
- **SHOULD** becomes mandatory for AG-Level 3+ and for deployments with a HIGH or CRITICAL Risk Class.
- For AG-Level 1–2, a **SHOULD** requirement **MAY** remain unfulfilled only if a documented GAP exists and the Sponsor accepts that GAP, unless the relevant protocol or applicability condition establishes a stricter rule.
- For AG-Level 3+ and HIGH/CRITICAL, Sponsor acceptance of a GAP does not by itself waive the mandatory nature of **SHOULD**. An exception is permitted only where it is expressly provided by the relevant normative requirement.
- **MAY** never becomes mandatory solely because of the agent class, AG-Level, or Risk Class. If another normative document expressly requires a particular capability, that requirement must be designated separately as **MUST**.
- Risk acceptance or a GAP does not authorize bypassing **MUST**, mandatory technical safety controls, or CAIC prohibitions.
- Where a **SHOULD** requirement is elevated to **MUST** under §§7.2 or 7.5, it **SHALL** be treated as **MUST** for the applicable assessment scope. Its non-fulfilment **SHALL** constitute nonconformity and **SHALL NOT** be accepted as a Sponsor-approved GAP or treated as a discretionary deviation. A Sponsor-approved GAP **MAY** apply only where the requirement remains **SHOULD** and the applicable provisions of this section permit such acceptance.

### 7.3. Relationship to Conformity

**Level:** **MUST** · **Applicability:** all

```text
Agent Profile Conformity =
    CAIC Core Conformity
    AND all applicable AG-level MUST requirements
    AND applicable AG-level SHOULD requirements
      elevated to mandatory by AG-Level or Risk Class
    AND AG-Extended to the required extent:
      AG-C6 — partial, strictly according to the AG-Extended §5 matrix;
      AG-C7/Class D — full;
      CRITICAL regardless of class — full;
      Regulated High-Assurance regardless of class — full
```

**MAY** requirements are not part of baseline conformity unless a separate normative requirement expressly provides otherwise.

### 7.4. Applicability by Class

**Level:** **MUST** · **Applicability:** all

Each **MUST**/**SHOULD**/**MAY** requirement **SHALL** have a class marker: AG-C2+, AG-C4+, AG-C6+, etc. The AG-C2+ marker means applicability to AG-C2 and all higher classes. A requirement without a marker applies to all classes.

The matrix in §5 defines baseline protocol applicability to classes. Applicability markers within each AG protocol define the applicability of individual requirements and take precedence for the relevant provisions. MVC in §8 cannot exclude a requirement that the applicable AG protocol expressly designates as **MUST**.

### 7.5. Applicability by Deployment Conditions

**Level:** **MUST** · **Applicability:** all

Certain requirements apply under specific deployment conditions:

- **Sovereign** — a sovereign, jurisdiction-restricted, or air-gapped deployment;
- **Regulated** — regulated sectors (financial services, healthcare, public sector, critical infrastructure). This condition activates only requirements that expressly carry the **Regulated** applicability marker; it does not by itself designate a deployment as **Regulated High-Assurance** or trigger full AG-Extended. Regulated High-Assurance is a separate deployment designation under CAIC-AG-Extended §§2–3;
- **CRITICAL** — Risk Class CRITICAL under A7. This condition and Class D under §5 are independent determinations: Class D does not by itself assign or change the A7 Risk Class, and A7 CRITICAL does not by itself assign Class D;
- **Defense** — a deployment operated by a defense-sector organization or supporting an officially designated defense or national-security mission to which special mandatory requirements under law, regulation, contract, or an approved Compliance Profile apply. The basis for applicability **SHALL** be stated in the Applicability Record, taking into account the regulatory context under A7 §12.3. The Defense marker does not by itself mean Risk Class CRITICAL or Sovereign.

Where a requirement has such a condition marker, it applies only to deployments meeting that condition. In such deployments, a **SHOULD** requirement becomes **MUST**. A **MAY** requirement does not become **MUST** solely because of a conditional marker; to be mandatory, it must be expressly designated as **MUST**.

If a requirement has multiple conditions or markers, all corresponding conditions apply; in the event of conflict, the stricter normative requirement applies.

### 7.6. Assessor Rules

**Level:** **MUST** · **Applicability:** assessors

The assessor **SHALL** record the level of each assessed requirement.

- Failure to fulfil a **MUST** constitutes nonconformity.
- Failure to fulfil a **SHOULD** is recorded as an observation/GAP; closure requires remediation or permitted, documented acceptance of the GAP.
- Failure to fulfil a **MAY** is an observation and does not affect baseline conformity.

The assessor **SHALL** separately record the agent class, AG-Level, Risk Class, conditional applicability markers, and the scope of AG-Extended.

## 8. Minimum Viable Conformance (MVC) by Agent Class

**Level:** **MUST** · **Applicability:** all

MVC defines the minimum set of requirements necessary for baseline conformity of an agent in the relevant class. MVC is a minimum threshold, not an exhaustive list of requirements.

Satisfying MVC alone does not constitute full conformity with the Agent Profile. A full conformity claim requires fulfilment of all applicable **MUST** requirements and all **SHOULD** requirements elevated to mandatory under §7 and the applicable protocols.

### 8.1. MVC for AG-C1 — Informational

**Level:** **MUST** · **Applicability:** AG-C1

| Area | **MUST** |
|---|---|
| AG1 | Agent Registry record; Agent BOM; lifecycle state; Sponsor; validated use case |
| AG3 | Unique identity; Level 1 attestation |
| AG6 | Not applicable where the agent genuinely does not initiate tools/MCP or external actions |
| AG7 | Baseline telemetry under AG7 §5; PolicyDecision minimum under AG7 §4.1; baseline decision-record fields for AG-C1. A full Agent Decision Trace is not required for AG-C1 |
| AG8 | Baseline incident-response requirements and preservation of the ability to stop execution, applicable to all governed agents |
| AG10 | Prompt classification; versioning; prompt integrity (hash); Prompt Trust Hierarchy |

AG-C1 does not require an ACM under AG2, because AG2 establishes ACM applicability from AG-C2. If an implementation voluntarily maintains a manifest for AG-C1, it does not change the agent class or create additional authority.

**SHOULD** for AG-C1:

- staging quality assessment;
- lifecycle automation;
- continuous evaluation (monthly).

Not required for AG-C1 where the corresponding function is genuinely absent:

- Access Package and tool scope;
- Delegation Chain;
- Agent Map;
- cross-session memory controls;
- inline control of external actions;
- marketplace functionality;

### 8.2. MVC for AG-C2 — Tool-Using

**Level:** **MUST** · **Applicability:** AG-C2

| Area | **MUST** |
|---|---|
| AG1 | All applicable AG-C1 **MUST** requirements; discovery and recording of tool scope |
| AG11 | Agent Package manifest, signing, distribution provenance and A31 integration where distribution occurs (AG11 §§5, 6, 8 and 14); Consumer Verification Gate where an agent is consumed from a publisher (AG11 §9); baseline identity and revocation requirements where distribution occurs (AG11 §§2 and 10) |
| AG2 | ACM; Access Package; separation of organization-level and agent-specific policies (AG2 §5.1); action-level policy; budget control |
| AG3 | Level 2 attestation; task-scoped credentials (AG3 §6.3); Enterprise IdP integration where an Enterprise IdP is used; downstream credential isolation when managed connectors are used |
| AG6 | Tool/MCP scope in the ACM; tenant-wide MCP allowlist; detection of tool escalation; single-layer inline enforcement; enforcement independence from the agent; deny actions when the policy plane is unavailable unless they can be safely evaluated using a locally available, cryptographically verified and currently valid compiled enforcement artifact, in accordance with AG6 §16.1; §12.11 prohibition of oversight interference (direct); §12.12 Control Plane integrity protection |
| AG7 | PolicyDecision minimum under AG7 §4.1 for each enforcement check; baseline telemetry under AG7 §5; a full Agent Decision Trace is not required before AG-C3+ |
| AG8 | Applicable baseline incident-response and stop controls; stop-level requirements according to AG8 applicability markers |
| AG10 | Prompt classification (P-C1…P-C4); bidirectional secret detection for P-C3/P-C4; agent-level prompt-injection protection |

**SHOULD** for AG-C2:

- continuous evaluation (weekly; an additional stricter AG0 **SHOULD** that does not change the baseline applicability of AG7 §13.3 from AG-C4+).

Not required unless activated by a separate trigger/marker:

- dual-layer enforcement;
- kernel sandbox;
- Unified Agent Gateway;
- centralized LLM routing;
- Delegation Chain;
- Agent Map;
- cross-session memory security;

### 8.3. MVC for AG-C3 — Delegating

**Level:** **MUST** · **Applicability:** AG-C3

| Area | **MUST** |
|---|---|
| AG1 | All applicable AG-C2 **MUST** requirements; Tool Contract (AG1 §5.3); endpoint metadata discovery; §12.3 Cryptographic Proof of Non-Execution; §12.4 Orphaned Agent Detection |
| AG2 | Two-level policy separation; Contract Check |
| AG3 | Delegation Chain; credentials at each hop; no authority escalation; task-scoped credentials; Enterprise IdP integration where used; §6.5 Cryptographic Intent Binding |
| AG4 | Orchestration Map; authority-composition check (formula); detection of authority accumulation; prevention of trust laundering |
| AG6 | Dual-layer enforcement; latency-bounded inline control (≤100 ms); call-origin verification; multidimensional granularity (binary/destination/method/path); verified enforcement; §12.11 prohibition of oversight interference (indirect) |
| AG7 | Decision-to-trace correlation; §20.1 control-degradation detection |
| AG8 | Applicable stop levels and delegation revocation according to AG8 applicability markers |
| AG10 | Extended filter set (jailbreak, malicious URLs; AG10 §12.6) |

**SHOULD** for AG-C3:

- Agent Hub and semantic discoverability (AG1 §§3.3, 4.5);
- Policy Templates and Continuous Permission Right-Sizing (AG2 §§4, 6.2);
- On-Behalf-Of Identity, Risk-Based Conditional Access, and JIT Access (AG3 §§4.10, 9, 10);
- verified MCP Registry, MCP Runtime Contract, and per-identity grants/rate limits (AG6 §§3.1–3.2, 5.1);
- Agent Map visualization and detection of divergence points (AG7 §§4.2, 6);
- cross-provider audit correlation (AG7 §4.4);
- business-KPI observability and call-intent logging (AG7 §§16.1–16.2);
- unified agent security-posture assessment (AG7 §19);
- semantic alignment with intent for consequential tool calls (AG6 §8.3);
- configurable guardrail layer and Semantic Intent Verification (AG10 §13.1);
- separation of the Supervisor process;
- separation of enforcement into a distinct process/trust domain (AG6 §12.5);
- Watchdog independence (AG6 §12.13);
- a unified Agent Gateway;
- centralized LLM routing;
- continuous evaluation (daily);

### 8.4. MVC for AG-C4 — Persistent

**Level:** **MUST** · **Applicability:** AG-C4

| Area | **MUST** |
|---|---|
| AG1 | All applicable AG-C3 **MUST** requirements; multi-source synchronization and import with provenance (AG1 §§4.1–4.3); OTel-based discovery; out-of-process, kernel-level discovery; §12.1 Dormant Agent Discovery; §12.4 Orphaned Agent Detection |
| AG2 | Verifiable formal policy only where the relevant AG2 requirement expressly establishes **MUST** for AG-C4; compiled enforcement artifact |
| AG3 | Cryptographic agent identity; credential-mode classification |
| AG4 | §11 MAS Failure Response |
| AG5 | Memory classes; memory classification; memory isolation; poisoning detection; retention automation; deletion verification; session-level execution isolation; per-agent execution harness; baseline kernel sandbox |
| AG6 | Deny actions when the policy plane is unavailable, unless they can be safely evaluated using a locally available, cryptographically verified and currently valid compiled enforcement artifact, in accordance with AG6 §16.1; §12.13 Watchdog independence |
| AG7 | Continuous evaluation; §21 detection of MAS failure modes (miscoordination, conflict) |
| AG8 | AG-K4 Orchestration Kill (AG8 §4); cross-cloud stop propagation for multi-cloud deployments (AG8 §8) |
| AG9 | Continuous Certification Record under **AG9 §12** |
| AG10 | Context-layer separation |

Lower stop levels AG-K1, AG-K2, AG-K3 and AG-K5 remain inherited from AG-C3 under §8.3. AG-K4 Orchestration Kill is explicitly listed for MVC clarity; its applicability to AG-C4+ is already covered by the class-relative inheritance under §8.3. Cross-cloud stop propagation for multi-cloud deployments is listed separately because the wording of §8.3 on stop levels and delegation revocation does not by itself cover it. AG-K6 Fleet Kill remains SHOULD for AG-C4+ as stated in the SHOULD section below, with escalation under AG-Extended §5 where applicable.

**SHOULD** for AG-C4:

- structured memory extraction (AG5 §7.1);
- formal policy verification (AG2 §7.1; **SHOULD** from AG-C4+, unless elevated to **MUST** by AG-Extended or another applicable condition);
- unified enforcement model and framework-neutral orchestration (AG4 §§4.1–4.2);
- baseline evaluator library and configurable evaluation criteria (AG7 §§13.10–13.11);
- end-to-end lineage and unified agent security-posture assessment (AG7 §§17, 19);
- per-identity grants and rate limits;
- Fleet Kill (AG-K6) as **SHOULD** under AG8 §4; for CRITICAL and other applicable Extended scopes, it is elevated to **MUST** under AG-Extended §5;
- closed-loop improvement;
- continuous multi-source auto-synchronization (AG1 §4.4).

Hardware isolation, autonomous containment, continuous adversarial probing, and fleet-kill requirements apply only to the extent expressly established by AG protocols or AG-Extended. AG-C4 class alone does not activate AG-Extended.

### 8.5. MVC for AG-C5 — Multi-Agent Orchestrator

**Level:** **MUST** · **Applicability:** AG-C5

| Area | **MUST** |
|---|---|
| AG1 | All applicable AG-C4 **MUST** requirements; governed catalog; staging validation with quality scoring |
| AG4 | Full orchestration and authority-composition controls applicable to a multi-agent orchestrator |
| AG5 | Memory eDiscovery under §§7 and 7.2 |
| AG7 | Continuous adversarial probing; bias assessment; simulation assessment; §21.3 Collusion Detection |
| AG8 | AG-K1…AG-K4 stop levels; mandatory AG-K5 Tenant Agent Kill (AG8 §4); delegation revocation; cross-cloud stop propagation for multi-cloud deployments (AG8 §8); closed-loop remediation; §10 full autonomous containment for threshold-qualified critical triggers, including MAS_COLLUSION_DETECTED, OVERSIGHT_TAMPERING_ATTEMPT, and CONTROL_TAMPERED, subject to AG8 §10 thresholds and conditions |

**SHOULD** for AG-C5:

- Agent Hub (AG1 §3.3);
- reporting evaluation for Sponsor/AISO (AG7 §13.9);
- marketplace revocation propagation;
- identity federation between organizations;
- built-in agent management;
- Fleet Kill (AG-K6) as **SHOULD** under AG8 §4; for CRITICAL and other applicable Extended scopes, it is elevated to **MUST** under AG-Extended §5.

### 8.6. MVC for AG-C6 — Highly Autonomous

**Level:** **MUST** · **Applicability:** AG-C6

| Area | **MUST** |
|---|---|
| All | All applicable AG-C5 **MUST** requirements |
| AG2 | Formal policy verification — **MUST** to the extent specified for AG-C6 by AG-Extended §§4.1 and 5 |
| AG3 | Level 3 attestation (AG3 §5) |
| AG8 | Hardware-isolated enforcement — **MUST** for AG-C6 under AG-Extended §§4.5 and 5; AG-K6 Fleet Kill — **MUST** under AG-Extended §5 |
| AG9 | GRC Evidence Profile for regulated deployments |
| AG10 | Full P-C4 prompt governance; semantic-intent assurance (AG10 §13.1); prompt change control and blocking of confirmed material violations (AG10 §9) |

**SHOULD** for AG-C6:

- inline-enforcement latency target ≤50 ms (AG6 §12.1).

Fleet Kill (AG-K6), hardware-isolated enforcement, independent continuous probing, and other AG-Extended controls are mandatory for AG-C6 to the extent they are marked **MUST** for AG-C6 in the AG-Extended §5 matrix; they **SHALL NOT** be redundantly listed as **SHOULD**.

AG-C6 requires partial conformity with AG-Extended. The set of controls mandatory for AG-C6 is determined exclusively by the AG-Extended §5 matrix; every row marked **MUST** for AG-C6 is mandatory. The Applicability Record **SHALL** record applicable deployment conditions and evidence of fulfilment, but **SHALL NOT** exclude, weaken, or replace a mandatory control in that matrix.

### 8.7. MVC for AG-C7 — Class D

**Level:** **MUST** · **Applicability:** AG-C7

AG-C7 means full conformity with AG1–AG11, including all applicable **MUST** and **SHOULD** requirements, and full conformity with AG-Extended.

Class D conformity requires:

- fulfilment of every applicable **MUST** in AG1–AG11;
- fulfilment of every applicable **SHOULD** in AG1–AG11;
- fulfilment of a **MAY** where that specific **MAY** is expressly made mandatory by an applicable GRC Evidence Profile or another normative requirement;
- Continuous Certification Record (**AG9 §12**);
- full AG-Extended;
- testing under **CAIC-A4** relied upon to establish AG-C7 conformity **SHALL** meet at least the HIGH-level testing-independence requirement specified in **CAIC-A4 §35**, regardless of the A7 Risk Class. Where **CAIC-A4 §35** imposes the stricter CRITICAL-level independence requirement, it **SHALL** continue to apply;
- evidence under **CAIC-A25** relied upon to establish AG-C7 conformity **SHALL** be capable of verification without trust in the component that originally created it, as required by **CAIC-A25 §29**, regardless of the A7 Risk Class. This additional requirement does not replace **CAIC-A25 §29.1** where evidence is submitted for **CAIC-A39** certification;
- the full set of A-controls according to the Applicability Record.

Sponsor acceptance of a GAP **SHALL NOT** be used to bypass mandatory Class D requirements.

### 8.8. Consolidated MVC Matrix

**Level:** Informative · **Applicability:** all

| Requirement Family | C1 | C2 | C3 | C4 | C5 | C6 | C7 |
|---|---|---|---|---|---|---|---|
| Registry + BOM + lifecycle + Sponsor | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| ACM + Access Package | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Identity + attestation | L1 | L2 | L2 | L2 | L3 | L3 | L4 |
| Delegation Chain + Intent Binding | — | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| Orchestration Map | — | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| Memory security | — | — | — | ✓ | ✓ | ✓ | ✓ |
| Tool/MCP enforcement | — | single-layer | dual-layer | dual-layer | dual-layer | dual + hardware (Extended) | dual + hardware |
| Inline latency-bounded | — | — | ✓ (100ms) | ✓ | ✓ | **SHOULD** (≤50 ms; **MUST** where elevated under §7.2) | **MUST** (≤50 ms) |
| Oversight Tampering Prohibition | — | direct | direct + indirect | ✓ | ✓ | ✓ | ✓ |
| Control Plane Integrity | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Watchdog Independence | — | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| PolicyDecision minimum (AG7 §4.1) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Full Agent Decision Trace (AG7 §4) | — | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| Continuous evaluation (AG0 SHOULD for C1–C3; AG7 §13.3 baseline from C4+) | monthly | weekly | daily | weekly | daily | near-RT + independent evaluation harness (AG7 §13.4) | near-RT + independent evaluation harness (AG7 §13.4) |
| Autonomous containment | — | — | — | — | ✓ | ✓ | ✓ |
| Continuous probing | — | — | — | — | ✓ | ✓ + independent probing assessor (AG-Extended §4.10) | ✓ + independent probing assessor (AG-Extended §4.10) |
| Independent adversarial assessment (AG9 §7.3; AG-C6+, CRITICAL) | — | — | — | — | — | MUST | MUST |
| MAS failure detection | — | — | — | miscoordination + conflict | + collusion | + collusion | + collusion |
| Marketplace / distribution (AG11; thresholds per section) | if used | if used | if used | if used | if used | if used | if used |
| GRC Evidence Profile | regulated | regulated | regulated | regulated | regulated | regulated | regulated |
| AG-K5 tenant-scoped kill | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| AG-K6 fleet/environment kill | — | — | — | **SHOULD** | **SHOULD** | **MUST** (Extended) | **MUST** (Class D / Extended) |
| Hardware-Isolated Enforcement | — | — | — | — | — | **MUST** (Extended) | **MUST** (Extended) |
| Extended Profile | — | — | — | — | — | partial | full |

The matrix is a summary. In the event of a discrepancy, the applicability markers of the specific AG requirement and the rules in §§7.4–7.5 apply. Regardless of class, CRITICAL and Regulated High-Assurance deployments require full AG-Extended; Regulated deployments (without High-Assurance status) require the GRC Evidence Profile under AG9 §11, but not automatically full AG-Extended. Marketplace/distribution applies to any class where the relevant activity occurs; specific controls and thresholds are defined by AG11.

## 9. Agent Profile Conformity Model

**Level:** **MUST** · **Applicability:** all

```text
Agent Profile Conformity =
    CAIC Core Conformity (applicable A-protocols)
    AND applicable Agent Class MUST requirements
    AND SHOULD requirements made mandatory by AG-Level or Risk Class
    AND AG-Extended to the required extent:
      AG-C6 — partial, strictly according to the AG-Extended §5 matrix;
      AG-C7 — full;
      CRITICAL regardless of class — full;
      Regulated High-Assurance regardless of class — full
```

No single conformity level is sufficient by itself. The Agent Profile does not replace CAIC Core, and CAIC Core does not waive the additional requirements of the Agent Profile.

## 10. Requirements for a Conformity Claim

**Level:** **MUST** · **Applicability:** all

An implementation claiming conformity with the CAIC Agent Profile **SHALL**:

- determine the agent class (§5);
- determine the applicable AG profiles and conditional requirements;
- determine the AG-Level and Risk Class;
- achieve CAIC Core conformity in accordance with A12 G0;
- fulfil all applicable AG-level **MUST** requirements;
- fulfil **SHOULD** requirements elevated to mandatory under §7 and the applicable protocols;
- document permitted GAPs and their Sponsor acceptance where allowed;
- claim AG-Extended only when the required scope of conformity has been achieved;
- provide evidence in accordance with A10 and A25;
- undergo reassessment upon material changes (A13);
- make no AG conformity claim without CAIC Core conformity;
- maintain an Agent Map for AG-C3+ (§6).

## 11. Agent Profile Levels

**Level:** **MUST** · **Applicability:** all

AG-Level is an assurance and conformity-maturity level. It is not an agent class, autonomy level, or risk class. Agent class determines requirement applicability; AG-Level determines the assurance threshold and affects whether **SHOULD** requirements become mandatory under §7.

| Level | Typical Applicability | Main Requirements |
|---|---|---|
| AG-Level 1 | AG-C1 | Identity, Registry record, observability, baseline prompt governance |
| AG-Level 2 | AG-C2, AG-C3 | Tool/MCP control, delegation, and Agent Map for AG-C3 |
| AG-Level 3 | AG-C4, AG-C5 | Memory security, multi-agent authority algebra, red teaming, full Agent Map |
| AG-Level 4 | AG-C6, AG-C7 | High-autonomy and Class D controls, adversarial security assessment; cryptographic evidence under applicable requirements — for example, AG3 §5 attestation, signing and verification of the ACM/enforcement artifact under AG2 §7.3, per-hop/task credential binding under AG3 §§6.1–6.3, and intent binding under AG3 §6.5. Only the corresponding source conditions and thresholds apply; this row does not create a separate universal package |
| AG-Extended | AG-C6 (partial under AG-Extended §5), AG-C7 (full), CRITICAL (full regardless of class), Regulated High-Assurance (full) | Formal verification, hardware isolation, Supervisor separation, unified gateway, continuous probing, fleet kill — to the extent specified in the Applicability Record |

The applicability shown is typical and does not automatically assign an AG-Level based solely on agent class. The organization **SHALL** record the AG-Level in the Applicability Record and justify it with regard to agent class, risk, autonomy, and actual controls. A single Applicability Record created under A12 §7 (G0) and updated under A7 §16 is used; AG0 does not create a separate record or assign a different approval authority. The AG-Level cannot be below a minimum expressly established by an applicable normative requirement. The typical class-to-AG-Level relationship in the table above does not itself establish a mandatory minimum; absent an explicit threshold, an assessor **SHALL NOT** infer one by analogy.

For a CRITICAL deployment, AG-Extended **SHALL** apply in full regardless of agent class. The same requirement applies to Regulated High-Assurance deployments. The Applicability Record **SHALL** document the basis for classification, applicable deployment conditions, and evidence of fulfilment; it **SHALL NOT** reduce the scope of AG-Extended established by CAIC-AG-Extended §§2–5. A regulated deployment without High-Assurance status requires the GRC Evidence Profile under AG9 §11, but not automatically full AG-Extended.

## 12. Typical Implementation Architectures

**Level:** Informative · **Applicability:** all

The CAIC Agent Profile is vendor-neutral. An implementation **MAY** use:

- a managed agent runtime;
- a proprietary runtime;
- a control plane for managing agents as a product;
- open-source components;
- a hybrid architecture.

The choice of architecture does not change the applicable A and AG requirements. Conformity assessment considers the actual controls and implementation evidence; use of a particular product does not, by itself, demonstrate or replace conformity.

## 13. Alignment with Industry Practices

**Level:** Informative · **Applicability:** all

The CAIC Agent Profile standardizes agent-governance practices, including registry, lifecycle, identity, Access Package, observability, tool control, and incident containment. The Agent Profile is not derived from a specific product, is vendor-neutral, and does not imply product endorsement.

## 14. Deployment Requirements

### 14.1. Air-Gap Capability

**Level:** **MUST** · **Applicability:** Sovereign, Regulated, Defense

The Control Plane **SHALL** support deployment in an air-gapped environment without mandatory outbound network traffic or a mandatory cloud dependency. External telemetry transmission **SHALL** be optional and policy-controlled; telemetry export controls are defined in AG7 §14.3.

This requirement applies to sovereign, regulated, and defense deployments. The implementation **SHALL** provide local governance and evidence storage, as well as offline signature verification. Updates and synchronization **MAY** be performed through a controlled offline process. If a specific deployment requires an external dependency, it **SHALL** be explicitly recorded in the Applicability Record and **SHALL NOT** conflict with the mandatory restrictions of the applicable operating regime.

### 14.2. Runtime Placement as a Sovereignty Control

**Level:** **MUST** · **Applicability:** Sovereign, Regulated, Defense

Runtime placement (public cloud, VPC, on-premises, behind a firewall) **SHALL** be controlled and **SHALL NOT** change without re-authorization. A placement change **SHALL** trigger a sovereignty assessment (A33, A41) and **SHALL NOT** occur silently.

### 14.3. Harness- and Model-Independent Enforcement

**Level:** **MUST** · **Applicability:** all

The enforcement architecture **SHALL** be independent of any specific agent framework (harness) or model. The implementation **SHALL** provide standardized interfaces or adapters that allow CAIC controls to be applied without mandatory migration to a specific framework or model.

For each supported adapter, completeness of applicable controls **SHALL** be established against the verified-enforcement criteria in AG6 §12.7; evidence **SHALL** demonstrate the ability to block the relevant class of requests, not merely observe them. An unsupported or unverified adapter **SHALL NOT** be allowed to bypass enforcement: if execution cannot be routed through a verified control path, execution **SHALL** be blocked (DENY) in accordance with AG6 §§16 and 16.1; an undefined “safe mode” **SHALL NOT** be used as authorization to execute.

This requirement means architectural independence and no lock-in to a single vendor; it does not claim an unprovable guarantee of compatibility with every existing or future model and framework.

## 15. Core Invariants

**Level:** **MUST** · **Applicability:** as specified in each row

| # | Invariant | Applicability |
|---|---|---|
| 1 | The Agent Profile **SHALL NOT** replace CAIC Core | all |
| 2 | The Agent Profile **SHALL NOT** weaken A-protocols | all |
| 3 | Every governed agent **SHALL** have an explicitly assigned class | all |
| 4 | Agent class **SHALL** determine baseline applicability of AG profiles, taking feature triggers into account | all |
| 5 | AG conformity **SHALL** require conformity with CAIC Core | all |
| 6 | Class D **SHALL** fully conform to AG1–AG11 and AG-Extended | AG-C7 |
| 7 | Agent class **SHALL NOT** reduce the Risk Class under A7 | all |
| 8 | Agent class **SHALL NOT** expand the Autonomy Ceiling under A2 | all |
| 9 | The Agent Map **SHALL** be mandatory | AG-C3+ |
| 10 | In the event of a conflict, the stricter requirement **SHALL** apply | all |
| 11 | The Control Plane **SHALL** support air-gapped deployment | Sovereign, Regulated, Defense |
| 12 | Runtime placement **SHALL** be controlled | Sovereign, Regulated, Defense |
| 13 | Enforcement **SHALL** be architecturally independent of a specific harness and model | all |
| 14 | Every requirement **SHALL** have a Requirement Level | all |
| 15 | MVC **SHALL** be fulfilled but does not replace all applicable requirements | all |
| 16 | AG-Extended **SHALL** be claimed only when the claimed scope has been fully achieved | if claimed |
| 17 | **SHOULD** **SHALL** become **MUST** only under the expressly established rules in §7 | all |
| 18 | **MAY** **SHALL NOT** become **MUST** solely because of a conditional marker | all |
| 19 | **SHOULD**/**MAY** **SHALL NOT** be elevated to a stricter level without an express normative basis | all |

## 16. Prohibited Anti-Patterns

**Level:** **MUST** · **Applicability:** as specified in each row

| Anti-Pattern | Status | Applicability |
|---|---|---|
| Claiming AG conformity without Core conformity | PROHIBITED | all |
| Using AG to weaken an A-requirement | PROHIBITED | all |
| Agent without an assigned Agent Class | PROHIBITED | all |
| Using Class D classification to set, lower or waive an A7 Risk Class | PROHIBITED | all |
| Introducing a new foundational term instead of using a Core term | PROHIBITED | all |
| Presenting AG as a separate standard instead of an extension of CAIC Core | PROHIBITED | all |
| Ignoring AG1–AG11 for Class D | PROHIBITED | AG-C7 |
| Absence of an Agent Map for AG-C3+ | PROHIBITED | AG-C3+ |
| Declaring a specific product to be a mandatory implementation method | PROHIBITED | all |
| Mandatory cloud dependency in a regime requiring air-gapping | PROHIBITED | Sovereign, Regulated, Defense |
| Silent change of Runtime placement | PROHIBITED | Sovereign, Regulated, Defense |
| Mandatory enforcement lock-in to a single framework or model | PROHIBITED | all |
| Requirement without a Requirement Level | PROHIBITED | all |
| MVC not fulfilled for the claimed class | PROHIBITED | all |
| Claiming AG-Extended without assessing the full claimed scope | PROHIBITED | if claimed |
| Using GAP acceptance to bypass a **MUST** or mandatory safety control | PROHIBITED | all |
| Assigning a lower class when criteria for a higher class are met | PROHIBITED | all |
| Representing an unverified adapter as a controlled execution path | PROHIBITED | all |
| Elevating **SHOULD** to **MUST** or **MAY** to **SHOULD** without an express normative basis | PROHIBITED | all |

## 17. Requirement Level Summary (AG0)

| Section | Level | Applicability |
|---|---|---|
| §2 Scope | **MUST** | all |
| §3 Relationship to Core | **MUST** | all |
| §4 Definition of an AI Agent | **MUST** | all |
| §5 Agent Classes | **MUST** | all |
| §6 Agent Map | **MUST** | AG-C3+ |
| §7 Requirement Level System | **MUST** | all |
| §8 MVC by Class | **MUST** | all |
| §9 Conformity Model | **MUST** | all |
| §10 Conformity Claim | **MUST** | all |
| §11 Agent Profile Levels | **MUST** | all |
| §12 Typical Implementation Architectures | Informative | all |
| §13 Alignment with Industry Practices | Informative | all |
| §14.1 Air-Gap Capability | **MUST** | Sovereign, Regulated, Defense |
| §14.2 Runtime Placement | **MUST** | Sovereign, Regulated, Defense |
| §14.3 Harness-/Model-Independent Enforcement | **MUST** | all |
| §15 Core Invariants | **MUST** | as specified in each row |
| §16 Prohibited Anti-Patterns | **MUST** | as specified in each row |
| §18 Final Normative Rule | **MUST** | all |

## 18. Final Normative Rule

**Level:** **MUST** · **Applicability:** all

The Agent Profile is a specialized extension of CAIC Core for AI agents. It is not a separate standard, does not replace A1–A41, and does not grant any authority to an agent. The Agent Profile defines additional requirements applicable to agents and requires conformity with CAIC Core as a prerequisite.

Each requirement has a **MUST**/**SHOULD**/**MAY** level. Agent class and additional feature triggers determine requirement applicability; MVC establishes a minimum threshold but does not replace the full set of applicable requirements. AG-Level and Risk Class strengthen requirements in accordance with §7. AG-Extended applies partially to AG-C6 strictly according to the AG-Extended §5 matrix, fully to AG-C7/Class D, and fully to CRITICAL and Regulated High-Assurance deployments regardless of class. Risk acceptance or a GAP does not authorize bypassing mandatory safety controls.

**END OF CAIC-AG0**
