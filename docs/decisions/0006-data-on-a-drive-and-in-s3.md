# 6. Data on an External Drive and in S3

- Status: Accepted
- Date: 2026-12-31

## Context

Some steps run on a laptop and others run on AWS, so both need to reach the same data. The laptop's own disk has little free space, and each planned source adds to the total.

Two options use a single copy:

- Only in Amazon S3. Nothing can be done offline, and a trial run on real data costs money and could overwrite the real tables.
- Only on an external drive. AWS cannot read it, and everything is lost if the drive fails.

Keeping a copy in both places solves these problems but adds one. If the same file can change in two places, it is not clear which version is right.

## Decision

- Keep the data on an external drive and in S3. No finished data is saved on the laptop's own disk, which holds only the temporary files that Spark deletes when a job ends.
- Give each folder one owner, the only place where it is changed. Copy it in one direction, from its owner to the other place:

    | Data | Owner | Copied to |
    |---|---|---|
    | Downloads and staged files | Drive | S3 |
    | Research files | Drive | S3 |
    | Clean tables built on the laptop | Drive | S3 |
    | Tables built on AWS | S3 | Drive |
    | Live readings | Drive | S3 |
    | Trial results | Drive | Not copied |

- Copy with one command. It stops with an error if the drive is not connected, or if a folder is empty where it is owned but its copy is not. A folder that has never held data is skipped.
- Run that command on request, and as part of every pipeline run, including one that starts again partway through:
    - Before the first step on AWS, copy the folders that the AWS steps read to S3, so that AWS never builds from older files. Live readings are not among them.
    - After the last step on AWS, copy the new tables to the drive.
- Never let the sync delete downloads or research files, because they may not be replaceable.
- Replace a rebuilt table as a whole, once the new copy has fully arrived. Spark gives its files new names on every run, so adding new files to old ones would duplicate rows.
- Turn on versioning in S3, which keeps the earlier version of a file when a new one replaces it.
- Run a job on AWS only after it passes two steps on the laptop:
    1. Its automated tests, on small made-up samples.
    2. A trial on real data from the drive. One year is enough for the largest job. Trial results go to a separate folder.
- Keep only the notebook's charts and summary tables in the repository.

## Consequences

- Research, trials, checks, and charts work offline. Downloads, syncing, AWS Glue, and Amazon Athena need an internet connection.
- Trial runs cost nothing and cannot change the tables in S3.
- New work done outside a pipeline run exists in one place until the next sync, so a sync belongs at the end of each session.
- The two places match only after a sync. A chart drawn from the drive may be older than a query on S3.
- Losing either place leaves a copy in the other. If the drive or the AWS account is no longer available, a second place has to be arranged for the research files, which cannot be downloaded again.
- A trial on one year can miss a problem that appears only at full size. The limits in [ADR 2](0002-spark-on-aws-glue.md) bound the cost of finding it on AWS.
