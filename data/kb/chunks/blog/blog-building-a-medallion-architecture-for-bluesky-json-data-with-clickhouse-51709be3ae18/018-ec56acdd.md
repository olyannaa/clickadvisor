---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-a-medallion-architecture-for-bluesky-data-with-clickhouse-clickhouse
ch_version_introduced: '1.48'
last_updated: '2026-11-30'
chunk_index: 18
total_chunks_in_doc: 22
---

is shown below: ``` 1CREATE TABLE bluesky.bluesky 2( 3 `data` JSON(SKIP `commit.record.reply.root.record`, SKIP `commit.record.value.value`), 4 `kind` LowCardinality(String), 5 `bluesky_ts` DateTime64(6), 6 `_rmt_partition_id` LowCardinality(String) 7) 8ENGINE = MergeTree 9PARTITION BY toStartOfInterval(bluesky_ts, toIntervalMonth(1)) 10ORDER BY (kind, bluesky_ts) ``` Copy command

With data fully de\-duplicated prior to its insertion, we can use a standard MergeTree. Our ordering key here is chosen exclusively on the access patterns of our consumers and to optimize for compression. Our table here is partitioned by month, principally for data management, and since we expect most queries to read the most recent data.

Note that while we still exploit the JSON type a this tier, we could perform more transformations on the data in the earlier refreshable materialized view e.g. extracting commonly queried columns to the root, or using ALIAS columns, to simplify query syntax.

### Materialized views for common queries \#

This gold layer should be entirely optimized for querying by downstream applications and consumers. While our ordering key aims to facilitate this, not all access patterns will be the same. Until now the most common application for incremental materialized views has been to perform filtering and data insertion between layers. However, our earlier use of a view to compute the next partition, hinted out how else we might optimize other queries.

[![](/_next/image?url=%2Fuploads%2FMedallion_with_Bluesky_10_412cff2857.png&w=2048&q=75)](/uploads/Medallion_with_Bluesky_10_412cff2857.png)

As well as allowing filtering and sending subsets of data to a target table with different ordering keys (optimized for other access patterns), materialized views can be used to precompute aggregates at insert time when rows are added to the gold table. These aggregations results will be a smaller representation of the original data (a partial sketch in the case of aggregations). As well as ensuring the resulting query for reading the results from the target table is simple, it ensures query times are faster than if the same computation was performed on the original data, shifting computation (and thus query latency) from query time to insert time. A full guide on materialized views can be found [here](https://clickhouse.com/docs/en/materialized-view).

As an example, consider our earlier query, which computes the most common types of commit events:
