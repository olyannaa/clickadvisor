---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Build
topic: build-a-real-time-market-data-app-with-clickhouse-and-massive-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 13
---

not retry failed writes. For a lossless pipeline, add durable buffering, replay, and deduplication. The full demo flushes at 1,000 rows or every two seconds and runs at most four inserts concurrently. ### Visualize live market data \#

Once the data is stored in ClickHouse, building the visualization layer is straightforward. The main challenge lies in writing the right SQL queries. Let’s have a look on how to achieve this.
We’ll focus on the queries needed to power two key visualizations.
The first is a real\-time table that updates continuously to show the latest trading data for a specific stock.

![tick-table.png](/_next/image?url=%2Fuploads%2Ftick_table_f21d502995.png&w=1920&q=75)

To build this visualization, one query is enough, the data can be formatted using ClickHouse's powerful SQL query language and custom functions.

```
1with 
2{syms: Array(String)} as symbols,
3toDate(now('America/New_York')) as curr_day,
4trades_info as (
5    select
6        sym,
7        argMax(p, tuple(t, q)) as last_price,
8        round(((last_price - (argMin(p, tuple(t, q)))) / nullIf(argMin(p, tuple(t, q)), 0)) * 100, 2) as change_pct,
9        sum(s) as total_volume,
10        max(t) as latest_t
11    from
12        trades
13    where
14        toDate(fromUnixTimestamp64Milli(toInt64(t), 'America/New_York')) = curr_day
15        and sym in symbols
16    group by
17        sym
18    order by
19        sym asc
20),
21quotes_info as (
22    select
23        sym,
24        argMax(bp, tuple(t, q)) as bid,
25        argMax(ap, tuple(t, q)) as ask,
26        max(t) as latest_t
27    from
28        quotes
29    where
30        toDate(fromUnixTimestamp64Milli(toInt64(t), 'America/New_York')) = curr_day
31        and sym in symbols
32    group by
33        sym
34    order by
35        sym asc
36)
37select
38    t.sym as ticker,
39    t.last_price as last,
40    q.bid as bid,
41    q.ask as ask,
42    t.change_pct as change,
43    t.total_volume as volume,
44    toUnixTimestamp64Milli(now64()) - toInt64(greatest(t.latest_t, q.latest_t)) as latency
45from
46    trades_info as t
47    left join quotes_info as q on t.sym = q.sym;
```
Copy command
Let's break down what this query does.

First, it defines two variables: `symbols`, which holds the list of stock tickers to analyze, and `curr_day`, which captures the current date in the New York timezone.

The query then retrieves trade data, including:
