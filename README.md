# Bike-share pipeline

A monthly medallion pipeline (Bronze → Silver → Gold) on Azure Databricks. It combines New York's Citi Bike trip history, the live Citi Bike station feed, and a client's own bike-share records, so the client can judge what running a much larger system would involve.

**Status:** design phase. The notebooks are stubs.

## Where things are

- [docs/project_brief.md](docs/project_brief.md): the client, the data and the questions
- [docs/project_outline.md](docs/project_outline.md): the course requirements
- [docs/design_package.md](docs/design_package.md): our design
- [docs/data_dictionary.md](docs/data_dictionary.md): every field and table, with the mappings
- [exploration/data_findings.md](exploration/data_findings.md): what we found in the data
- [notebooks/](notebooks): the pipeline, numbered in run order
- [CLAUDE.md](CLAUDE.md): full file layout, pipeline rules and Azure names

## Working on it

1. Take a Trello card and make a branch.
2. Build on the development sample, with `env` set to `dev`.
3. Open a pull request. The other partner reviews it before it is merged.

Data and secrets never go in this repository.
