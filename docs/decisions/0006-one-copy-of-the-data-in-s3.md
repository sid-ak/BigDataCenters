# 6. One Copy of the Data in S3

- Status: Accepted
- Date: 2026-12-25

## Context

The pipeline was built to run in two places with the same code: fully on a laptop, or on AWS. The laptop came first. Files were downloaded to it and then uploaded, a job had to succeed there before it could run on AWS, and the laptop held the lasting copy.

The data no longer fits comfortably on the laptop. Two copies also raise the question of which one is right.

## Decision

- Amazon S3 holds the only copy of the data that the pipeline reads and writes.
- Steps that run on a laptop read from S3 and write back to it, without saving data files.
- Two small sets of files stay in the repository: the researched opening dates and sizes, and the notebook's charts and summary tables.
- Spark processes real data only on AWS Glue. On a laptop it runs only in automated tests, on small made-up samples.
- A job has to pass its tests before it runs on AWS. This replaces the rule that it must first succeed on the laptop.

## Consequences

- No step needs free disk space on the laptop.
- Working on the data needs an internet connection and an AWS sign-in.
- The code for downloads, staging, county boundaries, quality checks, and the notebook has to change, because it was written to use local files.
- Problems that appear only at full size are found on AWS, where runs cost money. The limits in [ADR 2](0002-spark-on-aws-glue.md) bound that cost.
- Losing the S3 copy would mean downloading the sources and running the whole pipeline again, and a source may have changed or removed its files by then. A backup has to be arranged separately. The researched opening dates are safe, because they are kept in the repository.
