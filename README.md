# Global Esports Prize Pool & Player/Team Earnings Dataset

> Historical tournament prize earnings across esports titles, top pro players, teams, and countries — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-2,190-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`2,190` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-esports-earnings-players-teams/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `highest_earning_players.parquet` | 1,000 | 0.02 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-esports-earnings-players |
| `highest_earning_teams.parquet` | 928 | 0.01 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-esports-earnings-players |
| `country-and-continent-codes-list.parquet` | 262 | 0.01 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-esports-earnings-players |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `highest_earning_players.parquet` | 1,000 | 0.02 MB | PlayerId, NameFirst, NameLast, CurrentHandle, CountryCode |
| `highest_earning_teams.parquet` | 928 | 0.01 MB | TeamId, TeamName, TotalUSDPrize, TotalTournaments, Game |
| `country-and-continent-codes-list.parquet` | 262 | 0.01 MB | Continent_Name, Continent_Code, Country_Name, Two_Letter_Country_Code, Three_Letter_Countr |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-esports-earnings-players-teams/releases/download/v2026.12/highest_earning_players.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("highest_earning_players.parquet")
```

## Schema Preview (`highest_earning_players.parquet`)

| Column | Parquet Type |
| --- | --- |
| `PlayerId` | `VARCHAR` |
| `NameFirst` | `VARCHAR` |
| `NameLast` | `VARCHAR` |
| `CurrentHandle` | `VARCHAR` |
| `CountryCode` | `VARCHAR` |
| `TotalUSDPrize` | `VARCHAR` |
| `Game` | `VARCHAR` |
| `Genre` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-esports-d&utm_source=github&utm_medium=dataset&utm_campaign=global-esports-earnings-players-teams) for structured `twitch` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset jackdaoud/esports-earnings-for-players-teams-by-game and original public platform records) and enriched with reproducible refresh tooling._
