# Day 4 — Lab 05 evidence notes

## Identity

Lab 05, Day 4. Dataset MASAR_SMALL_V1. Workspace `outputs/day01_bronze_qb1fiuqe`. The GPS source files were not edited. Kafka ran as a local broker on this machine.

## What ran

`student/masar_labs.ipynb`, Day 4 section: `start_kafka` and `run_stream_lab`. One new topic, four phases, one checkpoint.

## Evidence and interpretation

- `base`: 216 deliveries, 216 distinct events
- `restart`: 216 deliveries, 216 distinct events
- `replay`: 218 deliveries, 216 distinct events
- `late`: 219 deliveries, 217 distinct events

The final counts are 219 deliveries and 217 distinct `event_id` values. The two replayed messages added deliveries without adding events. The late message added one new event, `SYN_E_LATE001`, even though its event time is old.

All four phases used the same query id `5cf8244d-403d-4ae6-b538-71de3e8e610a`. They used 4 execution ids. The restart kept the checkpoint and did not publish new messages, so the counts stayed at 216 and 216. A Kafka offset identifies a delivery. `event_id` identifies the business event.

These stream receipts are separate from the Day 1 GPS table. Adding those 216 rows again would double-count the base events.

## Rerun and recovery

Running the whole streaming cell again starts another topic and checkpoint. The restart inside the cell is the resume test. If the broker process is gone, Day 4 has to start from the Day 3 tables with a new topic. The old checkpoint must not be pointed at an empty topic.

## Decision and next step

Keep the raw deliveries, then read the distinct-event snapshot downstream. Lab 06 decides which trip rows are allowed to move forward.

## Daily question

The daily answer is in `REFLECTION.md` in this folder.
