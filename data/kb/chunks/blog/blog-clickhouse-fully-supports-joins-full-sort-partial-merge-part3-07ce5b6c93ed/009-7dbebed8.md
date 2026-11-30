---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-joins-under-the-hood-full-sorting-merge-join-partial-merge-join-mergingsortedtransform-clickhouse
ch_version_introduced: '11.559'
last_updated: '2026-11-30'
chunk_index: 9
total_chunks_in_doc: 27
---

default value is 163,840 rows. And 1 million rows / 163,840 rows \= 6 threads. For the `roles` table with 100 million rows, the result would be 610 threads, which is above our configured maximum of 30 threads.

Additionally, we see entries for the MergeSortingTransform pipeline stage (whose name is simplified to 'spill' in the diagrams above), indicating that data (of sorted blocks) is spilled to temporary storage on disk. Entries for the MergingSortedTransform stage ('merge sort' in the diagrams above) summarize the merge sorting of the sorted blocks after they were read from temporary storage.

A final MergeJoinAlgorithm entry summarizes the join processing: the 1 million rows from the left table were streamed block\-wise (by 6 parallel streams) in the form of 16 blocks (with \~62500 rows per block \- close to the [default block size](https://clickhouse.com/docs/en/operations/settings/settings#setting-max_block_size)). The 100 million rows from the right table were streamed block\-wise (by 30 parallel streams) in the form of 1529 blocks (with \~65400 rows per block). During stream processing a maximum of 3 blocks with ​​rows that had the same join key were in memory at the same time during the `merge join` stage. A [cartesian product](https://en.wikipedia.org/wiki/Cartesian_product) of these rows is required for the [ALL strictness](https://clickhouse.com/docs/en/operations/settings/settings#settings-join_default_strictness) of the INNER join from our example query. This is done in memory.

Next we get trace logs for the query run without the lowered threshold for external sorting:
