# Masar Mini-Lakehouse

Trip files arrive twice, late trips show up on a later day, and one fare is corrected. The pipeline keeps every delivery and still reports one trip count.

PySpark, Delta Lake, dbt, Kafka, and Great Expectations. All five days are in one notebook.

**Modern Data Engineering for AI Systems (SDA-DSC-214)**  
SDAIA Academy · King Saud University  
Abdulaziz Al-Abdulkareem · https://github.com/owAziz  
[SDAIA Academy on GitHub](https://github.com/SDAIAAcademy) · #SDAIAAcademy

Course materials by Meaad Al-Marri.  
[Course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) · [Original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering)

---

## What it does

- Lands raw files in Delta Bronze and keeps both deliveries of the same trips
- Builds one Silver row per `trip_id`, including three late trips, and checks the same rules in dbt
- Applies one approved fare correction without adding the difference a second time
- Reads GPS events from Kafka and resumes from the same checkpoint
- Rejects an 82-row candidate, quarantines the 7 bad rows, and approves a clean 75-row table
- Publishes eight Gold products. The feature table is three cities at the cutoff, and the future labels stay unobserved

The write-up is [student/PROJECT_README.md](student/PROJECT_README.md). Architecture, cost, and governance are in [student/DECISIONS.md](student/DECISIONS.md), [student/BENCHMARKS.md](student/BENCHMARKS.md), and [student/GOVERNANCE.md](student/GOVERNANCE.md).

## Dataset

Fixed synthetic fixture `MASAR_SMALL_V1` for a fictional transport company. No personal GPS traces were added.

## How to run

The executed notebook is [student/masar_labs.ipynb](student/masar_labs.ipynb). The cells import the course package, so a fresh run needs a checkout of the course repository, Python 3.12, and Java 17.

```
jupyter notebook student/masar_labs.ipynb
```

Run the cells top to bottom. Day 1 does not restore an earlier handoff. The full runtime archive stays in Drive. This repository keeps the notebook outputs and the small reports under `student/results/day05/`.

## Results

| Stage | Observed result |
|---|---|
| Bronze | 144 trip receipts, 72 trips, 6 drivers, 216 GPS events |
| Silver and dbt | 75 trips, SAR 1,875.60; dbt phase rows 72, 72, 75, 75 |
| Delta correction | `SYN_T0001` fare SAR 23.00; 75 trips; SAR 1,880.60 |
| Kafka | 219 deliveries, 217 distinct events |
| Quality | 82-row candidate rejected, 7 quarantined, 75 approved |
| Gold, BI, and features | 8 products; 75 trips; SAR 1,880.60; 217 events; 3 feature rows; 3 unobserved labels |

City totals: Dammam 25 trips / SAR 670.40, Jeddah 25 / SAR 625.20, Riyadh 25 / SAR 585.00.

Reports:

- `student/results/day05/day01_bronze_qb1fiuqe/reports/bronze.json`
- `student/results/day05/day01_bronze_qb1fiuqe/reports/day02_silver.json`
- `student/results/day05/dbt_validation_w1wqrgbe/reports/dbt_attempt.json`
- `student/results/day05/day01_bronze_qb1fiuqe/reports/day03_transactions.json`
- `student/results/day05/day01_bronze_qb1fiuqe/reports/day04_stream_latest.json`
- `student/results/day05/day01_bronze_qb1fiuqe/reports/day04_quality_latest.json`
- `student/results/day05/day01_bronze_qb1fiuqe/reports/day05_serving_latest.json`

Final CSV exports are in `student/results/day05/day01_bronze_qb1fiuqe/reports/serving/f7280e60018b41bba200093550bf86dc/`.

## Pipeline

1. Bronze ingest of trips, drivers, and GPS events, then a second trip delivery
2. Typed staging, one Silver row per `trip_id`, and a separate dbt run
3. Revision-aware fare correction, a rejected write, and a sandbox recovery
4. Kafka producer and consumer, checkpoint restart, then a Great Expectations gate
5. Gold release, a failed candidate that does not move the pointer, then BI and feature exports

Daily notes are in `student/day01/` through `student/day05/`.

## How this is graded

100 points. Attendance on all five days plus at least 70 points is the completion rule in the course materials.

1. **Business problem, architecture and cost (10)** — problem, Lakehouse versus warehouse, cost assumptions, diagram.
2. **Bronze, ELT, Silver and dbt (20)** — raw evidence, types, duplicates and late arrivals, dbt models and tests.
3. **Delta reliability and corrections (15)** — transactions, a rejected write, revision replay, history and recovery.
4. **Event ingestion (10)** — Kafka producer and consumer, checkpoint restart, delivery versus event identity.
5. **Quality, observability and governance (15)** — Great Expectations, quarantine and revalidation, monitoring, ownership.
6. **Gold, AI and BI consumers (15)** — eight product contracts, reconciled BI totals, time-aware features, unobserved labels.
7. **Integration, reproducibility and documentation (10)** — run order, restore, failed-candidate recovery, this README.
8. **Five daily evidence-based answers (5)** — one point per day, in `student/dayNN/REFLECTION.md`.

## Course

Notebooks and slides: [masar-ai-data-engineering-ksu](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)
