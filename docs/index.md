---
title: Overview
---

# Big Data Centers: Do They Help or Hurt?

When data centers open in a U.S. county, does the county end up better or worse off?

Data centers bring construction work, investment, and tax revenue. They also use large amounts of electricity and water. The evidence on both sides is public, but it is spread across agencies that each publish in their own format, for their own geography, on their own schedule. This project brings that evidence together so counties can be compared fairly.

## Approach

The comparison is between two groups of counties from 2014 through 2025:

- Counties where a large data center opened.
- Similar counties where none did.

Prices, jobs, and wages change everywhere over time, so a change after an opening is not evidence by itself. The effect of a data center is estimated as the extra change in the first group beyond the change in the second. This method is called difference-in-differences.

Small data centers can also add up. The project records every data center it can find, whatever its size, and also measures how a county changes as their number and total power grow.

Suppose electricity prices rose 9% in counties with a new data center and 5% in similar counties without one. The estimated effect is the 4 percentage points between them.

The project also has a [live grid monitor](architecture.md#live-grid-monitor), which shows how much electricity is being used now in regions with data centers. It gives current context and is not part of the comparison.

## Why Counties?

The effect of a data center is local, so the area being compared has to be small enough to show it and large enough to have data. Counties meet both needs better than the alternatives:

- States are too large. One data center barely moves the figures for millions of people.
- Cities are too inconsistent. Their boundaries differ between datasets, and many data centers are built on land outside any city.
- Counties are covered by the main public sources. Jobs, wages, population, and income are all published for them.
- Counties are easy to match. Each one has a standard five-digit code, called a FIPS code, that the datasets share. A few codes changed between 2014 and 2025, most notably when Connecticut's counties were replaced by planning regions, and those places need separate handling.

The main limitation is electricity. Prices are published by state and by utility, not by county, so a county's price has to be estimated from the utilities that serve it.

## Status

The design is documented in the [architecture](architecture.md) and the [decision records](decisions/index.md). The pipeline code is not in the repository yet, and no results are available.
