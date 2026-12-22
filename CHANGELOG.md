# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.1.4] - 2026-12-22

- Maintenance release, no functional change.

## [1.1.3] - 2026-11-16

- Maintenance release, no functional change.

## [1.1.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.1.1] - 2026-11-16

- Maintenance release, no functional change.

## [1.1.0] - 2026-10-25

### Added

- Catalog search keywords (SSL, HTTPS, X.509, Let's Encrypt, reverse proxy,
  NAS...) and the new "Servers" shelf of the Gladys catalog, next to Security
  and Network.

### Changed

- Requires Gladys 5.3.0 or later (the catalog keywords are a Gladys 5.3
  manifest field).
- Gladys integration SDK 0.16.

## [1.0.2] - 2026-10-23

- Maintenance release, no functional change.

## [1.0.1] - 2026-10-14

### Added

- Watch the TLS certificate of any host (name, IP address, `name:port`, IPv6,
  pasted URL): one Gladys device per host, with its days remaining, its expiry
  date and its issuer.
- Warning and critical thresholds, check interval, connection timeout, and an
  option to report untrusted certificates (self-signed, private authority,
  wrong host name).
- Connection badge per host: local when it answered, unreachable when it did
  not, degraded when its certificate is not trusted.
- Configuration screen buttons: "Check now" and "Inspect a host" (the whole
  certificate of any host, watched or not).
- Scene triggers "A certificate is expiring", "A certificate was renewed" and
  "A certificate check failed", fired once per change and remembered across
  restarts.
- Scene actions "Check a certificate" and "Check all certificates".
- Dashboard widget "Certificates": counters, the most urgent certificates
  first, and a "Check now" button.
- English, French, German and Spanish: configuration screen, messages, widget
  and documentation.
- CI (format, lint, tests on Node 22 and 24, store checks and Docker build on
  pull requests), UI-driven Release workflow, GitHub Releases, Dependabot.
- `SECURITY.md`, `CHANGELOG.md` and `CLAUDE.md`.

[Unreleased]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.1.4...HEAD
[1.1.4]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/prohand/gladys-certificatexpiry/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-certificatexpiry/releases/tag/v1.0.1
