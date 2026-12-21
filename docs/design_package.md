# Design Package

Fill in each part when that part of the pipeline is designed. The full wording of each requirement is in [project_outline.md](project_outline.md).

# First version: due at the design review

## 1. Sources
For each public dataset and the event feed: where it is published, how we get it, its format, what one record represents.

## 2. Full-load scope
Rows, size, estimated download time, and what one month adds.

## 3. Development sample
How we cut it, and its size (500 MB or less, at least two months, every kind of record our rules handle).

## 4. What the samples showed
See [data_findings.md](../exploration/data_findings.md).

## 5. Architecture diagram

## 6. Landing zone folder layout

## 7. Silver ERD
Public datasets, event feed and client records.

## 8. Mapping: public datasets and event feed → Silver

| Target table | Target column | Source column | Rule type | Rule |
|---|---|---|---|---|

Rule types: straight copy, calculation, lookup, aggregation, complex rule.

## 9. Build tasks
These become the first Trello cards.

# Added by the code review

## 10. Mapping: client records → Silver, and Silver → Gold

## 11. Gold ERD

## 12. Client questions we will answer
At least 5, with one from the event feed (7 or 8) and one about an earlier date (9 or 10).

| Question | Gold table that answers it |
|---|---|

## 13. What one scheduled run does
Source by source: what counts as new, and how the run finds it.

## 14. Notebook parameters

| Notebook | Parameter | Meaning | Default |
|---|---|---|---|

## 15. Silver partitioning, and why

## 16. History table
The key column, and the columns whose changes we track.

## 17. Complex rule
Its steps, written out.

# Final version

## 18. Streaming load
How it works, when it runs, why we chose that, and where it tracks its progress.
