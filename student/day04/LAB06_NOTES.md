# Day 4 — Lab 06 evidence notes

## Identity

Lab 06, Day 4. Same workspace `outputs/day01_bronze_qb1fiuqe`. The quality candidate is a new table. Trusted Silver was not overwritten.

## What ran

`student/masar_labs.ipynb`: `run_quality_lab` after the stream. Great Expectations validated the trusted rows, the mixed candidate, and the rechecked candidate.

## Evidence and interpretation

The mixed candidate had 82 rows and failed. Quarantine holds 7 rows:

- `SYN_BAD004`: INVALID_TIMESTAMP
- `SYN_BAD005`: INVALID_DURATION
- `SYN_BAD006`: INVALID_DISTANCE
- `SYN_BAD007`: INVALID_CITY
- `None`: MISSING_TRIP_ID
- `SYN_BAD002`: INVALID_FARE
- `SYN_BAD003`: UNKNOWN_DRIVER

The approved table has 75 rows and fare total SAR 1880.60. That matches the corrected Silver total. Approval happened only after a new 75-row candidate passed. The failed 82-row batch was not renamed into a success.

A Great Expectations checkpoint is the validation run. It is not the Spark streaming checkpoint from Lab 05.

## Rerun and recovery

A later quality run creates new candidate, quarantine, and approved folders. It should not change the 75 corrected trips already stored in Silver.

## Decision and next step

Block a failed candidate, keep the seven rows with their reasons, and approve only a candidate that passes again. Day 5 can serve from the approved rows.

## Daily question

The daily answer is in `REFLECTION.md` in this folder.
