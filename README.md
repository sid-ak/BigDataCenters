# Big Data Centers: Do They Help or Hurt?

When a large data center opens in a U.S. county, does the county end up better or worse off?

Data centers bring construction work, investment, and tax revenue. They also use large amounts of electricity and water. The evidence on both sides is public, but it is spread across agencies that each publish in their own format, for their own geography, on their own schedule. This project brings that evidence together so counties can be compared fairly.

The documentation is published at [sid-ak.github.io/BigDataCenters](https://sid-ak.github.io/BigDataCenters/).

## Approach

The comparison is between two groups of counties from 2014 through 2024:

- Counties where a large data center opened.
- Similar counties where none did.

Prices, jobs, and wages change everywhere over time, so a change after an opening is not evidence by itself. The effect of a data center is estimated as the extra change in the first group beyond the change in the second. This method is called difference-in-differences.

Suppose electricity prices rose 9% in counties with a new data center and 5% in similar counties without one. The estimated effect is the 4 percentage points between them.

## Status

The project is being published in this repository one part at a time. The documentation site is in place. The data pipeline follows, and no results are available yet.

## Documentation site

The site is generated from the Markdown files in this repository by [Zensical](https://zensical.org/), using the settings in [`mkdocs.yml`](mkdocs.yml). The only requirement is [uv](https://docs.astral.sh/uv/), which installs Python and Zensical.

1. `uv run zensical serve`: preview the site at http://localhost:8000, rebuilt on every change.
2. `uv run zensical build --strict`: build the site into `site/`, failing on a link to a page that does not exist.

A pull request must build without errors. Merging to `main` publishes the site.
