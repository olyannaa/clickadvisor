---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"System
topic: system-tables-and-a-window-into-the-internals-of-clickhouse-clickhouse
ch_version_introduced: '0.001'
last_updated: '2026-11-30'
chunk_index: 11
total_chunks_in_doc: 12
---

Row 1: ────── database: default table: ontime elapsed: 8.900590354 target_disk_name: s3 target_disk_path: /var/lib/clickhouse/disks/s3_disk/ part_name: all_1_22_2 part_size: 1643771811 thread_id: 10071 1 row in set. Elapsed: 0.160 sec. ``` ### Querying system tables from all nodes in a cluster \#

When querying for system tables in a cluster, take note that the query is only executed on the local node where the query is issued. To retrieve rows from all nodes in a cluster with shards and replicas, we need to use the [clusterAllReplicas](https://clickhouse.com/docs/en/sql-reference/table-functions/cluster/) table function. The query below is sent to a cluster with two shards, each with two replicas. Based on the [hostName](https://clickhouse.com/docs/en/sql-reference/functions/other-functions/#hostname), we can see that the resulting rows were gathered from all four nodes.

```

SELECT
    hostName(),
    is_initial_query,
    query_id,
    initial_query_id,
    query
FROM clusterAllReplicas('default', system.processes)
FORMAT Vertical

Row 1:
──────
hostName():       c-mint-mb-85-server-0
is_initial_query: 1
query_id:         c8f1cfb2-7eed-4ecd-a303-cc20ef5d9d0f
initial_query_id: c8f1cfb2-7eed-4ecd-a303-cc20ef5d9d0f
query:            SELECT
    hostName(),
    is_initial_query,
    query_id,
    initial_query_id,
    query
FROM clusterAllReplicas('default', system.processes) FORMAT Vertical

Row 2:
──────
hostName():       c-mint-mb-85-server-1
is_initial_query: 0
query_id:         e487bae2-0886-46ef-8510-87c218f45332
initial_query_id: c8f1cfb2-7eed-4ecd-a303-cc20ef5d9d0f
query:            SELECT hostName(), `is_initial_query`, `query_id`, `initial_query_id`, `query` FROM `system`.`processes`

Row 3:
──────
hostName():       c-mint-mb-85-server-2
is_initial_query: 0
query_id:         271abbde-64b9-46ea-9391-9f402cc013ef
initial_query_id: c8f1cfb2-7eed-4ecd-a303-cc20ef5d9d0f
query:            SELECT hostName(), `is_initial_query`, `query_id`, `initial_query_id`, `query` FROM `system`.`processes`

3 rows in set. Elapsed: 0.006 sec.


```

## Conclusion \#

In this post, we’ve introduced how system tables can be used to query for the current and historical state of ClickHouse. We’ve provided examples using system tables to answer some common questions when using ClickHouse. In a future post, we’ll explore these tables in more detail and how they can be used to monitor ClickHouse for common challenges on INSERT and SELECT queries.

### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=0)

---

Share this post

- Copy URL
- [![Y Combinator icon](/_next/static/immutable/media/ycombinator.37q2g-no9bowl.svg)](https://news.ycombinator.com/submitlink?u= "Share on Y Combinator")
- [![X icon](/_next/static/immutable/media/x.3nm91lx52ia7n.svg)](https://x.com/intent/tweet?text= "Share on X")
- [![Bluesky icon](/_next/static/immutable/media/bluesky.292c8t8kns7n1.svg)](https://bsky.app/intent/compose?text= "Share on Bluesky")
- [![Facebook icon](/_next/static/immutable/media/facebook.32ysyflv7kktz.svg)](https://www.facebook.com/sharer/sharer.php?u= "Share on Facebook")
- [![LinkedIn icon](/_next/static/immutable/media/linkedin.37911rnwi-sdg.svg)](https://www.linkedin.com/sharing/share-offsite/?url= "Share on LinkedIn")
### Subscribe to our newsletter

Stay informed on feature releases, product roadmap, support, and cloud offerings!

## Recent posts

[View all Blogs](/blog)![img 6403](/_next/image?url=%2Fuploads%2FIMG_6403_61a671fbea.png&w=750&q=75)Engineering### [Hints and hazards: pg\_plan\_advice in PG19](/blog/pg-plan-advice-postgresql-19)
