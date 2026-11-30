---
source: blog
url: 'https://schema.org","@type":"BlogPosting","headline":"PostgresBench:'
topic: postgresbench-measuring-the-impact-of-high-availability-on-managed-postgres-performance-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 7
---

# PostgresBench: Measuring the impact of High Availability on Managed Postgres performance \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"PostgresBench: Measuring the impact of High Availability on Managed Postgres performance","description":"PostgresBench now includes HA benchmarks, comparing the performance of managed Postgres services under production\-style HA configurations. This post explains the architectures behind each service and analyzes the trade\-offs between availability guarantees","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-07\-21T16:13:25\.605Z","dateModified":"2026\-07\-21T16:13:25\.456Z","image":"/uploads/postgresbench\_ha\_banner\_868d312fe8\.jpg","author":\[{"@context":"https://schema.org","@type":"Person","name":"Lionel Palacin","url":"https://clickhouse.com/authors/lionel\-palacin","@id":"https://clickhouse.com/authors/lionel\-palacin\#person","image":"/uploads/lio\_headshot\_singapore\_7cc9852011\.jpg","jobTitle":"Senior Product Marketing Engineer at ClickHouse"},{"@context":"https://schema.org","@type":"Person","name":"Sai Srirampur","url":"https://clickhouse.com/authors/sai\-srirampur","@id":"https://clickhouse.com/authors/sai\-srirampur\#person","image":"/uploads/display\_pic\_copy\_5b0aedef94\.jpeg"},{"@context":"https://schema.org","@type":"Person","name":"Andrey Chudnovskiy","url":"https://clickhouse.com/authors/andrey\-chudnovskiy","@id":"https://clickhouse.com/authors/andrey\-chudnovskiy\#person","image":"/uploads/andrey\_f81fcad742\.jpg","jobTitle":"Platform Tech Lead"}]}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# PostgresBench: Measuring the impact of High Availability on Managed Postgres performance

![lio headshot singapore](/_next/image?url=%2Fuploads%2Flio_headshot_singapore_7cc9852011.jpg&w=96&q=75)![Sai Srirampur](/_next/image?url=%2Fuploads%2Fdisplay_pic_copy_5b0aedef94.jpeg&w=96&q=75)![andrey](/_next/image?url=%2Fuploads%2Fandrey_f81fcad742.jpg&w=96&q=75)[Lionel Palacin](/authors/lionel-palacin), [Sai Srirampur](/authors/sai-srirampur) and [Andrey Chudnovskiy](/authors/andrey-chudnovskiy)Jul 21, 2026 · 9 minutes readA few months ago, [we released PostgresBench](https://clickhouse.com/blog/postgresbench), an open source benchmark that compares managed Postgres performance across vendors with a [transparent, reproducible methodology](https://github.com/ClickHouse/PostgresBench/). It was well received by the [Postgres community](https://news.ycombinator.com/item?id=48611942), and the most common piece of feedback we heard was why we hadn't benchmarked any high availability configurations. Today, we've addressed that, and we're sharing results for HA configurations across those same vendors.

One important clarification: this isn't a complete high\-availability comparison across vendors. It measures only the performance cost of achieving comparable levels of availability and data durability across various Postgres managed services.

![postgresbench-ha-screenshot.png](/_next/image?url=%2Fuploads%2Fpostgresbench_ha_screenshot_3bcf16f181.png&w=2048&q=75)

### Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-1353-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=1353)## HA Setup across Postgres services \#

Managed Postgres services typically use two different architectures to provide high availability.

**Shared\-nothing** services (ClickHouse Managed Postgres, AWS RDS, and Crunchy Bridge) use isolated compute and single\-tenant storage deployments for each customer instance, and rely on native PostgreSQL replication, with one or more physical streaming standbys and automatic failover if the primary becomes unavailable.

**Shared\-storage** services (AWS Aurora and Neon, both forks of Postgres) separate compute and storage, achieving durability by writing multiple copies of the WAL to a replicated storage layer on the commit path, and replacing failed compute nodes without relying on traditional streaming replicas.
