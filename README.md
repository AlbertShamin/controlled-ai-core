# Controlled AI Core™ (CAIC Standard™)

**A normative architecture for the governance, control, audit, and security of AI systems, autonomous systems, and AI agents!**

## 1. Purpose

Controlled AI Core™ (CAIC Standard™) is a comprehensive architecture for governing, controlling, securing, and auditing AI systems, autonomous systems, and AI agents throughout their lifecycle. CAIC establishes principles, architectural approaches, and normative requirements defining how governance, authority boundaries, execution control, security, and verification of compliance with established requirements are to be organized.

CAIC materials address authority boundaries, autonomy governance, authorization and action control, data and infrastructure protection, human oversight, risk management, monitoring, audit, and incident response. They also establish requirements for generating verifiable evidence that prescribed controls have been implemented.

## 2. What Is CAIC Standard™

- A normative system of requirements, not a software solution.
- Vendor-neutral and not tied to particular AI models, providers, or technology platforms.
- Applicable to AI systems, autonomous systems, and AI agents of different scales and purposes.
- Designed to provide human accountability and oversight.

## 3. Goals and Objectives

CAIC Standard™ is intended to provide an integrated approach to governing and controlling AI systems, in which safety, accountability, and controllability are built into system architecture and maintained during operation.

This system of requirements is intended to address the gap between what an AI system is technically capable of doing, what it is authorized to do, and what it actually executes. It provides a common architectural and normative basis for autonomy governance, action control, and verification of compliance with established requirements, regardless of the models, providers, platforms, or infrastructure used.

**Key objectives:**

- define and separate the authority of AI systems and agents;
- establish permitted autonomy levels and action constraints;
- verify permissions before operations are executed;
- control the use of tools, data, and external resources;
- preserve human oversight and accountability;
- provide observability, auditability, and verifiability of actions;
- provide incident response and recovery mechanisms;
- verify that established requirements are fulfilled.

## 4. Architecture Overview

The architecture brings together four interrelated domains:

- **Governance** — governance, authority, accountability, and risk.
- **Runtime** — the operating environment of AI systems and interaction among their components.
- **Enforcement** — implementation of established constraints and permissions.
- **Audit** — monitoring, audit, and verifiable evidence.

**Capability ≠ Authority ≠ Execution** — the technical ability to perform an action does not imply authority to perform it or permission to execute it.

## 5. Standard Structure & Versions

**[CAIC-A — Architectural and Governance Protocols](../CAIC-A)**

The architectural and governance protocol series of CAIC. It contains 41 normative protocols (A01–A41).

Version: **3.0**

**[CAIC-AG — Agent Governance](../CAIC-AG)**

A standalone protocol series for the governance, control, and security of AI agents and multi-agent systems. It contains 12 normative protocols (AG0–AG11).

Version: **1.0**

CAIC-A and CAIC-AG have their own scopes and are versioned independently. They may be used together or separately. Use of CAIC-AG does not require implementation of CAIC-A.

## 6. Licensing & Trademark

Official normative documents are available for review and study. The requirements, principles, and methods described in CAIC materials may be used freely, including in commercial products and independent implementations.

Public posting or distribution of the full text of a protocol or its normative section, as well as translations, revised, adapted, or otherwise modified editions of such texts, requires the prior written permission of the rights holder.

Controlled AI Core™ and CAIC Standard™ are the full and short names of the same normative system. Use of the official names is governed separately and does not by itself imply official endorsement.

See: [License](LICENSE.md) · [Trademark](TRADEMARK.md) · [Publication Policy](CAIC-PUBLICATION-POLICY.md).

## 7. Author

**Albert Shamin**  [LinkedIn](https://www.linkedin.com/in/albertshamin/)

Author and independent maintainer of Controlled AI Core™.

## 8. Disclaimer

CAIC documents establish normative and architectural requirements but do not guarantee the absence of vulnerabilities, errors, misuse, or incidents.

The results of applying CAIC requirements depend on the quality of their implementation, technical mechanisms, governance processes, and operating conditions.

Applying these requirements does not by itself constitute automatic compliance with legislation or approval by government authorities or regulators.

Organizations and individuals remain responsible for the implementation and operation of their AI systems.

---

**Official source:**  
https://github.com/AlbertShamin/controlled-ai-core

© 2026 Albert Shamin. Controlled AI Core™ (CAIC Standard™).
