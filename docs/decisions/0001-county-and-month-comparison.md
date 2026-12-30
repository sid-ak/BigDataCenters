# 1. County and Month Comparison

- Status: Accepted
- Date: 2026-11-18

## Context

The project asks whether a new data center helps or hurts the place it opens in. Jobs, prices, and wages change everywhere over time, so a change after an opening does not show that the data center caused it.

Two choices follow from that: what kind of place to compare, and how to separate the effect of a data center from everything else.

## Decision

- Compare counties. They are small enough to show a local effect, and the main public sources publish figures for them.
- Use one row per county and month, from January 2014 through December 2025. The period is long enough to leave several years before and after an opening near the middle of it. See [ADR 7](0007-study-period.md).
- Compare counties where a large data center opened with similar counties where none did. The effect is the extra change in the first group, a method called difference-in-differences.
- Count a data center as large at 20 megawatts or more, or when a very large cloud operator runs it. Small ones inside office buildings are not expected to change the figures for a whole county.

## Consequences

- Every source has to be converted to counties and months, which is most of the work in the pipeline.
- The comparison needs the month that each large data center opened. See [ADR 4](0004-researched-opening-dates.md).
- Some sources do not publish by county. Electricity prices, for example, have to be estimated from the utilities that serve each county.
