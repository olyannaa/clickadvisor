---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"A
topic: a-new-getting-started-experience-for-clickhouse-managed-postgres-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 5
---

instead of expecting you to find it yourself. There, you can inspect your tables and run your first query. This is the first genuine "aha!" moment. It's the point where users stop configuring and start experiencing the product.

If you don’t want to start with a blank editor, our AI Assistant can help generate SQL based on what you’re trying to accomplish. This can be particularly useful when you’ve just migrated your data and aren’t familiar with its schema yet.

![](/_next/image?url=%2Fuploads%2Fmanaged_postgres_aug2026_image5_80f5b33c97.png&w=2048&q=75)

## Step 4 — Run analytics with ClickHouse \#

This is the step that no other managed Postgres can offer, where the full unified stack comes together.

![](/_next/image?url=%2Fuploads%2Fmanaged_postgres_aug2026_image6_c0566d250c.png&w=2048&q=75)

With a few clicks, you can configure a **Postgres CDC ClickPipe** that first copies your existing Postgres data into ClickHouse, then continuously replicates every change. Within minutes, data is flowing into ClickHouse, with less than a minute of lag between them. You now have one system for operational workloads and one for analytics, kept in sync without having to build and maintain a pipeline yourself.

![](/_next/image?url=%2Fuploads%2Fmanaged_postgres_aug2026_image7_1e1bcce0ab.png&w=2048&q=75)

For teams that would rather stay in the Postgres ecosystem entirely, we also surface the [pg\_clickhouse extension](https://clickhouse.com/docs/products/managed-postgres/extensions/pg_clickhouse/introduction). It allows users to query ClickHouse using familiar PostgreSQL syntax, giving them a single query layer across both engines.

![](/_next/image?url=%2Fuploads%2Fmanaged_postgres_aug2026_image8_0d228d14fe.png&w=2048&q=75)

Import the ClickHouse tables as foreign tables and Postgres becomes a single query layer over both engines — same connection, same SQL, analytical queries executing in ClickHouse. Even on a 1M\-row dataset that's [**3–7x faster**](https://clickhouse.com/docs/products/managed-postgres/quickstart#query-clickhouse-from-postgres): five aggregations drop from 555 ms to 164 ms, a JOIN with aggregations from 1,246 ms to 170 ms. The gap widens with scale.

By the end of Step 4 you will have walked through the entire unified stack — transactional writes, managed CDC, analytical reads — without assembling any of it yourself.

## Designing for momentum \#

We intentionally kept the new onboarding process short, visible, and outcome\-oriented. Every completed step reinforces a sense of progress, while the remaining steps make the finish line feel achievable.

We also chose to describe each step as an outcome rather than a UI action. Instead of telling users to “Open the SQL Console” or “Configure CDC,” we focus on what we want them to accomplish:
