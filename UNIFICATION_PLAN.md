# Schema and Software Divergence Analysis & Technical Plan

**Date**: 2026-04-17  
**Status**: Pre-Release Unification Opportunity

This document serves as the comprehensive technical blueprint for AI agents and engineers executing the unification. For a high-level executive summary of the "why" and "what", refer to `UNIFICATION_DECISIONS.md`.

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

**Strategic Advantage:** This pre-release window provides a unique 3-month opportunity to unify both packages BEFORE they establish incompatible user bases. Once CMD v4.0.0 is released, complexity increases significantly.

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
- **Project-Specific** -> `project.scope = "CMD"`, `curation.tier = "project_specific"`
- **Extended Common** (Used by 2+ projects) -> `project.scope = "CMD;IBD"`, `curation.tier = "extended_common"`
- **Universal Core** (Fundamental to all) -> `project.scope = "ALL"`, `curation.tier = "universal_core"`, `required = "required"`

### `curatedCore` Repository Architecture

**Recommendation: Separate Repository**
This is the recommended standard R package dependency model (Bioconductor-friendly).

```text
/Users/Levi/git/
├── cpmd/
│   ├── curatedMetagenomicData/
│   ├── curatedMetagenomicDataCuration/
│   ├── parkinsonsMetagenomicData/
│   └── parkinsonsManualCuration/
└── curatedCore/               # Separate repo
    ├── R/
    │   ├── duckdb-connection.R
    │   ├── parquet-views.R
    │   ├── metadata-integration.R
    │   ├── tse-assembly.R
    │   └── validation-wrappers.R
    ├── inst/extdata/
    │   └── unified_data_dictionary.csv
    └── tests/
```

### Data Generation Architecture (Parquet & DuckDB)
- **Unified ETL Pipeline**: `curatedMetagenomicDataETL` pulls Nextflow outputs, transforms them into Hive partitioned Parquet files on MinIO, and publishes a `.duckdb` catalog.
- **Sorting**: Ensure ETL pipeline sorts outputs by `feature_id` to allow DuckDB zone maps to optimize feature-slicing queries at massive scales.

---

## Part 3: Accelerated Implementation Plan

### Phase 0: Test Coverage and Preparation
**Step 0.1: Establish Baseline**
- Ensure good test suite coverage for both CMD and PMD to prevent regressions during the unification process.

### Phase 1: Schema Harmonization
**Step 1.1: Extend CMD v4.0.0 Dictionary**
- **File:** `curatedMetagenomicDataCuration/inst/extdata/cMD_data_dictionary.csv`
- Add PMD fields: `BioProject`, `BioSample`, `host_species`, `curation_id`.
- Add `project.scope` and `curation.tier` columns. Document `uncurated_*` pattern.
**Step 1.2: Update Validation Functions**
- **File:** `curatedMetagenomicDataCuration/R/workflow_validation_helpers.R`
- Filter dictionary by `project.scope`, skip validation for `uncurated_*` fields.
**Step 1.3: Update PMD to Use Schema**
- Replace `parkinsonsMetagenomicData/inst/extdata/data_dictionary.csv`. Use CMD v4.0.0 field names and preserve original fields as `uncurated_*`.
**Step 1.4: Update `pr-325` Metadata Exports**
- Update `harmonized_meta.csv` and `all_meta.csv` logic in CMD `pr-325` branch to support uncurated columns.

### Phase 2: Create Shared Infrastructure & Unified ETL
**Step 2.1: Initialize `curatedCore` Package**
- Run `usethis::create_package("curatedCore")` outside the `cpmd` dir if utilizing independent repos.
**Step 2.2: Extract Shared Logic**
- Extract DuckDB connection, TSE assembly, and metadata integration functions directly from the `curatedMetagenomicData` `pr-325` branch (specifically `R/cmd4.R`), and write tests.
**Step 2.3: Add Missing PMD Samples to ETL**
- Archive `parquet_generation` (its separate configurations are no longer needed as PMD will use the unified ETL process).
- Find the PMD samples at `https://github.com/ASAP-MAC/parkinsonsManualCuration`.
- Check which PMD samples are already in `curatedMetagenomicDataETL` (e.g. in `sample_id_map.csv`), and create a PR to add missing PMD samples.
- Ensure the PMD samples are processed by the upstream `curatedMetagenomicsNextflow` pipeline, making sure the Nextflow sample sheet uses the exact `sample_id` format defined in `sample_id_map.csv` (UUIDs without dashes).
- Re-run the ETL to generate PMD Parquet files on the MinIO server.

### Phase 3: Integrate CMD pr-325
- **Crucial Priority**: Refactor CMD first because there are no current barriers, and working on the `pr-325` branch does not present risk to active users.
- Add `curatedCore` dependency to `pr-325` branch.
- Replace internal functions (which were extracted in Step 2.2) with `curatedCore` calls. Update tests.
- *Crucial: Do not modify `devel` branch.*

### Phase 4: Integrate PMD
- Add `curatedCore` dependency to PMD (in a new branch).
- Replace internal functions with `curatedCore` calls.
- Add GitHub Actions validation workflow for PMD.

### Phase 5: Release Preparation
- Consolidate unified documentation and vignettes.
- Bioconductor submission preparation.
- Release sequence: 1) `curatedCore`, 2) Release PMD v0.99.0, 3) Merge `pr-325` to `devel`.

---

## Part 4: Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Missing Pre-Release Window** | VERY HIGH | Begin implementation immediately; adhere tightly to phase sequence. |
| **Modifying Released `devel` Branch** | HIGH | Work exclusively on `pr-325` branch for CMD. Add git hooks to protect `devel`. |
| **OmicsMLRepoCuration Incompatibilities** | MEDIUM | Early discussion with Sehyun/Sean/Levi; validate unified schema thoroughly against tools. |
| **Curator Friction** | LOW | Build clean, project-specific Excel templates. Provide clear documentation on the `uncurated_*` pattern. |

---

## Conclusion

This implementation plan leverages the shared infrastructure package to significantly reduce maintenance costs (~40% code reduction). The shared `curatedCore` combined with the unified data dictionary enables immediate scalability for future microbiome analysis packages while preserving the critical pre-release timeline.
