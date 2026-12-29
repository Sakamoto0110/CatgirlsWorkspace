# Independent workspace

Clone this repository directly into the desired workspace directory.
The root records the integration. Each member keeps its own repository and
origin. Only workplace.json declares membership. The exact source commits,
package manifests and digests are in composition.json.

## Prepare a fresh clone

Use Windows, PowerShell 7.5+, Git, Visual Studio 2026 with MSBuild and the x64
C++ and CMake components, CMake 4.2+, Python 3 and the required .NET SDK.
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

Provide CatgirlEngine 0.2.0.0 and its 2.5.2 catalog under SDKs/CatgirlEngine.
The Calibrator selects the public SDK by config/baseline.json in its own
checkout. Place it under SDKs/PixieEngine/<version>/<first eight characters
of sdkId>-<first eight characters of catalogSha256>. The native Calibrator
requires the CLI target first. Open CatgirlsWorkspace.slnx or its .slnf
beside the generated native projects. Historical evidence folders are
unnecessary for this integration.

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
Member links resolve locally after the four checkouts are available.
The [member guide](Docs/CHANGELOG.md#choose-the-record-owner) connects each symptom
to its owning repository.
