# Day 2 — Lab 03 evidence notes

## Identity

Lab 03, Day 2, parts 03a and 03b, plus the dbt run in the same notebook. Dataset MASAR_SMALL_V1. Workspace `outputs/day01_bronze_qb1fiuqe`. The source files under `data/masar-small-v1/` were not edited.

## What ran

`student/masar_labs.ipynb`, Day 2 section: `run_staging_lab`, `run_incremental_lab`, and `run_dbt_lab`. dbt used an isolated copy of the Day 1 Bronze snapshots. Its report is `student/results/day05/dbt_validation_w1wqrgbe/reports/dbt_attempt.json`.

## Evidence and interpretation

Staging kept the Day 1 grain. Counts: 144 trip receipts, 6 drivers, 216 GPS events. Typing standardized known city labels and parsed timestamps. It did not collapse the two receipts of the same trip. The sample still shows `SYN_T0001` more than once, with fare 18.00 on both receipts.

The business key is `trip_id`. My PySpark aggregate after the merge counted 75 distinct trips and a fare total of SAR 1875.60. Bronze receipts ended at 150.

The five scenarios, read from `reports/day02_silver.json`:

- `base_and_replay`: 144 Bronze receipts, 72 Silver trips
- `same_input_rerun`: 144 Bronze receipts, 72 Silver trips
- `late_batch`: 147 Bronze receipts, 75 Silver trips
- `same_batch_retry`: 147 Bronze receipts, 75 Silver trips
- `intentional_redelivery`: 150 Bronze receipts, 75 Silver trips

The same-batch retry left both counts unchanged. The new batch id `late_replay_004` added three Bronze receipts and no Silver trips. That is the answer to the daily question: 75 does not become 78.

Trips by local start date: 2026-06-01 has 27, 2026-06-02 has 24, 2026-06-03 has 24. The three late trips belong on June 1 even though the scenario delivers them later. A filter on today's date would not be the same thing as a filter on when the row arrived.

dbt status `PASSED_DBT_NATIVE`. Phases: base 72 trips / SAR 1794.60, rerun 72 trips / SAR 1794.60, late 75 trips / SAR 1875.60, late_replay 75 trips / SAR 1875.60. The rerun and the late replay keep the business totals. GPS stays off the fare total. Joining the three events per trip before summing fares would triple the base fares.

## Rerun and recovery

Running Lab 03b again reads the existing Silver table back. It does not append another copy of the late trips. dbt can be run again in a new isolated workspace. The continuing Silver table for Day 3 is the one in `outputs/day01_bronze_qb1fiuqe`, not the dbt copy.

## Decision and next step

Keep one Silver row per `trip_id`. Day 3 is where a changed fare becomes a correction, instead of being rejected as a conflicting payload.

## Daily question

The daily answer is in `REFLECTION.md` in this folder.
