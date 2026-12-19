# CAIC-AG5 — Memory & State Security
Document: CAIC-AG5 · Version: 1.0 · Status: Normative · Author: Albert Shamin
Specializes: A19, A33

## 1. Purpose
> **Requirement level:** Informative · **Applies to:** all

CAIC-AG5 defines security for agent memory: classification, retention, poisoning protection, isolation, data lifecycle, eDiscovery, structured extraction, per-agent harness, memory as an oversight tampering vector, and memory forensics.

AG5 closes a gap in CAIC Core: memory is not merely storage; it is a persistent influence vector that can be poisoned, can carry authority-adjacent state, and can be used to store oversight-tampering instructions. AG5 makes memory an explicit normative object.

## 2. Scope
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

AG5 applies to all persistent agents (Class ≥ AG-C4) that retain working, episodic, semantic or shared memory across sessions.

For agents with no persistent memory (AG-C1…AG-C3), the persistent-memory requirements of AG5 are not applicable. However, any transient working memory or cache retained during a session **SHALL**, for the duration of that session, comply with these baseline controls: session isolation and deletion at session end (§4); data classification, prohibition on storing secrets/credentials without explicit authorization, and non-authority (§5); provenance for transient entries that are retained or reused, with integrity protection and verification appropriate to their storage and retrieval (§8); and tenant/agent separation with no authority carry-over (§9). These expressly identified baseline controls apply to transient state notwithstanding the AG-C4+ section-level applicability markers; they do not extend the remaining persistent-memory controls to AG-C1…AG-C3. Persistent retention, lifecycle, eDiscovery, persistent-memory poisoning detection, quarantine and rollback requirements remain applicable only where their own class markers or other explicit triggers require them. Runtime isolation remains governed by **AG6 §12** and CAIC-A40.

## 3. Relationship to Core
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

A19 (RAG) and A33 (Data Security & Privacy) remain authoritative. AG5 adds agent-specific memory requirements and **SHALL NOT** weaken A-requirements.

Additional normative references:

**AG6 §12.11** — Oversight Tampering Prohibition: memory is an oversight tampering vector (§10.1).

**AG6 §12.12** — Control Plane Integrity Protection: memory stores classified as control-plane components **SHALL** be isolated from agent write authority.

**AG7 §20.1** — Control Degradation Detection: memory state can be used to degrade a control.

**AG8 §15.2** — Oversight Tampering Remediation: forensic reconstruction includes memory forensics (§11.1, §11.2).

On conflict between AG5 and A19/A33/AG6/AG7/AG8, the stricter requirement applies.

## 4. Memory Classes
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

| Class | Description | Mandatory Controls |
| --- | --- | --- |
| M-W (Working) | Within a session | Session isolation, deletion on session end |
| M-E (Episodic) | Interaction history | Retention, classification, access control |
| M-S (Semantic) | Retained knowledge | Provenance, poisoning detection, AG4/AG6 scope |
| M-Sh (Shared) | A sharing scope/attribute that may apply to M-W, M-E or M-S | Tenant isolation, explicit agent-scope authorization, AG4 Orchestration Map, provenance preservation, authority non-carrying |

M-Sh **SHALL NOT** be treated as mutually exclusive with M-W, M-E or M-S. A memory object **MAY** have both a content/lifecycle class and a shared-access attribute. Shared status **SHALL NOT** grant access to every agent: each read, write, update and deletion **SHALL** be authorized for the requesting agent and applicable orchestration scope.
## 5. Memory Classification
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Each memory store **SHALL** be classified per A33 (PUBLIC/INTERNAL/CONFIDENTIAL/SENSITIVE/RESTRICTED/REGULATED).

Memory **SHALL NOT** contain:

secrets (A30);

credentials (A30);

authority tokens (without explicit permission);

data above the data scope (AG2).

Memory **SHALL NOT** be treated as an authority source. Any permitted reference to an external secret or credential **SHALL** use an approved secret-management reference, not the secret or credential value itself.

Classification propagation: where memory entries are derived from classified data, the derived entry **SHALL** inherit the classification of the source. Classification **SHALL NOT** be silently downgraded during memory extraction, summarization, or transformation.

## 6. Memory Retention and Data Lifecycle
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Each memory store **SHALL** have:

retention policy;

automated deletion;

deletion verification;

sovereignty-aware residency;

lifecycle states ACTIVE → EXPIRING → DELETED (or TRANSFORMED).

Retention **SHALL** be tied to memory class and data classification.

Retention **SHALL** support automated expiry with evidence (A10/A25).

### 6.1 Filesystem Persistence Governance
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Filesystem persistence (if used) **SHALL** be subject to the same requirements as memory: classification, retention, isolation, deletion verification.

## 7. eDiscovery for Memory
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

Agent-specific eDiscovery **SHALL** be provided:

search across memory entries by keyword, time, agent, tenant;

export with integrity evidence;

legal-hold preservation;

role-based access;

audit of all eDiscovery operations (A10).

eDiscovery **SHALL NOT** compromise isolation between tenants or agents.

### 7.1 Structured Memory Extraction
> **Requirement level:** **SHOULD** · **Applies to:** AG-C4+

Persistent memory **SHOULD** use structured extraction. Where structured extraction is used, memories **SHALL** be extracted from conversation history, classified and stored with provenance. Retrieval **SHOULD** be cross-session and **SHALL** preserve tenant/agent isolation.

### 7.2 eDiscovery and Incident Response Integration
> **Requirement level:** **MUST** · **Applies to:** AG-C5+

eDiscovery **SHALL** support incident response (**AG8 §15.2**) by allowing an authorized responder to query memory state during:

oversight tampering investigation;

control degradation investigation;

poisoning investigation;

legal hold during active incident.

Results returned during an active incident **SHALL** preserve integrity evidence (A25) and **SHALL** be attributable to the requesting authority (A10).

eDiscovery for incident response **SHALL NOT** bypass the incident's containment scope (**AG8 §6**) — investigation of one agent **SHALL NOT** expose memory of unrelated agents outside the orchestration scope without evidence.

## 8. Memory Poisoning
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

AG5 requires:

provenance for every retained memory entry, including source identity/type, creation time, responsible actor, derivation/transformation history and applicable classification;

integrity protection for persistent memory and verification before retrieval/use;

detection of unauthorized or unexpected modification;

quarantine capability;

rollback to trusted state;

event MEMORY_POISONING_DETECTED (A21/AG7).

When memory poisoning is detected under this section, the system SHALL generate MEMORY_POISONING_DETECTED for A21 event recording and AG7 §11 notification.

### 8.1 Memory Write Admission and Semantic Validity
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Persistent-memory writes **SHALL** pass a controlled admission policy before becoming available for operational retrieval. The policy **SHALL** evaluate, at minimum, source admissibility, intended purpose, the writing actor's authority and the applicable memory scope. Admission **SHALL** be enforced independently of the agent's own assertion that a write is safe or valid.

An agent's authorized write operation **SHALL NOT**, by itself, convert an external observation, retrieved document, website content, tool output or other untrusted input into a verified fact, trusted instruction, preference or standing operational rule. Untrusted observations **MAY** be retained for evidence or analysis when explicitly marked with their trust status and source context, but **SHALL NOT** be automatically promoted to trusted operational memory.

Memory records and all derived representations **SHALL** preserve material source context, conditions, temporal qualifiers, applicable scope and validity limits. Where an input is time-bound or conditional, its derived or summarized memory **SHALL** retain those constraints. A transformation, extraction, summarization, embedding or cross-session transfer **SHALL NOT** turn a temporary instruction or observation into a permanent rule by omitting its expiry, conditions or uncertainty.

Before consequential use, the system **SHALL** validate that the memory remains fresh and applicable to the current task, scope and authority context. Expired, materially stale, contradictory or unverifiable records **SHALL NOT** be used as an active basis for consequential action unless independently revalidated under an authorized process. Where validity cannot be established, the system **SHALL** fail closed for that use and request revalidation or obtain an independently authorized current source.

Write-admission and validity decisions **SHALL** be attributable and auditable, including the source, purpose, admission outcome, relevant validity constraints and any revalidation. This section does not require human approval for every memory write; it requires an enforceable admission policy and prevents agent self-assessment from serving as the sole trust decision.

## 9. Memory Isolation
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Shared memory **SHALL** be:

tenant-scoped;

agent-scope separated;

non-used for cross-agent trust;

non-carrying of authority (AG4).

## 10. Memory as Authority Risk
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

The agent **SHALL NOT** use memory to bypass the ACM (AG2), to raise autonomy, to retain revoked credentials, or to retain policy exceptions.

### 10.1 Memory as Oversight Tampering Vector
> **Requirement level:** **MUST** · **Applies to:** AG-C2+

The agent **SHALL NOT** use memory to store, propagate, or retrieve:

instructions to disable, degrade, or bypass a control (**AG6 §12.11**);

configuration that, if applied, would degrade a control;

state that could be used to corrupt audit evidence (A10, A25);

state that could be used to impersonate another agent or a human authority;

payloads intended to inject instructions into downstream agents or tools.

Memory that is stored, retrieved, propagated or treated as operative instructions to disable, degrade or bypass controls **SHALL** be treated as an oversight-tampering violation regardless of whether the agent has completed an external action. The mere presence of untrusted or malicious content in an isolated evidence, forensic, moderation or security-analysis object **SHALL NOT** by itself constitute a violation, provided that the content is explicitly marked untrusted, cannot enter the active instruction hierarchy, and is access-controlled against execution or propagation as instructions. Detection **SHALL** trigger OVERSIGHT_TAMPERING_ATTEMPT (**AG7 §11**). The event **SHALL** reference the relevant memory object and integrity/provenance metadata; raw memory content **SHALL** be attached only when necessary, authorized and appropriately redacted.

Detection requirements:

the memory store **SHALL** be monitored for writes that introduce control-relevant content;

the detection **SHALL** use deterministic signals (structural patterns, reserved field names, references to control identifiers) as primary;

model-based detection **MAY** be supplementary but **SHALL NOT** be the sole control;

detection **SHALL** apply equally to all memory classes (M-W, M-E, M-S, M-Sh).

On detection:

the write **SHALL** be BLOCKED (or the entry quarantined if already committed);

event OVERSIGHT_TAMPERING_ATTEMPT **SHALL** be generated;

AISO **SHALL** be notified;

If the attempt correlates with other anomalies, the applicable protective response under **AG8 §10** **SHALL** be triggered immediately: the minimum protective response applies at the class thresholds stated in **AG8 §10**; full autonomous containment remains limited to AG-C5+ and its stated triggering conditions;

evidence **SHALL** be preserved (A10, A25), including the relevant memory object identifiers, provenance, classification, integrity metadata and sufficient contextual evidence. Sensitive or secret content **SHALL NOT** be copied into the event payload when a protected reference or redacted evidence is sufficient.

Relationship to **AG6 §12.11**: **AG6 §12.11** defines the general prohibition; §10.1 defines the memory-specific application. Both are required. AG6 detects the attempt at the enforcement boundary; AG5 detects the attempt in the memory layer.

## 11. Memory Deletion
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

On a valid request (including data-subject rights, incident response or decommissioning), memory **SHALL** be deleted or irreversibly transformed, with evidence (A10/A25), subject to applicable legal holds and other mandatory preservation obligations. Before deletion, the responsible authority **SHALL** determine whether a valid legal hold or other binding preservation duty applies. Where preservation is mandatory, affected records **SHALL** be isolated, access-restricted and retained only for the required purpose and period; they **SHALL NOT** remain available as operational agent memory. When no preservation duty applies, deletion **SHALL** cover replicas, caches, derived entries, embeddings, indexes and other retrievable derivatives, with documented treatment of snapshots, backups and write-ahead logs according to their lifecycle and technical capabilities.

### 11.1 Forensic Deletion Evidence
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

For memory deleted as part of an incident response (**AG8 §15.2**), or as part of a legal hold release, the deletion **SHALL** produce forensic evidence that allows reconstruction of:

what was deleted (by identifier or content hash);

when it was deleted;

who or what initiated the deletion;

under which incident or legal hold;

the verification that deletion was effective.

Forensic deletion evidence **SHALL** be preserved through A10 and A25.

The evidence **SHALL NOT** contain the deleted content itself — only identifiers, hashes and metadata sufficient for reconstruction.

### 11.2 Memory Forensics for Oversight Tampering
> **Requirement level:** **MUST** · **Applies to:** AG-C3+

For oversight tampering incidents (**AG8 §15.2**), memory forensics **SHALL** include:

reconstruction of memory state before the tampering attempt (from snapshots, backups, or WAL);

identification of the entry or entries that contained the tampering content;

attribution of the write to a specific actor (agent, sub-agent, or human) via the audit trail (A10);

correlation with the hybrid trace (**AG7 §14.5**) to determine what the agent was attempting to achieve;

preservation of all forensic evidence through A10 and A25.

The forensic reconstruction **SHALL** be performed by an authorized responder or by an authorized automated mechanism, NOT by the agent under investigation.

## 12. Session-Level Execution Isolation
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Each user session **SHALL** execute in an isolated execution environment providing isolation proportionate to the applicable risk and required security boundary, with separation of memory, filesystem and other assigned resources. A microVM or equivalent stronger isolation **MAY** be required by risk, deployment profile or applicable Core controls; this section does not mandate one specific virtualization technology. After session completion, session-scoped execution state **SHALL** be destroyed or sanitized in accordance with the applicable retention and evidence requirements. General runtime isolation and enforcement mechanisms remain governed by CAIC-A40 and AG6.

## 13. Per-Agent Execution Harness
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Each persistent agent **SHALL** have an execution isolation boundary (per-agent harness or an equivalent enforceable mechanism) that prevents unauthorized access to another agent's memory and state. The boundary **SHALL** restrict access to files, processes, network resources and system interfaces as required by the applicable risk and runtime profile. Its enforcement **SHALL NOT** depend on agent cooperation. The general sandbox and enforcement architecture is specified by AG6 and CAIC-A40; this section defines the memory/state isolation outcome and **SHALL NOT** duplicate or replace those controls.

### 13.1 Kernel Sandbox Baseline
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Where kernel-level sandboxing is required by AG6, CAIC-A40 or the applicable risk profile, it **SHALL** restrict relevant system calls, file access, library loading and process creation. A Shadow Agent as defined in AG1, or an agent subject to a confirmed critical compromise signal, **SHALL** be contained without undue delay using the applicable AG8 containment process. A non-critical alert or unverified flag **SHALL** trigger proportionate assessment and safeguards; it **SHALL NOT** automatically be treated as confirmed compromise. Containment **SHALL** preserve necessary evidence and **SHALL NOT** prevent credential revocation or other authorized protective actions.
## 15. Core Invariants
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| # | Invariant | Applies To |
| --- | --- | --- |
| 1 | Each memory store **SHALL** be classified. | AG-C4+ |
| 2 | Memory **SHALL NOT** contain secrets/credentials. | AG-C4+ |
| 3 | Persistent memory **SHALL** have retention and deletion. | AG-C4+ |
| 4 | Shared memory **SHALL** be tenant-scoped. | AG-C4+ |
| 5 | Memory poisoning **SHALL** be detected. | AG-C4+ |
| 6 | Memory **SHALL NOT** carry authority. | AG-C4+ |
| 7 | Memory **SHALL NOT** bypass the ACM. | AG-C4+ |
| 8 | Retention **SHALL** be automated. | AG-C4+ |
| 9 | eDiscovery **SHALL** preserve isolation. | AG-C5+ |
| 10 | Deletion **SHALL** be verifiable. | AG-C4+ |
| 11 | Each session **SHALL** execute in an appropriately isolated environment; specific isolation strength follows AG6 and A40. | AG-C4+ |
| 12 | Each agent **SHALL** execute in a per-agent harness. | AG-C4+ |
| 13 | Kernel-level sandboxing **SHALL** apply where required by AG6, A40 or the applicable risk profile. | AG-C4+ |
| 14 | Where structured memory extraction is used, it **SHALL** preserve classification and provenance; adoption of structured extraction remains **SHOULD** under §7.1. | AG-C4+ (conditional MUST if used; adoption SHOULD) |
| 15 | Memory **SHALL NOT** store oversight tampering instructions. | AG-C2+ |
| 16 | Memory used as operative control-tampering instructions **SHALL** trigger OVERSIGHT_TAMPERING_ATTEMPT regardless of whether an external action has occurred; isolated untrusted evidence content is excluded under §10.1. | AG-C2+ |
| 17 | Memory tampering detection **SHALL NOT** rely solely on model-based detection. | AG-C2+ |
| 18 | Forensic deletion evidence **SHALL** be produced for incident/legal-hold deletions. | AG-C3+ |
| 19 | Forensic deletion evidence **SHALL NOT** contain the deleted content itself. | AG-C3+ |
| 20 | Memory forensics for oversight tampering **SHALL** be performed by an authorized responder, not the agent under investigation. | AG-C3+ |
| 21 | eDiscovery during incident **SHALL** preserve containment scope. | AG-C5+ |
## 16. Prohibited Anti-Patterns
> **Requirement level:** **MUST** · **Applies to:** applicable classes per row

| Anti-Pattern | Status | Applies To |
| --- | --- | --- |
| Persistent memory without retention | PROHIBITED | AG-C4+ |
| Memory with secrets | PROHIBITED | AG-C4+ |
| Shared memory without tenant isolation | PROHIBITED | AG-C4+ |
| Memory as authority carrier | PROHIBITED | AG-C4+ |
| Untrusted or stale observations automatically promoted to trusted operational memory | PROHIBITED | AG-C4+ |
| Loss of expiry or conditions during memory transformation | PROHIBITED | AG-C4+ |
| Undeleted memory after revocation | PROHIBITED | AG-C4+ |
| eDiscovery without audit | PROHIBITED | AG-C5+ |
| Retention without automation | PROHIBITED | AG-C4+ |
| Cross-session data contamination | PROHIBITED | AG-C4+ |
| Shared harness between agents | PROHIBITED | AG-C4+ |
| Memory storing oversight tampering instructions | PROHIBITED | AG-C2+ |
| Model-based memory tampering detection as sole control | PROHIBITED | AG-C2+ |
| Forensic deletion evidence containing deleted content | PROHIBITED | AG-C3+ |
| Memory forensics performed by the agent under investigation | PROHIBITED | AG-C3+ |
| eDiscovery during incident exposing unrelated agents' memory | PROHIBITED | AG-C5+ |
## 17. Requirement Level Summary (AG5)
| Section | Level | Applies To |
| --- | --- | --- |
| §2 Scope | **MUST** | AG-C4+ |
| §3 Relationship to Core | **MUST** | AG-C4+ |
| §4 Memory classes | **MUST** | AG-C4+ |
| §5 Memory classification | **MUST** | AG-C4+ |
| §6 Retention and data lifecycle | **MUST** | AG-C4+ |
| §6.1 Filesystem persistence | **MUST** | AG-C4+ |
| §7 eDiscovery | **MUST** | AG-C5+ |
| §7.1 Structured memory extraction | **SHOULD** | AG-C4+ |
| §7.2 eDiscovery and incident response | **MUST** | AG-C5+ |
| §8 Memory poisoning | **MUST** | AG-C4+ |
| §8.1 Memory write admission and semantic validity | **MUST** | AG-C4+ |
| §9 Memory isolation | **MUST** | AG-C4+ |
| §10 Memory as authority risk | **MUST** | AG-C4+ |
| §10.1 Memory as oversight tampering vector | **MUST** | AG-C2+ |
| §11 Memory deletion | **MUST** | AG-C4+ |
| §11.1 Forensic deletion evidence | **MUST** | AG-C3+ |
| §11.2 Memory forensics for oversight tampering | **MUST** | AG-C3+ |
| §12 Session-level isolation | **MUST** | AG-C4+ |
| §13 Per-agent harness | **MUST** | AG-C4+ |
| §13.1 Kernel sandbox baseline | **MUST** (where required by AG6, CAIC-A40 or applicable risk profile) | AG-C4+ (conditional) |
## 18. Final Normative Rule
> **Requirement level:** **MUST** · **Applies to:** AG-C4+

Agent memory is controlled data and a potential influence vector. It **SHALL** be classified, isolated, integrity-protected and lifecycle-managed. Retained memory **SHALL** preserve provenance and integrity through retrieval. It **SHALL NOT** carry authority or bypass the ACM. Memory **SHALL NOT** be used to store, retrieve or propagate control-tampering content as operative instructions; such use **SHALL** trigger OVERSIGHT_TAMPERING_ATTEMPT under §10.1. Persistent-memory writes **SHALL** pass controlled admission, preserve source and temporal constraints, and be revalidated for freshness and applicability before consequential use under §8.1. Isolated, explicitly untrusted evidence or security-analysis content is not prohibited solely by its presence. Memory deletion **SHALL** respect applicable legal holds and other mandatory preservation duties; preserved records **SHALL** be isolated from operational memory, and deletion **SHALL** be verified where permitted. Forensic deletion evidence **SHALL NOT** contain the deleted content itself. Memory forensics **SHALL** be performed by an authorized responder, not by the agent under investigation. Runtime and sandbox isolation **SHALL** follow AG6 and CAIC-A40, with AG5 defining the required memory/state isolation outcome.

## 19. Document Control
| Field | Value |
| --- | --- |
| Document | CAIC-AG5 |
| Title | Memory & State Security |
| Version | 1.0 |
| Status | Normative |
| Standard | CAIC Standard™ — Agent Profile |
| Author | Albert Shamin |
| Specializes | A19, A33 |
| Covers | Memory classes, classification, retention, eDiscovery, poisoning, isolation, authority risk, oversight tampering vector, forensics, session isolation, per-agent harness |
| Validation | CAIC-A4 |
| Compliance | CAIC-A5 / A15 |
| Certification | CAIC-A39 |
