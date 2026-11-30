---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Announcing
topic: announcing-general-availability-of-clickhouse-full-text-search-clickhouse
ch_version_introduced: '0.01'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 10
---

``` Copy command > Note that we use the [`hasTokenCaseInsensitive`](https://clickhouse.com/docs/sql-reference/functions/string-search-functions#hasTokenCaseInsensitive) function to achieve case\-insensitive matching. Next, we can enable the Bloom filter index while keeping the text index disabled. This improves performance with about 80% of granules pruned.

```
1SELECT
2    toStartOfMonth(created_at) AS month,
3    count() AS count
4FROM github.github_events
5WHERE hasAny(tokens(lower(body)), ['clickhouse'])
6GROUP BY month
7ORDER BY month ASC
8SETTINGS enable_full_text_index = 0, use_skip_indexes = 1, use_query_condition_cache = 0;
```
Copy command

```
1119 rows in set. Elapsed: 143.293 sec. Processed 2.16 billion rows, 729.00 GB (15.05 million rows/s., 5.09 GB/s.)
```
Copy command

> Currently, in order for the Bloom Filter index to be used, the expression has to match that used in the index specification i.e. `tokens(lower(body)`.

The overhead of the bloom filter here is surprising. Although the amount of data scanned is significantly lower, the performance improvement is not as dramatic. Although we could improve this, it requires tuning to get good results:

Finally, we enable the Full\-text Search index. Now, ClickHouse can use the inverted index to identify matching rows efficiently, dramatically reducing the amount of data that needs to be read:

```
1SELECT
2    toStartOfMonth(created_at) AS month,
3    count() AS count
4FROM github.github_events
5WHERE hasToken(body, 'ClickHouse')
6GROUP BY month
7ORDER BY month ASC
8SETTINGS use_query_condition_cache = 0;
```
Copy command

```
1119 rows in set. Elapsed: 0.422 sec. Processed 334.92 million rows, 1.36 GB (794.41 million rows/s., 3.23 GB/s.)
```
Copy command
In this case, the query is both simpler and substantially faster: we can write a natural predicate and let the index handle tokenization and preprocessing. The result is a dramatic reduction in scanned granules and a step\-change in query latency, turning what was previously a heavy scan into something that feels interactive even at multi\-billion\-row scale.

For more details on the query syntax supported for matching, as well as the preprocessors and tokenizers, see [the documentation](https://clickhouse.com/docs/engines/table-engines/mergetree-family/textindexes).

## How much faster is Full\-text Search? \#

As shown above, the performance gains from Full\-text Search can be dramatic. While the example focused on a single term over a single dataset, and individual results will vary by workload, we consistently see meaningful improvements. For most real\-world search queries, users can expect 7 to 10x faster performance for cold queries and even more for hot.
