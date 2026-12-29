# Workspace acceptance criteria

**Document ID:** CGW-DOCS-REQUIREMENTS
**Lifecycle:** current
**Authority role:** normative
**Indexing:** include

Record each scenario before the first attempt. Preserve the original criteria when adding a [new result](VALIDATIONS.md).

<!-- vaw-tracking:1 -->

<!-- vaw:block id="CGW-DOCS-REQ-001" -->
## Trace a scene report

**Record ID:** CGW-DOCS-REQ-001

**Scope:** catgirls-workspace

**Date:** 29/12/2026 00:41 -03:00

**Target:** Four member guides, shared tracking records and the CatgirlEngine scene dataset.

**Scenario:** Start in the workspace guide and open each member change and validation. Compare the three authored scene files and the scene definition with the package manifest. Verify the graph separately.

**Expected:** Each route resolves to the intended member. Every selected input and the graph match the dataset recorded in the composition.

**Expected failures:** A missing member record, a mismatched source revision, an unexpected tracking path or a changed scene digest invalidates the review.

**Acceptance:** All four guides, changelogs and validation entries resolve. All four scene hashes and the graph match. The checker accepts all eight registers and a second pack preview creates nothing.
<!-- vaw:end -->
