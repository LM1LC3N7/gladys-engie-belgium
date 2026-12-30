# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.6] - 2026-12-30

### Fixed

- Memory growth: the date formatters are now created once and reused. A new one at every call kept native memory that
  was freed too late for a container limited to 256 MB.

## [0.1.5] - 2026-12-08

### Changed

- Trademark notice for ENGIE (README, docs, third-party notices)

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-24

### Changed

- Integration SDK 0.16.1 (no change for the devices). The devices now say
  `should_poll: false` (the integration reads ENGIE on its own schedule).
- Declared for Belgium only (`countries: ["BE"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-17

### Added

- Sign-in to a residential ENGIE Belgium account with its e-mail and password,
  as the ENGIE Smart app does (Auth0 pages, PKCE), ported from
  aioengiebelgium. The verification code ENGIE asks for at each sign-in goes
  through two configuration buttons: "Send the verification code" (SMS or
  e-mail) and "Verify the code". The session is then kept in `/data` (the
  rotated refresh token, never the e-mail nor the password); the integration
  never signs in with the password by itself.
- Electricity device per meter: the prices of the contract in force (single,
  day and night with a dual-rate meter, injection; €/kWh, VAT included), the
  daily consumption fed, dated, to the Gladys energy monitoring with
  `publishEnergyConsumption` (Gladys 5.2+), the consumption and the injection
  of the last published day as plain sensors.
- "Sensor only" option for the daily electricity consumption, for homes where
  Fluvius or another meter integration already feeds the energy monitoring.
- Gas device per meter: the gas price and the consumption of the last
  published day as plain sensors (never in the energy monitoring).
- Account device per contract: the open amount and its next due date, the
  amount and the date of the next advance invoice.
- One read every 6 hours, a token-only refresh every hour; secondary reads
  that fail keep their previous values; a 429 pauses every call (1 minute to
  6 hours, kept across restarts); a refused fresh token is tried again after
  6 h, 12 h, then every 24 h.
- Passing failures (network, 5xx) tried again after 15 min, 30 min, 1 h, 2 h
  and 4 h; a refused password is not sent again until it changes; a waiting
  sign-in is forgotten after 10 minutes; the user agents name the
  integration.
- "Test the connection" button. Documentation in English, French and Dutch;
  `THIRD_PARTY_NOTICES.md` with the MIT licenses of aioengiebelgium and
  hass-engie-be, shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-engie-belgium/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/LM1LC3N7/gladys-engie-belgium/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-engie-belgium/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-engie-belgium/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-engie-belgium/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-engie-belgium/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-engie-belgium/releases/tag/v0.1.1
