---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-26-7-clickhouse
ch_version_introduced: '26.7'
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 24
---

JOIN section above, we saw ClickHouse automatically place the smaller input on the right \- the build side \- of a two\-table parallel hash join. ClickHouse has also supported automatic reordering across larger join graphs for some time.

As described in more detail [here](https://clickhouse.com/blog/clickhouse-fast-joins#statistics-based-join-reordering), ClickHouse uses column statistics to estimate the sizes of intermediate results and select a good join tree. Until now, it could use exhaustive `dpsize` search for smaller join graphs or the faster `greedy` algorithm for larger ones.

26\.7 adds a third option: `dpsub`, which uses dynamic programming over table subsets:

```
SET query_plan_optimize_join_order_algorithm = 'dpsub';
```
Copy command

`dpsub` considers all valid join orders and selects the lowest\-cost plan, with lower optimization overhead than `dpsize`. It also supports non\-inner joins.

Algorithms can be chained to provide a fallback:

```
SET query_plan_optimize_join_order_algorithm = 'dpsub,greedy';
```
Copy command

ClickHouse tries them in order and falls back when an algorithm cannot handle the query.

## Faster vector search with QBit \#

Vector search finds semantically similar items \- such as related documents, products, or images \- by comparing their embeddings: high\-dimensional numerical representations of the underlying data.

ClickHouse 26\.7 introduces several improvements for searching these vectors more efficiently: `Int8` support for `QBit`, strided storage for reading fewer dimensions, randomized Hadamard rotations for better quantization, and quantization codecs for fast two\-stage searches. We explore each of them below.

The best way to understand these improvements is to see them in action. Alexey Milovidov built [embeddings.info](https://embeddings.info/), an interactive, ClickHouse\-powered explorer of millions of image embeddings.

![623612659-58de543d-aa71-41f5-872a-5d8202c5e420.png](/_next/image?url=%2Fuploads%2F623612659_58de543d_aa71_41f5_872a_5d8202c5e420_400b7737c7.png&w=2048&q=75)

Select an image to find its nearest neighbors, then change the embedding model, numerical representation, rotation, bit precision, or number of dimensions and observe the effect on search speed and quality. The complete implementation and data pipelines are available in the [ClickHouse/embeddings repository](https://github.com/ClickHouse/embeddings).

First, a quick `QBit` refresher. [Introduced](https://clickhouse.com/blog/clickhouse-release-25-10#qbit-data-type) in ClickHouse 25\.10 and [production\-ready](https://clickhouse.com/blog/clickhouse-release-26-02#user-content-production-ready-text-index-and-qbit-data-type) since 26\.2, `QBit` is a data type [designed](https://clickhouse.com/blog/qbit-vector-search) for storing vector embeddings:

```
CREATE TABLE vectors
(
    id UInt64,
    name String,
    vec QBit(BFloat16, 1536),
    ...
)
ORDER BY (...);
```
Copy command

Here, `QBit(BFloat16, 1536)` stores a 1,536\-dimensional embedding whose coordinates use the `BFloat16` type.
