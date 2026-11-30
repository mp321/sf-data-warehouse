# sf-data-warehouse

An analytics warehouse over seven public San Francisco datasets. Python ingests
raw records as all-string Parquet and precomputes H3 cells and polygon
boundaries; dbt models the result into tested marts shared across DuckDB and
BigQuery.

**[Interactive tour](https://mp321.github.io/sf-data-warehouse/)**: neighborhood
count-vs-rate map, end-to-end 311 case trace, model lineage graph, and key
design decisions (documented in [docs/decisions/](docs/decisions/)).

> **Status:** parked reference repo. Cloud workflows were paused on 2026-10-23
> and converted to manual dispatch. Local fixture builds and tests run with no
> cloud account. See [Status](#status).

| | |
|---|---|
| **Local builds** | `make setup && make ci-build` runs the full pipeline from committed fixtures with no cloud credentials. |
| **Tested** | 151 dbt tests and 336 Python tests run on every pull request. |
| **Reproducible** | CI drops DuckDB and rebuilds every model from the Parquet zones. |
| **Two engines** | Shared SQL for DuckDB and BigQuery. CI compiles both; full BigQuery builds and parity checks run manually. |
| **Spatial** | About 610k points assigned to 733 boundaries in Python rather than SQL. |
| **Published** | Single Parquet file per mart plus a manifest in `published/`. |
| **Context pack** | Generated schema, join, and scope-limit specs for LLM SQL consumers. |
| **Documented** | 22 ADRs (14 active), 10 closed plans. |

## Quickstart

```bash
git clone https://github.com/mp321/sf-data-warehouse && cd sf-data-warehouse
make setup       # venv, dependencies, git hooks
make ci-build    # full pipeline from committed fixtures (offline, no credentials needed)
make check       # local pull request gate
```

Needs Python 3.11 or newer, git, and about 2 GB of disk. For live data, run
`make all` (requires network access, no credentials).
[SETUP.md](SETUP.md) covers optional Google Cloud setup for BigQuery and GCS
zones.

## Example questions

Three event datasets (311 cases, building permits, business registrations) are
aggregated by geography and month.

| Question | Table |
|---|---|
| How many 311 cases of a given type were opened in the Mission in a given month, and how does that compare with other neighborhoods? | `mart_activity_by_neighborhood` |
| Where is permit activity concentrated, at about 460 m resolution? | `mart_activity_by_h3` |
| What are the population, housing, business, and land area denominators behind a rate? | `dim_neighborhood`, `dim_supervisor_district` |
| Where was a film or TV scene shot? | `mart_film_locations` |
| Is each source healthy, and what share of rows lacked usable coordinates? | `mart_pipeline_freshness` |

Count marts include normalized rates alongside raw totals because the two rank
neighborhoods very differently: the Mission ranks first in 311 volume, while
Golden Gate Park ranks first per resident due to its population of 458.

Mart rules and denominator selection:
[dbt/models/marts/README.md](dbt/models/marts/README.md).

## How it works

Boxes are stored layers; edge labels are the Make targets that build them.

```mermaid
flowchart LR
    subgraph SRC["1  SOURCES"]
        direction TB
        S1["<b>DataSF</b><br/>Socrata API, 6 datasets"]
        S2["<b>US Census</b><br/>TIGERweb polygons"]
    end

    subgraph ZONE["2  PARQUET ZONES: the system of record"]
        direction TB
        Z1["<b>raw zone</b><br/>every column a STRING<br/>append only"]
        Z2["<b>derived zone</b><br/>H3 cells, boundary membership<br/>stamped with the code that built it"]
    end

    subgraph WH["3  WAREHOUSE: rebuilt from the zones"]
        direction TB
        W1["<b>staging</b><br/>12 views + 1 intermediate<br/>rename, cast, deduplicate"]
        W2["<b>marts</b><br/>6 tables<br/>counts and rates"]
    end

    subgraph OUT["4  OUTPUTS"]
        direction TB
        O1["<b>published/</b><br/>one Parquet file per mart + manifest"]
        O2["<b>context pack</b><br/>schema, refusals, examples"]
    end

    S1 & S2 -- "make ingest" --> Z1
    Z1 -- "make spatial" --> Z2
    Z1 & Z2 -- "make load" --> W1
    W1 -- "make build" --> W2
    W2 -- "make publish" --> O1
    W2 -- "make context-pack" --> O2

    style ZONE stroke-width:3px
```

- **Parquet zones are the system of record.** DuckDB (default) and BigQuery
  (optional) are rebuilt from them and can be dropped at any time.
- **Geography is precomputed, not queried.** Each row's neighborhood, district,
  and H3 cells are stored as plain columns, so no dbt model calls a geometry
  type or spatial function. That keeps SQL identical across both engines.
- **One zone per run.** Uses `data/raw` and `data/derived` by default, or GCS
  when `RAW_ZONE_URI` and `DERIVED_ZONE_URI` are set ([ADR-9]).

| Command | Does | Network |
|---|---|---|
| `make ingest` | Pull APIs into the raw zone (delta datasets resume from watermark; snapshots refetch in full) | yes |
| `make spatial` | Precompute H3 cells and boundary membership (~23 s full, ~0.3 s incremental) | no |
| `make load` | Load both zones into DuckDB (idempotent) | no |
| `make build` | Run derived/snapshot checks, then `dbt build` | no |
| `make publish` | Export marts to `published/` as one Parquet file each plus a manifest | no |
| `make all` | Run ingest, spatial, load, and build in order | yes |
| `make ci-build` | Run all five steps from committed fixtures in `data/ci/` | no |

`make build` stops before dbt if the derived zone lags the raw zone or spatial
code (`check-derived`), or if a snapshot partition looks truncated
(`check-snapshots`). None of these targets require credentials on local zones.
Run `make help` for the full target list.

## Data sources

Every dataset carries a location and joins to a neighborhood, district, or H3
cell.

| Dataset | Tier | Role |
|---|---|---|
| 311 cases | core | High-volume service requests with an open/closed lifecycle (updated daily upstream). |
| Building permits | core | Permit filings with messy cost and unit fields; joins to 311 by place and month. |
| Registered business locations | core | Subject dataset and business-rate denominator (~365k rows; H3 stress test). |
| Analysis neighborhoods | reference | 41 city polygons used by the neighborhood marts. |
| Supervisor districts | reference | 11 polygons (2022 redistricting boundaries). |
| Census block groups | reference | 681 polygons carrying 2020 Census population and housing denominators. |
| Film locations | demoted | Small, slow-moving dataset used as a pipeline canary and demo mart. |

311 cases and building permits start at 2024-01-01. The canonical dataset
registry lives at `vars.pipeline_sources` in
[dbt/dbt_project.yml](dbt/dbt_project.yml).

## Design decisions

| Decision | Why | Record |
|---|---|---|
| Store raw records as append-only, all-STRING Parquet | Typing, renaming, and deduplication stay versioned and tested in dbt | [ADR-1], [ADR-18] |
| Precompute geography once in Python | BigQuery has no native H3 functions and planar vs. spherical boundary checks disagree across engines | [ADR-5], [ADR-6] |
| Pair every count mart with normalized rates | Raw area totals mostly mirror population | [ADR-10] |
| Page APIs by `(:updated_at, :id)` | Ordering by update timestamp alone dropped rows when thousands shared one timestamp | [ADR-18] |
| Refetch snapshot datasets in full per run | Guarantees complete partitions for staging filtering and safe pruning | [ADR-19] |
| Prune snapshots manually after supersession proof | Age-based bucket lifecycle rules would destroy append-only 311 and permit history | [ADR-18], [ADR-21] |
| Stamp the derived zone with a hash of spatial modules | Catches code changes that leave row counts unchanged | [ADR-11] |
| Pair context pack schemas with explicit scope refusals | Schemas alone do not stop an LLM from answering unsupported or misnormalized queries | [ADR-13] |

[docs/orientation.md](docs/orientation.md) summarizes every ADR and lists the
five cross-engine bugs caught by the first BigQuery build after months of clean
compiles.

## Checks

| When | What runs | Credentials |
|---|---|---|
| Every pull request | Credential leak scan, ruff and sqlfluff, pytest, full fixture pipeline, run-manifest reconciliation, dbt tests, drop-and-rebuild from Parquet, BigQuery SQL compile, context pack drift | none |
| Manual cloud dispatch | Ingest to GCS, BigQuery dbt build, raw-zone retention check (schedules removed) | yes |
| Local BigQuery check | `make build-bigquery` and `make parity-check` for cross-engine row agreement | yes |

The pull request gate needs no credentials, so it runs on forks. A green PR
gate does not execute BigQuery or GCS I/O. Differences between `make check` and
`ci.yml` are listed in [CLAUDE.md](CLAUDE.md) under "Commands".

## The context pack

[context-pack/](context-pack/) holds two generated specs, one for the DuckDB
warehouse and one for the published export, describing schemas, joins, and
scope limits for LLM SQL consumers.

The DuckDB pack carries 20 refusals, 6 mandatory disclosures, 4 traps, 13
declared joins and 6 examples executed at generation time. Refusals fall into
three categories:

- **Absent:** spending, crime, rents, distances.
- **Mismeasured:** 311 counts reports rather than incidents; permits are filings
  rather than completed construction; the newest month is partial.
- **Misnormalised:** ranking by raw count; dividing recent events by April 2020
  population.

Only `tools/context_pack/prose.yml` is hand-written. Everything else is
extracted from the warehouse, and generation fails rather than dropping a
refusal to stay within the token budget. See
[docs/specs/context-pack.md](docs/specs/context-pack.md), [ADR-13], and
[ADR-15].

## Scope limits

- **No city spending data.** Linking spending to 311 demand requires a
  crosswalk between budget department codes and 311's `agency_responsible`, two
  taxonomies that do not align cleanly.
- **No ground-truth conditions.** 311 measures reports, permits measure
  filings, and the business table reflects tax registrations.
- **No distances, buffers, or routing,** and no rates per parcel or per street
  mile.
- **No current population.** Rates divide by 2020 Decennial Census counts
  because the ACS API requires a key, and ingestion stays credential-free
  ([ADR-1]).
- **No BigQuery execution in PR CI.** CI proves models compile to BigQuery SQL;
  `make parity-check` verifies row-level agreement manually.
- **No scheduled publish.** `make publish` runs manually ([ADR-12]).

The full list of cuts and open gaps is in section 4 of
[docs/orientation.md](docs/orientation.md).

## Repo layout

```
ingestion/          API ingestion, raw and derived zones, H3/polygon spatial step,
                    zone validators, snapshot prune, warehouse loader
publish/            export.py: marts to Parquet with a manifest
dbt/                models (staging, intermediate, marts), macros, tests
tools/context_pack/ context pack generator
tools/tour/         generates docs/tour/, served by GitHub Pages
context-pack/       generated packs, committed so schema diffs appear in PRs
tests/              pytest suite and offline JSON fixtures
scripts/            leak check, lint wrappers, BigQuery parity check
docs/               decisions, specs, archive, dbt, tour
.github/workflows/  ci.yml on every PR; ingest, dbt, and retention (manual dispatch only)
```

## Where to read more

| To find | Read |
|---|---|
| End-to-end architecture walkthrough | [docs/orientation.md](docs/orientation.md) |
| Interactive map, 311 case trace, and lineage graph | [The tour](https://mp321.github.io/sf-data-warehouse/), built by [tools/tour/](tools/tour/) |
| Architecture reference, commands, constraints, and change map | [CLAUDE.md](CLAUDE.md) |
| Local and optional Google Cloud setup | [SETUP.md](SETUP.md) |
| Individual design decisions and rejected alternatives | [docs/decisions/](docs/decisions/), indexed in [docs/README.md](docs/README.md) |
| Mart grain rules and denominators | [dbt/models/marts/README.md](dbt/models/marts/README.md) |
| Committed dbt `manifest.json` and `catalog.json` snapshots | [docs/dbt/](docs/dbt/) |
| Closed plans and superseded ADRs | [docs/archive/](docs/archive/) |

`CLAUDE.md` holds the concise architecture reference and repo conventions.

## Status

Scheduled cloud jobs were paused on 2026-10-23 (and later switched to manual
`workflow_dispatch` only); bucket data is frozen as of that date. Starting
2026-10-04, DataSF began re-sending 120k+ 311 records a day (~4x normal
volume). Because 311 history is append-only, daily GCS reads and storage growth
exceeded the GCP free tier.

| Cause | State |
|---|---|
| Each run read ~3x the raw zone because `gcsfs` padded range reads to 5 MiB | Fixed 2026-11-16 (`exact_range`). Local test copy drops reads to 0.19x of zone size; not run on cloud dispatch |
| Append-only 311 history reached 907 MB against a 5 GB free tier | Decided, not built. [ADR-22] skips load-stamp-only 311 re-sends |

The repo is parked as a reference project and is not actively maintained.
Resuming scheduled cloud ingestion requires implementing [ADR-22] first.

Open ideas (none scheduled):

- **Implement [ADR-22].** Registry flag, ingest-time comparison, one-off
  deduped rewrite with proof, and `check-runs`/freshness updates.
- **Model the withdrawal ledger.** Business closures by neighborhood and month.
- **Render the published export.** `dim_neighborhood` already carries GeoJSON.
- **Tune H3 resolution per boundary set.** [ADR-6] measurements show block
  groups benefit from a finer resolution.
- **Evaluate the context pack against an LLM.** Assert that refusals fire on
  out-of-scope prompts.

No plan is open; all ten closed plans are in [docs/archive/](docs/archive/).

## License

Code is MIT-licensed. All source data is public: DataSF (data.sf.gov) and the
US Census Bureau.

[ADR-1]: docs/decisions/adr-1-warehouse-targets.md
[ADR-5]: docs/decisions/adr-5-h3-computation.md
[ADR-6]: docs/decisions/adr-6-polygon-membership.md
[ADR-9]: docs/decisions/adr-9-cloud-raw-zone.md
[ADR-10]: docs/decisions/adr-10-narrowed-scope.md
[ADR-11]: docs/decisions/adr-11-derived-zone-code-stamp.md
[ADR-12]: docs/decisions/adr-12-published-export-layout.md
[ADR-13]: docs/decisions/adr-13-context-pack-format.md
[ADR-15]: docs/decisions/adr-15-bigquery-pack-declared-not-generated.md
[ADR-18]: docs/decisions/adr-18-the-raw-zone.md
[ADR-19]: docs/decisions/adr-19-withdrawn-registrations.md
[ADR-21]: docs/decisions/adr-21-withdrawn-keys-are-ledgered-then-prunable.md
[ADR-22]: docs/decisions/adr-22-311-load-stamp-resends.md
