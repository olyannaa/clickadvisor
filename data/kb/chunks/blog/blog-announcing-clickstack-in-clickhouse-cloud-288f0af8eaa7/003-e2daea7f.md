---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"
topic: announcing-clickstack-in-clickhouse-cloud-the-first-step-to-a-future-of-unified-observability-and-data-analytics-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 6
---

stack yourself. > While ClickStack prefers OpenTelemetry (OTel) for ingestion, it supports any observability format \- OTel native but not OTel exclusive \- supporting wide events and custom traces, making it a fit for many existing data pipelines.

- **Users Migrating larger workloads from expensive proprietary stacks** \- ClickStack is ideal for teams with large\-scale observability needs, particularly those coming from Elastic or Datadog, who want to regain control over cost and performance—especially when scaling [Kubernetes observability](https://clickhouse.com/resources/engineering/mastering-kubernetes-observability-guide). ClickHouse Cloud gives you the flexibility to assign dedicated compute to your observability workloads, while taking advantage of separation of storage and compute with S3\-backed storage coupled with at least 10x compression \- enabling cost\-effective long\-term retention and fast queries. In these cases, a dedicated resource model is often a sensible approach.
- **Application Teams Using ClickHouse Cloud for Analytics** \- If you’re already using ClickHouse Cloud to power application analytics, adding observability is now simple. Instrument your app with [OpenTelemetry](https://opentelemetry.io/docs/languages/) or [ClickHouse’s native SDKs](https://clickhouse.com/docs/use-cases/observability/clickstack/sdks), and you can immediately visualize and correlate observability data (traces, logs, metrics) in ClickStack and correlate with your business events in [ClickHouse Cloud SQL console](https://clickhouse.com/docs/cloud/get-started/sql-console) and [dashboards](https://clickhouse.com/docs/cloud/manage/dashboards).

The last of the above use cases provides a glimpse into what we consider to be the future of observability \- the unification of real\-time analytics, data warehousing and observability.

## Toward a Unified Future: Observability Meets the Data Warehouse \#

This release marks more than just a UI integration \- it’s the first step toward a much larger vision: the convergence of observability, real\-time analytics and data warehousing in a single, unified platform. This is something only ClickHouse can truly deliver.

> ClickHouse Cloud Users can store observability data in the same service currently serving their real\-time analytics workloads or acting as their [real\-time data warehouse](https://clickhouse.com/real-time-data-warehouse). Users can even exploit [compute\-compute separation](https://clickhouse.com/blog/introducing-warehouses-compute-compute-separation-in-clickhouse-cloud) to ensure these existing workloads are not impacted, using child services to ingest observability signals as required. This ensures the data is co\-located but compute usage is fully isolated, thus ensuring existing performance of real\-time analytical workloads is preserved.

![compute-compute-clickstack.png](/_next/image?url=%2Fuploads%2Fcompute_compute_clickstack_1614772a4a.png&w=2048&q=75)
