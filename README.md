# Architectury Mod Template

Multi-loader Minecraft mod template using Architectury (Fabric and NeoForge).

## Branches

- `master` holds the publishing workflow, `COVER.md` and `CHANGELOG.md`. No mod code.
- `versions/<game version>` holds the mod for that game version, e.g. `versions/1.21.1`.

To support a new game version, branch off an existing `versions/*` branch, rename it and update the versions in `gradle.properties`, `fabric/gradle.properties` and `neoforge/gradle.properties`.

## Setup

1. Create a project on Modrinth.
2. Set `MODRINTH_ID` in `.github/workflows/publish.yml` to its project ID, e.g. `kf6Aj4L1`. The slug does not work. Copy it from the project page via the menu next to the follow button, then Copy ID.
3. Add a `MODRINTH_TOKEN` repository secret with permission to write projects and create versions.
4. Set `modId`, `modGroup`, `modName` and the other mod properties in `gradle.properties` on each `versions/*` branch.

## Publishing

1. Update `CHANGELOG.md` and `COVER.md` on `master`.
2. Create a GitHub release on `master` tagged `<mod version>-<channel>`, e.g. `0.0.1-alpha`. The channel is `alpha`, `beta` or `release`.

Every `versions/*` branch is then built and published to Modrinth as `<game version>_<tag>`, e.g. `1.21.1_0.0.1-alpha`. The new `modVersion` is committed back to each branch, and `COVER.md` is synced as the Modrinth description.
