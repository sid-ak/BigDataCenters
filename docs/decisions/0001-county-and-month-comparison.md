# 1. County and Month Comparison

- Status: Accepted
- Date: 2026-12-30

## Context

The project asks whether new data centers help or hurt the place they open in. Jobs, prices, and wages change everywhere over time, so a change after an opening does not show that the data center caused it.

Data centers also arrive in different ways. Some counties get one very large site, and others gain many small ones over several years. A rule that counts only large sites would miss the second kind.

Three choices follow from that:

- What kind of place to compare.
- How to separate the effect of data centers from everything else.
- Which data centers to count.

## Decision

- Compare counties. They are small enough to show a local effect, and the main public sources publish figures for them.
- Use one row per county and month, from January 2014 through December 2025. The period is long enough to leave several years before and after an opening near the middle of it. See [ADR 7](0007-study-period.md).
- Record every data center, whatever its size, with its power in megawatts where a source gives it.
- Measure two effects from the same table:
    - A large opening. Counties where a large data center opened are compared with similar counties where none did. The effect is the extra change in the first group, a method called difference-in-differences.
    - Gradual build-up. The analysis measures how a county's figures change as the number and total power of its data centers grow.
- Leave the size that counts as large to the analysis, as a setting. The tables hold no such limit.
- Choose that size from the power figures collected, before measuring any effect on jobs, wages, or prices. Choosing it afterward would make it possible to pick the size that gives a preferred result. The choice gets its own decision record, and results are also reported for other sizes.
- Do not use the operator's name as a sign of size. A large technology company may build or rent through other companies, so the name on a site is not reliable.

## Consequences

- Every source has to be converted to counties and months, which is most of the work in the pipeline.
- Both effects need the opening month and power of each data center, including small ones. See [ADR 4](0004-researched-dates-and-power.md).
- The size limit can change without rebuilding the tables.
- Gradual build-up has no single month that separates before from after, so it needs a different method from a large opening.
- Which counties are similar enough to compare with is also decided in the analysis. A county whose data centers have not been researched cannot be counted as having none.
- Some sources do not publish by county. Electricity prices, for example, have to be estimated from the utilities that serve each county.
