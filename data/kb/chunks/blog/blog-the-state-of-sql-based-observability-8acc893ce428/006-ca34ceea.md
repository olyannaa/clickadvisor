---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"The
topic: the-state-of-sql-based-observability-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 13
---

the observability game. So, let’s dive into each step. > In each step of the observability pipeline, new ideas and projects emerged to offer alternative solutions that effectively bring SQL back into the observability game ### Collection \#

Open\-source did its magic in this data collection step, where projects like [OpenTelemetry](https://opentelemetry.io/) (OTel for short) were created by the community to address observability collection specifically. OpenTelemtry is a CNCF incubating project that provides a set of vendor\-neutral APIs, SDKs, and tools for instrumenting, generating, collecting, and exporting telemetry data such as traces, metrics, and logs. Importantly, OTel is slowly but surely establishing itself as an **industry standard.** This standardization makes it significantly easier to integrate with different storage layers and frontends and break free from locked\-in environments.

![hero.png](/_next/image?url=%2Fuploads%2Fimg05_c6281e2ef5.png&w=2048&q=75)From: <https://opentelemetry.io/docs/>

### Storage \#

The storage layer is the engine of the observability stack and requires systems that can ingest and expose ever\-growing volumes of data in real\-time. As an OLAP column store, ClickHouse is suitable for virtually any volume of data and possesses characteristics that make it particularly suitable for observability data.

##### “Real\-time” Speed \#

ClickHouse operates at the millisecond scale and uses all available system resources to their full potential to process each analytical query as fast as possible. This is also true for ingestion speeds, where reaching millions of rows per second is not uncommon. This is made possible due to a combination of the columnar structure of data on disk and attention to the low\-level implementation (e.g. vectorized query engine) required to implement the [fastest OLAP database](https://benchmark.clickhouse.com/).

##### Compression \#

Grouping similar data in columns is not only beneficial for analytics queries but also allows the maximization of the compression ratios of the homogeneous column files, benefiting from the locality effects of ordering. In contrast, one of the main challenges of the NoSQL index\-based stores is the inflated footprint of the data on disk.

ClickHouse ships with compression algorithms that can process data on the fly at ingest and query times. This is particularly impactful for observability data where a significant level of redundancy is expected. For example, in a recent [study](https://clickhouse.com/blog/cost-predictable-logging-with-clickhouse-vs-datadog-elastic-stack), we found that the 14x compression ratio obtained on logging data managed by ClickHouse still enabled us to achieve great performance on a minimal hardware footprint.

##### Bottomless storage \#
