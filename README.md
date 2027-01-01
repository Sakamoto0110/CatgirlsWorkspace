# Catgirls Workspace

[Maintainer guide (PDF, 6 pages)](https://github.com/Sakamoto0110/CatgirlsWorkspace/blob/docs-pdf/Catgirls-Maintainer-Guide.pdf) · [How Violeta reached Lumen](#how-violeta-reached-lumen)

Catgirls helps illustrators and game developers design an original adult
human or feline character and reuse that design across portraits, wallpapers,
mascots and game art. A creator can keep a face, body and outfit, try a new
pose or expression, and inspect the exact English prompt before copying it or
requesting an image. The Windows editor uses Brazilian Portuguese.

The long-term goal is a recognizable character across a set of images.
Today, Studio can restore a saved setup. Recognizing the same person in
different generated images still requires visual review. See the
[product brief](https://github.com/Sakamoto0110/CatgirlsStudio/blob/main/PRODUCT.md) and the
[current priorities and open decisions](Docs/ROADMAP.md#product-direction).

**Taking over maintenance?** Start with the [repository map](#repository-map).
On a new machine, [prepare the workspace](#prepare-a-fresh-clone). Then
[try a character edit](#try-a-character-edit) and
[replay a scene decision](#replay-a-scene-decision) offline. Read
[what to preserve](#what-to-preserve) before replacing an installation.

## Repository map

The root repository selects four independent Git repositories. It contains
the integration recipe and shared records. [workplace.json](workplace.json)
declares membership. [composition.json](composition.json) pins commits and
package digests. [The solution recipe](recipes/solution.json) sets the native
targets, managed solution and dependencies. The project names below open
their GitHub repositories. The guide links open the selected revisions.
For offline use, the [local index](Docs/CHANGELOG.md#choose-the-record-owner)
points to the same guides in the four checkouts.

| Project on GitHub | What it owns | Guide at the selected revision |
| --- | --- | --- |
| [CatgirlsStudio](https://github.com/Sakamoto0110/CatgirlsStudio) · C# / .NET 10 / WPF | Character sheet, outfit composition, editable prompts, batches and local gallery | [Why did a favorite restore a different outfit?](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/README.md) |
| [CatgirlsEngine](https://github.com/Sakamoto0110/CatgirlsEngine) · C++ | Native CatgirlEngine library, catalog rules, scene validation, search and scoring through the [public C API](https://github.com/Sakamoto0110/CatgirlsEngine/blob/c324b751668e90b34140a6034d53beaa5c0076eb/include/CatgirlEngine/CatgirlEngine.h) | [Is a choice impossible, or just less likely?](https://github.com/Sakamoto0110/CatgirlsEngine/blob/c324b751668e90b34140a6034d53beaa5c0076eb/README.md) |
| [CatgirlsCLI](https://github.com/Sakamoto0110/CatgirlsCLI) · C++ | The `catgirl-scene25` executable translates files and commands into calls to that library and returns JSON | [Can I reproduce a decision without the desktop?](https://github.com/Sakamoto0110/CatgirlsCLI/blob/83169713f14c5f037044d60e5735c6551107c4aa/README.md) |
| [CatgirlsCalibrator](https://github.com/Sakamoto0110/CatgirlsCalibrator) · C++ / PixieEngine | 3D inspection of the catalog graph, source tracing, configuration counts and preference review | [Which rule or connection explains the result?](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/README.md) |

Studio and the two diagnostic tools use the Engine SDK. An ordinary Studio
session runs without the CLI or Calibrator. PixieEngine draws Calibrator's
3D view. Only Studio talks to the image provider. Older records call
Calibrator "Explorer". The SDK name **CatgirlEngine** is singular.

### How Violeta reached Lumen

[Lumen](https://github.com/Sakamoto0110/Lumen) is a game built with
[PixieEngine](https://github.com/Sakamoto0110/PixieEngine). Its playable
character Violeta shows how a Studio illustration can guide a 3D artist.

1. **CatgirlsStudio supplied the reference.** The artist used Studio to
   design Violeta and refine her graphite and violet uniform. The image
   established the look of the blazer, skirt and accessories.
2. **IRIS coordinated the handoff.** A separate character workshop fitted
   the clothes to the body, mapped the artwork onto the fabric and prepared
   a rig and animations. IRIS stands for Interproject Resource Integration
   & Synthesis. Iris is also the name of a character in the game.
3. **Lumen integrated the actor.** The game checks the exported model
   against [Violeta's mapping](https://github.com/Sakamoto0110/Lumen/blob/main/assets/npcs/violeta-api/gameplay.json),
   assigns her role and tests movement and clothing in the game.

If the illustration has the wrong color, start with the saved Studio prompt
and selection. If the sleeve clips through an arm, inspect the workshop rig.
If the game loads the wrong outfit, follow
[Lumen's actor delivery checks](https://github.com/Sakamoto0110/Lumen/blob/main/docs/PROJECTS.md#actor-delivery).
Editing the illustration leaves the installed model unchanged. Lumen can run
with the prepared assets while all Catgirls tools are closed.

### How a choice reaches an image

1. **Select.** Studio opens Iris in v2.75. Presentation, species and the
   wardrobe pool answer different questions. For instance, choosing **All**
   under **Roupa** expands the available garments while keeping Iris's face
   and body. [CatalogExpansion](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/src/CatgirlsStudio.Core/CatalogExpansion.cs)
   assembles the profile. [Workbench](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/src/CatgirlsStudio.App/Workbench.cs)
   keeps the selected IDs, locks and manual text.
2. **Compose.** [OutfitEngine](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/src/CatgirlsStudio.Core/OutfitEngine.cs)
   resolves layers and applicable garment properties.
   [PromptEngine](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/src/CatgirlsStudio.Core/PromptEngine.cs)
   combines them with the character, pose, setting and framing. A hidden
   garment property can remain saved without appearing in the prompt.
3. **Review.** Copying the prompt works locally. Field edits preserve a
   hand-edited prompt and display a warning. **Voltar ao gerado** rebuilds
   it. Save a favorite before switching catalogs. A successful switch keeps
   compatible IDs and locks, rebuilds the prompt and clears the manual edit.
   A failed load leaves the previous sheet usable.
4. **Generate and revisit.** An explicit live request sends the prompt and
   any selected source image to OpenAI and can incur a charge.
   [Generation](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/src/CatgirlsStudio.App/Studio/Generation.cs)
   runs the job. [ImageStore](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/src/CatgirlsStudio.App/Studio/ImageStore.cs)
   saves a PNG with JSON metadata so the user can reopen the selection,
   inspect the submitted text and trace edits to their source.
   Real-ESRGAN can upscale a copy locally.

### Which version controls a result?

| Layer | Selected baseline | Consequence for maintenance |
| --- | --- | --- |
| [Studio workbench](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/docs/catalog.md#runtime-catalog-selection) | v1, v2, v2.5 and v2.75 under `data/catalogs` | Restore the profile before resolving option IDs. The v2.75 choices extend the v2.5 base. |
| [Scene dataset](https://github.com/Sakamoto0110/CatgirlsEngine/blob/c324b751668e90b34140a6034d53beaa5c0076eb/packaging/README.md#catalog-252) | Catalog 2.5.2, built from frozen scene inputs including Studio's `data/scenes/2.5` | Compare `catalogRef`, source digests and the graph digest. Adding a workbench option gives it no new graph edges. |
| [Scoring](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/docs/weighted-scenes.md#workbench-checkpoint) | Optional v4 table of 2,394 general ratings for v2.5 and v2.75 | The workbench rolls sequentially. A seeded scene request ranks explicit alternatives. The two procedures can yield different results. |
| [Native packages](composition.json) | CatgirlEngine 0.2.0.0, ABI 1. Calibrator also uses PixieEngine 0.6.0.0 | Check the loaded DLL and SDK identity. Two builds can carry the same version string. |

## Check an existing workspace

From the root, inspect the selected commits and local work before changing
branches. Run `git worktree list` in the repository you intend to edit and
use the checkout registered for that branch. A clean root can contain a
member with unfinished changes.

```powershell
$plan = Get-Content -Raw ./composition.json | ConvertFrom-Json
git status --short --branch
foreach ($member in $plan.sources) {
    "$($member.folder) expects $($member.commit)"
    if (Test-Path (Join-Path $member.folder '.git')) {
        git -C $member.folder rev-parse HEAD
        git -C $member.folder status --short --branch
    } else { 'Missing checkout' }
}
```

Use the selected revisions for comparisons. If another checkout has work in
progress, leave it intact and reproduce in a separate clean workspace.
The bootstrap checks the committed root files and requires clean members.

## Prepare a fresh clone

Clone this repository directly into the desired workspace directory.
Use Windows x64, PowerShell 7.5+, Git, Visual Studio 2026 with MSBuild and the
x64 C++ and CMake components, CMake 4.2+, Python 3.11+ for the replay below
and the .NET 10 SDK. Calibrator's interactive view requires OpenGL 4.5.
Review the root commit and Bootstrap.ps1 before running it. No VAW installation
is required. On an installed workspace use the VAW composition command.

1. Run `./Bootstrap.ps1` for offline inspection. Review Revision, Pins,
   Members, Missing and Packages. Set `$revision` to the approved full
   workspace commit. Check access to every required product commit.
2. To fetch missing members, assign an approved positive byte budget to
   `$budget` and run `./Bootstrap.ps1 -Action acquire -Revision $revision -SourceBytes $budget`.
   Existing checkouts must be clean and match the pins. A retry reuses
   completed members. Provision the listed SDKs separately.
3. Run `$review = ./Bootstrap.ps1 -Action preview -Revision $revision`.
   Inspect `$review`, its tools, dependencies, output files and sizes.
4. After approval run `./Bootstrap.ps1 -Action prepare -Revision $revision -PlanId $review.PlanId`.
   Record the returned OperationId. Run `./Bootstrap.ps1 -Action verify -Revision $revision`
   and open the solution in Integration. To undo that operation, run
   `./Bootstrap.ps1 -Action restore -OperationId $operationId` with the recorded ID.

Keep the installation and all generated outputs private. Never force-add
excluded files. Preparation does not authorize builds or publication.

Build actions require separate authorization, a saved build recipe and
an absolute CompositionBuildRoot under an approved output root.

Provision the exact files listed in the composition before previewing.

- Place the Engine SDK in `SDKs/CatgirlEngine/0.2.0.0` and the dataset
  in `SDKs/CatgirlEngine/catalogs/2.5.2`.
- [Calibrator's baseline](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/config/baseline.json) selects
  `SDKs/PixieEngine/0.6.0.0/4b08aa27-8388b311`. The folder suffix uses the
  first eight characters of the SDK ID and the catalog SHA-256.
- Build the CLI target before Calibrator. Open `CatgirlsWorkspace.slnx`
  or its `.slnf` beside the generated native projects. Historical evidence
  folders are unnecessary for this integration.

**If catalog packaging cannot find a file**, check the source layout first.
The selected [packager](https://github.com/Sakamoto0110/CatgirlsEngine/blob/c324b751668e90b34140a6034d53beaa5c0076eb/packaging/package_catalog.py) looks
for all four Studio files directly under `data`. Studio keeps `scene25.json`
there and the other three in `data/scenes/2.5`. Use the provisioned package
for onboarding. Before regenerating it, reconcile those paths with
`consumerInputs` in the composition and check all four hashes against the
scene manifest. Keep the editable workbench catalogs separate.

## Try a character edit

Use a matching [published Studio executable](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/README.md#build-and-run).
Run this from its extracted folder. Simulation uses no provider credentials.
The fresh directories keep this exercise separate from the user's library.

```powershell
$run = Join-Path $env:TEMP ('catgirls-check-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $run | Out-Null
./CatgirlsStudio.exe --simulate --data "$run/state" --out "$run/images"
```

1. With Iris and **Fixo** selected, change the expression. Check that the
   prompt reflects it and that the outfit stays the same.
2. Add a sentence to the prompt, then change the background. Check that the
   warning appears and your sentence survives. Save a favorite.
3. Use **Gerar imagem** in simulation. Reopen the result and compare its
   prompt and selection with the JSON under the output folder. Restore
   the favorite after a reset. This checks state and text round trips.
   Visual consistency needs separate evidence.

For automated coverage, add `--catalog-report "$run/report.json"` to the
launch command in a fresh directory. Expect exit code 0 and `success: true`.
The [catalog checker](https://github.com/Sakamoto0110/CatgirlsStudio/blob/9e8c36c6eef6f156d0da2319bf3efe7afc21ec11/docs/catalog.md) covers authored data.
The **NPCs** and **Cenas 2.5** buttons are disabled at this checkpoint.

## Replay a scene decision

From the workspace root, use the [CLI local install](https://github.com/Sakamoto0110/CatgirlsCLI/blob/83169713f14c5f037044d60e5735c6551107c4aa/README.md#build-and-run)
and the [tracked mirror test](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/tests/fixtures/weighted-pilot.json).
This compares two frame formats for one draft. It requires no private gallery,
generation service or graphical session.

```powershell
$cli = './CatgirlsCLI/build/weighted/bin/catgirl-scene25.exe'
$catalog = './SDKs/CatgirlEngine/catalogs/2.5.2'
$pilot = './CatgirlsCalibrator/tests/fixtures/weighted-pilot.json'
& $cli --identity
$case = (Get-Content -Raw $pilot | ConvertFrom-Json).fixture
$check = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ('cgw-' + [guid]::NewGuid()))
$draft = Join-Path $check 'draft.json'
$request = Join-Path $check 'request.json'
$case.draft | ConvertTo-Json -Depth 32 | Set-Content $draft -Encoding utf8NoBOM
$case.request | ConvertTo-Json -Depth 32 | Set-Content $request -Encoding utf8NoBOM
& $cli $catalog weighted-rank $draft $request
```

Look for `SAT` and read `ranking`. Portrait scores +0.75 and landscape
scores −0.25. Both remain eligible. The `candidates` array lists the
explanations and can appear in a different order. With only `alternatives`
in the request, both scores are zero and landscape sorts first. A lock can
exclude a choice completely. [The contract](https://github.com/Sakamoto0110/CatgirlsEngine/blob/c324b751668e90b34140a6034d53beaa5c0076eb/docs/weighted-selection.md)
explains why even `UNSAT` and `UNKNOWN` can exit successfully.

To compare both clients, use a matching Calibrator build.
Set `$cal` to its executable if your layout differs. Compare both Pixie
IDs (`headerSdkId` and `runtime.sdkId`) with the baseline's `sdkId`.
If either differs, the replay can still diagnose scene behavior, but the
graphics build needs separate verification against the selected SDK.
The [replay test](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/tests/WeightedReplay.py) checks the
scene results, including seeded draws and rejected stale inputs.

```powershell
$cal = './CatgirlsCalibrator/build/build/explorer/CatgirlsCalibrator.exe'
& $cal --identity
python -B ./CatgirlsCalibrator/tests/WeightedReplay.py $cal $pilot $catalog `
    ./SDKs/CatgirlEngine/0.2.0.0/manifest.json --cli $cli
```

Expect `"status": "passed"`. For a surprising count, compare the
[search scope and limits](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/docs/configuration-search.md#model-and-counting-scope).
Several raw choices can produce one effective outfit. A cutoff can leave
only a lower bound. For a surprising score, use **Inspect** to trace the
source ID and [Calibrate](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/docs/connection-review.md) to
review the contributing preferences.

## What to preserve

- **Studio.** Back up `%AppData%\CatgirlStudio-2.5` and the actual image
  folders. The default is `images` under that directory. Check
  `image-output.json` for the selected and earlier locations. Keep original
  PNGs, `manifests`, `thumbs`, `upscaled` and older adjacent JSON files
  together. Test recovery on copies by opening a favorite and an edited image.
- **Calibrator.** Preserve the `runtime25` folder beside the executable,
  any [custom link file](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/d801f5e53a1611125a5f69f5eb44684cbdffd95d/docs/manual-links.md) and the
  separate preferences file used in connection review. A manual annotation
  does not automatically change a score.
- **Access.** Keep personal images, prompts, settings, credentials and private
  evidence out of Git. Live Studio generation reads `OpenAI_CatGirl_API`.
  Each maintainer configures their own access if needed. Simulation and
  prompt copying work without it.

## Investigate a difference across projects

**Document ID:** CGW-DOCS-README
**Lifecycle:** current
**Authority role:** non-normative
**Indexing:** include

Start with the [source and package selection](composition.json). Reproduce a
difference with the same graph, request and selection on both sides. If only
one program is involved, keep the report with that project. Use these
registers for a disagreement between consumers or a change to a shared contract.

| Question | Workspace records |
| --- | --- |
| What are we trying to achieve and who needs to act? | [Roadmap](Docs/ROADMAP.md) and [tasks](Docs/TODO.md) |
| What looks suspicious, and what has been confirmed? | [Findings](Docs/FINDINGS.md) and [issues](Docs/ISSUES.md) |
| What would prove it, and what did we observe? | [Acceptance criteria](Docs/VALIDATION_REQUIREMENTS.md) and [validation runs](Docs/VALIDATIONS.md) |
| What changed for consumers, and why? | [Changelog](Docs/CHANGELOG.md) and [technical history](Docs/HISTORY.md) |

The [tracking selection](Docs/tracking.json) covers the eight registers.
The [local index](Docs/CHANGELOG.md#choose-the-record-owner) connects each
symptom to its owning repository after the four checkouts are available.
