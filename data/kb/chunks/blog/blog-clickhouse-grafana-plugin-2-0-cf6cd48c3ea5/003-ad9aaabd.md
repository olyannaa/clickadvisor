---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-plugin-for-grafana-2-0-release-clickhouse
ch_version_introduced: '2.0'
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 8
---

`additional_table_filters`, Adhoc filters will not work if using sql.clickhouse.com as your ClickHouse data source. See "Be aware of changes" below for further detail. Adding an ad hoc filter and selecting `town=London`, causes Grafana to send the following query:

```
1SELECT toStartOfYear(date) AS time, town, round(avg(price)) AS price
2FROM uk_price_paid
3WHERE town IN (SELECT town
4               FROM uk_price_paid
5               WHERE uk_price_paid.town != 'GATWICK'
6               GROUP BY town
7               ORDER BY avg(price) DESC
8               LIMIT 10)
9GROUP BY time, town
10ORDER BY time SETTINGS additional_table_filters = {'uk_price_paid' : 'town = \'LONDON\' '}
```
Copy command

ClickHouse, in turn, does the hard work of figuring out where this clause needs to be added \- note how the filter is specified as a map where the key is equal to the table name `uk_price_paid`.

[![filtered_london.png](/_next/image?url=%2Fuploads%2Ffiltered_london_13f9c3c9b2.png&w=2048&q=75)](/uploads/filtered_london_13f9c3c9b2.png)
Adding further filters is trivial. In the example below, we filter by district, focusing on Hackney.

```
1SELECT toStartOfYear(date) AS time, town, round(avg(price)) AS price
2FROM uk_price_paid
3WHERE town IN (SELECT town
4               FROM uk_price_paid
5               WHERE uk_price_paid.town != 'GATWICK'
6                 AND uk_price_paid.town == 'LONDON'
7               GROUP BY town
8               ORDER BY avg(price) DESC
9               LIMIT 10)
10GROUP BY time, town
11ORDER BY time settings additional_table_filters = {'uk_price_paid' : 'town = \'LONDON\' AND district = \'HACKNEY\' '}
```
Copy command

[![filtered_camden.png](/_next/image?url=%2Fuploads%2Ffiltered_camden_7919d081a8.png&w=2048&q=75)](/uploads/filtered_camden_7919d081a8.png)
For the correct result, ClickHouse needs to ensure the filter is injected into the top level WHERE clause.

While added in response to a Grafana requirement, this feature is available for wider tooling to exploit and improve their offerings. Please let us know if this proves useful!

## The need for HTTP \#

Under the hood, the Grafana plugin uses the [clickhouse\-go](https://github.com/ClickHouse/clickhouse-go) client for sending queries to ClickHouse. Historically, this client communicated over the ClickHouse binary protocol using the native format. This represents the most efficient means of communication and was selected for performance reasons. This makes sense for INSERT heavy use cases but less so for the aggregation queries commonly used in Grafana. Our users often require traffic to be transmitted over HTTP to allow switching on load balancers or to utilize proxy solutions such as [ch\-proxy](https://www.chproxy.org/).

Support for native format over HTTP has been added to the clickhouse\-go driver thanks to a [community contribution](https://github.com/ClickHouse/clickhouse-go/issues/597). This capability is now exposed in Grafana and can be selected at a data source level.
