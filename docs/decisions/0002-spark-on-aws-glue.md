# 2. Spark on AWS Glue

- Status: Accepted
- Date: 2026-11-18

## Context

The jobs data is large enough to need Spark. AWS has two main services that run Spark without servers to manage: Amazon EMR Serverless and AWS Glue. The project's AWS account is on a plan that blocks EMR, which a test call confirmed.

The account also has a fixed amount of credit, and Spark jobs without limits are the most likely way to use it up.

## Decision

- Run Spark on AWS Glue, which the account allows and which runs standard PySpark code.
- Use Glue 5.1. It matches the Spark and Python versions the project uses, while Glue 6.0 moves to a new major version of Spark.
- Limit every job: two small workers, the cheaper Flex option, a 30-minute limit, and no automatic retries.
- Keep every limit in one file, `config/guardrails.yaml`, which the scripts and checks read.
- Query the results with Amazon Athena, which needs no server.

## Consequences

- The job code is not tied to Glue. Moving to another Spark service would change only how jobs are packaged and started.
- A job that reaches its time limit stops. Adding another large source may mean splitting the work or raising the limit.
- Glue does not include every Python library. Steps that need county boundaries run on a laptop instead.
