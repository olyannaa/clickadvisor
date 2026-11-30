---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Querying
topic: querying-datetimes-in-clickhouse-clickhouse
ch_version_introduced: '32.077'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 8
---

reduction in journeys over night, but the increase starts a couple of hours earlier, from 6am to 7am. The number of trips then stays reasonably stable for the next four hours. ## Rush hour in 15\-minute windows \#

When exactly does the morning rush start? Let's zoom in using [`toStartOfFifteenMinutes`](https://clickhouse.com/docs/en/sql-reference/functions/date-time-functions#tostartoffifteenminutes) to bucket by 15\-minute intervals, and [`formatDateTime`](https://clickhouse.com/docs/en/sql-reference/functions/date-time-functions#formatdatetime) to make the output readable. In the `WHERE` clause we cast `pickup_datetime` to `Time` to filter just by time of day \- no date needed:

```
1SELECT
2  formatDateTime(toStartOfFifteenMinutes(pickup_datetime), '%r') AS timeWindow,
3  count() as trips,
4  round(avg(trip_distance), 2) as avgDistance
5FROM nyc_taxi.trips_small
6WHERE pickup_datetime::Time BETWEEN '06:00:00'::Time AND '09:59:59'::Time
7AND trip_distance > 0
8GROUP BY timeWindow
9ORDER BY timeWindow;
```
Copy command

```
1┌─timeWindow─┬─trips─┬─avgDistance─┐
2│ 06:00 AM   │ 11601 │        4.47 │
3│ 06:15 AM   │ 14645 │        3.97 │
4│ 06:30 AM   │ 19033 │        3.67 │
5│ 06:45 AM   │ 22795 │         3.2 │
6│ 07:00 AM   │ 23179 │        3.27 │
7│ 07:15 AM   │ 25465 │        3.12 │
8│ 07:30 AM   │ 28350 │        3.04 │
9│ 07:45 AM   │ 29914 │        2.89 │
10│ 08:00 AM   │ 30444 │           3 │
11│ 08:15 AM   │ 32063 │        2.91 │
12│ 08:30 AM   │ 34293 │         2.8 │
13│ 08:45 AM   │ 35116 │        2.63 │
14│ 09:00 AM   │ 33776 │        2.74 │
15│ 09:15 AM   │ 33800 │        2.72 │
16│ 09:30 AM   │ 33694 │        2.73 │
17│ 09:45 AM   │ 34235 │        2.63 │
18└────────────┴───────┴─────────────┘
```
Copy command
The surge begins at 6:30, accelerates until 7:30, and peaks at 8:45\.

## What does rush hour feel like? \#

We know when rush hour starts \- but what does it feel like if you're in a taxi? We can use [`dateDiff`](https://clickhouse.com/docs/en/sql-reference/functions/date-time-functions#datediff) to compute journey duration in minutes, which lets us calculate average speed. We also use `dateDiff` in the `WHERE` clause to filter out zero\-duration trips (bad data):
