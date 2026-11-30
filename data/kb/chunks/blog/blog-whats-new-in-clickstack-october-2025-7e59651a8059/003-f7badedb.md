---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"What's
topic: what-s-new-in-clickstack-october-25-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 7
---

why certain traces are slower than others. Instead of manually filtering, grouping, and comparing spans to find what’s driving latency, Event Deltas dynamically contrast fast and slow traces to reveal which attributes correlate most strongly with performance regressions.

This helps SREs quickly pinpoint the root cause of outliers \- whether it’s a new deployment, endpoint, or user segment. This capability is part of the data exploratory workflows of ClickStack, in contrast to approaches that rely on offline analysis with machine learning models and static alerting.

By default, Event Deltas visualize span durations over time using a density heatmap. The x\-axis represents time, the y\-axis shows duration, and the color intensity indicates the number of spans in each bucket. High\-density regions (often yellow or orange) show where spans cluster most tightly, indicating stable performance, while higher bands of sparse color reveal slower spans or performance outliers. Selecting one of these outlier regions automatically triggers a comparison against the baseline dataset, surfacing the attributes most associated with the slower spans \- for example, a specific endpoint, version, or user segment.

![clickstack-oct-2025-2.png](/_next/image?url=%2Fuploads%2Fclickstack_oct_2025_2_cea5943552.png&w=2048&q=75)

Until now, Event Deltas were limited to analyzing span duration on the y\-axis, with color intensity fixed to count. In this release, we’ve added full configurability: users can now choose which field to plot on the y\-axis and which metric determines color intensity. This enables far more advanced analyses. For example, exploring relationships between database response times and overall request latency, or visualizing error rates, CPU time, or payload sizes as density drivers.

For example, our public [**ClickPy**](https://clickpy.clickhouse.com) demo, which allows users to analyze Python package downloads, is instrumented with OpenTelemetry. Each chart in the application issues multiple queries to ClickHouse. While the overall request duration is captured in the duration column, we are often more interested in the ClickHouse response time itself. High response times might indicate temporary load on the system, but they could also highlight specific queries that consistently run slower.

The field `db.response_time_ms` within the `SpanAttributes` map stores the query response time. We can now adjust the `value` column for Event Deltas directly by modifying the expression above the density heatmap. To analyze this String value we cast it to a UInt64, allowing Event Deltas to analyze response time instead of span duration.

![clickstack-oct-2025-3.png](/_next/image?url=%2Fuploads%2Fclickstack_oct_2025_3_04aa304db7.png&w=2048&q=75)
