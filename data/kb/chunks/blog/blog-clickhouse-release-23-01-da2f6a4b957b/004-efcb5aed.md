---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-23-1-clickhouse
ch_version_introduced: '23.1'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 7
---

Parts: 1/1 │ 21│ Granules: 4150/4150 │ 22│ Skip │ 23│ Name: inv_idx │ 24│ Description: inverted GRANULARITY 1 │ 25│ Parts: 1/1 │ 26│ Granules: 4150/4150 │ 27└──────────────────────────────────────────────────────────────┘ ``` Copy command Some limitations (it's experimental, after all):

- We don't store positions of terms with our postings, preventing phrase matching or the optimization of functions such as [multisearchallpositions](https://clickhouse.com/docs/en/sql-reference/functions/string-search-functions/#multisearchallpositions).
- We have no relevancy calculation \- for this, we would need to persist term statistics, considered out of scope for the initial iteration. Currently the index is purely used to speed up matches.
- Text is either tokenized by splitting on whitespace OR via a [configurable n\-gram size](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/invertedindexes/) if you need substring matching. Text processing is not configurable, and thus this feature isn't comparable to natural language engines such as Lucene.

In summary, if you need to accelerate simple token matching, this is for you. "What about logging data?" you say, maybe? We'll discuss in a follow\-up post as part of our Observability series.

If you need relevancy features and more nuanced text matching e.g. e\-commerce, maybe don't replace your search engine quite yet.... but stay tuned; we expect to see improvements in this feature over the coming releases and things move fast in ClickHouse :)

We expect many of you will have questions as to how this feature has been implemented. Expect a follow\-up blog very soon on the internals.

## Parametized Views \- Smita Kulkarni \#

Anyone who writes a lot of SQL learns to appreciate views quickly. They allow users to abstract away complex queries and expose them with table syntax \- allowing further more complex queries to be constructed from component parts without being overwhelmed with pages of SQL.
Until now, users could only create static views. With the 23\.1 release of ClickHouse, we can create dynamic views based on parameters passed at query time.

Suppose we want a view for searching a Stack Overflow dataset. This dataset is available \[<https://archive.org/details/stackexchange>] and [described as a post](https://meta.stackexchange.com/questions/2677/database-schema-documentation-for-the-public-data-dump-and-sede).

Our example below is static and limited to searching for `ClickHouse` posts.
