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

## Still to explore

- [ ] Trip history from an early year such as 2018: are the columns the same?
- [ ] A yearly archive: how is it packed?
- [ ] Station list, and how its identifiers match the trip files' station IDs
- [ ] Station status feed
- [ ] Client database, once the setup script is supplied
