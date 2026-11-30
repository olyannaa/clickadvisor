---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Accelerating
topic: accelerating-clickhouse-queries-on-json-data-for-faster-bluesky-insights-clickhouse
ch_version_introduced: '4.14'
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 23
---

the **775\.96 MiB** used by the baseline query. Even when factoring in the **314 MiB** used by the incremental materialized view to process new rows, the total memory footprint remains well below the baseline—ensuring real\-time performance at scale.

> This demonstrates how incremental pre\-aggregation drastically reduces both query latency and resource consumption while ensuring the dashboard remains responsive at scale.

## Dashboard 2: Ranking the most popular Bluesky events \#

![Blog-bluesky-faster.005.png](/_next/image?url=%2Fuploads%2FBlog_bluesky_faster_005_6e198707f6.png&w=2048&q=75)

Our second scenario is a real\-time dashboard [showing](https://sql.clickhouse.com?query=U0VMRUNUCiAgZXZlbnQsCiAgc3VtKGNvdW50KSBBUyBjb3VudCwKICB1bmlxTWVyZ2UodXNlcnMpIEFTIHVzZXJzCkZST00gYmx1ZXNreS50b3BfZXZlbnRfdHlwZXMKR1JPVVAgQlkgZXZlbnQKT1JERVIgQlkgY291bnQgREVTQzs&chart=eyJ0eXBlIjoibGluZSIsImNvbmZpZyI6eyJ4YXhpcyI6InllYXIiLCJ5YXhpcyI6Ijk5dGhfYXZnX3RlbXAiLCJzZXJpZXMiOiJjb3VudHJ5IiwidGl0bGUiOiJUZW1wZXJhdHVyZSBieSBjb3VudHJ5IGFuZCB5ZWFyIn19&run_query=true&tab=results) the most frequent Bluesky event types with the count of unique users per event type.

### Baseline query: counting unique users (56s) \#

We run a potential dashboard query over the full Bluesky dataset, extending the count aggregation (as used in the dashboard 1 query) with a `uniq` aggregation. This annotates each event not only with its total occurrence but also with the number of unique users:

```
1SELECT
2    data.commit.collection AS event,
3    count() AS count,
4    uniq(data.did) AS users
5FROM bluesky.bluesky
6WHERE kind = 'commit'
7GROUP BY event
8ORDER BY count DESC;
```
Copy commandRun query
Execution statistics queried via [unrestricted](/blog/accelerating-clickhouse-json-queries-for-fast-bluesky-dashboards#test-all-queries-live) `clickhouse-client`:

```
Elapsed: 55.966 sec. Processed 4.41 billion rows, 387.45 GB (78.80 million rows/s., 6.92 GB/s.)
Peak memory usage: 1000.24 MiB.
```
Copy command

\>2s (too slow) — Feels unresponsive. Users lose focus.

At 56 seconds, this query is far too slow for a responsive dashboard. A more efficient approach is needed to keep query times low as data grows. Instead of scanning billions of rows on demand, we pre\-aggregate and maintain an optimized table for real\-time analytics.

### From slow queries to real\-time analytics \#

Similar to the first dashboard, We store and update pre\-aggregated data in an additional table ① `top_event_types`, which ③ powers our second example dashboard. An ② incremental materialized view ensures that this table remains continuously updated as new data arrives in the source table:

![Blog-bluesky-faster.006.png](/_next/image?url=%2Fuploads%2FBlog_bluesky_faster_006_0519dc5848.png&w=2048&q=75)

Here’s the DDL statement for the `top_event_types` table, where we store the pre\-aggregated results:

```
1CREATE TABLE bluesky.top_event_types
2(
3	event LowCardinality(String),
4	count SimpleAggregateFunction(sum, UInt64),
5	users AggregateFunction(uniq, String)
6)
7ENGINE = AggregatingMergeTree
8ORDER BY event;
```
Copy command

This is DDL for the incremental materialized view sending pre\-aggregated data to the `top_event_types` table:
