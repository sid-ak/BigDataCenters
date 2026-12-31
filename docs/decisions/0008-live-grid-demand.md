# 8. Live Grid Demand with Settings for Each Source

- Status: Accepted
- Date: 2026-12-30

## Context

The county table covers complete past years. It cannot show how hard the power grid is working now in the regions where data centers are concentrated. The companies that run the grid publish that figure, called demand, about every five minutes.

These live sources differ in three ways:

- Format. Each grid operator uses its own file layout, time zone, and names for its zones.
- Access. Some feeds are open to anyone. PJM, whose region includes Northern Virginia, requires an account and a key.
- Terms. Some operators limit who may see their data, or charts made from it. PJM's terms are stricter for non-members, and permission can be granted or changed later.

A design that treats PJM as a special case would need code changes in several places whenever its access or terms change. Leaving PJM out would remove one of the largest groups of data centers in the country.

The live part also needs somewhere to run. AWS's own streaming services are not available to this project. AWS Glue can run a streaming job, but not with the cheaper Flex option that [ADR 2](0002-spark-on-aws-glue.md) requires, and the job would be billed for as long as it runs.

The results need a database, because a dashboard asks small questions often, such as the latest reading for one zone. Files in S3 are suited to large questions asked occasionally. Three kinds of database were considered:

- PostgreSQL on the laptop. It works offline and supports full SQL, but it has to be installed, kept running, and backed up.
- A relational database on AWS. It supports SQL, but the monitor has no need to join tables inside the database.
- Amazon DynamoDB. AWS runs it, and it finds items by a key and a time range, which is how the dashboard asks for readings. It cannot join tables.

## Decision

- Collect live demand from ERCOT, MISO, NYISO, and PJM, in a flow kept separate from the county table.
- Describe every source in one file, `config/live_sources.yaml`, with two settings that are independent of each other:
    - `collect` is `true` or `false`, and decides whether the source is read at all.
    - `share` decides who may see charts that include it: `private`, `presentation`, or `public`.
- Start every new source with `collect: false` and `share: private`. Raise `share` only after the source's terms, or written permission, allow it, and record the reason in the `terms` line beside it.
- Give each source one reader, a small Python file that converts its format to a common reading. No later step contains the name of a source.
- Write and test the PJM reader with the others, using a made-up sample, so that turning PJM on is a change of settings and not of code.
- Pass readings through Apache Kafka, process them with Spark Structured Streaming, and store the results in Amazon DynamoDB.
- Run the collector, Kafka, Spark, and the dashboard on the laptop, with every file they keep on the external drive.
- Group items in DynamoDB by source and zone, and sort them by time. Writing the same reading twice replaces it, so a repeated batch does no harm.
- Give the DynamoDB tables a fixed capacity, set in `config/guardrails.yaml` with the other AWS limits. Requests above it are slowed or refused, not billed.
- Keep only recent readings in DynamoDB, and let it delete older ones automatically.
- Save every reading to a `live` folder on the drive, which is its owner under [ADR 6](0006-data-on-a-drive-and-in-s3.md), and copy that folder to S3.
- Keep readings from every live source out of this repository, whatever its `share` setting. Only charts can be shared.

## Consequences

- PJM can be added, removed, or shared more widely by editing one file and restarting the collector.
- Collecting and sharing are separate, so PJM can be used privately before any permission to share it arrives.
- A source that is turned off is listed as off. It is never shown as zero demand.
- Lowering `share` affects new charts only. Charts already published have to be removed by hand.
- A new grid operator needs one reader and one entry in the settings file.
- The PJM reader is only proven once it has read the real feed with a key. A made-up sample can differ from what PJM sends.
- The volume of live data is small. Kafka is used so that readings wait safely when a later step stops and can be replayed, not because of their number.
- Live collection stops when the laptop is off or the drive is disconnected. Some feeds publish the whole day so far, which lets the collector fill short gaps.
- The AWS cost is limited to the fixed DynamoDB capacity, its storage, and the copy in S3.
- The dashboard needs an internet connection, because the database is on AWS.
- DynamoDB is a working copy. It can be rebuilt from the `live` folder if the tables or the AWS account are lost.
- Demand and data center power are combined in the dashboard code, because DynamoDB cannot join tables. SQL on the full history uses Athena.
- Spark has no built-in connection to DynamoDB, so the Spark job writes each batch with a short piece of Python.
- Live demand shows strain on the grid. It does not show that data centers caused it.
