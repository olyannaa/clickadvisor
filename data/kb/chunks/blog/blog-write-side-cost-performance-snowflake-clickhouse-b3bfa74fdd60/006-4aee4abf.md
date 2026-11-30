---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Agentic
topic: agentic-analytics-starts-with-query-ready-data-the-write-side-cost-of-snowflake-vs-clickhouse-clickhouse
ch_version_introduced: '17.47'
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 18
---

a world of continuous ingest, how a warehouse organizes data after it is written determines how efficiently it scales. We now examine how Snowflake and ClickHouse create and maintain that locality under continuous ingest. ### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-1316-get-started-today-sign-up&utm_blogctaid=1316)## Two ways to obtain query\-ready data \#

The key difference is when locality is created: after data is written, or while it is being written.

### Snowflake: clustering after ingest \#

Snowflake’s prunable data chunk is the [micro\-partition](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions#what-are-micro-partitions), an immutable compressed columnar unit.

Each micro\-partition typically stores [\~50–500 MB of data](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions#benefits-of-micro-partitioning) (before compression) and includes per\-column min/max statistics used for pruning.

Each INSERT creates a new micro\-partition.

Data is written in **arrival order**, as illustrated below with three example inserts:

Loading video...*(In the animation above, for clarity, we show the min..max values only for the `Day` column, but they are created for all columns.)*

Data is not automatically sorted.

Under continuous ingest, the absence of sorted locality becomes costly.

Every insert produces another independently written micro\-partition. Over time, value ranges overlap across partitions. When filtering on a column like `Day`, many partitions contain mixed values, and therefore cannot be skipped:

Loading video...Because the Day ranges overlap across partitions, pruning via min/max metadata is ineffective for this predicate.

A note on pre\-sorting in Snowflake (click to expand)

Pre\-sorting input data may reduce value\-range overlap within a single insert batch.  

 However, each INSERT still creates independent micro\-partitions.  

 Over time, ranges across partitions will overlap again.
 

To establish sorted locality, Snowflake provides **clustering**.

When a [clustering key](https://docs.snowflake.com/en/user-guide/tables-clustering-keys) is defined (the `Day` column in our example), Snowflake [rewrites](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions) existing micro\-partitions in the background, replacing them with newly organized ones that group similar key values together. This tightens min/max ranges and enables effective pruning:

Loading video...After clustering, micro\-partitions contain narrower value ranges, and non\-matching partitions can be skipped entirely:

Loading video...  

> In Snowflake, sorted locality is not created at write time. It is established later by rewriting data after ingestion.

Under continuous ingest, clustering must run continuously to re\-establish sorted locality.

What about observability data, where events arrive in timestamp order? (click to expand)
