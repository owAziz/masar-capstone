# Day 1 — Lab 01 evidence notes

## Identity

Lab 01, Day 1. Dataset MASAR_SMALL_V1. Workspace `outputs/day01_bronze_qb1fiuqe`. Spark wrote Delta tables in this workspace. The source files under `data/masar-small-v1/` were not edited.

## What ran

`student/masar_labs.ipynb`, Lab 01 cells: source inspection, business-key comparison, Bronze ingest of trips, drivers and GPS events as batch `base_001`, then a second trip delivery as batch `replay_002`, then `verify_bronze`.

## Evidence and interpretation

Source rows: 72 trips, 6 drivers, 216 GPS events. Each trip has three GPS events. No trip is missing a driver, and no GPS event is missing a trip.

`driver_id` has 6 distinct values on the trip file. `trip_id` has 72. I used `trip_id` because one row in this file is one journey, not one driver.

After the replay, Bronze holds 144 trip receipts and 72 distinct trip IDs. Drivers stayed at 6 and GPS events stayed at 216 because those feeds were not delivered again. Trip `SYN_T0001` is present in batches base_001, replay_002. A receipt row is one arrival. A trip ID is one journey.

Observed label issue: 10 trip rows change when the city string is trimmed and title-cased. One example is `' riyadh '`, which becomes `'Riyadh'`. I left those strings unchanged in Bronze.

Two risks, not defects in this run: a later delivery could carry a different fare for the same `trip_id`, and joining the three GPS events before a fare total would change the grain from one trip to one event. The Colab disk also disappears with the runtime, so the handoff archive is the recovery copy.

## Rerun and recovery

A second top-to-bottom run of Day 1 reuses this workspace and does not append another copy of `base_001`. Ingestion time can differ between runs. The business counts should not.

## Decision and next step

Keep both deliveries. Silver, in a later section of this notebook, is where one business row per `trip_id` gets chosen.

## Daily question

The daily answer is in `REFLECTION.md` in this folder.
