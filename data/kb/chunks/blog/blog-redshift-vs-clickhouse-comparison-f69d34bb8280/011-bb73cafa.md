---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Optimizing
topic: optimizing-analytical-workloads-comparing-redshift-vs-clickhouse-clickhouse
ch_version_introduced: '0.0005'
last_updated: '2026-11-30'
chunk_index: 11
total_chunks_in_doc: 33
---

is added to Redshift, you should run a [VACUUM](https://docs.aws.amazon.com/redshift/latest/dg/r_VACUUM_command.html) and [ANALYZE](https://docs.aws.amazon.com/redshift/latest/dg/r_ANALYZE.html) commands to re\-sort newly added data and update the statistics for the query planner \- otherwise, the unsorted space grows. No such process is required for ClickHouse.

Redshift supports a couple of convenience features for sorting keys. One is automatic sorting keys (using SORTKEY AUTO), which may be appropriate for getting started, but explicit sorting keys ensure the best performance and storage efficiency when the [sorting key is optimal](https://clickhouse.com/docs/en/guides/improving-query-performance/sparse-primary-indexes/sparse-primary-indexes-cardinality/). The other is the [`INTERLEAVED`](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_TABLE_NEW.html) sort key, which gives equal weight to a subset of columns in the sort key to improve performance when a query uses one or more secondary sort columns. ClickHouse supports explicit [projections](https://clickhouse.com/docs/en/sql-reference/statements/alter/projection/), which achieve the same end result with a slightly different setup.

Users should be aware that the “primary key” concept represents different things in ClickHouse and Redshift. In Redshift, the primary key resembles the traditional RDMS [concept](https://en.wikipedia.org/wiki/Primary_key) intended to enforce constraints. However, they are not strictly enforced in Redshift and instead act as hints for the [query planner](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-defining-constraints.html) and [data distribution among nodes](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html). In ClickHouse, the primary key denotes columns used to construct the [sparse primary index](https://clickhouse.com/docs/en/optimize/sparse-primary-indexes), used to ensure the data is ordered on disk, maximizing compression while avoiding pollution of the primary index and wasting memory.

### Example Table \#

In this example, we assume our data is only present in Redshift, and we are unfamiliar with the equivalent ClickHouse Ethereum schemas. The current schema for any Redshift table can be retrieved with the following query:

```
1SHOW TABLE <schema>.<table>
```
Copy command
For example, for the blocks table:
