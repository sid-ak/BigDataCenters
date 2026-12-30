# 3. Full Downloads

- Status: Accepted
- Date: 2026-11-18

## Context

The comparison needs only part of each source, such as four industries from the jobs data. Downloading only those parts would keep the data small, but it has two costs:

- A new question needs a new download.
- Useful comparisons are lost. Industries that a data center should not affect are a good test of the method, and they would not be in the data.

## Decision

- Download each large source whole, at the finest detail it is published in, and do the filtering in Spark.
- Never change a downloaded file.
- Add a `staged` zone. The jobs data arrives as ZIP files, which Spark cannot read, so each one is rewritten as smaller compressed files.

## Consequences

- The jobs data has about 173 million rows, which is what makes Spark necessary.
- The stored data takes about 9 GB.
- Every table the pipeline builds can be rebuilt from the original files and the [research tables](0004-researched-dates-and-power.md).
- The rule applies to large sources added later, such as hourly air quality readings.
