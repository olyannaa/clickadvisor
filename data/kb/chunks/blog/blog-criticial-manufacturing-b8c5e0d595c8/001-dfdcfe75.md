---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-critical-manufacturing-uses-clickhouse-to-bring-real-time-intelligence-to-the-factory-floor-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 7
---

# How Critical Manufacturing uses ClickHouse to bring real\-time intelligence to the factory floor \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"How Critical Manufacturing uses ClickHouse to bring real\-time intelligence to the factory floor","description":"“ClickHouse was the perfect fit for what we were doing. It just worked.” Ricardo Magalhaes, Lead Software Engineer","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-03\-11T12:49:06\.687Z","dateModified":"2026\-03\-11T14:08:34\.631Z","image":"/uploads/Critical\_Manufacturing\_User\_Story\_Issue\_1243\_3c8696652d.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"ClickHouse","url":"https://clickhouse.com/authors/clickhouse","@id":"https://clickhouse.com/authors/clickhouse\#person","image":"/uploads/neutral\_avatar\_400804ae96\_5c370e757b.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [User stories](/blog?category=user-stories)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# How Critical Manufacturing uses ClickHouse to bring real\-time intelligence to the factory floor

![neutral avatar 400804ae96](/_next/image?url=%2Fuploads%2Fneutral_avatar_400804ae96_5c370e757b.png&w=96&q=75)[ClickHouse](/authors/clickhouse)Mar 10, 2026 · 11 minutes read## Summary

div.w\-full \+ p,
span.relative \+ p {
 text\-align: center;
 font\-style: italic;
}

Critical Manufacturing uses ClickHouse to power real\-time analytics and operational intelligence, turning billions of shop\-floor events into sub\-second insights. By moving from SQL Server to ClickHouse Cloud, the team enabled fast Kafka\-based ingestion, real\-time dashboards, and scalable analytics with minimal overhead. ClickHouse now powers analytics, data storage, observability, and AI workloads, supported by optimizations like ELT, ReplacingMergeTree, denormalization, and TTL.

Manufacturing doesn't come with a pause button. When an ecommerce or SaaS dashboard lags, it's frustrating. When a factory dashboard lags, it can mean production sitting idle, defects slipping through inspections, or engineers losing precious time chasing the wrong root cause. Even a minute of downtime can cost thousands of dollars if it means teams don't have the accurate, real\-time data they need to make decisions on the factory floor.

That's the world [Critical Manufacturing](https://www.criticalmanufacturing.com/) operates in. The global, Portugal\-based company builds enterprise MES (Manufacturing Execution System) software for high\-tech manufacturers across semiconductors, electronics, medical devices, and industrial equipment. With more than 100 customers across dozens of countries and hundreds of installations worldwide, its platform supports 24/7 operations in factories where "real time" is the baseline.

"Our analytics capabilities directly impact customer productivity and efficiency," says lead software engineer Ricardo Magalhaes, who manages the company's IoT data platform. "We're constantly supporting events streaming from the shop floor."
