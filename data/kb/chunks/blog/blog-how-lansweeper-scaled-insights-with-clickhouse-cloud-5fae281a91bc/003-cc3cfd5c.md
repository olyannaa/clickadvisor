---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-lansweeper-scaled-it-ot-and-iot-insights-with-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 5
---

we started looking for alternatives.” ### Get started today Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits. [Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=1) ## Scaling with ClickHouse \#

The team evaluated a number of OLAP databases. After benchmarking several options, one stood out. “ClickHouse outperformed Elastic in every single test,” Juan Carlos says. “Sometimes it was 10 times faster—even on slower hardware, because we were testing ClickHouse on our laptops and Elastic on production machines.”

That performance opened new possibilities. With ClickHouse, they could finally build the features they’d struggled to implement, like surfacing vulnerabilities from multiple perspectives across assets, users, and software. ClickHouse also gave them the efficiency they needed to keep costs down as data volumes continued to rise.

The team deployed ClickHouse OSS in their Kubernetes environment using the Altinity operator, standing up a three\-replica cluster with fast SSDs and Zookeeper. The architecture didn’t need a major overhaul: data still flowed from Kafka into enrichment services and through to ClickHouse. “The migration was quite smooth,” Juan Carlos says.

![461489391-9bd4ab41-98a4-4df9-a749-c551699e414a.png](/_next/image?url=%2Fuploads%2F461489391_9bd4ab41_98a4_4df9_a749_c551699e414a_c869871dea.png&w=2048&q=75)

Lansweeper’s ClickHouse OSS setup: enriched asset data flows through Kafka and Go\-based consumers into ClickHouse, with the same analytics API delivering insights to the user\-facing cloud app.

One challenge remained: real\-time ingestion. “Our assets change really fast, really often, and are really big,” he explains. At the time, ClickHouse didn’t support updates, so the team adopted an insert\-only model. “If something updates, we just insert a new row. If it’s deleted, we insert a new row marked deleted.” The latest version is determined by a sort key and timestamp. “It sounds a bit overkill, but ClickHouse is really fast, so why not?”

With careful schema design—sorting by client and asset key, and partitioning by date—they were able to keep queries fast without sacrificing freshness. Even customers with a million assets could get near\-instant results.

## From self\-managed to ClickHouse Cloud \#

ClickHouse OSS gave Lansweeper the performance they needed, but not without tradeoffs. Running their own cluster meant extra overhead. The team had opted for fast SSDs to keep performance high, but that made setup expensive. And scaling horizontally wasn’t exactly straightforward. “You can scale ClickHouse on\-prem, but it’s not easy,” Juan Carlos says.
