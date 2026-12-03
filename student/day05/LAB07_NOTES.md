# Day 5 — Lab 07 notes

## What I was looking at

Lab 07, same workspace `outputs/day01_bronze_qb1fiuqe`. The inputs were the Day 4 approved trips and the distinct-event snapshot, not the quarantined candidate and not the Day 1 GPS table.

## What the run did

`run_recovery_exercise` built a release, failed a second candidate on purpose, then built again. The two good release ids are `97e10773773d4873994507fb000daddb` and `b6a7d06008ba4142bfd3fed525e984c1`. The checks were {"content_equal": true, "injected_failure_observed": true, "previous_release_preserved": true, "rebuild_has_new_identity": true}.

The selected release has these tables:

- `ai.zone_hourly_features`: 3 rows
- `ai.zone_hourly_labels`: 3 rows
- `bi.dim_date`: 3 rows
- `bi.dim_driver`: 6 rows
- `bi.dim_zone`: 3 rows
- `bi.fact_trips`: 75 rows
- `gold.driver_daily`: 18 rows
- `gold.zone_hourly_demand`: 75 rows

The failed candidate left a partial table on disk. The pointer file did not move to it. I can still read the earlier good release. The second good release has the same business contents and a different id. This was one Spark session, not a machine crash.

## What I decided

Point readers at a complete release id. A folder of leftover files from the failed build is not a release.
