---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Getting
topic: getting-started-with-clickhouse-13-mistakes-and-how-to-avoid-them-clickhouse
ch_version_introduced: '335.39'
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 20
---

adding further complexity. For nearly all use cases, async inserts are the recommended approach. Buffer tables should only be considered in rare scenarios where querying in\-buffer data before flush is a hard requirement. ### Excessive materialized views \#

Other possible causes of this error are excessive materialized views. Materialized views are, in effect, a trigger that runs when a block is inserted into a table. They transform the data e.g., through a GROUP BY, before inserting the result into a different table. This technique is often used to accelerate certain queries by precomputing aggregations at INSERT time. Users can create these materialized views, potentially resulting in many parts. Generally, we recommended that users create views while being aware of the costs and consolidate them where possible.

![sins-04-mvs.png](/_next/image?url=%2Fuploads%2Fsins_04_mvs_1f872af2fa.png&w=2048&q=75)

The above list is not an exhaustive cause of this error. For example, mutations (as discussed below) can also cause merge pressure and an accumulation of parts. Finally, we should note that this error, while the most common, is only one manifestation of the above misconfigurations. For example, users can experience other issues as a result of a poor partitioning key. These include, but are not limited to, "no free inodes on the filesystem", backups taking a long time, and delays on replication (and high load on ClickHouse Keeper).

## 2\. Going horizontal too early \#

We often have new self\-managed users asking us to provide recommendations around orchestration and how to scale to dozens, if not hundreds, of nodes. While technologies such as Kubernetes have made the deployment of multiple instances of stateless applications relatively simple, this pattern should, in nearly all cases, not be required for ClickHouse. Unlike other databases, which may be restricted to a machine size due to inherent limits, e.g., JVM heap size, ClickHouse was designed from the ground up to utilize the full resources of a machine. We commonly find successful deployments with ClickHouse deployed on servers with hundreds of cores, terabytes of RAM, and petabytes of disk space. Most analytical queries have a sort, filter, and aggregation stage. Each of these can be parallelized independently and will, by default, use as many [threads as cores](https://clickhouse.com/docs/operations/settings/settings#max_threads), thus utilizing the full machine resources for a query.

![sins-05-vertical_scale.png](/_next/image?url=%2Fuploads%2Fsins_05_vertical_scale_d36926028c.png&w=2048&q=75)
