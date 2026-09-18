This wiki documents the design decisions and plan to unify [curatedMetagenomicData 4.0](https://github.com/waldronlab/curatedMetagenomicData/tree/cmd4) and [parkinsonsMetagenomicData](https://github.com/ASAP-MAC/parkinsonsMetagenomicData).

* [[Unification Decisions|UNIFICATION_DECISIONS]] — the six decisions, each with its verified implementation status
* [[Unification Plan|UNIFICATION_PLAN]] — the detailed technical plan, with per-phase caveats

**Last status review: 2026-09-18.** Two things to know before working from these pages:

1. **Decision 6 is superseded.** `curatedMetagenomicDataETL` has been retired in favour of a design that has not yet been chosen. Do not start data-lake or ETL work without checking with @seandavi.
2. **Decision 2 is unresolved.** Per-field vs packed `uncurated_*` columns — the dictionary and the decision record disagree, and curators have been following the decision record.

The critical path for everything here is [PR #325](https://github.com/waldronlab/curatedMetagenomicData/pull/325) (cMD v4.0.0), which is currently CONFLICTING.
