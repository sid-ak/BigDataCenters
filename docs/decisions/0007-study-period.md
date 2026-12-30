# 7. Study Period

- Status: Accepted
- Date: 2026-12-30

## Context

The comparison needs several years of figures before a data center opens, to show how the county was already changing, and enough months after it to show an effect. Many large data centers are recent, so an early end date leaves little time after their openings.

The end date is limited by what the sources have published. Jobs and wages, from BLS QCEW, are the main outcomes. At the time of this decision:

- Jobs and wages were published for all of 2025, but only through June for 2026.
- Population and income for 2025 were due in January 2027.

Three end dates were considered:

- December 2024, when every source in use was complete.
- December 2025, the last full year of jobs and wages.
- June 2026, the latest month of jobs and wages.

## Decision

- Study January 2014 through December 2025, which is 12 full years.
- End on a full year. Hiring rises and falls with the seasons, so half a year cannot be compared fairly with full ones.
- Accept that population and income for 2025 arrive later than jobs. They are used to find similar counties, not to measure the effect.
- Keep the start and end dates as settings in `config/settings.yaml`, and work out the years to download from them.

## Consequences

- Openings in 2023 and 2024 have at least one full year of figures after them.
- Openings late in 2025 have almost no figures after them, so they say little about the effect.
- Population and income for 2025 stay empty until the Census Bureau publishes them.
- Connecticut's jobs figures are empty for the last two years of the period. See [ADR 5](0005-county-definitions-and-missing-values.md).
- BLS can revise recent figures, so a new download of the latest year may change results slightly.
- Adding a later year means changing the end date, downloading that year, and rebuilding the tables.
