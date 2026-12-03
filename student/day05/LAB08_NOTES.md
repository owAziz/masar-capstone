# Day 5 — Lab 08 notes

## What I was looking at

Lab 08 reads the release selected by Lab 07. The source release id on the serving report is `b6a7d06008ba4142bfd3fed525e984c1`. Eight CSV files were written and read back.

## City totals

- Z_DAMMAM: 25 trips, SAR 670.40
- Z_JEDDAH: 25 trips, SAR 625.20
- Z_RIYADH: 25 trips, SAR 585.00

That is 75 trips and SAR 1880.60. The fact rows carry 217 GPS events because the events were counted per trip before the join. Adding the event table again would double-count them.

## Features and labels

Cutoff used by the feature rows: the historical window ending at the scenario clock, not the next hour.

- Z_DAMMAM: 8 completed trips in the previous 24 hours, mean duration 1470.00
- Z_JEDDAH: 8 completed trips in the previous 24 hours, mean duration 1350.00
- Z_RIYADH: 8 completed trips in the previous 24 hours, mean duration 1230.00

All 3 label rows have a null target and status UNOBSERVED. I did not train a model. An empty future count is not the same as observing zero trips.

## What I decided

Serve `bi.fact_trips` for the trip total. Serve `ai.zone_hourly_features` only as history that was already available at the cutoff. Keep the future label out of the feature input.
