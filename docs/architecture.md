# Architecture

When data centers open in a U.S. county, does the county end up better or worse off? This project sets out to answer that with public data from January 2014 through December 2025. It measures two effects:

- A large opening. Counties where a large data center opened are compared with similar ones where none did. The effect is the extra change in the first group beyond the change in the second.
- Gradual build-up. Small data centers can add up, so the project also measures how a county changes as the number and total power of its data centers grow.

The study period is 12 full years, chosen for three reasons:

- Starting in 2014 leaves room for several years of figures before an opening, which show how a county was already changing.
- Ending in 2025 gives recent openings more time to show an effect.
- Stopping at the end of a year keeps every year complete. Hiring rises and falls with the seasons, so part of a year cannot be compared fairly with full ones.

The comparison needs data that no single source provides. The project combines four public ones:

- Census TIGER, for county boundaries.
- Census ACS, for population, income, and home values.
- PeeringDB, for the locations of data centers.
- BLS QCEW, for jobs and wages.

The result is one table that holds every U.S. county for every month of the period. Beside it, a [live grid monitor](#live-grid-monitor) shows how much electricity is being used right now in regions with data centers.

This page explains how the sources become that table, what the table contains, how the live monitor works, and where each part of the system lives in the repository. The [decision records](decisions/index.md) explain why it is designed this way.

## Goals

The [comparison this project makes](index.md#approach) needs jobs, wages, population, and data center openings side by side, for the same places and the same months. The sources do not provide that. Each one uses its own file format, its own way of naming counties, and its own schedule. The pipeline exists to remove those differences.

These goals shape the design:

- One row per county and month. Every later question is asked of the same table.
- Repeatable results. Downloads are never edited, so the pipeline can rebuild its tables from them and the research files.
- Honest gaps. A value that a source withholds stays empty and is never recorded as zero.
- One owner for each folder. Data is kept on an external drive and in Amazon S3, and each folder is changed in only one of them.
- Low cost. AWS work has fixed spending limits.

## Pipeline

The data moves through a series of folders called zones, which are kept on an external drive and in Amazon S3. Each step reads from one zone and writes to a later one, so any step can be rerun without repeating the steps before it.

![Four public sources are downloaded into the raw zone. Jobs data passes through the staged zone. All sources are cleaned into the clean zone, then combined with the research files into the curated zone, which feeds quality checks, SQL queries, and a notebook. New data centers found in the clean zone are added to the research files. The four zones and the research files are kept on the drive and in Amazon S3.](assets/architecture.svg)

### Sources

| Source | What it provides | Published for |
|---|---|---|
| Census TIGER | County boundaries | 2020 county definitions |
| Census ACS (American Community Survey) | Population, median household income, median home value, housing units | Each county and year, estimated from the five years of responses ending then |
| PeeringDB | Data center names, operators, and coordinates | Each facility, as listed today |
| BLS QCEW (Quarterly Census of Employment and Wages) | Jobs, wages, and number of workplaces, by industry | Each county, with jobs by month and wages by quarter |

QCEW is by far the largest, with about 173 million rows over the 12 years. It is the reason the pipeline uses Spark, a tool that splits a large table into pieces and processes them in parallel.

### Planned Sources

The four sources above cover jobs and wages, and the background needed to compare counties. The full question also covers electricity, the environment, and taxes, so these sources are planned:

| Area | Source | What it would add |
|---|---|---|
| Electricity | EIA retail sales | Monthly prices and sales for each state |
| Electricity | EIA-861 | Sales, customers, and service area of each utility |
| Electricity | EIA-930 | Hourly demand for each region of the power grid |
| Emissions | EPA eGRID | Pollution released for each unit of electricity |
| Air quality | EPA AirData | Air quality for each county, and hourly readings from monitors |
| Water | USGS water use | Water withdrawn, by area and type of use |
| Taxes | Local property tax records | Tax revenue from data centers, for a small number of counties |

Two more would support the work without entering the main table. A national report on data center energy use from Lawrence Berkeley National Laboratory gives context, and the Data Center Map directory is a manual check on the PeeringDB list.

Most of these are not published by county. Those also need a method for assigning their figures to counties.

### Ingest

One small Python program per source downloads its files into the `raw` zone, in a folder named after the download date. The files are kept exactly as received. QCEW is downloaded whole, with every industry, so a new question about jobs later does not need a new download.

### Stage

This step applies only to QCEW, which arrives as one large ZIP file per year. Spark cannot read ZIP files, and it cannot split one large compressed file between parallel workers. The step rewrites each year as about 15 smaller compressed files in the `staged` zone, which Spark can read at the same time.

### Clean

Cleaning is divided by source. Each source has its own cleaning step, named after it, which writes one table to the `clean` zone:

| Step | Source | What the table holds | Runs on |
|---|---|---|---|
| `clean_tiger` | Census TIGER | County boundaries and land area | Laptop |
| `clean_peeringdb` | PeeringDB | Data centers, each matched to a county | Laptop |
| `clean_census_acs` | Census ACS | Population, income, home values, and housing units | AWS Glue |
| `clean_qcew` | BLS QCEW | Jobs, wages, and number of workplaces | AWS Glue |

Topics that arrive together stay together. Jobs and wages are in the same rows of the QCEW files, so splitting them would mean reading the largest source twice. [ADR 2](decisions/0002-spark-on-aws-glue.md) explains the division.

Every clean table follows the same conventions:

- A county is always its five-digit FIPS code, stored as text so that a leading zero is kept.
- A month is always the date of its first day.
- A county that was only renamed is stored under its 2020 code in every year.

Two sources need more than reformatting:

- PeeringDB gives coordinates, not counties. Each data center is placed in the county whose boundary contains its coordinates.
- QCEW withholds figures that would reveal a single employer. Those are stored as empty. An industry with no workplaces in a county is a real zero and is stored as zero.

### Build

Building is divided by table. The clean tables are combined into three linked tables in the `curated` zone, described under [Schema](#schema), and each has its own step on AWS Glue. The steps run in this order:

1. `build_dim_county` combines county boundaries with starting population and income.
2. `build_dim_data_center` combines data center locations with the research files.
3. `build_county_month_panel` combines both of those tables with jobs, wages, population, income, and home values.

One command runs every cleaning and building step in order. It stops at the first failure, names the step that failed, and can start again from any step, because each step saves its result.

Some steps run on the laptop and others on AWS, so the same command also copies data between them:

- Before the first step on AWS, it copies the folders that the AWS steps read to S3. This happens even when a run starts again partway through, so AWS never builds from older files. Live readings are not among them, so the county table does not depend on the live monitor.
- After the last step on AWS, it copies the new tables to the drive.

[ADR 6](decisions/0006-data-on-a-drive-and-in-s3.md) explains the rules for copying.

`county_month_panel` is the main output. It has 452,592 rows, which is 3,143 counties times 144 months. Every county appears in every month, even where a source has no figure, so a gap shows up as an empty value and not as a missing row.

PeeringDB does not record when a data center opened or how much power it uses. Both have to be researched one data center at a time. The research is kept in two CSV files of its own, in a `research` folder:

- `data_centers.csv` is the main list, with one row for each site. PeeringDB fills it first, and sites that PeeringDB does not list are added by hand.
- `data_center_events.csv` has one row for each opening or expansion, with its date, the power added, and the source.

Running the pipeline again adds newly listed sites, but never changes what has been researched. [ADR 4](decisions/0004-researched-dates-and-power.md) explains why the research is stored this way.

For each county and month, `build_county_month_panel` adds up how many data centers are open and their total known power. It also counts the ones still missing a date or a power figure, so that a gap is not mistaken for zero.

Sources report power in different ways, and the figures cannot be added together. Known power therefore has three separate totals:

- Power for the whole site.
- Power for the computers only.
- Power where the source does not say which it means, so this total may mix the two.

Every data center is included, whatever its size. The tables do not say which ones are large. That limit is a setting in the analysis, so changing it does not mean rebuilding the tables. [ADR 1](decisions/0001-county-and-month-comparison.md) explains how it is chosen.

### Check and Query

The research files are checked for mistakes before they are used, and the finished table is tested as well. The checks on the table cover duplicate rows, invalid county codes, missing months, data center totals that do not match the researched dates and power, values outside a plausible range, and a few jobs figures compared with expected values. A failed check fails the run. A coverage report then lists how complete each column is in each year.

The results are read in two ways:

- A notebook draws the first maps and charts from the curated tables.
- Amazon Athena runs SQL directly on the files in S3, with no database server to maintain. It covers the curated tables, the research files, and the cleaned QCEW data.

## Schema

The three curated tables are linked by `county_fips`, the five-digit county code.

![The tables dim_data_center and county_month_panel each link to dim_county through county_fips.](assets/schema.svg)

| Table | What it describes |
|---|---|
| `dim_county` | Each county: its name, state, region, land area, and starting population and income |
| `dim_data_center` | Each data center: its location, operator, power, and opening date |
| `county_month_panel` | Each county in each month, with everything needed for the analysis |

The columns of `county_month_panel` fall into four groups:

- Place and time: the county and the month.
- Data centers: how many are open, their total known power for each kind of figure, and how many are missing a date or a power figure.
- Outcomes: jobs, wages, and workplaces, for all industries and for the ones closest to data centers.
- Background: population, income, and home value, used to find similar counties.

Two rules explain the values:

- An empty value means that a figure is unknown, withheld, or does not apply. It never means zero.
- In a monthly table, a figure published by quarter or by year is repeated for each month it covers.

## Live Grid Monitor

The county table describes the past. The live grid monitor answers a different question: how hard is the power grid working right now in regions with data centers, and is that normal for this hour?

It is separate from the county table for two reasons. The study period ends in 2025, and electricity demand is measured for regions of the grid, not for counties. The monitor shows strain on the grid, but it cannot show that data centers caused it.

![Four grid operators feed a collector. A settings file decides which sources are collected. Readings pass through Kafka and Spark into a DynamoDB database and are also saved to the drive. The database feeds a private dashboard, which shows every collected source, and shared views, which show only the sources that the settings file permits.](assets/live.svg)

### Live Sources

Each source is a grid operator, the organization that balances electricity supply and demand for a region. All four publish a new reading about every five minutes.

| Source | Region | Access |
|---|---|---|
| ERCOT | Most of Texas | Open |
| MISO | Parts of the Midwest and South | Open |
| NYISO | New York, by zone | Open |
| PJM | Parts of the Mid-Atlantic and Midwest, including Northern Virginia | Account and key |

### Flow

1. The collector is a Python program that checks each source for new readings. A small file for each source, called a reader, converts them to a common form: source, zone, time in UTC, and demand in megawatts.
2. Apache Kafka is a waiting line for readings. If a later step stops, readings wait here and are processed when it starts again.
3. Spark Structured Streaming is the part of Spark that processes data as it arrives. It removes repeated readings, accepts late ones, averages them by hour, and compares each hour with the usual range.
4. Amazon DynamoDB is a database that AWS runs, so there is no server to maintain. It keeps the recent readings, the hourly averages, and any hours outside the usual range. Readings are grouped by zone and sorted by time, which makes it quick to find the latest one or the last day. Old readings are deleted from it automatically.
5. The dashboard runs on the laptop. It shows demand now, the usual range, and the total known power of data centers in each region, separately for each kind of power figure.

Two inputs come from the rest of the project:

- The usual range for each hour comes from the history in EIA-930, one of the [planned sources](#planned-sources). It covers all four regions, so it is ready before a source is turned on.
- The total power of data centers comes from the curated tables. It needs a table that assigns each county to a grid region.

Spark also saves every reading to a `live` folder on the drive, which is copied to S3. That folder is the full history:

- The database can be rebuilt from it.
- Saved readings can be replayed through the same flow, to test it or to demonstrate it when a source is unavailable.
- Amazon Athena can run SQL on the copy in S3.

### Source Settings

Every source has an entry in `config/live_sources.yaml`, and two settings control it. This is the entry for PJM:

```yaml
pjm:
  collect: false          # true reads the source, false skips it
  share: private          # private, presentation, or public
  key: PJM_API_KEY        # name of the key in .env, left out for an open source
  checks_per_minute: 1    # PJM allows non-members 6 requests a minute
  terms: "Sharing needs PJM's permission"
```

The settings are separate because reading a source and sharing it are different permissions. `share` sets the widest audience for anything drawn from the source:

| `share` | Private dashboard | Presentations and reports | This repository and its site |
|---|---|---|---|
| `private` | Yes | No | No |
| `presentation` | Yes | Yes | No |
| `public` | Yes | Yes | Yes |

The dashboard and the chart export are both started for one audience, and they leave out every source that the audience may not see. This applies to totals as well, so a hidden source cannot be worked out from a sum. Only a dashboard started for the private audience shows every collected source. The readings themselves never enter the repository, whatever the setting.

Turning on PJM takes four steps and no change to the code:

1. Add the key to `.env`.
2. Set `collect` to `true`.
3. Run `make live-check SOURCE=pjm`, which reads the source once and confirms that the key works and the reading is valid.
4. Restart the collector.

`share` is raised later, if permission allows it. Three rules keep the settings safe:

- A new source starts with `collect: false` and `share: private`.
- A source that is turned on without its key stops the collector with an error that names the missing key.
- A source that is turned off is listed as off, and never shown as zero demand.

[ADR 8](decisions/0008-live-grid-demand.md) explains why the monitor is designed this way.

## Where Each Step Runs

Data is kept in two places. An external drive connected to the laptop holds a copy for offline work and trial runs, and Amazon S3 holds a copy that AWS can read. No finished data is saved on the laptop's own disk.

Each folder has one owner, which is the only place where it is changed. A sync command copies it from there to the other place. It runs on request, and as part of the command that runs every step:

| Data | Changed on | Copied to |
|---|---|---|
| Downloads and staged files | Drive | S3 |
| Research files | Drive | S3 |
| County boundaries and matched data centers | Drive | S3 |
| Tables built by AWS Glue | S3 | Drive |
| Live readings | Drive | S3 |
| Trial results | Drive | Not copied |

The steps run in these places:

| Step | Runs on | Data it uses |
|---|---|---|
| Ingest and stage | Laptop | Writes to the drive |
| County boundary steps, part of clean | Laptop | Reads and writes the drive |
| Clean and build | AWS Glue, which runs Spark jobs without servers to manage | Reads and writes S3 |
| Trial runs of clean and build | Laptop, with Spark | Read the drive and write to a separate trial folder |
| Check and notebook | Laptop | Query the files on the drive with DuckDB, a small database engine |
| SQL queries | Amazon Athena | Reads S3 |
| Live grid monitor | Laptop, with Kafka and Spark | Writes to the drive and to Amazon DynamoDB |

A job has to pass its automated tests, which use a few made-up rows, and then a trial on real data before it can run on AWS. The only results kept in the repository are the charts and summary tables made by the notebook. [ADR 6](decisions/0006-data-on-a-drive-and-in-s3.md) explains why the data is stored this way.

AWS costs money, so its limits are written in one file, `config/guardrails.yaml`, and the scripts read them from there.

## Data Limits

These come from the sources themselves and affect any comparison made with the data:

- PeeringDB lists data centers as they are today. Ones that closed earlier are missing, so past build-up may be understated.
- Many data center owners do not publish power, so a county's total known power can be lower than its real total.
- Jobs figures for a single industry are often withheld, because a county may have only one or two employers in it.
- QCEW moved to revised industry codes in 2022. Employment in data processing and hosting, the category that covers data centers, jumps that January, so figures before and after are not directly comparable.
- Connecticut replaced its counties with planning regions. Its figures are empty from 2022 for population and income, and from 2024 for jobs.
- Live demand is measured slightly differently by each grid operator and by EIA, so a small gap from the usual range may come from the method.
- Grid regions do not follow county lines, so a county served by two of them has to be assigned by an estimate.
- Two Alaska counties were created by a split in 2019, and the sources report them separately only from 2020. Their figures are empty through 2019.

## Directory Layout

The tree shows the full layout the project is designed around. It has no data folder, because the data is on the external drive and in S3. The [project status](index.md#status) says what is in place.

```text
BigDataCenters/
├── README.md
├── Makefile                      # one command for each step, and one to run them in order
├── pyproject.toml                # Python version and packages
├── uv.lock                       # exact version of every package
├── mkdocs.yml                    # documentation site settings
├── .env.example                  # settings and keys to fill in locally
├── .github/workflows/            # documentation publishing and pull request reviews
├── docs/                         # everything on the documentation site
│   ├── assets/                   # diagrams
│   └── decisions/                # records of why the system is designed this way
├── config/
│   ├── settings.yaml             # study period, sources, and industry codes
│   ├── live_sources.yaml         # live sources: which are collected, and who may see them
│   └── guardrails.yaml           # AWS cost and safety limits
├── src/dc_impact/                # the pipeline
│   ├── config.py                 # reads the settings
│   ├── io.py                     # finds each zone on the drive or in S3
│   ├── spark.py                  # starts Spark on AWS Glue or on a laptop
│   ├── keys.py                   # county code and month rules
│   ├── states.py                 # list of states and regions
│   ├── cli.py                    # options shared by every job
│   ├── ingest/                   # downloads, one file per source, and the stage step
│   ├── geo/                      # cleaning steps that use county boundaries
│   │   ├── clean_tiger.py
│   │   └── clean_peeringdb.py
│   ├── jobs/                     # Spark jobs, one file per source or table
│   │   ├── clean_census_acs.py
│   │   ├── clean_qcew.py
│   │   ├── build_dim_county.py
│   │   ├── build_dim_data_center.py
│   │   └── build_county_month_panel.py
│   ├── live/                     # live grid monitor
│   │   ├── readers/              # one file per source, each producing the common reading
│   │   ├── sources.py            # reads the source settings and applies the sharing limit
│   │   ├── collect.py            # sends new readings to Kafka
│   │   ├── process.py            # Spark job from Kafka to DynamoDB and the drive
│   │   ├── replay.py             # sends saved readings through the flow again
│   │   └── dashboard.py          # current demand by region
│   ├── quality/                  # checks on the research files and the finished table
│   └── analysis/                 # chart and table code used by the notebook
├── athena/
│   ├── ddl/                      # table definitions
│   └── queries/                  # saved SQL queries
├── infra/                        # scripts that set up, run, and limit AWS, and sync data
│   ├── live/                     # starts Kafka on the laptop and creates the DynamoDB tables
│   └── iam/                      # AWS permission policies
├── notebooks/                    # first look at the finished table
├── reports/                      # figures and tables made by the notebook
└── tests/                        # automated tests, with small made-up samples
```
