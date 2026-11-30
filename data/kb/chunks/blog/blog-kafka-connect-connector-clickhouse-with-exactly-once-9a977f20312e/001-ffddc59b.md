---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Announcing
topic: announcing-a-new-official-clickhouse-kafka-connector-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 8
---

# Announcing a New Official ClickHouse Kafka Connector \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Announcing a New Official ClickHouse Kafka Connector","description":"Announcing the release of a new official ClickHouse Kafka Connect Connector with exactly\-once delivery semantics","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2023\-01\-12T11:47:58\.113Z","dateModified":"2026\-03\-03T12:37:34\.472Z","image":"/uploads/Kafka\_Connector\_7fb5989c6d.png","author":{"@context":"https://schema.org","@type":"Person","name":"ClickHouse","url":"https://clickhouse.com/authors/clickhouse","@id":"https://clickhouse.com/authors/clickhouse\#person","image":"/uploads/neutral\_avatar\_400804ae96\_5c370e757b.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Announcing a New Official ClickHouse Kafka Connector

![neutral avatar 400804ae96](/_next/image?url=%2Fuploads%2Fneutral_avatar_400804ae96_5c370e757b.png&w=96&q=75)[ClickHouse](/authors/clickhouse)Jan 12, 2023 · 12 minutes read[Get started](https://clickhouse.cloud/signUp?loc=blog-cta-header&utm_source=clickhouse&utm_medium=web&utm_campaign=blog) with ClickHouse Cloud today and receive $300 in credits. To learn more about our volume\-based discounts, [contact us](/company/contact?loc=blog-cta-header) or visit our [pricing page](/pricing?loc=blog-cta-header).

![Kafka-Connector.png](/_next/image?url=%2Fuploads%2FKafka_Connector_7fb5989c6d.png&w=2048&q=75)

As a company rooted in open\-source, we believe in giving our users the opportunity to collaborate and try new features. With this spirit, we announce the beta release of our open\-source [Kafka Connect Sink for ClickHouse](https://github.com/ClickHouse/clickhouse-kafka-connect) and invite our community to start testing and providing feedback on the design and possible areas of improvement. Below we discuss the reasons for developing this connector and how we propose addressing the problem of **exactly\-once** delivery semantics.

Apache Kafka is a ubiquitous open\-source distributed event streaming platform that thousands of companies use for high\-performance data pipelines, streaming analytics, data integration, and mission\-critical applications.

ClickHouse and Kafka are complementary, with users needing to insert Kafka\-based data into ClickHouse for large\-scale analytics. Existing solutions already exist for this problem, so let's dig into why we built another connector.

## Why build another solution? \#

Before exploring the current ClickHouse\-Kafka landscape, let’s remind ourselves what exactly\-once delivery means, how this relates to the other options, and when each might be appropriate.

### Delivery semantics \#

Apache Kafka supports three message delivery semantics, listed here in ascending order of implementation complexity:

- **At\-most\-once**: A message is delivered either one time only or not at all.
