# Architecture decision log

## Decision

I am building this exercise as a small Lakehouse: original files stay in storage, Spark does the computation, and Delta keeps the Bronze tables. A warehouse-only design was the alternative I considered. I would choose that alternative if the only job were governed analytical tables and I did not need to keep raw deliveries, file checksums and later corrections in one visible path.

```mermaid
flowchart LR
  files[Source files] --> bronze[Bronze receipts]
  bronze --> silver[Silver, one row per trip]
  silver --> corrected[Approved fare]
  corrected --> events[Kafka events]
  events --> gate[Quality gate]
  gate --> release[Gold release pointer]
  release --> bi[BI fact, 75 trips]
  release --> features[Features at the cutoff]
```

## Reason and evidence

The business question needs trip counts that survive a repeated file delivery. Lab 01 shows why. The source has 72 trips, and Bronze has 144 receipts with 72 trip IDs. Delta versioned the first 72-row snapshot so Lab 02 could scan the same population as the CSV. A CSV total alone would not be that table.

The cost model is separate from that scan. With the assumptions in Lab 02, scheduled compute is 185.0000 teaching units and always-on compute is 1460.00. Those units are not riyals or dollars. The schedule stops being the cheaper one at about 23.25 work hours per day.

## Consequences

The Lakehouse path is more machinery than a single warehouse table, and this notebook does not prove cloud scaling or a production cost. It does keep the arrival history. Privacy is limited here because the files are synthetic. A real GPS feed would need a different access decision. I would change the scheduling decision if the daily work grew past the break-even hours, and I would change the architecture if the consumers only needed a governed warehouse and never the raw receipts.
