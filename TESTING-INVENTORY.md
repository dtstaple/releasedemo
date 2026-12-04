# Testing inventory

Collected 2026-12-04. Read-only. No project files were changed.

## What was inspected

| Location | What it is | Revision |
|---|---|---|
| `/home/staple/Desktop/dmeo/releasedemo` (this repo) | Static GitHub Pages poster site: HTML, CSS, images. No application code. | `6832aa8` |
| `/home/staple/Desktop/campsite` | Local clone of the CampSite app (`github.com/davis1244/campsite`) | `dc9453a1`, behind remote |
| Fresh clone of `github.com/davis1244/campsite` in the session scratchpad | Current remote `main` | `1b8ab55c` (2026-08-23), 25 commits |

Remote branches: `main`, `design-system-auth-and-perf`. All findings below are from the remote `main` clone. The local clone shows the same results.

## 1. Test counts

| Item | Result |
|---|---|
| Backend tests (`pytest --collect-only -q`) | none. pytest is not installed in `backend/.venv` (`No module named pytest`) and is not in `backend/requirements.txt`. |
| Backend tests (Django `TestCase`) | none. No `tests.py` or `tests/` in `backend/apps/activities`, `backend/apps/bookings` or `backend/apps/users`. |
| Frontend tests | none. No vitest or jest in `frontend/package.json`, no `*.test.*` or `*.spec.*` files, no vitest or jest config. |
| Per-directory breakdown | none (no tests to break down) |

`frontend/package.json` scripts, verbatim:
```
"dev": "vite",
"build": "tsc && vite build",
"preview": "vite preview"
```

Files with "test" in the name. None of them are test-runner tests: they contain no `def test_`, no `TestCase` and no pytest/unittest import.

| File | What it is |
|---|---|
| `backend/test_graph.py` | Script: "Build the trail graph on stored Cairngorms data and verify connectivity + routing." Prints graph stats. |
| `backend/test_graph2.py` | Script: "Measure the REAL routing capacity of the largest component." |
| `backend/node_connectivity_test.py` | Script: proof of concept that fetches from the Overpass API and runs union-find connectivity in memory. |

The repo's `CLAUDE.md` says, verbatim:
> No automated test suite (no pytest/Django test config). `backend/test_graph.py`, `test_graph2.py`, and `node_connectivity_test.py` are ad-hoc scripts run directly with `python <script>.py` (via `django.setup()`) to sanity-check the trail graph — not part of a test runner.

> No lint or test scripts configured in `package.json`.

## 2. Kinds of test

| Kind | Example |
|---|---|
| Unit test of a single scoring factor | none |
| API/endpoint test | none |
| Test against PostGIS (no mocks) | none (the ad-hoc `test_graph*.py` scripts read the PostGIS DB but assert nothing) |
| Data-integrity test | none |
| Abstract base class / polymorphism test | none (no `ABC` or `abstractmethod` anywhere in `backend/apps`) |
| Snapshot / property-based / parametrised | none |

## 3. Coverage

| Item | Result |
|---|---|
| Coverage number | none measured |
| Config (`pyproject.toml`, `setup.cfg`, `.coveragerc`, `pytest.ini`) | none of these files exist |
| `fail_under` / threshold | none |
| Per-module coverage | none |
| Exclusions | none |

## 4. How long it takes

| Suite | Wall-clock |
|---|---|
| Backend | n/a (no suite) |
| Frontend | n/a (no suite) |
| Parallel execution (pytest-xdist etc.) | none |

## 5. CI/CD pipeline

| Item | Result |
|---|---|
| `.github/workflows/` | does not exist. No workflow files in either repo. |
| Jobs / steps / `needs:` | none |
| Triggers | none |
| CI services | none. The only container definition is `docker-compose.yml` for local dev: `image: postgis/postgis:16-3.4` (service `db`, host port 5433 to container 5432, healthcheck `pg_isready -U postgres -d campsite`). |
| Required checks before merge | none configured in the repo |
| Branch protection on `main` | not checked. `gh` is not installed on this machine (`gh: command not found`), so `gh api repos/:owner/:repo/branches/main/protection` could not run. |
| Deployment | none configured in the app repo. `README.md` roadmap lists `- [ ] Deployment / live demo` (unchecked). This poster site's `README.md` says it is "Served by GitHub Pages from the root of this repo", turned on manually under Settings → Pages. |

Observed merge history: PR #1 and PR #2 (both from `dtstaple/design-system-auth-and-perf`) were merged into `main`.

## 6. Test setup

| Item | Result |
|---|---|
| Fixtures / factories | none (no `conftest.py`, no factory_boy, no fixtures directory) |
| Seeded sample database | `backend/campsite_data.dump`, present in the local clone only (it is not in the remote repo). `CLAUDE.md` describes it as the shared dump, restored with `pg_restore`, as the "fastest path for local dev". Used for development, not by any test runner. |
| Test DB create / teardown | none. The local dev DB is started with `docker compose up -d` and reset with `docker compose down -v` (from comments in `docker-compose.yml`). |

## Figures on the poster site that are not backed by the app repo

These are quoted from this repo's HTML. The app repo as inspected contains nothing that supports them.

| File:line | Text |
|---|---|
| `index.html:62` | `1,565` automated tests |
| `index.html:63` | `94.5%` code coverage |
| `sdlc.html:100` | `94.5%` code coverage |
| `sdlc.html:155` | "1,565 backend tests and 302 frontend tests, at 94.5% coverage. Tests run on every pull request. A branch that fails cannot merge." |
| `sdlc.html:156` | Data-integrity tests: "no campsite in the ocean, no trail of zero length, no public land polygon with broken geometry" |
| `sdlc.html:169` | "The app went to production in Sprint 9 and has been redeployed from the main branch ever since." |
| `sdlc.html:207` | "A pull request now needs a passing test run and a review before it can merge." |
