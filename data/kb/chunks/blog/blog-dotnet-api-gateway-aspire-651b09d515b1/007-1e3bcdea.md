---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-a-net-api-gateway-with-clickhouse-and-aspire-clickhouse
ch_version_introduced: '0.5'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 11
---

16PARTITION BY toYYYYMMDD(timestamp) 17ORDER BY (upstream_service, route_pattern, timestamp) 18TTL timestamp + INTERVAL 30 DAY; ``` Copy command A few of the type choices are worth calling out because they have no direct equivalent in SQL Server or Postgres:

- `LowCardinality(String)` on `method`, `route_pattern`, and `upstream_service` dictionary\-encodes the column. ClickHouse stores a small dictionary of unique values plus integer indexes per row, which collapses storage and speeds up `GROUP BY` / `WHERE` filters dramatically for low\-cardinality columns.
- `DateTime64(6, 'UTC')` is microsecond\-precision and bakes the timezone into the column metadata, eliminating the usual UTC\-vs\-local confusion at query time.
- `UInt16` for `status_code` halves the column footprint vs. a 32\-bit default. ClickHouse rewards picking the tightest integer type that fits.
- `Nullable(String)` is opt\-in: columns are NOT NULL by default and `Nullable` carries a per\-row null bitmap, so it is reserved for fields where null is genuinely meaningful.

The engine clauses carry most of the query performance and retention story:

- `PARTITION BY toYYYYMMDD(timestamp)` splits the table into daily partitions. Time\-range queries skip every partition outside the window.
- `ORDER BY (upstream_service, route_pattern, timestamp)` is the sorting key. It controls on\-disk layout and the sparse primary index. Filters on the leading key columns are fast; filters on `path` are not.
- `TTL timestamp + INTERVAL 30 DAY` drops old partitions automatically during background merges. No cleanup job required.

The sample also creates a materialized view called `request_stats_mv`. If you have not used ClickHouse materialized views before, this is where the schema gets interesting.

A materialized view in ClickHouse is not a cached query. It is a separate table that ClickHouse populates automatically as rows land in the source table. Every insert into `request_logs` triggers the view's `SELECT` statement and the result is written into the view's own storage. The view uses `AggregatingMergeTree`, which means the stored rows are partial aggregation states, not final values.

The key to reading the DDL is the `-State` / `-Merge` suffix convention. In the view definition:

```
1countState() AS request_count,
2avgState(duration_ms) AS avg_duration,
3quantilesTDigestState(0.5, 0.95, 0.99)(duration_ms) AS duration_quantiles
```
Copy command
`countState()` does not store a finished count. It stores an intermediate aggregation state that ClickHouse can merge with other states later. When the dashboard queries the view, it uses the corresponding `-Merge` combinators:
