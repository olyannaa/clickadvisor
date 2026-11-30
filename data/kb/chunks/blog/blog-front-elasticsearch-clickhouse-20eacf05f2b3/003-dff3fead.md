---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Why
topic: why-front-migrated-from-elasticsearch-to-clickhouse-for-pixel-perfect-analytics-at-scale-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 6
---

growing product roadmap and a shift upmarket bringing larger and more demanding customers, the analytics team knew they needed a new solution that could scale with their data and engineering resources. ## Why they chose ClickHouse Cloud \#

Deciding on a new database didn’t take long. Front needed something built for [aggregating columnar data at scale](https://clickhouse.com/docs/faq/general/columnar-database), and ClickHouse Cloud was the obvious fit. “We decided on ClickHouse because it was literally the tool we needed,” Louis says.

[SQL compatibility](https://clickhouse.com/docs/sql-reference) was a big part of the draw. After years of wrestling with Painless, they loved the prospect of a query language that any developer could read and write. “I’m personally a fan of SQL,” Louis says. “It’s easy to read, easy to learn, and leads to very good performance.”

Another factor was the open\-source nature of ClickHouse. “The first thing I did was clone the repository on my computer,” Louis says. “When I have questions, I just go to the repository. I can’t say that about all solutions. ClickHouse is outstanding in that realm of analytics tools.”

## A slow, steady, and seamless migration \#

Rather than cutting over all at once, Front’s migration strategy was to run ClickHouse in parallel with Elasticsearch, inserting every new event into both systems simultaneously and comparing outputs metric by metric. “We don’t want any discrepancies,” Louis says. “Zero is our target.”

The primary architectural shift was in how Front builds metrics. In ClickHouse each of the roughly 70 metrics exposed to customers is defined once via a single framework that specifies what it measures, which events it counts, and what filters apply. A layer of generators then handles every visualization automatically. “Everything is self\-contained,” Louis says. “You specify the filters you want and the framework does the rest.”

Underpinning this is a custom\-built ClickHouse query builder, which Louis describes as essentially an abstract syntax tree that assembles optimized SQL from modular components. “You can just create your own filter and push it to the [WHERE clause](https://clickhouse.com/docs/sql-reference/statements/select/where), and it will automatically make the query performant across various visualizations,” he says. “With Elasticsearch, we couldn’t do something like that. With ClickHouse, it’s kind of a given.”
