# CHANGELOG

## Official Publication History of Controlled AI Core™ (CAIC Standard™)

This file records official public releases of Controlled AI Core™ (CAIC Standard™) and briefly describes the material changes included in each published version.

CHANGELOG is informational and does not replace normative documents, official protocol versions, or the publication policy.

Version identification is defined in [VERSIONING.md](VERSIONING.md). The official publication process is governed by [CAIC-PUBLICATION-POLICY.md](CAIC-PUBLICATION-POLICY.md).

## CAIC Standard™ 2.5.0

**Release type:** Public Summary Release  
**Publication date:** 2026-09-09  
**Git tag:** [v2.5.0](https://github.com/AlbertShamin/controlled-ai-core/releases/tag/v2.5.0)

**Key changes:**

- The number of normative protocols increased from 22 to 26; A23–A26 were added.
- Requirements for identity and access management, secrets and cryptographic keys, API security, resilience, and continuity were expanded.
- Governance of autonomy, testing, audit, human oversight, and execution control were strengthened.
- Mechanisms for detecting behavioral deviations, verifying supply-chain integrity, and threat coverage were expanded.

## CAIC Standard™ 2.2.0

**Release type:** Public Summary Release  
**Publication date:** 2026-07-10  
**Git tag:** [v2.2.0](https://github.com/AlbertShamin/controlled-ai-core/releases/tag/v2.2.0)

**Key changes:**

- The number of normative protocols increased from 9 to 22; they were structured into three architectural layers.
- Runtime security, MCP Gateway, agent execution control, RAG security, observability, and supply-chain security mechanisms were developed.
- Mechanisms were introduced for detecting autonomy drift and silent capability changes, governing multi-agent systems, and responding to incidents.
- Requirements for immutable audit and Kill Switch architecture were strengthened.

In version 2.2.0, the architecture was described using three architectural layers. That description applies to the architecture of that version. The current architectural description uses four domains: Governance, Runtime, Enforcement, and Audit.

## CAIC Standard™ 1.2.0

**Release type:** Initial Public Standard Release  
**Publication date:** 2026-02-08  
**Git tag:** [v1.2.0](https://github.com/AlbertShamin/controlled-ai-core/releases/tag/v1.2.0)

**Key changes:**

- First public publication of CAIC.
- Established the normative foundation for governing autonomous and semi-autonomous AI systems.
- Defined the foundations for autonomy-level governance, policy enforcement, accountability through the AISO model, and lifecycle governance.
- Included provisions for auditability and test scenarios.

## Changelog Maintenance Rules

CHANGELOG records only officially published versions and material changes included in the corresponding official release.

Each publication entry identifies:

- the version identifier;
- the release type, where relevant to understanding its scope;
- the official publication date in `YYYY-MM-DD` format;
- a link to the corresponding Git tag or GitHub Release;
- a brief description of the principal changes.

The official publication history does not include:

- changes that have not gone through an official release;
- unconfirmed proposals;
- draft documents;
- internal working changes;
- independent implementations;
- third-party translations and adaptations.

Corrections and updates are recorded after a new version has been officially published.

This file does not change the content of previously published versions or create additional normative requirements.
