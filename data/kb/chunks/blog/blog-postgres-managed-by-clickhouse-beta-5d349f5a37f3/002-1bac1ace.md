---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-managed-postgres-is-now-in-public-beta-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 4
---

that combines Postgres for transactional (OLTP) workloads and ClickHouse for analytical (OLAP) workloads, eliminating the traditional complexity of stitching together separate systems and providing a foundation essential for real\-time and AI\-native applications. > [Start with ClickHouse Managed Postgres](https://console.clickhouse.cloud/signUp?intent=PG)

You get a high\-performance Postgres service backed by local NVMe with up to 10x faster transactional performance. Using native CDC, you can sync data from Postgres to ClickHouse in just a few clicks for [100x faster analytics](https://benchmark.clickhouse.com/). With a unified query layer powered by the [pg\_clickhouse](https://clickhouse.com/blog/introducing-pg_clickhouse) extension, you can build applications that combine transactions and analytics, without managing separate systems. And all of this comes at a cost\-effective price point, so you never have to compromise on a fast and reliable data foundation for building your apps.

## AI needs the “best\-of\-breed” data stack \#

[AI workloads are collapsing the traditional divide between transactional and analytical databases.](https://clickhouse.com/blog/ai-redrawing-database-market#real-time_analytics) Applications that once ran predictable, hard\-coded queries now generate unpredictable bursts of agent\-driven requests that need answers from both sides of the stack. At the same time, data volumes, concurrency, and performance expectations are growing exponentially, while security and reliability have become more critical than ever.

That’s why best\-of\-breed matters more than ever: Postgres for OLTP and ClickHouse for OLAP. It’s also why thousands of AI\-native companies have already converged on this architecture.

![postgres_beta_may2026_image1.png](/_next/image?url=%2Fuploads%2Fpostgres_beta_may2026_image1_4ffdd4d2c0.png&w=2048&q=75)

Our vision for Postgres managed by ClickHouse is simple: make it easy for developers to build AI\-native applications on the unified data stack by eliminating the overhead of stitching together Postgres and ClickHouse through external pipelines, custom application logic, and operational complexity.

Loading video...### **Fully managed migrations with ClickPipes** \#

Migrating production Postgres workloads is one of the hardest parts of adopting a new platform. With fully managed migration workflows powered by [ClickPipes](https://clickhouse.com/docs/cloud/managed-postgres/migrations/clickpipes), customers can move workloads from RDS, Aurora, CloudSQL, Neon, and other providers with minimal downtime and operational overhead.

Customers can continuously replicate data in real time, simplify cutovers, and avoid building custom migration infrastructure themselves, a capability that has quickly become one of the most loved aspects of the platform among customers running production workloads.

### **Enterprise\-grade Postgres for production workloads** \#

Postgres managed by ClickHouse includes the operational capabilities customers expect to run mission\-critical applications at scale, including:
