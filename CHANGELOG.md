# Changelog

User-visible changes are listed here. Release tags are immutable; changes after a release appear under `Unreleased` until the next release.

## [Unreleased]

### Added

- Repository editing and Git normalization settings, contribution and community guidelines, security reporting policy, issue forms and a pull request template.

### Changed

- Public documentation for the released v0.1.1 installation, Linux guest builds, report evidence and contributor checks.
- CI now pins actions to commit SHAs, checks Go formatting, uses read-only repository permissions, bounds job duration and cancels superseded runs on the same ref.

## [0.1.1] - 2026-10-03

### Fixed

- Missing required destination or protected roots after completed extraction now produce `FAIL` with explicit findings and structured absence evidence when fixture availability and identity are established.
- Go module declaration and imports now use `github.com/0then0/unpackproof`.

### Added

- Additive `root_missing` and `fixture_root` snapshot evidence fields; strict readers must accept them and host/guest binaries should be updated together.
- Regression coverage for missing roots, observation failures, unavailable fixtures, incomplete observation, interruption, evidence persistence and cleanup.
- Direct GNU tar and stock Python CLI configurations and compatibility checks using the default `allow`/`replace` corpus.
- An installation smoke test outside the checkout using a local module replacement.

## [0.1.0] - 2026-10-03

### Added

- Initial TAR extraction regression CLI with deterministic synthetic cases and explicit link/overwrite policies.
- Disposable Linux Docker execution with bounded runtime, storage and captured output.
- Independent filesystem snapshots, human/JSON reports, evidence recovery and cleanup ownership checks.
- Python `tarfile` and Node.js `tar` example adapters, controlled incorrect adapters and Docker integration tests.

### Known limitation

- The Go module declaration does not match the repository namespace, so installation through `github.com/0then0/unpackproof` fails for this tag. Use v0.1.1 or newer. The original tag is unchanged.

[Unreleased]: https://github.com/0then0/unpackproof/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/0then0/unpackproof/releases/tag/v0.1.1
[0.1.0]: https://github.com/0then0/unpackproof/releases/tag/v0.1.0
