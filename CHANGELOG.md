# Changelog

## [1.6.13] - 2026-12-28

### Changed

- Bumped tnoff/dappertable to v1.1.18

## [1.6.12] - 2026-12-15

### Changed

- Bumped xmltodict to v1.1.1

## [1.6.11] - 2026-12-15

### Changed

- Bumped tnoff/dappertable to v1.1.16

## [1.6.10] - 2026-12-07

### Changed

- Bumped xmltodict to v1.0.6

## [1.6.9] - 2026-12-07

### Changed

- Bumped sqlalchemy to v2.1.10

## [1.6.8] - 2026-11-30

### Changed

- Bumped tnoff/dappertable to v1.1.15

## [1.6.7] - 2026-11-23

### Changed

- Bumped sqlalchemy to v2.1.9

## [1.6.6] - 2026-11-10

### Changed

- Bumped sqlalchemy to v2.1.8

## [1.6.5] - 2026-11-09

### Changed

- Bumped click to v8.5.1

## [1.6.4] - 2026-11-02

### Changed

- Bumped tnoff/dappertable to v1.1.13

## [1.6.3] - 2026-11-02

### Changed

- Bumped pytz to v2026.6

## [1.6.2] - 2026-10-26

### Changed

- Bumped sqlalchemy to v2.1.6

## [1.6.1] - 2026-10-26

### Changed

- Bumped tnoff/dappertable to v1.1.12

## [1.6.0] - 2026-10-20

### Changed

- Changed the supported Python floor to 3.13 (3.11 and 3.12 dropped): tox now runs py313-py315 with pylint and bandit on 3.15, and requires-python is >=3.13; the image already ran 3.15

## [1.5.16] - 2026-10-19

### Changed

- Bumped sqlalchemy to v2.1.5

## [1.5.15] - 2026-10-19

### Changed

- chore(deps): update python docker tag to v3.15

## [1.5.14] - 2026-10-12

### Changed

- Bumped sqlalchemy to v2.1.4

## [1.5.13] - 2026-10-12

### Changed

- Bumped tnoff/dappertable to v1.1.10

## [1.5.12] - 2026-10-07

### Changed

- Clear error message when the five11 or actransit CLI is run without an API key

## [1.5.11] - 2026-10-04

### Changed

- Bumped tnoff/dappertable to v1.1.9

## [1.5.10] - 2026-10-04

### Changed

- Bumped sqlalchemy to v2.1.3

## [1.5.9] - 2026-10-04

### Changed

- Bumped pytz to v2026.5

## [1.5.8] - 2026-09-28

### Changed

- Bumped pytz to v2026.4

## [1.5.7] - 2026-09-28

### Changed

- Bumped sqlalchemy to v2.1.1

## [1.5.6] - 2026-09-21

### Changed

- Bumped sqlalchemy to v2.0.54

## [1.5.5] - 2026-08-17

### Changed

- Bumped sqlalchemy to v2.0.52

## [1.5.4] - 2026-07-30

### Fixed

- `trip-show` now lists stops and destinations alphabetically within each
  agency, so rows no longer shift between runs based on transit API response
  ordering

## [1.5.3] - 2026-07-27

### Changed

- Bumped pytz to v2026.3.post1

## [1.5.2] - 2026-07-06

### Added

- `BART_API_KEY` environment variable support for the `bart` CLI and trip
  planner, matching the existing `ACTRANSIT_API_KEY` and `FIVE11_API_KEY`
  fallbacks

### Changed

- API keys now resolve consistently across all CLIs and the trip planner via
  Click's native `envvar=` (CLI flag > environment variable > default),
  replacing the duplicated `os.getenv()` fallbacks

## [1.5.1] - 2026-07-04

### Changed

- Bumped sqlalchemy to v2.0.51

## [1.5.0] - 2026-07-03

### Added

- 511.org (`five11`) provider covering VTA and all Bay Area operators:
  `operators`, `lines`, `stops` (with a `--line` filter), and real-time
  `stop-monitoring`
- Trip planner support for 511 operators via the `511:<operator>` tag
  (e.g. `511:SC` for VTA) and explicit NextBus agencies via
  `nextbus:<agency>`
- `trip-show` arrival times formatted as H:MM:SS / M:SS / seconds and
  rendered with DapperTable

### Changed

- Trip planner NextBus legs now require the `nextbus:<agency>` tag;
  unknown or unprefixed agency tags are rejected with a hint
- Replaced prettytable with dappertable for table rendering

## [1.4.11] - 2026-06-28

### Changed

- Bumped click to v8.4.2

## [1.4.10] - 2026-06-14

### Changed

- Bumped beautifulsoup4 to v4.15.0

## [1.4.9] - 2026-05-25

### Changed

- Bumped sqlalchemy to v2.0.50

## [1.4.8] - 2026-05-23

### Changed

- Bumped click to v8.4.1

## [1.4.7] - 2026-05-18

### Changed

- Bumped click to v8.4.0

## [1.4.6] - 2026-05-15

### Changed

- Bumped requests to v2.34.2

## [1.4.5] - 2026-05-14

### Changed

- Bumped requests to v2.34.1

## [1.4.4] - 2026-05-12

### Changed

- Bumped requests to v2.34.0

## [1.4.3] - 2026-05-10

### Added
- GitLab Release is now published automatically on each new tag, with release notes pulled from the matching CHANGELOG section
- Renovate MRs now bump CHANGELOG.md alongside VERSION via the shared bump-version template's BUMP_CHANGELOG option

### Changed
- Source tarballs attached to GitLab Releases now contain only the runnable packages plus install metadata (`LICENSE.rst`, `pyproject.toml`, `VERSION`); tests, CI configs, Dockerfile, and top-level docs are excluded via `.gitattributes`

## [1.4.2] - 2026-03-28

### Changed
- Update to TOML build method
- Add Docker build support
- Upgrade test coverage
- Update dependabot actions configuration
- Bug fixes and tox settings updates

## [1.4.1] - 2024-11-27

### Changed
- Modernity updates
- Add auto approval for test packages
- Dependency updates (sqlalchemy, click, pytz, prettytable, pylint, xmltodict, tox, jsonschema)

## [1.4.0] - 2021-12-20

### Changed
- Simplify clients, move over to pytest
- Fix email handling
- Dependency updates (sqlalchemy, click, beautifulsoup4, prettytable, jsonschema)

## [1.3.0] - 2020-02-24

### Changed
- Modernity updates

## [1.2.2] - 2020-01-04

## [1.2.1] - 2019-07-02

### Added

- AC Transit support in the trip planner client

## [1.2.0] - 2019-05-10
