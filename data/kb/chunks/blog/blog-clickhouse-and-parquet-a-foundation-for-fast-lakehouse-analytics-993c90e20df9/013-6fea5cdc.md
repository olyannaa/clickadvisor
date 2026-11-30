---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-and-parquet-a-foundation-for-fast-lakehouse-analytics-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 13
total_chunks_in_doc: 17
---

reduction optimizations translate into real\-world performance on representative analytical queries. We’ll start by looking at how a single representative ClickBench query performs, then zoom out to the full results across all 43 queries. #### Apples vs. oranges \#

For comparison, we also tested query performance on the same hardware using a native MergeTree table, with the query engine running in server mode.

> We’re aware that comparing Parquet to MergeTree isn’t entirely apples to apples. Parquet is a general\-purpose *file format*, while MergeTree is a purpose\-built *table engine* with deep integration and years of performance tuning. We don’t expect Parquet to outperform MergeTree.

A more direct comparison would be MergeTree vs. open table formats like Iceberg or Delta Lake, which build additional metadata and potentially indexing layers on top of Parquet. But that’s a topic for future posts. Here, we’re focusing on the foundations, how well ClickHouse queries Parquet files directly, and where performance stands today. As we continue investing in these Lakehouse foundations and aim for market\-leading performance, the gap will only keep closing.

#### Query 41: Runtime, parallelism, and I/O \#

The chart below compares 8 selected input formats by cold and hot runtime, number of concurrent processing threads (tracked via `peak_threads_usage` field in the query log), and, most importantly, the amount of data processed to run [ClickBench query 41](https://github.com/ClickHouse/ClickBench/blob/a5a02f0da97461506ac78aa5cea257362690c10a/clickhouse/queries.sql#L41) directly on file\-based data.

Query 41 is a typical analytical workload that filters, aggregates, sorts, and applies a LIMIT. For all formats, the dataset was stored pre\-sorted and ZSTD\-compressed on disk.

As a baseline—though it’s [apples vs. oranges](/blog/clickhouse-and-parquet-a-foundation-for-fast-lakehouse-analytics#apples-vs-oranges)—we also include results for the same query run on a native MergeTree table with the same pre\-sorted, ZSTD\-compressed layout:

![Blog-FormatsReads.013.png](/_next/image?url=%2Fuploads%2FBlog_Formats_Reads_013_83c1f3d7c3.png&w=2048&q=75)

The chart’s main focus is on how much of the total data the query engine had to process to execute the query. The entries in the chart are sorted by cold runtime (fastest first), and three key observations stand out:
