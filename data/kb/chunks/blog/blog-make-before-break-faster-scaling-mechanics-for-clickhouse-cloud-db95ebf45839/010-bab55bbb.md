---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Make
topic: make-before-break-faster-scaling-mechanics-for-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 10
total_chunks_in_doc: 13
---

we worked with customers to restore the missing external dependencies. 3. **External Dictionaries with External Dependencies.** External dictionaries in ClickHouse can reference external tables or storage (like S3\). Missing or misconfigured references created failures when provisioning new replicas.

**Resolution:** We partnered with the ClickHouse core team, which addressed some of these problems in ClickHouse itself, making future migrations more robust.

4. **Materialized Views with Dropped Underlying Tables** If the underlying table for a Materialized View was dropped at some point, newly added replicas failed to recreate the table properly.

**Resolution:** Another fix contributed by the Core team, ensuring the system can correctly reestablish the necessary base tables during MBB migrations.

![mvs_tables.png](/_next/image?url=%2Fuploads%2Fmvs_tables_da1f1661af.png&w=2048&q=75)

5. **Part Metadata Sync Issues** In ReplicatedMergeTree, local part metadata is stored on EBS. During a scale\-in operation with MBB, we run `SYSTEM SYNC REPLICA LIGHTWEIGHT` on a replica that remains live. This command originally attempted to sync parts from all other replicas, including newly created ones with ongoing inserts, leading to a stalemate.

**Resolution:** We added a `FROM` modifier, syncing only from the “breaking” replicas that were no longer handling traffic. This allowed us to gracefully sync part metadata without blocking.

![part_sync.png](/_next/image?url=%2Fuploads%2Fpart_sync_174ee1687a.png&w=2048&q=75)

6. **MultiSTS Topology Glitches** Our MultiSTS approach aims to spread replicas across zones (or availability domains). However, certain scenarios broke the desired `maxSkew` constraints (for example, going from replicas `[a, b]` to `[a, b, c, c]`, then removing `[a, b]` and ending up with `[c, c]` \- results in an invalid spread).

**Resolution:** We refined our topology logic to ensure that both new and old replicas satisfy zone constraints during transitions.

![multi_sts.png](/_next/image?url=%2Fuploads%2Fmulti_sts_aedc165a84.png&w=2048&q=75)

A lot of times, the solution was to put the cluster in debug mode and fix the issues from our side. But other times, the fix was to reach out to the customer and work with them to resolve the issue. We discovered some interesting ClickHouse core issues during this exercise that were fixed by the core team. All of this work ended up making ClickHouse more elastic and resilient to such operations. Importantly, the principle of “make before break” meant these issues were at no time ever disruptive to customer production workloads.
