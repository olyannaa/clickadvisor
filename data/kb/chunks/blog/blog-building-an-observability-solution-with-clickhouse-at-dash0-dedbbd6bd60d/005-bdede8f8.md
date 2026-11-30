---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-an-observability-solution-with-clickhouse-at-dash0-clickhouse
ch_version_introduced: '0.100000'
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 14
---

only selects those parts within the specified time range for reading. Although ClickHouse supports multiple primary keys for the same table through [projections](https://clickhouse.com/docs/sql-reference/statements/alter/projection), we opted against this approach due to increased storage costs. ### Replication and sharding \#

With our ClickHouse cluster setup, we decided, at least for now, to use multiple replicas and only a single shard. While at some point in the future we might still move to a multi\-shard setup, for now this setup is simpler and sufficient for our needs.

With multiple shards, [table migrations need to be executed for every shard individually](https://clickhouse.com/docs/architecture/cluster-deployment). Also, other changes to the cluster are more complex.

## Dash0 functionality on top of ClickHouse \#

In this section we’ll go into the table schemas more, and some of the other ClickHouse features we use to support the Dash0 features.

### Metrics metadata \#

The standard ClickHouse Exporter for the OpenTelemetry Collector stores all metrics information [per record and in separate tables based on metric type](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/d1d4d693eee7f81752c8270f8777fa585a480579/exporter/clickhouseexporter/internal/gauge_metrics.go#L20). This approach is inefficient because:

1. Metadata like `MetricName`, `MetricDescription`, and `MetricUnit` remain consistent across data points. Repeating this data for every data point results in significant data duplication. Even for the attributes per data point, these often share identical or similar attributes (e.g., `http.response.status_code` values of `200` and `500`) and thus could be deduplicated.
2. Map\-type columns for the attributes are slow to process and suboptimal as primary key components
3. Querying for a metric without knowing its type (sum, gauge, histogram, etc) requires searching across five different tables

To address these issues, we adopted a strategy already used by the Prometheus Remote Write library for ClickHouse and also implemented in ClickHouse's own [Time\-Series engine](https://clickhouse.com/docs/en/engines/table-engines/special/time_series#target-tables): storing metadata in a separate table with an ID that references the actual values.

While we still maintain separate tables for different metric types (as they require different column structures), this approach dramatically improves compression. A simplified version of our gauge table looks like this:

```
CREATE TABLE IF NOT EXISTS otel.otel_metrics_gauge
(
 `MetricHash` UInt64 Codec(LZ4),
 `StartTimeUnix` DateTime64(9) CODEC(Delta, LZ4),
 `TimeUnix` DateTime64(9) CODEC(Delta, LZ4),
 `Value` Float64 CODEC(LZ4),
)
ENGINE MergeTree
PARTITION BY toDate(TimeUnix)
ORDER BY (MetricHash, TimeUnix)
```
Copy command
The `MetricHash` acts as the join column with the metadata table, further described below.
