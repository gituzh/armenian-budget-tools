<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `duplicate_records` validation check (error) for state bodies and programs split across separate blocks or carrying differing totals, repeated subprogram rows, and state body names that differ only by whitespace.
- The 2025+ budget law parser reads the government draft layout of table N2 (as in the 2025 e-draft.am draft): grand total `ԸՆԴԱՄԵՆԸ` in column D and activity codes without the program prefix (`11001` instead of `1154 - 11001`), taking `program_code_ext` from the enclosing program. Outputs for existing 2025+ datasets are unchanged.

- Source labels: an entry in `config/sources.yaml` may carry a `label` (`^[A-Z0-9]+$`), so one year and source type can hold several versions of a document, each processed by the normal pipeline. Outputs are named `{year}_{SOURCE_TYPE}_{LABEL}.*` and each version has its own `{year}_{LABEL}` folder and discovery key. Unlabelled entries and their outputs are unchanged. See `docs/data_schemas.md`, 3.4.
- `--label LABEL` and `--unlabelled` on `download`, `extract`, `discover`, `process`, `validate` and `gdp-extract`. Without them a command covers the unlabelled version and every labelled one. All six take `--config`; `process` and `validate` also report a version that is registered in `sources.yaml` but missing on disk.
- Labelled versions come from `config/sources.yaml` only. A `{year}_{LABEL}` folder on disk with no entry is ignored with one warning per run; nothing is written for it or deleted. `--label X` for a label not registered for the year is reported as missing and the command exits non-zero when nothing was done. Without a valid `sources.yaml`, unlabelled work continues and labelled versions are not run (an error with `--label`).
- Optional `published` date on source entries, filled in for the new drafts and for 32 of the 40 existing entries (the archive's `Last-Modified` date where plausible).
- Validation reports name the versions of a year whose CSVs are byte-identical (`Identical data` line in Markdown, `identical_data` in JSON). The dates shown there come from `sources.yaml`.
- Budget law drafts: 2027 `DRAFT` (e-gov.am), 2026 `EDRAFT` (e-draft.am), `PARLIAMENT` and `DRAFT2` (e-gov.am revised draft), 2025 `EDRAFT`, and the drafts submitted to parliament for 2022-2025 (`PARLIAMENT`), with GDP snapshots where the budget message is a DOCX.
- Budget law revised drafts `PARLIAMENT2` (parliament.am, second reading) for 2020-2026, and the 2021 `PARLIAMENT` draft. In each of 2020-2026 the `PARLIAMENT2` CSV is byte-identical to the adopted law's. There is no 2020 `PARLIAMENT` dataset (its programme table is published only as PDF), and `PARLIAMENT` and `PARLIAMENT2` have no GDP snapshot (the budget message is PDF).
- Budget law `EDRAFT` drafts (e-draft.am) for 2020-2024, with GDP snapshots for 2021-2024. The 2021-2024 drafts hold the same data as `PARLIAMENT`. The docs now list draft coverage by year (`docs/data_schemas.md`, 3.4).
- Excel 2003 XML workbooks ("SpreadsheetML") saved with an `.xls` name are read with a standard-library reader; other workbooks are read as before.
- README table of registered sources by year, generated from `config/sources.yaml` with `python scripts/build_sources_table.py` (`--check` reports a stale table; a test fails on one).

### Changed

- `extract` no longer creates an empty `data/extracted/<category>/<year>` folder for a year (or labelled version) whose original folder does not exist; it skips it.
- `download --extract` no longer creates empty extracted folders for versions with no downloaded files.
- A year that has only labelled versions no longer reports its absent unlabelled version as a failure in `process`, `validate`, `discover` and `gdp-extract`; the version is skipped with one `INFO` line.
- **BREAKING**: `2026_BUDGET_LAW_DRAFT.csv` and `2026_BUDGET_LAW_DRAFT_overall.json` are renamed to `2026_BUDGET_LAW_EDRAFT.csv` and `2026_BUDGET_LAW_EDRAFT_overall.json`. The data is unchanged; the file is now produced by the pipeline from its e-draft.am source.
- Document the 2023 Ministry of Internal Affairs as a confirmed split state body in `docs/validation_known_issues.md`, replacing the suspected Police and Emergency Situations merger cause.

### Fixed

- Validation reports listed multi-result checks once per rule with nothing to tell the entries apart (for example `hierarchical_totals` 15 times in the passed list). Each entry now names its rule: `rule` in JSON, after the check ID in Markdown and console output.
- Extract RAR archives with 7-Zip or `unrar` before falling back to `unar`, which fails on some RAR5 archives such as the 2023 January-September spending reports.
- Remove partial output when RAR extraction fails, so the next run retries the archive instead of skipping it as already extracted.
- Point the 2020 budget law attachments source and checksum at the 2020 archive; they named the 2019 archive, so a fresh download of 2020 fetched 2019's figures. Committed 2020 outputs were already correct. A new test fails when two source entries share a URL or checksum.
- Register the 2026 first-half (Q12) spending report package in `config/sources.yaml` and `config/checksums.yaml`; the Q12 outputs had been added without a source entry. Committed 2026 Q12 outputs are unchanged.
- Save the 2026 Q12 spending archive as `2026_I կիսամյակ_հաշվետվություն.rar`; MinFin's file name ends in `..rar`, which left a trailing dot on the extracted folder that Windows cannot keep.
- Label `process` progress bars for 2025-format sources with the actual year; 2026 runs showed "Processing 2025".
- The 2025+ parser dropped subprogram rows whose description cell is empty. In the 2025 Q12, Q123 and Q1234 spending reports this lost subprogram 1039-11002 of the Shirak governor's office (revised annual plan 60, 100 and 180 thousand AMD), so program 1039's subprograms no longer summed to its total. The row is now read with an empty `subprogram_desc`; re-processing adds one row to each of those three CSVs and changes no other output. The parser now also fails on any row after the grand total that carries a code or an amount but matches no row type, instead of skipping it.

### Security

- Require `soupsieve` 4.x on Python 3.11.5 and later, fixing CSS selector denial-of-service advisories (GHSA-mmhr-3c5m-f64f, GHSA-6655-6qjp-jx7x, GHSA-7g44-g9rc-x53w, GHSA-4j63-6c4x-wfg4 and earlier). Patched releases need Python 3.11.5+, so older Python stays on `soupsieve` 2.10, which is still affected by the first three.
- Raise minimum versions of direct dependencies, development dependencies and the `setuptools` build requirement to releases with no known advisories (for example `requests>=2.33.0`, `tqdm>=4.66.3`, `pytest>=9.0.3`, `setuptools>=84.1.0`).

## [0.7.0] - 2026-11-19

### Added

- Add 2026 January-September (Q123) spending report outputs.
- Add the 2026 Q123 spending source registry entry, checksum, and discovery index metadata.

## [0.6.0] - 2026-09-02

### Added

- Add 2026 first-half (Q12) spending report outputs.

### Changed

- Replace the `armenian-budget-analyst` workflow with the `armenian-budget-data` data contract skill.
- Update release-preparation guidance.

## [0.5.1] - 2026-05-16

### Added

- Add 2026 Q1 spending report outputs.
- Add the 2026 Q1 spending source registry entry, checksum, and discovery index metadata.
- Add release-preparation checklist guidance for data and patch releases.

### Changed

- Release package, module, and citation metadata as `0.5.1`.
- Update README, citation metadata, data schema docs, roadmap, and analyst skill examples for 2026 Q1 spending availability.
- Refresh the R&D example chart and provenance to use `2025_SPENDING_Q1234.csv` full-year spending actuals and label `2026_SPENDING_Q1.csv` as partial-year Q1 spending.
- Update data-availability test coverage for the packaged 2026 Q1 spending dataset.
- Clarify CLI workflow examples for archive extraction, discovery, MinFin source listing, GDP extraction, and development checks.

### Fixed

- Correct stale documentation details for project layout, validation tolerances, and the developer guide's `architecture.md` link.

## [0.5.0] - 2026-05-16

### Added

- Add GDP indicator extraction and reporting:
  - New `gdp-extract` CLI command writes `{year}_{BUDGET_LAW|SPENDING_Q1234}_GDP.json` snapshots from budget-law and full-year spending sources
  - New `gdp-report` CLI command renders an HTML review report from available GDP snapshots
  - Add processed GDP snapshots for 2021-2026 budget laws and 2022-2025 full-year spending reports
  - Add `data/reports/gdp_report.html`
- Add MinFin source discovery commands:
  - `minfin-budget` lists budget files advertised on minfin.am
  - `minfin-spending-reports` lists spending report files advertised on minfin.am
  - Both commands support `--downloads-only` JSON output for source registry updates
- Add support for multi-file budget law source definitions in `config/sources.yaml`
- Add optional `filename` support for source definitions so downloads can use an explicit local archive name when configured
- Add download checksum revision tracking:
  - Changed same-URL archives are preserved under sibling `.revisions/` directories
  - Current archive hashes are recorded in `config/checksums.yaml`
  - Changed archive history is recorded in `config/checksum_history.yaml`
- Add 2025 full-year spending outputs, including CSV, overall totals, and validation reports
- Add `scripts/build_artifacts.py` to build release data and skill artifacts
- Add tests for GDP extraction/reporting, MinFin source listers, checksum revision handling, registry multi-file sources, and release artifact packaging
- Add `ruff` to development dependencies

### Changed

- Release package version `0.5.0`
- Change `download --force` to re-fetch existing archives and replace them only when SHA-256 content differs
- Extend the `armenian-budget-analyst` skill to cover GDP snapshots, source quoting rules, data availability for GDP artifacts, and bundled processed-data lookup
- Update README and developer/data-schema documentation for GDP artifacts, MinFin listers, checksum history, and release artifact building
- Refresh `config/sources.yaml`, `config/checksums.yaml`, and `data/extracted/discovery_index.json` for updated official source packages
- Reorganize local agent skill links from `.codex/skills` to `.agents/skills`

### Fixed

- Fix the 2025 full-year spending parser to read actuals and execution percentages from the correct columns
- Document verified source rows for current 2019 split-body validation failures and update the current failure list to include `2019_SPENDING_Q12`

### Removed

- Remove the legacy MCP server module, `mcp-server` CLI command, MCP dependency, and `docs/mcp.md`
- Remove deprecated `config/program_patterns.yaml`
- Replace standalone `CLAUDE.md` content and `GEMINI.md` with symlinks to `AGENTS.md`

## [0.4.1] - 2026-03-06

### Added

- Add a repo-owned `armenian-budget-analyst` workflow for AI-assisted analysis of parsed `data/processed`, with dataset availability inspection, source-cited outputs, provenance sidecars for generated artifacts, and an example R&D chart

### Changed

- Reposition the documentation around the repo-owned analysis skill as the primary AI-facing workflow, and reframe the MCP server docs as a legacy reference

## [0.4.0] - 2026-01-21

### Added

- Add MTEP (Mid-Term Expenditure Program) support
  - New `SourceType.MTEP` for 3-year expenditure plans
  - FSM-based parser for MTEP Excel files
  - 2024 MTEP data included in processed data
- Extend data coverage through 2026
  - 2024 Q1234 spending report
  - 2025 Q1, Q12, Q123 spending reports
  - 2026 budget law (final and draft versions)
  - Budget laws for 2021-2025 (previously missing)
- Overhaul validation system
  - Modular check-based architecture with 10 specialized checks: `empty_identifiers`, `execution_exceeds_100`, `hierarchical_structure_sanity`, `hierarchical_totals`, `missing_financial_data`, `negative_percentages`, `negative_totals`, `percentage_calculation`, `period_vs_annual`, `required_fields`
  - Registry-based validation framework with structured result models
  - Configurable tolerances: `SPENDING_ABS_TOL = 5.0` AMD, `BUDGET_LAW_ABS_TOL = 0.0`
  - Support for negative annual plan values in spending validation
- Add field schema system
  - Centralized field definitions for all source types
  - Column role mappings for consistent data access
  - Required field specifications for CSV and JSON outputs
- Enhance CLI
  - Multi-year `validate` command with `--report` (Markdown) and `--report-json` flags
  - `--source-type` filter for `download` and `validate` commands (optional in validate)
  - Standardized `--years` flag across all commands (removed `--year`)
  - Improved error handling and exit codes
- Add documentation
  - `docs/developer_guide.md` - API reference and implementation patterns
  - `docs/data_schemas.md` - Column specifications and schemas
  - `docs/validation.md` - Validation usage guide and check reference
  - `docs/validation_known_issues.md` - Source data anomalies tracking
- Add citation support
  - Structured metadata in `CITATION.cff` for academic use
- Add funding links
  - GitHub Sponsors integration with donation badges
- Enhance parser support
  - Extended 2025 parser for spending reports with improved Armenian text handling

### Changed

- BREAKING: Move processed data from `data/processed/csv/` to `data/processed/`
  - MCP server and CLI automatically use new location
  - Old `csv/` directory has placeholder file for users with bookmarks
- BREAKING: Change validation API from file-based to year/source-type based
  - `run_validation()` now accepts `year` and `source_type` instead of file paths
  - Returns structured `ValidationResult` objects instead of boolean/list tuples
- Standardize CLI on `--years` across all commands (remove `--year` single-year flag)
- Use relative paths (filenames only) in validation reports for portability
- Downgrade spending validation period vs annual subprogram violations from error to warning
- Restructure documentation for clarity (simplify `architecture.md`, `prd.md`, `roadmap.md`)
- Update `CLAUDE.md` with code quality principles and documentation governance
- Restructure tests: `tests/data_validation/` → `tests/validation/` with modular check tests; add `tests/parser/`
- Move dev dependencies from `requirements.txt` to `pyproject.toml`

### Fixed

- Fix CLI `validate` command exit codes for invalid source types
- Fix CLI `extract` command now supports all source types (was only spending reports)
- Improve percentage calculation comparison robustness in validation
- Fix SSL handshake failure for minfin.am downloads

## [0.3.0] - 2025-08-24

### Added

- Add tests for non-empty budget law files (module: `tests.data_validation.test_budget_law_validation`)
- Add tests for spending consistency and non-empty datasets (module: `tests.data_validation.test_spending_validation`)
- Add MCP documentation (file: `docs/mcp.md`)

### Fixed

- Fix parser patterns and refresh discovery index (modules: `config.parsers.yaml`, `data.extracted.discovery_index.json`)

### Changed

- Improve MCP server (module: `armenian_budget.interfaces.mcp.server`)
- Update `README.md` and tests README
- Update `.gitignore`

## [0.2.0] - 2025-08-11

### Added

- Add CLI `armenian-budget` with commands: `process`, `validate`, `download`, `extract`, `discover`, `mcp-server` (module: `armenian_budget.interfaces.cli`)
- Add minimal MCP server with tools: `list_available_data`, `get_data_schema`, `filter_budget_data`, `find_program_across_years_robust`, `search_programs_by_similarity`, `trace_program_lineage`, `register_program_equivalency`, `get_program_equivalencies`, `detect_program_patterns`, `bulk_filter_multiple_datasets`, `extract_rd_budget_robust`, `get_ministry_spending_summary` (module: `armenian_budget.interfaces.mcp.server`)
- Add FSM-based Excel parsers: 2019–2025 budget laws and 2019–2024 spending reports (modules: `armenian_budget.ingestion.parsers.excel_2019_2024`, `excel_2025`)
- Add documentation: `docs/architecture.md`, `docs/prd.md`, `docs/roadmap.md`
- Add test suite: add tests for spending reports, budget laws, and parsing

### Changed

- Move CSV output location to `data/processed/csv`
- Update project name to `armenian-budget-tools` and refresh dependencies (add `mcp`)
- Enhance `README.md` with structure and comprehensive instructions

### Fixed

- Correct extracted files parsing

## [0.1.0] - 2025-03-26

### Added

- Initial release: add standalone script `extract_budget_articles.py` to extract 2025 budget articles; include sample output under `output/2025/`

[Unreleased]: <https://github.com/gituzh/armenian-budget-tools/compare/0.7.0...HEAD>
[0.7.0]: <https://github.com/gituzh/armenian-budget-tools/compare/0.6.0...0.7.0>
[0.6.0]: <https://github.com/gituzh/armenian-budget-tools/compare/0.5.1...0.6.0>
[0.5.1]: <https://github.com/gituzh/armenian-budget-tools/compare/0.5.0...0.5.1>
[0.5.0]: <https://github.com/gituzh/armenian-budget-tools/compare/0.4.1...0.5.0>
[0.4.1]: <https://github.com/gituzh/armenian-budget-tools/compare/0.4.0...0.4.1>
[0.4.0]: <https://github.com/gituzh/armenian-budget-tools/compare/0.3.0...0.4.0>
[0.3.0]: <https://github.com/gituzh/armenian-budget-tools/compare/0.2.0...0.3.0>
[0.2.0]: <https://github.com/gituzh/armenian-budget-tools/compare/0.1.0...0.2.0>
[0.1.0]: <https://github.com/gituzh/armenian-budget-tools/releases/tag/0.1.0>
