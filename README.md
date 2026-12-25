# Lab Equipment Tracker

[![CI/CD](https://github.com/Nomi2Nomi/lab-equipment-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/Nomi2Nomi/lab-equipment-tracker/actions/workflows/ci.yml)

A REST API and web page for tracking laboratory equipment: who took which item, when, and when it was returned. Academic DevOps project, covering the path from code and tests to deployment, backups and monitoring.

![Web interface](docs/figures/app_interface.png)

The interface, code comments and script output are in Russian.

## Tech stack

Python 3.12, FastAPI, PostgreSQL 16, Docker Compose, pytest, ruff, GitHub Actions, Bash

## Quick start

You need Docker with Docker Compose.

```bash
cp .env.example .env     # then set your own DB_PASSWORD
./scripts/manage.sh up
```

- Web page: http://localhost:8090
- API documentation: http://localhost:8090/docs

## Architecture

| Service | Image | Purpose | Port |
|---|---|---|---|
| `app` | built from `Dockerfile` | FastAPI application, runs as a non-root user | 8090 → 8000 |
| `db` | `postgres:16-alpine` | data storage | internal network only |

Data is kept in the `pgdata` volume, so it survives container removal. The HTTP layer (`app/main.py`) is separate from the business rules (`app/service.py`), so the rules can be tested without starting a server.

## Business rules

1. An inventory number is unique.
2. Only equipment with the "available" status can be issued.
3. Equipment that is written off or under maintenance cannot be issued.
4. An item cannot be issued twice, or returned if it was not issued.
5. Issuing sets the status to "in use"; returning sets it back to "available".
6. An item has at most one open usage record.

## Testing and CI/CD

The 20 tests in `tests/test_accounting.py` check these rules against a real PostgreSQL database.

Every push to `main` and every pull request runs three stages, each only if the previous one passed:

1. **lint**: code style check with ruff
2. **test**: pytest with a PostgreSQL service container
3. **build**: Docker image build, non-root check, full system start, API smoke test, backup and restore check

To run the tests locally:

```bash
./scripts/manage.sh build-test-image
./scripts/manage.sh test
```

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | application health |
| GET | `/api/db-health` | database availability |
| GET | `/api/stats` | totals by status |
| GET, POST | `/api/equipment` | list or add equipment |
| GET | `/api/equipment/{id}` | one item |
| PUT | `/api/equipment/{id}/status` | change status |
| POST | `/api/equipment/{id}/issue` | issue an item |
| POST | `/api/equipment/{id}/return` | return an item |
| GET | `/api/history` | usage history |
| GET, POST | `/api/persons` | list or add responsible people |

## Operations scripts

| Command | What it does |
|---|---|
| `./scripts/manage.sh up`, `down`, `logs`, `stats` | manage the system |
| `./scripts/manage.sh fail-demo` | simulate a database failure and recovery |
| `./scripts/backup.sh` | create a backup, with 30-day rotation |
| `./scripts/restore.sh` | restore into a separate database |
| `./scripts/verify_restore.sh` | compare the restored data by MD5 |
| `./scripts/monitor.sh` | report on containers, resources and logs |
| `./scripts/security_check.sh` | run basic security checks |

The full project report (in Russian) is in [`docs/`](docs/).
