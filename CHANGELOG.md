# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Django 6.1 (was 5.2); dependencies and uv upgraded.
- Minimum Python is 3.12 again; Docker, CI and `.python-version` use 3.15.3.

## [1.0.2] - 2026-12-08

### Changed

- Python 3.15 required, dependencies upgraded, CI runs on pull requests to main.

## [1.0.1] - 2026-11-25

### Changed
- Relicensed from MIT to the GNU Affero General Public License v3.0 only (`AGPL-3.0-only`). Releases up to and
  including 1.0.0 remain available under the MIT license.
- CI runs the tests through the reusable workflows in `CtrlAltDevelop/ci-workflows`, and GitHub Pages deploys after a
  merged pull request.

### Added
- README badges for CI, Pages deployment, license, stack, live demo and last commit.
- `AGENTS.md` with the project instructions for contributors and AI agents.

## [1.0.0] - 2026-11-25

First stable release. Everything under 0.1.0 plus the following.

### Added
- Docker support: `Dockerfile` and `compose.yaml` that run the web server and the check worker as two containers
  sharing one data volume, with a health check and a non-root user.
- `Makefile` with shortcuts for development (`make run`, `make worker`, `make test`, ...) and Docker
  (`make up`, `make down`, `make logs`, ...).
- `SECURITY.md` with the vulnerability reporting process and a hardening checklist.
- `.env.example` and `make env`, which creates `.env` with a generated `SECRET_KEY`.
- WhiteNoise, so static files (the admin theme) are served without a separate web server.

- Production-like stack in `compose.production.yaml`: PostgreSQL, web, worker and a Caddy reverse proxy with
  automatic HTTPS. `make prod-up`, `prod-down`, `prod-logs`, `prod-seed`, ... manage it.
- PostgreSQL support (`POSTGRES_HOST` and friends) and an `HTTPS=1` mode for running behind a TLS proxy.
- `manage.py seed_realistic`: demo services plus 30 days of realistic history with outages, flaky services and
  four that are really failing. Only demo services are touched.
- Project site on GitHub Pages (`docs/index.html`) with a Three.js hero, feature overview, screenshots and a quick
  start: <https://ctrlaltdevelop.github.io/uptime-monitor/>.
- Static live demo (`docs/demo/`): the real status page reading a seeded `/api/status` snapshot. Rebuild it with
  `make demo-site` (`scripts/build_demo.sh`).
- GitHub Actions: CI runs `make check` and `make test` on pull requests into `main`; the Pages workflow deploys
  `docs/` only from `main`.

### Fixed
- The container health check now sends a valid `Host` header, so `web` becomes healthy when `ALLOWED_HOSTS` lists
  only a real domain (previously Django answered 400 and the stack never came up).

### Changed
- The public status page is responsive: below 700 px it becomes a normal scrolling, one-column page. The
  full-screen TV layout is unchanged.
- Dependencies are managed with [uv](https://docs.astral.sh/uv/): `pyproject.toml` and `uv.lock` replace
  `requirements.txt`.

## [0.1.0] - 2026-11-08

### Added
- Services and categories managed in the Django admin.
- 11 check types: ping, TCP, HTTP, HTTP keyword, DNS, SSL certificate expiry, SSH, SMTP, Redis, PostgreSQL and
  MySQL/MariaDB.
- Background worker (`manage.py run_checks`) with per-service interval and timeout, parallel checks and automatic
  pruning of old results (`RESULT_RETENTION_DAYS`).
- Public status page at `/`: glass-style grid that scales to the screen (TV friendly), problems first, 30-day
  history bars, auto refresh and full-screen on double-click.
- Public JSON API at `/api/status` that never exposes targets, ports or error details, cached for 15 seconds.
- Unfold admin with a custom glass theme, a dashboard with live counters and recent failures, and status badges.
- `manage.py seed_demo`, which creates 50 demo services that monitor well-known public hosts.
- Test suite covering every protocol check, validation rules, the worker cycle, the seed command and the public API.
- MIT license.
