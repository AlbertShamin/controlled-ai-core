# SECURITY POLICY

## Security Vulnerability Reporting Policy

## 1. Purpose

This document defines the process for reporting potential vulnerabilities and security issues related to Controlled AI Core™ (CAIC Standard™), its protocols, and its official materials.

The purpose of this policy is to ensure responsible handling of reports, preserve the integrity of official CAIC materials, and reduce the risk of premature disclosure of information that could be used to cause harm.

## 2. Scope

Reports may concern:

- vulnerabilities and deficiencies in requirements;
- security issues in protocols and interaction mechanisms;
- ambiguities that could lead to unsafe implementations;
- errors in official examples and reference materials;
- issues in published specifications and normative documents;
- compromised integrity or authenticity of official publications;
- disclosure of secrets or sensitive information in project materials;
- other issues that could materially affect the security of systems using CAIC requirements.

This policy applies to official CAIC materials and publications. It does not mean that the author of CAIC assumes responsibility for the security of all independent implementations and third-party products.

## 3. How to Report a Vulnerability

Do not disclose details of an unfixed vulnerability in public Issues, Pull Requests, or public discussions.

To submit a report:

1. If GitHub Private Vulnerability Reporting is available in the relevant repository, use that feature.
2. If that feature is unavailable, contact the repository maintainer through GitHub and request a private channel for submitting the information.
3. Where possible, identify the affected document, section, or protocol; describe the nature of the issue and its potential impact; and provide information needed to reproduce it.

Do not include passwords, access keys, active secrets, excessive personal data, or other information that is not necessary to review the issue.

## 4. Handling Reports

Reports are reviewed in light of the nature of the issue, its potential impact, and the reliability of the information provided.

Depending on the review, the following actions may be taken:

- request additional information;
- confirm that an issue exists;
- prepare a correction or clarification;
- review the relevant requirement or protocol;
- publish a new version of a document or normative materials;
- publish a security advisory;
- make a reasoned determination that no change to the normative materials is necessary.

Receipt of a report does not, by itself, mean that a vulnerability has been confirmed or that changes to the normative materials are required.

## 5. Coordinated Disclosure

If an issue may pose a real threat to users or organizations, details should not be disclosed publicly before the relevant risks have been reviewed.

Where possible, the timing and scope of public disclosure should be coordinated with the reporter.

When publishing information, the following should be considered:

- the security of users and organizations;
- the possibility of exploiting the vulnerability;
- the availability of a fix or risk mitigation measures;
- the need to inform affected parties;
- the accuracy and reliability of the published information.

Coordinated disclosure must not be used to conceal confirmed issues or create a false impression that no risks exist.

## 6. Corrections and Publication History

If an issue requires changes to official CAIC materials, those changes are handled through the established process.

Corrections must preserve the traceability of changes and the history of official publications.

Depending on the nature of the issue, the following may be required:

- updating a normative document;
- changing a protocol;
- publishing a new version;
- publishing a security advisory;
- clarifying recommendations for applying CAIC requirements.

Corrections must not retroactively change the content of already published versions.

Rules for assigning versions and documenting changes are defined in [VERSIONING.md](VERSIONING.md).

The process for officially publishing changes and CAIC materials is defined in [CAIC-PUBLICATION-POLICY.md](CAIC-PUBLICATION-POLICY.md).

## 7. Timelines and Guarantees

At the current stage, no separate incident response team or guaranteed response times have been established.

The author reviews reports to the extent of available capacity.

Submitting a report does not guarantee confirmation of a vulnerability, publication of a fix or advisory, or a response within a specified period.

## 8. Responsibility and Policy Limitations

This policy does not guarantee the absence of vulnerabilities in CAIC normative materials or in systems that use its requirements.

Independent developers and organizations are solely responsible for the security of their own implementations, deployments, and operational processes.

The freedom to apply CAIC requirements does not relieve participants of the need to assess risks independently and ensure the security of their systems.

## 9. Core Principle

The security of CAIC normative materials must be supported by transparent review of issues, responsible disclosure, preservation of change history, and the ability to independently verify official publications.
