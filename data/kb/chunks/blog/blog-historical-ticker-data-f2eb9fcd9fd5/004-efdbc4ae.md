---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Replacing
topic: replacing-the-hdb-clickhouse-for-historical-ticker-data-clickhouse
ch_version_introduced: '81.706'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 16
---

price level. It's one of the most\-used benchmarks on a trading desk: funds measure execution quality against it, algorithms try to track it, and it's the standard answer to "what was the fair price for this asset today?"

It's computed by summing the notional value of every trade (`quote_qty`, which is price × qty) and dividing it by the total quantity traded. In the following query, we order symbols by notional volume traded (the amount of money that changed hands) rather than the number of units:

```
1WITH
2    sum(quote_qty) AS raw_volume_usdt,
3    sum(qty) AS raw_volume_base
4SELECT
5    symbol,
6    round(sum(quote_qty) / sum(qty), 2) AS vwap,
7    formatReadableQuantity(raw_volume_base) AS volume_base,
8    formatReadableQuantity(raw_volume_usdt) AS volume_usdt,
9    bar(raw_volume_usdt, 0, 13440000000, 20) AS chart
10FROM trades
11WHERE toDate(ts) = '2024-01-31'
12GROUP BY symbol
13ORDER BY raw_volume_usdt DESC;
```
Copy command

```
1┌─symbol──┬─────vwap─┬─volume_base─────┬─volume_usdt────┬─chart────────────────┐
2│ BTCUSDT │ 42940.53 │ 313.07 thousand │ 13.44 billion  │ ████████████████████ │
3│ ETHUSDT │   2314.4 │ 2.61 million    │ 6.04 billion   │ ████████▉            │
4│ SOLUSDT │    99.82 │ 36.56 million   │ 3.65 billion   │ █████▍               │
5│ XRPUSDT │      0.5 │ 1.47 billion    │ 740.63 million │ █                    │
6│ BNBUSDT │   303.86 │ 883.20 thousand │ 268.37 million │ ▍                    │
7└─────────┴──────────┴─────────────────┴────────────────┴──────────────────────┘
8
95 rows in set. Elapsed: 0.126 sec. Processed 12.36 million rows, 308.92 MB (97.74 million rows/s., 2.44 GB/s.)
10Peak memory usage: 621.91 KiB.
```
Copy command
In terms of volume, XRP has the most activity, but each one is worth only $0\.50, putting it fourth in terms of money traded. BTC's $13\.4 billion dwarfs the rest despite having the fewest units.

Next, let's write a query for an OHLC (Open, High, Low, Close) candle for a given symbol on a given day. The following query computes this for Bitcoin for each hour on the 16th January 2024:

```
1SELECT toStartOfInterval(ts, INTERVAL 1 HOUR)::Time AS bucket,
2       argMin(price, ts) AS open,
3       max(price)        AS high,
4       min(price)        AS low,
5       argMax(price, ts) AS close,
6       round(sum(qty), 2) AS volume
7FROM trades
8WHERE symbol = 'BTCUSDT' AND toDate(ts) = '2024-01-16'
9GROUP BY bucket
10ORDER BY bucket;
```
Copy command
