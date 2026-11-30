---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Alexey's
topic: alexey-s-favorite-features-of-2025-clickhouse
ch_version_introduced: '0.2'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 8
---

(); ``` Copy command And at query time, we specify how many (most significant) bits to take: ``` 1SELECT id, name FROM vectors 2ORDER BY L2DistanceTransposed(vector, target, 10) 3LIMIT 10; ``` Copy command ## Query condition cache \#

Introduced in ClickHouse 25\.3, the [query condition cache](https://clickhouse.com/blog/introducing-the-clickhouse-query-condition-cache) enables ClickHouse to remember which ranges of granules in data parts satisfy the condition in the WHERE clause and reuse this information as an ephemeral index for subsequent queries.

This makes it a valuable addition for real\-world workloads, such as dashboards, alerts, or interactive analytics, which often run the same filters (WHERE conditions) repeatedly against the same data or against continuously growing data, as in observability scenarios.

This cache is [enabled by default](https://clickhouse.com/docs/operations/settings/settings#use_query_condition_cache), and in our experiments, it results in an order of magnitude improvement in query performance.

We ran the following query on a BlueSky dataset of 100 million rows with and without the query condition cache:

```
1SELECT count()
2FROM bluesky
3WHERE
4    data.kind = 'commit'
5    AND data.commit.operation = 'create'
6    AND data.commit.collection = 'app.bsky.feed.post'
7    AND data.commit.record.text LIKE '%????%'
```
Copy command
On the first run, the query takes 0\.481 sec, but subsequent runs with the query condition cache enabled take around 0\.037 sec, which is more than 10 times quicker.

## Join reordering \#

[ClickHouse 25\.9](https://clickhouse.com/blog/clickhouse-release-25-09#join-reordering) introduced a long\-awaited feature for many ClickHouse users \- automatic global join reordering.

ClickHouse can now reorder complex join graphs spanning dozens of tables across the most common join types (inner, left outer, right outer, cross, semi, and anti). Automatic global join reordering uses the fact that joins between more than two tables are [associative](https://en.wikipedia.org/wiki/Associative_property).

Two new settings control the global join reordering:

- [query\_plan\_optimize\_join\_order\_limit](https://clickhouse.com/docs/operations/settings/settings#query_plan_optimize_join_order_limit) \- Value is the max number of tables to apply the reordering to.
- [allow\_statistics\_optimize](https://clickhouse.com/docs/operations/settings/settings#allow_statistics_optimize) \- Allows using statistics to optimize join order

We tested this functionality out on a query that joins six tables from the TPC\-H join benchmark. The query was \~1,450 times faster than before and used \~25 times less memory.

You can read more about join reordering in the [25\.9 release post](https://clickhouse.com/blog/clickhouse-release-25-09#join-reordering).

## Lazy reading/materialization \#
