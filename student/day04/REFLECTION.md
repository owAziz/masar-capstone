# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

Do not approve the 82-row candidate. Quarantine the seven invalid rows with their reason codes, build a separate 75-row candidate from the rows that passed, and run the quality gate again. Approve that new candidate only after it passes. The failed batch is not relabeled as a success.

## Evidence from my run

The mixed candidate had 82 rows. Quarantine held 7 rows. The approved table has 75 rows and fare total 1880.60. The stream ended at 219 deliveries and 217 distinct events.

## What I corrected after discussion

No correction. The model answer matches this run: the 82-row candidate stayed blocked, 7 rows were quarantined, and a new 75-row candidate was approved.
