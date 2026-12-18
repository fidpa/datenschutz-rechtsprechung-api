# Datenschutz-Rechtsprechung API

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.133-009485.svg)
![Status](https://img.shields.io/badge/Status-Alpha-orange.svg)

A crawler and search backend for **data-protection court decisions in the DACH region** (Germany, Austria, Switzerland). *Datenschutz-Rechtsprechung* covers GDPR/DSGVO, BDSG (Germany), DSG/FADP (Switzerland/Austria) and general data-protection rulings. The project collects decisions from public legal databases, converts and structures them, anonymises personal data while preserving legal terminology, and exposes the corpus through a PostgreSQL full-text search API.

> Compliance documentation under [`docs/compliance/`](docs/compliance/) is intentionally kept in German because it tracks DACH statutes verbatim. The bulk-import CLI prints German too; the rest of the project speaks English.

## Where the data comes from

Data-protection case law in the DACH region sits in separate public databases: GDPRhub (a community wiki), OpenLegalData (a German open-data API), and the Austrian RIS. Each has its own format, none shares a schema with the others, and none searches across all three. Researching how courts actually apply Art. 82 GDPR means scraping the sites by hand and re-anonymising the documents on every pass.

This project ingests those sources once, normalises them into a single PostgreSQL schema with a German-language full-text index, runs a two-stage anonymisation pass that keeps legal terms intact, and serves the result over a REST API plus an admin UI. GDPRhub and OpenLegalData have collectors; RIS Austria is in the documented scope ([`docs/compliance/scope.md`](docs/compliance/scope.md)) but has none yet.

No decision text ships with the repository. The corpus is what your own import produces, and the terms of the source databases apply to it, not this project's MIT licence.

## Features

- **Two collectors** in `src/collectors/`: GDPRhub (HTML scraping) and OpenLegalData (API).
- **Rate-limited collection** through the `RateLimiter` in `src/collectors/base.py`: 0.5 requests per second against GDPRhub, 3 against OpenLegalData, set per collector in the source. `robots.txt` handling is part of the compliance *design* in [`docs/compliance/GDPR_COMPLIANCE.md`](docs/compliance/GDPR_COMPLIANCE.md), but no code reads a `robots.txt` yet, see [Known Issues](#known-issues).
- **PDF to text conversion** and German legal-document structure analysis (`src/converters/`, `src/processors/`).
- **Two-stage anonymisation**: spaCy NER (`de_core_news_sm`) as the primary backend, a regex `SimpleGermanLegalAnonymizer` as the fallback, both preserving legal terminology. Each replacement is stored in the `anonymization_mappings` table as an unsalted SHA-256 hash of the original span (`original_hash` in `src/database.py`), which lets the pipeline recognise a repeated name without keeping it. That is a correlation aid, not a security boundary: a short name is within reach of a dictionary attack against the hash. See [`docs/compliance/ANONYMIZATION_BACKENDS.md`](docs/compliance/ANONYMIZATION_BACKENDS.md).
- **PostgreSQL full-text search** over a weighted `tsvector` built with the `german` configuration (`src/database.py`), queried in `src/api/routes/search.py` with filters for source, court, GDPR article and decision date.
- **Two-stage GDPR relevance filter** (`src/filters/two_stage_filter.py`): keyword matching first, context analysis second, scoring each decision so an import can drop the irrelevant bulk.
- **REST API** on FastAPI. The routes live in `src/api/routes/`: search, decisions, stats, export, dashboard, health.
- **Admin web UI** on Flask 3 with flask-login, bcrypt password hashing and CSRF via flask-wtf (`src/web/`).
- **Async task pipeline (scaffolding)**: Celery and Redis wiring for collection and processing jobs (`src/tasks/`), not yet runnable, see [Known Issues](#known-issues).
- **Containerised**: `docker-compose.yml` for local development, `docker-compose.production.yml` for a full stack behind nginx, with every secret read from the environment.

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        G[GDPRhub<br/>HTML scrape]
        O[OpenLegalData<br/>API]
    end
    G --> C[Collectors<br/>src/collectors]
    O --> C
    C --> P[Convert + Structure<br/>src/converters, src/processors]
    P --> A[Anonymise<br/>spaCy + regex fallback]
    A --> DB[(PostgreSQL<br/>German FTS)]
    DB --> API[FastAPI REST<br/>src/api]
    DB --> UI[Flask Admin UI<br/>src/web]
    Q[Celery + Redis] -. orchestrates .- C
    Q -. orchestrates .- P
```

## Quickstart

The fastest verifiable path needs Python 3.10 to 3.12 and no external services. `pytest` runs a **curated unit subset** on in-memory SQLite that is green on a fresh checkout; integration tests and a set of older drifted tests are excluded, each with a visible reason, see [`tests/README.md`](tests/README.md). Coverage is reported but not asserted.

```bash
git clone https://github.com/fidpa/datenschutz-rechtsprechung-api.git
cd datenschutz-rechtsprechung-api
pip install -r requirements.txt
python -m spacy download de_core_news_sm   # optional, the regex fallback works without it

python examples/walking_skeleton.py        # offline pipeline smoke test
pytest -v --cov=src                        # curated unit suite
```

Anything beyond that needs Docker. The dev compose file gates its heavier services behind profiles, so the plain `up` starts a database and a cache and nothing else:

```bash
cp .env.example .env      # edit values, never commit .env
docker compose up -d      # postgres + redis only
python scripts/init_db.py # create the schema

docker compose --profile production up -d   # adds api, celery worker, celery beat
# API: http://localhost:8000
```

The admin UI has no service in `docker-compose.yml`. It comes with the full production stack (`docker-compose.production.yml`, bound to `127.0.0.1:5001` behind nginx) or from `scripts/start_web_prod.sh`, which serves it on port 5001 through waitress. Read [Known Issues](#known-issues) before either.

Full setup: [`docs/quickstart/`](docs/quickstart/). Database schema: [`docs/architecture/database.md`](docs/architecture/database.md).

> **Security on first run:** the seeded admin login (`admin@admin.com` / `admin`, see `docs/quickstart/QUICK_START.md`) exists to bootstrap a local instance. Change it before the instance is reachable by anyone else. The passwords in `docker-compose.yml` and `docker-compose.test.yml` are local-development defaults; `docker-compose.production.yml` reads every secret from the environment. Details in [SECURITY.md](SECURITY.md).

## Configuration

`.env.example` is the operator-facing surface for a local run, read by the compose files and the shell scripts. A production deployment has a second, much wider template: `.env.production.template` carries 62 variables for the stack in `docker-compose.production.yml` (pool sizes, gunicorn tuning, backup retention, per-source rate limits), and `scripts/security/generate_secrets.sh` fills its secrets. The table below covers `.env.example`; application defaults beyond both files live in `src/config.py` and are overridable by environment variable.

| Variable | Required | Description |
|---|---|---|
| `POSTGRES_DB` | yes | Database name. Example value `datenschutz_rechtsprechung_api`. |
| `POSTGRES_USER` | yes | Database user. Example value `dsr_user`. |
| `POSTGRES_PASSWORD` | yes | Database password. No default worth keeping. |
| `REDIS_PASSWORD` | yes for production | Redis password. The dev compose runs Redis without one. |
| `API_SECRET_KEY` | yes for production | FastAPI signing secret. |
| `FLASK_SECRET_KEY` | yes | Flask session secret, read in `src/web/app.py`. |
| `JWT_SECRET_KEY` | yes for production | Signing key for the API tokens. |
| `LOG_LEVEL` | no | Log level, default `INFO` (`src/logging/core/config.py`). |
| `SENTRY_DSN` | no | Sentry endpoint, empty means no error reporting. |
| `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_USE_TLS` | no | SMTP for the admin password reset (`src/web/services/email_service.py`). Without them the reset mail cannot be sent. |
| `DOMAIN` | no | Hostname the TLS expiry check in `scripts/health-monitor.sh` probes. |
| `LETSENCRYPT_EMAIL`, `PROMETHEUS_ENABLED`, `GRAFANA_ENABLED` | no | Placeholders. No code in this repository reads them yet. |

## Bulk import CLI

Importing an OpenLegalData dump does not go through the API. It runs as a Click CLI, whose output is German:

```
$ python -m src.cli.commands --help
Usage: python -m src.cli.commands [OPTIONS] COMMAND [ARGS]...

  DSGVO-Gerichtsentscheidungs-Import Tool.

Options:
  --help  Show this message and exit.

Commands:
  analyze-scores        Analysiert DSGVO-Relevanz-Score-Verteilung in...
  download              Zeigt Download-Anweisungen für OpenLegalData Dumps.
  examples              Zeigt detaillierte Verwendungsbeispiele.
  import-openlegaldata  Importiert DSGVO-relevante Entscheidungen aus...
```

```
$ python -m src.cli.commands import-openlegaldata --help
Usage: python -m src.cli.commands import-openlegaldata [OPTIONS]

  Importiert DSGVO-relevante Entscheidungen aus OpenLegalData Dumps.

  Beispiele:
    # Schnellstart mit 500 Dokumenten
    python -m src.cli.commands import-openlegaldata --input cases.json --limit 500

    # Dry-Run zum Testen   python -m src.cli.commands import-openlegaldata
    --input cases.json --dry-run --limit 100

    # Resume nach Unterbrechung   python -m src.cli.commands import-
    openlegaldata --input cases.json --resume

Options:
  -i, --input PATH             Pfad zur JSON/JSONL-Dump-Datei (unterstützt
                               .gz)  [required]
  -l, --limit INTEGER          Maximale Anzahl zu importierender Dokumente (0
                               = unbegrenzt)
  -o, --offset INTEGER         Anzahl der zu überspringenden Dokumente
  --filter-gdpr / --no-filter  Nur DSGVO-relevante Entscheidungen importieren
  -s, --min-score INTEGER      Minimaler Relevanz-Score (0-50)
  --resume / --no-resume       Von letzter Position fortsetzen
  --resume-file PATH           Pfad zur Resume-State-Datei
  --dry-run                    Simulation ohne Datenbank-Änderungen
  --batch-size INTEGER         Anzahl Dokumente pro Batch
  -v, --verbose                Detaillierte Debug-Ausgabe
  --help                       Show this message and exit.
```

`python -m src.cli.commands examples` prints worked invocations, `download` explains where the dumps come from,
and `analyze-scores` reports how the relevance scores are distributed in a dump before you import it.

Both help texts are reproduced as the program prints them. What is left out is one line: the logging
setup writes a JSON record to stdout ahead of every invocation, so the help output is never the first
thing on the terminal.

## Tech Stack

| Layer | Technology |
|-------|------------|
| API | FastAPI 0.133, Pydantic 2.7, uvicorn |
| Web UI | Flask 3, flask-login, flask-wtf, waitress |
| Persistence | PostgreSQL via SQLAlchemy 2.0 (async, asyncpg), Alembic |
| Tasks | Celery 5.3 + Redis |
| NLP | spaCy 3.7 (German model), numpy pinned below 2.0 for the thinc ABI |
| HTTP | httpx |
| Runtime | Python 3.10 to 3.12, Docker images on `python:3.11-slim` |

Exact pins: [`requirements.txt`](requirements.txt).

## Compliance Note

The crawler is meant to operate under the **text-and-data-mining exception of §60d UrhG** (German Copyright Act) and touches only **publicly available** court decisions. It rate-limits its requests (implemented, see Features) and anonymises personal data before storage and before any API exposure. `robots.txt` compliance is part of the documented design but no code reads one yet, see [Known Issues](#known-issues).

The legal reasoning is documented in German in [`docs/compliance/GDPR_COMPLIANCE.md`](docs/compliance/GDPR_COMPLIANCE.md) and [`docs/compliance/scope.md`](docs/compliance/scope.md). It is this project's own compliance design and **not legal advice**. Verify it against your jurisdiction and your use case before you run a crawler, and check what the source databases permit.

## What this is not

- **Not an anonymisation guarantee.** spaCy NER misses entities, the regex fallback misses more. Read a sample of the output before you treat a corpus as anonymised.
- **Not a hosted service.** There is no public instance, no API key issuance and no uptime commitment. Everything here assumes you run it yourself.
- **Not multi-tenant.** The admin UI knows accounts, not tenants; the schema has no owner column separating one operator's corpus from another's.
- **Not production-ready.** See Known Issues: the task pipeline does not start, and the container path is spot-checked rather than validated.
- **Not a legal research product.** It searches text and metadata. Ranking a decision's authority, tracking its procedural history or citing it correctly stays with the reader.

## Known Issues

- **robots.txt is not enforced in code.** Rate limiting is implemented (`src/collectors/base.py`); robots.txt handling exists only as design in `docs/compliance/`. Do not rely on automatic robots.txt compliance yet.
- **The Celery task pipeline (`src/tasks/`) is scaffolding, not yet runnable.** `src/tasks/crawler_tasks.py` instantiates its task objects at import time, so `celery -A src.tasks worker` does not start cleanly. The collectors, processors and FTS layer it would orchestrate do work and are exercised by the unit suite and `examples/walking_skeleton.py`.
- **The container path is spot-checked, not validated end to end.** The dev compose starts `postgres` and `redis`, the documented local-dev path. The `production` profile builds `docker/Dockerfile` but has not been run end to end on a fresh host. The pytest path above is the verifiable Quickstart.

## Project Status

Alpha. A single-developer project, made public as an engineering showcase.

- A reference import in **August 2025** is documented at roughly **1,200 decisions** (GDPRhub and OpenLegalData). The figure comes from internal project notes and was not re-measured for this release. Treat it as a historical snapshot, not a promise about your run.
- Coverage figures in older internal notes contradict each other (>80 %, ~85 %, 93 %) and are therefore not repeated here. `pytest --cov=src` measures your checkout.

## License

[MIT](LICENSE) (c) 2026 Marc Allgeier

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Please report vulnerabilities privately through a GitHub Security Advisory rather than a public issue.
