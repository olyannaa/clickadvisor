---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Native
topic: native-random-sampling-in-clickhouse-clickhouse
ch_version_introduced: '30.45'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 10
---

``` Copy command ``` 1┌───sum(price)─┐ 2│ 741594301263 │ -- 741.59 billion 3└──────────────┘ ``` Copy command To get a full\-dataset estimate, we need to multiply by `_sample_factor`: ``` 1SELECT sum(price * _sample_factor) 2FROM uk_price_paid_sample 3SAMPLE 0.1; ``` Copy command

```
1┌─sum(multiply⋯le_factor))─┐
2│            7415943012630 │ -- 7.42 trillion
3└──────────────────────────┘
```
Copy command
`avg` and `count` are safe on samples without adjustment \- averaging or counting a subset gives the same result as the full dataset, but any aggregation that depends on population totals, like `sum`, needs `_sample_factor` to scale back up.

Keep in mind that there will always be a little bit of error when sampling \- that's the trade\-off we make for faster query times.

## Sampling a real analytical query \#

Now let's run this against a real analytical query. For each county, town, and property type in a given year, we want the total sales, the average price, and the median. We limit to one row per county and town, otherwise we'd just get Greater London everywhere.

```
1SELECT county, town, type,
2       toYear(date) AS year,
3       sum(_sample_factor) AS sales,
4       round(avg(price)) AS avgPrice,
5       round(quantile(0.5)(price)) AS median
6FROM uk_price_paid_sample
7GROUP BY county, town, type, year
8ORDER BY sales DESC
9LIMIT 1 BY county, town
10LIMIT 5;
```
Copy command

```
1┌─county─────────────┬─town───────┬─type─────┬─year─┬─sales─┬─avgPrice─┬─median─┐
2│ GREATER LONDON     │ LONDON     │ flat     │ 2006 │ 65567 │   296793 │ 242500 │
3│ GREATER MANCHESTER │ MANCHESTER │ terraced │ 2004 │  9896 │    80212 │  71000 │
4│ WEST MIDLANDS      │ BIRMINGHAM │ terraced │ 2002 │  8266 │    73946 │  67500 │
5│ MERSEYSIDE         │ LIVERPOOL  │ terraced │ 2003 │  6507 │    52895 │  42500 │
6│ WEST YORKSHIRE     │ LEEDS      │ terraced │ 2002 │  5921 │    64886 │  55000 │
7└────────────────────┴────────────┴──────────┴──────┴───────┴──────────┴────────┘
```
Copy command
I ran this a few times and the elapsed time is shown below:
