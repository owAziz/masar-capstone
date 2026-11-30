# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

There are 72 business trips. trip_id stays at 72 after the second delivery, so the extra rows are not new journeys. Bronze has 144 trip receipts because the same file arrived twice, once as batch base_001 and again as batch replay_002. I keep both receipts because a receipt records an arrival. The source file, checksum, batch id and ingestion time are how I can explain that repeated arrival. Choosing one business row per trip is a Silver rule, not something to hide inside Bronze.

## Evidence from my run

Lab 01 printed bronze_trip_receipts 144, unique_trips 72, drivers 6 and gps_events 216. The first trip_id in the sample appears under both _batch_id base_001 and replay_002. Those counts are in the Bronze report written for this workspace.

## What I corrected after discussion

No correction. The model answer matches this run: 72 business trips, kept as 144 receipts.
