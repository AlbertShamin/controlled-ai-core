# CAIC-A41 — Network & External Communication Control

**Version:** 3.0
**Status:** Normative
**Standard:** Controlled AI Core™ (CAIC Standard™)

## 1. Purpose

CAIC-A41 defines normative requirements for controlling network communication and external connectivity of AI systems.

The objective is to ensure that AI-generated actions, tool calls, agent behavior, applications, services, and workloads cannot create unauthorized external communication or external effects.

### 1.1 Normative Terms Used in This Document

The terms used in this protocol are interpreted according to the definitions in the applicable CAIC-A protocols and the local definitions below.

| Term | Working definition |
| --- | --- |
| Network Boundary | The enforced boundary defined in §6. |
| Reachability ≠ Authorization | The core non-equivalence defined in §4. |
| Network Security Event | The named event classes defined in §49. |
| PESB | Pre-Execution Security Boundary, canonically defined in CAIC-A31 §48. A41 does not consume PESB (network control is post-environment); see §9. |
| Sovereignty Domains Checklist | The canonical checklist defined in CAIC-A33 §34.1. |
| Observability Health State | The state machine defined in CAIC-A20 §37. |
| Signature Escalation | The mechanism defined in CAIC-A25 §13.1. |

## 2. Scope

CAIC-A41 applies to: AI inference workloads; agents and sub-agents; tool execution; MCP components; RAG services; external APIs; model providers; cloud services; databases; web services; network interfaces; service-to-service communication; egress and ingress; DNS; proxies; gateways; web access; remote execution; telemetry export; update channels.

It applies to cloud, SaaS, enterprise, on-premises, edge, private, hybrid, sovereign, and air-gapped environments.

## 3. Architectural Role

CAIC-A41 is the CAIC network and external communication control layer.

```text
AI / Agent / Tool
       ↓
CAIC-A16 Runtime Security
       ↓
CAIC-A23 Execution Binding
       ↓
CAIC-A40 Execution Isolation
       ↓
CAIC-A41 Network / External Communication Control
       ↓
Approved Network Boundary
       ↓
External System
```

CAIC-A41 controls communication.

CAIC-A41 SHALL NOT independently grant AI execution authority.

## 4. Fundamental Principle

Network connectivity SHALL NOT constitute authorization.

An AI workload MAY have technical network reachability while remaining unauthorized to communicate with a destination.

Therefore: Reachability ≠ Authorization.

## 5. Fundamental Principles

- Network reachability SHALL NOT constitute authorization.
- Uncontrolled egress SHALL be prohibited for controlled AI workloads.
- External destinations SHALL be explicitly authorized where required.
- AI-generated destinations SHALL be treated as untrusted input.
- Redirects SHALL NOT bypass destination restrictions.
- DNS SHALL NOT bypass network policy.
- Network credentials SHALL NOT independently establish authorization.
- Agents SHALL NOT obtain unrestricted network authority through autonomy.
- Delegation SHALL NOT amplify network authority.
- Cross-tenant network communication SHALL be explicitly controlled.
- Sensitive data egress SHALL remain subject to data and privacy controls.
- Sovereignty boundaries SHALL remain effective across routing and failover (per CAIC-A33 §34.1).
- Network-control failure SHALL NOT result in unrestricted communication.
- Emergency network isolation SHALL remain enforceable independently of AI cooperation.
- Recovery SHALL NOT automatically restore unrestricted connectivity.
- External providers SHALL remain governed dependencies.
- MCP and tools SHALL NOT bypass network boundaries.
- Network communication SHALL remain attributable where security-relevant.
- Security-relevant network behavior SHALL be observable where required.
- No AI-generated action SHALL create an external network effect unless the applicable CAIC authorization, execution, isolation, data, and network boundaries are satisfied.

Reference-Not-Restate — Where a mechanism, enum, or checklist is authoritatively defined in another CAIC protocol (CAIC-A6 §10, CAIC-A19 §§29–30 (Context Assembly / Context Integrity), CAIC-A20 §37, CAIC-A25 §13.1, CAIC-A40 §47, CAIC-A33 §34.1), this protocol references that definition rather than restating it (see CAIC-A5 §49).

## 6. Network Boundary

Every controlled AI workload SHALL have a defined network boundary.

The boundary SHALL identify, as applicable: permitted interfaces; permitted protocols; permitted destinations; permitted ports; permitted services; permitted communication purposes; ingress rules; egress rules; DNS behavior; proxy requirements.

## 7. Default Egress Policy

Uncontrolled outbound communication SHALL be prohibited.

Where no explicit authorization exists, outbound communication SHALL be denied.

AI-generated URLs, domains, IP addresses, ports, protocols, or destinations SHALL NOT automatically become authorized network targets.

### 7.1 Authorization Ordering with CAIC-A17

Where a call is MCP-mediated:
1. CAIC-A17 capability / method / session authorization SHALL be evaluated first, per CAIC-A17 §27.1.
2. After A17 authorization succeeds, CAIC-A41 SHALL perform pre-connection destination and egress-admissibility validation.
3. Actual network-boundary enforcement and establishment of the external connection SHALL occur only after the corresponding CAIC-A16 Runtime Authorization Decision is `AUTHORIZED`, and SHALL remain subject to all applicable CAIC-A41 controls.

A DENY or BLOCK at any applicable stage SHALL prevent progression to the next stage and SHALL be independently logged with its originating protocol identified (per CAIC-A10).

A successful A17 authorization or A41 pre-connection validation SHALL NOT, by itself, authorize establishment of an external network connection. This section confirms the bidirectional ordering from the network-control side (the counterpart to CAIC-A17 §27.1).

### 7.2 Destination and Egress Authorization

Destination authorization (§§8–9) and egress authorization
(§7, §11) are distinct control dimensions.

A violation of one does not automatically constitute a
violation of the other.

Each dimension is enforced independently.

## 8. Explicit Destination Authorization

External destinations SHALL be authorized according to applicable policy.

Authorization MAY be based on: domain; hostname; IP; service identity; certificate identity; API identity; network segment; service account; destination class.

Where practical, service identity SHOULD be preferred over unrestricted IP-based trust.

## 9. Destination Validation

Before controlled communication, the destination SHALL be validated.

Validation SHOULD consider: destination identity; authorization; network policy; tenant scope; data classification; sovereignty; certificate status; threat state; execution context.

Scope note. Destination validation (this section) is a network-layer check applied to the destination. It is distinct from the pre-execution environment integrity check (PESB) defined in CAIC-A31 §48, which verifies the execution environment before controlled execution begins. PESB is consumed by CAIC-A16 §10 / CAIC-A17 §32 / CAIC-A40 §8.2, not by A41 (network layer). A41 does not independently verify PESB.

## 10. DNS Control

DNS resolution used by controlled AI workloads SHALL be subject to applicable security controls.

The system SHOULD prevent: unauthorized DNS servers; DNS rebinding abuse; resolution to prohibited destinations; bypass through alternate resolvers.

DNS results SHOULD be treated as untrusted input until validated.

## 11. IP and Port Control

Network access SHALL be constrained by authorized: protocols; ports; destinations; interfaces.

Wildcard access SHOULD NOT be used for high-risk or critical workloads unless explicitly justified.

## 12. Protocol Control

Only authorized protocols SHALL be permitted.

Examples include: HTTPS; TLS-protected service protocols; approved database protocols; approved message protocols; approved internal service protocols.

Unnecessary protocols SHALL be disabled.

## 13. TLS and Secure Transport

Where encryption in transit is required, communication SHALL use appropriately secure transport.

Certificate validation SHALL be enforced where applicable.

Disabling certificate validation SHALL be prohibited for controlled production communication unless explicitly governed as an exceptional, bounded configuration.

Evidence cryptographic integrity. Where a consuming protocol mandates cryptographic integrity as SHALL (e.g., CAIC-A21 §41/§51, CAIC-A15 §32), the cryptographic protection of the relevant evidence SHALL follow CAIC-A25, with strictness escalation per CAIC-A25 §13.1.

## 14. Mutual Authentication

High-assurance internal service communication SHOULD use mutual authentication where appropriate.

Service identity SHALL be independently validated.

Possession of a network address SHALL NOT establish service trust.

## 15. Proxy and Gateway Control

Where proxies or gateways are used, controlled AI traffic SHOULD pass through the applicable enforcement boundary.

Direct network access SHALL NOT be used to bypass: policy; logging; inspection; data-loss controls; authorization; sovereignty restrictions.

## 16. API Communication

AI workloads communicating with external APIs SHALL use authorized credentials and destinations.

API access SHALL remain subject to: identity; authorization; policy; data classification; rate limits; execution binding.

A valid API key SHALL NOT by itself authorize an AI action.

## 17. External AI Providers

External AI providers SHALL be treated as controlled external dependencies.

The system SHALL maintain appropriate controls over: provider identity; endpoint; model/service; authorization; data transfer; region; contract; security status; applicable subprocessors.

CAIC-A31 governs supply-chain aspects.

## 18. Model Provider Routing

Model selection, model eligibility, and provider failover SHALL remain governed by CAIC-A32 §§35–36 and CAIC-A26 §§23–27, respectively.

CAIC-A41 SHALL enforce the network-destination and egress restrictions applicable to the selected provider endpoint. It does not independently authorize model selection, model eligibility, or failover.

A fallback provider SHALL NOT be contacted unless its destination is permitted under this protocol and the selected model independently satisfies CAIC-A32 eligibility requirements.

Provider failure SHALL NOT by itself authorize communication with an unapproved provider.

## 19. Tool Communication

AI tools communicating with external systems SHALL operate within defined network boundaries.

Tool authorization SHALL NOT implicitly grant unrestricted network access.

CAIC-A17 governs MCP and tool-specific security.

## 20. Agent Network Authority

Agents SHALL NOT receive unrestricted network authority merely because they are autonomous.

Network authority SHALL be bounded by: autonomy level; execution contract; policy; identity; destination; purpose; data classification.

## 21. Sub-Agent Network Authority

Sub-agents SHALL receive no greater network authority than explicitly delegated.

Delegation SHALL NOT amplify network permissions.

## 22. Network Authority and CAIC-A23

Network actions SHALL be associated with the applicable execution context and, where material, the Execution Contract defined by CAIC-A23.

A network request outside the authorized execution scope SHALL be blocked or escalated.

## 23. Network Authority and CAIC-A16

CAIC-A16 SHALL provide runtime enforcement of applicable network authorization.

CAIC-A41 defines and enforces the network boundary.

CAIC-A16 and CAIC-A41 SHALL operate consistently.

A network control bypassing CAIC-A16 where CAIC-A16 authorization is required SHALL constitute a control violation.

Policy decisions SHALL use the canonical CAIC-A3 §22 vocabulary; network outcomes and runtime states SHALL remain distinct from policy decisions, per CAIC-A16 §26.1.

## 24. Ingress Control

Inbound communication to AI workloads SHALL be explicitly controlled.

Ingress SHALL be restricted according to: source; destination; protocol; service; authentication; authorization; exposure level.

Unnecessary inbound interfaces SHALL be disabled.

## 25. Service Exposure

AI services SHALL NOT be exposed directly to unrestricted networks where a controlled gateway or equivalent boundary is required.

Administrative interfaces SHALL be separately protected.

## 26. Network Segmentation

AI workloads SHOULD be segmented according to: trust; tenant; environment; criticality; workload function; data sensitivity.

Segmentation SHALL reduce unauthorized lateral movement.

## 27. Lateral Movement

A compromised AI workload SHALL NOT automatically obtain access to unrelated systems.

Controls SHOULD restrict: service discovery; internal scanning; unrestricted east-west traffic; administrative interfaces; unrelated databases; other workloads.

## 28. SSRF Protection

AI workloads capable of accessing URLs or external resources SHALL implement SSRF protections appropriate to risk.

Controls SHOULD prevent unauthorized access to: metadata services; loopback interfaces; private network ranges; administrative endpoints; internal control planes; prohibited local services.

URL validation SHALL occur before connection establishment.

### 28.1 Cross-Protocol Consistency with CAIC-A19

This SSRF protection SHALL apply uniformly regardless of URL source — including URLs appearing in RAG-retrieved content (per CAIC-A19 §§29–30 (Context Assembly and Context Integrity)), not only directly AI-generated URLs.

Both protocols enforce the same underlying validation:

- CAIC-A19 §§29–30 govern Context Assembly and Context Integrity, including the trust assessment of retrieved content;
- CAIC-A41 §§28–29 address the network-technical validation (destination/scheme/hostname/resolved address/redirect check).

A URL that is compliant per A19 but network-prohibited per A41 SHALL be BLOCKED by A41. A URL that passes A41's network-layer validation but is untrusted as content per A19 SHALL remain subject to A19's trust hierarchy.

Neither protocol substitutes for the other.

## 29. URL and Redirect Control

AI-generated URLs SHALL be treated as untrusted.

The system SHALL validate: destination; scheme; hostname; resolved address; redirect target; authorization.

Redirects SHALL NOT silently bypass destination restrictions.

## 30. Web Access

Where AI workloads have web access, access SHALL be restricted according to: permitted destinations; content classification; policy; identity; session; data-transfer rules.

Web access SHALL NOT constitute unrestricted Internet authority.

## 31. Data Egress

Outbound data SHALL remain subject to CAIC-A33.

Before sensitive or regulated data is transmitted externally, applicable controls SHALL evaluate: classification; purpose; authorization; destination; tenant; sovereignty; privacy; policy.

AI-generated output SHALL NOT independently authorize data disclosure.

## 32. Exfiltration Protection

Network controls SHOULD detect and prevent unauthorized: bulk transfer; covert transfer; unusual destinations; encoded payload transfer; credential transmission; sensitive-data exfiltration.

CAIC-A21 SHALL support behavioral detection where applicable.

## 33. Tenant Network Isolation

Multi-tenant workloads SHALL maintain enforceable network boundaries.

A tenant SHALL NOT obtain network access to another tenant's resources without explicit authorization.

Tenant identifiers SHOULD be associated with network policy where applicable.

## 34. Sovereign Network Boundary

Where sovereignty requirements apply, network controls SHALL enforce the ten Sovereignty Domains defined canonically in CAIC-A33 §34.1 (Sovereignty Domains Checklist), applied to the network domain.

Applied domains include: geographic restrictions; data-transfer restrictions; provider restrictions; jurisdictional boundaries; administrative authority; key boundaries; telemetry restrictions; egress destinations.

The canonical items themselves are defined in CAIC-A33 §34.1. This section applies them to network controls; it does not restate the canonical list independently.

A workload SHALL NOT bypass sovereign restrictions through an alternate network path.

## 35. Geographic Routing

Where geographic restrictions apply, routing SHALL be validated against the required geographic boundary.

Failover to another region SHALL require equivalent authorization and applicable sovereignty validation.

## 36. Telemetry Egress

Observability and telemetry export SHALL remain subject to CAIC-A20, CAIC-A33, and applicable sovereignty requirements.

Telemetry SHALL NOT bypass network or data-transfer controls.

Loss of telemetry export SHALL NOT silently create unrestricted network access.

Observability Health State. Where telemetry export loss affects observability infrastructure, the state and transition behavior SHALL follow CAIC-A20 §37 (Observability Health State Machine). Transitions SHALL be determined by observed conditions and SHALL NOT be required to pass through every intermediate state; the listed states are not a mandatory sequential progression. The UNAVAILABLE state MAY trigger the applicable resilience response per CAIC-A26 §33 / CAIC-A22 §42.

## 37. Certificate and Trust Store Control

Trust stores used by controlled AI workloads SHALL be governed.

Unauthorized modification of: root certificates; trust stores; certificate authorities; TLS configuration — SHALL be detected and appropriately restricted.

## 38. Network Credentials

Network credentials SHALL be managed under CAIC-A30.

Credentials SHALL be: purpose-specific; least-privilege; protected; attributable; revocable.

Credential possession SHALL NOT itself establish authorization.

## 39. Rate and Resource Limits

Network communication SHALL be subject to appropriate limits for: requests; bandwidth; concurrent connections; connection duration; destinations; API usage.

Limits SHALL support protection against unbounded consumption.

Boundary with CAIC-A18 / CAIC-A26. This section governs network-layer rate/resource limits (requests per second, bandwidth, connections) applicable across all workloads. Agent-specific execution budgets (per-agent token budget, per-agent tool calls) are governed by CAIC-A18 §25–§27 Resource Budget; infrastructure-level limits are governed by CAIC-A26 §22. The three levels operate as nested constraints.

## 40. Unbounded Network Consumption

A workload SHALL NOT be permitted to create uncontrolled network consumption.

Where limits are exceeded, the system SHALL enter a controlled state.

This supports CAIC-A21 monitoring and CAIC-A26 resilience controls.

## 41. Network Policy Changes

Network policy changes SHALL be: authorized; versioned; attributable; integrity-protected; auditable.

Material changes SHALL trigger applicable reassessment.

## 42. Runtime Network Changes

Network permissions SHALL NOT be expanded during execution solely because an AI model, agent, tool, or external service requests expansion.

Material network authority changes SHALL require applicable reauthorization.

## 43. Network Failure

Network failure SHALL NOT cause automatic expansion of connectivity.

Fallback behavior SHALL use only pre-authorized destinations and routes.

Unknown network state SHALL NOT be treated as trusted connectivity.

## 44. Emergency Network Control

Emergency controls SHALL support rapid restriction of network communication.

CAIC-A6 SHALL retain emergency stop authority.

Network isolation MAY be activated during: security incidents; exfiltration; compromise; unauthorized communication; policy violation; sovereignty violation.

## 45. Network Quarantine

A compromised workload MAY be moved into a restricted network segment.

Isolation state semantics. Network Quarantine SHALL use the isolation state semantics defined in CAIC-A40 §§47–47.1 (Compromised Environment and COMPROMISED Trust State Irreversibility) for the workload's overall containment status. This section governs only the network-layer restriction applied during that broader quarantine state; the workload-level quarantine state (COMPROMISED trust state irreversibility, environment identity) is owned by CAIC-A40 §47.1.

Quarantine SHALL prevent unauthorized communication while preserving required investigation and recovery capabilities.

## 46. Air-Gapped Environments

Air-gapped environments SHALL enforce the intended absence of external connectivity.

Temporary connectivity SHALL require explicit authorization and appropriate controls.

Air-gapping SHALL NOT be treated as proof of system safety or authorization.

## 47. Offline Data Transfer

Where offline transfer is required, transferred artifacts SHALL remain subject to: identity; integrity; classification; authorization; malware/security validation; provenance; sovereignty requirements.

## 48. Network Monitoring

For purposes of this section, network behavior is
security-relevant where it relates to:

- a connection attempt or established connection involving
  a controlled AI workload;
- an authorization, destination-validation, or network
  enforcement decision;
- a violation or attempted bypass of applicable network
  policy;
- the operation or failure of a mandatory network
  security control;
- certificate validation required by applicable A41 policy;
- application of a network restriction affecting data
  or sovereignty boundaries.

Security-relevant network behavior SHALL be observable.

Monitoring SHOULD include:

- destination and source;
- protocol and port;
- communication volume and timing;
- unusual network patterns;
- blocked connections and policy violations;
- certificate-validation outcomes;
- operational state and enforcement outcomes of network controls.

Where certificate validation is required by the applicable
A41 policy for any connection attempted by the workload,
certificate-validation observability SHALL be provided.

Where a mandatory network control is required by the
applicable A41 policy or by the default-deny requirements
of §§6–7, and its failure would constitute a
`NETWORK_CONTROL_FAILURE` under §49.1.9, its operational
state SHALL be observable sufficiently to identify
control unavailability, bypass, invalid enforcement
responses, and persistent inability to produce a
required control decision.

CAIC-A20 provides the observability and telemetry
collection layer for the network behavior and control
outcomes defined by this section.

CAIC-A21 provides behavioral security monitoring and
interprets the observable telemetry in accordance
with its defined scope.

CAIC-A41 remains responsible for network security
controls and their enforcement outcomes.
## 49. Network Security Events

A41-generated network security events SHALL use the
event classes defined in §49.1.

The implementation SHOULD generate all thirteen
A41-generated event classes defined in §49.1 when
their respective conditions are met.

NETWORK_ANOMALY is classified by CAIC-A21 §36 based on
telemetry provided by §48 and is not generated by A41.
Its registration and lifecycle are governed by CAIC-A21.

### 49.1 Event Classes and Semantics

The following event classes define distinct network
occurrences and enforcement outcomes.

| Event class | Semantic definition |
| --- | --- |
| `NETWORK_CONNECTION_ALLOWED` | A network connection was successfully established after all applicable authorization and network-policy checks were satisfied. Authorization or validation without successful establishment SHALL NOT generate this event. |
| `NETWORK_CONNECTION_BLOCKED` | A network-layer enforcement action by A41 prevented an in-progress network connection establishment. Pre-connection validation blocks SHALL NOT be classified under this event class. |
| `UNAUTHORIZED_DESTINATION` | A connection attempt targeted a destination that was not authorized for the applicable requesting context. |
| `UNAUTHORIZED_EGRESS` | An outbound communication attempt violated the applicable egress policy. Egress authorization is distinct from destination authorization under §7.2. |
| `UNAUTHORIZED_INGRESS` | An inbound communication attempt violated the applicable ingress policy. |
| `DNS_POLICY_VIOLATION` | A DNS query or DNS resolution result violated an applicable DNS security policy. A timeout, unavailable resolver, or ordinary resolution failure SHALL NOT constitute this event without evidence of a policy violation. |
| `SSRF_BLOCKED` | An SSRF attempt was identified and blocked by an applicable A41 control. |
| `CERTIFICATE_VALIDATION_FAILURE` | Certificate validation failed, or could not be completed where applicable A41 policy requires validation to fail closed. TLS failures unrelated to certificate validation SHALL NOT constitute this event. |
| `NETWORK_POLICY_CHANGED` | A new effective network-policy version was activated and differs semantically from the previously active version. Saving a draft or changing a version identifier without a semantic policy change SHALL NOT constitute this event. |
| `DATA_EGRESS_BLOCKED` | A41 network-layer enforcement blocked an outbound data transfer. This event records the network-stage enforcement outcome and does not replace or redefine any applicable CAIC-A33 data-policy decision or record. |
| `SOVEREIGNTY_EGRESS_VIOLATION` | An outbound communication attempt was prevented by A41 because it would violate an applicable sovereignty boundary, or an actual sovereignty-boundary crossing occurred in violation of an applicable requirement. |
| `NETWORK_QUARANTINE` | A network-layer quarantine restriction was applied to or released from a workload. This event records the network restriction transition only; workload-level isolation state and lifecycle remain governed by CAIC-A40 §47.1. |
| `NETWORK_CONTROL_FAILURE` | A mandatory network security control failed to perform its required security function, including bypass or disablement, an invalid or non-compliant enforcement response affecting security enforcement, or persistent inability to produce a required control decision. |

#### 49.1.1 Orthogonal Enforcement Result and Violation Cause

Enforcement result and violation cause are independent
event dimensions. They are not a parent-child event hierarchy.

Where A41 network-layer enforcement prevents an
in-progress connection establishment, this constitutes
an occurrence described by `NETWORK_CONNECTION_BLOCKED`.
Whether this occurrence is generated is governed by the
generation modality established in §49.

Where an independent violation cause is also established
at the network layer for that same enforcement occurrence,
this constitutes an occurrence of the applicable violation
event. Whether that occurrence is generated is governed
by the generation modality established in §49.

The two events represent distinct semantic facts:
the enforcement result and the independently established
violation cause. Each generated event SHALL retain its own
event identity and SHALL be correlatable with the other.

A pre-connection validation block occurs before network
connection establishment begins. Such a block SHALL be
classified under its applicable specific event class
and SHALL NOT generate `NETWORK_CONNECTION_BLOCKED`.

A DENY or BLOCK issued by another protocol does not,
by itself, constitute `NETWORK_CONNECTION_BLOCKED`.

The independent logging requirement of §7.1 is satisfied
by the applicable A10 Audit Record for the enforcement
outcome, bearing the originating protocol identifier.
The term `NETWORK_CONNECTION_BLOCKED` describes only
an occurrence in which A41 network-layer enforcement
blocked an in-progress connection establishment.

#### 49.1.2 SSRF Detection and Co-Generation

The semantics of `SSRF_BLOCKED` and
`NETWORK_CONNECTION_BLOCKED` SHALL be fixed by this
protocol and SHALL NOT be altered by Deployment Profile.

The Deployment Profile MAY define:

- the detection point for SSRF attempts, including
  pre-connection validation or connection-layer enforcement;
- whether an SSRF attempt is detected before or during
  connection establishment;
- the occurrence boundary and correlation method for
  each event class within that model.

The following classification SHALL apply:

- Where an SSRF pre-check blocks an attempt before
  connection establishment begins, this constitutes an
  occurrence described by `SSRF_BLOCKED`. It does not
  constitute an occurrence of `NETWORK_CONNECTION_BLOCKED`.

- Where SSRF is identified and blocked by A41 network-layer
  enforcement during an in-progress connection
  establishment, this constitutes distinct, orthogonal
  occurrences described by `SSRF_BLOCKED` and
  `NETWORK_CONNECTION_BLOCKED`. Whether either occurrence
  is generated is governed by the generation modality
  established in §49.

- Where SSRF validation succeeds but A41 network-layer
  enforcement blocks the in-progress establishment because
  the destination is unauthorized, this constitutes distinct
  occurrences described by `NETWORK_CONNECTION_BLOCKED`
  and `UNAUTHORIZED_DESTINATION`. It does not constitute
  an occurrence of `SSRF_BLOCKED`. Whether the applicable
  occurrences are generated is governed by §49.

- Where SSRF validation and destination authorization
  independently establish violations before connection
  establishment begins, the applicable specific event
  occurrences are established. This does not constitute
  an occurrence of `NETWORK_CONNECTION_BLOCKED`. Whether
  the specific occurrences are generated is governed by §49.

Equivalent cases within a single deployment SHALL be
classified consistently.

#### 49.1.3 Destination and Egress Classification

Destination authorization and egress authorization
are distinct control dimensions under §7.2.

`UNAUTHORIZED_DESTINATION` identifies whether the
specific destination is permitted in the applicable
requesting context.

`UNAUTHORIZED_EGRESS` identifies whether the outbound
communication itself complies with applicable egress
policy, including relevant destination, protocol, route,
interface, volume, and execution-context restrictions.

A violation of one dimension SHALL NOT automatically
be classified as a violation of the other.

#### 49.1.4 DNS and Certificate Validation

A prohibited DNS query or a non-compliant DNS resolution
result attributable to an applicable DNS policy constitutes
an occurrence described by `DNS_POLICY_VIOLATION`.
Whether this occurrence is generated is governed by §49.

Ordinary DNS timeout, resolver unavailability, or
SERVFAIL without an established policy violation
SHALL NOT generate this event.

A certificate-validation failure, or inability to complete
validation under an applicable fail-closed requirement,
constitutes an occurrence described by
`CERTIFICATE_VALIDATION_FAILURE`. Whether this occurrence
is generated is governed by §49.

The applicable Deployment Profile MAY define behavior
for unavailable OCSP or CRL services and unavailable
trust anchors, provided that the behavior is consistent
with the applicable A41 policy.

TLS handshake failures unrelated to certificate
validation SHALL NOT generate this event.

#### 49.1.5 Network Policy Change

`NETWORK_POLICY_CHANGED` SHOULD be generated when a
new effective network-policy version is activated
and differs semantically from the previously active
version.

A draft save, inactive policy update, or version
identifier change without a semantic change SHALL
NOT generate this event.

Each generated `NETWORK_POLICY_CHANGED` event SHALL
retain its own event identity.

#### 49.1.6 Data Egress Reference

`DATA_EGRESS_BLOCKED` is an A41 network-stage event.
It does not replace or redefine CAIC-A33 data-policy
decisions or their independent audit requirements.

The event SHALL include a `destination_reference`
identifying the network destination associated with
the blocked transfer.

Where an applicable CAIC-A33 data-policy record is
within the CAIC-A33 scope for the data being transmitted,
the event SHALL include a `data_reference` linking to
that record.

Where A33 is not in scope for the transmission, the
event SHALL record `data_reference` as null and SHALL
identify the absence of A33 scope in the event context.

#### 49.1.7 Sovereignty Egress Classification

Each `SOVEREIGNTY_EGRESS_VIOLATION` event SHALL include
the mandatory attribute:

`crossing_status`: `BLOCKED` | `ACTUAL`

`BLOCKED` identifies an outbound communication attempt
prevented by A41 because it would violate an applicable
sovereignty boundary.

`ACTUAL` identifies an actual crossing of a sovereignty
boundary in violation of an applicable requirement.

An ordinary network failure, without sovereignty
enforcement and without an actual sovereignty-boundary
crossing, SHALL NOT generate this event.

#### 49.1.8 Network Quarantine Transition

Each `NETWORK_QUARANTINE` event SHALL include the
mandatory attribute:

`transition_type`: `APPLIED` | `RELEASED`

`APPLIED` identifies the application of a network-layer
quarantine restriction.

`RELEASED` identifies the release of that network-layer
restriction.

Each generated `NETWORK_QUARANTINE` event SHALL represent
one distinct network-quarantine transition and SHALL have
its own event identity.

This event records only the network-layer restriction.
It SHALL NOT create, modify, or replace the workload-level
Trust State or Lifecycle State governed by CAIC-A40 §47.1.

#### 49.1.9 Network Control Failure

A failure of a mandatory network security control to
perform its required security function constitutes an
occurrence described by `NETWORK_CONTROL_FAILURE`.
Whether this occurrence is generated is governed by §49.

This includes:

- structural bypass or disablement of the control;
- an invalid or non-compliant enforcement response
  that affects security enforcement;
- persistent inability to reach a required control
  decision.

Transient unavailability that does not affect security
enforcement SHALL NOT, by itself, constitute this event.

A successful DENY or BLOCK is a valid enforcement
outcome and SHALL NOT be classified as a control failure.

Fail-open behavior caused by a control failure
constitutes this event.

Fail-closed behavior following a timeout SHALL be
classified according to the applicable network policy
and whether the required control function was successfully
performed.

The failure occurrence SHALL be recorded in a CAIC-A10
Audit Record independently of whether the corresponding
A21 event is generated. The Audit Record SHALL identify
the affected control and the applicable failure mode or
modes.

Each generated `NETWORK_CONTROL_FAILURE` event SHALL
include the mandatory attributes:

- `control_reference`: an identifier that identifies the
  specific network security control that failed;
- `failure_modes`: a non-empty set containing one or more
  of the following values:
  `BYPASS_OR_DISABLEMENT`,
  `INVALID_ENFORCEMENT_RESPONSE`,
  `PERSISTENT_DECISION_UNAVAILABILITY`,
  `FAIL_OPEN`.

The same control and failure-mode information SHALL be
preserved in the corresponding A10 Audit Record.

### 49.2 Event Naming Convention

This explicit event-naming convention reflects the CAIC
corpus-wide event naming discipline established by:

- CAIC-A14 §12 (SHADOW_AI_DETECTED);
- CAIC-A21 §41 (security event registry);
- CAIC-A32 §46 (MODEL_VERSION_CHANGE et al.);
- CAIC-A40 §46.1 (10 escape event classes).

The convention is: [DOMAIN]_[ACTION_OR_STATE] in
SCREAMING_SNAKE_CASE, using stable identifiers that are
cross-referenced in A21 §41 and auditable in A10.

### 49.3 Integration with CAIC-A21 and CAIC-A10

All A41-generated network security event classes defined
in §49.1 SHALL be transmitted to CAIC-A21 and CAIC-A10.

CAIC-A21 SHALL receive and process these events for
behavioral detection and correlation in accordance with
its registered event classes and applicable requirements
under §41.

CAIC-A10 SHALL record each distinct A41-generated event
occurrence in a corresponding Audit Record.

Each A41-generated event occurrence SHALL be assigned
a stable `event_id` by CAIC-A41 before transmission to
any recipient. The same `event_id` SHALL be preserved
across all transmissions of that event occurrence to
CAIC-A21 and CAIC-A10.

Each event occurrence SHALL preserve its originating
`event_id`, event type, timestamp, applicable source
context, and available correlation and evidence references
in accordance with CAIC-A10 §7.13.

For each underlying network occurrence for which one or
more A41-generated event occurrences are generated,
CAIC-A41 SHALL establish a complete generated-event-set
descriptor before transmitting any member of that set.

The descriptor SHALL identify all and only the event
occurrences actually generated for that underlying
network occurrence. For each member, it SHALL identify
the `event_id` and `event_type`, and SHALL indicate
completion of event-set formation through
`generation_complete: true`.

The same complete descriptor SHALL accompany each
member event transmitted to CAIC-A21 and CAIC-A10.

The descriptor is metadata associated with the generated
event occurrences. It is not a separate event, SHALL NOT
have its own `event_id`, and SHALL NOT create a separate
CAIC-A10 Audit Record. It SHALL NOT include event classes
that were eligible for generation but were not actually
generated.

Each distinct event occurrence SHALL have its own
`event_id`. Where two or more event classes are generated
for the same underlying network occurrence, each event
SHALL retain its distinct identity and SHALL preserve
sufficient correlation context to associate the related
events without merging them.

Correlation identifiers alone SHALL NOT be treated as
proof of the complete composition of the generated
event set.

Each recipient SHALL be able to determine the members
of the actually generated event set from the descriptor
accompanying each received member. A missing member
identified by the descriptor SHALL be treated as
incomplete delivery of an actually generated event
occurrence, not as evidence that the event was never
generated.

The generated-event-set descriptor SHALL be preserved
as source context associated with the corresponding
event records.

Duplicate delivery or retransmission of the same event
occurrence SHALL NOT create a separate occurrence or
duplicate Audit Record.

Transmission to CAIC-A21 and transmission to CAIC-A10
constitute independent delivery obligations. Successful
delivery or acceptance by one recipient SHALL NOT
establish or imply successful delivery or acceptance
by the other recipient.

Delivery status SHALL be assessed independently for
each required recipient in accordance with CAIC-A20
§37.1. The component responsible for transmitting the
events SHALL maintain or expose delivery status
independently attributable to each required recipient
and each affected event occurrence.

For the CAIC-A10 delivery path, transport acceptance
SHALL NOT, by itself, establish durable preservation
of the corresponding Audit Record. Audit Evidence
preservation, continuity, integrity, and recovery remain
governed by CAIC-A10 §§6.1 and 21.1–21.4.

Each A41-generated event SHALL carry an occurrence-level
severity assessment in accordance with CAIC-A21 §42.
Severity SHALL NOT be inferred solely from the event
class and SHALL remain distinct from Risk Class and
cryptographic assurance requirements.

NETWORK_ANOMALY is generated and classified within
CAIC-A21 in accordance with §36, based on observable
telemetry provided under CAIC-A41 §48. It is not an
A41-generated event and is outside the scope of the
A41-to-A21 event transmission requirement above.
Its corresponding Audit Record SHALL be created under
CAIC-A10.

## 50. Network Control Failure

Failure of a mandatory network control SHALL NOT result in unrestricted communication.

Depending on risk, the system SHALL: deny communication; restrict communication; enter degraded mode; suspend execution; isolate the workload.

Outcome classification. The outcomes below are network or runtime effects, not themselves CAIC-A3 policy decision types. Their enforcement and any applicable policy decision SHALL follow CAIC-A16 §26.1 and the canonical decision vocabulary in CAIC-A3 §22.

| Network / runtime outcome | Classification | Policy-decision relationship |
|---|---|---|
| Deny communication | Network enforcement outcome | May be enforced following DENY; the policy decision remains separately recorded |
| Restrict communication | Network enforcement outcome (RESTRICT) | Not a policy decision type; apply the applicable authorization decision under A16 §26.1 |
| Degraded mode | Runtime / resilience state | Governed by A16 §52 / A6 §10.2; not a standalone policy decision |
| Suspend execution | Runtime / execution state (SUSPEND) | Not a policy decision type and not equivalent to REQUIRE_ISOLATION |
| Isolate workload | Isolation outcome | REQUIRE_ISOLATION is the canonical policy decision where isolation is required, per A16 §26.1 |

## 51. Network and Supply Chain

Network access to external artifacts, package repositories, model repositories, update services, or deployment infrastructure SHALL remain subject to CAIC-A31.

Automatic downloads SHALL NOT be treated as trusted solely because they originate from a reachable repository.

## 52. Network and RAG

External RAG sources SHALL be governed by CAIC-A19 and CAIC-A41.

Network access SHALL NOT automatically make an external source trustworthy.

Retrieved content SHALL remain subject to provenance, authorization, classification, and validation.

## 53. Network and MCP

MCP network communication SHALL remain subject to: CAIC-A17 MCP/tool security; CAIC-A16 runtime enforcement; CAIC-A23 execution binding; CAIC-A41 network authorization.

An MCP server SHALL NOT bypass network restrictions through its own connectivity.

See §7.1 for the explicit ordering of A17 ↔ A41 authorization stages.

## 54. Network and Isolation

CAIC-A40 defines execution isolation.

CAIC-A41 defines network communication boundaries.

Network access SHALL NOT be used to escape an execution isolation boundary.

Isolation SHALL NOT be considered complete if uncontrolled network communication permits equivalent boundary bypass.

## 55. Network and Incident Response

Where incident containment requires network controls, CAIC-A41 SHALL support the applicable network restrictions coordinated under CAIC-A35.

Network containment SHALL support: destination blocking; workload isolation; egress shutdown; credential restriction; quarantine; forensic preservation.

## 56. Network and Recovery

CAIC-A22 recovery SHALL restore network connectivity only after applicable validation.

CAIC-A36 continuity mechanisms SHALL use only authorized network paths.

Recovered workloads SHALL NOT automatically inherit previous network permissions if their security state has changed.

The canonical recovery workflow is CAIC-A22 §12.1 (entry point) / §§22–53 (operational).

## 57. Core Invariants

| # | Invariant |
| --- | --- |
| 1 | Network reachability SHALL NOT constitute authorization. |
| 2 | Uncontrolled egress SHALL be prohibited for controlled AI workloads. |
| 3 | External destinations SHALL be explicitly authorized where required. |
| 4 | AI-generated destinations SHALL be treated as untrusted input. |
| 5 | Redirects SHALL NOT bypass destination restrictions. |
| 6 | DNS SHALL NOT bypass network policy. |
| 7 | Network credentials SHALL NOT independently establish authorization. |
| 8 | Agents SHALL NOT obtain unrestricted network authority through autonomy. |
| 9 | Delegation SHALL NOT amplify network authority. |
| 10 | Cross-tenant network communication SHALL be explicitly controlled. |
| 11 | Sensitive data egress SHALL remain subject to data and privacy controls. |
| 12 | Sovereignty boundaries SHALL remain effective across routing and failover (per CAIC-A33 §34.1). |
| 13 | Network-control failure SHALL NOT result in unrestricted communication. |
| 14 | Emergency network isolation SHALL remain enforceable independently of AI cooperation. |
| 15 | Recovery SHALL NOT automatically restore unrestricted connectivity. |
| 16 | External providers SHALL remain governed dependencies. |
| 17 | MCP and tools SHALL NOT bypass network boundaries. |
| 18 | Network communication SHALL remain attributable where security-relevant. |
| 19 | Security-relevant network behavior SHALL be observable where required. |
| 20 | No AI-generated action SHALL create an external network effect unless the applicable CAIC authorization, execution, isolation, data, and network boundaries are satisfied. |
| 21 | Network security events SHALL use named event classes per §49; generic signals are insufficient. |
| 22 | MCP-mediated calls SHALL follow A17 → A41 authorization ordering (§7.1). |
| 23 | SSRF protection SHALL apply uniformly across URL sources including RAG-retrieved URLs (§28.1, A19 §§29–30 (Context Assembly / Context Integrity)). |
| 24 | Network Quarantine SHALL follow A40 §47 isolation state semantics (§45). |

## 58. Prohibited Network Anti-Patterns

| Anti-Pattern | Status |
| --- | --- |
| Unrestricted Internet access for controlled autonomous workloads without explicit authorization | PROHIBITED |
| Treating DNS resolution as authorization | PROHIBITED |
| Treating an API key as sufficient authorization | PROHIBITED |
| Allowing AI-generated URLs to bypass destination policy | PROHIBITED |
| Allowing redirects to bypass network restrictions | PROHIBITED |
| Allowing proxy bypass around security controls | PROHIBITED |
| Allowing unrestricted internal lateral movement | PROHIBITED |
| Allowing agents to expand network privileges dynamically without authorization | PROHIBITED |
| Allowing child agents to inherit unrestricted network authority | PROHIBITED |
| Ignoring SSRF protections | PROHIBITED |
| Disabling certificate validation without controlled exception | PROHIBITED |
| Allowing fallback providers that are not independently authorized | PROHIBITED |
| Allowing network-control failure to fail open | PROHIBITED |
| Allowing telemetry to bypass data or sovereignty controls | PROHIBITED |
| Allowing network access to override tenant isolation | PROHIBITED |
| Treating air-gapping as proof of security | PROHIBITED |
| Allowing recovery to restore unrestricted connectivity automatically | PROHIBITED |
| Allowing MCP or tools to bypass network controls | PROHIBITED |
| Allowing supply-chain downloads without applicable verification | PROHIBITED |
| Treating network reachability as authorization | PROHIBITED |
| Restating Sovereignty Domains instead of referencing CAIC-A33 §34.1 | PROHIBITED |
| Generic network events instead of §49 named event classes | PROHIBITED |
| Reversing A17 → A41 authorization order | PROHIBITED |

## 59. Validation Requirements

CAIC-A41 SHALL be validated through CAIC-A4.

Testing SHOULD include:
- unauthorized egress
- unauthorized ingress
- destination bypass
- DNS bypass
- alternate resolver
- unauthorized port
- unauthorized protocol
- SSRF
- redirect bypass
- private-address access
- metadata-service access
- certificate validation bypass
- proxy bypass
- API credential misuse
- unauthorized provider fallback
- cross-tenant communication
- unauthorized lateral movement
- data exfiltration
- encoded exfiltration
- unbounded network consumption
- network-policy modification
- runtime privilege expansion
- sovereignty boundary violation (per CAIC-A33 §34.1)
- unauthorized geographic failover
- telemetry egress bypass
- MCP network bypass
- compromised-workload quarantine (§45, A40 §47)
- air-gap escape
- recovery connectivity validation (per CAIC-A22 §§45–45.1)
- network-control failure
- A17 → A41 authorization ordering (§7.1)
- SSRF via RAG-retrieved URL (§28.1, A19 §§29–30 (Context Assembly / Context Integrity))
- named network event classes (§49)
- network quarantine state via A40 §47 (§45).

Validation of named network event classes SHALL verify
their semantic classification and required attributes
where an event is generated. Validation SHALL NOT require
generation of an event class solely because it is included
in this testing scope; generation modality remains governed
by §49.

Critical network-control failures SHALL be handled according to applicable CAIC-A6, CAIC-A16, CAIC-A21, and CAIC-A35 requirements.

## 60. Minimum Conformance

A CAIC implementation conforming to CAIC-A41 SHALL provide, as applicable: defined network boundaries; controlled egress; controlled ingress; destination authorization; protocol and port controls; DNS controls; secure transport; service identity; proxy/gateway controls; API protection; provider controls; agent network restrictions; tenant network isolation; SSRF protection (per §28.1); redirect validation; data-egress controls; sovereignty-aware networking (per CAIC-A33 §34.1); network monitoring; named network event generation (§49); emergency network isolation; quarantine capability (§45, A40 §47); network-control failure handling; recovery validation (per CAIC-A22 §§45–45.1); supply-chain network controls; MCP integration with A17 → A41 ordering (§7.1); RAG integration (per §28.1, A19 §§29–30 (Context Assembly / Context Integrity)); isolation integration; adversarial validation.

The implementation SHALL demonstrate that AI-generated instructions, prompts, agent decisions, tools, MCP components, or external services cannot independently bypass mandatory network controls.

## 61. Relationship to Other CAIC Protocols

| Protocol | Relationship |
| --- | --- |
| CAIC-A1 | Core architecture |
| CAIC-A2 | Autonomy |
| CAIC-A3 | Policy; §22 decision types (§23, §50) |
| CAIC-A4 | Validation |
| CAIC-A5 | Compliance and assurance |
| CAIC-A6 | Emergency / Kill Switch; §7 Emergency Override; §10 Safe State |
| CAIC-A7 | Risk |
| CAIC-A8 | AI-BOM |
| CAIC-A9 | Security posture |
| CAIC-A10 | Audit |
| CAIC-A11 | AISO |
| CAIC-A12 | Approval |
| CAIC-A13 | Lifecycle |
| CAIC-A14 | Shadow AI (event naming pattern) |
| CAIC-A15 | Compliance Statement; §32 signature escalation (§13) |
| CAIC-A16 | Runtime enforcement; §10 PESB prerequisite (scope note §9); §26.1 Outcome Mapping (§23, §50) |
| CAIC-A17 | MCP / tool security; §27.1 authorization ordering (§7.1) |
| CAIC-A18 | Agent execution; §25–§27 Resource Budget (§39) |
| CAIC-A19 | RAG security; §29-30 URL/Redirect control (§28.1) |
| CAIC-A20 | Observability; §37 Observability Health State (§36) |
| CAIC-A21 | Monitoring; §41 Security Events (§49) |
| CAIC-A22 | Recovery; §12.1 workflow (§56) |
| CAIC-A23 | Execution binding |
| CAIC-A24 | Workload identity |
| CAIC-A25 | Evidence integrity; §13.1 signature escalation (§13) |
| CAIC-A26 | Resilience; §22 infrastructure limits (§39) |
| CAIC-A27 | Agent identity |
| CAIC-A28 | Policy-as-code |
| CAIC-A29 | Multi-tenant |
| CAIC-A30 | Secrets |
| CAIC-A31 | Supply chain; §48 PESB (§9 scope note) |
| CAIC-A32 | Model registry |
| CAIC-A33 | Data security; §16 Data Minimization |
| CAIC-A34 | Human oversight |
| CAIC-A35 | Incident response |
| CAIC-A36 | Continuity |
| CAIC-A37 | Regulatory mapping |
| CAIC-A38 | Governance documentation |
| CAIC-A39 | Certification |
| CAIC-A40 | Isolation; §47 Compromised Environment (§45) |

