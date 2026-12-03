# My Masar Mini-Lakehouse project

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

The company receives trip files, driver records and location events. The same trip file can arrive twice. If every receipt is counted as a new trip, the city totals are inflated. Later days also have to handle late trips and fare corrections. The project has to keep the arrivals and still produce one defensible trip count.

## Architecture

All labs are in one notebook, `student/masar_labs.ipynb`. Day 1 lands the raw files in Delta Bronze and records where each delivery came from. Spark does the work in the notebook session. The Delta tables live in the local workspace `outputs/day01_bronze_qb1fiuqe`. The recovery copy is `outputs/day01_handoff.zip`, which has to be kept outside the runtime because a Colab disk does not survive a reset. Day 2 adds typed staging, one Silver row per trip_id, and a separate dbt run with the same rules. Day 3 applies one approved fare correction and keeps the earlier Delta version readable. Day 4 receives GPS events through Kafka and blocks a contaminated trip candidate until a clean one passes. Gold is a later section of this same notebook.

## How to run

Open `student/masar_labs.ipynb` from the course repository and run it from the top. Day 1 does not restore an earlier handoff. The environment target is Python 3.12 and Java 17, with the pinned PySpark and Delta versions checked by the setup cell.

## My observed results

| Stage | My observed result | Evidence path |
|---|---|---|
| Bronze | 144 trip receipts, 72 unique trips, 6 drivers, 216 GPS events | `outputs/day01_bronze_qb1fiuqe/reports/bronze.json` |
| Silver and dbt | 75 trips, SAR 1875.60, Bronze receipts 150; dbt rows [72, 72, 75, 75] | `outputs/day01_bronze_qb1fiuqe/reports/day02_silver.json` |
| Delta correction | 75 trips, SAR 1880.60; SYN_T0001 fare 23.00 | `outputs/day01_bronze_qb1fiuqe/reports/day03_transactions.json` |
| Streaming and quality | 219 deliveries, 217 events; candidate 82 rejected, quarantine 7, approved 75 | `outputs/day01_bronze_qb1fiuqe/reports/day04_quality_latest.json` |
| AI/BI and final release | Not run yet |  |

## Five daily reflections

Day 1: [day01/REFLECTION.md](day01/REFLECTION.md). Day 2: [day02/REFLECTION.md](day02/REFLECTION.md). Day 3: [day03/REFLECTION.md](day03/REFLECTION.md). Day 4: [day04/REFLECTION.md](day04/REFLECTION.md). Day 5 is not written yet.

## Governance and limitations

The dataset is the supplied synthetic fixture. I did not add personal GPS traces. Day 1 records source file, checksum, batch id and ingestion time. Access control, ownership and retention for a real feed are not decided yet. The local scan does not show production scale, and no model was trained.

## Final version

Repository URL: complete before submission.

Branch: main, unless another branch is agreed.

Commit SHA: copy the final commit ID.
