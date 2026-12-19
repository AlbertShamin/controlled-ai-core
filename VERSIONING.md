# Versioning Policy

## Versioning of Controlled AI Core™

## 1. Purpose

This document defines the rules for identifying, versioning, and preserving official editions of Controlled AI Core™ (CAIC Standard™), its protocol families, and individual protocols.

Versioning makes it possible to identify a normative unit, its edition, official status, and change history unambiguously.

## 2. Scope and Versioning Principles

The aggregate CAIC publication, individual protocol families, and the protocols within them are versioned independently. The version of one normative unit does not automatically determine the version of another.

A version identifier may apply to:

- the aggregate CAIC publication;
- an individual protocol family;
- an individual normative protocol.

A family version does not replace the versions of its constituent protocols where separate identifiers have been established. A change to one family or protocol does not, by itself, require changes to the versions of the others.

The aggregate CAIC version uses a three-component model:

- **MAJOR** — changes to normative content or the behavior of requirements that affect compatibility;
- **MINOR** — addition of protocols or requirements without breaking existing compatibility;
- **PATCH** — editorial or technical corrections that do not change the normative meaning of requirements.

This model does not mandate universal application of Semantic Versioning (SemVer) to protocol families or individual protocols.

For families and protocols, the identifier format and rules for changing its components are defined when the relevant official publication is prepared. The mere use of three numeric components does not mean that SemVer rules automatically apply.

When using, implementing, or assessing CAIC, the specific normative units and their versions should be identified where such versions are defined.

## 3. Official Versions and Git Tags

Each official publication is fixed by a separate Git tag that points to a specific state of the published materials.

The following tag formats are used for new publications:

- `caic-vX.Y.Z` — aggregate CAIC publication;
- `caic-a-vX.Y.Z` — CAIC-A family publication;
- `caic-ag-vX.Y.Z` — CAIC-AG family publication.

Where necessary, an individual protocol may have its own identifying tag that specifies the relevant family and protocol.

Published Git tags are not modified or moved to other commits.

Previously published tags are preserved without renaming or moving:

| Git tag | Normative unit |
|---|---|
| `v1.2.0` | CAIC Standard™ 1.2.0 |
| `v2.2.0` | CAIC Standard™ 2.2.0 |
| `v2.5.0` | CAIC Standard™ 2.5.0 |

These tags identify historical publications and do not create new versions or tags.

GitHub Releases and Release notes may accompany publications but do not replace the normative materials or Git tags.

## 4. Corrections and Changes to Normative Content

A correction to a published version is issued as a new official publication with a new version identifier.

For the aggregate CAIC version, editorial and technical corrections that do not change the normative meaning of requirements are reflected in the PATCH component.

Changes to normative content or the behavior of requirements are issued as a new version. The choice of MAJOR or MINOR depends on the nature of the changes and their impact on existing requirements and compatibility.

For families and individual protocols, the rules for determining a new identifier are established when the relevant publication is prepared.

The content of previously published versions is not changed retroactively.

## 5. Compatibility

Compatibility between versions of CAIC, its families, and individual protocols is not assumed automatically based on similarity or sequential version numbers.

CAIC-A version 3.0 and CAIC-AG version 1.0 may be used together or independently. This does not imply automatic compatibility between any other combinations of versions.

If other families or protocols are intended to be used together, compatibility between the relevant versions must be explicitly defined and justified.

Joint use does not mean that one family is necessarily dependent on the other: each family may be used independently within its own scope.

If a normative unit on which previously established compatibility depends is changed, that compatibility must be re-evaluated. The change does not, by itself, mean that compatibility has been lost.

Compatibility statements must identify the specific normative units and versions.

## 6. Version and Publication History

The history of official publications is preserved in Git. Information about released versions and their principal changes may also be recorded in `CHANGELOG.md`.

CHANGELOG is informational and does not replace normative documents or official versions fixed by Git tags.

The official publication process is defined in `CAIC-PUBLICATION-POLICY.md`.
