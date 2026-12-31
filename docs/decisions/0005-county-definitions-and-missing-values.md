# 5. County Definitions and Missing Values

- Status: Accepted
- Date: 2026-11-18

## Context

Counties are not fixed. Between 2014 and 2025 two were renamed, one Alaska county was split in two, and Connecticut replaced its counties with planning regions.

The jobs data also has more than one kind of gap. Some figures are withheld to protect single employers, while others are missing because the county has no such employer at all. Treating the two the same way would turn unknown figures into false zeros, or real zeros into unknowns.

## Decision

- Use the 2020 county definitions for every year: 3,143 counties in the 50 states and the District of Columbia.
- Move figures for renamed counties to their 2020 codes.
- Leave figures empty where the old and new places do not match one to one. This affects two Alaska counties in the early years and Connecticut in the later ones.
- Store a withheld figure as empty.
- Store a zero when the source covers the county but lists no employers in that industry.

## Consequences

- Every county has a row for every month, so gaps are visible.
- Connecticut has to be left out when testing how reliable a result is.
- Figures for single industries have many gaps. In the data center industry, 64% of quarterly county figures from private employers were withheld from 2014 through 2024.
- Renamed counties appear twice in the year they changed, so the pipeline has to remove the duplicate after moving the codes.
