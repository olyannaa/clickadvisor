---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-clickhouse-became-fast-at-joins-clickhouse
ch_version_introduced: '5.419'
last_updated: '2026-11-30'
chunk_index: 10
total_chunks_in_doc: 12
---

That took over one hour! 🐌 And used 99 GiB of main memory. Then we repeated the same query on the tables **with statistics**: ``` USE tpch_stats; SET query_plan_optimize_join_order_limit = 10; SET allow_statistics_optimize = 1; ``` Copy command

```
┌─n_name────┬─────────revenue─┐
│ VIETNAM   │  5310749966.867 │
│ INDIA     │ 5296094837.7503 │
│ JAPAN     │ 5282184528.8254 │
│ CHINA     │ 5270934901.5602 │
│ INDONESIA │ 5270340980.4608 │
└───────────┴─────────────────┘

5 rows in set. Elapsed: 2.702 sec. Processed 638.85 million rows, 14.76 GB (236.44 million rows/s., 5.46 GB/s.)
Peak memory usage: 3.94 GiB.
```
Copy command
#### Result \#

> With statistics\-based join reordering, the six\-table TPC\-H query dropped from 3903\.7s to 2\.7s \- about **1,450× faster** \- while peak memory fell from 99\.1 GiB to 3\.9 GiB.

## What this unlocked \#

Two years ago, we decided to make joins a first\-class strength in ClickHouse.

The first year laid the foundation: faster parallel hash joins, smarter build/probe\-side choices, better planning, more aggressive filter pushdown, and local join reordering. By 25\.4, the same TPC\-H SF100 join\-heavy workload was already **4\.4× faster** than in 22\.4\.

The second year made joins dramatically better again. Between 25\.4 and 26\.4, another wave of optimizer and execution improvements made the same workload **another 6× faster** with default settings.

The four improvements we covered above each attacked a different part of the join problem:

**① Correlated subqueries** removed a major SQL compatibility gap. ClickHouse can now run correlated subqueries across `SELECT`, `WHERE`, and `HAVING`, including TPC\-H queries that previously required manual rewrites or had to be excluded entirely.

**② Lazy column replication** avoids physically copying repeated values produced by joins. In our TPC\-H example, it made the join **1\.9× faster**.

**③ Runtime filters** reduce wasted probe\-side work by filtering rows before they reach the hash\-table lookup. In our benchmark, runtime pre\-filtering made the query **2\.1× faster** and reduced peak memory by **nearly 7×**.

**④ Statistics\-based join reordering** lets ClickHouse choose better physical join plans automatically. In the six\-table TPC\-H query, the runtime dropped from **3903\.7 seconds to 2\.7 seconds** \- about **1,450× faster** \- while peak memory fell from **99\.1 GiB to 3\.9 GiB**.

Taken together, these changes moved joins from “something ClickHouse can do” to something ClickHouse can do **competitively, automatically, and with default settings**.
