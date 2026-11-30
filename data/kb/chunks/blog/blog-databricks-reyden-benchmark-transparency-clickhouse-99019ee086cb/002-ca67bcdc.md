---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Benchmarks
topic: benchmarks-and-obscurantism-a-red-line-that-should-not-be-crossed-clickhouse
ch_version_introduced: '0.05'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 8
---

We strongly believe that benchmarking products in a transparent and reproducible manner is key to providing quality information to end users, and that it fosters a fair and transparent competitive landscape that ultimately pushes different technologies to innovate.

That said, comparing two software products is not a trivial task, especially when no one is equally expert in all systems evaluated. Each product has its own architecture, configuration model, optimizations, and tradeoffs, which means even the best good\-faith benchmark *can* miss something important. That is why we believe benchmarks should be open, transparent, and reproducible. At the very least, this provides a common baseline that can start a conversation and highlight the nuances between systems. If experts in one of the systems see a configuration issue in the benchmark, they should be able to point it out, and the benchmark should be easy to update and rerun. That is what happened recently with Snowflake: after [our initial benchmark results](https://clickhouse.com/blog/write-side-cost-performance-snowflake-clickhouse), [Snowflake shared feedback](https://www.snowflake.com/en/blog/engineering/efficient-snowflake-ingestion-query-ready/). We incorporated their feedback, updated the setup based on all of their suggestions, and [we reran the comparison](https://clickhouse.com/blog/real-time-analytics-cost-performance-snowflake-vs-clickhouse). It's then up to the consumer of the benchmark to decide, based on the data and methodology, what matters most to them and what insights they want to extract.

> To be useful, benchmarks need to be reproducible and run with a clear methodology. If they aren't, we slowly fall into deception and [obscurantism](https://en.wikipedia.org/wiki/Obscurantism) — or, as some like to call it, "benchmarketing."

## The Databricks Reyden benchmark \#

I wanted to write about benchmark transparency because I just got back from San Francisco, where I attended the Databricks Data and AI Summit — the conference where Databricks showcases its new product announcements. The one that piqued my interest the most was the Reyden announcement. If you haven't watched it, the tl;dr is that Databricks developed a new compute group that aims to address low\-latency query workloads. ClickHouse was highlighted and referenced a few times during the keynote.

![unnamed.png](/_next/image?url=%2Fuploads%2Funnamed_70ab69925d.png&w=2048&q=75)

This is great news for the real\-time analytics space: it means more people will be working on the problem, and we might see more innovation. But as I watched the keynote, one particular benchmark caught my eye.

![unnamed (1).png](/_next/image?url=%2Fuploads%2Funnamed_1_f49bd032dd.png&w=1920&q=75)
