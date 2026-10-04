# Schema and Software Divergence Analysis & Technical Plan

**Date**: 2026-04-17  
**Last Revised**: 2026-07-03  
**Status reviewed**: 2026-10-03  
**Status**: Pre-Release Unification Opportunity — window closing

This document is the technical blueprint for engineers and AI agents executing the unification. For the "why" and the decision status, see [Unification Decisions](https://github.com/waldronlab/curatedMetagenomicData/wiki/UNIFICATION_DECISIONS).

> ### Read this before executing any phase (updated 2026-10-03)
>
> **Phase 2 has been rewritten.** It previously targeted `curatedMetagenomicDataETL`, which is superseded. The catalog architecture is now **settled**: raw pipeline outputs publish to Cloudflare R2 (`s3://cmgd-raw/…`, [curatedMetagenomicsNextflow PR #80](https://github.com/seandavi/curatedMetagenomicsNextflow/pull/80) / ADR-0015, merged), and a telemetry-driven ETL builds a dedicated cmgd DuckLake on R2 with a frozen public DuckDB catalog served over HTTPS. That ETL is being built in `seandavi/nextflow_telemetry` ([#57](https://github.com/seandavi/nextflow_telemetry/issues/57), phases [#152–#157](https://github.com/seandavi/nextflow_telemetry/issues/157)) — **all phases still open as of 2026-10-03, so no public Parquet or catalog exists yet**. See the rewritten "Data Generation Architecture" and Phase 2 below, and [Unification Decisions → Decision 6](https://github.com/waldronlab/curatedMetagenomicData/wiki/UNIFICATION_DECISIONS#decision-6-is-superseded--and-its-successor-is-now-chosen-2026-10-03) for the full picture.
>
> **Phase 1 is partly done and partly not.** Step 1.2 (skip validation for `uncurated_*` fields) landed in [curation PR #157](https://github.com/waldronlab/curatedMetagenomicDataCuration/pull/157). Step 1.1 has not: the dictionary still has 15 columns with no `project.scope` or `curation.tier`. Step 1.3 (migrating PMD sample TSVs) is in progress — 16 studies are in `inst/curated/`, tracked in [curation issue #152](https://github.com/waldronlab/curatedMetagenomicDataCuration/issues/152).
>
> **Phase 3 is blocked** on [PR #325](https://github.com/waldronlab/curatedMetagenomicData/pull/325), which is CONFLICTING and has not moved since 2026-06-30.
>
> **The release deadline in Phase 4 is roughly 3–4 weeks out** (Bioc 3.24) and the risk table below names missing it as VERY HIGH impact. If the decision is to defer, this document should say so rather than continuing to assert a deadline nobody is working to. Note that even if `pr-325` merges in time, the data it points at cannot go live until nextflow_telemetry ETL Phase 5 publishes the frozen catalog.
>
> Current processing status, which several phases assume: of 152 curated studies / 35,388 samples, **6 are fully processed, 22 partial, 109 not processed, 15 have no run accessions**. See `inst/extdata/studies_status.csv` ([PR #158](https://github.com/waldronlab/curatedMetagenomicDataCuration/pull/158)).

---

## Context

The `/Users/Levi/git/cpmd` directory contains four repositories organized as two project families:

1. **curatedMetagenomicData (CMD)**: User package + curatedMetagenomicDataCuration pipeline
2. **parkinsonsMetagenomicData (PMD)**: User package + parkinsonsManualCuration scripts

### Pre-Release Unification

**Release Status Documentation:**

| Repository | Branch | Version | Status | User Base | Backward Compat Required? |
|------------|--------|---------|--------|-----------|---------------------------|
| curatedMetagenomicData | `devel` | v3.19.1 | ✅ **Released** | Significant (active users) | ✅ **YES** - must maintain |
| curatedMetagenomicData | `pr-325` | v4.0.0 | ❌ **Unreleased** | None (development only) | ❌ **NO** - free to change |
| parkinsonsMetagenomicData | `devel` | v0.99.0 | ❌ **Unreleased** | None (pre-release) | ❌ **NO** - free to change |
| curatedMetagenomicDataCuration | `devel` | v0.99.10 | ❌ **Unreleased** | Internal curators only | ⚠️ **Partial** - curator workflow |
| parkinsonsManualCuration | N/A | N/A | Not an R package | Internal curators only | ❌ **NO** - scripts only |

**Strategic Advantage:** This pre-release window provides a unique opportunity to unify both packages BEFORE they establish incompatible user bases. Once CMD v4.0.0 is released, complexity increases significantly.

---

## Part 1: Schema and Software Divergence Analysis

### Schema Divergence
- **CMD**: 70 metadata fields with sophisticated 15-column data dictionary.
- **PMD**: 17 metadata fields with simpler 11-column dictionary.
- **Overlap**: Core overlap on 13 fields, but with minor enum/pattern differences. PMD adds 4 project-specific fields (`BioProject`, `BioSample`, `host_species`, `curation_id`). CMD has 57 additional fields.

### Software Divergence
- **Backend**: Both use DuckDB + TreeSummarizedExperiment but different backends (catalog vs Hugging Face).
- **API**: Similar user APIs but different patterns (single-function vs two-step).
- **Duplication**: ~70% of core functionality is duplicated (DuckDB connection, metadata handling, SE assembly).
- **Validation**: CMD has mature validation pipeline (Excel templates, GitHub Actions); PMD uses manual scripts.

### Shared Code Patterns (Duplication Opportunities)
1. **DuckDB Connection Pattern**: Present in both `cmd4.R` and `readParquet.R`.
2. **TreeSummarizedExperiment Assembly**: Identical logic in `cmd4.R` and `readParquet.R`.
3. **Metadata Filtering Pattern**: Shared logic for filtering `colData`.
4. **Validation Against Data Dictionary**: Both rely on `OmicsMLRepoCuration`.

---

## Part 2: Technical Specifications & Architecture

### Unified Data Dictionary Structure

Based on `curatedMetagenomicDataCuration/inst/extdata/cMD_data_dictionary.csv`, the unified dictionary will contain 17 columns:

```text
col.name             - Field name (e.g., "age", "body_site")
col.class            - R data type (character, integer, numeric)
unique               - Is value unique across samples? (unique/non-unique)
required             - Is field required? (required/optional)
multiplevalues       - Can field have multiple values? (TRUE/FALSE)
description          - Human-readable description of field
allowedvalues        - Regex pattern or literal values
static.enum          - Static ontology IDs (e.g., NCIT:C28421 for "Male")
dynamic.enum         - Dynamic ontology IDs for OLS lookup (e.g., NCIT:C7057 for diseases)
dynamic.enum.property- OLS relationship type (descendant/children)
delimiter            - Multi-value separator (e.g., ";")
separator            - Additional separator
corpus.type          - Validation method (static_enum, dynamic_enum, regexp, integer, etc.)
display.order        - UI ordering (1, 2, 3, ...)
display.group        - UI grouping (e.g., "01 Sampling / Study", "03 Subject / Demographics")
project.scope        - Which projects typically use this field? (ALL, CMD, PMD, or comma-separated list)
curation.tier        - Schema tier (universal_core, extended_common, project_specific, uncurated)
```

### `project.scope` Implementation

**Implementation in validation:**
```r
# Pseudo-code for validation logic
validate_metadata(data, project = "PMD") {
  # Required fields: only Universal Core (project.scope = "ALL")
  # Optional fields: Extended Common + Project-Specific (ANY project.scope)
  # If PMD curator provides 'bmi' field, validate it even if project.scope = "CMD"
}
```

**Excel template generation:**
```r
# Pseudo-code for template generation
generate_template(project = "PMD") {
  # Include: Universal Core (required) + Extended Common (visible)
  # Exclude by default: project.scope = "CMD" fields (reduce clutter)
  # Allow manual addition via "Add Optional Field" dropdown
}
```

### Governance & Field Promotion Path

As fields are adopted by multiple projects, they are promoted:
- **Project-Specific** -> `project.scope = "CMD"` or `project.scope = "PMD"`, `curation.tier = "project_specific"`
- **Extended Common** (Used by 2+ projects) -> `project.scope = "CMD;PMD"`, `curation.tier = "extended_common"`
- **Universal Core** (Fundamental to all) -> `project.scope = "ALL"`, `curation.tier = "universal_core"`, `required = "required"`

### Package Architecture: PMD Subsumed into CMD

**Decision: No Separate `curatedCore` Package, No Separate PMD Package**

PMD data will be fully integrated into `curatedMetagenomicData` rather than maintained as a separate `parkinsonsMetagenomicData` package. All shared infrastructure logic (DuckDB connections, TreeSummarizedExperiment assembly, metadata integration) lives within `curatedMetagenomicData` itself.

```text
/Users/Levi/git/cpmd/
├── curatedMetagenomicData/       # Single user-facing R package for ALL datasets
│   ├── R/
│   │   ├── cmd4.R                # DuckDB connection, TSE assembly, metadata integration
│   │   └── ...
│   └── inst/extdata/
│       └── unified_data_dictionary.csv  # Moved here from curatedMetagenomicDataCuration
├── curatedMetagenomicDataCuration/  # Single curation pipeline for ALL datasets (CMD + PMD)
│   ├── R/
│   │   └── workflow_validation_helpers.R  # project.scope-aware validation
│   └── inst/extdata/
│       └── cMD_data_dictionary.csv  # Unified dictionary including PMD fields
├── parkinsonsManualCuration/     # → Scripts superseded; repo archived after migration
└── parkinsonsMetagenomicData/    # → Package archived; data migrated into CMD
```

### Data Generation Architecture (Parquet & DuckDB) — rewritten 2026-10-03

The old architecture (`curatedMetagenomicDataETL` → Hive Parquet on MinIO) is dead. The current design lives in `seandavi/nextflow_telemetry` (`docs/output-catalog-etl-plan.md`, `docs/data-access.md`) and has three layers:

- **Raw outputs**: `curatedMetagenomicsNextflow` publishes per-sample results to Cloudflare R2 at `s3://cmgd-raw/cmgd_nextflow/<version>/<sample_id>/…` ([PR #80](https://github.com/seandavi/curatedMetagenomicsNextflow/pull/80) / ADR-0015, merged). Telemetry — not S3 globbing, not `sample_id_map.csv` — is the source of truth for what exists.
- **Internal lake**: a telemetry-driven ETL loads those outputs into a dedicated cmgd DuckLake (Postgres catalog + Parquet on one R2 bucket/prefix), triggered per 500 newly completed samples, no orchestrator.
- **Frozen public catalog**: `nf-etl freeze` snapshots the lake catalog into a `cmgd.duckdb` file whose data references resolve to the *same* R2 Parquet over public HTTPS. Consumers run `ATTACH 'https://data.cmgd.cancerdatasci.org/cmgd.duckdb' AS cmgd (READ_ONLY)`. Tables: `taxonomic_profile_metaphlan`, `taxonomic_profile_bracken`, `marker_abundance`, `marker_presence`, `resistome`, `qc_metrics`, `taxon` — schema documented in [`docs/data-access.md`](https://github.com/seandavi/nextflow_telemetry/blob/main/docs/data-access.md), keyed on `sample_id` (md5 of sorted run accessions).

**Single catalog holds both projects**: CMD and PMD samples are co-located, distinguishable by study metadata (`study_name`, `project.scope`), exactly as Decision 4 requires.

**Status**: build tracked in [nextflow_telemetry #57](https://github.com/seandavi/nextflow_telemetry/issues/57), phases #152–#157 all open as of 2026-10-03; every consumer URL is *(pending)*. `cmd4.R`'s default `curatedMetagenomicData.duckdb_url` (`https://minio.cancerdatasci.org/cmgd-export/cmgd.duckdb`) 404s and must be repointed at the `data.cmgd.cancerdatasci.org` catalog when ETL Phase 5 ships — code against the documented schema now, run later.

---

## Part 3: Accelerated Implementation Plan

### Phase 0: Test Coverage and Preparation
**Step 0.1: Establish Baseline**
- Ensure good test suite coverage for CMD (`pr-325` branch) to prevent regressions during the unification process.

### Phase 1: Schema Harmonization
**Step 1.1: Extend CMD v4.0.0 Dictionary**
- **File:** `curatedMetagenomicDataCuration/inst/extdata/cMD_data_dictionary.csv`
- Add PMD fields: `BioProject`, `BioSample`, `host_species`.
- Add `project.scope` and `curation.tier` columns. Document `uncurated_*` pattern.
- Tag existing CMD-specific fields with `project.scope = "CMD"`.
- Tag Parkinson's-specific fields with `project.scope = "PMD"`.

**Step 1.2: Update Validation Functions**
- **File:** `curatedMetagenomicDataCuration/R/workflow_validation_helpers.R`
- Filter dictionary by `project.scope`, skip validation for `uncurated_*` fields.

**Step 1.3: Migrate PMD Curation Metadata**
- Migrate curated PMD sample TSVs from `parkinsonsManualCuration/curated_metadata/` into `curatedMetagenomicDataCuration/inst/curated/` (one directory per study, same structure as CMD).
- Remove `curation_id` (not part of the unified schema) and preserve PMD-specific original fields as `uncurated_*`.

**Step 1.4: Update `pr-325` Metadata Exports**
- Update `harmonized_meta.csv` and `all_meta.csv` logic in CMD `pr-325` branch to support uncurated columns.

### Phase 2: Get PMD Samples Through the Pipeline and Into the Catalog (rewritten 2026-10-03)

The ETL itself is Sean's (`nextflow_telemetry` #152–#157); this phase is only about making sure PMD samples flow through it alongside CMD samples.

**Step 2.1: Ensure PMD samples are processed by `curatedMetagenomicsNextflow`**
- `parquet_generation` is already archived locally (`parquet_generation_archived`); archive the GitHub repo if not already done.
- Find the PMD samples at `https://github.com/ASAP-MAC/parkinsonsManualCuration`.
- Check which PMD samples are registered in telemetry (the `samples` table / telemetry API at `cmgd.cancerdatasci.org` — public, no auth) and which have completed 2.2.1 runs; submit the missing ones to the pipeline. Sample identity is the telemetry `sample_id` (md5 of sorted run accessions) — `sample_id_map.csv` no longer exists.
- Processed outputs land on R2 (`s3://cmgd-raw/…`) and are cataloged by the telemetry ETL automatically once it exists; there is no PMD-specific Parquet generation step.

**Step 2.2: Verify PMD rows appear in the catalog**
- Once ETL Phase 2+ is live, confirm PMD `sample_id`s appear in `taxonomic_profile_metaphlan` / `qc_metrics` in the shared catalog, joined to curated metadata by `sample_id`.

### Phase 3: Integrate PMD into CMD `pr-325`
- **Crucial Priority**: All work occurs on the `pr-325` branch; do not modify `devel`.
- Verify that PMD sample TSVs (migrated in Phase 1) are ingested by the existing CMD data loading pipeline.
- Add `project.scope` filtering to `returnSamples()` or equivalent API to allow users to subset by project (e.g., `returnSamples(project.scope = "PMD")`).
- Update tests to cover PMD datasets via the CMD API.
- Archive `parkinsonsMetagenomicData` repository once data is verified in CMD.
- Archive `parkinsonsManualCuration` repository once curation scripts are superseded by `curatedMetagenomicDataCuration`.

### Phase 4: Release Preparation
- Consolidate unified documentation and vignettes (including a PMD-focused vignette within the CMD package).
- Bioconductor submission preparation.
- Release sequence: 1) Merge `pr-325` to `devel`, 2) Release CMD v4.0.0.

---

## Part 4: Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Missing Pre-Release Window** | VERY HIGH | Begin implementation immediately; adhere tightly to phase sequence. |
| **Modifying Released `devel` Branch** | HIGH | Work exclusively on `pr-325` branch for CMD. Add git hooks to protect `devel`. |
| **PMD Data Volume in CMD** | MEDIUM | Verify that the unified DuckDB catalog handles the combined dataset scale; the lake's `version`/`data_type` partitioning and catalog-enumerated Parquet keep query pruning effective. |
| **OmicsMLRepoCuration Incompatibilities** | MEDIUM | Early discussion with Sehyun/Sean/Levi; validate unified schema thoroughly against tools. |
| **Curator Friction** | LOW | Build clean, project-specific Excel templates. Provide clear documentation on the `uncurated_*` pattern. |

---

## Conclusion

This implementation plan integrates PMD data directly into `curatedMetagenomicData`, eliminating the `parkinsonsMetagenomicData` package and the `curatedCore` shared-infrastructure package. The result is a single Bioconductor package with a unified schema, a unified ETL pipeline, and a unified curation workflow — maximizing reuse and minimizing maintenance overhead while preserving the critical pre-release timeline.
