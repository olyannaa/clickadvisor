---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-newsletter-october-2022-a-cloud-has-arrived-clickhouse
ch_version_introduced: '3.776'
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 6
---

grabbing a beverage, and talking about ClickHouse? Let us know! - **Where?** Las Vegas, NV - **When?** November 29 \- December 3, 2022 ## ClickHouse v22\.9 \# Our first autumn release this year, with some neat new features:

1. [Vector search (ANN)](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/annindexes) ClickHouse has a new index type `annoy`. It implements a search index for Approximate Nearest Neighbor (ANN) search to quickly find the nearest neighbor in multidimensional space (vector search). This is an experimental feature.
2. [KeeperMap table engine](https://github.com/ClickHouse/ClickHouse/pull/39976) A new table engine `KeeperMap` allows storing small amounts of key\-value data in ClickHouse Keeper or ZooKeeper. This is an experimental feature.
3. [Automatically select quorum](https://clickhouse.com/docs/en/operations/settings/settings/#settings-insert_quorum) You can now set `insert_quorum = auto` to have ClickHouse automatically select a majority of replicas to write an insert to before reporting back success to the client. Note: Using insert\_quorum will make inserts take longer.
4. [Readonly users can now change settings](https://clickhouse.com/docs/en/operations/settings/constraints-on-settings/) It can be useful to allow read\-only users to change certain settings, the number of threads or table filters, for example. The setting `changeable_in_readonly` allows you to do just that.
5. [INTERSECT DISTINCT and EXCEPT DISTINCT](https://github.com/ClickHouse/ClickHouse/pull/40792) When combining results from two queries, it’s now possible to remove duplicate rows when using INTERSECT (which returns only rows present in both queries) and EXCEPT (which returns only rows present in the first but not the second query).
6. [Official Node.js client](https://github.com/clickhouse/clickhouse-js) ClickHouse now has an official Node.js client written in Typescript. It supports both reading and writing data over HTTP(S). Give it a try!

Take a look at the [release webinar slides](https://presentations.clickhouse.com/release_22.9/), the [recording](https://youtu.be/rK2BsaaaOCA) and please upgrade unless you want to stay on a Long Term Support (LTS) release.

## Query of the Month: More threads are not always better \#

Many people, after they have used ClickHouse for a bit, will discover the magic of threads. Maybe loading data takes longer than you’d like or perhaps a query is slower than your boss wants it to be. So you do some googling and in an answer to an old StackOverflow question you read about [max\_threads](https://clickhouse.com/docs/en/operations/settings/settings/#settings-max_threads) and how it can be used to speed everything up.

And yet, as so often in life and technology, it’s not that simple!
