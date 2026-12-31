# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Date format: `YYYY-MM-DD`

---
## [Unreleased]

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [1.55.0] - 2026-12-31

### Added
- **debt:** CI now also runs the tests with FIPS 140 mode enabled.

### Changed
- **debt:** Upgraded to [nanoid](https://github.com/sixafter/nanoid) [v1.72.0](https://github.com/sixafter/nanoid/releases/tag/v1.72.0)
- **debt:** Upgraded CI dependencies to latest stable versions.

### Deprecated
### Removed
### Fixed
- **defect:** FIPS 140 and custom alphabet notices now respect Cobra's `SetErr`.
- **defect:** Fixed "invalid length" error when `--id-length` is a multiple of 65536.
- **defect:** Fixed [README.md](../README.md) example to use `--id-length`, not `--length`.

### Security

---
## [1.54.0] - 2026-12-24

### Added
### Changed
- **debt:** Upgraded to [nanoid](https://github.com/sixafter/nanoid) [v1.71.0](https://github.com/sixafter/nanoid/releases/tag/v1.71.0)
- **debt:** Upgraded dependencies to latest stable versions.
- **debt:** Updated year in copyright headers.

### Deprecated
### Removed
### Fixed
### Security
- **risk:** Specify full `go version` in [go.mod](../go.mod).

---
## [1.53.0] - 2026-12-17

### Added
### Changed
- **debt:** Upgraded to [nanoid](https://github.com/sixafter/nanoid) [v1.70.0](https://github.com/sixafter/nanoid/releases/tag/v1.70.0)

### Deprecated
### Removed
### Fixed
### Security
- **risk:** Upgraded to `golang.org/x/crypto` `v0.62.0`.

---
## [1.52.0] - 2026-12-13

### Added
- **debt:** Added `brew trust` to [README.md](../README.md).

### Changed
- **debt:** Upgraded to [nanoid](https://github.com/sixafter/nanoid) [v1.69.0](https://github.com/sixafter/nanoid/releases/tag/v1.69.0)

### Deprecated
### Removed
### Fixed
### Security
- **risk:** Upgraded to `golang.org/x/crypto` `v0.61.0`.

---
## [1.51.0] - 2026-12-06

### Added
### Changed
- **debt:** Added `brew trust` to [README.md](../README.md).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.50.0] - 2026-11-09

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.49.0] - 2026-10-11

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.48.2] - 2026-09-14

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.48.1] - 2026-09-02

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.48.0] - 2026-08-22

### Added
### Changed
- **debt:** Upgraded to [Go 1.27](https://go.dev/doc/go1.27).
- **debt:** Upgraded to [sixafter/nanoid@v1.65.0](https://github.com/sixafter/nanoid/releases/tag/v1.65.0).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.47.6] - 2026-08-13

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
- **debt:** Upgraded to [sixafter/nanoid@v1.64.6](https://github.com/sixafter/nanoid/releases/tag/v1.64.6).
- **debt:** Upgraded dependencies to their latest stable versions.

---

## [1.47.5] - 2026-07-12

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
- **debt:** Upgraded to [sixafter/nanoid@v1.64.5](https://github.com/sixafter/nanoid/releases/tag/v1.64.5).
- **debt:** Upgraded dependencies to their latest stable versions.

---

## [1.47.4] - 2026-06-29

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.64.4](https://github.com/sixafter/nanoid/releases/tag/v1.64.4).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.47.3] - 2026-05-22

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.64.3](https://github.com/sixafter/nanoid/releases/tag/v1.64.3).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.47.2] - 2026-05-08

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.64.2](https://github.com/sixafter/nanoid/releases/tag/v1.64.2).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.47.1] - 2026-04-08

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.64.1](https://github.com/sixafter/nanoid/releases/tag/v1.64.1).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
- **debt:** Removed support for `windows/arm` as this architecture is no longer supported by Go Releaser.

### Fixed
### Security

---

## [1.47.0] - 2026-03-14

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.64.0](https://github.com/sixafter/nanoid/releases/tag/v1.64.0).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.46.0] - 2026-02-12

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Upgraded to [Go 1.26.0](https://go.dev/doc/devel/release#go1.26.0).
- **debt:** Upgraded to [sixafter/nanoid@v1.63.1](https://github.com/sixafter/nanoid/releases/tag/v1.63.1).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.45.0] - 2026-01-16

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Upgraded to [Go 1.25.6](https://go.dev/doc/devel/release#go1.25.6).
- **debt:** Upgraded to [sixafter/nanoid@v1.60.0](https://github.com/sixafter/nanoid/releases/tag/v1.60.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.44.0] - 2025-12-29

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Upgraded to [sixafter/nanoid@v1.59.0](https://github.com/sixafter/nanoid/releases/tag/v1.59.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.43.0] - 2025-12-13

### Added
- **feature:** Added VHS to [README.md](../README.md).

### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.42.0] - 2025-11-21

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.41.0] - 2025-11-20

### Added
- **risk:** Added `signature-verify` make target to verify latest release's digital signatures for the current GOOS and GOARCH combination.
- **risk:** Added `signature-verify-all` make target to verify latest release's digital signatures for all supported GOOS and GOARCH combinations.

### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
- **defect:** Fixed `README.md` instructions for verifying module checksums.

### Security
- **risk:** Upgraded `golang.org/x/crypto` to `v0.45.0` to address vulnerabilities.

---

## [1.40.0] - 2025-11-07

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions including releases built with Go [`1.25.4`](https://go.dev/doc/devel/release#go1.25.0).
- **risk:** Upgraded to GoReleaser Action v4.0.0 to leverage the latest features and improvements.
- **debt:** Updated README to reflect the new way to verify SIGSTORE signatures using Cosign bundles.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.39.0] - 2025-10-16

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions including releases built with Go [`1.25.3`](https://go.dev/doc/devel/release#go1.25.0).
- **debt:** Updated documentation and Go-doc comments.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.38.0] - 2025-10-08

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Updated documentation and Go-doc comments.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.37.0] - 2025-09-30

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.36.0] - 2025-09-15

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Upgraded to [sixafter/nanoid@v1.51.0](https://github.com/sixafter/nanoid/releases/tag/v1.51.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.35.0] - 2025-09-10

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Upgraded to [sixafter/nanoid@v1.50.0](https://github.com/sixafter/nanoid/releases/tag/v1.50.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.34.0] - 2025-09-09

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Upgraded to [sixafter/nanoid@v1.49.0](https://github.com/sixafter/nanoid/releases/tag/v1.49.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.33.0] - 2025-09-01

### Added
### Changed
- **defect:** Disabled GoReleaser pull request support.
- **debt:** Upgraded to [sixafter/nanoid@v1.47.0](https://github.com/sixafter/nanoid/releases/tag/v1.47.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.32.0] - 2025-09-01

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **risk:** Updated copyright to reflect date range through present year.
- **debt:** Upgraded to [sixafter/nanoid@v1.46.0](https://github.com/sixafter/nanoid/releases/tag/v1.46.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.31.2] - 2025-08-16

### Added
### Changed
### Deprecated
### Removed
### Fixed
- **defect:** Corrected macOS notarization issues by updating the notarization configuration.

### Security

---

## [1.31.1] - 2025-08-16

### Added
### Changed
### Deprecated
### Removed
### Fixed
- **defect:** Corrected macOS notarization issues by updating the notarization process.

### Security

---

## [1.31.0] - 2025-08-16

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
- **feature:** Enable Developer ID code signing and Apple notarization for all `Darwin` artifacts, ensuring Gatekeeper compliance and removing the need to run `xattr -d com.apple.quarantine` after  installation or upgrade.

---

## [1.30.0] - 2025-08-14

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.45.0](https://github.com/sixafter/nanoid/releases/tag/v1.45.0).
- **debt:** Updated to Go `1.25` to leverage the latest language features and performance improvements.
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.29.0] - 2025-07-19

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.44.0](https://github.com/sixafter/nanoid/releases/tag/v1.44.0).
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.28.0] - 2025-07-18

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.40.0](https://github.com/sixafter/nanoid/releases/tag/v1.40.0).
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.27.0] - 2025-07-17

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.40.0](https://github.com/sixafter/nanoid/releases/tag/v1.40.0).
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---

## [1.26.0] - 2025-07-16

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.39.0](https://github.com/sixafter/nanoid/releases/tag/v1.39.0).

### Deprecated
### Removed
### Fixed
### Security

---

## [1.25.0] - 2025-07-14

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.38.0](https://github.com/sixafter/nanoid/releases/tag/v1.38.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.24.0] - 2025-07-13

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.37.0](https://github.com/sixafter/nanoid/releases/tag/v1.37.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.23.0] - 2025-07-12

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.36.0](https://github.com/sixafter/nanoid/releases/tag/v1.36.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.22.0] - 2025-07-10

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.35.0](https://github.com/sixafter/nanoid/releases/tag/v1.35.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.21.0] - 2025-07-09

### Added
- **debt:** Modified [README](../README.md) to include a note for macOS users regarding the `killed` error when running `nanoid` due to quarantine issues.

### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.34.0](https://github.com/sixafter/nanoid/releases/tag/v1.34.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.20.0] - 2025-06-29

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.33.0](https://github.com/sixafter/nanoid/releases/tag/v1.33.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.19.0] - 2025-06-28

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.32.1](https://github.com/sixafter/nanoid/releases/tag/v1.32.1).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.18.4] - 2025-06-15

### Added
### Changed
### Deprecated
- **debt:** Support for both Homebrew formula and casks given Go Releaser deprecation of the [`brews:`](https://goreleaser.com/customization/homebrew_formulas/) stanza in favor of [`homebrew_casks:`](https://goreleaser.com/customization/homebrew_casks/). 

### Removed
### Fixed
### Security

---
## [1.18.3] - 2025-06-14

### Added
### Changed
### Deprecated
- **debt:** Need to evaluate the Go Releaser deprecation of the `brews:` stanza in favor of [`homebrew_casks:`](https://goreleaser.com/customization/homebrew_casks/). Has to revert back to the `brews:` stanza due to compatibility issues.

### Removed
### Fixed
### Security

---
## [1.18.0] - 2025-06-14

### Added
- **debt:** Added [cosign](https://github.com/sigstore/cosign-installer) signature verification steps in [README.md](../README.md).
- **debt:** Removed deprecated `brews` stanza in go-releaser workflow.

### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [1.17.0] - 2025-06-14

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
- **risk:** Add signature file to each release.


---
## [1.16.0] - 2025-06-14

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
- **risk:** Sign releases with [cosign](https://github.com/sigstore/cosign-installer).

---
## [1.15.0] - 2025-06-13

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.30.0](https://github.com/sixafter/nanoid/releases/tag/v1.30.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.14.0] - 2025-06-12

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.29.0](https://github.com/sixafter/nanoid/releases/tag/v1.29.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.13.0] - 2025-05-31

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.28.0](https://github.com/sixafter/nanoid/releases/tag/v1.28.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.12.0] - 2025-05-16

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.27.0](https://github.com/sixafter/nanoid/releases/tag/v1.27.0).
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.11.0] - 2025-05-16

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.26.0](https://github.com/sixafter/nanoid/releases/tag/v1.26.0).
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.10.0] - 2025-05-13

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.25.0](https://github.com/sixafter/nanoid/releases/tag/v1.25.0).
- **debt:** Upgraded all Go dependencies to the latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.9.0] - 2025-05-04

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.24.1](https://github.com/sixafter/nanoid/releases/tag/v1.24.1).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.8.1] - 2025-04-14

### Added
### Changed
- **debt:** Address the deprecation notice for the Go Releaser `archives.format` as emitted in the release pipeline [here](https://github.com/sixafter/nanoid-cli/actions/runs/14455567265/job/40537917390#step:7:27).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.8.0] - 2025-04-14

### Added
- **feature:** Added various statistics to the `generate` command output when using the `--verbose` flag.

### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.24.0](https://github.com/sixafter/nanoid/releases/tag/v1.24.0).
- **debt:** Upgraded all dependencies to the latest versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.7.1] - 2025-03-20

### Added
### Changed
- **debt:** Upgraded all Go dependencies to the latest versions.
- **debt:** Upgraded all CI dependencies to the latest versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.7.0] - 2025-02-13

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.23.0](https://github.com/sixafter/nanoid/releases/tag/v1.23.0).
- **debt:** Upgraded all Go dependencies to the latest versions.
- **debt:** Upgraded to Go 1.24.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.6.0] - 2024-12-26

### Added
### Changed
- **debt:** Upgraded to [sixafter/nanoid@v1.22.0](https://github.com/sixafter/nanoid/releases/tag/v1.22.0).
- **debt:** Upgraded all Go dependencies to the latest versions.
- **debt:** Upgraded the CI pipeline to use the new GitHub Action for SonarQube Cloud analysis.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.5.0] - 2024-12-07

### Added
### Changed
- **DEBT:** Upgraded to [sixafter/nanoid@v1.21.0](https://github.com/sixafter/nanoid/releases/tag/v1.21.0).
- **DEBT:** Upgraded all Go dependencies to the latest versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.4.1] - 2024-11-24

### Added
### Changed
- **DEBT:** Upgraded to [sixafter/nanoid@v1.20.1](https://github.com/sixafter/nanoid/releases/tag/v1.20.1).
- **DEBT:** Upgraded all Go dependencies to the latest versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [1.4.0] - 2024-11-16

### Added
### Changed
- **DEBT:** Upgraded to [sixafter/nanoid@v1.20.0](https://github.com/sixafter/nanoid/releases/tag/v1.20.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.3.0] - 2024-11-16

### Added
### Changed
- **DEBT:** Upgraded to [sixafter/nanoid@v1.19.0](https://github.com/sixafter/nanoid/releases/tag/v1.19.0).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.2.0] - 2024-11-15

### Added
### Changed
- **DEBT:** Added missing license header to the CodeQL analysis configuration file.
- **DEBT:** Refactored CHANGELOG date format to `YYYY-MM-DD`.
- **DEBT:** Upgraded to [sixafter/nanoid@v1.18.1](https://github.com/sixafter/nanoid/releases/tag/v1.18.1).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.1.0] - 2024-11-14

### Added
### Changed
- **DEBT:** Upgraded to [sixafter/nanoid@v1.17.3](https://github.com/sixafter/nanoid/releases/tag/v1.17.3).

### Deprecated
### Removed
### Fixed
### Security

---
## [1.1.0] - 2024-11-14

### Added
### Changed
- **DEBT:** Upgraded to [sixafter/nanoid@v1.17.3](https://github.com/sixafter/nanoid/releases/tag/v1.17.3).
### Deprecated
### Removed
### Fixed
### Security

---
## [1.0.1] - 2024-11-14

### Added
- **FEATURE:** Added support for Homebrew.
### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [1.0.0] - 2024-11-13

### Added
- **FEATURE:** Initial commit.
### Changed
### Deprecated
### Removed
### Fixed
### Security

[Unreleased]: https://github.com/sixafter/nanoid-cli/compare/v1.55.0...HEAD
[1.55.0]: https://github.com/sixafter/nanoid-cli/compare/v1.54.0...v1.55.0
[1.54.0]: https://github.com/sixafter/nanoid-cli/compare/v1.53.0...v1.54.0
[1.53.0]: https://github.com/sixafter/nanoid-cli/compare/v1.52.0...v1.53.0
[1.52.0]: https://github.com/sixafter/nanoid-cli/compare/v1.51.0...v1.52.0
[1.51.0]: https://github.com/sixafter/nanoid-cli/compare/v1.50.0...v1.51.0
[1.50.0]: https://github.com/sixafter/nanoid-cli/compare/v1.49.0...v1.50.0
[1.49.0]: https://github.com/sixafter/nanoid-cli/compare/v1.48.2...v1.49.0
[1.48.2]: https://github.com/sixafter/nanoid-cli/compare/v1.48.1...v1.48.2
[1.48.1]: https://github.com/sixafter/nanoid-cli/compare/v1.48.0...v1.48.1
[1.48.0]: https://github.com/sixafter/nanoid-cli/compare/v1.47.6...v1.48.0
[1.47.6]: https://github.com/sixafter/nanoid-cli/compare/v1.47.5...v1.47.6
[1.47.5]: https://github.com/sixafter/nanoid-cli/compare/v1.47.4...v1.47.5
[1.47.4]: https://github.com/sixafter/nanoid-cli/compare/v1.47.3...v1.47.4
[1.47.3]: https://github.com/sixafter/nanoid-cli/compare/v1.47.2...v1.47.3
[1.47.2]: https://github.com/sixafter/nanoid-cli/compare/v1.47.1...v1.47.2
[1.47.1]: https://github.com/sixafter/nanoid-cli/compare/v1.47.0...v1.47.1
[1.47.0]: https://github.com/sixafter/nanoid-cli/compare/v1.46.0...v1.47.0
[1.46.0]: https://github.com/sixafter/nanoid-cli/compare/v1.45.0...v1.46.0
[1.45.0]: https://github.com/sixafter/nanoid-cli/compare/v1.44.0...v1.45.0
[1.44.0]: https://github.com/sixafter/nanoid-cli/compare/v1.43.0...v1.44.0
[1.43.0]: https://github.com/sixafter/nanoid-cli/compare/v1.42.0...v1.43.0
[1.42.0]: https://github.com/sixafter/nanoid-cli/compare/v1.41.0...v1.42.0
[1.41.0]: https://github.com/sixafter/nanoid-cli/compare/v1.40.0...v1.41.0
[1.40.0]: https://github.com/sixafter/nanoid-cli/compare/v1.39.0...v1.40.0
[1.39.0]: https://github.com/sixafter/nanoid-cli/compare/v1.38.0...v1.39.0
[1.38.0]: https://github.com/sixafter/nanoid-cli/compare/v1.37.0...v1.38.0
[1.37.0]: https://github.com/sixafter/nanoid-cli/compare/v1.36.0...v1.37.0
[1.36.0]: https://github.com/sixafter/nanoid-cli/compare/v1.35.0...v1.36.0
[1.35.0]: https://github.com/sixafter/nanoid-cli/compare/v1.34.0...v1.35.0
[1.34.0]: https://github.com/sixafter/nanoid-cli/compare/v1.33.0...v1.34.0
[1.33.0]: https://github.com/sixafter/nanoid-cli/compare/v1.32.0...v1.33.0
[1.32.0]: https://github.com/sixafter/nanoid-cli/compare/v1.31.2...v1.32.0
[1.31.2]: https://github.com/sixafter/nanoid-cli/compare/v1.31.1...v1.31.1
[1.31.1]: https://github.com/sixafter/nanoid-cli/compare/v1.31.0...v1.31.1
[1.31.0]: https://github.com/sixafter/nanoid-cli/compare/v1.30.0...v1.31.0
[1.30.0]: https://github.com/sixafter/nanoid-cli/compare/v1.29.0...v1.30.0
[1.29.0]: https://github.com/sixafter/nanoid-cli/compare/v1.28.0...v1.29.0
[1.28.0]: https://github.com/sixafter/nanoid-cli/compare/v1.27.0...v1.28.0
[1.27.0]: https://github.com/sixafter/nanoid-cli/compare/v1.26.0...v1.27.0
[1.26.0]: https://github.com/sixafter/nanoid-cli/compare/v1.25.0...v1.26.0
[1.25.0]: https://github.com/sixafter/nanoid-cli/compare/v1.24.0...v1.25.0
[1.24.0]: https://github.com/sixafter/nanoid-cli/compare/v1.23.0...v1.24.0
[1.23.0]: https://github.com/sixafter/nanoid-cli/compare/v1.22.0...v1.23.0
[1.22.0]: https://github.com/sixafter/nanoid-cli/compare/v1.21.0...v1.22.0
[1.21.0]: https://github.com/sixafter/nanoid-cli/compare/v1.20.0...v1.21.0
[1.20.0]: https://github.com/sixafter/nanoid-cli/compare/v1.19.0...v1.20.0
[1.19.0]: https://github.com/sixafter/nanoid-cli/compare/v1.18.4...v1.19.0
[1.18.4]: https://github.com/sixafter/nanoid-cli/compare/v1.18.3...v1.18.4
[1.18.3]: https://github.com/sixafter/nanoid-cli/compare/v1.18.0...v1.18.3
[1.18.0]: https://github.com/sixafter/nanoid-cli/compare/v1.17.0...v1.18.0
[1.17.0]: https://github.com/sixafter/nanoid-cli/compare/v1.16.0...v1.17.0
[1.16.0]: https://github.com/sixafter/nanoid-cli/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/sixafter/nanoid-cli/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/sixafter/nanoid-cli/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/sixafter/nanoid-cli/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/sixafter/nanoid-cli/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/sixafter/nanoid-cli/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/sixafter/nanoid-cli/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/sixafter/nanoid-cli/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/sixafter/nanoid-cli/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/sixafter/nanoid-cli/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/sixafter/nanoid-cli/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/sixafter/nanoid-cli/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/sixafter/nanoid-cli/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/sixafter/nanoid-cli/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/sixafter/nanoid-cli/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/sixafter/nanoid-cli/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/sixafter/nanoid-cli/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/sixafter/nanoid-cli/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/sixafter/nanoid-cli/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/sixafter/nanoid-cli/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/sixafter/nanoid-cli/compare/a6a1eb74b61e518fd0216a17dfe5c9b4c432e6e8...v1.0.0

[MUST]: https://datatracker.ietf.org/doc/html/rfc2119
[MUST NOT]: https://datatracker.ietf.org/doc/html/rfc2119
[SHOULD]: https://datatracker.ietf.org/doc/html/rfc2119
[SHOULD NOT]: https://datatracker.ietf.org/doc/html/rfc2119
[MAY]: https://datatracker.ietf.org/doc/html/rfc2119
[SHALL]: https://datatracker.ietf.org/doc/html/rfc2119
[SHALL NOT]: https://datatracker.ietf.org/doc/html/rfc2119
[REQUIRED]: https://datatracker.ietf.org/doc/html/rfc2119
[RECOMMENDED]: https://datatracker.ietf.org/doc/html/rfc2119
[NOT RECOMMENDED]: https://datatracker.ietf.org/doc/html/rfc2119
