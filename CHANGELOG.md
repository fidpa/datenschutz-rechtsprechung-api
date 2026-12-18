# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.5] - 2026-12-19

### Security

- **Five pinned dependencies move to releases without a known vulnerability of
  CVSS 7.0 or higher.** `requirements.txt` now pins `waitress==3.0.1` (was 3.0.0,
  CVSS 9.3), `fastapi==0.133.1` (was 0.104.1, 7.5), `pypdf==6.21.4` (was 3.17.0,
  8.7), `lxml==6.1.0` (was 4.9.3, 7.5) and `pdfplumber==0.11.9` (was 0.10.3). The
  scores are those the maintenance scan reported on 2026-12-19. `fastapi` 0.133.1
  pulls in `starlette` 1.x (CVSS 8.7), and `pdfplumber` 0.11.9 raises `pdfminer.six`
  to 20251230 (8.6), so both transitive packages are fixed through these pins.
- **Four transitive packages get a lower bound** at the first release without such
  a vulnerability: `anyio>=4.14.2` (9.3), `certifi>=2026.10.18` (9.1),
  `setuptools>=78.1.1` (8.8) and `virtualenv>=21.14.9` (8.8). They are bounds, not
  pins: nothing in this repository requires an exact version of them.
  `src/web/requirements.txt` gets `waitress==3.0.1` and the bounds for `anyio` and
  `certifi`. `scripts/start_web_prod.sh` names `waitress==3.0.1` in its install
  hint.

### Changed

- **`pypdf` and `lxml` each jump a major version** (3 to 6, 4 to 6), and `fastapi`
  moves from 0.104 to 0.133 with `starlette` from 0.27 to 1.x. The code in
  `src/processors/pdf_extractor.py` and the HTML parsing through BeautifulSoup
  needed no change. A side-by-side run of `pypdf` 3.17.0 and 6.21.4 on three PDFs
  (19 pages of specification, 10 pages of German text with a table, and the same
  file encrypted) returned the same page counts and the same text, apart from
  leading blanks and list bullets. `lxml` 6.1.0 parsed a sample HTML document
  through `BeautifulSoup(..., "lxml")` identically to 4.9.3. Neither probe
  covers decisions from a real crawl.
- **`starlette` 1.x warns that `httpx` is deprecated in its test client.** The
  warning appears in the test run and does not fail it.
- **The README names FastAPI 0.133** in the badge and in the Tech Stack table,
  matching the new pin.

### Notes

- **Two findings of CVSS 7.0 or higher stay open.** `black==23.11.0` (9.8) is a
  development tool and does not run in the service; its fixed release 26.10.1
  reformats 50 of 151 files and conflicts with `required-version = "23"` in
  `pyproject.toml`. `pillow` (9.8) arrives through `pdfplumber`; its fixed release
  13.0.0 requires Python 3.11 or newer, while this project supports 3.10, so an
  install on 3.10 still resolves to a vulnerable `pillow`. Installs on 3.11 and
  newer resolve to 13.0.0 without a pin.
- **Checked on Python 3.12 only before the push**: 136 tests passed and 34 were
  skipped, `black --check .` and `flake8 .` were clean, and `pip check` reported
  no conflict. Python 3.10 and 3.11 are covered by the CI matrix.

## [0.1.4] - 2026-08-29

### Changed

- **The README now says what the container path actually starts.** The Quickstart
  promised an API on port 8000 and an admin UI on port 5001 after a plain
  `docker compose up -d`. In `docker-compose.yml` the `api`, `celery-worker` and
  `celery-beat` services sit behind the `production` profile and there is no web
  service at all, so the plain `up` brings up `postgres` and `redis` and nothing
  else. The block now shows the profile flag, names `scripts/init_db.py`, and
  points at `docker-compose.production.yml` and `scripts/start_web_prod.sh` for
  the admin UI.
- **The anonymisation mapping is a hash, not a ciphertext.** The Features entry
  claimed the mapping was encrypted. `anonymization_mappings.original_hash`
  (`src/database.py`) holds an unsalted SHA-256 written in
  `src/processors/anonymizer.py`; the entry now says so and adds the limit that
  follows from it, that a short name is reachable by a dictionary attack.
- **`src/filters/` is the GDPR relevance filter, not a search filter.** It was
  listed as part of the full-text search. The search filters live in
  `src/api/routes/search.py` (source, court, GDPR article, date), and
  `src/filters/two_stage_filter.py` now has its own entry.
- **Rate limiting names its numbers**: 0.5 requests per second against GDPRhub,
  3 against OpenLegalData, both set at the call site in the collectors.
- **Corrected version and runtime facts**: Pydantic is 2.7, not 2.5; the Python
  badge says 3.10+, matching `requires-python` in `pyproject.toml` and the
  Quickstart, instead of 3.11+. The endpoint count was dropped in favour of the
  route modules that can be listed.
- **Added a Configuration section** covering the 18 variables of `.env.example`,
  each with the file that reads it. `LETSENCRYPT_EMAIL`, `PROMETHEUS_ENABLED` and
  `GRAFANA_ENABLED` are marked as placeholders because no code in the repository
  reads them.
- **The Configuration section names both example files.** `.env.example` covers a
  local run; `.env.production.template` carries 62 variables for the production
  stack and is filled by `scripts/security/generate_secrets.sh`. The README
  mentioned neither before.
- **Added a CLI section** for `python -m src.cli.commands`, with both help texts
  reproduced as the program prints them, and the note that a JSON log line
  precedes them on stdout.
- **Added "What this is not"**: no anonymisation guarantee, no hosted service, no
  multi-tenancy, not production-ready, not a legal research product. The note
  that no decision text ships with the repository, and that the source databases'
  terms govern an imported corpus, moved up next to the sources.
- **The prose is plain ASCII again** except for the section sign in the statutory
  citation and the German help output, and the "The Problem" heading gave way to
  a section named after its subject.

## [0.1.3] - 2026-08-28

### Changed

- **The older sections now say what their tags actually contain.** Every claim in
  the `[0.1.0]`, `[0.1.1]` and `[0.1.2]` sections was checked against the tree of
  the tag it describes, and corrected where the code contradicted it; the
  corrections are listed below. Every measured figure, path and identifier that
  held up is unchanged.
- **Each entry now leads with what changes for an operator**, with the cause in
  the paragraph below it, and each entry about code names a file, class or
  configuration key. The `[0.1.0]` feature list carried neither.
- **The file is plain ASCII.** Em dashes were replaced by the punctuation or the
  word they stood in for. One exception is deliberate: the section sign in
  `§60d UrhG` is part of the statutory citation, and translating it would make
  the citation something else.
- **`[0.1.0]` is dated 2026-05-19**, the day of its commit and tag. It carried
  2026-05-18, the day of the rename that preceded it.
- **The release bodies on GitHub are the sections below, verbatim.** The `v0.1.0`
  body was a German text written by hand rather than cut from its section, and
  the release titles repeated the version number that the release list already
  shows.

### Fixed

- **`[0.1.1]` no longer claims that the project version is read from one place
  everywhere.** `pyproject.toml` is the single source and `src/_version.py` its
  only reader for the FastAPI application object, `src/logging/` and
  `scripts/claude_analysis/`, which is what that release changed. Seven literal
  `"1.0.0"` strings remain in the tree, six of them in payloads the service
  returns: `src/api/main.py` (the `/` and `/health` responses),
  `src/api/routes/health.py`, `src/api/routes/stats.py`, the Flask `/health`
  route in `src/web/app.py`, and the `APP_VERSION` default in
  `src/web/blueprints/system.py`. The seventh is the `ASSET_VERSION` default
  that `src/web/app.py` injects into templates.
- **`[0.1.2]` no longer says the scripts run directly `again`.** The 19 files it
  lists were mode `644` from the first public commit; nothing was restored.
- **`[0.1.2]` no longer implies that every operational script under `scripts/`
  was covered.** Three shell scripts with a shebang keep mode `644` in `v0.1.2`:
  `scripts/restore-system.sh`, `scripts/cron/claude_daily_analysis.sh` and
  `scripts/cron/setup_claude_cron.sh`.
- **`[0.1.1]` no longer says that `flake8` gates the whole tree `again`.** The
  `.flake8` shipped with `v0.1.0` documented that only `src` was linted and
  waived nothing for `tests/` and `scripts/`, so `flake8 .` had never passed.
- **`[0.1.1]` no longer says the suite runs on current Python 3.12 `again`.**
  `requirements.txt` pinned `pydantic==2.5.0` at `v0.1.0`, which is below the
  first version carrying the `ForwardRef._evaluate()` fix, so the suite had never
  collected on 3.12.4 or later.
- **`[0.1.0]` points at the code that performs full-text search.** It attributed
  German full-text search to `src/filters/`; `src/filters/two_stage_filter.py`
  scores GDPR relevance by keyword and context and imports no spaCy. Search lives
  in `src/database.py` and `src/api/routes/search.py`, and the two-stage
  anonymisation in `src/processors/anonymizer.py`.
- **`[0.1.0]` states the limit of the Celery pipeline**, as `README.md` does. The
  section listed it as a delivered feature; `src/tasks/crawler_tasks.py`
  instantiates its task objects at import time, so `celery -A src.tasks worker`
  does not start cleanly.

## [0.1.2] - 2026-08-11

### Fixed

- **19 shell scripts under `scripts/` can be run directly.** `./scripts/foo.sh`
  had failed with `Permission denied` for `scripts/backup-system.sh`,
  `scripts/backup/*.sh`, `scripts/security/generate_secrets.sh`,
  `scripts/setup-*.sh`, `scripts/start*.sh`, `scripts/test-production.sh` and the
  other operational scripts of that set, which carried mode `644` although their
  shebang and content were correct. The 19 files are now mode `755`; no script
  content changed.

## [0.1.1] - 2026-08-08

A maintenance release with no functional changes to the crawler, the API or the
anonymisation pipeline. It repairs the parts of the project that were supposed
to catch mistakes and did not: the CI had failed on every run since the initial
release, and the version the software reported about itself was invented.

### Fixed

- **`/docs`, `/openapi.json` and every log event now carry the project version.**
  Four places held a version and three of them were wrong: the FastAPI
  application object advertised `1.0.0`, and `src/logging/` plus
  `scripts/claude_analysis/` carried `12.1.0`, a number that never corresponded
  to a release and that was stamped onto every log event. A new `src/_version.py`
  reads `pyproject.toml` (falling back to installed distribution metadata), and
  those three call sites import `PROJECT_VERSION` from it. Seven literal
  `"1.0.0"` strings elsewhere in `src/api/` and `src/web/` are untouched by this
  release.
- **`scripts/apply_staging_migration.py` and the asset test no longer raise
  `NameError` at runtime.** `apply_staging_migration.py` used `json` and `text`
  without importing them, on paths that run outside `--dry-run`, and
  `tests/integration/ui/test_assets.py` used `json` without importing it.
- **`flake8` gates `tests/` and `scripts/` as well as `src/`.** `ci.yml` runs
  `flake8 .`, but `.flake8` documented that only `src` was linted and carried no
  waivers for the rest, so the job had failed on every run since the initial
  release, which is why the three undefined names above went unnoticed.
  Housekeeping codes (`F401`, `F841`) are now waived per directory for `tests/`
  and `scripts/`, keeping correctness checks such as `F821` active everywhere.
- Removed a redefined `Path` import in three `scripts/admin.py` subcommands and a
  duplicate `structlog` import in `scripts/setup_fulltext_search.py`.
- Replaced `!= None` with `.is_not(None)` in a SQLAlchemy filter
  (`tests/integration/test_real_import.py`).
- **The test suite collects on Python 3.12.4 and later.** Python 3.12.4 made
  `recursive_guard` a keyword-only argument of `ForwardRef._evaluate()`, but the
  `pydantic.v1` compatibility shim, which spaCy reaches through thinc, still
  called it positionally up to pydantic 2.7.0. On the CI runner (3.12.13) that
  aborted collection of `tests/test_anonymizer.py` and took the whole `test` job
  with it; on a 3.12.3 workstation the same tree passed. `pydantic` is now
  pinned to `2.7.4`, the first release carrying the fix.
- **The admin CLI starts from a clean install.** `scripts/admin.py` imports
  `rich`, but no requirements file listed it, so following the documented setup
  and running the tool produced a `ModuleNotFoundError`. No test imports that
  module, which is why CI never noticed. `rich==13.7.1` is now pinned.

### Changed

- **`black` is pinned to major version 23 via `required-version`** in
  `pyproject.toml`, matching `requirements.txt` and CI. A newer `black` now stops
  with an error instead of silently reformatting: 26.3.1 wanted to reformat 50
  files in a tree that 23.11.0 considers clean.
- `.gitignore` now covers `.claude/`.

### Security

- **The five MD5 call sites are marked `usedforsecurity=False`.** They compute
  fallback identifiers, duplicate-detection fingerprints, a resume file
  fingerprint and cache keys, none of them a security digest. The annotation
  says so in code rather than in a comment nobody reads, and clears bandit's
  five `B324` HIGH findings (`src/collectors/base.py`,
  `src/importers/swiss_datasets.py`, `src/processors/deduplicator.py`,
  `src/processors/resume_manager.py`, `src/utils/cache.py`). No hashing
  behaviour changes.

## [0.1.0] - 2026-05-19

### Added

- **Initial public release as an engineering showcase.** Alpha, with the limits
  named in `README.md` § Known Issues rather than in a footnote.
- **Case law arrives from two sources through one interface.** GDPRhub is scraped
  from HTML and OpenLegalData read through its API (`src/collectors/`), both
  throttled by `RateLimiter` in `src/collectors/base.py`. robots.txt enforcement
  is designed in `docs/compliance/` but not implemented in code, so it cannot be
  relied on yet.
- **Court PDFs become structured text.** Conversion and German legal document
  structure analysis run in `src/converters/` and `src/processors/`.
- **Personal names are removed while legal terminology survives.**
  `src/processors/anonymizer.py` runs spaCy NER first and falls back to the regex
  `SimpleGermanLegalAnonymizer` when the model is unavailable, so a missing spaCy
  installation degrades the result instead of stopping the run.
- **GDPR relevance is scored in two passes.**
  `GDPRTwoStageFilter` in `src/filters/two_stage_filter.py` matches keywords for
  breadth and then analyses context for precision, without a spaCy dependency.
  It is applied by `scripts/apply_staging_migration.py`; the collectors write
  through `BaseCollector.save_decision()` without consulting it.
- **The corpus is searchable in German and filterable by structure.**
  `src/database.py` and `src/api/routes/search.py` combine a German full-text
  index with filters for court, date and GDPR article.
- **A REST API exposes the corpus**, roughly 28 endpoints under `src/api/`.
- **An admin web UI ships with the service**: Flask 3 with flask-login (bcrypt)
  and CSRF protection (`src/web/`).
- **Asynchronous orchestration is wired but not runnable.** `src/tasks/`
  configures Celery and Redis for collection and processing jobs;
  `src/tasks/crawler_tasks.py` instantiates its task objects at import time, so
  `celery -A src.tasks worker` does not start cleanly. The collectors,
  processors and search layer it would orchestrate do work.
- **Local and production Docker Compose setups.** The production file reads every
  secret through `${ENV}` interpolation and carries none itself.
- **Compliance documentation, in German**, under `docs/compliance/`, covering
  §60d UrhG text and data mining, project scope and the anonymisation backends.
- **Showcase project files**: LICENSE (MIT), README, CONTRIBUTING,
  CODE_OF_CONDUCT, SECURITY and the CI workflow.

### Notes
- This is the first public version; no prior public history is reconstructed.
- Quantitative figures from internal pre-release notes (decision counts, test coverage) are intentionally **not** carried into this changelog because they were not re-verified for public release.
