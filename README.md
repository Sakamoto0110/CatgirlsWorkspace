# Independent workspace definition

Use a reviewed commit of this repository beside the workspace. Keep the
workspace root outside Git. Only workplace.json declares membership.
Its governance paths refer to the installed owner's policies and legacy
entry points. They do not install governance or select generated solutions.
The sources table in composition.json resolves each member to its independent
origin and exact revision. Obtain access to these commits separately. A
local commit may require an owner-provided source transfer before it is
available on another machine.

Use VAW scripts/workspace-composition.ps1 on Windows with PowerShell 7.5+,
Git, Visual Studio 2026 including C++ x64, MSBuild and CMake 4.2+, Python 3
and .NET 10. Create the empty non-Git workspace directory first. Supply the
absolute Root and DefinitionRoot and the full reviewed Revision. Use the
acquire action only to fetch missing sources with an explicit SourceBytes
budget. Existing matching independent checkouts can be used offline.
Install the external packages listed in composition.json separately.

Run preview in qualified mode and inspect the file changes, source pins,
package digests and tool selections. Supply its PlanId to prepare. Repeat
preview and run verify. On a fresh workstation open the solution in
Integration. On an activated workstation use the output root returned by
the command. Nothing here installs the workplace, updates a member,
publishes a release or grants build, network or deployment authority.

Build actions require separate authorization, a saved build recipe and
an absolute CompositionBuildRoot under an approved output root.

Provide CatgirlEngine 0.2.0.0 and its 2.5.2 catalog under SDKs/CatgirlEngine.
The Calibrator selects the public SDK by config/baseline.json in its own
checkout. Place it under SDKs/PixieEngine/<version>/<first eight characters
of sdkId>-<first eight characters of catalogSha256>. The native Calibrator
requires the CLI target first. Open CatgirlsWorkspace.slnx or its .slnf
beside the generated native projects. Historical evidence folders are
unnecessary for this integration.
