# 3. Full Downloads

- Status: Accepted
- Date: 2026-11-18

## Context

The first design downloaded only the parts of each source that the comparison needed, such as four industries from the jobs data. That kept the data small enough for a laptop, but it had two costs:

- A new question would need a new download.
- Useful comparisons were lost. Industries that a data center should not affect are a good test of the method, and they were not in the data.

## Decision

- Download each large source whole, at the finest detail it is published in, and do the filtering in Spark.
- Never change a downloaded file.
- Add a `staged` zone. The jobs data arrives as ZIP files, which Spark cannot read, so each one is rewritten as smaller compressed files.

## Consequences

- The jobs data grew to 158,461,944 rows, which is what makes Spark necessary.
- The stored data came to 8.0 GB when measured on 2026-11-18.
- Every later table can be rebuilt from the original files.
- The rule applies to large sources added later, such as hourly air quality readings.
