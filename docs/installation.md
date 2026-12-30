# Installation and runtime prerequisites

## Local Compose demo

The README documents the repository's `docker-compose.yml` stack:

- Docker Engine/Desktop and Docker Compose v2.
- PostgreSQL 15.
- PostGIS 3.5.
- pgRouting 3.7.3.
- `psql` client (the Compose database image supplies it); pytest is optional for Python validation tests.

Inspect `docker-compose.yml` before startup. Confirm image tags, service/volume names, loopback port binding, and demo credentials. The README says credentials are stored in the Compose file; treat these strictly as disposable local-demo credentials and do not reuse them.

```bash
docker --version
docker compose version
docker compose up -d
psql -h 127.0.0.1 -U gis -d gis -f examples/01-dijkstra/run.sql
```

The SQL examples create synthetic network data in the target database. Use only the local disposable Compose database, not a shared PostgreSQL instance. Python validation tests require pytest:

```bash
python -m pip install pytest
python -m pytest -q
```

## Cleanup

Inspect the Compose project and volume before any teardown. Do not run `docker compose down -v` unless you have confirmed the exact disposable project and intend to delete its database volume. No destructive cleanup is included in the installation commands above.

**Status: README describes a versioned local database demo; this audit did not start the services or execute SQL.**
