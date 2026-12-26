# 7. Publication in Parts

- Status: Accepted
- Date: 2026-12-25

## Context

The first version of the pipeline was built quickly in a private repository. It works from download to finished table:

- Four sources are in place: county boundaries, population and income, data center locations, and jobs and wages.
- The main table has a row for all 3,143 counties in all 132 months, and it passed its quality checks.
- It holds 1,382 data centers, of which 1,358 are matched to a county.

It does not answer the question yet:

- No opening dates have been researched, so there is nothing to compare.
- Electricity, water, air quality, and taxes are planned but not included.
- No effect has been estimated.

The work was also hard to follow, because the design, the build steps, and the history were mixed in one long document.

## Decision

- Move the finished work into a new public repository, one reviewed part at a time.
- Start with the documentation site and the architecture, so that the code that follows can be read against them.
- Improve clarity along the way, and make the change to S3 in [ADR 6](0006-one-copy-of-the-data-in-s3.md), but add no new sources or analysis until the existing work has moved.

## Consequences

- The documentation describes more than the repository contains until the code has moved.
- New progress waits, including the opening dates that the comparison depends on.
- Each part is understood and reviewed before the next one is added.
