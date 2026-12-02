# Day 3 — Lab 04 evidence notes

## Identity

Lab 04, Day 3, parts 04a and 04b. Dataset MASAR_SMALL_V1. Workspace `outputs/day01_bronze_qb1fiuqe`. The source files under `data/masar-small-v1/` were not edited.

## What ran

`student/masar_labs.ipynb`, Day 3 section: `run_transactions_lab` and `run_maintenance_lab`. Maintenance used new copies under `sandbox/day03/`. The continuing Silver table was not deleted or schema-changed.

## Evidence and interpretation

`SYN_T0001` is SAR 18.00 in Delta version 1 and SAR 23.00 in the current table. Silver still has 75 trips. The fare total is SAR 1880.60, which is SAR 5.00 more than the Day 2 total of 1,875.60. The replay of revision 2 leaves that fare at 23.00. It does not become 28.00.

The same-revision probe that offered SAR 24.00 was rejected before MERGE. The mixed append of a valid probe and `SYN_BAD002` was rejected as a constraint violation, and `committed_table_unchanged` is True.

On a separate copy, an unexpected `surcharge_sar` column was rejected. Allowing that field for one write left 75 trips, 74 null surcharges, and one surcharge of SAR 2.00. That field is not a change to `fare_sar`. The original Silver schema is unchanged.

Compaction on its own copy changed the file count from 4 to 1. Business rows stayed the same. I am not treating that as a speed claim.

The recovery copy went from 75 rows to 74 after deleting `SYN_T0001`, then back to 75 at Delta version 2. Restore added a later commit. It did not rewind the version number. VACUUM was a dry run with retention 168 hours and deleted 0 files.

## Rerun and recovery

Running 04a again reads the corrected table. It does not apply the SAR 5 difference a second time. 04b makes fresh copies. The handoff for Day 4 has to include this Silver table, not only the Day 2 archive.

## Decision and next step

Keep the source revision separate from the Delta version. A newer revision can replace a business value. An older one cannot, and a conflict at the same revision stops for investigation.

## Daily question

The daily answer is in `REFLECTION.md` in this folder.
