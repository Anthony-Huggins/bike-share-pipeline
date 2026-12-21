# 05. Bike-Share Fleet

| | |
|---|---|
| Domain | Transport (bike share), with ride charges and repair costs on the client's side |
| Schedule | Monthly |
| Public datasets | Citi Bike trip history files; Citi Bike station list |
| Event feed | Citi Bike station status, a live public feed that you poll |
| Client records | An Azure SQL database: 7 tables in the `src` schema |
| Key needed | No. The password to your Azure SQL database is the one secret in your Key Vault |

## Your client

The operations and finance team at a company that runs the bike-share system of a mid-sized U.S. city. The company is preparing a bid to run a much larger system, and New York's Citi Bike is the largest in the country and publishes every ride. The team wants to know three things. What does demand look like in a big system, by season, by hour, and by station? What would the company's own prices earn on that demand, and how does its own system compare? And how often do stations in a big system run out of bikes or out of room, since a city fines the operator when they do?

## Background

In a bike-share system, bikes are locked into stations around a city. A rider unlocks a bike at one station, rides, and locks it into a free space at another. Citi Bike is New York's system. It publishes a file of every ride each month, and a live feed of how many bikes and free spaces each station has right now.

A few terms you will meet in the data:

- Station and dock. A station is a row of docks on the street. A dock is one locking point, which holds one bike or stands free. A station's capacity is its number of docks.
- Ride. One rider taking one bike from one station to another. The public files also call it a trip. One row of trip data is one ride.
- Classic bike and e-bike. A classic bike is pedal only. An e-bike has a motor that helps, and usually costs more to ride.
- Member and casual rider. A member pays for a year or a month and rides at a reduced price. A casual rider pays for one ride or one day.
- Price plan. What a rider pays: a fee to unlock the bike, a number of minutes included in that fee, and a fee for each minute after that. An e-bike can carry its own fee for every minute.
- Empty and full. A station is empty when it has no bike to rent and full when it has no free dock. Either way a rider is turned away.
- Rebalancing. Riders move bikes downhill and downtown faster than they move them back. The operator's vans carry bikes from full stations to empty ones.
- Service standard. A city's contract with an operator usually sets how long a station may stay empty or full before the operator is fined.
- Work order. One repair or inspection job on one bike: when it was opened and closed, what was wrong, how long it took, and what the parts cost.
- GBFS. The General Bikeshare Feed Specification, a standard layout for live bike-share feeds. Most systems publish their feeds in it, so its documentation describes every field.
- Region. The live feed covers New York and two cities across the river in New Jersey: Jersey City and Hoboken.

## Public datasets

Dataset 1: Citi Bike trip history. Every ride since 2013, published as files.

| | |
|---|---|
| Base URL | `https://s3.amazonaws.com/tripdata` |
| Docs and data dictionary | <https://citibikenyc.com/system-data> |
| Sign-in | None |
| Format | CSV files inside zip archives |
| Yearly archives | One archive for each year up to 2023 |
| Monthly archives | One archive for each month from January 2024, published in the first two weeks of the next month |
| Listing | `https://s3.amazonaws.com/tripdata/` returns the name, size, and date of every archive as XML |

A yearly archive:

```
https://s3.amazonaws.com/tripdata/2018-citibike-tripdata.zip
```

A monthly archive:

```
https://s3.amazonaws.com/tripdata/202401-citibike-tripdata.zip
```

The archives whose names begin with `JC` cover New Jersey and are outside your scope.

Dataset 2: the Citi Bike station list. Every station in the system today, with its name, position, capacity, and region. It comes from the same service as the event feed.

| | |
|---|---|
| Feed list | `https://gbfs.citibikenyc.com/gbfs/2.3/gbfs.json` returns the address of every feed the system publishes |
| Docs and data dictionary | <https://github.com/MobilityData/gbfs/blob/v2.3/gbfs.md> |
| Sign-in | None |
| Format | JSON |

The station list, and the names of the regions:

```
https://gbfs.lyft.com/gbfs/2.3/bkn/en/station_information.json
https://gbfs.lyft.com/gbfs/2.3/bkn/en/system_regions.json
```

Stations are added, moved, and removed, so have your collector save the station list once on every day it runs, and keep each day's copy.

## Event feed

Citi Bike publishes the state of every station right now at one address: how many bikes it has, how many free docks, and whether it is working. It is a live public feed that you poll: ask again and you get the stations as they stand at that moment.

| | |
|---|---|
| Address | `https://gbfs.lyft.com/gbfs/2.3/bkn/en/station_status.json` |
| Docs | <https://github.com/MobilityData/gbfs/blob/v2.3/gbfs.md> |
| Sign-in | None |
| Format | JSON: one document that holds every station |
| How often | Once a minute. The feed says how long each answer stays current in its `ttl` field |

Your collector saves each response whole, as one file, named for the time it was received.

The feed reports state, not events. It does not say that a bike left a station. It says how many bikes the station has now, and the next answer says how many it has a minute later.

## Client database

The client's own records, as its operating system holds them. The setup script builds the database as it stood on the last day of your full load, with about four months of rides behind it. Each run of the next-period script then moves the client forward one month, which is one period on this client's schedule, so the client's calendar keeps step with your run dates. The client's bikes are out every day of the week. The current business date is always in `src.business_date`. The client records every time in its own city's local time.

| Table | One row per | Rows at setup | Columns |
|---|---|---|---|
| `src.business_date` | The database (a single row) | 1 | `current_business_date` |
| `src.station` | Station in the client's city | About 350 | `station_id`, `station_code`, `station_name`, `district`, `latitude`, `longitude`, `dock_count`, `installed_date`, `status` |
| `src.bike` | Bike the client owns | About 6,000 | `bike_id`, `frame_number`, `bike_type`, `purchase_date`, `purchase_cost`, `status`, `updated_at` |
| `src.price_plan` | Price plan the client sells | 8 | `plan_id`, `plan_name`, `rider_type`, `period_fee`, `unlock_fee`, `included_minutes`, `per_minute_fee`, `ebike_per_minute_fee`, `status` |
| `src.member` | Member | About 60,000 | `member_id`, `first_name`, `last_name`, `date_of_birth`, `email`, `phone`, `zip_code`, `plan_id`, `joined_date`, `renewal_date`, `status`, `updated_at` |
| `src.ride` | Ride on one of the client's bikes | About 600,000 | `ride_id`, `member_id`, `plan_id`, `bike_id`, `start_station_id`, `end_station_id`, `started_at`, `ended_at`, `amount_charged`, `payment_status`, `updated_at` |
| `src.work_order` | Repair or inspection job on one bike | About 40,000 | `work_order_id`, `bike_id`, `station_code`, `opened_at`, `closed_at`, `problem_code`, `labor_minutes`, `parts_cost`, `status`, `updated_at` |

What a month brings: new members, rides, and work orders are added. Rides that were still out are closed and charged, and payments move from pending to paid, failed, or refunded. Members change plan, change their contact details, lapse, and cancel. Bikes go into repair, come back into service, and are retired or lost. Work orders are closed with their labor and parts. The client changes a price on a plan, always from the first day of a month. A station is added, resized, or taken out. A few rows that were entered by mistake are deleted, and a member who asks to be forgotten is deleted too.

## How the sources connect

The client's city is not New York, so no ID is shared between the client and the public data. Inside the public data, everything meets at the station.

| These sources | Meet on |
|---|---|
| Trip history and the station list | The station. The trip files carry a station ID and a station name for each end of a ride, and the station list carries several identifiers for each station |
| Station status and the station list | The station ID of the feed |
| Station status and trip history | The station, by way of the station list, and the hour of the day |
| The client database and the public data | Nothing row by row. They are compared on the same measures: by month, by hour, by rider type, and by bike type. The client's price plans can be applied to any ride, public or its own |
| The client's own tables | The client's IDs: a ride names a member, a plan, a bike, and two stations. A work order names a bike and a station |

## Schedule and scope

The client wants the pipeline to run once a month, because Citi Bike publishes one archive of rides a month. A run for a month loads that month's archive, one month of changes in the client database, and every station list and station status response your collector has saved since the run before.

Your full load ends 12 months before the latest monthly archive published when your project starts. Your scheduled runs take the months after that, one at a time.

| Source | First full load | Each scheduled run |
|---|---|---|
| Trip history | Every New York ride from January 1, 2018 to the end of your full load: about 237 million rides, about 49 GB unzipped | The run month's archive: 2 to 5 million rides, 0.3 to 1 GB unzipped |
| Station list | Every daily copy your collector has saved: about 2,500 stations a copy, under 1 MB | Every copy saved since the last run |
| Station status | Every response your collector has saved: about 2,500 station readings and about 1 MB a response | Every response saved since the last run |
| Client database | Everything the setup script built | One month of changes |

The yearly archives are large and are not all packed the same way, so open one and look inside before you write the code that unpacks them. The row counts and sizes are approximate. Citi Bike publishes more than you will load: the files go back to 2013.

## Business questions

Questions 7 and 8 use the event feed. Questions 9 and 10 can only be answered from a history table, and each needs the history of a different table.

| # | Question |
|---|---|
| 1 | For every month since January 2018, how many rides were taken, by rider type and by bike type, and how long was the typical ride? |
| 2 | In the latest full year, which 25 stations had the most rides start from them? For each station, hour of the day, and weekday or weekend, do more bikes leave than arrive? Which stations lose the most bikes between 7 and 10 on a weekday morning? |
| 3 | What share of rides ran longer than 30 minutes, and longer than 45, by year, rider type, and bike type? How many rides each year lasted under a minute and ended where they began, and how many lasted more than a day? Leave both of those groups out of the shares, and say that you did. |
| 4 | If every Citi Bike ride of the latest full year had been charged at the client's current prices, how much would the rides have earned in each month, by rider type and bike type? Charge members under the client's annual plan and casual riders under its single-ride plan. Count ride charges only, not membership fees. |
| 5 | How does the client's own system compare with Citi Bike? Compare each calendar month the client's rides cover with the same calendar month in Citi Bike's latest full year. Compare rides per station per day, the share of rides on e-bikes, the share by members, the typical ride length, and the share over 30 minutes. |
| 6 | What does it cost the client to keep a bike on the road? For each bike type and each year of age, give the work orders per 1,000 rides and the cost of parts and labor per bike per month, with labor at $45 an hour. Which 20 bikes have cost more in repairs than they cost to buy? At which stations are the most problems reported? |
| 7 | While your collector ran, for each hour: how many stations were reporting, how many bikes and how many e-bikes were available across the system, and what share of stations had no bike or no free dock? Show it by region. |
| 8 | A common service standard says a station must not sit empty, or sit full, for more than 30 minutes at a stretch. While your collector ran, how many such stretches were there, and at which stations and hours? Are the stations that ran empty the same ones that your answer to question 2 says lose the most bikes at that hour? |
| 9 | At the end of each month since your first load, how many of the client's bikes of each type were in service, in repair, and out of the fleet? Which bikes changed state between one month end and the next, and from what to what? |
| 10 | The client changes its prices. For the client's own rides since your first load, what should each have been charged at the prices in force on the day it started? How does the total compare with what was charged, and which rides were charged an old price? |
