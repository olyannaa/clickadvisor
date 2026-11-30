---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Optimizing
topic: optimizing-clickhouse-with-schemas-and-codecs-clickhouse
ch_version_introduced: '2.24'
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 20
---

before and after each of our changes to assess query performance. The following computes weather statistics for elevations every 100m. We don’t output any results as we’re ultimately interested in only the run time \- hence `FORMAT Null`.

```
1SELECT
2    elevation_range,
3    uniq(station_id) AS num_stations,
4    max(tempMax) / 10 AS max_temp,
5    min(tempMin) / 10 AS min_temp,
6    sum(precipitation) AS total_precipitation,
7    avg(percentDailySun) AS avg_percent_sunshine,
8    max(maxWindSpeed) AS max_wind_speed,
9    sum(snowfall) AS total_snowfall
10FROM noaa_codec_v1
11WHERE (date > '1970-01-01') AND (station_id IN (
12    SELECT station_id
13    FROM stations
14    WHERE country_code = 'US'
15))
16GROUP BY floor(elevation, -2) AS elevation_range
17ORDER BY elevation_range ASC
18FORMAT `Null`
```
Copy commandRun query

```
1Ok.
2
30 rows in set. Elapsed: 1.615 sec. Processed 331.11 million rows, 23.19 GB (204.98 million rows/s., 14.36 GB/s.)
```
Copy command
## Being strict on types \#

Our first observation of the starting schema is that it uses unnecessary large bit representations for most integer fields. Let's identify the ranges of these fields and reduce our schema accordingly to use the appropriate integer length [based on their supported ranges](https://clickhouse.com/docs/en/sql-reference/data-types/int-uint/#uint-ranges):

```
1SELECT
2    COLUMNS('Wind|temp|snow|pre') APPLY min,
3    COLUMNS('Wind|temp|snow|pre') APPLY max
4FROM blogs.noaa
5FORMAT Vertical
```
Copy commandRun query

```
1Row 1:
2──────
3min(tempAvg):          -836
4min(tempMax):          -830
5min(tempMin):          -861
6min(precipitation):    0
7min(snowfall):         0
8min(snowDepth):        0
9min(averageWindSpeed): 0
10min(maxWindSpeed):     0
11max(tempAvg):          567
12max(tempMax):          567
13max(tempMin):          433
14max(precipitation):    17500
15max(snowfall):         1905
16max(snowDepth):        11300
17max(averageWindSpeed): 500
18max(maxWindSpeed):     1131
19
201 row in set. Elapsed: 1.100 sec. Processed 1.08 billion rows, 34.46 GB (978.89 million rows/s., 31.32 GB/s.)
```
Copy command
