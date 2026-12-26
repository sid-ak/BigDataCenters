---
title: All Records
---

# Architecture Decision Records

An architecture decision record (ADR) explains one decision: the situation at the time, what was chosen, and what follows from it. The [architecture](../architecture.md) describes the system as it is designed now. These records explain why.

A record is not rewritten when a decision changes. A new record replaces it, and the old one is marked as replaced.

| Record | Date | Decision |
|---|---|---|
| [1. County and Month Comparison](0001-county-and-month-comparison.md) | 2026-11-18 | Compare counties by month from 2014 through 2024 |
| [2. Spark on AWS Glue](0002-spark-on-aws-glue.md) | 2026-11-18 | Run the large jobs on AWS Glue, with fixed cost limits |
| [3. Full Downloads](0003-full-downloads.md) | 2026-11-18 | Download the large sources whole and filter them later |
| [4. Researched Opening Dates](0004-researched-opening-dates.md) | 2026-11-18 | Research opening dates by hand |
| [5. County Definitions and Missing Values](0005-county-definitions-and-missing-values.md) | 2026-11-18 | Use the 2020 counties, and keep withheld figures separate from real zeros |
| [6. One Copy of the Data in S3](0006-one-copy-of-the-data-in-s3.md) | 2026-12-25 | Keep all data in S3 and none on a laptop |
| [7. Publication in Parts](0007-publication-in-parts.md) | 2026-12-25 | Move the finished work to a public repository, one part at a time |
