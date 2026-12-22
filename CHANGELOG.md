# Changelog

Versions follow [SemVer](https://semver.org/).

## 1.0.4

### Changed
- Declare compatibility with DeepSeek Harness `0.3.0-rc.4` (`engines.dsh: ^0.3.0-rc.4`).
- Revalidate the `shell.overlay`, `sidebarRight`, `locale`, `slots` and `webTerminals` surfaces against 0.3.0-rc.4; no client code change was needed.

## 1.0.3

### Added
- `screenshots.json` beside `package.json`, so a plugin listing shows the wide capture.
- `icon-180.png`, the raster a listing uses next to the plugin name.

### Changed
- Version bump so plugin markets report this release instead of unreleased commits.

## 1.0.2

### Changed
- Version bump so plugin markets report a release instead of unreleased commits.

## 1.0.1

### Added
- Screenshots section in both READMEs: the phone capture and a wide frame for listings.

### Changed
- Icon redrawn as a terminal mark, on the 36-unit grid and gradient of the official plugin art.
- Description reworded around the keys a phone keyboard lacks.
- Client dependency metadata aligned with the shell's providers.

## 1.0.0

### Added
- Touch key bar for the DSH Web terminal.
