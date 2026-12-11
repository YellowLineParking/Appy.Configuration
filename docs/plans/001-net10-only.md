# Target net10.0 only

- **Status:** In progress
- **Branch:** `chore/net10-only`

## Summary

Ship every package (`Appy.Configuration`, `Appy.Infrastructure.1Password`,
`Appy.Configuration.1Password`, `appy-op`) for `net10.0` only and release it as 2.0.0. net8.0 and
net9.0 are out of support; their users stay on 1.3.1. `appy-op` is already `net10.0`. No public API
or behaviour change is intended.

## Decisions

| Decision | Context | Alternatives Considered |
|----------|---------|------------------------|
| Libraries and tests `net10.0` only | net8.0 and net9.0 reached end of support in November 2026. 1.3.1 stays on nuget.org for them. | Keep `net8.0`: an unsupported runtime to build and test. |
| Release 2.0.0, `MinVerMinimumMajorMinor` 2.0 (MSBuild and `build.cake`) | Dropping frameworks is a SemVer major. The `1.3.1` tag is not in `master`'s history, so MinVer on `master` computes `1.2.1-preview.0.N`. With the minimum, previews read `2.0.0-preview.0.N`. | Re-tag 1.3.1 on `master`: rewrites a published release tag. |
| Package validation against 1.3.1 for the three libraries | 1.3.1 ships `net10.0`, so ApiCompat guards the `net10.0` API. Only PKV006 for `net8.0` and `net9.0` is suppressed. | None: a TFM or API drop could ship silently. Validate `appy-op` too: a tool package has no library API. |
| CI installs only the SDK in `global.json` | The 8.0.x and 9.0.x runtimes only served the dropped test targets. The Docker job already does this. | Keep them: unused installs. |
| README and the 2.0.0 GitHub release notes note the break; no CHANGELOG | The repo keeps release notes in GitHub releases (`PackageReleaseNotes`). | Add a CHANGELOG: a second place to maintain. |
| Package validation stays on permanently | After 2.0.0 ships, the baseline moves to 2.0.0 and the suppression files go. | Remove it after 2.0.0: API breaks could ship silently again. |
| Plans live in `docs/plans` only; no `docs/Architecture.md` | The repo is small; the README is its overview. | Add an Architecture.md to link plans: more docs to keep current. |
| Out of scope | Package upgrades, `actions/cache@v3` in `ci.yaml`, a `nuget.config`. | Change them now: unrelated to the framework drop. |

## Tasks

Each task is one commit. The `!` marks the breaking change.

- [x] 1. `feat!: target net10.0 only`: `<TargetFramework>net10.0</TargetFramework>` in
  `Appy.Configuration`, `Appy.Infrastructure.1Password`, `Appy.Configuration.1Password`,
  `Appy.TestTools` and `Appy.Infrastructure.1Password.Tests` (drop the duplicate `<Nullable>` in
  `Appy.Infrastructure.1Password`). `Directory.Packages.props`: delete the seven `net8.0` and seven
  `net9.0` rows, drop the condition on the seven `net10.0` rows. `PackageTags` `NET9;NET8` to
  `NET10`. Test: `dotnet build src/build.csproj -c Release` has 0 warnings; per test project,
  `dotnet test` passes 43 (Infrastructure), 7 (Configuration) and 30 (Tool) on `net10.0` only;
  `git grep -n -E "net8|net9|NET8|NET9" -- src` is empty.
- [x] 2. `build: start versions at 2.0`: `MinVerMinimumMajorMinor` 2.0 in
  `src/Directory.Build.targets` and `WithMinimumMajorMinor("2.0")` in `build.cake`. Test:
  `dotnet cake` logs `2.0.0-preview.0.N` and the `.nupkg` names match it.
- [x] 3. `build: validate packages against 1.3.1`: `EnablePackageValidation` and
  `PackageValidationBaselineVersion` 1.3.1 in `src/Directory.Build.targets` for packable libraries
  (not `PackAsTool`), with the MinVer version set before NuGet computes the package path. Test:
  pack fails with PKV006 for `net8.0` and `net9.0` (red); a
  `CompatibilitySuppressions.xml` per library, generated with
  `dotnet pack -c Release -p:ApiCompatGenerateSuppressionFile=true`, with only those PKV006 entries makes it pass (green);
  removing a public type fails with CP0001 (revert it). Each `.nupkg` holds `lib/net10.0` only and a
  `net10.0` dependency group only.
- [x] 4. `ci: install only the global.json SDK`: remove the `dotnet-version` list (8.0.x, 9.0.x,
  10.0.x) from `ci.yaml` (`build-os`) and `publish.yaml`. Test: PR checks green on Windows, macOS
  and the Linux Docker job.
- [x] 5. `docs: note net10.0-only support`: README states 2.0.0 targets `net10.0` only and that
  net8.0/net9.0 projects stay on 1.3.1; this plan's status. Test: the README links resolve.

## Behavior

- **Happy path:** net10.0 consumers upgrade to 2.0.0 with no code change.
- **Edge cases:** a multi-target consumer (net8.0 or net9.0 among its TFMs) cannot take 2.0.0
  until it drops them; it keeps 1.3.1.
- **Error handling:** net8.0/net9.0 projects fail restore of 2.0.0 (NU1202) and stay on 1.3.1.

## Verification

- [ ] `dotnet build src/build.csproj -c Release`: 0 warnings, 0 errors.
- [ ] Tests per project: 43 + 7 + 30 passed on `net10.0` (was 43 on each of net8.0, net9.0, net10.0
  for Infrastructure).
- [ ] `dotnet cake` is green; three library `.nupkg` files hold `lib/net10.0` only; `appy-op` is
  unchanged in shape.
- [ ] Suppression files list only PKV006 for `net8.0` and `net9.0`.
- [ ] No `net8`/`net9` left outside the suppression files and the docs that explain the change.
- [ ] No `.cs` change under `src/`.
- [ ] Nothing is published or tagged from a local machine.
- [ ] Done when: the PR is merged, a maintainer tags `2.0.0` on `master`, the publish workflow is
  green, and nuget.org lists the 2.0.0 packages for `net10.0`. Merging publishes
  `2.0.0-preview.0.N` first; that is expected.

## Release

After merge, a maintainer tags `2.0.0` on `master` and writes the GitHub release notes (net10.0
only; net8.0/net9.0 stay on 1.3.1). After 2.0.0 is on nuget.org: `docs(readme): change package
version to 2.0.0` (badges, install snippet), move `PackageValidationBaselineVersion` to 2.0.0 and
delete the suppression files. Package validation stays enabled.

Done: README badges read the latest version from nuget.org and Docker Hub, the install snippet uses 2.0.0, the baseline is 2.0.0 and the suppression files are gone.

## Key Files

```
src/Appy.Configuration/Appy.Configuration.csproj                  # TFM
src/Appy.Infrastructure.1Password/Appy.Infrastructure.1Password.csproj
src/Appy.Configuration.1Password/Appy.Configuration.1Password.csproj
src/Appy.TestTools/Appy.TestTools.csproj
src/Appy.Infrastructure.1Password.Tests/Appy.Infrastructure.1Password.Tests.csproj
src/*/CompatibilitySuppressions.xml                               # (new) PKV006 net8.0, net9.0
src/Directory.Packages.props                                      # net8/net9 rows
src/Directory.Build.props                                         # PackageTags
src/Directory.Build.targets, build.cake                           # MinVer minimum, package validation
.github/workflows/ci.yaml, publish.yaml                           # SDK setup
README.md                                                         # supported frameworks
```
