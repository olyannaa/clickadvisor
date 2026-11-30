---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"What
topic: what-i-learned-from-a-month-with-walshadow-on-clickhouse-managed-postgres-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 15
---

/ 1\.71 s | ![Figure 4: Latency as the write rate increases (3 minutes per step, median and max, log scale)](/_next/image?url=%2Fuploads%2F04_latency_by_write_rate_yellow_1_e97b26e4e2.png&w=2048&q=75) *Figure 4: Latency as the write rate increases (3 minutes per step, median and max, log scale)*

Up to 50,000 rows per second, ClickPipes latency followed the settings: 1 to 1\.5 seconds with the 1\-second interval, and a few seconds even at 60 seconds, because the 100,000\-row batch fills up first. From 75,000 rows per second, latency kept growing within the step with either setting. At 75,000 rows per second with the 1\-second interval, the median was 15 seconds in the first minute and 74 seconds in the last minute. Judging from how long the destination took to catch up after each step, ClickPipes processed about 50,000 rows per second at every step, which is 180 million rows per hour. A shorter Sync interval reduces how long rows wait before they are written, but it does not change how much the pipe can process. Source CPU usage stayed at about 10% here too, so the source had headroom. I also scaled the ClickPipe's own compute from 2 to 8 vCPU in its settings and repeated 75,000, 100,000, and 200,000 rows per second with the 1\-second interval. The median latency was 34\.7, 72\.5, and 224\.6 seconds, an improvement of 10 to 20 percent. Calculated from the catch\-up time, the pipe processed about 55,000 rows per second, and its CPU usage stayed at about 2 of its 8 cores.

Along with latency, I also checked that both methods replicated the same data. At each checkpoint, nine times in total, I compared row counts, sums, and MD5 hashes across the source and the two destinations, and all of them matched. In the last check, all 85,618,571 rows in the load table matched in all three places. In the later ClickPipes run, the 108,178,569 rows on the source and the destination also matched after all steps.

## Can the application just write to Postgres? \#

From here on, I used only WalShadow to test a pattern where the application writes only to Postgres and aggregates are read from ClickHouse. The source was a 2 vCPU instance.
