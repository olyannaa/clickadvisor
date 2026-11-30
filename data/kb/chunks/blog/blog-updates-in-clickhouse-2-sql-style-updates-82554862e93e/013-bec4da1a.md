---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-we-built-fast-updates-for-the-clickhouse-column-store-part-2-sql-style-updates-clickhouse
ch_version_introduced: '0.2'
last_updated: '2026-11-30'
chunk_index: 13
total_chunks_in_doc: 16
---

memory, but in the future, ClickHouse may support a `full merge join` that isn’t memory\-bound, though that’s not yet implemented. Thankfully, this rarely happens in practice, since the source data parts usually live long enough for fast patching.

Now that we’ve seen how ClickHouse handles UPDATEs, even during merges, let’s talk about how DELETEs have gotten just as efficient.

## Lightweight deletes are now even lighter \#

In [Stage 1\.5](/blog/updates-in-clickhouse-2-sql-style-updates#stage-15-lightweight-deletes-still-mutations-but-faster), **lightweight DELETEs** already gave us a win: they rewrote only the `_row_exists` deletion mask via an ALTER UPDATE, avoiding full\-row rewrites.

But we can go even lighter.

When [`lightweight_delete_mode`](https://clickhouse.com/docs/operations/settings/settings#lightweight_delete_mode) \= `lightweight_update`, DELETEs aren’t ALTERs at all. ClickHouse simply creates a patch part that sets `_row_exists = 0` for the deleted rows. The rows are then dropped during the next background merge.

The diagram below reuses the same example from Stage 1\.5: we delete the mouse item from the original order. (*Unused system columns like \_block\_number, \_block\_offset, etc. are omitted for clarity.*)

![Blog-updates Part 2.008.png](/_next/image?url=%2Fuploads%2FBlog_updates_Part_2_008_1825514794.png&w=2048&q=75)

① The initial part contains two rows.

② A patch part sets `_row_exists = 0` for the deleted row (the mouse).

③ During the next merge, that row disappears.

ClickHouse applies the patch instantly. Until the merge happens, queries simply ignore rows where `_row_exists = 0`. This is the heart of **patch\-on\-read query execution**.

## How patch\-on\-read works \#

ClickHouse doesn’t wait to materialize patch parts before returning updated results. Instead:

> Patch parts are applied automatically and on the fly in memory during query execution, [like an implicit FINAL](https://clickhouse.com/blog/updates-in-clickhouse-1-purpose-built-engines#getting-up-to-date-results-with-final).

**This patch\-on\-read mechanism is designed to minimize performance impact.**

Usually, the data selected for a query (after [index analysis](https://clickhouse.com/docs/primary-indexes)) is located in several **data ranges** (consecutive blocks of rows) in several data parts. These ranges are dynamically spread by the [query engine](https://clickhouse.com/docs/academic_overview#4-query-processing-layer) across ① separate and **parallel stream stages** (data streams) and then processed by ② **[parallel processing lanes](https://clickhouse.com/docs/optimize/query-parallelism#distributing-work-across-processing-lanes)** that filter, aggregate, sort, and limit the data into its final result:

![Blog-updates Part 2.009.png](/_next/image?url=%2Fuploads%2FBlog_updates_Part_2_009_bfefb2e8c3.png&w=2048&q=75)

Not\-yet\-merged patch parts are ③ matched and **applied independently for each data range** in each data stream, ensuring that updates are applied correctly without disrupting parallelism.

*(If needed, you can fully materialize all accumulated not\-yet\-merged changes with `ALTER TABLE … APPLY PATCHES`, but that’s optional.)*
