# Governance evidence

## Dataset and ownership

The dataset is the supplied synthetic fixture MASAR_SMALL_V1. I am using it for this course project. It does not contain a real customer's name, phone number, or personal GPS trace. The source files stay under `data/masar-small-v1/`.

## Lineage and access

Bronze keeps each file delivery. Silver keeps one row per `trip_id`. Day 3 changed `SYN_T0001` from SAR 18.00 to SAR 23.00 and left the earlier Delta version readable. Day 4's Kafka stream is a separate path from the Day 1 GPS table: 219 deliveries became 217 distinct events. The quality gate then blocked an 82-row candidate, quarantined 7 rows, and approved 75 rows.

The notebook runs locally. I am not publishing broker logs, package caches, or the live Delta files. A reviewer can read the small reports and this notebook. Raw identifiers stay in the lab tables. A later serving table should expose the trip summary, not every receipt.

Day 5 points `reports/day05_gold_latest.json` at one complete release, `b6a7d06008ba4142bfd3fed525e984c1`. The failed candidate left a partial table and did not move that pointer. I did not train a model. The feature rows only use trips that were already available at the cutoff. A null future label means the next hour is unobserved, not that the city had zero trips.

## Quality and retention

Quarantine evidence is `student/results/day05/day01_bronze_qb1fiuqe/reports/day04_quality/2cd469f2af374a76a72723bdcc4f824f/quality.json`. The failed candidate was not promoted. VACUUM in Day 3 was a dry run and deleted 0 files, with a 168-hour retention setting on that copy. The handoff archive is the recovery copy for the next session. This note is a project decision, not a legal or compliance certificate.
