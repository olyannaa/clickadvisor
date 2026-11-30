---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"The
topic: the-billion-docs-json-challenge-clickhouse-vs-mongodb-elasticsearch-and-more-clickhouse
ch_version_introduced: '11.0'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 21
---

- ClickHouse needs **two times less storage space** and is **ten times faster at aggregations** than `Elasticsearch`. ![JSON-Benchmarks.002.png](/_next/image?url=%2Fuploads%2FJSON_Benchmarks_002_b6533a4196.png&w=2048&q=75) - ClickHouse requires **five times less disk space and is nine thousand times faster** than `DuckDB` at analytical queries. ![JSON-Benchmarks.003.png](/_next/image?url=%2Fuploads%2FJSON_Benchmarks_003_c305e9705a.png&w=2048&q=75)

- ClickHouse uses **six times less disk space** and is **nine thousand** **times faster** than `PostgreSQL` for analytical queries.

![JSON-Benchmarks.004.png](/_next/image?url=%2Fuploads%2FJSON_Benchmarks_004_a3be78fbff.png&w=2048&q=75)

Last but not least, ClickHouse stores JSON documents **20% more compactly** than saving the same documents as `compressed files on disk`, even when using the same compression algorithm.

![JSON-Benchmarks.005.png](/_next/image?url=%2Fuploads%2FJSON_Benchmarks_005_a59ea54096.png&w=2048&q=75)

The rest of this blog will first describe our test JSON dataset and provide a brief overview of each benchmark candidate's JSON capabilities (please feel free to [skip](/blog/json-bench-clickhouse-vs-mongodb-elasticsearch-duckdb-postgresql#benchmark-setup) these if the technical details aren’t of interest). Then, we will explain the benchmark setup, queries, and methodology. Finally, we will present and analyze the [benchmark results](/blog/json-bench-clickhouse-vs-mongodb-elasticsearch-duckdb-postgresql#benchmark-results).

## The JSON dataset \- a billion Bluesky events \#

Our test JSON dataset consists of a scraped event stream from the [Bluesky](https://bsky.social/about) social media platform. In another post, we detailed [how we retrieved the data](https://clickhouse.com/blog/building-a-medallion-architecture-for-bluesky-json-data-with-clickhouse#reading-bluesky-data) using the Bluesky API. The data is naturally formatted as JSON documents, with each document [representing](https://clickhouse.com/blog/building-a-medallion-architecture-for-bluesky-json-data-with-clickhouse#sampling-the-data) a specific [Bluesky event](https://github.com/bluesky-social/jetstream?tab=readme-ov-file#example-events) (e.g., `post`, `like`, `repost`, etc.).

The benchmark loads the following 8 Bluesky event datasets (① to ⑧ in the diagram below) into each benchmark candidate:
![](/_next/image?url=%2Fuploads%2FJSON_Benchmarks_006_028b4d7bcb.png&w=2048&q=75)

## Evaluated systems \#

This section provides an overview of the benchmarked systems' JSON capabilities, data compression techniques, and query acceleration features (such as indexes and caches). Understanding these technical details helps clarify how each system was configured to ensure a fair and accurate comparison in our benchmark.

> You can [skip](/blog/json-bench-clickhouse-vs-mongodb-elasticsearch-duckdb-postgresql#benchmark-setup) this section if you’re not interested in these details.

### ClickHouse \#

ClickHouse is a columnar analytical database. In this post, we’re benchmarking it against other candidates to highlight its outstanding capabilities in handling JSON data.

#### JSON support \#

We recently [built](https://clickhouse.com/blog/a-new-powerful-json-data-type-for-clickhouse) a new powerful JSON data type for ClickHouse with true column\-oriented storage, support for dynamically changing data structures [without](https://clickhouse.com/blog/a-new-powerful-json-data-type-for-clickhouse#challenge-2-dynamically-changing-data-without-type-unification) type unification and the ability to query individual JSON paths really fast.

#### JSON storage \#
