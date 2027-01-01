# Catgirls workspace roadmap

**Document ID:** CGW-DOCS-ROADMAP
**Lifecycle:** current
**Authority role:** non-normative
**Indexing:** include

## Product direction

The creator should be able to design a character once, reuse that identity
and vary the image deliberately. A useful test is a portrait, a new
expression and a different scene of the same game character. Can a reviewer
recognize the face and proportions in all three? Can the creator open any
one of them and recover the choices and exact prompt that produced it?

The [maintainer guide](../README.md) covers today's editing and replay paths.
The [Studio product brief](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/PRODUCT.md) describes the intended
experience. The priorities below summarize the selected member revisions.
They carry no release dates or new approvals. Each member owns its feature
plan. The [workspace task list](TODO.md) tracks work that spans projects.

### What works today

The supported editing surface is the Windows workbench. A creator can
compose a character, control which choices may vary, copy an editable prompt,
save a favorite or generate images and revisit their metadata. In a batch,
independent jobs start from each full prompt. Sequential jobs can edit the
previous image while the catalog and profile remain compatible. The browser
prototype is historical. OpenAI handles live generation on the main branch.
Local generation remains a [separate experiment](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/ROADMAP.md#provider-scope).

Studio's [planned responsibilities](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/ROADMAP.md#planned-responsibilities)
give a useful way to decide where a new feature belongs.

| Responsibility | What should stay stable | What can vary |
| --- | --- | --- |
| Character | A reusable ID, face, body, species and linked personality | A creator's deliberate revision of that identity |
| Composition | The character reference for this image | Expression, pose, outfit, framing and setting |
| Generation | The submitted prompt, input references and job settings | New image, targeted edit or batch operation |
| Assets | Links back to the character and source image | Versions, review choices and derived copies |

This is a design goal. The current code is organized around the Studio app
and core, plus the shared native Engine. Restoring saved choices proves
that the data survived. A reviewer must still judge the rendered identity.

### Work that can move forward

| Area and owner | Next decision | Evidence to collect |
| --- | --- | --- |
| [Studio releases and library](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/ROADMAP.md#release-and-library-work) | How should a packaged build demonstrate that a creator can recover work and diagnose a failed request? | Run the simulated desktop workflow on the extracted package. Check restored prompts and images, actionable errors and retained successes after a batch failure. |
| [Engine scoring](https://github.com/Sakamoto0110/CatgirlsEngine/blob/4082b5934c36126c22f2384446750b039bd86e97/TODO.md#coordinate-iterative-weight-calibration-in-chat) · CGE-TODO-005 | How should the Engine combine positive preferences when adding one lowers the average? | Replay the 48 cases where a new positive general rating lowered the score. Compare contributions and resulting prompts. Test context-specific rules separately. |
| [Calibrator review](https://github.com/Sakamoto0110/CatgirlsEngine/blob/4082b5934c36126c22f2384446750b039bd86e97/TODO.md#inspect-relations-by-direction) · CGE-TODO-002 | Can the catalog author read incoming, outgoing and undirected links on the Hallway node? | Record the author's interpretation in the inspector. Screenshots and graph counts alone cannot answer this. |
| [CLI and consumer parity](https://github.com/Sakamoto0110/CatgirlsCLI/blob/83169713f14c5f037044d60e5735c6551107c4aa/README.md#offline-parity) | Does an SDK or dataset change alter a previously valid decision? | Compare an identical draft, alternatives, preference revision, temperature and seeds. Retain diagnostics, eligibility, rankings and draws as well as process exit codes. |

The v4 workbench already uses the optional general ratings. A broader change
still needs [Engine acceptance](https://github.com/Sakamoto0110/CatgirlsEngine/blob/4082b5934c36126c22f2384446750b039bd86e97/ROADMAP.md#acceptance-before-wider-rollout).
Keep locks and hard conflicts effective, preserve unusual valid choices and
compare unweighted behavior. A new compositor or preference store also needs
an identified SDK, matching consumer checks and a way back to the previous
package. A selection seed reproduces a draw. It cannot reproduce image pixels.

### Work on hold

**NPCs** and **Cenas 2.5** remain
[frozen in Studio](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/ROADMAP.md#frozen-npcs-and-scenes).
Their code, tests and older usage instructions remain available. The toolbar
shortcuts stay disabled. If the work is reopened, keep two reviews separate.

- **Character consistency.** Compare targeted reference edits with newly
  composed scenes across several real sets. Record face, silhouette and
  proportion drift by method. Use the results to judge reference prompts
  and outline thresholds. Simulation only exercises the workflow.
- **Scene composition.** Recheck [2.5.2 examples](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/docs/scene-2.5.2.md#offline-checks-and-evidence),
  including C07, C10 and paired body variations. Compare the saved draft,
  effective choices and submitted prompt before reviewing the images.
  Live requests require provider access and incur costs.

### Longer-term options

Studio proposes [2D transformations](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/ROADMAP.md#2d-transformations)
and grouping the gallery by character and batch. A transformed copy should
retain transparency, leave the original intact and point back to its source.
Engine proposes [catalog-wide calibration](https://github.com/Sakamoto0110/CatgirlsEngine/blob/4082b5934c36126c22f2384446750b039bd86e97/docs/catalog-weight-calibration.md)
with broader wardrobe and interaction coverage. A reviewed neutral preference,
an unreviewed pair and a hard exclusion must remain distinguishable.

### Suggested first contribution

Start with a small, reversible change in one repository. For example,
add a regression case for a favorite saved under one wardrobe pool and
reopened under another. First capture the original profile, garment IDs
and manual text. Restore the favorite and compare those values, then repeat
with the older catalog format. Use [Studio's checks](https://github.com/Sakamoto0110/CatgirlsStudio/blob/c1b5c87fc0838e56957a6dee2f65dfd908a1f5f3/README.md#development)
and record the result there. Escalate to the workspace only if the same
input exposes a disagreement across consumers.

## Shared objectives

Each [task](TODO.md) names its parent. A completed documentation objective
below records what was checked at the time. Product acceptance and release
publication each need their own evidence.

<!-- vaw-tracking:1 -->

<!-- vaw:block id="CGW-DOCS-R001" -->
## Trace one result across consumers

**Work ID:** CGW-DOCS-R001

**Parent:** none

**Status:** completed

**Goal:** A reader comparing two results can locate the package, the authored inputs and each consumer's interpretation of them before reporting a defect.

**Acceptance:** All four member guides, change entries and validation records are reachable from the workspace. The selected scene files and graph agree with the reviewed dataset. A repeat preview preserves the documents.

**Child report:** CGW-DOCS-REPORT-001

**Evidence:** [Workspace documentation check](VALIDATIONS.md#workspace-documentation-check)
<!-- vaw:end -->
