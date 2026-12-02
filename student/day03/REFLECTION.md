# Day 3 reflection

## Question

A fare was corrected from SAR 18 to SAR 23. If the same approved revision arrives again, should it become SAR 28? Explain why.

## My first answer

No. The fare stays SAR 23. Revision 2 sets the approved fare once. Delivering that same revision again is a replay, so the pipeline does not add another SAR 5. An older revision is ignored, and a different fare at the same revision is rejected. The table still has 75 trips because this is a change to one trip, not a new trip.

## Evidence from my run

SYN_T0001 is SAR 18.00 in Delta version 1 and SAR 23.00 now. Silver has 75 trips and a fare total of 1880.60.

## What I corrected after discussion

No correction. The model answer matches this run: the fare stays SAR 23.00 and the trip count stays 75.
