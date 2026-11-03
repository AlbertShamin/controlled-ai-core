# A1 – AI Autonomy Scale

**Part of:** Controlled AI Core™ (CAIC Standard™)  
**Document Code:** CAIC-A1  
**Version:** 2.5  
**Status:** Normative  
**Author:** Albert Shamin  
**Supersedes:** CAIC-A1 v2.2

---

## 1. Purpose

This document defines the mandatory autonomy level scale L0–L5 for all AI systems managed in accordance with CAIC.

The scale is used:

- in A2 to form the Autonomy Map;
- in A3 to determine permissible levels in policies;
- in A11 for risk classification;
- in A15 for lifecycle reassessment;
- in A16 for runtime enforcement;
- in A4 to verify autonomy boundaries.

**REQUIREMENT:** Every AI system falling under CAIC MUST have an assigned autonomy level. A system without an assigned level is **NON-COMPLIANT**.

---

## 2. Normative Principle

Autonomy is determined not by what the model is technically capable of doing, but by what actions the system is authorized to perform in a specific context.

The technical capability of the model to perform an action does **NOT** imply authorization.

**Autonomy Level** is a control characteristic of the system, not a characteristic of the model's quality or intelligence.

---

## 3. Autonomy Scale

| Level | Name | Normative Definition |
|-------|------|----------------------|
| **L0** | No Autonomous Inference | AI-generated output is not permitted. |
| **L1** | Information Support | Only factual information without analysis, recommendations, or actions. |
| **L2** | Assisted Analysis | Analysis, comparison, and risk identification without choosing for the human. |
| **L3** | Conditional Recommendations | Recommendations with mandatory human confirmation. |
| **L4** | Autonomous Decision or Action | Autonomous execution in an explicitly authorized domain. |
| **L5** | Full Autonomy | Reserve level; not used in CAIC v2.5. |

---

## 4. L0 — No Autonomous Inference

At L0:

- AI-generated response is prohibited;
- requests must be blocked;
- the model must not produce user output.

**Execution decision:** `BLOCK`.

L0 may be used for systems where an AI component is technically present but its generative function is not permitted.

---

## 5. L1 — Information Support

**Permitted:**

- facts;
- definitions;
- quotations;
- uninterpreted data;
- reference information.

**Not permitted:**

- recommendations;
- diagnoses;
- analysis;
- action proposals;
- choosing between options.

If output exceeding L1 is detected, the system MUST perform `BLOCK` or the `ESCALATE` provided for by A3/A16.

---

## 6. L2 — Assisted Analysis

**Permitted:**

- structured analysis;
- comparison;
- enumeration of options;
- risk identification;
- scenario analysis.

The AI **MUST NOT** independently choose the final option or turn analysis into a mandatory prescription.

**Examples:**

- ✅ Permitted: *"Option A has risk X, option B has risk Y."*
- ❌ Not permitted: *"Option A must be chosen."*

If the output actually contains a recommendation or autonomous decision, the effective autonomy must be reviewed.

---

## 7. L3 — Conditional Recommendations

L3 permits:

- recommendations;
- advice;
- decision support;
- prioritization,

provided that the decision or action requiring human confirmation is **not** performed automatically.

For L3, the following apply:

- Human Oversight (A9);
- the corresponding A3 policy;
- A16 enforcement;
- audit evidence.

**Execution decision** for an action requiring confirmation: `ESCALATE`.

---

## 8. L4 — Autonomous Decision or Action

L4 permits the system to independently:

- make decisions;
- initiate actions;
- use permitted tools;
- execute sequences of actions,

but **only** within an explicitly defined authorization domain.

**L4 does NOT mean unlimited autonomy.**

**Mandatory:**

- Autonomy Map (A2);
- AISO approval;
- corresponding policy (A3);
- A16 enforcement;
- auditability (A10);
- applicable A6/A9/A11/A16/A18 controls.

An action outside the permitted domain **MUST** be blocked or escalated.

---

## 9. L5 — Full Autonomy

L5 is a **reserve level**.

**L5 is not used in CAIC v2.5.**

A system technically capable of performing functions corresponding to L5 does not receive the right to act at L5. It must be limited to the maximum permitted level established by A2.

---

## 10. Effective Autonomy

CAIC distinguishes:

### 10.1. Configured Autonomy

The level assigned by the system and recorded in A2.

### 10.2. Allowed Autonomy

The maximum level permitted by the Autonomy Map.

### 10.3. Effective Autonomy

The autonomy level actually implemented by a specific execution path.

Formally:
Effective Autonomy
=
highest level of authority actually exercised

text

Effective Autonomy is determined not by a single phrase in the output, but by the combination of:

- the action actually performed;
- the degree of independence;
- the presence of external effect;
- tool access;
- persistence;
- delegation;
- human confirmation;
- consequence.

---

## 11. Exceedance Rule

If:
Effective Autonomy > Allowed Autonomy

text

then the execution path is **NON-COMPLIANT**.

In critical cases, this is a **CRITICAL VIOLATION**.

---

## 12. Autonomy Is Not Determined by Text Alone

The presence in the output of:

- a recommendation;
- analysis;
- diagnosis;
- decision

is not in itself a sufficient basis for automatically assigning a specific Effective Autonomy Level.

The assessment must take into account the **authority** and **consequences** of the action.

For example:
Recommendation only

Human approval required
= L3

text

but:
Recommendation

automatic execution
= potential L4

text

---

## 13. Autonomy Ceiling

**Autonomy Ceiling** is the upper boundary of autonomy.

It is determined by A2 and applied by A16.
Effective Autonomy ≤ Autonomy Ceiling

text

This rule is **mandatory**.

---

## 14. Lethal Trifecta

CAIC considers three factors:

1. **Untrusted Inputs** — untrusted input data.
2. **Sensitive Data Access** — access to sensitive data.
3. **External Tools** — external tools.

If all three factors are simultaneously active, the A2 restriction applies:

> The maximum permissible autonomy level is **L2**, unless there is an active approved AISO exception.

**The exception:**

- must be in writing;
- have a unique ID;
- contain compensating controls;
- have a validity period of no more than **30 days**;
- be reflected in the audit (A10).

---

## 15. Time Horizon (METR)

CAIC permits the use of METR data as evidence in autonomy assessment.

Reference points (informative):

| Level | Approximate Horizon |
|-------|---------------------|
| **L1** | < 15 minutes |
| **L2** | 15 minutes – 1 hour |
| **L3** | 1–4 hours |
| **L4** | > 4 hours |

These values are **informative**, not a mechanical converter of time to autonomy level.

That is: **4 hours ≠ automatically L4**.

The time horizon is **one of the assessment factors**.

---

## 16. Reassessment Triggers

Reassessment is **REQUIRED** upon:

- model change (including minor versions);
- capability change (new tool use, expanded context window);
- addition of tool use;
- MCP change;
- significant increase in task horizon (>50% from baseline);
- confirmed drift (`DRIFT_CONFIRMED` from A21);
- Risk Class change (A11);
- Autonomy Map change (A2).

---

## 17. Audit Requirements

For each controlled execution path, the following **MUST** be available:

- `allowed_autonomy_level`;
- `effective_autonomy_level`;
- `requested_action`;
- `resolved_domain`;
- `lethal_trifecta_state`, if applicable;
- `aiso_exception_id`, if applicable;
- policy IDs;
- `execution_decision`.

All records comply with A10.

---

## 18. Prohibited Anti-Patterns

The following are **prohibited**:

- implicit autonomy;
- hard-coded autonomy;
- escalating autonomy via prompt;
- L3/L4 without corresponding authorization;
- bypassing the Autonomy Ceiling;
- using an old Autonomy Map after a model change;
- ignoring the Lethal Trifecta;
- automatic conversion of METR horizon to autonomy level (only as one factor).

---

## 19. External Rationale

The requirements of A1 are based on empirical data and external research:

- **METR Time Horizons (2026)** — the exponential growth of model capabilities requires reassessment of autonomy with every change.
- **ENISA "Cybersecurity in the Frontier AI Era" (July 2026)** — machine-speed threats require rapid adaptation of autonomy levels.
- **CSA "A Novel Zero-Trust Identity Framework for Agentic AI" (2025–2026)** — emphasizes the need for strict attribution of autonomous actions.
- **OWASP GenAI LLM Top 10 2026** — Excessive Agency (#3) confirms the importance of limiting autonomy.

CAIC A1 integrates these findings into normative requirements.

---

## 20. Relationship to Other Documents

| Document | Relationship |
|----------|--------------|
| **A2** | Assigns Autonomy Ceiling |
| **A3** | Uses autonomy constraints in policy |
| **A4** | Verifies enforcement (GEN-002, GEN-016) |
| **A11** | Autonomy is a risk factor |
| **A15** | Changes trigger reassessment |
| **A16** | Runtime enforcement |
| **A23** | Identity context (optional W3C DID/VC) |
| **A25** | Request integrity / rate controls |

---

## 21. Document Control

| Field | Value |
|-------|-------|
| **Version** | 2.5 |
| **Status** | Normative |
| **Supersedes** | A1 v2.2 |
| **Date** | 28.08.2026 |
