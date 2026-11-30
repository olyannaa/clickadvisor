---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"What's
topic: what-s-new-in-clickstack-may-2026-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 10
---

combine prompts, queries, charts, reasoning, and findings in a single shareable artifact. Alongside Notebooks, we introduced the [ClickStack MCP server](https://clickhouse.com/blog/observability-mcp-server-ai-notebooks#clickstack-mcp-server), exposing the same observability workflows and investigative primitives used internally by ClickStack to external agents and AI tools.

We also [announced ClickStack Cloud](https://clickhouse.com/blog/clickstack-cloud-private-preview), now in private preview. ClickStack Cloud is a fully managed, serverless observability platform built on ClickHouse. Instead of managing collectors, ingestion infrastructure, scaling policies, storage, or schema tuning, teams simply send OpenTelemetry data to a managed endpoint and immediately begin exploring logs, metrics, and traces through the ClickStack UI. If you want ClickHouse\-powered observability without operating the underlying infrastructure, ClickStack Cloud is designed to be the default path.

## New contributors \#

As always, thank you to our new contributors, and welcome to the community. Whether you’re opening pull requests, filing issues, sharing ideas, or helping others, every contribution makes the project better for everyone.

[dewly\-justice](https://github.com/dewly-justice), [doyong365](https://github.com/doyong365), [dvjn](https://github.com/dvjn), [jordan\-simonovski](https://github.com/jordan-simonovski), [nohupped](https://github.com/nohupped)

## Dashboard actions \#

Tables are often the starting point of an investigation rather than the end of one. A chart showing error counts by service or latency by endpoint becomes much more useful when users can move directly from a row to the next step in their workflow. Until now, clicking a table row could only open a search using the row’s group\-by values as filters. While convenient, it was difficult to control where users landed or how context was carried across.

This month, we introduced configurable dashboard actions for table tiles. Row clicks can now open a search against a specific source with a custom `WHERE` clause, both of which support Handlebars templates that reference values from the selected row. Alternatively, rows can link directly to other dashboards, enabling drilldown workflows that move users from high\-level operational views to more focused dashboards.
