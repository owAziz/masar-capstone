# Capstone requirements

The capstone is the same Mini-Lakehouse built across Labs 01–08. It is marked out of 100. Attendance on all five days plus a score of at least 70 is the completion rule in the course materials. This file records what the finished repository has to contain. It is not a grade.

Course: **Modern Data Engineering for AI Systems (SDA-DSC-214)**. Materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Source courses: [masar-ai-data-engineering-ksu](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [masar-modern-data-engineering](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## One notebook

The instructor asked for every lab in the same notebook at submission. That notebook is `student/masar_labs.ipynb`. Keep the executed outputs in the file.

## Lab notes are required

Yes. The written submission checklist asks for all eight lab-note files and all five daily reflections, with your own answers and observed evidence:

- `student/day01/LAB01_NOTES.md` and `LAB02_NOTES.md`, plus `REFLECTION.md`
- `student/day02/LAB03_NOTES.md` and `REFLECTION.md`
- `student/day03/LAB04_NOTES.md` and `REFLECTION.md`
- `student/day04/LAB05_NOTES.md` and `LAB06_NOTES.md`, plus `REFLECTION.md`
- `student/day05/LAB07_NOTES.md` and `LAB08_NOTES.md`, plus `REFLECTION.md`

The five reflections are worth one point each. The lab notes are where each lab's run evidence and interpretation go. An unchanged template does not count. Day 1 through Day 5 notes are in this repository. Day 2 observed 75 Silver trips, SAR 1,875.60, 150 Bronze receipts, and dbt phase rows 72, 72, 75, 75. Day 3 corrected `SYN_T0001` from SAR 18.00 to SAR 23.00. The trip count stayed 75 and the fare total became SAR 1,880.60. Replaying the correction did not make the fare SAR 28.00. Day 4 received 219 deliveries and 217 distinct events. The 82-row candidate failed, 7 rows were quarantined, and a separate 75-row candidate was approved at SAR 1,880.60. Day 5 published 8 products from that approved set. The BI fact is 75 trips and SAR 1,880.60, carrying 217 GPS events. The feature table is 3 city rows at the cutoff, and all 3 future labels are unobserved. The failed release did not move the pointer. The two good release ids are `97e10773773d4873994507fb000daddb` and `b6a7d06008ba4142bfd3fed525e984c1`.

Also required in `student/`:

- `PROJECT_README.md`, linked from this repository's root `README.md`
- `DECISIONS.md` for the architecture choice and the alternative
- `BENCHMARKS.md` for the measured scan and its limits
- `GOVERNANCE.md` from Day 4, covering purpose, ownership, lineage, access and retention

## Points

| Criterion | Points |
|---|---:|
| Business problem, architecture and cost | 10 |
| Bronze, ELT, Silver and dbt | 20 |
| Delta reliability and corrections | 15 |
| Event ingestion | 10 |
| Quality, observability and governance | 15 |
| Gold, AI and BI consumers | 15 |
| Integration, reproducibility and documentation | 10 |
| Five daily evidence-based answers | 5 |
| **Total** | **100** |

A copied expected number without a run does not score. The final products in the course materials reconcile 75 trips, SAR 1,880.60 and 217 distinct location events. Day 1 stops earlier, at 144 trip receipts and 72 distinct trips.

## What stays out of GitHub

Keep the full `dayNN_handoff.zip` in Drive. Do not commit credentials, package caches, broker logs, or the live Delta workspace. The small JSON reports under `student/results/` are the files a reviewer can open without that archive.

The private submission message, when the instructor announces the channel, needs the repository URL, branch, final commit SHA, and `#SDAIAAcademy`. Do not commit the filled private metadata file into the commit whose SHA it names.
