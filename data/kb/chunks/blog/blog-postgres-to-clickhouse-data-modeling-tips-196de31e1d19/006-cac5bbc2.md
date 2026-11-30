---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Postgres
topic: postgres-to-clickhouse-data-modeling-tips-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 8
---

in the sparse index. > **NOTE:** Columns in the `PRIMARY KEY` should always be prefixed in the Ordering Key. This ensures that the index aligns with the physical data order, maximizing query performance by minimizing unnecessary data scans.

**An example where** `PRIMARY KEY` **could differ from Ordering Key**

An example where you might have different `PRIMARY KEY` and `ORDER BY` columns is when your queries are primarily filtered on `customer_id` rather than `id`. In this case, you can define the `PRIMARY KEY` on just `customer_id` and the `ORDER BY` on `customer_id, id`. This approach ensures a smaller, more efficient sparse index for querying, while data deduplication occurs on `id`, ensuring no data is lost.

> **NOTE:** Unlike in Postgres, where the `PRIMARY KEY` is a B\-tree index that guarantees uniqueness, in ClickHouse, it does not ensure uniqueness. Instead, it defines the columns that should be part of the sparse index.

### Modifying the Ordering Key \#

Choosing the right [ordering key](https://clickhouse.com/docs/en/migrations/postgresql/designing-schemas#primary-ordering-keys-in-clickhouse) is crucial for query performance in ClickHouse, as it acts as an index when querying data. By default, PeerDB uses the PostgreSQL `PRIMARY KEY` to define the ordering key in ClickHouse tables, but you can change it using the following methods:

### Use materialized views \#

You can use materialized views to create a new table with a different ordering key suitable for your workload. Include the primary key columns at the end of the ordering key to ensure proper deduplication, as ReplacingMergeTree uses the ORDER BY clause for deduplication, and including the primary key ensures that no data is lost.

```
1CREATE MATERIALIZED VIEW goals_mv
2ENGINE = ReplacingMergeTree(_peerdb_version)
3ORDER BY (enabled, ts, id)  POPULATE AS
4SELECT * FROM peerdb.public_goals;
```
Copy command
**NOTE:** After creating the materialized view, be sure to follow the steps described in the previous section on handling duplicates to ensure proper deduplication during query time.

### Predefine target tables with the desired Ordering Key \#

To change the ordering key, you can predefine new tables with your desired Ordering Key and then swap them with the existing tables. Here's how you can do it:

**1\. Create a Dummy Mirror:** Create a dummy mirror in PeerDB to generate the default tables with the correct metadata columns and data types.
