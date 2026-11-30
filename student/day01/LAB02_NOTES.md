# Day 1 — Lab 02 evidence notes

## Identity

Lab 02, Day 1. Same workspace as Lab 01: `outputs/day01_bronze_qb1fiuqe`. The scan uses the original trip CSV and Delta version 0 of the trips table.

## What ran

`student/masar_labs.ipynb`, Lab 02 cell: `cost_report()` and `benchmark(..., repetitions=4)`.

## Evidence and interpretation

Cost assumptions, in hypothetical teaching units, not currency: 30 days, 4 cores, 0.50 per core-hour, 100 GiB at 0.20 per GiB, 2 work hours per day, 0.25 startup hours per day, and 30 extra units per month for the scheduled case. Under those assumptions the always-on total is 1460.00 and the scheduled total is 185.0000. The difference is 1275.0000. The stated break-even is 23.25 work hours per day. At 23.75 work hours the scheduled case is no longer cheaper, so a nearly all-day workload would reverse the scheduling decision. Storage is the same in both cases, so it does not decide the comparison.

The scan population is 72 rows on both sides. Both queries returned 72 rows and a fare total of 1794.60. CSV timing: median 0.4160s, min 0.3460s, max 0.4371s across 4 measured repeats. Delta version 0 timing: median 2.2896s, min 2.1827s, max 2.4841s across 4 measured repeats. The timer covers query construction, planning, the Spark action and collect. It excludes session startup and ingestion. There is one warm-up per variant and no explicit DataFrame cache. These timings are local observations on a tiny file. I am not treating the faster side as a general speed ranking.

## Rerun and recovery

Repeating the benchmark can change the seconds. It should not change the row count or the fare total. The cost totals change only if the assumptions change.

## Decision and next step

For this exercise I would schedule compute and keep durable storage, because the stated workload is 2 hours per day. I would reopen that choice if the work ran for most of the day. The architecture note is in `student/DECISIONS.md`.

## Daily question

The daily answer is in `REFLECTION.md` in this folder.
