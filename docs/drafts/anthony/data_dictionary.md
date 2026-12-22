# Data dictionary (draft)

Anthony's draft, 2026-12-22. One dictionary for every source field and every table we build. No source came with a full dictionary, so each source field says where its definition is from.

| Label | Meaning | Fields |
|---|---|---|
| Provided | The publisher or the brief defines it, sometimes only by its label. Shortened here | 53 |
| Part provided | They name or hint at it, and we filled in the rest from the data | 15 |
| Ours | Nobody defines it. We worked it out from its name or its values | 45 |

Where definitions come from:

- **Trip files:** the [Citi Bike system data page](https://citibikenyc.com/system-data). It lists the fields but defines only a few.
- **Station list and live feed:** the [GBFS 2.3 documentation](https://github.com/MobilityData/gbfs/blob/v2.3/gbfs.md). It is thorough, but Citi Bike adds fields that it does not cover.
- **Client database:** the [project brief](../../project_brief.md) lists every column and explains some. The types and code values are not known until the setup script arrives, so check every "to confirm".

## Contents

1. [Source fields](#1-source-fields)
2. [Silver tables](#2-silver-tables)
3. [Gold tables](#3-gold-tables)
4. [Pipeline tables](#4-pipeline-tables)
5. [Code values](#5-code-values)

# 1. Source fields

## Trip files, legacy layout: 2018 and 2019

One row is one ride. 15 fields.

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `tripduration` | whole number | Provided | Trip duration in seconds |
| `starttime` | date and time | Provided | Start time and date. New York wall-clock time, four decimals (note is ours) |
| `stoptime` | date and time | Provided | Stop time and date |
| `start station id` | number as text | Part provided | Station ID. An older numbering than today's: `72`. Written `72.0` in some files, and `NULL` or blank when missing |
| `start station name` | text | Provided | Start station name |
| `start station latitude` | decimal | Provided | Station latitude |
| `start station longitude` | decimal | Provided | Station longitude |
| `end station id` | number as text | Part provided | Station ID, written as above |
| `end station name` | text | Provided | End station name |
| `end station latitude` | decimal | Provided | Station latitude |
| `end station longitude` | decimal | Provided | Station longitude |
| `bikeid` | number | Provided | Bike ID. Not in the current layout |
| `usertype` | text | Provided | Customer = 24-hour pass or 3-day pass user; Subscriber = annual member |
| `birth year` | year | Provided | Year of birth. Values go back to 1885, so it is not reliable. Not loaded into Silver |
| `gender` | code | Provided | 0 = unknown, 1 = male, 2 = female. Not loaded into Silver |

## Trip files, current layout: January 2020 onward

One row is one ride. 13 fields.

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `ride_id` | text | Part provided | Ride ID. 16 characters, usually letters and digits, up to September 2026; a number of up to 19 digits from October 2026 |
| `rideable_type` | text | Part provided | Rideable type. Values seen: `classic_bike`, `electric_bike` |
| `started_at` | date and time | Provided | Started at. New York wall-clock time, three decimals (note is ours) |
| `ended_at` | date and time | Provided | Ended at |
| `start_station_name` | text | Provided | Start station name |
| `start_station_id` | text | Part provided | Start station ID, like `6140.05`. Matches `short_name` in the station list. Some lost a trailing zero |
| `end_station_name` | text | Provided | End station name. Blank when no end station was recorded |
| `end_station_id` | text | Part provided | End station ID, written as above |
| `start_lat` | decimal | Provided | Start latitude |
| `start_lng` | decimal | Provided | Start longitude |
| `end_lat` | decimal | Provided | End latitude |
| `end_lng` | decimal | Provided | End longitude |
| `member_casual` | text | Provided | Member or casual ride |

## Station list: `station_information.json`

One record is one station that exists today.

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `station_id` | text | Provided | Identifier of a station |
| `name` | text | Provided | Public name of the station |
| `short_name` | text | Provided | Short name or other type of identifier. In this feed it is the trip files' station ID (note is ours) |
| `lat` | decimal | Provided | Latitude in decimal degrees |
| `lon` | decimal | Provided | Longitude in decimal degrees |
| `region_id` | text | Provided | Region where the station is located. Missing for 12 stations |
| `capacity` | whole number | Provided | Number of docking points installed, available or not. 23 stations report 0 |
| `rental_uris` | object | Ours | Links that open the rental app. The same on every row. Not loaded into Silver |
| `is_charging` | true / false | Ours | Not in the feed's documentation. Probably whether the station can charge e-bikes |

## Regions: `system_regions.json`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `region_id` | text | Provided | Identifier of the region |
| `name` | text | Provided | Public name of the region |

## Live feed: `station_status.json`

One record is one station at the moment of the response.

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `last_updated` | epoch seconds | Provided | When the feed was last updated. One value for the whole response |
| `ttl` | whole number | Provided | Seconds before the feed updates again: 60 |
| `station_id` | text | Provided | Identifier of a station |
| `num_bikes_available` | whole number | Provided | Working bikes at the station that may be rented. If `is_renting` is false, they cannot be rented now |
| `num_ebikes_available` | whole number | Ours | Not in the feed's documentation. How many of the available bikes are e-bikes |
| `num_bikes_disabled` | whole number | Provided | Disabled bikes at the station |
| `num_docks_available` | whole number | Provided | Working docks able to accept a bike |
| `num_docks_disabled` | whole number | Provided | Disabled docks |
| `is_installed` | 0 or 1 | Provided | Whether the station is on the street |
| `is_renting` | 0 or 1 | Provided | Whether the station is renting bikes. An empty station still says 1 |
| `is_returning` | 0 or 1 | Provided | Whether the station accepts returns. A full station still says 1 |
| `last_reported` | epoch seconds | Provided | When the station last reported. 86400 (January 2, 1970) stands for never (note is ours) |
| `vehicle_types_available` | list | Provided | Available bikes by vehicle type: 1 = pedal bike, 2 = e-bike. Not loaded into Silver; the counts above cover it |
| `num_scooters_available` | whole number | Ours | Scooters. Not on every row. Not loaded into Silver |
| `num_scooters_unavailable` | whole number | Ours | Scooters. Not on every row. Not loaded into Silver |

## Client database

### `src.business_date`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `current_business_date` | date | Provided | The client's current business date |

### `src.station`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `station_id` | to confirm | Ours | Client's ID for the station. Rides use it |
| `station_code` | to confirm | Ours | A second ID for the station. Work orders use it |
| `station_name` | text | Ours | Name of the station |
| `district` | text | Ours | Part of the client's city |
| `latitude` | decimal | Ours | Latitude |
| `longitude` | decimal | Ours | Longitude |
| `dock_count` | whole number | Part provided | A station's capacity is its number of docks |
| `installed_date` | date | Ours | Day the station opened |
| `status` | code | Ours | State of the station |

### `src.bike`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `bike_id` | to confirm | Ours | Client's ID for the bike |
| `frame_number` | text | Ours | Number stamped on the frame |
| `bike_type` | code | Part provided | Classic (pedal only) or e-bike (has a motor) |
| `purchase_date` | date | Ours | Day the bike was bought |
| `purchase_cost` | money | Ours | Price paid for the bike |
| `status` | code | Part provided | In service, in repair, retired or lost. Exact values to confirm |
| `updated_at` | date and time | Ours | When the row last changed |

### `src.price_plan`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `plan_id` | to confirm | Ours | Client's ID for the plan |
| `plan_name` | text | Ours | Name of the plan. Question 4 needs the annual plan and the single-ride plan |
| `rider_type` | code | Part provided | Member or casual |
| `period_fee` | money | Part provided | What a member pays for the year or month |
| `unlock_fee` | money | Provided | Fee to unlock the bike |
| `included_minutes` | whole number | Provided | Number of minutes included in the unlock fee |
| `per_minute_fee` | money | Provided | Fee for each minute after the included ones |
| `ebike_per_minute_fee` | money | Provided | An e-bike can carry its own fee for every minute |
| `status` | code | Ours | Whether the plan is on sale |

### `src.member`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `member_id` | to confirm | Ours | Client's ID for the member |
| `first_name` | text | Ours | First name (personal) |
| `last_name` | text | Ours | Last name (personal) |
| `date_of_birth` | date | Ours | Birth date (personal) |
| `email` | text | Ours | Email address (personal) |
| `phone` | text | Ours | Phone number (personal) |
| `zip_code` | text | Ours | Home ZIP code (personal) |
| `plan_id` | to confirm | Ours | Plan the member is on |
| `joined_date` | date | Ours | Day they joined |
| `renewal_date` | date | Ours | Day the membership renews |
| `status` | code | Part provided | Members can lapse or cancel. Exact values to confirm |
| `updated_at` | date and time | Ours | When the row last changed |

### `src.ride`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `ride_id` | to confirm | Ours | Client's ID for the ride |
| `member_id` | to confirm | Ours | Member who rode. Expected to be empty for a casual rider |
| `plan_id` | to confirm | Ours | Plan the ride is charged under |
| `bike_id` | to confirm | Ours | Bike used |
| `start_station_id` | to confirm | Ours | Station where the ride began |
| `end_station_id` | to confirm | Ours | Station where it ended. Expected to be empty while the bike is out |
| `started_at` | date and time | Part provided | Start, in the client city's local time |
| `ended_at` | date and time | Part provided | End, in the client city's local time. Expected to be empty while the bike is out |
| `amount_charged` | money | Ours | What the rider was charged |
| `payment_status` | code | Part provided | Pending, then paid, failed or refunded |
| `updated_at` | date and time | Ours | When the row last changed |

### `src.work_order`

| Field | Type | Definition from | Meaning |
|---|---|---|---|
| `work_order_id` | to confirm | Ours | Client's ID for the job |
| `bike_id` | to confirm | Ours | Bike worked on |
| `station_code` | to confirm | Ours | Station where the problem was reported. Uses the code, not `station_id` |
| `opened_at` | date and time | Provided | When the job was opened |
| `closed_at` | date and time | Provided | When the job was closed |
| `problem_code` | code | Provided | What was wrong. Code list to confirm |
| `labor_minutes` | whole number | Provided | How long it took |
| `parts_cost` | money | Provided | What the parts cost |
| `status` | code | Ours | State of the job |
| `updated_at` | date and time | Ours | When the row last changed |

# 2. Silver tables

The last two columns are the source-to-target mapping. Rule types are the course's: straight copy, calculation, lookup, aggregation, complex.

`timestamp_ntz` is a time with no time zone, used for local wall-clock times. `timestamp` is UTC.

Client column types are our best guess until the database arrives.

## `citibike_ride`

**One row per:** One Citi Bike ride. Partitioned by `ride_month`. Both trip schemas land here in one shape.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `ride_id` | string | PK | Unique ID of the ride | complex | Current: `ride_id` as published. Legacy: `L-` + SHA-256 of `bikeid` and `starttime` |
| `source_schema` | string |  | Which file layout the ride came from | calculation | `legacy` when the file has `bikeid`, else `current` |
| `rider_type` | string |  | `member` or `casual` | lookup | `member_casual`. Legacy `usertype`: Subscriber = member, Customer = casual |
| `bike_type` | string |  | `classic`, `electric` or `unknown` | lookup | `rideable_type`: classic_bike = classic, electric_bike = electric. Legacy: `unknown` |
| `started_at` | timestamp_ntz |  | Start of the ride, New York wall-clock time | straight copy | `started_at` / `starttime`, cast |
| `ended_at` | timestamp_ntz |  | End of the ride, New York wall-clock time | straight copy | `ended_at` / `stoptime`, cast |
| `duration_seconds` | int |  | Length of the ride in seconds | complex | Legacy: `tripduration`. Current: end minus start in UTC, corrected in the autumn clock-change hour |
| `start_station_key` | string | FK | Station where the ride began; null if the source gave none | lookup | `start_station_id` / `start station id`, through `citibike_station_xref` |
| `end_station_key` | string | FK | Station where the ride ended; null if the source gave none | lookup | `end_station_id` / `end station id`, through `citibike_station_xref` |
| `start_lat` | double |  | Latitude recorded for the start | straight copy | `start_lat` / `start station latitude`, cast |
| `start_lng` | double |  | Longitude recorded for the start | straight copy | `start_lng` / `start station longitude`, cast |
| `end_lat` | double |  | Latitude recorded for the end | straight copy | `end_lat` / `end station latitude`, cast |
| `end_lng` | double |  | Longitude recorded for the end | straight copy | `end_lng` / `end station longitude`, cast |
| `ride_month` | date |  | Month the ride belongs to; partition column | calculation | First day of the month of `started_at` |
| `source_file` | string |  | File the kept copy came from | straight copy | Bronze `source_file` |

## `citibike_station`

**One row per:** One Citi Bike station, past or present. The conformed station. Built by the complex rule in the design document.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `station_key` | string | PK | Our one ID for the station | complex | Padded `short_name`; `LEGACY-` + old ID for a retired station with no match |
| `short_name` | string |  | ID used by the current trip files; null for unmatched legacy stations | calculation | `short_name`, or the trip-file station ID, padded to two decimals |
| `gbfs_station_id` | string |  | ID used by the live feed; null if the station is not in the live list | straight copy | `station_information.station_id` |
| `station_name` | string |  | Public name | complex | Newest station list, else the name on the latest ride; trimmed |
| `latitude` | double |  | Latitude | complex | Newest station list, else the median ride coordinate |
| `longitude` | double |  | Longitude | complex | Newest station list, else the median ride coordinate |
| `capacity` | int |  | Number of docks; null if not in the live list | straight copy | `station_information.capacity`, newest copy |
| `region_id` | string | FK | Region; null for stations the feed gives none | straight copy | `station_information.region_id`, newest copy |
| `is_in_live_list` | boolean |  | Whether the station exists today | calculation | True if in the newest station list |

## `citibike_station_xref`

**One row per:** One station ID in one ID system. Shows how every source ID was matched, so a match can be checked.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `id_system` | string | PK | Which source uses this ID | calculation | `legacy`, `trip` or `gbfs` |
| `source_station_id` | string | PK | ID as that source writes it | calculation | Station ID after cleaning: text, `.0` removed (legacy), padded to two decimals (trip) |
| `station_key` | string | FK | The conformed station | complex | Station matching rule |
| `match_method` | string |  | How the match was made | complex | `id`, `distance`, `name` or `none` |
| `match_distance_m` | double |  | How far apart the matched points are | calculation | Metres between the two stations, for a distance match |

## `citibike_station_daily`

**One row per:** One station on one day the collector ran. Type 1 per day: the last copy saved that day.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `snapshot_date` | date | PK | Day of the copy | calculation | New York date of the response's `last_updated` |
| `gbfs_station_id` | string | PK | ID used by the live feed | straight copy | `station_id` |
| `station_key` | string | FK | The conformed station | lookup | Through `citibike_station_xref` |
| `station_name` | string |  | Name on that day | straight copy | `name`, trimmed |
| `latitude` | double |  | Latitude on that day | straight copy | `lat` |
| `longitude` | double |  | Longitude on that day | straight copy | `lon` |
| `capacity` | int |  | Docks on that day, as reported (some stations report 0) | straight copy | `capacity` |
| `region_id` | string | FK | Region on that day | straight copy | `region_id` |
| `is_charging` | boolean |  | Charging flag from the feed (not described by the feed's documentation) | straight copy | `is_charging` |

## `citibike_station_status`

**One row per:** One station in one feed update. Partitioned by `status_date`. A repeated response adds nothing.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `gbfs_station_id` | string | PK | ID used by the live feed | straight copy | `stations[].station_id` |
| `feed_updated_at` | timestamp | PK | When the feed was produced | calculation | `last_updated`, epoch seconds to UTC |
| `station_key` | string | FK | The conformed station | lookup | Through `citibike_station_xref` |
| `bikes_available` | int |  | Working bikes ready to rent, e-bikes included | straight copy | `num_bikes_available` |
| `ebikes_available` | int |  | Of those, how many are e-bikes | straight copy | `num_ebikes_available` |
| `bikes_disabled` | int |  | Bikes at the station that cannot be rented | straight copy | `num_bikes_disabled` |
| `docks_available` | int |  | Free working docks | straight copy | `num_docks_available` |
| `docks_disabled` | int |  | Docks out of order | straight copy | `num_docks_disabled` |
| `is_installed` | boolean |  | Station is on the street | calculation | `is_installed` = 1 |
| `is_renting` | boolean |  | Station is letting bikes out | calculation | `is_renting` = 1 |
| `is_returning` | boolean |  | Station is accepting bikes | calculation | `is_returning` = 1 |
| `last_reported_at` | timestamp |  | When the station last contacted the operator | calculation | `last_reported`, epoch to UTC; 86400 becomes null |
| `status_date` | date |  | Partition column | calculation | New York date of `feed_updated_at` |
| `source_file` | string |  | Response file the row came from | straight copy | Bronze `source_file` |

## `citibike_region`

**One row per:** One region. Type 1.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `region_id` | string | PK | Region ID | straight copy | `system_regions.region_id` |
| `region_name` | string |  | Region name, such as NYC District | straight copy | `system_regions.name` |

## `client_station`

**One row per:** One station in the client's city. Type 1.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `station_id` | string | PK | Client's station ID | straight copy | `src.station.station_id` |
| `station_code` | string |  | Second station ID, used by work orders | straight copy | `station_code`; must be unique |
| `station_name` | string |  | Name of the station | straight copy | `station_name`, trimmed |
| `district` | string |  | Part of the client's city | straight copy | `district` |
| `latitude` | double |  | Latitude | straight copy | `latitude` |
| `longitude` | double |  | Longitude | straight copy | `longitude` |
| `dock_count` | int |  | Number of docks | straight copy | `dock_count` |
| `installed_date` | date |  | Day the station opened | straight copy | `installed_date` |
| `status` | string |  | State of the station | straight copy | `status`, trimmed and lower case |

## `client_bike_history`

**One row per:** One version of one bike. **Type 2.** Needed for question 9. Tracked: `status`, `bike_type`, `purchase_cost`.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `bike_version_key` | string | PK | ID of this version | calculation | SHA-256 of `bike_id` and `valid_from` |
| `bike_id` | string |  | Client's bike ID | straight copy | `src.bike.bike_id` |
| `frame_number` | string |  | Number stamped on the frame | straight copy | `frame_number` |
| `bike_type` | string |  | Type of bike | lookup | `bike_type` mapped to `classic` or `electric` |
| `purchase_date` | date |  | Day the bike was bought | straight copy | `purchase_date` |
| `purchase_cost` | decimal(10,2) |  | Price paid, US dollars | straight copy | `purchase_cost` |
| `status` | string |  | State of the bike in this version | straight copy | `status`, trimmed and lower case |
| `valid_from` | timestamp |  | When this version began | complex | First load: 1900-01-01. Later: `updated_at` of the change |
| `valid_to` | timestamp |  | When it ended; null if current | complex | `valid_from` of the next version, or the run's month end for a delete |
| `is_current` | boolean |  | Current version flag | calculation | True if `valid_to` is null |
| `is_deleted` | boolean |  | The client deleted the row | calculation | True if the bike vanished from the source |

## `client_price_plan_history`

**One row per:** One version of one price plan. **Type 2.** Needed for question 10. Tracked: the five price columns and `status`.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `plan_version_key` | string | PK | ID of this version | calculation | SHA-256 of `plan_id` and `valid_from` |
| `plan_id` | string |  | Client's plan ID | straight copy | `src.price_plan.plan_id` |
| `plan_name` | string |  | Name of the plan | straight copy | `plan_name` |
| `rider_type` | string |  | Who the plan is for | lookup | `rider_type` mapped to `member` or `casual` |
| `period_fee` | decimal(10,2) |  | Fee for the membership period, US dollars | straight copy | `period_fee` |
| `unlock_fee` | decimal(10,2) |  | Fee to start a ride, US dollars | straight copy | `unlock_fee` |
| `included_minutes` | int |  | Minutes covered by the unlock fee | straight copy | `included_minutes` |
| `per_minute_fee` | decimal(10,4) |  | Fee for each minute after those, US dollars | straight copy | `per_minute_fee` |
| `ebike_per_minute_fee` | decimal(10,4) |  | E-bike fee per minute, US dollars | straight copy | `ebike_per_minute_fee` |
| `status` | string |  | Whether the plan is on sale | straight copy | `status`, trimmed and lower case |
| `valid_from` | date |  | First day these prices applied | complex | First load: 1900-01-01. Later: first day of the run's month |
| `valid_to` | date |  | First day they no longer applied; null if current | complex | First day of the next version |
| `is_current` | boolean |  | Current version flag | calculation | True if `valid_to` is null |

## `client_member`

**One row per:** One member. Type 1. **Personal data: stays out of Gold.** A deleted member is removed.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `member_id` | string | PK | Client's member ID | straight copy | `src.member.member_id` |
| `first_name` | string |  | First name (personal) | straight copy | `first_name`, trimmed |
| `last_name` | string |  | Last name (personal) | straight copy | `last_name`, trimmed |
| `date_of_birth` | date |  | Birth date (personal) | straight copy | `date_of_birth` |
| `email` | string |  | Email address (personal) | straight copy | `email`, trimmed and lower case |
| `phone` | string |  | Phone number (personal) | calculation | `phone`, digits only |
| `zip_code` | string |  | Home ZIP code (personal) | straight copy | `zip_code`, as text |
| `plan_id` | string | FK | Plan the member is on now | straight copy | `plan_id` |
| `joined_date` | date |  | Day they joined | straight copy | `joined_date` |
| `renewal_date` | date |  | Day the membership renews | straight copy | `renewal_date` |
| `status` | string |  | State of the membership | straight copy | `status`, trimmed and lower case |
| `updated_at` | timestamp_ntz |  | Last change in the source, client's local time | straight copy | `updated_at` |

## `client_ride`

**One row per:** One ride on a client's bike. Type 1. Partitioned by `ride_month`.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `ride_id` | string | PK | Client's ride ID | straight copy | `src.ride.ride_id` |
| `member_id` | string | FK | Member who rode; expected null for a casual rider | straight copy | `member_id` |
| `plan_id` | string | FK | Plan the ride was charged under | straight copy | `plan_id` |
| `bike_id` | string | FK | Bike used | straight copy | `bike_id` |
| `start_station_id` | string | FK | Station where the ride began | straight copy | `start_station_id` |
| `end_station_id` | string | FK | Station where it ended; null while the bike is out | straight copy | `end_station_id` |
| `started_at` | timestamp_ntz |  | Start, client's local time | straight copy | `started_at` |
| `ended_at` | timestamp_ntz |  | End, client's local time; null while the bike is out | straight copy | `ended_at` |
| `duration_seconds` | int |  | Length of the ride; null while the bike is out | calculation | `ended_at` minus `started_at` |
| `amount_charged` | decimal(10,2) |  | What the rider was charged, US dollars | straight copy | `amount_charged` |
| `payment_status` | string |  | pending, paid, failed or refunded | straight copy | `payment_status`, trimmed and lower case |
| `ride_month` | date |  | Partition column | calculation | First day of the month of `started_at` |
| `updated_at` | timestamp_ntz |  | Last change in the source, client's local time | straight copy | `updated_at` |

## `client_work_order`

**One row per:** One repair or inspection job. Type 1.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `work_order_id` | string | PK | Client's work order ID | straight copy | `src.work_order.work_order_id` |
| `bike_id` | string | FK | Bike worked on | straight copy | `bike_id` |
| `station_id` | string | FK | Station where the problem was reported | lookup | `station_code`, through `client_station` |
| `opened_at` | timestamp_ntz |  | When the job was opened, client's local time | straight copy | `opened_at` |
| `closed_at` | timestamp_ntz |  | When it was closed; null if open | straight copy | `closed_at` |
| `problem_code` | string |  | Code for what was wrong | straight copy | `problem_code`, trimmed and upper case |
| `labor_minutes` | int |  | Minutes of work | straight copy | `labor_minutes` |
| `parts_cost` | decimal(10,2) |  | Cost of parts, US dollars | straight copy | `parts_cost` |
| `status` | string |  | State of the job | straight copy | `status`, trimmed and lower case |
| `updated_at` | timestamp_ntz |  | Last change in the source, client's local time | straight copy | `updated_at` |

# 3. Gold tables

No personal data. Every table is built from Silver.

## `dim_date`

**One row per:** One calendar day. Monthly facts join on the first day of the month.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `date_key` | date | PK | The day | calculation | Generated, 2018-01-01 to the end of the latest loaded month |
| `year` | int |  | Calendar year | calculation | From `date_key` |
| `month` | int |  | Month number | calculation | From `date_key` |
| `month_start` | date |  | First day of the month | calculation | From `date_key` |
| `month_name` | string |  | Month name | calculation | From `date_key` |
| `is_month_end` | boolean |  | Last day of the month | calculation | From `date_key` |
| `day_type` | string |  | `weekday` or `weekend` | calculation | Saturday and Sunday = weekend, else weekday |

## `dim_rider_type`

**One row per:** One rider type. Shared by both systems.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `rider_type` | string | PK | `member` or `casual` | straight copy | Silver `rider_type` |
| `rider_type_name` | string |  | Label for reports | lookup | Fixed list |

## `dim_bike_type`

**One row per:** One bike type. Shared by both systems.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `bike_type` | string | PK | `classic`, `electric` or `unknown` | straight copy | Silver `bike_type` |
| `bike_type_name` | string |  | Label for reports | lookup | Fixed list; `unknown` = Not recorded (2018-2019) |

## `dim_station`

**One row per:** One station in either system.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `station_dim_key` | string | PK | ID across both systems | calculation | `CB-` + `station_key`, or `CL-` + client `station_id` |
| `system` | string |  | Which system it belongs to | calculation | `citibike` or `client` |
| `station_name` | string |  | Name | straight copy | Silver station name |
| `area` | string |  | Region or district | lookup | Citi Bike region name, or client `district` |
| `latitude` | double |  | Latitude | straight copy | Silver station |
| `longitude` | double |  | Longitude | straight copy | Silver station |
| `dock_count` | int |  | Number of docks | straight copy | `capacity` or `dock_count` |
| `is_active` | boolean |  | In use now | calculation | In the newest list, or client status is active |

## `dim_price_plan`

**One row per:** One version of one price plan. Type 2, carried from Silver.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `plan_version_key` | string | PK | ID of this version | straight copy | `client_price_plan_history` |
| `plan_id` | string |  | Client's plan ID | straight copy | Same |
| `plan_name` | string |  | Name of the plan | straight copy | Same |
| `rider_type` | string | FK | Who the plan is for | straight copy | Same |
| `unlock_fee` | decimal(10,2) |  | Fee to start a ride | straight copy | Same |
| `included_minutes` | int |  | Minutes covered by the unlock fee | straight copy | Same |
| `per_minute_fee` | decimal(10,4) |  | Fee for each minute after those | straight copy | Same |
| `ebike_per_minute_fee` | decimal(10,4) |  | E-bike fee per minute | straight copy | Same |
| `valid_from` | date |  | First day these prices applied | straight copy | Same |
| `valid_to` | date |  | First day they no longer applied | straight copy | Same |
| `is_current` | boolean |  | Current version flag | straight copy | Same |

## `dim_bike`

**One row per:** One of the client's bikes, as it is now. Type 1. Past states are in `fact_bike_month_end`.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `bike_id` | string | PK | Client's bike ID | straight copy | `client_bike_history`, current version |
| `frame_number` | string |  | Number stamped on the frame | straight copy | Same |
| `bike_type` | string | FK | Type of bike | straight copy | Same |
| `purchase_date` | date |  | Day the bike was bought | straight copy | Same |
| `purchase_cost` | decimal(10,2) |  | Price paid | straight copy | Same |
| `current_status` | string |  | State now | straight copy | `status` |

## `fact_citibike_ride_length`

**One row per:** Month x rider type x bike type x length group x whole minutes. A histogram of all rides. Small, yet it can price or bucket every ride. Questions 1, 3, 4, 5.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `month_start` | date | PK, FK | Month the rides started | aggregation | `ride_month` |
| `rider_type` | string | PK, FK | Rider type | aggregation | Group by |
| `bike_type` | string | PK, FK | Bike type | aggregation | Group by |
| `length_group` | string | PK | Lets question 3 leave two groups out | complex | `short_loop`: under 60 s and same start and end station. `over_a_day`: over 86,400 s. Else `normal` |
| `ride_minutes` | int | PK | Length in started minutes | calculation | `duration_seconds` / 60, rounded up; capped at 1441 |
| `ride_count` | bigint |  | Number of rides | aggregation | Count of rides |

## `fact_citibike_month`

**One row per:** Month x rider type x bike type. Exact medians, which cannot be added up from other rows. Questions 1 and 5.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `month_start` | date | PK, FK | Month the rides started | aggregation | `ride_month` |
| `rider_type` | string | PK, FK | Rider type, or `all` | aggregation | Group by, plus an `all` row |
| `bike_type` | string | PK, FK | Bike type, or `all` | aggregation | Group by, plus an `all` row |
| `ride_count` | bigint |  | Number of rides | aggregation | Count of rides |
| `median_duration_seconds` | int |  | The typical ride | aggregation | Median of `duration_seconds` |
| `active_stations` | int |  | Stations with at least one start | aggregation | Distinct `start_station_key` |

## `fact_citibike_station_hour`

**One row per:** Month x station x hour of day x weekday or weekend. Question 2, and the demand side of question 8.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `month_start` | date | PK, FK | Month | aggregation | Month of the departure or arrival |
| `station_dim_key` | string | PK, FK | Station | aggregation | Group by |
| `hour_of_day` | int | PK | 0 to 23, New York time | aggregation | Hour of the departure or arrival |
| `day_type` | string | PK | `weekday` or `weekend` | aggregation | From `dim_date` |
| `departures` | bigint |  | Bikes taken out | aggregation | Rides that started here |
| `arrivals` | bigint |  | Bikes brought back | aggregation | Rides that ended here |

## `fact_station_status_hour`

**One row per:** Station x hour while the collector ran. Question 7.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `hour_start_utc` | timestamp | PK | The hour, UTC | aggregation | Hour of `feed_updated_at` |
| `station_dim_key` | string | PK, FK | Station | aggregation | Group by |
| `local_date` | date | FK | Date for reports | calculation | New York date of the hour |
| `local_hour` | int |  | 0 to 23 | calculation | New York hour |
| `readings` | int |  | Readings received; low means a collector gap | aggregation | Count of readings |
| `active_readings` | int |  | Readings when the station was in service | aggregation | Installed and renting |
| `avg_bikes_available` | double |  | Bikes, e-bikes included | aggregation | Average over active readings |
| `avg_ebikes_available` | double |  | E-bikes | aggregation | Average over active readings |
| `empty_readings` | int |  | Readings with no bike to rent | aggregation | Active and no bikes |
| `full_readings` | int |  | Readings with no free dock | aggregation | Active, returning and no free docks |

## `fact_station_outage`

**One row per:** One unbroken stretch when a station was empty or full. Question 8. A collector gap ends a stretch.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `outage_id` | string | PK | ID of the stretch | calculation | SHA-256 of station, type and start |
| `station_dim_key` | string | FK | Station | straight copy | `citibike_station_status` |
| `outage_type` | string |  | `empty` or `full` | calculation | No bikes = empty; no free docks = full |
| `started_at_utc` | timestamp |  | Start, UTC | complex | First reading of the stretch |
| `ended_at_utc` | timestamp |  | End, UTC | complex | First reading after it, or its last reading at a gap |
| `local_date` | date | FK | Date for reports | calculation | New York date of the start |
| `local_hour` | int |  | 0 to 23 | calculation | New York hour of the start |
| `duration_minutes` | double |  | Length of the stretch | calculation | End minus start |
| `cut_by_gap` | boolean |  | The real stretch may be longer | complex | True if a collector gap touches either end |

## `fact_client_ride`

**One row per:** One ride on a client's bike. No personal data. Questions 5 and 10.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `ride_id` | string | PK | Client's ride ID | straight copy | `client_ride` |
| `start_date` | date | FK | Day the ride started | calculation | Date of `started_at` |
| `start_hour` | int |  | 0 to 23, client's local time | calculation | Hour of `started_at` |
| `rider_type` | string | FK | Rider type | lookup | Rider type of the plan |
| `bike_type` | string | FK | Bike type | lookup | Bike type of the bike |
| `bike_id` | string | FK | Bike used | straight copy | `client_ride` |
| `start_station_dim_key` | string | FK | Station where it began | lookup | From `start_station_id` |
| `end_station_dim_key` | string | FK | Station where it ended | lookup | From `end_station_id` |
| `plan_version_key` | string | FK | Prices that should apply | complex | Plan version in force on `start_date` |
| `duration_seconds` | int |  | Length of the ride | straight copy | `client_ride` |
| `amount_charged` | decimal(10,2) |  | What was charged | straight copy | `client_ride` |
| `amount_expected` | decimal(10,2) |  | What should have been charged | complex | Price rule on the version in force |
| `amount_at_previous_price` | decimal(10,2) |  | Finds rides charged an old price; null if there is none | complex | Price rule on the version before it |
| `payment_status` | string |  | pending, paid, failed or refunded | straight copy | `client_ride` |

## `fact_work_order`

**One row per:** One repair or inspection job. Question 6.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `work_order_id` | string | PK | Client's work order ID | straight copy | `client_work_order` |
| `opened_date` | date | FK | Day the job was opened | calculation | Date of `opened_at` |
| `bike_id` | string | FK | Bike worked on | straight copy | Same |
| `station_dim_key` | string | FK | Station where the problem was reported | lookup | From `station_id` |
| `problem_code` | string |  | What was wrong | straight copy | Same |
| `bike_age_years` | int |  | Age of the bike at the time | calculation | Whole years from `purchase_date` to `opened_at` |
| `labor_minutes` | int |  | Minutes of work | straight copy | Same |
| `labor_cost` | decimal(10,2) |  | Labor at $45 an hour | calculation | `labor_minutes` / 60 x 45 |
| `parts_cost` | decimal(10,2) |  | Cost of parts | straight copy | Same |
| `status` | string |  | State of the job | straight copy | Same |

## `fact_bike_month_end`

**One row per:** One bike at one month end. Built from the bike history. Questions 6 and 9.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `month_end` | date | PK, FK | Month end | calculation | Last day of each month since the first load |
| `bike_id` | string | PK, FK | Bike | straight copy | `client_bike_history`, version in force at the month end |
| `status` | string |  | State at the month end | straight copy | Same |
| `fleet_state` | string |  | `in_service`, `in_repair` or `out_of_fleet` | lookup | `status` mapped to three groups |
| `previous_fleet_state` | string |  | Shows what changed; null in the first month | complex | The row for the month before |
| `bike_age_years` | int |  | Age at the month end | calculation | Whole years from `purchase_date` |
| `ride_count` | int |  | Rides in the month | aggregation | `client_ride` rows started that month |

# 4. Pipeline tables

Every Bronze table keeps its source columns as they arrived and adds `source_file` (the file or table) and `loaded_at` (UTC).

## `run_log`

**One row per:** One run of one step.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `run_id` | string | PK | ID of the run | calculation | Generated once per pipeline run |
| `step` | string | PK | What ran | calculation | Notebook and target table |
| `env` | string |  | `dev` or `prod` | calculation | Parameter |
| `run_date` | date |  | First day of the month being loaded | calculation | Parameter |
| `started_at` | timestamp |  | Start | calculation | Clock, UTC |
| `ended_at` | timestamp |  | End | calculation | Clock, UTC |
| `source_name` | string |  | What it read | calculation | Set by the step |
| `target_name` | string |  | What it wrote | calculation | Set by the step |
| `rows_in` | bigint |  | Rows read | aggregation | Count |
| `rows_out` | bigint |  | Rows written | aggregation | Count |
| `rows_quarantined` | bigint |  | Rows rejected | aggregation | Count |
| `rows_duplicate` | bigint |  | Duplicates removed | aggregation | Count |
| `status` | string |  | `succeeded` or `failed` | calculation | Set by the step |
| `error_message` | string |  | Why it failed | calculation | From the exception |

## `load_control`

**One row per:** One source. The watermark moves only after a successful load.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `source_name` | string | PK | The source | calculation | Set by the step |
| `env` | string | PK | `dev` or `prod` | calculation | Parameter |
| `watermark` | string |  | How far this source is loaded | calculation | Latest month, or latest `updated_at`, loaded |
| `updated_at` | timestamp |  | When it last moved | calculation | Clock, UTC |

## `quarantine`

**One row per:** One rejected row.

| Column | Type | Key | Meaning | Rule type | Source and rule |
|---|---|---|---|---|---|
| `quarantine_id` | string | PK | ID, the same on a repeated run | calculation | SHA-256 of source, record and rule |
| `source_table` | string |  | Where the row came from | calculation | Bronze table |
| `source_file` | string |  | File or table it arrived in | straight copy | Bronze `source_file` |
| `rule_broken` | string |  | Why it was rejected | calculation | Name of the rule |
| `raw_record` | string |  | The row as it arrived | straight copy | The Bronze row as JSON |
| `run_date` | date |  | Run that rejected it | calculation | Parameter |

# 5. Code values

| Column | Value | Meaning | From |
|---|---|---|---|
| `rider_type` | `member` | Pays for a year or a month | `member`, `Subscriber` |
| `rider_type` | `casual` | Pays for one ride or a short pass | `casual`, `Customer` |
| `bike_type` | `classic` | Pedal only | `classic_bike` |
| `bike_type` | `electric` | Has a motor | `electric_bike` |
| `bike_type` | `unknown` | The legacy files do not record it | Legacy rides |
| `region_id` | `71` | NYC District | Station list |
| `region_id` | `70` | JC District (Jersey City) | Station list |
| `region_id` | `311` | Hoboken District | Station list |
| `region_id` | `158`, `185`, `189`, `190` | 8D, Bronx, IC HQ, testzone. No station uses them today | Region list |
| `length_group` | `normal` | Counted in question 3's shares | Our rule |
| `length_group` | `short_loop` | Under a minute, ended where it began. Left out | Question 3 |
| `length_group` | `over_a_day` | More than 24 hours. Left out | Question 3 |
| `outage_type` | `empty` / `full` | No bike to rent / no free dock | Our rule |
| `fleet_state` | `in_service`, `in_repair`, `out_of_fleet` | Question 9's three groups. Retired and lost bikes are out of the fleet | Client `status`, to confirm |

Client `status`, `payment_status` and `problem_code` values are added when the database arrives.
