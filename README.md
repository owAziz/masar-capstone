# Masar Mini-Lakehouse

Abdulaziz Al-Abdulkareem · https://github.com/owAziz

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

The company receives trip files, driver records and location events. The same trip file can arrive twice. If every receipt is counted as a new trip, the city totals are inflated. Later days also have to handle late trips and fare corrections. The project has to keep the arrivals and still produce one defensible trip count.

## Architecture

All labs are in one notebook, [masar_labs.ipynb](masar_labs.ipynb). Day 1 lands the raw files in Delta Bronze and records where each delivery came from. Spark does the work in the notebook session. The Delta tables were written in the local workspace `outputs/day01_bronze_qb1fiuqe`. The reports saved from that run are in [results](results/). The recovery copy is `outputs/day01_handoff.zip`, which stays in Drive because a Colab disk does not survive a reset. Day 2 adds typed staging, one Silver row per trip_id, and a separate dbt run with the same rules. Day 3 applies one approved fare correction and keeps the earlier Delta version readable. Day 4 receives GPS events through Kafka and blocks a contaminated trip candidate until a clean one passes. Day 5 publishes eight Gold tables from the approved trips and the 217 events. A failed build does not move the release pointer. The BI total stays 75 trips and SAR 1880.60. The feature table is three city rows at the cutoff, and the future labels stay unobserved.

The architecture choice is in [student/DECISIONS.md](student/DECISIONS.md). The scan and cost assumptions are in [student/BENCHMARKS.md](student/BENCHMARKS.md).

## How to run

The notebook in this repository already has the executed outputs. To run it again, open `masar_labs.ipynb` from a checkout of the course repository, because the cells import the course package. Day 1 does not restore an earlier handoff. The environment target is Python 3.12 and Java 17, with the pinned PySpark and Delta versions checked by the setup cell.

## Observed results

| Stage | Observed result | Evidence |
|---|---|---|
| Bronze | 144 trip receipts, 72 unique trips, 6 drivers, 216 GPS events | [results/bronze.json](results/bronze.json) |
| Silver and dbt | 75 trips, SAR 1875.60, Bronze receipts 150; dbt rows [72, 72, 75, 75] | [results/day02_silver.json](results/day02_silver.json), [results/dbt_attempt.json](results/dbt_attempt.json) |
| Delta correction | 75 trips, SAR 1880.60; SYN_T0001 fare 23.00 | [results/day03_transactions.json](results/day03_transactions.json) |
| Streaming and quality | 219 deliveries, 217 events; candidate 82 rejected, quarantine 7, approved 75 | [results/day04_stream_latest.json](results/day04_stream_latest.json), [results/day04_quality_latest.json](results/day04_quality_latest.json) |
| AI/BI and final release | 8 products; 75 trips, SAR 1880.60, 217 events; 3 feature rows, 3 unobserved labels | [results/day05_serving_latest.json](results/day05_serving_latest.json) |

The eight CSV exports are in [results/serving](results/serving/).

## Daily reflections

- Day 1: [student/day01/REFLECTION.md](student/day01/REFLECTION.md)
- Day 2: [student/day02/REFLECTION.md](student/day02/REFLECTION.md)
- Day 3: [student/day03/REFLECTION.md](student/day03/REFLECTION.md)
- Day 4: [student/day04/REFLECTION.md](student/day04/REFLECTION.md)
- Day 5: [student/day05/REFLECTION.md](student/day05/REFLECTION.md)

Lab notes for Labs 01–08 are in those same day folders.

## Governance and limitations

The dataset is the supplied synthetic fixture. I did not add personal GPS traces. Day 1 records source file, checksum, batch id and ingestion time. Ownership, lineage, access and retention for this synthetic project are in [student/GOVERNANCE.md](student/GOVERNANCE.md). The local scan does not show production scale, and no model was trained. The release pointer is a local file, not a multi-table transaction.

## Repository

https://github.com/owAziz/masar-capstone

Branch: main. The commit SHA for the private submission is the latest commit on that branch.
