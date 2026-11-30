---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Getting
topic: getting-data-into-clickhouse-part-3-using-s3-clickhouse
ch_version_introduced: '13.36'
last_updated: '2026-11-30'
chunk_index: 15
total_chunks_in_doc: 16
---

over the last 30 days. If the daily change is greater than this value, then we are entering a volatile period and a potential opportunity. We limit our analysis to the GBP/USD and plot this against the price.

```

SELECT
    day,
    stddevPop(change) OVER (PARTITION BY base, quote ORDER BY day ASC ROWS BETWEEN 30 PRECEDING AND CURRENT ROW) AS volatility,
    if(abs(change) > volatility, 'true', 'false') AS volatile
FROM
(
    SELECT
        base,
        quote,
        day,
        close,
        close - any(close) OVER (PARTITION BY base, quote ORDER BY base ASC, quote ASC, day ASC ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) AS change
    FROM
    (
        SELECT
            base,
            quote,
            day,
            argMax(ask, datetime) AS close
        FROM forex
        WHERE (quote = 'USD') AND (base = 'GBP') AND (datetime > '2010-01-01 00:00:00')
        GROUP BY
            base,
            quote,
            toStartOfDay(datetime) AS day
        ORDER BY
            base ASC,
            quote ASC,
            day ASC
    )
    ORDER BY
        base ASC,
        quote ASC,
        day ASC
)
ORDER BY
    base ASC,
    quote ASC,
    day ASC
SETTINGS max_threads = 24
 [✎](https://sql.clickhouse.com?query_id=VHWZWZ4XWZTFP167AU9JAG)

```

[![volatility.png](/_next/image?url=%2Fuploads%2Fvolatility_fe70752bc7.png&w=2048&q=75)](/uploads/volatility_fe70752bc7.png)
Clearly, the market was very volatile during the financial crash, Brexit, and the early days of the covid pandemic.

[Candlestick charts](https://www.dailyfx.com/education/candlestick-patterns/forex-candlesticks.html) are a common visualization technique in forex trading. These show the open, close, low, and high prices as bands with wicks. The color of the candlestick indicates the direction of the price. If the price of the candle closes above the opening price of the candle, then the price is moving upwards, and the candle will be green. If the candle is red, then the price has closed below the open. Fortunately, Grafana supports candlestick charts. Below we use a simple query to show the candlestick chart for the currency pair GBP/USD.

[![candlestick.png](/_next/image?url=%2Fuploads%2Fcandlestick_db5a0560a7.png&w=2048&q=75)](/uploads/candlestick_db5a0560a7.png)
[Bollinger Bands](https://www.valutrades.com/en/blog/how-to-use-bollinger-bands-for-technical-analysis) can provide a simple means of tracking trends for more detailed analysis at narrow points in time. These take a simple moving average (SMA) over the past 20 days and track a standard deviation away from that average on either side. These are, in turn, visualized as a simple moving average and an upper and lower band. When the distance between the bands widens, it illustrates increased market volatility for the currency in question. A smaller distance, by contrast, signals less volatility.
