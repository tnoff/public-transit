# Development

Setup, tests, and linting for working in this repo. User-facing CLI
and API usage live in [README.md](README.md). For architecture and
non-obvious internals see [AGENTS.md](AGENTS.md).

## Setup

```bash
git clone https://github.com/tnoff/public-transit.git
cd public-transit
pip install -e ".[dev]"
```

## Tests

Full suite (pylint + bandit + pytest with 100% coverage gate) across
py313–py315:

```bash
tox
```

Single Python version:

```bash
tox -e py313
```

Tests only:

```bash
pytest tests/
```

One test file or test:

```bash
pytest tests/test_bart.py
pytest tests/test_bart.py::test_station_list
```

Coverage HTML report:

```bash
pytest --cov=transit/ --cov=trip_planner/ --cov-report=html --cov-fail-under=100 tests/
# open htmlcov/index.html
```

## Linting and security

```bash
pylint transit/ trip_planner/
bandit -r transit/
bandit -r trip_planner/
```

Both run inside `tox` and must pass for release. `pytest`'s
`filterwarnings = error` (in `tox.ini`) treats every warning as a
test failure.

## Test fixtures

HTTP is intercepted by `requests_mock`. Fixture payloads live under
`tests/data/` as Python modules exporting a `DATA` constant. To add a
new endpoint test, drop a new module there and import it from the
test file — no live API calls.

## Docker build

```bash
docker build -t public-transit .
```

Built and scanned (not published) in CI via the shared
`tnoff/github-workflows` `docker-build-check.yml`.

## Releasing

The version lives in the `VERSION` file (one line, semver, no `v` prefix). Merging a bump to `main` runs
`.github/workflows/cd.yml`, and only a push that changes `VERSION` is a release: one job folds the changelog fragments into `CHANGELOG.md`, pushes that commit with
`[skip ci]` so it starts no second run, tags it, creates the GitHub release and asks fleet-mirror to mirror the
repo. Every push to `main` is mirrored; a push that does not change `VERSION` does nothing else, so a fragment merged
without a bump waits in `changelog.d/` for the next one. The docs are published in a second job when `docs/`,
`mkdocs.yml`, `catalog-info.yaml` or the root `README.md` (symlinked into `docs/`) changed. The steps
are composite actions from `tnoff/github-workflows`. Renovate PRs from `renovate/dev-*` branches get their bump
and changelog entry automatically. No image or package is published.

## Workflows

Three files in `.github/workflows/`, plus the fleet failure notifier:

- `ci.yml` runs on pull requests. The `CI result` job is the one the branch ruleset requires. Which jobs run
  depends on the files changed: the tests when `transit/`, `trip_planner/`, `tests/`, `pyproject.toml`, `tox.ini`, `.pylintrc*` or
  `.github/` change; the image build when the Dockerfile or the files it copies change; the workflow contracts check
  when `.github/` changes. The secret scan always runs. The lists are in the `changes` job, so a new top-level
  source directory has to be added there.
- `cd.yml` runs on pushes to `main`: release, mirror and docs, and a tox cache re-warm when `pyproject.toml` or `tox.ini` changed.
- `scheduled.yml` runs weekly, and by hand from the Actions tab. The weekly run does Renovate, branch cleanup and
  a full tox run on every interpreter (the coverage report is kept as an artifact for 30 days, and a failure
  alerts like any other). A manual run does Renovate only, unless you tick branch cleanup or set `tox` to `cache`
  (build the environments and save the cache for pull requests) or `full`.
