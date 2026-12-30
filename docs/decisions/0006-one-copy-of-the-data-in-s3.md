# 6. One Copy of the Data in S3

- Status: Accepted
- Date: 2026-12-25

## Context

Some steps run on a laptop and others run on AWS, so both need to reach the same data. One option is to keep a copy in each place. That has two costs:

- The laptop has little free space, and each planned source adds to the total.
- Two copies can differ, which raises the question of which one is right.

## Decision

- Amazon S3 holds the only copy of the data that the pipeline reads and writes.
- Steps that run on a laptop read from S3 and write back to it, without saving data files.
- The researched opening dates and power are also kept in S3. See [ADR 4](0004-researched-dates-and-power.md).
- Only the notebook's charts and summary tables are kept in the repository.
- Spark processes real data only on AWS Glue. On a laptop it runs only in automated tests, on small made-up samples.
- A job has to pass its tests before it runs on AWS.

## Consequences

- No step needs free disk space on the laptop.
- Working on the data needs an internet connection and an AWS sign-in.
- Every step has to read and write S3 directly, including downloads, which are passed on in small pieces.
- Problems that appear only at full size are found on AWS, where runs cost money. The limits in [ADR 2](0002-spark-on-aws-glue.md) bound that cost.
- Losing the S3 copy would mean downloading the sources and running the whole pipeline again, and a source may have changed or removed its files by then. A backup has to be arranged separately. The researched opening dates and power cannot be downloaded again, so they are exported to storage outside AWS after each research session.
