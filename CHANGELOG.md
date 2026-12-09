# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-09

### Changed

- Cover: the official logo of Untis (with its trademark notice)

## [0.1.4] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-10-23

## [0.1.2] - 2026-10-22

### Fixed

- The status after a refused login now also says to click "Test the
  connection" (one try, no sooner than the interval): saving an unchanged
  configuration reruns nothing, so a refusal settled on the school's side
  (account unblocked, second factor removed) was stuck.

## [0.1.1] - 2026-10-21

### Added

- Connection to a school's WebUntis server through its JSON-RPC interface,
  with a pupil or teacher account, or a class name for an account without a
  timetable of its own (parent). Read only. Never tested with a real account.
- One short reading (login, timetable of the coming days, logout) every 30
  minutes by default, 15 at least; never sooner after a restart, a
  reconnection, an unchanged configuration or the test button.
- A refused login (wrong credentials, unknown school, blocked account, any
  other refusal) stops every request with these credentials, also after a
  restart, until the configuration changes; the refusal is only forgotten once
  a login succeeds. 429 and 5xx answers pause the readings (6 hours at most),
  401/403 for 6 hours, also after a restart.
- Dashboard widget "School timetable": the lessons of a day, cancellations,
  substitutions and exams.
- Scene triggers "lesson cancelled", "lesson changed" and "school day starts".
- Scene action "read a school day", from the last reading.
- "Test the connection" button.

### Security

- The password is sent only to the school's WebUntis server, in the login
  request, over HTTPS, never after a redirection. Nothing logged, shown or
  stored names the account, the school, a class, a pupil or a lesson: the
  memory of the announced changes keeps salted hashes and dates only, written
  before the events leave. Never two sessions open on the school's server.

[Unreleased]: https://github.com/LM1LC3N7/gladys-webuntis/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-webuntis/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-webuntis/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-webuntis/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-webuntis/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-webuntis/releases/tag/v0.1.1
