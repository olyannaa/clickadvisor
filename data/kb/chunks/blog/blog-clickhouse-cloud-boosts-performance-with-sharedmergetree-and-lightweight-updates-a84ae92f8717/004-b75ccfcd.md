---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-cloud-boosts-performance-with-sharedmergetree-and-lightweight-updates-clickhouse
ch_version_introduced: '1.2'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 20
---

copies of data on a small number of replica servers. Whereas ClickHouse Cloud requires an engine with support for a high amount of servers on top of shared object storage. ### Explicit data replication is not required \#

We briefly explain the replication mechanism of the ReplicatedMergeTree table engine. This engine uses [ClickHouse Keeper](https://clickhouse.com/docs/en/guides/sre/keeper/clickhouse-keeper) (also referred to as “Keeper”) as a coordination system for data replication via a [replication log](https://youtu.be/vBjCJtw_Ei0?t=1150). Keeper acts as a central store for replication\-specific metadata and table schemas and as a [consensus](https://en.wikipedia.org/wiki/Consensus_(computer_science)) system for distributed operations. Keeper ensures sequential block numbers are assigned in order for part names. Assignment of [merges](https://clickhouse.com/blog/asynchronous-data-inserts-in-clickhouse#data-needs-to-be-batched-for-optimal-performance) and [mutations](https://clickhouse.com/docs/en/sql-reference/statements/alter#mutations) to specific replica servers is made with the consensus mechanisms that Keeper provides.

The following diagram sketches a shared\-nothing ClickHouse cluster with 3 replica servers and shows the data replication mechanism of the ReplicatedMergeTree table engine:
![smt_03.png](/_next/image?url=%2Fuploads%2Fsmt_03_21a5b48f65.png&w=2048&q=75)
When ① server\-1 receives an insert query, then ② server\-1 creates a new data [part](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree#mergetree-data-storage) with the query's data on its local disk. ③ Via the replication log, the other servers (server\-2, server\-3\) are informed that a new part exists on server\-1\. At ④, the other servers independently download (“fetch”) the part from server\-1 to their own local filesystem. After creating or receiving parts, all three servers also update their own metadata describing their set of parts in Keeper.

Note that we only showed how a newly created part is replicated. Part merges (and mutations) are replicated in a similar way. If one server decides to merge a set of parts, then the other servers will automatically execute the same merge operation on their local part copies (or just [download](https://clickhouse.com/docs/en/operations/settings/merge-tree-settings#always_fetch_merged_part) the merged part).

In case of a complete loss of local storage or when new replicas are added, the ReplicatedMergeTree clones data from an existing replica.

ClickHouse Cloud uses durable shared object storage for data availability and doesn’t need the explicit data replication of the ReplicatedMergeTree.

### Sharding for cluster scaling is not needed \#
