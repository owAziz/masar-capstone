# Benchmark evidence

## Measurement contract

Input: 72 trip rows, compared between `trips.csv` and Delta trips version 0. The 144-row Bronze table after replay is not the scan population. Environment: local Spark 3.5.8, two local threads, Java 17, this machine. One warm-up per variant, then 4 measured repeats, alternating which side runs first. No explicit DataFrame cache. The query counts rows and sums `fare_sar`. Both sides must match the independent total before the timings are compared.

## Observed values

Equal-result check: 72 rows, 72 non-null fares, fare total 1794.60.

CSV: median 0.4160s, min 0.3460s, max 0.4371s across 4 measured repeats.
Delta version 0: median 2.2896s, min 2.1827s, max 2.4841s across 4 measured repeats.

Hypothetical cost, not a measured duration and not a bill: always-on 1460.00 teaching units, scheduled 185.0000 teaching units, difference 1275.0000.

## Limits

This is a tiny local file. The timer includes planning and collection, and the operating system, JVM and Delta metadata caches are not controlled. A lower median on one side does not establish a production speed-up, a cloud price, or how the formats would behave on a full history.
