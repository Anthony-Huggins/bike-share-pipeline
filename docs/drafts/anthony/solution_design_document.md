# Solution Design Document (draft)

Bike-share pipeline, Project 2, brief 05. Anthony's draft, 2026-12-22, to compare with James's.

It follows the parts that [design_package.md](../../design_package.md) asks for. Companion files:

- [silver_erd.png](silver_erd.png) and [gold_erd.png](gold_erd.png), with their `.mmd` sources
- [data_dictionary.md](data_dictionary.md): every column, its meaning, and the source-to-target mapping
- [data_findings.md](../../../exploration/data_findings.md): the evidence behind the cleaning rules

## Contents

1. [Summary](#1-summary)
2. [Decisions to make together](#2-decisions-to-make-together)
3. [Sources](#3-sources)
4. [Scope and development sample](#4-scope-and-development-sample)
5. [What the samples showed](#5-what-the-samples-showed)
6. [Architecture](#6-architecture)
7. [Landing zone and Bronze](#7-landing-zone-and-bronze)
8. [Silver](#8-silver)
9. [Gold and the client's questions](#9-gold-and-the-clients-questions)
10. [Complex rules](#10-complex-rules)
11. [What one scheduled run does](#11-what-one-scheduled-run-does)
12. [Streaming load](#12-streaming-load)
13. [Reliability](#13-reliability)
14. [Build tasks](#14-build-tasks)

# 1. Summary

Our client runs a mid-sized city's bike-share system and is bidding on a much larger one. It wants to know what demand looks like in a big system, what its own prices would earn there, and how often stations run empty or full.

The pipeline runs once a month on Azure Databricks. It combines three kinds of data:

- **Citi Bike trips:** every New York ride since January 2018, about 237 million by the brief's count
- **Citi Bike live feed:** the state of about 2,500 stations, saved while our collector runs
- **The client's records:** 7 tables in Azure SQL

Bronze keeps the data as it arrived. Silver turns two trip layouts into one clean ride table and keeps history for bikes and prices. Gold holds small tables shaped around the client's 10 questions.

# 2. Decisions to make together

Each has a recommendation, and the rest of this draft assumes it.

| # | Decision | Recommendation | Why |
|---|---|---|---|
| 1 | How to give legacy rides an ID | Hash `bikeid` + `starttime` | It gives the same ID on every run. A random or running number would change, and re-runs would create duplicates |
| 2 | Whether to drop `bikeid` | Use it for the ID, then leave it out of Silver | No question needs it, but it is what makes a legacy ride unique |
| 3 | Bike type for 2018 and 2019 | `unknown`, shown as "Not recorded" | The legacy files do not say. Calling them all classic would be a guess |
| 4 | Birth year and gender | Leave in Bronze only | No question uses them, and the current layout dropped them |
| 5 | The extra copies of 2018 | Load every file, remove copies in Silver | Nothing is hidden, and it proves reliability case 2 on real data. It costs about 3.4 GB of extra Bronze |
| 6 | Which month a ride belongs to | The month it started | The files themselves are not consistent |
| 7 | How far to go matching legacy stations | Simple match, lowest priority | No question compares stations before 2020. We could skip it if time is short |
| 8 | History tables | Bikes and price plans | Questions 9 and 10 each need one |
| 9 | Which questions to answer | 1, 3, 4, 7, 8, 9 and 10 first; then 2, 5 and 6 | Covers the event feed and history rules, with two to spare |
| 10 | How the stream runs | Once per scheduled run, then stop | The client looks at results monthly, so an always-on cluster is wasted money |

**To ask the instructor:**

1. A member who asks to be forgotten must be deleted, but Bronze "only grows". May we erase that person's details from Bronze? We recommend yes.
2. How are part minutes charged, and does the e-bike fee replace the ordinary per-minute fee or add to it? We can also test this against `amount_charged` when the database arrives.
3. Do we have the scope right? The latest archive is November 2026, so our full load should end with November 2025.

# 3. Sources

| Source | Where | Format | One record is | How we get it |
|---|---|---|---|---|
| Trip history | `https://s3.amazonaws.com/tripdata` | CSV in zip archives | One ride | Download each archive once |
| Station list | `https://gbfs.lyft.com/gbfs/2.3/bkn/en/station_information.json`, plus `system_regions.json` | JSON | One station | Collector, once on each day it runs |
| Station status (event feed) | `https://gbfs.lyft.com/gbfs/2.3/bkn/en/station_status.json` | JSON | One station at one moment | Collector, once a minute |
| Client records | Azure SQL `sqldb-de-t05-eus`, schema `src` | 7 tables | See the data dictionary | JDBC, password from Key Vault |

Only the client database needs a password.

# 4. Scope and development sample

| | Trip months | Size unzipped |
|---|---|---|
| First full load | January 2018 to November 2025 | About 49 GB, including the repeated 2018 files |
| Scheduled run 1 | December 2025 | 0.4 GB |
| Scheduled run 2 | January 2026 | 0.35 GB |

- **Archives:** 6 yearly (2018 to 2023) and 23 monthly (January 2024 to November 2025).
- **Rows:** about 237 million rides after duplicates are removed, by the brief's count. We have not counted them ourselves.
- **Download time:** not yet measured. Time one archive from Databricks before the full load.
- **A useful side effect:** run 1 completes 2025, so "the latest full year" changes from 2024 to 2025. Answer the questions after run 1.

**Development sample: about 300 MB (estimated).** It must hold every kind of record our rules handle, so it is cut from five months:

| Slice | Why it is there |
|---|---|
| January 2018, first and last 2 days, from **both** copies | Legacy layout, repeated files |
| December 2019, 2 days, plus every ride that ended in January 2020 | Rides that appear in both layouts |
| January 2020, 2 days, plus every ride that started before 2020 | Same rides in the current layout |
| November 2025, days 1 to 7 | Clock change on November 2, lost trailing zeros |
| December 2025, days 1 to 7 | The second period |

A one-off notebook in `exploration/` cuts the slices and writes them to the `dev` landing folder. The pipeline then treats them like any other files.

# 5. What the samples showed

We read the start of all 258 trip files since 2018 (about 3.4 million rides), and several files in full. "Seen" below means seen in those samples, not counted across all the data.

**The layout change is real, but its date is different now.** Citi Bike did change layouts, and James's column lists are right. But the 2020 and 2021 files have since been reissued in the current layout. In the files published today, only **2018 and 2019** are legacy. The code should still decide by reading each file's header, never by its date, because files can be reissued again.

| # | Problem | Evidence | Rule |
|---|---|---|---|
| 1 | **2018 is packaged twice, and April 2018 three times** | 35 files where 21 would do. January's two copies hold the same 718,994 rides | Remove duplicates on `ride_id` |
| 2 | The two copies are not identical text | About 20,000 January rows differ in the last digits of a latitude | Compare keys, never whole rows |
| 3 | **Rides crossing from 2019 to 2020 appear in both layouts** | All 136 such rides in December 2019 are also in January 2020 | Drop the legacy copy when start and end times both match |
| 4 | Files are grouped by end month, but some by start month | April 2026 is by start. It shares at least 275 rides with May | Remove duplicates across the whole table, not within a file |
| 5 | Archives are packed four ways | Folders of CSVs; zips inside a zip; `_1.csv` parts; `-part1.csv` parts | Search each archive for CSVs, opening inner zips. Skip `__MACOSX` |
| 6 | Some rides end before they start | 37 seen, all in the hour when clocks go back in November | Add one hour when a ride goes backwards in that hour |
| 7 | Station IDs lost a trailing zero | `7386.1` is `7386.10` | Read as text, pad to two decimals, on both sides of the join |
| 8 | A trailing underscore marks a **different** station | `5303.06` and `5303.06_` are both live, a few metres apart | Never strip it |
| 9 | Legacy station IDs are a different numbering | `72`, sometimes `72.0` or `NULL` | Station matching rule, section 10 |
| 10 | A station's coordinates vary from ride to ride | Over 50 m for 472 of 2,655 stations, up to 7 km | Take position from the station list, or the median |
| 11 | Old station IDs drop out of the live list | 98% of 2026 rides match today's list, 86% of 2020 rides | Keep the station, marked as not in the live list |
| 12 | Very long rides | Up to 295 days in 2020 | Keep as reported; question 3 separates them |
| 13 | Some rides have no end station | Up to 18% at the start of one file (July 2022) | Keep, with a null end station |

**One warning about late 2026.** In the October and November 2026 files, 99% of rides are marked `member`, against about 80 to 85% before, and ride IDs become numbers. It looks like a change at the source. It is outside our scope unless we make 11 or more monthly runs, but do not use those months in an answer without checking.

**Not yet known.** The client database has not arrived, so everything about its values, types and problems is an assumption.

# 6. Architecture

```mermaid
flowchart LR
    subgraph S[Sources]
        A[Citi Bike trip archives]
        B[Station list and live status feed]
        C[(Client database, schema src)]
    end
    subgraph L[Landing zone]
        L1[trips]
        L2[station_list and station_status]
    end
    subgraph D[Delta tables]
        BR[Bronze: as it arrived]
        SI[Silver: clean, one copy, history]
        GO[Gold: facts and dimensions]
        V[Lookup tables and views]
    end
    Q[Quarantine]
    A -->|01_ingest| L1
    B -->|collector_station_feed| L2
    L1 -->|02_bronze| BR
    L2 -->|02_bronze, Structured Streaming| BR
    C -->|02_bronze| BR
    BR -->|03_silver| SI
    BR -->|03_silver, rejected rows| Q
    SI -->|04_gold| GO
    GO -->|05_views| V
    V -->|06_analysis| R[Client's answers]
```

`00_run_pipeline` starts 01 to 05 in order. Every step writes to `run_log` and moves its mark in `load_control` only after it succeeds.

# 7. Landing zone and Bronze

```
landing/
├── dev/
└── prod/
    ├── trips/
    │   ├── archive/2018-citibike-tripdata.zip      kept so we download once
    │   └── csv/archive=2018-citibike-tripdata/...  unpacked, original file names
    ├── station_list/date=2026-12-22/...json
    ├── regions/date=2026-12-22/...json
    └── station_status/date=2026-12-22/hour=14/20261222T141500Z.json
```

- The 2018 archive repeats file names in different folders, so unpacking must keep the folder path or files will overwrite each other.
- A download is written under a temporary name and renamed only when its size matches the size S3 reports.
- `JC` archives are never downloaded.

**Bronze tables:** `trip_legacy`, `trip_current`, `station_list`, `region`, `station_status`, and one for each client table. Each keeps its source columns as text or as sent, plus `source_file` and `loaded_at`. The station feeds are held as one JSON text column per response.

The two trip layouts get separate Bronze tables because Bronze may not rename columns. The file's header decides which table it goes to. A header that matches neither stops the run and names the unexpected columns.

# 8. Silver

![Silver ERD](silver_erd.png)

12 tables. The column-by-column mapping is in the [data dictionary](data_dictionary.md#2-silver-tables).

### Bringing the two layouts together

| Current layout | Legacy layout | Silver |
|---|---|---|
| `ride_id` | hash of `bikeid`, `starttime` | `ride_id` |
| `rideable_type` | not recorded | `bike_type` |
| `started_at`, `ended_at` | `starttime`, `stoptime` | `started_at`, `ended_at` |
| calculated | `tripduration` | `duration_seconds` |
| `start_station_id`, `end_station_id` | `start station id`, `end station id` | `start_station_key`, `end_station_key`, matched |
| `start_lat` and the rest | `start station latitude` and the rest | `start_lat` and the rest |
| `member_casual` | `usertype` | `rider_type` |

`bikeid` and `starttime` together were unique in both full legacy months we checked (January 2018 and December 2019).

### What goes to quarantine

Only rows that cannot be true or cannot be used: a time that will not parse, no ride ID, an end before the start after the clock fix, an unknown rider or bike type. Unusual values, such as a 295-day ride, are kept as reported.

### Partitioning

| Table | Partition | Why |
|---|---|---|
| `citibike_ride` | `ride_month` | Most questions ask by month, and a run changes only a few months. About 95 partitions of roughly 0.7 to 5 million rides |
| `client_ride` | `ride_month` | Same shape. It is small, so this is mainly for consistency |
| `citibike_station_status` | `status_date` | One day at one reading a minute is about 3.6 million rows |

### History

| Table | Key | Tracked columns | A version starts |
|---|---|---|---|
| `client_bike_history` | `bike_id` | `status`, `bike_type`, `purchase_cost` | At the row's `updated_at` |
| `client_price_plan_history` | `plan_id` | All fees, `included_minutes`, `status` | On the first day of the run's month. The brief says prices always change then, and the table has no `updated_at` |

A bike that changes twice between two runs shows only its last state. The month-end answers in question 9 are still right.

### Changes in the client's records

| Table | New and changed rows | Deleted rows |
|---|---|---|
| `bike`, `member`, `ride`, `work_order` | `updated_at` later than the watermark | Read all the IDs and compare |
| `station`, `price_plan` | No `updated_at`, so read the whole table and compare. They are small | Same comparison |

A deleted member is removed from Silver. Their rides stay, with an ID that no longer leads to a person.

# 9. Gold and the client's questions

![Gold ERD](gold_erd.png)

6 dimensions and 8 facts. Citi Bike rides are summarized, not copied. `fact_citibike_ride_length` counts rides by month, rider type, bike type and whole minutes, so a few hundred thousand rows can still price every ride or find any share over a limit.

| # | Question, in short | Gold tables | Note |
|---|---|---|---|
| 1 | Rides and typical length by month | `fact_citibike_month` | Bike type is "Not recorded" for 2018 and 2019 |
| 2 | Busiest stations, and where bikes drain | `fact_citibike_station_hour`, `dim_station` | |
| 3 | Shares over 30 and 45 minutes | `fact_citibike_ride_length` | Rides under a minute are almost all removed by Citi Bike already. Say so |
| 4 | Citi Bike rides at the client's prices | `fact_citibike_ride_length`, `dim_price_plan` | Needs the price rule |
| 5 | The client compared with Citi Bike | `fact_client_ride`, `fact_citibike_month`, `fact_citibike_ride_length` | Same calendar months only |
| 6 | Cost of keeping a bike running | `fact_work_order`, `fact_client_ride`, `dim_bike` | Rides cover about 4 months. Compare with work orders from the same months |
| 7 | Bikes and docks by hour | `fact_station_status_hour`, `dim_station` | **Event feed.** Shows collector gaps |
| 8 | Stretches over 30 minutes empty or full | `fact_station_outage`, `fact_citibike_station_hour` | **Event feed** |
| 9 | Fleet state at each month end | `fact_bike_month_end` | **History** |
| 10 | What rides should have cost | `fact_client_ride`, `dim_price_plan` | **History** |

**First views:** `v_citibike_monthly`, `v_revenue_at_client_prices`, `v_station_outages`, `v_fleet_month_end`, `v_client_ride_pricing`.

# 10. Complex rules

### Rule A: empty and full stretches (question 8)

This is our main complex rule.

1. Keep one reading per station per feed update.
2. Keep only readings where the station is installed and renting. For "full", it must also be returning.
3. Put each station's readings in time order.
4. Start a new stretch when the state changes, or when more than 5 minutes passed since the last reading.
5. Group the readings of each stretch. It ends at the first reading after it, or at its last reading if a gap follows.
6. Mark stretches that touch a gap, because the real one may be longer.
7. Question 8 counts stretches longer than 30 minutes.

The 5 minutes is our choice. The feed updates every minute, so 5 allows for a few missed calls.

### Rule B: what a ride should cost (questions 4 and 10)

1. Find the plan version in force on the day the ride started.
2. Round the length up to whole minutes.
3. Start with the unlock fee.
4. Classic bike: add `per_minute_fee` for each minute beyond `included_minutes`.
5. E-bike: add `ebike_per_minute_fee` for every minute.

Steps 2 and 5 are assumptions. Test them on real `amount_charged` values before relying on them.

### Rule C: one identity for each station

1. **Clean the ID.** Text; pad trip IDs to two decimals; remove `.0` from legacy IDs. Keep underscores.
2. **Trip files to live feed:** match the trip ID to `short_name`. Question 8 depends on this.
3. **Legacy to current:** match to the nearest current station within 25 metres.
4. If none, match on the exact name.
5. If none, keep it as its own retired station.

In our sample, steps 3 and 4 matched about 97% of legacy rides. Names alone matched 92%, because of changes such as "Avenue C" to "Ave C".

# 11. What one scheduled run does

Example: `run_date = 2025-12-01`.

| Source | What counts as new | How the run finds it |
|---|---|---|
| Trips | The December 2025 archive | Name built from `run_date` |
| Station list and status | Files saved since the last run | Structured Streaming checkpoint |
| Client tables | Rows added, changed or deleted since the last run | Watermark and ID comparison, section 8 |

A December archive also holds a few rides that started in November or earlier. The run merges them into their own month in Silver, then rebuilds every Gold month it touched.

### Parameters

| Notebook | Parameter | Meaning | Default |
|---|---|---|---|
| All | `env` | `dev` or `prod`: chooses folders and tables | `dev` |
| 00 to 05 | `run_date` | First day of the month being loaded | `2025-12-01` |
| 00 to 03 | `load_type` | `full` loads from `start_month` to `run_date`; `month` loads one month | `month` |
| 00 to 03 | `start_month` | First month of a full load | `2018-01-01` |
| 04 | `outage_gap_minutes` | Gap that ends a stretch in rule A | `5` |
| Collector | `poll_seconds` | Time between calls | `60` |

# 12. Streaming load

The collector's files reach Bronze through a Structured Streaming query using Auto Loader. It starts with each scheduled run, loads whatever has landed, and stops (`availableNow`). The checkpoint, one per environment, remembers which files are done.

The client uses the results once a month, so loading within seconds would only add cost. The collector runs separately and must be stopped at the end of each day.

At one call a minute the status feed saves about 1 MB a time, or roughly 1.5 GB for a full 24 hours.

# 13. Reliability

| # | Case | How the design handles it |
|---|---|---|
| 1 | A step runs twice | Silver merges on keys. Gold replaces the months it touched |
| 2 | Same file or event twice | One row per key. The 2018 archive is a real example |
| 3 | A late record | Merged into its own month, and that month's Gold is rebuilt |
| 4 | A malformed record | Goes to `quarantine` with the rule it broke; the run completes |
| 5 | A column changes | The header is checked against both known layouts. Anything else stops the run and names the column |
| 6 | A download is cut off | Retried up to 5 times with growing waits. The file is renamed only when its size is right |
| 7 | A run fails partway | The watermark has not moved, so the same run is simply repeated |

For each Bronze to Silver load: rows read = rows written + quarantined + duplicates removed. Any other result stops the run.

# 14. Build tasks

First Trello cards. "Done when" is how we will know.

| # | Task | Done when |
|---|---|---|
| 1 | Create the Azure resources | Both partners can read the storage account from a notebook |
| 2 | Build and start the collector | A day of files has landed. **Do this first: missed minutes cannot be recovered** |
| 3 | Cut the development sample | It is under 500 MB and holds all five slices |
| 4 | Ingest trip archives | All four packings unpack, and a cut-off download is retried |
| 5 | Bronze for trips and stations | Both layouts load with written schemas |
| 6 | Silver rides | The two January 2018 copies become one, and the 2019 to 2020 rides appear once |
| 7 | Silver stations | Trip rides join to the live feed |
| 8 | Explore the client database | Every "to confirm" in the data dictionary is settled |
| 9 | Silver client tables and history | A second month adds, changes and deletes the right rows |
| 10 | Gold tables and views | Questions 1, 3, 4, 7, 8, 9 and 10 can be answered |
| 11 | Run log, watermarks and checks | A second run of the same month changes nothing |
| 12 | Streaming load | Stopping and restarting repeats and skips nothing |
| 13 | Reliability notebook | All seven cases pass |
