---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Choosing
topic: choosing-the-right-join-algorithm-clickhouse
ch_version_introduced: '23.5'
last_updated: '2026-11-30'
chunk_index: 9
total_chunks_in_doc: 11
---

table [doesn’t](https://pastebin.com/G6XDueBR) match the join key sorting order. Generally, we can see that explicitly sorting the tables prior to identifying join matches is more expensive regarding execution time than just building hash tables from one of the tables.

However, keep in mind that we only benchmarked joins over one particular imdb dataset. Based on the volume of data, the data types and the value distribution of the join key columns, there can be scenarios where the sorting of data blocks is faster than building hash tables. For an example, see the following chart.

### IMDB X\-Large join runs \#

The following chart summarizes the query runs when the joined tables stem from the [imdb\_xlarge](/blog/clickhouse-fully-supports-joins-how-to-choose-the-right-algorithm-part5#imdb-x-large-tables) database:
![imdb_xlarge.png](/_next/image?url=%2Fuploads%2Fimdb_xlarge_f43011336d.png&w=2048&q=75)

Like in the previous chart, the parallel hash join run ① is the fastest but also uses the most memory. Unlike in the previous chart, when joining the two larger tables from the `imdb_xlarge` database, the full sorting merge runs ②, ③, and ④ are faster than the `hash` join run ⑤ while using less peak main memory. As mentioned earlier, the creation of the in\-memory hash table from the right\-hand side table of the hash join is single\-threaded and can apparently become a bottleneck if the right\-hand side table is very large.

When the memory usage of the `grace hash` run in ⑥ with 8 buckets was approximately aligned with the full sorting merge run in ④ with external sorting, then, like in the previous chart, the grace hash was slower than the full sorting merge for joining our two example tables. With the memory usage approximately aligned in run ⑧, with 64 buckets, to the memory usage of the partial merge runs (see ⑦ and ⑨), then this time, in contrast to the previous chart, the partial merge join is faster than the grace hash join. For our example right\-hand side table with 1 billion rows, the building and spilling of sorted blocks and the min\-max index based scanning (partial\_merge) is faster than the building and spilling and scanning of 64 hash tables (grace\_hash with 64 buckets). The partial merge also benefits from the fact that the left table is sorted by the joining key, which enables efficient min\-max index based scanning of the sorted blocks of our very large right table.
