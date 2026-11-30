---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Replacing
topic: replacing-the-hdb-clickhouse-for-historical-ticker-data-clickhouse
ch_version_introduced: '81.706'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 16
---

2) AS high, 4 round(sum(qty), 3) AS volume 5FROM trades 6WHERE symbol = 'BTCUSDT' 7 AND ts >= '2024-01-16 14:00:00' 8 AND ts < '2024-01-16 15:00:00' 9GROUP BY minute 10ORDER BY low ASC 11LIMIT 10; ``` Copy command

```
1┌──────────────minute─┬─trades─┬─────low─┬────high─┬───volume─┐
2│ 2024-01-16 14:44:00 │  17191 │   42050 │   42167 │  2494.94 │
3│ 2024-01-16 14:45:00 │  16390 │ 42090.2 │ 42212.8 │ 2053.689 │
4│ 2024-01-16 14:43:00 │  15723 │   42115 │ 42244.4 │ 1914.875 │
5│ 2024-01-16 14:46:00 │  16682 │ 42143.2 │ 42275.2 │ 2163.598 │
6│ 2024-01-16 14:42:00 │  18611 │   42152 │ 42273.4 │ 2241.841 │
7│ 2024-01-16 14:47:00 │   9863 │   42175 │ 42278.6 │ 1106.466 │
8│ 2024-01-16 14:48:00 │   6575 │ 42187.3 │ 42265.3 │  793.072 │
9│ 2024-01-16 14:41:00 │  10948 │ 42243.2 │ 42341.2 │ 1268.806 │
10│ 2024-01-16 14:40:00 │  15944 │ 42247.5 │ 42389.5 │ 1858.954 │
11│ 2024-01-16 14:49:00 │   9880 │ 42256.9 │ 42321.9 │ 1225.524 │
12└─────────────────────┴────────┴─────────┴─────────┴──────────┘
13
1410 rows in set. Elapsed: 0.017 sec. Processed 524.29 thousand rows, 12.69 MB (30.45 million rows/s., 736.98 MB/s.)
15Peak memory usage: 62.55 KiB.
```
Copy command
The sell\-off wasn't over in a single moment \- the five minutes from 14:42 to 14:46 all show heavy trading activity and big price swings, as selling intensified and then gradually eased. But 14:44 looks like the worst of it. The price hit its lowest point of the entire hour ($42,050\), and 2,494 BTC changed hands in sixty seconds.

But knowing when it happened only gets us so far. The hourly view can't tell us how it happened: was the price dropping because there were barely any buyers around, meaning each sale pushed it down further? Or were there genuinely buyers and sellers active on both sides, holding the price steady even under pressure?

To answer that, we need to look at each trade individually, alongside the market price at the time it was executed.

#### Quotes \#

While the `trades` table recorded what actually happened, the `quotes` table records what could have happened at each instant. Each record captures the best bid (the highest price a buyer was willing to pay) and the best ask (the lowest price a seller was willing to accept) at every moment the order book changed.
