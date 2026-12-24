# Bike-share pipeline

Project 2 of the EY Data Engineering course, built by a team of two. A monthly Bronze → Silver → Gold pipeline in PySpark and Spark SQL on Azure Databricks. The client runs a mid-sized city's bike-share system and wants to learn from New York's Citi Bike before bidding on a larger one.

**Status:** Phase 1 (discovery and design). The notebooks are stubs that list what to build.

## Read these first

| Doc | What it is | Use it for |
|---|---|---|
| `docs/project_outline.md` | The course's full requirements, the same for every team | Rules, phases, deliverables, reliability cases. **If it disagrees with the brief, it wins.** |
| `docs/project_brief.md` | Our client brief (05, Bike-Share Fleet) | Sources, URLs, client tables, load scope, the 10 business questions |
| `docs/design_package.md` | Our plan, and by the end the record of what we built | Our decisions. Update it whenever one changes |
| `docs/data_dictionary.md` | Every source field, every Silver and Gold column, and the source-to-target mappings | Column names, types and rules |
| `exploration/data_findings.md` | What we found in the real data | Cleaning rules, before writing Silver |

The outline and brief are copies of course material: do not edit them.

## File layout

```
bike-share-pipeline/
├── CLAUDE.md                      this file
├── README.md                      short introduction for people
├── docs/
│   ├── project_outline.md         course requirements (do not edit)
│   ├── project_brief.md           client brief (do not edit)
│   ├── design_package.md          graded deliverable 1
│   ├── data_dictionary.md         every source field and every table we build, with the mappings
│   └── diagrams/                  architecture diagram, Silver and Gold ERDs (`.mmd` source and `.png`)
├── notebooks/                     the pipeline, numbered in run order
│   ├── 00_run_pipeline.ipynb      runs 01 to 05, stops at the first failure
│   ├── 01_ingest.ipynb            Citi Bike archives → landing zone
│   ├── 02_bronze.ipynb            landing zone + client database → Bronze
│   ├── 03_silver.ipynb            Bronze → Silver, quarantine, history
│   ├── 04_gold.ipynb              Silver → Gold
│   ├── 05_views.ipynb             lookup tables and views (Spark SQL)
│   ├── 06_analysis.ipynb          answers to the client's questions (Spark SQL)
│   ├── 07_reliability.ipynb       proof of the seven reliability cases
│   └── collector_station_feed.ipynb  polls the live feed, outside the numbered run
├── exploration/                   discovery notebooks; pandas is allowed only here
│   └── data_findings.md           what the samples showed
└── data/                          local samples, git-ignored; create it if you need it
```

Notebooks are Jupyter files (`.ipynb`). They open in VS Code and import into Databricks as they are. Clear all outputs before committing, so that pull requests show only code changes and no data ends up in git. The exceptions are the final `06_analysis` and `07_reliability`, whose results are part of the submission.

## Rules for the pipeline

- Every pipeline notebook takes `env` (`dev` or `prod`, default `dev`) and `run_date` (first day of the month being loaded). Work dates out from `run_date`, never from today.
- Build paths and table names from the parameters in one cell at the top. No personal paths and no hard-coded dates.
- No pandas in `notebooks/`. Use Spark's built-in functions; a Python UDF needs a comment saying why.
- Read every source with a written schema, never an inferred one.
- Bronze only grows and changes nothing. Add the source file or table and the load time to every row.
- No row is dropped silently: rejected rows go to a quarantine table with the rule they broke.
- Running a period twice must leave Silver and Gold unchanged.
- Move a watermark forward only after the load has succeeded.
- Every step writes to the run log and reconciles its row counts. An unexplained difference stops the run.
- Fail loudly: catch an error only to retry or log it, then raise it again.
- Read secrets from the Databricks secret scope. Never print or commit one.
- Never write to the client's `src` schema.
- Until the code review is passed, use only the development sample: 500 MB or less, covering at least two months.

## Azure names

The team code is `t05`; the region is East US.

| Resource | Name |
|---|---|
| Resource group | `rg-de-t05-eus` |
| Storage account | `stdet05eus` |
| Key Vault, and the secret scope named after it | `kv-de-t05-eus` |
| Azure SQL server / database | `sql-de-t05-eus` / `sqldb-de-t05-eus` |

## Easy to get wrong

- **Station IDs are text.** Some lost a trailing zero (`7386.1` is `7386.10`). See `exploration/data_findings.md`.
- **`JC` archives are New Jersey and out of scope**, though a few New York rides end there.
- **The client's city is not New York.** Its data shares no ID with Citi Bike's; compare them on measures only.
- **Client times are its own city's local time.**
- **The live feed gives state, not events:** how many bikes are at a station now, not which bike left.
- **Stop the collector and any streaming query at the end of the day.** A running cluster costs money.

## How the team works

Work is tracked on Trello: Backlog, In Progress, In Review, Done. Each card has one owner. Work goes on a branch and is reviewed by the other partner before it is merged. Both partners must be able to explain every notebook.
