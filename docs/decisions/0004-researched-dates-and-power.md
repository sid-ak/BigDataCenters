# 4. Researched Opening Dates and Power

- Status: Accepted
- Date: 2026-12-31

## Context

The comparison depends on knowing when each data center opened and how much power it uses. PeeringDB lists where data centers are, but it gives neither. It does record when each entry was created, which can be years after the building opened.

PeeringDB also does not list every data center. It is a directory of places where networks connect, so a site that only its owner uses can be missing.

Three facts affect how the research is stored:

- A data center can grow. Each expansion has its own date, power, and source.
- Power, measured in megawatts, is reported in two ways: the total for the whole site, or only the part used by the computers. The two are not interchangeable.
- PeeringDB's terms do not allow its data to be passed on in bulk without approval, and this repository is public.

## Decision

- Research opening dates and power by hand, for data centers of every size, because small ones can add up within a county.
- Keep the research in two CSV files, outside this repository:
    - `data_centers.csv` has one row for each site: its name, operator, county, and the list it came from.
    - `data_center_events.csv` has one row for each opening or expansion: its date, the power added, the source, and a confidence level.
- Edit both files only on the external drive, and copy them to S3 after each research session. Athena can then query them as tables, but does not change them. See [ADR 6](0006-data-on-a-drive-and-in-s3.md).
- Make `data_centers.csv` the project's main list. PeeringDB is the first source for it, and sites found elsewhere are added by hand with a source.
- Let the step that matches data centers to counties add new sites to `data_centers.csv`, but never change a row that is already there.
- Record whether a power figure is for the whole site or only the computers, or that the source does not say. Total each of the three separately, and never add or convert between them.
- Leave a date or power figure empty when no source states it. Neither is ever guessed.
- Start with the counties that have the fewest data centers. Each one can be finished quickly, and a county is most useful once all of its data centers are researched.

## Consequences

- This is the slowest part of the project, and it cannot be automated reliably.
- Until dates are entered, no effect can be estimated.
- A site with no opening in `data_center_events.csv` has not been dated yet, which is different from a county having no data centers.
- Many owners do not publish power, so some figures stay empty. A data center with a date but no power still counts toward the number open in a county.
- A comparison based on power has to use one kind of figure, so data centers reported only in another kind are missing from it.
- The files open in any spreadsheet program, with or without an internet connection.
- A spreadsheet can damage values without warning, such as by removing the leading zero from a county code. The files are checked before they are copied or used.
- The research cannot be downloaded again, so losing both copies would mean repeating it.
- Every result can be traced to a source for each opening.
