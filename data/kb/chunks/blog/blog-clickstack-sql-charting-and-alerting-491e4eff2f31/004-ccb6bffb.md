---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickStack
topic: clickstack-sql-charting-and-alerting-clickhouse
ch_version_introduced: '0.95'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 9
---

may have noticed that the previous SQL query includes macros for the query time range, dashboard filters, and source table selection. Users coming from Grafana may also find these macros very familiar… ### Allowing dynamic SQL charts \#

While static SQL queries are useful, observability dashboards still need to remain dynamic and interactive. Charts need to automatically respond to dashboard time ranges, intervals, and filters, without users having to manually rewrite queries every time the dashboard changes.

This is where query parameters and macros become critical.

Query parameters expose dashboard state directly to the SQL query. These include values such as the dashboard start time, end time, and interval size. They use ClickHouse parameter syntax such as `{startDateMilliseconds:Int64}` and `{intervalSeconds:Int64}` and allow queries to dynamically adapt to the active dashboard context.

Macros build on top of these parameters and provide shorthand expressions for common observability workflows. For example, macros such as `$__filters` and `$__sourceTable` automatically inject dashboard filters and source table references directly into the query. Time\-filtering and bucketing macros further simplify the creation of dynamic time\-series visualizations.

One of our goals when building SQL\-based visualizations was to make the experience feel immediately familiar to existing Grafana and ClickHouse users. As a result, many of the supported macros intentionally mirror the conventions used by the [ClickHouse Grafana plugin](https://github.com/grafana/clickhouse-datasource). In many cases, users can bring existing SQL queries directly from Grafana into ClickStack and have them work with minimal or no modification.

This compatibility is an important design philosophy for us. Teams already invest significant time building operational queries, dashboards, and alerting logic, and we wanted SQL\-based visualizations to integrate naturally into existing workflows rather than forcing users to rewrite everything from scratch.

These macros also ensure that SQL charts remain fully interactive inside dashboards. When a user changes the dashboard time range, applies a filter, or switches the underlying source, the SQL query automatically adapts to reflect the new context.

Considering the previous visualization and query, if we apply a dashboard time range and service\-level filter, the macros automatically inject the corresponding SQL conditions into the query execution while preserving the visualization logic.

Loading video...For users interested in the full list of supported macros and query parameters, see the SQL\-based visualizations documentation: [SQL\-based visualizations documentation](https://clickhouse.com/docs/use-cases/observability/clickstack/dashboards/sql-visualizations?utm_source=chatgpt.com).

### Charting query results \#
