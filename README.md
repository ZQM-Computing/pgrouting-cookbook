# pgRouting Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![GitHub](https://img.shields.io/github/stars/ZQM-Computing/pgrouting-cookbook?style=social)
[![CI](https://github.com/ZQM-Computing/pgrouting-cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/ZQM-Computing/pgrouting-cookbook/actions/workflows/ci.yml)

## Purpose and scope

A **pgRouting and PostGIS network-analysis cookbook** for shortest paths, driving-distance areas, isochrones, turn restrictions, and routing-cost models. Deterministic synthetic networks exercise the documented SQL with PostgreSQL, PostGIS, and pgRouting in CI. The examples support GIS analysts and spatial database developers; calculated routes are graph results, not proof of real-world safety, legal access, current conditions, or accessibility.

## GIS consulting

These patterns come from real client work. Alex Zelenski — a GIS consultant in New Smyrna Beach, Florida, operating as ZQM Computing — offers PostGIS/QGIS development, spatial ETL, parcel wetland and flood screening, and workflow QA for engineering and environmental teams in Volusia County and beyond. Learn more: [GIS consulting in New Smyrna Beach](https://zqmlabs.com/computing/gis-consulting-new-smyrna-beach/).

### Who this is for

GIS analysts, logistics planners, and developers evaluating network analysis in PostGIS. pgRouting provides graph algorithms over prepared network data; these examples demonstrate representative query patterns on synthetic networks.

## Status

**Status:** Active, public.

**What this repository is:** pgRouting patterns for PostGIS network analysis — shortest path, driving distance, isochrones, turn restrictions, and traffic-aware routing, all on synthetic data.

**What it contributes:** Part of the ZQM Computing public geospatial portfolio — reproducible pattern and reference repositories that document geospatial engineering practice across the stack. This repository is a reusable pattern library: example SQL and runbooks that practitioners can review and adapt to their own networks, data, and operational constraints. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification. This repository is standalone — no other repository or deployment depends on it.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Docker and Docker Compose (recommended — the repo ships a `docker-compose.yml` with PostgreSQL 15, PostGIS 3.5, and pgRouting 3.7.3), or
- Your own PostgreSQL 15+ with PostGIS 3.5+ and pgRouting 3.7+
- `psql` client

No package to install — the examples are SQL files run against the database in Docker (see Quickstart). The Python validation suite only needs pytest:

```bash
pip install pytest
pytest
```

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

## Quickstart

```bash
# Start the database (credentials are in docker-compose.yml)
docker compose up -d

# Run the Dijkstra example against it
psql -h localhost -U gis -d gis -f examples/01-dijkstra/run.sql
```

Each example is a single self-contained `run.sql`: it builds a small synthetic network, runs the pgRouting function, and prints the result. Point `psql` at any example directory's `run.sql` to try it.

## Examples / Patterns

### Usage

Each pattern is a self-contained, runnable example. Start from the
[Quickstart](#quickstart), then open any entry in the [Patterns](#patterns)
list and run it end to end. Copy the pattern into your own project and
swap in your data — the patterns are reference implementations, not a
package to install.

### Patterns

| # | Example | What it demonstrates |
| --- | --------- | ---------------------- |
| 01 | `01-dijkstra` | Shortest path by cost with `pgr_dijkstra` on a synthetic grid network |
| 02 | `02-astar` | Heuristic shortest path with `pgr_aStar` (Euclidean distance heuristic) |
| 03 | `03-tsp` | Traveling Salesman: visit all nodes and return with minimum cost |
| 04 | `04-driving-distance` | Cost matrix from one origin to all reachable nodes (`pgr_drivingDistance`) |
| 05 | `05-isochrones` | Cost-budget reachability plus an approximate convex-hull envelope (not a network-distance polygon) |
| 06 | `06-network-prep` | Preparing raw line data: source/target columns and `pgr_createTopology` |
| 07 | `07-turn-restrictions` | Prohibited edge-transition example using `pgr_trsp` restrictions |
| 08 | `08-multi-criteria` | Illustrative weighted cost combining speed-derived travel cost and a safety penalty |
| 09 | `09-service-area` | Facility coverage: which facilities are reachable within X minutes |
| 10 | `10-waypoint-routing` | Multi-stop routes through a prescribed waypoint sequence, with each leg routed separately |
| 11 | `11-traffic-routing` | Traffic-adjusted costs using a synthetic multiplier table (single snapshot, not a time-dependent model) |
| 12 | `12-geometry-export` | Exporting route geometry as GeoJSON |

### Repository layout

```text
pgrouting-cookbook/
├── examples/
│   ├── 01-dijkstra/run.sql
│   ├── 02-astar/run.sql
│   └── ... (one run.sql per pattern, 12 total)
├── tests/
│   └── test_patterns.py     # exact inventory and non-vacuous structural checks
├── docker-compose.yml       # PostgreSQL 15 + PostGIS 3.5 + pgRouting 3.7.3
├── pyproject.toml
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

## Validation

```bash
pip install pytest
pytest            # checks the exact example inventory and basic SQL structure
# The CI sql-examples job executes every script against the pinned pgRouting container
```

CI runs `ruff check` / `ruff format --check` on Python files and the pytest suite on every push and pull request.

### Documentation and validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

The examples operate on explicitly prepared network geometries and cost attributes. Confirm the source CRS, coordinate units, topology, edge direction, cost/reverse-cost fields, turn restrictions, and network snapping before applying a query to a real road, utility, or trail network. A shortest path is a graph result over the supplied topology; it does not establish legal access, current road conditions, safety, capacity, or accessibility.

## Data provenance and licensing

The example networks are deterministic synthetic fixtures. They validate SQL patterns and expected graph behavior, not real-world travel times, road access, utility connectivity, or routing suitability. Real network use requires source provenance, update date, access restrictions, CRS, topology QA, and cost-model documentation. Repository code is MIT-licensed; PostgreSQL, PostGIS, pgRouting, Docker images, and external network data retain their own terms.

## Performance and operational limits

CI runs every checked-in SQL example against the pinned pgRouting container. These examples do not benchmark large production graphs, concurrent workloads, routing latency, or operational failover. Performance depends on graph size, topology quality, index coverage, cost model, PostgreSQL configuration, and hardware. Test representative networks and query plans before deployment.

## Security

The local Compose file publishes PostgreSQL on host port 5432 and uses the example credentials `gis/gis`. This is a disposable development fixture, not a secure database deployment. Do not expose it to untrusted networks or load sensitive production data into it. Use unique credentials, least-privilege roles, network restrictions, and protected backups for real deployments. Keep secrets and private network datasets out of Git.

## Relationships

- **Database patterns:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) covers spatial SQL, indexing, and data-quality patterns.
- **Planning workbench:** [ZQM Utility Master](https://github.com/ZQM-Computing/zqm-utility-master) is a separate utility-planning application; this cookbook is a pattern reference, not its runtime dependency.
- **Portfolio index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the ZQM Computing cookbook series.

### Related repositories

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line patterns: conversion, reprojection, clipping, mosaicking — runnable examples; validate against your GDAL version and target data
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for all ZQM geospatial pattern repos

## Maintenance

Maintained independently by ZQM Computing. CI runs the SQL examples against PostgreSQL 15, PostGIS 3.5, and pgRouting 3.7.3 in a disposable service container, plus the configured Python/docs checks. These versions and results are commit-specific; Markdown-only changes are excluded by workflow path filters.

### Roadmap

- Contraction hierarchies (`pgr_contraction`) for large-network speedups
- K-shortest paths (`pgr_KSP`) for alternative-route generation
- Real OSM extract walkthrough (download → osm2pgrouting → topology)

## Contributing

See [CONTRIBUTING.md](https://github.com/ZQM-Computing/pgrouting-cookbook/blob/main/CONTRIBUTING.md). Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE).

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->
