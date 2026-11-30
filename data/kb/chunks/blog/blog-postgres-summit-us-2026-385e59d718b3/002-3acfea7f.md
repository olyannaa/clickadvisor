---
source: blog
url: "https://schema.org\",\"@type\":\"BlogPosting\",\"headline\":\"\U0001F5FD"
topic: postgres-summit-us-2026-retrospective-clickhouse
ch_version_introduced: '0.10'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 6
---

Spoilers: seamlessly use Postgres for [OLTP](https://en.wikipedia.org/wiki/Online_transaction_processing "Wikipedia: Online transaction processing") workloads and ClickHouse for [OLAP](https://en.wikipedia.org/wiki/Online_analytical_processing "Wikipedia: Online analytical processing - Wikipedia") workloads. Seamlessly how? I demoed four of our technologies that smooth the integration of Postgres and ClickHouse:

- [pg\_stat\_ch](https://clickhouse.com/blog/pg_stat_ch-postgres-extension-stats-to-clickhouse "pg_stat_ch: a PostgreSQL extension that exports every metric to ClickHouse") records metrics for every Postgres query into the ClickHouse
analytics stack for [query insights](https://clickhouse.com/blog/postgres-query-insights-clickhouse-cloud "Introducing Postgres Query Insights in ClickHouse Cloud"). My thanks to [Amog](https://clickhouse.com/authors/amog-iska "Amog Iska") for filling gaps
in my knowledge to answer some questions about it.
- [pg\_clickhouse](https://clickhouse.com/docs/products/managed-postgres/extensions/pg_clickhouse/introduction "ClickHouse Docs: pg_clickhouse"), my baby, allows one to query ClickHouse tables from
Postgres using native Postgres SQL. It currently [pushes down 16 of the 22 TPC\-H](https://clickhouse.com/blog/pg_clickhouse-whats-new-july-2026 "What's new in pg_clickhouse v0.10.0: Subqueries, TPC-H Speedups, C Driver, and Aggregates") queries to ClickHouse, including nearly all Postgres data types and
aggregate functions.
- The [chdb\_hook](https://clickhouse.com/docs/products/managed-postgres/extensions/chdb/chdb_hook "ClickHouse Docs: chdb_hook") module enables efficient, flexible import and export of
data lake files by passing a URL to the Postgres [COPY](https://www.postgresql.org/docs/current/sql-copy.html "PostgreSQL Docs: COPY") command. It
supports all of the ClickHouse [data formats](https://clickhouse.com/docs/reference/formats "ClickHouse Docs: Formats for input and output data") and cloud object storage
platforms and [outperforms similar extensions](https://clickhouse.com/blog/introducing-chdb-postgres "Introducing chdb Postgres extension: High-performance imports from cloud storage").
- [WalShadow](https://clickhouse.com/blog/introducing-walshadow "Introducing WalShadow: Sub-second Postgres replication to ClickHouse from physical WAL") provides physical replication from Postgres to ClickHouse for
sub\-second data visibility to your analytical queries.

I found demoing the features and revealing benchmark results especially
gratifying, as numerous heads bobbed and their owners made mental or literal
notes for follow\-up. And follow\-up they did. The booth saw a good stream of
questions about the products and integration, and several people stopped me in
the hallway track to learn more.

## Session highlights \#

The stress of presenting behind me, I relaxed into attending a few sessions a
day by friends new and old alike. A few highlights.

### Plan advice \#
