# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

No. The fact table has one row for each trip, so 75 rows means 75 trips. The feature table has one row for each city at the decision cutoff, so three rows means Dammam, Jeddah and Riyadh. Those feature rows are built from trips that were already available. They are not a shorter copy of the fact table.

## Evidence from my run

Fact rows 75, fare total 1880.60, GPS events on those rows 217. Feature rows 3. Unobserved future labels 3.

## What I corrected after discussion

No correction. The model answer matches this run: 75 fact rows are trips, and 3 feature rows are cities at the cutoff.
