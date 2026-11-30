---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Whats
topic: whats-new-in-clickstack-june-july-clickhouse
ch_version_introduced: '0.0'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 13
---

month, we shipped [experimental PromQL support](https://clickhouse.com/blog/whats-new-in-clickstack-may-2026#experimental-promql-support) using the ClickHouse TimeSeries Engine. It allows Prometheus\-style metrics stored in ClickHouse to be queried with a language many engineers already know. Many teams, however, already have Prometheus or Prometheus\-compatible systems running.

You can now configure one of those systems as a metrics source through the ClickStack UI. PromQL queries are proxied to the configured endpoint, and the same chart editor works with either backend. Existing Prometheus metrics can therefore be charted alongside logs and traces without first moving the underlying data.

Previous slide\<\-Next slide\-\>![config promethous](/_next/image?url=%2Fuploads%2Fconfig_promethous_cb00eabb01.png&w=3840&q=75)![query promethous](/_next/image?url=%2Fuploads%2Fquery_promethous_a712f6526d.png&w=3840&q=75)![config promethous](/_next/image?url=%2Fuploads%2Fconfig_promethous_cb00eabb01.png&w=384&q=75)![query promethous](/_next/image?url=%2Fuploads%2Fquery_promethous_a712f6526d.png&w=384&q=75)This opens ClickStack beyond a single\-source observability experience. As our native metrics support matures, teams can use their existing Prometheus deployment to evaluate ClickStack and move dashboards across without committing to a full migration.

It also supports a hybrid approach. A team moving higher\-cardinality workloads from Prometheus to the ClickHouse TimeSeries Engine can migrate gradually, keep using its existing dashboards, and compare results between the two systems. That makes it easier to verify that both backends produce equivalent results before completing the move.

A full migration isn't the goal for everyone. Teams that are satisfied with their Prometheus\-compatible deployment can leave it in place and use ClickStack to correlate those metrics with logs and traces.

> Prometheus connectivity is still highly experimental and off by default. To surface it, set the environmental variable `NEXT_PUBLIC_ENABLE_PROMQL=true` \- this exposes the PromQL source kind in the source form. Expect the surface area to change between releases, so enable it in non\-production environments first.

## Faster filter values and autocomplete \#

Autocomplete and filter dropdowns need to answer an expensive question: which values does this column contain?

On a high\-volume source, scanning the table can turn an instant dropdown into a long wait. ClickStack has used metadata [materialized views to reduce that cost for some time](https://clickhouse.com/blog/whats-new-in-clickstack-april-2026#user-content-faster-and-richer-autocomplete), but the logic for choosing what to query had grown into several overlapping paths.

We reworked the logic that determines the strategy for selecting approaches to generate filters, such that it tries each available option in order of cost.
