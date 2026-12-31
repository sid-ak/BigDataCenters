# 2. Spark on AWS Glue

- Status: Accepted
- Date: 2026-12-30

## Context

The jobs data is large enough to need Spark. AWS has two main services that run Spark without servers to manage: Amazon EMR Serverless and AWS Glue. EMR is not available to this project, which a test call confirmed.

Spark jobs without limits are the most likely way for the project to spend more than intended.

The work also has to be divided into jobs. One large job is simple to start, but a failure repeats all of it, and its log mixes every step together. Dividing by topic, such as jobs, wages, population, and income, does not match the data: jobs and wages arrive in the same rows of one source, and population and income in the same rows of another.

## Decision

- Run Spark on AWS Glue, which runs standard PySpark code.
- Use Glue 5.1. It matches the Spark and Python versions the project uses, while Glue 6.0 moves to a new major version of Spark.
- Divide the work by source and by table, not by topic:
    - One cleaning step for each source, named after it, such as `clean_qcew`.
    - One building step for each final table, named after it, such as `build_dim_county`.
- Make each step that runs on Glue its own job.
- Run the steps in order with one command. It stops at the first failure, names the step that failed, and can start again from any step. It also copies data between the external drive and S3 where a step needs it, as [ADR 6](0006-data-on-a-drive-and-in-s3.md) describes.
- Limit every job: two small workers, the cheaper Flex option, a 30-minute limit, and no automatic retries.
- Keep every limit in one file, `config/guardrails.yaml`, which the scripts and checks read.
- Query the results with Amazon Athena, which needs no server.

## Consequences

- AWS shows the status, run time, computing use, and log of each Glue job separately.
- After a failure, the steps that finished do not run again, because their results are already saved.
- Each source can be refreshed when it has new data, without cleaning the others again.
- Each job has its own startup time, so a full run takes a few minutes longer than it would as one job.
- A new source adds one cleaning step.
- The job code is not tied to Glue. Moving to another Spark service would change only how jobs are packaged and started.
- A job that reaches its time limit stops. A very large source may need its cleaning split by year, or a higher limit.
- Glue does not include every Python library. Steps that need county boundaries run on a laptop instead.
