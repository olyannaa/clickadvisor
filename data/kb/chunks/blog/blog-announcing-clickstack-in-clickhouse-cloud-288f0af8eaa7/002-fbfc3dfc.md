---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"
topic: announcing-clickstack-in-clickhouse-cloud-the-first-step-to-a-future-of-unified-observability-and-data-analytics-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 6
---

full observability stack that’s open, accessible, and ready for everyone. The ClickStack architecture consists of three components: an opinionated distribution of the OpenTelemetry Collector for ingest, ClickHouse for data storage and retrieval, and HyperDX as the user interface.

Since launching ClickStack, we’ve been working to bring it natively into ClickHouse Cloud. Today, we’re excited to announce the first step in that journey: the HyperDX UI is now fully hosted and integrated within ClickHouse Cloud \- making it easier than ever to get started with ClickStack.

![Diagram OTEL CH and HYPER (1).png](/_next/image?url=%2Fuploads%2FDiagram_OTEL_CH_and_HYPER_1_908cbff0b0.png&w=2048&q=75)

## Why This Matters \#

With ClickStack now integrated into ClickHouse Cloud, users can enjoy a more turnkey ClickStack experience \- no infrastructure to manage, no separate authentication to configure.

Just launch ClickStack with a single click and connect your data \- fully integrated into the ClickHouse Cloud authentication system for seamless, secure access to your observability insights.

We believe this release is particularly compelling for:

- **Existing ClickStack \+ ClickHouse Cloud Users** \- If you’ve been using ClickStack alongside ClickHouse Cloud, or already store observability data in ClickHouse, this simplifies everything. You can now access ClickStack directly from your ClickHouse Cloud console, removing the need for you to run this component of the stack yourself.

> While ClickStack prefers OpenTelemetry (OTel) for ingestion, it supports any observability format \- OTel native but not OTel exclusive \- supporting wide events and custom traces, making it a fit for many existing data pipelines.
