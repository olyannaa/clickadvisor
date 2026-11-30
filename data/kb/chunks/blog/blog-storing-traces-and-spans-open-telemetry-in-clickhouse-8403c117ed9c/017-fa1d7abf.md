---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-an-observability-solution-with-clickhouse-part-2-traces-clickhouse
ch_version_introduced: '35.081853291'
last_updated: '2026-11-30'
chunk_index: 17
total_chunks_in_doc: 23
---

explicit column on the table. Below we query spans from a specific host, grouping by the hour and the language of the service. We compute percentiles of span duration for each bucket \- [useful in any issue diagnosis](https://opentelemetry.io/docs/demo/scenarios/recommendation-cache/).

```
1SELECT
2    toStartOfHour(Timestamp) AS hour,
3    count(*),
4    lang,
5    avg(Duration) AS avg,
6    quantile(0.9)(Duration) AS p90,
7    quantile(0.95)(Duration) AS p95,
8    quantile(0.99)(Duration) AS p99
9FROM otel_traces
10WHERE (ResourceAttributes['host.name']) = 'bcea43b12a77'
11GROUP BY
12    hour,
13    ResourceAttributes['telemetry.sdk.language'] AS lang
14ORDER BY hour ASC
```
Copy command
Identifying the available map keys for querying can be challenging \- especially if application developers have added custom metadata. Using an [aggregator combinator function](https://clickhouse.com/blog/aggregate-functions-combinators-in-clickhouse-for-arrays-maps-and-states#working-with-aggregation-states), the following query identifies the keys within the `ResourceAttributes` column. Adapt to other columns, e.g., `SpanAttributes`, as required.

```
1SELECT groupArrayDistinctArray(mapKeys(ResourceAttributes)) AS `Resource Keys`
2FROM otel_traces
3FORMAT Vertical
4
5Row 1:
6──────
7Resource Keys:    ['telemetry.sdk.name','telemetry.sdk.language','container.id','os.name','os.description','process.pid','process.executable.name','service.namespace','telemetry.auto.version','os.type','process.runtime.description','process.executable.path','host.arch','process.runtime.version','process.runtime.name','process.command_args','process.owner','host.name','service.instance.id','telemetry.sdk.version','process.command_line','service.name','process.command','os.version']
8
91 row in set. Elapsed: 0.330 sec. Processed 1.52 million rows, 459.89 MB (4.59 million rows/s., 1.39 GB/s.)
```
Copy command

## Using Grafana to Visualize \& Diagnose \#

We recommend Grafana for visualizing and exploring trace data using the [official ClickHouse plugin](https://grafana.com/grafana/plugins/grafana-clickhouse-datasource/). [Previous posts](https://clickhouse.com/blog/visualizing-data-with-grafana) and [videos](https://www.youtube.com/watch?v=Ve-VPDxHgZU) have explored this plugin in depth. Recently we have enhanced the plugin to allow visualization of traces using the [Trace Panel](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/traces/). This is supported as both a visualization and as a component in [Explore](https://grafana.com/docs/grafana/latest/explore/trace-integration/). This panel has [strict naming and type requirements](https://grafana.com/docs/grafana/latest/explore/trace-integration/#data-api) for columns which, unfortunately, is not aligned with the OTEL specification at the time of writing. The following query produces the appropriate response for a trace to be rendered in the Trace visualization:

```
1WITH
2	'ec4cff3e68be6b24f35b4eef7e1659cb' AS trace_id,
3	(
4    	SELECT min(Start)
5    	FROM otel_traces_trace_id_ts
6    	WHERE TraceId = trace_id
7	) AS start,
8	(
9    	SELECT max(End) + 1
10    	FROM otel_traces_trace_id_ts
11    	WHERE TraceId = trace_id
12	) AS end
13SELECT
14	TraceId AS traceID,
15	SpanId AS spanID,
16	SpanName AS operationName,
17	ParentSpanId AS parentSpanID,
18	ServiceName AS serviceName,
19	Duration / 1000000 AS duration,
20	Timestamp AS startTime,
21	arrayMap(key -> map('key', key, 'value', SpanAttributes[key]), mapKeys(SpanAttributes)) AS tags,
22	arrayMap(key -> map('key', key, 'value', ResourceAttributes[key]), mapKeys(ResourceAttributes)) AS serviceTags
23FROM otel_traces
24WHERE (TraceId = trace_id) AND (Timestamp >= start) AND (Timestamp <= end)
25ORDER BY startTime ASC
```
Copy command
[![](/_next/image?url=%2Fuploads%2Fgrafana_trace_34d527cf86.png&w=2048&q=75)](/uploads/grafana_trace_34d527cf86.png)
