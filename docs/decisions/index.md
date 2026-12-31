---
title: All Records
---

# Architecture Decision Records

An architecture decision record (ADR) explains one decision: the situation at the time, what was chosen, and what follows from it. The [architecture](../architecture.md) describes the system as it is designed now. These records explain why.

The date is the day the decision took its current form. Once a record is on the main branch, it is not rewritten when the decision changes. A new record replaces it, and the old one is marked as replaced.

| Record | Date | Decision |
|---|---|---|
| [1. County and Month Comparison](0001-county-and-month-comparison.md) | 2026-12-30 | Compare counties by month from 2014 through 2025, and record data centers of every size |
| [2. Spark on AWS Glue](0002-spark-on-aws-glue.md) | 2026-12-31 | Run Spark on AWS Glue with fixed cost limits, in one job for each source or table |
| [3. Full Downloads](0003-full-downloads.md) | 2026-11-18 | Download the large sources whole and filter them later |
| [4. Researched Opening Dates and Power](0004-researched-dates-and-power.md) | 2026-12-31 | Research the opening date and power of every data center by hand, in two private files |
| [5. County Definitions and Missing Values](0005-county-definitions-and-missing-values.md) | 2026-11-18 | Use the 2020 counties, and keep withheld figures separate from real zeros |
| [6. Data on an External Drive and in S3](0006-data-on-a-drive-and-in-s3.md) | 2026-12-31 | Keep data in two places, with one owner for each folder |
| [7. Study Period](0007-study-period.md) | 2026-12-30 | Study January 2014 through December 2025, ending on a full year |
| [8. Live Grid Demand with Settings for Each Source](0008-live-grid-demand.md) | 2026-12-30 | Collect live electricity demand, with settings that turn each source on and limit who sees it |
