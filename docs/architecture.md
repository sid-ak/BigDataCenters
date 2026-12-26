# Architecture

When a large data center opens in a U.S. county, does the county end up better or worse off? This project sets out to answer that by comparing two groups of counties from January 2014 through December 2024: those where a large data center opened, and similar ones where none did. The effect of a data center is the extra change in the first group beyond the change in the second.

That comparison needs data that no single source provides. The project combines four public ones:

- Census TIGER, for county boundaries.
- Census ACS, for population, income, and home values.
- PeeringDB, for the locations of data centers.
- BLS QCEW, for jobs and wages.

The result is one table that holds every U.S. county for every month of the period. This page explains how the sources become that table, what the table contains, and where each part of the system lives in the repository.

## Goals

The [comparison this project makes](index.md#approach) needs jobs, wages, population, and data center openings side by side, for the same places and the same months. The sources do not provide that. Each one uses its own file format, its own way of naming counties, and its own schedule. The pipeline exists to remove those differences.

These goals shape the design:

- One row per county and month. Every later question is asked of the same table.
- Repeatable results. Downloads are never edited, so every table can be rebuilt from them.
- Honest gaps. A value that a source withholds stays empty and is never recorded as zero.
- One copy of the data. Everything is stored in Amazon S3, and no data is kept on a laptop.
- Low cost. AWS work has fixed spending limits.

## Pipeline

The data moves through a series of folders in Amazon S3 called zones. Each step reads from one zone and writes to a later one, so any step can be rerun without repeating the steps before it.

![Four public sources are downloaded into the raw zone. Jobs data passes through the staged zone. All sources are cleaned into the clean zone, then combined with researched opening dates and sizes into the curated zone, which feeds quality checks, SQL queries, and a notebook. All four zones are in Amazon S3.](assets/architecture.svg)

### Sources

| Source | What it provides | Published for |
|---|---|---|
| Census TIGER | County boundaries | 2020 county definitions |
| Census ACS (American Community Survey) | Population, median household income, median home value, housing units | Each county and year, estimated from the five years of responses ending then |
| PeeringDB | Data center names, operators, and coordinates | Each facility, as listed today |
| BLS QCEW (Quarterly Census of Employment and Wages) | Jobs, wages, and number of workplaces, by industry | Each county, with jobs by month and wages by quarter |

QCEW is by far the largest, with about 158 million rows over the 11 years. It is the reason the pipeline uses Spark, a tool that splits a large table into pieces and processes them in parallel.

### Ingest

One small Python program per source downloads its files into the `raw` zone, in a folder named after the download date. The files are kept exactly as received. QCEW is downloaded whole, with every industry, so a new question about jobs later does not need a new download.

### Stage

This step applies only to QCEW, which arrives as one large ZIP file per year. Spark cannot read ZIP files, and it cannot split one large compressed file between parallel workers. The step rewrites each year as about 15 smaller compressed files in the `staged` zone, which Spark can read at the same time.

### Clean

Each source becomes a table with the same conventions, stored in the `clean` zone:

- A county is always its five-digit FIPS code, stored as text so that a leading zero is kept.
- A month is always the date of its first day.
- A county that was only renamed is stored under its 2020 code in every year.

Two sources need more than reformatting:

- PeeringDB gives coordinates, not counties. Each data center is placed in the county whose boundary contains its coordinates.
- QCEW withholds figures that would reveal a single employer. Those are stored as empty. An industry with no workplaces in a county is a real zero and is stored as zero.

### Build

The clean tables are combined into four tables in the `curated` zone:

| Table | One row for each | Contents |
|---|---|---|
| `dim_county` | County | Name, state, region, land area, and its 2014 population and income |
| `dim_data_center` | Data center | Location, operator, size, and opening date where known |
| `county_treatment` | County | Whether and when its first large data center opened |
| `county_month_panel` | County and month | Jobs, wages, population, income, home value, and whether a large data center has opened |

`county_month_panel` is the main output. It has 414,876 rows, which is 3,143 counties times 132 months. Every county appears in every month, even where a source has no figure, so a gap shows up as an empty value and not as a missing row.

A county counts as treated when a large data center opened there during the study period. Large means at least 20 megawatts, or run by one of the very large cloud operators, known as hyperscalers.

PeeringDB does not record opening dates, size in megawatts, or whether the operator is a hyperscaler. These have to be researched one facility at a time and entered in `reference/data_center_openings.csv`, with a source for each. Running the pipeline again never overwrites them.

### Check and Query

The finished table is tested before it is used. The checks cover duplicate rows, invalid county codes, missing months, treatment dates outside the study period, values outside a plausible range, and a few jobs figures compared with expected values. A failed check fails the run. A coverage report then lists how complete each column is in each year.

The results are read in two ways:

- A notebook draws the first maps and charts from the curated tables.
- Amazon Athena runs SQL directly on the files in S3, with no database server to maintain. It covers the curated tables and the cleaned QCEW data.

## Schema

The four curated tables are linked by `county_fips`, the five-digit county code.

![The tables dim_data_center, county_treatment, and county_month_panel each link to dim_county through county_fips.](assets/schema.svg)

An empty value always means that the figure is unknown, withheld, or does not apply. It never means zero.

### `county_month_panel`

The main table, with one row per county and month. Its files are split by `year`, so a query for one year reads only that year.

| Column | Type | Meaning |
|---|---|---|
| `county_fips` | string | County code |
| `month` | date | First day of the month |
| `year` | int | Year of the month |
| `state_fips` | string | Two-digit state code |
| `treated` | boolean | Whether a large data center opened in the county during the study period |
| `first_open_month` | date | Month of the first such opening, empty if there was none during the study period |
| `event_time_months` | int | Months since that opening, negative before it |
| `post` | boolean | True from the opening month onward |
| `n_dc_open` | bigint | Data centers of any size with a known opening date that had opened by that month |
| `emp_total` | int | Jobs in all industries |
| `emp_518210` | int | Private jobs in data processing and hosting |
| `emp_construction` | int | Private jobs in nonresidential building and in power and communication line construction |
| `avg_wkly_wage_total` | int | Average weekly wage in dollars, all industries |
| `avg_wkly_wage_518210` | int | Average weekly wage in dollars, private data processing and hosting |
| `estabs_518210` | int | Private workplaces in data processing and hosting |
| `population` | bigint | Population |
| `median_hh_income` | double | Median household income in dollars |
| `median_home_value` | double | Median home value in dollars |
| `population_freq`, `median_hh_income_freq`, `median_home_value_freq` | string | How often the figure is published, always `annual` |
| `panel_build_ts` | timestamp | When the table was built |

The number 518210 is the industry code for data processing and hosting.

Not every figure is monthly at its source. Wages and workplaces are published by quarter, and population, income, and home value by year. Each of those values is repeated for every month it covers.

### `dim_county`

One row per county.

| Column | Type | Meaning |
|---|---|---|
| `county_fips` | string | County code |
| `state_fips` | string | Two-digit state code |
| `state_abbr` | string | State abbreviation |
| `county_name` | string | County name |
| `land_area_sqmi` | double | Land area in square miles |
| `centroid_lat`, `centroid_lon` | double | Coordinates of the county's center |
| `census_region`, `census_division` | string | Census grouping of states |
| `pop_2014` | bigint | Population in 2014 |
| `median_hh_income_2014` | double | Median household income in 2014, in dollars |

### `dim_data_center`

One row per data center. The opening and size columns are empty until someone researches them.

| Column | Type | Meaning |
|---|---|---|
| `facility_key` | string | Identifier, made from the PeeringDB number |
| `name` | string | Facility name |
| `operator` | string | Company that runs it |
| `county_fips` | string | County it is in, empty if it could not be placed in one |
| `latitude`, `longitude` | double | Coordinates |
| `open_date` | date | Opening date |
| `open_month` | date | First day of the opening month |
| `open_date_precision` | string | Whether the source gives a `day`, `month`, or `year` |
| `size_mw` | double | Power capacity in megawatts |
| `hyperscale` | boolean | Whether it belongs to a very large cloud operator, false until researched |
| `confidence` | string | How reliable the opening date is: `high`, `medium`, `low`, or `none` without a date |
| `source` | string | Where the facility record comes from, always `peeringdb` |

### `county_treatment`

One row per county, summarizing its data centers.

| Column | Type | Meaning |
|---|---|---|
| `county_fips` | string | County code |
| `treated` | boolean | Whether a large data center opened during the study period |
| `first_open_month` | date | Month of the first such opening, empty if there was none during the study period |
| `n_facilities_by_end` | bigint | Number of data centers PeeringDB lists in the county today. Despite the name, it is not a count at the end of the study period |
| `total_known_mw` | double | Combined size of those with a known size, in megawatts |

### `qcew`

The cleaned jobs data, with every industry. It is in the `clean` zone and has about 367 million rows. It has one row per county, month, industry, and type of owner, and its files are split by `year`.

| Column | Type | Meaning |
|---|---|---|
| `county_fips` | string | County code |
| `month` | date | First day of the month |
| `year` | int | Year of the month |
| `own_code` | int | Type of owner, such as 0 for all and 5 for private |
| `naics` | string | Industry code, where 10 means all industries |
| `agglvl_code` | int | Level of detail of the industry code |
| `emp` | int | Jobs in the month |
| `estabs` | int | Workplaces in the quarter |
| `avg_wkly_wage` | int | Average weekly wage in the quarter, in dollars |
| `total_qtrly_wages` | bigint | All wages paid in the quarter, in dollars |
| `suppressed` | boolean | Whether the source withheld the figures |

## Where Each Step Runs

All data stays in Amazon S3. Some steps are light enough to run on a laptop, but they read from S3 and write back to it, and save no data files on the laptop. Two small sets of files are kept in the repository instead:

- The opening dates and sizes, which are edited there and copied to S3.
- The charts and summary tables made by the notebook.

| Step | Runs on | How it reaches the data |
|---|---|---|
| Ingest | Laptop | Passes each download straight to S3 in small pieces |
| Stage | Laptop | Reads each ZIP file from S3 and writes the smaller files back, in small pieces |
| Clean and build | AWS Glue, which runs Spark jobs without servers to manage | Reads and writes S3 directly |
| County boundary steps, part of clean | Laptop | Loads the small boundary and facility files into memory |
| Check and notebook | Laptop | Queries the files on S3 with DuckDB, a small database engine |
| SQL queries | Amazon Athena | Reads S3 directly |

Automated tests are the only place Spark runs on a laptop. They use a few rows written into the tests, not the real data. A job has to pass its tests before it can run on AWS.

AWS costs money, so its limits are written in one file, `config/guardrails.yaml`, and the scripts read them from there.

## Current Limits

- The existing code still saves data on the laptop before uploading it. It has to be changed to work as described here.
- The AWS account is on a free plan that ends on May 18, 2027, or earlier if its credits run out. The account then closes, so the data has to be copied elsewhere or the plan upgraded before that.
- No opening dates or sizes have been researched yet. No county is marked as treated, so the comparison cannot be made.
- Electricity, water, air quality, and tax data are not included.
- The effect of a data center is not estimated yet. The notebook only describes the data.
- QCEW moved to revised industry codes in 2022. National employment in data processing and hosting, the category that covers data centers, steps up 7.8% that January, so figures before and after are not directly comparable.
- Connecticut replaced its counties with planning regions. Its figures are empty from 2022 for population and income, and from 2024 for jobs.
- Two Alaska counties were created by a split in 2019, and the sources report them separately only from 2020. Their figures are empty through 2019.
- The expected jobs figures used by the checks have not yet been confirmed by hand on the BLS website.

## Directory Layout

The tree shows the layout of the complete project. It has no data folder, because the data is in S3. The [project status](index.md#status) says which parts are in the repository so far.

```text
BigDataCenters/
├── README.md
├── Makefile                      # one command for each pipeline step
├── pyproject.toml                # Python version and packages
├── uv.lock                       # exact version of every package
├── mkdocs.yml                    # documentation site settings
├── .env.example                  # settings and keys to fill in locally
├── .github/workflows/            # documentation publishing and pull request reviews
├── docs/                         # everything on the documentation site
│   └── assets/                   # diagrams
├── config/
│   ├── settings.yaml             # study period, sources, and industry codes
│   └── guardrails.yaml           # AWS cost and safety limits
├── src/dc_impact/                # the pipeline
│   ├── config.py                 # reads the settings
│   ├── io.py                     # finds each zone on S3
│   ├── spark.py                  # starts Spark on AWS Glue or in tests
│   ├── keys.py                   # county code and month rules
│   ├── states.py                 # list of states and regions
│   ├── cli.py                    # options shared by every job
│   ├── ingest/                   # downloads, one file per source, and the stage step
│   ├── geo/                      # steps that use county boundaries
│   ├── jobs/                     # Spark jobs that clean and build the tables
│   ├── quality/                  # checks on the finished table
│   └── analysis/                 # chart and table code used by the notebook
├── reference/
│   └── data_center_openings.csv  # opening dates and sizes, by hand
├── athena/
│   ├── ddl/                      # table definitions
│   └── queries/                  # saved SQL queries
├── infra/                        # scripts that set up, run, and limit AWS
│   └── iam/                      # AWS permission policies
├── notebooks/                    # first look at the finished table
├── reports/                      # figures and tables made by the notebook
└── tests/                        # automated tests, with small made-up samples
```
