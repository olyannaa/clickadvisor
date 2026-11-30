---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-25-12-clickhouse
ch_version_introduced: '25.12'
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 14
---

known. In ClickHouse 25\.12, lazy reading itself became significantly faster. The underlying execution model was redesigned, allowing lazy reading to scale efficiently to **much larger LIMIT values** and unlock additional performance gains. ### Lazy reading before 25\.12 \#

When lazy reading was first introduced, it intentionally shipped with a conservative default.

The execution model worked as follows:

1. ClickHouse first read only the columns needed for sorting.
2. After the Top\-N rows were identified, it fetched the remaining selected columns **row by row**.

This meant that if a query returned **N rows** and selected **M non\-ordering columns**, ClickHouse performed roughly **N × M individual column reads**.

While this avoided reading unnecessary data, it also resulted in many small, scattered reads. For larger LIMIT values, the overhead of these per\-row lookups could outweigh the benefits of deferred I/O.

For that reason, the [original lazy materialization blog post](https://clickhouse.com/blog/clickhouse-gets-lazier-and-faster-introducing-lazy-materialization) noted:

> Note: Lazy materialization is applied automatically for LIMIT N queries, but only up to a N threshold. This is controlled by the query\_plan\_max\_limit\_for\_lazy\_materialization setting (**default: 10**).

### What changed in 25\.12 \#

In ClickHouse 25\.12, lazy reading switches to a **join\-style execution model**, benefiting from the same vectorized, parallel execution model as ”normal” joins, making it efficient even for large LIMIT values.

Conceptually, the pipeline now looks like this:

1. Read the ORDER BY columns and determine the Top\-N rows (unchanged).
2. Materialize a compact set of row identifiers.
3. Perform **a single batched lookup that joins those row identifiers back to the base table**.

The default value of [query\_plan\_max\_limit\_for\_lazy\_materialization](https://clickhouse.com/docs/operations/settings/settings#query_plan_max_limit_for_lazy_materialization) is now **10,000**. This limit exists because lazy reading still requires a sort of the lazily materialized columns, which can become noticeable at very large LIMIT values.

Lazy reading continues to work well with [read\-in\-order execution](https://clickhouse.com/blog/clickhouse-faster-queries-with-projections-and-primary-indexes#utilize-indexes-for-preventing-resorting-and-enabling-short-circuiting), which typically uses less memory than full sorting.

### Demonstration \#

We illustrate the effect using the same [anonymized web analytics dataset](https://clickhouse.com/docs/getting-started/example-datasets/metrica) as in the previous section. The data was [loaded](https://pastila.nl/?00239aa4/4acd8d1e7c548d73fb3681859739d0f4#Ho1IpeLvb21ELTi9hfr8rw==GCM) on an AWS m6i.8xlarge instance (32 cores, 128 GB RAM) backed by a gp3 EBS volume.

To stress lazy reading, we use a Top\-N query with a **large LIMIT of 100,000 rows**.

For this experiment, we explicitly disable the lazy\-materialization limit by setting [query\_plan\_max\_limit\_for\_lazy\_materialization](https://clickhouse.com/docs/operations/settings/settings#query_plan_max_limit_for_lazy_materialization) to `0`, allowing lazy reading to apply without restriction.
