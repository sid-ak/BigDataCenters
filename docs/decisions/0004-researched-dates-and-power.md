# 4. Researched Opening Dates and Power

- Status: Accepted
- Date: 2026-11-18

## Context

The comparison depends on knowing when each data center opened and how much power it uses. PeeringDB lists where data centers are, but it gives neither. It does record when each entry was created, which can be years after the building opened.

Power is measured in megawatts. Sources report it in two ways: the total for the whole site, or only the part used by the computers. The two are not interchangeable.

## Decision

- Research opening dates and power by hand and keep them in `reference/data_center_openings.csv`.
- Cover every data center, not only the large ones, because small ones can add up within a county.
- Record a source and a confidence level for each date and each power figure.
- Record whether a power figure is for the whole site or only the computers, or that the source does not say.
- Record each later expansion with its own date and added power, where a source gives them.
- Start with the counties that have the fewest data centers. Each one can be finished quickly, and a county is most useful once all of its data centers are researched.
- Leave a date or power figure empty when no source states it. Neither is ever guessed.
- Let the step that matches data centers to counties add new ones to the file in the repository, but never change a row that is already there. The copy in S3 is only ever made from that file.

## Consequences

- This is the slowest part of the project, and it cannot be automated reliably.
- Until dates are entered, no effect can be estimated.
- Many owners do not publish power, so some figures stay empty. A data center with a date but no power still counts toward the number open in a county.
- Every result can be traced to a source for each opening.
