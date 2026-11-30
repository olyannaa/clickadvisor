---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Whats
topic: whats-new-in-clickstack-june-july-clickhouse
ch_version_introduced: '0.0'
last_updated: '2026-11-30'
chunk_index: 10
total_chunks_in_doc: 13
---

to instrumentation. Set `ENABLE_DATADOG_RECEIVER` and the OpAMP controller adds the contrib datadogreceiver at `0.0.0.0:8126` to the traces, metrics, and logs pipelines. When collector authentication is enabled, the receiver checks the `DD-API-KEY` header against your team API keys. ![datadog_otel_collector.png](/_next/image?url=%2Fuploads%2Fdatadog_otel_collector_ba4905c80c.png&w=2048&q=75)

This makes it much easier to evaluate ClickStack using existing workloads. It also provides a gradual migration path. Teams can start sending data to ClickStack immediately, then move their instrumentation to OpenTelemetry SDKs and Collectors over time instead of changing everything at once.

Running both systems in parallel is another option. A team might move logs or traces to ClickStack while leaving metrics in Datadog, without replacing the instrumentation behind every signal. This allows individual workloads to move when the operational or cost benefits justify it.

We cover the migration path, including what the receiver does and doesn't translate, in a [dedicated blog](https://clickhouse.com/blog/datadog-receiver-opentelemetry-collector).

## MCP server improvements \#

Since [announcing the ClickStack MCP server](https://clickhouse.com/blog/observability-mcp-server-ai-notebooks#clickstack-mcp-server) at Open House, we have kept expanding what an agent can do with it. Our own [evaluation framework](https://clickhouse.com/blog/benchmarking-the-clickstack-mcp-server-with-hdx-evals)shows that agents perform noticeably better when given observability primitives than when asked to reconstruct investigative workflows out of raw SQL. Two improvements this month stand out.

### Metrics as a first\-class source \#

The MCP server now has a complete workflow for discovering and querying OpenTelemetry metrics.

Two new tools handle metric discovery. `clickstack_list_metrics` returns a paginated catalogue of metric names, with filters for metric kind, name pattern and time window. `clickstack_describe_metric` returns the selected metric's unit, description, attribute keys and sampled values.

`clickstack_describe_source` is also metric\-aware. It selects a representative table according to metric kind and runs the same column discovery and value\-sampling pipeline used for other source types.

The tools `clickstack_timeseries` and `clickstack_table` now accept `metricType` and `metricName`, enabling metrics to be queried.

### Source and webhook management \#

Several users asked to bring agents into the initial ClickStack setup process, rather than only using them for investigations after data was already flowing. That previously assumed sources and webhooks had been configured before the agent became involved.

The MCP server can now create, update and delete sources and webhooks. An agent can start at the initialization stage, create a source, point a shipper at ClickStack and begin ingesting data. From there, it can build searches, dashboards and alerts over the same data.
