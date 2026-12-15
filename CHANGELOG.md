# Changelog

Notable changes to `go-smapi`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.4] - 2026-12-15

### Changed

- Updated dependencies (go-desktopenv, go-github, go-httpkit, go-lenientjson, go-safefs, go-semverish).

## [0.3.3] - 2026-11-21

### Fixed

- `logline.ModsPath` no longer reports an empty mods folder as found when SMAPI's line names none.

## [0.3.2] - 2026-11-21

### Fixed

- `logline` matches the loaded save only at the message start and parses save folders that contain apostrophes.
- A numeric version is read as written, rewritten dependencies are read with the parsing reader, and a set dependency minimum is kept over an empty `ContentPackFor` one.
- `updatekey` refuses an overflowing Nexus id with `n=0`.

## [0.3.1] - 2026-11-12

### Fixed

- `logline` names the mod, not the screen tag, in a split-screen header, and reads a header whose time uses a period separator.
- `loadorder`: a repeated dependency is required when any entry requires it, `Resolve` treats a whitespace-only `UniqueID` as a real mod id, reads a backslash as a folder name off Windows, and hides a mod SMAPI would not load when a required dependency failed.
- `RewriteDependencies` no longer drops every dependency when one entry is unreadable, and string `IsRequired` flags keep the right required state.
- `GitHubUpdateKey` does not strip `@subkey` from a valid GitHub key.

## [0.3.0] - 2026-11-08

### Added

- Package `logline` parses SMAPI `[HH:MM:SS LEVEL Mod]` headers and continuation lines, the loaded save, the `Mods go here:` path, log ownership, and performance-report rows.

## [0.2.1] - 2026-11-07

### Fixed

- `Parse` reads a manifest that repeats a key in different casings the same way every time (the all-lower-case spelling, else the alphabetically first), instead of by map order.
- `RewriteDependencies` finds a `dependencies` key in any casing, and leaves one list.
- A `ContentPackFor` minimum version that cannot be read stays, so `Check` is `Unknown` instead of `Met`.
- `NexusUpdateKey` and `CurseForgeUpdateKey` refuse `+7`, `-5` and `0`, and `CurseForgeUpdateKey` returns the id without leading zeros.

## [0.2.0] - 2026-10-31

### Added

- `Manifest.MinimumAPIVersion` reads the manifest's `MinimumApiVersion` as written.
- `Dependency.Check` and `Manifest.CheckSMAPI` compare an installed version with a minimum and answer `Met`, `Unmet` or `Unknown` (a version that does not parse), so a caller can show "unknown" rather than "met"; `SatisfiedBy` is unchanged.

### Fixed

- `Parse` keeps the higher minimum when a manifest names its `ContentPackFor` framework in `Dependencies` too; it kept the `Dependencies` one, so a pack could pass `SatisfiedBy` below its framework minimum.

## [0.1.0] - 2026-10-30

### Added

- `Parse` reads a SMAPI `manifest.json` with Json.NET's leniency (comments, trailing commas, BOMs and UTF-16/32, single quotes, unquoted names, curly quotes, any key casing, legacy version objects), bounded by `MaxManifestSize`.
- `Dependency.SatisfiedBy` and `FoldID` compare minimum versions and mod ids as SMAPI does.
- `NexusUpdateKey`, `CurseForgeUpdateKey` and `GitHubUpdateKey` read update keys.
- `RewriteDependencies` adds and drops optional dependencies in a manifest.
- `Resolve` returns mods in SMAPI's load order, flagging missing required dependencies and dependency loops.

[Unreleased]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.3.3...HEAD
[0.3.3]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Rethunk-Tech/go-smapi/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Rethunk-Tech/go-smapi/releases/tag/v0.1.0
