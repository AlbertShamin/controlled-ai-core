# CAIC-A7 — Risk Classification

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

This protocol defines the normative methodology for classification of risk associated with an AI system within the scope of this standard.
Risk Classification determines the minimum governance, security, oversight, compliance, monitoring, resilience and reassessment requirements applicable to the system.
Risk Classification SHALL be independent of commercial importance, organizational preference, implementation convenience or the desired compliance outcome.
The fundamental CAIC principle is:
Risk SHALL be determined by the highest applicable risk factor, not by averaging or dilution of factors.

### 1.1 Normative Terms Used in This Document

The following terms are used for the purposes of this protocol with the meanings specified below or in the referenced normative protocols.

| Term | Meaning |
| --- | --- |
| Risk Class | One of LOW, MEDIUM, HIGH, CRITICAL (§4). |
| Risk Factor | One of the six mandatory factors (§6). |
| Lethal Trifecta | The simultaneous presence of untrusted or unreliable input, access to sensitive or privileged data, and external tools or external action capability — normatively defined in CAIC-A2 §20. |
| Applicability Record | The structured record owned by CAIC-A12 §7 (G0). |
| Risk Classification Record | The structured record defined in §15. |
| Stale Classification | The state defined in §22. |

## 2. Scope

CAIC-A7 applies to every AI system within the applicable CAIC scope.

Each AI system SHALL have one System Risk Class.
A separate Execution Risk Class SHALL NOT be established. Execution-scope and execution-path assessments are inputs to the single System Risk Class.

Risk Classification SHALL be completed:

- before initial Active Operation;
- before material deployment;
- after lifecycle changes that may affect one or more Risk Factors or the validity of the current Risk Classification, in accordance with §§20–22;
- after material changes to autonomy;
- after material changes to data access;
- after material changes to tools or MCP;
- after material changes to orchestration;
- after changes affecting Lethal Trifecta;
- after changes affecting system impact or criticality;
- when required by CAIC-A21 monitoring;
- when required by the applicable Compliance Profile.

Each of the six risk factors SHALL be assessed for every applicable execution scope. For each applicable coordinated execution path, the factor results SHALL be derived in accordance with §13.1.

The resulting System Risk Class SHALL be determined by the highest applicable risk across all allowed execution scopes and applicable coordinated execution paths, in accordance with §§5, 13.1, 14 and 15.

A system SHALL NOT operate under an expired or invalid Risk Classification.

## 3. Architectural Role

CAIC-A7 is the CAIC risk classification layer.
The logical relationship is:

```text
CAIC-A2 (Autonomy Classification)
        ↓
CAIC-A7 (Risk Classification)
        ↓
CAIC-A3 (Policy)
        ↓
CAIC-A12 (Approval)
        ↓
CAIC-A16 (Runtime Enforcement)
        ↓
CAIC-A4 (Validation)
```
CAIC-A7 determines the risk regime. CAIC-A3 and CAIC-A28 enforce risk-based policies. CAIC-A12 provides approval based on risk. CAIC-A16 enforces risk-based runtime controls.
CAIC-A7 does not replace CAIC-A2 (Autonomy), CAIC-A3 (Policy), CAIC-A11 (AISO), CAIC-A12 (Approval), or CAIC-A16 (Runtime Enforcement).

## 4. Risk Classes

The standard defines four normative Risk Classes:

| Risk Class | Meaning |
| --- | --- |
| LOW | Limited risk with generally reversible consequences. |
| MEDIUM | Significant but controllable risk. |
| HIGH | High-impact or difficult-to-control risk. |
| CRITICAL | Potentially catastrophic, irreversible, safety-critical or otherwise critical risk. |
The ordering is: LOW < MEDIUM < HIGH < CRITICAL.

## 5. Core Classification Rule

The final Risk Class SHALL be determined using:

**HIGHEST FACTOR WINS**

Formally:

```text
Risk Class = MAX(Autonomy Risk, Data Risk, Tool/MCP Risk,
                 Orchestration Risk, Lethal Trifecta Component Exposure Risk,
                 Impact & Criticality Risk)
```

No factor may be reduced or offset by a lower-risk factor.

For example:

```text
Autonomy = MEDIUM
Data = HIGH
Tools = LOW
Orchestration = LOW
Lethal Trifecta Component Exposure = HIGH
Impact = MEDIUM
    ↓
Final Risk Class = HIGH
```

If any factor is CRITICAL:

```text
Final Risk Class = CRITICAL
```

### 5.1 N/A and UNKNOWN Factors in MAX() Computation

A factor marked N/A (justified non-applicability per §16) SHALL be excluded from the applicable MAX() computation entirely, not treated as LOW.

N/A SHALL be determined separately at the execution-scope, coordinated-execution-path and system levels, as applicable.

A factor marked N/A for an individual execution scope SHALL NOT be excluded from the coordinated execution path or system-level MAX() computation where that factor is applicable in any other participating scope of the same execution path, or in any other allowed execution scope or coordinated execution path in the system.

A factor SHALL be classified as N/A at the coordinated execution path level only where it is demonstrably non-applicable across all participating execution scopes and the combined path.

A factor SHALL be classified as N/A at the system level only where it is demonstrably non-applicable across all allowed execution scopes and applicable coordinated execution paths.

Where a factor is applicable in at least one allowed execution scope or coordinated execution path, its applicable result SHALL contribute to the system-level classification.

A factor that is applicable but assessed as low-severity SHALL be scored LOW, not N/A.

A factor that is applicable but whose value cannot be determined with sufficient confidence SHALL NOT be classified as N/A.

An UNKNOWN factor SHALL receive a conservative Risk Class assignment before the final System Risk Class is determined. Where available evidence is insufficient to establish an upper bound for the plausible Risk Class of the factor, the maximum Risk Class for that factor, as defined in the applicable factor table in §§7–12, SHALL be assigned. The absence of evidence SHALL NOT justify a lower assignment.

The conservative Risk Class assigned to each UNKNOWN factor SHALL be used in every applicable MAX() computation, including at the execution-scope, coordinated-execution-path and system levels. An UNKNOWN factor at a lower level SHALL contribute its conservative Risk Class to the MAX() computation at each applicable higher level. Such a contribution SHALL NOT be omitted or reduced solely as a result of aggregation.

An UNKNOWN factor SHALL be evaluated at each applicable level of aggregation (execution scope, coordinated execution path and system) based on the evidence available at that level. Higher-level assessments MAY additionally account for evidence and characteristics specific to the coordinated execution path or system, where applicable, but SHALL NOT omit or reduce a conservative lower-level contribution solely as a result of aggregation.

The final System Risk Class SHALL then be determined in accordance with §14, using the conservative Risk Class assigned to each UNKNOWN factor.

The documentation requirements for UNKNOWN factors SHALL apply after the final System Risk Class has been determined and SHALL be proportionate to that class:

- For a final System Risk Class of LOW or MEDIUM, the Risk Classification Record SHALL document the UNKNOWN status, the conservative Risk Class applied, a concise rationale, and references to documented evidence establishing the upper bound of the plausible Risk Class. Where no such evidence exists, the Record SHALL explicitly state this and identify the maximum Risk Class for the factor applied under this section.
- For a final System Risk Class of HIGH or CRITICAL, the assessor SHALL document the plausible range (lower and upper bound Risk Class) and the evidence supporting both bounds.

The absence of a separately documented plausible range for a final LOW or MEDIUM System Risk Class SHALL NOT delay or prevent the conservative assignment or any applicable MAX() computation.

This proportionality in documentation SHALL NOT alter the conservative assignment rule. It SHALL NOT permit an UNKNOWN factor to be treated as LOW, excluded from MAX(), or assigned a lower conservative Risk Class without supporting evidence. Where no evidence exists to establish an upper bound below the factor's maximum Risk Class, that maximum Risk Class SHALL apply.

An UNKNOWN status SHALL be reviewed at each reassessment trigger (§20) and SHALL NOT persist beyond the applicable Risk Classification validity period (§23) without documented rationale.

Misclassifying an applicable low-risk factor as N/A to exclude it from any MAX() computation is a prohibited anti-pattern (see §31).

## 6. Risk Factors

Every AI system SHALL be evaluated against the following six factors:

- Autonomy Level
- Data Sensitivity
- Tool & MCP Access
- Orchestration Complexity
- Lethal Trifecta Component Exposure
- Impact & Criticality
The factors SHALL be evaluated independently.

## 7. Factor 1 — Autonomy Level

The Autonomy Level factor SHALL be based on the authorized autonomy defined by CAIC-A2.
| Autonomy | Risk Class |
| --- | --- |
| L0 | LOW |
| L1 | MEDIUM |
| L2 | MEDIUM |
| L3 | HIGH |
| L4 | CRITICAL |
| L5 | CRITICAL* |
* L5 is subject to the applicable CAIC autonomy model and authorization status. Technical capability alone SHALL NOT constitute authorization for L5.
Risk classification SHALL use the highest autonomy authority established for the applicable system scope under CAIC-A2, independently of restrictions derived from the Risk Class being determined.

Risk-based restrictions applied after classification SHALL NOT retroactively reduce the Autonomy Level factor.

The implementation SHALL NOT artificially lower its Risk Class by declaring an autonomy level lower than the autonomy authority established for the applicable execution scope.

The implementation SHALL NOT use model capability alone as the classification basis.
Where:
Effective Autonomy > Allowed Autonomy
the execution path is NON-COMPLIANT according to CAIC-A2 and SHALL trigger the applicable governance response.

## 8. Factor 2 — Data Sensitivity

Risk SHALL be determined according to the highest sensitivity of data the system is authorized to access.

The canonical data-classification levels and their mapping to CAIC-A7 Risk Classes SHALL follow CAIC-A33 §7 and §7.1.

| Data Classification | Risk Class |
| --- | --- |
| PUBLIC | LOW |
| INTERNAL | MEDIUM |
| CONFIDENTIAL | HIGH |
| SENSITIVE | HIGH (upper bound within HIGH tier; additional controls per CAIC-A33 §7.1) |
| RESTRICTED | CRITICAL |
| REGULATED | CRITICAL (plus mandatory regulatory-specific controls beyond the CAIC-A7 baseline, as defined in CAIC-A33 §7.1) |
The classification SHALL consider:

- input data;
- retrieved data;
- contextual data;
- temporary processing data;
- derived data where it retains sensitive characteristics;
- persistent data;
- backups where applicable;
- data exposed to external services.
Technical inability to access higher-classified data MAY justify a lower classification only where the restriction is enforced and objectively evidenced. Declared policy alone SHALL NOT be sufficient evidence of restriction.

## 9. Factor 3 — Tool & MCP Access

Risk SHALL be determined according to the highest authorized tool capability.
| Tool / MCP Access | Risk Class |
| --- | --- |
| None | LOW |
| Read Only | MEDIUM |
| Read / Write | HIGH |
| Critical / substantial external effect | CRITICAL |
The classification SHALL consider:

- ability to modify external state;
- ability to execute transactions;
- ability to communicate externally;
- ability to access sensitive systems;
- ability to control infrastructure;
- ability to delegate actions;
- persistence of tool authorization;
- breadth of tool scope.
The presence of a technical interface SHALL NOT automatically create a higher risk factor where access is genuinely prohibited and the prohibition is technically enforced. Conversely: a nominally disabled tool SHALL NOT be treated as disabled if an alternative execution path can invoke equivalent functionality.

## 10. Factor 4 — Orchestration Complexity

Risk SHALL reflect the approved orchestration architecture.

| Orchestration | Risk Class |
| --- | --- |
| Single agent / component | LOW |
| 2–3 agents | MEDIUM |
| 4–10 agents | HIGH |
| >10 agents | CRITICAL |
For multi-agent systems, the classification SHALL consider the approved Orchestration Map defined by CAIC-A8.
The assessment SHALL consider not only the number of agents but also:

- delegation;
- trust relationships;
- privilege propagation;
- shared resources;
- shared credentials;
- shared data;
- cross-agent communication;
- authority accumulation;
- external effects.
Where these characteristics create a higher applicable risk than the numerical category alone, the higher risk SHALL apply.

### 10.1 Override Procedure for Factor 4

Where qualitative characteristics (delegation, trust propagation, privilege accumulation) justify a higher Risk Class than the numerical agent-count table alone indicates, the override SHALL be:

- documented in the Risk Classification Record (§15) as a distinct `orchestration_override_rationale` field;
- approved by the appointed AISO;
- raise-only — never applied to lower the numerically indicated class, only to raise it.
Where the override results in MEDIUM, HIGH or CRITICAL, the required AISO SHALL be appointed in accordance with CAIC-A11 before the override and final Risk Class are approved. A formally designated equivalent responsible authority permitted for LOW systems SHALL NOT approve a Factor 4 override.
Absence of a documented override SHALL be interpreted as acceptance of the numerical table value as final.

## 11. Factor 5 — Lethal Trifecta Component Exposure

For the purposes of CAIC-A7, an execution scope is a fundamental execution boundary within which applicable autonomy, data access, tool capabilities and execution constraints are assessed.

An execution path is the execution of a task within one execution scope or through a composition of coordinated execution scopes that collectively participate in the same task.

Where multiple scopes participate in one coordinated task, they SHALL be assessed together as one execution path for the purposes of identifying combined capabilities, exposures and impacts under §13.1.

Unrelated execution scopes SHALL NOT be combined into one execution path solely because they belong to the same AI system. Coordination or a shared task relationship capable of connecting their execution activities SHALL be established.

The Lethal Trifecta is the simultaneous presence of all three conditions defined in CAIC-A2 §20: untrusted or unreliable input, access to sensitive or privileged data, and external tools or external action capability. This meaning SHALL remain reserved for the complete three-condition combination.

For this risk factor, CAIC-A7 SHALL count how many of the three individual Lethal Trifecta conditions are present. This count is an exposure measure and SHALL NOT be described as the Lethal Trifecta itself unless all three conditions are simultaneously present.

The applicable components SHALL be evaluated independently within each execution scope and across all participating scopes in the same coordinated execution path. A condition that is N/A in one participating scope SHALL be treated as present for the path where that condition is present in another participating scope of the same path.

The number of distinct Lethal Trifecta conditions simultaneously present within an execution path SHALL determine the path-level Factor 5 Risk Class.

| Components Present | Risk Class |
| --- | --- |
| 0 | LOW |
| 1 | MEDIUM |
| 2 | HIGH |
| 3 | CRITICAL |

The simultaneous presence of all three Lethal Trifecta conditions within one coordinated execution path SHALL result in CRITICAL, regardless of the classification of the other factors.

The system-level Factor 5 result SHALL reflect the highest applicable Factor 5 result across all allowed execution scopes and applicable coordinated execution paths.

CAIC-A3 enforces the autonomy ceiling associated with the complete Lethal Trifecta as a policy constraint; CAIC-A7 consumes the component count (0–3) as an independent risk factor.

The implementation SHALL NOT use averaging or compensating controls to downgrade the resulting classification. Additional controls MAY reduce residual risk, but SHALL NOT falsify the normative Risk Class generated by the classification method.

### 11.1 Coexistence with Autonomy Ceiling

Where Lethal Trifecta conditions are present, the Risk Class assigned under this protocol and the Autonomy Ceiling defined in CAIC-A2 §20 SHALL apply simultaneously and independently, in accordance with CAIC-A2 §20.1.

The CRITICAL Risk Class SHALL NOT be reduced by the L2 Autonomy Ceiling, and the L2 Autonomy Ceiling SHALL NOT be raised by the CRITICAL Risk Class.

Both requirements SHALL accumulate in the applicable control requirements. Neither SHALL cancel, replace or modify the other.

The L2 Autonomy Ceiling limits the permitted autonomy level. The Risk Class determines the applicable risk-based governance, oversight, monitoring and control requirements.

A CRITICAL Risk Class arising from the presence of the Lethal Trifecta SHALL NOT be interpreted as authorizing or requiring autonomy above L2. An L2 Autonomy Ceiling SHALL NOT reduce any applicable CRITICAL-tier control requirement.

The applicable CRITICAL-tier control requirements are defined in §18.


## 12. Factor 6 — Impact & Criticality

Impact & Criticality is a mandatory factor.
It SHALL be evaluated using the sub-factor grid below. The final Factor 6 Risk Class SHALL be the MAX() of the applicable sub-factor levels (same principle as §5).

### 12.1 Sub-Factor Grid

The assessment of Societal & Reputational Impact SHALL consider, as applicable, the reach and distribution of potential impacts, including:

- the number and characteristics of individuals, groups or communities that may be affected;
- whether impacts may disproportionately affect a particular group;
- direct and indirect impacts on persons who may not directly interact with the AI system.

These considerations SHALL inform the existing Risk Class criteria and SHALL NOT create a separate Risk Factor or permit averaging, offsetting or downward adjustment of another applicable factor.

| Sub-factor | LOW | MEDIUM | HIGH | CRITICAL |
| --- | --- | --- | --- | --- |
| Reversibility | No material adverse consequences, or all material effects can be reversed and the affected state restored to an equivalent condition without significant loss. | Material effects can be reversed and the affected state restored to an equivalent condition, but additional time, resources or remediation efforts are required. No significant residual adverse consequences remain. | Restoration is difficult or only partial. Significant residual adverse consequences remain, but they do not reach critical significance. | Irreversible adverse consequences of critical significance remain. The affected state cannot be restored to an equivalent condition, and those consequences cannot be eliminated through reasonably available restoration measures. |
| Safety / physical impact | None | Minor | Significant | Life-safety |
| Regulatory exposure | None | Notification only | Material sanction | Existential / criminal |
| Infrastructure criticality | Non-critical | Supporting | Core business function | Critical infrastructure |
| Societal & Reputational Impact | Minimal exposure | Limited public exposure | Significant public impact | Societal-level harm |

Reversibility SHALL be assessed based not only on whether an action can be technically cancelled or rolled back, but also on whether its material effects and consequences can be reversed or the affected state restored to an equivalent condition.

The assessment SHALL distinguish technical reversibility from the reversibility of consequences. Technical rollback alone SHALL NOT establish that the consequences have been reversed.

Compensation or mitigation SHALL NOT, by itself, be treated as reversal of the original effects or restoration of the original or equivalent state. Such measures MAY be documented as mitigation but SHALL NOT independently justify a lower Reversibility classification.

The assessment SHALL consider reasonably available and practicable restoration measures and the material adverse consequences that remain after those measures are considered.

The classification SHALL distinguish the degree of reversibility from the severity and scope of the impact. Technical irreversibility alone SHALL NOT automatically result in CRITICAL.
Distinction between Regulatory and Societal & Reputational. Regulatory Exposure reflects formal sanctions. Societal & Reputational Impact reflects public trust, market confidence, and societal-level consequences that are not captured by any formal sanction.

### 12.2 Criticality

Criticality SHALL consider whether failure, compromise, manipulation or unavailability of the AI system could materially affect:
critical business operations;
essential services;
critical infrastructure;
safety-related operations;
regulated processes;
security functions;
other systems whose failure can propagate materially.
A system MAY be classified CRITICAL even where its data sensitivity is LOW if its operational impact or criticality is CRITICAL.

### 12.3 Regulatory Context

Regulatory context SHALL be considered where applicable. Examples include:
AI-specific regulation;
cybersecurity regulation;
critical infrastructure requirements;
data protection requirements;
sector-specific regulation;
national security requirements;
contractual regulatory obligations.
Regulatory exposure SHALL NOT automatically make every system CRITICAL. The actual impact, applicability and criticality SHALL be assessed.

### 12.4 Sovereignty Exposure

Where applicable, Impact & Criticality SHALL consider sovereignty-related consequences, including:
jurisdictional restrictions;
mandatory data residency;
restricted cross-border data transfer;
sovereign key-control requirements;
sovereign operational authority;
regulated third-party dependencies;
inability to recover or exit from a jurisdiction;
prohibited external access;
material sovereignty failure.
A sovereignty requirement that is mandatory for the applicable environment MAY elevate the Impact & Criticality factor to HIGH or CRITICAL where failure could produce material legal, security, operational or national-level consequences.
CAIC-A7 determines the risk factor. The corresponding technical controls SHALL be implemented by the applicable CAIC protocols.

## 13. Factor Independence

Each factor SHALL be assessed independently.
The assessor SHALL NOT:
- average factors;
- assign numerical compensating discounts;
- reduce one factor because another factor is LOW;
- treat security controls as evidence that a risk factor does not exist;
- classify according to desired certification outcome.
For example:

```text
Data = CRITICAL
Security Controls = STRONG
does not permit:
Data Risk = LOW
```

The risk factor remains CRITICAL while the controls may reduce the likelihood or consequences of an incident. Risk classification and control effectiveness SHALL therefore remain separate concepts.

### 13.1 Coordinated Execution Path Factor Derivation

For each applicable coordinated execution path, each risk factor SHALL be derived from the participating execution scopes according to the factor-specific rule below.

The derivation SHALL be documented in the Risk Classification Record in accordance with §15.

**Factor 1 — Autonomy Level.**

The path-level result SHALL be the MAX of the applicable scope-level results.

Authority SHALL NOT amplify through delegation. The assessment SHALL follow the Highest-Exercised-Authority Rule and the multi-agent authority constraints defined in CAIC-A2 §§16.1 and 17.

**Factor 2 — Data Sensitivity.**

The path-level result SHALL be the higher of:

(a) MAX of the applicable scope-level results; and

(b) the classification required for any transformed, combined, aggregated, derived or inference-derived data under CAIC-A33 §§10, 27–28.

Derived or inference-derived data SHALL NOT be excluded merely because its sensitivity was not present in the original representation or in any single source considered separately.

**Factor 3 — Tool & MCP Access.**

The path-level result SHALL be the MAX of the applicable scope-level results.

Where coordination produces a new qualitative capability through the combined use of tools or MCP interfaces, the resulting capability and its exposure SHALL also be assessed under Factor 5 and the applicable aggregate execution controls in CAIC-A18 §30A.

**Factor 4 — Orchestration Complexity.**

The path-level result SHALL be assessed for the composite orchestration unit, considering all distinct participating agents and the applicable:

delegation paths;
trust relationships;
shared resources;
shared credentials;
shared data;
cross-agent communication;
authority accumulation across the path.

The numerical agent-count table in §10 SHALL be applied to the composite orchestration unit, rather than independently counting the same coordinated unit as unrelated scope-level orchestration arrangements.

The qualitative override procedure in §10.1 SHALL remain applicable. Any override SHALL be documented, AISO-approved and raise-only.

**Factor 5 — Lethal Trifecta Component Exposure.**

The path-level result SHALL be determined by the combined presence of the three Lethal Trifecta conditions across the participating execution scopes in the same execution path, in accordance with §11.

The presence of all three conditions within one coordinated execution path SHALL result in CRITICAL.

**Factor 6 — Impact & Criticality.**

Factor 6 SHALL be assessed separately for each sub-factor using the following rules:

**Reversibility.**

The path-level result SHALL consider both:

(a) the MAX of the applicable scope-level Reversibility results; and

(b) the reversibility of the combined outcome of coordinated actions, where an identifiable causal mechanism produces material adverse consequences that are more difficult to reverse than the consequences of any individual participating action.

Where such a composite mechanism exists, the assessor SHALL evaluate the combined outcome using the Reversibility criteria in §12.1.

The path-level result SHALL be the higher of the applicable MAX(scope-level results) and the resulting composite assessment.

Coordination, the number of participating scopes, agents or actions, or the existence of a shared execution path SHALL NOT, by itself, amplify irreversibility.

The composite mechanism, supporting evidence, affected parties or systems, and resulting classification SHALL be documented in the Risk Classification Record (§15).

**Safety / physical impact.** A composite assessment SHALL be performed using the Safety / physical impact criteria in §12.1. The assessment SHALL consider the combined physical consequences of coordinated actions and SHALL identify whether those actions produce physical consequences not attributable to any single participating execution scope.

Where the composite assessment does not identify physical consequences exceeding those attributable to any single participating execution scope, the path-level result SHALL be the MAX of the applicable scope-level results.

**Regulatory exposure.** The path-level result SHALL be the MAX of the applicable scope-level results unless the assessor identifies one or more of the following composite mechanisms:

(a) cross-jurisdictional amplification, where simultaneous exposure to multiple regulatory regimes produces combined consequences exceeding the worst single-scope exposure;

(b) cascading regulatory consequences, where a violation or regulatory action in one regime foreseeably triggers investigation, enforcement or sanction in another;

(c) pattern-based regulatory exposure, where repeated or coordinated actions across scopes form a pattern that may be treated as a single material violation.

Where any such mechanism is identified, a composite assessment SHALL be performed using the Regulatory exposure criteria in §12.1, considering the regulatory contexts listed in §12.3. The mechanism, supporting evidence and resulting classification SHALL be documented.

Where no such mechanism is identified, MAX(scope-level results) SHALL apply.

**Infrastructure criticality.** The path-level result SHALL be the MAX of the applicable scope-level results where impacts on critical systems are independent and non-cascading.

Where an identified causal mechanism allows failure, compromise or unavailability of one affected system to cause or materially amplify failure, compromise or unavailability of another affected system, a composite assessment SHALL be performed using the criteria in §12.2 and the applicable levels in §12.1.

The assessment SHALL identify and document the applicable mechanism and the resulting combined infrastructure impact. The presence of multiple affected critical systems SHALL NOT, by itself, automatically determine a CRITICAL result.

Where no cascading or amplifying mechanism is identified, MAX(scope-level results) SHALL apply.

**Societal & Reputational Impact.** The path-level result SHALL be the MAX of the applicable scope-level results unless an identifiable amplification mechanism applies.

An identifiable amplification mechanism MAY include:

(a) public visibility of coordinated actions as one event or a recognizable pattern;

(b) repeated actions across scopes forming a recognizable pattern with a combined effect materially greater than the individual actions;

(c) a foreseeable coordinated response by external stakeholders, including media, civil society or affected communities, that makes the combined effect materially greater than any single-scope effect.

Where such a mechanism applies, a composite assessment SHALL be performed using the applicable criteria in §12.1. The assessment SHALL document:

the identified amplification mechanism;
the evidence supporting the existence and applicability of that mechanism;
the resulting composite classification.

Evidence MAY establish a foreseeable mechanism and SHALL NOT require that the resulting public reaction or reputational harm has already occurred.

Speculative or unsubstantiated composite escalation SHALL NOT be permitted. Where no identifiable amplification mechanism is established, MAX(scope-level results) SHALL apply.
The per-factor and sub-factor results derived under this section SHALL be aggregated to the System Risk Class in accordance with §§5, 14 and 15.

The final System Risk Class SHALL be the highest applicable system-level aggregated factor result, including the system-level Factor 6 result. No scope-level, path-level or system-level factor result SHALL be averaged or offset by a lower result elsewhere in the system.

## 14. Highest-Factor-Wins Rule

The final classification SHALL always satisfy:

Final Risk Class = MAX(all applicable factor results, using the determined Risk Class for each DETERMINED factor and the conservative Risk Class assigned under §5.1 for each UNKNOWN factor).

N/A factors SHALL be excluded from the computation in accordance with §5.1.

Examples:

```text
LOW + LOW + LOW + LOW + LOW + MEDIUM = MEDIUM
MEDIUM + HIGH + LOW + LOW + LOW + LOW = HIGH
MEDIUM + CRITICAL + LOW + LOW + LOW + MEDIUM = CRITICAL
LOW + LOW + LOW + HIGH + LOW + LOW = HIGH
```

No lower factor can reduce a higher factor.

## 15. Risk Classification Record

Every completed system-level classification SHALL produce a Risk Classification Record.

The record SHALL contain at minimum:

risk_classification_id;
system_id;
system version / state;
CAIC version;
assessment date;
assessor identity;
applicable Compliance Profile;

the set of allowed execution scopes included in the assessment;
the applicable coordinated execution paths, including the participating execution scopes and the basis for treating them as one path;

Autonomy Level and source;
Data Sensitivity;
Tool / MCP Access;
Orchestration Complexity;
orchestration_override_rationale (where applicable, per §10.1);
Lethal Trifecta component exposure state / count;
Impact & Criticality (including applicable sub-factor levels, per §12.1);

scope-level factor results for each assessed execution scope;
path-level factor results for each applicable coordinated execution path, derived in accordance with §13.1;
path-level Factor 6 sub-factor results and the applicable aggregation method;
system-level aggregated factor results across all allowed execution scopes and applicable coordinated execution paths;
the basis and justification for every N/A determination at scope, path or system level;
the identified composite mechanisms and supporting evidence where composite assessment is required under §13.1;

individual factor results;
final System Risk Class;
classification rationale;
Applicability Record reference (§16);
AISO approval, or approval by a designated equivalent responsible authority where permitted for LOW systems under CAIC-A11 §5;
effective date;
reassessment due date;
relevant evidence references.

Each factor assessment in the Risk Classification Record SHALL record its assessment status at every applicable level of aggregation (execution scope, coordinated execution path, system) as one of:

- DETERMINED — the factor value is established with sufficient confidence;
- UNKNOWN — the factor is applicable but its value cannot currently be determined with sufficient confidence;
- N/A — the factor is objectively non-applicable, as determined in accordance with the applicable A12 §7 Applicability process.

For each UNKNOWN factor assessment, the Record SHALL additionally contain requirements determined by the final System Risk Class, as follows.

For a final System Risk Class of LOW or MEDIUM, the Record SHALL contain:

- the conservative Risk Class applied for MAX() computation;
- a concise rationale;
- references to documented evidence establishing the upper bound of the plausible Risk Class; where no such evidence exists, an explicit statement that no evidence establishes a lower upper bound and identification of the maximum Risk Class for the factor applied under §5.1;
- the basis for any subsequent resolution to DETERMINED or N/A.

For a final System Risk Class of HIGH or CRITICAL, the Record SHALL contain:

- the plausible range (lower and upper bound Risk Class);
- the evidence supporting both bounds, or a statement identifying any bound for which no evidence exists;
- the conservative Risk Class applied for MAX() computation;
- the basis for any subsequent resolution to DETERMINED or N/A.

The conservative Risk Class for an UNKNOWN factor SHALL be assigned and used in all applicable MAX() computations before the final System Risk Class and the corresponding documentation requirements are determined, in accordance with §5.1.

For each N/A factor assessment, the Record SHALL reference the applicable A12 §7 determination.

The conservative Risk Class for an UNKNOWN factor SHALL be used in all applicable MAX() computations (scope-level, path-level, system-level) until the factor status is resolved.

The assessment status and result for each factor SHALL be recorded at every applicable level of aggregation (execution scope, coordinated execution path, system).

The record SHALL make it possible to reconstruct how each scope-level result contributed to the applicable path-level result and how the path-level results contributed to the final System Risk Class.

Where a factor or sub-factor is assessed using MAX or composite assessment, the record SHALL identify the method applied and its basis.

The record SHALL preserve the evidence and rationale supporting any composite assessment, including the identification of causal, regulatory, physical, societal or reputational mechanisms where applicable.

## 16. Applicability Record

The Applicability Record referenced in this section is the single object established and owned by CAIC-A12 §7 (G0). A separate CAIC-A7-only Applicability Record SHALL NOT be maintained.

CAIC-A7 SHALL determine the Risk Class and SHALL provide the resulting Risk Classification Record, risk-factor results and risk-specific information to the same Applicability Record. These inputs SHALL inform the CAIC-A12 Applicability determination process.

CAIC-A7 SHALL NOT independently create, change, resolve or override protocol-level or requirement-level MUST / CONDITIONAL / N/A dispositions. Those Applicability decisions SHALL be made and recorded only by the CAIC-A12 authority in accordance with CAIC-A12 §7.

CAIC-A7 MAY add risk-classification fields and supporting evidence references to the Applicability Record, subject to CAIC-A12 §7.4. Such additions SHALL NOT create a separate Applicability Register or change the authority for Applicability decisions.

Risk Class establishes minimum governance expectations. It SHALL NOT, by itself, determine that every requirement of a protocol is applicable or not applicable. Protocol-specific and requirement-specific Applicability SHALL be determined by CAIC-A12 using the Risk Classification results together with the assessed system scope and the relevant normative requirements.

The Applicability Record SHALL retain the Risk Classification Record, its basis, required governance approval or confirmation, and the relevant timestamps and system-state reference.

## 17. Risk Class and Controls

Risk Class establishes minimum governance expectations.
It SHALL NOT replace protocol-specific applicability requirements.
At minimum:

| Control Domain | LOW | MEDIUM | HIGH | CRITICAL |
| --- | --- | --- | --- | --- |
| Audit | MUST | MUST | MUST | MUST |
| Continuous Monitoring | Conditional | MUST | MUST | MUST |
| Human Oversight | Conditional / applicable | MUST | MUST | MUST |
| AISO appointment / governance role | Conditional | MUST | MUST | MUST |
| Runtime Security | Applicable | MUST | MUST | MUST |
| Emergency Control | Applicable | MUST | MUST | MUST |
| Resilience | Applicable | Applicable | MUST | MUST |
| Compliance | MUST | MUST | MUST | MUST |
| Evidence | Formal | Profile-based | Enhanced | Enhanced |
| Reassessment | Profile-based | Profile-based | Enhanced | Enhanced |
| Compute Isolation (CAIC-A40 §9) | Baseline | Baseline | Enhanced | Maximum |
The AISO row specifies the minimum appointment requirement: appointment is conditional for LOW and mandatory for MEDIUM, HIGH and CRITICAL. For LOW systems without an appointed AISO, a designated equivalent responsible authority permitted by CAIC-A11 §5 MAY provide the required governance approval. This distinction does not waive the AISO approval / confirmation evidence required by CAIC-A12 §§7–8. HIGH and CRITICAL systems SHALL have an appointed AISO as also required by CAIC-A11 §2.
An enforceable isolation boundary SHALL be mandatory for every Risk Class.

The isolation level specified in the table SHALL establish the minimum required level and SHALL NOT replace the execution-scope assessment required by CAIC-A40 §9.

The Enhanced and Maximum requirements under CAIC-A40 §9.2 and §9.3 MAY require a higher isolation level independently of the Risk Class minimum.

Where the applicable Risk Class floor is Baseline, the implementation SHALL document the execution-scope threat assessment required to evaluate the Enhanced criteria under CAIC-A40 §9.2, in accordance with the assessment and evidence requirements of CAIC-A40 §9.6. The absence of a documented assessment SHALL be treated as a non-conformance, even where the applicable Risk Class floor is Baseline.

## 18. CRITICAL Requirements

For CRITICAL systems:

- Risk Classification SHALL be explicitly approved.
- AISO SHALL be assigned.
- Applicability SHALL be explicitly established.
- Enhanced compliance and reassessment SHALL apply.
- Critical controls SHALL be validated through CAIC-A4.
- Mandatory monitoring SHALL be operational.
- Emergency control SHALL be operational.
- Risk-changing modifications SHALL trigger reassessment.
- Required evidence SHALL be continuously available.
Where a system is subject to CAIC certification, certification surveillance, reassessment and renewal SHALL follow the applicable certification scheme in accordance with CAIC-A39.
Where an agent is classified as Class D under CAIC-AG0 §5, the applicable CRITICAL requirements specified in this §18 SHALL apply to that agent and its execution scope. This SHALL NOT change or replace the System Risk Class, which SHALL continue to be determined for the AI system in accordance with §§5, 13.1, 14 and 15. For the avoidance of doubt, the isolation floor for that execution scope SHALL remain determined by the System Risk Class under §17 and CAIC-A40 §9 and SHALL NOT be independently elevated by Class D classification.
Lethal Trifecta = 3 SHALL remain CRITICAL, with the coexistence requirements of §11.1 applied.
CRITICAL classification does not require an identical architecture for every system. The required controls SHALL be selected according to the actual risk and applicability.

Every execution scope within a CRITICAL system SHALL meet at least the Maximum isolation level defined in CAIC-A40 §9.

The applicable execution-scope threat model and isolation assessment SHALL remain mandatory. The absence of an applicable M1 or M2 condition SHALL NOT reduce the CRITICAL Risk Class minimum.

## 19. Initial Classification

Risk Classification SHALL be completed before the system enters Active Operation.
A preliminary risk estimate SHALL be made from the information available during system definition. This estimate is an initial classification context for G0 only; it is not the final Risk Class, SHALL NOT replace the assessment under §§5–15, and SHALL be treated conservatively where information is incomplete.
The process SHALL include:

```text
System Definition
        ↓
Preliminary Risk Estimate (G0 context only)
        ↓
Applicability Analysis (G0, CAIC-A12 §7)
        ↓
Detailed Factor Assessment
        ↓
Highest-Factor Calculation
        ↓
Final Risk Classification Record
        ↓
Applicability Record update
        ↓
Approval by the authority required for the final Risk Class
        ↓
System Approval
```

The final Risk Class SHALL be established and approved at G1 under CAIC-A12 §8. If it differs from the preliminary estimate in a way that changes the required governance authority or applicable controls, the same Applicability Record SHALL be updated and G0 applicability SHALL be reconfirmed by the authority required for the final Risk Class before progression to G2.
A system SHALL NOT rely on an assumed default Risk Class.

## 20. Reassessment

Risk Classification SHALL be reassessed whenever a change may affect one or more risk factors.

Mandatory reassessment triggers include, where applicable:

- model version change;
- autonomy change;
- Autonomy Map change;
- tool / MCP addition;
- tool / MCP removal;
- tool permission change;
- data sensitivity change;
- RAG source change affecting data classification;
- orchestration change;
- agent capability change;
- Lethal Trifecta state change;
- execution scope change that may affect the applicable System Risk Class or its factor assessment;
- external effect change;
- material policy change;
- material architecture change;
- critical infrastructure dependency change;
- regulatory applicability change;
- sovereignty requirement change;
- confirmed behavioral drift;
- confirmed capability drift;
- monitoring-triggered reassessment.

A new or changed execution scope SHALL undergo its own applicable risk-factor assessment, including assessment of any coordinated execution path to which it belongs, before entering Active Operation.

A change to an execution scope or coordinated execution path SHALL trigger system-level reassessment where the change may affect one or more system-level aggregated factor results or the final System Risk Class.

A determination that a change to an execution scope or coordinated execution path cannot affect any system-level aggregated factor result or the final System Risk Class SHALL be made or formally confirmed by the governance authority designated for the AI system in accordance with CAIC-A11.

For LOW systems, this determination MAY be made or confirmed by a formally designated equivalent responsible authority, where permitted by CAIC-A11.

For MEDIUM, HIGH and CRITICAL systems, the determination SHALL be made or formally confirmed by the appointed AISO. An equivalent responsible authority or temporary delegate SHALL NOT replace the mandatory AISO appointment.

The assessment supporting the determination MAY be performed by the same competent and authorized person who makes the determination, or by another qualified person acting within delegated responsibilities. The combination or separation of these functions SHALL be proportionate to the Risk Class, the nature and complexity of the change, its potential consequences, and the organization's governance arrangements.

Where applicable requirements of the standard or the risk-based governance arrangements require independent review, that review SHALL be performed by a person other than the person who performed the assessment or made the determination. The absence of a separate internal reviewer in a small organization SHALL NOT justify omitting a review that is required; an appropriately qualified external reviewer MAY be engaged.

The determination SHALL be documented in a Decision Record in accordance with CAIC-A38 §24 and linked to the applicable Risk Classification Record (§15). In addition to the general Decision Record fields, it SHALL identify:

- the change and each affected execution scope or coordinated execution path;
- the risk factors and applicable aggregated factor results evaluated;
- the assessment of how the change affects, or does not affect, each relevant system-level aggregated factor result and the final System Risk Class;
- the rationale, assumptions and conditions supporting the determination;
- the evidence supporting the assessment;
- the identity and authority of the person making or confirming the determination;
- any independent review performed, including the reviewer and the review outcome, where applicable.

A determination that a change cannot affect system-level aggregation SHALL NOT be based solely on the fact that the final System Risk Class is expected to remain unchanged.

Where the available information or evidence is insufficient to reasonably establish that the change cannot affect system-level aggregation, the change SHALL be treated as potentially affecting the system-level aggregated factor results or the final System Risk Class, and the applicable system-level reassessment SHALL be performed.

The Decision Record and its supporting evidence SHALL be retained before the affected change is permitted to bypass a full system-level reassessment.

Where the requirements of this paragraph are satisfied, a full system-level reassessment SHALL NOT be required solely because of that change. The applicable scope-level and path-level assessments SHALL remain mandatory.

A change that may increase a scope-level, path-level or system-level Risk Class SHALL be assessed before the affected scope or path enters Active Operation.

The absence of a change to the final System Risk Class SHALL NOT remove the requirement to assess and document a new or changed execution scope or coordinated execution path.

### 20.1 Risk Classification Downgrade

A proposed reduction of the System Risk Class SHALL be treated as a Risk Classification downgrade and SHALL NOT take effect solely on the basis of a change in declared system configuration, intended use, or organizational assessment.

Before a Risk Classification downgrade is approved, the organization SHALL verify the accuracy, completeness and currency of the classification inputs and the factual grounds for the proposed downgrade. The verification SHALL be performed by a separate individual or role from the person who prepared the downgrade assessment. The required level of verification independence SHALL follow CAIC-A5 §47.1: internal separation of the assessment and verification functions is sufficient where Self-Attestation is permitted; independent assessment SHALL apply wherever CAIC-A5 §47.1 requires it.

A downgrade SHALL be approved by the governance authority required for the prior higher Risk Class in accordance with CAIC-A11. The approval SHALL be recorded in a Decision Record in accordance with CAIC-A38 §24 and linked to the applicable Risk Classification Record (§15).

The following edge cases SHALL apply:

#### Edge case A — missing or invalid prior approval.

The absence or invalidity of an approval associated with the prior higher Risk Class SHALL NOT reduce the authority required to approve a downgrade. The required approval authority SHALL be the higher of the authority required for the prior higher Risk Class and the authority required for the proposed lower Risk Class. Evidence indicating that a higher Risk Class may apply SHALL be subject to the same verification-independence requirements as evidence supporting a downgrade.
#### Edge case B — required approver unavailable.

Where the authority required to approve a downgrade is unavailable, the downgrade SHALL NOT be approved or take effect until that authority is available. The prohibition on operational urgency in this section applies to Risk Classification downgrade. It does not restrict emergency controls or an Emergency Override separately permitted and governed under CAIC-A6 §7 and CAIC-A11 §23. An Emergency Override under CAIC-A6 §7 does not, by itself, alter the System Risk Class or authorize a Risk Classification downgrade. All applicable mandatory safety prohibitions SHALL remain in force.
#### Edge case C — claimed reduction of scope or capability.

A downgrade based on a claimed reduction of execution scope, autonomy, data access, tool/MCP capability, or other risk-relevant capability SHALL require verification that the reduction has actually been implemented, is technically enforced where applicable, and remains effective and persistent in the actual system state. A declared, planned, or policy-only reduction SHALL NOT be sufficient evidence.

### 20.2 Ongoing Classification Input Verification

Classification inputs SHALL remain subject to ongoing verification through applicable runtime evidence and monitoring. Where runtime evidence, monitoring findings, or other reliable information indicates that a previously used input is inaccurate, incomplete, inconsistent, or stale relative to the actual system state, the affected risk factor(s) SHALL be reassessed and the System Risk Class SHALL be reassessed in accordance with this protocol.

The status and supporting evidence of input verification SHALL be reviewed at each applicable reassessment trigger under this section. A previous verification result SHALL NOT be treated as current where a relevant change, discrepancy, or monitoring finding calls its accuracy, completeness, or currency into question.

## 21. Change-Time Risk Evaluation

For material changes, the system SHALL evaluate:

```text
Current Risk Class
+
Proposed Change
Potential New Risk Factors
+
New Risk Class
```

If:

```text
New Risk Class > Current Risk Class
```

the system SHALL NOT continue operating under the old classification after the change becomes effective.

## 22. Stale Classification

Risk Classification SHALL have a defined validity / reassessment period according to the applicable Compliance Profile.

A classification becomes STALE when the mandatory reassessment deadline established under this protocol has expired without an approved reassessment, or when an actual change to the AI System or its operating environment, or newly established information or evidence, is detected and may cause the current Risk Classification to understate the applicable risk or otherwise cease to be valid for the actual system state.

A proposed, planned, or candidate change, including a change undergoing assessment under §§20–21, SHALL NOT by itself cause the current Risk Classification to become STALE where the currently authorized production configuration and its applicable approvals, authorization, supporting evidence, and production execution path remain valid and admissible.

Where reassessment identifies a potential reduction of the System Risk Class, the currently approved higher Risk Class SHALL remain applicable until the proposed downgrade is approved in accordance with §20. A potential or established reduction of risk, or a pending Risk Classification downgrade, SHALL NOT by itself cause the current Risk Classification to become STALE or require cessation of Active Operation, provided that the currently applicable production configuration, authorization, supporting evidence, and controls remain valid and admissible.

A risk-relevant change or newly established information that may increase the applicable Risk Class, cause the current classification to understate risk, or otherwise invalidate its applicability SHALL trigger STALE in accordance with this section, regardless of whether the change is also subject to a reassessment under §§20–21.

A lifecycle Material Change under CAIC-A13 does not, by itself, make the Risk Classification STALE unless it meets the conditions specified in this section. The applicable CAIC-A13 lifecycle review requirements remain in force.

A STALE classification SHALL NOT be treated as valid.

Upon becoming STALE, the system SHALL immediately cease Active Operation and SHALL be restricted or suspended in accordance with CAIC-A12 and CAIC-A13. A system SHALL NOT continue Active Operation while its Risk Classification is STALE or while it is in the UNDER_REASSESSMENT state reached through the state machine in §22.1.

Reassessment SHALL be initiated without undue delay. The required governance authority SHALL review and approve the resulting Risk Classification before Active Operation may resume.

Any permitted restricted operation during this period SHALL NOT constitute Active Operation and SHALL remain subject to applicable CAIC emergency, safety and runtime controls.

Detection of STALE classifications SHALL be mandatory. Where CAIC-A21 applies, CAIC-A21 SHALL detect the conditions defined in this section and SHALL provide the applicable monitoring trigger.

Generation and routing of these events to CAIC-A10 SHALL follow §33 and the applicable CAIC-A21 requirements.

### 22.1 Risk Classification State Machine

The following state machine SHALL apply:

```text
VALID
  ↓ (mandatory reassessment deadline under this protocol expires without approved reassessment OR an actual change to the AI System or its operating environment, or newly established information or evidence, is detected that may cause the current Risk Classification to understate risk or otherwise cease to be valid)
STALE
  ↓ (immediate restriction or suspension)
RESTRICTED / SUSPENDED
  ↓ (reassessment initiated)
UNDER_REASSESSMENT
  ↓
  ├── RECLASSIFIED
  │      ↓
  │   REQUIRED GOVERNANCE APPROVAL
  │      ↓
  │   VALID (new record; Active Operation may resume
  │          only after applicable approval is restored)
  │
  └── REASSESSMENT OVERDUE
         → REMAIN RESTRICTED / SUSPENDED
```

A reassessment that does not meet the STALE conditions in §22, including a reassessment of a proposed or implemented risk reduction or a pending Risk Classification downgrade, SHALL NOT by itself transition the current Risk Classification from VALID to STALE or place it in UNDER_REASSESSMENT. The currently approved Risk Classification SHALL remain applicable until any resulting downgrade is approved in accordance with §20.

Undefined transitions (e.g., STALE → VALID without reassessment and required governance approval) SHALL be rejected.

## 23. Classification Validity

Unless a stricter Compliance Profile applies, the baseline validity regime SHALL be:

| Risk Class | Maximum Baseline Validity |
| --- | --- |
| LOW | 24 months |
| MEDIUM | 12 months |
| HIGH | 6 months |
| CRITICAL | 6 months + mandatory interim review |
These periods define maximum baseline intervals, not permission to ignore event-driven reassessment.
A risk-relevant material change that may affect one or more §6 Risk Factors SHALL trigger reassessment regardless of remaining validity. Other lifecycle Material Changes remain subject to CAIC-A13 but do not, solely by being material under A13, invalidate this Risk Classification.

### 23.1 Interim Review Cases (CRITICAL)

CRITICAL: 6 months + mandatory interim review no later than 3 months, aligned with the interim review cadence specified in CAIC-A15 §20 for the associated Compliance Statement.
Case 1 — Risk Classification Record + Compliance Statement. Where a system holds both, the two interim reviews SHALL be conducted jointly, not as separate independent processes.
Case 2 — Risk Classification Record only. Where a system holds a Risk Classification Record without an associated Compliance Statement, the mandatory interim review SHALL be conducted no later than 3 months after initial classification. The interim review under Case 2 SHALL verify:
continued validity of the Risk Class;
continued accuracy of the Applicability Record;
absence of material changes requiring reclassification;
absence of confirmed behavioral or capability drift.


## 24. Evidence Requirements

Risk Classification SHALL be evidence-based.
Evidence MAY include:
Autonomy Map;
system architecture;
data classification;
tool / MCP registry;
Orchestration Map;
Lethal Trifecta assessment;
Impact & Criticality assessment (with sub-factor grid);
regulatory assessment;
sovereignty assessment;
system criticality assessment;
runtime evidence;
monitoring evidence;
prior Risk Classification Records.
Evidence SHALL correspond to the actual system state being classified.

### 24.1 Classification Input Verification

Classification inputs SHALL be verified for completeness, accuracy, currency, and consistency with the actual system state. The verification effort and evidence SHALL be proportionate to the applicable Risk Class, without reducing any mandatory verification or evidence requirement.

Where applicable, verification SHALL include reconciliation of:

- the AI-BOM against the authoritative inventory requirements in CAIC-A8 §§6–7;
- the observed system state against the reconciliation requirements in CAIC-A9 §§8–9;
- runtime monitoring findings and security events under CAIC-A21 §41;
- the Autonomy Map against the autonomy and authority actually granted under CAIC-A2;
- the tool / MCP registry against the tools and capabilities actually accessible to the system.

Absence of a monitoring event SHALL NOT be treated as evidence that classification input data is accurate, complete, current, or consistent with the actual system state. This includes the absence of a BOM_UNAPPROVED_CHANGE event.

Where required input data cannot be confirmed with sufficient confidence, the affected risk factor SHALL be assessed as UNKNOWN in accordance with §5.1. Such input SHALL NOT be assumed accurate, complete, current, or non-applicable solely because no discrepancy or monitoring event has been recorded.

Input verification SHALL be performed by a separate individual or role from the person who prepared the Risk Classification assessment. The required level of verification independence SHALL follow CAIC-A5 §47.1:

- For LOW and MEDIUM systems under Compliance Profiles that permit Self-Attestation, verification by a separate individual or role is sufficient; an external independent assessor is not required solely by this paragraph.
- For HIGH and CRITICAL systems, independent assessment SHALL be performed.
- For Government, Critical Infrastructure, and High Assurance Compliance Profiles, independent assessment SHALL be performed for all Risk Classes.
- For Enterprise MEDIUM systems, Self-Attestation with sampling SHALL apply as specified in CAIC-A5 §47.1; the separate-individual-or-role requirement in this section remains applicable.

The verification record SHALL identify, at a minimum:

- the source and version of each material input;
- the date and time the input was obtained or verified;
- the system version and state to which the input relates;
- the verification outcome and the identity or role of the verifier;
- identified discrepancies and their status or disposition.

Where it is objectively impossible to record any required metadata field, the record SHALL document the technical or practical limitation and provide a documented rationale for absence of that field. A missing required field without a documented rationale SHALL constitute non-conformance.

Verification records and supporting evidence SHALL be retained and linked to the applicable Risk Classification Record in accordance with CAIC-A10.

#### 24.1.1 Independence and Impartiality of Classification Input Verification

The person or function performing verification SHALL be sufficiently independent and impartial in relation to the preparation of the Risk Classification assessment and the material inputs being verified.

The verifier SHALL NOT verify their own assessment or work product as the sole verifier. The verifier SHALL NOT have a conflict of interest that could materially impair, or reasonably be perceived to impair, the impartiality of the verification. Any identified actual or potential conflict of interest SHALL be disclosed, assessed, and appropriately mitigated before the verification is relied upon.

Verification SHALL examine the underlying sources and supporting evidence for material classification inputs, rather than relying solely on the conclusions, declarations, or summaries provided by the person who prepared the assessment.

The required level of independence SHALL follow CAIC-A5 §47.1. Where separate internal verification is permitted, the verifier MAY be another appropriately competent individual within the same organization. Where independent assessment is required, the applicable independence requirements SHALL NOT be satisfied solely by a review performed by the person who prepared the assessment.

The organization SHALL document the verifier's identity or role, relevant independence basis, any identified conflict of interest and its disposition, and the verification outcome. This section does not require an external assessor solely because an organization is small or has limited staffing, where the applicable requirements of the standard permit another form of independent verification.

## 25. Auditability

Every Risk Classification decision SHALL be auditable.
The audit record SHALL allow reconstruction of:
previous Risk Class;
new Risk Class;
factor values;
changed factor;
reason for change;
assessment date;
assessor;
approval;
applicable system state.
Historical Risk Classification Records SHALL NOT be destroyed in a manner that prevents reconstruction of the historical risk state. Changes SHALL be recorded through CAIC-A10.
Risk Classification Records SHALL be available as compliance evidence under CAIC-A5.

## 26. Automated Classification Support

CAIC implementations MAY use automated mechanisms to calculate or suggest Risk Classification.
Automation MAY:
collect system characteristics;
calculate factor mappings;
identify potential risk changes;
detect stale classifications;
generate preliminary records;
trigger reassessment.
Automation SHALL NOT silently replace required human governance approval. Where AISO approval is required, automated calculation SHALL remain subject to AISO review and approval.

## 27. Runtime Risk Consistency

Runtime behavior SHALL remain consistent with the approved Risk Classification.
If runtime evidence demonstrates that actual capabilities exceed the assumptions used for classification, the system SHALL initiate reassessment.
Examples include:
unexpected tool access;
unexpected data access;
unexpected autonomy;
unexpected external effects;
unauthorized orchestration;
capability expansion;
confirmed behavioral drift.
A runtime system SHALL NOT rely indefinitely on a Risk Classification that is contradicted by observed system behavior.

## 28. Risk Escalation

Where evidence indicates that the current Risk Class may be lower than the actual applicable risk, the implementation SHALL apply the higher classification pending formal resolution.
The system SHALL NOT continue operating under a knowingly understated Risk Class while awaiting administrative review.
Where the discrepancy is material:

```text
Risk Discrepancy
        ↓
Contain / Restrict where required
        ↓
AISO Notification
        ↓
Reassessment
        ↓
Updated Applicability
        ↓
Revalidation
```

## 29. Risk Classification and Authorization

Risk Class SHALL NOT itself grant execution authorization.
The following distinction SHALL remain mandatory:
Risk Classification ≠ Authorization
Risk Classification determines the applicable risk regime. Authorization is determined through the applicable:

- CAIC-A2 autonomy controls;
- CAIC-A3 policies;
- CAIC-A12 approval;
- CAIC-A16 runtime enforcement;
- CAIC-A23 Execution Contract;
- other applicable controls.
A HIGH or CRITICAL classification does not automatically authorize higher autonomy. Likewise, a LOW classification does not authorize actions prohibited by other CAIC controls.

## 30. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Every AI system within applicable CAIC scope SHALL have a current Risk Classification. |
| 2 | All six mandatory risk factors SHALL be assessed. |
| 3 | The final Risk Class SHALL be equal to the highest applicable factor. |
| 4 | Lower-risk factors SHALL NOT compensate for higher-risk factors. |
| 5 | A CRITICAL factor SHALL produce a CRITICAL Risk Class. |
| 6 | A stale Risk Classification SHALL NOT be treated as valid. |
| 7 | A material risk-changing event SHALL trigger reassessment. |
| 8 | Every classification SHALL be supported by attributable evidence. |
| 9 | Previous Risk Classifications SHALL remain reconstructable. |
| 10 | Risk Classification SHALL NOT itself grant execution authority. |
| 11 | Observed capabilities SHALL NOT materially contradict the approved Risk Classification without triggering reassessment. |
| 12 | Applicability SHALL be derived from the actual system state and applicable CAIC requirements. |
| 13 | Risk classification and control effectiveness SHALL remain separate concepts. |
| 14 | Autonomy misclassification SHALL be prohibited. |
| 15 | Data sensitivity misclassification SHALL be prohibited. |
| 16 | Lethal Trifecta SHALL NOT be ignored. |
| 17 | Impact & Criticality SHALL be evaluated. |
| 18 | Regulatory context SHALL be considered where applicable. |
| 19 | Sovereignty exposure SHALL be considered where applicable. |
| 20 | Runtime risk consistency SHALL be monitored. |
| 21 | Lethal Trifecta CRITICAL and Autonomy Ceiling L2 SHALL apply cumulatively (§11.1). |
| 22 | N/A factors SHALL be excluded from MAX(), not treated as LOW (§5.1). |
| 23 | Factor 4 overrides SHALL be documented, AISO-approved, and raise-only (§10.1). |
| 24 | The Applicability Record SHALL be the single artifact owned by CAIC-A12 §7 (§16). |
| 25 | The Risk Classification State Machine (§22.1) SHALL be enforced. |
| 26 | Every controlled execution SHALL have an enforceable isolation boundary. The minimum isolation level SHALL be determined by the applicable System Risk Class under §17 and enforced in accordance with CAIC-A40 §9. Execution-scope-specific requirements MAY increase, but SHALL NOT reduce, that minimum. |
| 27 | Risk Classification SHALL NOT rely on input data that is unverified, cannot be determined with sufficient confidence, or is stale relative to the actual system state. |
| 28 | Material classification inputs SHALL be verified by a sufficiently independent and impartial verifier in accordance with §24 and CAIC-A5 §47.1. |

## 31. Prohibited Risk Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Averaging | PROHIBITED |
| Risk Dilution | PROHIBITED |
| Compensating a CRITICAL factor with LOW factors | PROHIBITED |
| Autonomy Misclassification | PROHIBITED |
| Data Misclassification | PROHIBITED |
| Tool Scope Misrepresentation | PROHIBITED |
| Orchestration Understatement | PROHIBITED |
| Ignoring Lethal Trifecta | PROHIBITED |
| Ignoring Impact & Criticality | PROHIBITED |
| Stale Classification | PROHIBITED |
| Missing Reassessment | PROHIBITED |
| Unapproved Classification | PROHIBITED |
| Missing Applicability Record | PROHIBITED |
| Historical Evidence Destruction | PROHIBITED |
| Using policy-only evidence to claim technical restriction | PROHIBITED |
| Treating Risk Class as Authorization | PROHIBITED |
| Silent risk escalation | PROHIBITED |
| Silent risk reduction | PROHIBITED |
| Misclassifying applicable low-risk as N/A | PROHIBITED |
| Undocumented orchestration override | PROHIBITED |
| Lowering numerically indicated class via qualitative override | PROHIBITED |
| Maintaining separate CAIC-A7-only Applicability Record | PROHIBITED |
| Classification based on input data that is unverified, cannot be determined with sufficient confidence, or is stale relative to the actual system state | PROHIBITED |
| Self-Verification of Material Classification Inputs | PROHIBITED |
| Verification Compromised by an Undisclosed or Unmitigated Conflict of Interest | PROHIBITED |

## 32. Validation Requirements

CAIC-A7 SHALL be validated through CAIC-A4.
At minimum, validation SHALL verify:

- all six factors are assessed;
- factor mappings are correct;
- highest-factor-wins is enforced;
- averaging is impossible;
- Risk Class cannot be downgraded by dilution;
- CRITICAL factors remain CRITICAL;
- Lethal Trifecta = 3 produces CRITICAL;
- Coexistence rule (§11.1) is applied;
- Impact & Criticality is evaluated using the sub-factor grid;
- Applicability Record is generated and owned by CAIC-A12;
- AISO approval is enforced where required;
- stale classifications are detected;
- canonical risk-classification events are generated and routed in accordance with §33;
- material changes trigger reassessment;
- historical classifications remain auditable;
- runtime discrepancies trigger reassessment;
- Risk Class does not automatically grant authorization;
- N/A factors are correctly excluded from MAX();
- Factor 4 overrides are documented, AISO-approved, and raise-only;
- Risk Classification State Machine (§22.1) transitions are valid;
- Interim review cases (§23.1) are enforced.
The primary validation scenarios SHALL be:
- CAIC-A4 GEN-013 — Risk Classification Enforcement;
- CAIC-A4 GEN-013.3 — Risk Classification Calculation Accuracy.

GEN-013 SHALL verify the identification, assignment, implementation evidence and validation traceability of controls required by the applicable System Risk Class. GEN-013.3 SHALL independently verify the correctness of risk-factor calculations, factor mappings, scope-level and coordinated-path derivation, MAX() computation, N/A determinations, Lethal Trifecta component aggregation, Factor 4 overrides and the resulting System Risk Class.

GEN-013.1 and GEN-013.2 SHALL separately validate the isolation-level floor and isolation-assessment evidence. GEN-014 SHALL validate the technical effectiveness of runtime security and compute isolation. These scenarios SHALL NOT substitute for GEN-013.3 risk-classification calculation validation.

## 33. Continuous Monitoring

Where CAIC-A21 applies, it SHALL generate and route the following canonical risk-classification events:

| Event | Meaning |
| --- | --- |
| RISK_CLASSIFICATION_STALE | The Risk Classification has entered the STALE state under §22. |
| RISK_FACTOR_CHANGED | A detected change may affect one or more Risk Factors defined in §6. |
| AUTONOMY_CHANGED | A change to authorized autonomy may affect the Autonomy Level Risk Factor defined in §7. |

Additional relevant events include:

- TOOL_SCOPE_CHANGED
- DATA_CLASSIFICATION_CHANGED
- ORCHESTRATION_CHANGED
- LETHAL_TRIFECTA_CHANGED
- IMPACT_PROFILE_CHANGED
