# Key Unification Decisions

**Date**: 2026-04-17  
**Status**: Pre-Release Opportunity Window (before fall Bioconductor release)

---

## Rationale

cMD and pMD have diverged but have significant overlap in code base. They use the same upstream Nextflow pipeline but different ETL pipelines, metadata schema, and user-facing functions. They must be unified for future maintainability, uniform user experience, and to support other boutique projects like [curatedFoodMetagenomicData](https://github.com/SegataLab/cFMD). 

## TL;DR

**Foundation**: Use CMD v4.0.0 schema (ontologies, units, validation) as the base.  
**Enhancement**: Add PMD's uncurated metadata pattern (dual-layer: curated + original).  
**Timeline**: Complete 2 months before both packages are released in October 2026.  
**Architecture**: Four-tier schema + shared `curatedCore` package.

*(Note: For comprehensive technical blueprints, data dictionaries, and step-by-step implementation plans, please refer to [UNIFICATION_PLAN.md](https://github.com/waldronlab/curatedMetagenomicData/wiki/UNIFICATION_PLAN).)*

---

## Decision 1: CMD v4.0.0 Schema as Foundation 

- **Rationale:** CMD v4.0.0 represents a significant cleanup and improvement over v3.x, featuring rigorous ontology integration (EFO, NCIT, UBERON) via OLS, explicit unit specifications, and clean field naming conventions.
- **Action:** PMD will adopt CMD v4.0.0's schema structure, gaining its ontology-backed validation. All future packages will use CMD v4.0.0 as the starting point.
- **Benefits:** Better standardization, cross-study analyses enabled by controlled vocabularies, and improved data quality.

## Decision 2: Adopt PMD's Uncurated Metadata Pattern 

- **Rationale:** Original study metadata often contains valuable condition-specific information (e.g., UPDRS scores for Parkinson's, tumor staging for cancer) not present in the core schema. CMD curators afraid of losing valuable data from a dataset seek to expand the schema even for data only found in one dataset, leading to schema explosion. Uncurated data can always be transformed by a user script so it is valuable to keep available.
- **Action:** Both CMD and PMD will support a dual-layer metadata architecture:
  - **Layer 1 (Curated)**: Validated against the unified schema.
  - **Layer 2 (Uncurated)**: Original study fields preserved with an `uncurated_*` prefix.
- **Benefits:** Provides researchers flexibility to use standard or study-specific fields, ensures transparency of original data capture, and supports retrospective harmonization as standards evolve.

## Decision 3: Four-Tier Schema Architecture 

- **Rationale:** To balance universal requirements with project-specific flexibility without creating schema fragmentation.
- **Action:** The metadata dictionary will be structured into four tiers:
1. **Universal Core**: Required for ALL projects (e.g., `study_name`, `sample_id`, `age`).
2. **Extended Common**: Optional shared fields (e.g., `disease`, `country`).
3. **Project-Specific**: Tagged with `project.scope` (e.g., clinical intervention fields for CMD). This indicates typical usage and drives UI/Excel templates, but is **NOT** a restriction (e.g., PMD can use CMD fields if relevant).
4. **Uncurated**: Preserved as-is from original studies, no validation applied.

## Decision 4: Shared Infrastructure Package (curatedCore)

- **Rationale:** Approximately 70% of the core software logic (DuckDB connections, TreeSummarizedExperiment assembly, metadata integration) is duplicated between CMD and PMD. A "core" shared infrastructure will be more maintainable and will support creation of an ecosystem of curated data packages with a shared logic for curators, developers, and users.
- **Action:** Extract this logic into a shared R package (`curatedCore`) that both user packages will depend on. (See `UNIFICATION_PLAN.md` for repo structure details).
- **Benefits:** Reduces maintenance burden, ensures consistent behavior, and allows future packages to adopt the framework immediately.

## Decision 5: Take Advantage of Pre-Release Window

- **Rationale:** CMD v4.0.0 (pr-325) and PMD v0.99.0 are currently unreleased. Modifying them now avoids backward compatibility constraints.
- **Action:** Execute the unification plan by August 8 2026 (a little breathing room before the fall semester starts and before the October 2026 Bioconductor release). Work on CMD must strictly occur on the `pr-325` branch until we are absolutely committed to the fall release plan.

## Decision 6: Unify Data Pipeline via `curatedMetagenomicDataETL`

- **Rationale:** The existing [curatedMetagenomicDataETL](https://github.com/seandavi/curatedMetagenomicDataETL) already natively implements advanced data engineering requirements (Hive partitioning, `.duckdb` catalogs, MinIO/S3 export). The PMD-specific `parquet_generation` prototype is redundant.
- **Action:** Archive [parquet_generation](https://github.com/ASAP-MAC/parquet_generation) and migrate PMD's configurations to [curatedMetagenomicDataETL](https://github.com/seandavi/curatedMetagenomicDataETL) to centralize all data transformation logic.

---

## Success Metrics

**Technical & Governance:**
- 50% reduction in duplicated code via `curatedCore`.
- Both packages successfully utilize the CMD v4.0.0-based unified schema.
- Single curation workflow and established schema governance for both projects.
- Seamless addition of new datasets moving forward.

**User Experience:**
- After the fall Bioconductor release, the main differences users will notice are:
  1. new metadata schema and fields,
  2. access to both harmonized (curated) and study-specific (uncurated) metadata.
  3. increased capabilities of returnSamples function and options for retreiving a single feature across many samples.

