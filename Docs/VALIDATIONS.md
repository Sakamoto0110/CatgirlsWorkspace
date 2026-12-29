# Workspace validation runs

**Document ID:** CGW-DOCS-VALIDATIONS
**Lifecycle:** current
**Authority role:** evidence
**Indexing:** include

Each attempt names its [original requirement](VALIDATION_REQUIREMENTS.md), the exact inputs, the observed result and any gap. Separate document checks from compiled product behavior.

<!-- vaw-tracking:1 -->

<!-- vaw:block id="CGW-DOCS-RUN-001" -->
## Workspace documentation check

**Record ID:** CGW-DOCS-RUN-001

**Scope:** catgirls-workspace

**Date:** 29/12/2026 00:48 -03:00

**Requirement:** [Trace a scene report](VALIDATION_REQUIREMENTS.md#trace-a-scene-report)

**Environment:** Windows, PowerShell 7, four local checkouts and a preview of the proposed workspace files.

**Revision:** 3e83a46 with the four proposed documentation revisions in the [composition](../composition.json).

**Tree state:** dirty

**Seed:** none

**Replay:** Follow the three links in each row of the [member table](CHANGELOG.md#choose-the-record-owner). Compare each checkout with its source revision. Verify the scene manifest digest and compare the Studio inputs, scene definition and graph with the digests in that manifest. Run the tracking check and preview the workspace documentation pack with history.

**Expected:** Each route resolves to the intended member. Every selected input and the graph match the dataset recorded in the composition.

**Actual:** Each link opened the intended guide or record. The selected commits, manifest, input files and graph matched.

**Evidence:** All twelve member links resolved. Four input hashes and the graph digest matched. The checker accepted eight registers and the second preview preserved all nine documents.

**Result:** passed

**Gaps:** none

<!-- vaw:end -->
