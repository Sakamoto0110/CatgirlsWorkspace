# Catgirls Workspace

[Maintainer guide (PDF, 6 pages)](https://github.com/Sakamoto0110/CatgirlsWorkspace/blob/docs-pdf/Catgirls-Maintainer-Guide.pdf) · [How Violeta reached Lumen](#how-violeta-reached-lumen)

The [MIT License](LICENSE) covers original work in the workspace and its four
member projects. Third-party libraries, models and tools keep their own terms.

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
| [CatgirlsStudio](https://github.com/Sakamoto0110/CatgirlsStudio) · C# / .NET 10 / WPF | Character sheet, outfit composition, editable prompts, batches and local gallery | [Why did a favorite restore a different outfit?](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/README.md) |
| [CatgirlsEngine](https://github.com/Sakamoto0110/CatgirlsEngine) · C++ | Native CatgirlEngine library, catalog rules, scene validation, search and scoring through the [public C API](https://github.com/Sakamoto0110/CatgirlsEngine/blob/44b925157957dd3b131b470a0862c4411f687c4e/include/CatgirlEngine/CatgirlEngine.h) | [Is a choice impossible, or just less likely?](https://github.com/Sakamoto0110/CatgirlsEngine/blob/44b925157957dd3b131b470a0862c4411f687c4e/README.md) |
| [CatgirlsCLI](https://github.com/Sakamoto0110/CatgirlsCLI) · C++ | The `catgirl-scene25` executable translates files and commands into calls to that library and returns JSON | [Can I reproduce a decision without the desktop?](https://github.com/Sakamoto0110/CatgirlsCLI/blob/83c9598a451f3571766a029075b5d9fe178370ec/README.md) |
| [CatgirlsCalibrator](https://github.com/Sakamoto0110/CatgirlsCalibrator) · C++ / PixieEngine | 3D inspection of the catalog graph, source tracing, configuration counts and preference review | [Which rule or connection explains the result?](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/README.md) |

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

Follow the [Lumen maintainer guide (PDF)](https://github.com/Sakamoto0110/Lumen/blob/main/docs/Lumen-Maintainer-Guide.pdf)
to build the [Lumen player](https://github.com/Sakamoto0110/Lumen#build-the-windows-player)
from its own checkout with Git LFS. Its public PixieEngine 0.8.0.0 package
is separate from Calibrator's 0.6.0.0. Both builds use checked-in inputs.
The private IRIS workshop is needed only for its original authoring process.
For work on the renderer and editor, see the
[Pixie workspace](https://github.com/Sakamoto0110/PixieEngineWorkspace)
and its [maintainer guide](https://github.com/Sakamoto0110/PixieEngineWorkspace/blob/docs/maintainer-handover/Pixie-Maintainer-Handover.pdf).

### How a choice reaches an image

1. **Select.** Studio opens Iris in v2.75. Presentation, species and the
   wardrobe pool answer different questions. For instance, choosing **All**
   under **Roupa** expands the available garments while keeping Iris's face
   and body. [CatalogExpansion](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/src/CatgirlsStudio.Core/CatalogExpansion.cs)
   assembles the profile. [Workbench](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/src/CatgirlsStudio.App/Workbench.cs)
   keeps the selected IDs, locks and manual text.
2. **Compose.** [OutfitEngine](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/src/CatgirlsStudio.Core/OutfitEngine.cs)
   resolves layers and applicable garment properties.
   [PromptEngine](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/src/CatgirlsStudio.Core/PromptEngine.cs)
   combines them with the character, pose, setting and framing. A hidden
   garment property can remain saved without appearing in the prompt.
3. **Review.** Copying the prompt works locally. Field edits preserve a
   hand-edited prompt and display a warning. **Voltar ao gerado** rebuilds
   it. Save a favorite before switching catalogs. A successful switch keeps
   compatible IDs and locks, rebuilds the prompt and clears the manual edit.
   A failed load leaves the previous sheet usable.
4. **Generate and revisit.** An explicit live request sends the prompt and
   any selected source image to OpenAI and can incur a charge.
   [Generation](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/src/CatgirlsStudio.App/Studio/Generation.cs)
   runs the job. [ImageStore](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/src/CatgirlsStudio.App/Studio/ImageStore.cs)
   saves a PNG with JSON metadata so the user can reopen the selection,
   inspect the submitted text and trace edits to their source.
   Real-ESRGAN can upscale a copy locally.

### Which version controls a result?

| Layer | Selected baseline | Consequence for maintenance |
| --- | --- | --- |
| [Studio workbench](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/docs/catalog.md#runtime-catalog-selection) | v1, v2, v2.5, v2.75, v2.9 and v3.0 under `data/catalogs` | Restore the profile before resolving option IDs. Iris starts in v2.75. The later profiles add adult illustration options. |
| [Scene dataset](https://github.com/Sakamoto0110/CatgirlsEngine/blob/44b925157957dd3b131b470a0862c4411f687c4e/packaging/README.md#catalog-252) | Catalog 2.5.2, built from frozen scene inputs including Studio's `data/scenes/2.5` | Compare `catalogRef`, source digests and the graph digest. Adding a workbench option gives it no new graph edges. |
| [Scoring](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/docs/weighted-scenes.md#workbench-checkpoint) | Optional v4 table of 2,394 general ratings for v2.5 and v2.75 | The workbench rolls sequentially. A seeded scene request ranks explicit alternatives. The two procedures can yield different results. |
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

Use a short new path on Windows x64. Start in PowerShell 7.5 or later.
Install Git, Python 3.11+ (`python.exe`), a stable .NET 10 SDK and Visual
Studio 2026 with Desktop development with C++, CMake 4.2+, Ninja and
Windows SDK **10.0.26100.0**. Pixie requires AVX2, FMA and F16C.
The interactive Calibrator also needs an OpenGL 4.5 driver.

The first build uses GitHub, Microsoft's Visual Studio download service
and NuGet. It needs no GitHub login, VAW installation, image account,
private workshop, previous release folder or personal files. For just
the desktop app, use the shorter
[Studio-only build](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/README.md#build-studio-from-a-fresh-clone).

```powershell
git clone https://github.com/Sakamoto0110/CatgirlsWorkspace.git
Set-Location CatgirlsWorkspace
./Bootstrap.ps1 -Action inspect
```

Review the revision, pins and bootstrap script. `missing_sources` is expected
here. Acquire the four commits with a 512 MiB source budget. Review the
[build script](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/tools/Build-Workspace.ps1)
before running it in a separate PowerShell process.

```powershell
$revision = git rev-parse HEAD
./Bootstrap.ps1 -Action acquire -Revision $revision -SourceBytes 512MB
pwsh -NoProfile -File ./CatgirlsCalibrator/tools/Build-Workspace.ps1 -Test
```

The command compiles all four projects. Omit `-Test` for a shorter build.
With tests enabled, expect the native suites to pass, the CLI and Calibrator
to agree on the weighted pilot and the Studio catalog checker to finish
without problems. The script checks the loaded Pixie and CatgirlEngine
identities before publishing Studio locally.

| Product | Release output relative to this workspace |
| --- | --- |
| Studio | `CatgirlsStudio/publish/CatgirlsStudio.exe` |
| Engine | `CatgirlsEngine/build/github/Release/CatgirlEngine.dll` |
| CLI | `CatgirlsCLI/build/github/bin/Release/catgirl-scene25.exe` |
| Calibrator | `CatgirlsCalibrator/build/github/explorer/CatgirlsCalibrator.exe` |

### Where the build inputs come from

- The [public CI archive](https://github.com/Sakamoto0110/CatgirlsCalibrator/releases/tag/catgirls-ci-inputs-20261219-210c245ff4ca)
  supplies CatgirlEngine 0.2.0.0 and PixieEngine 0.6.0.0. The script verifies
  its SHA-256 and installs only the two SDKs. The workspace checks their
  contents against [composition.json](composition.json) and the
  [Calibrator baseline](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/config/baseline.json).
  Consumers use the pinned Engine DLL. The Engine source build has its
  own regression suite. A new DLL needs its own qualified SDK before adoption.
- The [catalog generator](https://github.com/Sakamoto0110/CatgirlsEngine/blob/44b925157957dd3b131b470a0862c4411f687c4e/packaging/package_catalog.py)
  compares the frozen Studio data in `data/scenes/2.5` and `data/scene25.json`
  with Calibrator's source copies. It rebuilds 2.5.2 and checks the graph
  digest before installing it beside the Engine SDK.
- Pixie needs MSVC **19.51.36260.0**. The script retrieves Microsoft's
  [pinned compiler packages](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/tools/msvc-14.51.json)
  into `.local/github-build`. Ninja uses that compiler in this process.
  Visual Studio keeps its installed toolset.

**If a check fails**, read the first failing path. A previous SDK with the
same version may have different bytes. Keep existing work intact and try
a new clone. For a missing Windows SDK, install the exact component above
in Visual Studio Installer. A retry reuses verified downloads. Run the
bootstrap and initial build on clean, pinned checkouts. Once you start
editing a member, rebuild it directly with `cmake --build <member>/build/github
--config Release` in the matching toolchain or `dotnet build -c Release`
from Studio. Keep the member histories separate.

### Optional Visual Studio solution

For a standalone clone, use `-InputsOnly` instead of `-Test` to stop after
provisioning and verification. After either route, use the original
bootstrap to inspect the generated solution plan. Keep the same
`$revision` as above.

```powershell
$review = ./Bootstrap.ps1 -Action preview -Revision $revision
$review
```

After reviewing the plan, run the following commands. Keep the returned
operation ID if you want to restore the previous solution.

```powershell
$prepared = ./Bootstrap.ps1 -Action prepare -Revision $revision -PlanId $review.PlanId
$prepared.OperationId
./Bootstrap.ps1 -Action verify -Revision $revision
```

Use the solution for navigation. Its native projects select Visual Studio's
default compiler. Use the standalone script above to build against the
exact Pixie toolchain. To undo solution preparation, run
`./Bootstrap.ps1 -Action restore -OperationId $prepared.OperationId`.
For an existing VAW installation, use its composition command and approved
build recipe. Keep generated outputs and private state out of Git.

## Try a character edit

Open `CatgirlsStudio/publish` after the build, or use a matching [published Studio executable](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/README.md#build-and-run).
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
The [catalog checker](https://github.com/Sakamoto0110/CatgirlsStudio/blob/1e54ad926d666ae678469c0e5e7d2f06f388d536/docs/catalog.md) covers authored data.
The **NPCs** and **Cenas 2.5** buttons are disabled at this checkpoint.

## Replay a scene decision

From the workspace root, use the [CLI](https://github.com/Sakamoto0110/CatgirlsCLI/blob/83c9598a451f3571766a029075b5d9fe178370ec/README.md#build-and-run)
and the [tracked mirror test](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/tests/fixtures/weighted-pilot.json).
This compares two frame formats for one draft. It requires no private gallery,
generation service or graphical session.

```powershell
$cli = './CatgirlsCLI/build/github/bin/Release/catgirl-scene25.exe'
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
exclude a choice completely. [The contract](https://github.com/Sakamoto0110/CatgirlsEngine/blob/44b925157957dd3b131b470a0862c4411f687c4e/docs/weighted-selection.md)
explains why even `UNSAT` and `UNKNOWN` can exit successfully.

To compare both clients, use a matching Calibrator build.
Set `$cal` to its executable if your layout differs. Compare both Pixie
IDs (`headerSdkId` and `runtime.sdkId`) with the baseline's `sdkId`.
If either differs, the replay can still diagnose scene behavior, but the
graphics build needs separate verification against the selected SDK.
The [replay test](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/tests/WeightedReplay.py) checks the
scene results, including seeded draws and rejected stale inputs.

```powershell
$cal = './CatgirlsCalibrator/build/github/explorer/CatgirlsCalibrator.exe'
& $cal --identity
python -B ./CatgirlsCalibrator/tests/WeightedReplay.py $cal $pilot $catalog `
    ./SDKs/CatgirlEngine/0.2.0.0/manifest.json --cli $cli
```

Expect `"status": "passed"`. For a surprising count, compare the
[search scope and limits](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/docs/configuration-search.md#model-and-counting-scope).
Several raw choices can produce one effective outfit. A cutoff can leave
only a lower bound. For a surprising score, use **Inspect** to trace the
source ID and [Calibrate](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/docs/connection-review.md) to
review the contributing preferences.

## What to preserve

- **Studio.** Back up `%AppData%\CatgirlStudio-2.5` and the actual image
  folders. The default is `images` under that directory. Check
  `image-output.json` for the selected and earlier locations. Keep original
  PNGs, `manifests`, `thumbs`, `upscaled` and older adjacent JSON files
  together. Test recovery on copies by opening a favorite and an edited image.
- **Calibrator.** Preserve the `runtime25` folder beside the executable,
  any [custom link file](https://github.com/Sakamoto0110/CatgirlsCalibrator/blob/94bc06b67bdfae56f8a30784a83ab5dc84ed1d0b/docs/manual-links.md) and the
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
