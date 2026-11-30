---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Trade
topic: trade-secrets-how-coinhall-uses-clickhouse-to-power-its-blockchain-data-platform-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 5
---

on average around two seconds to run,” Aaron says. “This might not be a problem for other use cases, but because we’re a consumer\-facing trading product, if you’re waiting a few seconds just to load data, that’s problematic.”

They also quickly eclipsed BigQuery’s free tier, running two million queries and scanning more than 150 terabytes of data each day. Finding themselves spending thousands of dollars per month for subpar performance, they knew it was time to make a change.

### Choosing ClickHouse \#

Aaron quickly Googled “time series database” and found a few options, migrating the platform to QuestDB in October 2021\. Part of the reason he chose QuestDB was that he wanted a solution he could self\-manage. It was an improvement over BigQuery, but by mid\-2022 he had become frustrated with the database’s lack of developer resources and features.

This time, wanting to find a proper long\-term solution, he did a more comprehensive search, comparing online reviews and external benchmarks to find the best fit for Coinhall’s needs. In this early evaluation phase, he saw that ClickHouse had an advantage in every aspect other than complexity, but even that was something he knew he could control.

“As a developer, you can always learn, improve, and make your experience better,” he says.

As part of his evaluation, Aaron focused on how well each database could handle candlestick queries. Candlestick charts are essential for trading platforms like Coinhall, as they visually represent price movements over time, showing the open, high, low, and close prices for each trading period. For Coinhall to deliver real\-time trading insights, it needed a database that could perform these queries quickly and at scale.

Aaron narrowed his choices to Rockset, SingleStore, Snowflake, and ClickHouse. In terms of performance, ClickHouse was the clear winner, executing candlestick queries in 20 milliseconds, compared to 400 milliseconds or more for the other databases. It ran latest\-price queries in 8 milliseconds, outpacing the next\-best performance (SingleStore) which came in at 45 milliseconds. Finally, it handled ASOF JOIN queries in 50 milliseconds, while Snowflake took 20 minutes and Rockset timed out.
