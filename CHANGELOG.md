# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.2.0] - 2026-05-12

### Added
- US county-level data (~3,100 counties): demographic distributions sourced from the US Census Bureau (2023); contact matrices inherited from the corresponding state (in absence of county-specific survey data).
- `level` column in `locations.csv` indicating geographic granularity: `0` (country), `1` (state/province), `2` (county).
- `iso_code` column in `locations.csv` with ISO 3166-1 alpha-2 codes for countries, ISO 3166-2 codes for subdivisions, and 5-digit FIPS codes for US counties.
- Location naming convention using `__` (double underscore) to encode geographic hierarchy (e.g., `United_States__Alabama__Autauga_County`), alongside `_` for spaces within a name.

### Changed
- Repository now covers more than 3,500 regions worldwide (up from ~400), including national, state/province, and county-level geographies.
- `locations.csv` schema expanded with `level` and `iso_code` fields.

---

## [1.1.0] - 2026-02-24

### Added
- Contact matrices from [Epistorm-Mix](https://www.medrxiv.org/content/10.1101/2025.11.20.25340662v1) (`litvinova_2025`) for the United States — 16×16 matrices stratified by context (home, work, school, community).
- Additional demographic attributes for the United States under `data/other_attributes/`:
  - Sex-stratified data (`data/other_attributes/sex/`) — 2×2 contact matrices (Female, Male).
  - Race/ethnicity-stratified data (`data/other_attributes/race_ethnicity/`) — 5×5 contact matrices (Asian Non-Hispanic, Black Non-Hispanic, Hispanic/Latino, Other Non-Hispanic, White Non-Hispanic).
- Versioning section in README explaining how git tags enable reproducible data imports.

### Changed
- US population data updated using 2023 US Census Bureau estimates.
- Repository structure kept backward-compatible with prior `epydemix` versions.

---

## [1.0.0] - Initial release

### Added
- Demographic age distributions and contact matrices for 400+ countries and regions worldwide.
- Contact matrix sources: `mistry_2021` (85×85, single-year age groups), `prem_2021` (16×16, 5-year age groups), `prem_2017` (16×16, 5-year age groups).
- Population data sourced from the [UN World Population Prospects 2024](https://population.un.org/wpp/) and the US Census Bureau.
- `locations.csv` index listing available contact sources and population data source per location.
