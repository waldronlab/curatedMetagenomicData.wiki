# Key Unification Decisions

**Date**: 2026-04-17  
**Last Revised**: 2026-07-03  
**Status reviewed**: 2026-10-31  
**Status**: The Bioc 3.24 pre-release window has closed without the merge landing. The target is now Bioc 3.25 (spring 2027); see the 2026-10-31 review below.

---

## Where this actually stands (2026-10-03)

The six decisions below are unchanged and still hold, except where noted. What follows is each one checked against what is actually implemented, so nobody plans against a decision that reality has moved past.

| Decision | Status |
|---|---|
| 1. cMD v4.0.0 schema as foundation | **In flight, on a new branch.** [PR #325](https://github.com/waldronlab/curatedMetagenomicData/pull/325) (CONFLICTING since 2026-06-30, 30 commits behind devel) and [PR #334](https://github.com/waldronlab/curatedMetagenomicData/pull/334) are superseded by the `cmd4-cmgdr` branch (2026-10-31), which keeps their metadata objects and API and replaces the data layer; see the 2026-10-31 review below. |
| 2. Adopt PMD's uncurated metadata pattern | **Contested — needs a decision.** See below. |
| 3. Four-tier schema | **Not implemented.** `cMD_data_dictionary.csv` has 15 columns; neither `project.scope` nor `curation.tier` exists yet. |
| 4. PMD subsumed into cMD; no `curatedCore` | **Partial.** PMD studies are migrating in (16 now in `inst/curated/`); PR #334 inlines `curatedCore`. [parkinsonsMetagenomicData PR #127](https://github.com/ASAP-MAC/parkinsonsMetagenomicData/pull/127) ("integrate curatedCore backend"), which contradicted this decision, was **closed without merging on 2026-10-03**. No repository has been archived yet. |
| 5. Use the pre-release window | **Missed for Bioc 3.24.** Revised target: Bioc 3.25 (spring 2027). The package version on the new branch is 3.99.0 so it becomes 4.0.0 at that release. |
| 6. Unify the ETL via `curatedMetagenomicDataETL` | **Superseded; successor built and live.** Public releases at `cmgd-public.cancerdatasci.org`, published from cdsci-lake by `nextflow_telemetry`, read by the `cmgdr` R client. See the 2026-10-31 review below; the 2026-10-03 description under Decision 6 is out of date. |

### Where this stands (2026-10-31)

**The public backend is live and differs from the 2026-10-03 description.** Releases are at `https://cmgd-public.cancerdatasci.org`, one dataset per pipeline registration (`cmgd_mpa4.2-2.3.0` is current; `cmgd_nextflow-2.2.1` is older; the two HUMAnN datasets are not published yet), each with immutable dated releases found through JSON indexes (no bucket listing). A release carries Parquet tables (`taxonomic_profile_metaphlan`, `taxonomic_profile_bracken`, `resistome`, `marker_abundance`, `marker_presence`, `qc_metrics`, `samples`, and since 2026-10-16 the `sample_metadata_cmd` / `_olm` / `_harmonized` tables), a DuckLake catalog over them, and ready-made per-study files. Samples are keyed by `sample_key` (a readset id); the `samples` table maps them to run accessions. The consumer guide is `nextflow_telemetry/docs/data-access.md`. The `data.cmgd.cancerdatasci.org/cmgd.duckdb` entry point and `nf-etl freeze` described on 2026-10-03 were not what shipped.

**cmgdr is the client.** [seandavi/cmgdr](https://github.com/seandavi/cmgdr) (0.99.1, prepared for Bioconductor, fixture-tested against the publisher's own code) finds releases, verifies downloads, reads per-study files and attaches the catalog. Sean's scope statement in cmgdr issue #4: cmgdr stays low-level and the user-facing package is built on top of it. curatedMetagenomicData 4 imports cmgdr; that needs cmgdr on Bioconductor before 4.0.0 can be released.

**PR #325's data layer targets the retired ETL** (MinIO URL, `src_*` views, `column0` names, `sample_id` key) and does not match the live backend. The `cmd4-cmgdr` branch, started 2026-10-31 from devel, keeps #325's `harmonized_meta` / `all_meta` objects, the preserved user API, vignettes and NEWS, and rewrites the data layer on cmgdr: a pinned dataset and release per package version (`cmdRelease()`), per-study files for `relative_abundance`, `bracken` and `resistome`, the catalog for the marker tables, curated metadata joined to the release by run accession, and `sample_key` as the column identity. `sampleMetadata` stays built from the curation repository; the release's Olm-merged metadata tables are not adopted in 4.0.0. The HUMAnN data types return when those datasets are published; no phylogenetic row tree is attached yet.

**Coverage.** The current release holds 31 studies and 6,317 samples, several under BioProject names with no curation yet, against roughly 93 studies in cMD 3. 4.0.0 will not be corpus-complete regardless of code; shipping it is a separate decision from building it.

### Decision 2 needs resolving: per-field or packed `uncurated_*`?

The data dictionary sanctions exactly one uncurated field — `uncurated_metadata`, a `<;>`-delimited free-text catch-all. Decision 2 as written ("original study fields preserved with an `uncurated_*` prefix") reads as one column per field. Curators followed the decision, not the dictionary, and the corpus has split:

| form | studies |
|---|---|
| no uncurated data | 98 |
| packed `uncurated_metadata` only | 16 |
| per-field `uncurated_<name>` only | 25 |
| both | 1 |

62 distinct `uncurated_*` names are now in use. This was also the cause of the long-running CI failure: 27 of 28 schema-validation errors were per-field `uncurated_*` columns ([issue #151](https://github.com/waldronlab/curatedMetagenomicDataCuration/issues/151), fixed in [PR #157](https://github.com/waldronlab/curatedMetagenomicDataCuration/pull/157), which took errors 28 → 2). That fix exempts the prefix from validation, which **picks the per-field side by default** — so the dictionary should now be updated to match, or the decision revisited.

### Decision 6 is superseded, and its successor is now chosen (2026-10-03)

`curatedMetagenomicDataETL` has been dormant since 2026-03-11, and `nextflow_telemetry/docs/publish-and-catalog-design.md` states that it *"supersedes the experimental `curatedMetagenomicDataETL` approach."* That design explicitly rules out both a separate ETL that discovers outputs by globbing S3 and a `sample_id_map.csv` artifact carried independently of telemetry — the two mechanisms Decision 6 and Phase 2 of the plan rely on.

The architecture question that was open on 2026-09-18 (revive the ETL vs. DuckLake vs. Iceberg) is **settled**. The chosen design, in `seandavi/nextflow_telemetry` (`docs/output-catalog-etl-plan.md`, `docs/output-catalog-etl-design.md`, `docs/data-access.md`):

- **Raw pipeline outputs publish to Cloudflare R2**: `s3://cmgd-raw/cmgd_nextflow/<version>/<sample_id>/…` per [curatedMetagenomicsNextflow PR #80](https://github.com/seandavi/curatedMetagenomicsNextflow/pull/80) (ADR-0015), **merged**; production runs on `-profile alpine,r2` and one real sample verified byte-equivalent to its 2.2.1 GCS output.
- **Internal working lake**: a dedicated cmgd DuckLake (Postgres catalog + Parquet on one R2 bucket/prefix), internal reads over S3.
- **Frozen public tier**: `nf-etl freeze` snapshots the catalog into a `cmgd.duckdb` DuckDB file whose data references resolve over public HTTPS to the *same* R2 Parquet (no data copy, GET-only, no credentials). Consumer entry point: `ATTACH 'https://data.cmgd.cancerdatasci.org/cmgd.duckdb'`; direct Parquet at `https://data.cmgd.cancerdatasci.org/parquet/<table>/version=…/data_type=…/`. Tables and schema are documented in [`docs/data-access.md`](https://github.com/seandavi/nextflow_telemetry/blob/main/docs/data-access.md) (`taxonomic_profile_metaphlan`, `taxonomic_profile_bracken`, `marker_abundance`, `marker_presence`, `resistome`, plus `qc_metrics` and `taxon` dimensions, keyed on `sample_id`).
- No orchestrator: plain scripts on onclappc02, triggered per 500 newly completed samples. Iceberg and reviving the old ETL are out.

**Status caveat:** the public artifact does not exist yet. The build is [nextflow_telemetry #57](https://github.com/seandavi/nextflow_telemetry/issues/57) with phase issues [#152–#157](https://github.com/seandavi/nextflow_telemetry/issues/157), **all open as of 2026-10-03**; every URL in `data-access.md` is marked *(pending)*. The schema and access patterns are declared stable, so cMD code can be written against them now but not run. Note `cmd4.R` on `pr-325` still defaults to `https://minio.cancerdatasci.org/cmgd-export/cmgd.duckdb`, which now returns 404; the default behind the `curatedMetagenomicData.duckdb_url` option must move to the `data.cmgd.cancerdatasci.org` catalog URL when Phase 5 ships.

### Related work landed since

- [Curation PR #158](https://github.com/waldronlab/curatedMetagenomicDataCuration/pull/158) adds `inst/extdata/studies_status.csv`, reconciling the curated corpus against live pipeline telemetry. Of 152 curated studies / 35,388 samples, **6 are fully processed, 22 partial, 109 not processed, and 15 carry no run accessions at all**. It also carries a `source_project` column marking PMD-origin studies.

---

## Rationale

cMD and pMD have diverged but have significant overlap in code base. They use the same upstream Nextflow pipeline but different ETL pipelines, metadata schema, and user-facing functions. They must be unified for future maintainability, uniform user experience, and to support other boutique projects like [curatedFoodMetagenomicData](https://github.com/SegataLab/cFMD). 

## TL;DR

**Foundation**: Use CMD v4.0.0 schema (ontologies, units, validation) as the base.  
**Enhancement**: Add PMD's uncurated metadata pattern (dual-layer: curated + original).  
**Architecture**: Four-tier schema. PMD data is fully integrated into CMD as a tagged subset — there is no separate PMD user package.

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
3. **Project-Specific**: Tagged with `project.scope` (e.g., clinical intervention fields for CMD, Parkinson's-specific fields for PMD datasets). This indicates typical usage and drives UI/Excel templates, but is **NOT** a restriction.
4. **Uncurated**: Preserved as-is from original studies, no validation applied.

## Decision 4: PMD Fully Subsumed into CMD (No Separate PMD Package)

- **Rationale:** Rather than maintaining a separate `parkinsonsMetagenomicData` R package that depends on shared infrastructure, the Parkinson's disease datasets will be integrated directly into `curatedMetagenomicData` as a tagged subset. This eliminates a separate Bioconductor submission and maintenance burden, and makes PMD data immediately accessible to the large existing CMD user base. The `parkinsonsManualCuration` curation scripts will be migrated into the `curatedMetagenomicDataCuration` workflow.
- **Action:**
  - The `parkinsonsMetagenomicData` R package **will not be released as a separate Bioconductor package**.
  - PMD datasets will be curated through `curatedMetagenomicDataCuration` and accessed through `curatedMetagenomicData` (v4.0.0, `pr-325` branch), identifiable via `project.scope = "PMD"` in the metadata.
  - The `parkinsonsManualCuration` scripts will be superseded by the standard `curatedMetagenomicDataCuration` Excel-template-based curation workflow.
  - All shared infrastructure logic (DuckDB connections, TreeSummarizedExperiment assembly, metadata integration) lives **within `curatedMetagenomicData`** itself — there is **no separate `curatedCore` package**.
- **Benefits:** Single package for users, single Bioconductor submission, dramatically reduced maintenance overhead, and no inter-package dependency management.

## Decision 5: Take Advantage of Pre-Release Window

- **Rationale:** CMD v4.0.0 (pr-325) and PMD v0.99.0 are currently unreleased. Modifying them now avoids backward compatibility constraints.
- **Action:** Execute the unification plan before the fall Bioconductor release. Work on CMD must strictly occur on the `pr-325` branch until we are absolutely committed to the fall release plan. The `parkinsonsMetagenomicData` repository will be archived once PMD data is fully integrated into CMD.

## Decision 6: Unify Data Pipeline via `curatedMetagenomicDataETL`

- **Rationale:** The existing [curatedMetagenomicDataETL](https://github.com/seandavi/curatedMetagenomicDataETL) already natively implements advanced data engineering requirements (Hive partitioning, `.duckdb` catalogs, MinIO/S3 export). The PMD-specific `parquet_generation` prototype is redundant.
- **Action:** Archive [parquet_generation](https://github.com/ASAP-MAC/parquet_generation) and migrate PMD's configurations to [curatedMetagenomicDataETL](https://github.com/seandavi/curatedMetagenomicDataETL) to centralize all data transformation logic.

---

## Success Metrics

**Technical & Governance:**
- PMD datasets fully accessible through `curatedMetagenomicData` v4.0.0, queryable via `returnSamples(project.scope = "PMD")` or equivalent.
- Both CMD and PMD datasets utilize the CMD v4.0.0-based unified schema.
- Single curation workflow (`curatedMetagenomicDataCuration`) for both CMD and PMD datasets.
- Seamless addition of new datasets moving forward.

**User Experience:**
- After the fall Bioconductor release, the main differences users will notice are:
  1. new metadata schema and fields,
  2. access to both harmonized (curated) and study-specific (uncurated) metadata,
  3. Parkinson's disease datasets available directly within `curatedMetagenomicData`,
  4. increased capabilities of `returnSamples` function and options for retrieving a single feature across many samples.
