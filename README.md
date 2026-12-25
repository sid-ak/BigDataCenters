# Big Data Centers: Do They Help or Hurt?

When a large data center opens in a U.S. county, does the county end up better or worse off? This project answers the question from public data. Its data pipeline and analysis are being published in this repository one part at a time.

The project is documented at [sid-ak.github.io/BigDataCenters](https://sid-ak.github.io/BigDataCenters/), starting with the [overview](docs/index.md) of the question, the method, and the current status.

## Documentation site

The site is generated from the Markdown files in [`docs/`](docs/) by [Zensical](https://zensical.org/), using the settings in [`mkdocs.yml`](mkdocs.yml). The only requirement is [uv](https://docs.astral.sh/uv/), which installs Python and Zensical.

1. `uv run zensical serve`: preview the site at http://localhost:8000, rebuilt on every change.
2. `uv run zensical build --strict`: build the site into `site/`, failing on a link to a page that does not exist.

A pull request must build without errors. Merging to `main` publishes the site.
