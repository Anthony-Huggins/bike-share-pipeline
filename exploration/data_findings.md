# Data findings

What we found when we explored each source. Record what was checked, so that nobody mistakes one month for all of them.

## Citi Bike trip history: January 2024 only

Checked 2026-12-21 against `202401-citibike-tripdata.zip`: 2 CSV files, 1,888,085 rides, about 369 MB unzipped, 13 columns. One row is one ride.

| Field | What it holds | What we found |
|---|---|---|
| `ride_id` | Unique 16-character ID | No blanks, no duplicates |
| `rideable_type` | Type of bike | `electric_bike` 64%, `classic_bike` 36% |
| `started_at` | When the ride began, to the millisecond | One format; 410 rides began in December 2023 |
| `ended_at` | When the ride ended | All in January 2024 |
| `start_station_name` | Station where the ride began | 2,128 names; 0.06% blank |
| `start_station_id` | Code for that station, like `6140.05` | 2,223 IDs; 0.06% blank |
| `end_station_name` | Station where the ride ended | 2,166 names; 0.29% blank |
| `end_station_id` | Code for that station | 2,185 IDs; 0.29% blank; 183 rides end at `JC` or `HB` stations |
| `start_lat`, `start_lng` | Position of the start | Blank when the start station is blank |
| `end_lat`, `end_lng` | Position of the end | 0.29% blank |
| `member_casual` | Type of rider | `member` 89%, `casual` 11% |

### Problems that need a cleaning rule

The rules are not decided yet.

1. **Station IDs lost a trailing zero.** `7386.1` and `7386.10` are both 2 Ave & E 99 St. It affects 58,970 starts and 6,788 ends, and gives 92 start stations two IDs. Reading IDs as text and padding to two decimals joins them again.
2. **Three station names have two IDs that padding does not join:** Amsterdam Ave & W 119 St, DeKalb Ave & S Portland Ave, Warren St & Roosevelt Ave.
3. **5,505 rides have no end station.** 581 of them lasted over 24 hours.
4. **887 rides share their exact end time with at least four others,** and typically last about four hours. They may have been closed by the system. That is a guess.
5. **Rides cross month boundaries.** Decide whether a ride belongs to its start month or its file.

### For question 3

No ride is shorter than one minute, so that group is empty in this file. Check whether older files still hold such rides.

## Trip history: every month since 2018, sampled

Checked 2026-12-22. We read the first 2.5 MB of each of the 258 trip files from January 2018 to November 2026 (about 3.4 million rides), and some files in full. The start of a file is not a random sample, so treat shares as rough.

**Two layouts.** In the files published today, 2018 and 2019 use the legacy layout (15 fields) and everything from January 2020 uses the current one (13 fields). The 2020 and 2021 archives were replaced in 2024, which probably explains why older write-ups date the change to February 2021.

**Packing.** 2018: CSVs loose and again in month folders. 2019: month folders. 2020 to 2023: a zip for each month inside the yearly zip. 2024 onward: `_1.csv` parts, except April, October and November 2026, which use `-part1.csv`.

| Check | Result |
|---|---|
| January 2018, both copies in full | 718,994 rides in each, all the same by bike, start, end and stations. About 20,000 rows differ in the last digits of a latitude |
| April 2018 | Three copies by file size |
| `bikeid` + `starttime` unique | Yes, in January 2018 and December 2019 (955,210 rides) |
| December 2019 rides that ended in January 2020 | 136. All 136 are also in the January 2020 file, matching to the millisecond |
| January 2020 rides that started before 2020 | 213, the oldest from January 2019 |
| April and May 2026 | April is grouped by start month, May by end month. 275 rides in May's first file are also in April |
| Duplicate `ride_id` inside one month | None in January 2020, January 2024 or April 2026 |
| Rides that end before they start | 37 seen, all between 1 and 2 AM on the November clock-change day |
| `tripduration` against the clock | Agrees, except by an hour for rides that cross a clock change |
| Longest ride | 295 days (September 2020). After 2023 the samples stop near 25 hours |
| `rideable_type` in January 2020 | 421 e-bike rides out of 1,243,407 |
| October and November 2026 | 99% `member`, checked in one full file from each, and numeric ride IDs. Looks like a change at the source |

**Station IDs.** Legacy IDs are a different numbering (`72`). A trailing underscore (`5303.06_`) is a separate station close to the one without it. Rare forms: `SYS038`, `_OLD`, `190 Morgan`.

**Ride coordinates vary.** For the same station ID they differ by over 50 m for 472 of 2,655 stations.

**Rides whose start station is in today's list:** 86% for 2020, 90% for 2022, 95% for 2024, 98% for 2026.

## Station list and live feed

Checked 2026-12-21 and 22.

- `short_name` holds the trip files' station ID. `station_id` is the live feed's own ID. The list is the only link between the two.
- 2,521 stations: about 2,400 New York, 78 Jersey City, 28 Hoboken, 12 with no region. In one day, 1 was added and 7 changed.
- 23 stations report a capacity of 0. One live ID has also lost its trailing zero (`6131.1`).
- 82 stations were not renting and 34 not installed. Leave them out of "empty" and "full".
- 269 of the 2,439 active stations were empty and 121 full at the moment we looked.
- 29 stations report `last_reported` as 86400, which means never.
- Capacity did not equal bikes plus docks at about a third of stations, so do not calculate one from the other.

## Still to explore

- [ ] Client database, once the setup script is supplied
- [ ] Exact row counts, during the full load
- [ ] The live feed over a full day
