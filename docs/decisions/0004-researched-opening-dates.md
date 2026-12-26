# 4. Researched Opening Dates

- Status: Accepted
- Date: 2026-11-18

## Context

The comparison depends on knowing when each data center opened. PeeringDB lists where data centers are, but not when they opened. It does record when each entry was created, which can be years after the building opened.

## Decision

- Research opening dates by hand and keep them in `reference/data_center_openings.csv`.
- Record a source and a confidence level for each date, along with the size and the kind of operator where known.
- Start with the largest operators, because only large data centers count in the comparison.
- Leave a date empty when no source states it. Dates are never guessed.
- Let the step that matches data centers to counties add new ones to the file in the repository, but never change a row that is already there. The copy in S3 is only ever made from that file.

## Consequences

- This is the slowest part of the project, and it cannot be automated reliably.
- Until dates are entered, no county counts as having a new data center, and no effect can be estimated.
- Every result can be traced to a source for each opening.
