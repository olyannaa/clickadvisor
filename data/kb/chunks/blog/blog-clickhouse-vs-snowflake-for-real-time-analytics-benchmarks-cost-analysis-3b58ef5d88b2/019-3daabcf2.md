---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-vs-snowflake-for-real-time-analytics-benchmarks-and-cost-analysis-clickhouse
ch_version_introduced: '3.6'
last_updated: '2026-11-30'
chunk_index: 19
total_chunks_in_doc: 35
---

cold queries.** ClickHouse and Snowflake are also approximately twice as fast for their respective hot queries than the cold. Both systems benefit from time filters being rounded to the nearest day, with mean performance faster than previous tests.

Since our drill\-down queries round to the nearest day, these queries can be easily converted to materialized views in both technologies. While these are not equivalent features in Snowflake and ClickHouse, they can both be used to store summarized versions of the data, which will be updated at insert time. Full details on applying this optimization can be found [here](https://github.com/ClickHouse/clickhouse_vs_snowflake/tree/main/top_file_type_per_project#optimizations).

Materialized views have a considerable impact on performance of this query:

![top_file_type_per_project_mv.png](/_next/image?url=%2Fuploads%2Ftop_file_type_per_project_mv_982fd6fdb2.png&w=2048&q=75)

In ClickHouse, the materialized view improves the performance of cold queries by 2x, and of hot queries by greater than 4x \- even high percentiles run in low milliseconds as a result. Conversely, Snowflake performance improves by a similar amount for cold and hot queries \- 2x to 2x. **This leads to a bigger gap in query performance between ClickHouse and Snowflake, with the former at least 3x faster.**

#### Query 5: Top projects by distro \#

This query simulates building a pie chart where filtering is performed using a non\-primary key (`distro.name`). This aggregates on a project, counting the number of downloads over the last 90 days, where a filter is applied to `distro.name`. For this, we use the top 25 distros. For each distro, we issue a subsequent query with a filter applying to a random time range (same for both databases).

The focus here is performance when filtering by a non\-clustered or ordered column. This is not a complete linear scan, as we are still filtering by date/timestamp, but we expected performance to be much slower. These queries will therefore benefit from distributing computation across all nodes in the cluster. In Snowflake, this is performed by default. In ClickHouse Cloud, the same can be achieved by using parallel replicas. This feature allows the work for an aggregation query to be spread across all nodes in the cluster, reading from the same shard. This feature, while experimental, is already in use for some workloads in ClickHouse Cloud, and is expected to be generally available soon.
