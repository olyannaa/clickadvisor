---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-23-10-clickhouse
ch_version_introduced: '71.98'
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 11
---

what happens if we reduce the number of points by roughly 10x, which we can do by averaging the points in buckets of 10 minutes. This query will be stored in the file avg.sql and is shown below:

```
1WITH buckets AS (
2  SELECT
3    toStartOfInterval(time, INTERVAL 10 minute) AS bucket,
4    AVG(docks_available) AS average_docks_available,
5    AVG(toUnixTimestamp64Milli(time)) AS average_bucket_time
6  FROM BikeShare.status
7  where toDate(time) >= '2013-08-29' and toDate(time) <= '2013-09-01'
8  AND (station_id = 70)
9  GROUP BY bucket
10  ORDER BY bucket
11)
12SELECT average_bucket_time, average_docks_available
13FROM buckets
14FORMAT CSV
```
Copy command
We can generate the visualization like this:

```
1clickhouse local --path bikeshare.chdb < avg.sql |
2uplot line -d, -w 100 -t "Average every 5 mins"
```
Copy command
![triangle_04.png](/_next/image?url=%2Fuploads%2Ftriangle_04_baee8d72d9.png&w=2048&q=75)

This downsampling isn’t too bad, but it has lost some of the more subtle changes in the shape of the curve. The missing changes are circled in red on the raw data visualization:

![triangle_02.png](/_next/image?url=%2Fuploads%2Ftriangle_02_f206756fe7.png&w=2048&q=75)

Let’s see how the Largest Triangle Three Buckets algorithm does. The query (lttb.sql) is shown below:

```
1from BikeShare.status
2select untuple(arrayJoin(
3  largestTriangleThreeBuckets(50)(
4    toUnixTimestamp64Milli(time), docks_available
5)))
6where toDate(time) >= '2013-08-29' and toDate(time) <= '2013-09-01' AND station_id = 70
7FORMAT CSV
```
Copy command
And we can generate the visualization like this:

```
1clickhouse local --path bikeshare.chdb < lttb.sql |
2uplot line -d, -w 100 -t "Largest Triangle Three Buckets"
```
Copy command
![triangle_05.png](/_next/image?url=%2Fuploads%2Ftriangle_05_36cb979221.png&w=2048&q=75)

From a visual inspection, this version of the visualization is only missing the following local minima:

![triangle_03.png](/_next/image?url=%2Fuploads%2Ftriangle_03_60769582cc.png&w=2048&q=75)

## arrayFold \#

#### Contributed by Lirikl \#

ClickHouse provides SQL with many extensions and powerful improvements that make it more friendly for analytical tasks. One example of this ClickHouse `superset of SQL` is extensive support for arrays. Arrays are well\-known to users of other programming languages like Python and JavaScript. They are generally useful for modeling and solving a wide range of problems in an elegant and simple way. ClickHouse [has](https://clickhouse.com/docs/en/sql-reference/functions/array-functions) over 70 functions for processing arrays, with many of these functions being [higher\-order functions](https://clickhouse.com/docs/en/sql-reference/functions#higher-order-functions---operator-and-lambdaparams-expr-function) providing a high level of abstraction, allowing you to express complex operations on arrays in a concise and declarative manner. We proudly announce that this family of array functions now has a new, [long\-awaited](https://clickhouse.com/docs/en/getting-started/example-datasets/github#git-blame), and most powerful member: [arrayFold](https://clickhouse.com/docs/en/sql-reference/functions/array-functions#arrayfold).
