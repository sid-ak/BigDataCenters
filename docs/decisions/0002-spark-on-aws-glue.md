# 2. Spark on AWS Glue

- Status: Accepted
- Date: 2026-11-18

## Context

The first design ran Spark on Amazon EMR Serverless. The project's AWS account turned out to be on a plan that blocks EMR, which a test call confirmed. The account also has a fixed amount of credit, and Spark jobs without limits were the one realistic way to use it up.

## Decision

- Run Spark on AWS Glue, which the account allows and which runs the same PySpark code.
- Use Glue 5.1. It matches the Spark and Python versions the code was written for, while Glue 6.0 would have meant moving to a new major version of Spark.
- Limit every job: two small workers, the cheaper Flex option, a 30-minute limit, and no automatic retries.
- Keep every limit in one file, `config/guardrails.yaml`, which the scripts and checks read.
- Query the results with Amazon Athena, which needs no server.

## Consequences

- The change from EMR affected only how jobs are packaged and started, not the job code.
- One full run of the pipeline cost about $0.25 when measured on 2026-11-18.
- The largest job used 60% of its time limit. Adding another large source means splitting that work or raising the limit.
- Glue does not include every Python library. Steps that need county boundaries run on a laptop instead.
