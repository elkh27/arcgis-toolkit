# arcgis-toolkit

![CI](https://github.com/elkh27/arcgis-toolkit/actions/workflows/ci.yml/badge.svg)
![Monitor](https://github.com/elkh27/arcgis-toolkit/actions/workflows/monitor.yml/badge.svg)

A pip-installable command-line toolkit for **ArcGIS Online and ArcGIS Location Platform administration**: content inventory, storage-cost estimates, layer health checks, schema-drift detection and verified backups.

It also runs as a **daily monitor** for the [nyc-demand-arcgis](https://github.com/elkh27/nyc-demand-arcgis) pipeline: one hour after that pipeline updates its layer, this toolkit checks that the data is fresh and the schema is unchanged, and GitHub emails an alert if not.

## Install

```bash
pip install git+https://github.com/elkh27/arcgis-toolkit.git
arcgis-toolkit --help
```

Credentials are read from `ARCGIS_USERNAME` and `ARCGIS_PASSWORD`, or prompted for (the password is never echoed or stored).

## Commands

| Command | What it answers |
|---|---|
| `inventory [--type T] [--csv FILE]` | What content does the organization have, who owns it, how big is it? |
| `storage-report` | What does each item cost per month in ArcGIS Online credits, and how much of the Location Platform free tier is used? |
| `health [--service S] [--max-age-hours H] [--slow-ms M]` | Does every layer respond, how fast, and is its data fresh? |
| `schema-snapshot SERVICE FILE` | Save a service's current schema as the expected definition |
| `validate FILE` | Has anyone changed the schema since the snapshot? |
| `backup SERVICE [--out DIR] [--keep N]` | Save every layer as GeoJSON with a checksummed manifest; prune old backups |
| `verify-backup FOLDER` | Is a backup complete and unmodified? |

### Example output

```
$ arcgis-toolkit health --max-age-hours 26
                     Health check: 2 layers
 Service          Layer            Status  Response (ms)  Last data edit (UTC)  Detail
 nyc_lyft_demand  zones            OK      341            2026-10-22 03:30      262 features
 nyc_lyft_demand  hourly_forecast  OK      221            2026-10-22 03:32      44,016 features
All layers healthy

$ arcgis-toolkit storage-report
Feature storage: 14.25 MB (5.7% of the Location Platform free tier)
If this were ArcGIS Online: ~3.42 credits / month

$ arcgis-toolkit validate schemas/nyc_lyft_demand.json
 Severity  Layer            Issue
 error     hourly_forecast  field 'zone_code' is missing
 warning   hourly_forecast  unexpected field 'zone_id'
```

### Exit codes

Every check command can drive automation:

| Code | Meaning |
|---|---|
| 0 | Everything is fine |
| 1 | A problem was found (layer in ERROR or STALE, schema error, damaged backup) |
| 2 | The requested service does not exist |

## Design

```
connection.py   sign-in only (arcgis is imported lazily)
services.py     find feature services in the organization
inventory.py    turn arcgis Items into plain, frozen dataclass records
storage.py      pure cost calculations
health.py       measure layers; pure evaluate() turns measurements into a status
validate.py     describe schemas; pure compare() reports drift
backup.py       write, prune and verify backups
cli.py          Typer commands and Rich tables
```

Only the gathering code talks to ArcGIS. Everything that decides something (costs, statuses, drift, retention) is a pure function, so it is tested directly.

### Decisions worth knowing

- **`lastEditDate`, not `modified`:** an item's `modified` date changes with its metadata, not its data. A daily-updated layer showed `modified` two days old while its data had been edited that morning, so freshness is read from `editingInfo.lastEditDate`
- **Views cost nothing:** hosted feature layer views are detected from their type keywords and excluded from storage cost
- **Rates:** feature storage 2.4 credits per 10 MB per month, file storage 1.2 credits per GB per month (Esri "Understand credits" documentation)
- **Failures are reported, not raised:** one broken service becomes an `ERROR` row; the check continues for the rest
- **A partial backup is treated as a failure:** feature counts in each file are compared with the server before the backup is accepted
- **Retention never touches other services:** old backups are matched with an exact `service_YYYYMMDDTHHMMSSZ` pattern, so pruning `abc` cannot delete `abc_v2`
- **A library returning `None` is a failure, not a crash:** in December 2026 a new install of `arcgis` lacked its undeclared `six` dependency, so `item.layers` silently returned `None`. The monitor caught the resulting 40-day stall but crashed on the `None` itself; it now reports such services as `ERROR`, and dependencies are pinned
- **Backups are manual:** a full backup of the monitored service uses ~12 MB of the 125 MB monthly query quota on Location Platform, so it is not scheduled daily

## Tests

```bash
pip install -e ".[dev]"
pytest -v        # 41 tests, ~0.05 s, no network or ArcGIS account needed
```

Tests use lightweight fakes (`SimpleNamespace`) that expose the same attributes as arcgis Items and layers, and `monkeypatch` to replace the sign-in in CLI tests, so every command is exercised end to end offline.

## Automation

- **`ci.yml`:** tests on Python 3.10, 3.11 and 3.12 on every push, plus a smoke test of the installed command
- **`monitor.yml`:** daily at 11:17 UTC, runs `health --max-age-hours 26` and `validate` against the nyc-demand-arcgis service; a failure emails the repository owner

## Roadmap

- Report a missing field plus a new field of the same type as a probable **rename**
- A warm-up request before timing, to remove connection set-up from latency numbers
- A `restore` command that recreates a service from a backup manifest
- API-key authentication with least-privilege scopes for CI

## Tech stack

Python · ArcGIS API for Python · Typer · Rich · pytest · setuptools (`pyproject.toml`, src layout) · GitHub Actions
