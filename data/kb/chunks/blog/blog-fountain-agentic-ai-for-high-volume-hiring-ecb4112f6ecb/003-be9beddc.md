---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-fountain-rebuilt-its-data-plane-on-clickhouse-cloud-to-power-cue-the-frontline-superintelligence-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 8
---

with agents that act in minutes. The second was cost: a single logical hop generated four separate bills: replication, S3 storage, warehouse ingest, and analytics compute. “Even at three\-hour refreshes, the cost ran away from us,” he says.

The third was complexity: three vendors and two intermediate formats meant schema drift at every seam. The fourth was cardinality, as 10B\+ row tables and transition windows exploded exponentially. And the fifth was concurrency: with thousands of users across a dozen tenants hitting the same data plane, Alex says, “getting our query latency below 10 seconds was a battle… getting it under a second was an impossibility.”

## Rebuilding with ClickPipes and ClickHouse Cloud \#

Alex describes the new architecture simply: “We lead with ClickPipes, and everything else sits on top.” Rather than stitch replication, object storage, and a warehouse into one long chain, Fountain uses ClickPipes managed CDC to stream both Postgres and MongoDB directly into ClickHouse Cloud. “One vendor, one connection per source database, zero glue code.”

![](/_next/image?url=%2Fuploads%2Ffountain_sep2026_image2_a8a396c9e8.png&w=2048&q=75)

*Fountain’s new ClickHouse\-based architecture: one vendor, one hop, no scheduler*

[Native JSON](https://clickhouse.com/docs/sql-reference/data-types/newjson) lets Fountain handle MongoDB’s deeply nested documents without string parsing, which, in the old system, Alex says, “became very costly, especially in near real time.” [Incremental materialized views](https://clickhouse.com/docs/materialized-view/incremental-materialized-view) transform data the moment ClickPipes writes a batch, so there's no orchestrator on the data path. And row\-level access control keeps each customer’s data isolated by construction, not by a query someone has to remember to write.

The result is two symmetrical pipelines—one for Postgres, one for MongoDB—that each run the same short path: source, ClickPipes, materialized views, Cue. Where the old architecture had two hops, four bills, and schema drift across the seam, the new one has one analytics platform, one hop, and no scheduler.

> “Instead of maintaining multiple analytical platforms, users can rely on ClickHouse as our real\-time analytics platform. We’ve reduced costs by 66% and it’s much simpler to maintain.”
> 
> 
> — Alex Norton, Head of Data Platform, Fountain

## A deep dive into Fountain’s new architecture \#

Alex then handed the mic to Cecily Storey, the lead developer on Fountain’s real\-time engine, who ran through the four ClickHouse capabilities the data plane rests on: ClickPipes, native JSON, incremental materialized views, and role\-based access control.

## ClickPipes \#
