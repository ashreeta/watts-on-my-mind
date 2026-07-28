# weather_norm

## What this is

A derived pipeline — not a single raw download — that weather-normalizes EIA hourly/monthly
electricity demand (from `EIA_Cleaned_Hourly_Electricity_Demand_Data`) against NOAA nClimDiv
heating/cooling degree days (HDD/CDD), so that year-over-year demand changes can be
distinguished from weather-driven swings. Covers the 13 EIA regions and their balancing-
authority subregions, monthly and hourly, over 2016-01-01 through 2024-12-31 (subregions:
2020-01-01 through 2024-12-31).

## Background

NOAA's nClimDiv (Climate Divisional Database) provides monthly temperature/precipitation
statistics — and, in the derived HDD/CDD files used here, heating- and cooling-degree-days —
aggregated to the ~344 "climate divisions" defined across the contiguous U.S. (typically
one to a few per state, delineated originally along county lines and watershed/agricultural
boundaries rather than any grid-operations boundary). It's NOAA's standard long-running
dataset for tracking regional climate/weather variability and is widely used exactly for
this purpose — weather-normalizing energy demand — because HDD/CDD are well-established
proxies for heating and cooling load: HDD (base 65°F traditionally) captures how much a
month's temperatures pushed heating demand up, CDD the same for air-conditioning demand,
and regressing electricity demand on these two variables is a standard, simple way to strip
out weather's contribution from a demand trend so that underlying (efficiency, economic,
electrification) drivers can be seen on their own. A well-known caveat, directly relevant to
this pipeline: climate divisions are considerably coarser and drawn on different boundaries
than balancing-authority or utility service territories, so any BA/entity-level HDD/CDD
number is necessarily a population-weighted blend across divisions (which is exactly what
`02_build_crosswalk.py`/`03_compute_entity_hddcdd.py` do here) rather than a direct
measurement for that entity's footprint. Weather-normalization studies also have to choose
between "normal" weather (a fixed climatological baseline, e.g. a 30-year or in this case a
2016-2024 in-sample average — the choice made by `03_compute_entity_hddcdd.py`) versus
actual weather in a reference year; using an in-sample normal (as here) is simpler but means
the "normal" shifts if the sample window is later extended, which is worth flagging for any
downstream trend analysis.

## Source

This folder combines one external raw download (NOAA nClimDiv) with locally-derived
aggregation of EIA demand data (already documented in its own dataset folder) and two
supporting Census Bureau downloads used only for population-weighting climate divisions to
entities — it is not itself a primary data source.

- **Publisher(s):**
  - NOAA National Centers for Environmental Information (NCEI) — nClimDiv monthly HDD/CDD by climate division.
  - U.S. Census Bureau — county cartographic boundary shapefile and county population estimates (used as intermediate weighting inputs, cached in `data/cache/`, not treated as a standalone registered dataset).
  - U.S. Energy Information Administration (EIA), via the `EIA_Cleaned_Hourly_Electricity_Demand_Data` dataset (see that folder's own README) — the demand series being normalized.
- **Primary URL:**
  - NOAA nClimDiv HDD/CDD: base `https://www.ncei.noaa.gov/pub/data/cirs/climdiv/`, files `climdiv-hddcdv-v1.0.0-20260506` and `climdiv-cddcdv-v1.0.0-20260506` (exact filenames, including the embedded generation-date stamp, taken directly from `01_download_nclimdiv.py`).
  - NOAA county-to-climate-division crosswalk: `https://www.ncei.noaa.gov/pub/data/cirs/climdiv/county-to-climdivs.txt` (used by `02_build_crosswalk.py`).
  - Census county boundaries: `https://www2.census.gov/geo/tiger/GENZ2021/shp/cb_2021_us_county_500k.zip`.
  - Census county population estimates: `https://www2.census.gov/programs-surveys/popest/datasets/2020-2023/counties/totals/co-est2023-alldata.csv`.
- **Alternative sources:** NOAA Climate at a Glance / Drought.gov mirror the same nClimDiv series (https://www.drought.gov/data-maps-tools/climate-division-datasets-nclimdiv); Census data can alternatively be pulled via the Census API. For the EIA demand input, see alternatives listed in `../EIA_Cleaned_Hourly_Electricity_Demand_Data/README.md`.
- **License / usage terms:** All inputs are U.S. government public-domain data (NOAA/NCEI and Census Bureau); no known restriction. The EIA demand component inherits CC BY 4.0 from `EIA_Cleaned_Hourly_Electricity_Demand_Data` (attribution required) — see that dataset's README.
- **Access / credentials required:** None. Checked all three download scripts
  (`01_download_nclimdiv.py`, `02_build_crosswalk.py`, `02b_add_region_weights.py`) for API
  key usage (`grep`'d for `api_key`/`key=`/etc.) and found none — NOAA nClimDiv is pulled as
  plain bulk text files over HTTP, and the Census downloads used here (county shapefile ZIP,
  population-estimates CSV) are also flat static files, not the keyed Census API. The EIA
  demand input inherits its own access terms from `../EIA_Cleaned_Hourly_Electricity_Demand_Data/README.md` (also none required — plain git clone).

## Coverage

- **Granularity:** NOAA nClimDiv HDD/CDD: monthly, per climate division, population-weighted
  down to entity level (13 EIA planning regions and their BA-level subregions, e.g.
  `CISO-PGAE`). Demand output: both hourly and monthly, same region/subregion granularity.
- **Years available:** nClimDiv HDD/CDD inputs: 2015-2024 monthly. Aggregated/normalized
  demand: 2016-01-01 through 2024-12-31 for regions; 2020-01-01 through 2024-12-31 for
  subregions (subregions start later because the upstream `release_2025_Jan_include_subregions`
  is the first EIA cleaned-data release to break out subregion detail).
- **Timestamp details:** Confirmed by reading `data/hourly_demand_regions.parquet` directly —
  the `date_time` column is a naive (tz-unaware) `datetime64[ns]`, but `04_aggregate_demand.py`
  explicitly documents it as "date_time (UTC)" and strips the tz label while keeping the
  values UTC-implicit (`df["date_time"] = df["date_time"].dt.tz_localize(None)  # strip tz,
  keep UTC-implicit`). Since this pipeline does no timezone conversion of its own, it simply
  inherits whatever convention its EIA-demand input uses — UTC throughout, per
  `../EIA_Cleaned_Hourly_Electricity_Demand_Data/README.md` — so the same open question about
  interval start-vs-end convention noted there applies here too. No explicit DST handling is
  needed or performed since everything stays in UTC end-to-end.

## How it was downloaded (pipeline stages)

Not a single download — a 6-stage local pipeline. The version in this folder
(`articles/eia-demand/weather_norm/`) is published for methodology transparency and uses
relative paths (`Path(__file__).parent / "data"`, no personal machine paths); running it
fresh from a clone creates its own local `data/` subfolder here. The original run's actual
output — 107M of parquet files — lives privately in
`Research/eia-demand/data/weather_norm/data/` and was produced by an identical copy of these
scripts kept at `Research/eia-demand/scripts/weather_norm/` (gitignored, absolute paths,
not published):

1. **`01_download_nclimdiv.py`** — downloads NOAA nClimDiv monthly HDD/CDD text files, parses fixed-width records, writes `data/nclimdiv_hdd_monthly.parquet` / `data/nclimdiv_cdd_monthly.parquet`. Hardcoded to keep `start_year=2015` through `end_year=2024`. This is the only true external "download" step in the pipeline.
2. **`02_build_crosswalk.py`** — builds an entity -> state -> population-weighted climate-division crosswalk, downloading Census county shapefile + population estimates (cached in `data/cache/`) and the NOAA county-to-climdiv text file. Output: `data/entity_climdiv_weights.parquet`.
3. **`02b_add_region_weights.py`** — extends the crosswalk with the 13 EIA-930 planning-area regions (no dedicated shapefile; built from a hardcoded state-FIPS-to-region mapping).
4. **`03_compute_entity_hddcdd.py`** — computes population-weighted monthly HDD/CDD per entity and 2016-2024 calendar-month normals. Output: `data/entity_hddcdd_monthly.parquet`, `data/entity_hddcdd_normals.parquet`.
5. **`04_aggregate_demand.py`** — loads EIA cleaned hourly demand from `../EIA_Cleaned_Hourly_Electricity_Demand_Data/data/`, splicing `release_2020_Oct` (2015-2020 regions) with `release_2025_Jan_include_subregions` (2020-2025 regions + subregions), aggregates to monthly with a QC rule flagging any month with >3% missing hours as NaN. Output: `data/monthly_demand_{regions,subregions}.parquet`, `data/hourly_demand_{regions,subregions}.parquet`.
6. **`05_regress_and_normalize.py`** — fits a per-entity log-OLS regression of monthly demand on HDD/CDD (+ squared terms, month fixed effects, year trend), then normalizes actual demand to what it would have been under normal weather. Output: `data/regression_diagnostics.csv`, `data/monthly_normalized_{regions,subregions}.parquet`, `data/hourly_normalized_{regions,subregions}.parquet`.

- **Date downloaded:** 2026-05-21 for the NOAA/Census inputs — file mtimes for `01_download_nclimdiv.py` (11:04) and its output parquets (11:05) and the `data/cache/` Census files (11:10) are all clustered on this date, and the script itself was last edited the same day (consistent with a genuine original run, not a `git mv` artifact — the `git mv` reorg happened later, 2026-07-26, per the parent repo's git status). The demand-aggregation and normalization stages ran later the same day (mtimes 11:10-11:22), reflecting sequential pipeline execution.
- **Date range covered by the data itself:**
  - nClimDiv HDD/CDD inputs: 2015-2024 monthly (per `parse_climdiv` default `start_year`/`end_year` in `01_download_nclimdiv.py`).
  - Aggregated/normalized demand (regions): 2016-01-01 through 2024-12-31, hourly (confirmed by reading `data/hourly_demand_regions.parquet`: min `2016-01-01 00:00:00`, max `2024-12-31 23:00:00`, 0 nulls in 1,025,856 rows).
  - Subregions: 2020-01-01 through 2024-12-31 (confirmed similarly on `data/hourly_demand_subregions.parquet`), consistent with the subregion coverage starting only in the `release_2025_Jan_include_subregions` upstream release.
- **Update cadence:** Static, one-time pipeline run. Would need to be re-run end-to-end (all 6 scripts, in order) to refresh with newer NOAA nClimDiv data or a newer EIA cleaned-data release; no automation exists.

## Size

- **On disk:** 107M total, 22 files (6 pipeline scripts + 16 data files: 14 in `data/`, 2 cached inputs in `data/cache/`). The published scripts here are tracked in git; the actual `data/` output (and a private runnable copy of the scripts) stays in `Research/`, which is gitignored (all of `Research/` is excluded from the parent repo).
- **Notes:** `data/cache/` holds the raw Census shapefile (`cb_2021_us_county_500k.zip`, 11.8M) and population CSV (`co-est2023-alldata.csv`, 1.4M) so re-running stage 2 doesn't re-download them.

## Quality assessment

- **Completeness:** `hourly_demand_regions.parquet` has zero nulls in `demand` across all 1,025,856 rows sampled — but this is *post*-QC: `04_aggregate_demand.py` explicitly NaNs out any month with >3% missing hours at the monthly aggregate level (visible in `monthly_demand_*.parquet`'s `coverage` column), so "no nulls" in the hourly file doesn't mean the underlying raw EIA feed had no gaps, only that this hourly file is a straight passthrough of cleaned demand before the monthly QC flag is applied.
- **Resolution:** Monthly HDD/CDD by climate division upstream, aggregated to entity level via population weighting; demand at hourly and monthly resolution, both region (13 EIA planning areas) and subregion (BA-level, e.g. `CISO-PGAE`) granularity.
- **Format stability:** Single-vintage pipeline run; no cross-vintage comparison possible since only one run exists. The nClimDiv fixed-width format and missing-value sentinels (`-9.99`/`-99.90`) are handled explicitly in `01_download_nclimdiv.py`.
- **Known issues:** This is a multi-source derived pipeline, so downstream quality is a function of every upstream input: EIA cleaned-demand quality caveats apply (see `../EIA_Cleaned_Hourly_Electricity_Demand_Data/README.md`); the region-to-climate-division weighting for the 13 EIA regions is built from a hardcoded state-to-region map (`02b_add_region_weights.py`) rather than an authoritative EIA shapefile, since EIA-930 regions have no dedicated shapefile — a modeling simplification worth noting if used for anything precision-sensitive. Two states straddling regions are assigned to a single "dominant-load" region per a comment in that script, which is a known simplification.
- **Overall:** Usable with the caveats above; a well-documented, internally consistent pipeline, but its quality is bounded by the upstream EIA cleaned-demand dataset and by the region-weighting simplifications noted.

## Changelog

- 2026-05-21: initial pipeline run (all 6 stages).
- 2026-07-26: scripts reorganized from `LDD/weather_norm/` into `Research/eia-demand/data/weather_norm/` via `git mv` (no content change to scripts; `data/` outputs untouched).
- 2026-07-28: scripts moved to `articles/eia-demand/weather_norm/` so the article's GitHub link resolves publicly (`Research/` is now entirely gitignored). A private runnable copy with real absolute paths lives at `Research/eia-demand/scripts/weather_norm/`; the published copy here keeps the original relative paths (`Path(__file__).parent / "data"`) so no personal machine path is exposed on GitHub.
